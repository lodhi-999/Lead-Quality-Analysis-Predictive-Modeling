# 📊 Lead Quality Analysis & Predictive Modeling

## 📌 Project Overview

This project analyzes lead quality across multiple acquisition channels to identify the key drivers of high-quality leads and optimize marketing performance. Using statistical analysis and machine learning, the project predicts lead quality, evaluates channel effectiveness, and provides actionable recommendations for improving conversion rates.

---

## 🎯 Business Problem

The business lacked a standardized approach to evaluate lead quality across marketing channels such as Google, Yahoo, Call Centers, and Affiliate Partners, resulting in inefficient marketing spend and inconsistent conversion performance.

The objective was to:
- Identify factors influencing lead quality.
- Predict high-quality leads using machine learning.
- Evaluate marketing channel effectiveness.
- Recommend strategies to improve overall lead quality.

---

## 📂 Dataset

The dataset contains lead-level information including:

- Lead Source
- Partner
- Call Status
- Phone Score
- Address Score
- Ad Widgets
- Marketing Channel
- Lead Quality Label
- Daily Lead Records

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- SciPy
- Jupyter Notebook

---

## 🔄 Project Workflow

### 1. Data Preparation

- Cleaned and standardized raw lead data
- Handled missing values and inconsistent records
- Engineered a binary target variable (Good = 1, Bad/Unknown = 0)
- Encoded categorical features for modeling

---

### 2. Exploratory Data Analysis

Performed detailed analysis of:

- Lead quality distribution
- Marketing channel performance
- Partner-wise conversion rates
- Call status trends
- Quality trends over time

---

### 3. Statistical Analysis

Validated business hypotheses using:

- Ordinary Least Squares (OLS) Regression for trend analysis
- Chi-Square Test of Independence to evaluate the relationship between ad widgets and lead quality

---

### 4. Machine Learning

Developed a Logistic Regression model to predict lead quality by:

- Handling class imbalance using balanced class weights
- Evaluating feature importance
- Identifying key predictors such as Partner, Phone Score, and Address Score

---

### 5. Business Recommendations

Generated actionable insights to:

- Identify high-performing acquisition channels
- Flag underperforming marketing sources
- Improve lead qualification strategy
- Optimize marketing budget allocation

---

## 📈 Key Insights

- Human-assisted channels generated higher-quality leads than static online forms.
- Phone Score and Address Score were among the strongest predictors of lead quality.
- Significant differences were observed in lead quality across advertising widgets and acquisition partners.
- Machine learning and statistical validation helped prioritize marketing investments toward higher-performing channels.

---

## 📊 Visualizations

The notebook includes:

- Lead Quality Distribution
- Channel Performance Comparison
- Partner-wise Good Rate
- Trend Analysis
- Feature Importance
- Correlation Analysis

---

## 🚀 Business Impact

This project enables marketing teams to:

- Improve lead quality prediction
- Optimize campaign effectiveness
- Allocate marketing budgets more efficiently
- Support data-driven marketing decisions through statistical validation and predictive analytics

---

## 📁 Repository Structure

```
├── Lead quality Analysis and Modelling.ipynb
├── Lead_Data.csv
└── README.md
```

---

## 📌 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Logistic Regression
- Statistical Hypothesis Testing
- Predictive Modeling
- Marketing Analytics
- Business Intelligence
- Data Visualization
- Python
- Machine Learning

---

## 👨‍💻 Author

**Gaurav Lodhi**

- SQL
- Python
- Power BI
- Machine Learning
- Marketing Analytics
- Business Intelligence
