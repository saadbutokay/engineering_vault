> [!abstract] Goal
> Reduce unnecessary database work by inspecting query plans, avoiding N+1 queries, selecting only needed fields, and adding indexes only when measurements justify them.

---

## 1. Query Cost

A database query costs network round trips, planning, execution, and row transfer. N+1 occurs when one query loads a list and another query runs for each row's related data. Query optimization starts by examining actual SQL and query plans; fewer queries is not always faster if each query returns too much data.

| Technique | Purpose |
|---|---|
| `select_related()` | Join single-valued FK/OneToOne relations |
| `prefetch_related()` | Batch-load reverse/M2M relations |
| `only()` / `defer()` | Load selected model fields |
| `values()` / `values_list()` | Return simple fields, not model objects |
| `annotate()` | Compute aggregates in SQL |
| `QuerySet.explain()` | Inspect database execution plan |

> [!note] Running example
> Optimize `Post` lists with authors and comments in `blog`. No schema changes.

---

## 2. Core Mechanics: N+1 Fix

```python
# WRONG: template accesses author and comments for every post
posts = Post.objects.filter(status="published")
```

```python
# RIGHT: join author, prefetch comments, and order deterministically
posts = (
    Post.objects.filter(status="published")
    .select_related("author")
    .prefetch_related("comments")
    .order_by("-published_at", "-pk")
)
```

Use `select_related()` for forward FK/one-to-one relations and `prefetch_related()` for many-valued relations. Prefetch only what the endpoint actually uses.

> [!important]
> Add query optimizations based on the actual serializer/template access pattern. A prefetch that is never consumed adds memory and database work.

---

## 3. Inspect and Explain

```python
print(queryset.explain())
```

Use database-specific `EXPLAIN ANALYZE` only with care: it executes the query and can be expensive. Inspect rows scanned, join strategy, index use, sort, and estimate accuracy. Add indexes for common filters/orderings only after checking write overhead and query plans.

---

## 4. Wrong and Right: Avoid Premature Materialization

```python
# WRONG: loads all rows into Python before filtering
posts = [post for post in Post.objects.all() if post.status == "published"]
```

```python
# RIGHT: let the database filter and return only matching rows
posts = Post.objects.filter(status="published")
```

> [!warning]
> `list(queryset)` may fetch a huge table into application memory. Keep filtering and aggregation in SQL when appropriate, and paginate response sets.

---

## 5. Testing and Common Mistakes

Use Debug Toolbar query panels, query-count assertions for critical views, and production-like benchmarks. Use `CaptureQueriesContext` or Django test assertions where appropriate; avoid brittle exact counts unless the count is a real requirement.

| Mistake | Fix |
|---|---|
| N+1 relation access | `select_related` / `prefetch_related` |
| Over-prefetching | Fetch only accessed relationships |
| Adding index without measurement | Inspect plans and write cost |
| Pulling entire table to Python | Filter/aggregate/paginate in database |
| Optimizing query count alone | Measure latency and transferred rows too |

---

## 6. Practice and Resources

- Profile a post list with author and comments; compare queries before/after eager loading.
- Inspect `explain()` for a frequent filter; evaluate whether an index helps.
- Django docs: [Database optimization](https://docs.djangoproject.com/en/5.2/topics/db/optimization/)
- Django docs: [QuerySet API](https://docs.djangoproject.com/en/5.2/ref/models/querysets/)
- PostgreSQL: [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

---

## Summary

> [!success] Key takeaways
> - Profile actual SQL and use query plans to locate database cost.
> - `select_related` joins single-valued relations; `prefetch_related` batches collections.
> - Keep filtering, aggregation, and pagination in the database where possible.
> - Indexes trade faster reads for storage and write overhead.
> - Verify both query count and end-to-end latency.
> - Next: Note 07 covers bulk create/update trade-offs.
