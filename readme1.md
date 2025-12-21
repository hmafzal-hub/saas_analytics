# SaaS KPI Dashboard – Data Analytics Project

## Overview
This project demonstrates an end-to-end data analytics workflow for a SaaS business, starting from raw, messy data and ending with an executive-level KPI dashboard. The objective is to build reliable metrics for revenue, customer growth, and churn while applying real-world data cleaning, validation, and documentation practices.

The project simulates how a Data Analyst would work with imperfect production data to deliver trustworthy insights for business stakeholders.

---

## Business Questions
The dashboard is designed to answer the following key questions:
- How much recurring revenue does the business generate each month (MRR)?
- Is the customer base growing or shrinking over time?
- What percentage of customers churn each month?
- Which subscription plans contribute the most to revenue?
- Are there any concerning trends leadership should be aware of?

---

## Data Sources
The analysis uses three raw CSV files:
- `customers_raw_messy.csv`
- `subscriptions_raw_messy.csv`
- `payments_raw_messy.csv`

These datasets intentionally include:
- Missing values
- Inconsistent date formats
- Invalid records (negative payments, text values in numeric fields)
- Incomplete customer information

This reflects common issues found in real-world SaaS data.

---

## Data Cleaning & Preparation
Data cleaning was performed using **Python (Pandas)**, followed by validation using **SQL**.

Key steps included:
- Removing records with missing or invalid customer IDs
- Standardizing plan and country values
- Converting date fields into proper date formats
- Removing invalid or negative payment amounts
- Ensuring numeric consistency for revenue fields
- Validating cleaned datasets before analysis

Cleaned datasets:
- `customers_clean.csv`
- `subscriptions_clean.csv`
- `payments_clean.csv`

---

## Data Assumptions
- Each `customer_id` represents a unique customer.
- A customer may have multiple subscriptions over time.
- A subscription is considered active from `start_date` until `end_date`.
- If `end_date` is NULL, the subscription is assumed to be active.
- Revenue is recognized on the payment date.
- Customers without a signup date are included in revenue and churn metrics but excluded from growth and cohort analyses.

---

## Data Quality Warnings
- Some customers have missing `signup_date`, which may undercount growth metrics.
- Payment timing may not perfectly align with subscription periods.
- Current-month metrics may be incomplete if the month is still in progress.
- Refunds and chargebacks are not included unless explicitly recorded.

These limitations are documented to ensure accurate interpretation of metrics.

---

## Edge Case Handling
- **Multiple subscriptions per customer:** Each subscription is treated as a separate lifecycle; a customer is considered active if any subscription is active.
- **Overlapping subscriptions:** Revenue includes all payments; active customer count avoids duplication.
- **Missing payments:** Active status is determined by subscriptions, not payments.
- **Invalid or negative payments:** Removed during data cleaning.

---

## KPIs & Metrics
The following metrics were calculated using SQL:
- Monthly Recurring Revenue (MRR)
- Active Customers
- New Customers per Month
- Churned Customers per Month
- Monthly Churn Rate
- Revenue by Subscription Plan

---

## Dashboard
An executive-level dashboard was built using **Power BI / Tableau** with:
- KPI cards for headline metrics
- Line charts for MRR and churn trends
- Bar charts for revenue by plan
- Monthly customer growth visualization

The dashboard is designed for quick interpretation by non-technical stakeholders.

---

## Tools Used
- Python (Pandas)
- SQL (PostgreSQL)
- Power BI / Tableau
- GitHub

---

## Key Insights
- MRR shows steady growth driven primarily by Pro and Enterprise plans.
- Churn spikes correlate with periods of slower customer acquisition.
- Early churn represents the largest opportunity for improvement.
- Revenue concentration suggests clear prioritization of higher-tier plans.

---

## What This Project Demonstrates
- Handling raw, messy production-like data
- Applying thoughtful data cleaning and validation
- Defining and documenting assumptions and limitations
- Translating data into clear business insights
- Communicating results in an executive-friendly format

---

## Author
Muhammad Afzal  
Data Analyst | Data Engineer  
