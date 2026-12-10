# Customer Sales Data Analytics – Final Project

## Project Overview
This project focuses on analyzing customer sales data to identify patterns and generate meaningful business insights. It covers data cleaning, exploratory data analysis, data visualization, and interactive dashboard development.

## 1. Problem Statement
The original customer sales dataset contained missing values, duplicate records, and unusual numerical values.

The objective is to clean and prepare the dataset, analyze customer and sales patterns, and present useful findings through an interactive dashboard.

## 2. Dataset Information
- Dataset: Customer Sales Dataset
- Initial records: 10,200
- Columns: 12
- Final records: 10,014
- Tools: Python, Pandas, Matplotlib, Seaborn, Power BI

The dataset contains customer details, age, gender, city, country, purchase amount, feedback score, signup date, and other customer-related information.

## 3. Data Cleaning Process
Data cleaning was performed using Python and Pandas.

- Identified and removed 186 duplicate records.
- Filled missing numerical values using median imputation.
- Filled missing categorical values with "Unknown".
- Converted date columns into datetime format.
- Converted phone numbers into string format.
- Checked missing values and duplicates after cleaning.

Final dataset: 10,014 rows and 12 columns.

Some missing Customer_ID and Last_Purchase_Date values were retained rather than filled with assumed information.

## 4. Exploratory Data Analysis
Exploratory Data Analysis was performed to understand customer demographics, purchasing patterns, and feedback.

Analyses included:
- Age distribution
- Purchase amount distribution
- Feedback score distribution
- Gender distribution
- Customer distribution by city
- Signup year analysis
- Numerical summary statistics

Visualizations were created using Matplotlib and Seaborn.

## 5. Interactive Dashboard
An interactive dashboard was developed using Microsoft Power BI.

### Key Performance Indicators
- Total Customers: 10,014
- Average Age: 43.62
- Average Purchase Amount: 28,685.70
- Average Feedback Score: 5.43

### Visualizations
- Customers by Gender
- Customers by City
- Total Purchase Amount by City
- Average Feedback Score by City

### Interactive Features
Gender and City slicers allow users to filter the dashboard dynamically.

## 6. Key Business Insights
- Female and male customers have nearly equal representation.
- Mumbai has the highest customer count among the listed cities.
- Medium feedback scores form the largest group, representing approximately 46.27%.
- Signup records are highest in 2022 among the years analyzed.
- Purchase amount data contains extreme values, so the average should be interpreted with caution.

Note: Signup years 2020 and 2025 may represent partial-year data. Unusual age and purchase values require further validation before business decisions are made.

## 7. Project Structure
- `01_Data` – Cleaned dataset
- `02_Data_Cleaning` – Data cleaning script and documentation
- `03_Exploratory_Data_Analysis` – EDA script, charts, and documentation
- `04_Dashboard` – Power BI dashboard and screenshot

## 8. Tools and Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Microsoft Power BI
- GitHub

## 9. Conclusion
This project provided practical experience in the complete data analytics workflow, from preparing raw data to building an interactive dashboard.

The project demonstrates how Python and Power BI can be used together to prepare data, explore patterns, and communicate meaningful customer and sales insights.