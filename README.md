# Sales Dashboard — Power BI

An interactive Power BI dashboard analyzing sales performance across categories, customers, and time. Built to surface revenue drivers and seasonal trends for better business decisions.

## Business Problem
The sales team needed a single view to track revenue, average transaction value, and customer behavior across product categories, and to understand when sales peak during the year.

## Dataset
- Transaction-level sales data (customer id, category, date, units sold, revenue)
- Categories covered: Clothing, Electronics, Beauty

## Tools Used
- **Power BI** — dashboard and visualizations
- **Power Query** — data cleaning and transformation
- **DAX** — calculated measures (Total Revenue, Average Transaction Value)

## KPIs & Measures
| Metric | Value |
|---|---|
| Total Revenue | $912K |
| Average Transaction Value | $455.86 |
| Units Sold | 5,018 |
| Unique Customers | ~140 |

## Dashboard Features
- KPI cards for Total Revenue, Average Transaction Value, and Units Sold
- Revenue by category (Clothing, Electronics, Beauty)
- Unique customers by category
- Monthly revenue trend with Year–Month hierarchy
- Category slicer for interactive filtering

## Key Insights
- **Strong seasonality:** Revenue rises steadily from August to December every year.
- **Peak month:** December 2023 recorded the highest revenue.
- **Electronics leads** in the peak season, making it the top-performing category.
- **Business takeaway:** Inventory and marketing should ramp up starting August to capture the year-end demand spike.

## DAX Measures
```DAX
Total Revenue = SUM(Sales[Total sales])
Unique Transactions = DISTINCTCOUNT(Sales[transaction_id])
Average Transaction Value = DIVIDE([Total Revenue], [Unique Transactions])
