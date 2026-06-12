# Credit Card Fraud Detection Using Machine Learning

## Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. Due to the highly imbalanced nature of fraud datasets, traditional accuracy metrics are not sufficient for evaluation. Multiple machine learning models were trained and compared to identify the most effective approach for fraud detection.

## Dataset

The project uses the Credit Card Fraud Detection dataset containing real-world credit card transactions.

### Dataset Characteristics

- Total Transactions: 284,807
- Normal Transactions: 284,315
- Fraudulent Transactions: 492

### Features

- Time
- Amount
- V1–V28 (PCA-transformed features)
- Class (Target Variable)
  - 0 → Normal Transaction
  - 1 → Fraudulent Transaction

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Validation
3. Exploratory Data Analysis (EDA)
4. Feature Scaling
5. Model Training
6. Model Evaluation
7. Performance Comparison

## Exploratory Data Analysis

The dataset was analyzed to understand:

- Class distribution
- Feature correlations
- Fraud vs Normal transaction patterns

Visualizations used:

- Correlation Heatmap
- Confusion Matrix
- Model Comparison Charts

## Models Evaluated

### Logistic Regression

Used as the baseline model for fraud detection.

### Random Forest

An ensemble learning algorithm based on multiple decision trees.

### XGBoost

A gradient boosting algorithm optimized for performance and predictive accuracy.

## Results

| Model | Precision | Recall | F1 Score |
|---------|---------|---------|---------|
| Logistic Regression | 0.85 | 0.56 | 0.67 |
| Random Forest | 0.97 | 0.77 | 0.86 |
| XGBoost | 0.99 | 0.81 | 0.89 |

## Performance Analysis

### Logistic Regression
- Strong baseline model
- High precision
- Lower fraud detection rate compared to ensemble methods

### Random Forest
- Significant improvement in fraud detection
- Better balance between precision and recall

### XGBoost
- Best overall performance
- Highest precision
- Highest recall
- Highest F1 Score

## Conclusion

Three machine learning models were trained and evaluated for credit card fraud detection.

Among all models tested, **XGBoost achieved the best performance**, demonstrating the strongest balance between identifying fraudulent transactions and minimizing false alarms.

### Best Model Performance

- Precision: 0.99
- Recall: 0.81
- F1 Score: 0.89

These results indicate that XGBoost is the most effective model for this fraud detection task.

## Future Improvements

- Hyperparameter Optimization
- SMOTE for Class Imbalance Handling
- Cross Validation
- Feature Importance Analysis
- Model Deployment using Flask or FastAPI
- Real-Time Fraud Detection Pipeline

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost