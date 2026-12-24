# OLA-Driver-Attrition-Prediction-Ensemble-Learning
Predicting driver attrition at OLA using ensemble learning techniques to identify churn patterns and support data-driven driver retention strategies.

# OLA – Driver Attrition Prediction Using Ensemble Learning

## Project Overview

This project focuses on predicting driver attrition at OLA using
ensemble machine learning techniques. The objective is to identify
factors associated with driver churn and help the business develop
effective retention strategies.

## Dataset

The dataset contains 19,104 records across 14 features, covering
driver demographics, income, employment history, quarterly ratings
and business performance.

The monthly records were aggregated into 2,381 driver-level observations.

## Tools & Technologies

- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn, XGBoost
- Jupyter Notebook

## Project Workflow

- Data cleaning and missing value treatment using KNN Imputer
- Exploratory Data Analysis (EDA)
- Feature engineering and driver-level aggregation
- Categorical encoding and feature scaling
- Model training and hyperparameter tuning using GridSearchCV
- Model evaluation and feature importance analysis

## Machine Learning Models

- Random Forest Classifier
- Bagging Classifier
- XGBoost Classifier
- Gradient Boosting Classifier

## Model Performance

The Gradient Boosting Classifier achieved the following results
on its test set.

| Evaluation Metric | Score |
|-------------------|-------|
| Accuracy | 90.57% |
| Precision | 93.29% |
| Recall | 93.01% |
| F1-Score | 93.15% |
| ROC-AUC | 95.40% |

## Business Recommendations

- Identify drivers at high risk of attrition for targeted intervention.
- Evaluate income growth and performance-based incentive programmes.
- Monitor driver engagement and business performance regularly.
- Develop personalised retention strategies for vulnerable driver segments.

## Key Learnings

- Ensemble learning techniques and hyperparameter optimisation
- Feature engineering using historical employment data
- Classification model evaluation and interpretation
- Translating machine learning outcomes into business recommendations

## Author

**Umar Reyaz**

[LinkedIn](https://www.linkedin.com/in/umar-reyaz-55a164272/) |
[GitHub](https://github.com/umar16257-design)
