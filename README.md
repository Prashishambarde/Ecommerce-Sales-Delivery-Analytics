# E-Commerce Sales & Delivery Analysis

I analyzed around 100K e-commerce orders from a public Brazilian retail dataset to look at revenue, repeat customers, delivery delays, and review scores. I cleaned the data in Python, checked the numbers in MySQL, and built a 3-page dashboard in Power BI.

Dashboard PDF: [Ecommerce_Executive_Dashboard.pdf](Ecommerce_Executive_Dashboard.pdf)

## What I Did
* **Python (Pandas):** Cleaned raw CSV files, fixed date formats, mapped product categories to English, and reduced over 1M geolocation rows down to about 19K unique zip codes so joins stayed accurate.
* **MySQL:** Loaded the tables and ran queries to check revenue, order counts, repeat buyers, and delivery times[cite: 5].
* **Power BI:** Built the data model, wrote DAX measures, and put together 3 pages covering sales, delivery SLAs, and customer/payment patterns[cite: 5].

## Key Numbers
* **Revenue & orders:** Around R$16.01M across ~99K orders and ~96K customers, with a 3.12% repeat buyer rate[cite: 5].
* **Delivery impact:** About 92.13% of orders were on time, while the 7.87% late deliveries saw average review scores drop from 4.21 to 2.57[cite: 5].
* **Regional & payment patterns:** Credit cards made up 78.34% of revenue, and late deliveries were noticeably worse in certain regions—pointing to where delivery improvements should be focused first[cite: 5].

## Files
* [Ecommerce_Executive_Dashboard.pdf](Ecommerce_Executive_Dashboard.pdf) — 3-page Power BI report export
* [01_ecommerce_data_cleaning.ipynb](01_ecommerce_data_cleaning.ipynb) — Data cleaning notebook
* [02_ecommerce_analysis.sql](02_ecommerce_analysis.sql) — SQL queries for metrics and checks

## Source Data
Raw files weren't uploaded due to size limits, but the dataset is publicly available on Kaggle: [Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)[cite: 5]
