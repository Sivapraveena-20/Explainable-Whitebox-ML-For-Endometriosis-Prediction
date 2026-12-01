# Problem Statement, Objectives and Expected Outcomes

## 1. Background

Endometriosis is a chronic, often painful condition in which tissue similar to the inner lining
of the uterus grows outside the uterus, commonly on the ovaries, fallopian tubes and the tissue
lining the pelvis. It affects quality of life and fertility, and diagnosis is frequently delayed.

## 2. The Problem

| Challenge | Impact |
|-----------|--------|
| **Delayed diagnosis** | Patients live with pain and complications for years before a diagnosis |
| **Symptom overlap** | Pelvic pain, dysmenorrhea and bowel/urinary symptoms are shared with other disorders |
| **Invasive confirmation** | Definitive confirmation often requires laparoscopy, adding cost and risk |
| **Black-box AI** | Recent ML studies emphasise accuracy over interpretability, so clinicians cannot verify *why* a prediction was made |

Because of the last point, even highly accurate models struggle to earn the trust of
gynecologists and radiologists, which blocks real-world adoption.

## 3. Problem Statement

> To build a **transparent, white-box machine learning framework** that predicts the presence of
> endometriosis from **clinical and MRI-derived features**, achieves performance competitive with
> black-box approaches, and exposes its reasoning as **medically meaningful rules** that clinicians
> can inspect, challenge and trust.

## 4. Why White-Box Models?

A white-box model lets a clinician see exactly how each input (for example symptom burden, MRI
findings or lesion size) moves the prediction. This enables auditing, error analysis, discussion
with medical practitioners and, ultimately, trust, which is a prerequisite for clinical decision support.

## 5. Objectives

1. **Design** a white-box machine learning model that provides transparent and understandable predictions.
2. **Compare** interpretable model performance with traditional black-box approaches.
3. **Document** medically meaningful rules that can aid clinicians in early risk assessment.

### Supporting technical goals
- Engineer **domain-informed features** (ratios, composite symptom scores, discretised variables,
  interaction terms) that improve prediction without sacrificing interpretability.
- Apply **six feature-selection methods** and aggregate them to find the most predictive subset.
- Evaluate three core interpretable algorithms (Logistic Regression, Symbolic Regression, Linear SVM)
  alongside additional white-box models (EBM, Decision Tree, RIPPER, LDA).

## 6. Scope

**In scope:** binary diagnosis prediction and multi-class stage prediction using tabular clinical
and MRI-derived features; interpretability analysis; rule extraction.

**Out of scope:** raw image analysis / deep learning on scans, deployment as a certified medical
device, prospective clinical trials.

## 7. Expected Outcomes

- Reduced dependence on black-box deep learning approaches
- Improved trust and adoption among gynecologists and radiologists
- Support for early, non-invasive clinical decision-making
- Applicability as a clinical decision-support system
- High potential for publication in a peer-reviewed journal

## 8. Data Confidentiality

The dataset was collected at a medical scan center and is **confidential**. It is not distributed
with this repository. See [`DATASET.md`](DATASET.md).
