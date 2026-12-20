<p align="center">
  <img src="assets/banner.svg" alt="Team LineShine – AKT26 Hackathon" width="100%">
</p>

<p align="center">
  <b>Team LineShine's workspace for the <a href="https://alkhawarizmi-tour.org/">Al-Khawarizmi Tour Hackathon</a> (HPC &amp; AI).</b><br>
  Our homework solutions, their write-ups, and the tools we use to organise the team.
</p>

<p align="center">
  <a href="#homework">Homework</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#repository-layout">Layout</a> ·
  <a href="#course-sessions">Sessions</a> ·
  <a href="#how-we-work">How we work</a>
</p>

---

## The team

**Team ID 1065** · Abdallah Ismail (team leader) · Omar Seifelnasr · Abdulrahman Omran · Anas Elgalad · Mohamed Abd Elaal · Mohamed Salah

## Homework

| Week | Homework | Track | Due (Cairo time) | Solution | Study guide | Status |
|---|---|---|---|---|---|---|
| 1 | **Air-Quality Data Challenge**: clean messy sensor data, build a virtual PM2.5 sensor | AI | Sat, Oct 10 2026, 2:59 PM | [week1-data-preprocessing/](week1-data-preprocessing/) | [assignment-1.md](docs/assignment-1.md) | ✅ Done |
| 2 | **AI Methods Shoot-out**: leaderboard, tuning, alert, clustering, neural nets, model card | AI | Sat, Oct 17 2026, 2:59 PM | [week2-ai-methods/](week2-ai-methods/) | [assignment-2.md](docs/assignment-2.md) | ✅ Done, trained on raw data ([why](week2-ai-methods/README.md#known-gap)) |
| 3 | **Cholesky Speed Run** in Julia: threads, tiling, precision, BLAS, roofline | HPC | Sun, Oct 25 2026, 2:59 PM | [week3-cholesky-julia/](week3-cholesky-julia/) | [assignment-3.md](docs/assignment-3.md) | ✅ Done, executed in full |
| 4 | **CUDA: From Zero to Hero**: GER kernel and batched GEMM vs cuBLAS | HPC | Sat, Oct 31 2026, 1:59 PM | [week4-cuda-kernels/](week4-cuda-kernels/) | [assignment-4.md](docs/assignment-4.md) | ✅ Done, run on a Colab T4 GPU: all tests pass ([results](week4-cuda-kernels/README.md#results)) |

Each study guide explains the task, the ideas behind it in plain language, our solution step by step, the results and how to read them, common mistakes, self-check questions with answers, a glossary and further reading. They are written for undergraduate students studying the material.

Session 5 (quantum computing for HPC) had no homework.

### Results at a glance

| Week | Headline result |
|---|---|
| 1 | Cleaning cut the virtual sensor's test-year error (RMSE) by **5.8%**, from 36.86 to 34.70 µg/m³, and all 12 stations improved |
| 2 | ExtraTrees virtual sensor: test RMSE **37.6 µg/m³**, R² 0.79; the alert model catches **94%** of unhealthy hours |
| 3 | From **0.31 to 108.6 GFlop/s** at N = 1024 (naive loops to tiled BLAS); all 38 checks pass, 42 of 42 automatic points |
| 4 | Both kernels pass on a Tesla T4; our batched GEMM is **3.9×** faster than cuBLAS at n = 8, our GER 1.12× at 4000 × 2000 |

## Get started

```bash
pip install uv                                          # 1. install uv (one time)
git clone https://github.com/98-Anas/AKT26-LineShine.git
cd AKT26-LineShine && uv sync                           # 2. install Python and every package
uv run jupyter lab                                      # 3. open the notebooks
```

`uv sync` gives everyone exactly the same package versions, from `pyproject.toml` and `uv.lock`. In VS Code, pick the `.venv` interpreter as the notebook kernel (`.venv/bin/python` on Linux/macOS, `.venv\Scripts\python.exe` on Windows).

Each week has its own extra needs, listed in its README:

| Week | Needs |
|---|---|
| 1, 2 | Python 3 and the packages from `uv sync` |
| 3 | Julia 1.9+ with IJulia and an 8-thread kernel |
| 4 | An NVIDIA GPU with the CUDA toolkit (or Google Colab), `nvcc` and cuBLAS |

## Repository layout

| Folder | Contents |
|---|---|
| [`week1-data-preprocessing/`](week1-data-preprocessing/) | Week 1 notebook, the original it was built from, and a README |
| [`week2-ai-methods/`](week2-ai-methods/) | Week 2 notebook and README |
| [`week3-cholesky-julia/`](week3-cholesky-julia/) | Week 3 Julia notebook (executed), its results JSON and benchmark CSV, and a README |
| [`week4-cuda-kernels/`](week4-cuda-kernels/) | Week 4 CUDA programs `3-ger` and `4-gemm`, with makefiles and a Colab notebook to run them |
| [`docs/`](docs/) | A study guide per assignment (`assignment-1.md` … `assignment-4.md`), the [session and homework index](docs/sessions-and-links.md) and [learning resources](docs/learning-resources.md) |
| [`sessions/`](sessions/) | Session 1 brief and notes from the organisers |
| [`data/raw/`](data/raw/) | The Beijing air-quality dataset (12 station files) |
| [`scripts/`](scripts/) | Scripts that build the Week 1 notebook and the tracker |
| [`tracker/`](tracker/) | Project tracker for Excel and Notion, with a reusable template |
| [`assets/`](assets/) | Images used in this README |
| `pyproject.toml`, `uv.lock` | Python dependencies, managed by uv |

## Course sessions

[docs/sessions-and-links.md](docs/sessions-and-links.md) lists all five sessions with their lecture, slides folder, recording link, homework and our solution. Recording passcodes are kept out of this public repo.

| I want to… | Go here |
|---|---|
| Study a session and its homework | [Sessions and homework index](docs/sessions-and-links.md), then the study guide for that week |
| Learn the topics behind the assignments | [Learning resources](docs/learning-resources.md) |
| Open the course files | [Google Drive](https://drive.google.com/drive/folders/1HY9vywZwunEfJGD7Fqc2uyYcJVlhcVpW?usp=sharing) |
| Track tasks and progress | [tracker/](tracker/) or our [Notion dashboard](https://functional-soapwort-2ac.notion.site/HPC-Competition-3e8ecac9147480f5b17bf11edbfe09c5) |

## How we work

1. **Plan:** tasks and daily check-ins live on our [Notion dashboard](https://functional-soapwort-2ac.notion.site/HPC-Competition-3e8ecac9147480f5b17bf11edbfe09c5), or in the [Excel tracker](tracker/).
2. **Build:** `git pull` before you start, then commit and push when you finish. Try ideas in your own notebook first, so we don't overwrite each other.
3. **Submit:** run the notebook top to bottom until its submission check passes. The team leader submits it with Team ID **1065**.

---

<p align="center"><sub>Al-Khawarizmi Tour · Online Hackathon HPC &amp; AI · Oct 3 – Nov 7, 2026</sub></p>
