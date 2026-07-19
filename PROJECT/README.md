# Smart Fraud Detection Pipeline using PySpark & Spark SQL

## Project Overview

This project implements a scalable fraud detection data pipeline using **PySpark**, **Spark SQL**, **Databricks**, and **Delta Lake**. The pipeline follows the **Medallion Architecture (Bronze, Silver, and Gold layers)** to ingest, clean, transform, and analyze transaction data for fraud detection.

The project processes account, transaction, and fraud watchlist datasets to identify fraudulent transactions and generate business insights.

---

## Technology Stack

- Python
- PySpark
- Spark SQL
- Databricks
- Delta Lake

---

## Project Architecture

```
Source CSV Files
        │
        ▼
 Bronze Layer
 (Raw Data Ingestion)
        │
        ▼
 Silver Layer
 (Data Cleaning & Enrichment)
        │
        ▼
 Gold Layer
 (Fraud Detection)
        │
        ▼
 Business Insights
```

---

## Project Structure

```
PROJECT
│
├── README.md
├── data
│   ├── Raw_data
│   ├── bronze_data
│   ├── silver_data
│   └── gold_data
│
├── notebooks
│   ├── 1_Bronze_Ingestion.ipynb
│   ├── 2_Silver_Transformation.ipynb
│   └── 3_Gold_Fraud_Detection.ipynb
│
├── screenshots
│
└── docs
    └── Project_Report.pdf
```

---

# Dataset Description

The project uses three datasets.

### Accounts Dataset

Contains customer account information including:

- Account ID
- Customer Name
- Account Type
- Branch
- Credit Limit

### Transactions Dataset

Contains transaction details including:

- Transaction ID
- Account ID
- Transaction Date
- Amount
- Merchant
- City

### Fraud Watchlist Dataset

Contains fraud-related information including:

- Account ID
- Fraud Type
- Flagged Date

---

# Pipeline Workflow

## Bronze Layer

- Read raw CSV files
- Validate schema
- Store raw data without modifications

---

## Silver Layer

- Handle missing values
- Remove duplicate records
- Validate data types
- Join Accounts and Transactions
- Create Enriched Dataset

---

## Gold Layer

- Join Enriched Dataset with Fraud Watchlist
- Create Fraud Flag
- Generate Gold Dataset
- Produce Business Insights

---


# Business Insights

The pipeline generated the following insights:

| Metric | Value |
| Total Transactions | 192 |
| Fraud Transactions | 24 |
| Normal Transactions | 168 |
| Highest Fraud Branch | Pune_FC |
| Highest Fraud Merchant | ATM |
| Highest Fraud Account Type | Current |
| Total Fraud Amount | ₹2,885,252.55 |
| International Fraud | Higher than Domestic |

---

# Key Features

- Medallion Architecture implementation
- Delta Lake integration
- Data Cleaning
- Data Enrichment
- Fraud Detection
- Business Analytics
- Scalable Data Engineering Pipeline

---

# How to Run

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Upload the datasets into Databricks.

3. Execute the notebooks in the following order:

```
1_Bronze_Ingestion.ipynb

↓

2_Silver_Transformation.ipynb

↓

3_Gold_Fraud_Detection.ipynb
```
# Execution Order

Run the notebooks in the following order:

1. 1_Bronze_Ingestion.ipynb
2. 2_Silver_Transformation.ipynb
3. 3_Gold_Fraud_Detection.ipynb

Each notebook depends on the output of the previous layer.

# Note

This project was developed and tested in **Databricks Community Edition**.

Before running the notebooks:

1. Upload the datasets from the `data/raw_data` folder to your Databricks workspace.
2. Update the dataset file paths in the notebooks according to your Databricks workspace or Volume location.
3. Execute the notebooks in the order mentioned above.

4. View the generated outputs and business insights.

---

# Output

The pipeline generates:

- Bronze Tables
- Silver Clean Tables
- Silver Enriched Dataset
- Gold Fraud Detection Dataset
- Business Insights

---

# Screenshots

The repository contains screenshots for:

- Bronze Layer
- Silver Layer
- Gold Layer

---

# Future Enhancements

- Real-time fraud detection using Spark Structured Streaming
- Machine Learning-based fraud prediction
- Interactive dashboards using Power BI or Tableau
- Cloud deployment using Azure or AWS
- Automated fraud alert system

---

# Author

**Maheshwari Dothre**

Data Engineering Internship Project

Celebal Technologies