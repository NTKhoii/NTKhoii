<p align="center">
  <img src="./assets/portfolio-banner.svg" alt="NTKhoii portfolio banner: Data Engineering" width="1120">
</p>

# Hi, I'm Trọng Khôi Nguyễn 👋

**Data Engineering | Batch ELT · Streaming Analytics · Data Quality**

I build batch and streaming pipelines with Python and SQL. My projects focus on turning raw events into datasets that analysts can trust, with clear data models, validation checks, and monitoring.

[LinkedIn](https://www.linkedin.com/in/tr%E1%BB%8Dng-kh%C3%B4i-nguy%E1%BB%85n-194698219/) · [Email](mailto:trongkhoi2432005@gmail.com)

---

## 🚀 Featured projects

### [Glamira E-commerce Data Pipeline](https://github.com/NTKhoii/glamira-data-pipeline)
**Batch ELT · MongoDB → Cloud Storage → BigQuery → dbt → Looker Studio**

- Modeled e-commerce events and order lines as dimensional facts and dimensions, with incremental dbt models and data quality tests.
- Joined order lines to the customer version valid at the time of each order, so historical reporting does not use today's customer attributes. [See the sales model](https://github.com/NTKhoii/glamira-data-pipeline/blob/ce8db004b2b9c71485ae8832a91f759ea2e21a7a/dbt_transformation/models/marts/sales/fact_sales_order_tt.sql)

### [Real-time E-commerce Analytics](https://github.com/NTKhoii/Realtime_E-Commerce_Analytics_Pipeline)
**Streaming analytics · Kafka → Spark Structured Streaming → PostgreSQL → Metabase**

- Built a streaming pipeline that models product views in a PostgreSQL star schema, with Airflow jobs for daily rollups.
- Added a watchdog that checks warehouse writes every five minutes and sends a Telegram alert when the table is empty or writes are stale. [See the watchdog DAG](https://github.com/NTKhoii/Realtime_E-Commerce_Analytics_Pipeline/blob/6423266a3babd137973776db14f13096748d313b/dags/streaming_watchdog_dag.py)

### [Azure Clickstream Lakehouse](https://github.com/NTKhoii/realtime-clickstream)
**Cloud streaming · Azure Event Hubs → Databricks → Delta Lake**

- Built Bronze, Silver, and Gold layers using synthetic clickstream data, including late arrivals and malformed events.
- Used watermarks and event-ID deduplication, routed malformed records to a dead-letter table, and used Delta `MERGE` for idempotent micro-batch upserts.

---

## 🧰 Core tools

- **Languages:** Python, SQL
- **Processing and orchestration:** Spark, Kafka, Airflow, dbt
- **Storage and cloud:** PostgreSQL, BigQuery, Delta Lake, Google Cloud, Azure Databricks
- **Delivery and reporting:** Docker, Git, Metabase, Looker Studio

[Browse all repositories](https://github.com/NTKhoii?tab=repositories)
