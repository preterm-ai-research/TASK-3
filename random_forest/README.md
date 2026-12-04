# Random Forest Feature Selection — Results

Preterm-birth classification, CDC/NCHS 2025 Natality (preprocessed). Target `preterm-birth` (1 = < 37 weeks).
Notebook: `RF_feature_selection_preterm.ipynb` · Method owner: Maroua Kherraz · Run on free Google Colab (13.6 GB RAM, 2 CPUs) · 3 December 2026.
**The test set was never used.**

## Final result
- **18 variables (64 columns) selected** out of 21 variables / 73 columns.
- Selected, in MDI rank order: RF_PPTERM, BMI, PRECARE5, RF_PHYPE, RF_PDIAB, MAGER, FAGECOMB, FEDUC, MRACEHISP, M_Ht_In, PRIORLIVE, FRACEHISP, MEDUC, RF_CESARN, DMAR, PRIORTERM, MBSTATE_REC, RF_INFTR.
- Dropped: PRIORDEAD, RF_FEDRG, RF_ARTEC.
- Best validation PR-AUC 0.2028 (ROC-AUC 0.649) at k = 18; prevalence 0.104.

## What was done
| Step | What | Result |
|---|---|---|
| 1 | Environment and file check (headers only) | Python 3.13, scikit-learn 1.6.1; train and test headers identical (285 columns, target last; 9 numeric, 275 one-hot) |
| 2 | Target distribution and row-order check | 2,860,288 rows; 297,009 preterm (10.38%), 2,563,279 term, 0 missing; 58 blocks of 50,000 rows between 10.15% and 10.63%, 0 outside ±3 SE; quarters 10.36%, 10.42%, 10.32%, 10.44%: file not ordered by outcome |
| 3a | Shared stratified split, seed 42 | Validation 286,029 rows (10%); 4 training chunks of ≈643,565 rows; all 10.384% preterm; saved for all methods |
| 3b | Conversion to a compact Parquet file (uint8 one-hot, float32 numeric) | ≈0.89 GB in memory instead of > 6.5 GB; target identical to Step 2 |
| 4 | Removed redundant CDC recodes (one encoding per clinical concept) | **21 variables / 73 columns** (`dedup`); full 284-column set kept for sensitivity |
| 5 | Memory and runtime pilot | One forest on the full training partition is feasible (≈0.9 s per tree) |
| 6 | One Random Forest on all 2,574,259 training rows (500k rows per tree, `min_samples_leaf=50`, `max_features="sqrt"`, no class weighting), trained in batches of 25 trees until the ranking converged; MDI summed per variable | MDI ranking of 21 variables; RF_PPTERM holds ≈28% of the importance |
| 7 | Stability: one forest per chunk + seed repeats | Spearman ρ ≈ 0.99 between chunks |
| 8 | Grouped permutation importance on validation (drop in PR-AUC, 5 repeats) | Confirms the top 4; shows MDI favours continuous variables (BMI, height, father's age) |
| 9 | Nested top-k subsets scored on validation PR-AUC (RF and logistic regression); pre-registered 1-SE rule | **k = 18**; curve flattens after ≈10 variables (PR-AUC 0.197) |
| 10–11 | Final tables, figures and run summary | Files in `10_final/` and `11_report/` |

## Results

### Strongest predictors
Previous preterm birth (≈28% of MDI), then BMI, month prenatal care began, pre-pregnancy hypertension and pre-pregnancy diabetes. Permutation importance on validation confirms the top 4.

### Stability of the selection across the 4 training chunks
| Top-k | Mean Jaccard | Nogueira |
|---|---|---|
| 3 | 1.000 | 1.000 |
| 5 | 0.833 | 0.869 |
| 8 | 0.889 | 0.899 |
| 10 | 0.909 | 0.905 |
| 15 | 0.938 | 0.883 |

Between-chunk Spearman ρ ≈ 0.99 (excellent stability).

### Number of variables (validation PR-AUC)
- Selection rule (fixed in advance): smallest k within one bootstrap standard error of the best validation PR-AUC, downstream RF.
- Result: best PR-AUC **0.2028 at k = 18** (ROC-AUC 0.649); about 0.197 at k = 10. Logistic regression follows the same curve, so the ranking is not specific to Random Forest.
- These values compare subsets only; they are not final model performance.

## Files
| Path | Content |
|---|---|
| `10_final/selected_features.csv` | The 64 selected columns |
| `10_final/random_forest_importance_variables.csv` | One row per variable: MDI, chunk stability, permutation importance, selected |
| `10_final/random_forest_importance.csv` | Same at column level |
| `10_final/random_forest_importance_concepts.csv` | Importance by clinical concept |
| `10_final/run_summary.json` | Settings, sizes, stability statistics, versions |
| `11_report/` | Figures (MDI, MDI vs permutation, concepts, subset curve) and report tables |
| `01_split/`, `03_features/` | Shared split and feature-set definitions, reused by the other methods |

## Limitations
- MDI favours continuous and many-category variables; permutation importance is reported next to it.
- **The number of variables (k = 18) was chosen on validation PR-AUC.** Team rule 7 says validation must not be used to select features; the Mutual Information notebook chose k by cross-validation inside the training chunks instead. Redoing RF's k the same way would make the two methods follow the same rule.
- PRECARE5 may carry timing information (late care is only possible in longer pregnancies): keep with a caveat or drop for a first-prenatal-visit framing (to decide with the supervisor).
- Father variables may partly reflect missing father information.
- No resampling (SMOTE/ADASYN). Data files and trained forests are not included (data-use terms and size).
