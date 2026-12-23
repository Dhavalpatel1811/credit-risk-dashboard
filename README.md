# Credit Risk Dashboard: Loan Default Analysis

Cleaning a 150,000-borrower credit dataset, finding which groups default most, checking the risk drivers with a model, and presenting the results in Power BI.

Personal project. Built with help from Claude as an AI assistant.

## Key results

- **6x gap in default rate:** 11.62% in the High risk band, against 1.86% in the Low risk band.
- **Random Forest:** ROC-AUC of 0.85 and 74% recall on defaulters, on a held-out test set (20% of the data).
- **Main risk drivers:** credit utilization and late payment history, with 88% of the model's feature importance.

## Data

[Give Me Some Credit (Kaggle)](https://www.kaggle.com/c/GiveMeSomeCredit): 150,000 borrowers, 10 features and one target (serious payment default in the next 2 years).

## 1. Data cleaning

| Problem found | What I did |
|---|---|
| Values 96 and 98 in the late payment columns, which are error codes and not real counts | Dropped the 269 rows |
| One borrower with age 0 | Dropped the row |
| Extreme values in `DebtRatio` and `RevolvingUtilizationOfUnsecuredLines` | Capped them at 10 and 2 |
| Missing `MonthlyIncome` (about 20%) | Filled with the median |
| Missing `NumberOfDependents` (about 2.6%) | Filled with 0 |

Result: 149,730 clean rows with no missing values.

## 2. Risk segmentation

The overall default rate is 6.60%.

I built a simple risk score from debt ratio and credit utilization, then split borrowers into three equal groups:

| Risk band | Default rate |
|---|---|
| Low | 1.86% |
| Medium | 6.31% |
| High | 11.62% |

Age also matters: the default rate falls steadily from 11.10% in the youngest group (30 and under) to 2.25% in the oldest (over 70).

## 3. Model

Only about 7% of borrowers default, so both models use balanced class weights. I compare them on ROC-AUC and recall, because accuracy is misleading here: always predicting "no default" would already be about 93% accurate.

| Model | ROC-AUC | Recall (defaulters) | Precision (defaulters) |
|---|---|---|---|
| Logistic Regression | 0.848 | 72% | 21% |
| Random Forest | 0.854 | 74% | 21% |

Top features in the Random Forest:

1. Credit utilization (0.38)
2. Times 90+ days late (0.20)
3. Times 30-59 days late (0.19)
4. Times 60-89 days late (0.10)
5. Age (0.04)

The model confirms credit utilization, one of the two parts of the risk score, as the strongest driver. Debt ratio, the other part, adds little (0.02).

## 4. Power BI dashboard

I exported the cleaned data and the model predictions to CSV, then built a dashboard with a KPI header and four visuals: default rate by risk band, default rate by age group, top risk factors, and predicted risk distribution.

## Limitations

- Precision is low: about 4 in 5 borrowers flagged by the model did not default. It is useful for finding risk drivers, not for making automatic credit decisions.
- Filling missing incomes with the median put about 30,000 borrowers on the same value. The income brackets became very uneven (one has only 54 borrowers), so I do not use that breakdown as a result.
- The risk score is a simple average of two features. Adding late payment history would be the next improvement.

## Run it

```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook Test.ipynb
```

## Files

- `Test.ipynb`: cleaning, KPIs and models
- `cs-training.csv`: raw dataset
- `credit_risk_cleaned.csv`: cleaned data and model predictions, used in Power BI

## Tools

Python, Pandas, Scikit-learn, Power BI
