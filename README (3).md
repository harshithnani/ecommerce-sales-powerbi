# E-commerce Sales Analysis: Power BI Dashboard

An interactive Power BI dashboard that analyses e-commerce orders to track revenue, find top-performing products, categories and customer groups, and highlight data-quality problems.

> Portfolio project using [describe source: e.g. the Kaggle dataset "E-Commerce Customer Behavior & Sales Analysis - TR", CC0]. Amounts are in [currency, e.g. TRY].

## Preview
![Dashboard overview](screenshots/dashboard_overview.png)

## Business questions answered
- How much revenue, how many orders and what average order value does the business have?
- Which product categories, cities and payment methods drive the most revenue?
- How do sales change over time?
- Which customer groups (gender, age, new vs returning) buy the most?

## Key features
- KPI cards: total revenue, orders, units sold, average order value
- Category, city, payment method and customer breakdown charts
- Monthly sales trend
- Slicers for category, city, gender and date
- Custom header, icons and colour theme

## Key insights
<!-- Replace with your real findings, for example: -->
- [Insight 1: e.g. Category X contributes N% of revenue]
- [Insight 2: e.g. sales peak in month Y]
- [Recommendation: e.g. focus marketing on the top city / category]

## Data quality findings
<!-- Keep this section if it applies to your dataset: it shows analyst thinking. -->
- **Returning-customer flag does not match the order data.** No `Customer_ID` appears in more than one `Order_ID`, so a repeat-customer query returns 0, yet `Is_Returning_Customer` is TRUE for many rows. The flag cannot be verified from the order history.
- **Totals do not equal Unit_Price x Quantity.** `Total_Amount` differs from `Unit_Price * Quantity` because of discounts (`Discount_Amount`), so revenue was calculated from [Total_Amount / the reconciled value] and the difference is explained in the report.
- [Add any other issues: duplicates, missing values, date ranges]

## Tools used
Power BI Desktop, DAX, Power Query [, MySQL for the SQL analysis]

## DAX measures
```DAX
Total Revenue = SUM(Orders[Total_Amount])

Total Orders = DISTINCTCOUNT(Orders[Order_ID])

Avg Order Value = DIVIDE([Total Revenue], [Total Orders])
```
<!-- Replace with your real measures and column names -->

## Related project
SQL analysis of the same data (JOINs, CTEs, window functions): [link to your MySQL e-commerce repo]

## Repository contents
| File / folder | Description |
|---|---|
| `Ecommerce_Sales_Dashboard.pbix` | Power BI report file |
| `Ecommerce_Sales_Dashboard.pdf` | PDF export for quick viewing |
| `data/` | Dataset used (or a link to the source) |
| `screenshots/` | Dashboard images |

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open the `.pbix` file. If asked, point the data source to the file in `data/`.

## Author
[Your name] · [LinkedIn link]
