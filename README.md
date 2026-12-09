# Cookie Cats: A/B test of gate placement

Analysis of an open mobile-game A/B test: test validity check (SRM), effect on day-1 and day-7 retention with confidence intervals, product decision and limitations.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aleksandr-shcherbakov/cookie-cats-ab-test/blob/main/cookie_cats_analysis.ipynb)

## Task
Compare two versions of the game: gate at level 30 (gate_30, control) and at level 40 (gate_40, test). Decide whether the gate should be moved.

## Data
Mobile Games A/B Testing - Cookie Cats (Kaggle). Fields: userid, version, sum_gamerounds, retention_1, retention_7.
Download `cookie_cats.csv` from Kaggle and put it next to the notebook (in Colab, a file picker will ask for it).

## How to run
1. Click "Open in Colab".
2. Runtime → Run all, and upload `cookie_cats.csv` when asked.

## What's inside
- data integrity checks and SRM;
- z-test, normal and bootstrap confidence intervals, Beta-Binomial;
- MDE and correction for the two primary metrics;
- secondary metric (game rounds) with outliers removed, Mann-Whitney test;
- decision and limitations.

This is a learning exercise on public data, not the result of work on a real game project.

Author: Aleksandr Shcherbakov, [LinkedIn](https://www.linkedin.com/in/aleksandrshcherbakov)
