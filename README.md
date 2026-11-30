# SQL Sales & Customer Analytics (T-SQL)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/muhammad-abdulroqeeb)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC292B?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-CTEs%20%7C%20Window%20Functions-0078D4?style=for-the-badge)

A SQL-based exploratory and advanced analytics project built on top of the Gold layer from my [SQL Sales Data Warehouse](https://github.com/realAbdulroqeeb/sql-sales-data-warehouse). It explores customer behavior, product performance, and sales trends using T-SQL analytical patterns and repeatable reporting views.

---

## 📌 Overview & Upstream Dependency

This repository serves as the **downstream analytics layer** after building the Medallion warehouse (`bronze` ➔ `silver` ➔ `gold`) in [`sql-sales-data-warehouse`](https://github.com/realAbdulroqeeb/sql-sales-data-warehouse).

Using the modeled `gold` tables and views (`dim_customers`, `dim_products`, `fact_sales`, and reporting views), the scripts answer practical business questions around revenue drivers, customer value, time trends, and category contribution.

---

## 🔍 What's Covered

- **Exploratory Data Analysis (`01`–`04`):** Inspecting database metadata/structure, dimension values, date ranges/spans, and core business measures.
- **Comparative & Trend Analysis (`05`–`09`):** Measuring magnitude (by country, category, and gender), ranking top/bottom performers, tracking change over time, calculating running/cumulative totals, and evaluating period-over-period / year-over-year performance.
- **Segmentation & Contribution (`10`–`11`):** Grouping products by cost tiers, segmenting customers by spending/tenure behavior, and calculating part-to-whole revenue shares.
- **Consolidated Reporting (`12`–`13`):** Building reusable customer and product reporting views (`gold.report_customers` and `gold.report_products`) combining KPIs, behavioral segments, and summary metrics.

---

## 🛠️ Tech Stack

- **Database & Query Language:** Microsoft SQL Server, T-SQL
- **SQL Techniques:** Common Table Expressions (CTEs), Window Functions (`ROW_NUMBER`, `RANK`/`DENSE_RANK`, aggregate windows, lag/lead style comparisons), conditional aggregations, and SQL Views

---

## 📁 Repository Structure

```text
data_analytics_project/
├── README.md
└── scripts/
    ├── 01_database_exploration.sql
    ├── 02_dimension_exploration.sql
    ├── 03_date_exploration.sql
    ├── 04_measure_exploration.sql
    ├── 05_magnitude_analysis.sql
    ├── 06_ranking_analysis.sql
    ├── 07_change_over_time.sql
    ├── 08_cumulative_analysis.sql
    ├── 09_performance_analysis.sql
    ├── 10_data_segmentation.sql
    ├── 11_part_to_whole_analysis.sql
    ├── 12_report_customers.sql
    └── 13_report_products.sql
```

---

## 🚀 How to Run

1. **Set up the warehouse first:** Complete the database initialization, Bronze/Silver/Gold loads, and data quality checks in [`sql-sales-data-warehouse`](https://github.com/realAbdulroqeeb/sql-sales-data-warehouse) so the `DataWarehouse` database and `gold` objects exist.
2. **Open in SSMS or Azure Data Studio:** Connect to your SQL Server instance and select the target database (`DataWarehouse`).
3. **Run scripts sequentially (`01` to `13`):** Execute the scripts in numbered order to explore the data, generate analytical outputs, and create the reporting views.

---

## 👤 About the Author

**Muhammad Abdulroqeeb** — Aspiring Data Engineer focused on SQL, data modeling, ETL/ELT pipelines, and analytical query design.

*Attribution: Built and customized as part of my data engineering portfolio, guided by [@datawithbaraa](https://www.youtube.com/@DataWithBaraa)'s SQL analytics curriculum.*
