# Olist E-Commerce Sales and Delivery Dashboard (Power BI)

A two-page Power BI dashboard built on the Olist Brazilian E-Commerce public dataset (about 99K orders, 2016 to 2018). It tracks sales performance and shows how delivery delays relate to customer reviews.

## Screenshots

![Overview page](screenshots/page1_overview.png)
![Delivery page](screenshots/page2_delivery.png)

## Questions the dashboard answers

- How much revenue is the marketplace making, and how has it changed over time?
- Which product categories and which states drive revenue?
- Which states have the worst late-delivery rates?
- How strongly are late deliveries linked to low review scores?

## Key findings

- Total revenue is about 13.59M (BRL) across about 99K orders, with an average order value of 137.75 and an average review score of 4.09.
- Orders delivered late average about 2.6 stars, compared with about 4.3 stars for on-time orders.
- Late-delivery rates are highest in Alagoas (AL, about 24%) and Maranhao (MA, about 20%), followed by PI, CE and SE.
- Sao Paulo (SP) generates about 5M of the total revenue, far ahead of RJ and MG.
- health_beauty, watches_gifts and bed_bath_table are the top three categories by revenue.

These are associations in the data, not proof that late delivery causes low reviews.

## Dashboard pages

**1. Overview**
- KPI cards: Revenue, Orders, Average Order Value, Average Review Score
- Revenue by month and year (2017 to Aug 2018)
- Top 10 product categories by revenue
- Revenue by customer state
- Slicers: Year, State

**2. Delivery and customer experience**
- Late delivery % by state
- Average review score by delivery status (on time vs late)
- Average review score by state
- Insights panel

## Data model

Seven tables from the dataset are loaded and linked in a star-like model:

- `orders` linked to `order_items`, `reviews` and `customers`
- `order_items` linked to `products`
- `products` linked to `product_category_name_translation`
- A `DateTable` linked to the order purchase date

## Main DAX measures

```
Revenue = SUM(olist_order_items_dataset[price])
Orders = DISTINCTCOUNT(olist_order_items_dataset[order_id])
Avg Order Value = DIVIDE([Revenue], [Orders])
Avg Review Score = AVERAGE(olist_order_reviews_dataset[review_score])
Delivered Orders = COUNTROWS(FILTER(olist_orders_dataset, NOT ISBLANK(olist_orders_dataset[order_delivered_customer_date])))
Late Orders = COUNTROWS(FILTER(olist_orders_dataset, NOT ISBLANK(olist_orders_dataset[order_delivered_customer_date]) && olist_orders_dataset[order_delivered_customer_date] > olist_orders_dataset[order_estimated_delivery_date]))
Late Delivery % = DIVIDE([Late Orders], [Delivered Orders])
```

Late delivery % is calculated on delivered orders only.

## Data preparation (Power Query)

- Set correct data types for dates, prices and review scores
- Created a date-only purchase column for the date relationship
- Removed duplicate reviews so each order has one review
- Removed unused columns
- Promoted headers on the category translation table

## Limitations

- The dataset ends in late summer 2018, and late 2016 has very little data, so the month chart is limited to January 2017 to August 2018.
- Review score by delivery status excludes orders that were not delivered.

## How to open

1. Install Power BI Desktop (free, Windows).
2. Open `olist_dashboard.pbix`.
3. If Power BI asks for the data source, download the CSV files from Kaggle and point the queries to them.

## Data source

Olist Brazilian E-Commerce Public Dataset, published by Olist on Kaggle. The raw CSV files are not included in this repository; please download them from Kaggle.

## Tools

Power BI Desktop, Power Query, DAX
