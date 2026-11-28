# CUSTOMER CHURN ANALYSIS USING PYTHON

## 1. Introduction
Customer churn refers to the situation where customers discontinue their subscriptions or stop using a company's services. Customer churn analysis helps organizations understand customer behaviour, identify cancellation patterns and improve customer retention.

This project analyzes a Telco Customer Churn dataset using Python to identify the major factors associated with subscription cancellations.

## 2. Objectives
- Analyze customer subscription cancellations.
- Identify customer behaviour and engagement patterns.
- Study the relationship between subscription duration and churn.
- Identify factors associated with customer churn.
- Recommend strategies to improve customer retention.

## 3. Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Dataset Description
The project uses the Telco Customer Churn dataset.

- Total customer records: 7,043
- Original columns: 21
- Churned customers: 1,869
- Retained customers: 5,174

## 5. Data Preprocessing
The following preprocessing operations were performed:
1. Imported the required Python libraries.
2. Loaded the CSV dataset using Pandas.
3. Inspected the dataset and its data types.
4. Identified 11 blank values in TotalCharges.
5. Converted TotalCharges into numeric format.
6. Replaced the 11 missing values with zero because the corresponding customers had zero tenure.
7. Checked and removed duplicate records.
8. Converted churn values into numerical format (Yes = 1, No = 0).

## 6. Exploratory Data Analysis
The following analyses were performed:
- Overall customer churn distribution.
- Customer churn by gender.
- Customer churn by contract type.
- Customer churn by tenure.
- Customer churn by monthly charges.
- Customer churn by internet service.
- Customer churn by payment method.
- Customer engagement analysis.
- Correlation analysis.

## 7. Major Findings
- Overall customer churn rate is 26.54%.
- Month-to-month contracts have the highest churn rate of 42.71%.
- Customers with 0–6 months of tenure have a churn rate of 52.94%.
- Electronic-check users have the highest churn rate of 45.29%.
- Fiber-optic customers have a churn rate of 41.89%.
- Customers without online security and technical support show higher churn rates.
- Churned customers have average monthly charges of $74.44, compared with $61.27 for retained customers.

## 8. Recommendations
1. Provide discounts for long-term subscription plans.
2. Improve customer onboarding and initial experiences.
3. Offer better technical support.
4. Introduce attractive customer loyalty programs.
5. Review pricing and service quality.
6. Encourage automatic payment methods.
7. Monitor customers with low engagement.

## 9. Conclusion
The Customer Churn Analysis project successfully identifies important patterns associated with subscription cancellations. The analysis indicates that contract type, customer tenure, payment method, internet service and customer engagement are important factors associated with churn.

By using these findings, telecommunications companies can develop effective customer retention strategies, improve customer satisfaction and reduce subscription cancellations.

**The project demonstrates how Python-based data analysis and visualization can support business decision-making.**
