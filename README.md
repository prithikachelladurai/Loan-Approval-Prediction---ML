# Loan-Approval-Prediction---ML
A Machine Learning project that predicts loan approval using Python, Pandas, NumPy, and Scikit-learn. Includes data preprocessing, exploratory data analysis, model comparison, and Random Forest classification with 87% test accuracy.
# 🏦 Loan Approval Prediction using Machine Learning

##  Project Overview

This project focuses on predicting whether a loan application will be approved or not using Machine Learning classification algorithms.

The model analyzes applicant details such as Age, Income, Loan Amount, Credit Score, and Employment Type to predict loan approval.

The project also compares multiple Machine Learning algorithms to identify the best-performing model.

##   Objectives

- Analyze loan applicant data.
- Perform data cleaning and preprocessing.
- Explore patterns using Exploratory Data Analysis (EDA).
- Build Machine Learning classification models.
- Compare model performance using evaluation metrics.
- Predict loan approval for new applicants.

##   Dataset Information

The dataset contains **1,000 records and 6 columns**.

| Column | Description |
|---|---|
| Age | Applicant's age |
| Income | Applicant's income |
| Loan_Amount | Requested loan amount |
| Credit_Score | Applicant's credit score |
| Employment_Type | Employment category |
| Loan_Approved | Target variable (0 or 1) |

**Target Variable:**
- 0 – Loan Not Approved
- 1 – Loan Approved

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

##   Project Workflow

### 1. Data Loading
Loaded the loan approval dataset using Pandas.

### 2. Data Preprocessing
- Checked missing values.
- Handled missing numerical values using Median Imputation.
- Handled missing categorical values using Most Frequent Imputation.
- Applied StandardScaler for numerical features.
- Used One-Hot Encoding for categorical features.

### 3. Exploratory Data Analysis (EDA)
- Analyzed dataset structure.
- Generated statistical summaries.
- Examined loan approval distribution.
- Analyzed numerical feature distributions.

### 4. Data Visualization
- Loan Approval Distribution.
- Numerical Feature Histograms.
- Correlation Heatmap.
- Employment Type vs Loan Approval.

### 5. Model Building

Implemented three classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### 6. Model Evaluation

Evaluated models using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

##   Model Performance

The models were compared using an 80:20 train-test split.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 79.5% |
| Decision Tree | 83.5% |
| Random Forest | **87%** |

### Best Performing Model: Random Forest

- Accuracy: 87%
- Precision: 81.36%
- Recall: 76.19%
- F1-Score: 0.787

Random Forest achieved the highest accuracy and F1-score among the three models on the test dataset.

##   New Applicant Prediction

The trained model was used to predict loan approval for a new applicant using sample details.

Input features:
- Age: 28
- Income: 50,000
- Loan Amount: 200,000
- Credit Score: 750
- Employment Type: Salaried

The model predicted: **Loan Not Approved**

This is an educational prediction example and not a real lending decision.

##   Key Learnings

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Data visualization.
- Machine Learning classification.
- Model comparison and evaluation.
- Making predictions using a trained model.

##   Future Improvements

- Perform Cross-Validation.
- Analyze feature importance.
- Tune model hyperparameters.
- Improve model evaluation and validation.
- Develop an interactive prediction interface.

##   Author

Prithika C

Interested in Data Analytics, Python, SQL, Power BI and Machine Learning.
