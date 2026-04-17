# Relational Database Administration (DBA) — IBM Coursera — Complete Exam Prep

Covers all five modules: DBA fundamentals, database management (backup/security/users), monitoring & optimization, troubleshooting & automation, and the final project (MySQL, PostgreSQL, Db2, SQLite).

---

## 📘 MODULE 1 — Introduction to Database Management

### 1.1 Who is a DBA?
A **Database Administrator (DBA)** is the person responsible for the performance, integrity, security, and availability of a database system.

**Core responsibilities:**
- Installation, configuration, upgrading of DBMS software
- Designing and building databases (schemas, tables)
- Managing users, roles, and privileges
- Backups and disaster recovery
- Monitoring performance & tuning queries
- Troubleshooting errors & connectivity issues
- Automating routine maintenance
- Capacity planning & storage management
- Ensuring data security & compliance

### 1.2 Types of DBAs
| Type | Focus |
|---|---|
| **System DBA** | Installation, configuration, patches, system-level performance |
| **Application DBA** | Supports a specific application's database |
| **Development DBA** | Database design, schemas, queries for developers |
| **Data Warehouse DBA** | Manages analytical databases, ETL pipelines |
| **Cloud DBA** | Manages databases on cloud (AWS RDS, Azure SQL, IBM Cloud) |

### 1.3 Database Management Lifecycle
The DBA lifecycle covers the database from cradle to grave:

1. **Planning** — Requirements, capacity planning.
2. **Design** — Schema, tables, relationships, normalization.
3. **Implementation** — Install DBMS, create database, load data.
4. **Configuration** — Tune memory, storage, networking.
5. **Monitoring** — Track performance, resource usage.
6. **Maintenance** — Backups, patches, upgrades, index rebuilds.
7. **Troubleshooting** — Diagnose and resolve issues.
8. **Decommissioning** — Archive or retire old databases.

### 1.4 Database Objects

| Object | Purpose |
|---|---|
| **Schema** | Namespace/container for related DB objects (tables, views, etc.) |
| **Table** | Stores rows and columns of data |
| **View** | Virtual table based on a saved query |
| **Index** | Speeds up data retrieval on specific columns |
| **Sequence** | Auto-generates unique numeric values |
| **Synonym / Alias** | Alternative name for another object |
| **Stored Procedure** | Named block of SQL stored and reusable |
| **Function** | Reusable routine returning a value |
| **Trigger** | SQL that auto-runs on INSERT/UPDATE/DELETE events |
| **Event** | Scheduled task run by the DB (like cron inside DB) |
| **Constraint** | Rule enforced on column/table data (PK, FK, UNIQUE, CHECK) |

### 1.5 System Objects and Configuration
- **System catalogs / data dictionary** — Metadata tables maintained by the DBMS describing all DB objects.
  - MySQL: `information_schema`, `mysql`, `performance_schema`
  - PostgreSQL: `pg_catalog`, `information_schema`
  - Db2: `SYSCAT`, `SYSIBM`
- **Configuration files** — Define DB server behavior.
  - MySQL: `my.cnf` / `my.ini`
  - PostgreSQL: `postgresql.conf`, `pg_hba.conf`
  - Db2: `db2set`, `DBM CFG`, `DB CFG`
- **Server instances** — A running copy of the DB server. One instance can host multiple databases.

### 1.6 Database Storage Concepts

| Concept | Meaning |
|---|---|
| **Tablespace** | Logical container for storing table/index data on disk |
| **Data file** | Physical file that stores a tablespace's data |
| **Page / Block** | Smallest unit of I/O (typical 4/8/16 KB) |
| **Extent** | Group of contiguous pages allocated together |
| **Buffer pool / cache** | Memory area where pages are read/written to reduce disk I/O |
| **Transaction log / WAL / redo log** | Sequential log of all changes, used for recovery |
| **Undo log / rollback segment** | Holds old values for rollback and MVCC |

### 1.7 Popular RDBMS the DBA Manages
- **MySQL / MariaDB** — Popular open-source; used widely in web apps.
- **PostgreSQL** — Open-source, highly extensible, strong ACID/SQL compliance.
- **IBM Db2** — Enterprise-grade, scales well on large systems.
- **Oracle Database** — Enterprise leader; many advanced features.
- **Microsoft SQL Server** — Common in Windows/.NET stacks.
- **SQLite** — Embedded, file-based DB (mobile apps, tools).

---

## 📘 MODULE 2 — Managing Databases (Backups, Security, Users)

### 2.1 Why Backups Matter
Data loss can come from: hardware failure, human error, software bugs, malware, disasters. Backups are the DBA's **first line of defense**.

**Backup planning decisions:**
- **Frequency** — Daily, hourly, continuous?
- **Retention** — How long to keep each backup?
- **Storage location** — On-site, off-site, cloud (follow 3-2-1 rule: 3 copies, 2 media types, 1 off-site).
- **Recovery objectives:**
  - **RPO (Recovery Point Objective)** — Max acceptable data loss (in time).
  - **RTO (Recovery Time Objective)** — Max acceptable downtime.

### 2.2 Types of Backups

| Type | What it captures | Pros | Cons |
|---|---|---|---|
| **Full** | Entire database | Simple to restore | Slow, large size |
| **Incremental** | Changes since **last backup** (of any type) | Small, fast | Restore needs full + all increments in order |
| **Differential** | Changes since **last full backup** | Faster restore than incremental | Grows over time |
| **Transaction log** | Committed transactions only | Point-in-time recovery | Requires full + log chain |
| **Logical** | SQL dump (re-creatable scripts) | Portable across systems | Slower to restore |
| **Physical** | Raw files/pages | Fast | Tied to same platform |
| **Hot (online)** | Taken while DB is running | No downtime | Needs proper tooling |
| **Cold (offline)** | DB shut down | Simple | Requires downtime |

### 2.3 Backup Tools by DBMS

**MySQL:**
```bash
# Logical backup of one DB
mysqldump -u root -p mydb > mydb_backup.sql

# All databases
mysqldump -u root -p --all-databases > all.sql

# Restore
mysql -u root -p mydb < mydb_backup.sql
```

**PostgreSQL:**
```bash
# Logical
pg_dump -U postgres mydb > mydb.sql
pg_dumpall -U postgres > all.sql

# Restore
psql -U postgres -d mydb -f mydb.sql

# Physical (base backup)
pg_basebackup -U postgres -D /backup/dir -F tar
```

**IBM Db2:**
```bash
db2 BACKUP DATABASE mydb TO /backup/dir
db2 RESTORE DATABASE mydb FROM /backup/dir
```

**SQLite:**
```bash
sqlite3 mydb.db ".backup 'backup.db'"
# or simply copy the .db file when it's not being written
```

### 2.4 Restore and Recovery
- **Restore** = put files/data back from a backup.
- **Recovery** = roll forward transaction logs to a desired point.
- **Point-in-time recovery (PITR)** = restore full backup + replay logs up to a specific time.

### 2.5 Database Security — Layers

1. **Network layer** — Firewalls, TLS/SSL encryption for traffic.
2. **Authentication** — Proves user identity (password, OS, LDAP, Kerberos, certs).
3. **Authorization** — What the user is allowed to do (privileges, roles).
4. **Auditing** — Logs of who did what.
5. **Encryption at rest** — Data files and backups encrypted on disk.
6. **Data masking** — Hide sensitive values in non-prod environments.

### 2.6 User Management

**MySQL:**
```sql
CREATE USER 'alice'@'localhost' IDENTIFIED BY 'strong_password';
ALTER USER 'alice'@'localhost' IDENTIFIED BY 'new_password';   -- reset
DROP USER 'alice'@'localhost';

SHOW GRANTS FOR 'alice'@'localhost';
```

**PostgreSQL:**
```sql
CREATE USER alice WITH PASSWORD 'strong_password';
ALTER USER alice WITH PASSWORD 'new_password';
DROP USER alice;

-- Roles are the general concept; users are roles with LOGIN privilege
CREATE ROLE readers;
GRANT readers TO alice;
```

**Db2:** Uses OS/LDAP users — you grant privileges to existing users.

### 2.7 Privileges and Permissions

**Types of privileges:**
- **System-level** — Create DB, create user, shutdown.
- **Database-level** — Connect, create objects.
- **Object-level** — Read/modify a specific table, view, procedure.

**Common privileges:** `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ALTER`, `INDEX`, `EXECUTE`, `REFERENCES`, `ALL PRIVILEGES`.

**GRANT and REVOKE:**
```sql
-- Give alice read access to a table
GRANT SELECT ON employees TO alice;

-- Multiple privileges on all tables in a schema
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA hr TO alice;

-- Everything on a DB
GRANT ALL PRIVILEGES ON mydb.* TO 'alice'@'localhost';

-- Take it back
REVOKE INSERT ON employees FROM alice;

-- Required after MySQL grant changes (older versions)
FLUSH PRIVILEGES;
```

### 2.8 Roles & Groups
Instead of managing privileges user-by-user, group privileges into a **role** and assign users to it.

```sql
-- PostgreSQL
CREATE ROLE analyst;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analyst;
GRANT analyst TO alice, bob;

-- MySQL 8+
CREATE ROLE 'report_reader';
GRANT SELECT ON reports.* TO 'report_reader';
GRANT 'report_reader' TO 'alice'@'%';
```

### 2.9 Principle of Least Privilege
Grant each user/role **only** the privileges needed for their job. Review regularly.

---

## 📘 MODULE 3 — Monitoring and Optimization

### 3.1 Baselines and Performance Metrics

A **baseline** is a snapshot of normal performance, used to detect abnormal behavior later.

**Key metrics to monitor:**

| Category | Metrics |
|---|---|
| **CPU** | Utilization %, run queue length |
| **Memory** | RAM used, buffer pool/cache hit ratio |
| **Disk** | I/O throughput, IOPS, disk latency, free space |
| **Network** | Bandwidth, packet loss |
| **Connections** | Active, idle, peak, rejected |
| **Query** | Avg execution time, slow query count |
| **Locks** | Wait time, deadlocks |
| **Cache** | Hit ratio (aim for 95%+ on buffer cache) |

### 3.2 Monitoring Tools

**MySQL:**
```sql
SHOW PROCESSLIST;                        -- active connections/queries
SHOW STATUS;                             -- server stats
SHOW VARIABLES;                          -- config values
SHOW ENGINE INNODB STATUS;               -- detailed engine info

SELECT * FROM information_schema.PROCESSLIST;
SELECT * FROM performance_schema.events_statements_summary_by_digest;
```
- Tools: MySQL Workbench, Percona PMM, mysqladmin.

**PostgreSQL:**
```sql
SELECT * FROM pg_stat_activity;          -- current sessions
SELECT * FROM pg_stat_database;          -- per-DB stats
SELECT * FROM pg_stat_user_tables;       -- table-level I/O
SELECT * FROM pg_stat_statements;        -- slow queries (extension)
```
- Tools: pgAdmin, pg_top, pgBadger.

**Db2:**
```sql
SELECT * FROM SYSIBMADM.SNAPDB;
db2top
db2pd -db mydb -applications
```

**OS-level monitoring:**
```bash
top / htop        # CPU, memory, processes
free -m           # memory
df -h             # disk space
iostat            # disk I/O
vmstat            # virtual memory stats
netstat / ss      # connections
```

### 3.3 Database Optimization Techniques

1. **Update statistics** — Keep the optimizer informed of data distribution.
   ```sql
   -- MySQL
   ANALYZE TABLE employees;
   -- PostgreSQL
   ANALYZE employees;
   VACUUM ANALYZE employees;
   -- Db2
   RUNSTATS ON TABLE myschema.employees WITH DISTRIBUTION AND INDEXES ALL;
   ```
2. **Identify slow queries** — Enable the slow query log.
3. **Examine execution plans** with `EXPLAIN`.
4. **Add indexes** on commonly filtered/joined columns.
5. **Rewrite bad queries** (avoid `SELECT *`, avoid functions on indexed columns in WHERE, use proper joins).
6. **Partition large tables** (range, list, hash).
7. **Use connection pooling**.
8. **Tune memory** — buffer pool, sort memory, work memory.
9. **Archive or purge old data**.

### 3.4 Slow Queries

**MySQL slow query log:**
```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;     -- seconds
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';
```

**PostgreSQL:**
```conf
# postgresql.conf
log_min_duration_statement = 1000    # ms
```
Also enable `pg_stat_statements` extension.

**Analyzing a query:**
```sql
EXPLAIN SELECT * FROM employees WHERE dept_id = 5;
EXPLAIN ANALYZE SELECT * FROM employees WHERE dept_id = 5;  -- actually runs it
```
Read the plan top-down, look for: sequential/full table scans, high-cost nodes, missing index usage, large row estimates.

### 3.5 Indexes

An **index** is a data structure (usually B-tree) that speeds up data lookups at the cost of extra storage and slower writes.

**Types of indexes:**

| Type | Purpose |
|---|---|
| **B-tree** | Default; range and equality queries |
| **Hash** | Only equality `=` lookups |
| **Bitmap** | Low-cardinality columns (Oracle, Db2) |
| **Unique** | Enforces uniqueness in values |
| **Composite / multi-column** | Spans multiple columns (order matters) |
| **Partial / filtered** | Only indexes rows matching a condition |
| **Covering** | Includes all columns needed by a query (no table lookup) |
| **Clustered** | Physically orders table rows (one per table) |
| **Non-clustered / secondary** | Separate structure pointing back to rows |
| **Full-text** | Text/keyword search |
| **Spatial** | Geographic data |

**Creating and dropping indexes:**
```sql
CREATE INDEX idx_emp_dept ON employees(dept_id);
CREATE UNIQUE INDEX idx_email ON employees(email);
CREATE INDEX idx_name_dept ON employees(last_name, dept_id);  -- composite
DROP INDEX idx_emp_dept;             -- PostgreSQL
DROP INDEX idx_emp_dept ON employees;  -- MySQL
```

**Index best practices:**
- Index columns used in `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`.
- Don't over-index — each index slows `INSERT`/`UPDATE`/`DELETE` and uses disk.
- For composite indexes: **order matters**; the leading column must be in the query.
- Avoid indexing low-selectivity columns (like boolean gender).
- Rebuild fragmented indexes periodically.

### 3.6 Cache and Buffer Pool Tuning
- **MySQL/InnoDB:** `innodb_buffer_pool_size` — typically 60–80 % of system RAM.
- **PostgreSQL:** `shared_buffers` (~25 %), `effective_cache_size` (~50–75 %), `work_mem`.
- **Db2:** `BUFFERPOOL`.

Hit ratio formula (rough): `1 − (disk reads / logical reads)`. Target 95 %+.

---

## 📘 MODULE 4 — Troubleshooting and Automation

### 4.1 Systematic Troubleshooting Approach
1. **Define the problem** — What's wrong, when did it start, who's affected?
2. **Gather data** — Error messages, logs, timing, changes made recently.
3. **Form a hypothesis** — What could cause this?
4. **Test** — Reproduce if possible; run diagnostic queries.
5. **Resolve** — Apply fix.
6. **Verify** — Confirm the issue is gone.
7. **Document** — For the next time.

### 4.2 Common Problem Categories

**A) Connectivity issues**
- **Is the DB server running?**
  ```bash
  systemctl status mysql
  systemctl status postgresql
  ps -ef | grep mysqld
  ps -ef | grep postgres
  ```
- **Is it listening on the right port?** Default ports: MySQL 3306, PostgreSQL 5432, Db2 50000, MSSQL 1433, Oracle 1521.
  ```bash
  netstat -tuln | grep 3306
  ss -tuln | grep 5432
  ```
- **Can you reach it over the network?**
  ```bash
  ping db-host
  telnet db-host 3306
  nc -zv db-host 5432
  ```
- **Firewall** — Is the port allowed?
- **Bind address** — `bind-address` in `my.cnf`, `listen_addresses` in `postgresql.conf`.
- **Client config** — `pg_hba.conf` in PostgreSQL controls which hosts/users/methods can connect.

**B) Login and authentication issues**
- Wrong username/password.
- User doesn't exist or host is not allowed (`alice@%` vs `alice@localhost`).
- Account locked or password expired.
- Authentication method mismatch (md5 vs trust vs peer).

**C) Configuration issues**
- Check config files (`my.cnf`, `postgresql.conf`, `pg_hba.conf`).
- Verify changes take effect — some need `RELOAD` / restart.
- Check running vs file values:
  ```sql
  SHOW VARIABLES;           -- MySQL
  SHOW ALL;                 -- PostgreSQL
  ```

**D) Instance / service issues**
- Won't start? Check logs:
  - MySQL: `/var/log/mysql/error.log`
  - PostgreSQL: `pg_log/` or `log/postgresql-*.log`
  - Db2: `db2diag.log`
- Disk full (out of space for WAL/redo)?
- Crashed during recovery — may need manual intervention.

**E) Performance issues**
- Long-running queries → `EXPLAIN`, check indexes.
- Locking / blocking → check `pg_stat_activity`, `SHOW ENGINE INNODB STATUS`.
- Runaway memory → check config vs actual use.

**F) Storage issues**
- Disk full: `df -h`
- Table/index bloat: vacuum/rebuild.
- Log files growing: rotate.

### 4.3 Error Logs — Know Where to Look

| DBMS | Default Log Location |
|---|---|
| MySQL | `/var/log/mysql/error.log` |
| PostgreSQL | `$PGDATA/log/` or `/var/log/postgresql/` |
| Db2 | `~/sqllib/db2dump/db2diag.log` |
| SQL Server | SQL Server Management Studio → Logs |

### 4.4 Automation — Why & What

Automation reduces human error and frees DBA time. Commonly automated:
- Backups
- Index maintenance
- Statistics updates
- Log rotation
- Alerting on failures/thresholds
- Report generation and delivery
- Disk space cleanup
- Database health checks

### 4.5 Automation Tools

**1. Linux shell scripts + cron** (most common for DBAs):

Backup script example:
```bash
#!/bin/bash
DB="mydb"
DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)
FILE="${DIR}/${DB}_${DATE}.sql.gz"

mysqldump -u backup_user -pSECRET "$DB" | gzip > "$FILE"

if [ $? -eq 0 ]; then
    echo "[$(date)] Backup OK: $FILE" >> /var/log/db_backup.log
else
    echo "[$(date)] Backup FAILED" >> /var/log/db_backup.log
    mail -s "DB Backup failed" dba@company.com < /var/log/db_backup.log
fi

# Retention: delete backups older than 14 days
find "$DIR" -name "${DB}_*.sql.gz" -mtime +14 -delete
```

**cron scheduling (5 fields — min hour day month weekday):**
```
# Daily backup at 2 AM
0 2 * * * /home/dba/backup.sh

# Weekly index rebuild Sunday 3 AM
0 3 * * 0 /home/dba/reindex.sh

# Update stats every 6 hours
0 */6 * * * /home/dba/analyze.sh
```

**2. DBMS-native scheduling:**
- **MySQL Events:**
  ```sql
  CREATE EVENT daily_cleanup
  ON SCHEDULE EVERY 1 DAY STARTS '2026-01-01 02:00:00'
  DO DELETE FROM logs WHERE created_at < NOW() - INTERVAL 30 DAY;
  ```
  Requires event scheduler: `SET GLOBAL event_scheduler = ON;`
- **PostgreSQL:** `pg_cron` extension.
- **Db2:** Administrative Task Scheduler.
- **SQL Server:** SQL Server Agent Jobs.

**3. Monitoring & alerting tools:** Nagios, Zabbix, Prometheus + Grafana, Percona PMM, IBM Data Management Console.

### 4.6 Alerts and Notifications

**Send email from a script:**
```bash
echo "Disk > 90% full" | mail -s "ALERT: DB server" dba@company.com
```

**Simple threshold check:**
```bash
USED=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
if [ "$USED" -gt 90 ]; then
    echo "Root FS at ${USED}%" | mail -s "Disk alert" dba@company.com
fi
```

---

## 📘 MODULE 5 — Final Project Focus

The final project has you perform DBA tasks across MySQL, PostgreSQL, Db2 and SQLite. Key skills you'll demonstrate:

### 5.1 Install & Configure a Database
- Install the DBMS package.
- Start/enable the service (`systemctl start mysql`).
- Set the root password.
- Create the initial database.
- Adjust basic config (port, data directory, memory).

### 5.2 Manage Users
- Create users with strong passwords.
- Grant minimum required privileges.
- Reset passwords.
- Create roles / groups and assign members.

### 5.3 Perform Backup
- Choose backup type (often full logical with `mysqldump` or `pg_dump`).
- Compress and store.
- Verify the backup was created.

### 5.4 Perform Restore / Recovery
- Create a target DB if needed.
- Load the dump file.
- Verify row counts / data integrity.

### 5.5 Create an Index
- Identify a column frequently used in `WHERE` / `JOIN`.
- `CREATE INDEX` and verify with `EXPLAIN` that the new index is used.

### 5.6 Create a View
- Use `CREATE VIEW v AS SELECT ...`.
- Grant privileges on the view, not the underlying tables, for security.

### 5.7 Connect from the Command Line
```bash
mysql -u user -p -h host -P 3306 dbname
psql -U user -h host -p 5432 -d dbname
db2 connect to dbname user user using password
sqlite3 mydb.db
```

### 5.8 Automate a Routine Task
- Write a shell script that does the task (backup, cleanup, report).
- Schedule with `crontab -e`.
- Log output and alert on failures.

---

## 🎯 Quick Exam Cheat Sheet

**Memorize these:**

- **3-2-1 backup rule:** 3 copies, 2 media, 1 off-site.
- **RPO = max data loss**, **RTO = max downtime**.
- **Full vs incremental vs differential:** Full = whole DB; Incremental = since last backup; Differential = since last full.
- **Default ports:** MySQL 3306, PostgreSQL 5432, Db2 50000, MSSQL 1433, Oracle 1521.
- **Principle of least privilege** — always.
- **Composite index order matters** — leftmost prefix rule.
- **VACUUM / ANALYZE / RUNSTATS** — keep optimizer statistics current.
- **EXPLAIN / EXPLAIN ANALYZE** — your primary tuning tool.
- **Cache hit ratio target** — 95 %+.
- **Config files:** `my.cnf`, `postgresql.conf`, `pg_hba.conf`.
- **Log files:** `error.log`, `postgresql-*.log`, `db2diag.log`.

**Frequent exam traps:**
- `DELETE` (DML, per row) vs `TRUNCATE` (DDL, fast empty) vs `DROP` (removes table).
- **GRANT gives privileges; REVOKE takes them away.**
- Indexes speed reads but slow writes and take disk space.
- A view is virtual — it runs its query each time (unless materialized).
- Backup file compression saves space but uses CPU during backup/restore.
- In MySQL, `'alice'@'localhost'` and `'alice'@'%'` are **two different accounts**.
- Differential backups grow over time; incrementals don't (but need a chain to restore).
- `pg_hba.conf` controls **who can connect** and **how they authenticate**.
- Always test restores — an untested backup is not a backup.
- `cron` fields: **min hour day month weekday** — minute comes first.

---

## ✍️ Practice Problems

1. Create a user `reporter` in MySQL who can only SELECT from the `sales` database from any host.
2. Schedule a PostgreSQL database dump at 1:30 AM every day, keeping only the last 7 days.
3. A user reports "can't connect to database." List the first five things you would check.
4. Write the SQL to find the current long-running queries in PostgreSQL.
5. Create a composite index on the `orders` table over `(customer_id, order_date)` and explain when it helps vs doesn't.
6. You have a table with 100 M rows. Queries filtering on `status='ACTIVE'` (only 0.5 % of rows) are slow. What indexing strategy?
7. Describe the difference between **hot** and **cold** backups; when would you use each?
8. Create a view `active_customers` showing customers with orders in the last 30 days, and grant `analyst_role` SELECT on it.

**Sample answers:**

```sql
-- 1
CREATE USER 'reporter'@'%' IDENTIFIED BY 'StrongPass!23';
GRANT SELECT ON sales.* TO 'reporter'@'%';
FLUSH PRIVILEGES;
```

```bash
# 2
# /home/dba/pg_backup.sh
#!/bin/bash
DIR=/backups
DATE=$(date +%F)
pg_dump -U postgres mydb | gzip > $DIR/mydb_$DATE.sql.gz
find $DIR -name "mydb_*.sql.gz" -mtime +7 -delete

# crontab -e
30 1 * * * /home/dba/pg_backup.sh
```

```
3. (a) Is the DB service running? (systemctl status)
   (b) Is it listening on the expected port? (ss/netstat)
   (c) Can the client reach the host/port? (ping, telnet, nc)
   (d) Are credentials correct and host allowed? (user@host, pg_hba.conf)
   (e) Any recent config changes? Check the error log.
```

```sql
-- 4
SELECT pid, now() - query_start AS duration, state, query
FROM   pg_stat_activity
WHERE  state = 'active'
  AND  now() - query_start > interval '5 minutes'
ORDER BY duration DESC;
```

```sql
-- 5
CREATE INDEX idx_cust_date ON orders(customer_id, order_date);
-- Helps: WHERE customer_id = ? [AND order_date ...]
-- Doesn't help (alone): WHERE order_date = ?  (leading column missing)
```

```
6. A partial (filtered) index is ideal — indexes only the 0.5 % ACTIVE rows:
   CREATE INDEX idx_orders_active ON orders(id) WHERE status = 'ACTIVE';
   Smaller, faster, and queries with WHERE status='ACTIVE' will use it.
```

```
7. Hot backup — DB running, no downtime; needs tools that capture a consistent
   point-in-time view (mysqldump --single-transaction, pg_basebackup).
   Use: production systems that can't stop.
   Cold backup — DB shut down, then copy files; simplest and safest but
   needs downtime. Use: maintenance windows, critical integrity concerns.
```

```sql
-- 8
CREATE VIEW active_customers AS
SELECT DISTINCT c.*
FROM   customers c
JOIN   orders    o ON o.customer_id = c.id
WHERE  o.order_date >= CURRENT_DATE - INTERVAL '30 days';

GRANT SELECT ON active_customers TO analyst_role;
```

---

Good luck! DBA work is inherently hands-on — build a small MySQL or PostgreSQL install locally (or use Docker) and actually run every backup, restore, GRANT, and EXPLAIN command. You'll remember them for life that way.
