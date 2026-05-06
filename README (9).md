# Customer Credit Risk Data Analysis & Preprocessing Project

## 📌 Project Overview
This project focuses on **Customer Credit Risk Data Analysis and Data Preprocessing** using Python.  
The main objective of this project is to clean, analyze, and prepare customer financial data for Machine Learning models.

The project demonstrates:
- Data loading from different sources
- Data cleaning
- Missing value handling
- Outlier detection
- Exploratory Data Analysis (EDA)
- Feature engineering
- Data preprocessing techniques

---

## 🎯 Project Objective
The goal of this project is to:
- Understand customer financial behavior
- Prepare raw data for Machine Learning
- Handle missing and inconsistent data
- Detect and manage outliers
- Improve data quality for prediction models

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- SciPy
- SQLite
- JSON

---

## 📂 Dataset Information
The dataset used in this project contains customer loan and credit-related information such as:

| Column Name | Description |
|---|---|
| customer_id | Unique customer ID |
| age | Customer age |
| gender | Gender of customer |
| annual_income | Annual income |
| loan_amount | Loan amount |
| credit_score | Credit score |
| repayment_history | Repayment history |
| employment_type | Employment type |
| education_level | Education level |
| transaction_count | Number of transactions |
| spending_ratio | Spending ratio |

---

## 📊 Project Workflow

### 1. Import Libraries
The required Python libraries are imported for data analysis and preprocessing.

```python
import pandas as pd
import numpy as np
```

---

### 2. Load Dataset
The CSV dataset is loaded using Pandas.

```python
df = pd.read_csv("customer_credit_risk.csv")
```

---

### 3. Data Understanding
The following functions are used:
- `df.info()`
- `df.describe()`
- `df.head()`

These help in understanding:
- Data types
- Missing values
- Statistical summary

---

### 4. Data Quality Report
A complete data quality report is generated to check:
- Missing values
- Duplicate values
- Unique values
- Data consistency

---

### 5. Missing Value Handling

Different techniques are used:

#### Mean Imputation
```python
SimpleImputer(strategy='mean')
```

#### Most Frequent Imputation
```python
SimpleImputer(strategy='most_frequent')
```

#### KNN Imputer
```python
KNNImputer(n_neighbors=5)
```

#### MICE Imputation
```python
IterativeImputer()
```

---

### 6. Outlier Detection
Outliers are detected using:
- Z-Score Method
- Statistical analysis

---

### 7. Feature Engineering
Additional features are created for improving analysis and model performance.

Example:
```python
df['income_was_missing']
```

---

### 8. Database & JSON Handling
The project also demonstrates:
- JSON data storage
- SQLite database integration

---

## 📈 Key Learnings
Through this project, the following concepts are learned:
- Data preprocessing
- Handling missing data
- Exploratory Data Analysis
- Feature engineering
- Data quality improvement
- Database integration

---

## ▶️ How to Run the Project

### Step 1
Install required libraries:

```bash
pip install pandas numpy scikit-learn scipy
```

### Step 2
Open the Jupyter Notebook:

```bash
jupyter notebook
```

### Step 3
Run the notebook cells one by one.

---

## 📁 Project Structure

```text
├── Data_pre_final-pr.ipynb
├── customer_credit_risk.csv
├── customer_metadata.json
├── loan_data.db
└── README.md
```

---

## ✅ Conclusion
This project demonstrates the complete workflow of data preprocessing and analysis for customer credit risk data.  
It helps in understanding how raw data can be transformed into high-quality structured data suitable for Machine Learning models.

---

## 👨‍💻 Author
Sujeet Sarvaiya

Project created for learning Data Science and AI/ML concepts.
