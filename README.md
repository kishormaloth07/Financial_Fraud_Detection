\# Financial Transaction Intelligence – Behavioural Fraud Detection



\## Project Overview

A machine learning project designed to identify potentially fraudulent financial transactions using transaction behaviour, account balances, and engineered financial indicators.



The project uses the PaySim synthetic mobile money transaction dataset to explore fraud patterns, engineer predictive features, train classification models, and evaluate their performance.



\## Dataset

\- Dataset: PaySim Financial Transactions

\- Total transactions: 6,362,620

\- Normal transactions: 6,354,407

\- Fraudulent transactions: 8,213

\- Fraud percentage: 0.1291%

\- Dataset format: CSV



\*\*Note:\*\* PaySim is a synthetic dataset, not real customer transaction data.



\## Project Workflow

1\. Data loading and exploratory data analysis.

2\. Missing-value and duplicate checks.

3\. Fraud distribution and transaction-type analysis.

4\. Feature engineering using transaction amounts and account balances.

5\. Categorical encoding of transaction types.

6\. Logistic Regression baseline model.

7\. Random Forest classification.

8\. Random-split and chronological evaluation.

9\. Model performance analysis and feature importance.



\## Feature Engineering

The project developed financial indicators including:

\- Amount-to-balance ratio.

\- Sender balance zero indicator.

\- Transaction-type encoding.



The final model uses 11 selected input features.



\## Machine Learning Models

\- Logistic Regression (baseline)

\- Random Forest Classifier



The Random Forest chronological model was trained using 6,082,007 transactions.



\## Chronological Test Results



| Metric | Result |

|---|---:|

| PR-AUC | 0.999993 |

| ROC-AUC | 0.9999999 |

| True Positives | 1,652 |

| True Negatives | 121,923 |

| False Positives | 3 |

| False Negatives | 2 |



Test dataset size: 123,580 transactions, including 1,654 fraudulent transactions.



The chronological test set contains later time periods than the training and validation sets.



\## Technologies Used

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook



\## Project Structure

```text

Financial\_Fraud\_Intelligence/

│

├── data/

│   └── raw/

│       └── paysim.csv

│

├── notebooks/

│   └── 01\_data\_understanding.ipynb

│

├── models/

│   └── chronological\_random\_forest.joblib

│

├── results/

│   ├── chronological\_test\_results.csv

│   └── feature\_importance.csv

│

└── README.md

```



\## Limitations

\- The dataset is synthetic and may not represent real-world fraud behaviour.

\- Very high evaluation scores should be interpreted in the context of PaySim's simulated transaction patterns.

\- Real-world deployment would require testing on independent, real transaction data and monitoring for changing fraud patterns.



\## Conclusion

This project demonstrates an end-to-end machine learning workflow for financial fraud detection, including exploratory analysis, feature engineering, imbalanced classification, chronological model evaluation, and model persistence.

