# L1 Logistic Regression Feature Selection — Results

Preterm-birth classification, CDC/NCHS 2025 Natality (preprocessed). Target: `preterm-birth` (1 = birth before 37 completed weeks). Notebook: `01_L1_Logistic_Regression_Feature_Selection.ipynb`. Feature selection method: L1-regularized Logistic Regression. Evaluation method: L2 Logistic Regression. **The separate validation set and final test set were not used to fit the L1 feature-selection models.**

## Final result

- **21 original variables ranked** across 4 training folds, representing 73 encoded columns (`dedup` feature set).
- The ranking was obtained by aggregating encoded-feature coefficients at the original-variable level using the Normalized L2 Norm.
- Top 5 variables:
  1. RF_PPTERM
  2. PRECARE5
  3. RF_PDIAB
  4. RF_PHYPE
  5. RF_INFTR
- The 1-SE rule selected **k = 21** among the tested values {5, 10, 15, 21}.
- Best mean evaluation PR-AUC: **0.2022** at k = 21.
- Corresponding mean ROC-AUC: **0.6413**.

**Important:** k = 21 was the only eligible value among the four tested values. This does not establish that 21 is globally optimal among all possible values of k.

## What was done

| Step | What | Result |
|---|---|---|
| 1 | Loaded the shared preprocessed dataset and the `dedup` feature set | 2,860,288 rows; 73 encoded columns representing 21 original variables |
| 2 | Reused the shared training-fold assignment | Four training chunks and a separate validation partition; the final test set remained untouched |
| 3 | Trained L1-regularized Logistic Regression models on the training folds | One L1 model per fold, using C = 0.1 |
| 4 | Extracted the coefficients of the trained L1 models | 73 coefficients per fold, corresponding to the encoded features |
| 5 | Mapped encoded features to their original variables | One-hot encoded columns were grouped under their original variable |
| 6 | Aggregated coefficients at the original-variable level using the Normalized L2 Norm | One importance score per original variable |
| 7 | Ranked the 21 original variables independently in each fold | Four fold-specific variable rankings |
| 8 | Compared Top-K feature subsets | K = 5, 10, 15 and 21 |
| 9 | Evaluated the selected subsets using downstream L2 Logistic Regression | PR-AUC (primary metric) and ROC-AUC (secondary metric) |
| 10 | Calculated mean PR-AUC, standard deviation and standard error across the four folds | Performance summary for each tested K |
| 11 | Applied the 1-SE selection rule | k = 21 was the only eligible value among the tested K values |
| 12 | Exported the final ranking and fold-specific results | Six CSV result files |

## Methodology

### L1 Logistic Regression

L1 regularization adds a penalty based on the absolute values of model coefficients. It encourages some coefficients to become exactly zero and can be used for feature selection.

The regularization parameter was fixed at:

- `C = 0.1`
- No class weighting
- No SMOTE or ADASYN

The same setting was used across the four folds. A comprehensive search over different C values was not performed.

### Grouping encoded features

The `dedup` dataset contains 73 encoded columns representing 21 original variables.

Categorical variables may be expanded into several one-hot encoded columns. Therefore, coefficients were grouped by their original variable before ranking.

The aggregation score was:

\[
\text{Score}(v)=\sqrt{\operatorname{mean}(\beta_j^2)}
\]

where the coefficients \(\beta_j\) belong to the encoded columns associated with original variable \(v\).

This is a post-hoc coefficient aggregation method, not Group Lasso. The score measures the magnitude of grouped coefficients and does not preserve their direction.

### Four-fold stability

The ranking was computed independently across four training folds. The mean score and standard deviation were then calculated for each original variable.

This allows the ranking to be compared across different training partitions rather than relying on a single fitted model.

## Results

### Mean L1 variable ranking across four folds

| Rank | Variable | Mean score | SD |
|---:|---|---:|---:|
| 1 | RF_PPTERM | 0.514615 | 0.002956 |
| 2 | PRECARE5 | 0.456969 | 0.004724 |
| 3 | RF_PDIAB | 0.409683 | 0.004781 |
| 4 | RF_PHYPE | 0.324639 | 0.002479 |
| 5 | RF_INFTR | 0.238271 | 0.003483 |
| 6 | RF_ARTEC | 0.142434 | 0.007762 |
| 7 | RF_FEDRG | 0.130530 | 0.008012 |
| 8 | DMAR | 0.115045 | 0.001079 |
| 9 | MAGER | 0.105142 | 0.002310 |
| 10 | MRACEHISP | 0.101491 | 0.003585 |
| 11 | MBSTATE_REC | 0.100652 | 0.003331 |
| 12 | FEDUC | 0.096492 | 0.002895 |
| 13 | M_Ht_In | 0.074313 | 0.001790 |
| 14 | RF_CESARN | 0.069968 | 0.001204 |
| 15 | MEDUC | 0.068715 | 0.002655 |
| 16 | BMI | 0.062316 | 0.001323 |
| 17 | FRACEHISP | 0.056431 | 0.008816 |
| 18 | PRIORLIVE | 0.049760 | 0.001598 |
| 19 | PRIORTERM | 0.048357 | 0.001879 |
| 20 | PRIORDEAD | 0.018860 | 0.000866 |
| 21 | FAGECOMB | 0.011371 | 0.000302 |

### Downstream L2 Logistic Regression evaluation

The Top-K subsets obtained from the L1 ranking were evaluated using L2 Logistic Regression.

| K | Number of columns | Mean PR-AUC | SD PR-AUC | SE PR-AUC | Mean ROC-AUC |
|---:|---:|---:|---:|---:|---:|
| 5 | 18 | 0.165863 | 0.000543 | 0.000271 | 0.596480 |
| 10 | 37 | 0.192580 | 0.001930 | 0.000965 | 0.622413 |
| 15 | 52 | 0.200991 | 0.000694 | 0.000347 | 0.636862 |
| 21 | 73 | 0.202165 | 0.000572 | 0.000286 | 0.641283 |

The number of encoded columns differs from K because some original categorical variables correspond to multiple one-hot encoded columns.

### 1-SE selection rule

- Best mean PR-AUC: 0.202165 at k = 21.
- Standard error at the best K: 0.000286.
- 1-SE threshold: 0.201879.
- Eligible values among the tested K values: {21}.
- Selected value: **k = 21**.

The PR-AUC improvement becomes smaller as more variables are added, particularly between k = 15 and k = 21.

These values compare feature subsets using downstream L2 Logistic Regression. They should not be interpreted as final test-set performance.

## Files

| Path | Content |
|---|---|
| `Notebooks/01_L1_Logistic_Regression_Feature_Selection.ipynb` | Complete L1 feature-selection notebook |
| `L1_results/l1_variable_ranking_fold1.csv` | Original-variable ranking for Fold 1 |
| `L1_results/l1_variable_ranking_fold2.csv` | Original-variable ranking for Fold 2 |
| `L1_results/l1_variable_ranking_fold3.csv` | Original-variable ranking for Fold 3 |
| `L1_results/l1_variable_ranking_fold4.csv` | Original-variable ranking for Fold 4 |
| `L1_results/l1_importance_variables.csv` | Mean variable scores and standard deviations across four folds |
| `L1_results/selected_features.csv` | Final selected original-variable list (k = 21) |

## Limitations

- The regularization parameter C = 0.1 was fixed; a comprehensive hyperparameter search was not performed.
- The 1-SE rule was evaluated only for k values {5, 10, 15, 21}; therefore, k = 21 is the selected value among those tested, not necessarily the global optimum.
- The selected k = 21 retains all 21 original variables in the `dedup` set. Thus, the final selection does not reduce the number of original variables relative to that set.
- The Normalized L2 Norm measures coefficient magnitude and does not preserve positive or negative direction.
- The grouped score is a ranking criterion, not a causal effect or a probability of preterm birth.
- L1 regularization did not necessarily eliminate many encoded features through exact zero coefficients; ranking and Top-K evaluation were also used to compare subsets.
- No resampling (SMOTE/ADASYN) or class weighting was used.
- The separate validation set and final test set were not used to fit the L1 feature-selection models.
- The final test set was not used for the reported feature-subset comparison.
- Dataset files and trained models are not included because of dataset size and data-use considerations.
