# Feature Selection Comparison Report

## 1. Objective

The objective of this task is to compare five feature-selection methods
for preterm-birth prediction:

- L1 Logistic Regression
- Mutual Information (MI)
- Random Forest (RF)
- Recursive Feature Elimination (RFE)
- Recursive Feature Elimination with Cross-Validation (RFECV)

The comparison focuses on the selected original variables, the number of
variables retained by each method, and the agreement between methods.

The comparison is performed at the **original-variable level**, not at
the encoded-column level.

## 2. Initial Feature Set

The shared `dedup` feature set contains:

- 21 original variables.
- 73 encoded columns.

Categorical variables can generate multiple encoded columns. Therefore,
the number of encoded columns is not equivalent to the number of original
variables.

## 3. Methodological Comparison

| Method | Original variables selected | Encoded columns | Selection rule |
|---|---:|---:|---|
| L1 Logistic Regression | 21 | 73 | 1-SE rule over four training folds |
| Mutual Information | 21 | 73 | 1-SE rule using four training chunks |
| Random Forest | 18 | 64 | Validation PR-AUC, 1-SE rule |
| RFE | 18 | 64 | Top 18 variables from the RFE ranking, matching RFECV's selected K |
| RFECV | 18 | 64 | 1-SE rule with four-fold cross-validation within training data |

### 3.1 L1 Logistic Regression

L1-regularized Logistic Regression was used to obtain coefficients for
encoded features. These coefficients were grouped by original variable
using a normalized L2-based importance score.

The variables were ranked across four training folds. Different subset
sizes (K = 5, 10, 15, and 21) were evaluated using downstream L2 Logistic
Regression. PR-AUC was the primary evaluation metric.

The 1-SE rule selected K = 21, the only eligible value among the tested
subset sizes. All 21 original variables were therefore retained.

The notebook reports that the external validation and final test
partitions were not used to fit the L1 feature-selection models.

### 3.2 Mutual Information

Mutual Information was used as a filter method to estimate the
association between each original variable and the target.

The method selected K = 21 using a 1-SE rule based on four training
chunks and downstream PR-AUC evaluation. The external validation and
test partitions were not used for this selection.

All 21 original variables were retained.

### 3.3 Random Forest

Random Forest feature importance was used to rank the original variables.
Encoded-column importances were aggregated at the original-variable level.

The selected subset contains 18 original variables (64 encoded columns).

**Protocol deviation:** the run summary indicates that external validation
PR-AUC was used to choose K = 18. This differs from the project rule that
reserves external validation for evaluation rather than feature selection.
This deviation must be considered when interpreting the comparison.

### 3.4 Recursive Feature Elimination (RFE)

RFE started with all 21 original variables and repeatedly removed the
variable with the lowest grouped Random Forest importance.

The procedure generated a ranking of all 21 variables using the training
partition. External validation observations were excluded.

RFE does not independently determine the optimal number of variables.
The final value K = 18 was explicitly chosen to match the number selected
by RFECV. Therefore, RFE's selected subset size should not be interpreted
as an independently optimized result.

### 3.5 Recursive Feature Elimination with Cross-Validation (RFECV)

RFECV used four-fold cross-validation within the training data and PR-AUC
as its selection metric. The 1-SE rule selected 18 original variables,
corresponding to 64 encoded columns.

The external validation and final test partitions were not used to select
the features.

## 4. Selected Variable Counts

| Method | Selected variables | Reduction from 21 |
|---|---:|---:|
| L1 | 21 | 0.00% |
| MI | 21 | 0.00% |
| RF | 18 | 14.29% |
| RFE | 18 | 14.29% |
| RFECV | 18 | 14.29% |

L1 and MI retained the complete set of 21 original variables. RF, RFE,
and RFECV retained 18 variables each.

For methods with 18 selected variables, the corresponding encoded
feature set contains 64 columns, compared with the initial 73 columns.

## 5. Agreement Between Methods

The comparison identifies two groups:

### 5.1 Variables selected by all five methods

The following 18 variables were selected by every method:

1. BMI
2. DMAR
3. FAGECOMB
4. FEDUC
5. FRACEHISP
6. MAGER
7. MBSTATE_REC
8. MEDUC
9. MRACEHISP
10. M_Ht_In
11. PRECARE5
12. PRIORLIVE
13. PRIORTERM
14. RF_CESARN
15. RF_INFTR
16. RF_PDIAB
17. RF_PHYPE
18. RF_PPTERM

This represents 18 out of 21 variables (85.71%) and indicates strong
agreement between the five selection methods.

### 5.2 Variables selected only by L1 and MI

Three variables were selected by L1 and MI but not by RF, RFE, or RFECV:

- PRIORDEAD
- RF_ARTEC
- RF_FEDRG

No variable was selected by exactly three or four methods.

## 6. Interpretation

The comparison shows substantial agreement between the five methods:
18 of the 21 original variables were selected by all five methods.

L1 and MI retained all available variables, whereas the three
Random-Forest-based approaches retained the same 18-variable subset.

However, the agreement in subset size does not imply that the methods
independently reached the same optimal number of variables. In
particular, RFE explicitly adopted RFECV's selected K, and Random Forest
used external validation PR-AUC to select K.

The 18 common variables can be considered a stable intersection across
the five methods in this experiment. This agreement alone does not
establish causal importance or clinical relevance.

## 7. Limitations and Protocol Considerations

1. **Different selection procedures:** the five methods do not use
   identical criteria to determine the number of retained variables.
2. **Random Forest validation usage:** external validation data were
   used to choose K in the Random Forest experiment. This is a deviation
   from the shared project protocol and may make subsequent performance
   estimates on that partition optimistic.
3. **RFE subset size:** RFE's K = 18 was chosen to match RFECV, rather
   than being independently optimized by RFE.
4. **L1 subset-size search:** L1 tested only K values 5, 10, 15, and 21.
   The selected K = 21 was the only value satisfying the 1-SE rule among
   those tested; it is not proof that 21 is globally optimal.
5. **Variable availability:** the availability of each predictor at the
   intended prediction time should be checked. In particular, the timing
   and definition of PRECARE5 should be reviewed against the first
   prenatal-visit prediction setting.
6. **Interpretation:** feature-selection results describe predictive
   selection under the experimental setup. They do not establish
   causality or clinical usefulness.

## 8. Output File

The original-variable-level comparison table is provided in:

`feature_selection_comparison.csv`

It contains one row per original variable and indicates whether each
method selected it, the number of methods selecting it, and whether it
was selected by all five methods.

