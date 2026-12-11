**Oracle SQL** is Oracle Corporation's proprietary dialect of Structured Query Language (SQL), used to manage, query, and manipulate data inside Oracle Database systems. While it follows standard ANSI SQL, it includes specialized data types, built-in functions, and extensions designed for enterprise security, performance, and data storage.

---
## Stage 1: Setup and Architecture Basics

- Run Oracle Free (23ai) or Oracle XE locally, preferably in Docker
- Learn the client tools: SQL*Plus, SQLcl, and SQL Developer
- Understand instance versus database, and the SGA and PGA memory areas
- Understand tablespaces, datafiles, redo logs, and undo
- Understand the multitenant model: CDB (container database) and PDB (pluggable database)
- Understand schema equals user in Oracle, which differs from MySQL
- Learn how to connect using a service name, for example `FREEPDB1`

> [!warning] Common mistake  
> Do not practice as `SYS` or `SYSTEM`. Create a normal schema user, which is also how real applications work.

---
## Stage 2: SQL Fundamentals the Oracle Way

- Data types: `NUMBER`, `VARCHAR2`, `CHAR`, `DATE`, `TIMESTAMP`, `CLOB`, `BLOB`, `JSON`
- Basic statements: `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- Filtering and sorting: `WHERE`, `ORDER BY`, `LIKE`, `IN`, `BETWEEN`, `IS NULL`
- Row limiting with `FETCH FIRST n ROWS ONLY` (12c and later) instead of `LIMIT`
- The `DUAL` table
- Oracle functions: `NVL`, `NVL2`, `COALESCE`, `DECODE`, `TO_CHAR`, `TO_DATE`, `TRUNC`, `ADD_MONTHS`, `SYSDATE`
- Identity columns and sequences
- Explicit commit control: `COMMIT` and `ROLLBACK`

> [!warning] Oracle quirks to learn early  
> Oracle treats an empty string as `NULL`. A `DATE` column also stores a time component. DDL statements such as `CREATE` and `ALTER` commit automatically.

---
## Stage 3: Querying in Depth

- Aggregates with `GROUP BY` and `HAVING`, plus `ROLLUP` and `CUBE`
- Joins: `INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `CROSS`, self joins, and `LATERAL`
- Subqueries: scalar, correlated, `EXISTS`
- Common table expressions, including recursive CTEs
- Analytic functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `NTILE`, running totals
- Set operators: `UNION`, `UNION ALL`, `INTERSECT`, `MINUS` (Oracle's name for `EXCEPT`)
- Hierarchical queries with `CONNECT BY`
- `MERGE` for upserts
- `PIVOT` and `UNPIVOT`
- Practice: solve about 100 problems on LeetCode SQL, HackerRank, and StrataScratch, writing Oracle syntax

---
## Stage 4: Schema Design and Constraints

- Primary keys, foreign keys, `UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK`
- Relationships: one-to-one, one-to-many, many-to-many
- Normalization up to 3NF, and when to denormalize
- Identity columns versus sequences
- Use `NUMBER(p,s)` for money and `VARCHAR2` instead of `CHAR`
- Views and materialized views
- Synonyms and schema organization
- Deferrable constraints
- Draw ER diagrams with SQL Developer Data Modeler or dbdiagram.io

> [!warning] Unindexed foreign keys  
> In Oracle, an unindexed foreign key can cause table-level locks when the parent row is updated or deleted, and it slows joins. Index your foreign key columns unless you have a clear reason not to.

---
## Stage 5: Indexing, Optimizer, and Execution Plans

- B-tree indexes, composite indexes, and column order
- Bitmap indexes, and why they suit data warehouses but not OLTP
- Function-based indexes
- Reverse key and descending indexes
- Index-organized tables
- Optimizer statistics with `DBMS_STATS`
- Reading plans with `EXPLAIN PLAN` and `DBMS_XPLAN`
- Cardinality, selectivity, and histograms
- Reasons an index is ignored: functions on columns, implicit conversion, low selectivity, stale statistics

> [!tip] Benchmark habit  
> Compare estimated rows (`E-Rows`) with actual rows (`A-Rows`) in `ALLSTATS LAST` output. A large gap usually points to stale statistics or a missing histogram, and it is the most common root cause of bad plans.

---
## Stage 6: Transactions and Concurrency

- ACID in practice, and how Oracle begins transactions implicitly
- Multiversion read consistency: readers never block writers
- Undo segments, and the `ORA-01555` snapshot too old error
- Isolation levels: `READ COMMITTED` (default), `SERIALIZABLE`, and `READ ONLY`
- Row-level locking, plus `SELECT ... FOR UPDATE`, `NOWAIT`, `WAIT n`, and `SKIP LOCKED`
- Deadlocks (`ORA-00060`) and lock ordering
- Savepoints
- Autonomous transactions
- Flashback Query for reading past data

> [!warning] Deadlocks are normal  
> Oracle detects deadlocks and rolls back one statement with `ORA-00060`. Your application must catch it and retry the transaction.

---
## Stage 7: PL/SQL Fundamentals

- Anonymous blocks: `DECLARE`, `BEGIN`, `EXCEPTION`, `END`
- Variables, constants, and anchored types with `%TYPE` and `%ROWTYPE`
- Control flow: `IF`, `CASE`, `LOOP`, `WHILE`, `FOR`
- Implicit and explicit cursors, and cursor `FOR` loops
- Exception handling: predefined exceptions, `RAISE`, `RAISE_APPLICATION_ERROR`
- Stored procedures and functions
- Triggers, and when not to use them
- `DBMS_OUTPUT` for learning output

> [!tip] Keep transaction control outside  
> Library procedures should usually not call `COMMIT`. Let the caller decide, so several procedures can join one transaction.

---
## Stage 8: Advanced PL/SQL

- Packages: specification versus body, and package-level state
- Collections: associative arrays, nested tables, `VARRAY`
- `BULK COLLECT` and `FORALL` to avoid row-by-row processing
- Dynamic SQL with `EXECUTE IMMEDIATE` and bind variables
- Autonomous transactions for logging
- Error stack: `SQLERRM`, `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE`
- Compound triggers
- `DBMS_SCHEDULER` for jobs
- Unit testing with utPLSQL

> [!tip] Rule of thumb  
> Do work in a single SQL statement if you can. Use PL/SQL loops only when logic requires it, and use `BULK COLLECT` and `FORALL` when you must process many rows.

---
## Stage 9: Application Integration

- Python: `python-oracledb` (thin mode needs no Oracle client install)
- Java: JDBC, Universal Connection Pool or HikariCP, Spring Data JPA
- C#: ODP.NET managed driver, Entity Framework Core
- Bind variables, which prevent SQL injection and reduce parsing
- Connection pooling
- Calling PL/SQL procedures and functions
- Mapping `ORA-` error codes to application exceptions
- Retry logic for deadlocks

> [!tip] Java and C# equivalents  
> In Spring Boot, use `@Transactional` with a retry annotation for `ORA-00060`, and call procedures with `SimpleJdbcCall`. In .NET, use the ODP.NET managed driver with `OracleCommand` set to `CommandType.StoredProcedure`.

---
## Stage 10: Performance Tuning

- Parsing: hard parse versus soft parse, and why bind variables matter
- Dynamic performance views: `V$SQL`, `V$SESSION`, `V$SQL_PLAN`, `V$SYSTEM_EVENT`
- Wait events, and tuning by where time is spent
- SQL Monitor, AWR, and ASH reports (these require the Diagnostics Pack license, so check before use in production)
- SQL Tuning Advisor and SQL Plan Baselines
- Hints, used sparingly
- Anti-patterns: literals instead of binds, row-by-row processing, `SELECT *`, functions on indexed columns, implicit type conversion
- Pagination with `FETCH FIRST` and keyset pagination

> [!warning] Licensing  
> Oracle licenses many diagnostic and tuning features separately. Practice them on your free local database, and ask about licensing before using them at work.

---
## Stage 11: Administration, Security, and Backup

- Users, roles, system and object privileges, and least privilege
- Profiles for password and session limits
- Tablespace and storage management
- Redo logs, archive log mode, and why it is required for point-in-time recovery
- Logical backups with Data Pump (`expdp` and `impdp`)
- Physical backups with RMAN
- Flashback Query, Flashback Table, and Flashback Database
- Auditing and Unified Audit
- Transparent Data Encryption, Virtual Private Database, and data masking concepts
- Patching and upgrades

> [!warning] Security basics  
> Never connect your application as `SYS`, `SYSTEM`, or the schema owner. Use a separate least-privilege account, keep secrets out of source control, and always use bind variables. Test restores regularly, because an untested backup is not a backup.

---
## Stage 12: High Availability and Disaster Recovery

- RPO and RTO planning
- Data Guard: physical standby, switchover, and failover
- Active Data Guard for read-only standbys (separately licensed)
- Real Application Clusters (RAC) concepts
- Oracle GoldenGate for logical replication
- Flashback Database for fast recovery from logical errors
- Backup strategy and restore drills

---
## Stage 13: Partitioning, Scaling, Cloud, and Monitoring

- Partitioning: range, list, hash, and interval (a licensed option on Enterprise Edition)
- Materialized views and query rewrite
- Result cache and in-memory features
- Archiving old data
- Oracle Cloud Infrastructure (OCI) and Autonomous Database free tier
- Amazon RDS for Oracle
- Monitoring: Oracle Enterprise Manager, and Prometheus with Grafana using a community Oracle exporter
- Metrics to watch: active sessions, wait events, tablespace usage, redo generation, archive log space, and long-running queries
- Move heavy analytics out of the OLTP database into a warehouse

---
## Oracle Compared with MySQL

| Area                 | Oracle                                       | MySQL                                |
| -------------------- | -------------------------------------------- | ------------------------------------ |
| Row limiting         | FETCH FIRST n ROWS ONLY                      | LIMIT n                              |
| Set difference       | MINUS                                        | EXCEPT                               |
| Empty string         | Treated as NULL                              | Distinct from NULL                   |
| Default isolation    | READ COMMITTED with multiversion reads       | REPEATABLE READ with gap locks       |
| Auto-increment       | Identity columns and sequences               | AUTO_INCREMENT                       |
| Procedural language  | PL/SQL with packages                         | Stored procedures only, no packages  |
| Foreign key indexes  | Not created automatically                    | Created automatically                |
| Licensing            | Commercial, with a free edition for learning | Open source with commercial editions |

---
## Certifications
- Oracle Database SQL certification (exam 1Z0-071) validates strong SQL fundamentals
- Oracle PL/SQL Developer certification validates PL/SQL skills
- Oracle Cloud Infrastructure Foundations is a low-cost entry credential for cloud
- Verify current exam codes and prices on Oracle University, since they change with each release

---
## Practice Projects
Build these in order and keep each one on GitHub with a clear README.

1. Employee and HR schema covering joins, hierarchical queries, and analytic functions
2. Digital wallet in PL/SQL covering the packages, transactions, and logging from Stage 8
3. The same wallet exposed through a Spring Boot or Python service that calls the PL/SQL package, with deadlock retry
4. Tuning lab: load 5 million rows, then document each index, plan, and before and after timings
5. Backup and recovery drill using RMAN and Flashback, documenting every step
6. Batch archiving job using `BULK COLLECT`, `FORALL`, partitioning, and `DBMS_SCHEDULER`

---