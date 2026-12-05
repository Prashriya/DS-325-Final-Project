# Alcohol Impairment in Fatal Crashes on U.S. Holidays

## Team Project Report Draft  
DS 325 — Fall 2026

### Research Question
How does the proportion of fatal motor-vehicle crashes involving an alcohol-impaired driver differ between major U.S. holiday calendar dates and comparable non-holiday dates, and how has this relationship changed from 2019 to 2024?

### Why This Project Matters
Holiday travel and drinking are both common public-safety concerns. If alcohol impairment makes up a larger share of fatal crashes on major holidays than on comparable non-holiday dates, that finding can support holiday-focused enforcement, messaging, and prevention work by traffic-safety agencies and local partners.

### Data Source
NHTSA FARS (2019–2024) and MIDRVACC multiple-imputation BAC documentation.

**References**
- National Highway Traffic Safety Administration. *Fatality Analysis Reporting System (FARS)*.
- National Highway Traffic Safety Administration. *Multiple Imputation of Missing Blood Alcohol Concentration (BAC) Values in FARS*.

We used the Fatality Analysis Reporting System (FARS) from the National Highway Traffic Safety Administration (NHTSA) for 2019–2024. Each analysis row is one fatal crash. Alcohol impairment came from the MIDRVACC multiple-imputation BAC files (`A1`–`A10`). Following NHTSA guidance, we analyzed all ten imputations and combined results with Rubin’s rules instead of collapsing them into one majority-vote outcome.

### Study Design
- **Holidays:** New Year’s Day, Memorial Day, Independence Day, Labor Day, Thanksgiving Day, and Christmas Day (calendar dates only; not multi-day holiday periods)
- **Comparison dates:** two nearby same-weekday dates for each holiday, with special shifts for Christmas and New Year’s Day to avoid other holidays
- **Sample:** 4,035 holiday crashes and 6,963 comparison crashes (10,998 total)
- **Outcome:** alcohol-impaired driver (BAC ≥ 0.08) measured with ten imputations
- **Main exposure:** holiday calendar date vs comparison date

### Methods
1. Exploratory analysis of holiday gaps by year, holiday, time of day, weather, and speeding
2. Multiple-imputation hypothesis test of the holiday vs comparison difference
3. Logistic regression with holiday × year interaction, plus a model adding time of day
4. Propensity-score matching on year and weather group, with paired MI outcome comparison
5. Random forest and gradient boosting for prediction, with hyperparameters selected once on `IMPAIRED_1` and then applied across all ten imputations

### Main Results
- Holiday impairment share: **38.64%**
- Comparison impairment share: **27.82%**
- Combined difference: **10.82 percentage points** (95% CI: 8.71 to 12.92; p < 0.001)
- 2019 holiday odds ratio: **1.74** (95% CI: 1.32 to 2.29)
- After accounting for time of day: holiday OR **1.54** (95% CI: 1.16 to 2.06)
- Propensity-matched paired gap: **10.25 percentage points** (95% CI: 7.85 to 12.64)
- Holiday × year joint test: **p = 0.171** (not significant)
- Random forest mean test AUC: **0.694**
- Gradient boosting mean test AUC: **0.696**
- Strongest predictive feature in both ML models: **time of day**

### Interpretation
Fatal crashes on these major holiday calendar dates have a higher share of alcohol impairment than fatal crashes on comparable non-holiday dates. That finding is consistent across hypothesis testing, logistic regression, and propensity-score matching.

The holiday gap appears in every year from 2019 to 2024, but the formal joint test does not provide strong evidence that the size of the association itself changed significantly over time. Descriptive year-to-year variation should therefore be discussed carefully.

The machine-learning models are useful for prediction, not as the primary association evidence. Time of day matters most for predicting alcohol impairment, which aligns with the EDA finding that overnight and evening crashes are much more likely to involve alcohol.

### Limitations
- FARS includes fatal crashes only
- Observational data: results describe association, not proven causation
- Holidays defined as single calendar dates, not multi-day holiday periods
- Propensity matching balances only observed covariates included in the model
- Speeding was explored but excluded from primary models because of missingness

### Conclusion
Alcohol impairment accounts for a larger share of fatal crashes on major U.S. holiday calendar dates than on matched comparison dates. This supports continued holiday-focused traffic-safety efforts. Claims about change over 2019–2024 should remain cautious because the holiday-by-year interaction was not jointly significant.
