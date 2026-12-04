# Mutual Information Feature Selection — Results

Preterm-birth classification, CDC/NCHS 2025 Natality (preprocessed). Target `preterm-birth` (1 = < 37 weeks).
Notebook: `MI_feature_selection_preterm.ipynb` · Run on free Google Colab (13.6 GB RAM, 2 CPUs) · 4 December 2026.
**Validation and test data were not used.**

## Final result
- **Primary selection (1-SE rule, fixed in advance): all 21 variables (73 columns).**
- **Secondary subset (post-hoc, ≥ 99% of the best CV PR-AUC): 18 variables (65 columns)**, dropping RF_FEDRG, M_Ht_In and MBSTATE_REC.
- Strongest variable: previous preterm birth (RF_PPTERM), 2.5× the MI of the second variable.
- The ranking is very stable across data chunks (Spearman 0.985).

## What was done
| Step | What | Result |
|---|---|---|
| 1 | Reused the RF notebook's shared split (seed 42), compact data file and feature set, checked by hash | 2,574,259 training rows in 4 chunks of ≈643,565; 286,029 validation rows (not used); all parts 10.384% preterm; 21 variables / 73 columns (8 numeric, 65 one-hot) |
| 2 | Turned each variable into one discrete code: one-hot group → category; numeric → exact values (≤ 64 distinct) or 20 quantile bins fitted on training rows | BMI (566 values → 20 bins) and FAGECOMB (78 → 18 bins) binned; MAGER, PRIORLIVE, PRIORDEAD, PRIORTERM, M_Ht_In, RF_CESARN kept exact values; no all-zero or missing rows |
| 3 | MI of each variable with the target on all training rows (plug-in, Miller–Madow corrected), G-test, scikit-learn cross-checks | Ranking below; all 21 significant; matches scikit-learn exactly (max difference 1.75e-15) |
| 3b | Checked the k-NN estimator disagreement and the effect of the number of bins | k-NN inflated by ties in count variables; ranking robust to binning |
| 4 | MI on each of the 4 training chunks; Spearman, Kendall, Jaccard, Nogueira | Very stable |
| 5 | Chose k by 4-fold cross-validation over the training chunks (MI re-ranked inside each fold), downstream RF and logistic regression, 1-SE rule | k = 21 |
| 6 | Saved final tables, selected features and run summary | `MI_final_outputs/` |

## Results

### MI ranking (training partition, 2,574,259 rows; target entropy H(Y) = 0.3334 nats)
| Rank | Variable | Concept | MI (nats, corrected) | Share of H(Y) | Levels | Chunk rank range |
|---|---|---|---|---|---|---|
| 1 | RF_PPTERM | Previous preterm birth | 0.006102 | 1.83% | 3 | 1–1 |
| 2 | RF_PHYPE | Pre-pregnancy hypertension | 0.002386 | 0.72% | 3 | 2–2 |
| 3 | PRECARE5 | Month prenatal care began | 0.002045 | 0.61% | 5 | 3–3 |
| 4 | FRACEHISP | Father's race / Hispanic origin | 0.001868 | 0.56% | 9 | 4–5 |
| 5 | FEDUC | Father's education | 0.001787 | 0.54% | 9 | 4–6 |
| 6 | RF_PDIAB | Pre-pregnancy diabetes | 0.001683 | 0.50% | 3 | 5–6 |
| 7 | BMI | Body size | 0.001599 | 0.48% | 20 | 7–7 |
| 8 | MRACEHISP | Mother's race / Hispanic origin | 0.001488 | 0.45% | 8 | 8–8 |
| 9 | RF_CESARN | Previous cesarean | 0.001310 | 0.39% | 12 | 9–9 |
| 10 | PRIORLIVE | Prior births / birth order | 0.001046 | 0.31% | 21 | 10–12 |
| 11 | DMAR | Marital status | 0.001020 | 0.31% | 2 | 10–13 |
| 12 | FAGECOMB | Father's age | 0.000961 | 0.29% | 18 | 11–13 |
| 13 | MEDUC | Mother's education | 0.000951 | 0.29% | 9 | 12–13 |
| 14 | PRIORTERM | Prior births / birth order | 0.000830 | 0.25% | 27 | 14–15 |
| 15 | MAGER | Mother's age | 0.000799 | 0.24% | 39 | 14–15 |
| 16 | PRIORDEAD | Prior births / birth order | 0.000461 | 0.14% | 13 | 16–19 |
| 17 | RF_INFTR | Infertility treatment | 0.000452 | 0.14% | 3 | 16–19 |
| 18 | RF_ARTEC | Assisted reproductive technology | 0.000449 | 0.13% | 4 | 17–18 |
| 19 | RF_FEDRG | Fertility-enhancing drugs | 0.000447 | 0.13% | 4 | 17–19 |
| 20 | M_Ht_In | Body size | 0.000282 | 0.09% | 44 | 20–20 |
| 21 | MBSTATE_REC | Mother's birthplace | 0.000159 | 0.05% | 3 | 21–21 |

All 21 variables are significant (G-test, Bonferroni 0.05/21), as expected with 2.57M rows; significance therefore does not decide how many to keep.

### Checks
- **Implementation:** own MI vs scikit-learn `mutual_info_classif(discrete_features=True)` on 300k rows: max difference 1.75e-15.
- **k-NN estimator (raw numeric values):** disagreed (Spearman 0.05) because of ties: e.g. PRIORDEAD has 98.9% of rows on one value and RF_CESARN 84.4%, and these got the most inflated k-NN values (0.0055 and 0.0162 vs 0.0005 and 0.0012 exact). The exact-value plug-in estimate is used.
- **Binning sensitivity (all training rows):**

| Bins | 5 | 10 | 20 (used) | 50 | 100 | exact |
|---|---|---|---|---|---|---|
| FAGECOMB rank | 15 | 13 | 12 | 12 | 12 | 12 |
| BMI rank | 9 | 8 | 7 | 6 | 6 | 5 |

FAGECOMB is stable from 20 bins on; BMI is ranked 5–7 depending on binning.

### Stability across the 4 training chunks
- Spearman between chunks 0.985 (min 0.974), Kendall 0.927; full partition vs chunk mean 1.000.

| Top-k | Mean Jaccard | Nogueira | Variables in all 4 chunks |
|---|---|---|---|
| 3 | 1.000 | 1.000 | RF_PPTERM, RF_PHYPE, PRECARE5 |
| 5 | 0.833 | 0.869 | 4 of 5 (RF_PPTERM, RF_PHYPE, PRECARE5, FRACEHISP) |
| 8 | 1.000 | 1.000 | top 8 identical |
| 10 | 0.879 | 0.873 | 9 of 10 |
| 15 | 1.000 | 1.000 | top 15 identical |

### Choosing k: 4-fold CV over the training chunks (mean PR-AUC ± SE; prevalence 0.104)
| k | Columns | RF PR-AUC | RF ROC-AUC | LogReg PR-AUC | LogReg ROC-AUC |
|---|---|---|---|---|---|
| 1 | 3 | 0.1265 ± 0.0001 | 0.5425 | 0.1265 ± 0.0001 | 0.5425 |
| 2 | 6 | 0.1381 ± 0.0001 | 0.5606 | 0.1381 ± 0.0001 | 0.5606 |
| 3 | 11 | 0.1541 ± 0.0003 | 0.5840 | 0.1544 ± 0.0002 | 0.5841 |
| 5 | 29 | 0.1822 ± 0.0004 | 0.6139 | 0.1830 ± 0.0005 | 0.6139 |
| 8 | 41 | 0.1945 ± 0.0005 | 0.6282 | 0.1943 ± 0.0005 | 0.6263 |
| 10 | 44 | 0.1975 ± 0.0006 | 0.6350 | 0.1961 ± 0.0005 | 0.6286 |
| 12 | 54 | 0.1992 ± 0.0005 | 0.6394 | 0.1965 ± 0.0005 | 0.6301 |
| 15 | 57 | 0.2015 ± 0.0004 | 0.6446 | 0.1987 ± 0.0004 | 0.6341 |
| 18 | 68 | 0.2030 ± 0.0004 | 0.6481 | 0.2007 ± 0.0003 | 0.6387 |
| 21 | 73 | **0.2039 ± 0.0003** | 0.6503 | 0.2021 ± 0.0002 | 0.6410 |

- Best: k = 21 (RF PR-AUC 0.2039, SE 0.0003). 1-SE rule → **k = 21** with both downstream models; every fold's MI ranking gives the same top-k sets.
- 99% rule (post-hoc) → k = 18 (0.2030 ≥ 0.99 × 0.2039).
- Downstream models: Random Forest (100 trees, 200,000 rows per tree, `min_samples_leaf=50`, `max_features="sqrt"`, no class weighting) and logistic regression (`max_iter=2000`), each trained on 500,000 stratified rows of the 3 training chunks and scored on the held-out chunk. These PR-AUC values compare subset sizes only; they are not final model performance.

## Main findings
- Previous preterm birth, pre-pregnancy hypertension and the month prenatal care began are the three strongest variables in every chunk.
- Each variable alone carries little information (≤ 1.8% of the target entropy), consistent with a PR-AUC of about 0.20.
- Performance rises steeply up to 8 variables, then slowly up to 21; no eligible variable is uninformative enough to be dropped under the 1-SE rule.

## Files (`MI_final_outputs/`)
| File | Content |
|---|---|
| `mutual_information.csv` | One row per variable: rank, MI, share of H(Y), G-test, chunk stability, `selected`, `selected_99pct` |
| `mutual_information_columns.csv` | Same at column level |
| `mutual_information_concepts.csv` | MI summed by clinical concept |
| `selected_features.csv` | Selected columns, primary (73) |
| `selected_features_99pct.csv` | Selected columns, secondary (65) |
| `run_summary.json` | Settings, split hash, stability, selection rules, versions |

## Limitations
- MI is univariate: it ignores redundancy (e.g. the three fertility variables) and interactions (e.g. height together with BMI).
- Binning BMI into 20 groups slightly underestimates its MI (rank 5–7 depending on binning).
- PRECARE5 may carry timing information (late care is only possible in longer pregnancies).
- The 99% subset rule was chosen after seeing the CV curve, so it is reported as secondary.
- Data files are not included (data-use terms and size).
