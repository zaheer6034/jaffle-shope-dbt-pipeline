# 🥪 The Jaffle Shop Analytics Project 🦘

This project implements a dbt-based analytics workflow for a fictional restaurant business, transforming raw source data into structured, query-ready models for analysis.

The workflow covers customer activity, order history, product data, and store-level information. It is organized into staging models for raw data preparation and mart models for business-facing analytics, with tests and documentation included to support reliability and maintainability.

## Project overview

The repository contains a complete dbt project structure for building and validating analytical models. It demonstrates how raw transactional and reference data can be cleaned, standardized, and modeled into datasets that are suitable for reporting and downstream analysis.

## What the project includes

- Staging models for preparing source data
- Mart models for customer, order, and product-level analysis
- dbt tests to validate key assumptions
- Documentation for model purpose and structure
- A simple project setup for local execution

## Tech stack

- dbt Fusion
- SQL
- Git

## Getting started

1. Configure your database connection in `~/.dbt/profiles.yml`.
2. Install project dependencies with `dbt deps`.
3. Run the project with `dbt build`.

## Project structure

- `models/staging/` contains source preparation models
- `models/marts/` contains business-level analytics models
- `seeds/` contains sample data used by the project
- `macros/` contains reusable SQL logic

This project is intended to show practical dbt development practices in a clear, structured, and reusable analytics pipeline.