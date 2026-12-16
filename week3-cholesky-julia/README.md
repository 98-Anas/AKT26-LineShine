# Week 3 · The Cholesky Speed Run (Julia)

Start from a correct but slow nested-loop Cholesky solver and make it fast, step by step, without breaking correctness.

| | |
|---|---|
| **Lecture** | HPC Track: HPC & linear algebra |
| **Due** | Sun, Oct 25 2026, 2:59 PM Cairo time (Oct 24, 11:59 PM Anywhere-on-Earth) |
| **Status** | **Not in this repo yet.** The course notebook `L2_Cholesky_Performance_Julia_Notebook.ipynb` still has to be copied in from the course Drive |
| **Session material** | [Session 3 in the links index](../docs/sessions-and-links.md#session-3--hpc--linear-algebra) |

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

The executed notebook plus the two files its last cell writes: `results_team1065.json` and `bench_team1065.csv`. They go in this folder.

## Setup

Julia 1.9 or newer with IJulia. Only standard libraries are needed; `Plots.jl` is optional. Use a multi-threaded kernel, or Chapters 1–2 can't show any speed-up:

```bash
curl -fsSL https://install.julialang.org | sh      # installs juliaup and Julia
julia -e 'using Pkg; Pkg.add("IJulia"); using IJulia; installkernel("Julia (8 threads)", env = Dict("JULIA_NUM_THREADS" => "8"))'
uv run jupyter lab                                  # pick the "Julia (8 threads)" kernel
```

If the first cell shows `SyntaxError: invalid syntax`, Jupyter opened it with Python: choose **Kernel → Change Kernel → Julia (8 threads)**.
