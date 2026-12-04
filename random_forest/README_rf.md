# Random Forest Feature Selection

Random Forest feature importance for preterm-birth classification (CDC/NCHS 2025 Natality, preprocessed data).
Method owner: Maroua Kherraz. Run on free Google Colab (CPU, 13.6 GB RAM). The test set was never used.

## Result
- **18 variables selected (64 encoded columns)** out of 21 variables / 73 columns in the de-duplicated feature set.
- Selected: RF_PPTERM, BMI, PRECARE5, RF_PHYPE, RF_PDIAB, MAGER, FAGECOMB, FEDUC, MRACEHISP, M_Ht_In, PRIORLIVE, FRACEHISP, MEDUC, RF_CESARN, DMAR, PRIORTERM, MBSTATE_REC, RF_INFTR.
- Dropped: PRIORDEAD, RF_FEDRG, RF_ARTEC.
- Selection rule (fixed in advance): smallest top-k within one standard error of the best validation PR-AUC (downstream Random Forest). Best PR-AUC 0.2028 at k = 18 (prevalence 0.104). These values compare subsets only; they are not final model performance.

## Method (short)
1. Stratified split of the training file (seed 42): 10% validation, 90% training in 4 stratified chunks.
2. Removal of redundant CDC recodes: 21 variables / 73 columns.
3. One Random Forest on the full training partition (500k rows per tree, min_samples_leaf=50, max_features=sqrt, class_weight=None), trained in batches until the ranking converged. Importance = MDI, summed over one-hot columns per variable.
4. Stability: one forest per chunk plus seed repeats (Spearman ρ ≈ 0.99).
5. Grouped permutation importance on validation (drop in PR-AUC).
6. Nested top-k subsets scored with Random Forest and logistic regression on validation PR-AUC.
No SMOTE/ADASYN in this experiment.

## Contents
| Path | What it is |
|---|---|
| `RF_feature_selection_preterm.ipynb` | Full Colab notebook (Steps 1–11, documented) |
| `10_final/selected_features.csv` | The 64 selected columns: use this to train models on the RF subset |
| `10_final/random_forest_importance_variables.csv` | One row per variable: MDI, chunk stability, permutation importance, selected |
| `10_final/random_forest_importance.csv` | Same at column level |
| `10_final/random_forest_importance_concepts.csv` | Importance by clinical concept |
| `10_final/run_summary.json` | Settings, sizes, stability statistics, library versions |
| `11_report/` | Figures (MDI, MDI vs permutation, concepts, subset curve) and report tables |
| `01_split/` | Shared validation/chunk assignment (row positions in `training_preprocessed.csv`) |
| `03_features/` | Column → variable → concept map and feature-set definitions |

## For the other feature-selection methods (MI, L1, RFE, RFECV)
Use the same `01_split/split_assignment.npy` (value -1 = validation, 0–3 = training chunk), the same 73-column feature set from `03_features/`, and the same downstream models, so the methods are compared fairly.

## Limitations
- MDI favours continuous variables; permutation importance is reported next to it.
- PRECARE5 (month prenatal care began) may carry timing information (late care is only possible in longer pregnancies). Keep it with a caveat or drop it for a first-prenatal-visit framing; to be decided with the supervisor.
- Father variables may partly reflect missing father information.
- Data files and trained forests are not included (data use terms and size).
