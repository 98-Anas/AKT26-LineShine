# Week 3: The Cholesky Speed Run (Julia)

| | |
|---|---|
| **Course** | HPC Track, Session 3: HPC & linear algebra |
| **Due** | Sun, Oct 25 2026, 2:59 PM Cairo time (Oct 24, 11:59 PM Anywhere-on-Earth) |
| **Points** | 100 + 10 bonus (42 checked automatically, 58 read by the instructor) |
| **Our notebook** | [week3-cholesky-julia/L2_Cholesky_Performance_Julia_Notebook_LineShine.ipynb](../week3-cholesky-julia/L2_Cholesky_Performance_Julia_Notebook_LineShine.ipynb) |
| **Results files** | [results_team1065.json](../week3-cholesky-julia/results_team1065.json) · [bench_team1065.csv](../week3-cholesky-julia/bench_team1065.csv) |
| **Session material** | [Session 3 in the links index](sessions-and-links.md#session-3--hpc--linear-algebra) |

**Contents:** [1. The task](#1-the-task) · [2. The mathematics in brief](#2-the-mathematics-in-brief) · [3. Our solution, chapter by chapter](#3-our-solution-chapter-by-chapter) · [4. Results](#4-results) · [5. How to study this assignment](#5-how-to-study-this-assignment) · [6. Common mistakes](#6-common-mistakes) · [7. Check yourself](#7-check-yourself) · [8. Glossary](#8-glossary) · [9. Further reading](#9-further-reading)

---

## 1. The task

### The scenario

The agency's virtual PM2.5 sensor from Weeks 1 and 2 is being upgraded to a Gaussian-process (kriging) estimator. Every hour it solves a linear system **K α = y**, where K is a dense, **symmetric positive definite** (SPD) matrix whose size N grows into the thousands. An intern's prototype solves it with three nested loops: correct, but far too slow. The team gets one week to make it fast **without ever breaking correctness**.

### How the notebook is organised

| Part | What it is |
|---|---|
| **Chapter 0 · Baseline** (provided) | Builds a random SPD matrix A, a known solution x_true and b = A·x_true, solves with the nested-loop Cholesky and checks the backward error |
| **Chapters 1–8** (ours) | One optimisation technique per chapter, each ending with a *plot twist* that motivates the next |
| **Bonus** (ours) | Recursive, cache-oblivious Cholesky |
| **Export** (provided) | Writes `results_team1065.json` and `bench_team1065.csv` for the grader |

### Points and grading contract

| # | Chapter | Points | Must exist (exact names) |
|---|---|---|---|
| 1 | Sequential vs parallel | 12 | `cholesky_threads!(A; ntasks)` |
| 2 | Coarse vs fine-grained tasks | 14 | `tile_potrf!`, `tile_trsm!`, `tile_update!`, `cholesky_tiled!(A, nb; parallel)`, `BEST_NB` |
| 3 | Precision | 14 | `solve_mixed_ir(A, b; maxiter, tol, factor!)` → `(x, iters, history)` |
| 4 | Data movement | 12 | `cholesky_left!(A)` |
| 5 | Vendor libraries | 10 | `cholesky_lapack!(A)`, `cholesky_tiled_blas!(A, nb; parallel)` |
| 6 | Benchmarking | 12 | `BENCH`, `IMPLS` |
| 7 | Roofline model | 14 | `stream_triad_bw()`, `PEAK_BW`, `PEAK_GFLOPS`, `PEAK_GFLOPS_THEORY`, `ARITH_INTENSITY`, `BOUND` |
| 8 | Report card | 12 | `ANSWERS["T8_*"]` |
| ★ | HPC bonus | +10 | `record!("BONUS_…")`, `ANSWERS["BONUS"]` |

The rules: write code only in `# TODO` cells, keep every name in the contract, factor **in place** and `return A`, put written answers in `ANSWERS` and numbers in `record!`, and make the notebook pass **Restart & Run All**. The grader re-runs the notebook and then calls the functions on its own matrices (other sizes, seeds and element types), so they must work for any N, not only multiples of the tile size.

---

## 2. The mathematics in brief

### Cholesky factorization

Every SPD matrix can be written as **A = L·Lᵀ**, with L lower triangular and a positive diagonal. Solving A·x = b then takes two cheap triangular solves: L·y = b (forward substitution), then Lᵀ·x = y (backward substitution). The factorization costs about **n³/3** floating-point operations (flops); each triangular solve costs about n². For N = 4096 that is about 23 billion flops for the factorization against 33 million for the two solves, so all the effort goes into the factorization.

Writing out A = L·Lᵀ entry by entry gives the formulas the baseline uses:

L_jj = √(A_jj − Σ_{k<j} L_jk²)  and  L_ij = (A_ij − Σ_{k<j} L_ik L_jk) / L_jj  for i > j.

If the number under the square root is not positive, A is not positive definite and the factorization stops with a `PosDefException`.

### How do we know a fast answer is still right? The backward error

Floating-point arithmetic rounds every operation, so x̂ is never exactly x. The notebook's acceptance test is the **normwise backward error**

η = ‖b − A·x̂‖∞ / (‖A‖∞·‖x̂‖∞ + ‖b‖∞),

which measures how much A and b would have to change for x̂ to be an exact solution. Cholesky is *backward stable*: η is a small multiple of the unit round-off ε (about 1.1·10⁻¹⁶ in Float64, 6·10⁻⁸ in Float32) whatever the matrix. Every implementation must pass **η ≤ 10·N·ε**.

The **forward error** ‖x̂ − x_true‖ / ‖x_true‖ can be larger: it is bounded by roughly κ(A)·η, where κ(A) is the condition number.

### Measuring speed

- **GFlop/s** = (n³/3) / time / 10⁹: the rate of useful arithmetic.
- **Speed-up** S_p = T₁ / T_p and **efficiency** E_p = S_p / p for p workers.
- **Amdahl's law**: if a fraction f of the work is serial, S_p = 1 / (f + (1 − f)/p), so the speed-up can never exceed 1/f.

---

## 3. Our solution, chapter by chapter

### Chapter 1 · Sequential vs parallel

**Idea.** The baseline computes L row by row, and every row needs all the rows before it: there is nothing to run in parallel. The **right-looking** form reorders the same arithmetic: for each column j, (1) take the square root of the diagonal, (2) divide the column below it by that value, (3) subtract the outer product of column j from the whole *trailing* matrix. After step 2, the updates of the trailing columns k > j are independent, so they can go to different threads.

**Our code** (`cholesky_threads!`):

```julia
@sync for t in 1:nt                                  # nt = min(ntasks, n − j) tasks
    Threads.@spawn _trailing_update!(A, j, j + t, nt, n)
end
# inside _trailing_update!: for k in j+t : nt : n,  A[k:n, k] -= A[k:n, j] * A[k, j]
```

- **Cyclic distribution** (`k in j+t:nt:n`): column k costs n − k + 1 updates, so giving each thread every nt-th column balances the work; contiguous blocks would give the first thread far more.
- **`@sync`** waits for every task before the next column: column j+1 needs the finished update.
- **`ntasks = 1`** runs the same update without any task, which is the sequential reference T₁, and `min(ntasks, n − j)` keeps it correct when there are more tasks than columns (the n = 31, ntasks = 64 check).
- The inner loop runs **down a column** with `@inbounds @simd`, the memory-friendly order explained in Chapter 4.

**Experiment.** We time p = 1, 2, 4, … threads, compute S_p and E_p, and fit Amdahl's law by least squares on 1/S_p − 1/p = f·(1 − 1/p).

### Chapter 2 · Coarse- vs fine-grained tasks

**Idea.** Chapter 1 synchronises after *every* column, so each task does very little work between barriers. **Tiling** groups the matrix into nb × nb tiles and makes one task per *tile operation*:

| Step | Operation | Tiles | Parallel |
|---|---|---|---|
| POTRF | factor the diagonal tile: A_kk = L_kk·L_kkᵀ | k | no |
| TRSM | A_ik ← A_ik·L_kk⁻ᵀ | i > k | one task per tile |
| SYRK / GEMM | A_ij ← A_ij − A_ik·A_jkᵀ | k < j ≤ i | one task per tile |

**Our code.** The three kernels are plain loops on `view`s (no copies):

- `tile_potrf!` is the left-looking factorization of Chapter 4 applied to one tile.
- `tile_trsm!` solves X·Lᵀ = B column by column: X[:, j] = (B[:, j] − Σ_{k<j} X[:, k]·L[j, k]) / L[j, j].
- `tile_update!` computes C −= P·Qᵀ; on a diagonal tile (`lower = true`) it skips the strict upper triangle, which halves the work and is exactly SYRK.
- `cholesky_tiled!` clamps nb to n (so nb > n gives one tile) and uses `tile(i, nb, n)`, whose last range is shorter when nb doesn't divide n, so ragged tiles work.

**Experiment.** For each nb we record the time, the number of tasks p(p−1)/2 + (p−1)p(p+1)/6 and the flops per task, then pick `BEST_NB` at the minimum. The curve is U-shaped: tiny tiles drown in scheduling overhead, huge tiles leave threads idle.

### Chapter 3 · Precision

**Idea.** All our kernels are generic in the element type T, so the same code runs in Float32. Half the bytes per number means half the memory traffic and twice the SIMD lanes, at the cost of about 8 decimal digits.

**Our code.** We time the best tiled factorization in Float64 and Float32 and report both errors; an optional run shows that Float16 is *slower*, because most CPUs have no Float16 arithmetic and convert every value.

**Mixed-precision iterative refinement** (`solve_mixed_ir`) keeps the speed and recovers the digits:

```julia
F = factor!(Float32.(A))                       # O(n³), fast low precision
x = Float64.(chol_solve!(F, Float32.(b)))
repeat:  r = b − A*x                           # O(n²), in Float64
         x += chol_solve!(F, Float32.(r))      # O(n²), reuses the factor
until backward_error ≤ tol, maxiter steps, or no more progress
```

The residual is computed in Float64, so each step removes most of the error the Float32 solve made; the loop also stops when the error stops shrinking, because then Float64 round-off has been reached.

### Chapter 4 · Reducing data movement

**Idea.** Julia stores matrices **column by column**. The baseline's inner loop `A[i,k]·A[j,k]` runs along rows, jumping n·8 bytes at every step, so almost every access misses the cache. The **left-looking ("jki")** order makes the innermost loop run down a column:

```julia
for j in 1:n
    for k in 1:j-1                     # pull every earlier column into column j
        ajk = A[j, k]
        @simd for i in j:n             # stride 1: one cache line = 8 useful Float64
            A[i, j] -= A[i, k] * ajk
        end
    end
    A[j, j] = sqrt(A[j, j]);  A[j+1:n, j] ./= A[j, j]   # (written as a loop in the notebook)
end
```

`@inbounds` removes bounds checks, `@simd` lets the compiler use vector instructions, and nothing is allocated (the check allows at most 256 bytes). We also measure allocations for every version, build a simple traffic model (bytes moved ÷ time) and compute the tile size whose three tiles fit in the L2 cache.

### Chapter 5 · Vendor-optimized libraries

**Idea.** LAPACK's `potrf` is a blocked Cholesky built on BLAS-3 kernels that vendors tune for each CPU.

**Our code.**

- `cholesky_lapack!` calls `LAPACK.potrf!('L', A)` and turns a positive `info` into a `PosDefException`.
- `cholesky_tiled_blas!` keeps our Chapter 2 scheduler but uses `potrf!`, `trsm!`, `syrk!` and `gemm!` inside the tiles.
- **Oversubscription:** if 4 Julia tasks each call a BLAS that also starts 4 threads, 16 threads fight for 4 cores. We set `BLAS.set_num_threads(1)` for the parallel part and restore the previous count in `try … finally`, so it is restored even after an error. A `single_blas = false` switch keeps BLAS multi-threaded, only so that the experiment can measure the slowdown.

**Experiment.** We compare all versions at N, as a percentage of LAPACK's GFlop/s, and sweep nb for the BLAS tiles (larger tiles suit BLAS-3 better).

### Chapter 6 · Benchmarking

**Idea.** One timing at one size is an anecdote. A fair benchmark warms up, repeats and keeps the minimum, fixes thread counts, validates every result and sweeps the size.

**Our code** pushes one `measure(...)` row per implementation, size and precision into `BENCH` (the naive version only up to `NAIVE_MAX_N`), plots Time and GFlop/s against N on log-log axes with an N³ reference line, and fits the exponent s in t ∝ N^s on the three largest sizes. A value near 3 means the run follows the n³ cost; a smaller value means overheads still dominate at those sizes.

### Chapter 7 · The roofline model

**Idea.** A kernel with arithmetic intensity I (flops per byte from memory) can reach at most **min(peak, I × bandwidth)**.

**Our code.**

- `stream_triad_bw` runs a = b + s·c on three 128 MB vectors with `Threads.@threads` (first touch in parallel, a warm-up, best of 5) and counts 24 bytes per element.
- `PEAK_GFLOPS` is the rate of a large multi-threaded `BLAS.gemm!` (2n³ flops).
- `PEAK_GFLOPS_THEORY` = cores × GHz × SIMD lanes × 2 (FMA) × FMA units, read from `/proc/cpuinfo`.
- Intensities: 2 flops per 16 bytes for naive and right-looking (0.125), per 8 bytes for left-looking (0.25), and nb/12 for a tile GEMM (2nb³ flops on 3nb² numbers of 8 bytes).
- `BOUND[name]` is "memory" when I × bandwidth < peak, which is exactly the rule the CHECK cell tests.

### Chapter 8 · Report card

The answers are built from the recorded numbers, so every figure in the text matches the exported JSON. The filled report card is in the notebook, right above the Chapter 8 code cell.

### Bonus · Recursive Cholesky

Split A into [A11 0; A21 A22], factor A11, solve A21 ← A21·L11⁻ᵀ, update A22 ← A22 − A21·A21ᵀ, factor A22, and recurse until a block is small. The recursion adapts to every cache level without choosing a tile size ("cache-oblivious"). We wrote it twice, with our own loop kernels and with BLAS kernels, checked both in Float64 and Float32, and timed them against left-looking, tiled and LAPACK.

---

## 4. Results

The final run executed the whole notebook with `QUICK = false` on a GitHub Actions virtual machine: an AMD EPYC 9V45 with 4 logical cores (2 physical), Julia 1.11.9 with 4 threads and OpenBLAS with 2 threads. **All 38 checks passed, for 42 of the 42 automatic points.** Every number below is copied from [results_team1065.json](../week3-cholesky-julia/results_team1065.json) and [bench_team1065.csv](../week3-cholesky-julia/bench_team1065.csv); the filled report card is in the notebook.

### The speed-up story at N = 1024 (Float64)

| Step | Implementation | Time (s) | GFlop/s | vs baseline |
|---|---|---|---|---|
| Chapter 0 | naive, row by row | 1.143 | 0.31 | 1× |
| Chapter 4 | left-looking, column order, no allocations | 0.0231 | 15.5 | 49× |
| Chapter 1 | right-looking, 4 threads | 0.0163 | 22.0 | 70× |
| Chapter 2 | tiled, nb = 128, 4 threads | 0.0110 | 32.5 | 104× |
| Chapter 5 | LAPACK `potrf`, 2 BLAS threads | 0.00447 | 80.2 | 256× |
| Chapter 5 | tiled with BLAS kernels, nb = 64 | 0.00330 | 108.6 | 347× |

At this size, our tile scheduler with BLAS kernels inside beat LAPACK, because it runs 4 tasks while LAPACK used 2 BLAS threads. At N = 4096, LAPACK was fastest again (0.155 s, 147.4 GFlop/s, against 0.237 s for tiled BLAS).

### What each chapter found

- **Chapter 1:** 4 tasks gave a speed-up of only 1.53 (efficiency 38%), and Amdahl's fit gives a serial fraction f ≈ 0.79. One barrier per column, a serial square root and scaling step, memory-bound updates and only 2 physical cores all cap it.
- **Chapter 2:** the U-shaped granularity curve: 0.161 s at nb = 8 (357,632 tasks), 0.0110 s at nb = 128, 0.0243 s at nb = 512. Running the same tiled code sequentially took 0.0204 s, so tiling gave a 1.84× parallel speed-up.
- **Chapter 3:** Float32 was 1.79× faster (0.0068 s against 0.0121 s) and lost about 8 digits (forward error 3.6·10⁻¹³ → 7.2·10⁻⁵). Mixed-precision refinement recovered full Float64 accuracy (η = 8.3·10⁻¹⁶) in 2 steps, because κ(A) ≈ 257 is small. It took 0.039 s in total against 0.017 s for a plain Float64 solve, so at this size it was accurate but not faster.
- **Chapter 4:** left-looking was 21.9× faster than naive at the same n (0.023 s against 0.509 s) with zero heap allocations. Three 209 × 209 tiles fit in the 1 MB L2 cache, and the best tile (128) is inside that bound.
- **Chapter 5:** LAPACK with 2 BLAS threads ran 1.44× faster than with 1. Keeping BLAS multi-threaded inside the tiled tasks (oversubscription) took 0.0053 s against 0.0033 s with BLAS set to one thread.
- **Chapter 6:** LAPACK was fastest at N = 256, 2048 and 4096 and tiled BLAS at 512 and 1024. LAPACK climbs from 46 to 147 GFlop/s as N grows, while left-looking falls from 13.3 to 6.6 GFlop/s once its columns no longer fit in cache.
- **Chapter 7:** STREAM measured 41.0 GB/s and a large DGEMM 179.9 GFlop/s, so the ridge point is 4.4 flop/byte. The measured peak is above the 128 GFlop/s spec-sheet estimate, which used the 2.0 GHz clock the virtual machine reports; the CPU runs faster than that under load. Naive, right-looking and left-looking are memory-bound; the tiled codes and LAPACK are compute-bound, with LAPACK at 82% of its roof.
- **Bonus:** the recursive Cholesky with BLAS kernels took 0.0046 s, about as fast as LAPACK (0.0045 s); the loop version took 0.025 s.

### Recommendation

For N ≈ 4000 every hour: **LAPACK in Float64**, 0.155 s at N = 4096 with backward error 1.7·10⁻¹⁵. It is the fastest at that size, fully accurate and maintained by the library vendor.

### How the notebook was run

Julia can't be installed on the machine used to prepare this repository, so the notebook was executed by a GitHub Actions workflow: it installs Julia 1.11 with IJulia and Plots, creates a Julia kernel with one thread per logical core, and runs the notebook with `jupyter nbconvert --execute`. Timings on your own laptop will differ, so re-run it before quoting any number as yours.

---

## 5. How to study this assignment

1. **Watch the Session 3 lecture** (recording and slides under [Session 3](sessions-and-links.md#session-3--hpc--linear-algebra)) and make sure [section 2](#2-the-mathematics-in-brief) above makes sense.
2. **Run Chapter 0 yourself** with `QUICK = true`. Read `cholesky_naive!` and work out by hand which entries of A each loop touches.
3. **For each chapter, read the task, try to write the kernel yourself, and only then compare** with our code in the notebook and the explanation in [section 3](#3-our-solution-chapter-by-chapter). The CHECK cell tells you immediately whether your version is correct.
4. **Experiment**: change `ntasks`, the tile size, the element type or the loop order, and watch time and GFlop/s change. Performance intuition comes from measuring, not from reading.
5. **Finish with the roofline** (Chapter 7): place every implementation on the chart and explain its position in one sentence. Then try [section 7](#7-check-yourself).

To run it: install Julia 1.9 or newer ([julialang.org/downloads](https://julialang.org/downloads/)), then follow [week3-cholesky-julia/README.md](../week3-cholesky-julia/README.md#setup). Our final run was executed by a GitHub Actions workflow (see [section 4](#how-the-notebook-was-run)).

---

## 6. Common mistakes

| Mistake | What happens | The fix |
|---|---|---|
| Spawning tasks without `@sync` | The next column starts before the trailing update is finished: wrong results that change from run to run | Wait for all tasks of a phase with `@sync` before moving on |
| Contiguous column blocks for the threads | Column k costs n − k + 1 updates, so the first thread gets most of the work | Cyclic distribution: thread t takes columns j+t, j+t+p, … |
| Slicing `A[j:n, k]` in an inner loop | Each slice allocates a copy: slow, and `cholesky_left!` fails the zero-allocation check | Loops or `view(A, j:n, k)` |
| Inner loop along a row (`A[i, k]` with k innermost) | Stride-n memory access, a cache miss per element | Make the innermost loop run down a column (the first index) |
| Tile code that assumes nb divides n | Fails or skips the last ragged tile on the grader's matrices | Compute tile ranges with `min(i·nb, n)`, as `tile()` does |
| BLAS with many threads inside many Julia tasks | Oversubscription: more threads than cores, everything slows down | `BLAS.set_num_threads(1)` around the parallel part, restored in `finally` |
| Forgetting to restore the BLAS thread count | Every later LAPACK call runs on one thread | `try … finally BLAS.set_num_threads(previous) end` |
| Timing the first call | Includes Julia's JIT compilation | Warm up first and take the minimum of several runs (the provided `bench` does both) |
| Mixed-precision IR computing the residual in Float32 | The refinement can't get below Float32 accuracy | Compute r = b − A·x in Float64; only the solve with the factor is Float32 |

---

## 7. Check yourself

<details><summary>1. Why can't the row-by-row baseline be parallelised the way the right-looking version can?</summary>

Each row of L needs the rows above it, which were computed in the previous steps, so there is no independent work. In the right-looking form, once column j is finished, the updates of all later columns are independent and can run on different threads.
</details>

<details><summary>2. A tiled factorization with p = ⌈n/nb⌉ tile rows spawns p(p−1)/2 TRSM tasks and (p−1)p(p+1)/6 update tasks. With n = 1024 and nb = 64, how many tasks is that, and why does it matter?</summary>

p = 16, so 120 + 680 = 800 tasks of about 450,000 flops each. Too many tiny tasks make scheduling overhead dominate; too few large ones leave threads idle. The tile size sets this trade-off.
</details>

<details><summary>3. Why does Float32 make the factorization faster, and what does it cost?</summary>

Each number is 4 bytes instead of 8, so half the data moves through memory and twice as many values fit in a SIMD register. The cost is precision: about 7 significant digits instead of 16, so the backward and forward errors grow by about 10⁸.
</details>

<details><summary>4. Mixed-precision iterative refinement factors in Float32 but returns a Float64-accurate answer. How?</summary>

The residual r = b − A·x is computed in Float64, so the error left by the Float32 solve is measured accurately; solving with the Float32 factor for the correction removes most of it. Each step shrinks the error by about κ(A)·ε₃₂, so it converges when that is well below 1.
</details>

<details><summary>5. Left-looking and naive Cholesky do exactly the same flops. Why is one several times faster?</summary>

Julia stores matrices column by column. The left-looking inner loop runs down a column (stride 1), so each cache line brings 8 useful numbers and the compiler can vectorise; the naive inner loop walks along rows (stride n) and misses the cache on almost every access.
</details>

<details><summary>6. On the roofline chart, a point sits far below the sloped part of the roof. What does that tell you?</summary>

The implementation is memory-bound by its intensity, but it isn't even using the available bandwidth: something else, such as cache misses with poor access patterns or latency, is holding it back. The fix is better data access, not more arithmetic.
</details>

---

## 8. Glossary

| Term | Meaning |
|---|---|
| **SPD matrix** | Symmetric positive definite: A = Aᵀ and xᵀAx > 0 for every non-zero x |
| **Cholesky factorization** | A = L·Lᵀ with L lower triangular; the fast way to solve SPD systems |
| **Backward error** | How much A and b would have to change for the computed x̂ to be exact |
| **Forward error** | How far x̂ is from the true solution; up to about κ(A) × backward error |
| **Condition number κ(A)** | How strongly the problem amplifies small changes in the data |
| **Unit round-off ε** | The relative precision of a floating-point format (Float64 ≈ 1.1·10⁻¹⁶) |
| **Right-looking / left-looking** | Update the whole trailing matrix after each column / pull all earlier updates into each column just before it is finished |
| **Tile (block)** | An nb × nb sub-matrix treated as one unit of work |
| **POTRF / TRSM / SYRK / GEMM** | The LAPACK/BLAS names of the four tile operations: factor a diagonal tile, triangular solve, symmetric rank-k update, general matrix multiply |
| **Task / barrier** | A unit of work given to a thread / a point where all tasks must finish before anyone continues |
| **Oversubscription** | More running threads than cores, so they slow each other down |
| **Mixed precision** | Doing the expensive part in low precision and correcting in high precision |
| **GFlop/s** | Billions of floating-point operations per second |
| **STREAM triad** | The benchmark a = b + s·c used to measure memory bandwidth |
| **Arithmetic intensity** | Flops per byte moved from memory |
| **Roofline** | Attainable GFlop/s = min(peak compute, intensity × bandwidth) |
| **Ridge point** | The intensity where the two roofs meet: peak / bandwidth |

---

## 9. Further reading

- [Julia manual: Multi-Threading](https://docs.julialang.org/en/v1/manual/multi-threading/) for `Threads.@spawn`, `@sync` and `@threads`.
- [Julia manual: Performance Tips](https://docs.julialang.org/en/v1/manual/performance-tips/) for `@inbounds`, `@simd`, type stability and allocations.
- [Julia manual: Linear Algebra](https://docs.julialang.org/en/v1/stdlib/LinearAlgebra/) for `cholesky`, and the `BLAS` and `LAPACK` wrappers.
- [STREAM benchmark](https://www.cs.virginia.edu/stream/) for how memory bandwidth is measured.
- Williams, Waterman and Patterson, [Roofline: an insightful visual performance model](https://doi.org/10.1145/1498765.1498785), *Communications of the ACM*, 2009.
- More links by topic in [learning-resources.md](learning-resources.md#7-week-3-dense-linear-algebra-and-performance-in-julia).
