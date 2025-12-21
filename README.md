# SaaS KPI Dashboard -- Data Analytics Project

## Overview

This project demonstrates an end-to-end data analytics workflow for a
SaaS business, starting from raw, messy data and ending with an
executive-level KPI dashboard. The objective is to build reliable
metrics for revenue, customer growth, and churn while applying
real-world data cleaning, validation, and documentation practices.

The project simulates how a Data Analyst would work with imperfect
production data to deliver trustworthy insights for business
stakeholders.

## Business Questions

-   How much recurring revenue does the business generate each month
    (MRR)?
-   Is the customer base growing or shrinking over time?
-   What percentage of customers churn each month?
-   Which subscription plans contribute the most to revenue?
-   Are there any concerning trends leadership should be aware of?

## Data Sources

-   customers_raw_messy.csv
-   subscriptions_raw_messy.csv
-   payments_raw_messy.csv

## Data Cleaning & Preparation

Data cleaning was performed using Python (Pandas), followed by
validation using SQL.

Steps included: - Removing records with missing or invalid customer
IDs - Standardizing plan and country values - Converting date fields
into proper formats - Removing invalid or negative payment amounts -
Validating cleaned datasets before analysis

## Data Assumptions

-   Each customer_id represents a unique customer.
-   A customer may have multiple subscriptions over time.
-   Customers without signup dates are excluded from growth metrics but
    included in revenue metrics.

## Data Quality Warnings

-   Some signup dates are missing.
-   Payment timing may not align exactly with subscription periods.
-   Current month metrics may be incomplete.

## Edge Case Handling

-   Multiple subscriptions are treated as independent lifecycles.
-   Overlapping subscriptions count as one active customer.
-   Invalid payments are excluded.

## KPIs & Metrics

-   Monthly Recurring Revenue (MRR)
-   Active Customers
-   New Customers per Month
-   Churn Rate
-   Revenue by Plan

## Tools Used

-   Python (Pandas)
-   SQL (PostgreSQL)
-   Power BI / Tableau

## Author

Muhammad Afzal
