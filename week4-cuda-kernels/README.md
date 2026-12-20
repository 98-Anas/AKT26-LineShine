# Week 4 · CUDA: From Zero to Hero

Two CUDA C++ assignments from Session 4 (*A Brief Introduction to GPU Kernel Development using CUDA C++*, Ahmad Abdelfattah):

| Folder | Assignment | What it computes |
|---|---|---|
| [`3-ger/`](3-ger/) | Assignment 1 · rank-1 update (GER) | `A = A + α·x·yᵀ`, A is m × n, column-major |
| [`4-gemm/`](4-gemm/) | Assignment 2 · batched GEMM | `C_i = A_i · B_i` for a batch of small n × n matrices (n ≤ 32), column-major, stored back to back |

Each program checks our kernel against a CPU reference and against cuBLAS (`cublasSger` and `cublasSgemmStridedBatched`), prints the time and GFLOP/s of both, and ends with `TEST PASS` when the error is within `1e-6`.

**Due:** Oct 30 2026, 23:59 Anywhere on Earth · **Submission:** the URL of a GitHub repository with both assignments (slide 33).

## Official requirements and where they are met

The starter code is the organisers' public repository [abdelfattah83/akt26_gpu_dev](https://github.com/abdelfattah83/akt26_gpu_dev) (commit `7110cb1`). Its rules: keep the folder names, keep `main` where it is, and fill in every `TODO`.

| Requirement | Where |
|---|---|
| GER: write `ger_kernel` | [`3-ger/ger.cu`](3-ger/ger.cu): one thread per element of A |
| GER: replace the default launch configuration | [`3-ger/ger.cu`](3-ger/ger.cu): `block(32, 8)`, grid rounded up over m and n |
| GEMM: write `batch_gemm_kernel` | [`4-gemm/gemm.cu`](4-gemm/gemm.cu): one block per matrix, inputs staged in shared memory |
| GEMM: allocate GPU memory and copy A, B to the GPU | `cudaMalloc` × 3, `cudaMemcpy` host → device |
| GEMM: time the kernel with CUDA events, with a warm-up run | `cudaEventRecord` around 100 repeats, `cudaEventElapsedTime` |
| GEMM: copy the result back for the error check | `cudaMemcpy` device → host into `h_custom` |
| GEMM: cuBLAS reference with `cublasSgemmStridedBatched`, leading dimension `n` | handle, warm-up, timed loop, result into `h_cublas` |
| GEMM: clean up | events, cuBLAS handle and the three buffers are released |
| Folder names and `main` unchanged | `3-ger/`, `4-gemm/`, makefiles untouched |

## How the kernels work

**GER.** Each thread updates one element `A(i, j)`. `threadIdx.x` runs down a column, so the 32 threads of a warp read and write 32 consecutive floats (A is column-major): every access is coalesced. Each element is read and written once, so the kernel is limited by memory bandwidth, like `cublasSger`.

**Batched GEMM.** One thread block per matrix and one thread per output element (`n × n` ≤ 1024 threads). Because n ≤ 32, the whole `A_i` and `B_i` fit in shared memory (2 × 4 KB). Each block loads them once with coalesced reads, synchronises, then every thread computes its dot product from shared memory. The sum runs over k in the same order as the CPU reference.

## How to run

**Easiest:** [open the Colab notebook](https://colab.research.google.com/github/98-Anas/AKT26-LineShine/blob/main/week4-cuda-kernels/run_on_colab.ipynb), choose **Runtime → Change runtime type → T4 GPU** and run all cells. It clones this repository, compiles both programs for the GPU it gets and runs them. The notebook is [run_on_colab.ipynb](run_on_colab.ipynb).

**On your own machine:**

You need an NVIDIA GPU with the CUDA toolkit (`nvcc` and cuBLAS). Google Colab with a T4 GPU works.

```bash
cd week4-cuda-kernels/3-ger
make            # Ampere (sm_80) by default; on a Colab T4 use: make sm=75
./ger           # defaults: m=4000 n=2000, 100 repeats; or ./ger M N REPEATS

cd ../4-gemm
make            # or: make sm=75
./gemm          # defaults: n=16, batch=1000; or ./gemm N BATCH  (N from 1 to 32)
```


## What was checked

- Both programs compile with no warnings. The GPU code was compiled for sm_75 (T4) and sm_80 (A100) with clang 18 and NVIDIA's `ptxas` 12.9, and the host code was compiled and linked against cuBLAS. The GEMM kernel uses 22 registers and 8 KB of shared memory per block, with no register spills.
- **Run on a GPU:** on Dec 20, 2026 both programs ran with the [Colab notebook](https://colab.research.google.com/github/98-Anas/AKT26-LineShine/blob/main/week4-cuda-kernels/run_on_colab.ipynb) on a Tesla T4 (compute capability 7.5, CUDA 13.0, built with `make sm=75`). **Every run printed `TEST PASS`.** The full output is in [results_colab_t4.md](results_colab_t4.md).

## Results

Tesla T4 on Google Colab, FP32, column-major, average of 100 repeats after a warm-up. Speed-up = cuBLAS time ÷ our time, so above 1 means our kernel is faster.

| Program | Our time (µs) | Our GFLOP/s | cuBLAS time (µs) | cuBLAS GFLOP/s | Speed-up | Result |
|---|---|---|---|---|---|---|
| `./ger` (4000 × 2000) | 272.2 | 58.8 | 303.6 | 52.7 | 1.12× | TEST PASS |
| `./ger 8000 8000` | 2253.1 | 56.8 | 2288.2 | 55.9 | 1.02× | TEST PASS |
| `./gemm 8 1000` | 9.3 | 110.1 | 36.1 | 28.3 | 3.89× | TEST PASS |
| `./gemm 16 1000` | 23.0 | 356.3 | 49.0 | 167.2 | 2.13× | TEST PASS |
| `./gemm 32 1000` | 194.8 | 336.4 | 153.4 | 427.3 | 0.79× | TEST PASS |
| `./gemm 32 10000` | 1386.2 | 472.8 | 998.2 | 656.6 | 0.72× | TEST PASS |

**How to read it:**

- **GER is memory-bound, and both versions sit near the memory limit.** At 4000 × 2000 our kernel moves 64 MB (A read and written once) in 272 µs, about 235 GB/s, roughly three quarters of the T4's 320 GB/s. cuBLAS can't move bytes faster, so the two stay within about 10% of each other.
- **Batched GEMM: our kernel wins for small matrices, cuBLAS for n = 32.** At n = 8 and 16, one block per matrix keeps every thread busy with almost no overhead, while cuBLAS's general-purpose batched kernel wastes work on such tiny matrices. At n = 32 the matrices are big enough for cuBLAS's tuned kernel to pay off: each of its threads computes several outputs from values held in registers, while each of ours computes one output and reads two shared-memory values per multiply-add. Our n = 32 kernel moves only about 89 GB/s, far below the memory limit, so its time goes into those shared-memory reads, not into memory traffic.
- The full explanation, with the bandwidth arithmetic, is in the [study guide](../docs/assignment-4.md#6-results).

## Study guide

[docs/assignment-4.md](../docs/assignment-4.md) explains the GPU ideas behind both kernels (threads, warps, coalescing, shared memory, CUDA events), every design choice in our code, the expected performance, common mistakes and self-check questions.

## Course material

See [Session 4 in the links index](../docs/sessions-and-links.md#session-4--gpu-programming-with-cuda) for the recording and slides.
