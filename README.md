# 🏦 LoanTap Loan Approval Case Study

## 📌 Project Overview
LoanTap is an online platform that provides customized loan products to millennials.  
This project focuses on analyzing applicant data and building a machine learning model to determine whether a loan should be approved and to suggest suitable repayment terms.

---

## 🎯 Problem Statement
Given a set of attributes for an individual, the goal is to:
- Predict whether a credit line should be extended
- Provide business recommendations for repayment terms

---

## 📊 Dataset Description

The dataset contains the following features:

| Feature | Description |
|--------|------------|
| loan_amnt | Loan amount applied by the borrower |
| term | Loan duration (36 or 60 months) |
| int_rate | Interest rate |
| installment | Monthly payment amount |
| grade | LoanTap assigned loan grade |
| sub_grade | LoanTap assigned sub-grade |
| emp_title | Borrower’s job title |
| emp_length | Employment length (0–10 years) |
| home_ownership | Home ownership status |
| annual_inc | Annual income |
| verification_status | Income verification status |
| issue_d | Loan issued date |
| loan_status | Loan status (Target Variable) |

---

## 🛠️ Technologies Used
- Python 🐍
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## ⚙️ Project Workflow

1. Data Cleaning  
   - Handling missing values  
   - Removing inconsistencies  

2. Exploratory Data Analysis (EDA)  
   - Univariate & Bivariate analysis  
   - Understanding trends and patterns  

3. Feature Engineering  
   - Encoding categorical variables  
   - Feature selection  

4. Model Building  
   - Logistic Regression  
   - Other ML models (if applied)  

5. Model Evaluation  
   - Accuracy  
   - Confusion Matrix  
   - Performance metrics  

---

## 🤖 Key Insights

- Credit history plays a major role in loan approval  
- Higher income increases approval chances  
- Loan amount and term affect risk level  

---

## 📈 Business Recommendations

- Approve loans for applicants with strong credit history  
- Offer lower loan amounts to high-risk customers  
- Adjust interest rates based on risk category  
- Prefer shorter loan terms for uncertain profiles  

---

## 🚀 How to Run the Project

1. Clone the repository:
```bash
git clone https://github.com/Arshaan-77/LoanApproval_CaseStudy.git
