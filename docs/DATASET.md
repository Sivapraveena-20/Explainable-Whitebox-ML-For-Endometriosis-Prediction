# Dataset Description

## Confidentiality Statement

> The dataset used in this project was collected from a **medical scan center** and is
> **strictly confidential**. It contains sensitive patient health information and therefore:
>
> - it is **not included** in this repository,
> - it **cannot be shared**, redistributed or published,
> - no patient-level rows, screenshots or derived patient-level files may be committed.
>
> Only the **schema** below is documented so that others can reproduce the pipeline on their own,
> similar data.

Patient identifiers (`Patient_ID`) are dropped in the first preprocessing step and are never used as a feature.

## Expected File

```
data/raw/endometriosis_raw.csv      (git-ignored)
```

## Schema (as used by the notebook)

**Identifier (dropped):** `Patient_ID`

**21 original input variables**

| Group | Column | Type |
|-------|--------|------|
| Demographic | `Age` | numeric |
| Demographic | `BMI` | category: `lean`, `low`, `normal`, `high` (ordinal-encoded 0 to 3) |
| Pain | `Dysmenorrhea` | ordinal score (engineered feature assumes a 0 to 3 scale) |
| Pain | `Chronic Pelvic Pain` | ordinal score (engineered feature assumes a 0 to 10 scale) |
| Pain | `Duration of Pelvic Pain` | numeric |
| Symptoms | `Heavy Menstrual Bleeding` | binary (0/1) |
| Symptoms | `Menstrual Cycle Irregularity` | binary (0/1) |
| Symptoms | `Dyspareunia` | binary (0/1) |
| Symptoms | `Dyschezia` | binary (0/1) |
| Symptoms | `Dysuria` | binary (0/1) |
| Fertility | `History of Infertility` | binary (0/1) |
| Fertility | `Duration of Infertility` | numeric (years) |
| Lesion | `Lesion Type` | categorical (label-encoded) |
| Lesion | `Lesion Location` | categorical (label-encoded) |
| Lesion | `Number of Lesions` | integer |
| Lesion | `Largest Lesion Height (mm)` | numeric |
| Lesion | `Largest Lesion Width (mm)` | numeric |
| Lesion | `Largest Lesion Area (mm^2)` | numeric |
| MRI | `presence of Endometriosis on MRI` | binary (0/1) |
| MRI | `presence of T1 Hyperintensity` | binary (0/1) |
| MRI | `presence of T2 Shading` | binary (0/1) |

**Targets**

| Column | Type | Role |
|--------|------|------|
| `Endometriosis Diagnosis` | binary (0/1) | Primary target |
| `Stage` | integer, multi-class | Secondary target (excluded from input features) |

## Derived Files (also confidential)

The notebook writes these next to itself. All are patient-level and git-ignored:

`endometriosis_cleaned.csv`, `endometriosis_cleaned_scaled.csv`, `endometriosis_engineered.csv`,
`endometriosis_top_features.csv`, `split_train_diagnosis.csv`, `split_test_diagnosis.csv`,
`split_train_stage.csv`, `split_test_stage.csv`, and the `*_interpretability_*.csv` result tables.

## Ethics Note

Add here (before submission) the name of the institution that provided the data, the ethics
committee / IRB approval or waiver reference, and confirmation that the data were de-identified.
