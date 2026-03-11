# Investor Data ETL Pipeline & Analytics Project

## Project Overview

This project demonstrates a simple **ETL (Extract, Transform, Load) data pipeline** built using Python.
The pipeline processes investor and transaction data from multiple sources, transforms the data, stores it in a MySQL database, and visualizes insights using Power BI.

The goal of this project is to simulate a basic **data engineering and analytics workflow**.

---

## Technologies Used

* Python
* Pandas
* MySQL
* Microsoft Power BI
* CSV / Excel datasets

---

## Project Workflow

Raw Data → Python ETL Pipeline → Processed Dataset → MySQL Database → Power BI Dashboard

### Steps

1. **Extract**

   * Data is collected from:

     * investors.csv
     * transactions.xlsx

2. **Transform**

   * Data cleaning
   * Dataset merging
   * Data validation
   * Handling missing values

3. **Load**

   * Processed data is saved as:

     * processed_investor_data.csv
   * Data is also inserted into a MySQL database for analysis.

4. **Analysis & Visualization**

   * SQL queries used to analyze investment trends
   * Power BI dashboard created for visualization

---

## Project Structure

investor-etl-data-pipeline

data/

* investors.csv
* transactions.xlsx

notebooks/

* investor_pipeline.py

powerbi/

* investor_dashboard.pbix
* dashboard_screenshot.png

sql/

* mysql_queries.sql

README.md

---

## Python ETL Pipeline

The Python script performs the following tasks:

* Loads CSV and Excel datasets
* Merges investor and transaction data
* Cleans and processes the dataset
* Saves processed data
* Inserts records into MySQL database

Example tasks performed:

* Data extraction using Pandas
* Data transformation and merging
* Automated dataset generation
* Database insertion

---

## MySQL Analysis

Data is stored in a MySQL database for querying and analysis.

Example queries:

* Total investment by city
* Top investors
* Investment by stock

These queries help understand investment patterns and investor behavior.

---

## Power BI Dashboard

The processed dataset is used to create an interactive Power BI dashboard.

### Key Insights

* Total investment amount
* Investment distribution by city
* Top investors
* Investment by stock

Dashboard preview:

(Add dashboard screenshot here)

---

## Learning Outcomes

This project helped demonstrate skills in:

* Building a simple ETL pipeline
* Data transformation using Python
* Working with relational databases
* Writing SQL queries for analysis
* Creating interactive dashboards in Power BI
* Organizing a data project for GitHub

---

## Future Improvements

Possible improvements for the project:

* Automate pipeline execution
* Add more data sources
* Implement scheduling using Airflow
* Deploy dashboard to Power BI Service

---

## Author

Name: Your Name
Field: Data Analytics / Data Engineering Enthusiast
Graduation Year: 2024

This project was created as part of personal learning and portfolio development.
