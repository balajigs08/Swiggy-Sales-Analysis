# Swiggy Sales Analysis | Excel Dashboard

## Project Overview
An interactive Microsoft Excel dashboard designed to analyze Swiggy food sales data across India. The project summarizes 197,430 dish records and explores pricing, ratings, food types, geographic performance and time-based trends.

## Key Performance Indicators

| KPI (as labeled in the dashboard) | Value |
| --- | ---: |
| Total Sales | ₹53,012,505.77 |
| Total Orders | 197,430 |
| Average Order Value | ₹268.51 |
| Average Rating | 4.34 / 5 |
| Rating Count | 5,591,574 |

## Tools and Techniques
- Microsoft Excel
- Excel Tables and structured references
- Pivot Tables and Pivot Charts
- `TEXT`, `MONTH`, `INT`, `WEEKNUM`, `IF`, `OR`, `SEARCH`, `ISNUMBER` and `GETPIVOTDATA` formulas
- Interactive slicers for month, restaurant and category
- KPI cards, trend charts, food-type comparison and geographical map visualization

## Analysis and Dashboard Features
- Monthly, weekly and weekday sales trends
- Veg and Non-Veg food-type comparison
- Quarterly sales, ratings and dish counts
- State-wise sales visualization
- Top five cities by sales
- Interactive filtering by month, restaurant and category

## Key Insights
- Bengaluru leads the city analysis with ₹54.57 lakh in recorded price totals.
- January has the highest monthly total, approximately ₹68.25 lakh.
- Saturday has the highest weekday total, approximately ₹77.83 lakh across the dataset.
- The workbook's Veg category accounts for approximately 64.5% of the total recorded prices.
- Q2 leads the displayed quarterly totals with approximately ₹1.99 crore; Q3 contains only July and August in the monthly summary.

## Dataset and Workbook Structure
The Excel table contains 197,430 records and 14 fields, including state, city, order date, day, quarter, week, restaurant name, location, category, dish name, food type, price (INR), rating and rating count.

| Worksheet | Purpose |
| --- | --- |
| Swiggy Data | Source table and derived fields |
| Analysis | Pivot summaries and KPI calculations |
| Dashboard | Interactive visual report |

## How to Use
1. Download [Swiggy Sales Analysis.xlsx](./Swiggy%20Sales%20Analysis.xlsx).
2. Open the workbook in a recent desktop version of Microsoft Excel for full chart and slicer support.
3. Navigate to the **Dashboard** worksheet.
4. Use the slicers to explore the data and the **Analysis** worksheet to review underlying summaries.

## Interpretation and Limitations
This is a portfolio analysis, not a verified official Swiggy financial report. The workbook labels the sum of recorded dish prices as sales, the count of dish names as orders, and their ratio as average order value. There is no separate order ID or transaction quantity in the table, so these are record-based proxies rather than independently verified transaction metrics. Food-type labels use keyword-based formulas and should be validated before business use (including row references and vegetarian biryani classifications). The data source and redistribution rights have not been verified.
