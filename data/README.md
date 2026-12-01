# Data Directory

> ## ⚠️ The dataset is CONFIDENTIAL and is NOT included in this repository.

The clinical and MRI-derived data used in this study were collected at a medical scan center
and contain sensitive patient information. They cannot be shared, redistributed or uploaded.

- Place your own dataset at `data/raw/endometriosis_raw.csv` (this path is git-ignored).
- The expected column names and types are documented in [`../docs/DATASET.md`](../docs/DATASET.md).
- Any intermediate files produced by the notebook (`endometriosis_cleaned.csv`,
  `endometriosis_engineered.csv`, `split_*.csv`, ...) are also patient-level data and are
  git-ignored. **Do not remove those rules from `.gitignore`.**
