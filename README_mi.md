# Task 3 — Feature Selection for Preterm-Birth Prediction

**Project 2: AI-Based Prediction of Preterm Birth Using Maternal and Pregnancy Data**
ESI-SBA · LabRI-SBA · Multidisciplinary Project

> Preterm birth = delivery before 37 completed weeks of gestation. Target: `preterm_birth` (1 = preterm, 0 = term).
> All results are experimental and are **not** intended for clinical decisions.

---

## 1. Objective

This task prepares an eligible set of candidate variables and compares automatic feature-selection methods before the next model-training and evaluation stage. It has three parts:

1. **Eligible feature dataset:** manually exclude variables that are not allowed as model inputs.
2. **Automatic feature selection** with five methods, fitted on training data only:
   - Mutual Information
   - L1-Regularized Logistic Regression
   - Random Forest Feature Importance
   - Recursive Feature Elimination (RFE)
   - RFE with Cross-Validation (RFECV)
3. **Feature comparison:** common features, method-specific features, and the number of features selected by each method.

## 2. Data

- **Source:** CDC/NCHS 2025 Natality public-use file, converted to CSV and preprocessed in earlier tasks.
- **Training file:** 2,860,288 records, of which 297,009 are preterm (10.4%) and 2,563,279 term.
- **Test file:** kept untouched for the final model evaluation.
- Raw and preprocessed data files are **not** stored in this repository, because of their size and the data-use terms.

## 3. Repository structure

| Folder | Content |
|---|---|
| `Eligible_Feature_Dataset/` | Eligible feature list, `excluded_variables.csv` (with the reason for each exclusion), feature-eligibility report |
| `Mutual_Information/` | Notebook, `mutual_information.csv`, selected features, figures (see its own README) |
| `L1_Logistic_Regression/` | Notebook and `l1_logistic_regression.csv` |
| `Random_Forest_Feature_Selection/` | Notebook, `random_forest_importance.csv`, selected features, figures (see its own README) |
| `RFE/` | Notebook and `rfe_results.csv` |
| `RFECV/` | Notebook and `rfecv_results.csv` |
| `Feature_Comparison/` | `feature_selection_comparison.csv`, comparison table and report |
| `automatic_feature_selection_report.pdf` | Shared short report: configurations, selected-feature counts, main results |

Each method's CSV contains the feature names and, where available, scores or rankings and the selection status.

## 4. Step 1 — Eligible feature dataset

Variables are excluded if they:
- **reveal the target** (target leakage), e.g. gestational age or variables derived from it;
- are **recorded after the intended prediction time** (labour, delivery and newborn information);
- are **administrative or reporting fields**.

The remaining candidates are checked for **availability at the first prenatal visit**, based on each variable's definition and timing. The original dataset is kept unchanged, and the eligible dataset is saved as a separate file.

## 5. Step 2 — Automatic feature selection

| Method | Type | Principle |
|---|---|---|
| Mutual Information | Filter | Scores the statistical dependence between each feature and the target, model-free |
| L1-Regularized Logistic Regression | Embedded | The L1 penalty shrinks the coefficients of uninformative features to exactly zero |
| Random Forest Feature Importance | Embedded | Ranks features by how much they reduce impurity across the forest's splits (MDI) |
| RFE | Wrapper | Repeatedly fits a model and removes the weakest features until the target number is reached |
| RFECV | Wrapper | RFE where the number of features is chosen by cross-validation inside the training data |

### Random Forest Feature Importance — summary

- **Design:** a stratified split of the training file (seed 42). Redundant CDC recodes were removed, leaving 21 variables / 73 columns.
- **Model:** one Random Forest trained on the full training partition. Importance is MDI, summed over the one-hot columns of each variable.
- **Stability:** ranking stability was checked across 4 stratified chunks and repeated seeds (Spearman ρ ≈ 0.99). Permutation importance was reported as a complementary check.
- **Result:** **18 variables (64 encoded columns) selected.**
  - Top variables: previous preterm birth, BMI, month prenatal care began, pre-pregnancy hypertension, pre-pregnancy diabetes.
  - Dropped: PRIORDEAD, RF_FEDRG, RF_ARTEC.
- Full details are in `Random_Forest_Feature_Selection/README.md`.

### Mutual Information — summary

- **Design:** the same shared split and 21-variable / 73-column feature set as Random Forest (checked by hash). Each variable is turned into one discrete code: one-hot group → category; numeric → exact values, or 20 quantile bins fitted on training rows (BMI, father's age).
- **Score:** plug-in MI per variable on all 2,574,259 training rows, Miller–Madow corrected, with a G-test; matches scikit-learn exactly.
- **Stability:** MI on each of the 4 stratified chunks (Spearman ρ ≈ 0.985, Nogueira 0.87–1.00).
- **Number of variables:** 4-fold cross-validation over the training chunks (MI re-ranked inside each fold), downstream RF and logistic regression, 1-SE rule. **Validation data not used.**
- **Result:** **all 21 variables (73 columns) kept** by the pre-registered 1-SE rule (best mean CV PR-AUC 0.2039, SE 0.0003).
  - Secondary, post-hoc subset (≥ 99% of the best CV PR-AUC): 18 variables (65 columns), dropping RF_FEDRG, M_Ht_In, MBSTATE_REC.
  - Top variables: previous preterm birth, pre-pregnancy hypertension, month prenatal care began, father's race/Hispanic origin, father's education, pre-pregnancy diabetes, BMI.
- Full details are in `Mutual_Information/README.md`.

### Other methods
See each method's folder for its configuration, parameters, random state and selected features.

## 6. Step 3 — Feature comparison

The comparison collects the selected-feature lists from all five methods and reports:
- the **number of features** selected by each method;
- the **common features** selected by all (or most) methods;
- the **method-specific features**;
- the main similarities and differences between the methods.

See `Feature_Comparison/`.

## 7. Team rules followed

1. The original dataset is kept unchanged, and the eligible dataset is saved separately.
2. Leakage, post-prediction and administrative variables are excluded.
3. Availability at the first prenatal visit is checked from each variable's definition and timing.
4. `preterm_birth` is the target, never an input feature.
5. All methods use the same eligible dataset and the same shared data partitions.
6. Preprocessing and feature selection are fitted on training data only.
7. Validation and test data are not used to select features, and RFECV cross-validation stays inside the training partition.
8. The test set is preserved, untouched, for the final model evaluation.
9. Configurations, parameters, random states and selected feature names are recorded.

## 8. Limitations

- Feature-selection results describe associations in this dataset. They are not causal effects.
- MDI importance favours continuous and many-category variables, so it should be read together with the other methods.
- Some variables (e.g. the month prenatal care began) need careful timing review for a first-prenatal-visit setting.
- Methods based on Logistic Regression are sensitive to feature scaling; tree-based methods are not.

## 9. Tools

Python · pandas · NumPy · scikit-learn · SciPy · Matplotlib · Google Colab
