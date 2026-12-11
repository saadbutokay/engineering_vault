MySQL is a widely used, open-source relational database management system (RDBMS) that uses Structured Query Language (SQL) to store and manage data in tables. Originally released in May 1995 by MySQL AB and now maintained by Oracle Corporation, it runs across Linux, Windows, and macOS.

---
## Stage 1: Setup and Fundamentals

- Install MySQL 8 locally, or run it in Docker once you learn Docker
- Learn the client tools: `mysql` CLI, MySQL Workbench, DBeaver
- Understand the server, database, table, row, and column hierarchy
- Learn core data types: `INT`, `BIGINT`, `DECIMAL`, `VARCHAR`, `TEXT`, `DATE`, `DATETIME`, `TIMESTAMP`, `JSON`, `ENUM`
- Learn basic statements: `CREATE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- Learn filtering and sorting: `WHERE`, `ORDER BY`, `LIMIT`, `LIKE`, `IN`, `BETWEEN`, `IS NULL`

> [!warning] Common mistake  
> Always use `utf8mb4`, not `utf8`. In MySQL, `utf8` is an old 3-byte subset that cannot store emoji or some Unicode characters.

---
## Stage 2: Querying in Depth

- Aggregates: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` with `GROUP BY` and `HAVING`
- Joins: `INNER`, `LEFT`, `RIGHT`, `CROSS`, and self joins
- Subqueries: scalar, correlated, and `EXISTS`
- Common table expressions, including recursive CTEs
- Window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, running totals
- Set operations: `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT` (8.0.31 and later)
- Conditional logic: `CASE`, `COALESCE`, `NULLIF`
- Date and string functions
- Practice: solve about 100 problems on LeetCode SQL, HackerRank, and StrataScratch

---
## Stage 3: Schema Design

- Primary keys, foreign keys, `UNIQUE`, `NOT NULL`, `DEFAULT`, and `CHECK` (enforced from 8.0.16)
- Relationships: one-to-one, one-to-many, many-to-many
- Normalization: 1NF, 2NF, 3NF, and when to denormalize
- Choosing keys: auto-increment versus UUID, and why random UUIDs hurt InnoDB insert performance
- Choosing types: use `DECIMAL` for money, never `FLOAT`
- Schema migrations with Flyway or Liquibase
- Draw ER diagrams with dbdiagram.io or Workbench

---
## Stage 4: Indexing and Query Plans

- How InnoDB stores data: the clustered index on the primary key
- Secondary indexes and why they include the primary key
- B-tree indexes, composite indexes, and the leftmost prefix rule
- Covering indexes, prefix indexes, and invisible indexes
- Full-text indexes and functional indexes
- Reading `EXPLAIN` and `EXPLAIN ANALYZE`
- Reasons an index is not used: functions on columns, implicit type conversion, leading wildcards

> [!tip] Benchmark habit  
> Record the query time before and after every index you add. These before and after numbers make strong portfolio material.

---
## Stage 5: Transactions, InnoDB, and Concurrency

- ACID in practice
- `START TRANSACTION`, `COMMIT`, `ROLLBACK`, and savepoints
- Isolation levels: `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ` (the default), `SERIALIZABLE`
- MVCC and consistent reads
- Row locks, gap locks, and next-key locks
- `SELECT ... FOR UPDATE` and `FOR SHARE`
- Deadlocks: why they happen and how to read `SHOW ENGINE INNODB STATUS`
- Lock ordering and retry strategies

> [!warning] Deadlocks are normal  
> Deadlocks are not a bug you can fully remove. Your application must catch error 1213 and retry the transaction.

---
## Stage 6: Server-Side Programmability

- Views and updatable views
- Stored procedures and functions
- Triggers, and why to use them sparingly
- Events (the built-in scheduler)
- JSON columns, `JSON_EXTRACT`, and generated columns
- Know when logic belongs in the application rather than the database

---
## Stage 7: Application Integration

- Connect from Python (`mysql-connector-python`, `PyMySQL`, SQLAlchemy)
- Connect from Java (JDBC, HikariCP, Spring Data JPA, Hibernate)
- Connect from C# (MySqlConnector, Entity Framework Core)
- Connection pooling and why it matters
- Parameterized queries to prevent SQL injection
- Transaction handling and retry logic in code
- Structured logging around database calls

> [!tip] Java and C# equivalents  
> In Spring Boot, use `@Transactional` with HikariCP and a retry annotation for deadlocks. In .NET, use `MySqlConnector` with `TransactionScope` or EF Core execution strategies.

---
## Stage 8: Performance Tuning

- Enable and read the slow query log
- Use `performance_schema` and the `sys` schema
- Find top queries by latency and by rows examined
- Tune key InnoDB settings: `innodb_buffer_pool_size`, `innodb_log_file_size`, `innodb_flush_log_at_trx_commit`
- Understand connection limits and thread usage
- Avoid common anti-patterns: `SELECT *`, N+1 queries, large `OFFSET` pagination, unbounded `IN` lists
- Use keyset pagination instead of deep offsets

---
## Stage 9: Administration, Security, and Backup

- Users, roles, and the principle of least privilege
- `GRANT` and `REVOKE`
- TLS connections and password policies
- Logical backups with `mysqldump` and `mysqlpump`
- Physical backups with Percona XtraBackup
- Binary logs and point-in-time recovery
- Test restores regularly, because an untested backup is not a backup
- Upgrades and migrations

> [!warning] Security basics  
> Never connect your application as `root`, never store passwords in source control, and never build SQL by string concatenation.

---
## Stage 10: Replication and High Availability

- Binary log formats: statement, row, mixed
- Asynchronous and semi-synchronous replication
- GTID-based replication
- Read replicas and replication lag
- Failover concepts
- Group Replication and InnoDB Cluster
- MySQL Router and ProxySQL for routing
- Disaster recovery planning with RPO and RTO

---
## Stage 11: Scaling

- Vertical versus horizontal scaling
- Table partitioning: range, list, hash
- Archiving old data
- Caching with Redis in front of MySQL
- Sharding concepts and Vitess
- When to move analytics workloads out of MySQL into a warehouse

---
## Stage 12: Cloud and Monitoring

- Managed services: Amazon RDS for MySQL, Aurora MySQL, Google Cloud SQL, Azure Database for MySQL
- Parameter groups, snapshots, and read replicas in the cloud
- Metrics to watch: connections, QPS, replication lag, buffer pool hit ratio, slow queries, disk usage
- Monitoring stack: `mysqld_exporter`, Prometheus, Grafana
- Alerting on lag, connection saturation, and disk space
- Infrastructure as code with Terraform

---
## Practice Projects

Build these in order and keep each one on GitHub with a clear README.

1. Library or inventory system covering schema design, joins, and constraints
2. Digital wallet ledger covering transactions, locking, and the retry code above
3. Query tuning lab: load 5 million rows, then document each index and its before and after timings
4. Monitoring dashboard with `mysqld_exporter`, Prometheus, and Grafana
5. Replication lab with one primary and two replicas in Docker, including a failover drill
6. Backup and point-in-time recovery drill, documenting every step

---