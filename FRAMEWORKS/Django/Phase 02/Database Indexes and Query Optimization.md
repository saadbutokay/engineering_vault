> [!abstract] Goal
> Understand what a database index is, when it helps and when it does not, how to declare every kind of index in Django, and how to find slow queries with django-debug-toolbar and `.explain()`. By the end you should be able to measure a slow query, read its plan, fix it, and prove the fix worked.

---
## 1. What an Index Is

An index is a separate data structure the database keeps next to a table so it can find rows without reading the whole table. It works like the index at the back of a book: instead of reading every page to find "transactions", you look it up and jump to the right pages.

Without an index, the database does a **sequential scan**: it reads every row and checks the condition. With an index, it walks a small sorted tree (a **B-tree** by default) and jumps straight to the matching rows.

```mermaid
flowchart LR
    Q["WHERE status = 'draft'"] --> P{"Index on status?"}
    P -->|No| S["Sequential scan: read all rows, keep matches"]
    P -->|Yes| I["Index scan: walk B-tree, fetch matching rows only"]
    S --> R["Result"]
    I --> R
```

An index is not free:

| Benefit | Cost |
|---|---|
| Faster `WHERE`, `JOIN` and `ORDER BY` on the indexed columns | Every `INSERT`, `UPDATE` and `DELETE` must also update each index |
| Can enforce uniqueness | Takes disk space and memory |
| Can avoid a sort | More indexes means slower writes and slower migrations |

Rule of thumb: index to match the queries you actually run, not every column.

> [!note] Running example
> We keep using the `Post` model, including the `published_at` field and `Meta.indexes` from the model methods note. Plans and timings in this note come from PostgreSQL. SQLite shows the same ideas with different output, and PostgreSQL setup is the next topic. The plan outputs shown here are simplified and illustrative. Your numbers will differ.

---

## 2. Indexes Django Creates for You

| Source | Index created |
|---|---|
| Primary key (`id`) | Yes |
| `unique=True` | Yes (a unique index) |
| `ForeignKey` and `OneToOneField` | Yes (`db_index=True` is the default for foreign keys) |
| `SlugField` | Yes (`db_index=True` is its default) |
| `UniqueConstraint` | Yes (a unique index, including functional and partial ones) |
| `ManyToManyField` | The hidden through table gets indexes on both foreign keys, plus a unique constraint on the pair |
| Plain `CharField`, `DateTimeField`, `BooleanField`, and so on | **No** |

So `Post.objects.filter(author=user)` is already indexed, but `Post.objects.filter(status="draft")` and `order_by("-published_at")` are not, unless you add an index.

> [!note] PostgreSQL extra
> For a `CharField` or `TextField` with `db_index=True` or `unique=True`, Django on PostgreSQL also creates a second index with the suffix `_like`. It uses the `varchar_pattern_ops` or `text_pattern_ops` operator class so `LIKE 'abc%'` and `startswith` lookups can use an index. You will see these in migrations and in `\d blog_post`.

---

## 3. Declaring Indexes

### 3.1 `db_index=True` on a field

```python
class Post(models.Model):
    status = models.CharField(max_length=10, db_index=True)
```

The simplest form: one column, default settings. Use it for a single field that you filter on often.

### 3.2 `Meta.indexes`

Everything else goes in `Meta.indexes` with `models.Index`:

```python
class Meta:
    indexes = [
        models.Index(fields=["status", "-published_at"], name="blog_post_status_pub_idx"),
        models.Index(fields=["author", "-created_at"], name="blog_post_author_created_idx"),
    ]
```

| Argument | Meaning |
|---|---|
| `fields` | Columns to index. A leading `-` means descending order in the index. |
| `name` | Index name. Must be unique across the whole database and at most 30 characters. Required for every index except a plain `fields=` index (Django generates one then). Set it explicitly anyway, so migrations stay stable and readable. |
| `condition` | `Q(...)`: a **partial** index covering only matching rows |
| `include` | Extra columns stored in the index (a **covering** index) |
| `opclasses` | PostgreSQL operator classes such as `text_pattern_ops`. Needs a `name`. |
| positional expressions | A **functional** index, such as `Lower("title")` |

> [!tip]
> In an abstract base class, use `%(app_label)s_%(class)s_...` in index names so each child model gets a unique name.

### 3.3 Which queries each index serves

| Query | Index that fits |
|---|---|
| `filter(status="published").order_by("-published_at")` | `["status", "-published_at"]` |
| `filter(author=u).order_by("-created_at")` | `["author", "-created_at"]` |
| `filter(post=p, is_approved=True).order_by("created_at")` on `Comment` | `["post", "is_approved", "created_at"]` |
| `filter(published_at__gte=...)` for a date range | `["published_at"]` |

---

## 4. Composite Indexes and Column Order

A composite index covers several columns, and **the order matters**. The database can use an index from its left side only (the *leftmost prefix rule*).

An index on `(status, published_at)` can serve:

| Query filters on | Uses the index? |
|---|---|
| `status` | Yes |
| `status` and `published_at` | Yes (best case) |
| `status` with `order_by("published_at")` | Yes (no extra sort) |
| `published_at` only | Usually no, because the first column is missing |

How to choose the order:

1. Put columns compared with **equality** first (`status="published"`).
2. Put the **range or sort** column last (`published_at__gte`, `order_by("-published_at")`).
3. Among equality columns, put the more selective one first when queries vary.
4. Match the sort direction. An index on `(status, -published_at)` serves `ORDER BY status, published_at DESC` directly. (PostgreSQL can also scan an index backwards, so a pure reverse order often works with either direction.)

An index on `(a, b)` makes a separate index on `(a)` redundant. The same goes for a foreign key: if you add `["author", "-created_at"]`, the automatic index on `author` is now mostly redundant. Django still creates it unless you set `db_index=False` on the field. Dropping it is a small optimization that is rarely worth the risk early on.

---

## 5. Partial, Functional and Covering Indexes

### 5.1 Partial index (`condition`)

Index only the rows you query. Smaller, faster to maintain, and fits "hot subset" queries.

```python
from django.db.models import Q

models.Index(
    fields=["author", "-created_at"],
    condition=Q(status="draft"),
    name="blog_post_drafts_idx",
)
```

This serves "show my drafts, newest first":

```python
Post.objects.filter(author=user, status="draft").order_by("-created_at")
```

The database uses a partial index only when the query's `WHERE` clause clearly implies the index condition. The query above includes `status="draft"` literally, so it qualifies. A partial index is also the right answer for a low-cardinality column, such as a rare `is_active=False`, where a full index on a boolean would be nearly useless.

### 5.2 Functional index (expressions)

Index the result of a function, not the raw column:

```python
from django.db.models.functions import Lower

models.Index(Lower("title"), name="blog_post_lower_title_idx")
```

It helps only when the query uses the same expression:

```python
Post.objects.annotate(title_lower=Lower("title")).filter(title_lower="django tips")
```

A plain index on `title` does **not** help a query that wraps `title` in a function.

> [!tip]
> The `UniqueConstraint(Lower("title"), "author", ...)` from the model methods note already creates a unique functional index on `(lower(title), author)`. Because of the leftmost prefix rule, it also serves lookups by `Lower("title")` alone, so a separate index would be redundant.

### 5.3 Covering index (`include`)

```python
models.Index(
    fields=["author", "-published_at"],
    include=["title"],
    name="blog_post_author_pub_cov_idx",
)
```

`include` stores extra columns in the index without using them for sorting. If a query needs only indexed and included columns, PostgreSQL can answer it with an **Index Only Scan** and never touch the table. This is mainly a PostgreSQL feature, and it is a fine-tuning tool for very hot read queries. Skip it until measurements justify it.

### 5.4 Operator classes (`opclasses`)

```python
models.Index(
    fields=["title"],
    opclasses=["text_pattern_ops"],
    name="blog_post_title_pattern_idx",
)
```

Makes `LIKE 'abc%'` (`startswith`) use an index on databases that do not use the plain `C` collation. It is PostgreSQL only.

---

## 6. PostgreSQL-Specific Index Types

B-tree handles equality, ranges and sorting. Other index types handle other questions. They live in `django.contrib.postgres.indexes`.

| Index | Good for |
|---|---|
| `GinIndex` | `JSONField` containment, `ArrayField`, full-text search vectors, trigram search |
| `GistIndex` | Geometric data, ranges, nearest-neighbor, trigram search |
| `BrinIndex` | Huge tables where values correlate with row order, such as an append-only `created_at` column. Tiny but approximate. |
| `HashIndex` | Equality lookups only |
| `BTreeIndex` | The default type, listed for completeness |

```python
from django.contrib.postgres.indexes import GinIndex

class Meta:
    indexes = [
        GinIndex(fields=["metadata"], name="blog_post_metadata_gin_idx"),   # JSONField
    ]
```

> [!important] `icontains` and plain indexes
> `title__icontains="django"` becomes `UPPER(title) LIKE UPPER('%django%')`. A leading wildcard cannot use a B-tree index, so a plain index on `title` does nothing. The PostgreSQL answer is a trigram GIN index (`pg_trgm` extension and `gin_trgm_ops`) or full-text search. Both are covered with the PostgreSQL-specific features in the next topic.

---

## 7. When an Index Does Not Help

| Situation | Why the index is ignored or useless |
|---|---|
| Table has few rows | A sequential scan is cheaper, and the planner knows it |
| Filter matches a large share of the table (for example 90% of rows) | Reading the index plus the table costs more than a plain scan |
| Low-selectivity column such as a boolean | Splits rows into two huge halves. Use a partial index instead. |
| `icontains`, `endswith`, `LIKE '%x'` | Leading wildcard, B-tree cannot be used |
| Function on the column (`Lower(title)`, `__date`, `__year`) that the index does not contain | The indexed value is not what the query compares |
| Query asks for different columns than the index leads with | Leftmost prefix rule |
| Stale statistics | The planner thinks the table is tiny. Run `ANALYZE`. |
| Large `OFFSET` | Rows are still read and then thrown away |

Two Django-specific traps:

- `__date="2025-01-15"` and `__year=2025` wrap the column in a function or a cast. Prefer a range: `published_at__gte=start, published_at__lt=end`, which can use an index on `published_at`.
- `order_by("?")` sorts the whole table by a random value. Never use it on a big table.

---

## 8. Measure First, Then Fix

Guessing which query is slow and adding indexes everywhere is the most common mistake. Use this loop:

```mermaid
flowchart TD
    A["Page or endpoint feels slow"] --> B["Count queries and find the slow ones (debug toolbar, logs)"]
    B --> C{"Too many queries?"}
    C -->|Yes| D["Fix N+1: select_related, prefetch_related, annotate"]
    C -->|No| E["Take the slow SQL and run .explain(analyze=True)"]
    D --> B
    E --> F{"Seq Scan or big Sort on a large table?"}
    F -->|Yes| G["Add or adjust an index, or rewrite the query"]
    F -->|No| H["Fetch fewer rows and columns, cache, or redesign"]
    G --> I["Re-run explain and re-measure"]
    H --> I
    I --> J{"Fast enough?"}
    J -->|No| B
    J -->|Yes| K["Done: keep the index only if it earned its cost"]
```

Two kinds of problems exist, and they need different fixes:

| Problem | Symptom | Fix |
|---|---|---|
| Too many queries (N+1) | Dozens or hundreds of fast queries per page | `select_related`, `prefetch_related`, annotations (covered in the earlier query optimization note) |
| Slow individual query | One query takes tens or hundreds of milliseconds | Index, better query, fewer columns or rows |

---

## 9. Seeing Queries

### 9.1 In the shell and in tests

```python
qs = Post.objects.filter(status="published").order_by("-published_at")[:10]
print(qs.query)        # the SQL Django will run (parameters shown for reading, not for copy-paste)
```

Count queries around a block:

```python
from django.db import connection
from django.test.utils import CaptureQueriesContext

with CaptureQueriesContext(connection) as ctx:
    list(Post.objects.select_related("author")[:20])

print(len(ctx))                 # number of queries
for q in ctx.captured_queries:
    print(q["time"], q["sql"])
```

In a test, lock the count in so a future change cannot silently bring back N+1:

```python
def test_post_list_query_count(self):
    with self.assertNumQueries(2):
        self.client.get(reverse("blog:post_list"))
```

### 9.2 Logging every SQL statement

With `DEBUG = True`, the `django.db.backends` logger prints each query:

```python
# config/settings/dev.py
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "loggers": {
        "django.db.backends": {"handlers": ["console"], "level": "DEBUG"},
    },
}
```

It is noisy, so turn it on only when investigating. It logs nothing when `DEBUG = False`.

### 9.3 Slow queries in the database itself

PostgreSQL can log statements slower than a threshold (`log_min_duration_statement`), and the `pg_stat_statements` extension tracks the total time of each query shape. These are the production tools. Deployment and monitoring are covered in later phases.

---

## 10. django-debug-toolbar

The toolbar is a panel on the side of every HTML page in development. Its SQL panel is the quickest way to spot N+1 queries and slow statements.

### 10.1 Install

```bash
uv add --dev django-debug-toolbar
```

(With plain pip, use `python -m pip install django-debug-toolbar`.)

### 10.2 Configure (development settings only)

```python
# config/settings/dev.py
from .base import *

INSTALLED_APPS += ["debug_toolbar"]
MIDDLEWARE.insert(0, "debug_toolbar.middleware.DebugToolbarMiddleware")
INTERNAL_IPS = ["127.0.0.1"]
```

```python
# config/urls.py
from django.conf import settings
from django.urls import include, path

urlpatterns = [
    # your routes
]

if settings.DEBUG:
    urlpatterns += [path("__debug__/", include("debug_toolbar.urls"))]
```

Requirements and gotchas:

- `django.contrib.staticfiles` must be installed and `STATIC_URL` set, and your template engine needs `APP_DIRS = True`. The default project already satisfies both.
- The toolbar appears only when `DEBUG = True`, the request IP is in `INTERNAL_IPS`, and the response is HTML containing a closing `</body>` tag.
- Inside Docker the browser's address is not `127.0.0.1` from the container's point of view. Add the gateway address, or use a `SHOW_TOOLBAR_CALLBACK` in `DEBUG_TOOLBAR_CONFIG`.
- Keep it **out of production and test settings**. A toolbar left in `base.py` is a security and performance risk.
- It does not render for JSON responses, so it is of little use for API endpoints. Use `CaptureQueriesContext`, `assertNumQueries` or logging there.

### 10.3 What to look at

| Panel | What it tells you |
|---|---|
| SQL | Number of queries, total time, each statement, **duplicated** and **similar** query warnings, a stack trace showing which line ran each query, and an EXPLAIN button for `SELECT` queries |
| Time | Total request time and CPU time |
| Templates | Which templates rendered, and the context passed |
| Cache | Cache hits and misses (caching comes in a later phase) |
| Signals | Which signals fired and their receivers |
| Profiling | Function-level profile (disabled by default because it is slow) |

How to read the SQL panel:

1. Look at the query count first. More than 10 to 20 on a simple page is a smell.
2. Look for the **duplicate** and **similar** flags. "Similar: 25" on a list page is the signature of N+1.
3. Open the stack trace for a repeated query to find the line (often a template access like `post.author.username`).
4. Sort by time. Click EXPLAIN on the slowest statement.

> [!tip]
> The toolbar is for finding problems. Use `assertNumQueries` to keep them from coming back.

---

## 11. `.explain()` and Reading Query Plans

`QuerySet.explain()` asks the database how it will run a query, without you writing SQL.

```python
qs = Post.objects.filter(status="published").order_by("-published_at")[:10]
print(qs.explain())
print(qs.explain(analyze=True, buffers=True))
```

| Option (PostgreSQL) | Effect |
|---|---|
| none | Shows the **estimated** plan. The query is not run. |
| `analyze=True` | Actually **runs** the query and adds real timings and row counts |
| `buffers=True` | With `analyze`, shows how many pages came from cache versus disk |
| `verbose=True` | Adds column lists and more detail |
| `costs`, `timing`, `summary`, `settings`, `wal` | Further switches (some need PostgreSQL 12+) |
| `format="json"` | Also `"yaml"`, `"xml"`, or `"text"` (the default) |

> [!warning]
> `analyze=True` really executes the query, so a heavy query costs real time and load. Be careful on a production database, and prefer a copy or a replica.

SQLite supports `.explain()` too (it runs `EXPLAIN QUERY PLAN`) but accepts no options, and its output uses words like `SCAN` and `SEARCH ... USING INDEX`.

### 11.1 A plan, line by line

Illustrative output for a table with an index on `(status, published_at DESC)`:

```text
Limit  (cost=0.42..1.60 rows=10 width=180) (actual time=0.030..0.045 rows=10 loops=1)
  ->  Index Scan using blog_post_status_pub_idx on blog_post
        (cost=0.42..10520.10 rows=90000 width=180) (actual time=0.028..0.040 rows=10 loops=1)
        Index Cond: ((status)::text = 'published'::text)
Planning Time: 0.120 ms
Execution Time: 0.070 ms
```

How to read it:

- A plan is a **tree**. The most indented nodes run first, and their results feed the nodes above them.
- `cost=start..total` is the planner's guess in arbitrary units. Compare costs between plans, not against seconds.
- `rows=` is the estimate. With `analyze`, `actual ... rows=` is the truth. A big gap between the two means stale statistics (run `ANALYZE`) or a skewed column.
- `loops=` says how many times the node ran. Real time for a node is roughly `actual time x loops`.
- `Index Cond` and `Filter` show the conditions. `Rows Removed by Filter: 900000` means rows were read and then discarded, which is wasted work.
- `Execution Time` at the bottom is the number to compare before and after a change.

### 11.2 Common plan nodes

| Node | Meaning | Is it bad? |
|---|---|---|
| Seq Scan | Reads every row of the table | Fine on small tables. A red flag when it filters a few rows out of a large table. |
| Index Scan | Walks the index and fetches matching rows | Usually good |
| Index Only Scan | Answers from the index alone | Best case (needs a covering index and a vacuumed table) |
| Bitmap Index Scan + Bitmap Heap Scan | Collects matching row locations, then reads them in table order | Good for medium selectivity |
| Sort | Sorts rows in memory or on disk | Red flag when large. `Sort Method: external merge Disk` means it spilled to disk. |
| Nested Loop | For each row on one side, look up the other | Great with an index lookup inside, terrible with a Seq Scan inside and many loops |
| Hash Join / Merge Join | Join strategies for larger sets | Normal |
| Limit | Stops early after N rows | Good. An ordered index plus `LIMIT` is the fast path for "latest N". |

> [!important] A Seq Scan is not automatically a bug
> If the table is small or the query needs most rows, the planner is right to scan it. The question is whether the plan is slow *and* a better plan exists. To test whether an index could be used, you can run `SET enable_seqscan = off;` in a **development** session and compare. Treat it as a diagnostic only, never as a setting to keep.

### 11.3 Realistic test data

An index on a 50-row table proves nothing, since the planner will scan it anyway. Load realistic volume in development:

```python
from datetime import timedelta
from django.db import connection
from django.utils import timezone

now = timezone.now()
posts = [
    Post(
        title=f"Post {i}",
        slug=f"post-{i}",
        body="Lorem ipsum",
        author=user,
        status=Post.Status.PUBLISHED if i % 10 else Post.Status.DRAFT,
        published_at=now - timedelta(minutes=i) if i % 10 else None,
    )
    for i in range(200_000)
]
Post.objects.bulk_create(posts, batch_size=5_000)

with connection.cursor() as cursor:
    cursor.execute("ANALYZE blog_post")      # refresh planner statistics
```

`bulk_create()` skips `save()`, so the slug and `published_at` are set by hand, which also keeps the check constraint satisfied. Each title is unique, so the unique-title constraint holds.

---

## 12. Worked Example: Before and After

The query behind a "latest posts" page:

```python
qs = Post.objects.filter(status="published").order_by("-published_at")[:10]
```

**Step 1: measure without a matching index.** (Temporarily remove the composite index from `Meta.indexes` and migrate.)

```text
Limit  (actual time=95.1..95.2 rows=10 loops=1)
  ->  Sort  (actual time=95.1..95.1 rows=10 loops=1)
        Sort Key: published_at DESC
        Sort Method: top-N heapsort  Memory: 27kB
        ->  Seq Scan on blog_post  (actual time=0.02..61.3 rows=180000 loops=1)
              Filter: ((status)::text = 'published'::text)
              Rows Removed by Filter: 20000
Execution Time: 95.3 ms
```

Reading it: the database read all 200,000 rows, kept 180,000, sorted them, and returned 10.

**Step 2: add the index that matches the query.**

```python
models.Index(fields=["status", "-published_at"], name="blog_post_status_pub_idx")
```

**Step 3: measure again.**

```text
Limit  (actual time=0.03..0.05 rows=10 loops=1)
  ->  Index Scan using blog_post_status_pub_idx on blog_post
        (actual time=0.03..0.04 rows=10 loops=1)
        Index Cond: ((status)::text = 'published'::text)
Execution Time: 0.07 ms
```

The index delivers rows already sorted, and `LIMIT` stops after 10. There is no sort and no scan of the whole table. That is the typical shape of a good fix: the index matches the filter **and** the sort of the query.

---

## 13. Other Query Optimization Levers

An index is only one tool. Many slow pages are fixed by asking the database for less.

| Technique | Use it when | Notes |
|---|---|---|
| `select_related`, `prefetch_related` | Related objects are used in a loop or template | The N+1 fix from the earlier query optimization note |
| `only()`, `defer()` | You need few columns of a wide model | Touching a deferred field later triggers one extra query per object |
| `values()`, `values_list()` | You need data, not model instances | No model overhead. Great for exports and JSON. |
| `exists()` | You only need yes or no | Cheaper than `count()` or `len()` |
| `count()` | You only need the number | Cheaper than `len(queryset)`, which loads every row |
| `iterator(chunk_size=2000)` | Looping over a huge queryset once | Avoids caching every instance in memory |
| `bulk_create()`, `bulk_update()` | Writing many rows | One or few queries instead of one per row (skips `save()` and signals) |
| `update()`, `delete()` on a queryset | Changing or removing many rows | One statement. `update()` skips `save()` and signals. |
| `in_bulk()` | Fetching many objects by id into a dict | One query instead of many `get()` calls |
| `annotate()` / `aggregate()` | Counting, summing, averaging | Do the math in the database, not in a Python loop |
| Keyset pagination | Deep paging through a large table | `filter(published_at__lt=last_seen)` instead of a big `OFFSET`. Add `id` as a tie-breaker if timestamps can repeat. |
| Cache | Expensive result that rarely changes | Covered in a later phase |

Details worth remembering:

- **Evaluate once.** A queryset caches its results after the first evaluation. Reuse the same queryset object instead of rebuilding it. In templates, `{% if posts %}` evaluates the whole queryset, while `.exists()` does not.
- **`iterator()` and PostgreSQL pooling.** `iterator()` uses server-side cursors on PostgreSQL. If you run behind PgBouncer in transaction pooling mode, set `DISABLE_SERVER_SIDE_CURSORS: True` in `DATABASES`.
- **`count()` on huge tables** is not free on PostgreSQL, because it scans an index or the table. For paginated lists on very large tables, consider not showing exact totals.
- **Default `Meta.ordering`** adds an `ORDER BY` to every query. Clear it with `.order_by()` when order does not matter, for example before `count()` or `exists()` on large tables.
- **Connection handling** (persistent connections and pooling) affects latency under load. It belongs with the PostgreSQL and performance topics.

---

## 14. Adding Indexes Safely on a Live Table

A normal `CREATE INDEX` on PostgreSQL blocks writes to the table until it finishes. On a big, busy table that means an outage. PostgreSQL can build an index `CONCURRENTLY`, which does not block writes but takes longer and cannot run inside a transaction.

Django has operations for this in `django.contrib.postgres.operations`:

```python
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations, models


class Migration(migrations.Migration):
    atomic = False        # required: CONCURRENTLY cannot run inside a transaction

    dependencies = [("blog", "0007_post_published_at")]

    operations = [
        AddIndexConcurrently(
            model_name="post",
            index=models.Index(
                fields=["author", "-published_at"],
                name="blog_post_author_pub_idx",
            ),
        ),
    ]
```

Workflow:

1. Add the index to `Meta.indexes`.
2. Run `makemigrations`.
3. Edit the generated migration: replace `AddIndex` with `AddIndexConcurrently`, and add `atomic = False`.
4. Use `RemoveIndexConcurrently` the same way when dropping an index.

> [!warning]
> If a concurrent build fails or is interrupted, PostgreSQL can leave behind an **invalid** index. Drop it and run the migration again. Also keep an index migration in its own migration file, because `atomic = False` removes the transaction safety net for every other operation in that file.

On small tables and in development, plain `AddIndex` is fine.

---

## 15. Finding Unused and Redundant Indexes

Each index slows every write, so remove the ones that never help. After the application has run under realistic traffic for a while, ask PostgreSQL:

```sql
SELECT relname AS table_name,
       indexrelname AS index_name,
       idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC, pg_relation_size(indexrelid) DESC;
```

- `idx_scan = 0` means the index has not been used since statistics were last reset.
- Do **not** drop primary key or unique indexes. They enforce rules even if no query reads them.
- Statistics reset on some operations, and rare reports (month-end jobs) may be the only user of an index. Check before dropping.
- An index whose columns are a prefix of another index (`(a)` versus `(a, b)`) is usually redundant.

---

## 16. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Optimizing without measuring | Wasted effort, extra indexes | Count queries, then `.explain()` the slow one |
| Indexing every column | Slow writes, large database | Index to match real queries |
| Index columns in the wrong order | Index unused | Equality columns first, then range or sort column |
| Testing on a tiny table | Planner picks a Seq Scan, you conclude the index is useless | Load realistic data and run `ANALYZE` |
| Expecting an index to help `icontains` | Still a full scan | Trigram GIN index or full-text search |
| Filtering with `__date` or `__year` | Function on the column blocks the index | Use `__gte` and `__lt` ranges |
| Functional index without the matching expression in the query | Index ignored | Query with the same function |
| Partial index with a query that does not mention the condition | Index ignored | Include the condition in the filter |
| Index on a boolean | Almost no benefit | Partial index on the rare value |
| Duplicate index names | Migration errors | Unique, descriptive names |
| Index names longer than 30 characters | System check error | Shorten the name |
| Running `explain(analyze=True)` carelessly in production | Heavy query actually runs | Use a replica or a copy |
| Plain `AddIndex` on a huge live table | Writes blocked during the build | `AddIndexConcurrently` with `atomic = False` |
| Leaving the debug toolbar in base or production settings | Information leak and slowdown | Dev settings only |
| Ignoring the "similar queries" warning | N+1 stays | Fix with `select_related` or `prefetch_related`, then add `assertNumQueries` |
| Using `order_by("?")` | Sorts the whole table | Pick random ids another way |
| Using `len(qs)` to count | Loads every row | `qs.count()` |
| Dropping an index because `idx_scan` is 0 on a unique or primary key index | Rule no longer enforced | Never drop those |

---

## 17. Practice Exercises

- Install django-debug-toolbar in `dev.py`, open the post list page, and note the number of queries and any duplicate warnings.
- Create a list page that prints `post.author.username` and `post.category.name` without `select_related`. Find the N+1 in the SQL panel, fix it, and lock the query count in with `assertNumQueries`.
- Load 200,000 posts with `bulk_create()` and run `ANALYZE`.
- Run `.explain(analyze=True)` on `Post.objects.filter(status="published").order_by("-published_at")[:10]` with and without the `(status, -published_at)` index. Record both execution times.
- Run `.explain()` on `Post.objects.filter(published_at__date="2025-01-15")` and on the equivalent `__gte` and `__lt` range. Compare the plans.
- Create a partial index for drafts and prove that a query for published posts does not use it.
- Create a functional index on `Lower("title")` and write a query that uses it. Then write one that does not, and compare.
- Run `title__icontains` on 200,000 rows and read the plan. Note that it uses a Seq Scan.
- Write a migration that uses `AddIndexConcurrently`, with `atomic = False`, and apply it on PostgreSQL.
- Run the `pg_stat_user_indexes` query and list which indexes have never been scanned.
- Compare `len(Post.objects.all())`, `Post.objects.count()` and `Post.objects.exists()` using `CaptureQueriesContext`.
- Compare `Post.objects.all()` and `Post.objects.iterator(chunk_size=2000)` in memory use on the 200,000 rows.

---

## 18. Resources

- Django docs, `Index` reference: https://docs.djangoproject.com/en/5.2/ref/models/indexes/
- Django docs, `Meta.indexes`: https://docs.djangoproject.com/en/5.2/ref/models/options/#indexes
- Django docs, `QuerySet.explain()`: https://docs.djangoproject.com/en/5.2/ref/models/querysets/#explain
- Django docs, database access optimization: https://docs.djangoproject.com/en/5.2/topics/db/optimization/
- Django docs, PostgreSQL index types: https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/indexes/
- Django docs, PostgreSQL migration operations (concurrent indexes): https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/operations/
- django-debug-toolbar docs: https://django-debug-toolbar.readthedocs.io/
- PostgreSQL docs, using EXPLAIN: https://www.postgresql.org/docs/current/using-explain.html
- PostgreSQL docs, indexes: https://www.postgresql.org/docs/current/indexes.html
- SQLite docs, EXPLAIN QUERY PLAN: https://www.sqlite.org/eqp.html
- Use The Index, Luke (free book on SQL indexing): https://use-the-index-luke.com/

---

## Summary

> [!success] Key takeaways
> - An index is a separate sorted structure that lets the database find rows without scanning the table. It speeds up reads and slows down writes, and it uses disk space.
> - Django indexes primary keys, `unique=True` fields, foreign keys, slugs and unique constraints automatically. Other filter and sort columns need an index you declare.
> - Declare single-field indexes with `db_index=True` and everything else in `Meta.indexes` with a unique name of at most 30 characters.
> - Composite index order matters: equality columns first, then the range or sort column. An index is usable from its left side only.
> - Partial indexes (`condition`), functional indexes (expressions), and covering indexes (`include`) are tools for specific queries. The query must match the index.
> - Indexes do not help `icontains`, functions wrapped around a column, tiny tables, or queries that return most of the table.
> - Measure first. Count queries with django-debug-toolbar, `CaptureQueriesContext` and `assertNumQueries`, then use `.explain(analyze=True)` on the slow statement.
> - Read plans from the innermost node out. Watch for Seq Scans on big tables, large Sorts, a large gap between estimated and actual rows, and `Rows Removed by Filter`.
> - Test index decisions with realistic data volume and fresh statistics (`ANALYZE`).
> - Often the biggest win is asking for less: `select_related` and `prefetch_related`, `only`, `values`, `exists`, `count`, `iterator`, and bulk operations.
> - On a large live PostgreSQL table, add indexes with `AddIndexConcurrently` and `atomic = False`.
> - Review `pg_stat_user_indexes` for unused indexes, and never drop primary key or unique indexes.
> - Keep the debug toolbar in development settings only.

---