### Architecture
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

### Data Flow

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

