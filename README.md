# About

2024-1학기 자연어처리 수업에서 진행한 프로젝트의 일환으로, KoGPT2를 Supervised Fine Tuning & Reward Model Train 하는 코드입니다.

# KoGPT2 RLHF Pipeline (SFT + Reward Model) — Colab Optimized Version

This repository contains a full RLHF-style pipeline built on **KoGPT2**, including:

-   Supervised Fine-Tuning (SFT)
-   Reward Model Training (Preference Modeling)
-   Dataset merging and prompt formatting

> ⚠️ **This project is primarily optimized for Google Colab.**  
> Many parts of the code (data paths, environment setup, pip installs, drive mounting, etc.) are structured specifically for Colab execution.
>
> The folder layout and script examples provided in this repository are for _future expansion and reproducibility_, but the actual working implementation is inside the notebook (`rl_kogpt2.ipynb`).

---

## 🔥 Features

-   **Student (Policy) Model — KoGPT2**

    -   Fine-tuned using profanity → cleaned sentence pairs
    -   Custom instruction templates for Korean sentence style transformation

-   **Reward Model**

    -   KoGPT2 backbone + value head (scalar score)
    -   Trained on 3-way ranked datasets:
        -   Cleaned + emojis (best)
        -   Cleaned only (mid)
        -   Profanity (worst)
    -   Automatically converted into (chosen, rejected) pairs

-   **Colab-optimized pipeline**
    -   `pip install` commands integrated in notebook
    -   Google Drive path usage
    -   Executed/tested directly on a single Colab GPU
    -   Minimal configuration required

---

1. Open the notebook:

rl_kogpt2.ipynb

2. Follow the cells in order:

-   Environment setup
-   Dataset merging
-   SFT dataset preprocessing
-   Train KoGPT2 Student model
-   Prepare ranking dataset
-   Train Reward Model
-   Save/export models if needed

3. All code uses Colab-specific paths such as:

/content/drive/MyDrive/...
