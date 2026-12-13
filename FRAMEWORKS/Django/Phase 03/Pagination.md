> [!abstract] Goal
> Split long lists into pages with Django's `Paginator` and `paginate_by` — and render page controls that work with both function-based and class-based views.

---

## 1. What Pagination Is

Pagination splits a long list into pages of a fixed size. Django's `Paginator` takes any list or queryset and produces `Page` objects with the items for one page plus navigation metadata (page numbers, previous/next, total count). In class-based views, the `paginate_by` attribute does it automatically; in function-based views, you call `Paginator` yourself.

It works like a book: the queryset is the whole book, each page is one sheet, and the page numbers are the folios.

| Term | Meaning |
|---|---|
| `Paginator` | Splits a list or queryset into pages of a fixed size |
| `Page` | One page of items plus navigation metadata |
| `paginate_by` | `ListView` attribute that enables automatic pagination |
| `page_obj` | The current `Page` object in template context |
| `paginator` | The `Paginator` instance in template context (for page counts) |
| `is_paginated` | Boolean in context: `True` when pagination is active |

```mermaid
flowchart LR
    A["Full queryset"] --> B["Paginator splits into pages"]
    B --> C["One Page rendered per request"]
    C --> D["Page controls link between pages"]
```

> [!note] Running example
> This note builds on the `Post` list view from Note 01 in the `blog` app. No schema change — no `makemigrations` needed. Pagination is added to `PostListView` and to a function-based search view.

---

## 2. Core Mechanics: The Smallest Working Pagination

Show it before explaining it. In a class-based view, pagination is one attribute.

```python
# blog/views.py
from django.views.generic import ListView

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    paginate_by = 10

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")
```

```html
{# blog/templates/blog/post_list.html #}
{% for post in posts %}
    <article>
        <h2>{{ post.title }}</h2>
        <p>{{ post.body|truncatewords:30 }}</p>
    </article>
{% empty %}
    <p>No posts yet.</p>
{% endfor %}

{% if is_paginated %}
    <nav>
        {% if page_obj.has_previous %}
            <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
        {% endif %}
        <span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>
        {% if page_obj.has_next %}
            <a href="?page={{ page_obj.next_page_number }}">Next</a>
        {% endif %}
    </nav>
{% endif %}
```

What the code above does:

- `paginate_by = 10` makes Django paginate the queryset automatically — no `Paginator` code needed.
- The template iterates `posts`, which now contains only the current page's items.
- `page_obj` provides `has_previous`, `has_next`, `number`, and `paginator.num_pages` for the controls.
- `is_paginated` is `True` only when there is more than one page — wrap controls in it.

> [!important]
> When `paginate_by` is set, `context_object_name` holds only the current page's items — not the full queryset. Code that expects all objects (counts, exports) must query separately.

### 2.1 Pagination in a Function-Based View

```python
# blog/views.py
from django.core.paginator import Paginator
from django.shortcuts import render

from .models import Post


def post_list(request):
    posts = Post.objects.filter(status="published").order_by("-published_at")
    paginator = Paginator(posts, 10)
    page_obj = paginator.get_page(request.GET.get("page"))
    return render(request, "blog/post_list.html", {"page_obj": page_obj, "posts": page_obj})
```

What the code above does:

- `Paginator(posts, 10)` splits the queryset into pages of 10.
- `get_page()` is forgiving: a missing, invalid, or out-of-range page number returns a valid page instead of raising.
- The template receives the same `page_obj` and `is_paginated` context as the CBV version.

### 2.2 Full Page Controls

```html
{# blog/templates/blog/post_list.html #}
{% if is_paginated %}
    <nav aria-label="Pagination">
        <ul>
            {% if page_obj.has_previous %}
                <li><a href="?page=1">First</a></li>
                <li><a href="?page={{ page_obj.previous_page_number }}">Previous</a></li>
            {% endif %}
            <li>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</li>
            {% if page_obj.has_next %}
                <li><a href="?page={{ page_obj.next_page_number }}">Next</a></li>
                <li><a href="?page={{ page_obj.paginator.num_pages }}">Last</a></li>
            {% endif %}
        </ul>
    </nav>
{% endif %}
```

---

## 3. Reference: Paginator API

| Method / Attribute | Purpose | Notes |
|---|---|---|
| `Paginator(object_list, per_page)` | Create a paginator | `object_list` can be a queryset or a list |
| `get_page(number)` | Return a page, forgiving of bad numbers | Use in views; falls back to first/last page |
| `page(number)` | Return a page, strict | Raises `PageNotAnInteger` / `EmptyPage`; use in tests |
| `Page.object_list` | Items on this page | What your template loops over |
| `Page.number` | Current page number | 1-based |
| `Page.has_previous()` / `has_next()` | Navigation checks | Methods — call them with `()` in Python, without in templates |
| `Page.previous_page_number()` / `next_page_number()` | Neighbour page numbers | Raise if there is no neighbour — guard with `has_*` first |
| `Page.start_index()` / `end_index()` | 1-based item positions | For "Showing 11–20 of 57" labels |
| `Paginator.count` | Total number of items | One query for querysets |
| `Paginator.num_pages` | Total number of pages | `0` when the list is empty |
| `Paginator.page_range` | Range of page numbers | Loop for numbered links; cap it for large counts |
| `orphans` | Items allowed to overflow onto the last page | Avoids a last page with 1 item |
| `allow_empty_first_page` | Whether page 1 exists for empty lists | `True` by default |

> [!tip]
> Use `get_page()` in views (forgiving) and `page()` in tests (strict). A view that raises on `?page=abc` turns a typo into a 500 error.

---

## 4. Flow: How a Paginated Request Works

```mermaid
sequenceDiagram
    participant C as Client
    participant V as View
    participant P as Paginator
    participant DB as Database
    C->>V: GET /posts/?page=2
    V->>P: get_page(2)
    P->>DB: COUNT query
    P->>DB: LIMIT 10 OFFSET 10 query
    DB-->>P: 10 rows
    P-->>V: Page 2
    V-->>C: Rendered page with controls
```

Walk through the diagram:

1. The view reads `?page=2` from the query string.
2. The paginator runs a `COUNT` query (for `num_pages`) and a `LIMIT`/`OFFSET` query (for the page's rows).
3. The template renders the 10 rows plus controls linking to neighbouring pages.

> [!important]
> Pagination runs two queries: one `COUNT` and one `LIMIT`/`OFFSET`. That is cheap — but slicing a queryset manually (`posts[:10]`) plus a separate count query is the same cost with none of the metadata. Always use `Paginator`.

---

## 5. Decision: Offset Pagination or Cursor Pagination

```mermaid
flowchart TD
    A["What kind of list is this?"] --> B{"Is it a stable, ordered list?"}
    B -->|Yes| C["Use offset pagination with Paginator"]
    B -->|No| D{"Is it a live feed with new items?"}
    D -->|Yes| E["Use cursor pagination"]
    D -->|No| F["Use offset pagination"]
```

| Situation | Best tool | Why |
|---|---|---|
| Blog index, admin lists, search results | `Paginator` (offset) | Stable ordering; page numbers make sense |
| Social feed, activity stream | Cursor pagination | New items do not shift page boundaries |
| API responses | DRF pagination (Phase 05) | Page-number, cursor, and limit-offset styles built in |
| Exporting all rows | No pagination | Paginate only for display |

| Good use | Bad use |
|---|---|
| `paginate_by = 10` with `get_queryset()` ordering | Paginating an unordered queryset (pages shuffle between requests) |
| `get_page()` in views | `page()` in views (bad `?page=` values become 500s) |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: manual slicing — no page metadata, no controls, easy to get wrong
def post_list(request):
    posts = Post.objects.filter(status="published").order_by("-published_at")
    page_number = int(request.GET.get("page", 1))
    page_posts = posts[(page_number - 1) * 10 : page_number * 10]
    return render(request, "blog/post_list.html", {"posts": page_posts})
```

```python
# RIGHT: Paginator — page metadata, forgiving page numbers, template-ready context
def post_list(request):
    posts = Post.objects.filter(status="published").order_by("-published_at")
    page_obj = Paginator(posts, 10).get_page(request.GET.get("page"))
    return render(request, "blog/post_list.html", {"page_obj": page_obj, "posts": page_obj})
```

> [!warning]
> Manual slicing fails silently in two ways: `int()` raises `ValueError` (500) on `?page=abc`, and out-of-range pages return empty lists with no indication. `get_page()` handles both.

```python
# WRONG: paginating an unordered queryset — items move between pages
class PostListView(ListView):
    model = Post
    paginate_by = 10
    # no ordering: database returns rows in arbitrary order
```

```python
# RIGHT: deterministic ordering before pagination
class PostListView(ListView):
    model = Post
    paginate_by = 10
    ordering = ["-published_at"]
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** An unpaginated list that renders every post at once.

```python
# blog/views.py (before)
class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")
```

```text
50 published posts -> 50 articles rendered in one HTML response.
Slow page, heavy HTML, poor mobile experience.
```

**Step 2: the change.** Add `paginate_by` and the controls.

```python
# blog/views.py (after)
class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    paginate_by = 10

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")
```

**Step 3: result.**

```text
GET /posts/        -> posts 1-10,  "Page 1 of 5", Next link
GET /posts/?page=3 -> posts 21-30, "Page 3 of 5", Previous and Next links
Each response renders 10 articles instead of 50.
```

One attribute plus the template controls turned an unbounded page into a bounded, navigable list.

---

## 8. Putting It Together

```python
# blog/views.py
from django.views.generic import ListView

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    paginate_by = 10
    ordering = ["-published_at"]

    def get_queryset(self):
        return Post.objects.filter(status="published")
```

```html
{# blog/templates/blog/post_list.html #}
{% for post in posts %}
    <article>
        <h2><a href="{{ post.get_absolute_url }}">{{ post.title }}</a></h2>
        <p>{{ post.body|truncatewords:30 }}</p>
    </article>
{% empty %}
    <p>No posts yet.</p>
{% endfor %}

{% if is_paginated %}
    <nav aria-label="Pagination">
        {% if page_obj.has_previous %}
            <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
        {% endif %}
        <span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>
        {% if page_obj.has_next %}
            <a href="?page={{ page_obj.next_page_number }}">Next</a>
        {% endif %}
    </nav>
{% endif %}
```

Design notes:

- `ordering` as a class attribute and `get_queryset()` for filtering — both run before pagination, so pages are stable.
- `{% empty %}` handles the zero-posts case, which pagination does not change.
- Numbered links (`paginator.page_range`) are omitted for brevity; add them when the list is short enough to show all page numbers.

---

## 9. Testing Pagination

```python
from django.test import TestCase
from django.urls import reverse

from blog.models import Post


class PostPaginationTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        Post.objects.bulk_create(
            Post(title=f"Post {i}", slug=f"post-{i}", status="published")
            for i in range(25)
        )

    def test_first_page_has_ten_posts(self):
        response = self.client.get(reverse("post-list"))
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.context["posts"]), 10)
        self.assertEqual(response.context["page_obj"].number, 1)
        self.assertEqual(response.context["paginator"].num_pages, 3)

    def test_second_page(self):
        response = self.client.get(reverse("post-list"), {"page": 2})
        self.assertEqual(response.context["page_obj"].number, 2)
        self.assertEqual(len(response.context["posts"]), 10)

    def test_invalid_page_falls_back_to_first(self):
        response = self.client.get(reverse("post-list"), {"page": "abc"})
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.context["page_obj"].number, 1)
```

- Assert on `page_obj.number`, item counts, and `num_pages` — not on HTML.
- Test the forgiving behaviour (`?page=abc` returns page 1) — it is a feature, not a bug.
- A trap: `bulk_create` skips `save()` and validation; use it only for test data setup.

---

## 10. Debugging Checklist

1. All posts on one page — `paginate_by` missing, or the template loops over a separately queried queryset instead of `posts`.
2. `EmptyPage` / 500 on `?page=99` — `page()` used instead of `get_page()` in the view.
3. Items appear on multiple pages or vanish — queryset has no deterministic `ordering`.
4. `is_paginated` is `False` with many posts — the template checks the wrong variable, or `paginate_by` is set on a different view than the one serving the page.
5. Page controls link to the wrong page — query parameters (search, filters) dropped from the href; preserve them (see Note 12 for the pattern).
6. `paginator.num_pages` is `0` — empty queryset; guard the controls with `is_paginated`.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Slicing the queryset manually | No metadata; `ValueError` on bad page numbers | Use `Paginator` / `paginate_by` |
| Paginating without `ordering` | Items shuffle between pages | Always set a deterministic ordering |
| Using `page()` in views | Bad `?page=` values raise 500 | Use `get_page()` in views |
| Looping over the full queryset in the template | Pagination has no visible effect | Loop over `posts` (the page's items) |
| Forgetting `is_paginated` guard | Controls shown for single-page lists | Wrap controls in `{% if is_paginated %}` |
| Dropping filter params from page links | Filtering resets when changing pages | Include query params in page hrefs |

---

## 12. Practice Exercises

- Easy: add `paginate_by = 5` to `PostListView` and click through all pages.
- Easy: confirm `?page=abc` and `?page=99` both return a valid page.
- Medium: break it on purpose — remove `ordering` and watch items shuffle.
- Medium: write a test asserting page 2 has the correct items.
- Medium: add numbered links with `paginator.page_range`.
- Hard: combine this note with Note 04 — paginate search results while preserving the query parameter.
- Hard: apply pagination to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [pagination guide](https://docs.djangoproject.com/en/5.2/topics/pagination/)
- Django docs, [Paginator reference](https://docs.djangoproject.com/en/5.2/ref/paginator/)
- Django docs, [ListView pagination](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-display/#django.views.generic.list.ListView.paginate_by)

---

## Summary

> [!success] Key takeaways
> - `paginate_by` in a `ListView` or `Paginator` + `get_page()` in an FBV — never manual slicing.
> - Always order the queryset before paginating, or pages shuffle.
> - The template gets `page_obj`, `paginator`, and `is_paginated` — use them for controls.
> - `get_page()` is forgiving in views; `page()` is strict for tests.
> - Test page numbers, item counts, and invalid-page fallback.
> - Next: Note 09 adds user feedback with the messages framework.
