# Urban Analytics Data Platform

A Microsoft Fabric learning project that brings together several public datasets for urban and economic analysis. The repository focuses on multi-source ingestion, Lakehouse storage, data validation, and PySpark transformations.

## Data sources

| Dataset | Format | Purpose |
|---|---|---|
| NYC Taxi | Parquet | Trip-level mobility data |
| ECB | CSV | Exchange-rate observations |
| World Bank | JSON | GDP indicators |
| OpenAQ | JSON | Air-quality locations and measurements |

## Current implementation

- **Lakehouse:** central storage for the ingested datasets.
- **Dataflows Gen2:** ingestion workflows for selected external sources, including ECB, OpenAQ and World Bank data.
- **Bronze:** source data landing and validation notebooks.
- **Silver:** PySpark transformations that create structured Delta tables for taxi trips, OpenAQ locations and daily measurements, ECB exchange rates, and World Bank GDP.

## Technology

- Microsoft Fabric
- Fabric Lakehouse
- Dataflows Gen2
- PySpark
- Delta tables
- Parquet, CSV and JSON
- Git and GitHub

## Project status

The repository contains Bronze ingestion/validation and Silver transformation work. The Gold transformation notebook is not yet implemented; this project should therefore be treated as an in-progress platform rather than a completed three-layer medallion solution.

## Repository

The `lh_urban_analytics.Lakehouse` directory contains the Lakehouse-related project artifacts and notebooks.
