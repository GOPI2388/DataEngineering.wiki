<h2>What is Data Engineering?</h2>
<p>Data Engineering is the process of transforming raw data generated from various sources into structured, usable formats for reporting, analytics, and data science. Data Engineers create automated pipelines for data extraction, transformation, and loading (ETL). This process is commonly implemented using ETL tools like Azure Data Factory. The entire lifecycle of Data Engineering consists of these steps:</p>

<h2>Layers of Data Engineering</h2>
<ul>
    <li><strong>Data Generation Layer:</strong> Data is generated from multiple sources such as APIs, SQL databases, and HTML.</li>
    <li><strong>Data Transformation Layer:</strong> The generated data is processed and transformed before being sent to analytics and data science teams.</li>
    <li><strong>Data Serving Layer:</strong> Transformed data is stored in data warehouses for business intelligence and reporting.</li>
</ul>

<h2>OLTP vs OLAP Databases</h2>
<h3>OLTP (Online Transactional Processing)</h3>
<p>OLTP databases are optimized for write and update operations, handling transactional data. They follow normalization principles (1NF, 2NF, 3NF) to reduce redundancy and ensure data consistency.</p>
<p><strong>Examples:</strong> MySQL, PostgreSQL</p>

<h3>OLAP (Online Analytical Processing)</h3>
<p>OLAP databases are optimized for read operations and serve as data warehouses. They use dimensional modeling with facts and dimension tables.</p>
<p><strong>Examples:</strong> Snowflake, Azure Synapse, BigQuery</p>

<h2>Data Warehouse Layers</h2>
<ul>
    <li><strong>Staging Layer:</strong> Stores raw data before transformations to prevent OLTP system overload.</li>
    <li><strong>Core Layer:</strong> Stores transformed and structured data for analytics.</li>
    <li><strong>Types of Staging Layers:</strong>
        <ul>
            <li><strong>Transient Layer:</strong> Data is overwritten daily.</li>
            <li><strong>Persistent Layer:</strong> Data history is maintained.</li>
        </ul>
    </li>
</ul>

<h2>Incremental Loading</h2>
<p>Incremental loading is based on timestamps, ensuring only new or updated data is loaded into the system.</p>

<h2>Dimensional Modeling</h2>
<p>Dimensional modeling structures data into schemas for analytical purposes:</p>
<ul>
    <li><strong>Star Schema:</strong> Optimized for read operations.</li>
    <li><strong>Snowflake Schema:</strong> Further normalizes dimensions, improving write performance.</li>
</ul>

<h2>Slowly Changing Dimensions (SCD)</h2>
<p>Dimensions change over time, requiring specific handling techniques:</p>
<ul>
    <li><strong>Type 0:</strong> Assumes no change.</li>
    <li><strong>Type 1:</strong> Directly updates without history.</li>
    <li><strong>Type 2:</strong> Maintains history with start and end date columns.</li>
    <li><strong>Type 3:</strong> Maintains only the previous and current value without a historical timeline.</li>
</ul>

<h2>Data Lake vs Data Warehouse vs Data Lakehouse</h2>
<h3>Data Lake</h3>
<p>Stores raw, unstructured, and semi-structured data. It is cost-effective but slower in query performance. Schema-on-read approach.</p>
<p><strong>Examples:</strong> Azure Data Lake, AWS S3</p>

<h3>Data Warehouse</h3>
<p>Stores structured data for faster querying and analytics. Uses schema-on-write and supports ACID transactions.</p>
<p><strong>Examples:</strong> Azure Synapse, Snowflake, BigQuery</p>

<h3>Data Lakehouse</h3>
<p>Combines the benefits of both data lakes and data warehouses, supporting structured, semi-structured, and unstructured data.</p>
<p><strong>Examples:</strong> Databricks Lakehouse, Delta Lake</p>

<h2>Row-Based vs Column-Based Formats</h2>
<ul>
    <li><strong>Row-Based Format:</strong> Data is stored row by row, optimizing write operations (e.g., CSV, AVRO).</li>
    <li><strong>Column-Based Format:</strong> Data is stored column by column, optimizing read operations (e.g., Parquet, ORC).</li>
</ul>

<h2>Delta Format</h2>
<p>Delta format is built on top of Parquet and supports transactional logging, versioning, and time travel.</p>