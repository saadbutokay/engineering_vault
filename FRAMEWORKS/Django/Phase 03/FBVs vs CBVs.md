> [!abstract] Goal
> Decide between function-based views and class-based views for any task — based on logic complexity, reuse, and readability — instead of picking one style for everything.

---
## 1. What the Choice Is

A function-based view (FBV) is a plain Python function that takes a request and returns a response. A class-based view (CBV) is a class whose methods handle the request. Both are equally powerful — Django converts a CBV into a function with `as_view()`, so the URLconf cannot tell them apart. The choice is about readability and reuse, not capability.

It works like choosing between a handwritten letter and a form letter: the form letter wins for routine messages, the handwritten letter wins when the message is unique.

| Term | Meaning |
|---|---|
| FBV | Function-based view: `def my_view(request): ...` |
| CBV | Class-based view: `class MyView(View): ...` |
| `as_view()` | Converts a CBV class into the callable Django expects |
| Decorator | A function that wraps a view to add behaviour, such as `@login_required` |

```mermaid
flowchart LR
    A["Request arrives"] --> B["FBV function or CBV dispatch"]
    B --> C["Same response either way"]
```

> [!note] Running example
> This note compares both styles on the same `Post` tasks in the `blog` app. No schema change — no `makemigrations` needed.

---

## 2. Core Mechanics: The Same Task Both Ways

Show it before explaining it. Both views below do exactly the same thing: show published posts.

```python
# blog/views.py
from django.shortcuts import render

from .models import Post


def post_list_fbv(request):
    posts = Post.objects.filter(status="published").order_by("-published_at")
    return render(request, "blog/post_list.html", {"posts": posts})
```

```python
# blog/views.py
from django.views.generic import ListView

from .models import Post


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")
```

What the code above does:

- The FBV is shorter and shows every step explicitly — good for learning and for one-off logic.
- The CBV is declarative — good for standard CRUD where Django already knows the steps.
- Both end up in `urls.py` the same way: the FBV directly, the CBV via `as_view()`.

> [!important]
> There is no performance difference that matters. Pick the style a reader will understand fastest for the task in front of you.

### 2.1 Where CBVs Win: Standard CRUD

```python
# blog/views.py
from django.urls import reverse_lazy
from django.views.generic import CreateView, DeleteView, UpdateView

from .models import Post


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

The FBV equivalent of these three views is roughly 60 lines of form handling, validation, saving, and redirecting. The CBV version is 15 lines because Django already wrote the boilerplate.

### 2.2 Where FBVs Win: Custom Logic

```python
# blog/views.py
from django.http import JsonResponse
from django.shortcuts import render
from django.views.decorators.http import require_POST

from .models import Post


def post_search(request):
    query = request.GET.get("q", "").strip()
    posts = Post.objects.filter(status="published")
    if query:
        posts = posts.filter(title__icontains=query)
    return render(request, "blog/post_search.html", {"posts": posts, "q": query})


@require_POST
def post_like(request, slug):
    post = Post.objects.get(slug=slug)
    post.likes += 1
    post.save(update_fields=["likes"])
    return JsonResponse({"likes": post.likes})
```

What the code above does:

- `post_search` — custom filtering with no model CRUD; an FBV reads top to bottom.
- `post_like` — a tiny POST-only action; wrapping it in a CBV would add more ceremony than logic.
- `@require_POST` — a decorator that rejects non-POST methods with 405.

---

## 3. Reference: Side-by-Side Comparison

| Aspect | FBV | CBV |
|---|---|---|
| Boilerplate for CRUD | High — you write form handling yourself | Low — generic views handle it |
| Custom one-off logic | Low — reads as plain Python | Higher — must find the right hook method |
| Reuse across views | Via decorators and helper functions | Via mixins and inheritance (Note 02) |
| Explicitness | Every step visible | Steps hidden in the framework |
| Learning curve | Low — it is just a function | Higher — must learn MRO, hooks, and attributes |
| Access control | Decorators (`@login_required`) | Mixins (`LoginRequiredMixin`) |
| Best for | Small views, custom actions, APIs helpers | Standard list/detail/create/update/delete |

> [!tip]
> A healthy Django project mixes both styles. Use CBVs for the five standard CRUD pages and FBVs for everything custom. Forcing one style everywhere is the actual mistake.

---

## 4. Flow: How Each Style Handles a Request

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FBV function
    participant V as CBV class
    participant DB as Database
    C->>F: Request
    F->>DB: Query
    DB-->>F: Rows
    F-->>C: Response
    C->>V: Request
    V->>V: dispatch to get or post
    V->>DB: Query
    DB-->>V: Rows
    V-->>C: Response
```

Walk through the diagram:

1. An FBV runs top to bottom — you control every line.
2. A CBV goes through `dispatch`, which routes to `get` or `post`, which calls the hook methods you overrode.
3. The response is identical; only the path to it differs.

---

## 5. Decision: A Practical Rule

```mermaid
flowchart TD
    A["New view needed"] --> B{"Is it standard CRUD?"}
    B -->|Yes| C["Use a generic CBV"]
    B -->|No| D{"Is the logic short and custom?"}
    D -->|Yes| E["Use an FBV"]
    D -->|No| F{"Will several views share the behaviour?"}
    F -->|Yes| G["Use a CBV with mixins"]
    F -->|No| H["Use an FBV with helper functions"]
```

| Situation | Best tool | Why |
|---|---|---|
| List, detail, create, update, delete pages | Generic CBV | Django already wrote the logic |
| Search, filter, export, like, preview, webhook | FBV | Custom logic, no CRUD boilerplate to save |
| Same check on three views (author-only) | CBV + mixin | One mixin beats three decorators |
| View with 30+ lines of branching logic | FBV | CBV hooks would fight the logic |
| You are learning Django | FBV first, then CBV | FBVs teach the request-response cycle directly |

| Good use | Bad use |
|---|---|
| CBV for `Post` CRUD, FBV for `post_like` | CBV for a 5-line JSON action with 4 hook overrides |
| FBV that calls a shared helper function | Copy-pasting the same 10 lines into 5 FBVs |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: CBV ceremony for a tiny custom action — more code than the logic itself
class PostLikeView(View):
    def post(self, request, slug):
        post = get_object_or_404(Post, slug=slug)
        post.likes += 1
        post.save(update_fields=["likes"])
        return JsonResponse({"likes": post.likes})
```

```python
# RIGHT: FBV for the same action — the whole view fits on one screen
@require_POST
def post_like(request, slug):
    post = get_object_or_404(Post, slug=slug)
    post.likes += 1
    post.save(update_fields=["likes"])
    return JsonResponse({"likes": post.likes})
```

> [!warning]
> The opposite trap is just as common: writing a 60-line FBV for create/update/delete when `CreateView`/`UpdateView`/`DeleteView` would do it in 15 lines. Boilerplate you write yourself is boilerplate you must maintain.

```python
# WRONG: copy-pasted FBV boilerplate for every CRUD page
def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

```python
# RIGHT: generic CBV for standard CRUD; keep FBVs for custom logic
class PostCreateView(CreateView):
    model = Post
    fields = ["title", "body", "status"]
    success_url = reverse_lazy("post-list")
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** An FBV that is fine — until you need pagination and ordering.

```python
# blog/views.py (before)
from django.core.paginator import Paginator
from django.shortcuts import render

from .models import Post


def post_list(request):
    posts = Post.objects.filter(status="published").order_by("-published_at")
    page = Paginator(posts, 10).get_page(request.GET.get("page"))
    return render(request, "blog/post_list.html", {"page_obj": page})
```

**Step 2: the change.** Switch to `ListView` when the view becomes standard.

```python
# blog/views.py (after)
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

**Step 3: result.**

```text
Same page, same pagination. 8 lines instead of 6, but ordering, context,
and pagination are now declarative — and Note 08's template controls work unchanged.
```

The FBV was not wrong. It became the wrong tool when the view turned into standard CRUD. Switch styles when the job changes, not out of loyalty to one style.

---

## 8. Putting It Together

A mixed-style `views.py` — CBVs for CRUD, FBVs for custom actions.

```python
# blog/views.py
from django.http import JsonResponse
from django.shortcuts import get_object_or_404, render
from django.urls import reverse_lazy
from django.views.decorators.http import require_POST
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


def post_search(request):
    query = request.GET.get("q", "").strip()
    posts = Post.objects.filter(status="published")
    if query:
        posts = posts.filter(title__icontains=query)
    return render(request, "blog/post_search.html", {"posts": posts, "q": query})


@require_POST
def post_like(request, slug):
    post = get_object_or_404(Post, slug=slug)
    post.likes += 1
    post.save(update_fields=["likes"])
    return JsonResponse({"likes": post.likes})
```

Design notes:

- CRUD pages are CBVs; search and like are FBVs. Each tool does what it is best at.
- If `post_search` grows filtering options, keep it an FBV — CBV hooks add nothing here.
- If a third custom action needs the same author check, extract a mixin (Note 02) rather than a decorator.

---

## 9. Testing Both Styles

```python
from django.test import TestCase
from django.urls import reverse

from blog.models import Post


class MixedStyleViewTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.post = Post.objects.create(title="Hello", slug="hello", status="published")

    def test_cbv_list_view(self):
        response = self.client.get(reverse("post-list"))
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "Hello")

    def test_fbv_search_view(self):
        response = self.client.get(reverse("post-search"), {"q": "hell"})
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "Hello")

    def test_fbv_like_requires_post(self):
        response = self.client.get(reverse("post-like", kwargs={"slug": "hello"}))
        self.assertEqual(response.status_code, 405)

    def test_fbv_like_increments(self):
        response = self.client.post(reverse("post-like", kwargs={"slug": "hello"}))
        self.assertEqual(response.status_code, 200)
        self.post.refresh_from_db()
        self.assertEqual(self.post.likes, 1)
```

- Test both styles the same way: through the test client and `reverse()`.
- A trap: testing an FBV's internal function directly couples the test to implementation. Test the URL, not the function.

---

## 10. Debugging Checklist

1. `TypeError: post_list() missing 1 required positional argument: 'request'` — you passed the FBV through `as_view()` or forgot to register it in `urls.py`.
2. `TypeError` on a CBV — you registered the class itself instead of `MyView.as_view()`.
3. 405 Method Not Allowed on a POST action — the FBV lacks `@require_POST` handling or the form is missing `method="post"`.
4. View works in isolation but 404s in the project — URL pattern order: a `<slug:slug>` pattern placed before `new/` swallows the `new` path.
5. Behaviour differs between two "identical" views — one is an FBV and one is a CBV with different queryset filters; compare `get_queryset()` against the FBV query.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Using CBVs for everything, even 5-line actions | Ceremony exceeds logic; hard to read | Use FBVs for short custom actions |
| Using FBVs for all CRUD | 60 lines of repeated form boilerplate | Use generic CBVs for standard CRUD |
| Mixing styles inconsistently in one feature | Readers must learn two patterns for one flow | Pick per task: CRUD = CBV, custom = FBV |
| Forgetting `as_view()` on a CBV | `TypeError` at request time | Always write `MyView.as_view()` in `urls.py` |
| Putting `<slug:slug>` before `new/` in URLs | `/posts/new/` matches the slug pattern and 404s | Order specific paths before slug patterns |

---

## 12. Practice Exercises

- Easy: rewrite `post_list` as both an FBV and a `ListView`; confirm both render the same template.
- Easy: add `@require_POST` to a like action and verify GET returns 405.
- Medium: break it on purpose — register a CBV without `as_view()` and write down the error.
- Medium: convert a 60-line create FBV to `CreateView` and compare line counts.
- Medium: write tests for one CBV and one FBV in the same test class.
- Hard: combine this note with Note 02 — convert an FBV with `@login_required` to a CBV with `LoginRequiredMixin`.
- Hard: apply the mixed-style rule to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [writing views guide](https://docs.djangoproject.com/en/5.2/topics/class-based-views/)
- Django docs, [writing your first Django app — views](https://docs.djangoproject.com/en/5.2/intro/tutorial01/)
- Django docs, [view decorators](https://docs.djangoproject.com/en/5.2/topics/http/decorators/)

---

## Summary

> [!success] Key takeaways
> - FBVs and CBVs are equally powerful; `as_view()` makes them interchangeable in `urls.py`.
> - Use generic CBVs for standard CRUD and FBVs for short custom logic.
> - Use mixins when several views share a behaviour; use decorators or helpers for one-off FBV logic.
> - Switch styles when the job changes — loyalty to one style is the mistake.
> - Test both styles through the URL, never by calling the view directly.
> - Next: Note 04 builds the forms that CBVs and FBVs both use to collect input.
