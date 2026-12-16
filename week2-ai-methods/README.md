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
| Train on our Week 1 file `beijing_clean_team1065.csv.gz` | ✗ raw data was used |

## Results (from the saved run)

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

The saved run printed `Week-1 file not found`, so every number above comes from the raw training years. Re-running it on our cleaned file would change all the results and the model card, so it hasn't been redone without the team's agreement. Details and smaller gaps are in [docs/assignment-2.md](../docs/assignment-2.md#5-known-limitations).
