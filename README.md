# Telco Customer Churn: Prediction & Retention Economics

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?logo=scikit-learn)](https://scikit-learn.org/)
[![License-MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Business question
A telco loses **30.5% of its monthly recurring revenue (MRR)** to churn (`$139K` of `$456K` per month, ≈ `$1.67M`/year, 7,043 customers in the IBM Telco dataset).
**Which customers should the retention team contact, and is contacting them profitable?**

## Headline results
| Question | Answer |
| :--- | :--- |
| Who churns? | Month-to-month contracts churn at **42.7%** vs 11.3% (1-year) and 2.8% (2-year) |
| How well can we rank risk? | Gradient Boosting, ROC-AUC **0.849 ± 0.010** (5-fold CV) and **0.847** on the untouched test set |
| How much does ranking help? | The top **20%** highest-risk customers contain **50%** of all churners (lift **2.5×**) |
| Is a campaign profitable? | Only when targeted. Contacting everyone loses money; contacting customers above the cost-optimal threshold (0.44) earns a positive net profit (table below) |
| When do customers leave? | **41.9%** of churners leave within the first 6 months (47% among month-to-month); average monthly hazard is 2.0% in months 1-6 vs 0.6% afterwards |

## Cost-benefit of the retention campaign (test set, 1,409 customers)
Assumptions (illustrative, replace with company data): offer cost **$50** per contacted customer; **30%** of true churners are retained when contacted; value of a retained customer = **12 months × MonthlyCharges × 40% contribution margin**. Threshold chosen on out-of-fold predictions of the training set only.

| Strategy | Customers contacted | Campaign cost | Net profit |
| :--- | :---: | :---: | :---: |
| No campaign | 0 | $0 | $0 |
| Contact everyone | 1,409 | $70,450 | **−$31,261** |
| Model-targeted (threshold 0.44) | 359 | $17,950 | **+$6,839** |

At threshold 0.44: precision 0.63, recall 0.60. The result is sensitive to the assumptions above and is based on one test split (small sample), so read it as a method, not a forecast.

![Profit curve](figures/profit_curve.png)
![Gain and Lift](figures/gain_lift.png)

## Revenue at risk
- **Realised loss:** churned customers paid **$139,131/month** (30.5% of MRR).
- **Current customers at risk:** 642 active customers have out-of-fold churn probability ≥ 0.44, representing **$49,143/month (≈ $590K/year)** in MRR.

## Power BI dashboard
![Power BI dashboard](powerbi_dashboard.png)

## Model comparison (5-fold stratified CV on the training split, mean ± std)
| Model | ROC-AUC | PR-AUC | Recall | Precision |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression (`class_weight="balanced"`) | 0.846 ± 0.012 | 0.660 ± 0.020 | 0.801 ± 0.038 | 0.517 ± 0.019 |
| Random Forest | 0.845 ± 0.009 | 0.659 ± 0.021 | 0.497 ± 0.017 | 0.676 ± 0.028 |
| Gradient Boosting | 0.848 ± 0.011 | 0.668 ± 0.021 | 0.522 ± 0.031 | 0.672 ± 0.031 |
| **Gradient Boosting (tuned, RandomizedSearchCV)** | **0.849 ± 0.010** | **0.670 ± 0.021** | 0.512 ± 0.027 | 0.672 ± 0.022 |

Recall/Precision at threshold 0.5 (LR's high recall comes from `class_weight`, not a better ranking). Final test, evaluated once: ROC-AUC 0.847, PR-AUC 0.661.
The models are statistically indistinguishable on ROC-AUC, so the extra complexity of boosting buys little here; this is a property of the dataset (mostly categorical contract/billing features).

## What drives churn (associations, not causes)
- Permutation importance (test ROC-AUC drop): `Contract` (0.111) ≫ `tenure` (0.045) > `InternetService` (0.014) > `MonthlyCharges`, `TotalCharges`.
- **Fiber optic:** raw odds ratio vs DSL is 3.1. After controlling for contract, tenure, payment method, senior status and `MonthlyCharges` it is still **2.4 (95% bootstrap CI 1.9-3.0)**: Fiber customers churn more even among similar prices and contracts. The data cannot say why (price, service quality, competitors, or an unmeasured factor).
- Survival (Kaplan-Meier): 6-month survival is 78.6% for month-to-month vs 99.7% (1-year) and 100% (2-year).

![KM survival](figures/km_survival_by_contract.png)

## Data-leakage fix (what changed vs v1)
| Issue in v1 | Fix |
| :--- | :--- |
| Scaler/encoding fit before the split; Random Forest fed scaled data | `Pipeline` + `ColumnTransformer`; scaling only for Logistic Regression |
| Power BI probabilities were predicted by a model **trained on those same customers** (optimistic) | `cross_val_predict(..., method="predict_proba", cv=5)`: every customer is scored out-of-fold |
| `pd.cut` left 1,022 customers with an empty `Risk_Level` (probability exactly 0 fell outside `(0, 0.3]`) | `include_lowest=True` + `assert df["Risk_Level"].notna().all()` |
| "Total Lost Revenue" summed `TotalCharges` of churners (historical revenue) | Replaced with lost MRR (`MonthlyCharges` of churners) |
| Single metric (accuracy / one AUC) | 5-fold CV mean ± std, PR-AUC, test set used once |

## Limitations
- **Observational snapshot:** the data cannot support causal claims (e.g. "customers leave because of price"). Associations only; a retention experiment (A/B test) is needed to measure true uplift.
- **Cost assumptions are illustrative.** Offer cost, success rate and margin must come from the business; the optimal threshold moves with them.
- **Static label:** `Churn` is a single snapshot with no calendar dates, so no temporal validation or seasonality analysis is possible.
- **Response heterogeneity ignored:** the model predicts who will churn, not who can be *persuaded*; an uplift model would target the latter.
- **Collinearity:** `MonthlyCharges` correlates strongly with service type, so individual coefficients are unstable.
- Dataset is a well-known public benchmark (IBM sample data), not a real company's production data.

## Repository structure
```text
├── 01_eda.ipynb                      # cleaning, segment analysis, lost-MRR, Kaplan-Meier survival
├── 02_modeling.ipynb                 # pipelines, CV, tuning, OOF predictions, cost threshold, lift, interpretation
├── analytical_queries.sql            # SQL exploration (DuckDB / MotherDuck)
├── churn_predictions_for_powerbi.csv # out-of-fold probabilities + Risk_Level (no nulls)
├── top_action_list.csv               # 25 highest-risk active customers
├── executive_dashboard_summary.png
├── powerbi_dashboard.png             # Power BI dashboard screenshot
├── churn_dashboard.pbix              # Power BI report (open with Power BI Desktop)
├── figures/                          # charts used above
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── requirements.txt  ·  .gitignore  ·  LICENSE
```

## Reproduce
```bash
pip install -r requirements.txt
jupyter notebook   # run 01_eda.ipynb, then 02_modeling.ipynb
```
