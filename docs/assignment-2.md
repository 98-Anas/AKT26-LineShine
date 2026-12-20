# Week 2: The AI Methods Shoot-out

| | |
|---|---|
| **Course** | AI Track, Lecture 2: Introduction to AI Methods (Dr. Rafik Borji) |
| **Due** | Sat, Oct 17 2026, 2:59 PM, Cairo time (Oct 16, 11:59 PM Anywhere-on-Earth) |
| **Points** | 100 + 10 bonus |
| **Our notebook** | [week2-ai-methods/L2_Air_Quality_AI_Methods_Notebook_LineShine.ipynb](../week2-ai-methods/L2_Air_Quality_AI_Methods_Notebook_LineShine.ipynb) |
| **Official brief** | Part B of the notebook itself (the organisers' task cells are kept as they were), plus the Homework 2 email. Slides and notes: [Session 2 in the links index](sessions-and-links.md#session-2--introduction-to-ai-methods) |

**Contents:** [1. The task](#1-the-task) · [2. Requirements](#2-requirements) · [3. Our solution](#3-our-solution) · [4. Results](#4-results) · [5. Known limitations](#5-known-limitations) · [6. Learning outcomes](#6-learning-outcomes) · [7. How to study](#7-how-to-study-this-assignment) · [8. Common mistakes](#8-common-mistakes) · [9. Check yourself](#9-check-yourself) · [10. Further reading](#10-further-reading) · [11. Glossary](#11-glossary)

---

## 1. The task

### The scenario

The same environmental agency from Week 1 will deploy **one** model for two jobs:

- **Virtual sensor:** estimate PM2.5 when a station's monitor is down.
- **Unhealthy-air alert:** flag hours when PM2.5 is above **75 µg/m³**.

Management asks: *which AI method, and why should we trust it?*

### The data

- **Training years:** Mar 2013 – Feb 2016. The brief asks us to use our cleaned Week-1 file, `beijing_clean_team1065.csv.gz`. If the notebook can't find it, it falls back to the raw UCI training years.
- **Test year:** Mar 2016 – Feb 2017, always the untouched UCI data, and used **once**, in Task 6.
- **Inputs:** the other gases (SO2, NO2, CO, O3), weather, time and station. **PM10 is not allowed**, for the same reason as in Week 1.

### The notebook has two parts

| Part | What it is |
|---|---|
| **A · Guided demos (A1–A8)** | The lecture's worked examples: data and time split, a model zoo, bias–variance, an alert classifier, clustering, a neuron in NumPy, hyper-parameter search, a 24-hour forecast |
| **B · Team challenge (Tasks 1–6 + bonus)** | The graded homework, built on the demos |

---

## 2. Requirements

### Tasks and points

| # | Task | What is asked | Points |
|---|---|---|---|
| 1 | Leaderboard | At least **6 regressors** on `TimeSeriesSplit`, RMSE / MAE / R² with standard deviation, wall time. Add at least one model not in the demo zoo. Explain the ranking in 3–5 bullets | 20 |
| 2 | Tuning | Tune the **top 2** with grid or randomised search on the same folds. Report best parameters, RMSE before → after, search time, and whether the gain beats the fold standard deviation | 15 |
| 3 | Alert | At least **3 classifiers**, precision / recall / F1 / ROC-AUC. Confusion matrix for the best on the validation year. Pick a threshold assuming a **missed unhealthy hour costs 5× a false alarm**. *(Optional: multi-class AQI bands)* | 15 |
| 4 | Pollution regimes | PCA + k-Means / DBSCAN on daily 24-hour profiles. Choose *k* with at least 2 criteria, describe each regime, compare with DBSCAN, check its noise days against known events, and test the regime as a feature | 15 |
| 5 | Neural nets & forecast | A hidden layer **from scratch in NumPy** (forward, back-propagation, mini-batches, loss plot); an `MLPRegressor` with a learning curve; a better 24-hour forecast than persistence | 15 |
| 6 | Final evaluation | Fit the chosen pipeline on all training years, evaluate **once** on the test year (overall, by station, by season, plus alert precision / recall), and fill in the **model card** with 3–5 key conclusions | 20 |
| ★ | HPC bonus (one of) | **A:** speed-up study of the Task 2 search; **B:** 12 per-station models in parallel; **C:** an LSTM on GPU vs CPU | +10 |

### Rules

1. The **same `tscv` folds** for every model.
2. **All preprocessing inside the pipeline**, so nothing leaks from validation into training.
3. Report **mean ± standard deviation** across folds.
4. Touch the **test year only in Task 6**.
5. **No PM10** in the virtual sensor.

### Deliverable

The completed, executed notebook is the only deliverable. There is no pitch.

---

## 3. Our solution

Every number below is copied from the saved outputs of the notebook in this repo. The notebook was run on Google Colab (scikit-learn 1.6.1, 2 CPUs) with `TEAM_ID = 1065`, `SEED = 3065` and `STEP = 3` (every third hour in the cross-validation runs).

### Task 1: Leaderboard

Eight models on the same five chronological folds. We added **ExtraTrees**, which isn't in the demo zoo.

| Model | CV RMSE ± sd | MAE | R² | Time (s) |
|---|---|---|---|---|
| **ExtraTrees** (new) | **42.64 ± 8.58** | 25.70 | 0.697 | 9.5 |
| Gradient boosting | 42.81 ± 11.71 | 25.83 | 0.694 | 10.4 |
| Random forest | 43.25 ± 8.42 | 25.89 | 0.684 | 26.1 |
| Lasso | 46.63 ± 7.63 | 31.65 | 0.628 | 8.9 |
| Ridge | 46.67 ± 7.69 | 31.85 | 0.627 | 0.8 |
| Linear regression | 46.71 ± 7.69 | 31.87 | 0.627 | 1.0 |
| Decision tree | 48.94 ± 9.02 | 29.94 | 0.597 | 2.6 |
| Dummy (always the mean) | 80.91 ± 19.65 | 61.71 | −0.040 | 0.7 |

Why this order:

- **Tree ensembles win** because PM2.5 depends on interactions (wind direction × season × station) that a straight line can't express.
- **The three linear models are almost tied**, so regularisation isn't what limits them: the relationship isn't linear.
- **The top three are within one standard deviation of each other.** The fold-to-fold spread (8–12 µg/m³) is far larger than the gaps between them, so "ExtraTrees is best" is a weak claim.
- **Cost matters:** ExtraTrees and random forest were trained on half as many rows per fold to save time. Ridge is 10× faster and only about 4 µg/m³ worse.

### Task 2: Tuning

Randomised search over the same folds for the top two:

| Model | CV RMSE before → after | Search time |
|---|---|---|
| ExtraTrees | 42.64 → 42.73 | 62 s |
| Gradient boosting | 42.81 → 43.04 | 71 s |

Tuning **did not help**: both "gains" are slightly negative and far smaller than the fold standard deviation. We kept ExtraTrees with the tuned settings (`n_estimators=100`, `min_samples_leaf=5`, `max_samples=0.5`, `max_depth=32`) because they are cheaper to fit and score the same within noise.

### Task 3: Unhealthy-hour alert

| Classifier | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| **Logistic regression** | 0.841 ± 0.051 | 0.835 ± 0.056 | 0.837 ± 0.047 | **0.945 ± 0.025** |
| Gradient boosting | 0.868 ± 0.058 | 0.753 ± 0.131 | 0.798 ± 0.076 | 0.944 ± 0.023 |
| Random forest | 0.837 ± 0.037 | 0.829 ± 0.069 | 0.832 ± 0.047 | 0.943 ± 0.024 |

- Logistic regression has the best ROC-AUC and the most stable recall, so it became the alert model.
- **Cost-based threshold:** with cost = 5 × missed alerts + 1 × false alarms, the best threshold on the validation year (Mar 2015 – Feb 2016) was **0.257**, well below the default 0.5. That trades precision for recall: validation precision 0.681, **recall 0.945**.
- The optional multi-class AQI version was not attempted.

### Task 4: Pollution regimes

- **11,475 station-days** of 24-hour PM2.5 profiles, reduced with PCA.
- **Choosing k:** silhouette (higher is better) and Davies–Bouldin (lower is better) were ranked for k = 2…8. **k = 3** had the best combined rank.

| Regime | Station-days | Median daily PM2.5 | Typical peak | Mostly | Wind |
|---|---|---|---|---|---|
| 0 · polluted | 5,653 | 102 µg/m³ | midday | Mar, Apr, Jul; urban stations (Wanliu, Guanyuan, Wanshouxigong); weekends | E / NE |
| 1 · clean | 3,704 | 27 µg/m³ | late evening | Oct–Jan; suburban stations (Dingling, Huairou, Shunyi) | N / NW |
| 2 · night build-up | 2,118 | 54 µg/m³ | midnight | Nov–Mar; central stations (Dongsi, Aotizhongxin) | N / NE |

- **DBSCAN** marked 44 station-days as noise. The most frequent date, **8 Feb 2016**, is Spring Festival (Chinese New Year) itself, and **30 Jan 2014** and **18 Feb 2015** are New Year's Eve in those years: fireworks nights. So the noise days do line up with the known event.
- **Regime as a feature:** adding the *previous* day's regime to the virtual sensor changed validation RMSE from 40.69 to 40.72, which is no help. The same day's regime can't be used, because it is computed from the PM2.5 we are trying to estimate.

### Task 5: Neural networks and forecasting

- **NumPy network, one hidden layer of 32 ReLU units**, hand-written forward pass and back-propagation with mini-batches: holdout RMSE **52.5 µg/m³** (16,000 training rows, 4,000 later rows held out).
- **`MLPRegressor` learning curve:** CV RMSE **47.7 ± 10.9** at the largest training size, still behind the tree ensembles.
- **24-hour-ahead forecast** on the validation year: persistence ("tomorrow = today") RMSE **85.7**; gradient boosting with more lags and rolling statistics RMSE **80.2**, a gain of **5.5 µg/m³ (6.4%)** for 11 s of training.

### Task 6: Final evaluation (test year, used once)

**Virtual sensor: ExtraTrees**, fitted on all 309,276 training rows (53 s), scored on 102,753 test hours.

| | RMSE | MAE | R² |
|---|---|---|---|
| Cross-validation (training years) | 42.73 ± 7.76 | | |
| **Test year** | **37.60** | **22.53** | **0.793** |

- **By station:** best Huairou (31.1) and Dingling (31.2); worst Wanshouxigong (42.5) and Dongsi (41.9).
- **By season:** winter is hardest (RMSE 50.9); summer has the smallest errors (26.3) but also the lowest R² (0.586), because there is little variation to explain.
- **Largest single error:** 683 µg/m³ at Tiantan, 28 Jan 2017 3 AM, which is Chinese New Year's Eve 2017. On hours above 75 µg/m³ the RMSE is 55.6.

**Alert: logistic regression, threshold 0.257.** Test precision **0.686**, recall **0.940**, F1 0.793. It caught 35,786 of 38,051 unhealthy hours and raised 16,409 false alarms.

The completed **model card** (intended use, model, data, metrics, threshold, failure cases, limitations, compute, conclusions) is in the notebook, right after Task 6.

### Bonus A: speed-up study

The same 12-fit grid search, about 12,000 rows, single-threaded random forest, with 1, 2 and 4 workers:

| Workers | Time | Speed-up | Efficiency |
|---|---|---|---|
| 1 | 10.9 s | 1.00× | 100% |
| 2 | 8.0 s | 1.37× | 68% |
| 4 | 9.7 s | 1.12× | 28% |

Going from 2 to 4 workers made it **slower**. The Colab machine only had 2 CPUs, so 4 workers just took turns on the same cores and added overhead. With only 12 small fits, starting workers and copying data is a large share of the time: Amdahl's law again.

---

## 4. Results

| What | Result |
|---|---|
| Best virtual sensor | ExtraTrees: test RMSE **37.6 µg/m³**, R² **0.79** |
| Best alert model | Logistic regression at threshold 0.257: catches **94%** of unhealthy hours |
| Tuning | No real gain (within fold noise) |
| Pollution regimes | 3 regimes; DBSCAN's odd days are Spring Festival fireworks |
| 24-h forecast | 6.4% better than persistence |
| Parallel speed-up | 1.37× on 2 workers; none beyond the 2 available CPUs |

---

## 5. Known limitations

### Raw data instead of our Week-1 file

The saved run printed **`Week-1 file not found -> raw UCI training years`**. So every Week 2 number above comes from the **raw** training years, not from our cleaned Week-1 file, even though the brief asks for the cleaned file. The model card in the notebook says so too.

To redo it on the cleaned data:

1. Run the Week 1 notebook from `week1-data-preprocessing/`. It writes `beijing_clean_team1065.csv.gz` there.
2. Copy that file into `week2-ai-methods/` and run the Week 2 notebook from that folder, so it finds the file. It should then print `Using your Week-1 cleaned data`.
3. Every number in the notebook's answers, the model card and this page would then need updating, because they would all change.

The submitted results on this page are kept as they are. On Dec 20, 2026 we did this re-run as a separate notebook, so you can compare the two. In short, the cleaned data lowered the cross-validated error (41.20 vs 42.73 µg/m³) and improved the alert (recall 0.954, F1 0.811), but the virtual sensor's test-year RMSE rose slightly, from 37.60 to 39.32 µg/m³, mostly in winter. The full table and a likely explanation are in the [Week 2 README](../week2-ai-methods/README.md#extra-run-on-the-cleaned-week-1-data).

**Study question:** why can cleaning the training data improve cross-validation but not the test score? (Hint: compare how the training years and the test year were each prepared.)

### Smaller gaps against the brief

- **Same folds, fewer rows:** random forest and ExtraTrees used the same five folds as the other models, but only every second training row in each fold (51,546 rows instead of 103,092), to save time. The rule asks for the same folds, which holds; the row counts differ and the leaderboard shows them.
- **Model card, conclusion 4** describes how to judge the forecast but doesn't give its numbers. They are in Task 5's output: persistence RMSE 85.67 and extended-lag gradient boosting RMSE 80.19 µg/m³.
- **Bonus A** was measured on a 2-CPU Colab machine, so 4 workers can't show more speed-up than 2.

---

## 6. Learning outcomes

After this assignment you should be able to do the following.

### Comparing methods fairly

- **Build a leaderboard** where every model sees the same chronological folds and the same preprocessing.
- **Read error bars**: when the fold-to-fold spread is bigger than the gap between two models, you can't call a winner.
- **Weigh accuracy against cost**: wall time, data size and simplicity are part of the choice.

### Model families

- **Linear models** (with Ridge / Lasso regularisation), **k-NN**, **SVR**, **trees and ensembles** (random forest, ExtraTrees, gradient boosting) and **neural networks**: what kind of pattern each can learn.
- **Bias and variance**: a deeper tree fits the training data better and the future worse (demo A3).

### Tuning

- **Grid and randomised search** inside time-series cross-validation, and why a small tuning gain may be noise.

### Classification for decisions

- **Precision, recall, F1, ROC-AUC** and the confusion matrix.
- **Pick a threshold from costs**, not the default 0.5: when a missed alert costs 5× a false alarm, the threshold drops and recall rises.

### Unsupervised learning

- **PCA** to compress daily profiles; **k-Means** with silhouette and Davies–Bouldin to choose *k*; **DBSCAN** to find unusual days.
- **Avoid leakage from derived features**: a cluster label built from the target can't be an input.

### Neural networks

- **Write a neural network by hand**: forward pass, back-propagation through two layers, mini-batch gradient descent.
- **Use learning curves** to see whether more data would help.

### Forecasting

- **Lag and rolling features** that only look backwards, and **persistence** as the baseline every forecast must beat.

### High-performance computing

- **Measure parallel speed-up and efficiency**, and explain why more workers than cores makes things slower.

### Professional practice

- **Touch the test set once**, report by group (station, season), and write a **model card** that says where the model fails.

---

## 7. How to study this assignment

1. **Watch the lecture and read the notes**: the recording, slides and detailed notes are listed under [Session 2](sessions-and-links.md#session-2--introduction-to-ai-methods).
2. **Run Part A (demos A1–A8) and read every output.** Each demo is the small version of a Part B task: A2 → Task 1, A7 → Task 2, A4 → Task 3, A5 → Task 4, A6 and A8 → Task 5.
3. **For each task, write down your prediction before you look at our result.** Which model will win the leaderboard? Will tuning help? Then compare with [section 3](#3-our-solution).
4. **Re-run with one change**: a different `STEP`, another model in the zoo, a different cost ratio in Task 3. Seeing how the numbers react is the fastest way to understand them.
5. **Read [section 5](#5-known-limitations)** to see how a real submission falls short of a brief, then test yourself with [section 9](#9-check-yourself).

## 8. Common mistakes

| Mistake | Why it is wrong | What to do instead |
|---|---|---|
| Calling the model with the lowest mean RMSE "the best" | When the fold-to-fold standard deviation is larger than the gap, the ranking is noise | Report mean ± sd and say when models are tied |
| Tuning on the test year | The test score then measures how well you tuned to it, not how the model generalises | Tune inside the cross-validation folds; touch the test year once, at the end |
| Keeping the 0.5 threshold for the alert | It assumes a missed unhealthy hour costs the same as a false alarm | Choose the threshold that minimises the expected cost (here 5 × misses + 1 × false alarms) |
| Using accuracy for a rare event | Predicting "never unhealthy" can still score high accuracy | Precision, recall, F1 and ROC-AUC |
| Choosing k for k-Means by eye | Different people pick different k | Use at least two criteria (silhouette, Davies–Bouldin, elbow) |
| Feeding a cluster label built from PM2.5 back in as a feature | The label contains the answer: leakage | Build regime features only from information available at prediction time |
| A forecast that never beats persistence | "Tomorrow equals today" is a strong baseline for pollution | Always report persistence next to your model |
| Running more parallel workers than CPUs | Workers compete for the same cores, so it gets slower | Match `n_jobs` to the cores you have (Colab gave us 2) |

## 9. Check yourself

<details><summary>1. ExtraTrees scored 42.64 ± 8.58 and gradient boosting 42.81 ± 11.71. Which is better?</summary>

Neither, statistically: the gap (0.17) is tiny next to the fold-to-fold spread (8–12). They are tied; choosing between them should rest on cost, stability or simplicity.
</details>

<details><summary>2. Tuning changed ExtraTrees from 42.64 to 42.73. What should you conclude?</summary>

That tuning made no real difference: the change is far smaller than the standard deviation across folds. The default settings were already good, and the tuned ones were kept only because they are cheaper to fit.
</details>

<details><summary>3. Why did the cost-based threshold drop to 0.257?</summary>

A missed unhealthy hour costs five times a false alarm, so it pays to raise the alarm earlier. Lowering the threshold catches more unhealthy hours (recall 0.945) at the price of more false alarms (precision 0.681).
</details>

<details><summary>4. What does back-propagation compute in the NumPy network?</summary>

The gradient of the loss with respect to every weight, using the chain rule layer by layer from the output back to the input. Gradient descent then moves each weight a small step against its gradient.
</details>

<details><summary>5. Why must the test year be used only once?</summary>

Every time you look at the test score and change something, information from the test year flows into your choices, and the score stops being an honest estimate of future performance.
</details>

## 10. Further reading

- scikit-learn, [Cross-validation: evaluating estimator performance](https://scikit-learn.org/stable/modules/cross_validation.html), including time-series splits.
- scikit-learn, [Tuning the hyper-parameters of an estimator](https://scikit-learn.org/stable/modules/grid_search.html): grid and randomised search.
- scikit-learn, [Model evaluation: metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html): precision, recall, F1 and ROC-AUC.
- scikit-learn, [Clustering](https://scikit-learn.org/stable/modules/clustering.html): k-Means, DBSCAN and the silhouette score.
- Mitchell et al., [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993), 2019: the idea behind the model card in Task 6.

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Virtual sensor** | A model that estimates a reading a broken instrument would have given |
| **Leaderboard** | Many models scored the same way on the same folds |
| **ExtraTrees** | Like a random forest, but split points are also chosen at random: faster and often as accurate |
| **Hyper-parameter** | A setting chosen before training, such as tree depth |
| **Randomised search** | Tries a random sample of hyper-parameter combinations instead of all of them |
| **Precision / recall** | Of the alerts raised, the share that were right / of the unhealthy hours, the share caught |
| **ROC-AUC** | How well a classifier ranks positive cases above negative ones (1 = perfect, 0.5 = guessing) |
| **Decision threshold** | The probability above which we raise an alert |
| **PCA** | Compresses many correlated columns into a few summary ones |
| **k-Means / DBSCAN** | Clustering: k groups around centres / dense groups plus "noise" points that fit nowhere |
| **Silhouette / Davies–Bouldin** | Scores for how well separated clusters are (higher / lower is better) |
| **Back-propagation** | Working out how much each weight caused the error, layer by layer, to update it |
| **Persistence forecast** | "Tomorrow at this hour = today at this hour" |
| **Model card** | A one-page summary of what a model is for, how well it works and when not to trust it |

---

**Credits.** The Week 2 notebook's Part B was completed by Abdulrahman Omran ([PR #14](https://github.com/98-Anas/AKT26-LineShine/pull/14)). Part A and the task statements are the organisers'.
