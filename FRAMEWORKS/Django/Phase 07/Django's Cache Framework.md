> [!abstract] Goal
> Apply Django's per-view, template-fragment, and low-level cache APIs, selecting keys and timeouts that preserve correct output for each user and request.

---

## 1. Cache Levels

Django supports caching at several levels. Per-view caching stores a complete response; fragment caching stores a template section; low-level caching stores specific computed values. Cache only data whose freshness and identity are understood.

| Level | Tool | Use when |
|---|---|---|
| Per-view | `cache_page` | Entire response stable for URL and variation policy |
| Fragment | `{% cache %}` | A costly template region is reusable |
| Low-level | `cache.get/set/get_or_set` | Computed data or query result |

> [!note] Running example
> Cache public post list components. No schema changes.

---

## 2. Per-View and Low-Level Examples

```python
# blog/urls.py
from django.views.decorators.cache import cache_page

urlpatterns = [
    path("posts/", cache_page(60 * 5)(PostListView.as_view()), name="post-list"),
]
```

```python
# blog/services.py
from django.core.cache import cache


def get_featured_posts():
    return cache.get_or_set(
        "blog:featured-posts:v1",
        lambda: list(Post.objects.filter(status="published").order_by("-published_at")[:5]),
        timeout=300,
    )
```

For low-level caching, cache primitive or deliberately serialized values where possible. Caching model instances can cause stale objects and serialization coupling.

> [!important]
> Full-page caching of authenticated or personalized responses can leak one user's content to another. Use correct cache variation or avoid caching those responses.

---

## 3. Template Fragment Cache

```django
{% load cache %}
{% cache 300 featured_posts request.LANGUAGE_CODE %}
    {% for post in featured_posts %}
        <article>{{ post.title }}</article>
    {% endfor %}
{% endcache %}
```

Include every dimension that changes the fragment in the key: language, user/role where needed, feature flags, and relevant object/version. Avoid huge high-cardinality keys that eliminate cache reuse.

---

## 4. Wrong and Right

```python
# WRONG: one cache key for data that differs per user
cache.set("dashboard", user_dashboard(request.user), 300)
```

```python
# RIGHT: include identity in key, or cache only a shared public component
cache.set(f"dashboard:user:{request.user.pk}", user_dashboard(request.user), 300)
```

> [!warning]
> A cache-key collision can be a privacy vulnerability, not just a stale-data bug.

---

## 5. Testing and Common Mistakes

Test cache hit and miss, key variation, expiration, and invalidation. Use isolated cache state in tests. Be aware per-view caching can vary by headers and middleware; inspect the actual response cache headers.

| Mistake | Fix |
|---|---|
| Cache personalized response globally | Key by identity or skip full-response caching |
| Key omits locale or query filter | Include all output dimensions |
| Indefinite timeout | Set TTL and invalidation path |
| Cache live model objects indiscriminately | Cache simple representations or IDs |
| Assume cached response always current | Define freshness SLA and invalidation |

---

## 6. Practice and Resources

- Cache a public featured-post fragment and inspect hit behaviour.
- Add user identity to a personalized cache key and test users cannot see each other's values.
- Django docs: [Caching](https://docs.djangoproject.com/en/5.2/topics/cache/)
- Django docs: [Template fragment caching](https://docs.djangoproject.com/en/5.2/topics/cache/#template-fragment-caching)

---

## Summary

> [!success] Key takeaways
> - Per-view caches responses, fragment caches HTML regions, and low-level cache stores computed values.
> - Keys must include every dimension that changes output.
> - Personalized caching must never cross users or permission boundaries.
> - Set TTLs and test hit, miss, expiry, and invalidation.
> - Next: Note 04 explores invalidation strategies and freshness trade-offs.
