## Pipeline Architecture
```text
                         ┌─────────────────────┐
                         │   Flight Data API   │
                         └──────────┬──────────┘
                                    │
                             Python Extraction
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │      Amazon S3      │
                         │     Raw Landing     │
                         └──────────┬──────────┘
                                    │
                              AWS Lambda
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Amazon Redshift   │
                         │                     │
                         │   Bronze Layer      │
                         │        ↓            │
                         │   Silver Layer      │
                         │        ↓            │
                         │    Gold Layer       │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         Analytics / SQL Queries


       EventBridge ─────► Scheduled Pipeline Execution

       Step Functions ──► Workflow Orchestration
```

## Data Flow

```text
Flight API
    ↓
Python Extractor
    ↓
Amazon S3
    ↓
AWS Lambda
    ↓
Amazon Redshift Bronze
    ↓
Data Cleaning / Transformation
    ↓
Amazon Redshift Silver
    ↓
Dimensional Models + Business Logic
    ↓
Amazon Redshift Gold
    ↓
Analytics
```
## Data Warehouse Architecture

The Redshift warehouse follows a Medallion (**Bronze → Silver → Gold**) architecture.

### 🥉 Bronze Layer — Raw Warehouse Data

The Bronze layer contains data loaded from S3 with minimal transformation.

Its purpose is to preserve the source structure while making the data accessible through SQL.

Typical operations include:

* Loading raw flight records
* Adding ingestion timestamps
* Recording source airport
* Recording extraction timestamp
* Preserving source values

Example metadata fields:

```text
ingestion_timestamp
source_airport
source_file
extraction_timestamp
```

### 🥈 Silver Layer — Cleaned & Standardized Data

The Silver layer contains validated and standardized records.

Transformations may include:

* Data type conversion
* Timestamp standardization
* Airport code normalization
* Airline code normalization
* Duplicate removal
* Null handling
* Invalid record filtering
* Flight identifier generation
* Status standardization
* Reference-data enrichment

The Silver layer becomes the trusted source for downstream modeling.


### 🥇 Gold Layer — Analytics Models

The Gold layer contains business-ready dimensional models optimized for analytical queries.

The warehouse follows a **star-schema-oriented design**.

Potential models include:

```text
fact_flights

dim_airport
dim_airline
dim_date
dim_time
dim_flight_status
dim_location
```

The Gold layer supports analysis such as:

* Flight volume by airport
* Departure vs. arrival volume
* Airline market share
* On-time performance
* Average departure delay
* Average arrival delay
* Cancellation rates
* Airport traffic patterns
* Peak operating hours
* Domestic vs. international traffic

Once the Gold layer is populated, the dataset can answer questions such as:

**Which airport handles the most flights?**

```text
YYZ vs YVR vs YUL vs YYC
```

**Which airlines operate the most flights from major Canadian airports?**

**Which airports experience the highest average departure delays?**

**What percentage of flights are delayed or cancelled?**

**Which hours of the day experience the highest flight volume?**

**Are arrival delays or departure delays more significant?**

**How does operational performance differ across airlines?**

**How frequently does a flight's status change before departure?**

These analyses demonstrate how raw operational data can be transformed into business-relevant information.


