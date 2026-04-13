# Delivery Speed Analytics Pipeline

An end-to-end AWS data engineering project simulating e-commerce delivery speed analytics.

## Overview

This project builds a complete data pipeline that:
- Ingests multi-format delivery data (JSON, CSV, Parquet) into S3
- Transforms raw data using AWS Glue (PySpark)
- Loads into Amazon Redshift with a star schema
- Orchestrates everything with Apache Airflow (MWAA)

## Architecture
S3 Bronze (Raw) → AWS Glue (PySpark) → S3 Silver (Clean) → Redshift (Star Schema)

## Project Structure
delivery-speed-analytics/
├── src/
│   ├── data_generation/     # Synthetic data generator
│   ├── glue_jobs/           # PySpark ETL scripts
│   ├── redshift/            # DDL and COPY commands
│   └── airflow/             # DAG definitions
├── scripts/                 # Deployment helpers
├── tests/                   # Unit tests
├── docs/                    # Documentation
└── data/                    # Local data (gitignored)

## AWS Services Used

- S3: Data lake storage (Bronze/Silver layers)
- AWS Glue: Serverless PySpark ETL
- Amazon Redshift: Data warehouse
- MWAA (Airflow): Workflow orchestration

## Setup

See `docs/setup_guide.md` for step-by-step instructions.