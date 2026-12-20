# 4SF25CI178_VAISHNAVI_ASSIGNMENT
# Credit Card Fraud Detection – Exploratory Data Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering using a credit card fraud detection dataset.

The objective is to understand transaction patterns, identify factors associated with fraudulent transactions, clean the dataset, and create meaningful features for further analysis and predictive modelling.

## Dataset

**Dataset:** Credit Card Fraud Detection  
**Source:** Kaggle – kartik2112/fraud-detection

The dataset contains transaction details such as:
- Transaction date and time
- Transaction amount
- Merchant and transaction category
- Customer information
- Customer and merchant geographical coordinates
- Fraud classification

The dataset is divided into training and testing files.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### 1. Data Loading and Inspection
- Loaded training and testing datasets.
- Examined dataset dimensions, columns and data types.
- Inspected sample records and statistical summaries.

### 2. Data Cleaning
- Checked missing values and duplicate records.
- Handled missing numerical and categorical values.
- Converted date columns into datetime format.
- Removed unnecessary columns.
- Checked invalid transaction amounts.

### 3. Exploratory Data Analysis
Performed:
- Univariate analysis
- Bivariate analysis
- Multivariate analysis
- Correlation analysis

Visualisations were used to understand transaction amounts, fraud distribution, transaction categories, customer demographics and transaction timing.

### 4. Feature Engineering

Created 12 additional features:

1. Transaction hour
2. Transaction day
3. Transaction month
4. Transaction year
5. Day of week
6. Weekend indicator
7. Customer age
8. Age group
9. Transaction amount category
10. Transaction time category
11. Customer-to-merchant distance
12. Customer transaction count

### 5. Final Data Validation
- Checked missing values.
- Verified duplicate records.
- Ensured consistent columns across training and testing datasets.
- Exported the processed datasets as CSV files.

## Key Findings

- Fraudulent transactions represented a small proportion of all transactions.
- Fraudulent transactions had a higher average transaction amount than legitimate transactions.
- Shopping-related online transactions showed a comparatively higher fraud rate.
- Fraud rates varied across transaction hours and customer demographics.
- Transaction timing, amount and geographical distance provided useful analytical insights.

## Final Dataset Summary

| Dataset | Rows | Columns |
|---|---:|---:|
| Processed Training Dataset | 283,144 | 33 |
| Processed Testing Dataset | 271,489 | 33 |

Both processed datasets contain zero missing values and zero duplicate records.

## Repository Structure

```text
USN_SECTION/
│
├── EDA_Fraud_Detection.ipynb
├── README.md
├── processed_fraud_train.csv
├── processed_fraud_test.csv
└── dataset/
    ├── fraudTrain.csv
    └── fraudTest.csv
```

## Limitations

- The dataset has a highly imbalanced fraud distribution.
- Observed patterns represent associations and do not establish causation.
- Customer age is calculated approximately using transaction year and birth year.
- Customer transaction count is calculated over the available dataset and is not a historical, point-in-time feature.

## Conclusion

This project demonstrates the application of Exploratory Data Analysis and Feature Engineering to a credit card fraud detection dataset.

The analysis helped identify transaction patterns, understand data characteristics and prepare the dataset for further experimentation and predictive modelling.

## Author

**Vaishnavi Poojary**  
AIML Engineering Student
