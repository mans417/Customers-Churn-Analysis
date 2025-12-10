#Customer Churn Analysis 
This repository contains a Jupyter Notebook (practicepy.ipynb) focused on Customer Churn Analysis using Python, Pandas, NumPy, and data visualization libraries.

##Project Overview
The notebook walks through a complete exploratory data analysis (EDA) process on the Customer Churn dataset.
It includes:
Data loading & inspection
Data cleaning & type conversion
Handling missing values
Feature transformation
Statistical summary
Duplicate checks
Basic preprocessing
Exploratory insights

##Key Steps Performed in the Notebook
✔ 1. Importing Libraries
The notebook imports essential data analysis and visualization libraries (pandas, numpy, matplotlib, seaborn).
✔ 2. Loading the Dataset
df = pd.read_csv("customer churn.csv")
df.head()
✔ 3. Data Structure Inspection
df.info()
Data types check
Missing values check
5. Dataset Summary
df.describe() for statistical summary
Duplicate row detection using:
df.duplicated().sum()
✔ 6. Feature Transformation
The notebook includes helper functions like:
def conv(value):
    return "yes" if value == 1 else "no"
    
   ## KPI Set

Including:

Total Customers

Churn Rate (%)

Tenure Insights

Average Monthly Charges

Average Total Charges

Segment-wise Churn (Senior, Internet Service, Contract type, etc.)

High-Value customer churn

Payment Method KPIs

Service-wise churn (Fiber optic, Streaming, Security, etc.)
