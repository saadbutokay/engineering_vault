> [!abstract] Goal
> Let API clients refine list results safely with django-filter, DRF search, and ordering while preserving ownership and visibility constraints.

---
## 1. List Query Controls

Filtering narrows results by structured fields; search provides text matching; ordering sorts results. These features apply to list endpoints and must not widen the queryset beyond what the caller is authorized to see.

| Feature | Client example | DRF mechanism |
|---|---|---|
| Exact/range filters | `?status=draft&created_after=...` | django-filter backend |
| Search | `?search=django` | `SearchFilter` |
| Ordering | `?ordering=-created_at` | `OrderingFilter` |

> [!note] Running example
> Filter `Post` objects in the `blog` app. No schema changes.

---

## 2. Core Mechanics: django-filter

```bash
pip install django-filter
```

```python
# config/settings.py
INSTALLED_APPS += ["django_filters"]
REST_FRAMEWORK["DEFAULT_FILTER_BACKENDS"] = [
    "django_filters.rest_framework.DjangoFilterBackend",
    "rest_framework.filters.SearchFilter",
    "rest_framework.filters.OrderingFilter",
]
```

```python
# blog/api_views.py
from rest_framework.generics import ListAPIView
from rest_framework.filters import OrderingFilter, SearchFilter
from django_filters.rest_framework import DjangoFilterBackend


class PostListApiView(ListAPIView):
    serializer_class = PostSerializer
    filter_backends = [DjangoFilterBackend, SearchFilter, OrderingFilter]
    filterset_fields = ["status", "author"]
    search_fields = ["title", "body"]
    ordering_fields = ["created_at", "title"]
    ordering = ["-created_at"]

    def get_queryset(self):
        return Post.objects.filter(status="published")
```

> [!important]
> Explicitly allow ordering fields. Letting clients order by every model field may expose or create expensive query paths.

---

## 3. Custom FilterSet

```python
# blog/filters.py
import django_filters

from .models import Post


class PostFilter(django_filters.FilterSet):
    published_after = django_filters.DateFilter(field_name="published_at", lookup_expr="gte")
    published_before = django_filters.DateFilter(field_name="published_at", lookup_expr="lte")

    class Meta:
        model = Post
        fields = ["status", "author"]
```

Set `filterset_class = PostFilter` on the view. Validate filter types and indexes for high-volume columns.

---

## 4. Wrong and Right

```python
# WRONG: user scope added after client-controlled filters in a way that can be omitted
queryset = Post.objects.all()
```

```python
# RIGHT: establish permitted base queryset before filters run
def get_queryset(self):
    return Post.objects.filter(status="published")
```

> [!warning]
> Filters refine a queryset; they are not access controls. Start with a queryset the caller is allowed to see, then apply client filters.

---

## 5. Testing and Common Mistakes

Test supported filters, search and ordering, invalid parameter behaviour, and that filtered requests still respect visibility. Ensure ordering is deterministic, especially when paginating.

| Mistake | Fix |
|---|---|
| Exposing every ordering field | Use explicit `ordering_fields` |
| Filtering unrestricted base queryset | Scope `get_queryset()` first |
| Unstable ordering | Add a unique tie-breaker where needed |
| Search across huge text columns without plan | Benchmark, index/search appropriately |
| Invalid filter semantics undocumented | Document query parameters and response behaviour |

---

## 6. Practice and Resources

- Add status, date range, search, and ordering to a list endpoint.
- Test that an owner filter cannot reveal another user's objects.
- django-filter: [DRF integration guide](https://django-filter.readthedocs.io/en/stable/guide/rest_framework.html)
- DRF docs: [Filtering](https://www.django-rest-framework.org/api-guide/filtering/)

---

## Summary

> [!success] Key takeaways
> - django-filter handles structured filters; DRF includes search and ordering backends.
> - Scope the base queryset before client filters are applied.
> - Allowlist ordering fields and use deterministic ordering for pagination.
> - Test filtering in combination with permissions and visibility.
> - Next: Note 08 chooses page-number, limit-offset, or cursor pagination.
