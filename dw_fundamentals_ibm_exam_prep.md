# Data Warehouse Fundamentals — IBM Coursera — Complete Exam Prep

Covers every concept in the course: data warehouse / data mart / data lake fundamentals, three-tier architecture, dimensional modeling (facts, dimensions, star & snowflake schemas), OLAP operations, data cubes, CUBE/ROLLUP/GROUPING SETS, materialized views, ETL vs ELT, staging, and the optional IBM Db2 Warehouse content.

---

## 📘 MODULE 1 — Introduction to Data Warehousing

### 1.1 What Is a Data Warehouse?
A **data warehouse (DW)** is a central repository that stores large volumes of **historical, integrated data** from multiple sources, optimized for **analytical querying and reporting** — not day-to-day transactions.

### 1.2 Bill Inmon's 4 Characteristics (classic exam question)
A data warehouse is:
- **Subject-oriented** — organized around business subjects (customer, product, sales), not around applications.
- **Integrated** — data from multiple sources is cleaned and unified (consistent formats, units, codes).
- **Time-variant** — captures data over time; history is preserved.
- **Non-volatile** — once loaded, data isn't updated by users; new data is appended. Read-mostly.

### 1.3 OLTP vs OLAP (DW)

| Feature | **OLTP** (Operational) | **OLAP / Data Warehouse** |
|---|---|---|
| Purpose | Run the business (transactions) | Analyze the business |
| Data type | Current, detailed | Historical, summarized |
| Users | Many (customers, apps) | Few (analysts, execs) |
| Operations | INSERT/UPDATE/DELETE/SELECT | Mostly SELECT, bulk loads |
| Schema | Highly normalized (3NF) | Denormalized (star/snowflake) |
| Query type | Short, simple | Long, complex, aggregate |
| Response time | Milliseconds | Seconds to minutes |
| Size | GBs | TBs to PBs |

### 1.4 Data Repository Types — Compare

| Type | Structure | Purpose | Users | Schema |
|---|---|---|---|---|
| **Database (OLTP)** | Structured | Transactions | Apps | Normalized |
| **Data Mart** | Structured | Departmental analytics (one subject area) | Business unit | Star/snowflake, smaller |
| **Data Warehouse** | Structured | Enterprise-wide analytics | Entire org | Star/snowflake, large |
| **Data Lake** | Any format (structured, semi, unstructured) | Store raw data cheaply for any future use | Data scientists, engineers | Schema-on-read |
| **Data Lakehouse** | Hybrid | Combines lake storage with warehouse features | Both audiences | Both |

**Data mart** = subset of a DW, focused on a single department (Finance DM, Marketing DM).

### 1.5 Types of Data Marts
- **Dependent** — sourced from an existing data warehouse.
- **Independent** — sourced directly from operational systems (risky — inconsistent across marts).
- **Hybrid** — sourced from both.

### 1.6 Data Lake
- Stores **raw data** in its **native format** (structured, JSON, images, logs, video).
- **Schema-on-read** (structure applied when queried).
- Cheap, scalable storage (often object storage — S3, Azure Blob, HDFS).
- Risk of becoming a **"data swamp"** if no governance.

### 1.7 Benefits of a Data Warehouse
- Single source of truth.
- Consistent, cleaned, integrated data.
- Historical analysis and trend detection.
- Fast complex queries through denormalized design.
- Enables BI dashboards, reporting, data science.
- Better decision-making.

### 1.8 Types of Data Warehouse Systems

| Type | Description |
|---|---|
| **Enterprise Data Warehouse (EDW)** | Central, organization-wide repository |
| **Operational Data Store (ODS)** | Near-real-time, current data for operational reporting (not historical) |
| **Data Mart** | Departmental, focused subset |

### 1.9 Popular Data Warehouse Vendors / Platforms

| Vendor | Product |
|---|---|
| **IBM** | Db2 Warehouse, Netezza |
| **Amazon** | Redshift |
| **Google** | BigQuery |
| **Microsoft** | Azure Synapse Analytics (formerly SQL DW) |
| **Snowflake** | Snowflake (cloud-native) |
| **Oracle** | Oracle Autonomous Data Warehouse, Exadata |
| **Teradata** | Teradata Vantage |
| **SAP** | SAP BW, HANA |
| **Cloudera** | Data Warehouse on CDP |

### 1.10 Data Warehouse Architectures

**Single-tier:**
- DW and operational data combined on one system. Minimizes storage but rare in practice.

**Two-tier:**
- DW separated from operational system. Simpler; good for small-medium orgs.

**Three-tier (most common):**
1. **Bottom tier — Data source & staging layer** — source systems + ETL/staging.
2. **Middle tier — Data warehouse server** — relational database holding integrated data (possibly with OLAP engine).
3. **Top tier — Front-end / presentation** — reporting tools, BI dashboards, data mining tools.

### 1.11 IBM Db2 Warehouse (Optional Module)
- Cloud and on-prem data warehouse product from IBM.
- Features: in-memory columnar storage (BLU Acceleration), massive parallel processing (MPP), high compression, AI-ready.
- Deployment options: on-prem appliances, Db2 Warehouse on Cloud (IBM Cloud), container-based.
- Use cases: enterprise analytics, operational reporting, AI/ML workloads.
- Key capabilities: federation across sources, Netezza integration, Watson integration, SQL-compliant.

---

## 📘 MODULE 2 — Designing, Modeling, and Implementing Data Warehouses

### 2.1 Dimensional Modeling (Kimball Approach)
Designs the DW around **business processes** using **facts** and **dimensions** for query simplicity and performance. Contrast with Inmon's top-down enterprise-wide approach.

### 2.2 Fact Tables

A **fact table** contains the **measurable, numeric data** (measures/metrics) of a business process.

**Typical columns:**
- **Foreign keys** to each dimension (Date_ID, Product_ID, Customer_ID, Store_ID).
- **Measures** — numeric values (sales_amount, quantity, revenue, cost, profit).
- **Degenerate dimensions** — identifiers like order_number stored directly in fact table.

**Grain** = the level of detail of one fact row. Define it first. Examples:
- "One row per sales transaction line item."
- "One row per customer per day."

### 2.3 Types of Fact Tables

| Type | Description | Example |
|---|---|---|
| **Transaction** | One row per event (most common) | Each sale, each click |
| **Periodic snapshot** | Regular time intervals | Daily account balances |
| **Accumulating snapshot** | One row tracks a process lifecycle | Order → ship → deliver dates on one row |
| **Factless fact table** | No measures, only keys; records that an event happened | Student attendance, promotions offered |

### 2.4 Types of Measures (Additivity)

| Type | Can be summed across…? |
|---|---|
| **Additive** | All dimensions (e.g., sales_amount) |
| **Semi-additive** | Some dimensions (e.g., account balance — can sum across accounts but not across time) |
| **Non-additive** | No dimensions (e.g., ratios, percentages, unit price) |

### 2.5 Dimension Tables

A **dimension table** contains **descriptive attributes** that give context to facts — the "who, what, where, when, why, how."

**Common dimensions:**
- **Date/Time** — day, month, quarter, year, fiscal period, weekday name.
- **Product** — product name, category, brand, color, size.
- **Customer** — name, age group, gender, city, segment.
- **Location / Store** — address, region, country.
- **Employee** — name, department, role.

**Characteristics:**
- Relatively small (thousands to millions of rows, vs billions in facts).
- Denormalized — may include hierarchy fields in one table.
- Use **surrogate keys** (meaningless integer) as PK instead of natural business keys.

### 2.6 Surrogate Keys
- A system-generated integer used as the primary key in a dimension table.
- Independent of business keys — so business changes don't break the warehouse.
- Enables handling of slowly changing dimensions (see §2.8).

### 2.7 Conformed Dimensions
- Dimensions **shared across multiple fact tables** with consistent meaning (e.g., one Date dimension used by Sales, Inventory, HR).
- Enable **drill-across** queries between subject areas.

### 2.8 Slowly Changing Dimensions (SCD)

How to handle attribute changes in a dimension over time:

| SCD Type | Behavior |
|---|---|
| **Type 0** | Never changes (original kept) |
| **Type 1** | Overwrite old value with new (no history) |
| **Type 2** | Add a **new row** for the new value; keep history via effective/expiry dates and/or "current" flag |
| **Type 3** | Add a **new column** (current_value + previous_value) — limited history |
| **Type 4** | Keep current values in main dim, history in a separate table |
| **Type 6** | Hybrid (1 + 2 + 3) — combines all approaches |

**Type 2 is the most common** for true historical tracking.

### 2.9 Star Schema

- **Fact table in the center**, **dimension tables** around it like points of a star.
- Dimensions are **denormalized** (all hierarchy in one table).
- **Pros:** simple, fewer joins, fast queries, intuitive for BI tools.
- **Cons:** data redundancy in dimensions, more storage.

```
        +--------+           +-----------+
        |  Date  |           |  Product  |
        +---+----+           +-----+-----+
            |                      |
            |    +------------+    |
            +----|    Sales   |----+
                 |  (fact tbl)|
            +----|            |----+
            |    +------------+    |
            |                      |
        +---+-----+          +-----+----+
        |Customer |          |  Store   |
        +---------+          +----------+
```

### 2.10 Snowflake Schema
- Like a star, but **dimensions are normalized** into sub-dimensions (3NF-ish).
- E.g., Product → Category → Department as separate tables.
- **Pros:** less redundancy, smaller dimension size.
- **Cons:** more joins, slower queries, more complex.

### 2.11 Galaxy / Fact Constellation
- **Multiple fact tables** sharing **conformed dimensions**.
- Common in enterprise data warehouses with many business processes.

### 2.12 Star vs Snowflake — Quick Comparison

| Aspect | Star | Snowflake |
|---|---|---|
| Dimension structure | Denormalized | Normalized |
| Storage | More | Less |
| Query complexity | Simpler, fewer joins | More joins |
| Query speed | Faster | Slower |
| Data redundancy | Higher | Lower |
| Maintenance | Easier | Harder |
| ETL | Simpler | More complex |

### 2.13 Entity-Relationship Diagram for a Star Schema
Each dimension table's PK is a FK in the fact table.

Example (sales analytics):
```
Fact_Sales(
  date_id       FK → Dim_Date
  product_id    FK → Dim_Product
  customer_id   FK → Dim_Customer
  store_id      FK → Dim_Store
  quantity_sold,
  sales_amount,
  discount_amount,
  profit
)

Dim_Date(date_id PK, date, day, month, quarter, year, weekday)
Dim_Product(product_id PK, name, category, brand, price)
Dim_Customer(customer_id PK, name, age_group, city, segment)
Dim_Store(store_id PK, store_name, region, country)
```

### 2.14 Data Cube
A **data cube** is a **multi-dimensional representation** of data — a way to view measures across any combination of dimensions.

- "Cube" is a metaphor — can have 3, 4, 5, or more dimensions (not just 3).
- Built on top of the star/snowflake schema.
- Supports fast OLAP analysis.

**Cube types:**
- **MOLAP** (Multidimensional) — data stored in proprietary cube format; fast, but less flexible.
- **ROLAP** (Relational) — stores data in relational DB; computes on the fly; more scalable.
- **HOLAP** (Hybrid) — mix of both.

### 2.15 OLAP Operations
Interactive analysis operations on a cube:

| Operation | Action |
|---|---|
| **Roll-up (drill-up)** | Aggregate to a higher level (day → month → year) |
| **Drill-down** | Go to finer detail (year → month → day) |
| **Slice** | Fix **one** dimension to a value (view sales for 2024 only) |
| **Dice** | Fix **multiple** dimensions to values or ranges (sales for 2024 AND Electronics AND USA) |
| **Pivot (rotate)** | Rotate axes to see data from a different perspective (swap rows/columns) |

**Memory aid:**
- **Slice** = one cut (one dimension).
- **Dice** = several cuts (several dimensions).
- **Roll up / Drill down** = move **vertically** in a hierarchy.
- **Pivot** = rearrange the view.

### 2.16 SQL Aggregation Extensions — GROUPING SETS, ROLLUP, CUBE

Beyond plain `GROUP BY`, these generate multiple aggregation levels in a single query.

**Base data example:**
```
Sales(region, product, amount)
```

**`GROUPING SETS`** — you specify each grouping combination explicitly:
```sql
SELECT region, product, SUM(amount)
FROM sales
GROUP BY GROUPING SETS ((region, product), (region), ());
```
Produces: totals by (region, product), subtotals by region, and grand total.

**`ROLLUP`** — hierarchical subtotals from the finest grain to the grand total:
```sql
SELECT region, product, SUM(amount)
FROM sales
GROUP BY ROLLUP (region, product);
```
Produces: (region, product), (region), and grand total.
`ROLLUP(a, b, c)` → (a,b,c), (a,b), (a), ().

**`CUBE`** — subtotals for **every possible combination** of the listed columns:
```sql
SELECT region, product, SUM(amount)
FROM sales
GROUP BY CUBE (region, product);
```
Produces: (region, product), (region), (product), and grand total.
`CUBE(a, b)` → (a,b), (a), (b), ().

**Rule of thumb:**
- Use `ROLLUP` for a **hierarchical** summary (drilling up along one path).
- Use `CUBE` for **all multi-dimensional** combinations.
- Use `GROUPING SETS` for a **specific, custom** list of aggregation levels.

### 2.17 Materialized Views (a.k.a. MQTs in Db2)

A **materialized view** is a **precomputed, stored** result set of a query — unlike a regular view which is recomputed on demand.

**Why use them?**
- Speeds up repetitive, expensive aggregations.
- Lets BI dashboards hit a small precomputed table instead of scanning a huge fact table.

**Trade-offs:**
- Takes **storage space**.
- Needs **refresh** when underlying data changes.
- Freshness vs performance trade-off.

**Creating one:**
```sql
-- PostgreSQL
CREATE MATERIALIZED VIEW sales_by_region AS
SELECT region, SUM(amount) AS total_sales
FROM sales
GROUP BY region;

-- Refresh
REFRESH MATERIALIZED VIEW sales_by_region;

-- IBM Db2 (called MQT - Materialized Query Table)
CREATE TABLE sales_mqt AS (
    SELECT region, SUM(amount) AS total_sales
    FROM sales
    GROUP BY region
)
DATA INITIALLY DEFERRED
REFRESH DEFERRED
MAINTAINED BY SYSTEM;

REFRESH TABLE sales_mqt;
```

**Refresh modes:**
- **On commit / immediate** — kept in sync automatically; write cost.
- **On demand / deferred** — refreshed manually or on schedule; faster writes, stale reads.
- **Full refresh** — recompute entirely.
- **Incremental refresh** — apply only changes since last refresh.

### 2.18 Populating a Data Warehouse — ETL vs ELT

**ETL (Extract → Transform → Load):**
1. **Extract** from source systems.
2. **Transform** (clean, reshape, aggregate) in a separate processing engine.
3. **Load** into the DW.

**ELT (Extract → Load → Transform):**
1. **Extract** from source.
2. **Load** raw data into the DW (or data lake).
3. **Transform** using the DW's compute power (SQL).

| Aspect | ETL | ELT |
|---|---|---|
| Transform happens | Before load (separate server) | After load (inside DW) |
| Best for | Smaller, cleaned, structured data; sensitive data that must be scrubbed first | Big, raw, cloud-scale data |
| Tools | Informatica, Talend, DataStage, SSIS | Snowflake, BigQuery, dbt, Redshift |
| Flexibility | Defined upfront | Raw data available for any future transformation |

### 2.19 Staging Area
A **staging area** is an intermediate landing zone between source systems and the target DW where raw data lands before transformation.

**Advantages of staging:**
- Isolates sources from the warehouse (source load can be brief).
- Enables data cleaning, validation, and type conversions without pressuring sources.
- Supports restart/recovery without re-extracting.
- Combines data from multiple systems.
- Stores intermediate results for auditing.

Can be implemented as a separate schema, database, or file system.

### 2.20 Incremental Data Updates
Rather than full reloads, pull only changes:
- **CDC (Change Data Capture)** — read the DB transaction log to detect changes.
- **Timestamp-based** — `WHERE updated_at > last_load_time`.
- **Trigger-based** — DB triggers record changes to a shadow table.
- **Partitioned loads** — only load the most recent partition (e.g., today's data).

### 2.21 Verifying Data (Data Quality Checks)
After loading, verify:
- **Row counts** — source vs target.
- **Sum checks** — totals of numeric columns match expected.
- **Uniqueness** — no duplicate surrogate keys / natural keys.
- **Referential integrity** — every fact's FK has a matching dimension row.
- **Null checks** — required columns have values.
- **Range checks** — dates, amounts within expected bounds.
- **Schema conformity** — column types and counts match.

### 2.22 Querying the Data Warehouse — Typical Patterns

**"Sales by region"**
```sql
SELECT s.region, SUM(f.sales_amount)
FROM fact_sales f JOIN dim_store s ON f.store_id = s.store_id
GROUP BY s.region;
```

**"Monthly trend"**
```sql
SELECT d.year, d.month, SUM(f.sales_amount)
FROM fact_sales f JOIN dim_date d ON f.date_id = d.date_id
GROUP BY d.year, d.month
ORDER BY d.year, d.month;
```

**"Top 5 products by revenue"**
```sql
SELECT p.name, SUM(f.sales_amount) AS revenue
FROM fact_sales f JOIN dim_product p ON f.product_id = p.product_id
GROUP BY p.name
ORDER BY revenue DESC
LIMIT 5;
```

**"Year-over-year growth by region (using ROLLUP)"**
```sql
SELECT s.region, d.year, SUM(f.sales_amount) AS sales
FROM fact_sales f
JOIN dim_store s ON f.store_id = s.store_id
JOIN dim_date  d ON f.date_id  = d.date_id
GROUP BY ROLLUP (s.region, d.year);
```

---

## 📘 MODULE 3 — Final Project Focus

The capstone typically asks you to:

### 3.1 Design a Star Schema
- Pick a business process (e.g., online retail sales).
- Choose the **grain**.
- Create the **fact** table with measures + FKs.
- Create **dim_date**, **dim_product**, **dim_customer**, **dim_location** as dimensions.

### 3.2 Create Tables (PostgreSQL or Db2)
```sql
CREATE TABLE dim_date (
    date_id   INT PRIMARY KEY,
    date      DATE NOT NULL,
    day       INT, month INT, quarter INT, year INT,
    weekday   VARCHAR(10)
);

CREATE TABLE dim_product (
    product_id INT PRIMARY KEY,
    name       VARCHAR(100),
    category   VARCHAR(50),
    brand      VARCHAR(50),
    price      DECIMAL(10,2)
);

CREATE TABLE dim_customer (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(100),
    age_group   VARCHAR(20),
    city        VARCHAR(50),
    country     VARCHAR(50)
);

CREATE TABLE fact_sales (
    sales_id     BIGINT PRIMARY KEY,
    date_id      INT REFERENCES dim_date(date_id),
    product_id   INT REFERENCES dim_product(product_id),
    customer_id  INT REFERENCES dim_customer(customer_id),
    quantity     INT,
    sales_amount DECIMAL(12,2),
    discount     DECIMAL(10,2),
    profit       DECIMAL(10,2)
);
```

### 3.3 Load Data
- Bulk load from CSV (`COPY` in PostgreSQL, `LOAD` in Db2).
- Or `INSERT INTO ... SELECT` from a staging table.

### 3.4 Aggregation Queries (CUBE / ROLLUP)
```sql
-- ROLLUP
SELECT p.category, EXTRACT(YEAR FROM d.date) AS year, SUM(f.sales_amount)
FROM fact_sales f
JOIN dim_product p ON f.product_id = p.product_id
JOIN dim_date    d ON f.date_id    = d.date_id
GROUP BY ROLLUP (p.category, EXTRACT(YEAR FROM d.date));

-- CUBE
SELECT p.category, c.country, SUM(f.sales_amount)
FROM fact_sales f
JOIN dim_product  p ON f.product_id = p.product_id
JOIN dim_customer c ON f.customer_id = c.customer_id
GROUP BY CUBE (p.category, c.country);
```

### 3.5 Create a Materialized View
```sql
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT d.year, d.month, p.category, SUM(f.sales_amount) AS total_sales
FROM fact_sales f
JOIN dim_date    d ON f.date_id    = d.date_id
JOIN dim_product p ON f.product_id = p.product_id
GROUP BY d.year, d.month, p.category;
```

### 3.6 Verify
```sql
SELECT COUNT(*) FROM fact_sales;
SELECT SUM(sales_amount) FROM fact_sales;
SELECT COUNT(*) FROM fact_sales WHERE product_id NOT IN (SELECT product_id FROM dim_product);  -- should be 0
```

---

## 🎯 Quick Exam Cheat Sheet

**Must-memorize definitions:**
- Inmon's DW = **subject-oriented, integrated, time-variant, non-volatile**.
- Fact = measures; Dimension = context (who/what/when/where/how).
- Grain = level of detail of one fact row.
- Star = denormalized; Snowflake = normalized.
- Cube = multi-dimensional view of data.
- Materialized view = **precomputed, stored** query result.

**OLAP operations — 5 essentials:**
- **Roll-up** = summarize higher.
- **Drill-down** = detail lower.
- **Slice** = fix **one** dimension.
- **Dice** = fix **multiple** dimensions.
- **Pivot** = rotate axes.

**SQL extension cheat:**
- `ROLLUP(a,b,c)` → hierarchical subtotals along a path.
- `CUBE(a,b,c)` → every combination of subtotals.
- `GROUPING SETS(...)` → the exact combinations you list.

**ETL vs ELT:** transform **before** vs **after** load.

**Frequent exam traps:**
- A **data lake stores raw data**; a **warehouse stores curated/structured data**.
- "Non-volatile" means DW data isn't updated by users — **not** that it's never loaded.
- Star has **fewer** joins (and is **faster**) than snowflake.
- `ROLLUP(a,b)` and `CUBE(a,b)` produce different output sets — know the difference.
- A view is virtual; a **materialized** view is stored on disk.
- **SCD Type 1 loses history**; Type 2 preserves it with new rows.
- A **factless fact table** has no measures (surprising but real).
- Kimball = bottom-up (data marts first, star schema); Inmon = top-down (EDW first, normalized, then marts).
- Grain should be the **finest possible** — you can always aggregate up, you can't un-aggregate.
- Surrogate keys are **DW integers**, not business keys.
- OLTP is normalized; OLAP/DW is denormalized.

---

## ✍️ Practice Problems (try before looking up)

1. List Inmon's four data warehouse characteristics.
2. Your manager wants to know total sales by region and quarter, plus subtotals by region and a grand total. Which SQL extension?
3. What's the difference between slice and dice?
4. A `Customer` table changes when a customer moves cities. You need to see their sales history with the old city intact for old sales. Which SCD type?
5. Star vs snowflake: which normalizes dimension tables?
6. You load 100 M rows/day into the DW. Why use a staging area?
7. A report takes 45 seconds to run. It aggregates the same data used across ten dashboards. What DW feature helps?
8. Is "quantity_sold" additive, semi-additive, or non-additive? What about "unit_price"? What about "account_balance"?
9. True or false: a data lake enforces schema-on-write.
10. A fact table has columns (order_id, date_id, customer_id) but no measures. What is this called?

**Answers:**

1. **Subject-oriented, integrated, time-variant, non-volatile.**
2. **`ROLLUP(region, quarter)`** — hierarchical subtotals.
3. **Slice** fixes **one** dimension to a single value; **dice** fixes **multiple** dimensions (or ranges).
4. **SCD Type 2** — add a new row with an effective date range and/or a current flag, keeping the old row for historical accuracy.
5. **Snowflake** — it normalizes dimensions into sub-dimension tables. Star leaves dimensions denormalized.
6. Staging isolates sources (fast extract and release), enables cleaning/validation without pressuring the source or DW, supports restart without re-extracting, and combines data from multiple systems.
7. **Materialized view** (or MQT in Db2) — precompute the expensive aggregation so dashboards hit it directly.
8. **quantity_sold** = additive (sums across all dims). **unit_price** = non-additive (summing prices is meaningless). **account_balance** = semi-additive (can sum across accounts but **not** across time — a running balance isn't additive over time periods).
9. **False.** Data lakes use **schema-on-read**; data warehouses use schema-on-write.
10. A **factless fact table** — captures that an event occurred without needing a measure.

---

## 🧠 Memorization Aids

**Inmon's 4 traits — "SITN":**  
**S**ubject-oriented, **I**ntegrated, **T**ime-variant, **N**on-volatile.

**OLAP operations — "SDPRD":**  
**S**lice, **D**ice, **P**ivot, **R**oll-up, **D**rill-down.

**Kimball vs Inmon:**  
*Kimball climbs* (bottom-up, start with marts).  
*Inmon imposes* (top-down, enterprise first).

**ROLLUP vs CUBE:**  
*ROLLUP rolls up a hierarchy.*  
*CUBE covers every combination.*

**ETL vs ELT:**  
*ETL — clean before you keep.*  
*ELT — keep it all, clean later.*

---

Good luck! The strongest prep is to actually design a 4-table star schema on paper or in PostgreSQL, load a CSV into it, and run CUBE/ROLLUP queries. Once you've built one, all the terminology sticks for good.
