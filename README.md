# 4SF25CI132_3B_Assessment
Online Retail Data Analysis and Feature Engineering

Project Overview:
This project focuses on analysing the Online Retail II dataset using Python to understand retail sales patterns, identify trends and extract meaningful business insights.

The project follows a complete data analysis workflow, starting from dataset selection and understanding to data cleaning, Exploratory Data Analysis (EDA), feature engineering and final documentation.

The main objective is to transform raw transactional data into a clean, structured and informative dataset that can support better business understanding and future predictive analysis.

 Dataset Description

- Dataset:Online Retail II
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- Domain: Retail and E-commerce
- Data Format: CSV
- Time Period: December 2009 – December 2011

The dataset contains transactional records from a UK-based online retail business.


Project Workflow

1. Dataset Selection and Understanding
- Selected the Online Retail II dataset.
- Identified the dataset source and business domain.
- Examined dataset dimensions, column names and data types.
- Inspected sample records and memory usage.

2. Data Quality Assessment and Cleaning
- Identified and handled missing values.
- Detected and removed duplicate records.
- Corrected inappropriate data types.
- Investigated inconsistent values and potential outliers.
- Applied suitable data-cleaning techniques while retaining useful information.
- Verified the cleaned dataset.

3. Exploratory Data Analysis (EDA)
Performed statistical analysis and data visualization to understand retail sales patterns.

The analysis included:
- Descriptive statistics for numerical and categorical attributes.
- Univariate analysis of Quantity, Price and Revenue.
- Bivariate analysis of relationships between variables.
- Multivariate analysis using correlation heatmaps.
- Monthly, yearly and hourly sales analysis.
- Country-wise and product-wise revenue analysis.

Visualizations used:
- Histograms
- Box plots
- Bar charts
- Scatter plots
- Line graphs
- Correlation heatmaps

 4. Feature Engineering
Created 13 new meaningful features using existing dataset attributes.

These include:

Date and Time Feature
- Year
- Month
- DayOfWeek
- Hour
- IsWeekend
- Quarter
- TimeOfDay

Mathematical Features
- Revenue

Categorical Features
- IsCancellation
- IsReturn

Aggregation Features
- InvoiceLineCount


Binning Features
- QuantityCategory


These features provide additional information about purchasing behaviour, transaction timing, product quantities, pricing and invoice-level activity.

 5. Final Analysis and Documentation
- Summarized the important findings from EDA.
- Explained the usefulness of engineered features.
- Compared original and transformed dataset dimensions.
- Documented assumptions, limitations and challenges.
- Exported the final feature-engineered dataset as a CSV file.
- Prepared the final project documentation.

 Key Findings

Some important observations obtained through the analysis include:

- The United Kingdom contributes the majority of sales records and generates the highest revenue.
- November 2011 recorded the highest monthly revenue.
- Thursday recorded the highest revenue among weekdays.
- 12 PM was the highest revenue-generating transaction hour.
- Some product descriptions recorded exceptionally high sales quantities.
- Quantity, Price and Revenue showed highly right-skewed distributions.
- A small number of transactions contributed unusually high quantities or revenue.

 Conclusion

This project demonstrates the complete process of data analysis, from understanding and cleaning raw data to discovering meaningful patterns through EDA and creating additional features through feature engineering.

The final transformed dataset provides a more structured and informative representation of retail transactions. The insights obtained can help understand sales performance, product demand, geographical distribution and customer purchasing patterns.

The project also provides a foundation for future work involving customer segmentation, sales prediction and machine learning applications.

---

Project Domain: Data Analytics | Retail | E-commerce

Developed using:Python and Jupyter Notebook

The original csv is put into a zip file since the dataset is huge and not able to upload into github
