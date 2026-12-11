**PostgreSQL** (often called **Postgres**) is a free, open-source object-relational database system known for reliability, strict SQL compliance, and strong extensibility. Its latest major release is **PostgreSQL 19.0** (released November 19, 2026)

---
## Stage 1: Setup and Architecture Basics

- Install PostgreSQL locally, or run it in Docker once you learn Docker
- Learn the client tools: `psql`, pgAdmin, and DBeaver
- Learn core `psql` meta-commands for listing databases, tables, and describing objects
- Understand the hierarchy: cluster, database, schema, table
- Understand roles, which replace the separate user and group concepts in other databases
- Understand the default `public` schema and `search_path`
- Understand the process model: postmaster, backend process per connection, background writer, checkpointer, WAL writer, autovacuum
- Understand shared buffers, the write-ahead log (WAL), and the data directory layout
- Know the major versions and the yearly release cycle

> [!warning] Common mistake  
> Do not practice as the `postgres` superuser. Create a normal role and a separate database, which is also how real applications work.

---
## Stage 2: SQL Fundamentals the PostgreSQL Way

- Core data types: `integer`, `bigint`, `numeric`, `text`, `varchar`, `boolean`, `date`, `timestamp`, `timestamptz`, `interval`, `uuid`
- Rich types: `jsonb`, arrays, `enum`, range types, `inet`, `bytea`
- Prefer `text` over `varchar(n)` unless you need a hard length limit
- Prefer `timestamptz` over `timestamp` for almost every case
- Basic statements: `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- `RETURNING` clause to get affected rows back from writes
- Filtering and sorting: `WHERE`, `ORDER BY`, `LIMIT`, `OFFSET`, `LIKE`, `ILIKE`, `IN`, `BETWEEN`, `IS NULL`, `IS DISTINCT FROM`
- Type casting with `::` and `CAST`
- Identity columns with `GENERATED ... AS IDENTITY`, and when sequences are still useful
- Empty strings are not `NULL` in PostgreSQL, unlike Oracle
- Transactional DDL: most schema changes can be rolled back

---
## Stage 3: Querying in Depth

- Aggregates with `GROUP BY` and `HAVING`, plus the `FILTER` clause
- `GROUPING SETS`, `ROLLUP`, and `CUBE`
- Joins: `INNER`, `LEFT`, `RIGHT`, `FULL`, `CROSS`, self joins, and `LATERAL`
- Subqueries: scalar, correlated, and `EXISTS`
- Common table expressions, including recursive CTEs and writable CTEs
- Window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `NTILE`, running totals, frame clauses
- `DISTINCT ON` for the first row per group
- Upserts with `INSERT ... ON CONFLICT DO UPDATE`
- `MERGE` (PostgreSQL 15 and later)
- Set operations: `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`
- `generate_series` for test data and calendar tables
- Date and time functions: `date_trunc`, `age`, `extract`, time zone conversion with `AT TIME ZONE`
- String and regex functions
- Practice: solve about 100 problems on LeetCode SQL, HackerRank, and StrataScratch

---
## Stage 4: Schema Design and Migrations

- Primary keys, foreign keys, `UNIQUE`, `NOT NULL`, `DEFAULT`, and `CHECK`
- Exclusion constraints, for example preventing overlapping bookings
- Deferrable constraints
- Relationships: one-to-one, one-to-many, many-to-many
- Normalization up to 3NF, and when to denormalize
- Key choice: identity integers versus UUIDs, and why time-ordered UUIDs (UUIDv7) behave better than random ones for indexes
- Use `numeric(p,s)` for money, never `float` or `real`
- Use schemas to organize objects and separate concerns
- Domains and custom types
- Generated columns
- Migrations with Flyway, Liquibase, Alembic, or Sqitch
- Zero-downtime migration habits: add columns as nullable, backfill in batches, add constraints as `NOT VALID` then validate
- Draw ER diagrams with dbdiagram.io or pgAdmin

> [!warning] Unindexed foreign keys  
> PostgreSQL does not create indexes on foreign key columns automatically. Index them yourself, or joins and parent deletes will slow down.

---
## Stage 5: Indexing and Query Plans

- How PostgreSQL stores data: heap tables, with indexes pointing to row locations
- B-tree indexes, composite indexes, column order, and sort direction
- Partial indexes for a subset of rows
- Expression indexes for computed lookups, such as lowercase email
- Covering indexes with `INCLUDE` and index-only scans
- Specialized index types: Hash, GIN (arrays, `jsonb`, full text), GiST (geometry, ranges), BRIN (huge ordered tables), SP-GiST
- Building indexes without blocking writes using `CREATE INDEX CONCURRENTLY`
- Reading plans with `EXPLAIN`, `EXPLAIN ANALYZE`, and `EXPLAIN (ANALYZE, BUFFERS)`
- Scan types: sequential, index, index-only, bitmap
- Join types: nested loop, hash join, merge join
- Planner statistics, `ANALYZE`, and extended statistics
- Compare estimated rows with actual rows to spot bad plans
- Reasons an index is not used: functions on columns, type mismatch, low selectivity, stale statistics, small tables
- Tracking unused and duplicate indexes with the statistics views

> [!tip] Benchmark habit  
> Record query time and plan before and after every index you add. These before and after numbers make strong portfolio material.

---
## Stage 6: Transactions, MVCC, and Concurrency

- ACID in practice, and how PostgreSQL begins transactions
- MVCC: every update creates a new row version, and readers never block writers
- Dead tuples, and why `VACUUM` exists
- Transaction ID wraparound and why autovacuum must keep up
- Isolation levels: `READ COMMITTED` (default), `REPEATABLE READ` (snapshot isolation), and `SERIALIZABLE` (serializable snapshot isolation)
- `READ UNCOMMITTED` behaves exactly like `READ COMMITTED`
- Row locks: `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, `NOWAIT`, `SKIP LOCKED`
- Table lock modes and which DDL takes which lock
- Advisory locks for application-level coordination
- Deadlocks (SQLSTATE `40P01`) and consistent lock ordering
- Serialization failures (SQLSTATE `40001`) and the need to retry the whole transaction
- Savepoints
- Long-running transactions and idle-in-transaction sessions, and the damage they do to vacuum
- Job-queue pattern using `SKIP LOCKED`

> [!warning] Retries are part of the design  
> At `REPEATABLE READ` and `SERIALIZABLE`, PostgreSQL will abort transactions that conflict. Your application must catch `40001` and `40P01` and retry the transaction from the start.

---
## Stage 7: JSONB, Full-Text Search, and Extensions

- `jsonb` versus `json`, and when a JSON column is the right choice
- JSON operators and functions, path queries, and `jsonb_to_recordset`
- GIN indexes for `jsonb` containment queries
- Full-text search: `tsvector`, `tsquery`, ranking, language configurations, and GIN indexes
- Fuzzy matching and fast `LIKE` with `pg_trgm`
- Case-insensitive text with `citext`
- Extension management with `CREATE EXTENSION`
- Important extensions: `pg_stat_statements`, `pg_trgm`, `postgres_fdw`, `PostGIS`, `pgvector`, `pgcrypto`, `TimescaleDB`, `Citus`
- `pgvector` for embeddings, similarity search, and AI applications
- Foreign data wrappers for querying other databases

---
## Stage 8: Server-Side Programmability

- Views and updatable views
- Materialized views, refreshing, and `REFRESH ... CONCURRENTLY`
- SQL functions and PL/pgSQL functions
- Stored procedures and transaction control inside procedures
- Variables, control flow, loops, cursors, and exception blocks
- Function volatility: `IMMUTABLE`, `STABLE`, `VOLATILE`
- Triggers: row-level, statement-level, and `BEFORE` versus `AFTER`
- Event triggers for DDL auditing
- `LISTEN` and `NOTIFY` for lightweight messaging
- Know when logic belongs in the application rather than the database
- Unit testing database code with pgTAP

---
## Stage 9: Application Integration

- Python: `psycopg` 3, `asyncpg`, and SQLAlchemy
- Java: JDBC, HikariCP, Spring Data JPA, and Hibernate
- C#: Npgsql and Entity Framework Core
- Parameterized queries to prevent SQL injection
- Connection pooling in the application, and why PostgreSQL's process-per-connection model makes pooling essential
- External poolers: PgBouncer and its transaction pooling mode, and the features it breaks
- Prepared statements and their interaction with poolers
- Transaction handling in code, with retry on `40001` and `40P01`
- Mapping SQLSTATE codes to application exceptions
- Idempotency keys and unique constraints for safe retries
- Structured logging around database calls
- ORM pitfalls: N+1 queries, over-fetching, and unexpected lazy loading
- Bulk loading with `COPY`

> [!tip] Java and C# notes  
> In Spring Boot, combine `@Transactional` with a retry mechanism and HikariCP. In .NET, use Npgsql with EF Core execution strategies for transient failures.

---
## Stage 10: Performance Tuning

- Find slow queries with `pg_stat_statements`, `log_min_duration_statement`, and `auto_explain`
- Use statistics views: `pg_stat_activity`, `pg_stat_user_tables`, `pg_stat_user_indexes`, `pg_locks`
- Core memory settings: `shared_buffers`, `work_mem`, `maintenance_work_mem`, `effective_cache_size`
- Understand that `work_mem` applies per sort or hash operation, not per connection
- WAL and checkpoint tuning: `max_wal_size`, `checkpoint_timeout`, `wal_compression`
- Connection limits and why a high `max_connections` hurts
- Autovacuum tuning per table for high-churn tables
- Table and index bloat, detection, and repair with tools such as `pg_repack`
- Fillfactor and HOT updates
- Anti-patterns: `SELECT *`, N+1 queries, deep `OFFSET` pagination, huge `IN` lists, long transactions, missing foreign key indexes
- Keyset pagination
- Batch writes instead of row-by-row inserts
- Parallel query and when it helps
- Hardware basics: memory, fast storage, and random I/O

---
## Stage 11: Administration, Security, and Backup

- Roles, group roles, and the principle of least privilege
- `GRANT`, `REVOKE`, and default privileges
- Client authentication with `pg_hba.conf`, and SCRAM-SHA-256 passwords
- TLS connections
- Row-level security policies for multi-tenant applications
- Column encryption with `pgcrypto`, disk encryption, and secrets management
- Auditing with `pgaudit`
- Logical backups: `pg_dump`, `pg_dumpall`, and `pg_restore`
- Physical backups: `pg_basebackup`
- WAL archiving and point-in-time recovery (PITR)
- Backup tools: pgBackRest and Barman
- Test restores regularly, because an untested backup is not a backup
- Minor upgrades versus major upgrades, with `pg_upgrade` and logical replication methods
- Routine maintenance: vacuum, analyze, reindex

> [!warning] Security basics  
> Never connect your application as a superuser or the schema owner, never store passwords in source control, never build SQL by string concatenation, and never expose the database port to the public internet.

---
## Stage 12: Replication and High Availability

- WAL and how replication uses it
- Streaming replication: asynchronous and synchronous
- Hot standby and read replicas
- Replication lag, and how to measure it
- Replication slots, and the risk of unbounded WAL growth
- Logical replication: publications and subscriptions, and its use in upgrades and migrations
- Failover, switchover, and promotion
- Automatic failover tools: Patroni with etcd or Consul, and repmgr
- Routing and load balancing: HAProxy, PgBouncer, and virtual IPs
- Split-brain risk and fencing
- Disaster recovery planning with RPO and RTO

---
## Stage 13: Scaling

- Vertical versus horizontal scaling
- Declarative partitioning: range, list, and hash
- Partition pruning, partition maintenance, and archiving old data by detaching partitions
- Read replicas for read-heavy workloads
- Caching with Redis in front of PostgreSQL
- Sharding concepts and Citus
- Time-series workloads with TimescaleDB
- Queue and event patterns: outbox pattern, `SKIP LOCKED` queues, and when to use Kafka instead
- When to move analytics workloads out of PostgreSQL into a warehouse such as BigQuery or Snowflake
- Change data capture with logical decoding and Debezium

---
## Stage 14: Cloud, Containers, and Monitoring

- Managed services: Amazon RDS for PostgreSQL, Aurora PostgreSQL, Google Cloud SQL, AlloyDB, Azure Database for PostgreSQL
- Developer-friendly platforms: Supabase, Neon, and similar serverless offerings
- Parameter groups, snapshots, read replicas, and automated backups in the cloud
- What managed services take away: superuser access, some extensions, and file-level control
- Running PostgreSQL in Docker for local labs
- Kubernetes operators such as CloudNativePG, and when running a database on Kubernetes is wise
- Metrics to watch: connections, transactions per second, cache hit ratio, replication lag, locks and blocked queries, dead tuples, bloat, disk and WAL usage, checkpoint behavior
- Monitoring stack: `postgres_exporter`, Prometheus, and Grafana
- Log analysis with pgBadger
- Alerting on lag, connection saturation, disk space, and transaction ID age
- Infrastructure as code with Terraform

---
## PostgreSQL Compared with MySQL and Oracle

| Area                 | PostgreSQL                          | MySQL                                | Oracle                                |
| -------------------- | ----------------------------------- | ------------------------------------ | ------------------------------------- |
| Default isolation    | READ COMMITTED                      | REPEATABLE READ with gap locks       | READ COMMITTED                        |
| Table storage        | Heap tables                         | Clustered by primary key in InnoDB   | Heap tables by default                |
| Row limiting         | LIMIT and OFFSET, or FETCH FIRST    | LIMIT                                | FETCH FIRST                           |
| Empty string         | Distinct from NULL                  | Distinct from NULL                   | Treated as NULL                       |
| Procedural language  | PL/pgSQL and others                 | Stored procedures only               | PL/SQL with packages                  |
| Foreign key indexes  | Not created automatically           | Created automatically                | Not created automatically             |
| Transactional DDL    | Yes, for most statements            | No, DDL commits implicitly           | No, DDL commits implicitly            |
| Extensions           | Very rich ecosystem                 | Limited                              | Mostly paid options                   |
| Licensing            | Open source, permissive             | Open source with commercial editions | Commercial, free edition for learning |

---
## Certifications and Credentials

- PostgreSQL has no single official vendor certification with the weight of Oracle's
- Cloud credentials such as AWS Database Specialty or Data Engineer Associate, and Azure DP-300, carry more weight and cover managed PostgreSQL
- Portfolio projects and written benchmarks usually matter more than certificates
- Verify current exam details on the provider's site, since they change often

---
## Practice Projects
Build these in order and keep each one on GitHub with a clear README.

1. Library or inventory system covering schema design, constraints, joins, and migrations
2. Digital wallet ledger covering transactions, row locking, isolation levels, and retry on serialization failures and deadlocks
3. Query tuning lab: load 5 million rows with `generate_series`, then document each index, plan, and before and after timings
4. Search project using `jsonb`, full-text search, and `pg_trgm`, then add semantic search with `pgvector`
5. Multi-tenant application using row-level security
6. Partitioned events table with automated partition creation and archiving
7. Monitoring dashboard using `postgres_exporter`, Prometheus, and Grafana, with alerts on lag and slow queries
8. Replication lab in Docker with one primary and two replicas, including a failover drill with Patroni
9. Backup and point-in-time recovery drill using pgBackRest, documenting every step
10. End-to-end analytics pipeline that loads PostgreSQL data into a warehouse using Airflow and dbt, linking this roadmap to your data engineering phase

---