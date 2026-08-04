# Credit Risk Dashboard — Loan Default Analysis

> A self-directed data analysis project: cleaning a 150K-row credit dataset, defining risk KPIs, training a default-prediction model, and shipping a Power BI dashboard — end to end, on my own.

---

## The Brief

My "manager" for this one was Claude. The assignment came in like this:

> *"You're joining as a junior data analyst on the credit risk team. Here's a raw loan dataset — 150,000 borrowers, one target column: did they seriously default in the next 2 years. I want you to clean it, define the KPIs a risk team would actually care about, build a quick model to confirm what's driving default, and package the whole thing into a dashboard I could screenshot for a stakeholder deck. You've got a 2-4 hour budget. Model quality isn't the point — the risk segmentation is. Go."*

No hand-holding beyond that. I owned the analysis decisions, debugged my own outputs, and iterated until the numbers held up.

---

## Step 1 — Data Exploration & Cleaning

Dataset: [Give Me Some Credit (Kaggle)](https://www.kaggle.com/c/GiveMeSomeCredit) — 150,000 borrowers, 10 features + target.

First pass with `.isnull().sum()` and `.describe()` flagged the usual real-world mess:

- `MonthlyIncome` — ~20% missing
- `NumberOfDependents` — ~2.6% missing
- `age` — a row with age = 0 (impossible)
- `NumberOfTimes90DaysLate` / `30-59` / `60-89` — a chunk of rows sitting at **96 or 98**, which turned out to be sentinel/placeholder error codes baked into this dataset, not real late-payment counts
- `RevolvingUtilizationOfUnsecuredLines` and `DebtRatio` — both are meant to behave like ratios, but had max values in the tens of thousands, wildly distorting the mean vs. median

**What I did:**
- Dropped the ~269 rows carrying the 96/98 sentinel values
- Dropped the single age = 0 row
- Winsorized (capped, didn't drop) `DebtRatio` at 10 and `RevolvingUtilizationOfUnsecuredLines` at 2, to keep the ~19% of rows they affected without letting extreme outliers distort the stats
- Imputed missing `MonthlyIncome` with the median, `NumberOfDependents` with 0

Result: **149,730 clean rows, zero nulls.**

`[ 📷 screenshot: cleaning code + output ]`
`[ 💻 code: see Test.ipynb ]`

---

## Step 2 — KPI Definition

This is the part that mattered most — the model is a footnote, the segmentation is the deliverable.

- **Overall default rate:** 6.60%
- **Default rate by age band** — clean, monotonic decline: 11.10% (`<30`) down to 2.25% (`70+`). Younger borrowers default at ~5x the rate of the oldest cohort.
- **Risk Band** (composite score from `DebtRatio` + `RevolvingUtilization`, split into tertiles):

| Risk Band | Default Rate |
|---|---|
| Low | 1.86% |
| Medium | 6.31% |
| High | 11.62% |

**High-risk borrowers default at ~6.2x the rate of low-risk borrowers.** That's the headline number.

One thing I caught and didn't sweep under the rug: the income-bracket breakdown came out non-monotonic (Q3 spiking above Q1/Q2). Dug into it and found the median-imputation on the missing 20% of `MonthlyIncome` created an artificial cluster that landed entirely inside one quintile, distorting that bracket. Flagged it as a known limitation instead of presenting a misleading chart.

`[ 📷 screenshot: KPI outputs ]`

---

## Step 3 — Quick Model

Logistic Regression and Random Forest, both with `class_weight='balanced'` (the target is ~7% imbalanced, so this was necessary to stop the model from just predicting "no default" for everyone).

| Model | ROC-AUC | Recall (defaulters) |
|---|---|---|
| Logistic Regression | 0.848 | 72% |
| Random Forest | 0.854 | 74% |

Accuracy (~80%) is intentionally not the headline metric — a naive model predicting "no default" for everyone would already score ~93% on this imbalanced data. AUC and recall are the numbers that actually mean something here.

**Top risk factors (feature importance):**
1. Revolving credit utilization
2. 90+ days late history
3. 30-59 days late history
4. 60-89 days late history
5. Age

These four delinquency/utilization features account for ~90% of the model's predictive power — which independently validates the risk-band segmentation from Step 2.

`[ 📷 screenshot: model output `
`[ 💻 code: see Test.ipynb ]`

---

## Step 4 — Power BI Dashboard

Exported the cleaned data + model predictions to CSV and built a 4-visual dashboard: risk-band default rate (color-coded green/amber/red), age-group default rate, top risk factors, and predicted-risk distribution — plus a KPI header card.

`[ 🔗 https://aivancity-my.sharepoint.com/:u:/r/personal/dhavalkumar_patel_aivancity_education/Documents/credit-risk-dashboard.pbix?d=w35c126c213674076aa0e57b9478d28a3&csf=1&web=1&e=OVgr9d ]`

---

## The Takeaway

> Borrowers in the High risk band — driven primarily by revolving credit utilization and delinquency history — default at **11.62%**, roughly **6x** the rate of the Low risk band (1.86%). A Random Forest model trained on the same features confirms this, reaching an AUC of 0.85 and correctly flagging ~74% of actual defaulters, with utilization and payment history alone explaining nearly 90% of the model's predictive signal.

---

## Manager's Review (10/10... or is it?)

`[ fill in after the LinkedIn post — this is where the "rating" story beat goes ]`

---

## Tech Stack

`Python` · `Pandas` · `scikit-learn` (Logistic Regression, Random Forest) · `Power BI`

## Repo Contents

- `Test.ipynb` — full cleaning, KPI, and modeling code
- `credit_risk_cleaned.csv` — cleaned dataset used for the dashboard
- `dashboard/` — Power BI file + screenshots
