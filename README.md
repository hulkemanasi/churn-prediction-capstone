# Capstone: Customer Churn Prediction & Retention Targeting (Task 6)

Data Analyst Internship – Yuva Intern | Manasi Laxmikant Hulke

An end-to-end data science project that predicts which telecom customers will churn, explains why, and turns the predictions into a profitable retention strategy.

## Problem
26.5% of customers churn. Retention offers cost money, so they should go only to the customers who are most likely to leave.

## Approach
1. **Data preparation** – cleaned the IBM Telco Customer Churn data (7,043 customers), engineered 5 features, stratified 80/20 split
2. **Modelling** – compared 5 models with 5-fold cross-validation (Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, baseline)
3. **Evaluation** – ROC-AUC, recall, precision, F1, confusion matrix, ROC and PR curves, risk deciles
4. **Interpretation** – odds ratios and permutation importance
5. **Business impact** – cost-based threshold selection
6. **Error analysis, limitations and recommendations**

## Results
| Metric (test set) | Value |
|---|---|
| ROC-AUC | **0.846** |
| Recall (threshold 0.5) | 0.80 |
| Churn rate in riskiest 10% | 75.9% |
| Best business threshold | 0.70 → est. net benefit $26K on the test set |

Top churn drivers: short tenure, month-to-month contract, new customer (≤ 6 months), fiber-optic internet.

## Files
- `churn_prediction_capstone.ipynb` – full analysis and model
- `Capstone_Presentation.pptx` – project presentation
- `data/Telco-Customer-Churn.csv` – dataset (IBM, public)
- `outputs/` – charts, model comparison, threshold analysis, at-risk customer list

## Run
```bash
pip install -r requirements.txt
jupyter notebook churn_prediction_capstone.ipynb
```
