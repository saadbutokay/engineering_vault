> [!abstract] Goal
> Understand why PostgreSQL should be your database from the first day of a real project, how to install it (locally and with Docker), how to connect Django to it safely through environment variables, how to move a project off SQLite, and which PostgreSQL-only features Django gives you (`JSONField` queries, `ArrayField`, full-text search, trigram search, `GinIndex`, and more).

---

## 1. Why PostgreSQL

SQLite is perfect for learning: no install, one file, zero configuration. It is the wrong default for a project that will ever be deployed, because production will not run on SQLite. Every difference between your development database and your production database is a bug waiting to appear only in production.

| Topic | SQLite | PostgreSQL |
|---|---|---|
| Concurrent writes | One writer at a time (the whole database file is locked) | Many concurrent writers (row-level locking, MVCC) |
| `select_for_update()` | Silently ignored | Real row locks |
| `max_length` on `CharField` | Not enforced by the database | Enforced (`varchar(n)`) |
| Column types | Loose ("type affinity"), a string can be stored in an integer column | Strict, wrong types are rejected |
| `contains` lookup | Case-insensitive for ASCII (a `LIKE` quirk) | Case-sensitive |
| Deferrable constraints, `nulls_distinct`, exclusion constraints | No | Yes |
| `JSONField` lookups such as `contains` | Limited | Full (`jsonb` with GIN indexes) |
| Full-text search, trigram search, `DISTINCT ON`, `ArrayField`, range types | No | Yes |
| Schema changes | Some `ALTER TABLE` operations need table rebuilds | Most are native and fast |
| Production use for a multi-user web app | Not recommended | The standard choice |

> [!important] Parity beats convenience
> Develop, test and deploy on the same database engine. A transaction or locking bug that SQLite hides (as the transactions note explained) shows up as a real failure on PostgreSQL, and by then it is a production incident.

Why PostgreSQL rather than another server database: it is the database Django supports best. `django.contrib.postgres` exists only for it, the Django core team and most third-party packages test against it first, and it is free, open source and offered as a managed service by every major cloud provider.

Django 5.2 supports PostgreSQL 14 and newer. Pick the newest stable major version your hosting offers.

```mermaid
flowchart LR
    A["Django app (views, ORM)"] --> B["psycopg (driver)"]
    B --> C["PostgreSQL server"]
    C --> D[("Data on disk")]
```

---

## 2. Installing PostgreSQL

You need a running PostgreSQL server, and the driver package inside your virtual environment. Two ways to get the server:

| Option | Good for | Drawback |
|---|---|---|
| Docker container | Same version as production, easy to throw away and recreate, nothing installed on your machine | Needs Docker installed and running |
| Native install | No Docker dependency | Version drift, harder to reset, system-level setup |

### 2.1 Docker (recommended)

Docker as a deployment tool is covered in a later phase. Here it is only used to run the database. Your Django project still runs on your machine.

Create `docker-compose.yml` in the project root (next to `manage.py`):

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: bookshelf
      POSTGRES_PASSWORD: bookshelf
      POSTGRES_DB: bookshelf
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookshelf -d bookshelf"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

```bash
docker compose up -d db        # start in the background
docker compose ps              # check it is healthy
docker compose logs db         # read the server log
docker compose down            # stop, KEEP the data
docker compose down -v         # stop and DELETE the data volume
```

Notes:

- The `pgdata` volume keeps your data between restarts. Without a volume, removing the container deletes the database.
- `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` are read only the **first** time the volume is initialized. Changing them later has no effect until you remove the volume.
- The password above is for local development only. Never reuse it anywhere else.
- The `POSTGRES_USER` is a superuser inside this container, which matters for tests and extensions (sections 4.3 and 9).
- If port 5432 is already taken by a native PostgreSQL, map a different host port, for example `"5433:5432"`, and use 5433 in your settings.

### 2.2 Native install

| System | Command or installer |
|---|---|
| macOS (Homebrew) | `brew install postgresql@17` then `brew services start postgresql@17` |
| Ubuntu or Debian | `sudo apt install postgresql postgresql-contrib libpq-dev` |
| Windows | The installer from postgresql.org (it also installs pgAdmin) |

Then create a user and a database. Open `psql` as the administrative user (on Ubuntu: `sudo -u postgres psql`) and run:

```sql
CREATE USER bookshelf WITH PASSWORD 'choose-a-password';
CREATE DATABASE bookshelf OWNER bookshelf;
ALTER USER bookshelf CREATEDB;
```

`CREATEDB` is needed so Django's test runner can create its temporary `test_bookshelf` database.

### 2.3 `psql` basics

| Command | Meaning |
|---|---|
| `psql -h localhost -U bookshelf -d bookshelf` | Connect |
| `\l` | List databases |
| `\dt` | List tables in the current database |
| `\d blog_post` | Describe a table: columns, indexes, constraints, foreign keys |
| `\di` | List indexes |
| `\x` | Toggle expanded output (useful for wide rows) |
| `\q` | Quit |

Django opens the same prompt for you with the credentials from your settings:

```bash
python manage.py dbshell
```

---

## 3. The Driver: psycopg

Django talks to PostgreSQL through a Python driver. Install **psycopg** (version 3):

```bash
uv add "psycopg[binary]"
```

(With plain pip: `python -m pip install "psycopg[binary]"`.)

| Package | Meaning |
|---|---|
| `psycopg[binary]` | psycopg 3 with a precompiled bundle. No compiler or system libraries needed. Good for development and for most deployments. |
| `psycopg[c]` | psycopg 3 compiled against your system `libpq`. Faster, needs a compiler and `libpq-dev`. |
| `psycopg[pool]` | Adds the connection pool package (section 8.3). It can be combined: `psycopg[binary,pool]`. |
| `psycopg2` / `psycopg2-binary` | The older driver. Django 5.2 still supports it, but new projects should use psycopg 3. |

> [!warning]
> Do not install `psycopg2` from source on a machine without `pg_config` and a compiler. That is the cause of the classic `pg_config executable not found` build error. Use `psycopg[binary]`.

Django uses the same backend name for both drivers, so your settings do not change.

---

## 4. Configuring Django

### 4.1 The `DATABASES` setting, written out

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "bookshelf",
        "USER": "bookshelf",
        "PASSWORD": "bookshelf",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

| Key | Meaning |
|---|---|
| `ENGINE` | The backend. `django.db.backends.postgresql` for PostgreSQL. |
| `NAME` | Database name |
| `USER`, `PASSWORD` | Credentials |
| `HOST` | Server address. `localhost` for a local or Docker database. Empty means a Unix socket. |
| `PORT` | Default is 5432 |
| `CONN_MAX_AGE`, `CONN_HEALTH_CHECKS` | Persistent connections (section 8) |
| `ATOMIC_REQUESTS` | Wrap each view in a transaction (see the transactions note) |
| `OPTIONS` | Extra driver options, such as `sslmode` or `pool` |
| `TEST` | Settings for the test database |

Writing this out is good for understanding. Do not keep credentials in `settings.py` in a real project, because they would be committed to Git.

### 4.2 Read it from an environment variable

One variable, `DATABASE_URL`, can describe the whole connection:

```text
DATABASE_URL=postgres://bookshelf:bookshelf@localhost:5432/bookshelf
```

The format is `postgres://USER:PASSWORD@HOST:PORT/NAME`.

**With django-environ** (reads your `.env` file too):

```python
# config/settings/base.py
import environ

env = environ.Env()
environ.Env.read_env(BASE_DIR / ".env")

DATABASES = {
    "default": env.db("DATABASE_URL"),
}
DATABASES["default"]["CONN_MAX_AGE"] = 60
DATABASES["default"]["CONN_HEALTH_CHECKS"] = True
```

**With dj-database-url** (combine it with python-decouple or any other way of loading `.env`):

```python
# config/settings/base.py
import dj_database_url

DATABASES = {
    "default": dj_database_url.config(
        env="DATABASE_URL",
        conn_max_age=60,
        conn_health_checks=True,
    )
}
```

Install it with `uv add dj-database-url`. Use whichever one matches how you already load environment variables in the project.

Practical points:

- Do not give `DATABASE_URL` a default pointing to a real database. A missing variable should fail loudly at startup, not silently connect somewhere unexpected. (A SQLite default for quick demos is fine, but remove it for real projects.)
- Put `.env` in `.gitignore`, and commit an `.env.example` with fake values:

```text
# .env.example
DATABASE_URL=postgres://bookshelf:change-me@localhost:5432/bookshelf
```

- A password containing special characters such as `@`, `/` or `:` must be URL-encoded inside the URL (`@` becomes `%40`). A broken URL is a common cause of confusing "could not translate host name" errors.
- Production usually provides `DATABASE_URL` from the hosting platform. The same code works in every environment, which follows the twelve-factor idea of configuration in the environment.

### 4.3 Create the tables

```bash
python manage.py check --database default
python manage.py migrate
python manage.py dbshell
```

Inside `psql`, `\dt` should list your tables and `\d blog_post` should show the indexes and constraints from the earlier notes, including the check constraint and the functional unique index.

> [!note]
> Migrations written while using SQLite work unchanged on PostgreSQL. Django generates the SQL for the database that runs them. This is why you can switch an early-stage project with no migration edits.

### 4.4 What Django maps to

| Django field | PostgreSQL type |
|---|---|
| `CharField(max_length=n)` | `varchar(n)` |
| `TextField` | `text` |
| `IntegerField` / `BigIntegerField` | `integer` / `bigint` |
| `BigAutoField` (primary key) | `bigint` generated as identity |
| `DecimalField` | `numeric(max_digits, decimal_places)` (exact, no float errors) |
| `BooleanField` | `boolean` |
| `DateTimeField` | `timestamp with time zone` (with `USE_TZ = True`, values are stored in UTC) |
| `UUIDField` | `uuid` (native type) |
| `JSONField` | `jsonb` |

---

## 5. Switching an Existing Project from SQLite

```mermaid
flowchart TD
    A["Project works on SQLite"] --> B{"Is the data worth keeping?"}
    B -->|"No, development data"| C["Start the PostgreSQL server and create the database"]
    B -->|Yes| D["dumpdata from SQLite to a JSON file"]
    D --> C
    C --> E["Change DATABASES, install psycopg"]
    E --> F["python manage.py migrate"]
    F --> G{"Dumped data?"}
    G -->|Yes| H["loaddata, then check sequences"]
    G -->|No| I["Create a superuser and seed data"]
    H --> J["Run the test suite on PostgreSQL"]
    I --> J
```

For almost every project at this stage, the right move is the simple branch: start fresh, run `migrate`, create a superuser, and write a small seed script or fixture for development data. You rarely need to carry development rows over.

If you do need the data:

```bash
# 1. While still configured for SQLite
python manage.py dumpdata --natural-foreign --natural-primary \
    -e contenttypes -e auth.Permission -e admin.LogEntry -e sessions \
    --indent 2 > data.json

# 2. Switch DATABASES to PostgreSQL, then
python manage.py migrate
python manage.py loaddata data.json
```

Things that go wrong:

- **Signals fire during `loaddata`** with `raw=True`. This is why every `post_save` receiver in the signals note checks `raw`. A receiver that creates a `Profile` without that check would create duplicates or crash on load.
- **Sequences.** Rows loaded with explicit ids do not move PostgreSQL's id counter in every situation. If inserts later fail with `duplicate key value violates unique constraint ... (id)=(...) already exists`, reset the sequences:

```bash
python manage.py sqlsequencereset blog | python manage.py dbshell
```

(`loaddata` normally resets them for you, so this is a diagnostic fix, and it applies equally after any bulk import that supplies its own ids.)

- **Previously hidden data problems.** Data that SQLite accepted can be rejected by PostgreSQL: values longer than `max_length`, wrong types, or violated constraints. Fix those rows in the dump or in the source, not by weakening the schema.
- **Case-sensitivity changes.** Queries that relied on SQLite's case-insensitive `contains` now need `icontains`.

After switching, **run your whole test suite on PostgreSQL**. Differences surface there first.

---

## 6. Testing on PostgreSQL

Django's test runner creates a separate database named `test_<NAME>` (here `test_bookshelf`), runs the tests, and drops it.

```bash
python manage.py test
python manage.py test --keepdb        # reuse the test database between runs (faster)
python manage.py test --parallel      # run test classes in several processes
```

| Problem | Cause | Fix |
|---|---|---|
| `permission denied to create database` | The user lacks `CREATEDB` | `ALTER USER bookshelf CREATEDB;` |
| `database "test_bookshelf" already exists` | A previous run was interrupted | Answer "yes" to the prompt, or run with `--noinput` |
| Tests pass on SQLite and fail on PostgreSQL | A real behavior difference (case sensitivity, constraints, types) | Fix the code. The PostgreSQL result is the one that matters. |
| Locking and concurrency tests pass on SQLite | `select_for_update()` is ignored there | Run them on PostgreSQL with `TransactionTestCase` |

The split-settings layout from earlier notes still applies: `test.py` should point at PostgreSQL too (usually the same `DATABASE_URL` mechanism). In continuous integration, the pipeline starts a PostgreSQL service container, covered in the CI/CD phase.

---

## 7. PostgreSQL-Only Features

PostgreSQL features live in `django.contrib.postgres`. Add it to `INSTALLED_APPS` so its lookups and form pieces get registered:

```python
INSTALLED_APPS = [
    # ...
    "django.contrib.postgres",
]
```

### 7.1 `JSONField`

`JSONField` itself works on every database, but PostgreSQL stores it as `jsonb`, which can be queried and indexed deeply.

```python
class Post(models.Model):
    # ...
    metadata = models.JSONField(default=dict, blank=True)
```

```python
Post.objects.create(title="A", ..., metadata={"seo": {"title": "A"}, "featured": True, "tags": ["django", "orm"]})

Post.objects.filter(metadata__featured=True)                 # key lookup
Post.objects.filter(metadata__seo__title="A")                # nested key
Post.objects.filter(metadata__contains={"featured": True})   # containment (PostgreSQL)
Post.objects.filter(metadata__has_key="seo")
Post.objects.filter(metadata__has_any_keys=["seo", "og"])
Post.objects.filter(metadata__tags__contains=["django"])     # list containment
```

Index it for containment queries:

```python
from django.contrib.postgres.indexes import GinIndex

class Meta:
    indexes = [GinIndex(fields=["metadata"], name="blog_post_metadata_gin_idx")]
```

> [!tip] When to use JSON
> Use `JSONField` for data that is truly flexible or comes from outside (third-party webhook payloads, per-user settings, rarely queried extras). If you filter, sort or join on a value all the time, it deserves a real column. Real columns give you types, constraints, foreign keys and simpler queries.

### 7.2 `ArrayField`

```python
from django.contrib.postgres.fields import ArrayField

class Post(models.Model):
    # ...
    keywords = ArrayField(models.CharField(max_length=30), blank=True, default=list)
```

```python
Post.objects.filter(keywords__contains=["django"])          # has all of these
Post.objects.filter(keywords__overlap=["django", "orm"])    # has any of these
Post.objects.filter(keywords__len=3)
Post.objects.filter(keywords__0="django")                   # first element
```

Arrays are fine for small, simple lists that belong to one row. When the items are entities of their own (tags with a name page, authors with profiles), use a `ManyToManyField`. A relation gives you integrity and joins, which an array cannot.

### 7.3 Choosing a text-search tool

```mermaid
flowchart TD
    A["Search on text"] --> B{"What kind of match?"}
    B -->|"Exact value or starts with"| C["Plain B-tree index, startswith"]
    B -->|"Contains a substring, typos allowed"| D["Trigram: pg_trgm and GIN"]
    B -->|"Words and phrases, stemming, ranking"| E["Full-text search: SearchVector and SearchQuery"]
    B -->|"Huge scale, facets, relevance tuning"| F["Dedicated engine such as Elasticsearch or Meilisearch"]
```

### 7.4 Full-text search

Full-text search understands words, not substrings. With the `english` configuration it also knows that "running" and "run" share a root, ignores words like "the", and can rank results.

```python
from django.contrib.postgres.search import SearchQuery, SearchRank, SearchVector

vector = SearchVector("title", weight="A", config="english") + SearchVector(
    "body", weight="B", config="english"
)
query = SearchQuery("django tips", config="english", search_type="websearch")

results = (
    Post.objects.annotate(rank=SearchRank(vector, query))
    .filter(rank__gt=0.0, status=Post.Status.PUBLISHED)
    .order_by("-rank")
)
```

| Piece | Meaning |
|---|---|
| `SearchVector` | Turns columns into a searchable document. `weight` ("A" to "D") makes a title count more than a body. |
| `SearchQuery` | The user's search. `search_type="websearch"` accepts normal user syntax: quotes for phrases, `-word` to exclude, `or`. Other types are `plain`, `phrase` and `raw`. |
| `SearchRank` | A relevance score you can sort by |
| `config` | The language configuration (`english`, `simple`, and so on) |

`search_type="websearch"` is the best choice for a search box, because it does not raise errors on odd user input.

For speed, create a functional GIN index on the same expression, with the same `config`:

```python
class Meta:
    indexes = [
        GinIndex(
            SearchVector("title", "body", config="english"),
            name="blog_post_search_gin_idx",
        ),
    ]
```

The query must use the same expression and configuration for PostgreSQL to use that index. The simple lookup `Post.objects.filter(title__search="django")` also exists but is limited. For larger tables with heavy search, the next step is a stored `SearchVectorField` kept up to date and indexed. That is an optimization to reach for when measurements justify it.

### 7.5 Trigram search and `icontains`

The indexes note showed that `title__icontains="django"` cannot use a B-tree index. Trigram indexes fix that, and also give you typo-tolerant search.

First enable the `pg_trgm` extension **through a migration**:

```bash
python manage.py makemigrations blog --empty -n enable_trigram
```

```python
# blog/migrations/0009_enable_trigram.py
from django.contrib.postgres.operations import TrigramExtension
from django.db import migrations


class Migration(migrations.Migration):
    dependencies = [("blog", "0008_previous_migration")]
    operations = [TrigramExtension()]
```

Keep the migration number and dependency matching your own history. Then use it:

```python
from django.contrib.postgres.indexes import GinIndex
from django.contrib.postgres.search import TrigramSimilarity

class Meta:
    indexes = [
        GinIndex(
            fields=["title"],
            name="blog_post_title_trgm_idx",
            opclasses=["gin_trgm_ops"],
        ),
    ]
```

```python
Post.objects.filter(title__icontains="djang")       # can now use the trigram index
Post.objects.filter(title__trigram_similar="djnago")  # fuzzy: tolerates typos

Post.objects.annotate(sim=TrigramSimilarity("title", "djnago")) \
    .filter(sim__gt=0.3).order_by("-sim")
```

Extension notes:

- Creating an extension needs the right privilege. `pg_trgm` and `unaccent` are marked "trusted" in PostgreSQL 13 and newer, so the database owner can create them. Other extensions may need a superuser, and managed hosts have their own allow-lists.
- The test database is built by running migrations, so the extension is created there too. That is the reason to enable extensions in a migration and not by hand in `psql`.
- `UnaccentExtension` and the `unaccent` lookup (`name__unaccent__icontains="jose"` matching "José") work the same way.

### 7.6 Other features worth knowing

| Feature | What it gives you |
|---|---|
| `DISTINCT ON` | `Post.objects.order_by("author", "-created_at").distinct("author")` returns the latest post per author in one query |
| Range fields (`DateTimeRangeField`, `IntegerRangeField`, ...) | Store a whole interval in one column |
| `ExclusionConstraint` | Rules like "no two bookings of the same room may overlap in time" (usually with range fields and the `btree_gist` extension) |
| Deferrable constraints | `UniqueConstraint(..., deferrable=Deferrable.DEFERRED)` checks at the end of the transaction |
| `bulk_create(update_conflicts=True, ...)` | An upsert (`INSERT ... ON CONFLICT DO UPDATE`) in one statement. SQLite supports it in recent versions too. |
| Aggregates such as `ArrayAgg`, `StringAgg`, `JSONBAgg`, `BoolOr` | Collect values per group inside the database |
| `CITextField` | Case-insensitive text column (needs the `citext` extension) |
| Partial and covering indexes, `BrinIndex` | Covered in the previous note |

You do not need most of these on day one. The point of choosing PostgreSQL early is that they are available when a requirement shows up, without migrating to another database.

---

## 8. Connections

Opening a database connection is slow compared to running a query. Django's defaults are conservative: it opens a connection at the start of each request and closes it at the end.

### 8.1 Persistent connections

```python
DATABASES["default"]["CONN_MAX_AGE"] = 60            # reuse a connection for up to 60 seconds
DATABASES["default"]["CONN_HEALTH_CHECKS"] = True    # check a reused connection before using it
```

| Setting | Meaning |
|---|---|
| `CONN_MAX_AGE = 0` | The default. Close the connection after every request. |
| `CONN_MAX_AGE = 60` | Keep each worker's connection open for up to 60 seconds |
| `CONN_MAX_AGE = None` | Never close. Rarely a good idea. |
| `CONN_HEALTH_CHECKS = True` | Before reusing a connection, verify it still works. This avoids errors after the server or a proxy closed an idle connection. |

Each worker process or thread holds its own connection, so more connections stay open. PostgreSQL's `max_connections` defaults to 100. Eight application workers with threads can use more than you expect, so the number of connections is something to plan for before deployment.

### 8.2 Many connections: PgBouncer

When connection counts become a problem, put a pooler such as PgBouncer between Django and PostgreSQL. If it runs in **transaction pooling** mode, set:

```python
DATABASES["default"]["DISABLE_SERVER_SIDE_CURSORS"] = True
```

Django's `iterator()` uses server-side cursors on PostgreSQL, and those do not work across pooled transactions. Deployment and infrastructure are covered in later phases.

### 8.3 Built-in connection pool (Django 5.1 and newer)

With psycopg 3 and `psycopg[pool]` installed, Django can pool connections itself:

```python
DATABASES = {
    "default": {
        # ...
        "OPTIONS": {
            "pool": True,                       # default pool settings
            # or: "pool": {"min_size": 2, "max_size": 4, "timeout": 10},
        },
    }
}
```

Points to remember:

- The pool lives **inside each worker process**. A deployment with 4 workers and `max_size = 4` can open 16 connections.
- Use pooling **or** `CONN_MAX_AGE` persistent connections, not both. Leave `CONN_MAX_AGE` at 0 when using `pool`.
- It needs psycopg 3. It is not available with psycopg2.

### 8.4 SSL

Managed databases usually require encrypted connections:

```python
DATABASES["default"]["OPTIONS"] = {"sslmode": "require"}
```

Or put `?sslmode=require` at the end of `DATABASE_URL`.

---

## 9. Backups and Housekeeping

A database you cannot restore is not a database you can rely on.

```bash
pg_dump -h localhost -U bookshelf -Fc bookshelf > bookshelf.dump     # custom-format backup
pg_restore -h localhost -U bookshelf -d bookshelf_restored bookshelf.dump
```

| Habit | Why |
|---|---|
| Back up before risky migrations | A migration that drops or rewrites data cannot always be reversed |
| Test your restores | An untested backup is a guess |
| Keep a volume for your Docker database | Containers are disposable, data is not |
| Run `ANALYZE` after bulk loads | Fresh statistics give good query plans (see the previous note) |
| Use the managed database's automated backups in production | Point-in-time recovery, covered in the deployment phase |

Autovacuum, which cleans up dead rows, is on by default and normally needs no attention at this stage.

---

## 10. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Developing on SQLite, deploying on PostgreSQL | Bugs that only appear in production (locking, case sensitivity, `max_length`, types) | Use PostgreSQL from the start |
| Committing the database password in `settings.py` | Credentials in Git history | `DATABASE_URL` in an environment variable, `.env` in `.gitignore` |
| Special characters in a `DATABASE_URL` password | Connection errors, "could not translate host name" | URL-encode the password |
| Installing `psycopg2` from source | `pg_config executable not found` | `psycopg[binary]` |
| `connection refused` | Server not running, wrong host or port, port taken by another instance | `docker compose ps`, check `HOST` and `PORT` |
| `password authentication failed` | Wrong credentials, or the Docker variables were changed after the volume was created | Fix the URL, or recreate the volume with `down -v` |
| `database "bookshelf" does not exist` | The database was never created | `CREATE DATABASE`, or fix `POSTGRES_DB` |
| `relation "blog_post" does not exist` | Migrations not applied to this database | `python manage.py migrate` |
| `permission denied to create database` when testing | User lacks `CREATEDB` | `ALTER USER ... CREATEDB` |
| Running Docker PostgreSQL without a volume | Data lost when the container is removed | Mount a named volume |
| Enabling an extension by hand in `psql` | Fresh and test databases lack it | `TrigramExtension()` and similar operations in a migration |
| Using `icontains` on a big table and expecting an index to help | Full table scan | Trigram GIN index or full-text search |
| Using `JSONField` for data you filter on constantly | Awkward queries, no foreign keys or constraints | Make it real columns |
| Using `ArrayField` for related entities | No integrity, hard to join | `ManyToManyField` |
| `duplicate key ... (id)=(N) already exists` after an import | Sequence behind the data | `sqlsequencereset` |
| `CONN_MAX_AGE = None` with many workers | Connections exhausted | Use a finite value, a pool, or PgBouncer |
| Combining `pool` with `CONN_MAX_AGE` | Conflicting connection management | Pick one |
| Running only SQLite-based tests for locking code | `select_for_update()` is ignored, tests pass falsely | Test on PostgreSQL |

---

## 11. Practice Exercises

- Start PostgreSQL with the Docker Compose file, then connect with `psql` and list the databases with `\l`.
- Install `psycopg[binary]`, move the connection details into `DATABASE_URL`, and make Django read it through django-environ or dj-database-url.
- Add `.env` to `.gitignore` and commit an `.env.example` with fake values.
- Run `migrate` against PostgreSQL, then use `\d blog_post` to find the indexes, the check constraint and the functional unique index from the earlier notes.
- Run `python manage.py check --database default` and `python manage.py dbshell` and confirm both work.
- Run your whole test suite on PostgreSQL and fix whatever differs from SQLite.
- Dump data from a SQLite project with `dumpdata`, load it into PostgreSQL with `loaddata`, and then create a new object to confirm the id sequence is healthy.
- Break the connection on purpose in five ways (wrong password, wrong port, wrong database name, server stopped, migrations not run). Write down the error message for each.
- Add a `JSONField` called `metadata` to `Post`, create posts with different metadata, and try `contains`, `has_key` and nested key lookups. Add a `GinIndex` and read the plan with `.explain()`.
- Add an `ArrayField` of keywords and try `contains`, `overlap` and `len`.
- Enable `pg_trgm` with `TrigramExtension()`, add a trigram GIN index on `title`, and compare `.explain(analyze=True)` for `title__icontains` with and without it on 200,000 rows.
- Build a search view that uses `SearchVector`, `SearchQuery(search_type="websearch")` and `SearchRank`, and add a matching functional `GinIndex`.
- Use `distinct("author")` to fetch the latest post for each author in one query.
- Set `CONN_MAX_AGE = 60` and `CONN_HEALTH_CHECKS = True`, then watch the number of connections with `SELECT count(*) FROM pg_stat_activity;` while sending requests.
- Take a backup with `pg_dump`, drop and recreate the database, and restore it with `pg_restore`.

---

## 12. Resources

- Django docs, databases (PostgreSQL notes): https://docs.djangoproject.com/en/5.2/ref/databases/#postgresql-notes
- Django docs, `django.contrib.postgres`: https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/
- Django docs, PostgreSQL full-text search: https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/search/
- Django docs, PostgreSQL fields (`ArrayField`, range fields): https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/fields/
- Django docs, PostgreSQL indexes: https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/indexes/
- Django docs, PostgreSQL operations (extensions, concurrent indexes): https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/operations/
- Django docs, settings (`DATABASES`): https://docs.djangoproject.com/en/5.2/ref/settings/#databases
- Django docs, `JSONField`: https://docs.djangoproject.com/en/5.2/topics/db/queries/#querying-jsonfield
- psycopg 3 documentation: https://www.psycopg.org/psycopg3/docs/
- PostgreSQL documentation: https://www.postgresql.org/docs/current/
- PostgreSQL docs, `pg_trgm`: https://www.postgresql.org/docs/current/pgtrgm.html
- PostgreSQL docs, backup and restore: https://www.postgresql.org/docs/current/backup.html
- Official PostgreSQL Docker image: https://hub.docker.com/_/postgres
- dj-database-url: https://github.com/jazzband/dj-database-url
- django-environ docs: https://django-environ.readthedocs.io/
- The Twelve-Factor App, configuration: https://12factor.net/config

---

## Summary

> [!success] Key takeaways
> - Use PostgreSQL from the start. Developing on the same engine as production removes a whole class of bugs: ignored `select_for_update()`, unenforced `max_length`, loose types and case-sensitivity differences.
> - Run the server in Docker with a named volume (or install it natively), and install the driver with `psycopg[binary]`. Prefer psycopg 3.
> - Describe the connection with one `DATABASE_URL` environment variable, parsed by django-environ or dj-database-url. Never commit credentials, and URL-encode special characters in passwords.
> - Migrations are database-independent, so switching an early project means changing `DATABASES` and running `migrate`. Reload data with `dumpdata` and `loaddata` only if it is worth keeping, and check id sequences afterwards.
> - Run the test suite on PostgreSQL. The test user needs `CREATEDB`, and `--keepdb` and `--parallel` speed things up.
> - Add `django.contrib.postgres` to use PostgreSQL-specific features. Enable extensions such as `pg_trgm` through migrations, not by hand.
> - `JSONField` (with `GinIndex`) suits flexible data, `ArrayField` suits small simple lists, and real columns and relations suit everything you query constantly.
> - For text search: B-tree for exact and prefix matches, trigram GIN indexes for substring and typo-tolerant matches, full-text search (`SearchVector`, `SearchQuery`, `SearchRank`) for words, phrases and ranking.
> - Connections are limited. Use `CONN_MAX_AGE` with `CONN_HEALTH_CHECKS`, or the built-in psycopg 3 pool (not both), and PgBouncer when needed. Disable server-side cursors behind transaction pooling.
> - Back up with `pg_dump`, test the restore, and always keep data on a volume.

---