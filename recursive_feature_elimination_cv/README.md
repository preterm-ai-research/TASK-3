# Recursive Feature Elimination with Cross-Validation (RFECV) — Results

Preterm-birth classification, CDC/NCHS 2025 Natality (preprocessed). Target `preterm-birth` (1 = < 37 weeks). Notebook: `RFECV_feature_selection_preterm.ipynb` · Run on free Google Colab · 4 December 2026. **The external validation partition was excluded. No test data were used.**

## Final result

- **Primary selection (1-SE rule): 18 original variables (64 encoded columns).**
- **Best mean CV PR-AUC:** 0.205596 at 18 variables.
- **Mean CV ROC-AUC at 18 variables:** 0.652052.
- **PR-AUC standard deviation:** 0.000870.
- **Standard error:** 0.000435.
- **1-SE threshold:** 0.205161.
- **Selection consistency:** the same 18 variables were selected in all 4 folds (100% selection frequency).
- **Excluded variables:** `PRIORDEAD`, `RF_FEDRG` and `RF_ARTEC`.
- **Agreement with RFE:** the selected 18-variable subset exactly matches the RFE top-18 subset.

The 1-SE rule selected 18 variables, corresponding to the best-performing subset in this experiment.

## What was done

| **Step** | **What** | **Result** |
| -------- | -------- | ---------- |
| 1 | Reused the shared Random Forest experiment split, deduplicated dataset and feature set | 2,574,259 training rows divided into 4 chunks of approximately 643,565 observations; 286,029 external-validation rows excluded |
| 2 | Checked the dataset, target and feature groups | 21 original variables and 73 encoded columns; 8 numeric and 65 one-hot encoded columns |
| 3 | Constructed four cross-validation folds | Each fold used 3 chunks for training (approximately 1.93M rows) and 1 chunk for validation (approximately 643.5K rows) |
| 4 | Configured the Random Forest estimator | 100 trees, 200,000 sampled rows per tree, `min_samples_leaf=50`, `max_features="sqrt"`, bootstrap enabled, no class weighting |
| 5 | Performed recursive grouped feature elimination inside each fold | 21 subset sizes evaluated per fold, from 21 variables down to 1 |
| 6 | Evaluated every subset on its held-out fold | PR-AUC (Average Precision) and ROC-AUC |
| 7 | Aggregated the cross-validation results | Mean PR-AUC, standard deviation and standard error computed for each subset size |
| 8 | Selected the number of variables | Best mean PR-AUC at 18 variables; the 1-SE rule also selected 18 |
| 9 | Analyzed selection consistency across folds | The same 18 variables were selected in all 4 folds |
| 10 | Exported the selected features, CV results and experiment summary | RFECV output directory |

**Implementation note:** This experiment used a custom grouped RFECV-like procedure. It was not executed through the native `sklearn.feature_selection.RFECV` class. The procedure reproduces the main RFECV principle: recursive elimination within each fold, evaluation of different subset sizes, and aggregation of cross-validation scores.

## Results

### Cross-validation summary

| **Metric** | **Result** |
| ---------- | ---------- |
| Initial original variables | 21 |
| Initial encoded columns | 73 |
| Number of folds | 4 |
| Training observations per fold | Approximately 1,930,694 |
| Validation observations per fold | Approximately 643,565 |
| Subset sizes evaluated per fold | 21 |
| Total Random Forest fits | 84 |
| Best number of variables | 18 |
| Best mean PR-AUC | 0.205595988 |
| PR-AUC standard deviation | 0.000870 |
| PR-AUC standard error | 0.000435 |
| 1-SE threshold | 0.205160830 |
| Selected number under 1-SE rule | 18 |
| Mean ROC-AUC at 18 variables | 0.652052 |

### Choosing the number of variables: 1-SE rule

The number of selected variables was determined using cross-validation performance.

The best mean PR-AUC was obtained with 18 variables:

\[
\text{Best PR-AUC} = 0.205595988
\]

The standard error at the best subset size was:

\[
SE = 0.000435
\]

The 1-SE threshold was calculated as:

\[
\text{Threshold} = 0.205595988 - 0.000435
\]

\[
\text{Threshold} = 0.205160830
\]

The 1-SE rule selects the smallest subset whose mean PR-AUC is at least equal to this threshold.

In this experiment, the selected subset contains **18 original variables (64 encoded columns)**.

The 1-SE rule provides a more parsimonious selection while maintaining performance close to the best observed cross-validation score.

### Selected variables

The following 18 original variables were selected:

| **Variable** | **Concept** |
| ------------ | ----------- |
| MAGER | Mother's age |
| FAGECOMB | Father's age |
| PRIORLIVE | Previous live births |
| PRIORTERM | Previous term births |
| M_Ht_In | Mother's height |
| BMI | Body mass index |
| RF_CESARN | Previous cesarean |
| MBSTATE_REC | Mother's birthplace |
| MRACEHISP | Mother's race / Hispanic origin |
| DMAR | Marital status |
| MEDUC | Mother's education |
| FRACEHISP | Father's race / Hispanic origin |
| FEDUC | Father's education |
| RF_PPTERM | Previous preterm birth |
| PRECARE5 | Month prenatal care began |
| RF_PDIAB | Pre-pregnancy diabetes |
| RF_PHYPE | Pre-pregnancy hypertension |
| RF_INFTR | Infertility treatment |

**Excluded variables:**

- `PRIORDEAD`
- `RF_FEDRG`
- `RF_ARTEC`

### Selection stability across the four folds

The selected feature sets were compared across the four cross-validation folds.

- All 18 selected variables were present in every fold.
- Selection frequency was 100% for each selected variable.
- The selected subset was identical across all four folds.

This indicates complete agreement between the four fold-specific selections at the chosen subset size.

| **Criterion** | **Result** |
| ------------- | ---------- |
| Number of folds | 4 |
| Selected variables per fold | 18 |
| Variables selected in all folds | 18 |
| Selection frequency | 100% |
| Identical selected subsets | Yes |

### Comparison with RFE

The RFECV selected subset was compared with the top 18 variables obtained from the global RFE ranking.

| **Criterion** | **RFE** | **RFECV** |
| ------------- | ------- | --------- |
| Number of selected variables | 18 | 18 |
| Number of encoded columns | 64 | 64 |
| Selected-variable set | Same | Same |
| Excluded variables | PRIORDEAD, RF_FEDRG, RF_ARTEC | PRIORDEAD, RF_FEDRG, RF_ARTEC |

Both methods selected exactly the same 18 original variables.

However, the selection mechanisms differ:

- **RFE:** generates a global ranking through iterative elimination on the complete training partition.
- **RFECV:** performs recursive elimination independently inside each cross-validation fold and evaluates each subset size using held-out fold observations.

The agreement between the two approaches provides additional evidence of consistency in the selected feature set.

## Main findings

- The best mean PR-AUC was obtained with 18 original variables.
- The 1-SE rule also selected 18 variables.
- The selected subset contains 64 encoded columns instead of the original 73.
- The selected variables were identical across all four folds.
- `PRIORDEAD`, `RF_FEDRG` and `RF_ARTEC` were excluded from the final subset.
- The RFECV subset exactly matches the top-18 subset obtained with RFE.
- Cross-validation results indicate that the selected subset achieves the best observed mean PR-AUC while satisfying the 1-SE selection criterion.

## Files (RFECV output directory)

| **File / Folder** | **Content** |
| ----------------- | ----------- |
| `05_pilot/` | Preliminary computational feasibility assessment |
| `06_cv_results/` | Fold-level and aggregated cross-validation results |
| `07_stability/` | Feature selection consistency across the four folds |
| `08_final/` | Final selected variables, encoded columns and selection metadata |
| `09_report/` | Figures and experiment report |
| `rfecv_cv_results.csv` | Cross-validation performance for each subset size |
| `rfecv_selected_variables.csv` | Selected original variables |
| `rfecv_selected_columns.csv` | Selected encoded columns |
| `rfecv_selection_frequency.csv` | Selection frequency across the four folds |
| `run_summary.json` | Experiment configuration, split information, metrics and selection results |

*Note: the table describes the logical organization of the experiment outputs. File names should be adjusted if the actual notebook uses different names.*

## Limitations

- **Cross-validation scope:** the four folds were constructed from the training partition; the external validation partition was not used.
- **Custom implementation:** the experiment followed a grouped RFECV-like procedure rather than the native scikit-learn RFECV implementation.
- **Feature importance:** Random Forest impurity-based importance can favor variables with many possible split points or categories.
- **Correlated variables:** redundant or correlated variables may influence one another's importance and elimination order.
- **Selection stability:** identical selected subsets across four folds indicate consistency in this experiment, but do not guarantee stability across other datasets or sampling strategies.
- **Performance interpretation:** the reported PR-AUC and ROC-AUC values are cross-validation results used to compare feature subset sizes. They are not final external-validation or test performance.
- **No independent test evaluation:** no claim about final generalization performance can be made from this experiment alone.
- **Target leakage considerations:** the selected variables and their definitions should be reviewed to ensure that all predictors are available at the intended prediction time.