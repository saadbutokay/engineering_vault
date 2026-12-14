> [!abstract] Goal
> Understand Redis as an in-memory data service, connect Django's cache to it, and distinguish ephemeral cache data from durable database records and broker messages.

---

## 1. What Redis Is

Redis is an in-memory data store with data structures and persistence options. Django commonly uses it as a cache; Celery can also use it as a broker or result backend. These roles have different durability and eviction expectations, so production deployments may need separate instances, databases, or capacity policies.

| Role | Data expectation |
|---|---|
| Cache | Recomputable, expiring, safe to evict |
| Celery broker | Queued messages with delivery/ack policy |
| Result backend | Task state/results with retention policy |
| Application data | Usually authoritative database, not cache |

> [!note] Running example
> Configure Redis cache for `bookshelf`. No schema changes.

---

## 2. Core Mechanics: Django Cache Backend

Install a supported Redis client/backend, then configure according to the Django version's cache docs:

```python
# config/settings.py
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": "redis://127.0.0.1:6379/1",
        "TIMEOUT": 300,
    }
}
```

```python
# blog/views.py
from django.core.cache import cache


def post_count():
    return cache.get_or_set(
        "blog:published-post-count",
        lambda: Post.objects.filter(status="published").count(),
        timeout=60,
    )
```

Use namespaced keys, short and intentional TTLs, and a key strategy that accounts for user, locale, and query parameters when results differ.

> [!important]
> Redis cache data is not the source of truth. The application must behave correctly after cache eviction, flush, restart, or unavailable Redis.

---

## 3. Operational Basics

Protect Redis with network isolation, authentication/TLS where appropriate, capacity monitoring, memory policies, backups if data is durable, and version upgrades. Do not expose Redis publicly. Avoid using one small Redis instance for cache and critical queue traffic without a capacity and failure plan.

---

## 4. Wrong and Right

```python
# WRONG: treat cached value as guaranteed durable state
user_credit = cache.get("credit:123")
if user_credit is None:
    raise RuntimeError("User has no credit record")
```

```python
# RIGHT: recover from cache miss by reading authoritative storage
user_credit = cache.get_or_set("credit:123", lambda: UserCredit.objects.get(user_id=123).amount)
```

> [!warning]
> A Redis cache flush should reduce performance temporarily, not corrupt business data. Persist authoritative state in the database.

---

## 5. Testing and Common Mistakes

Use Django's local-memory cache for isolated unit tests when appropriate; integration-test Redis-specific behaviour separately. Verify cache outage handling and key expiration.

| Mistake | Fix |
|---|---|
| Public Redis port | Private network and strong access controls |
| Cache as sole source of truth | Read/write durable database state |
| No namespacing | Prefix keys by app/feature/environment |
| Same Redis capacity for cache and queue without thought | Isolate or plan memory and eviction policies |
| Secrets hard-coded in URL | Use environment/secrets configuration |

---

## 6. Practice and Resources

- Configure Redis cache locally and test `get`, `set`, and expiration.
- Stop Redis and verify the application handles cache failure as designed.
- Django docs: [Redis cache backend](https://docs.djangoproject.com/en/5.2/topics/cache/#redis)
- Redis: [Documentation](https://redis.io/docs/latest/)

---

## Summary

> [!success] Key takeaways
> - Redis is a data service; cache, broker, and result-backend roles have different guarantees.
> - Cache values are disposable and must be recomputable.
> - Use namespaced keys, intentional TTLs, and secure network configuration.
> - Plan capacity and failure isolation if Redis also carries critical task queues.
> - Test cache miss, expiry, and Redis outage paths.
> - Next: Note 03 applies Django's per-view, fragment, and low-level cache APIs.
