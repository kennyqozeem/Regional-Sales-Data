# FMCG Regional Sales & Performance Analysis | Power BI

## Project Overview

This project presents an interactive **FMCG Regional Sales and Performance Dashboard** developed using Microsoft Power BI. It focuses on analysing sales performance, product performance, regional distribution, salesperson productivity, inventory indicators and customer-related operational metrics.

The dashboard transforms sales and operational data into interactive visual reports that support business monitoring, performance evaluation and data-driven decision-making.

The project provides insights into how products perform across different regions, how salespeople contribute to overall targets, and how operational factors such as product returns, stock availability and distributor performance relate to business outcomes.

## Business Objectives

The primary objectives of this project are to:

- Analyse overall sales performance and sales volume.
- Evaluate sales performance across geographical regions.
- Identify top-performing and underperforming products.
- Compare salesperson performance against assigned sales targets.
- Monitor product returns and return rates.
- Evaluate stock availability and stock performance.
- Examine distributor availability and competitor promotions.
- Analyse store-level performance and customer complaints.
- Provide actionable insights to support commercial and operational decisions.

## Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query | Data preparation and transformation |
| DAX | Calculated measures and business metrics |
| Excel / Structured Data | Data source and analysis input |

## Dataset Structure

The Power BI data model contains four primary tables:

### 1. fmcg_regional_sales_data
Contains regional and product-level sales and operational information.

Key fields used in the report include:
- Date
- Product Name
- Region
- Competitor Promotions
- Shelf Placement
- Distributor Availability
- Customer Complaints

### 2. fmcg_salesperson_data
Contains salesperson performance information.

Key fields include:
- Salesperson Name
- Region
- Sales Target

### 3. fmcg_store_data
Contains store-level information used for operational and performance analysis.

Key field used in the report:
- Store Name

### 4. Key Measures
A dedicated measures table containing the analytical metrics used throughout the dashboard.

## Dashboard Structure & Analysis

The report is organised into three interactive pages.

### 1. Overview Dashboard

Provides a high-level summary of overall business and sales performance.

**Key Performance Indicators (KPIs):**
- Sales Volume
- Sales Target
- Percentage of Sales
- Units Returned
- Return Rate
- Stock Availability
- Total Transactions
- Stock Rate

**Visualizations and Analysis:**
- Sales volume and return rate trends over time.
- Sales performance by region.
- Sales target comparison by product.
- Sales performance by salesperson.
- Impact of competitor promotions on sales volume.

**Business Value:**

Provides management with a consolidated view of business performance, helping identify sales trends, regional contributions, salesperson productivity and potential operational concerns.

### 2. Product Performance Dashboard

Focuses on product-level performance and regional sales distribution.

**Key Analysis:**
- Sales volume by product.
- Units returned by product.
- Return rate by product.
- Stock rate by shelf placement.
- Product sales across geographical regions.

**Key Visualization:**

A product-versus-region matrix showing sales volume across different regions. This enables comparison of product performance across geographical markets.

**Business Value:**

Helps identify high-performing products, products with elevated return rates and potential opportunities for improving product distribution and inventory allocation.

### 3. Operations & Customer Dashboard

Provides insights into store operations, customer-related indicators and distribution performance.

**Key Analysis:**
- Sales volume by distributor availability.
- Store-level sales volume.
- Units returned by store.
- Return rate by store.
- Total transactions by store.
- Stock rate by store.
- Customer complaints and units returned.
- Product return rate.

**Business Value:**

Supports operational monitoring by highlighting store-level performance, product return patterns, distributor availability and customer-related issues.

## Key Performance Measures

The dashboard uses the following measures from the Key Measures table:

| Measure | Purpose |
|---|---|
| Sales Volume | Tracks overall sales volume |
| Sales Target | Measures assigned sales targets |
| % Sales | Evaluates sales performance against targets |
| Units Returned | Tracks returned product units |
| Return Rate | Monitors product return performance |
| Stock Availability | Monitors stock availability |
| Stock Rate | Evaluates stock-related performance |
| Total Transaction | Tracks transaction volume |

## Key Business Questions Addressed

This dashboard is designed to answer the following business questions:

1. Which geographical regions contribute the most to overall sales?
2. Which products generate the highest sales volume?
3. How does product performance vary across different regions?
4. Which salespeople meet or exceed their sales targets?
5. How are sales and product returns trending over time?
6. Which products have the highest return rates?
7. How do competitor promotions relate to sales performance?
8. Which stores generate the highest sales volume and transactions?
9. How does distributor availability relate to sales volume?
10. What operational patterns can be identified from customer complaints and product returns?

## Interactive Features

The dashboard provides interactive visualizations that allow users to:

- Explore sales performance by region and product.
- Compare performance across different categories.
- Monitor sales trends over time.
- Examine salesperson and store-level performance.
- Identify patterns in product returns and stock performance.
- Drill into different business dimensions for more detailed analysis.

## Business Applications

The insights generated from this project can support:

- Sales strategy and performance management.
- Regional sales planning.
- Product portfolio optimization.
- Inventory and stock management.
- Sales target monitoring.
- Distributor performance evaluation.
- Customer experience improvement.
- Operational decision-making.

## How to Access the Project

1. Clone or download this repository.
2. Ensure Microsoft Power BI Desktop is installed.
3. Download the `.pbix` project file.
4. Open the file using Power BI Desktop.
5. Refresh the data if the original data source is available and configured.
6. Explore the three dashboard pages.


## Conclusion

This project demonstrates the application of Power BI in transforming FMCG sales and operational data into meaningful business insights.

By combining regional sales analysis, product performance monitoring, salesperson evaluation and operational metrics, the dashboard provides a consolidated reporting solution for monitoring business performance and supporting informed decision-making.

**Tools:** Microsoft Power BI | Power Query | DAX | Data Visualization | Business Intelligence | Sales Analytics


**Author:** Kehinde Kazeem Adelakin  
**Project:** FMCG Regional Sales & Performance Analysis  
**Platform:** Microsoft Power BI
