> [!abstract] Goal
> Measure request time, SQL queries, templates, and application hotspots with Django Debug Toolbar and Silk, then use evidence to choose the next optimization.

---

## 1. Why Profile

Profiling records where work and time go. Django Debug Toolbar gives development-time panels for SQL, templates, cache, and request data. Silk records request and query profiles for later inspection. Both are diagnostic tools; use them in controlled environments and avoid exposing their interfaces publicly.

| Tool | Best use |
|---|---|
| Debug Toolbar | Inspect one request during local development |
| Silk | Store and compare request/query profiles over time |
| Database `EXPLAIN` | Understand a query plan and index usage |
| Load testing | Observe behaviour under concurrent realistic traffic |

> [!note] Running example
> Profile the `PostListView` in the `blog` app. No schema changes.

---

## 2. Core Mechanics: Debug Toolbar

Install a Django-compatible release and follow its current setup guide. Typical configuration includes the app, middleware, and internal IP callback:

```python
# config/settings/development.py
INSTALLED_APPS += ["debug_toolbar"]
MIDDLEWARE.insert(0, "debug_toolbar.middleware.DebugToolbarMiddleware")
INTERNAL_IPS = ["127.0.0.1"]
```

```python
# config/urls.py, development only
from django.conf import settings
from django.urls import include, path

if settings.DEBUG:
    urlpatterns += [path("__debug__/", include("debug_toolbar.urls"))]
```

Inspect the SQL panel for query count, duplicate queries, and query timing. Use Silk when request history and profile comparison are useful; configure its middleware and URLs per current documentation.

> [!important]
> Keep profiling tools disabled or access-restricted in production. They can expose request data, SQL, and application internals.

---

## 3. Measurement Pattern

Record the same representative request in a repeatable environment. Capture median and tail latency, query count, duplicate query count, response size, and cache hit/miss state. Profilers add overhead, so use them to locate costs, then benchmark without instrumentation too.

---

## 4. Wrong and Right

```text
WRONG: add select_related, indexes, and caching because they sound fast, without a baseline.
```

```text
RIGHT: reproduce a slow request, inspect profile, change one dominant cause, and compare the same request again.
```

> [!warning]
> A single local timing can be noisy and profiler timings include instrumentation overhead. Use repeated samples and production-like data.

---

## 5. Testing and Common Mistakes

Add query-count tests for important views when useful; keep them focused because query counts can change as code evolves. Use production-like representative data to reveal N+1 queries and table scans.

| Mistake | Fix |
|---|---|
| Leaving toolbar active in production | Restrict to local development |
| Trusting one timing sample | Repeat and compare distributions |
| Optimizing before finding bottleneck | Profile first |
| Profiling tiny datasets | Seed realistic volumes |
| Treating query count as all performance | Measure latency, payload, memory, cache, and throughput |

---

## 6. Practice and Resources

- Profile a list page with related data and record SQL count.
- Find one duplicated query and confirm the improvement after a change.
- Django Debug Toolbar: [Documentation](https://django-debug-toolbar.readthedocs.io/en/latest/)
- Silk: [Documentation](https://silk.readthedocs.io/en/latest/)
- Django docs: [Database optimization](https://docs.djangoproject.com/en/5.2/topics/db/optimization/)

---

## Summary

> [!success] Key takeaways
> - Profilers help locate work; they do not decide what matters to users.
> - Debug Toolbar is interactive; Silk stores request profiling history.
> - Establish repeatable baselines with realistic data.
> - Keep diagnostic interfaces out of public production access.
> - Re-measure after each targeted change.
> - Next: Note 02 introduces Redis fundamentals and operational roles.
