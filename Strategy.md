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
