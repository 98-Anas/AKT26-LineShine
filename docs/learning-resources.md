# Learning resources (all free)

Sections are ordered by what you need first for the Week-1 assignment. ⏱ = rough time needed.

## 1. Python data wrangling
| Topic | Resource | ⏱ |
|---|---|---|
| pandas basics | [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) | 4 h |
| groupby, pivot, time series | [pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html) | ref |
| NumPy, pandas, matplotlib | [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) | ref |

## 2. Data quality and cleaning (Tasks 1–2)
| Topic | Resource | ⏱ |
|---|---|---|
| Missing values, scaling, dates, encodings | [Kaggle Learn: Data Cleaning](https://www.kaggle.com/learn/data-cleaning) | 4 h |
| Missing data in pandas | [pandas: Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html) | 30 min |
| The dataset | [UCI 501: Beijing Multi-Site Air Quality](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) | 15 min |

## 3. Imputation (Task 3)
| Topic | Resource | ⏱ |
|---|---|---|
| Simple/KNN/Iterative imputers, missing indicators | [scikit-learn: Imputation](https://scikit-learn.org/stable/modules/impute.html) | 45 min |
| Limited time interpolation | [pandas `Series.interpolate`](https://pandas.pydata.org/docs/reference/api/pandas.Series.interpolate.html) | 15 min |
| MCAR / MAR / MNAR | [Flexible Imputation of Missing Data, ch. 1–2](https://stefvanbuuren.name/fimd/) | 1 h |

## 4. Outliers and transformations (Task 4)
| Topic | Resource | ⏱ |
|---|---|---|
| Log, power and quantile transforms | [scikit-learn: Preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html) | 30 min |
| Outlier detection | [scikit-learn: Novelty and outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html) | 30 min |
| Outlier basics | [NIST e-Handbook: Detection of outliers](https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm) | 20 min |

## 5. Leak-free pipelines and time-series CV (Tasks 5–6)
| Topic | Resource | ⏱ |
|---|---|---|
| Pipeline, ColumnTransformer, TransformedTargetRegressor | [scikit-learn: Composite estimators](https://scikit-learn.org/stable/modules/compose.html) | 45 min |
| **Data leakage** | [scikit-learn: Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) · [Kaggle: Data Leakage](https://www.kaggle.com/code/alexisbcook/data-leakage) | 45 min |
| TimeSeriesSplit | [scikit-learn: Time series CV](https://scikit-learn.org/stable/modules/cross_validation.html#time-series-split) | 20 min |
| HistGradientBoosting | [scikit-learn: Gradient boosting](https://scikit-learn.org/stable/modules/ensemble.html#histogram-based-gradient-boosting) | 30 min |
| Pipelines, CV, leakage (course) | [Kaggle Learn: Intermediate ML](https://www.kaggle.com/learn/intermediate-machine-learning) | 4 h |
| RMSE / MAE / R² | [scikit-learn: Regression metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics) | 20 min |
| Time-series thinking | [Forecasting: Principles and Practice (3rd ed.)](https://otexts.com/fpp3/) | ref |

## 6. HPC / parallel computing (bonus)
| Topic | Resource | ⏱ |
|---|---|---|
| joblib Parallel | [joblib: Parallel (docs and examples)](https://joblib.readthedocs.io/en/stable/generated/joblib.Parallel.html) | 30 min |
| Dask | [Dask Tutorial](https://tutorial.dask.org/) | 2 h |
| Speed-up, efficiency, Amdahl's law | [Wikipedia: Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law) | 20 min |

## 7. Week 3: dense linear algebra and performance in Julia
| Topic | Resource | ⏱ |
|---|---|---|
| Cholesky factorization | [Wikipedia: Cholesky decomposition](https://en.wikipedia.org/wiki/Cholesky_decomposition) | 20 min |
| Multi-threading in Julia (`@spawn`, `@threads`, `@sync`) | [Julia manual: Multi-Threading](https://docs.julialang.org/en/v1/manual/multi-threading/) | 45 min |
| Fast Julia code (`@inbounds`, `@simd`, allocations) | [Julia manual: Performance Tips](https://docs.julialang.org/en/v1/manual/performance-tips/) | 1 h |
| BLAS and LAPACK from Julia | [Julia manual: Linear Algebra](https://docs.julialang.org/en/v1/stdlib/LinearAlgebra/) | 30 min |
| Mixed-precision iterative refinement | [Wikipedia: Iterative refinement](https://en.wikipedia.org/wiki/Iterative_refinement) | 15 min |
| Memory bandwidth benchmark | [STREAM benchmark](https://www.cs.virginia.edu/stream/) | 15 min |
| Roofline model | [Williams, Waterman, Patterson: Roofline (CACM 2009)](https://doi.org/10.1145/1498765.1498785) | 45 min |

## 8. Week 4: GPU programming with CUDA
| Topic | Resource | ⏱ |
|---|---|---|
| Kernels, threads, blocks, memory | [NVIDIA: CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/) | ref |
| Coalescing and shared memory | [NVIDIA: CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) | 1 h |
| cuBLAS (GER, strided batched GEMM) | [NVIDIA: cuBLAS documentation](https://docs.nvidia.com/cuda/cublas/) | ref |
| A free GPU to practise on | [Google Colab](https://colab.research.google.com/) (Runtime → Change runtime type → T4 GPU) | — |

## 9. Teamwork tooling
| Topic | Resource | ⏱ |
|---|---|---|
| Git | [Pro Git book, ch. 1–3](https://git-scm.com/book/en/v2) | 2 h |
| GitHub Projects | [GitHub Docs: About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) | 20 min |
| Notebook diff and merge | [nbdime](https://nbdime.readthedocs.io/) | 15 min |
| Scrum | [Atlassian: Scrum](https://www.atlassian.com/agile/scrum) | 15 min |
