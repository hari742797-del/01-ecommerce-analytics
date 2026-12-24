# Olist E-Commerce Analytics

I used the Brazilian Olist marketplace dataset (about 99K orders, 2016-2018) to look at one question: how much do late deliveries hurt customer reviews, and where are the delays coming from? Data cleaning and joins are in Pandas, and the dashboard is in Power BI.

![Dashboard overview](images/dashboard_overview.png)

## What I found

- 8.1% of orders arrived after the estimated delivery date. Average delivery time was 12.6 days.
- Late orders average 2.6 stars. On-time orders average 4.3.
- Routes from SP to RJ, CE and BA are late about 15% of the time, nearly double the overall rate.
- Product categories only range from about 9% to 10% late, so category doesn't explain much. Route and seller look more important.
- Sellers: [add your finding here, and state the minimum order count you used]

## What I would do with this

- Look into carrier performance on the SP to RJ, CE and BA routes. Aim to bring the late rate under 10%.
- Review sellers whose late rate is well above average (with at least [N] orders, so small sellers don't skew the list).

## Questions I started with

1. How is delivery performing overall?
2. How does delivery performance relate to review scores?
3. Which product categories have the highest late rates?
4. Which sellers are late most often?
5. Which seller-state to customer-state routes carry the most delivery risk?

## How I did it

1. Loaded the raw Olist tables and joined orders, items, reviews, customers, sellers and products in Pandas.
2. [Describe what you cleaned: duplicate rows from multi-item orders, missing delivery dates, anything else you handled.]
3. Exported analysis-ready tables to `data/processed/`.
4. Built the dashboard in Power BI with DAX measures for late rate, average review score and delivery days.

## Limitations

- "Late" means delivered after the estimated date. [Confirm this matches your definition.]
- Late delivery is associated with lower reviews here. I haven't tested whether it causes them.
- The dataset ends in 2018. The drop in the monthly order chart comes from that cutoff, not from a real fall in sales.

## Repository layout

```text
01-ecommerce-analytics/
├── data/
│   ├── raw/          original Olist files
│   └── processed/    tables used by Power BI
├── notebooks/
│   └── olist_analysis_portfolio.ipynb
├── dashboard/
│   └── Olist_Ecommerce_Analytics.pbix
├── images/           dashboard screenshots
├── .gitignore
└── README.md
```
