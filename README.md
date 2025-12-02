## Overview  
[Overview](https://github.com/pmj4384/SQL_project_4#overview)  
SQL analysis of a fictional coffee chain’s sales to understand city-level demand, customer value, and product performance using transactional data and city demographics.

## Data  
[Data](https://github.com/pmj4384/SQL_project_4#data)  
Four core tables: `city` (city_name, population, estimated_rent, city_rank), `customers` (customer_name, city_id), `products` (product_name, price), and `sales` (sale_date, product_id, customer_id, total, rating).

## Key Analyses  
[Key Analyses](https://github.com/pmj4384/SQL_project_4#key-analyses)  
- Estimated coffee consumers per city based on 25% of population.  
- Total coffee revenue for Q4 2023 and units sold per product.  
- Average sales per customer by city and mapping coffee consumers vs active customers.  
- Top 3 products per city, unique customers per city, and monthly sales growth.  
- Top 3 cities by revenue with rent, customer counts, and coffee consumer estimates.

## Techniques  
[Techniques](https://github.com/pmj4384/SQL_project_4#techniques)  
Aggregate functions (SUM, COUNT, ROUND), date filtering with `BETWEEN`, and CTEs to build reusable logic layers.  
Window functions like `DENSE_RANK` and `LAG` for top-N product rankings and month-over-month growth analysis.  
Relational joins across city, customers, products, and sales to derive per-city averages and rent-per-customer metrics.

## How to Use  
[How to Use](https://github.com/pmj4384/SQL_project_4#how-to-use)  
Create the four tables (city, products, customers, sales), import data in the documented order, then run the SQL script in PostgreSQL (or any compatible SQL engine).  
Execute the EDA queries to validate the data, then run the numbered business questions (1–10) to generate insights by city, product, and time period.

## Business Impact  
[Business Impact](https://github.com/pmj4384/SQL_project_4#business-impact)  
Helps a coffee chain identify high-value cities, best-selling products, and growth trends to guide expansion, pricing, and marketing strategies.  
Demonstrates advanced SQL for retail analytics—joins, CTEs, window functions, and revenue KPIs—suitable for data analyst and BI portfolio use cases.
