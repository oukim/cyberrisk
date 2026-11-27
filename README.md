# CyberRisk — Insider Threat Detection

## Overview

CyberRisk is a machine-learning project that flags employees whose behaviour looks like an insider threat. Jupyter notebooks clean the data, engineer features and train the model. A Streamlit dashboard then lets you explore the data, simulate an employee profile and review model performance.

## Problem / Goal

Insider threats such as data exfiltration or document destruction are rare and hard to spot by hand. The goal is a binary classifier (`is_malicious`) that detects as many malicious cases as possible on a heavily imbalanced dataset (about 5.4% positive). Recall on the malicious class is the main focus.

## Dataset

- File: `data/insider_threat_clean_dataset.csv`, with 118,614 rows and 22 columns.
- Feature groups:
  - **Employee profile:** department, campus, position, seniority, classification, contractor status, criminal or medical history, origin country.
  - **Printing activity:** total pages and off-hours pages.
  - **File destruction:** files burned, and files burned from another source.
  - **Travel:** abroad flag, trip day, country hostility level.
  - **Physical access:** entries, unique campuses, late exits, weekend entries.
- Target: `is_malicious` (0 / 1).
- Source: _add dataset source here_

## Approach & techniques

1. **Cleaning** (`ML/nettoyage.ipynb`): checks for duplicates, fixes column types, and clips outliers at the 1st and 99th percentiles. Categorical encoding waits until after the train/test split to avoid data leakage.
2. **EDA** (`ML/eda.ipynb`): looks at distributions, class balance and correlations (pandas, matplotlib, seaborn).
3. **Feature engineering** (`ML/feature_engineering.ipynb`):
   - Adds domain features: `off_hours_print_ratio`, `burn_intensity`, `is_high_risk_traveler`, `activity_score` and `data_exfiltration_score`.
   - Drops features that barely correlate with the target (|r| < 0.03) and features that are redundant with another feature (r > 0.90).
4. **Training** (`ML/entrainement.ipynb`):
   - Stratified 75/25 train/test split.
   - Frequency encoding for high-cardinality columns (position, origin country).
   - A scikit-learn `Pipeline` with a `ColumnTransformer` (`OneHotEncoder` and `StandardScaler`).
   - `LogisticRegression` with `class_weight="balanced"`, compared across C = 0.1, 1.0 and 10.0. The best model by F1 is kept.
   - The pipeline is saved with `joblib` (`models/pipeline.pkl`), with metrics and plot data stored as JSON.
5. **Dashboard** (`app.py`): a Streamlit and Plotly app with four pages:
   - **Analyse:** dataset overview.
   - **Simulation:** predicts the risk for a profile you enter.
   - **Filtration:** filters the data and exports it to CSV.
   - **Performance:** confusion matrix, ROC curve and feature importance.

## How to run

```bash
git clone https://github.com/oukim/cyberrisk.git
cd cyberrisk
pip install -r requirements.txt

# Launch the dashboard (uses the pre-trained models/pipeline.pkl)
streamlit run app.py

# Optional: re-run the ML pipeline, in this order
jupyter notebook ML/   # nettoyage → eda → feature_engineering → entrainement
```

## Results

These are test-set results (29,654 rows) from `models/metrics.json`:

| Model | Accuracy | Precision | Recall | F1 | AUC-ROC |
|---|:-:|:-:|:-:|:-:|:-:|
| **Logistic Regression, C=0.1 (selected)** | 0.854 | 0.236 | 0.765 | 0.360 | 0.874 |
| Logistic Regression, C=1.0 | 0.853 | 0.235 | 0.765 | 0.360 | 0.874 |
| Logistic Regression, C=10.0 | 0.853 | 0.235 | 0.766 | 0.360 | 0.874 |

Confusion matrix of the selected model:
- **Malicious cases:** 1,221 of 1,597 detected; 376 missed.
- **Normal cases:** 3,958 wrongly flagged as malicious, out of 28,057.

The model favours recall over precision: it catches most threats but produces many false alerts. Next steps include tuning the decision threshold and trying non-linear models.

## Tech stack

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter · Streamlit · Plotly · joblib
