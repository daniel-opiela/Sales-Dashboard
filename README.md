
# E-commerce Sales & Revenue Analytics

## Project Overview

An interactive business intelligence dashboard designed to analyze e-commerce sales performance, revenue trends, customer orders, product performance, geographic markets and device types.

The project was originally developed as part of the Mate Academy Data Analytics program and subsequently enhanced through SQL validation, data quality assessment, KPI improvements and dashboard redesign.

## Dashboard Preview

![Sales Dashboard](Sales%20overview.png)

## Project Resources

- [Interactive Tableau Dashboard](https://public.tableau.com/app/profile/daniel.opiela/viz/E-commerceSalesRevenuePerformanceDashboard_v2026_2/Salesoverview)
- [Full Dashboard Report (PDF)](Sales%20overview%20%283%29.pdf)
- [SQL Query](sales-analysis.sql)

## Business Objectives

- Monitor key sales performance indicators.
- Analyze daily revenue and order trends.
- Identify top-performing products and categories.
- Compare revenue across geographic markets.
- Evaluate sales performance by device type.
- Enable interactive analysis through dynamic filters.

## Technologies Used

- Google BigQuery
- SQL
- Tableau Public
- CSV
- GitHub

## Data Preparation

The dataset was prepared in Google BigQuery by joining four source tables:

- `DA.order`
- `DA.session`
- `DA.product`
- `DA.session_params`

Data was aggregated by date, country, device, product category and product name before being exported to Tableau.

The original SQL query was provided as part of the Mate Academy educational materials and was subsequently validated against the source data.

## Data Quality Validation

The following checks were performed in BigQuery:

| Validation | Result |
|---|---:|
| Source order records | 33,538 |
| Unique purchasing sessions | 33,538 |
| Records after joins | 33,538 |
| Duplicated purchasing sessions after joins | 0 |
| Missing product prices after joins | 0 |

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Revenue | $31,971,731 |
| Total Orders | 33,538 |
| Average Order Value | $953 |

Average Order Value is calculated as total revenue divided by the total number of orders.

All dashboard KPIs respond dynamically to the selected filters.

## Key Business Insights

- The United States is the largest market, generating approximately 43.61% of total revenue.
- Desktop devices account for approximately 59% of total revenue.
- Sofas & armchairs is the leading product category, contributing approximately 26.24% of total revenue.
- The three highest-revenue products generate approximately 19.60% of total revenue.

These findings are based on the full reporting period.

## Dashboard Features

- Interactive country, category and date filters
- Dynamic KPI cards
- Daily revenue and order trends
- Top 10 products by revenue
- Product category performance
- Geographic revenue distribution
- Device performance analysis

## Data Quality & Limitations

Approximately 0.83% of total revenue ($266,847) is associated with unknown geographic locations.

These records are included in overall KPIs but are not displayed on the geographic map.

The dataset contains one order record per purchasing session. Revenue is calculated using the product prices available in the source dataset.

The reporting period covers November 1, 2020 – January 27, 2021.

## Skills Demonstrated

- SQL joins and aggregations
- Data validation
- Data quality assessment
- KPI calculation
- Business intelligence
- Interactive dashboard development
- Data visualization
- Business performance analysis
- Technical documentation

## Author

Daniel Opiela

Educational project based on the Mate Academy Data Analytics program, subsequently enhanced for professional portfolio development.
