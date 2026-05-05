# Employee KPI Drivers — Multiple Linear Regression

Statistical analysis identifying predictors of employee KPI scores using multiple linear regression. Built for MGMT5504 (Data Analysis & Decision Making) at the University of Western Australia.

## Overview

Analysed 528 employees across 6 departments with 45 variables. Correlation analysis identified the four strongest predictors of employee KPI (last evaluation score, 1–100), which were then used to fit an MLR model.

## Model

```
KPI = 2.52 + 44.6 × Percent_Remote
          + 1.45 × EMP_Sat_Remote_Ave
          + 13.45 × EMP_Engagement_Ave
          − 1.99 × Emp_Identity_Overall
```

| Metric | Value |
|--------|:---:|
| R² | 95.89% |
| Adjusted R² | 95.86% |
| Standard Error | 3.50 |

`Percent_Remote` dominates (β = 44.6) — remote work flexibility is the single largest driver of performance scores.

## Key Finding

Expanding remote work flexibility and improving remote-work satisfaction support are the highest-leverage actions for lifting employee KPI scores.

## Tech Stack

Python · statsmodels · scikit-learn · matplotlib · seaborn · correlation analysis

## Files

| File | Description |
|------|-------------|
| `Group Project Data and Model.xlsx` | Dataset (528 employees, 45 variables) and fitted model |
| `Group Project Presentation.pdf` | Analysis presentation slides with infographic |

## Known Limitations

Heteroscedasticity present in residuals; possible outlier influence; non-linear relationships not modelled.

## Team

6-person group · MGMT5504 Data Analysis & Decision Making · UWA 2025

## Grade

**HD — 84/100**
