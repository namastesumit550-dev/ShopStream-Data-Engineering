# ShopStream Architecture

## Medallion Data Flow

```text
               Olist CSV Dataset
                       |
                       v
                Unity Catalog Volume
                       |
                       v
              +-------------------+
              |   BRONZE LAYER    |
              | 9 Raw Delta Tables|
              +-------------------+
                       |
                       v
              +-------------------+
              |   SILVER LAYER    |
              | Cleaned and       |
              | Standardized Data |
              +-------------------+
                       |
                       v
              +-------------------+
              |    GOLD LAYER     |
              | 5 Analytics Tables|
              +-------------------+
                       |
                       v
              +-------------------+
              | Databricks SQL    |
              | Analytics Dashboard|
              +-------------------+

Additional ingestion:
CSV Orders --> Auto Loader --> Bronze Orders Auto Loader Table

Simulated JSON Events --> Auto Loader --> Bronze Order Events Table

Orchestration:
Lakeflow Job
  |
  +--> Task 1: Auto Loader Orders
  |
  +--> Task 2: Gold Transformations and Quality Checks
```

## Technology Components

| Component | Technology |
|---|---|
| Storage | Unity Catalog Volumes |
| Processing | Apache Spark / PySpark |
| Table Format | Delta Lake |
| Ingestion | Auto Loader |
| Architecture | Medallion |
| Orchestration | Lakeflow Jobs |
| Analytics | Databricks SQL Dashboard |

## Important Implementation Note

The original Silver transformations were executed separately. The current Lakeflow Job runs Auto Loader ingestion followed by Gold transformations and quality checks.
