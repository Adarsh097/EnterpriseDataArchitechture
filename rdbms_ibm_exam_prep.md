# Introduction to Relational Databases (RDBMS) — IBM Coursera — Complete Exam Prep

Covers all modules: data & database fundamentals, the relational model, SQL categories & database objects, normalization & constraints, MySQL/PostgreSQL/Db2 specifics, ERDs, and the database-design final project.

---

## 📘 MODULE 1 — Relational Database Concepts

### 1.1 Data vs Information
- **Data** — raw, unprocessed facts (numbers, text, dates, images).
- **Information** — processed, organized, interpreted data that is meaningful.
- **Knowledge** — information combined with experience and context to guide decisions.

### 1.2 Data Structures and File Formats

| Category | Description | Examples |
|---|---|---|
| **Structured** | Fits a strict schema with rows/columns | RDBMS tables, CSV, Excel |
| **Semi-structured** | Has tags/markers but no fixed schema | JSON, XML, YAML, logs |
| **Unstructured** | No predefined structure | Images, audio, video, free-text docs, emails |

**Common file formats:** CSV, TSV, JSON, XML, XLS/XLSX, Parquet, Avro, ORC, PDF.

### 1.3 What Is a Database?
A **database** is an organized collection of data stored electronically, designed for easy access, management, and updating.

A **DBMS (Database Management System)** is the software used to create and manage databases. An **RDBMS** is a DBMS based on the **relational model**.

### 1.4 Relational vs Non-Relational Databases

| Aspect | **Relational (SQL)** | **Non-Relational (NoSQL)** |
|---|---|---|
| Structure | Tables (rows + columns) | Documents, key-value, column-family, graph |
| Schema | Rigid, predefined | Flexible, schema-less or dynamic |
| Scaling | Vertical mainly | Horizontal (distributed) |
| Best for | Complex queries, ACID transactions | Large volume, semi/unstructured, fast reads |
| Language | SQL | Varies (query APIs) |
| Examples | MySQL, PostgreSQL, Db2, Oracle, SQL Server | MongoDB, Cassandra, Redis, Neo4j |

### 1.5 Types of NoSQL (brief, for context)

| Type | Example |
|---|---|
| **Document** | MongoDB, CouchDB |
| **Key-value** | Redis, DynamoDB |
| **Column-family** | Cassandra, HBase |
| **Graph** | Neo4j, JanusGraph |

### 1.6 Information Model vs Data Model

- **Information model** — high-level, abstract description of the business concepts and their relationships (what data means, independent of any DB).
- **Data model** — concrete description of how data will actually be stored (tables, columns, types).

**Three levels of data model:**
1. **Conceptual** — high-level, business entities (customers, orders).
2. **Logical** — detailed attributes, keys, relationships (independent of DBMS).
3. **Physical** — actual DBMS-specific implementation (data types, indexes, storage).

### 1.7 The Relational Model (Edgar Codd, 1970)
- Data organized into **relations (tables)**.
- Each relation has **attributes (columns)** and **tuples (rows)**.
- Relations link to each other via **keys**.
- **Every intersection of row and column holds a single atomic value.**
- **No duplicate rows** (enforced via primary key).
- **Order of rows and columns doesn't matter** logically.

### 1.8 Core Relational Terminology

| Formal term | Common term |
|---|---|
| **Relation** | Table |
| **Tuple** | Row / record |
| **Attribute** | Column / field |
| **Domain** | Set of allowed values for a column |
| **Cardinality** | Number of rows |
| **Degree** | Number of columns |
| **Schema** | Structure / definition of a table or DB |
| **Instance** | The actual data currently in the relation |

### 1.9 Database Deployment Architectures

| Architecture | Description |
|---|---|
| **Single-tier** | DB and apps on same machine (rare today) |
| **Two-tier (client-server)** | Client app connects directly to DB server |
| **Three-tier** | Client → Application/Web server → DB server (most common web architecture) |
| **n-tier / multi-tier** | Additional layers (caching, API gateways, microservices) |
| **On-premises** | Hosted in the company's own data center |
| **Cloud** | Hosted by a cloud provider (IaaS, PaaS, SaaS, DBaaS) |
| **Hybrid** | Mix of on-prem and cloud |

### 1.10 Cloud Database Benefits
- Scalability on demand.
- Lower up-front cost (pay-as-you-go).
- High availability & built-in backups.
- Managed patching, upgrades, security.
- Global reach.

### 1.11 Typical Database Users

| Role | What they do |
|---|---|
| **Database user / end user** | Uses the app that reads/writes data |
| **Application developer** | Writes the app and its SQL |
| **DBA (Database Administrator)** | Installs, configures, secures, backs up, tunes the DB |
| **Data engineer** | Builds pipelines feeding the DB / warehouse |
| **Data analyst / scientist** | Queries the DB to produce insights |
| **Data architect** | Designs the overall DB schemas and data platform |

### 1.12 Popular RDBMS Products

| Product | Vendor | Notes |
|---|---|---|
| **IBM Db2** | IBM | Enterprise-grade, scales to large workloads, cloud & on-prem |
| **MySQL** | Oracle | Open-source, ubiquitous on the web, fast, easy |
| **PostgreSQL** | PostgreSQL Global Dev Group | Open-source, highly extensible, strong SQL compliance |
| **Oracle Database** | Oracle | Enterprise leader; advanced features |
| **Microsoft SQL Server** | Microsoft | Common in Windows/.NET ecosystems |
| **MariaDB** | MariaDB Foundation | MySQL fork, open-source |
| **SQLite** | Open-source | Embedded, file-based, zero-config |

---

## 📘 MODULE 2 — Using Relational Databases

### 2.1 SQL — Structured Query Language
- The standard language for interacting with relational databases.
- Pronounced "sequel" or "S-Q-L."
- Declarative: you say **what** data you want, not **how** to get it.
- **ANSI/ISO standard** — each RDBMS implements most of it plus extensions.

### 2.2 SQL Statement Categories

| Category | Stands For | Purpose | Examples |
|---|---|---|---|
| **DDL** | Data Definition Language | Define & change DB structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DML** | Data Manipulation Language | Read & modify data | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DCL** | Data Control Language | Permissions | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | Manage transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

💡 **Trap:** some textbooks list `SELECT` under a separate **DQL** (Data Query Language) category — both answers appear on exams.

### 2.3 Common Data Types

| Category | Examples |
|---|---|
| **Numeric** | `INT`, `SMALLINT`, `BIGINT`, `DECIMAL(p,s)`, `NUMERIC`, `FLOAT`, `REAL`, `DOUBLE` |
| **Character** | `CHAR(n)` (fixed length), `VARCHAR(n)` (variable length), `TEXT` |
| **Date/Time** | `DATE`, `TIME`, `TIMESTAMP`, `DATETIME`, `INTERVAL` |
| **Boolean** | `BOOLEAN` (PostgreSQL, Db2) — MySQL uses `TINYINT(1)` |
| **Binary** | `BLOB`, `BINARY`, `VARBINARY`, `BYTEA` (PostgreSQL) |
| **Special** | `JSON`, `XML`, `UUID`, `ARRAY`, `ENUM` (support varies by DB) |

### 2.4 Creating, Modifying, and Managing Tables (DDL)

```sql
-- Create
CREATE TABLE employees (
    id          INT PRIMARY KEY,
    name        VARCHAR(50) NOT NULL,
    email       VARCHAR(100) UNIQUE,
    salary      DECIMAL(10,2) CHECK (salary >= 0),
    hire_date   DATE DEFAULT CURRENT_DATE,
    dept_id     INT,
    FOREIGN KEY (dept_id) REFERENCES departments(id)
);

-- Alter (add, drop, modify)
ALTER TABLE employees ADD COLUMN phone VARCHAR(15);
ALTER TABLE employees DROP COLUMN phone;
ALTER TABLE employees RENAME COLUMN name TO full_name;

-- Drop
DROP TABLE employees;

-- Truncate (remove all rows, keep structure)
TRUNCATE TABLE employees;
```

### 2.5 Data Movement Utilities
Used to move data between files and tables, or between databases.

| Utility / Command | Purpose |
|---|---|
| **IMPORT** | Load data from CSV/text into a table |
| **EXPORT** | Write table rows out to a file |
| **LOAD** | Bulk-load large volumes (faster than INSERT) |
| **BACKUP** | Create a backup of a DB or table |
| **RESTORE** | Reload from a backup |
| **COPY** (PostgreSQL) | Bulk copy to/from files |
| **mysqlimport / LOAD DATA INFILE** (MySQL) | Bulk load |

Bulk load is always preferred over row-by-row `INSERT` for large datasets — faster, less logging.

### 2.6 Schemas
A **schema** is a logical container that groups related DB objects (tables, views, sequences, indexes, procedures) under a name.

```sql
CREATE SCHEMA hr;
CREATE TABLE hr.employees (...);
SELECT * FROM hr.employees;
```
- Helps organize objects (e.g., `sales`, `hr`, `finance` schemas).
- Access-control unit — you can grant privileges at schema level.
- **Different from a "schema" in the sense of table definition** — context matters on the exam.

### 2.7 Keys

| Key | Definition |
|---|---|
| **Super key** | Any set of columns that uniquely identifies each row |
| **Candidate key** | Minimal super key (no redundant column) |
| **Primary key (PK)** | The chosen candidate key. NOT NULL and UNIQUE. One per table. |
| **Alternate key** | A candidate key that wasn't chosen as PK |
| **Foreign key (FK)** | Column(s) that reference the PK of another table; enforces referential integrity |
| **Composite key** | A key made of 2+ columns |
| **Surrogate key** | System-generated, meaningless number used as PK (e.g., auto-increment ID) |
| **Natural key** | Real-world business identifier used as PK (e.g., SSN, ISBN) |

### 2.8 Constraints (Relational Model)
Rules enforced by the RDBMS to protect data integrity.

| Constraint | What it enforces |
|---|---|
| **Entity integrity** | PK must exist and be unique & NOT NULL |
| **Referential integrity** | FK must match an existing PK or be NULL |
| **Domain constraint** | Values must belong to the allowed domain (data type + CHECK) |
| **NOT NULL** | Value required |
| **UNIQUE** | No duplicates in the column |
| **CHECK (expr)** | Value must satisfy a custom condition |
| **DEFAULT val** | Used if no value provided |
| **PRIMARY KEY** | Combination of NOT NULL and UNIQUE |
| **FOREIGN KEY** | Reference to another table's PK |

**FK actions on parent change:**
- `ON DELETE CASCADE` — delete children with the parent.
- `ON DELETE SET NULL` — set child FK to NULL.
- `ON DELETE RESTRICT / NO ACTION` — block the delete if children exist.
- Similar `ON UPDATE ...` variants.

### 2.9 Indexes
An **index** is a separate data structure (usually a B-tree) that speeds up lookups on specific columns at the cost of extra storage and slower writes.

```sql
CREATE INDEX idx_emp_name ON employees(name);
CREATE UNIQUE INDEX idx_email ON employees(email);
DROP INDEX idx_emp_name;     -- PostgreSQL
```
- Index columns used in `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`.
- Don't over-index — each index adds overhead for INSERT/UPDATE/DELETE.
- **Primary keys and unique constraints automatically create indexes.**

### 2.10 Normalization
The process of organizing data to **eliminate redundancy** and **improve data integrity**. Accomplished by applying **normal forms** in sequence.

#### First Normal Form (1NF)
- Each column contains **atomic** (single, indivisible) values.
- Each row is unique (has a PK).
- No repeating groups or arrays in a column.

**Violation example:** phone = "555-1111, 555-2222" → split into rows or a separate table.

#### Second Normal Form (2NF)
- Already in 1NF.
- **Every non-key attribute depends on the entire primary key** (no partial dependency).
- Relevant only when PK is composite.

**Violation example:** Table `OrderItem(order_id, product_id, product_name, qty)` — `product_name` depends only on `product_id`, not the full PK. Move it to a `Product` table.

#### Third Normal Form (3NF)
- Already in 2NF.
- **No transitive dependencies** — non-key attributes must depend only on the PK, not on other non-key attributes.

**Violation example:** `Employee(id, name, dept_id, dept_name)` — `dept_name` depends on `dept_id`, not directly on `id`. Move `dept_name` to a `Department` table.

#### Higher Normal Forms (overview)
- **BCNF (Boyce-Codd Normal Form)** — stricter version of 3NF; every determinant is a candidate key.
- **4NF** — removes multi-valued dependencies.
- **5NF** — removes join dependencies.

Most practical systems normalize up to **3NF** or **BCNF**.

#### Benefits of Normalization
- Less redundancy → less storage.
- Easier updates (change once).
- Fewer data anomalies (insert, update, delete anomalies).
- Better data integrity.

#### Downsides / Denormalization
- More joins → slower queries.
- Data warehouses often **denormalize** (star schema) for analytical speed.

### 2.11 Anomalies (What Normalization Prevents)

| Anomaly | Description |
|---|---|
| **Update anomaly** | Changing one value requires updates in many rows |
| **Insert anomaly** | Can't add a new piece of info because other data is missing |
| **Delete anomaly** | Removing a row accidentally removes other important info |

---

## 📘 MODULE 3 — MySQL and PostgreSQL

### 3.1 MySQL Essentials
- **Open-source**, widely used for web apps (LAMP/MEAN stacks).
- Default port: **3306**.
- Interfaces: `mysql` CLI, MySQL Workbench (GUI), phpMyAdmin (web).
- Storage engines: **InnoDB** (default, ACID, row-level locking), **MyISAM** (older, no transactions).

**Basic workflow:**
```bash
# Connect
mysql -u root -p

# Inside the CLI
SHOW DATABASES;
CREATE DATABASE mydb;
USE mydb;
SHOW TABLES;
DESCRIBE employees;
```

**Import from CSV:**
```sql
LOAD DATA LOCAL INFILE '/path/to/data.csv'
INTO TABLE employees
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

**Or from the shell:**
```bash
mysqlimport --local -u root -p mydb data.csv
```

### 3.2 PostgreSQL Essentials
- **Open-source**, highly standards-compliant, extensible (custom types, functions, languages).
- Default port: **5432**.
- Interfaces: `psql` CLI, **pgAdmin** (GUI), DBeaver.
- Supports advanced types: JSONB, arrays, ranges, geospatial (PostGIS), full-text search.

**Basic workflow:**
```bash
psql -U postgres -h localhost

# Inside psql
\l               # list databases
\c mydb          # connect to a database
\dt              # list tables
\d employees     # describe a table
\q               # quit
```

**Import from CSV:**
```sql
COPY employees(id, name, email, salary)
FROM '/path/to/data.csv'
DELIMITER ','
CSV HEADER;
```

### 3.3 MySQL vs PostgreSQL — Quick Compare

| Aspect | MySQL | PostgreSQL |
|---|---|---|
| Standards compliance | Moderate | High |
| Extensibility | Limited | Strong (custom types, procedures) |
| JSON | Yes (weaker) | JSONB (stronger) |
| Replication | Built-in, mature | Built-in, very flexible |
| Licensing | GPL (Oracle also sells commercial) | PostgreSQL License (permissive) |
| Default port | 3306 | 5432 |
| Typical use | Web apps, simple OLTP | Complex apps, analytics, GIS |

### 3.4 IBM Db2 Essentials (context)
- Enterprise RDBMS by IBM. Runs on mainframe (z/OS), Linux, Unix, Windows, and cloud.
- Default port: **50000**.
- Interfaces: `db2` CLI, Db2 Data Management Console, dbeaver.
- Strong in: large-scale OLTP, data warehouse (Db2 Warehouse with BLU columnar), HA/DR.
- Features: `CREATE TABLE`, standard SQL, plus MQTs, compression, federation.

**Typical CLI:**
```bash
db2 connect to mydb user db2user using password
db2 "CREATE TABLE emp (id INT PRIMARY KEY, name VARCHAR(50))"
db2 "SELECT * FROM emp"
db2 terminate
```

### 3.5 Loading Data (Comparison)

| Tool | Purpose |
|---|---|
| **MySQL `LOAD DATA INFILE`** | Bulk load from file |
| **MySQL `mysqlimport`** | Shell wrapper for LOAD DATA |
| **PostgreSQL `COPY`** | Bulk load/unload to file |
| **PostgreSQL `\copy` in psql** | Client-side COPY |
| **Db2 `IMPORT`, `LOAD`, `INGEST`** | Three-tier loading utilities |

---

## 📘 MODULE 4 — Database Design and ERDs

### 4.1 The Database Design Process
1. **Gather requirements** — interview users, understand processes.
2. **Conceptual design** — ER diagram with entities and relationships (business level).
3. **Logical design** — tables, columns, keys, normalized to 3NF.
4. **Physical design** — data types, indexes, storage parameters, chosen DBMS.
5. **Implementation** — CREATE TABLE DDL, load data.
6. **Testing & tuning** — verify integrity, optimize queries.

### 4.2 Entity-Relationship (ER) Diagram

An **ERD** is a visual representation of entities and how they relate.

**Building blocks:**

| Element | Symbol (Chen notation) | Meaning |
|---|---|---|
| **Entity** | Rectangle | Thing/person/concept we store data about (becomes a table) |
| **Attribute** | Oval | Property of an entity (becomes a column) |
| **Relationship** | Diamond | Association between entities |
| **Primary key attribute** | Underlined oval | The unique identifier |
| **Weak entity** | Double rectangle | Depends on another entity for identity |
| **Multi-valued attribute** | Double oval | Has many values (phones) |
| **Derived attribute** | Dashed oval | Computed (age from birthdate) |

**Crow's foot notation** (more common in modern tools) uses lines with "feet" to show cardinality:
- Straight line with a single bar: one.
- Crow's foot (three lines): many.
- Circle: zero / optional.

### 4.3 Cardinality & Participation

**Cardinality (how many?):**

| Type | Meaning |
|---|---|
| **1:1** | One-to-one |
| **1:N** | One-to-many (most common) |
| **M:N** | Many-to-many (needs a junction table) |

**Participation:**
- **Total** — every entity must participate (e.g., every Order must have a Customer).
- **Partial** — participation is optional (e.g., a Customer may or may not have Orders).

### 4.4 Translating an ERD to Tables

**Rules of thumb:**
1. Each entity → a table. Its attributes → columns. Its identifier → PK.
2. **1:N relationship** → put the FK on the "many" side.
3. **M:N relationship** → create a **junction (associative) table** with FKs to both sides.
4. **1:1 relationship** → FK on either side (usually the optional side).
5. **Weak entity** → PK is composite (parent PK + local discriminator).

**Example:** Students (N) enroll in (M) Courses.
```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name       VARCHAR(100)
);

CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    title     VARCHAR(100)
);

-- Junction table for the M:N relationship
CREATE TABLE enrollments (
    student_id INT,
    course_id  INT,
    enrolled_on DATE,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id)  REFERENCES courses(course_id)
);
```

### 4.5 Views
A **view** is a virtual table defined by a saved SELECT query.

```sql
CREATE VIEW employee_summary AS
SELECT e.id, e.name, d.name AS department, e.salary
FROM employees e
JOIN departments d ON e.dept_id = d.id;

SELECT * FROM employee_summary;
```

**Benefits:**
- **Security** — hide columns/rows; grant access to the view, not the base tables.
- **Simplicity** — reuse complex joins as one object.
- **Consistency** — centralize business logic.

**Types:**
- **Standard view** — computed each time queried.
- **Materialized view** — precomputed, stored on disk; needs refresh.

### 4.6 Typical Final Project Walk-Through

**Scenario:** design a simple sales database.

**Step 1 — Identify entities:**
- Customer, Product, Order, OrderItem.

**Step 2 — Sketch ERD:**
- Customer (1) — has — (N) Orders
- Order (1) — contains — (N) OrderItems
- Product (1) — appears in — (N) OrderItems

**Step 3 — Normalize to 3NF and write DDL:**
```sql
CREATE TABLE customers (
    customer_id   INT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(100) UNIQUE,
    city          VARCHAR(50)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    price      DECIMAL(10,2) CHECK (price >= 0)
);

CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date  DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT CHECK (quantity > 0),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id)   REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

**Step 4 — Load data** using `LOAD DATA INFILE` (MySQL) / `COPY` (PostgreSQL) / `IMPORT` (Db2).

**Step 5 — Create a useful view:**
```sql
CREATE VIEW order_totals AS
SELECT o.order_id, c.name AS customer,
       SUM(oi.quantity * p.price) AS total
FROM orders o
JOIN customers   c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id   = oi.order_id
JOIN products    p ON oi.product_id = p.product_id
GROUP BY o.order_id, c.name;
```

**Step 6 — Verify:** run a few SELECTs to confirm integrity and correct values.

---

## 🎯 Quick Exam Cheat Sheet

**Definitions to lock in:**
- **Database** = organized collection of data. **DBMS** = software to manage it. **RDBMS** = relational DBMS.
- **Relational model (Codd):** data in tables, atomic values, unique rows, linked by keys.
- **Structured** = fits schema (tables). **Semi-structured** = JSON/XML. **Unstructured** = text/images/video.
- **Three data models:** conceptual → logical → physical.
- **Schema** has two meanings — the structure of a table, or a namespace containing objects.

**Keys:**
- PK = NOT NULL + UNIQUE + one per table.
- FK references another table's PK; enforces referential integrity.
- Composite key = multi-column.
- Surrogate key = system-generated int.

**Constraints:**
- Entity integrity (PK not null/unique), referential integrity (FK matches or null), domain (value belongs to type), plus NOT NULL / UNIQUE / CHECK / DEFAULT.

**Normal forms (memorize):**
- **1NF** — atomic values, no repeating groups.
- **2NF** — no partial dependency on a composite PK.
- **3NF** — no transitive dependency (non-key depends on non-key).

**ER modeling:**
- Entity → table. Attribute → column. Relationship → FK or junction table.
- 1:N → FK on the many side. M:N → junction table.
- Weak entity → PK includes parent PK.

**SQL categories:**
- DDL (structure), DML (data), DCL (permissions), TCL (transactions). Sometimes DQL for SELECT.

**Frequent exam traps:**
- `CHAR(n)` pads to length `n`; `VARCHAR(n)` stores only what's needed (up to `n`).
- `TRUNCATE` is **DDL** (fast, minimal logging) — `DELETE` is **DML** (can rollback, filters by WHERE).
- A primary key automatically creates a **unique index**.
- You can't insert a child FK value that doesn't exist in the parent's PK.
- **Cardinality** means two different things in ER vs SQL — ER = relationship type (1:N, M:N), SQL = number of rows.
- **Indexes speed reads but slow writes**; don't over-index.
- A **view** is not stored data; a **materialized view** is.
- 3NF removes **transitive** dependency; 2NF removes **partial** dependency.
- Schemas vs databases vs catalogs — vocabulary varies by vendor.
- Default ports: **MySQL 3306, PostgreSQL 5432, Db2 50000**.
- "Relational" refers to Codd's model — **not** the relationships between tables (common misconception).

---

## ✍️ Practice Problems

1. Is JSON structured, semi-structured, or unstructured data?
2. What are the three levels of a data model?
3. List the four properties enforced by a primary key.
4. A `Student(student_id, name, course_id, course_title)` table violates which normal form, and how do you fix it?
5. Draw the ERD (in text) for: Authors (N) write (M) Books. Then translate to tables.
6. Which SQL category does `CREATE TABLE` belong to?
7. What's the difference between `DELETE` and `TRUNCATE`?
8. Can a foreign key be NULL? Why might it be?
9. In PostgreSQL, which command is fastest for loading a 10 M-row CSV?
10. An `Employee(emp_id, name, dept_id, dept_name)` table. Which normal form does it violate?

**Answers:**

1. **Semi-structured.** JSON has tags/keys but no rigid schema.
2. **Conceptual, logical, physical.**
3. **NOT NULL, UNIQUE, only one per table, (implicitly) automatically indexed.**
4. **2NF violation** (if PK is `(student_id, course_id)`, `course_title` depends only on `course_id`). Fix: move `course_id, course_title` into a separate `Courses` table and keep only `course_id` (FK) in the enrollment.
5. ```
   Authors ── write ── Books
        1           N          M          1
   Tables:
   authors(author_id PK, name)
   books(book_id PK, title)
   book_authors(author_id FK, book_id FK, PRIMARY KEY(author_id, book_id))  -- junction
   ```
6. **DDL** (Data Definition Language).
7. `DELETE` is **DML** — removes matching rows (WHERE clause), can be rolled back within a transaction, fires triggers, logs each row. `TRUNCATE` is **DDL** — empties the whole table fast, minimal logging, resets identity/sequence in some systems, usually can't roll back.
8. **Yes, a FK can be NULL.** NULL means "no related parent row" (e.g., a new employee not yet assigned to a department). Referential integrity is only checked when the FK is not null.
9. **`COPY ... FROM ...`** (server-side bulk load). `\copy` is the client-side variant. Both are far faster than row-by-row `INSERT`.
10. **3NF violation** — transitive dependency: `dept_name` depends on `dept_id`, not on `emp_id`. Fix: move `dept_id, dept_name` into a `departments` table; keep only `dept_id` (FK) in `employees`.

---

## 🧠 Memorization Aids

**Three data models — "CLP":**
- **C**onceptual → **L**ogical → **P**hysical.

**Normal forms — "1 Atomic, 2 Partial, 3 Transitive":**
- **1NF** = Atomic values.
- **2NF** = No Partial dependency.
- **3NF** = No Transitive dependency.

**ER cardinalities couplet:**
> *One-to-many: FK on the many.*
> *Many-to-many: junction takes sway.*

**SQL categories — "DDMT + maybe Q":**
- **D**DL, **D**ML, **D**CL, **T**CL — optionally DQL for SELECT.

**Keys quick map:**
- **P**rimary — you; **F**oreign — their; **C**omposite — combined; **S**urrogate — synthetic.

---

Good luck! The surest way to cement this material is to open a free MySQL or PostgreSQL instance, draw an ERD for any small real-world situation (library, school, store), translate it to DDL, normalize to 3NF, load some rows, and create a view. Once you've done that end-to-end once, every question in this course becomes concrete.
