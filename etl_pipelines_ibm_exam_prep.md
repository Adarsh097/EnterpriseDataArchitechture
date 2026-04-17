# ETL and Data Pipelines with Shell, Airflow, and Kafka — IBM Coursera — Complete Exam Prep

Covers every concept across all modules: ETL vs ELT, data pipeline tools & techniques, batch vs streaming, Bash + cron pipelines, Apache Airflow (DAGs, operators, architecture), Apache Kafka (brokers, topics, partitions, producers/consumers, streams), and the final toll-data project.

---

## 📘 MODULE 1 — Data Processing Techniques: ETL vs ELT

### 1.1 Why Data Pipelines Exist
Raw data lives in many systems (databases, APIs, files, sensors). To make it useful for analytics or ML, we must **move it** from sources to destinations and often **transform it** along the way. That movement + transformation = a **data pipeline**.

### 1.2 ETL — Extract, Transform, Load

**Flow:** Source → Extract → **Transform in staging** → Load into destination.

1. **Extract** — pull data from source (database, API, flat file, IoT sensor).
2. **Transform** — clean, validate, enrich, aggregate, standardize in a staging / processing engine.
3. **Load** — write clean, structured data into the destination (typically a data warehouse).

**When to use ETL:**
- Destination is a **structured data warehouse**.
- Data must be cleaned/standardized before storage.
- Compliance requires sensitive data to be masked **before** it lands.
- Smaller, well-defined datasets.

### 1.3 ELT — Extract, Load, Transform

**Flow:** Source → Extract → **Load raw** → Transform on demand inside the destination.

1. **Extract** from source.
2. **Load** raw into the destination (typically a **data lake** or cloud DW).
3. **Transform** later using the destination's compute (SQL, Spark, dbt).

**When to use ELT:**
- Very large volumes (big data, streaming).
- Destination is a **data lake** or cloud DW with elastic compute.
- Need raw data preserved for many future uses.
- Transformation logic may evolve.

### 1.4 ETL vs ELT — Head-to-Head

| Aspect | **ETL** | **ELT** |
|---|---|---|
| Transform stage | Before load (separate engine) | After load (in destination) |
| Target | Data warehouse, data mart | Data lake, cloud DW |
| Compute location | ETL server | Destination system |
| Latency | Higher (transform first) | Lower (ingest fast, transform later) |
| Flexibility | Fixed schema upfront | Schema-on-read / evolves |
| Sensitive data handling | Masked before landing | Lands raw (needs access control) |
| Tools | Informatica, DataStage, Talend, SSIS | Snowflake, BigQuery, Redshift, dbt |

### 1.5 Extraction Techniques

| Technique | Where it's used |
|---|---|
| **OCR** (Optical Character Recognition) | Scanned documents, PDFs, paper forms |
| **ADC** (Analog-to-Digital Conversion) | IoT sensors, audio/video capture |
| **API calls** | REST / SOAP / GraphQL sources |
| **Web scraping** | HTML pages without an API |
| **Database query / CDC** | RDBMS tables, transaction logs |
| **File reading** | CSV, JSON, XML, Excel, Parquet |
| **Cookies / tracker logs** | Web user behavior |
| **Streaming / event capture** | Kafka, Kinesis, IoT streams |

### 1.6 Transformation Techniques

Common transformations applied after extraction:
- **Data cleaning** — remove duplicates, handle nulls, fix typos.
- **Data validation** — check types, ranges, allowed values.
- **Formatting / standardization** — dates to ISO, currencies, units.
- **Filtering** — remove irrelevant rows.
- **Joining / merging** — combine multiple sources.
- **Splitting** — break a field (full name → first/last).
- **Encoding / decoding** — character sets, base64.
- **Encryption / masking** — sensitive fields.
- **Key generation** — surrogate keys for DW dimensions.
- **Aggregation** — summarize (sum, avg, count).
- **Imputation** — fill missing values.
- **Derived features / calculated fields** — profit = revenue − cost.
- **Data type conversion** — string → int, int → date.

### 1.7 Loading Methods

**By strategy:**
- **Full load** — reload everything each run; simple but costly for large data.
- **Incremental load** — only new/changed rows since last run.
- **Push** — source sends data.
- **Pull** — destination fetches data.
- **Scheduled (batch)** — periodic runs (hourly, daily).
- **On-demand** — triggered by events/users.
- **Streaming** — continuous, near-real-time.

**By destination behavior:**
- **Append** — add new rows.
- **Upsert (merge)** — update matching, insert new.
- **Overwrite** — replace the target entirely.

### 1.8 Quality, Monitoring, and Recovery
- **Verifying data quality** — row counts, checksums, value ranges, referential checks.
- **Load monitoring** — track success/failure of each pipeline run.
- **Recovery mechanisms** — idempotent loads, checkpoints, restart points, retries.

---

## 📘 MODULE 2 — Data Pipelines: Tools & Techniques

### 2.1 What Is a Data Pipeline?
A **data pipeline** = any set of processes that **move data** from one place or form to another, possibly transforming it along the way. ETL and ELT are both **types** of data pipelines.

### 2.2 Core Pipeline Stages
1. **Ingestion** — bring data in.
2. **Processing** — transform / enrich / join.
3. **Storage** — land it in a database, warehouse, or lake.
4. **Delivery / serving** — expose to dashboards, APIs, ML systems.

### 2.3 Pipeline Processes the Course Lists
- **Scheduling / triggering** — when the pipeline runs.
- **Monitoring** — is it running correctly?
- **Maintenance** — fix, evolve, keep current.
- **Optimization** — improve performance.

### 2.4 Batch vs Streaming Pipelines

| | **Batch** | **Streaming** |
|---|---|---|
| Unit of work | Group of records | One record/event at a time |
| Latency | Minutes–hours | Milliseconds–seconds |
| Complexity | Simpler | More complex |
| Use when | Historical, scheduled reporting | Real-time dashboards, fraud detection, IoT |
| Tools | Bash + cron, Airflow, Spark batch | Kafka, Spark Streaming, Flink |

**Micro-batch** = near-streaming; processes tiny batches every few seconds (e.g., Spark Structured Streaming).

### 2.5 Performance Metrics

| Metric | Definition |
|---|---|
| **Latency** | Time for a single data point to travel from source to destination |
| **Throughput** | Amount of data processed per unit of time (rows/s, MB/s) |

Often in tension: optimizing for throughput can raise latency and vice versa.

### 2.6 Bottlenecks and How to Fix Them
- **Slow source** — parallelize extraction, use CDC.
- **Slow transform** — scale horizontally (more workers), optimize code/SQL.
- **Slow load** — bulk-load APIs, partition target, turn off indexes during load.
- **Network / I/O** — use buffers, compression.
- **Serial bottleneck (Amdahl)** — one serial step caps total speed.

**Mitigations the course highlights:**
- **Parallelization** — run independent tasks simultaneously.
- **I/O buffers** — decouple fast and slow stages with queues/buffers so they don't block each other.
- **Pipelined execution** — stage N begins as soon as stage N-1 produces its first chunk.

### 2.7 Bash + Cron as an ETL Pipeline
Simple pipelines can be built entirely with shell scripts scheduled via cron.

**Example `etl.sh`:**
```bash
#!/bin/bash

# EXTRACT
wget -q https://source.example.com/data.csv -O /tmp/data.csv

# TRANSFORM
awk -F',' 'NR>1 && $3>0 {print $1","$2","$3}' /tmp/data.csv > /tmp/clean.csv

# LOAD
mysql -u user -pPASS mydb \
  -e "LOAD DATA LOCAL INFILE '/tmp/clean.csv' INTO TABLE sales
      FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';"

echo "[$(date)] ETL complete" >> /var/log/etl.log
```

**Schedule with cron (daily at 2 AM):**
```
0 2 * * * /home/data/etl.sh
```

### 2.8 Popular Pipeline Tools

| Tool | Purpose |
|---|---|
| **Bash + cron** | Simple scheduled ETL |
| **Apache Airflow** | Orchestration; pipelines as code (DAGs) |
| **Apache Kafka** | Streaming/event backbone |
| **Apache NiFi** | Drag-and-drop data flow |
| **Apache Spark** | Big-data batch & streaming processing |
| **AWS Glue** | Serverless ETL on AWS |
| **IBM InfoSphere DataStage** | Enterprise ETL |
| **Talend, Informatica, SSIS** | Commercial ETL |
| **dbt** | SQL-based in-warehouse transformations (ELT) |
| **Apache Beam / Dataflow** | Unified batch + stream model |

---

## 📘 MODULE 3 — Building Data Pipelines with Apache Airflow

### 3.1 What Is Apache Airflow?
- Open-source platform to **programmatically author, schedule, and monitor** data pipelines.
- Originated at Airbnb (2014), now an Apache top-level project.
- **Pipelines are written as Python code** — they are code, not drag-and-drop.

### 3.2 DAG — Directed Acyclic Graph
A **DAG** represents a workflow:
- **Directed** — tasks have a direction (A runs before B).
- **Acyclic** — no cycles (no task is both upstream and downstream of itself).
- Each **node** = a task.
- Each **edge** = a dependency (upstream → downstream).

### 3.3 Why DAGs Matter (Pipelines-as-Code Advantages)
- **Maintainable** — in source control, reviewable, diffable.
- **Testable** — unit-tested like any Python code.
- **Version-able** — Git history of every change.
- **Collaborative** — multiple engineers can contribute.
- **Dynamic** — DAGs can be generated at runtime.
- **Extensible** — add custom operators for any system.
- **Scalable** — can distribute tasks across workers.

### 3.4 Airflow Architecture

| Component | Role |
|---|---|
| **Web server (UI)** | Browser UI to view, trigger, monitor DAGs |
| **Scheduler** | Watches DAGs, triggers tasks when dependencies are met |
| **Executor** | Decides **how** tasks run (Local, Celery, Kubernetes, Sequential) |
| **Worker** | The process/node that actually runs a task |
| **Metadata database** | Stores DAG state, task history, variables, connections (usually Postgres/MySQL) |
| **DAGs folder** | Directory of Python files defining DAGs |

### 3.5 Key Airflow Concepts

| Concept | Meaning |
|---|---|
| **Task** | A single unit of work (one operator invocation) |
| **Operator** | Template for a task type (Bash, Python, SQL, etc.) |
| **Task instance** | One run of a task on a specific date |
| **DAG Run** | One execution of an entire DAG |
| **Schedule interval** | How often the DAG runs (`@daily`, cron expression) |
| **Start date** | Earliest date the DAG is valid from |
| **Catchup** | Whether to back-fill missed runs |
| **XCom** | Cross-task communication (small shared data) |
| **Connection** | Stored creds/config for external systems |
| **Variable** | Key-value store in Airflow |
| **Hook** | Interface to an external system (DB, cloud) |
| **Sensor** | Task that waits for an external condition |

### 3.6 Common Airflow Operators

| Operator | Runs |
|---|---|
| **BashOperator** | A shell command |
| **PythonOperator** | A Python callable |
| **EmailOperator** | Sends an email |
| **PostgresOperator / MySqlOperator** | SQL against a database |
| **HttpOperator** | HTTP request |
| **BranchPythonOperator** | Picks the next branch at runtime |
| **DummyOperator / EmptyOperator** | Placeholder — no real work |
| **TriggerDagRunOperator** | Triggers another DAG |
| **S3Operator, SparkSubmitOperator, etc.** | Cloud / big-data specific |

**Sensors** (wait until a condition holds): `FileSensor`, `S3KeySensor`, `ExternalTaskSensor`, `TimeDeltaSensor`.

### 3.7 Minimal DAG Example
```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.operators.python import PythonOperator

default_args = {
    'owner': 'data_team',
    'depends_on_past': False,
    'email_on_failure': True,
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    dag_id='simple_etl',
    default_args=default_args,
    description='Simple ETL pipeline',
    schedule_interval='@daily',          # or '0 2 * * *'
    start_date=datetime(2026, 1, 1),
    catchup=False,
)

extract = BashOperator(
    task_id='extract',
    bash_command='wget -q -O /tmp/data.csv https://example.com/data.csv',
    dag=dag,
)

def transform_fn():
    # read, clean, write cleaned file
    ...

transform = PythonOperator(
    task_id='transform',
    python_callable=transform_fn,
    dag=dag,
)

load = BashOperator(
    task_id='load',
    bash_command='mysql -u user -pPASS db < /tmp/load.sql',
    dag=dag,
)

# Dependencies: extract -> transform -> load
extract >> transform >> load
```

### 3.8 Setting Task Dependencies
```python
a >> b           # a then b
a << b           # b then a
a >> [b, c]      # a then b and c (parallel)
[b, c] >> d      # b and c both before d
```

### 3.9 Schedule Interval Presets

| Preset | Meaning |
|---|---|
| `@once` | Once, on start date |
| `@hourly` | Every hour |
| `@daily` | Daily at midnight |
| `@weekly` | Weekly on Sunday |
| `@monthly` | First of the month |
| `@yearly` | January 1 |
| cron expression | `"0 2 * * *"` — 2 AM daily |

### 3.10 The Airflow UI
- **DAGs view** — list of all DAGs, on/off toggle, last run status.
- **Graph view** — visualizes task dependencies.
- **Tree view** — history of task runs across time.
- **Gantt** — duration of tasks per run.
- **Logs** — per task instance.
- **Trigger DAG** button — run ad hoc.
- **Task states:** queued, running, success, failed, up_for_retry, skipped, upstream_failed.

### 3.11 Monitoring, Retries, Alerts
- Set `retries` and `retry_delay` per task.
- `email_on_failure`, `email_on_retry` send alerts.
- **SLAs** — attach an SLA to a task; Airflow records misses.
- Logs retained in scheduler / worker log folders (or S3, GCS).

### 3.12 Airflow Pipeline Advantages Summary
- **DAGs are code** — version controlled, testable.
- **Rich scheduling** — cron, intervals, data-aware.
- **Parallelism** — many tasks can run concurrently.
- **Observability** — UI shows exactly what succeeded/failed.
- **Extensible** — custom operators for anything.
- **Widely adopted** — large community, many integrations.

---

## 📘 MODULE 4 — Building Streaming Pipelines with Apache Kafka

### 4.1 Events and Event Streaming
- An **event** = a record of something that happened ("User clicked button," "Sensor read 72 °F at 10:04:03").
- An **event stream** = a continuous, unbounded sequence of events.
- **Event streaming** = capturing events in real time, storing them durably, and routing them to whoever needs them.

### 4.2 What Is Apache Kafka?
- Open-source **distributed event-streaming platform**.
- Originally built at LinkedIn (2011), now Apache.
- Combines: **pub-sub messaging**, **durable storage**, and **stream processing**.
- Handles **millions of events per second** with low latency.

### 4.3 Kafka Core Components

| Component | Role |
|---|---|
| **Broker** | A Kafka server — stores data, serves clients |
| **Cluster** | Group of brokers working together |
| **Topic** | Named channel/category for messages |
| **Partition** | Ordered sub-log within a topic; basis for parallelism & scale |
| **Offset** | Position of a message inside a partition |
| **Replica** | Copy of a partition on another broker (for fault tolerance) |
| **Producer** | Client that publishes (writes) messages to a topic |
| **Consumer** | Client that subscribes (reads) messages from a topic |
| **Consumer group** | Group of consumers that share the work of reading a topic |
| **Zookeeper / KRaft** | Coordinates the cluster (KRaft is the newer, Zookeeper-free mode) |

### 4.4 How Kafka Works (Mental Model)
1. A **producer** sends an event to a **topic**.
2. Kafka picks a **partition** (by key or round-robin) on a **broker** in the cluster.
3. The event is appended to the partition's log and **replicated** across brokers.
4. Each **consumer** reads messages from the partition's log by **offset**.
5. Within a **consumer group**, each partition is consumed by **exactly one** consumer — enabling horizontal scaling.

### 4.5 Partitions in Detail
- A topic is split into partitions for scale and parallelism.
- Messages within a partition are **strictly ordered** by offset.
- Across partitions, ordering is **not** guaranteed.
- More partitions = more parallelism, but also more overhead.
- Messages with the **same key** go to the **same partition** (important for ordering per entity).

### 4.6 Replication & Fault Tolerance
- Each partition has one **leader** and several **followers**.
- Producers/consumers interact with the leader.
- Followers copy from leader; if leader fails, a follower is promoted.
- **Replication factor** — total copies (e.g., 3 means 1 leader + 2 followers).

### 4.7 Delivery Guarantees
- **At most once** — message may be lost, never duplicated.
- **At least once** — message never lost, may be duplicated.
- **Exactly once** — no loss, no duplicates (Kafka supports with idempotent producers + transactions).

### 4.8 Kafka Service Providers (from the course)
- **Confluent Cloud** — managed Kafka from the original creators.
- **IBM Event Streams** — managed Kafka on IBM Cloud.
- **Amazon MSK** — AWS managed Kafka.
- Also: Azure Event Hubs for Kafka, Aiven, Red Hat OpenShift Streams.

### 4.9 Kafka Streams API
A **client library** (runs inside your app — no separate cluster needed) for processing streams from Kafka.

**Stream-processing topology:** data flows through a graph of processors.

| Processor | Role |
|---|---|
| **Source processor** | Consumes from a Kafka topic (entry point of the topology) |
| **Stream processor** | Transforms/filters/aggregates data |
| **Sink processor** | Publishes output back to a Kafka topic (exit point) |

### 4.10 Stream Operations (Kafka Streams)
- **Map / FlatMap** — transform each record.
- **Filter** — keep matching records.
- **GroupBy + Aggregate / Count / Reduce** — summarize.
- **Join** — combine two streams or a stream with a table.
- **Windowing** — time-based groupings (tumbling, sliding, session).

### 4.11 Minimal Kafka CLI Flow
```bash
# Start cluster (for the lab: ZooKeeper then Kafka)
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# Create a topic
bin/kafka-topics.sh --create --topic toll --bootstrap-server localhost:9092 \
    --partitions 3 --replication-factor 1

# List topics
bin/kafka-topics.sh --list --bootstrap-server localhost:9092

# Producer (type messages to send)
bin/kafka-console-producer.sh --topic toll --bootstrap-server localhost:9092

# Consumer (read messages)
bin/kafka-console-consumer.sh --topic toll --bootstrap-server localhost:9092 \
    --from-beginning
```

### 4.12 Python Producer / Consumer (conceptual)
```python
# Producer (kafka-python)
from kafka import KafkaProducer
producer = KafkaProducer(bootstrap_servers='localhost:9092')
producer.send('toll', b'Vehicle 1234 passed at 10:04:03')
producer.flush()

# Consumer
from kafka import KafkaConsumer
consumer = KafkaConsumer('toll', bootstrap_servers='localhost:9092',
                         auto_offset_reset='earliest', group_id='reader')
for msg in consumer:
    print(msg.value.decode())
```

---

## 📘 MODULE 5 — Final Project (Toll Traffic Data)

Two hands-on labs you'll be graded on:

### 5.1 Part A — ETL Pipeline with Airflow (BashOperator or PythonOperator)

Scenario: toll plazas from different operators produce files in different formats. Consolidate them into one staging file.

**Files typically involved:**
- `vehicle-data.csv` — CSV of vehicle info.
- `tollplaza-data.tsv` — tab-separated toll plaza info.
- `payment-data.txt` — fixed-width payment file.

**Typical DAG tasks (run in this order):**
1. **unzip_data** — extract `tolldata.tgz`.
2. **extract_data_from_csv** — cut specific columns from `vehicle-data.csv` → `csv_data.csv`.
3. **extract_data_from_tsv** — cut specific columns from `tollplaza-data.tsv` → `tsv_data.csv`.
4. **extract_data_from_fixed_width** — extract fields from `payment-data.txt` → `fixed_width_data.csv`.
5. **consolidate_data** — paste/merge the three files → `extracted_data.csv`.
6. **transform_data** — uppercase a column (e.g., vehicle type) → `transformed_data.csv`.

**Key shell commands used:**
```bash
tar -xzvf tolldata.tgz                                   # unzip
cut -d',' -f1,2,3,4 vehicle-data.csv > csv_data.csv      # CSV cols
cut -f5,6,7 tollplaza-data.tsv | tr '\t' ',' > tsv_data.csv
cut -c1-10,11-20 payment-data.txt > fixed_width_data.csv # fixed-width
paste -d',' csv_data.csv tsv_data.csv fixed_width_data.csv > extracted_data.csv
awk -F',' 'BEGIN{OFS=","} {$4=toupper($4); print}' extracted_data.csv > transformed_data.csv
```

**DAG skeleton:**
```python
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.bash import BashOperator

default_args = {
    'owner': 'you',
    'start_date': datetime(2026, 1, 1),
    'email_on_failure': True,
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG('ETL_toll_data',
          default_args=default_args,
          description='Apache Airflow Final Assignment',
          schedule_interval='@daily',
          catchup=False)

unzip_data = BashOperator(task_id='unzip_data',
    bash_command='tar -xzvf /home/project/airflow/dags/tolldata.tgz -C /home/project/airflow/dags/',
    dag=dag)

extract_csv  = BashOperator(task_id='extract_data_from_csv',  bash_command='...', dag=dag)
extract_tsv  = BashOperator(task_id='extract_data_from_tsv',  bash_command='...', dag=dag)
extract_fw   = BashOperator(task_id='extract_data_from_fixed_width', bash_command='...', dag=dag)
consolidate  = BashOperator(task_id='consolidate_data',       bash_command='...', dag=dag)
transform    = BashOperator(task_id='transform_data',         bash_command='...', dag=dag)

unzip_data >> [extract_csv, extract_tsv, extract_fw] >> consolidate >> transform
```

**Submit the DAG:**
```bash
cp ETL_toll_data.py $AIRFLOW_HOME/dags/
airflow dags list
airflow dags unpause ETL_toll_data
```

### 5.2 Part B — Streaming Pipeline with Kafka

Stream toll-plaza events into a MySQL table.

**Steps:**
1. **Start MySQL** → create DB `tolldata` and table `livetolldata(timestamp, vehicle_id, vehicle_type, toll_plaza_id)`.
2. **Start ZooKeeper** and **Kafka** server.
3. **Create topic** `toll`:
   ```bash
   kafka-topics.sh --create --topic toll --bootstrap-server localhost:9092 \
       --partitions 1 --replication-factor 1
   ```
4. **Run `toll_traffic_generator.py`** (provided) — producer: simulates toll events and sends them to topic `toll`.
5. **Customize `streaming_data_reader.py`** — consumer: reads from topic `toll`, parses each event, inserts into MySQL.
6. **Verify** with `SELECT * FROM livetolldata LIMIT 10;` — data streaming in.

---

## 🎯 Quick Exam Cheat Sheet

**Concepts to memorize cold:**
- **ETL** = transform **before** load (target: DW, structured).
- **ELT** = transform **after** load (target: data lake, cloud DW).
- Pipeline processes: **schedule, trigger, monitor, maintain, optimize**.
- **Latency** = time per item. **Throughput** = items per time.
- **Batch** = group at once. **Streaming** = one at a time, continuous.
- **DAG** = Directed Acyclic Graph — no cycles.
- Airflow pipelines are **Python code** (maintainable, testable, collaborative).
- Kafka core = **Broker, Topic, Partition, Producer, Consumer, Replica**.

**Airflow specifics:**
- **DAGs folder** is where Python DAG files live.
- `schedule_interval`: `@daily`, `@hourly`, or cron string.
- **Operators**: BashOperator, PythonOperator, EmailOperator, etc.
- **Sensors** wait for external conditions.
- **XCom** is for small inter-task data sharing.
- **Executor** types: Sequential (dev), Local, Celery, Kubernetes.

**Kafka specifics:**
- Producer writes to topic → Kafka picks partition → consumer reads.
- Messages within a **partition** are ordered; across partitions they are not.
- Same **key** → same partition (ordering guaranteed per key).
- Consumer group: each partition to exactly one consumer in the group.
- **Replication factor** controls fault tolerance.
- Kafka Streams API processors: **Source, (Stream), Sink**.

**Frequent exam traps:**
- A DAG must be **acyclic** — a cycle is invalid.
- "Acyclic" means no cycles; it does **not** mean sequential.
- Airflow doesn't move the data itself — it **orchestrates**; the operators do the work.
- **At-least-once** is Kafka's common default; **exactly-once** needs idempotent producer + transactions.
- Kafka is **pull-based** for consumers (consumers read at their own pace).
- Adding partitions scales throughput; adding replicas increases fault tolerance.
- ETL is not "better" than ELT — each fits a different use case.
- Bash + cron is a valid pipeline — it's just limited for complex workflows.
- **Zookeeper** was required historically; modern Kafka can run in **KRaft** (Zookeeper-less) mode.

---

## ✍️ Practice Problems (try before peeking)

1. You're loading large volumes of raw JSON from apps into a cloud data lake for ML teams. Would you use ETL or ELT?
2. A source produces 10 k events/second and must reach a dashboard within 1 second. Batch or streaming?
3. What's the difference between latency and throughput?
4. Draw/describe a DAG with four tasks A, B, C, D where B and C both depend on A and D depends on both B and C.
5. In Kafka, a topic has 6 partitions and a consumer group has 3 consumers. How is work distributed?
6. How would you guarantee that all events for `customer_id=42` land in the same Kafka partition?
7. What happens if an Airflow task fails with `retries=3, retry_delay=5 min`?
8. A team wants ordering guarantees across an entire Kafka topic. What's the cost?
9. You build a nightly ETL with cron + bash. It succeeds except once a month on the 1st — why might that be?
10. What's the role of a **source processor** in a Kafka Streams topology?

**Answers:**

1. **ELT.** Large raw JSON + data lake + flexible future use = load raw first, transform on demand.
2. **Streaming.** Sub-second latency and event-by-event flow require a streaming pipeline (e.g., Kafka + Kafka Streams or Spark Streaming).
3. **Latency** = time for a single item to travel through the pipeline. **Throughput** = amount of data processed per unit of time. Low latency and high throughput are often in tension.
4. `A >> [B, C] >> D` — A runs first; B and C run in parallel after A; D runs after both B and C succeed.
5. Each of the 3 consumers handles **2 partitions** (6 / 3). A partition is consumed by exactly one consumer in the group.
6. Send those events with the **message key** set to `customer_id=42`. Kafka hashes the key to a partition, so all events with the same key go to the same partition and preserve order.
7. Airflow retries the task up to 3 times, waiting 5 minutes between attempts. If all retries fail, the task is marked `failed` and any configured failure alerts fire.
8. Use **a single partition** for the topic. Trade-off: no parallelism, so throughput is limited to what one consumer can process.
9. On the 1st of each month some monthly process (e.g., log rotation, billing export, DB maintenance) changes files/availability. A robust pipeline handles late/missing data with retries and alerts.
10. The **source processor** is the entry point of a Kafka Streams topology — it consumes records from a Kafka topic and feeds them into downstream stream processors.

---

## 🧠 Memorization Aids

**ETL vs ELT jingle:**
> *ETL — transform then land; best for warehouses, hands-on and planned.*
> *ELT — land then transform; best for lakes, cheap and swarm.*

**DAG rule:**
> *Directed with an arrow, Acyclic says no loop — that's the Airflow troupe.*

**Kafka 6-piece (memorize the list):**
> **B**roker, **T**opic, **P**artition, **P**roducer, **C**onsumer, **R**eplica.
> ("**B**ig **T**rucks **P**ick **P**arcels, **C**arry **R**eliably.")

**Streams topology — 3 processors:**
> *Source sips, Stream shapes, Sink spits.*

**Performance rule:**
> *Latency is per-item speed. Throughput is per-minute feed.*

---

Good luck! The single best prep move: write a 3-task Airflow DAG and run a Kafka producer/consumer locally (Docker Compose makes both trivial). Once you've seen a DAG go green and watched messages flow through a topic, every exam question becomes concrete instead of abstract.
