# SaaS Subscription Churn & Customer Retention Tracker

An interactive Power BI dashboard analyzing Monthly Recurring Revenue (MRR), customer churn rate, and retention across subscription tiers and acquisition channels.

## Dashboard Preview
![Dashboard Preview](dashboard_preview.png)

## Data Model & Power Query
- **Star Schema:** Connected `customers` (dimension) to `monthly_billing` (fact) using a one-to-many (`1:*`) relationship on `customer_id`.
- **Power Query Transformations:** Configured date and numeric types, preserved null churn dates for active customers, and added a `Customer Lifecycle Status` conditional column (`Retained / Active` vs. `Churned`).

## Key DAX Measures
- `Total MRR`: `SUM(monthly_billing[mrr_usd])`
- `Total Customers`: `DISTINCTCOUNT(customers[customer_id])`
- `Churned Customers`: `CALCULATE(DISTINCTCOUNT(monthly_billing[customer_id]), monthly_billing[status] = "Churned")`
- `Churn Rate %`: `DIVIDE([Churned Customers], [Total Customers], 0)`
- `Active Subscriptions`: `CALCULATE(COUNTROWS(monthly_billing), monthly_billing[status] = "Active")`

## Key Takeaways
- Tracks MRR movement over time alongside tier-level and channel-level churn breakdowns.
- Highlights where early cancellations cluster so teams can focus onboarding and retention efforts.