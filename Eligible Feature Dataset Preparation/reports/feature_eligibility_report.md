# Feature Eligibility Report

Generated: 2026-11-20 21:09:45

## 1. Project Information
- Source dataset: Nat2025PublicUS.csv
- Data dictionary: data_dictionary.csv
- Total dictionary variables: 228

## 2. Target Definition
- Target variable: `preterm-birth`
- Source variable: `OEGest_Comb`
- Target = 1 when gestational age is below 37 weeks.
- Target = 0 when gestational age is 37 weeks or more.
- Missing and documented special codes are not assigned a class.

## 3. Eligibility Results
- Eligible predictors: 43
- Excluded variables: 185

### Eligibility Decisions
- eligible: 43
- excluded: 185

### Temporal Availability
- no: 182
- yes: 46

## 4. Target Distribution
- Non-preterm births: 3,243,586
- Preterm births: 376,404
- Total valid target observations: 3,619,990

## 5. Leakage Prevention
- The original gestational-age variable is used only to derive the target.
- OEGest_Comb and its related recodings are excluded from predictors.
- Eligibility is based on temporal availability and documented manual review.

## 6. Generated Files
- Manual review: `feature_eligibility_review.csv`
- Preliminary screening: `preliminary_feature_screening.csv`
- Eligible dataset: `eligible_dataset.csv`
- Excluded variables: `excluded_variables.csv`

## 7. Methodological Limitation
Keyword screening is preliminary and does not replace manual assessment.
The eligibility assessment depends on the quality of the variable definitions,
the temporal availability analysis, and the supporting documentation.
Statistical feature selection is a separate subsequent stage.