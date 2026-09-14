## Data Extraction Strategy

Flight data is extracted multiple times during the day rather than every few minutes.

Example schedule:

```text
00:00
06:00
12:00
18:00
```

The exact schedule can be adjusted depending on API limits and project requirements.

Each execution retrieves the current day's flights for:

```text
YUL
YYZ
YVR
YYC
```

including:

```text
Departures
Arrivals
```

Only the relevant daily flight collection is retained from API responses when the source endpoint also returns unnecessary previous- or next-day information.

This reduces:

* API payload processing
* S3 storage
* Lambda execution time
* unnecessary downstream data volume


## Handling Flight Status Changes with SCD Type 2

Flight information is not static.

For example, the same flight may progress through several states:

```text
Scheduled
    ↓
Delayed
    ↓
Boarding
    ↓
Departed
    ↓
Landed
```

Simply overwriting the previous record would remove valuable historical information.

For this reason, the project implements **Slowly Changing Dimension Type 2 (SCD2)** logic for attributes where maintaining history is analytically useful.

Example:

| Flight | Status    | Valid From | Valid To | Current |
| ------ | --------- | ---------- | -------- | ------- |
| AC123  | Scheduled | 08:00      | 09:15    | False   |
| AC123  | Delayed   | 09:15      | 11:02    | False   |
| AC123  | Departed  | 11:02      | NULL     | True    |

Typical SCD2 fields include:

```text
effective_from
effective_to
is_current
```

This design makes it possible to reconstruct how a flight's operational information changed throughout the day.

## Engineering Decisions

Several design decisions were intentionally made to keep the project realistic while avoiding unnecessary complexity.

### Batch instead of real-time ingestion

Flight data is collected periodically rather than every few minutes.

For the current scale of four airports, real-time streaming infrastructure would add complexity without providing enough additional value.

### Lambda instead of Spark / Glue

AWS Lambda is sufficient for the expected data volume and allows transformations to remain lightweight and serverless.

AWS Glue or Spark would become more appropriate if the pipeline expanded significantly in data volume or transformation complexity.

### S3 as the raw source of truth

Raw API responses are retained in S3 so data can be replayed if transformation logic changes.

### Redshift for analytical workloads

Amazon Redshift provides the analytical warehouse used to implement the Medallion Architecture and dimensional models.

### Historical flight tracking

Because flight attributes can change throughout the operational day, historical versions are retained rather than simply overwriting existing values.

This enables analysis not only of the final state of a flight, but also of **how that flight changed over time**.
