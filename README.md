# Customer Churn Analysis & Retention Insights

**Question:** Which customers are leaving, why, and what should the business do about it?

**Dataset:** IBM Telco Customer Churn, a public sample dataset (7,043 customers, 21 columns). The data is not proprietary and results describe this sample only.

**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn), SQL (SQLite), Power BI

## Key findings
- Overall churn is **26.5%** (1,869 of 7,043 customers); churned customers represent **30.5%** of monthly recurring revenue.
- **Month-to-month** customers churn at **42.7%** (vs 11.3% one-year, 2.8% two-year) and make up **88.6%** of all churners.
- Highest-risk segment: month-to-month customers in their first 12 months, **51.4%** churn, about 28% of customers but **54.8%** of churners.
- Electronic-check payers churn at **45.3%** vs 15-19% for other payment methods.
- Internet customers without tech support or online security churn at about **42%** vs about **15%** with them.

## Recommendations
1. Offer annual-plan incentives to month-to-month customers.
2. Build a first-90-day onboarding and check-in programme.
3. Encourage automatic payment.
4. Bundle trials of support and security add-ons for at-risk customers.

Scenario estimate: moving 10-20% of month-to-month customers to annual plans could avoid roughly 6-13% of churn, assuming they behave like current one-year customers (needs an A/B test to confirm).

## Caveats
Findings are associations from a single snapshot, not proof of cause.

## Files
- `Customer_Churn_Analysis.ipynb`: full analysis (cleaning, EDA, SQL, recommendations)
- `data/`: raw dataset and cleaned file for Power BI
- `charts/`: exported charts
- Power BI dashboard: `Churn_Dashboard.pbix` (add once built)
