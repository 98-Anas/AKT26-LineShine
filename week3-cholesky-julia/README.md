# Week 3 · The Cholesky Speed Run (Julia)

Start from a correct but slow nested-loop Cholesky solver and make it fast, step by step, without breaking correctness.

| | |
|---|---|
| **Lecture** | HPC Track: HPC & linear algebra |
| **Due** | Sun, Oct 25 2026, 2:59 PM Cairo time (Oct 24, 11:59 PM Anywhere-on-Earth) |
| **Status** | Done. Executed in full (`QUICK = false`): all 38 checks pass, 42 of 42 automatic points |
| **Study guide** | [docs/assignment-3.md](../docs/assignment-3.md): the mathematics, every chapter explained, results, common mistakes and self-check questions |
| **Session material** | [Session 3 in the links index](../docs/sessions-and-links.md#session-3--hpc--linear-algebra) |

## Files

| File | What it is |
|---|---|
| [L2_Cholesky_Performance_Julia_Notebook_LineShine.ipynb](L2_Cholesky_Performance_Julia_Notebook_LineShine.ipynb) | **Our submission**, fully executed, with the performance report card filled in |
| [results_team1065.json](results_team1065.json) | Everything the grader reads: recorded numbers, answers, check results, benchmark rows, roofline values |
| [bench_team1065.csv](bench_team1065.csv) | The Chapter 6 benchmark: every implementation × size × precision |

## Results in brief

Run on a GitHub Actions virtual machine (AMD EPYC 9V45, 4 logical cores, Julia 1.11.9 with 4 threads, OpenBLAS with 2 threads):

| Implementation at N = 1024, Float64 | Time (s) | GFlop/s |
|---|---|---|
| Baseline, naive loops | 1.143 | 0.31 |
| Left-looking, column order (Chapter 4) | 0.0231 | 15.5 |
| Tiled, nb = 128, 4 threads (Chapter 2) | 0.0110 | 32.5 |
| LAPACK `potrf` (Chapter 5) | 0.00447 | 80.2 |
| Tiled with BLAS kernels, nb = 64 (Chapter 5) | 0.00330 | 108.6 |

At N = 4096, LAPACK is the fastest (0.155 s, 147.4 GFlop/s, backward error 1.7·10⁻¹⁵) and is our recommendation. The full story is in the [study guide](../docs/assignment-3.md#4-results).

## What the brief asks

| Chapter | Points |
|---|---|
| 1 · Sequential vs parallel: threads, speed-up, Amdahl's law | 12 |
| 2 · Coarse- vs fine-grained tasks: tiled Cholesky, tile-size sweep | 14 |
| 3 · Precision: Float64 vs Float32, mixed-precision iterative refinement | 14 |
| 4 · Reducing data movement: loop order, `@inbounds` / `@simd`, zero allocations | 12 |
| 5 · Vendor libraries (BLAS / LAPACK) | 10 |
| 6 · Benchmarking: time and GFlop/s against N | 12 |
| 7 · Roofline model | 14 |
| 8 · Performance report card and conclusions | 12 |
| Bonus · DAG scheduling, GPU, recursive or distributed Cholesky | up to +10 |

**Grading:** 42 points are automatic (the notebook is re-run from scratch and its functions tested on other matrices, sizes and element types); 58 points by rubric. Chapters 1, 2 and 4 must be our own loop code, not BLAS / LAPACK calls.

### Rules

- Write code only in `# TODO` cells. Don't edit `# PROVIDED` or `# CHECK` cells.
- Keep every function, keyword argument and variable name from the grading contract. Functions must work for any N and element type, not only multiples of the tile size.
- Every factorisation works in place and ends with `return A`.
- Written answers go in `ANSWERS["..."]` (2–4 sentences each); numbers go in `record!("key", value)`.
- Set `TEAM_ID = 1065` in the first cell.
- Develop with `QUICK = true`. For the final run set `QUICK = false` and do one full Restart & Run All (10–40 minutes on a laptop).

### Deliverable

The executed notebook plus the two files its last cell writes: `results_team1065.json` and `bench_team1065.csv`. All three are in this folder.

## Setup

Julia 1.9 or newer with IJulia. Only standard libraries are needed; `Plots.jl` is optional. Use a multi-threaded kernel, or Chapters 1–2 can't show any speed-up:

```bash
curl -fsSL https://install.julialang.org | sh      # installs juliaup and Julia
julia -e 'using Pkg; Pkg.add("IJulia"); using IJulia; installkernel("Julia (8 threads)", env = Dict("JULIA_NUM_THREADS" => "8"))'
uv run jupyter lab                                  # pick the "Julia (8 threads)" kernel
```

If the first cell shows `SyntaxError: invalid syntax`, Jupyter opened it with Python: choose **Kernel → Change Kernel → Julia (8 threads)**.

Then open the notebook and choose **Kernel → Restart & Run All**. For a quick check, set `QUICK = true` in the first cell. The full run took about 2 minutes on the machine above; the brief expects 10–40 minutes on a laptop. Plots appear only if `Plots.jl` is installed (`julia -e 'using Pkg; Pkg.add("Plots")'`); without it the notebook prints tables instead.
