# MIMIC-IV ICU Mortality Prediction

A clinical machine learning pipeline for predicting in-hospital mortality of ICU patients using real-world MIMIC-IV data, built with XGBoost and SHAP, with a survival-analysis extension (Kaplan-Meier and Cox proportional hazards).

## Dataset

**MIMIC-IV v3.1**: a restricted-access clinical database containing 94,458 ICU stays (65,366 patients) at Beth Israel Deaconess Medical Center. Access requires PhysioNet credentialing and CITI human research training.

## Notebooks

- [Classifier notebook](Notebooks/mimic-iv-mortality-prediction.ipynb)
- [Survival analysis notebook](Notebooks/MIMIC_IV_Survival_Analysis.ipynb)

## Pipeline

- Features extracted via SQL on Google BigQuery, joining 8 clinical tables
- Dropped 32 features with >70% missing values, and one constant column (`sepsis3`)
- Removed ICU length of stay (`los`), which is only known after the stay ends and leaks the outcome
- **Patient-wise 80/20 train/test split** (`GroupShuffleSplit` on `subject_id`): 75,502 training stays (52,292 patients) and 18,956 test stays (13,074 patients), with no patient in both sets
- Median imputation for numerical features and mode for categorical features, **fitted on the training set only**
- One-hot encoding for low-cardinality categoricals, label encoding for race
- Class imbalance (88% survived, 12% died): `scale_pos_weight` for XGBoost, `class_weight='balanced'` for logistic regression
- Compared each model with and without the SOFA composite scores to test raw-feature predictiveness
- 95% confidence intervals from 500 bootstrap resamples of test *patients* (stays from the same patient are correlated); model comparisons use paired resamples

## Models

All results are on the patient-wise test set, without `los`. Classification metrics use a 0.5 threshold with no tuning.

| Model | AUC-ROC (95% CI) | PR-AUC | Died recall | Died precision | Macro F1 |
|---|---|---|---|---|---|
| Logistic regression, no SOFA (baseline) | 0.879 (0.871-0.886) | 0.556 | 79% | 35% | 0.68 |
| **XGBoost, no SOFA** | **0.906 (0.898-0.912)** | **0.637** | 75% | 43% | 0.73 |

For reference, the same models with the SOFA scores included: logistic regression 0.883 (0.875-0.890) and XGBoost 0.907 (0.900-0.913).

## Key Finding

Removing the SOFA composite organ-failure scores did not measurably change XGBoost's AUC-ROC (with minus without SOFA: +0.0012, 95% CI -0.0005 to +0.0029; the interval includes zero). This suggests tree-based models learn organ-failure patterns from raw vitals and labs, consistent with the WiDS Datathon 2020 project. XGBoost outperformed logistic regression by 0.027 AUC-ROC (95% CI 0.022-0.032) with both models using the same features.

An earlier version of this project included `los` as a feature. It is only known after the stay ends, so it leaks the outcome. It was removed, together with moving to a patient-wise split, and all figures here come from the corrected pipeline.

## Calibration

Class weighting distorts predicted probabilities, so calibration was checked on an unweighted XGBoost model (no SOFA, no `los`): AUC-ROC 0.910, Brier score 0.0645 (about 0.104 for always predicting the base rate). Predicted and observed mortality agree closely across the range, with slight overestimation in the highest-risk decile.

![Calibration](figures/calibration_xgb.png)

## SHAP Analysis

SHAP values for the XGBoost model (no SOFA, no `los`) on 2,000 randomly sampled test stays show the model relies on clinically plausible features:

![SHAP Summary](figures/shap_summary_mimic_corrected.png)

- **Age**: older patients have higher predicted mortality
- **GCS components (verbal, motor, eyes)**: lower consciousness scores raise predicted mortality
- **Respiratory rate**: higher mean rate raises predicted risk
- **Urine output**: low output raises predicted risk
- **BUN, WBC, SpO2 (minimum)**: abnormal values push predictions up
- **Ventilation on day 1**: raises predicted risk
- **CVICU admission and same-day surgical admission**: strongest risk-lowering features; these likely reflect patient selection (planned, lower-risk cases) rather than a protective effect

SHAP describes what the model relies on, not causal effects.

## Survival analysis (in-hospital mortality)

As an extension of the classification model, I added a time-to-event analysis (Kaplan-Meier and Cox proportional hazards, `lifelines`) on a cohort rebuilt from scratch in BigQuery.

### Cohort

MIMIC-IV v3.1, first ICU stay per admission, with a 24-hour landmark (features are first-day aggregates, so follow-up starts at hour 24) and 30-day administrative censoring. Discharge alive is treated as censoring.

- 81,100 admissions (62,460 patients), 7,281 in-hospital deaths (9.0%)
- Before restricting to first stays, 4,481 of 94,458 ICU stays (4.7%) ended within 24 h, including 2,044 of 11,350 in-hospital deaths (18.0%). Results therefore describe patients who survive the first ICU day.
- The classifier uses all 94,458 stays (12.0% mortality), while the survival cohort uses first stays that survive the first day (9.0%), which explains the different death rates.
- Data quality: 14 stays lack ICU outtime/LOS and were retained (neither is used). For deaths with a missing death time, discharge time was used.
- Repeated admissions by the same patient are handled with clustered standard errors.

### Kaplan-Meier

Overall survival at day 7 / 14 / 30: 0.922 / 0.847 / 0.718.

![Kaplan-Meier by day-1 SOFA group](figures/km_sofa.png)

Survival by day-1 SOFA group (0-2, 3-4, 5-8, 9+; n = 29,026 / 20,140 / 23,051 / 8,883). Curves are ordered by severity (log-rank chi-square = 2,810, 3 df, p < 0.001). Crude 30-day in-hospital death proportions: 3.0% / 6.0% / 11.1% / 29.9%.

Because discharge is treated as censoring, Kaplan-Meier understates absolute survival (the 9+ curve ends near 0.56, while 29.9% of that group died). The curves are best used to compare groups; absolute risk would need a cumulative-incidence (Aalen-Johansen) estimate, which is future work.

### Cox proportional hazards

14 covariates chosen from the SHAP ranking of an earlier version of the classifier; the list differs slightly from the final top 15 (for example, only GCS motor is included). Patient-wise 80/20 split (train 64,699 / test 16,401 admissions). Preprocessing: log1p on urine output, BUN and WBC; winsorized at the 0.5th and 99.5th training percentiles; median imputation; standardization of continuous variables. Penalizer 0.01. Held-out concordance: 0.807.

![Cox hazard ratios](figures/cox_forest.png)

| Covariate | HR (95% CI) |
|---|---|
| Age | 1.42 (1.38-1.46) |
| GCS motor | 0.75 (0.74-0.77) |
| Urine output (log) | 0.83 (0.81-0.85) |
| Respiratory rate (mean) | 1.18 (1.15-1.21) |
| BUN max (log) | 1.19 (1.16-1.22) |
| SpO2 min | 0.89 (0.87-0.91) |
| WBC min (log) | 1.07 (1.04-1.09) |
| Hemoglobin max | 0.94 (0.92-0.97) |
| Heart rate (mean) | 1.16 (1.13-1.19) |
| Systolic BP (mean) | 0.89 (0.87-0.91) |
| Temperature min | 0.88 (0.86-0.90) |
| Ventilated on day 1 | 1.42 (1.33-1.52) |
| CVICU admission | 0.40 (0.37-0.43) |
| Same-day surgical admission | 0.39 (0.36-0.43) |

Continuous variables: hazard ratio per 1 SD. Binary variables: yes vs no. All estimates are adjusted associations, not causal effects. CVICU and same-day surgical admissions likely reflect patient selection (planned, lower-risk cases).

### Proportional-hazards check

Schoenfeld-residual tests on a 10,000-patient subsample. `gcs_motor` shows a clear violation: its protective association is strongest early and weakens later in the stay. Urine output, heart rate, respiratory rate and SpO2 show weaker evidence. Their hazard ratios should be read as time-averaged effects over the 30-day window.

## Limitations

- Single-centre data (Beth Israel Deaconess), single train/test split, no external validation
- Classifier uses first-day aggregates; for the 4.7% of stays ending within 24 h these are computed from partial data
- Discharge is a competing event; Kaplan-Meier and Cox treat it as censoring
- Survival models use only first-day features (no time-varying covariates) and first ICU stay per admission only
- Hazard ratios for variables that violate proportional hazards are averages

## Future work

Aalen-Johansen cumulative incidence by SOFA group; Cox models split by time window (days 0-7 vs later); time-varying covariates; re-deriving the Cox covariate list from the final classifier's SHAP ranking.

## Related Projects

[WiDS Datathon 2020 ICU Mortality Prediction](https://github.com/Adyan213/WiDS-Datathon-2020-Mortality-Prediction): a related project on a pre-packaged clinical dataset showing consistent findings across APACHE score removal.

## Tech Stack

Python, XGBoost, scikit-learn, SHAP, pandas, Google BigQuery, SQL, lifelines
