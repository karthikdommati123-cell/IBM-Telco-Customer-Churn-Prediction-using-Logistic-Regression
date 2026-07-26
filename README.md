# IBM Telco Customer Churn Prediction using Logistic Regression

## Project Overview

Customer churn is a major challenge in the telecommunications industry. Retaining existing customers is often more cost-effective than acquiring new ones. This project develops a Machine Learning model using Logistic Regression to predict whether a customer is likely to churn based on demographic, service, and account-related information.

The project demonstrates a complete end-to-end Machine Learning workflow, including data preprocessing, feature selection, feature engineering, model training, evaluation, ROC-AUC analysis, and threshold tuning.

## Business Problem

The objective is to identify customers who are likely to leave the company so that proactive customer retention strategies can be implemented.

This is a Binary Classification problem where:

- **0 → Customer Will Not Churn**
- **1 → Customer Will Churn**


## Dataset

**Dataset:** IBM Telco Customer Churn Dataset

The dataset contains customer information such as:

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Churn (Target Variable)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook


## Machine Learning Workflow

Raw Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Train-Test Split
      │
      ▼
Feature Selection
(ANOVA, Chi-Square, Correlation, VIF)
      │
      ▼
Feature Engineering
(One-Hot Encoding & Standard Scaling)
      │
      ▼
Logistic Regression
      │
      ▼
Model Evaluation
      │
      ▼
ROC Curve & AUC
      │
      ▼
Threshold Tuning
      │
      ▼
Business Interpretation

## Project Steps

✔ Data Cleaning

✔ Missing Value Treatment

✔ Duplicate Check

✔ CustomerID Removal

✔ Train-Test Split

✔ ANOVA Feature Selection

✔ Chi-Square Feature Selection

✔ Correlation Analysis

✔ Variance Inflation Factor (VIF)

✔ One-Hot Encoding

✔ Feature Scaling

✔ Logistic Regression Model

✔ Confusion Matrix

✔ Accuracy

✔ Precision

✔ Recall

✔ ROC Curve

✔ AUC Score

✔ Threshold Tuning using Youden's J Statistic

## Model Performance

| Metric | Score |
|---------|-------|
| Accuracy | **81.90%** |
| Precision | **68.67%** |
| Recall | **58.18%** |

## Threshold Tuning

Threshold tuning was performed using **Youden's J Statistic** to identify the optimal classification threshold.

Although the tuned threshold significantly improved Recall, it reduced Accuracy and Precision.

Therefore, the default threshold (**0.50**) was retained because it provided a better balance for the project's objective.

## Project Structure

IBM-Telco-Customer-Churn-Prediction/
│
├── data/
│   └── Telco_Customer_Churn.csv
│
├── notebooks/
│   └── IBM_Telco_Customer_Churn_Prediction.ipynb
│
├── images/
│   ├── roc_curve.png
│   ├── confusion_matrix.png
│   └── threshold_tuning.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Selection
- Statistical Testing
- One-Hot Encoding
- Feature Scaling
- Logistic Regression
- Model Evaluation
- ROC Curve & AUC
- Threshold Tuning
- Business Interpretation
- Machine Learning Pipeline Development


## Conclusion

This project demonstrates the complete Machine Learning lifecycle for solving a real-world customer churn prediction problem using Logistic Regression.

The model achieved strong predictive performance while illustrating important Machine Learning concepts such as feature selection, probability-based classification, ROC-AUC evaluation, and threshold tuning. The project also emphasizes how business objectives influence model evaluation and decision-making beyond traditional accuracy metrics.


**Developed by:** Your Name

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile
