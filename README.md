# Superstore Sales & Profitability Dashboard (Power BI)

A four-page Power BI dashboard that looks at where a retail business makes and loses money, with a focus on how discounting affects profit.

![Overview page](screenshots/01_overview.png)

## Business question

Which products, regions and discount levels drive profit, and where is the business losing money?

## Dataset

- **Source:** Sample - Superstore, a public dataset on Kaggle (https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).
- **Scope:** 9,994 order lines from 2014 to 2017, one country. After removing 1 duplicate row: **9,993 order lines, 5,009 orders, 793 customers, 1,862 products, 632 locations**.
- The data is public sample data and contains no company information.

## Tools

Power BI Desktop (Power Query, data modelling, DAX).

## Data preparation

- Checked every column for errors and empty values (0 found) and trimmed and cleaned text columns.
- Set correct data types (for example, Postal Code as text so codes are not treated as numbers).
- Removed 1 duplicate row (9,994 to 9,993), ignoring the Row ID column.
- Kept negative profit values: they are real loss-making sales and are the core of the analysis.
- Split the single table into a **star schema**: `FactSales` with `DimProduct`, `DimCustomer`, `DimLocation` and `DimCalendar`. Locations use a `City|State|Postal Code` key.
- Verified that each dimension key is unique and that the fact table still has 9,993 rows.

## Key DAX measures

```dax
Total Sales = SUM(FactSales[Sales])
Total Profit = SUM(FactSales[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Total Orders = DISTINCTCOUNT(FactSales[Order ID])
Loss-Making Lines = CALCULATE(COUNTROWS(FactSales), FactSales[Profit] < 0) + 0
Loss-Making % = DIVIDE([Loss-Making Lines], COUNTROWS(FactSales))
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimCalendar[Date]))
Sales YoY % =
IF(HASONEVALUE(DimCalendar[Year]),
   DIVIDE([Total Sales] - [Sales LY], [Sales LY]))
```

`Discount Band` is a calculated column that groups each line into no discount, 1-20%, 21-40% and over 40%.

## Dashboard pages

| Page | What it shows |
|---|---|
| **Overview** | Headline KPIs, sales and profit by year, profit by region |
| **Products** | Profit by sub-category and a margin matrix of sub-category by discount band |
| **Discount impact** | Margin by discount band, discount band summary, average discount by region |
| **Regions & customers** | Top and bottom 10 states by profit, segment performance, top customers |

![Products](screenshots/02_products.png)
![Discount impact](screenshots/03_discount_impact.png)
![Regions and customers](screenshots/04_regions_customers.png)

## Key insights

1. **Overall:** $2.30M sales, $286K profit, 12.5% margin. 18.7% of order lines (1,870 of 9,993) are sold at a loss.
2. **Discounts above 20% lose money.** Those lines lost $135K on $362K of sales, while lines at 20% or less earned $422K. All 933 lines above a 40% discount are loss-making, and none of the 4,798 undiscounted lines lose money.
3. **Central is the weakest region.** It has a 7.9% margin and a 24.0% average discount (other regions 10.9-14.7%), and holds 741 of the 1,870 loss-making lines.
4. **Some products are profitable only at full price.** Tables earn an 18% margin with no discount but lose money in every discounted band. Machines earn 38% with no discount but only 1.8% overall, because 28% of their sales carry discounts above 40%. Tables, Bookcases and Supplies lose money overall.
5. **10 of 49 states lose money.** Texas, Ohio, Pennsylvania, Illinois and North Carolina alone lose $78K, with average discounts of 28-39% against 6-7% in California, New York and Washington.
6. **Customer segment is not the driver.** Margins are similar across Consumer (11.5%), Corporate (13.0%) and Home Office (14.0%).
7. **Growth is outpacing profit.** In 2017 sales grew 20.4% but profit grew 14.2%, so margin slipped from 13.4% to 12.7%. Average discount (15.5-15.8%) and the share of loss-making lines (18-19%) were stable across years, so the cause needs further analysis.

## Recommendations

- Introduce a discount cap (for example 20%) or require approval above it.
- Review the discount policy in Central and in the loss-making states.
- Review pricing and discount rules for Tables, Machines, Storage and Supplies, which are profitable at full price.
- Track margin by year and by category to find what is behind the 2017 margin decline.

## Limitations

- Historical sample data (2014-2017) from a single country.
- Findings show associations between discounting and profit, not proven cause and effect.
- Cost details are not available, only profit, so margin drivers other than discount cannot be separated.

## Files

- `Superstore_Sales_Dashboard.pbix`: the Power BI report
- `Superstore_Sales_Dashboard.pdf`: all four pages as a PDF
- `screenshots/`: page images used above
