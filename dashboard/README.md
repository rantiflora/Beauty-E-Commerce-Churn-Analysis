# Power BI Dashboard

One-page interactive dashboard built on the cleaned tables. Every number matches the SQL results in `analysis/`.

- `beauty_churn_dashboard.pbix`: the Power BI file
- `dashboard_overview.png`: screenshot of the page

## What it shows

- **KPI cards:** Total Customers, Churn Rate, One-Time Buyer Rate, Value at Stake
- **Repeat rate by acquisition channel** (Problem 1)
- **Churn rate by first product strength** (Problem 3)
- **Orders per month, new vs repeat customers** (Problem 6)
- **Churned value at stake by churn reason** (Problem 7)
- **Slicers:** Country, Customer Segment, Skin Concern

## Data model

Star schema with `transactions` as the fact table. `Customers` (1:many) and `products` (1:many) filter it in a single direction.

## Measures and columns (DAX)

| Name | Type | Logic |
|---|---|---|
| Total Customers | Measure | Distinct count of `Customer_ID` |
| Churn Rate | Measure | Churned customers / all customers |
| One-Time Buyer Rate | Measure | Customers with `Total_Orders = 1` / all customers |
| Repeat Rate | Measure | Customers with `Total_Orders > 1` / all customers |
| Value at Stake | Measure | Sum of `Avg_Order_Value_USD` where status is not Active |
| Churned Value at Stake | Measure | Same, for Churned customers only |
| New Customer Orders | Measure | Orders with `Order_Sequence = 1` |
| Repeat Orders | Measure | Orders with `Order_Sequence > 1` |
| First Product Strength | Column | Lookup of `Active_Strength_Level` from `products` |
| Order Month | Column | `Order_Date` formatted as yyyy-MM |

Value at Stake is one average order per At-Risk and Churned customer: an upper bound, not a forecast.
