# CreditWise: Loan Approval Prediction System

## Overview

CreditWise is a supervised machine learning project that predicts whether a loan application should be **Approved** or **Rejected** using applicant financial, demographic, and credit-related data.

Traditional loan approval systems rely heavily on manual verification, which is often slow, biased, and inconsistent. This project demonstrates how data-driven decision-making can improve approval accuracy while minimizing financial risk for lending institutions.

The system focuses on identifying **low-risk applicants** by prioritizing **Precision** as the primary evaluation metric, ensuring that approved loans are highly reliable.

---

## Objective

- Automate loan approval decisions using supervised machine learning  
- Reduce false approvals of high-risk applicants  
- Compare multiple classification models and select the most business-appropriate one  
- Align model evaluation with real-world financial risk management  

---

## Tools & Technologies

### Python  
Primary programming language used for data preprocessing, modeling, and evaluation.

### Pandas & NumPy  
Used for data cleaning, feature engineering, handling missing values, and numerical transformations.

### Scikit-learn  
Implemented supervised learning algorithms including:
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Naïve Bayes  

Also used for model evaluation and performance comparison.

### Matplotlib & Seaborn  
Used to visualize feature distributions, approval trends, and model performance metrics.

### Jupyter Notebook  
Development environment for exploratory analysis, model building, and experimentation.

---

## Dataset Description

Each record represents a loan applicant and includes attributes such as:

- Applicant & Co-applicant Income  
- Credit Score  
- Debt-to-Income (DTI) Ratio  
- Existing Loans  
- Savings & Collateral Value  
- Loan Amount & Term  
- Employment, Education, and Property Area  

### Target Variable
- `Loan_Approved` → **1 (Approved), 0 (Rejected)**

---

## Business Questions Addressed

- Which financial attributes most influence loan approval decisions?  
- How does credit score impact approval probability?  
- Does existing debt increase rejection risk?  
- Which ML model minimizes financial risk while maintaining reliability?  

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution analysis of income, credit score, loan amount, and approval status  
- Detection of patterns influencing approvals and rejections  

### 2. Feature Engineering & Preprocessing
- Encoding categorical variables  
- Handling missing values  
- Scaling numerical features  

### 3. Model Development
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Naïve Bayes  

### 4. Model Evaluation
- Precision  
- Recall  
- F1-score  

---

## Model Evaluation Strategy (Why Precision Matters)

In loan approval systems, **false positives are extremely costly**:

- **False Positive:** High-risk applicant approved → Financial loss  
- **False Negative:** Eligible applicant rejected → Missed opportunity  

To minimize financial risk, **Precision was prioritized over Recall and Accuracy**.  
The selected model must ensure that **approved loans are truly low-risk**.

---

## Model Performance Comparison

| Model | Precision | Recall | F1-Score |
|------|----------|--------|----------|
| Logistic Regression | Moderate | Balanced | Balanced |
| K-Nearest Neighbors (KNN) | Lower | Higher | Moderate |
| **Naïve Bayes** | **Highest** | Moderate | Competitive |

### Final Model Selected: **Naïve Bayes**

Naïve Bayes achieved the **highest Precision**, making it the most suitable model for this dataset and business objective.

---

## Key Visual Insights

- **Loan Approval Distribution:** Approved vs. Rejected applications  
- **Credit Score vs Approval Rate:** Higher scores correlate strongly with approvals  
- **Debt Burden Impact:** Applicants with multiple existing loans face higher rejection rates  
- **Model Comparison:** Precision-focused performance analysis  

---

## Key Insights & Findings

- Credit score is the strongest predictor of loan approval.  
- Applicants with lower DTI ratios are significantly more likely to be approved.  
- Income alone is insufficient without good credit history.  
- Naïve Bayes outperforms other models on Precision, making it ideal for minimizing risky approvals.  

---

## Conclusion

This project highlights how machine learning can enhance loan approval systems by delivering **fast, unbiased, and risk-aware predictions**. By aligning evaluation metrics with business objectives, CreditWise demonstrates a practical and financially responsible approach to automated lending decisions.

---

## Future Scope

- Deploy the model using Flask or FastAPI  
- Integrate real-time credit bureau data  
- Implement ensemble models for improved robustness  
- Conduct fairness and bias analysis  
