# ShopStream – E-Commerce Data Engineering Project

## Project Overview
ShopStream is an end-to-end e-commerce data engineering project built using the Olist Brazilian E-Commerce dataset. It demonstrates data ingestion, transformation, data quality validation, and analytics using Databricks.

## Tech Stack
- Databricks Free Edition
- Apache Spark / PySpark
- Spark SQL
- Delta Lake
- Auto Loader
- Unity Catalog
- Lakeflow Jobs
- Medallion Architecture

## Architecture

The project follows the Medallion Architecture:

- **Bronze:** Raw data ingestion into Delta tables.
- **Silver:** Data cleaning, deduplication, type conversion, and standardization.
- **Gold:** Business-ready analytical tables.

## Data Source
[Olist Brazilian E-Commerce Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The project uses nine CSV files covering customers, orders, products, sellers, payments, reviews, geolocation, order items, and category translations.

## Implementation

### 1. Bronze Layer
- Ingested nine source CSV files.
- Created Delta tables in the Bronze schema.
- Added ingestion timestamps and source file metadata.

### 2. Silver Layer
- Removed duplicate records.
- Handled null values and invalid records.
- Standardized text fields.
- Converted columns into appropriate data types.

### 3. Gold Layer
Created five analytical tables:
- Monthly Sales
- Product Performance
- Customer Analytics
- Seller Performance
- Order Status Analysis

### 4. Incremental Ingestion
Implemented Databricks Auto Loader with:
- Schema inference
- Schema location
- Checkpointing
- Available-now processing
- Delta Lake output

### 5. Simulated Event Ingestion
Generated sample JSON order events and ingested them into a Bronze Delta table using Auto Loader.

### 6. Orchestration
Created a Lakeflow Job with two dependent notebook tasks:
1. Auto Loader orders ingestion
2. Gold transformations and quality checks

**Note:** The current job orchestrates these two tasks; the original Silver transformations were created separately and are not yet part of the scheduled job.

### 7. Data Quality
Performed checks for:
- Empty Gold tables
- Duplicate rows
- Successful execution of transformations

### 8. Dashboard
Built a Databricks dashboard with five visualizations:
- Monthly Revenue Trend
- Top 10 Product Categories by Revenue
- Customer Revenue by State
- Seller Revenue by State
- Order Status Distribution

## Project Outcomes
- Built a multi-layer Delta Lake data architecture.
- Implemented incremental ingestion with Auto Loader.
- Developed business-oriented Gold tables.
- Orchestrated notebook execution using Lakeflow Jobs.
- Created an analytics dashboard.

## Future Improvements
- Automate the Silver transformation layer.
- Add more comprehensive data quality tests.
- Implement incremental Silver and Gold processing.
- Add monitoring and failure alerts.

## Author
Data Science Student | Aspiring Data Engineer
