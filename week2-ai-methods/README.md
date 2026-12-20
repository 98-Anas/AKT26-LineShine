# Week 2 · The AI Methods Shoot-out

Pick one AI method for two jobs, a virtual PM2.5 sensor and an unhealthy-air alert, and show why it can be trusted.

| | |
|---|---|
| **Lecture** | AI Track, Lecture 2: Introduction to AI Methods (Dr. Rafik Borji) |
| **Due** | Sat, Oct 17 2026, 2:59 PM Cairo time (Oct 16, 11:59 PM Anywhere-on-Earth) |
| **Status** | Done and fully run. One known gap: it trained on the raw data, not on our Week 1 file (see below) |
| **Full write-up** | [docs/assignment-2.md](../docs/assignment-2.md): task, requirements, our solution, results and limitations |
| **Session material** | [Session 2 in the links index](../docs/sessions-and-links.md#session-2--introduction-to-ai-methods) |

## Files

| File | What it is |
|---|---|
| [L2_Air_Quality_AI_Methods_Notebook_LineShine.ipynb](L2_Air_Quality_AI_Methods_Notebook_LineShine.ipynb) | **Our submission.** Part A (guided demos) and Part B (Tasks 1–6, model card, bonus), run on Google Colab |
| [L2_Air_Quality_AI_Methods_Notebook_LineShine_cleaned_data_run.ipynb](L2_Air_Quality_AI_Methods_Notebook_LineShine_cleaned_data_run.ipynb) | **Extra run, not submitted.** The same notebook run on our cleaned Week 1 file, with its model card updated ([comparison](#extra-run-on-the-cleaned-week-1-data)) |

## Requirements checklist

| Requirement from the brief | Done |
|---|---|
| Notebook named `L2_Air_Quality_AI_Methods_Notebook_<TeamName>.ipynb`, `TEAM_ID = 1065` | ✓ |
| Task 1 · Leaderboard of 6+ regressors on the same `TimeSeriesSplit`, one model not in the demo zoo (20) | ✓ 8 models, ExtraTrees added |
| Task 2 · Tune the top 2 on the same folds (15) | ✓ |
| Task 3 · 3+ alert classifiers, confusion matrix, cost-based threshold (missed hour = 5 × false alarm) (15) | ✓ threshold 0.257 |
| Task 4 · Pollution regimes: PCA + k-Means and DBSCAN on daily profiles, k by 2 criteria (15) | ✓ |
| Task 5 · Hidden layer from scratch in NumPy, `MLPRegressor` with learning curve, 24-h forecast beating persistence (15) | ✓ |
| Task 6 · One evaluation on the test year, model card with 3–5 conclusions (20) | ✓ |
| Bonus A · speed-up study of the Task 2 search (+10) | ✓ |
| Rules: same folds, preprocessing inside the pipeline, no PM10, test year used once | ✓ |
| Train on our Week 1 file `beijing_clean_team1065.csv.gz` | ✗ in the submitted run (raw data was used); ✓ in the [extra run](#extra-run-on-the-cleaned-week-1-data) |

## Results (submitted run)

| What | Result |
|---|---|
| Virtual sensor | ExtraTrees, test RMSE **37.6 µg/m³**, R² **0.79** |
| Alert | Logistic regression at threshold 0.257 catches **94%** of unhealthy hours |
| 24-h forecast | 6.4% better than persistence |
| Parallel speed-up | 1.37× on the 2 CPUs Colab gave us |

## Run it

1. Run the [Week 1 notebook](../week1-data-preprocessing/) first. It writes `beijing_clean_team1065.csv.gz`.
2. Copy that file into this folder.
3. Run the notebook from this folder:

```bash
cd week2-ai-methods
uv run jupyter nbconvert --to notebook --execute --inplace L2_Air_Quality_AI_Methods_Notebook_LineShine.ipynb
```

Check the line that starts with `Loaded` or `Using`:

- `Using your Week-1 cleaned data` means it found the file.
- `Week-1 file not found -> raw UCI training years` means it didn't. It then downloads the raw station files from UCI, because it doesn't look in [`data/raw/`](../data/raw/). If that download fails too, it trains on made-up stand-in data and says so.

## Known gap

The submitted run printed `Week-1 file not found`, so the results above come from the raw training years. They are kept as submitted. Details and smaller gaps are in [docs/assignment-2.md](../docs/assignment-2.md#5-known-limitations).

## Extra run on the cleaned Week 1 data

On Dec 20, 2026 we ran the same notebook again with our Week 1 file as the training data, as the brief intended, and saved it as a separate notebook ([cleaned-data run](L2_Air_Quality_AI_Methods_Notebook_LineShine_cleaned_data_run.ipynb)). The code is unchanged and the test year is the same untouched UCI data.

| What | Submitted run (raw training data) | Extra run (cleaned training data) |
|---|---|---|
| Virtual sensor, cross-validated RMSE | 42.73 ± 7.76 µg/m³ | **41.20 ± 6.72** µg/m³ |
| Virtual sensor, test-year RMSE · R² | **37.60** µg/m³ · 0.793 | 39.32 µg/m³ · 0.774 |
| Worst season (test RMSE) | Winter, 50.92 | Winter, 55.76 |
| Alert model | Logistic regression, threshold 0.257 | Random forest, threshold 0.217 |
| Alert on the test year: precision · recall · F1 | 0.686 · 0.940 · 0.793 | **0.705 · 0.954 · 0.811** |
| 24-h forecast vs persistence | 6.4% better | 7.0% better |

**What it means:** cleaning helped wherever the model is judged on training-period data (lower cross-validated error) and made the alert better on the test year. The virtual sensor, though, did slightly worse on the test year, mostly in winter. A likely reason is that the model now learns from cleaned, gap-filled inputs but is tested on the raw test year, so the two no longer look quite alike. Cleaning the test year's inputs the same way would be the fair next step.
