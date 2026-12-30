# Retail Decision Intelligence Platform

An end-to-end retail analytics and data engineering platform built using AWS S3, Databricks, PySpark, SQL, Power BI and Databricks Genie.

## Business Problem

Retail businesses generate large volumes of transactional data but often struggle to convert it into actionable insights. This platform addresses that challenge through automated data processing, business analytics, customer segmentation and AI-powered reporting.

## Technology Stack

- **Cloud Storage:** AWS S3
- **Data Engineering:** Databricks, PySpark, SQL
- **Architecture:** Medallion Architecture
- **Business Intelligence:** Power BI
- **AI Analytics:** Databricks Genie

## Key Features

- End-to-end ETL pipeline
- Bronze, Silver and Gold data layers
- Data cleaning and quality validation
- Revenue and sales performance analysis
- Customer segmentation using RFM analysis
- Revenue anomaly detection
- Interactive Power BI dashboards
- Natural language business analytics

## Dataset

Online Retail II dataset containing over one million transaction records.

## Project Structure

```text
Retail-Decision-Intelligence-Platform/
├── notebooks/
├── power-bi/
├── docs/
├── README.md
├── .gitignore
└── LICENSE
```

## Business Insights

- Identify top-performing products and countries.
- Monitor monthly revenue trends.
- Identify high-value and at-risk customers.
- Detect unusual revenue changes.
- Analyze sales, returns and customer segmentation coverage.

## System Architecture

![Retail Decision Intelligence Architecture](docs/retail_architecture.png)

## Project Workflow

AWS S3 → Databricks Bronze → Silver → Gold → Power BI & Databricks Genie

## Author

Developed as an end-to-end data engineering and business intelligence portfolio project.
