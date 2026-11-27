# Project 3: Sales Performance Dashboard

**Goal:** track sales, orders and average order value over time and find what drives them.

**Data:** 5,000 orders from January 2023 to December 2024, covering 500 customers, 10 products and 20 salespeople.

## Data model (star schema)
`Sales` is the fact table, joined many-to-one to three dimensions, with a date table for time intelligence:

| Table | Role | Rows |
|---|---|---|
| Sales | Fact: Order ID, Date, Product ID, Customer ID, Salesperson ID, Quantity, Unit Price | 5,000 |
| Products | Dimension: Product, Category | 10 |
| Customers | Dimension: Customer Name, City, Region | 500 |
| Salespersons | Dimension | 20 |
| Date / Calendar | Date tables for time-intelligence measures | 731 days |

## DAX
Base measures:
```dax
Total Sales = SUMX ( Sales, Sales[Quantity] * Sales[Unit Price] )
Orders      = DISTINCTCOUNT ( Sales[Order ID] )
AOV         = DIVIDE ( [Total Sales], [Orders] )
```
Time-intelligence measures were built for **Total Sales, Orders and AOV**: YTD, QTD, MTD, prior year / quarter / month, YoY, QoQ and MoM change (value and %), YTD-vs-prior-year and moving annual total (MAT). Examples:
```dax
YTD Total Sales   = IF ( [_ShowValueForDates], CALCULATE ( [Total Sales], DATESYTD ( 'Date'[Date] ) ) )
YOY % Total Sales = DIVIDE ( [YOY Total Sales], [PY Total Sales] )
MAT Total Sales   = IF ( [_ShowValueForDates],
                        CALCULATE ( [Total Sales], DATESINPERIOD ( 'Date'[Date], MAX ( 'Date'[Date] ), -1, YEAR ) ) )
Growth %          = ( [Total Sales] - [PM Total Sales] ) / [PM Total Sales]
```

## Dashboard (2 pages)
**Page 1:** KPI cards (Total Sales, Orders, AOV, Growth %); Region vs Sales; Category vs Sales; Salesperson vs Sales; Month-Year vs Total Sales trend by year; Top 10 Products; Top 10 Customers.
**Page 2:** AI visuals for driver analysis: **Key Influencers** and **Decomposition Tree** (by category, product, region, city and salesperson).

## Key findings
- Total sales **757.6M** across **5,000 orders**; average order value **151.5K**.
- **Electronics** accounts for 72.8% of sales; **Laptop** alone is 36.7% (278.1M).
- **North** is the top region (331.2M, 43.7% of sales); East is the smallest (84.6M).
- Sales were 388.2M in 2023 and 369.3M in 2024 (down 4.9%).

## Files
- `Sales_Performance_Dashboard.pbix`
