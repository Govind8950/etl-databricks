# Databricks ETL | Customer and Sales Data

A hands-on data engineering practice repository containing Databricks ingestion notebooks for customer, sales and sales-order datasets, alongside SQL and PySpark exercises.

**Focus:** Databricks · ETL · PySpark · SQL · Retail data

## Repository guide

| Notebook | Purpose |
| --- | --- |
| [Customer ingestion](ingetion_github_customer.ipynb) | Customer dataset ingestion |
| [Sales ingestion](ingetion_github_sales.ipynb) | Sales dataset ingestion |
| [Sales order ingestion](ingetion_github_salesOrders.ipynb) | Sales-order dataset ingestion |
| [PySpark exercises](practice/pyspark/pyspark.ipynb) | Transformation practice |
| [SQL exercises](practice/pyspark/sql.ipynb) | SQL practice |

## Workflow overview

```mermaid
flowchart LR
  A[Customer data] --> D[Databricks ingestion notebooks]
  B[Sales data] --> D
  C[Sales orders] --> D
  D --> E[Data preparation]
  E --> F[PySpark and SQL practice]
```

## Run and review

Use the `dev` branch in a Databricks workspace. Inspect each notebook's inputs, configuration and target paths before executing it against an appropriate sample dataset. Run the ingestion notebooks before dependent transformation exercises where applicable.

This is a learning and implementation repository; no throughput, business-impact or production-readiness claim is made. The notebooks have not been rerun as part of this README update.

## Related case study

For a broader retail lakehouse with a data contract, dimensional model and documented performance benchmarks, see [Retail E-commerce Lakehouse](https://github.com/Govind8950/etl-ecommerce-analytics/tree/dev).

[Engineering portfolio](https://github.com/Govind8950)
