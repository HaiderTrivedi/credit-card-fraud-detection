# Credit Card Fraud Detection

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-green)
![SMOTE](https://img.shields.io/badge/SMOTE-Imbalanced-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Business Problem
A European bank wants to automatically detect fraudulent credit card 
transactions in real time. With only 0.17% of transactions being fraud, 
standard models fail — this project solves the extreme class imbalance 
problem using SMOTE and builds a high recall fraud detector.

## Key Results
| Metric | Value |
|---|---|
| Transactions analysed | 284,807 |
| Fraud rate | 0.173% |
| Model AUC Score | 0.978 |
| Fraud Recall | 90% |
| Fraud cases caught | 88 of 98 |
| Value of caught fraud | €10,758 |
| Value of missed fraud | €1,222 |

## Visualizations

### Class Distribution
![Distribution](reports/class_distribution.png)

### Fraud vs Legitimate Patterns
![Patterns](reports/fraud_vs_legitimate.png)

### Confusion Matrix
![Confusion Matrix](reports/confusion_matrix.png)

### Precision-Recall Curve
![PR Curve](reports/precision_recall_curve.png)

## Tech Stack
`Python` `Pandas` `Scikit-learn` `XGBoost` `SMOTE` `Jupyter`

## How the Model Works
1. Exploratory analysis of fraud vs legitimate patterns
2. 80/20 train/test split with stratification
3. SMOTE applied to training data only to fix class imbalance
4. XGBoost trained on balanced data
5. Evaluated on real unbalanced test data
6. Precision-Recall curve for threshold selection

## Key Insights
1. Fraudulent transactions average €122 vs €88 legitimate
2. Fraud is more evenly distributed across all hours
3. SMOTE boosted recall from baseline to 90%
4. AUC of 0.978 shows near perfect fraud separation

## Business Recommendations
1. Deploy model to flag transactions above 70% fraud probability
2. Apply extra verification for large nighttime transactions
3. Review missed fraud cases monthly to retrain model
4. Set recall threshold at 90% to balance fraud prevention
   with customer experience

## How to Run
\```bash
git clone https://github.com/YOUR_USERNAME/credit-card-fraud-detection
cd credit-card-fraud-detection
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
\```

## Dataset
[Credit Card Fraud Detection — Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)