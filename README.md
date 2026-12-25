# Retail_Sales_Project

## Project Overview
This project demonstrates an end-to-end Retail Sales Data Engineering workflow using Azure, Databricks, PySpark, and Power BI.

The objective is to process retail sales data, clean and transform multiple datasets, generate business-level aggregated results, and build an interactive Power BI dashboard.

## Technologies Used
Microsoft Azure – Cloud platform
Azure Storage – Data storage
Azure Databricks – Data processing environment
PySpark – Data cleaning, transformation, and aggregation
Delta Lake – Storage of Gold datasets
Power BI – Data visualization and reporting
GitHub – Project version control

## Dataset Description
The project uses four retail datasets:

- Customers
- Products
- Stores
- Transactions

The datasets contain customer, product, store, and transaction information.

## Data Engineering Workflow

# 1. Data Ingestion
- Loaded the source Parquet datasets into Databricks.
- Read the datasets using PySpark.

# 2. Data Cleaning and Transformation
- Handled missing values.
- Removed duplicate customer records.
- Converted columns into appropriate data types.
- Prepared datasets for further processing.

# 3. Silver Layer
- Joined transactions with customers, products, and stores.
- Calculated total transaction amounts using quantity and product price.

# 4. Gold Layer
Created aggregated datasets for:
- Category-wise sales
- Store-wise sales
- Customer-wise sales
- Monthly sales
- Detailed retail sales summary for Power BI

# 5. Data Visualization
- Exported the Gold sales summary for Power BI.
- Created an interactive Retail Sales Dashboard.
- Analyzed sales performance across products, categories, stores, and dates.

## Key Project Results
Based on the processed sample dataset:

- Total Sales: Rs.134,570.74
- Total Transactions: 30
- Total Quantity Sold: 101
- Highest Sales Category: Electronics

## Project Structure

```text
Retail_Sales_Project/
│
├── notebooks/
│   └── Retail_Sales_Pipeline.ipynb
│
├── Powerbi/
│   └── Retail_Sales_Project.pbix
│
└── README.md
```

## Project Outcome
Successfully developed a retail sales data pipeline using PySpark and created a Power BI dashboard to transform raw retail data into meaningful business insights.

---

## Power BI Dashboard Preview

![Retail Sales Dashboard](screenshots/Retail_Sales_dashboard.png)

**Author:** Sri Lakshmi Sowmya Pasupuleti
