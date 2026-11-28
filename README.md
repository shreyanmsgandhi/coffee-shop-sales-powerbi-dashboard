# Coffee Shop Sales Dashboard | Power BI

An interactive, single-page Power BI dashboard that analyses six months of coffee shop transactions. It tracks sales, orders and quantity sold, compares each month with the previous one, and lets the user drill into days, hours, stores and products.

![Dashboard Overview](screenshots/dashboard-overview.png)

## Business Problem
The client wanted a high-level view of how the business is performing, plus the detail to understand why:
- Total sales, orders and quantity sold for any selected month, and how each compares with the **previous month**
- Which days, hours, stores, product categories and products drive sales
- How weekday performance compares with weekend performance
- Which days beat or miss the monthly average

## Dataset
- Source: Excel file (`coffee_shop_sales.xlsx`) of coffee shop transactions
- Period: January to June 2023
- Size: 149,116 rows, 11 columns (each row is one order)
- Fields: transaction ID, date, time, quantity, store ID, store location, product ID, unit price, product category, product type, product detail
- Three store locations; product categories include Coffee, Tea, Bakery and Drinking Chocolate

## Tools Used
Power BI Desktop · Power Query · DAX · Data Modelling · Conditional Formatting · Tooltip Pages

## What I Built

### 1. Data preparation
- Loaded the Excel data into Power BI and checked the row count against the source
- Ran data quality checks in Power Query (column quality, distribution, null and error checks, primary key validation on transaction ID)
- Corrected the data type of the time column

### 2. Date table and data model
- Created a dedicated **Date table** with DAX `CALENDAR(MIN(...), MAX(...))`
- Added helper columns: Month, Month Number, Month-Year (sorted by month number), Day Name (sorted by weekday number), Day Number, Week Number (Monday start), Weekday/Weekend flag
- Created a **one-to-many relationship** from the Date table to the transactions table

### 3. DAX measures
- Calculated column: `Sales = Unit Price * Transaction Quantity`
- Core measures: Total Sales, Total Orders (`DISTINCTCOUNT`), Total Quantity Sold
- Time intelligence: Current Month Sales (`TOTALMTD` with `SELECTEDVALUE`), Previous Month Sales (`DATEADD`, -1 month)
- One combined measure that returns the trend arrow, MoM % change and MoM difference (e.g. "▲ +32% | +38K vs LM"), built with variables, `IF` and `FORMAT`
- Same pattern repeated for Orders and Quantity
- `AVERAGEX` + `ALLSELECTED` for a dynamic daily average line
- Helper measures for conditional formatting (above/below average) and custom chart labels

### 4. Dashboard pages and visuals
| Visual | What it shows |
|---|---|
| KPI cards | Total Sales, Orders, Quantity with MoM change vs previous month |
| Calendar heat map | Daily sales for the selected month, darker/lighter shading by sales volume |
| Custom tooltip page (calendar) | Sales, orders, quantity for the hovered day, plus the same day last month |
| Weekday vs weekend donut | Share of sales by day type |
| Sales by store location | Custom bar chart showing sales per store |
| Daily sales with average line | Bars coloured above/below the monthly average |
| Sales by product category | Custom bar chart showing sales per category |
| Top 10 products | Top N filter by sales |
| Days and hours heat map | Sales by hour and weekday, with bar totals and tooltip page |
| Month slicer | Single-select drop-down that drives every visual |

Visuals cross-filter each other through **edited interactions** (filter instead of highlight).

## Key Insights (Jan – Jun 2023)

### Monthly performance
| Month | Sales | Orders | Quantity Sold | Sales vs Previous Month |
|---|---|---|---|---|
| Jan 2023 | $82K | 17,314 | 24,870 | – |
| Feb 2023 | $76K | 16,359 | 23,550 | -7% |
| Mar 2023 | $99K | 21,229 | 30,406 | +30% |
| Apr 2023 | $119K | 25,335 | 36,469 | +20% |
| May 2023 | $157K | 33,527 | 48,233 | +32% |
| Jun 2023 | $166K | 35,352 | 50,942 | +6% |

### Findings
1. **Strong growth:** Sales rose from $82K in January to $166K in June (about 102%). Orders grew about 104% and quantity sold about 105%. June was the best month on all three measures.
2. **February dip:** February was the only month to decline, likely because of fewer calendar days and seasonal demand.
3. **Fastest growth from March to May:** June growth slowed to +6%, which suggests growth may be levelling off.
4. **Growth comes from traffic, not price:** The extra revenue came from more orders (18,000+ more per month by June) rather than higher spend per order.
5. **Coffee leads:** Coffee is the top category across all months (roughly 35–40% of sales), followed by Tea and Bakery. Top products include Barista Espresso, Brewed Chai Tea, Hot Chocolate, Gourmet Brewed Coffee and Brewed Black Tea.
6. **Balanced stores:** Hell's Kitchen, Lower Manhattan and Astoria perform similarly, so revenue does not depend on one location.
7. **Weekdays dominate:** Weekdays contribute about 70% of revenue and weekends about 30%.
8. **Morning peak:** Activity is highest from 7 AM to 11 AM, strongest around 8–10 AM.

### Recommendations
- Run weekend offers and loyalty rewards to lift weekend sales
- Bundle coffee with bakery items to raise average order value
- Schedule maximum staffing in the morning rush and offer express pickup for commuters

### Key KPIs
| Metric | Result |
|---|---|
| Revenue growth | ~102% |
| Orders growth | ~104% |
| Quantity growth | ~105% |
| Best month | June 2023 ($166K) |
| Best category | Coffee |
| Best product | Barista Espresso |
| Peak sales time | 8 AM – 10 AM |

## Screenshots
| Overview | Data Model |
|---|---|
| ![Overview](screenshots/dashboard-overview.png) | ![Model](screenshots/data-model.png) |

| DAX Measures | Power Query Steps |
|---|---|
| ![DAX](screenshots/dax-measures.png) | ![PQ](screenshots/power-query.png) |

## Repository Structure
```
├── README.md
├── CoffeeShopSales.pbix
├── data/                (dataset or sample)
├── screenshots/
└── docs/                (problem statement, DAX measures .txt)
```

## Credits and My Contribution
This project was built by following the *Coffee Shop Sales Power BI dashboard* tutorial on the **Data Tutorials** YouTube channel: [video link](https://www.youtube.com/watch?v=zMrmSctNCbE).

Following the tutorial, I built the data model, date table, DAX measures and every visual myself in Power BI Desktop.

## Author
**Shreyans** · Chennai, India
[LinkedIn](#) · [GitHub](#)
