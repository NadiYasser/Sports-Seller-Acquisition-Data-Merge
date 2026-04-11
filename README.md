# Databricks & AWS Data Integration Pipeline

An automated data engineering project designed to merge the analytics of a newly acquired company into a parent enterprise ecosystem using Databricks and the Medallion Architecture.

## 📌 Project Overview
The goal of this project was to unify disparate data sources after a corporate acquisition. By leveraging **Databricks Lakehouse** and **AWS**, I built a scalable pipeline that handles both massive historical backfills and daily incremental updates, culminating in a centralized "Enterprise Gold" layer for executive reporting.


<p align="center">
  <img src="dashboard_overview.png" width="800">
</p>
## 🏗️ Architecture & Workflow
The project follows the **Medallion Architecture** to ensure data quality and governance:

1.  **Ingestion Layer (Landing):**
    * **Historical Backfill:** Processed legacy archives from the acquired company.
    * **Daily Ingestion:** Automated flow from the company's OLTP systems into **Amazon S3**.
2.  **Orchestration:**
    * Utilized **Lakeflow Jobs** to manage task dependencies.
    * Implemented automated email notifications for real-time job execution monitoring.
3.  **The Medallion Pipeline:**
    * **Bronze:** Ingested raw daily data and historical archives.
    * **Silver:** Data cleaning, schema enforcement, and augmentation.
    * **Gold (Child):** Aggregated business-level data specific to the new entity.
    * **Gold (Parent/Enterprise):** The final merge where child data is integrated into the parent company’s enterprise-level datasets.
4.  **Governance:** Managed entirely via **Unity Catalog** for fine-grained access control and lineage.
<p align="center">
  <img src="pipline_architecture.png" width="800">
</p>

## 📊 Business Value
* **Unified Analytics:** Created a single source of truth for the parent company.
* **Real-time Insights:** Developed a **Databricks Dashboard** tracking $119B+ in revenue and sales trends across multiple channels.
* **Automation:** Reduced manual reporting effort by automating the end-to-end ETL lifecycle.

## 🛠️ Tech Stack
* **Platform:** Databricks
* **Cloud Storage:** Amazon S3
* **Data Governance:** Unity Catalog
* **Orchestration:** Lakeflow Jobs
* **Language:** PySpark / SQL
* **Visualization:** Databricks Dashboards
