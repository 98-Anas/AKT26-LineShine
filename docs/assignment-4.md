# Week 4: CUDA, From Zero to Hero

| | |
|---|---|
| **Course** | HPC Track, Session 4: *A Brief Introduction to GPU Kernel Development using CUDA C++* (Ahmad Abdelfattah) |
| **Due** | Sat, Oct 31 2026, 1:59 PM Cairo time (Oct 30, 11:59 PM Anywhere-on-Earth) |
| **Our code** | [week4-cuda-kernels/](../week4-cuda-kernels/): [`3-ger/ger.cu`](../week4-cuda-kernels/3-ger/ger.cu) and [`4-gemm/gemm.cu`](../week4-cuda-kernels/4-gemm/gemm.cu) |
| **Run it yourself** | [Open the Colab notebook](https://colab.research.google.com/github/98-Anas/AKT26-LineShine/blob/main/week4-cuda-kernels/run_on_colab.ipynb) (free T4 GPU, about 3 minutes) |
| **Starter code** | [abdelfattah83/akt26_gpu_dev](https://github.com/abdelfattah83/akt26_gpu_dev), the organisers' public repository |
| **Session material** | [Session 4 in the links index](sessions-and-links.md#session-4--gpu-programming-with-cuda) |

**Contents:** [1. The task](#1-the-task) · [2. GPU ideas you need](#2-gpu-ideas-you-need) · [3. Assignment 1: GER](#3-assignment-1-ger-rank-1-update) · [4. Assignment 2: batched GEMM](#4-assignment-2-batched-gemm) · [5. Timing and checking](#5-timing-and-checking) · [6. Results](#6-results) · [7. Common mistakes](#7-common-mistakes) · [8. Check yourself](#8-check-yourself) · [9. Glossary](#9-glossary) · [10. Further reading](#10-further-reading)

---

## 1. The task

Write two CUDA kernels, check them against a CPU reference and against NVIDIA's cuBLAS library, and time all three.

| Folder | Operation | Size |
|---|---|---|
| `3-ger/` | **GER**, a rank-1 update: `A ← A + α·x·yᵀ` | A is m × n (default 4000 × 2000), x has m entries, y has n |
| `4-gemm/` | **Batched GEMM**: `C_i = A_i · B_i` for i = 1 … batch | many small n × n matrices, n ≤ 32 (default n = 16, batch = 1000) |

All matrices are single precision (`float`) and **column-major**: entry (i, j) of an m-row matrix sits at position `j·m + i` in memory. The starter code already contains the CPU references, the error checks and the cuBLAS call for GER. Our job was every `TODO`: both kernels, the GER launch configuration, and for GEMM the memory transfers, the timing and the cuBLAS reference. The deliverable is the URL of a GitHub repository with both programs (slide 33), which is this repository.

---

## 2. GPU ideas you need

### Thousands of small workers

A CPU has a few powerful cores; a GPU has thousands of simple ones. You don't write a loop over the data. You write one function, the **kernel**, that handles *one* piece of the data, and the GPU runs it in thousands of **threads** at once.

```cpp
__global__ void kernel(...) { /* the work of ONE thread */ }
kernel<<<grid, block>>>(...);   // launch grid × block threads
```

### Threads, blocks, grids and warps

- Threads are grouped into **blocks** (up to 1024 threads). Threads in one block can share fast memory and wait for each other with `__syncthreads()`.
- Blocks form a **grid**. Blocks run independently, in any order.
- Each thread finds its piece of the work from its coordinates: `blockIdx` (which block), `threadIdx` (which thread inside the block) and `blockDim` (the block's size). Both can be 1-D, 2-D or 3-D.
- The hardware runs threads in groups of 32 called **warps**. The 32 threads of a warp execute the same instruction at the same time.

### Memory: where the time goes

| Memory | Size | Speed | Who sees it |
|---|---|---|---|
| Registers | a few per thread | fastest | one thread |
| Shared memory | tens of KB per block | very fast | the threads of one block |
| Global memory | GBs | slow (hundreds of cycles), high bandwidth | every thread, and the CPU through `cudaMemcpy` |

The most important rule for global memory is **coalescing**. When the 32 threads of a warp read 32 *consecutive* addresses, the hardware serves them in one or two wide transactions. When they read scattered addresses, it needs up to 32 separate ones, which can be many times slower.

### Is my kernel limited by memory or by arithmetic?

Count the **arithmetic intensity**: floating-point operations per byte moved from global memory. A T4 GPU does about 8,100 GFLOP/s in FP32 and moves about 320 GB/s, so it needs about 25 flops per byte to keep its arithmetic units busy. A kernel with lower intensity is **memory-bound**: its speed is set by the bandwidth, and the best you can do is move each byte only once and in a coalesced way. This is the same *roofline model* as in Week 3, Chapter 7.

---

## 3. Assignment 1: GER (rank-1 update)

### What it computes

`A(i, j) ← A(i, j) + α · x(i) · y(j)` for every i and j. Every element is independent of the others, so this is the ideal GPU job: **one thread per element**.

### The kernel

```cpp
const int i = blockIdx.x * blockDim.x + threadIdx.x;   // row
const int j = blockIdx.y * blockDim.y + threadIdx.y;   // column
if (i < m && j < n) {
    A[(size_t)j * m + i] += alpha * x[i] * y[j];
}
```

Line by line:

1. **Global coordinates.** `blockIdx.x * blockDim.x + threadIdx.x` turns "thread 5 of block 3" into a global row number (3 · 32 + 5 = 101). The same in y gives the column.
2. **The guard `if (i < m && j < n)`.** The grid is rounded up to whole blocks, so some threads fall outside the matrix. Without the guard they would write past the end of A.
3. **Why x is the row.** Consecutive values of `threadIdx.x` are consecutive threads in a warp. Mapping them to consecutive rows i means they touch `A[j·m + i], A[j·m + i + 1], …`, consecutive addresses in a column-major matrix: the accesses are **coalesced**. Swapping i and j would make each thread jump m floats from its neighbour.
4. **`(size_t)`.** `j * m` can exceed 2³¹ for big matrices; casting first avoids integer overflow.

### The launch configuration

```cpp
dim3 block(32, 8, 1);                                   // 256 threads: one warp wide, 8 columns tall
dim3 grid((m + block.x - 1) / block.x,                  // ceil(m / 32) blocks down the rows
          (n + block.y - 1) / block.y, 1);              // ceil(n / 8) blocks across the columns
```

- `(m + 31) / 32` is integer **ceiling division**, so the grid covers every row even when m is not a multiple of 32.
- 32 in x makes each warp cover 32 consecutive rows of one column (coalescing). 256 threads per block is a common choice: enough to hide memory latency, small enough that several blocks fit on each multiprocessor.

### How fast can it be?

Each element of A is read once and written once (8 bytes) for 2 flops (a multiply and an add, ignoring the tiny vectors x and y), so the intensity is 2 / 8 = 0.25 flop per byte, a hundred times below the T4's ridge point. GER is strongly **memory-bound**. For 4000 × 2000, A is 32 MB, so the kernel moves 64 MB; at about 320 GB/s that is at least 0.2 ms. cuBLAS cannot beat that limit either, which is why a correct, coalesced one-thread-per-element kernel should land close to `cublasSger`.

---

## 4. Assignment 2: batched GEMM

### What it computes

For each of `batch` matrices, `C_i = A_i · B_i` with `C(r, c) = Σ_k A(r, k) · B(k, c)`. The matrices are tiny (n ≤ 32) and stored back to back: matrix b starts at offset `b · n²`.

Small matrices are a problem for ordinary GEMM routines: one 16 × 16 product is far too little work to fill a GPU. The answer is to compute **many products in one launch**.

### Our design: one block per matrix

```cpp
__shared__ float sA[32 * 32];
__shared__ float sB[32 * 32];

const int b   = blockIdx.x;                 // which matrix
const int row = threadIdx.x, col = threadIdx.y;
const size_t base = (size_t)b * n * n;      // where matrix b starts
const int idx = col * n + row;              // column-major position inside it

sA[idx] = A[base + idx];                    // 1. each thread copies one element of A_b and B_b
sB[idx] = B[base + idx];
__syncthreads();                            // 2. wait until both matrices are complete

float sum = 0.0f;
for (int k = 0; k < n; ++k)                 // 3. dot product of row `row` of A and column `col` of B
    sum += sA[k * n + row] * sB[col * n + k];
C[base + idx] = sum;                        // 4. one coalesced store
```

Launched with `dim3 block(n, n, 1)` and `dim3 grid(batch, 1, 1)`.

Why each choice:

- **One block per matrix.** The batch gives plenty of independent work (1000 blocks), and each block is self-contained, so no synchronisation is needed between blocks.
- **One thread per output element.** n × n ≤ 32 × 32 = 1024, which is exactly the maximum block size, so a whole matrix always fits in one block.
- **Shared memory.** Every element of A_b is used by n different threads (all the columns of C) and every element of B_b by n threads (all the rows). Reading them from global memory n times would multiply the traffic by n. Loading each matrix *once* into shared memory (4 KB each at n = 32) and reusing it from there removes that.
- **`__syncthreads()`.** Thread (r, c) needs elements that *other* threads loaded. Without the barrier it could read `sA` before its neighbour has written it, and get garbage. Every thread of the block must reach the barrier, which is why the `if (b >= batch_size) return;` exit is taken by the whole block together, before it.
- **Coalesced loads and stores.** `idx = col·n + row` with `row = threadIdx.x` means consecutive threads touch consecutive addresses.
- **Same summation order as the CPU.** Floating-point addition is not associative, so summing over k in the same order as the CPU reference keeps the two results almost bit-for-bit equal.

### The cuBLAS reference

```cpp
cublasSgemmStridedBatched(handle, CUBLAS_OP_N, CUBLAS_OP_N,
                          n, n, n, &alpha,
                          d_A, n, stride,        // lda = n, stride = n*n between matrices
                          d_B, n, stride,
                          &beta, d_C, n, stride, batch_size);
```

`alpha = 1, beta = 0` gives `C = A·B`. The **leading dimension** `n` is the distance between columns (column-major), and the **stride** `n²` is the distance between consecutive matrices. cuBLAS is column-major, like our data, so no transposes are needed.

### How fast can it be?

Each product does 2n³ flops and must move 3n² floats (read A and B, write C) of 4 bytes, so the intensity is 2n³ / 12n² = **n/6 flop per byte**: 2.7 at n = 16 and 5.3 at n = 32. That is still below the T4's ridge point, so batched GEMM of tiny matrices is also memory-bound. Moving each matrix exactly once, as our shared-memory design does, is what matters most.

---

## 5. Timing and checking

### Timing with CUDA events

A kernel launch returns immediately and the GPU runs in the background, so a CPU timer around the launch would measure almost nothing. CUDA **events** are timestamps recorded *on the GPU*:

```cpp
cudaEventRecord(start);
for (int r = 0; r < repeats; ++r) batch_gemm_kernel<<<grid, block>>>(...);
cudaEventRecord(stop);
cudaEventSynchronize(stop);                 // wait until the GPU reaches `stop`
cudaEventElapsedTime(&ms, start, stop);     // milliseconds between the two events
```

Two good habits are built in: one **warm-up** launch before timing (the first launch pays one-off start-up costs), and the **average over 100 repeats**, because one tiny kernel is too short to time accurately.

### Checking correctness

Both programs copy the result back with `cudaMemcpy(..., cudaMemcpyDeviceToHost)` and compare it with the CPU reference using a relative error norm. The test passes if the error is at most `1e-6`, close to FP32's precision (about 1.2 · 10⁻⁷). The same check runs on the cuBLAS result.

### Cleaning up

Every `cudaMalloc` has a matching `cudaFree`, every event a `cudaEventDestroy`, and the cuBLAS handle a `cublasDestroy`. A long-running program that forgets these slowly runs out of GPU memory.

---

## 6. Results

**What was checked before the GPU run:** both programs compile with no warnings for the T4 (sm_75) and the A100 (sm_80), using clang 18 with NVIDIA's `ptxas` 12.9, and link against cuBLAS. The GEMM kernel uses 22 registers and 8 KB of shared memory per block, with no register spills.

**What was measured:** on Dec 20, 2026 both programs ran on a Tesla T4 GPU in Google Colab (compute capability 7.5, CUDA 13.0), using the [Colab notebook](https://colab.research.google.com/github/98-Anas/AKT26-LineShine/blob/main/week4-cuda-kernels/run_on_colab.ipynb). Every run printed `TEST PASS`: our results agree with the CPU reference to a relative error of about 10⁻⁸, the same as cuBLAS. The full output is in [results_colab_t4.md](../week4-cuda-kernels/results_colab_t4.md).

### GER

| Size | Ours (µs) | cuBLAS (µs) | Ours, GFLOP/s | Speed-up |
|---|---|---|---|---|
| 4000 × 2000 | 272.2 | 303.6 | 58.8 | 1.12× |
| 8000 × 8000 | 2253.1 | 2288.2 | 56.8 | 1.02× |

**Reading it.** At 4000 × 2000, A holds 8 million floats (32 MB). Reading and writing it once moves 64 MB, and 64 MB ÷ 272 µs ≈ **235 GB/s**, about three quarters of the T4's 320 GB/s peak bandwidth. At 8000 × 8000 it is 512 MB in 2253 µs, ≈ 227 GB/s. The GFLOP/s barely change with size and both versions are within about 10% of each other, exactly what section 3 predicted for a memory-bound kernel: once every byte moves once and the accesses are coalesced, there is nothing left for cuBLAS to win.

### Batched GEMM

| n | batch | Ours (µs) | cuBLAS (µs) | Ours, GFLOP/s | cuBLAS, GFLOP/s | Speed-up |
|---|---|---|---|---|---|---|
| 8 | 1000 | 9.3 | 36.1 | 110.1 | 28.3 | 3.89× |
| 16 | 1000 | 23.0 | 49.0 | 356.3 | 167.2 | 2.13× |
| 32 | 1000 | 194.8 | 153.4 | 336.4 | 427.3 | 0.79× |
| 32 | 10000 | 1386.2 | 998.2 | 472.8 | 656.6 | 0.72× |

**Reading it.**

- **Small matrices (n = 8, 16): ours is 2–4× faster.** One block per matrix with one thread per output keeps every thread busy and every load coalesced. cuBLAS's batched routine is written for every size and shape; for 8 × 8 matrices its fixed costs dominate.
- **n = 32: cuBLAS is about 1.3–1.4× faster.** This is where the prediction in section 4 was too simple. With 10,000 matrices our kernel moves 3 · 32² · 4 bytes × 10,000 ≈ 123 MB in 1386 µs, only **about 89 GB/s**, far below the 320 GB/s limit, so memory bandwidth is *not* what limits it. The time goes into the inner loop: every multiply-add reads two values from shared memory, and a 32 × 32 block has 1024 threads, the most an SM can hold at once, so the hardware has few other warps to switch to while it waits. cuBLAS's kernel uses **register tiling**: each thread computes a small block of outputs and keeps the values it reuses in registers, so it needs far fewer shared-memory reads per multiply-add.
- **The lesson:** the roofline gives an upper bound, not a prediction. A kernel can sit well below *both* roofs when something inside the SM, here shared-memory traffic and occupancy, is the real limit. The next step for our kernel would be register tiling, with each thread computing 2 × 2 or 4 × 4 outputs.

---

## 7. Common mistakes

| Mistake | What happens | How our code avoids it |
|---|---|---|
| No bounds guard | threads past the edge write outside the matrix: wrong results or a crash | `if (i < m && j < n)` |
| Grid size `m / 32` instead of `(m + 31) / 32` | the last rows are never updated when m is not a multiple of 32 | ceiling division |
| Mapping `threadIdx.x` to columns in a column-major matrix | uncoalesced accesses, several times slower | `threadIdx.x` → row |
| Missing `__syncthreads()` after loading shared memory | threads read values that are not written yet: random wrong results | barrier after both loads |
| `__syncthreads()` inside a branch that only some threads take | the block hangs | the early exit is taken by the whole block |
| Timing with a CPU clock and no synchronisation | measures the launch, not the kernel | CUDA events + `cudaEventSynchronize` |
| Compiling for the wrong architecture | "no kernel image is available" at run time | `make sm=75` on a T4; the Colab notebook detects the right value |
| `int` overflow in `j * m` | wrong addresses for large matrices | cast to `size_t` first |

---

## 8. Check yourself

<details><summary>1. Why is <code>threadIdx.x</code> mapped to the row index i, not the column j?</summary>

Because A is column-major. Consecutive rows of one column are consecutive in memory, and consecutive `threadIdx.x` values form a warp, so the warp reads 32 neighbouring floats in one coalesced transaction.
</details>

<details><summary>2. With m = 4000 and 32-thread-wide blocks, how many blocks are there along x, and how many threads do nothing?</summary>

ceil(4000 / 32) = 125 blocks. 125 × 32 = 4000, so none; with m = 4001 there would be 126 blocks and 31 idle threads in the last one.
</details>

<details><summary>3. Why does the batched GEMM use shared memory but GER does not?</summary>

In GEMM each input element is used by n threads, so loading it once into shared memory saves n − 1 global reads. In GER each element of A is used by exactly one thread, so there is nothing to reuse.
</details>

<details><summary>4. GER runs at about 235 GB/s on a T4, but batched GEMM at n = 32 only moves about 89 GB/s. Which one would benefit from faster arithmetic, and why?</summary>

Neither would gain from faster arithmetic as such. GER is already close to the memory limit, so only moving fewer bytes could help. The n = 32 GEMM is far below both the memory and the compute limits, so something inside the SM limits it (shared-memory reads per multiply-add and low occupancy); register tiling, where each thread computes several outputs, is the fix.
</details>

<details><summary>5. What would go wrong if one thread skipped the <code>__syncthreads()</code>?</summary>

The behaviour is undefined: the other threads of the block can wait at the barrier forever, so the kernel hangs or gives wrong results. Every thread of a block must reach every `__syncthreads()`.
</details>

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **Kernel** | A function marked `__global__` that runs on the GPU in many threads at once |
| **Thread / block / grid** | One worker; a group of up to 1024 workers that can share memory and synchronise; all the blocks of one launch |
| **Warp** | 32 threads that execute the same instruction together |
| **Coalescing** | Neighbouring threads reading neighbouring addresses, served in a few wide memory transactions |
| **Shared memory** | Fast on-chip memory shared by the threads of one block |
| **`__syncthreads()`** | A barrier: no thread of the block continues until all have reached it |
| **Column-major** | Storage order where each column is contiguous; entry (i, j) of an m-row matrix is at `j·m + i` |
| **Leading dimension (lda)** | The distance in memory between the starts of two columns |
| **GER** | BLAS name for the rank-1 update `A ← A + α·x·yᵀ` |
| **GEMM** | BLAS name for general matrix multiplication `C ← α·A·B + β·C` |
| **Batched GEMM** | Many independent small GEMMs computed in one call |
| **Arithmetic intensity** | Flops per byte moved from memory; low values mean memory-bound |
| **CUDA event** | A timestamp recorded on the GPU, used to time kernels |
| **cuBLAS** | NVIDIA's tuned BLAS library for its GPUs |

---

## 10. Further reading

- NVIDIA, [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/): the official reference for kernels, the thread hierarchy and the memory spaces.
- NVIDIA, [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/): coalescing, shared memory and how to measure performance.
- NVIDIA, [cuBLAS documentation](https://docs.nvidia.com/cuda/cublas/): `cublasSger`, `cublasSgemmStridedBatched` and the column-major convention.
- Williams, Waterman and Patterson, [Roofline: an insightful visual performance model](https://doi.org/10.1145/1498765.1498785), *Communications of the ACM*, 2009: the model behind the memory-bound / compute-bound reasoning above.
