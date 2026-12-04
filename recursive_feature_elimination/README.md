# Recursive Feature Elimination (RFE) — Results

Preterm-birth classification, CDC/NCHS 2025 Natality (preprocessed). Target `preterm-birth` (1 = < 37 weeks). Notebook: `RFE_feature_selection_preterm.ipynb` · Run on Google Colab (free tier) · 4 December 2026. **The external validation partition was excluded. No test data were used.**

## Final result

- **RFE ranking:** 21 original variables ranked through iterative elimination using Random Forest feature importances.
- **Comparison subset:** 18 variables (64 encoded columns), selected from the RFE ranking to match the number of variables selected by RFECV.
- **Excluded variables:** `PRIORDEAD`, `RF_FEDRG` and `RF_ARTEC`.
- **Remaining variable:** `RF_PPTERM` (previous preterm birth), the last variable retained by RFE.
- **Agreement with RFECV:** the RFE top-18 subset exactly matches the 18 variables selected by RFECV.
- **Main computation:** 20 Random Forest fits, approximately 32.31 minutes.

The 18-variable subset is used for comparison with RFECV. It is not an independently optimized subset size determined by RFE.

## What was done

| **Step** | **What** | **Result** |
| -------- | -------- | ---------- |
| 1 | Reused the shared Random Forest experiment split, deduplicated dataset and feature set | 2,574,259 training rows; 286,029 external-validation rows excluded; 21 original variables / 73 encoded columns |
| 2 | Checked the feature matrix, target and split assignments | No missing values or infinite values in the feature matrix; 8 numeric columns and 65 one-hot encoded columns |
| 3 | Grouped encoded columns by their original variables | 21 feature groups, allowing RFE to eliminate complete original variables rather than individual encoded columns |
| 4 | Configured the Random Forest estimator | 100 trees, 200,000 sampled rows per tree, `min_samples_leaf=50`, `max_features="sqrt"`, bootstrap enabled, no class weighting |
| 5 | Ran a pilot experiment on the first training fold | 1,930,694 observations; approximately 1.89 minutes |
| 6 | Executed iterative feature elimination on the complete training partition | 20 elimination iterations and 20 Random Forest fits; approximately 32.31 minutes |
| 7 | Aggregated encoded-column importances at the original-variable level | One grouped importance value per original variable at each elimination step |
| 8 | Constructed the final RFE ranking | 21 original variables ranked from 1 to 21 |
| 9 | Extracted the top 18 variables for comparison with RFECV | 18 original variables and 64 encoded columns |
| 10 | Exported the ranking, selected features, experiment metadata and visualization | `recursive_feature_elimination/runs/dedup/` |

## Results

### RFE ranking

The ranking is based on iterative elimination. At each iteration, a Random Forest is fitted using the remaining variables, and the variable with the lowest aggregated feature importance is eliminated.

The importance shown below is the grouped importance of the variable at the iteration when it was eliminated. Since each iteration uses a different feature set, these importance values should not be interpreted as directly comparable global scores.

| **RFE Rank** | **Variable** | **Concept** | **Elimination Order** | **Grouped Importance at Elimination** |
| ------------ | ------------ | ----------- | --------------------- | ------------------------------------- |
| 1 | RF_PPTERM | Previous preterm birth | Not eliminated | — |
| 2 | BMI | Body mass index | 20 | 0.306436 |
| 3 | MAGER | Mother's age | 19 | 0.148386 |
| 4 | FAGECOMB | Father's age | 18 | 0.125725 |
| 5 | RF_PHYPE | Pre-pregnancy hypertension | 17 | 0.102526 |
| 6 | PRECARE5 | Month prenatal care began | 16 | 0.094496 |
| 7 | M_Ht_In | Mother's height | 15 | 0.073054 |
| 8 | RF_PDIAB | Pre-pregnancy diabetes | 14 | 0.064099 |
| 9 | FEDUC | Father's education | 13 | 0.060284 |
| 10 | MRACEHISP | Mother's race / Hispanic origin | 12 | 0.048784 |
| 11 | FRACEHISP | Father's race / Hispanic origin | 11 | 0.040705 |
| 12 | PRIORLIVE | Previous live births | 10 | 0.036836 |
| 13 | MEDUC | Mother's education | 9 | 0.035031 |
| 14 | RF_INFTR | Infertility treatment | 8 | 0.023355 |
| 15 | DMAR | Marital status | 7 | 0.023089 |
| 16 | RF_CESARN | Previous cesarean | 6 | 0.024327 |
| 17 | PRIORTERM | Previous term births | 5 | 0.020216 |
| 18 | MBSTATE_REC | Mother's birthplace | 4 | 0.015895 |
| 19 | RF_ARTEC | Assisted reproductive technology | 3 | 0.010913 |
| 20 | RF_FEDRG | Fertility-enhancing drugs | 2 | 0.007486 |
| 21 | PRIORDEAD | Previous fetal deaths | 1 | 0.003346 |

**Note:** The elimination order indicates when a variable was removed. RFE rank 1 corresponds to the variable that remained after all other variables had been eliminated. Therefore, the elimination order is the reverse of the final RFE ranking, except that the final remaining variable is never eliminated.

### Final selected subset

For a direct comparison with RFECV, the 18 highest-ranked variables were retained.

| **Property** | **Result** |
| ------------ | ---------- |
| Original variables before selection | 21 |
| Encoded columns before selection | 73 |
| Selected original variables | 18 |
| Selected encoded columns | 64 |
| Excluded original variables | 3 |
| Original-variable reduction | 14.29% |
| Encoded-column reduction | 12.33% |

**Selected variables:**

`RF_PPTERM`, `BMI`, `MAGER`, `FAGECOMB`, `RF_PHYPE`, `PRECARE5`, `M_Ht_In`, `RF_PDIAB`, `FEDUC`, `MRACEHISP`, `FRACEHISP`, `PRIORLIVE`, `MEDUC`, `RF_INFTR`, `DMAR`, `RF_CESARN`, `PRIORTERM`, `MBSTATE_REC`.

**Excluded variables:**

- `PRIORDEAD`
- `RF_FEDRG`
- `RF_ARTEC`

### Comparison with RFECV

The RFE top-18 subset was compared with the subset selected by RFECV.

| **Criterion** | **RFE** | **RFECV** |
| ------------- | ------- | --------- |
| Number of selected variables | 18 | 18 |
| Number of encoded columns | 64 | 64 |
| Selected-variable set | Same | Same |
| Excluded variables | PRIORDEAD, RF_FEDRG, RF_ARTEC | PRIORDEAD, RF_FEDRG, RF_ARTEC |

The two methods selected exactly the same 18 original variables.

However, their selection mechanisms are different:

- **RFE** ranks variables through recursive elimination based on Random Forest feature importances.
- **RFECV** evaluates different subset sizes through cross-validation and selects the number of variables according to validation performance and the 1-SE rule.

The agreement between their selected subsets provides evidence that the same variables are retained by both approaches under the experimental setup.

## Computational performance

| **Experiment** | **Observations** | **Features** | **Random Forest fits** | **Execution time** |
| -------------- | ---------------- | ------------ | ---------------------- | ------------------ |
| Pilot | 1,930,694 | 73 encoded columns | 1 | 1.89 minutes |
| Main RFE | 2,574,259 | 21 original-variable groups | 20 | 32.31 minutes |

The pilot was used to assess the computational feasibility of the experiment before running the complete elimination procedure.

The main RFE experiment used the complete training partition, excluding the external-validation observations.

## Stability and validation

- **Single global ranking:** the main RFE procedure produced one ranking using the complete training partition.
- **Fold-to-fold stability:** not computed in this experiment. The pilot fold was used for computational assessment, not for generating independent RFE rankings.
- **Selection frequency:** unavailable because no independent fold-specific RFE rankings were generated.
- **Validation performance:** RFE did not evaluate PR-AUC or ROC-AUC at every subset size.
- **External validation and test data:** not used.

Consequently, no fold-level stability statistics or performance-based optimal subset size should be inferred from this RFE run.

## Main findings

- `RF_PPTERM` was the last remaining variable in the elimination procedure.
- `BMI`, `MAGER` and `FAGECOMB` were among the highest-ranked variables after the final retained feature.
- `PRIORDEAD`, `RF_FEDRG` and `RF_ARTEC` were the first three variables eliminated.
- The top-18 RFE subset exactly matches the subset selected by RFECV.
- Grouping encoded columns by their original variables ensures that one-hot encoded categories are evaluated together rather than eliminated independently.

## Files (`recursive_feature_elimination/runs/dedup/`)

| **Folder / File** | **Content** |
| ----------------- | ----------- |
| `05_pilot/pilot_decision.json` | Pilot configuration, execution time and feasibility information |
| `06_elimination/rfe_elimination_order.csv` | Variable elimination order and grouped importance values |
| `06_elimination/rfe_ranking.csv` | Final RFE ranking of the 21 original variables |
| `06_elimination/rfe_summary.json` | Main RFE experiment summary |
| `07_stability/stability_status.json` | Stability computation status and explanation of unavailable fold-level metrics |
| `08_final/rfe.csv` | Final selected feature information |
| `08_final/rfe_variables.csv` | Selected original variables |
| `08_final/rfe_columns.csv` | Selected encoded columns |
| `08_final/selected_features.csv` | Final selected feature list |
| `08_final/selection.json` | Selection settings and selected subset information |
| `08_final/run_summary.json` | Experiment configuration, dataset information and execution summary |
| `09_report/figure1_rfe_elimination.png` | Visualization of the feature elimination process |

## Limitations

- **Importance-based ranking:** Random Forest impurity-based importance can favor variables with many possible split points or categories.
- **Correlated variables:** when two variables contain overlapping information, one may receive lower importance and be eliminated even if it is individually relevant.
- **No independent stability analysis:** only one global RFE ranking was generated.
- **No subset-size cross-validation:** RFE did not determine an optimal number of variables using PR-AUC or ROC-AUC.
- **Subset-size interpretation:** the 18-variable subset was retained to match RFECV, not because RFE independently established 18 as optimal.
- **Computational cost:** the complete procedure required 20 Random Forest fits and approximately 32.31 minutes.
- **No final predictive-performance claim:** the experiment focused on feature ranking and selection, not on evaluating a final deployed classification model.