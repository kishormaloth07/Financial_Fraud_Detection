# Financial Transaction Intelligence – Behavioural Fraud Detection

## Project Overview

A machine learning project designed to detect potentially fraudulent financial transactions using transaction behaviour, account balances, and engineered financial indicators.

The project uses the PaySim synthetic mobile money transaction dataset.

## Dataset

- Total transactions: 6,362,620
- Normal transactions: 6,354,407
- Fraudulent transactions: 8,213
- Fraud percentage: 0.1291%
- Dataset: PaySim synthetic financial transactions

## Project Workflow

1. Data loading and exploratory data analysis.
2. Missing-value and duplicate checks.
3. Fraud pattern analysis.
4. Feature engineering.
5. Categorical encoding.
6. Logistic Regression baseline.
7. Random Forest classification.
8. Chronological model evaluation.
9. Feature importance analysis.

## Feature Engineering

Created the following features:

- Amount-to-balance ratio.
- Sender balance zero indicator.
- Encoded transaction types.

The final model uses 11 input features.

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

The chronological Random Forest was trained on 6,082,007 transactions.

## Chronological Test Results

| Metric | Result |
|---|---:|
| PR-AUC | 0.999993 |
| ROC-AUC | 0.9999999 |
| True Positives | 1,652 |
| True Negatives | 121,923 |
| False Positives | 3 |
| False Negatives | 2 |

Test transactions: 123,580.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Limitations

PaySim is a synthetic dataset and does not represent real customer transactions. The exceptionally high model scores may reflect patterns specific to the simulation. Real-world deployment would require independent testing on actual transaction data.

## Conclusion

This project demonstrates an end-to-end machine learning workflow involving exploratory data analysis, feature engineering, fraud classification, chronological evaluation, and model persistence.
