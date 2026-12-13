> [!abstract] Goal
> Find and fix slow database access in Django. Recognize the N+1 problem, remove it with `select_related` and `prefetch_related`, shape queries with `Prefetch`, `only`, `defer` and `values`, add indexes where they help, and measure the result with the debug toolbar and query-count tests. By the end you can take a blog list page that runs hundreds of queries and bring it down to a handful.

---
## 1. Where Time Goes

Most slow Django pages are slow for one reason: **too many queries**, or a few queries that scan too much data. The Python code around them is rarely the problem.

| Problem | Symptom | Main fix |
|---|---|---|
| N+1 queries | Query count grows with the number of rows shown | `select_related`, `prefetch_related` |
| Loading too many rows | High memory, slow response | Pagination, slicing, `iterator()` |
| Loading too many columns | Large rows pulled for nothing | `only`, `defer`, `values` |
| Missing index | One query is slow on a big table | `db_index`, `Meta.indexes` |
| Counting or checking by loading rows | Whole tables loaded for a yes/no | `exists()`, `count()`, aggregates |
| Work done in Python that SQL can do | Loops over large result sets | `annotate`, `aggregate`, `update` |
| Repeating the same query | Same SQL several times per request | Reuse results, then caching (later phase) |

> [!important]
> The order is always: **measure, change one thing, measure again**. Guessing which query is slow wastes time, and "optimizing" code that is not a bottleneck makes it harder to read for no gain.

```mermaid
flowchart LR
    A["Measure"] --> B["Find the worst offender"]
    B --> C["Fix one thing"]
    C --> D["Measure again"]
    D -->|"Good enough"| E["Stop"]
    D -->|"Still slow"| B
```

---

## 2. Measuring Queries

### 2.1 Django Debug Toolbar

The toolbar from the project setup note is the best everyday tool. Its **SQL panel** shows:

- The number of queries and the total time
- Each query's SQL and how long it took
- Queries marked as **duplicated** (identical SQL run more than once) and **similar** (same shape, different values, the sign of N+1)
- A stack trace pointing to the line of code that triggered each query
- An `EXPLAIN` button for each query

### 2.2 Printing and counting in code

```python
print(qs.query)                 # the SQL Django will run
print(qs.explain())             # the database's execution plan
```

```python
from django.db import connection, reset_queries
from django.conf import settings

settings.DEBUG = True           # connection.queries is only filled when DEBUG is True
reset_queries()
list(Post.objects.all())
print(len(connection.queries))
```

In the shell, `CaptureQueriesContext` works whatever `DEBUG` is:

```python
from django.db import connection
from django.test.utils import CaptureQueriesContext

with CaptureQueriesContext(connection) as ctx:
    for post in Post.objects.all()[:10]:
        post.author.username

print(len(ctx))                 # 11 queries: 1 + 10
for q in ctx.captured_queries:
    print(q["sql"])
```

### 2.3 SQL logging

To see every query in the console during development, add a logger to `config/settings/dev.py` (or `settings.py`):

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "loggers": {
        "django.db.backends": {"handlers": ["console"], "level": "DEBUG"},
    },
}
```

The `django.db.backends` logger only emits SQL when `DEBUG = True`. Never enable this in production, because it is noisy and logs data.

### 2.4 Query-count tests

A test that fails when a page suddenly runs many more queries protects your work from regressions:

```python
from django.test import TestCase
from django.urls import reverse


class PostListQueryTests(TestCase):
    def test_post_list_query_count(self):
        # ... create 20 posts with authors and tags ...
        with self.assertNumQueries(4):
            self.client.get(reverse("blog:post_list"))
```

The goal is a count that stays **constant** as the data grows. Whether it is 3 or 5 matters less than whether it is 5 for 10 posts and also 5 for 1000.

---

## 3. The N+1 Problem

Accessing a relationship that was not loaded makes Django run a query at that moment.

```python
posts = Post.objects.all()                 # 1 query
for post in posts:
    print(post.author.username)            # 1 more query per post
```

For 50 posts that is **51** queries, hence "N+1": one query for the list, plus N for the related rows.

```mermaid
sequenceDiagram
    participant V as View or template
    participant D as Database
    V->>D: SELECT posts
    D-->>V: 50 rows
    loop for each post
        V->>D: SELECT author WHERE id = ?
        D-->>V: 1 row
    end
```

N+1 usually hides in templates:

```html
{% for post in posts %}
  {{ post.author.username }}              {# author query per post #}
  {{ post.category.name }}                {# category query per post #}
  {% for tag in post.tags.all %}          {# tags query per post #}
    {{ tag.name }}
  {% endfor %}
  {{ post.comments.count }}               {# count query per post #}
{% endfor %}
```

Four relationships, so about `1 + 4N` queries. Each of the two tools below fixes a different kind of relationship.

| Relationship | Tool | How it works |
|---|---|---|
| `ForeignKey` (forward), `OneToOneField` (either direction) | `select_related` | SQL `JOIN`: one query |
| `ManyToManyField`, reverse `ForeignKey` | `prefetch_related` | One extra query per relation, joined in Python |

---

## 4. `select_related`

It adds a `JOIN` so the related row comes back in the same query.

```python
posts = Post.objects.select_related("author", "category")
```

```sql
SELECT blog_post.*, auth_user.*, blog_category.*
FROM blog_post
INNER JOIN auth_user ON ...
LEFT OUTER JOIN blog_category ON ...
```

Now `post.author` and `post.category` use the already-loaded data. Zero extra queries.

### 4.1 Rules

- Works for `ForeignKey` and `OneToOneField`, forward or (for one-to-one) reverse.
- Does **not** work for many-to-many or reverse foreign keys. Use `prefetch_related`.
- Follow chains with `__`: `select_related("author__profile", "category")`.
- A nullable foreign key uses a `LEFT OUTER JOIN`, so rows without a category are kept.
- Naming a field that is not a valid relationship raises `FieldError`, which helps catch typos.

```python
Post.objects.select_related("author__profile")       # post -> author -> profile, one query
Profile.objects.select_related("user")
User.objects.select_related("profile")               # reverse one-to-one works too
```

> [!warning]
> Avoid calling `select_related()` with **no arguments**. It follows every non-null foreign key recursively and can build an enormous join. Name the relations you need.

### 4.2 Joins can be wider than they look

Each `select_related` adds columns from the other table to **every** row. If the related model has big text columns you do not need, combine with `only()` (section 7) or accept a second query via `prefetch_related`.

---

## 5. `prefetch_related`

It runs a separate query for each relation, then connects the results in Python.

```python
posts = Post.objects.prefetch_related("tags", "comments")
```

That is three queries in total, regardless of the number of posts:

```sql
SELECT * FROM blog_post;
SELECT ... FROM blog_tag INNER JOIN blog_post_tags ON ... WHERE blog_post_tags.post_id IN (1, 2, 3, ...);
SELECT * FROM blog_comment WHERE post_id IN (1, 2, 3, ...);
```

After that, `post.tags.all()` and `post.comments.all()` read from memory.

```mermaid
flowchart LR
    A["Query 1: posts"] --> D["Python joins results"]
    B["Query 2: tags WHERE post_id IN (...)"] --> D
    C["Query 3: comments WHERE post_id IN (...)"] --> D
    D --> E["post.tags.all() and post.comments.all() cost nothing"]
```

### 5.1 Nested prefetch

Use `__` to go deeper:

```python
Post.objects.prefetch_related("comments__author")     # posts, comments, then comment authors
```

Each level costs one extra query. You can mix both tools:

```python
Post.objects.select_related("author").prefetch_related("tags", "comments__author")
```

### 5.2 `Prefetch` objects

Plain strings prefetch **everything**. A `Prefetch` object lets you customize the related query: filter it, order it, trim columns, or use `select_related` inside it.

```python
from django.db.models import Prefetch

posts = Post.objects.prefetch_related(
    Prefetch(
        "comments",
        queryset=Comment.objects.filter(is_approved=True).select_related("author").order_by("-created_at"),
        to_attr="approved_comments",
    ),
    "tags",
)
```

- `queryset=` is the query used for the related rows.
- `to_attr="approved_comments"` stores the result as a plain **list** attribute on each post, so it does not replace the normal `post.comments` manager.

```html
{% for c in post.approved_comments %}
  {{ c.author.username }}: {{ c.body }}
{% endfor %}
```

### 5.3 The trap: filtering a prefetched relation

```python
posts = Post.objects.prefetch_related("comments")
for post in posts:
    post.comments.filter(is_approved=True)      # NEW query for every post, the prefetch is ignored
```

Prefetching stores the full related set. As soon as you call `.filter()`, `.order_by()`, `.exclude()` or similar on the related manager, Django builds a **new** query. Fix it either by using `Prefetch` with the filtered queryset (above) or by filtering in Python from `post.comments.all()`.

| On a prefetched relation | Uses the cache? |
|---|---|
| `post.comments.all()` | Yes |
| `len(post.comments.all())` | Yes |
| `post.comments.count()` | Yes (reads the prefetched list) |
| `post.comments.filter(...)` | No, new query |
| `post.comments.order_by(...)` | No, new query |
| `post.comments.first()` | Usually a new query |

### 5.4 Prefetching on objects you already have

```python
from django.db.models import prefetch_related_objects

post_list = list(Post.objects.all())
prefetch_related_objects(post_list, "tags")
```

Useful after pagination, or when objects come from somewhere other than a QuerySet.

### 5.5 Choosing between them

| Situation | Use |
|---|---|
| Single related object per row (author, category) | `select_related` |
| Many related objects per row (tags, comments) | `prefetch_related` |
| Need only some related rows, or ordered | `prefetch_related` with `Prefetch` |
| Only a related **count** is needed | `annotate(Count(...))` (previous note) |
| Related data is not needed at all | Neither. Do not load it |

---

## 6. Do Not Load What You Do Not Need

### 6.1 `only()` and `defer()`

```python
Post.objects.only("title", "slug", "created_at")      # load just these columns (and the pk)
Post.objects.defer("body")                            # load everything except body
```

These return model instances with some fields **deferred**. Reading a deferred field later runs one query per object, which brings N+1 back.

```python
for post in Post.objects.defer("body"):
    print(post.body)                                  # one extra query per post
```

With `select_related`, `only()` must include the foreign key and use the `__` path for related columns:

```python
Post.objects.select_related("author").only("title", "slug", "author__username")
```

Use them when a table has a large column you really do not display, such as long article bodies on a list page.

### 6.2 `values()` and `values_list()`

When you do not need model instances at all (JSON output, reports, id lists), skip creating them:

```python
Post.objects.values("id", "title", "author__username")          # list-like of dicts
Post.objects.values_list("slug", flat=True)                      # one column, flat
```

This is faster and lighter, but you lose methods, properties and `get_absolute_url`.

### 6.3 Asking the right question

| You want | Efficient | Wasteful |
|---|---|---|
| Does any row match? | `qs.exists()` | `len(qs) > 0`, `if qs:` |
| How many rows? | `qs.count()` | `len(qs)` when rows are not needed |
| One column of ids | `values_list("id", flat=True)` | `[p.id for p in qs]` |
| Latest row | `qs.order_by("-created_at").first()` | `list(qs)[-1]` |
| Set a value on many rows | `qs.update(...)` | Loop with `save()` |
| Create many rows | `bulk_create` | Loop with `create()` |
| Several rows by id | `in_bulk(ids)` or `filter(pk__in=ids)` | `get()` in a loop |

If you will iterate the QuerySet anyway, `len(qs)` (and `if qs:`) is fine, because it fills the cache the loop will use. `count()` and `exists()` are for when you do **not** need the rows.

---

## 7. Large Result Sets

### 7.1 Paginate or slice

Never send a whole big table to a template. Slice, or use Django's `Paginator` (Phase 03 covers pagination in detail).

```python
from django.core.paginator import Paginator

paginator = Paginator(posts, 20)
page = paginator.get_page(request.GET.get("page"))
```

`Paginator` runs a `COUNT` query plus a `LIMIT/OFFSET` query. On very deep pages, `OFFSET` becomes slow, because the database still walks past all the skipped rows. For huge tables, "keyset" pagination (filter by the last seen id or timestamp instead of an offset) scales better.

### 7.2 `iterator()`

A normal QuerySet caches every row it fetches. For a one-off pass over hundreds of thousands of rows, stream them instead:

```python
for post in Post.objects.filter(status="published").iterator(chunk_size=2000):
    process(post)
```

- It does not keep rows in memory after you move past them, so there is no result cache.
- `prefetch_related` can be combined with `iterator()` in current Django versions, but it requires a `chunk_size`.
- On PostgreSQL, `iterator()` uses a server-side cursor, which does not work through some connection poolers in transaction-pooling mode. Check your setup before relying on it.

### 7.3 Batch writes

```python
Post.objects.bulk_create(new_posts, batch_size=1000)
Post.objects.bulk_update(posts, ["title"], batch_size=1000)
Post.objects.filter(status="draft").update(status="archived")
```

Remember that bulk methods and `update()` skip `save()` logic and signals.

---

## 8. Indexes

An **index** is a separate sorted structure that lets the database find rows without scanning the whole table. Think of the index in a book.

```mermaid
flowchart LR
    A["WHERE slug = 'hello'"] --> B{"Index on slug?"}
    B -->|"Yes"| C["Jump straight to the row"]
    B -->|"No"| D["Scan every row (sequential scan)"]
```

### 8.1 What is indexed automatically

| Field or option | Indexed? |
|---|---|
| Primary key | Yes |
| `unique=True` | Yes (the unique constraint uses an index) |
| `ForeignKey` and `OneToOneField` | Yes |
| `SlugField` | Yes (`db_index=True` by default) |
| Join table of a `ManyToManyField` | Yes (both columns, unique together) |
| Ordinary fields such as `status` or `created_at` | **No** |

### 8.2 Adding indexes

```python
class Post(models.Model):
    status = models.CharField(max_length=10, db_index=True)       # single column
    ...

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["status", "-created_at"], name="post_status_created_idx"),
        ]
```

`makemigrations` turns them into `AddIndex` operations, and `migrate` builds them.

### 8.3 Which columns deserve an index

Index columns that appear in:

- `WHERE` conditions on large tables (`status`, `published_at`, foreign keys you filter by)
- `ORDER BY` for lists that are always sorted the same way
- `JOIN` conditions (foreign keys already have one)

A **composite** index on `(status, -created_at)` serves "published posts, newest first" in one step. Column order matters: the index helps queries that use its **leftmost** columns, so put equality columns first and the sorting column last.

### 8.4 Partial and expression indexes

```python
from django.db.models import Q
from django.db.models.functions import Lower

class Meta:
    indexes = [
        # Only index published rows: smaller and faster for the common query
        models.Index(
            fields=["-created_at"],
            name="post_published_created_idx",
            condition=Q(status="published"),
        ),
        # Index a function result, for case-insensitive lookups
        models.Index(Lower("title"), name="post_title_lower_idx"),
    ]
```

Partial indexes (`condition`) work on PostgreSQL and SQLite but not on MySQL, and expression indexes (those built on a function such as `Lower`) need a `name`.

### 8.5 Indexes have a price

- Every insert, update and delete must also update each index, so heavy indexing slows writes.
- Indexes take disk space.
- A lookup such as `title__icontains="x"` (`LIKE '%x%'`) cannot use an ordinary index at all. For text search use PostgreSQL full-text search, trigram indexes, or a dedicated search engine (later phase).
- On a small table, the database may ignore the index and scan, because that is cheaper.

> [!tip]
> Do not index "just in case". Find a slow query first (toolbar or `explain()`), check whether it scans, add the index that matches that query, and confirm that the plan changes.

### 8.6 Reading `explain()`

```python
print(Post.objects.filter(status="published").order_by("-created_at").explain())
```

On SQLite you will see lines like `SCAN blog_post` (slow on big tables) or `SEARCH blog_post USING INDEX post_status_created_idx` (good). PostgreSQL prints `Seq Scan` versus `Index Scan`, and `explain(analyze=True)` runs the query and reports real timings. Plans on a tiny development table can differ from plans on production-size data, so test with realistic volumes.

---

## 9. A Worked Example

The blog list page, before:

```python
def post_list(request):
    posts = Post.objects.filter(status="published")
    return render(request, "blog/post_list.html", {"posts": posts})
```

```html
{% for post in posts %}
  <h2>{{ post.title }}</h2>
  <p>{{ post.author.username }} in {{ post.category.name }}</p>
  <p>{% for tag in post.tags.all %}{{ tag.name }} {% endfor %}</p>
  <p>{{ post.comments.count }} comments</p>
{% endfor %}
```

For 20 posts: `1 + 20 + 20 + 20 + 20 = 81` queries.

After:

```python
from django.db.models import Count, Q

def post_list(request):
    posts = (
        Post.objects
        .filter(status=Post.Status.PUBLISHED)
        .select_related("author", "category")                 # JOINs: no per-post author or category query
        .prefetch_related("tags")                             # 1 extra query for all tags
        .annotate(
            comment_count=Count("comments", filter=Q(comments__is_approved=True), distinct=True),
        )                                                     # counts computed in the main query
        .defer("body")                                        # long text not needed on the list
        .order_by("-created_at")
    )
    return render(request, "blog/post_list.html", {"posts": posts})
```

```html
{% for post in posts %}
  <h2>{{ post.title }}</h2>
  <p>{{ post.author.username }} in {{ post.category.name|default:"Uncategorized" }}</p>
  <p>{% for tag in post.tags.all %}{{ tag.name }} {% endfor %}</p>
  <p>{{ post.comment_count }} comments</p>
{% endfor %}
```

Now the page runs **2 queries** whether there are 20 posts or 2000 (plus pagination's count, if used). The template is unchanged apart from the count.

| Step | Queries (20 posts) |
|---|---|
| Original | 81 |
| After `select_related("author", "category")` | 41 |
| After `prefetch_related("tags")` | 21 |
| After `annotate(Count(...))` for comments | 2 |

---

## 10. Where to Put Optimization Code

Optimizations that every caller needs belong with the model, not scattered in views. Custom managers and QuerySet methods (the next topic) let you write:

```python
Post.objects.published().with_related()
```

and fix the performance in one place. Until then, keep QuerySet-building in the view, and keep the **template** free of query-triggering calls such as `.count`, `.filter` or `.first` on relations inside loops.

---

## 11. Other Habits

| Habit | Why |
|---|---|
| Reuse an evaluated QuerySet instead of building a new one | The result cache avoids a repeat query |
| Store `post.author_id` instead of loading `post.author` when you only need the id | No query |
| Evaluate a QuerySet once and pass a list around | No hidden repeat queries |
| Keep `CONN_MAX_AGE` at a sensible value in production | Avoids opening a new database connection per request (covered in deployment) |
| Use `select_for_update()` only inside a transaction, and only when you must lock rows | Locks have a cost (transactions come later in this phase) |
| Cache expensive, rarely changing results | A cached result is faster than the fastest query (Phase 07) |
| Test with realistic data volumes | Ten rows hide every performance problem |

---

## 12. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Accessing `post.author` in a loop without `select_related` | N+1 queries | `select_related("author")` |
| Using `select_related` on a many-to-many or reverse foreign key | `FieldError` | `prefetch_related` |
| Using `select_related()` with no arguments | Huge joins | Name the relations |
| `post.comments.filter(...)` on a prefetched relation | Prefetch ignored, query per post | `Prefetch(queryset=...)` with `to_attr` |
| `post.comments.count()` and `.all()` unprefetched in a template loop | Query per post | `prefetch_related`, or `annotate(Count)` |
| `defer`/`only` on a field you later display | One query per object | Only defer what you truly do not touch |
| `only()` with `select_related` but without the foreign key | Error, or deferred-field queries | Include the relation in `only()` |
| Annotating several multi-valued relations without `distinct=True` | Inflated counts | `distinct=True` or subqueries |
| Using `len(qs)` or `if qs:` just to test emptiness | Loads all rows | `exists()` |
| Looping with `save()` to change many rows | One `UPDATE` per row | `update()` or `bulk_update()` |
| Indexing every column | Slower writes, wasted disk | Index only measured hot paths |
| Expecting an index to help `icontains` | Still scans | Full-text or trigram search |
| Wrong column order in a composite index | Index unused | Equality columns first, then sorting column |
| Judging performance on 10 rows | Problems appear only in production | Seed thousands of rows |
| Optimizing before measuring | Complex code, no benefit | Debug toolbar and `explain()` first |
| Paginating with huge `OFFSET` values forever | Slow deep pages | Keyset pagination for big tables |
| Enabling SQL logging in production | Noise and leaked data | Development only |

---

## 13. Practice Exercises

- Seed the database with at least 500 posts across 10 authors, 5 categories and 20 tags (a `bulk_create` loop in the shell or a small management command works).
- Open the debug toolbar on an unoptimized post list page that shows author, category, tags and comment count. Write down the query count and total time.
- Add `select_related("author", "category")` and re-measure. Then add `prefetch_related("tags")`. Then replace `post.comments.count` with an annotation. Record the count after each step.
- Use `CaptureQueriesContext` in the shell to print the SQL of every query for a 10-post loop, and identify which ones are the repeated "similar" queries.
- Write a test with `assertNumQueries` for the list page, then add more posts and confirm the count does not change.
- Reproduce the prefetch trap: prefetch `comments`, call `post.comments.filter(is_approved=True)` in a loop and count queries. Fix it with a `Prefetch` object and `to_attr="approved_comments"`.
- Use `Prefetch` with a queryset that has `select_related("author")` and an ordering, and show comment authors without extra queries.
- Use `defer("body")` on the list page, then deliberately print `post.body` inside the loop to see the per-post queries return.
- Run `explain()` for `Post.objects.filter(status="published").order_by("-created_at")` before and after adding `Index(fields=["status", "-created_at"])`. Compare the plans.
- Create a partial index with `condition=Q(status="published")` and verify with `sqlmigrate` what SQL it generates.
- Process every post with `iterator(chunk_size=500)` and compare memory use or time with a plain loop on a large table.
- Replace a loop that calls `save()` on each of 500 posts with one `update()` call and compare the number of queries.

---

## 14. Resources

- Django docs, Database access optimization: https://docs.djangoproject.com/en/5.2/topics/db/optimization/
- Django docs, `select_related`, `prefetch_related`, `Prefetch`, `only`, `defer`, `iterator`, `explain` (QuerySet API): https://docs.djangoproject.com/en/5.2/ref/models/querysets/
- Django docs, Model index reference (`Index`, `condition`, expressions): https://docs.djangoproject.com/en/5.2/ref/models/indexes/
- Django docs, Performance and optimization overview: https://docs.djangoproject.com/en/5.2/topics/performance/
- Django docs, Logging (`django.db.backends`): https://docs.djangoproject.com/en/5.2/topics/logging/
- Django docs, Testing tools (`assertNumQueries`, `CaptureQueriesContext`): https://docs.djangoproject.com/en/5.2/topics/testing/tools/
- Django Debug Toolbar documentation: https://django-debug-toolbar.readthedocs.io/
- PostgreSQL docs, Using EXPLAIN: https://www.postgresql.org/docs/current/using-explain.html
- SQLite docs, Query planning (`EXPLAIN QUERY PLAN`): https://www.sqlite.org/eqp.html

---

## Summary

> [!success] Key takeaways
> - Most slow pages have too many queries. Measure first with the debug toolbar, `qs.query`, `explain()`, `CaptureQueriesContext` and `assertNumQueries`, then fix one thing at a time.
> - The N+1 problem is one query for a list plus one per row for a relationship. It often hides in templates (`post.author`, `post.tags.all`, `post.comments.count`).
> - `select_related` uses a SQL `JOIN` for forward foreign keys and one-to-one fields. `prefetch_related` runs one extra query per relation for many-to-many and reverse foreign keys. Name the relations you need, and never call `select_related()` with no arguments.
> - Use `Prefetch(queryset=..., to_attr=...)` to filter, order or trim prefetched data. Calling `.filter()` or `.order_by()` on an already prefetched relation ignores the prefetch and runs a new query.
> - Load only what you need: `only`, `defer` and `values` reduce columns (but deferred fields cost a query each if you touch them), `exists()` and `count()` replace loading rows, and `update()` and `bulk_*` replace per-row writes.
> - Slice, paginate or `iterator()` big result sets. Deep `OFFSET` pagination gets slow on very large tables.
> - Primary keys, unique fields, foreign keys and slugs are indexed automatically. Add other indexes (`db_index`, `Meta.indexes`, composite, partial) only for measured slow queries, and remember that indexes slow writes and do nothing for `icontains`.
> - Aim for a query count that stays constant as data grows, and test with realistic data volumes.

---