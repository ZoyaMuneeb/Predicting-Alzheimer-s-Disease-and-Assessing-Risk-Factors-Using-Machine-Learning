# 🧠 Predicting Alzheimer's Disease and Assessing Risk Factors Using Machine Learning

A machine learning project that applies and compares multiple classification algorithms to predict the onset of Alzheimer's Disease and identify the most significant clinical risk factors. Built as part of **CMP466 — Machine Learning** at the American University of Sharjah.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Research Questions](#research-questions)
- [Dataset](#dataset)
- [Models Implemented](#models-implemented)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running the Notebooks](#running-the-notebooks)
- [Results Summary](#results-summary)
- [Team](#team)

---

## Overview

Alzheimer's Disease is a progressive neurological disorder and the leading cause of dementia worldwide. Early and accurate prediction is critical for timely intervention. This project trains, tunes, and evaluates four classical machine learning classifiers on a clinical Alzheimer's dataset, comparing their performance to determine which model best predicts disease presence and which features are most predictive of risk.

The project goes beyond simple accuracy — models are evaluated using precision, recall, F1-score, and ROC curves to account for class imbalance and the clinical cost of false negatives in a medical setting.

---

## Research Questions

1. Which machine learning model best predicts the presence of Alzheimer's Disease?
2. Which clinical features are the strongest risk factor indicators?
3. How does hyperparameter tuning affect model performance across different classifiers?

---

## Dataset

The project uses a clinical Alzheimer's Disease dataset containing patient demographic, cognitive, and clinical features. Features include variables such as age, gender, education level, cognitive test scores, and other biomarkers relevant to Alzheimer's risk assessment.
https://www.kaggle.com/datasets/ankushpanday1/alzheimers-prediction-dataset-global
---

## Models Implemented

| Model | Notebook(s) | Key Hyperparameters Tuned |
|-------|------------|--------------------------|
| **K-Nearest Neighbours (KNN)** | `Alzheimer_s_KNN_Ahlam.ipynb` | k (number of neighbours), distance metric |
| **Decision Tree Classifier (DTC)** | `AD_DTC_MinSampleSplit-Insiyah.ipynb`, `Ahlam - DTC - min_imp_decrease.ipynb` | min_samples_split, min_impurity_decrease, max_depth |
| **Support Vector Machine (SVM)** | `Alzheimers_Dataset_SVM_Zoya.ipynb`, `Alzheimers_SVM_Zoya.ipynb` | Kernel type, C (regularisation), gamma |
| **Logistic Regression** | `AD_LogisticRegression-Insiyah.ipynb` | Regularisation strength, solver |
| **Feature Selection** | `ADFeatureSelection_REVISED.ipynb`, `AD_FeatureSelection-Insiyah.ipynb` | Recursive Feature Elimination, importance ranking |
| **Final Ensemble / Comparison** | `CMP466 Project_Habiba FINAL.ipynb` | Cross-model benchmarking |

---

## Project Structure

```
Predicting-Alzheimer-s-Disease.../
│
├── ADFeatureSelection_REVISED.ipynb        # Revised feature selection analysis
├── AD_DTC_MinSampleSplit-Insiyah.ipynb     # Decision Tree with min_samples_split tuning
├── AD_FeatureSelection-Insiyah.ipynb       # Feature selection experiments
├── AD_LogisticRegression-Insiyah.ipynb     # Logistic Regression classifier
├── Ahlam - DTC - min_imp_decrease.ipynb    # Decision Tree with min_impurity_decrease tuning
├── Alzheimer_s_KNN_Ahlam.ipynb             # K-Nearest Neighbours classifier
├── Alzheimers_Dataset_SVM_Zoya.ipynb       # SVM on full dataset
├── Alzheimers_SVM_Zoya.ipynb               # SVM with hyperparameter tuning
├── CMP466 Project_Habiba FINAL.ipynb       # Final comparison and results
└── README.md                               # This file
```

---

## Getting Started

### Prerequisites

You need **Python 3.8+** and **Jupyter Notebook** or **JupyterLab** installed.

**Option A — Install via pip:**
```bash
pip install jupyter scikit-learn pandas numpy matplotlib seaborn
```

**Option B — Install via Anaconda (recommended for beginners):**

Download and install [Anaconda](https://www.anaconda.com/download) — it comes with Jupyter and all required libraries pre-installed.

---

### Clone the Repository

```bash
git clone https://github.com/ZoyaMuneeb/Predicting-Alzheimer-s-Disease-and-Assessing-Risk-Factors-Using-Machine-Learning.git
cd Predicting-Alzheimer-s-Disease-and-Assessing-Risk-Factors-Using-Machine-Learning
```

---

## Running the Notebooks

**1. Launch Jupyter:**
```bash
jupyter notebook
```

This opens a browser tab showing all the notebooks in the folder.

**2. Recommended reading order:**

| Step | Notebook | Purpose |
|------|----------|---------|
| 1 | `ADFeatureSelection_REVISED.ipynb` | Start here — understand which features matter most |
| 2 | `Alzheimer_s_KNN_Ahlam.ipynb` | KNN baseline model |
| 3 | `AD_DTC_MinSampleSplit-Insiyah.ipynb` | Decision Tree exploration |
| 4 | `Ahlam - DTC - min_imp_decrease.ipynb` | Decision Tree with alternate tuning |
| 5 | `AD_LogisticRegression-Insiyah.ipynb` | Logistic Regression |
| 6 | `Alzheimers_Dataset_SVM_Zoya.ipynb` | SVM on dataset |
| 7 | `Alzheimers_SVM_Zoya.ipynb` | SVM tuned |
| 8 | `CMP466 Project_Habiba FINAL.ipynb` | Final comparison — read this for the full picture |

**3. Run all cells:**

Inside any notebook, click **Kernel → Restart & Run All** to execute every cell from top to bottom.

---

## Results Summary

Four classifiers were trained, tuned, and evaluated on the same Alzheimer's dataset. Models were assessed on:

- **Accuracy** — overall correct predictions
- **Precision & Recall** — especially important given the cost of missed diagnoses (false negatives)
- **F1-Score** — harmonic mean of precision and recall, balancing both
- **ROC-AUC** — model's ability to distinguish between classes across thresholds
- **Feature Importance** — which clinical variables most strongly predict Alzheimer's risk

> Full results, confusion matrices, ROC curves, and feature importance plots are available inside `CMP466 Project_Habiba FINAL.ipynb`.

---

## Team

This was a collaborative group project by Zoya, Insiyah, Ahlam and Habiba for **CMP466 — Machine Learning** at the American University of Sharjah.


---

**Zoya Muneeb**  
Computer Engineering Graduate, American University of Sharjah  
[linkedin.com/in/zoya-muneeb](https://www.linkedin.com/in/zoya-muneeb/) · [github.com/ZoyaMuneeb](https://github.com/ZoyaMuneeb)
