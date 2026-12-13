# FraudLens

**Spot fraudulent Medicare providers from their claims data.**

FraudLens is an end-to-end machine learning pipeline that flags Medicare providers likely to be committing fraud. It works from beneficiary demographics, inpatient and outpatient claims, and provider-level fraud labels (`PotentialFraud`).

## What it does

- Data quality assessment and exploratory data analysis
- Provider-level feature engineering from raw claims
- Handling of severe class imbalance (SMOTE + class weighting)
- Model selection and evaluation on imbalance-aware metrics
- Error analysis of false positives and false negatives

## Results

The best model is **Logistic Regression**:

| Metric | Score |
|---|---|
| PR-AUC | 0.743 |
| Recall | 0.861 |
| F1-score | 0.592 |
| ROC-AUC | 0.952 |

It was chosen for its strong imbalanced-data performance, interpretability, auditability and stable cross-validation results.

| Model | PR-AUC | Notes |
|---|---|---|
| Random Forest | 0.699 | Strong precision, robust, less interpretable |
| Gradient Boosting | 0.712 | High recall, moderate precision |
| Decision Tree | 0.520 | Overfits easily, baseline only |
| SVM | 0.474 | Very high recall but poor precision |

## Error analysis

- **False positives** (legitimate providers flagged) tend to have unusually high average reimbursement, abnormal inpatient ratios, or a heavy chronic-condition patient mix.
- **False negatives** (fraud missed) look statistically "normal", with reimbursement patterns close to legitimate providers.

These point to where future features can improve detection.

## Tech stack

Python 3.10+, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, imbalanced-learn.

## Team

Youssef Wael, Omar Hefny, Ahmed Tamer, Jumana Hanafy.
