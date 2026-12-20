# Week 4 results on Google Colab, Dec 20, 2026 (Tesla T4, compute capability 7.5, 15360 MiB, CUDA 13.0 V13.0.88, built for sm_75)
All runs: TEST PASS.

## 3-ger (rank-1 update), alpha=1.50, 100 repeats, column-major
| Case | Impl | Time (us) | GFLOP/s | Error norm |
|---|---|---|---|---|
| 4000x2000 | Custom | 272.215 | 58.777 | 4.440474e-08 |
| 4000x2000 | cuBLAS SGER | 303.644 | 52.693 | 4.440474e-08 |
| 8000x8000 | Custom | 2253.115 | 56.810 | 4.436762e-08 |
| 8000x8000 | cuBLAS SGER | 2288.217 | 55.939 | 4.436762e-08 |
Speedup (cuBLAS/custom): 1.115x (4000x2000), 1.016x (8000x8000)

## 4-gemm (batched, FP32, column-major, 100 repeats)
| n | batch | Custom us | Custom GFLOP/s | cuBLAS us | cuBLAS GFLOP/s | Speedup | Max err custom | Max err cuBLAS |
|---|---|---|---|---|---|---|---|---|
| 8 | 1000 | 9.298 | 110.132 | 36.132 | 28.341 | 3.886x | 2.794949e-08 | 3.064863e-08 |
| 16 | 1000 | 22.995 | 356.253 | 49.009 | 167.154 | 2.131x | 2.438560e-08 | 3.199161e-08 |
| 32 | 1000 | 194.815 | 336.401 | 153.364 | 427.322 | 0.787x | 1.337861e-08 | 1.337861e-08 |
| 32 | 10000 | 1386.171 | 472.785 | 998.170 | 656.562 | 0.720x | 1.337861e-08 | 1.337861e-08 |
