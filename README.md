<p align="center">
  <img src="assets/banner.svg" alt="Team LineShine – AKT26 Hackathon" width="100%">
</p>

<p align="center">
  <img alt="Homework" src="https://img.shields.io/badge/homework-4%20of%204%20done-2ea44f">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="Julia 1.11" src="https://img.shields.io/badge/Julia-1.11-9558B2?logo=julia&logoColor=white">
  <img alt="CUDA" src="https://img.shields.io/badge/CUDA-C%2B%2B-76B900?logo=nvidia&logoColor=white">
  <img alt="uv" src="https://img.shields.io/badge/packages-uv-DE5FE9">
  <img alt="Team ID 1065" src="https://img.shields.io/badge/team%20ID-1065-555555">
</p>

# AKT26 · Team LineShine

**What this is:** the homework of Team LineShine for the [Al-Khawarizmi Tour Hackathon](https://alkhawarizmi-tour.org/) (AKT26), an online course and competition in **AI and high-performance computing (HPC)** that ran from Oct 3 to Nov 7, 2026. Each week had a lecture and a homework assignment.

**What you'll find here:** our solution to all four assignments, ready to run, and a study guide for each one that explains the ideas in plain language. The guides are written so that an undergraduate student can learn the material from them, not only read our answers.

## Contents

1. [Start here](#start-here)
2. [The homework](#the-homework)
3. [Results at a glance](#results-at-a-glance)
4. [Run it yourself](#run-it-yourself)
5. [What's in this repository](#whats-in-this-repository)
6. [Course sessions](#course-sessions)
7. [How we work](#how-we-work)
8. [The team](#the-team)

## Start here

New to the course? Go through the weeks in order, because Week 2 builds on Week 1 and Week 4 builds on the HPC ideas of Week 3. For each week:

1. **Watch or skim the lecture.** [docs/sessions-and-links.md](docs/sessions-and-links.md) lists every session with its slides and recording.
2. **Read the study guide** for that week in [`docs/`](docs/). It explains the task, the ideas behind it, our solution step by step and how to read the results, and ends with self-check questions.
3. **Open the week's folder** and run the notebook or program yourself (see [Run it yourself](#run-it-yourself)). Each folder's README lists its files and what the brief asked for.

## The homework

| Week | Assignment | Track | What it's about | Solution | Study guide |
|:---:|---|:---:|---|---|---|
| 1 | **Air-Quality Data Challenge** | AI | Clean messy sensor data from 12 Beijing stations and show that cleaning makes a better PM2.5 prediction model | [week1-data-preprocessing/](week1-data-preprocessing/) | [assignment-1.md](docs/assignment-1.md) |
| 2 | **AI Methods Shoot-out** | AI | Compare AI methods for a virtual PM2.5 sensor and an unhealthy-air alert, tune them and explain the choice | [week2-ai-methods/](week2-ai-methods/) | [assignment-2.md](docs/assignment-2.md) |
| 3 | **Cholesky Speed Run** | HPC | Make a slow matrix solver in Julia fast with threads, tiling, lower precision and BLAS, then explain the speed with a roofline | [week3-cholesky-julia/](week3-cholesky-julia/) | [assignment-3.md](docs/assignment-3.md) |
| 4 | **CUDA: From Zero to Hero** | HPC | Write two GPU kernels in CUDA C++ (GER and batched GEMM) and compare them with NVIDIA's cuBLAS | [week4-cuda-kernels/](week4-cuda-kernels/) | [assignment-4.md](docs/assignment-4.md) |

All four are done and run in full. One known gap: Week 2 trained on the raw data rather than on our cleaned Week 1 file ([details](week2-ai-methods/README.md#known-gap)). Session 5 (quantum computing for HPC) had no homework.

## Results at a glance

| Week | Headline result |
|:---:|---|
| 1 | Cleaning cut the prediction error on the untouched test year (RMSE) by **5.8%**, from 36.86 to 34.70 µg/m³, and all 12 stations improved |
| 2 | ExtraTrees virtual sensor: test RMSE **37.6 µg/m³**, R² 0.79; the alert model catches **94%** of unhealthy hours |
| 3 | From **0.31 to 108.6 GFlop/s** at N = 1024 (naive loops to tiled BLAS); all 38 checks pass, 42 of 42 automatic points |
| 4 | Both kernels pass on a Tesla T4 GPU; our batched GEMM is **3.9×** faster than cuBLAS at n = 8, our GER 1.12× at 4000 × 2000 |

## Run it yourself

**One-time setup** (Python, for Weeks 1 and 2):

```bash
pip install uv                                           # the package manager we use
git clone https://github.com/98-Anas/AKT26-LineShine.git
cd AKT26-LineShine
uv sync                                                  # installs Python 3.12 and the exact package versions
```

`uv sync` reads `pyproject.toml` and `uv.lock`, so everyone gets the same versions. In VS Code, pick the `.venv` interpreter as the notebook kernel.

**Then, per week:**

| Week | You need | Run |
|:---:|---|---|
| 1 | The setup above | `cd week1-data-preprocessing` then `uv run jupyter lab` and **Run All** (about 6–10 minutes) |
| 2 | The setup above; run Week 1 first | `cd week2-ai-methods` then `uv run jupyter lab` and **Run All** |
| 3 | Julia 1.9+ with IJulia and a multi-threaded kernel | See [Setup](week3-cholesky-julia/README.md#setup), then **Run All** (set `QUICK = true` for a fast check) |
| 4 | An NVIDIA GPU with the CUDA toolkit, or a free Google Colab T4 | [Open the Colab notebook](https://colab.research.google.com/github/98-Anas/AKT26-LineShine/blob/main/week4-cuda-kernels/run_on_colab.ipynb), or `make` and run in each folder ([how](week4-cuda-kernels/README.md#how-to-run)) |

## What's in this repository

```text
AKT26-LineShine/
├── week1-data-preprocessing/   Week 1 notebook (our submission) and the course draft it started from
├── week2-ai-methods/           Week 2 notebook
├── week3-cholesky-julia/       Week 3 Julia notebook (fully run), its results and benchmark table
├── week4-cuda-kernels/         Week 4 CUDA programs: 3-ger/ and 4-gemm/, plus a Colab runner and GPU results
├── docs/                       A study guide per week, the sessions index and learning resources
├── data/raw/                   The Beijing air-quality dataset (12 station files) for Weeks 1 and 2
├── sessions/                   Session 1 handouts from the organisers (brief, slides, notes)
├── tracker/                    Team task tracker for Excel and Notion, with a blank template
├── scripts/                    Helpers that rebuild the Week 1 notebook and the tracker
├── assets/                     The banner image
├── pyproject.toml, uv.lock     Python packages, managed by uv
└── .python-version             The Python version uv installs (3.12)
```

Every folder has its own README that explains what's inside.

## Course sessions

| I want to… | Go here |
|---|---|
| See all five sessions, their slides, recordings and homework | [Sessions and homework index](docs/sessions-and-links.md) |
| Learn the topics behind the assignments | [Learning resources](docs/learning-resources.md) |
| Open the course files | [Course Google Drive](https://drive.google.com/drive/folders/1HY9vywZwunEfJGD7Fqc2uyYcJVlhcVpW?usp=sharing) |

Recording passcodes are not published in this public repository.

## How we work

1. **Plan:** tasks and daily check-ins live on our [Notion dashboard](https://functional-soapwort-2ac.notion.site/HPC-Competition-3e8ecac9147480f5b17bf11edbfe09c5), or in the [Excel tracker](tracker/).
2. **Build:** `git pull` before you start, then commit and push when you finish. Try ideas in your own notebook first, so we don't overwrite each other.
3. **Submit:** run the notebook top to bottom until its submission check passes. The team leader submits it with Team ID **1065**.

## The team

**Team ID 1065** · Abdallah Ismail (team leader) · Omar Seifelnasr · Abdulrahman Omran · Anas Elgalad · Mohamed Abd Elaal · Mohamed Salah

---

<p align="center"><sub>Al-Khawarizmi Tour · Online Hackathon HPC &amp; AI · Oct 3 – Nov 7, 2026</sub></p>
