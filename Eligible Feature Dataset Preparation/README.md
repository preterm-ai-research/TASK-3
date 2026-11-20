## Task 1 – Eligible Feature Dataset Preparation

**Owner:** Malak Labed  
**Deadline:** 19 November 2026  
**Status:** To do

### Objective

Prepare an eligible candidate-feature dataset for preterm birth prediction using the first prenatal visit as the intended prediction time.

### Main Activities

1. Review the documented variables.
2. Exclude target-leakage variables.
3. Exclude post-prediction variables.
4. Exclude administrative and reporting variables.
5. Assess whether the remaining variables may be available at the first prenatal visit.
6. Prepare the eligible feature dataset while keeping `preterm_birth` as the target.
7. Document every exclusion decision and its justification.

### Expected Outputs

| Output | Location |
|---|---|
| `eligible_dataset.csv` | `data/processed/` |
| `excluded_variables.csv` | `data/processed/` |
| `feature_eligibility_report.pdf` | `reports/` |
| `02_eligible_feature_dataset_preparation.ipynb` | `notebooks/` |

### Important Rules

- Keep the original dataset unchanged.
- Do not include `preterm_birth` among the input features.
- Verify variable availability at the first prenatal visit.
- Document all exclusion decisions.
- Keep uncertain variables under review until their eligibility is confirmed.