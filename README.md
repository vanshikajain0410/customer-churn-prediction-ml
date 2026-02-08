# Customer Churn Prediction using Machine Learning

## Overview
This project focuses on building a machine learning pipeline to predict customer churn using a structured telecom dataset. The goal is to identify customers who are likely to discontinue services, with an emphasis on optimizing **recall** to better capture churn-prone users.

This project was completed as part of an academic machine learning assignment.

---

## Problem Statement
Customer churn is a critical business problem for telecom companies. Accurately predicting churn enables proactive retention strategies.  
The dataset contains customer demographics, service usage details, and subscription information.

---

## Dataset
- Telecom customer churn dataset (academic use)
- Structured tabular data
- Target variable: **Churn**

---

## Approach

### 1. Data Preprocessing
- Handled missing values
- Performed feature encoding and scaling
  
### 2. Model Training
The following models were trained and evaluated:
- Logistic Regression
- Random Forest
- Decision Tree

### 3. Model Evaluation
- Used **cross-validation** for reliable performance estimation
- Performed **hyperparameter tuning** to optimize models
- Focused on **recall** as the primary metric due to class imbalance

---

## Results
- **Best Model:** Logistic Regression  
- **Accuracy:** 79%  
- **Recall (Churn Class):** 56%

The results indicate that Logistic Regression provided the best balance between accuracy and recall for this dataset.

---

## Tech Stack
- Python
- pandas, numpy
- scikit-learn
- Jupyter Notebook

---

## Future Improvements
- Apply advanced imbalance handling techniques (SMOTE, class weighting)
- Experiment with ensemble methods
- Feature importance analysis and model interpretability
- Deployment using Flask or Streamlit

---

## Author
Vanshika Jain  
GitHub: https://github.com/vanshikajain0410
