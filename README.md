# Sales Dashboard — Power BI

An interactive Power BI dashboard analyzing sales performance across categories, customers and time. Built to surface revenue drivers and seasonal trends for better business decisions.

## Dashboard Overview

The dashboard provides a consolidated view of sales performance through key KPI cards and trend analysis. It helps users quickly understand overall revenue, transaction volume and average order value without manually combining multiple reports.

![Dashboard Overview](dashboard_overview.jpg.jpeg)

## Business Problem

Sales data is spread across multiple product categories and time periods, making it difficult to track overall revenue, average transaction value and customer behavior in one place. This dashboard addresses that gap by consolidating key sales metrics and trends into a single view, so the team can compare categories and understand seasonal peaks more easily.

## Dataset
- Transaction-level sales data (transaction id, customer id, category, date, units sold, revenue).
- Categories covered: Clothing, Electronics, Beauty.

## Data Preparation

The raw sales data required several cleaning and transformation steps before analysis:

- Standardized text fields by fixing inconsistent capitalization and removing extra spaces from category and customer-related names.
- Converted `Sale_Date` and `Sale_Time` into consistent date and time formats.
- Split the original timestamp into separate `Sale_Date` and `Sale_Time` columns to support time-based analysis.
- Handled missing `Transaction_id` and `Customer_id` values to preserve accurate transaction and customer counts.
- Corrected null values in key fields before building the data model.
- Created DAX measures for Total Revenue, Total Profit, Average Sales, Category Sales %, Customer Rank and time-based metrics.
- Built `Latest Sales Date` and `As Of Date` measures to support recency checks and time intelligence.
- Added variance measures to compare sales performance across categories.

## Data Model

The report is built on a transaction-level sales table, where each row represents one sale. The main fields include `Transaction_id`, `Customer_id`, `Categories`, `Sale_Date`, `Sale_Time`, `Quantity`, `Price_Per_Unit`, `Total Sales` and `COGS`.

Separate date and time fields allow the dashboard to analyse monthly revenue trends and time-based sales patterns. Customer attributes such as age and gender are retained at transaction level so the data can be sliced by customer segment.

DAX measures are kept separate from raw columns, making revenue, profit, average sales, customer ranking and category contribution calculations reusable across the report.

## Tools Used
- **Power BI** — dashboard and visualizations.
- **Power Query** — data cleaning, text standardization, date formatting and null handling before loading the data model.
- **DAX** — calculated measures (Total Revenue, Unique Transactions, Average Transaction Value).

## Skills Demonstrated

- Data cleaning and transformation using Power Query.
- Data modelling and relationship design in Power BI.
- DAX measures for revenue, profit, customer and time-based analysis.
- Interactive dashboard design and KPI reporting.
- Business insight generation and recommendation building.

## KPIs & Measures
| Metric | Value |
|---|---|
| Total Revenue | $912K |
| Average Transaction Value | $455.86 |
| Units Sold | 5,018 |
| Unique Customers | ~140 |

### Measure Design

Each measure was built to answer a specific business question, not just to display a number:

| Measure | Business purpose |
|---|---|
| Total Revenue | Tracks overall sales performance and growth over time. |
| Total Profit | Shows earnings after cost of goods sold, highlighting profitability rather than revenue alone. |
| Average Sales | Measures average transaction value to understand customer spending behaviour. |
| Category Sales % | Shows each category's contribution to total revenue for portfolio comparison. |
| Customer Rank | Ranks customers by sales value to identify high-value customers. |
| Latest Sales Date | Confirms how recent the data is and supports recency checks. |
| As Of Date | Provides a fixed reference point for time-based calculations. |

## Dashboard Features
- KPI cards for Total Revenue, Average Transaction Value and Units Sold.
- Revenue by category (Clothing, Electronics, Beauty).
- Unique customers by category.
- Monthly revenue trend with Year–Month hierarchy.
- Category slicer for interactive filtering.

## Key Insights
- **Strong seasonality:** Revenue rises steadily from August to December every year.
- **Peak month:** December 2023 recorded the highest revenue.
- **Electronics leads** in the peak season, making it the top-performing category.
- **Business takeaway:** Inventory and marketing should ramp up starting August to capture the year-end demand spike.

## Business Recommendations

- Increase inventory and marketing activity from August onwards, so stock and campaigns are ready before the August–December peak.
- Prioritise Electronics during the peak season, as it leads category performance when demand is highest.
- Use the average transaction value and units sold together to identify upsell and bundling opportunities, rather than relying only on transaction volume.
- With a relatively small unique customer base, focus on repeat purchases and retention to reduce dependence on new customer acquisition.
- Review category performance outside the peak months to identify where demand is stable and where promotional support may be needed.

## Limitations & Next Steps

- The dataset does not include region or store-level information, so geographic performance and location-based demand could not be analysed.
- Returns, discounts, and marketing spend were not available, which limits true net revenue and campaign ROI analysis.
- Future iterations could add customer cohort or RFM analysis to measure retention and repeat purchase behaviour.
- Time-of-day analysis using `Sale_Time` could identify peak shopping hours and support staffing or campaign timing decisions.
- A forecast for the August–December peak season could help plan inventory more accurately.

## DAX Measures
```DAX
Total Revenue = SUM(Sales[Total sales])
Unique Transactions = DISTINCTCOUNT(Sales[transaction_id])
Average Transaction Value = DIVIDE([Total Revenue], [Unique Transactions])
Unique Customers = DISTINCTCOUNT(Sales[customer_id])
