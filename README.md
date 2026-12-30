# Datheon_Business_Analytics_-_Decision_Intelligence
Task 1: Sales Data Cleaning & Star Schema Data Modeling (Power BI)


Overview

This project transforms raw multi-table retail sales data into an optimized Star Schema data model in Power BI Desktop, ensuring accurate financial aggregations, clean referential integrity, and fast analytical slicing across customers, products, territories, and time.

Dataset

• Source: Microsoft AdventureWorks Sales Sample (AdventureWorks Sales.xlsx)
• Core Entities Loaded:
	• Fact_sales (Transactional order line items across Internet and Reseller channels)
	• Dim_Customer (Customer demographics and geographic attributes)
	• Dim_Product (Product catalog, categories, SKUs, and historical pricing)
	• Dim_Territory (Sales regions, countries, and territory groups)
	• Dim_Date (Master calendar and fiscal period attributes)

Data Preparation & Power Query Transformations

1. Data Type Standardization:
	• Converted financial columns (Unit Price, Extended Amount, Product Standard Cost, Total Product Cost, Sales Amount, Tax Amt, Freight, Standard Cost, and List Price) from floating-point decimal to Fixed Decimal Number (Currency) to prevent rounding discrepancies.
	• Retained label attributes (Fiscal Year, Fiscal Quarter) as Text to avoid unintended numerical aggregation, while keeping surrogate keys (DateKey, CustomerKey, ProductKey, SalesTerritoryKey) as Whole Numbers.
2. Data Quality & Null Auditing:
	• Enabled Power Query Column Quality and Column Distribution profiling across the entire dataset to verify 0% errors and confirm null status across primary and foreign keys.
3. Referential Integrity & Deduplication Strategy:
	• Preserved -1 ([Not Applicable]) sentinel keys in Dim_Customer, Dim_Territory, and Fact_sales so B2B/Reseller transactions maintain referential integrity without generating (Blank) filter buckets.
	• Preserved historical product records in Dim_Product (Slowly Changing Dimension rows with distinct ProductKey values reflecting cost/price changes over time) while ensuring 100% uniqueness across all Dimension primary keys.
4. Structural & Unpivot Assessment:
	• Audited all source tables for wide-format repeating columns; verified that the tables are already normalized into a transactional/dimensional structure, avoiding unnecessary unpivoting that would distort the grain of Fact_sales.

Data Model Architecture (Star Schema)

• Central Fact Table: Fact_sales
• Surrounding Dimension Tables: Dim_Date, Dim_Customer, Dim_Product, Dim_Territory
• Relationship Configuration:
	• All relationships configured as One-to-Many (1:*) from Dimension primary keys to Fact_sales foreign keys.
	• Single-direction cross-filtering (Dimension → Fact_sales) to prevent ambiguous filter paths.
	• Officially registered Dim_Date using Mark as date table on the Date column.

Repository Contents

• Task1_Star_Schema_Data_Model.pbix — Complete Power BI Desktop file with Power Query transformations and Star Schema relationships.
• star_schema_model.png — Screenshot of the Power BI Model View architecture.
