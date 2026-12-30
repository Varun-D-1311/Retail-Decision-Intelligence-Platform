# Project Documentation

## Retail Decision Intelligence Platform

### 1. Business Problem

Retail organizations generate large volumes of transactional data. Without an integrated analytics platform, businesses may struggle to:

- Monitor revenue performance.
- Identify high-value customers.
- Understand purchasing behaviour.
- Detect unusual sales patterns.
- Make timely, data-driven decisions.

### 2. Project Objectives

- Build an end-to-end automated data pipeline.
- Implement Medallion Architecture.
- Transform raw transactional data into analytics-ready tables.
- Develop interactive business dashboards.
- Perform RFM customer segmentation.
- Detect revenue anomalies.
- Enable natural-language analytics using Databricks Genie.

### 3. Dataset

- **Dataset:** Online Retail II
- **Records:** 1,027,017
- **Source format:** Excel
- **Storage:** AWS S3

### 4. Data Pipeline

- **Bronze:** Raw data ingestion and metadata tracking.
- **Silver:** Data cleaning, transformation and validation.
- **Gold:** Business aggregations, customer segmentation and anomaly detection.

### 5. Business Intelligence

Power BI dashboards provide insights into revenue trends, product performance, country-level sales and customer segments.

### 6. AI-Powered Analytics

Databricks Genie enables users to explore business metrics through natural-language questions.

### 7. Data Quality and Limitations

- Sales and returns are tracked separately.
- Customer segmentation excludes sales without customer IDs.
- Revenue metrics must distinguish gross sales from net revenue.
