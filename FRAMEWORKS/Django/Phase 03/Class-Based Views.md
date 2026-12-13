> [!abstract] Goal
> Build list, detail, create, update, and delete pages with Django's generic class-based views — and understand how `dispatch`, `get_queryset`, and `get_context_data` fit together so you can customise them safely.

---

## 1. What Class-Based Views Are

A class-based view (CBV) is a view written as a Python class instead of a function. Django's generic CBVs — `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView` — already know how to fetch objects, build context, render templates, and handle GET and POST. You configure them with attributes instead of writing that logic yourself.

It works like a standard form letter: the structure is fixed, you only fill in the names and details.

| Term | Meaning |
|---|---|
| `View` | The base class every CBV inherits from; its `dispatch` method routes GET/POST to `get`/`post` |
| Generic view | A ready-made CBV for a common job, such as listing or creating objects |
| `get_queryset()` | Method that returns the objects the view works with; override to filter |
| `get_context_data()` | Method that builds the dictionary passed to the template; override to add keys |

```mermaid
flowchart LR
    A["Request arrives"] --> B["dispatch routes to get or post"]
    B --> C["get_queryset fetches objects"]
    C --> D["get_context_data builds context"]
    D --> E["Template renders response"]
```

> [!note] Running example
> This note builds on the `Post` model in the `blog` app (`title`, `slug`, `body`, `author`, `status`, `published_at`). No schema change — no `makemigrations` needed. Templates live in `blog/templates/blog/`.

---

## 2. Core Mechanics: The Smallest Working CBV

Show it before explaining it. This is a complete, working list view.

```python
# blog/views.py
from django.views.generic import ListView

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    ordering = ["-published_at"]
```

```python
# config/urls.py
from django.urls import path

from blog.views import PostListView

urlpatterns = [
    path("posts/", PostListView.as_view(), name="post-list"),
]
```

What the code above does:

- `ListView` queries `Post` for you — no `Post.objects.all()` needed.
- `template_name` tells Django which template to render.
- `context_object_name = "posts"` exposes the list to the template as `posts` (without it, the default is `object_list`).
- `ordering` sorts newest first without touching the template.
- `as_view()` turns the class into a callable view for the URLconf.

> [!important]
> Never call a CBV class directly. Always use `PostListView.as_view()` in `urls.py`. `as_view()` returns the function Django actually calls.

### 2.1 The Five Generic Views You Will Use Everywhere

```python
# blog/views.py
from django.urls import reverse_lazy
from django.views.generic import (
    CreateView,
    DeleteView,
    DetailView,
    ListView,
    UpdateView,
)

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"


class PostDetailView(DetailView):
    model = Post
    template_name = "blog/post_detail.html"
    context_object_name = "post"
    slug_field = "slug"
    slug_url_kwarg = "slug"


class PostCreateView(CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")


class PostUpdateView(UpdateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")


class PostDeleteView(DeleteView):
    model = Post
    success_url = reverse_lazy("post-list")
```

What each one does:

- `ListView` — lists objects, optionally paginated and ordered.
- `DetailView` — shows one object looked up by pk or slug.
- `CreateView` — shows a form on GET, validates and saves on POST.
- `UpdateView` — same as `CreateView`, but for an existing object.
- `DeleteView` — shows a confirmation page on GET, deletes on POST.

### 2.2 The Methods You Override

```python
# blog/views.py
from django.views.generic import ListView

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"

    def get_queryset(self):
        # Only published posts, newest first.
        return Post.objects.filter(status="published").order_by("-published_at")

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["total_posts"] = self.get_queryset().count()
        return context
```

What the code above does:

- `get_queryset()` replaces the default query — this is where filtering, ordering, and `select_related` belong.
- `get_context_data()` must call `super()` first, then add or override keys. Forgetting `super()` removes `object_list` and pagination context.
- `self` is the view instance, so `self.get_queryset()` reuses your filtered query instead of querying twice.

---

## 3. Reference: Attributes and Methods

Use this table whenever you are unsure which attribute controls what.

| Attribute / Method | Purpose | Default | Notes |
|---|---|---|---|
| `model` | Model the view operates on | Required for generic views | Sets `queryset` automatically |
| `queryset` | Explicit queryset | `model.objects.all()` | Prefer overriding `get_queryset()` for dynamic filtering |
| `template_name` | Template to render | Auto-detected from model | `ListView`: `<app>/<model>_list.html`; `DetailView`: `<app>/<model>_detail.html` |
| `context_object_name` | Name of the object(s) in context | `object_list` / `object` | Use a plural name for lists, singular for detail |
| `ordering` | Default ordering | `None` | List of field names, `-` for descending |
| `paginate_by` | Page size | `None` (no pagination) | See Note 08 |
| `fields` | Fields shown in create/update forms | Required for `CreateView`/`UpdateView` | Use `form_class` for a full `ModelForm` instead |
| `form_class` | Form class for create/update | Auto-built from `fields` | Use when you need custom validation or widgets |
| `success_url` | Where to redirect after POST success | Required for create/update/delete | Use `reverse_lazy()` so URLs load after the URLconf |
| `slug_field` / `slug_url_kwarg` | Slug lookup for `DetailView` | `slug` | Must match the URL pattern and model field |
| `get_queryset()` | Returns the objects to work with | `queryset` or `model.objects.all()` | Override for filtering and optimisation |
| `get_context_data()` | Builds template context | Includes object(s) and pagination | Always call `super()` first |
| `form_valid()` | Called after a valid form POST | Saves the object | Override to set `author`, send email, etc. |
| `form_invalid()` | Called after an invalid form POST | Re-renders the form with errors | Rarely overridden |

> [!tip]
> For `CreateView` and `UpdateView`, prefer `form_class` with a real `ModelForm` (Note 04) over the `fields` shortcut as soon as you need validation, widgets, or `__init__` logic. The shortcut is only for the first draft.

---

## 4. Flow: What Happens When a Request Arrives

```mermaid
sequenceDiagram
    participant C as Client
    participant V as View
    participant DB as Database
    C->>V: GET /posts/
    V->>V: dispatch calls get
    V->>DB: get_queryset query
    DB-->>V: Rows
    V->>V: get_context_data builds context
    V-->>C: Rendered template
```

Walk through the diagram:

1. `dispatch()` inspects the HTTP method and calls `get()` or `post()`.
2. `get()` calls `get_queryset()`, then `get_context_data()`, then renders.
3. On POST (create/update/delete), the form is validated first. Only a valid form reaches `form_valid()`, which saves and redirects to `success_url`.

> [!important]
> `dispatch` is the single entry point. If you override `get` or `post` you bypass the generic logic — only do that when you truly need custom behaviour, and call `super()` where required.

---

## 5. Decision: Which Generic View for Which Job

```mermaid
flowchart TD
    A["What does the page do?"] --> B{"Show many objects?"}
    B -->|Yes| C["Use ListView"]
    B -->|No| D{"Show one object?"}
    D -->|Yes| E["Use DetailView"]
    D -->|No| F{"Create, edit, or delete?"}
    F -->|Create| G["Use CreateView"]
    F -->|Edit| H["Use UpdateView"]
    F -->|Delete| I["Use DeleteView"]
```

| Situation | Best tool | Why |
|---|---|---|
| Blog index, search results, dashboard list | `ListView` | Query, context, ordering, and pagination built in |
| Single post page by slug | `DetailView` | Lookup by pk/slug and 404 handling built in |
| "New post" page | `CreateView` | Form rendering, validation, and save built in |
| "Edit post" page | `UpdateView` | Same as create, bound to an existing object |
| "Delete post?" confirmation | `DeleteView` | Confirmation template and POST-delete built in |
| Custom logic that fits none of the above | Plain `View` or FBV | See Note 03 for the decision rules |

| Good use | Bad use |
|---|---|
| `ListView` with `get_queryset()` filtering to published posts | Overriding `get()` to re-implement listing by hand |
| `CreateView` with `form_valid()` setting `author = request.user` | Saving the object in the template or URLconf |
| `DeleteView` with a confirmation template | Deleting on a GET request (unsafe and crawlable) |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: overrides get and forgets super, so context loses object_list and pagination
class PostListView(ListView):
    model = Post

    def get(self, request):
        posts = Post.objects.all()
        return render(request, "blog/post_list.html", {"posts": posts})
```

```python
# RIGHT: keeps the generic behaviour and only customises the queryset
class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")
```

> [!warning]
> Overriding `get()` or `post()` in a generic view silently discards the built-in behaviour (pagination context, form handling, 404s). Customise `get_queryset()`, `get_context_data()`, and `form_valid()` instead — they are designed for extension.

```python
# WRONG: success_url evaluated at import time, before URLs are loaded
class PostCreateView(CreateView):
    model = Post
    fields = ["title", "body"]
    success_url = reverse("post-list")  # can raise NoReverseMatch on startup
```

```python
# RIGHT: reverse_lazy defers the lookup until the redirect happens
class PostCreateView(CreateView):
    model = Post
    fields = ["title", "body"]
    success_url = reverse_lazy("post-list")
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** A function-based view that works but repeats boilerplate.

```python
# blog/views.py (before)
from django.shortcuts import render

from .models import Post


def post_list(request):
    posts = Post.objects.filter(status="published").order_by("-published_at")
    return render(request, "blog/post_list.html", {"posts": posts})
```

**Step 2: the change.** Replace it with a `ListView` that does the same job in fewer lines.

```python
# blog/views.py (after)
from django.views.generic import ListView

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")
```

```python
# config/urls.py
from django.urls import path

from blog.views import PostListView

urlpatterns = [
    path("posts/", PostListView.as_view(), name="post-list"),
]
```

**Step 3: result.**

```text
GET /posts/ -> 200 OK, template blog/post_list.html, context key "posts"
No change to the template. Pagination can now be added with one attribute.
```

The result is the same page with less code, plus free upgrades: add `paginate_by = 10` for pagination (Note 08) or override `get_context_data()` for extra context, without rewriting the view.

---

## 8. Putting It Together

One complete, copy-ready set of views and URLs for the `blog` app.

```python
# blog/views.py
from django.urls import reverse_lazy
from django.views.generic import (
    CreateView,
    DeleteView,
    DetailView,
    ListView,
    UpdateView,
)

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    paginate_by = 10

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")


class PostDetailView(DetailView):
    model = Post
    template_name = "blog/post_detail.html"
    context_object_name = "post"
    slug_field = "slug"
    slug_url_kwarg = "slug"

    def get_queryset(self):
        return Post.objects.filter(status="published")


class PostCreateView(CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")


class PostUpdateView(UpdateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")


class PostDeleteView(DeleteView):
    model = Post
    template_name = "blog/post_confirm_delete.html"
    success_url = reverse_lazy("post-list")
```

```python
# config/urls.py
from django.urls import path

from blog.views import (
    PostCreateView,
    PostDeleteView,
    PostDetailView,
    PostListView,
    PostUpdateView,
)

urlpatterns = [
    path("posts/", PostListView.as_view(), name="post-list"),
    path("posts/new/", PostCreateView.as_view(), name="post-create"),
    path("posts/<slug:slug>/", PostDetailView.as_view(), name="post-detail"),
    path("posts/<slug:slug>/edit/", PostUpdateView.as_view(), name="post-update"),
    path("posts/<slug:slug>/delete/", PostDeleteView.as_view(), name="post-delete"),
]
```

Design notes:

- `PostDetailView.get_queryset()` restricts detail pages to published posts, so drafts return 404 instead of leaking.
- `fields` is used for brevity here; Note 04 replaces it with a `ModelForm` for validation and widgets.
- Login and permission checks are deliberately left for Note 02 (mixins) and Phase 04 (auth).

---

## 9. Testing Class-Based Views

```python
from django.test import TestCase
from django.urls import reverse

from blog.models import Post


class PostListViewTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        Post.objects.create(title="Published", slug="published", status="published")
        Post.objects.create(title="Draft", slug="draft", status="draft")

    def test_list_shows_only_published_posts(self):
        response = self.client.get(reverse("post-list"))
        self.assertEqual(response.status_code, 200)
        self.assertTemplateUsed(response, "blog/post_list.html")
        self.assertContains(response, "Published")
        self.assertNotContains(response, "Draft")
        self.assertEqual(list(response.context["posts"]), list(Post.objects.filter(status="published")))

    def test_detail_returns_404_for_draft(self):
        response = self.client.get(reverse("post-detail", kwargs={"slug": "draft"}))
        self.assertEqual(response.status_code, 404)
```

- Assert on status code, template used, and context contents — not on rendered HTML strings.
- Use `reverse()` with the URL name, never a hard-coded path.
- A trap: `response.context` is only available when the test client uses templates (it does by default) — if it is `None`, you are probably testing a redirect response.

---

## 10. Debugging Checklist

1. `TemplateDoesNotExist` — check `template_name` against the actual file path under `templates/`, and that `TEMPLATES` in `settings.py` points at the folder.
2. `NoReverseMatch` for `success_url` — you used `reverse()` instead of `reverse_lazy()`, or the URL name is misspelled.
3. Empty list in the template — check `get_queryset()` filters; a `status="published"` filter with no published rows looks like a template bug but is a data bug.
4. `AttributeError: 'PostListView' object has no attribute 'object_list'` — you overrode `get_context_data()` without calling `super()`.
5. 404 on detail pages — `slug_field`/`slug_url_kwarg` mismatch, or the queryset filter excludes the object.
6. `TypeError` on `as_view()` — you passed an unknown keyword argument; check the attribute name against the table in Section 3.

> [!danger]
> Never delete objects on GET. `DeleteView` only deletes on POST for a reason: GET requests can be triggered by crawlers, prefetchers, and link scanners. A GET-delete view can destroy data without the user ever clicking.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Calling `PostListView()` instead of `PostListView.as_view()` | View never runs; confusing errors | Always use `as_view()` in `urls.py` |
| Forgetting `super()` in `get_context_data()` | Missing `object_list`, pagination, and form context | Call `super().get_context_data(**kwargs)` first |
| Using `reverse()` for `success_url` | `NoReverseMatch` at import/startup | Use `reverse_lazy()` |
| Overriding `get()`/`post()` instead of `get_queryset()`/`form_valid()` | Generic behaviour silently lost | Override the hook methods designed for extension |
| Setting `queryset` as a class attribute with a filter on `request.user` | Query evaluated once at import time; stale or crashing | Override `get_queryset()` so it runs per request |
| Forgetting `template_name` for `DeleteView` | `TemplateDoesNotExist` for the confirm page | Set `template_name = "blog/post_confirm_delete.html"` |

---

## 12. Practice Exercises

- Easy: reproduce the `PostListView` from Section 2 and load `/posts/` in the browser.
- Easy: add `paginate_by = 5`, create 7 published posts, and confirm the paginator context appears.
- Medium: break it on purpose — remove `super()` from `get_context_data()` and write down the exact error.
- Medium: restrict `PostDetailView` to published posts only and verify drafts return 404.
- Medium: write a test that proves the list view excludes drafts (see Section 9).
- Hard: combine this note with Note 04 — replace `fields` with a `ModelForm` in `PostCreateView`.
- Hard: apply all five generic views to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [class-based views guide](https://docs.djangoproject.com/en/5.2/topics/class-based-views/)
- Django docs, [generic views reference](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-editing/)
- Django docs, [list and detail views reference](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-display/)
- Django docs, [URL dispatcher](https://docs.djangoproject.com/en/5.2/topics/http/urls/)

---

## Summary

> [!success] Key takeaways
> - Generic CBVs (`ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`) give you full CRUD pages from attributes.
> - Customise with `get_queryset()`, `get_context_data()`, and `form_valid()` — not by overriding `get()`/`post()`.
> - Always call `super()` in `get_context_data()` and use `reverse_lazy()` for `success_url`.
> - Wire views with `as_view()` in `urls.py`; name every URL so `reverse()` works.
> - Test status code, template, and context — and never delete on GET.
> - Next: Note 02 adds mixins for login and permission checks without repeating code.

---