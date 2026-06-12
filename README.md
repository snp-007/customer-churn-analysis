# 📊 Customer Churn Analysis & Prediction System

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-red?style=for-the-badge&logo=microsoftsqlserver)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=for-the-badge&logo=powerbi)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?style=for-the-badge&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)
![Power BI](https://img.shields.io/badge/Business%20Intelligence-Power%20BI-yellow?style=for-the-badge)
![Customer Churn](https://img.shields.io/badge/Domain-Customer%20Churn%20Analytics-success?style=for-the-badge)
![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

An end-to-end Customer Churn Analytics and Prediction System built using SQL Server, Python, Machine Learning, and Power BI.

## 🚀 Project Overview

Customer churn is one of the most critical challenges faced by subscription-based businesses. Acquiring a new customer is significantly more expensive than retaining an existing one.

This project builds a complete **End-to-End Customer Churn Analytics & Prediction System** using:

- Python
- SQL Server
- Machine Learning
- Power BI

The solution follows a complete data pipeline:

**CSV Data → SQL ETL → Data Warehouse → Machine Learning Model → Power BI Dashboard**

The project enables business stakeholders to:

- Analyze customer demographics and behavior
- Understand churn patterns
- Identify high-risk customer segments
- Predict future churners
- Support retention and marketing strategies

---

## 🎯 Business Objectives

The project was designed to achieve the following goals:

### 1. Customer Analytics

Analyze customer data across:

- Demographics
- Geography
- Services used
- Contract information
- Payment methods

### 2. Churn Analysis

Identify:

- Who is leaving
- Why they are leaving
- Which customer groups are most likely to churn

### 3. Churn Prediction

Build a machine learning model capable of predicting future churners before they leave.

### 4. Business Decision Support

Help organizations:

- Reduce customer attrition
- Improve customer retention
- Optimize marketing campaigns
- Increase customer lifetime value

---

## 🏗️ System Architecture

```text
Customer CSV Dataset
          │
          ▼
 SQL Server Import Wizard
          │
          ▼
     Staging Table
          │
          ▼
 Data Cleaning & Transformation
          │
          ▼
 Production Table
          │
          ▼
 SQL Views
          │
 ┌────────┴─────────┐
 ▼                  ▼
Power BI      Machine Learning
Dashboard      Prediction Model
                     │
                     ▼
             Predicted Churners
                     │
                     ▼
              Power BI Report
```

---

## 📂 Project Structure

```text
Customer-Churn-Analysis/
│
├── backgrounds/
│   ├── dashboard background images
│
├── Data/
│   ├── customer_data.csv
│   ├── prediction_results.csv
│
├── icon/
│   ├── dashboard icons
│
├── queries/
│   ├── SQL ETL scripts
│   ├── analysis queries
│
├── prediction.ipynb
│   ├── Machine Learning workflow
│
├── churn-analysis.pbix
│   ├── Power BI dashboard
│
├── churn-analysis-report.pdf
│   ├── Dashboard report
│
└── README.md
```

---

## 📊 Dataset Information

The dataset contains customer information including:

| Category | Features |
|-----------|-----------|
| Demographic | Gender, Age, Marital Status |
| Geographic | State |
| Customer Relationship | Tenure, Referrals |
| Services | Internet Service, Streaming Services, Security Services |
| Financial | Monthly Charges, Total Revenue, Refunds |
| Contract | Contract Type, Paperless Billing |
| Target Variable | Customer Status |

### Target Classes

```text
Stayed
Churned
Joined
```

For prediction purposes:

```text
Stayed = 0
Churned = 1
```

---

## 🗄️ SQL Data Engineering Pipeline

### Step 1: Data Import

Customer CSV data was imported into SQL Server using:

- SQL Server Management Studio (SSMS)
- SQL Import Wizard

### Step 2: Staging Layer

Raw customer data was loaded into a staging table:

```sql
stg_Churn
```

Purpose:

- Preserve original data
- Enable controlled transformations

### Step 3: Data Cleaning

Performed the following transformations:

#### Missing Value Handling

```sql
ISNULL(Value_Deal,'None')
ISNULL(Multiple_Lines,'No')
ISNULL(Internet_Type,'None')
ISNULL(Churn_Category,'Others')
ISNULL(Churn_Reason,'Others')
```

#### Data Standardization

- Null categorical values replaced
- Consistent customer service categories created
- Business-friendly labels introduced

### Step 4: Production Table

Cleaned data loaded into:

```sql
prod_Churn
```

This serves as the primary analytics table.

### Step 5: Analytical Views

#### Churn View

```sql
vw_ChurnData
```

Contains:

```sql
Customer_Status IN ('Churned','Stayed')
```

Used for:

- Churn analysis
- Machine learning

#### Joiner View

```sql
vw_JoinData
```

Contains:

```sql
Customer_Status = 'Joined'
```

Used for:

- New customer analysis
- Growth tracking

---

## 📈 Exploratory Data Analysis

### Gender Distribution

| Gender | Percentage |
|----------|-----------|
| Female | 63.07% |
| Male | 36.93% |

### Customer Status

| Status | Count |
|----------|--------|
| Stayed | 4275 |
| Churned | 1732 |
| Joined | 411 |

### Revenue Contribution

| Status | Revenue Share |
|----------|------------|
| Stayed | 82.22% |
| Churned | 17.52% |
| Joined | 0.25% |

### Top Customer States

- Uttar Pradesh
- Tamil Nadu
- Maharashtra
- Karnataka
- Haryana

---

## 🤖 Machine Learning Pipeline

### Data Preprocessing

#### Removed Columns

```python
Customer_ID
Churn_Category
Churn_Reason
```

Reason:

- Identifier column
- Information leakage

#### Label Encoding

Encoded categorical variables:

```python
Gender
Married
State
Value_Deal
Phone_Service
Multiple_Lines
Internet_Service
Internet_Type
Online_Security
Online_Backup
Device_Protection_Plan
Premium_Support
Streaming_TV
Streaming_Movies
Streaming_Music
Unlimited_Data
Contract
Paperless_Billing
Payment_Method
```

#### Target Encoding

```python
Stayed  -> 0
Churned -> 1
```

#### Train-Test Split

```python
test_size = 0.20
random_state = 42
```

---

## 🌲 Model Development

A classification model was trained to predict churn risk.

### Model Performance

#### Confusion Matrix

```text
[[819  58]
 [132 193]]
```

#### Classification Report

| Metric | Class 0 | Class 1 |
|----------|----------|----------|
| Precision | 0.86 | 0.78 |
| Recall | 0.92 | 0.65 |
| F1 Score | 0.89 | 0.71 |

#### Overall Accuracy

```text
84%
```

---

## 🔍 Feature Importance

The most influential factors affecting churn were:

1. Contract Type
2. Total Revenue
3. Total Charges
4. Monthly Charges
5. Long Distance Charges
6. Age
7. Tenure
8. State
9. Number of Referrals

### Key Insight

> Customers on month-to-month contracts with lower tenure and lower total revenue showed the highest churn probability.

---

## 📊 Power BI Dashboard

### Dashboard 1: Churn Analysis Summary

![Churn Analysis Dashboard](assets/churn-analysis-dashboard.png)

Provides:

#### KPI Cards

- Total Customers
- Total Churn
- Churn Rate
- New Joiners

#### Demographic Analysis

- Churn by Gender
- Churn by Age Group

#### Geographic Analysis

- Churn Rate by State

#### Account Analysis

- Churn by Contract Type
- Churn by Payment Method
- Churn by Tenure

#### Service Analysis

- Churn by Internet Type
- Churn by Service Usage

#### Churn Distribution

- Churn Category Breakdown

---

## 🔮 Dashboard 2: Churn Prediction

Displays machine learning outputs.

![Churn Prediction Dashboard](assets/churn-prediction-dashboard.png)

### Predicted Churner Profile

Analysis by:

- Gender
- Age Group
- State
- Tenure
- Contract Type
- Payment Method

### Customer Risk Table

Provides:

- Customer ID
- Monthly Charges
- Total Revenue
- Refunds
- Referrals

Allows business teams to directly target high-risk customers.

---

## 💡 Key Business Insights

### High Churn Segments

- Month-to-month contract customers
- Fiber optic users
- Low tenure customers
- Older age groups

### Retention Opportunities

- Encourage long-term contracts
- Offer loyalty benefits
- Improve customer support quality
- Design state-specific retention campaigns

### Revenue Protection

By targeting predicted churners early, businesses can reduce customer loss and protect recurring revenue streams.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---------|------------|
| Data Storage | SQL Server |
| ETL | SQL Server Import Wizard |
| Data Processing | SQL |
| Programming | Python |
| Machine Learning | Scikit-Learn |
| Data Manipulation | Pandas, NumPy |
| Visualization | Power BI |
| Development | Jupyter Notebook |

---

## 📌 Future Improvements

- Deploy model using Flask/FastAPI
- Real-time churn prediction API
- Automated ETL pipelines using Airflow
- Model tracking with MLflow
- Customer retention recommendation engine
- Cloud deployment on Azure/AWS
- Advanced models (XGBoost, LightGBM, CatBoost)

## 👨‍💻 Author

**Siba Narayana Parida**

Pre-Final Year Undergraduate  
National Institute of Technology Rourkela

### Skills Demonstrated

- SQL
- Data Warehousing
- ETL Development
- Data Analysis
- Machine Learning
- Power BI Dashboarding
- Business Intelligence
- Customer Analytics

---

⭐ If you found this project interesting, consider giving the repository a star.