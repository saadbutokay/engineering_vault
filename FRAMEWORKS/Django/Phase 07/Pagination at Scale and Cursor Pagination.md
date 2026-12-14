> [!abstract] Goal
> Select a pagination strategy for large or changing datasets and implement cursor pagination with stable ordering when offset-based pages become expensive or inconsistent.

---

## 1. Pagination at Scale

Offset pagination is intuitive but deep offsets can require the database to scan and discard many rows; new rows can also shift page boundaries. Cursor/keyset pagination bookmarks a position in an ordered sequence and retrieves the next slice. DRF cursor pagination is designed for stable ordered feeds, not arbitrary page jumps.

| Strategy | Strength | Limitation |
|---|---|---|
| Page number | Easy navigation | Count and deep-page cost |
| Limit-offset | Flexible | Deep offset scans; shifting boundaries |
| Cursor | Efficient forward/back traversal | Requires stable ordering; no arbitrary page number |

> [!note] Running example
> Paginate recent published posts in the DRF API. No schema changes.

---

## 2. Core Mechanics: DRF CursorPagination

```python
# blog/api_pagination.py
from rest_framework.pagination import CursorPagination


class PostCursorPagination(CursorPagination):
    page_size = 50
    ordering = "-created_at"
    cursor_query_param = "cursor"
```

```python
# blog/api_views.py
class PostListApiView(ListAPIView):
    serializer_class = PostSerializer
    pagination_class = PostCursorPagination

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-created_at")
```

Choose an ordering field that is indexed, immutable or stable, and has sufficient uniqueness. DRF's cursor position uses ordering; ensure concurrent inserts do not produce ambiguous ordering in your data model and test the behaviour.

> [!important]
> Cursor pagination is not a drop-in page-number replacement. Clients follow `next` and `previous` URLs and should not invent cursor values.

---

## 3. Keyset Query Concept

For a descending timeline ordered by `(created_at, id)`, the next page can query rows after the last seen pair rather than skipping a huge offset. A unique tie-breaker stabilizes equal timestamps. Use the framework's cursor implementation unless you have a measured reason to build custom keyset logic.

---

## 4. Wrong and Right

```python
# WRONG: deep offset for a large feed
Post.objects.order_by("-created_at")[100000:100050]
```

```python
# RIGHT: cursor pagination for a stable ordered feed
pagination_class = PostCursorPagination
```

> [!warning]
> Cursor pagination's performance depends on ordering and indexes. An unsuitable or mutable ordering can lead to confusing traversal and duplicates/skips.

---

## 5. Testing and Common Mistakes

Test that `next` links continue through records without duplicates, even while new records are inserted. Verify ordering fields and indexes with query plans. Test permissions and filters along with cursor traversal.

| Mistake | Fix |
|---|---|
| Cursor for arbitrary page jumps | Use page number where direct navigation is required |
| Ordering on non-unique mutable field | Use stable field and tie-breaker where supported |
| No supporting index | Inspect query plan and add justified index |
| Clients construct cursor manually | Follow returned links |
| Assuming cursor provides total count | Cursor pagination typically avoids exact count |

---

## 6. Practice and Resources

- Compare first and deep offset page query plans against cursor pagination.
- Test concurrent insert behaviour while iterating a feed.
- DRF docs: [Cursor pagination](https://www.django-rest-framework.org/api-guide/pagination/#cursorpagination)
- Django docs: [QuerySet slicing](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#when-querysets-are-evaluated)

---

## Summary

> [!success] Key takeaways
> - Deep offsets can become expensive and unstable for live feeds.
> - Cursor pagination is efficient for stable ordered traversal but does not support arbitrary page jumps.
> - Choose indexed, stable ordering and follow returned cursor links.
> - Test inserts, duplicates, filters, and permissions during traversal.
> - Match pagination strategy to client navigation needs.
> - Next: Note 09 optimizes static assets with WhiteNoise or a CDN.
