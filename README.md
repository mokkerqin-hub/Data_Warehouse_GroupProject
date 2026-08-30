# Data Warehouse Design for the United States Retail Market Optimization

Group project for **BSD2343 Data Warehousing**, building a centralized data warehouse for US retail sales using a **snowflake schema** in **Neo4j**.

## Overview
This project integrates fragmented retail transaction data (2014–2017, 49 US states, ~$5.53M in sales) into one unified graph-based data warehouse to support faster, better business decisions.

## Tech Stack
- **Dataset:** [Superstore Snowflake Schema Modeling Dataset](https://www.kaggle.com/datasets/chik0di/superstore-snowflake-schema-modeling-dataset) (Kaggle)
- **ETL & Data Cleaning:** Google Colab, Python (Pandas)
- **Data Warehouse:** Neo4j (Cypher Query Language)
- **Visualization:** Power BI

## Process
1. **Extract** – Import raw CSV files (fact + dimension tables) into Google Colab.
2. **Transform** – Check for null values, duplicates, and outliers using Pandas.
3. **Load** – Load cleaned data into Neo4j via Cypher, building nodes and relationships according to the snowflake schema.
4. **OLAP Operations** – Roll-up, drill-down, slice, dice, and pivot queries in Neo4j to generate insights.
5. **Visualization** – Power BI dashboard for sales trends, regional performance, and customer behaviour.

## Key Insights
- **West** region and **Consumer** segment are the top contributors to sales.
- **Technology** products generate the highest revenue across all customer segments.
- **California** and **New York** together make up ~52% of total revenue.
- Sales peak in **November** and dip lowest in **February**.

