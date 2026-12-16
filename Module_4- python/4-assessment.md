# Python Assessment: End-to-End Retail Business Analytics

## 1. Business Context

A retail company sells products online across several countries. Management wants to understand its sales performance, identify valuable customers, visualise business trends, and predict future sales.

You have been hired as a **Python Data Analyst Intern**. Your task is to develop a complete data analysis and machine learning solution using Python.

## 2. Dataset

[retail_transaction.csv](Module_4-%python/retail_transactions.csv)

Use retail transactions dataset containing the following columns:

| Column | Description |
| --- | --- |
| `order_id` | Unique order identifier |
| `customer_id` | Customer identifier |
| `product` | Product name |
| `category` | Product category |
| `quantity` | Number of products sold |
| `unit_price` | Price per product |
| `order_date` | Transaction date |
| `country` | Customer country |
| `marketing_cost` | Marketing expenditure |

### Dataset consists of 

- At least **1,825 transactions**.
- At least **260 different customers**.
- Multiple product categories.
- Transactions covering at least **12 months (January 2024 to December 2025)**.
- Some missing values and duplicate records for data-cleaning practice.

## 3. Tasks and Requirements

### Part 1: Data Cleaning and Preparation

**Library:** Pandas

1. Load the dataset from a CSV file.
2. Explore the dataset using `head()`, `info()` and `describe()`.
3. Identify and handle missing values.
4. Identify and remove duplicate records.
5. Convert dates into the correct format.
6. Identify invalid prices and quantities.
7. Create a new column called `total_revenue`, calculated as `quantity * unit_price`.
8. Check the final dataset for inconsistencies.

### Part 2: Numerical Analysis

**Libraries:** NumPy and Pandas

1. Calculate total company revenue.
2. Calculate average order value.
3. Identify the highest and lowest transaction values.
4. Calculate revenue standard deviation.
5. Identify the top 10 customers by spending.
6. Calculate monthly revenue growth.
7. Identify the best-performing product category.
8. Calculate the average quantity sold per transaction.
9. Compare revenue across different countries.

### Part 3: Data Visualisation

**Library:** Matplotlib

Create visualisations to help management understand business performance:

1. Monthly revenue evolution (line chart).
2. Revenue by product category (bar chart).
3. Top 10 customers (bar chart).
4. Revenue distribution (histogram).
5. Quantity versus revenue (scatter plot).
6. Revenue by country (bar chart).

Save all charts as PNG files in the `outputs/` directory.

### Part 4: Machine Learning: Sales Prediction

**Library:** Scikit-learn

Management wants to predict future sales based on historical data.

1. Prepare historical sales data.
2. Aggregate transactions into daily or monthly sales.
3. Select relevant prediction features, such as month, day, category and marketing expenditure.
4. Split the dataset into training and testing sets.
5. Train a Linear Regression model.
6. Generate sales predictions.
7. Evaluate the model using **mean absolute error (MAE)** and **root mean squared error (RMSE)**.
8. Compare actual sales against predicted sales.
9. Visualise prediction results.
10. Explain the limitations of your prediction model.

**Bonus:** Try another algorithm, such as Random Forest Regression, and compare its performance with Linear Regression.

### Part 5: Business Recommendations

Based on your analysis, answer the following questions:

1. Which product category generates the most revenue?
2. Which countries generate the most sales?
3. Who are the most valuable customers?
4. Are sales increasing or decreasing?
5. Which months have the strongest sales?
6. Which products should the company prioritise?
7. How accurate is your prediction model?
8. What recommendations would you give management to increase revenue?

Provide evidence from your analysis to support your answers.

## 4. Expected Project Structure

```text
retail_analytics/
├── data/
│   ├── retail_transactions.csv
│   └── cleaned_transactions.csv
├── notebooks/
│   └── analysis.ipynb
├── outputs/
│   ├── monthly_revenue.png
│   ├── category_revenue.png
│   ├── customer_analysis.png
│   ├── country_revenue.png
│   └── sales_prediction.png
├── src/
│   ├── data_cleaning.py
│   ├── data_analysis.py
│   ├── visualization.py
│   └── prediction.py
├── main.py
├── requirements.txt
└── README.md
```

> **Note:** The `outputs/` directory should also contain PNG files for the revenue-distribution and quantity-versus-revenue charts required in Part 3.

## 5. Required Libraries

Install the dependencies using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Create a `requirements.txt` file containing:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

## 7. Final Deliverables

Each intern must submit:

- [ ] Complete Python source code.
- [ ] Original and cleaned datasets.
- [ ] Jupyter Notebook containing the analysis.
- [ ] Generated visualisations.
- [ ] Machine learning model and prediction results.
- [ ] README with installation and execution instructions.
- [ ] Short business report explaining findings and recommendations.

## 8. Important Guidelines

- Use **Python 3.10 or later**.
- Write clean, readable and reusable code.
- Use functions to organise your implementation.
- Avoid unnecessary code duplication.
- Add comments and docstrings where appropriate.
- Handle errors and invalid data.
- Explain the purpose of the libraries and methods used.
- Do not use pre-built analysis results; implement the calculations yourself.
- Be prepared to explain your code and technical decisions.

## 9. Learning Objectives

By completing this project, interns should demonstrate that they can:

- Manipulate and clean datasets using Pandas.
- Perform numerical operations using NumPy.
- Create meaningful visualisations using Matplotlib.
- Build and evaluate machine learning models using Scikit-learn.
- Interpret data and extract meaningful business insights.
- Transform raw data into actionable business recommendations.


**Good luck!**
