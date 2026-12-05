\# Feature Selection Comparison



\## 1. Objective



This folder contains the results and documentation of the comparison of five automatic feature-selection methods applied to the preterm-birth prediction task.



The comparison aims to:

\- Identify variables selected by all five methods.

\- Identify variables selected by only some methods.

\- Compare the number of selected original variables.

\- Summarize the similarities, differences and methodological limitations.



The target variable is `preterm\_birth` (1 = preterm, 0 = term).



\## 2. Methods Compared



Five feature-selection methods are compared:



| Method | Type |

|---|---|

| L1-Regularized Logistic Regression | Embedded |

| Mutual Information | Filter |

| Random Forest Feature Importance | Embedded |

| Recursive Feature Elimination (RFE) | Wrapper |

| Recursive Feature Elimination with Cross-Validation (RFECV) | Wrapper |



All methods start from the same eligible set of 21 original variables, represented by 73 encoded columns.



\## 3. Number of Selected Variables



| Method | Selected original variables | Encoded columns |

|---|---:|---:|

| L1 Logistic Regression | 21 | 73 |

| Mutual Information | 21 | 73 |

| Random Forest | 18 | 64 |

| RFE | 18 | 64 |

| RFECV | 18 | 64 |



L1 and Mutual Information retained all 21 original variables. Random Forest, RFE and RFECV retained 18.



\## 4. Agreement Between Methods



A total of \*\*18 variables were selected by all five methods\*\*, representing 85.71% of the initial variables:



\- `BMI`

\- `DMAR`

\- `FAGECOMB`

\- `FEDUC`

\- `FRACEHISP`

\- `MAGER`

\- `MBSTATE\_REC`

\- `MEDUC`

\- `MRACEHISP`

\- `M\_Ht\_In`

\- `PRECARE5`

\- `PRIORLIVE`

\- `PRIORTERM`

\- `RF\_CESARN`

\- `RF\_INFTR`

\- `RF\_PDIAB`

\- `RF\_PHYPE`

\- `RF\_PPTERM`



Three variables were selected only by L1 and Mutual Information:



\- `PRIORDEAD`

\- `RF\_ARTEC`

\- `RF\_FEDRG`



No variables were selected by exactly three or four methods.



\## 5. Interpretation



The high agreement between the five methods indicates that 18 variables are consistently retained across different selection approaches.



L1 and Mutual Information retained the complete initial feature set, whereas the other three methods produced a reduced subset.



However, agreement between methods does not establish causality or clinical relevance. Further model evaluation and domain review are necessary.



\## 6. Methodological Considerations and Limitations



\- Random Forest used the internal validation partition's PR-AUC to determine the selected number of variables (K = 18). This is a deviation from the project's strict rule that validation data should not be used for feature selection.

\- RFE used a predefined K = 18 to match RFECV; it did not independently optimize the number of variables.

\- L1 selected K = 21 among the tested values satisfying its one-standard-error rule. This does not establish that 21 is globally optimal.

\- The secondary 99%-of-best Mutual Information result is post-hoc and is not the primary MI result.

\- Feature selection identifies statistical associations, not causal effects.

\- The availability of variables such as `PRECARE5` at the intended first-prenatal-visit prediction time requires careful review.



\## 7. Files in This Folder



| File | Description |

|---|---|

| `feature\_selection\_comparison.csv` | Variable-level comparison showing whether each method selected each original variable, the selection count and the methods selecting it |

| `feature\_selection\_comparison\_report.md` | Detailed report describing the methods, results, agreement, interpretation and methodological limitations |

| `README.md` | Overview and documentation of the feature-comparison work |



\## 8. Tools



Python · pandas · NumPy · scikit-learn · Git



