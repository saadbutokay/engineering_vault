> [!abstract] Goal
> Choose between PostgreSQL full-text search and Elasticsearch, implement a basic PostgreSQL search query, and plan indexing, ranking, synchronization, and access control.

---

## 1. Search Architecture Choices

PostgreSQL full-text search is often a strong starting point when search is scoped to relational data and operational simplicity matters. Elasticsearch/OpenSearch provides dedicated search features, analyzers, distributed indexing, and richer ranking at the cost of another service and eventual consistency. Search results must preserve authorization and tenancy constraints.

| Option | Good fit |
|---|---|
| PostgreSQL full-text | Moderate search needs close to relational data |
| Elasticsearch/OpenSearch | Rich analyzers, scale, facets, dedicated search workloads |
| `icontains` | Simple substring needs and small data, not full-text ranking |

> [!note] Running example
> Search published `Post` titles and bodies in PostgreSQL. No schema changes for basic query; indexes may require migrations.

---

## 2. Core Mechanics: PostgreSQL Search

```python
# blog/search.py
from django.contrib.postgres.search import SearchQuery, SearchRank, SearchVector
from .models import Post


def search_posts(term):
    vector = SearchVector("title", weight="A") + SearchVector("body", weight="B")
    query = SearchQuery(term, search_type="websearch")
    return (
        Post.objects.filter(status="published")
        .annotate(rank=SearchRank(vector, query))
        .filter(rank__gte=0.05)
        .order_by("-rank", "-pk")
    )
```

Add appropriate PostgreSQL GIN indexes for production workload and inspect query plans. Configure language/stemming intentionally; `websearch` parsing is not a substitute for input/rate controls.

> [!important]
> Apply permission and tenant filters before returning search results. Search indexes are data stores too and can leak records if query scoping is omitted.

---

## 3. Elasticsearch Trade-offs

Elasticsearch requires an index mapping, document serialization, indexing pipeline, update/delete synchronization, reindexing strategy, monitoring, and access filtering. Indexing is usually asynchronous and eventually consistent. Never assume a search hit is still authorized or current; re-check permissions in the database before returning sensitive records.

---

## 4. Wrong and Right

```python
# WRONG: return every document ID from a shared search index without tenant filtering
ids = search_backend.search(term)
return Post.objects.filter(pk__in=ids)
```

```python
# RIGHT: constrain database re-fetch by current access scope
return Post.objects.filter(pk__in=ids, tenant=request.tenant, status="published")
```

> [!warning]
> Search index updates can lag behind database changes. Treat the database as authoritative for authorization and sensitive state.

---

## 5. Testing and Common Mistakes

Test ranking relevance, stemming/language, empty queries, injection-safe handling, index freshness, and cross-tenant access. For Elasticsearch, test indexing retries, deleted documents, and reindex/alias switch procedures.

| Mistake | Fix |
|---|---|
| Use `icontains` at huge scale | Evaluate full-text index and query plans |
| No GIN index for PostgreSQL FTS | Add and verify index |
| Search index treated as authoritative | Re-fetch and authorize from DB |
| No reindex plan | Version mappings and rebuild strategy |
| Return stale private result | Revalidate current access on every request |

---

## 6. Practice and Resources

- Compare `icontains` and PostgreSQL search query plans on realistic data.
- Prototype Elasticsearch only if PostgreSQL does not meet defined requirements.
- Django docs: [PostgreSQL full-text search](https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/search/)
- Django docs: [PostgreSQL indexes](https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/indexes/)
- Elasticsearch: [Documentation](https://www.elastic.co/guide/index.html)

---

## Summary

> [!success] Key takeaways
> - Start with PostgreSQL FTS when relational search needs are moderate.
> - Elasticsearch brings richer search at the cost of a separate distributed system.
> - Indexing, ranking, reindexing, and consistency are architectural concerns.
> - Re-check authorization in the database before returning sensitive search hits.
> - Benchmark with realistic search terms and data volume.
> - Next: Note 08 uses storage backends for media and uploaded files.
