# Customer Retention & Churn Analysis

This project was completed as **Task 2 during my Data Analytics Internship at Future Interns**.

The goal of this project was to analyze customer churn data and understand customer behavior in a subscription-based business. The analysis focuses on identifying churn patterns, customer retention trends, customer lifetime behavior, and factors that may influence whether a customer stays or leaves.

## Problem Statement

Customer churn is a major challenge for subscription-based businesses because losing customers directly impacts growth and revenue.

In this project, I explored questions like:

- Why are customers leaving?
- Which customers are more likely to churn?
- How does customer tenure affect retention?
- What factors help improve customer retention?

---

## Dataset Used

**Telco Customer Churn Dataset**

The dataset contains customer details such as:

- Customer demographics
- Subscription services
- Contract type
- Payment method
- Monthly and total charges
- Churn status

---

## Steps Performed

### 1. Data Cleaning
- Checked missing and blank values
- Cleaned `TotalCharges` column
- Converted data into suitable formats for analysis

### 2. Exploratory Data Analysis (EDA)
Analyzed:
- Overall churn rate
- Retention trends
- Churn across contract types
- Payment method behavior
- Internet service usage

### 3. Cohort Analysis
Created customer groups based on:
- Customer tenure
- Subscription plan type

This helped in understanding retention behavior among different customer groups.

### 4. Customer Lifetime Analysis
Studied customer tenure patterns to understand:
- How long customers stay
- At what stage churn is higher

### 5. Retention Drivers
Used a Random Forest model to identify features that influence churn the most.

Some important factors included:
- Contract type
- Tenure
- Monthly charges
- Payment method
- Support-related services

---

## Key Insights

- Customers on **month-to-month contracts** tend to churn more.
- Churn is higher during the **early customer lifecycle**.
- Long-term customers are more likely to stay.
- Customers using certain payment methods showed higher churn patterns.
- Support and security services appear to improve retention.

---

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Files

- `Customer_Retention_Churn_Analysis.ipynb` → Complete notebook
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` → Dataset
- `README.md` → Project documentation

---

## Learning Outcome

Through this project, I got hands-on experience in:
- Data cleaning
- Customer churn analysis
- Retention analytics
- Cohort analysis
- Generating business-focused insights from data

This project helped me understand how analytics can be used to solve real business problems and support decision-making.

---

### Internship
**Future Interns – Data Analytics Internship (Task 2)**
