# Data Modeling, DAX Calculations & Executive-Level BI Dashboard

## Project Overview
This project focuses on data modeling, DAX calculations, time intelligence, and executive-level business intelligence reporting using Power BI.

The objective is to transform raw sales data into meaningful business insights through an interactive dashboard and an executive business insights report.

## Tools & Technologies
- Microsoft Power BI
- DAX (Data Analysis Expressions)
- Microsoft Excel
- CSV Dataset
- Data Modeling and Visualization

## Dataset
The project contains seven CSV files:

- Categories
- Customers
- Orders
- Order Lines
- Products
- Regions
- Segments

The dataset contains 1,808 records across these seven tables.

## Data Modeling
A relational data model was created using primary and foreign key relationships.

Key relationships include:
- Customers → Orders
- Orders → Order Lines
- Products → Order Lines
- Categories → Products
- Regions → Customers
- Segments → Customers

A separate Date table was created for time-based analysis.

## DAX Measures
The following measures were developed:

1. Total Sales Amount
2. Total Profit
3. Profit Margin
4. Previous Month Sales
5. Growth %
6. Category Contribution %
7. Total Orders

Time intelligence functions such as `CALCULATE()` and `PREVIOUSMONTH()` were used to analyze monthly sales performance.

## Executive Dashboard
The interactive Power BI dashboard includes:

- Total Sales
- Total Profit
- Profit Margin
- Growth Percentage
- Total Orders
- Monthly Sales Trend
- Sales by Region
- Profit by Category
- Top 10 Customers
- Customer Segment Distribution

### Interactive Filters
- Year
- Month
- Region
- Category
- Segment

## Key Business Insights

- Total sales reached ₹161,162.01.
- Total profit was ₹37,783.41.
- Overall profit margin was 23.44%.
- A total of 640 orders were recorded.
- West was the highest-performing region by sales.
- Kitchen was the leading category by profit.
- Small Business represented the largest customer segment by sales contribution.
- October recorded the highest monthly sales.

## Project Deliverables

- Power BI Executive Dashboard (.pbix)
- Executive Dashboard Screenshot (.png)
- DAX Measures Documentation (.docx)
- Executive Business Insights Report (.docx)
- Source Dataset (CSV files)

## Conclusion
This project demonstrates practical skills in data modeling, DAX calculations, time intelligence, dashboard development, and business analysis using Power BI.