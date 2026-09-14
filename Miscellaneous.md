## Repository Structure

```text
canadian-airport-data-pipeline/
│
├── README.md
│
├── architecture/
│   └── architecture_diagram.png
│
├── src/
│   ├── extraction/
│   │   ├── flight_extractor.py
│   │   └── reference_data_loader.py
│   │
│   ├── transformation/
│   │   ├── clean_flights.py
│   │   ├── validate_flights.py
│   │   └── scd2.py
│   │
│   └── utils/
│       ├── aws_utils.py
│       └── logging_utils.py
│
├── sql/
│   ├── bronze/
│   ├── silver/
│   ├── gold/
│   └── analytics/
│
├── step_functions/
│   └── pipeline_definition.json
│
├── sample_data/
│   └── README.md
│
├── tests/
│
└── docs/
    ├── data_dictionary.md
    └── data_model.md
```

## Security & Configuration

Credentials and secrets are **not stored in the repository**.

API keys and AWS configuration should be handled through secure mechanisms such as:

* Environment variables
* AWS IAM roles
* AWS Secrets Manager

Example:

```text
FLIGHT_API_KEY
AWS_REGION
S3_BUCKET_NAME
REDSHIFT_HOST
```

Sensitive files should be excluded through `.gitignore`.

---

## Future Improvements

This project intentionally focuses on a relatively simple AWS data engineering architecture.

Potential future improvements include:

**dbt**

Move warehouse transformation logic into modular, tested, documented dbt models.

**Apache Airflow**

Introduce more advanced DAG-based orchestration.

**AWS Glue**

Support larger-scale distributed ETL workloads as data volume increases.

**Apache Kafka / Amazon Kinesis**

Move from periodic batch ingestion toward real-time flight event processing.

**Databricks / Apache Spark**

Introduce distributed processing for larger datasets.

**Weather Data**

Combine airport operations with historical or real-time weather information to investigate relationships between weather conditions and delays.

**CI/CD**

Add automated testing and deployment through GitHub Actions.

**Data Quality Framework**

Introduce automated validation and data-quality checks throughout the pipeline.


