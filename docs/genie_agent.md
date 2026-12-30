# Retail Decision Intelligence Agent

## 1. Overview

The Databricks Genie Agent enables business users to explore retail analytics through natural-language questions without writing SQL queries manually.

## 2. Data Sources

The agent uses Gold-layer tables containing:

- Monthly sales performance
- Product performance
- Country-level sales
- Customer segmentation
- Revenue anomalies

## 3. Business Questions

Example questions:

- Which products generate the highest revenue?
- Which countries perform best in sales?
- How does monthly revenue change over time?
- How many customers belong to each RFM segment?
- What is the difference between gross and net revenue?

## 4. Revenue Accuracy

The agent was configured with business definitions to distinguish:

- Gross sales revenue
- Total returns
- Net revenue
- Customer-segment revenue

## 5. Validation

| Metric | Verified Value |
|---|---:|
| Gross Sales | 20,476,634.02 |
| Total Returns | -1,462,424.18 |
| Net Revenue | 19,014,209.84 |
| Customer Segment Revenue | 17,374,804.25 |

## 6. Business Benefits

- Natural-language data exploration
- Reduced dependency on manual SQL queries
- Faster access to business insights
- Improved understanding of retail performance

## 7. Limitations

- The agent primarily uses Gold-layer data.
- Revenue definitions must be explicitly configured.
- Customer segmentation excludes sales without customer IDs.
- Generated answers should be validated against source data.
