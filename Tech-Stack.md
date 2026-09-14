```text
Language
├── Python
└── SQL

AWS
├── Amazon S3
├── AWS Lambda
├── Amazon EventBridge
├── AWS Step Functions
├── Amazon Redshift
├── AWS IAM
└── Amazon CloudWatch

Data Engineering
├── ETL / ELT
├── Data Lake
├── Data Warehouse
├── Medallion Architecture
├── Dimensional Modeling
├── Star Schema
├── SCD Type 2
├── Batch Processing
└── Data Quality

Development
├── Git
└── GitHub
```

## Python

Python is primarily used for extraction and data-processing logic.

Example responsibilities include:

```text
API requests
JSON parsing
CSV processing
Data validation
Data normalization
S3 interaction
Error handling
Logging
```

Libraries used may include:

```text
requests
json
pandas
boto3
datetime
```

## SQL

SQL is used extensively inside Amazon Redshift for:

* Data transformation
* Data validation
* Deduplication
* SCD Type 2 processing
* Dimensional modeling
* Fact table creation
* Aggregation
* Analytical queries

Example analytical question:

```sql
SELECT
    airport_code,
    COUNT(*) AS total_departures,
    AVG(departure_delay_minutes) AS avg_delay_minutes
FROM gold.fact_flights
WHERE flight_date BETWEEN '2026-06-01' AND '2026-09-01'
GROUP BY airport_code
ORDER BY total_departures DESC;
```

## AWS Services

| Service                | Purpose                                        |
| ---------------------- | ---------------------------------------------- |
| **Amazon S3**          | Raw data lake and landing zone                 |
| **AWS Lambda**         | Serverless extraction and transformation logic |
| **Amazon EventBridge** | Scheduled execution of flight API ingestion    |
| **AWS Step Functions** | Pipeline workflow orchestration                |
| **Amazon Redshift**    | Cloud data warehouse                           |
| **AWS IAM**            | Access control between AWS services            |
| **Amazon CloudWatch**  | Pipeline logging and monitoring                |

The architecture intentionally uses serverless AWS components where possible to keep infrastructure relatively simple and cost-efficient.

### S3 Data Lake

Amazon S3 acts as the **raw landing zone** for the project.

Raw API responses are stored before transformation so that the original source data remains available for debugging, reprocessing, and auditing.

Example structure:

```text
s3://canadian-airport-data/

├── flights/
│   ├── airport=YUL/
│   │   ├── direction=departures/
│   │   │   ├── year=2026/
│   │   │   │   ├── month=09/
│   │   │   │   │   ├── day=14/
│   │   │   │   │   ├── day=15/
│   │   │   │   │   └── ...
│   │   │
│   │   └── direction=arrivals/
│   │       ├── year=2026/
│   │       │   ├── month=09/
│   │       │   │   ├── day=14/
│   │       │   │   ├── day=15/
│   │       │   │   └── ...
│   │
│   ├── airport=YYZ/
│   │   ├── direction=departures/
│   │   │   └── year=2026/
│   │   │       └── month=09/
│   │   │           └── day=14/
│   │   │
│   │   └── direction=arrivals/
│   │       └── year=2026/
│   │           └── month=09/
│   │               └── day=14/
│   │
│   ├── airport=YYC/
│   │   ├── direction=departures/
│   │   └── direction=arrivals/
│   │
│   └── airport=YVR/
│       ├── direction=departures/
│       └── direction=arrivals/
│
├── reference/
│   ├── airports/
│   ├── airlines/
│   ├── countries/
│   └── regions/
```

Partitioning the S3 keys by date and airport makes the raw data easier to navigate and process.

### Amazon EventBridge

EventBridge is responsible for triggering the pipeline on a schedule.

```text
EventBridge
      ↓
Step Functions
      ↓
Lambda Extraction
      ↓
S3
      ↓
Transformation / Loading
      ↓
Redshift
```

### AWS Step Functions

Step Functions coordinates the different stages of the pipeline and provides visibility into execution state.

A workflow may include:

```text
Start
  ↓
Extract Flight Data
  ↓
Validate API Response
  ↓
Write Raw Data to S3
  ↓
Load Bronze
  ↓
Transform Silver
  ↓
Apply SCD2 Logic
  ↓
Build / Refresh Gold Models
  ↓
Success
```

Failure states can be routed to logging and monitoring mechanisms for troubleshooting.

