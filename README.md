# JSON to MySQL ETL Pipeline (Python, Pandas & SQL)

An end-to-end ETL pipeline that extracts nested e-commerce order records from JSON (`orders_ETL.json`), flattens and deduplicates them into normalized relational tables (`customers`, `orders`, and `products`) using Python and Pandas, and loads them into **MySQL** via `SQLAlchemy` and `PyMySQL` so the data can be directly queried using SQL.

## Pipeline Workflow
- **Extract:** Parsed multi-level nested JSON order data in Python using the `json` module.
- **Transform:** Traversed parent (`orders`) and child (`products`) structures to maintain table granularity, removed duplicate master records using `.drop_duplicates()`, and established primary/foreign key relationships (`customer_id`, `product_id`).
- **Load & Query in MySQL:** Loaded the cleaned Pandas DataFrames into a relational MySQL database (`orders`, `customers`, `products`), enabling SQL queries using `JOIN` and `GROUP BY` to analyze category-wise sales and customer order patterns.

## Tech Stack
- **Language & Libraries:** Python (`json`, `pandas`, `sqlalchemy`, `pymysql`)
- **Database:** MySQL / MySQL Workbench
- **Environment:** Jupyter Notebook
