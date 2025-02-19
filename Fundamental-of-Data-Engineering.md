Fundamentals of Data Engineering

What is Data Engineering?

Data Engineering is the process of transforming raw data generated from various sources and applying transformations before loading it into data warehouses for reporting, analytics, and data science. Data Engineers create automated pipelines for data extraction, transformation, and loading (ETL). This ETL process is performed using tools like Azure Data Factory. This is the complete lifecycle of Data Engineering.

Layers of Data Engineering

Data Generation Layer

Data is generated from various sources such as HTML, APIs, and SQL databases. This is known as the data generation layer.

Data Transformation Layer

The data generated upstream is transformed in the transformation layer, usually handled by Data Engineers, and sent downstream for analytics and data science needs.

Data Serving Layer

The data serving layer refers to data warehouses where the cleaned data is sent downstream for analytics and BI reporting.

OLTP and OLAP Databases

OLTP (Online Transactional Processing)

Ideal for writing and updating transactional data.

Requires fast write capabilities and is mainly managed by database administrators.

Follows normalization techniques such as 1NF, 2NF, and 3NF.

Acts as the primary source for data engineering.

Examples: MySQL, PostgreSQL

OLAP (Online Analytical Processing)

Optimized for read capabilities and serves as a data warehouse.

Follows dimensional modeling with fact and dimension tables.

Examples: Snowflake, Synapse, BigQuery

Data Warehouse Layers

Staging Layer: Raw data is stored here before transformations to prevent performance issues on the OLTP server.

Core Layer: Data is transformed and stored here after staging.

Types of Staging Layers:

Transient Layer: Data is deleted daily and reloaded.

Persistent Layer: Historical data is maintained and merged with new data.

Incremental Loading

Incremental loading refers to loading data based on timestamps to ensure only new or updated records are processed.

Dimensional Modeling

Star Schema vs. Snowflake Schema

Star Schema: Fact tables directly linked to dimension tables; better read performance.

Snowflake Schema: Dimension tables are normalized; better for write performance.

Fact Tables: Contain numerical attributes.

Dimension Tables: Contain categorical or descriptive attributes.

Slowly Changing Dimensions (SCD)

Type 0: No changes are recorded.

Type 1: Updates directly without maintaining history.

Type 2: Maintains history with start and end date columns.

Type 3: Tracks changes without maintaining a timeline.

Data Lake vs. Data Warehouse vs. Data Lakehouse

Data Lake

Stores raw, unstructured, and semi-structured data.

Schema-on-read.

Cheaper storage but slower queries.

Used for ML, AI, and data ingestion.

Examples: Azure Data Lake, AWS S3

Data Warehouse

Stores structured data.

Schema-on-write.

Faster queries.

Used for BI reporting and analytics.

Examples: Azure Synapse, Snowflake, BigQuery

Data Lakehouse

Combines capabilities of both Data Lake and Data Warehouse.

Supports structured, semi-structured, and unstructured data.

Faster queries with ACID compliance.

Examples: Databricks Lakehouse, Delta Lake

Row-Based vs. Column-Based Formats

Row-Based Formats: CSV, AVRO (optimized for writes).

Column-Based Formats: Parquet, ORC (optimized for reads).

Delta Format

Built on top of Parquet.

Supports transactional logging and versioning.

Enables time travel between data changes