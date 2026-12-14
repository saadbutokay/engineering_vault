> [!abstract] Goal
> Understand Django database connection reuse and external pooling, then size application workers and database connections so throughput does not overwhelm PostgreSQL.

---

## 1. Connection Reuse and Pooling

Opening a database connection has cost, and databases have finite connection limits. Django's `CONN_MAX_AGE` reuses persistent connections per application process. External poolers such as PgBouncer multiplex many app connections onto a smaller number of PostgreSQL server connections. Django 5.2 also has backend-specific connection pool support where configured; verify backend/driver requirements and documentation before enabling it.

| Mechanism | Function |
|---|---|
| `CONN_MAX_AGE` | Persistent Django database connections |
| External pooler | Multiplexes client connections to database server |
| PostgreSQL `max_connections` | Upper limit on server connections |
| Worker count | Multiplies possible connections across processes/threads |

> [!note] Running example
> PostgreSQL deployment for `bookshelf`. No schema changes.

---

## 2. Core Mechanics: Persistent Connections

```python
# config/settings/production.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "5432"),
        "CONN_MAX_AGE": 60,
    }
}
```

`CONN_MAX_AGE` is per process, not a global pool size. Estimate worst-case connections from web workers, Celery workers, management tasks, and deployment overlap. Keep room for migrations, monitoring, and admin access.

> [!important]
> A high `CONN_MAX_AGE` does not cap connection count. It can increase persistent connections under many worker processes.

---

## 3. PgBouncer Considerations

Choose pool mode deliberately. Transaction pooling can be incompatible with session-level features such as persistent prepared statements or session state; verify Django and driver settings for the chosen pooler mode. Keep database migrations and administrative connections configured appropriately.

---

## 4. Wrong and Right

```text
WRONG: increase web worker count without estimating the multiplied database connection ceiling.
```

```text
RIGHT: calculate possible connections across all processes, compare with PostgreSQL limits, and add a pooler or adjust workers deliberately.
```

> [!warning]
> Connection exhaustion can cause request failures and cascading retries. Monitor active, idle, and waiting connections, not only query latency.

---

## 5. Testing and Common Mistakes

Load test with realistic worker counts, inspect database connection usage, and test connection recovery after idle periods and deploys. Pooling can move queueing to the pooler, so monitor wait time as well.

| Mistake | Fix |
|---|---|
| Treat `CONN_MAX_AGE` as a pool limit | Estimate per-process connections |
| Ignore Celery worker connections | Include all processes in capacity model |
| Mismatch PgBouncer mode and driver | Follow compatibility guidance |
| Set persistent connections with unsupported runtime model | Review Django backend and deployment docs |
| No connection monitoring | Alert on saturation and waits |

---

## 6. Practice and Resources

- Calculate connection ceiling for web + Celery + deploy overlap.
- Test load with and without persistent connections; observe latency and connection counts.
- Django docs: [Persistent database connections](https://docs.djangoproject.com/en/5.2/ref/databases/#persistent-connections)
- Django docs: [Database settings](https://docs.djangoproject.com/en/5.2/ref/settings/#databases)
- PgBouncer: [Configuration](https://www.pgbouncer.org/config.html)

---

## Summary

> [!success] Key takeaways
> - Django persistent connections and external pooling solve different parts of connection overhead.
> - Connection capacity multiplies across all worker processes and threads.
> - Pooler modes can affect transaction and session behaviour.
> - Measure connection counts, wait times, and query latency under load.
> - Configure pooling based on driver/backend and deployment documentation.
> - Next: Note 06 optimizes query shape and ORM access.
