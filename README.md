# Analysis-of-Categorical-Data-Project-1

# Loan Approval Prediction using Logistic Regression

This project applies **binary logistic regression** to predict loan approval outcomes using applicant information such as marital status, credit history, and property area. The analysis focuses on identifying the most important predictors of loan approval while evaluating model performance and assumptions.

## Project Overview

The objective of this project is to answer:

> **Which applicant characteristics significantly influence loan approval?**

Using a loan application dataset, multiple logistic regression models were developed and refined through model selection techniques to identify the strongest predictors of approval.

## Methods Used

- **Binary Logistic Regression**
- **Stepwise Model Selection (AIC-based)**
- **Interaction Effects Analysis**
- **Model Diagnostics**
  - Multicollinearity (VIF)
  - Linearity of the Log-Odds
- **Model Evaluation**
  - Confusion Matrix
  - ROC Curve & AUC
  - Threshold Optimization

## Final Model Predictors

The final model retained the following key predictors:

- **Marital Status (`Married`)**
- **Credit History (`Credit_History`)**
- **Property Area (`Property_Area`)**

Among these, **credit history** was found to be the strongest predictor of loan approval.

## Key Findings

- Applicants with a positive credit history had significantly higher odds of approval.
- Married applicants showed moderately higher approval odds than unmarried applicants.
- Semiurban property areas were associated with higher approval rates compared to rural areas.

## Technologies Used

- **R**
- **R Markdown**
- **ggplot2**
- **caret**
- **pROC**
- **dplyr**

## Results

The final model achieved strong predictive performance and was evaluated using ROC/AUC analysis and classification metrics to assess accuracy and discrimination ability.

---
