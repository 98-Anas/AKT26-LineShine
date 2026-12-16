# Sessions and homework: every link in one place

Everything the organisers shared for the AKT26 online hackathon (HPC & AI, Oct 3 – Nov 7, 2026), collected from their emails so the team can study each session next to its homework solution.

- **Course files (all sessions):** [AKT_HaT folder on Google Drive](https://drive.google.com/drive/folders/1HY9vywZwunEfJGD7Fqc2uyYcJVlhcVpW)
- **Event website:** [alkhawarizmi-tour.org](https://alkhawarizmi-tour.org/)

## At a glance

| # | Session | Recording | Course files | Homework | Due (AoE) | Our solution |
|---|---|---|---|---|---|---|
| 1 | Data Quality & Preprocessing | [Zoom](https://kaust.zoom.us/rec/share/e25Xa7FaWsYYyuckYj9p-6zXEeVQ5hpOj4H-0FiQb36KDJjJ57N2PKhPYc4TdDL8.Ve08qkeszW7uys1O) | [Drive](https://drive.google.com/drive/folders/1UbSlGNkFzRApEsgeJxrzjI6iCyIWXH3z) | HW1 · Air-Quality Data Challenge | Oct 9, 23:59 | [week1-data-preprocessing](../week1-data-preprocessing/) |
| 2 | Introduction to AI Methods | [Zoom](https://kaust.zoom.us/rec/share/gittY1FHia_HvQmSu2BSoosEgwktmXc91iLNfumafC-PRixBdVOreXNvAiAhLL6l.wKafYOUAC9Zj6cXC) | [Drive](https://drive.google.com/drive/folders/17fd3cXIx3c3ZCLW38luEN0NlwTNX9XVF) | HW2 · AI Methods Shoot-out | Oct 16, 23:59 | [week2-ai-methods](../week2-ai-methods/) |
| 3 | HPC & linear algebra | [Zoom](https://kaust.zoom.us/rec/share/gfe91VMHx4eWJoGAWypkW5l3pKLDLEGXHeT8bgYfNH4z7W6GSEfDacpS8hAF6QfY.mTzPn3_6Pk1FwEnv) | [Drive](https://drive.google.com/drive/folders/10EXf-R5ibpyjPkzAsoDPG6xwdrdpLds4) | HW3 · Cholesky Speed Run (Julia) | Oct 24, 23:59 | [week3-cholesky-julia](../week3-cholesky-julia/) |
| 4 | GPU programming with CUDA | [Zoom](https://kaust.zoom.us/rec/share/RU2NE4GC6X2v5pi7dD5iWiYT5ozUB0vmt7PU5dUVIe4KcAJdfbNu43Yy1PYA4Djh.vqs9jtdTQjhpbRm9) | [Drive](https://drive.google.com/drive/folders/132nexb9GMLwRncJ-x1rKoOyBWZWeQaAs) | HW4 · CUDA: From Zero to Hero | Oct 30, 23:59 | [week4-cuda-kernels](../week4-cuda-kernels/) |
| 5 | Quantum computing for HPC | [Zoom](https://kaust.zoom.us/rec/share/bTzIHBy59Oe2UONVvV_ogXIoU5Xslf7XL-9G1lr1rJF65wQOai5RCsi9C2oz_M_C.bAP_R_yzSVAztYlr) | [Drive](https://drive.google.com/drive/folders/1bn174z7RPYuY-3r3hDM8WDiiW7oNgemj) | No homework | — | — |

The Zoom recordings ask for a passcode. The organisers sent it with each recording to registered participants; it isn't stored in this public repository.

AoE = Anywhere on Earth (UTC−12). 23:59 AoE is 2:59 PM the next day in Cairo for Homeworks 1–3, and 1:59 PM for Homework 4, after Egypt left summer time on Oct 29.

---

## Session 1 · Data Quality & Preprocessing

**Lecturer:** Dr. Rafik Borji · **Recording sent:** Oct 4, 2026 (the lecture starts at 25:48 in the recording)

- **Recording:** [Zoom](https://kaust.zoom.us/rec/share/e25Xa7FaWsYYyuckYj9p-6zXEeVQ5hpOj4H-0FiQb36KDJjJ57N2PKhPYc4TdDL8.Ve08qkeszW7uys1O)
- **Course files:** [Session 1 on Drive](https://drive.google.com/drive/folders/1UbSlGNkFzRApEsgeJxrzjI6iCyIWXH3z), also copied into [sessions/session-1-data-preprocessing/](../sessions/session-1-data-preprocessing/): hackathon intro slides, lecture slides and detailed notes, and the `Assignment1` folder (brief, slides, notes and starter notebook).
- **Homework 1 · The Air-Quality Data Challenge** (100 + 10 points): clean a messy merge of 12 Beijing stations, build a leak-free virtual PM2.5 sensor without PM10, and prove the cleaning helps on the final test year.
  - **Brief:** [L1_Air_Quality_Assignment_Details.html](../sessions/session-1-data-preprocessing/Assignment1/L1_Air_Quality_Assignment_Details.html)
  - **Deliverable:** one executed notebook, `L1_Air_Quality_Data_Preprocessing_Notebook_<TeamName>.ipynb`
  - **Our solution:** [week1-data-preprocessing/](../week1-data-preprocessing/) · write-up: [assignment-1.md](assignment-1.md)

## Session 2 · Introduction to AI Methods

**Lecturer:** Dr. Rafik Borji · **Recording sent:** Oct 10, 2026

- **Recording:** [Zoom](https://kaust.zoom.us/rec/share/gittY1FHia_HvQmSu2BSoosEgwktmXc91iLNfumafC-PRixBdVOreXNvAiAhLL6l.wKafYOUAC9Zj6cXC)
- **Course files:** [Session 2 on Drive](https://drive.google.com/drive/folders/17fd3cXIx3c3ZCLW38luEN0NlwTNX9XVF): intro slides, *AI Methods Principles* slides and detailed notes, and the [Assignment2 folder](https://drive.google.com/drive/folders/1zWiDvXbNnX7WbEXbslwZwitkHgzitPzF) with the starter notebook.
- **Homework 2 · The AI Methods Shoot-out** (100 + 10 points): one model for a PM2.5 virtual sensor and an unhealthy-air alert. Leaderboard of ≥ 6 models, tuning, a cost-based alert threshold, pollution regimes by clustering, a neural network from scratch, a 24-hour forecast, and a model card.
  - **Brief:** Part B of the starter notebook, plus the Homework 2 email
  - **Our solution:** [week2-ai-methods/](../week2-ai-methods/) · write-up: [assignment-2.md](assignment-2.md)

## Session 3 · HPC & linear algebra

**Recording sent:** Oct 18, 2026

- **Recording:** [Zoom](https://kaust.zoom.us/rec/share/gfe91VMHx4eWJoGAWypkW5l3pKLDLEGXHeT8bgYfNH4z7W6GSEfDacpS8hAF6QfY.mTzPn3_6Pk1FwEnv)
- **Course files:** [Session 3 on Drive](https://drive.google.com/drive/folders/10EXf-R5ibpyjPkzAsoDPG6xwdrdpLds4): the HPC linear-algebra slides (*AKT26-HaT-HPCLA*), *Your First Day on AutoHPC* slides, and the [Assignment3 folder](https://drive.google.com/drive/folders/1aiG3Srxm8k519QwQmdiJA7ZVP8_FHHOm) with `L2_Cholesky_Performance_Julia_Notebook.ipynb`.
- **Homework 3 · Cholesky Speed Run** (100 + 10 points): make a Cholesky factorisation fast in Julia across 8 chapters (threads, tiled Cholesky, mixed precision, `@inbounds`/`@simd`, BLAS/LAPACK, GFlop/s and the roofline model, a final report card). 42 points are checked automatically and 58 by rubric.
  - **Our solution:** [week3-cholesky-julia/](../week3-cholesky-julia/)

## Session 4 · GPU programming with CUDA

**Lecturer:** Ahmad Abdelfattah · **Recording sent:** Oct 24, 2026

- **Recording:** [Zoom](https://kaust.zoom.us/rec/share/RU2NE4GC6X2v5pi7dD5iWiYT5ozUB0vmt7PU5dUVIe4KcAJdfbNu43Yy1PYA4Djh.vqs9jtdTQjhpbRm9)
- **Course files:** [Session 4 on Drive](https://drive.google.com/drive/folders/132nexb9GMLwRncJ-x1rKoOyBWZWeQaAs): *A Brief Introduction to GPU Kernel Development using CUDA C++* (`akt26_gpu_prog.pdf`, 36 slides) and the hackathon intro slides.
- **Starter code:** [abdelfattah83/akt26_gpu_dev](https://github.com/abdelfattah83/akt26_gpu_dev) (hello world, AXPY and dot product to practise; GER and batched GEMM are graded).
- **Homework 4 · CUDA: From Zero to Hero**: two kernels, explained on slides 29 and 31: a rank-1 update (GER) and a batched GEMM for small matrices. Submit the URL of a GitHub repository with both (slide 33). Use a CUDA laptop or Google Colab.
  - **Our solution:** [week4-cuda-kernels/](../week4-cuda-kernels/)

## Session 5 · Quantum computing for HPC

**Recording sent:** Oct 31, 2026

- **Recording:** [Zoom](https://kaust.zoom.us/rec/share/bTzIHBy59Oe2UONVvV_ogXIoU5Xslf7XL-9G1lr1rJF65wQOai5RCsi9C2oz_M_C.bAP_R_yzSVAztYlr)
- **Course files:** [Session 5 on Drive](https://drive.google.com/drive/folders/1bn174z7RPYuY-3r3hDM8WDiiW7oNgemj): *Quantum Computing for HPC: From Qubits to Wind Farms* and the session intro slides.
- **Homework:** none was set after Session 5.
