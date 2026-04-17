# SQL: A Practical Introduction for Querying Databases (IBM) — Complete Exam Prep

Covers every concept across the course: basic SQL, relational DB concepts, intermediate SQL (filtering, sorting, grouping, functions, sub-queries, multi-table queries), and advanced topics (views, transactions, stored procedures, JOINs). Practice every query hands-on.

---

## 📘 MODULE 1 — Getting Started with SQL

### 1.1 Key Terminology

| Term | Definition |
|---|---|
| **Data** | Raw facts (numbers, text, dates). |
| **Database** | Organized collection of data stored electronically. |
| **DBMS** | Database Management System — software that manages databases (MySQL, PostgreSQL, Db2, Oracle, SQL Server). |
| **RDBMS** | Relational DBMS — data stored in **tables** with rows & columns, linked by relationships. |
| **SQL** | Structured Query Language — standard language to communicate with relational databases. |
| **Table** | A collection of related data in rows and columns. |
| **Row (record/tuple)** | A single entry in a table. |
| **Column (field/attribute)** | A named property; same type of data for all rows. |
| **Schema** | The structure/design of a database (tables, columns, types, relationships). |

### 1.2 Popular RDBMS Products
MySQL, PostgreSQL, **IBM Db2**, Oracle Database, Microsoft SQL Server, SQLite, MariaDB.  
SQL is a **standard**, but each RDBMS has minor dialect differences.

### 1.3 SQL Statement Categories

| Category | Stands For | Examples |
|---|---|---|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** | Data Manipulation Language | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **DCL** | Data Control Language | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

💡 **DDL defines structure; DML manipulates data inside that structure.**

### 1.4 CRUD Operations (map to SQL)
| Operation | SQL Statement |
|---|---|
| **C**reate | `INSERT` |
| **R**ead | `SELECT` |
| **U**pdate | `UPDATE` |
| **D**elete | `DELETE` |

### 1.5 The SELECT Statement
Retrieves data from one or more tables.

```sql
SELECT column1, column2 FROM table_name;
SELECT * FROM employees;                          -- all columns
SELECT DISTINCT country FROM customers;           -- unique values
SELECT * FROM employees LIMIT 5;                  -- first 5 rows
SELECT COUNT(*) FROM employees;                   -- total row count
```

### 1.6 The WHERE Clause
Filters rows based on a condition.

```sql
SELECT * FROM employees WHERE salary > 50000;
SELECT * FROM employees WHERE department = 'Sales';
SELECT * FROM employees WHERE hire_date >= '2020-01-01';
```

**Comparison operators:** `=`, `<>` or `!=`, `<`, `>`, `<=`, `>=`.
**Logical operators:** `AND`, `OR`, `NOT`.

```sql
SELECT * FROM employees
WHERE department = 'Sales' AND salary > 50000;
```

### 1.7 INSERT — Adding Rows
```sql
-- Single row
INSERT INTO employees (id, name, salary)
VALUES (1, 'Alice', 60000);

-- Multiple rows
INSERT INTO employees (id, name, salary)
VALUES
  (2, 'Bob', 55000),
  (3, 'Carol', 70000);
```

### 1.8 UPDATE — Modifying Rows
```sql
UPDATE employees
SET salary = 65000
WHERE id = 1;
```
⚠️ **Always include a WHERE clause** or you'll update every row.

### 1.9 DELETE — Removing Rows
```sql
DELETE FROM employees WHERE id = 1;
DELETE FROM employees;    -- removes ALL rows (table remains)
```
⚠️ **Always include WHERE** unless you really want to empty the table.

---

## 📘 MODULE 2 — Relational Databases and Tables

### 2.1 Relational Model Basics
- Data organized into **tables (relations)**.
- Each **row** = a record/entity.
- Each **column** = an attribute.
- Tables relate to each other via **keys**.

### 2.2 Keys
| Key | Meaning |
|---|---|
| **Primary Key (PK)** | Column(s) that uniquely identify each row. Cannot be NULL. One per table. |
| **Foreign Key (FK)** | Column in one table that references the PK of another table. Enforces referential integrity. |
| **Composite Key** | PK made of multiple columns. |
| **Candidate Key** | A column that *could* serve as PK. |
| **Unique Key** | Ensures unique values, but allows NULL. |

**Example relationship:**
```
employees (id PK, name, dept_id FK → departments.id)
departments (id PK, name)
```

### 2.3 Entity-Relationship (ER) Basics
- **Entity** → becomes a **table**.
- **Attribute** → becomes a **column**.
- **Relationship** → captured via **foreign keys**.

Relationships can be **one-to-one**, **one-to-many** (most common), or **many-to-many** (implemented via a junction table).

### 2.4 Common Data Types

| Category | Examples |
|---|---|
| Numeric | `INT`, `INTEGER`, `SMALLINT`, `BIGINT`, `DECIMAL(p,s)`, `NUMERIC`, `FLOAT`, `REAL` |
| Character | `CHAR(n)` (fixed length), `VARCHAR(n)` (variable length), `TEXT` |
| Date/Time | `DATE`, `TIME`, `TIMESTAMP`, `DATETIME` |
| Boolean | `BOOLEAN` |
| Binary | `BLOB`, `BINARY` |

### 2.5 CREATE TABLE
```sql
CREATE TABLE employees (
    id         INT PRIMARY KEY,
    name       VARCHAR(50) NOT NULL,
    email      VARCHAR(100) UNIQUE,
    salary     DECIMAL(10,2),
    hire_date  DATE DEFAULT CURRENT_DATE,
    dept_id    INT,
    FOREIGN KEY (dept_id) REFERENCES departments(id)
);
```

### 2.6 Column Constraints
| Constraint | Purpose |
|---|---|
| `NOT NULL` | Value required |
| `UNIQUE` | No duplicates allowed |
| `PRIMARY KEY` | Unique + NOT NULL |
| `FOREIGN KEY` | Reference to another table's PK |
| `DEFAULT val` | Default value if none supplied |
| `CHECK (expr)` | Value must satisfy condition |

### 2.7 ALTER TABLE
Modify an existing table.

```sql
ALTER TABLE employees ADD COLUMN phone VARCHAR(15);
ALTER TABLE employees DROP COLUMN phone;
ALTER TABLE employees ALTER COLUMN salary SET DATA TYPE DECIMAL(12,2);
ALTER TABLE employees RENAME COLUMN name TO full_name;
```
Syntax varies slightly across databases.

### 2.8 DROP vs TRUNCATE vs DELETE
| Command | Effect |
|---|---|
| `DELETE FROM t WHERE ...` | Removes specific rows (DML, logged, slower, can rollback). |
| `TRUNCATE TABLE t` | Removes **all** rows, keeps structure (DDL, fast, usually can't rollback). |
| `DROP TABLE t` | Deletes entire table + its structure. |

### 2.9 NULL Values
- Represents **missing/unknown** data — **not zero, not empty string**.
- Compare using `IS NULL` or `IS NOT NULL`, **not** `= NULL`.

```sql
SELECT * FROM employees WHERE manager_id IS NULL;
```

---

## 📘 MODULE 3 — Intermediate SQL

### 3.1 String Patterns — LIKE
Use `%` (any sequence of chars) and `_` (any single char).

```sql
SELECT * FROM employees WHERE name LIKE 'A%';       -- starts with A
SELECT * FROM employees WHERE name LIKE '%son';     -- ends with 'son'
SELECT * FROM employees WHERE name LIKE '%an%';     -- contains 'an'
SELECT * FROM employees WHERE name LIKE '_lice';    -- e.g., 'Alice'
```

### 3.2 Ranges — BETWEEN
`BETWEEN` is **inclusive** on both ends.

```sql
SELECT * FROM employees WHERE salary BETWEEN 50000 AND 80000;
-- Equivalent to: salary >= 50000 AND salary <= 80000
```

### 3.3 Sets — IN
```sql
SELECT * FROM employees WHERE dept_id IN (1, 2, 3);
SELECT * FROM employees WHERE country NOT IN ('USA', 'UK');
```

### 3.4 Sorting — ORDER BY
```sql
SELECT * FROM employees ORDER BY salary;                 -- ascending (default)
SELECT * FROM employees ORDER BY salary DESC;            -- descending
SELECT * FROM employees ORDER BY dept_id ASC, salary DESC; -- multi-column
```

### 3.5 Grouping — GROUP BY and HAVING
Aggregate data into groups.

```sql
SELECT dept_id, COUNT(*) AS num_employees
FROM employees
GROUP BY dept_id;

-- HAVING filters AFTER grouping (WHERE filters BEFORE)
SELECT dept_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY dept_id
HAVING AVG(salary) > 60000;
```

💡 **Rule:** any column in SELECT that is **not** inside an aggregate function must appear in `GROUP BY`.

### 3.6 Aggregate Functions

| Function | Purpose |
|---|---|
| `COUNT(col)` | Number of non-NULL values (use `COUNT(*)` for all rows) |
| `SUM(col)` | Total |
| `AVG(col)` | Average |
| `MIN(col)` | Smallest |
| `MAX(col)` | Largest |

```sql
SELECT MIN(salary), MAX(salary), AVG(salary), SUM(salary), COUNT(*)
FROM employees;
```

### 3.7 Scalar & String Functions

**String:**
```sql
SELECT UCASE(name), LCASE(name), LENGTH(name), SUBSTR(name, 1, 3)
FROM employees;
```
- `UCASE` / `UPPER`, `LCASE` / `LOWER`
- `LENGTH(str)`, `SUBSTR(str, start, length)`
- `CONCAT(a, b)` or `||` (in some DBs)
- `TRIM()`, `REPLACE()`

**Numeric:**
- `ROUND(n, d)`, `CEIL(n)`, `FLOOR(n)`, `ABS(n)`, `MOD(a, b)`

**Date/Time:**
```sql
SELECT YEAR(hire_date), MONTH(hire_date), DAY(hire_date)
FROM employees;
```
- `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP`, `NOW()`
- `DATEDIFF()`, `DATEADD()` (syntax varies by DB)

### 3.8 Aliases — AS
Rename columns or tables in the result.

```sql
SELECT name AS employee_name, salary AS pay
FROM employees AS e;
```

### 3.9 Order of SQL Clauses

```sql
SELECT   ...
FROM     ...
WHERE    ...              -- filter rows
GROUP BY ...              -- grouping
HAVING   ...              -- filter groups
ORDER BY ...              -- sort result
LIMIT    n;               -- limit rows returned
```

**Logical execution order** (important!):
`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

This is why an alias defined in SELECT generally can't be used in WHERE, but can be used in ORDER BY.

### 3.10 Sub-Queries (Nested Queries)
A query inside another query.

```sql
-- Employees earning more than the company average
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Sub-query in FROM (derived table)
SELECT dept_id, avg_salary
FROM (SELECT dept_id, AVG(salary) AS avg_salary
      FROM employees
      GROUP BY dept_id) AS dept_stats
WHERE avg_salary > 60000;

-- Using IN
SELECT * FROM employees
WHERE dept_id IN (SELECT id FROM departments WHERE location = 'NY');
```

### 3.11 Querying Multiple Tables (Implicit Join)
Before explicit JOINs, tables were combined via WHERE:

```sql
SELECT e.name, d.name AS department
FROM employees e, departments d
WHERE e.dept_id = d.id;
```
This is a basic inner join — but **prefer the explicit `JOIN` syntax** (see Module 4).

---

## 📘 MODULE 4 — Advanced SQL (Bonus / Data Engineers)

### 4.1 JOINs
Combine rows from two or more tables based on related columns.

**Types:**

| Join Type | Returns |
|---|---|
| **INNER JOIN** | Only rows that match in both tables |
| **LEFT (OUTER) JOIN** | All rows from left + matches from right (NULL if none) |
| **RIGHT (OUTER) JOIN** | All rows from right + matches from left |
| **FULL (OUTER) JOIN** | All rows from both, matched where possible |
| **CROSS JOIN** | Cartesian product (every row × every row) |
| **SELF JOIN** | Table joined with itself |

**INNER JOIN:**
```sql
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;
```

**LEFT JOIN — keep employees even without a department:**
```sql
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
```

**RIGHT JOIN — keep all departments, even empty ones:**
```sql
SELECT e.name, d.name AS department
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
```

**FULL OUTER JOIN:**
```sql
SELECT e.name, d.name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;
```

**SELF JOIN (e.g., find each employee's manager):**
```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### 4.2 Views
A **view** is a virtual table based on a saved SELECT query. It doesn't store data — it stores the query.

**Benefits:** security (hide columns), simplicity (reuse complex queries), consistency.

```sql
-- Create
CREATE VIEW high_earners AS
SELECT name, salary, dept_id
FROM employees
WHERE salary > 80000;

-- Use like a table
SELECT * FROM high_earners;

-- Modify
CREATE OR REPLACE VIEW high_earners AS
SELECT name, salary FROM employees WHERE salary > 100000;

-- Remove
DROP VIEW high_earners;
```

### 4.3 Transactions and ACID
A **transaction** is a unit of work that must succeed or fail as a whole.

**ACID properties:**
- **Atomicity** — All operations succeed, or none do.
- **Consistency** — The DB goes from one valid state to another.
- **Isolation** — Concurrent transactions don't interfere.
- **Durability** — Once committed, changes persist even after crashes.

```sql
BEGIN;                        -- or START TRANSACTION
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;                       -- save changes
-- or
ROLLBACK;                     -- undo
```

**Savepoints** (partial rollback):
```sql
SAVEPOINT sp1;
-- some statements
ROLLBACK TO sp1;
```

### 4.4 Stored Procedures
A named, precompiled block of SQL (and procedural logic) stored in the database for reuse.

**Benefits:** performance (precompiled), security, code reuse, encapsulation.

```sql
-- Simplified syntax (varies by DBMS)
CREATE PROCEDURE GiveRaise(IN emp_id INT, IN percent DECIMAL(5,2))
BEGIN
    UPDATE employees
    SET salary = salary * (1 + percent/100)
    WHERE id = emp_id;
END;

-- Call
CALL GiveRaise(1, 10);

-- Remove
DROP PROCEDURE GiveRaise;
```

### 4.5 Set Operators
Combine results of multiple SELECTs.

| Operator | Returns |
|---|---|
| `UNION` | Combined rows, duplicates removed |
| `UNION ALL` | Combined rows, duplicates kept |
| `INTERSECT` | Rows common to both |
| `EXCEPT` / `MINUS` | Rows in first but not second |

```sql
SELECT name FROM employees
UNION
SELECT name FROM contractors;
```
⚠️ Both SELECTs must return the same number of columns with compatible types.

---

## 🎯 Quick Exam Cheat Sheet

**Core syntax to memorize:**
```sql
SELECT [DISTINCT] col1, col2
FROM   table
WHERE  condition
GROUP BY col
HAVING aggregate_condition
ORDER BY col [ASC|DESC]
LIMIT n;
```

**Clause execution order:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

**DDL vs DML — remember:**
- **DDL** = structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`)
- **DML** = data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`)

**Frequent exam traps:**
- `WHERE` filters **rows before** grouping; `HAVING` filters **groups after** grouping.
- `COUNT(*)` includes NULLs; `COUNT(col)` ignores NULLs.
- `NULL` comparisons require `IS NULL` / `IS NOT NULL`, never `= NULL`.
- `BETWEEN` is **inclusive** on both ends.
- `DELETE` removes rows; `DROP` removes the table; `TRUNCATE` empties the table.
- String literals use **single quotes** (`'Alice'`), not double.
- `LIKE` patterns: `%` = many chars, `_` = one char.
- Aliases defined in `SELECT` cannot be referenced in `WHERE` (but can in `ORDER BY`).
- Every non-aggregate column in `SELECT` must be in `GROUP BY`.
- `UNION` removes duplicates; `UNION ALL` keeps them and is faster.
- `INNER JOIN` drops unmatched rows; `LEFT JOIN` keeps left-side unmatched rows (fills right with NULL).

---

## ✍️ Practice Problems (try before peeking)

Given two tables:
```
employees(id, name, salary, dept_id, hire_date, manager_id)
departments(id, name, location)
```

1. List names and salaries of employees earning more than 70,000, sorted by salary descending.
2. How many employees are in each department?
3. Find departments with an average salary above 60,000.
4. List all employees whose name starts with 'A' and ends with 'n'.
5. Find employees hired in 2023.
6. Return the name and department name of every employee (only those with a department).
7. Return all departments and the employees in each — including departments with no employees.
8. Find the second-highest salary in the company.
9. List employees earning more than the average salary of their department.
10. Create a view showing `name`, `salary`, and `department_name` for all employees.

**Sample answers:**

```sql
-- 1
SELECT name, salary FROM employees
WHERE salary > 70000
ORDER BY salary DESC;

-- 2
SELECT dept_id, COUNT(*) AS num_emp
FROM employees
GROUP BY dept_id;

-- 3
SELECT dept_id, AVG(salary) AS avg_sal
FROM employees
GROUP BY dept_id
HAVING AVG(salary) > 60000;

-- 4
SELECT * FROM employees
WHERE name LIKE 'A%n';

-- 5
SELECT * FROM employees
WHERE YEAR(hire_date) = 2023;
-- or
WHERE hire_date BETWEEN '2023-01-01' AND '2023-12-31';

-- 6
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- 7
SELECT d.name AS department, e.name AS employee
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id;

-- 8
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- 9 (correlated sub-query)
SELECT e.name, e.salary, e.dept_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary)
    FROM employees
    WHERE dept_id = e.dept_id
);

-- 10
CREATE VIEW employee_overview AS
SELECT e.name, e.salary, d.name AS department_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
```

---

## 🧪 Final Project Tips (Chicago Datasets)
The final project typically involves multiple Chicago city datasets (census, public schools, crime data) loaded as tables. You'll be asked to:

- Count rows, find min/max/average.
- Filter by column values and string patterns (e.g., crimes containing 'MINOR').
- Join the three datasets on `community_area_number` / similar keys.
- Use sub-queries to find extremes (lowest hardship index, highest crime area).
- Use GROUP BY to aggregate by neighborhood or school type.

**Common patterns to practice:**
- Finding the community area with the **highest/lowest** hardship index.
- Listing schools in areas with specific characteristics via join + subquery.
- Counting crimes of a specific type filtered by year or location.

---

Good luck! The best way to retain SQL is to type each query yourself and inspect the result. Don't just read — run.
