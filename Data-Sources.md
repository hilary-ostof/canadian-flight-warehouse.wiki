## Flight Operations Data

Flight information is collected from airport/API endpoints for:

```text
YYZ
YVR
YUL
YYC
```

Both **departures and arrivals** are collected.

The extraction process focuses on flights occurring during the current operational day:

```text
00:00 → 23:59
```

Rather than continuously polling the API, the pipeline runs periodically throughout the day.

This allows the project to capture operational changes while limiting unnecessary API calls and storage costs.

Typical flight attributes include:

```text
flight_number
airline
origin_airport
destination_airport
scheduled_departure
actual_departure
scheduled_arrival
actual_arrival
flight_status
terminal
gate
aircraft
```

The exact attributes available depend on the source API.

## Reference Data

Static or slowly changing reference datasets are also incorporated into the pipeline.

These datasets provide additional context for flight records.

### Airports

Contains airport-level information such as:

```text
airport_code
airport_name
city
country
latitude
longitude
timezone
```

### Airlines

Contains airline information such as:

```text
airline_code
airline_name
country
```

### Countries

Provides standardized country information used by airport and airline dimensions.

### Cities / Regions

Geographical reference data can be used to enrich airport information and support regional analysis.

These datasets are loaded separately from the frequently changing flight data because they change much less often.

