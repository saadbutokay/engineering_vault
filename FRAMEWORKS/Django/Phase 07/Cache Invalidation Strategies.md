> [!abstract] Goal
> Choose a cache invalidation strategy that matches data freshness requirements, and prevent stale or cross-user data after writes, deployments, and related-object changes.

---

## 1. The Invalidation Problem

A cache is a copy, so it becomes stale when its source changes. Invalidation is the process of expiring or replacing that copy. Common strategies include TTL (time-based expiry), explicit deletion on writes, versioned keys, and cache-aside recomputation. No strategy is universally correct; choose based on acceptable staleness and write patterns.

| Strategy | Strength | Trade-off |
|---|---|---|
| TTL | Simple safety limit | Data may stay stale until expiry |
| Explicit delete/update | Fast freshness after known write | Must cover every write path |
| Versioned keys | Easy broad invalidation | Old entries remain until TTL |
| Cache-aside | App controls read/write | Requires miss and concurrency handling |

> [!note] Running example
> Invalidate featured-post cache after a `Post` save. No schema changes.

---

## 2. Core Mechanics: Explicit Invalidation

```python
# blog/services.py
from django.core.cache import cache
from django.db import transaction


def update_post(post, **changes):
    for field, value in changes.items():
        setattr(post, field, value)
    post.save()
    transaction.on_commit(lambda: cache.delete("blog:featured-posts:v1"))
```

Invalidate after commit so rolled-back writes do not publish stale invalidation events ahead of data state. Ensure every relevant write path (admin, API, background task) triggers the invalidation or uses a shared service/event strategy.

> [!important]
> Signals can centralize invalidation but may hide side effects and miss bulk updates. Prefer explicit service boundaries when practical; document every writer.

---

## 3. Versioned Keys

```python
cache_key = f"blog:featured-posts:v{FEATURED_CACHE_VERSION}"
```

Incrementing the version makes old entries unreachable without scanning keys. This is useful for broad invalidation; use a controlled version value and finite TTL to reclaim old entries.

---

## 4. Wrong and Right

```python
# WRONG: update the database and leave a stale cached page indefinitely
post.save()
```

```python
# RIGHT: invalidate after the database transaction commits
post.save()
transaction.on_commit(lambda: cache.delete(f"post:{post.pk}:detail:v1"))
```

> [!warning]
> Broad cache clearing can create a thundering herd as all requests miss simultaneously. Prefer targeted invalidation, TTL jitter, or controlled warming where appropriate.

---

## 5. Testing and Common Mistakes

Test write-then-read behaviour, rollback behaviour, all write paths, and concurrent recomputation where correctness matters. Document the maximum tolerated staleness.

| Mistake | Fix |
|---|---|
| No invalidation plan | Set TTL and explicit write invalidation |
| Invalidate before commit | Use `transaction.on_commit()` |
| Assume signals catch bulk updates | Explicitly handle `QuerySet.update()` / bulk operations |
| Cache stampede on popular key | Add jitter, locking, stale-while-revalidate pattern |
| Over-invalidate all keys | Delete targeted keys or rotate version |

---

## 6. Practice and Resources

- Write tests ensuring a post edit updates cached list output.
- Force a transaction rollback and ensure invalidation does not run early.
- Django docs: [Low-level cache API](https://docs.djangoproject.com/en/5.2/topics/cache/#the-low-level-cache-api)
- Django docs: [Transactions and on_commit](https://docs.djangoproject.com/en/5.2/topics/db/transactions/#performing-actions-after-commit)

---

## Summary

> [!success] Key takeaways
> - Cache invalidation is a correctness requirement; define freshness before choosing a cache.
> - TTL is simple; explicit invalidation improves freshness but must cover every writer.
> - Use `on_commit()` to coordinate invalidation with database transactions.
> - Bulk writes may bypass model hooks/signals; handle their cache effects explicitly.
> - Prevent cache stampedes and test stale-data paths.
> - Next: Note 05 covers database connection pooling and capacity.
