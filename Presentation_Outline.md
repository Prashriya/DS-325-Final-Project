# Presentation Outline  
## Alcohol Impairment in Fatal Crashes on U.S. Holidays

Suggested length: about 8–10 minutes, plus questions.

---

### Slide 1 — Title
- Project title
- Team names
- DS 325 / Fall 2026

**Say:** We studied whether fatal crashes on major U.S. holidays are more likely to involve an alcohol-impaired driver than fatal crashes on comparable non-holiday dates.

---

### Slide 2 — Research Question
- Holiday calendar dates vs comparable non-holiday dates
- Change from 2019 to 2024

**Say:** There are two parts: is there a holiday difference, and did that relationship change over time?

---

### Slide 3 — Why It Matters
- Holiday travel + alcohol are known safety concerns
- Useful for enforcement and prevention messaging

**Say:** If alcohol is a larger share of fatal crashes on holidays, agencies can target those dates more effectively.

---

### Slide 4 — Data
- NHTSA FARS, 2019–2024
- One row = one fatal crash
- MIDRVACC: 10 imputed BAC values
- Analyzed with Rubin’s rules

**Say:** We did not collapse the ten imputations into one majority-vote outcome.

---

### Slide 5 — Study Design
- 6 major holidays, calendar dates only
- Same-weekday comparison dates nearby
- 10,998 crashes total

**Optional visual:** simple holiday vs comparison diagram

---

### Slide 6 — Exploratory Finding
- Holiday: 38.64%
- Comparison: 27.82%
- Gap in every year
- New Year’s highest; overnight highest

**Say:** The descriptive pattern is clear before any formal modeling.

---

### Slide 7 — Association Results
- Hypothesis test: +10.82 pp (significant)
- Logistic OR (2019): 1.74
- Still elevated after time-of-day adjustment: 1.54
- Propensity matched paired gap: +10.25 pp

**Say:** Three different association methods give the same qualitative answer.

---

### Slide 8 — Did It Change Over Time?
- Yearly gaps vary (about 1.33 to 1.95 in odds ratios)
- Joint Holiday × Year test: p = 0.171

**Say:** The gap is present every year, but we do not have strong evidence that its size changed significantly across 2019–2024.

---

### Slide 9 — Prediction Models
- Random forest AUC ≈ 0.694
- Gradient boosting AUC ≈ 0.696
- Time of day is the top predictor
- Holiday helps, but less than time of day

**Say:** These models are for prediction. The association evidence still comes from the tests and logistic regression.

---

### Slide 10 — Limitations
- Observational study
- Single calendar dates, not holiday weekends
- Unobserved confounding still possible

---

### Slide 11 — Conclusion
1. Holiday fatal crashes have a higher alcohol-impairment share
2. Evidence of change over time is weaker
3. Practical takeaway: findings may help inform holiday-focused traffic-safety efforts

**Close with:** The strongest claim we can make is association, not causation — but the association is consistent across methods.
