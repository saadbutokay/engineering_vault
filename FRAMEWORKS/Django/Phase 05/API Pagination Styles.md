> [!abstract] Goal
> Choose and configure page-number, limit-offset, or cursor pagination for API collections, and return predictable navigation metadata without exposing unbounded result sets.

---
## 1. Why API Pagination Matters

A list endpoint without pagination may return too much data, consume excessive memory, and create slow responses. DRF pagination packages a bounded slice with navigation details. Page-number pagination is easy to understand; limit-offset is flexible; cursor pagination suits large, ordered feeds where stable traversal matters.

| Style | Query form | Best fit |
|---|---|---|
| Page number | `?page=3` | General web clients |
| Limit-offset | `?limit=20&offset=40` | Clients needing arbitrary windows |
| Cursor | `?cursor=...` | Large, consistently ordered feeds |

> [!note] Running example
> Paginate the `Post` list API. No schema changes.

---

## 2. Core Mechanics: Page Number

```python
# config/settings.py
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
}
```

A typical response contains `count`, `next`, `previous`, and `results`. For endpoint-specific policy, subclass a pagination class and set it on the view.

```python
# blog/api_pagination.py
from rest_framework.pagination import PageNumberPagination


class PostPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = "page_size"
    max_page_size = 100
```

> [!important]
> If clients can choose page size, cap it with `max_page_size`; otherwise a request can ask the server for an unbounded response.

---

## 3. Choosing a Style

- Page number: human-readable pages and typical list screens.
- Limit-offset: useful for integrations that need a window, but deep offsets can become expensive.
- Cursor: efficient stable traversal when ordering is consistent; clients cannot jump to arbitrary page numbers.

Set a deterministic ordering before paginating. Cursor pagination requires a suitable ordering field, commonly a timestamp plus unique tie-breaker.

---

## 4. Wrong and Right

```python
# WRONG: unbounded response materializes every record
return Response(PostSerializer(Post.objects.all(), many=True).data)
```

```python
# RIGHT: use a paginated generic list view
class PostListApiView(ListAPIView):
    serializer_class = PostSerializer
    pagination_class = PostPagination

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-created_at", "-pk")
```

> [!warning]
> Deep page-number/offset requests can be costly on large tables. Measure query plans and consider cursor pagination for high-volume feeds.

---

## 5. Testing and Common Mistakes

Test first, middle, and out-of-range pages; assert count, result length, and navigation fields. Verify filters and permissions persist across pages.

| Mistake | Fix |
|---|---|
| No pagination | Set a default pagination class |
| Client-controlled huge page size | Enforce maximum |
| Unordered queryset | Add deterministic ordering |
| Expecting cursor page numbers | Cursor provides forward/backward navigation, not arbitrary offsets |
| Losing filters on next link | Ensure links retain relevant query parameters |

---

## 6. Practice and Resources

- Configure `PageNumberPagination` and test max page size.
- Compare query cost for deep offset and cursor traversal on realistic data.
- DRF docs: [Pagination](https://www.django-rest-framework.org/api-guide/pagination/)

---

## Summary

> [!success] Key takeaways
> - Always bound collection responses.
> - Choose page number for simplicity, offset for window control, cursor for large ordered feeds.
> - Limit user-selected page sizes and order deterministically.
> - Test pagination together with filters, permissions, and count metadata.
> - Next: Note 09 handles API versions and OpenAPI documentation.
