# quickcommerce-analytics
Customer and product analytics on 3M+ Instacart grocery orders using Python, SQL (DuckDB) and Power BI.

Quick-Commerce Product & Customer Analytics

This project studies how customers shop on a grocery delivery platform, using the Instacart Market Basket dataset (3M+ orders, 206K customers, 34M items) as a proxy for quick commerce.

A Python and SQL pipeline loads the raw files into DuckDB, builds order-level and customer-level tables, and groups customers into four segments by order frequency: Light, Regular, Frequent and Power. It then examines how reorder rate and basket size change across segments and order sequence, when orders are placed, and which departments and products are bought again most often.

The results feed an interactive Power BI dashboard covering customer segments, order behaviour, departments and products. Overall, 59% of items were reorders and the average basket held about 10 items.

Tools: Python, SQL (DuckDB), Power BI, DAX
