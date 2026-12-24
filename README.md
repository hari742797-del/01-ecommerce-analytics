# Olist E-Commerce Analytics

I used the Brazilian Olist marketplace dataset (about 99K orders, 2016-2018) to look at one question: how much do late deliveries hurt customer reviews, and where do the delays come from? Cleaning and analysis are in Pandas, and the dashboard is in Power BI.

![Dashboard overview](images/dashboard_overview.png)

## What I found

- 8.1% of delivered orders (7,826 of 96,470) arrived after the estimated delivery date. Average delivery time was 12.6 days.
- Among orders with a review, late orders average 2.6 stars and on-time orders 4.3. Late orders also took 31.4 days on average against 10.9 for on-time ones.
- Among routes with at least 500 orders, SP to RJ (15.6%), SP to CE (15.4%) and SP to BA (15.1%) are late almost twice as often as the overall average.
- Across the 25 categories with at least 500 orders, late rates run from 5.5% to 9.8%, with electronics highest. That top category rate is well below the worst routes.
- The ten sellers with the highest late rates (at least 50 orders each) are late 21-30% of the time, but together they account for only about 3% of all late orders.
- The 148 sellers with the most late orders (the top 5%) handle about half of all orders and 58% of late ones, at a 9.3% late rate against 6.7% for everyone else.

## Next steps

- Find out why the SP to RJ, CE and BA routes are late. The data has a carrier handover date, so seller handling time could be separated from transit time. I have not done this yet.
- Look at the sellers who generate the most late orders before the ones with the highest late rates, since the highest-rate sellers are a small part of the total.

## Questions I started with

1. How is delivery performing overall?
2. How does delivery performance relate to review scores?
3. Which product categories have the highest late rates?
4. Which sellers are late most often?
5. Which seller-state to customer-state routes carry the most delivery risk?

## How I did it

1. Loaded the raw Olist tables (orders, items, payments, customers, products, sellers, reviews) and checked row counts, order status and missing values.
2. Kept delivered orders that have a delivery date, converted the date columns, and calculated delivery days and delay against the estimated date.
3. Kept each analysis at its own level of detail so multi-item and multi-seller orders don't inflate counts: one row per order for order KPIs, per order-seller for sellers, and per order-category for categories. Orders with more than one review were averaged into one score.
4. For routes, used only orders handled by a single seller so each order has exactly one seller-state to customer-state route.
5. Applied minimum volumes before ranking: 50 orders for sellers, 500 for categories and routes, 30 for seller-route pairs.
6. Added checks in the notebook (date types, one row per order for routes, late-rate consistency) and documented one delivered order that has no payment record.
7. Exported 12 tables to `data/processed/` and built the dashboard in Power BI with DAX measures.

## Limitations

- "Late" means the delivery timestamp is after the estimated delivery date. The estimated date has no time of day, so an order delivered on the promised day after midnight counts as late (1,292 orders). Comparing dates only would give 6.8% instead of 8.1%.
- Late delivery is associated with lower reviews. I haven't tested whether it causes them.
- Route figures exclude orders with more than one seller.
- Review scores exist only for orders that were reviewed.
- Seller totals count order-seller pairs, so they differ slightly from the order-level totals.
- Only 20 orders fall after August 2018, so the drop at the end of the monthly order chart reflects where the dataset ends, not a real fall in sales.

## Data and how to run

The data is the Brazilian E-Commerce Public Dataset by Olist, available on Kaggle (https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Download the CSV files into `data/raw/`.

To run the analysis, install `pandas`, `numpy`, `matplotlib` and `jupyter`, then open `notebooks/olist_analysis_portfolio.ipynb` and run it from top to bottom. It writes the tables used by Power BI to `data/processed/`. Opening the dashboard needs Power BI Desktop.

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
