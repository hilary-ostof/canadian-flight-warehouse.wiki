## 🎯 Purpose & Objectives

I started this project as part of my continued development toward a career in **Data Engineering**. Rather than focusing on individual tools or standalone scripts, my goal was to design and implement an **end-to-end cloud data pipeline** that reflects how data engineering problems are approached in a real-world environment.

I chose **Canadian airport and flight operations data** because it presents several interesting engineering challenges: integrating data from multiple sources, processing flight information that changes throughout the day, preserving historical changes, and transforming operational data into structured datasets suitable for analytics.

The project emphasizes the **complete data lifecycle**:

```text
Source
  ↓
Ingestion
  ↓
Raw Storage
  ↓
Transformation
  ↓
Data Quality
  ↓
Data Modeling
  ↓
Data Warehousing
  ↓
Analytics
```

Through this project, I aim to strengthen and demonstrate my ability to:

* Design and implement an **end-to-end cloud data pipeline**
* Ingest API and reference data using **Python**
* Build a cloud-based **data lake with Amazon S3**
* Process data using **AWS Lambda** and schedule ingestion with **Amazon EventBridge**
* Orchestrate multi-step workflows using **AWS Step Functions**
* Design a **data warehouse in Amazon Redshift** using dimensional modeling
* Implement a **Medallion Architecture** to progressively transform raw data into analytics-ready datasets
* Apply **data cleaning, transformation, validation, and data quality checks** using Python and SQL
* Implement **Slowly Changing Dimension Type 2 (SCD2)** to preserve relevant historical changes
* Build **analytics-ready datasets** for analyzing delays, cancellations, routes, airlines, and airport operations
* Make engineering decisions based on trade-offs between **data volume, cost, complexity, scalability, and analytical requirements**
* Document technical decisions and explain not only **what** I built, but **why** I chose a particular approach

Ultimately, this project represents my approach to learning Data Engineering: **building practical systems, working through real constraints, making architectural decisions, and iteratively improving the solution as my skills develop.**

