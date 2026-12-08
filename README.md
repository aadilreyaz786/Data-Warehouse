# Data-Warehouse
I have created Data Warehouse into Databricks using SQL, implemented dimensional data modeling and SCD.

Designed and developed an end-to-end SQL-based data warehouse in Databricks, implementing a multi-layer architecture consisting of Raw, Staging, Transformation, and Dimensional Mart layers within Unity Catalog.

Designed and implemented a Star Schema data model comprising four dimension tables (DimCustomers, DimProducts, DimRegion, and DimDate) and a centralized FactSales table to support analytical reporting and business intelligence.

Generated surrogate keys for dimension tables using SQL window functions (ROW_NUMBER()), establishing consistent primary key relationships between dimension and fact tables.

Developed the FactSales table by integrating transformed transactional data with dimension tables using SQL JOIN operations, incorporating measures such as Quantity, UnitPrice, and TotalAmount.

Implemented data quality and cleansing procedures, including NULL handling, duplicate removal, and validation of dimension attributes to improve data consistency and reliability.

Implemented Slowly Changing Dimension (SCD) Type 1 using Delta Lake MERGE INTO statements to perform incremental data loads, update existing records, and insert new records.

Utilized Git for version control to maintain SQL scripts, track development changes, and ensure project reproducibility.
