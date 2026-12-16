# Week 1 · The Air-Quality Data Challenge

Clean the messy merge of 12 Beijing air-quality stations, build a leak-free virtual PM2.5 sensor, and prove on the untouched test year that the cleaning helps.

| | |
|---|---|
| **Lecture** | AI Track, Lecture 1: Data Quality & Preprocessing |
| **Due** | Sat, Oct 10 2026, 2:59 PM Cairo time (Oct 9, 11:59 PM Anywhere-on-Earth) |
| **Status** | Done. Runs top to bottom and prints `✓ ready to submit` |
| **Full write-up** | [docs/assignment-1.md](../docs/assignment-1.md): task, requirements, our solution, results and what it teaches |
| **Session material** | [Session 1 in the links index](../docs/sessions-and-links.md#session-1--data-quality--preprocessing) |

## Files

| File | What it is |
|---|---|
| [L1_Air_Quality_Data_Preprocessing_Notebook_LineShine.ipynb](L1_Air_Quality_Data_Preprocessing_Notebook_LineShine.ipynb) | **Our submission.** Fully run, with every answer filled in |
| [original/](original/) | The notebook ours was built from. It is a partly filled draft for Team 1 (`TEAM_ID = 1`), not the blank organiser template. Part A comes from it; Part B is rewritten |

## Requirements checklist

| Requirement from the brief | Where | Done |
|---|---|---|
| Notebook named `L1_Air_Quality_Data_Preprocessing_Notebook_<TeamName>.ipynb` | this folder | ✓ |
| `TEAM_ID = 1065`, `TEAM_NAME = "LineShine"` | first cell | ✓ |
| Task 1 · Data-quality audit and issue log (15) | Part B | ✓ |
| Task 2 · Consistency, validity and timeliness fixes in `clean_basic` (15) | Part B | ✓ |
| Task 3 · Imputation study: 3+ imputers, one time-aware, short vs 24-h gaps (15) | Part B | ✓ |
| Task 4 · Outliers and transformations (10) | Part B | ✓ |
| Task 5 · Leak-free pipeline with time-series cross-validation (15) | Part B | ✓ |
| Task 6 · Impact study, naive vs cleaned, on the test year (20) | Part B | ✓ |
| Final summary with findings, decisions, impact, lessons and HPC timings (10) | last section | ✓ |
| Bonus · parallel per-station cleaning (+10) | bonus section | ✓ |
| Every "Answer & conclusion" cell uses numbers from the outputs | throughout | ✓ |
| Exports `beijing_clean_team1065.csv.gz` for Week 2 | final cells | ✓ |

## Run it

```bash
uv sync                                   # from the repo root, once
cd week1-data-preprocessing
uv run jupyter nbconvert --to notebook --execute --inplace L1_Air_Quality_Data_Preprocessing_Notebook_LineShine.ipynb
```

Or open it with `uv run jupyter lab` and choose **Kernel → Restart & Run All**. It takes about 6–10 minutes.

- The data is read from [`data/raw/`](../data/raw/), so there's nothing to download.
- The last cell, **Submission check**, must print `✓ ready to submit`.
- The run writes `beijing_clean_team1065.csv.gz` here. It isn't stored in git, because the notebook recreates it. Week 2 needs it.

## Results

Saved run: the cleaned data plus our best model variant cut test-year RMSE from **36.86** to **34.70 µg/m³ (5.8%)**, and all 12 stations improved.

**Re-check on Dec 16, 2026:** a fresh Restart & Run All with the same packages (scikit-learn 1.9.1) finished with no errors and `✓ ready to submit`. The audit numbers were identical. The model scores moved a little, as tree models do between runs: best variant 34.80 µg/m³ (5.6% better than naive), and all 12 stations still improved. The saved notebook is unchanged.

## Changing it

We don't edit the notebook by hand. Two scripts build it from the original:

- [`scripts/build_notebook.py`](../scripts/build_notebook.py) holds our code for Tasks 1–6 and the bonus.
- [`scripts/answers.py`](../scripts/answers.py) holds the written answers and the final summary.

```bash
uv run python scripts/build_notebook.py   # from the repo root: rebuild the notebook
```

Then run the notebook again. If any number changes, update it in `scripts/answers.py`, because every number we write must come from the notebook's output.
