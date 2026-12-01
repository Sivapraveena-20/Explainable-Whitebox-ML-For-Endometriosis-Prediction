# Explainable White-Box Machine Learning for Endometriosis Prediction

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-research%20prototype-orange)
![Data](https://img.shields.io/badge/dataset-confidential%20(not%20included)-red)

A transparent, clinician-friendly machine learning pipeline that predicts the presence of
**endometriosis** from clinical symptoms and MRI-derived imaging features using
**white-box (interpretable) models**, so every prediction can be traced back to medically
meaningful reasoning.

---

## ⚠️ Important Notices

**1. Confidential dataset.**
The dataset used in this project was collected at a medical **scan center and is confidential**.
It contains sensitive patient information and **is not included in this repository** and cannot
be shared on request. Only the source code, documentation and (optionally) aggregate,
non-identifiable results are published. See [`docs/DATASET.md`](docs/DATASET.md) for the expected
schema so the pipeline can be reproduced on your own data.

**2. Not a medical device.**
This is an academic research prototype. It must **not** be used for real diagnosis or treatment
decisions. Any clinical use would require external validation, ethical approval and regulatory
clearance.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Problem Statement](#problem-statement)
3. [Objectives](#objectives)
4. [Methodology](#methodology)
5. [Models](#models)
6. [Repository Structure](#repository-structure)
7. [Getting Started](#getting-started)
8. [Reported Results](#reported-results)
9. [Limitations and Future Work](#limitations-and-future-work)
10. [Expected Outcomes](#expected-outcomes)
11. [References](#references)
12. [Citation, License and Contact](#citation-license-and-contact)

---

## Introduction

Endometriosis is an often-painful condition in which tissue similar to the inner lining of the
uterus grows outside the uterus. It commonly affects the ovaries, fallopian tubes and the tissue
lining the pelvis. Diagnosis is frequently delayed, symptoms overlap with other conditions, and
definitive confirmation often needs an invasive procedure.

Most machine learning work on endometriosis optimises accuracy and relies on black-box models.
Clinicians are understandably reluctant to trust predictions they cannot inspect. This project
therefore uses **explainable AI, specifically white-box models**, whose decision process can be
read, audited and discussed with gynecologists and radiologists.

## Problem Statement

Endometriosis diagnosis suffers from (i) long diagnostic delay, (ii) symptom overlap with other
pelvic disorders and (iii) reliance on invasive confirmation. Existing ML approaches mostly
prioritise predictive accuracy over interpretability, which limits clinical trust and adoption.

**The problem addressed here:** *can we predict endometriosis from routinely available clinical
and MRI-derived features using models that are transparent by design, while keeping performance
competitive, and can we extract medically meaningful rules from them?*

A fuller write-up is in [`docs/PROBLEM_STATEMENT.md`](docs/PROBLEM_STATEMENT.md).

## Objectives

1. Design a white-box machine learning model that provides transparent and understandable predictions.
2. Compare interpretable model performance with traditional black-box approaches.
3. Document medically meaningful rules that can aid clinicians in early risk assessment.

## Methodology

The full pipeline lives in
[`notebooks/endometriosis_whitebox_pipeline.ipynb`](notebooks/endometriosis_whitebox_pipeline.ipynb).

```
Raw clinical + MRI data (confidential)
        │
        ▼
1. Cleaning & preprocessing   → missing values, duplicates, categorical fixes, dtype casting,
        │                       IQR outlier capping, encoding, scaling
        ▼
2. Exploratory data analysis  → distributions, correlations, class balance
        │
        ▼
3. Feature engineering        → 21 original variables + 10 domain-informed features = 31
        │
        ▼
4. Feature selection          → 6 methods aggregated by average rank → top 12 features
        │
        ▼
5. Stratified 80/20 split     → random_state = 42, for Diagnosis and for Stage
        │
        ▼
6. Interpretable models       → train, 5-fold stratified CV, evaluate, explain
        │
        ▼
7. Comparison & rules         → metrics, coefficients, shape functions, trees, IF-THEN rules
```

### Targets
- **Endometriosis Diagnosis** (binary: 0 = absent, 1 = present), the main task.
- **Stage** (multi-class), a secondary task. `Stage` is excluded from the input features to avoid leakage.

### Feature engineering (10 domain-informed features)

| # | Feature | Technique | Definition |
|---|---------|-----------|------------|
| 1 | `Lesion_Volume_Proxy` | Interaction / ratio | Lesion area × lesion height |
| 2 | `Lesion_Aspect_Ratio` | Ratio | Lesion height ÷ lesion width |
| 3 | `MRI_Imaging_Score` | Composite | MRI positive + T1 hyperintensity + T2 shading (0 to 3) |
| 4 | `Symptom_Burden_Score` | Composite | Sum of 5 binary symptoms (0 to 5) |
| 5 | `Pain_Composite_Score` | Composite | Normalised dysmenorrhea + chronic pelvic pain + pain duration |
| 6 | `Infertility_Risk_Flag` | Binary flag | History of infertility **or** infertility duration > 2 years |
| 7 | `Age_Group` | Discretisation | `<25`, `25–35`, `35–45`, `>45` |
| 8 | `Lesion_Size_Category` | Discretisation | Small / medium / large (area tertiles) |
| 9 | `MRI_x_LesionArea` | Interaction | MRI positivity × lesion area |
| 10 | `Pain_x_Dysmenorrhea` | Interaction | Chronic pelvic pain × dysmenorrhea |

### Feature selection (6 methods)
ANOVA F-score, Mutual Information, Random Forest importance, Gradient Boosting importance,
Lasso (L1) and Recursive Feature Elimination (RFE). The six rankings are averaged and the
**top 12 features** are kept.

## Models

| Role | Model | Why it is interpretable |
|------|-------|-------------------------|
| Core | **Logistic Regression** | Coefficients and odds ratios per feature |
| Core | **Symbolic Regression** (`gplearn`) | Outputs an explicit mathematical expression |
| Core | **Linear SVM** | Linear weights per feature |
| Additional | **Explainable Boosting Machine** (`interpret`) | Additive shape functions per feature |
| Additional | **Decision Tree** | Human-readable splits (depth tuned with GridSearchCV) |
| Additional | **RIPPER** (`wittgenstein`) | Compact IF-THEN clinical rules |
| Additional | **Linear Discriminant Analysis** | Linear discriminant coefficients and class means |

Evaluation: Accuracy, Precision, Recall, F1-score, confusion matrix, ROC-AUC and
5-fold stratified cross-validation. Class imbalance is handled with `class_weight="balanced"`.


## Reported Results

Values below are the figures recorded in the notebook's comparison cells (test set,
rounded to two decimals). They should be re-verified against a fresh run on your data before
being quoted in the paper.

**Task 1: Endometriosis Diagnosis (binary)**

| Model | Accuracy | Precision | Recall | F1 |
|-------|:-------:|:--------:|:-----:|:--:|
| Logistic Regression | 0.95 | 0.98 | 0.95 | 0.96 |
| Linear SVM | 0.95 | 0.98 | 0.95 | 0.96 |
| Symbolic Regression | 0.97 | 0.98 | 0.98 | 0.98 |
| Explainable Boosting Machine | 0.92 | 0.94 | 0.95 | 0.94 |
| Decision Tree | 0.90 | 0.91 | 0.92 | 0.95 |

**Task 2: Stage prediction (multi-class)**

| Model | Accuracy | Precision | Recall | F1 |
|-------|:-------:|:--------:|:-----:|:--:|
| Logistic Regression | 0.71 | 0.95 | 0.95 | 0.95 |
| Linear SVM | 0.75 | 0.95 | 0.98 | 0.97 |
| Symbolic Regression | 0.67 | 0.91 | 0.98 | 0.94 |

Takeaway: simple, transparent models reach strong diagnosis performance, with Symbolic
Regression best on the headline metrics, while multi-class staging is clearly harder.

## Limitations and Future Work

Being upfront about these will strengthen the paper:

- **Single-source, confidential dataset.** No external validation; generalisability is unknown.
- **Possible preprocessing leakage.** Outlier capping, scaling and feature selection are fitted on
  the full dataset *before* the train/test split. Moving these steps inside a cross-validation
  `Pipeline` (fit on training folds only) would give a cleaner estimate.
- **Black-box baseline.** Objective 2 calls for comparison with black-box models. Random Forest
  and Gradient Boosting are currently used for feature ranking only; evaluating them as
  classifiers on the same split would complete the comparison.
- **Close-to-label features.** MRI-derived findings are strongly related to the diagnosis itself;
  an ablation using symptom-only features would show how well early, non-imaging screening works.
- **Metric reporting.** Comparison plots use hard-coded metric values; export them
  programmatically from the model cells for reproducibility.
- **Next steps:** calibration curves, confidence intervals, clinician review of extracted rules,
  and a lightweight clinical decision-support interface.

## Expected Outcomes

- Reduced dependence on black-box deep learning approaches
- Improved trust and adoption among gynecologists and radiologists
- Support for early, non-invasive clinical decision-making
- Applicability as a clinical decision-support system
- High potential for publication in a peer-reviewed journal


