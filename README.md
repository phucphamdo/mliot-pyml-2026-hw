# Numerical Optimization, Exploratory Data Analysis & Machine Learning Coursework

[![Institution](https://img.shields.io/badge/HCMUT_(VNU--HCM)-Machine_Learning_%26_IoT_Lab-0284C7?style=flat-square)](https://github.com/mliotlab)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](./requirements.txt)
[![Stack](https://img.shields.io/badge/Scientific_Stack-NumPy_%7C_Pandas_%7C_Matplotlib_%7C_Scikit--Learn-013243?style=flat-square&logo=numpy&logoColor=white)](./week02)

## Overview

This repository documents mathematical derivations, first-principles optimization algorithms, exploratory data analysis (EDA) pipelines, and supervised machine learning experiments developed during the **Python & Machine Learning Intensive Program (2026)** at the **Machine Learning & IoT Lab (MLIoT Lab — Ho Chi Minh City University of Technology, VNU-HCM)**.

---

## Implemented Modules

| Module | Topic | Mathematical & Algorithmic Scope |
| :---: | :--- | :--- |
| **[`week01/`](./week01)** | **Mathematical Foundations** | Vectorized linear algebra, calculus prerequisites, and Python scientific computing fundamentals. |
| **[`week02/gradient-descent-hw/`](./week02/gradient-descent-hw)** | **First-Principles Gradient Descent** | Analytical gradient derivation, learning-rate convergence dynamics ($\theta_{t+1} = \theta_t - \eta \nabla_{\theta}\mathcal{L}(\theta_t)$), loss landscape trajectory visualization, and numerical stability analysis in pure `NumPy`. |
| **[`week02/numpy-pandas-eda-hw/`](./week02/numpy-pandas-eda-hw)** | **Multivariate Data Engineering & EDA** | Missing-data imputation, schema normalization (`data_dictionary.md`), statistical distribution profiling, and feature correlation analysis on the raw Automobile dataset (`automobile_raw.csv`). |
| **[`week03/`](./week03)** | **Supervised Classification Pipeline** | End-to-end preprocessing, categorical encoding, feature engineering, and classification evaluation on the Titanic survival benchmark (`baitap_buoi5_titanic.ipynb`). |

---

## Environment Setup & Reproduction

```bash
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab
```

---

## Academic Context

- **Institution:** Machine Learning & IoT Lab (MLIoT Lab) — Ho Chi Minh City University of Technology (HCMUT – VNU-HCM)
- **Upstream Curriculum:** [`mliotlab/mliot-pyml-2026-hw`](https://github.com/mliotlab/mliot-pyml-2026-hw)
