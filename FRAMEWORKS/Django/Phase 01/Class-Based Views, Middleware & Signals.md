You have now built database models, forms, authentication, and Function-Based Views (FBVs). Look back at the views we wrote in `blog/views.py` and `catalog/views.py`—notice how similar they are?

*   Every **List view** fetches a QuerySet, filters/paginates it, and renders a template.
*   Every **Detail view** looks up a single object by ID/slug (or raises `404`) and renders a template.
*   Every **Create/Update view** checks `if request.method == "POST":`, binds a `ModelForm`, checks `form.is_valid()`, saves the object, flashes a message, and redirects (`302`).

To eliminate repeating that exact same boilerplate across 50 models, Django provides **Class-Based Views (CBVs)** and **Mixins**—allowing you to leverage Python's **Object-Oriented Inheritance** for your views!

In this final module of Phase 2, we will also master **Custom Middleware** (global hooks that wrap every request) and **Django Signals** (event-driven hooks triggered by database actions).

---
## 1. FBVs vs. CBVs: When to Use Functions vs. Classes

A **Class-Based View (CBV)** is a Python class that inherits from `django.views.View`. Instead of branching on `if request.method == "POST":`, a CBV dispatches HTTP verbs to dedicated methods named after the verb: **`def get(self, request):`**, **`def post(self, request):`**, **`def delete(self, request):`**.

### How `.as_view()` Works Under the Hood

Django's URL router (`urls.py`) always expects a **callable function** that takes `request`. How do we pass a Class to `path()`? By calling **`MyView.as_view()`**!

```
  Browser Request (POST /blog/posts/new/)
                   │
                   ▼
  urls.py: path("posts/new/", PostCreateView.as_view(), name="post-create")
                   │
                   │  1. .as_view() creates a fresh instance of PostCreateView
                   │     (thread-safe: every request gets its own instance!)
                   ▼
  PostCreateView.setup(request, *args, **kwargs)
                   │  Attaches self.request, self.args, self.kwargs
                   ▼
  PostCreateView.dispatch(request, *args, **kwargs)
                   │  Inspects request.method ("POST")
                   ├──► If "GET"  ──► calls self.get(request, *args, **kwargs)
                   └──► If "POST" ──► calls self.post(request, *args, **kwargs)
```

### Industrial Decision Matrix: FBV vs. CBV

| Feature | **Function-Based Views (FBVs)** | **Class-Based Views (CBVs)** |
| :--- | :--- | :--- |
| **Code Style** | Explicit, step-by-step procedural flow. What you see is what runs. | Declarative, OOP inheritance. Heavy lifting happens in parent classes. |
| **Code Reuse** | Limited (via decorators and helper functions). | **Exceptional** (via Inheritance, Generic Views, and Mixins). |
| **Pagination** | Must manually import and wire `Paginator` in every view. | Built-in! Just add `paginate_by = 10` on `ListView`. |
| **Best Used For...** | **Custom, non-standard endpoints:** Webhooks, multi-form wizard pages, complex custom actions, health checks. | **Standard CRUD pages:** Listing, viewing, creating, updating, and deleting models. |

**Industrial Consensus:** Good Django engineers are fluent in **both**. Use **Generic CBVs** for standard CRUD views to save hundreds of lines of boilerplate, and use **FBVs** (or base `View`) when a view's flow is unique and forcing it into a Generic CBV would feel unnatural.

---

## 2. Base Views: `View`, `TemplateView`, `RedirectView`

At the root of Django's CBV hierarchy sit three foundational classes:

### 1. `django.views.View` (The Master Base Class)

Every CBV in Django inherits from `View`. You use `View` directly when you want clean `get()` / `post()` method separation without using a Generic Model view:

```python
from django.http import HttpRequest, HttpResponse, JsonResponse
from django.views import View


class HealthCheckView(View):
    # Optional: explicitly restrict allowed HTTP methods (others get 405 Method Not Allowed)
    http_method_names = ["get", "head", "options"]

    def get(self, request: HttpRequest, *args, **kwargs) -> JsonResponse:
        return JsonResponse({"status": "healthy", "engine": "Django 5.2 CBV"})
```

### 2. `TemplateView` (Render a Template with Context)

Use `TemplateView` for static or semi-dynamic pages (Home page, About Us, Dashboard summary) that just render a template:

```python
from django.views.generic import TemplateView
from blog.models import Post


class HomePageView(TemplateView):
    template_name = "pages/home.html"
    # Static context variables can be passed directly via extra_context:
    extra_context = {
        "headline": "Welcome to Industrial Django 5.2 LTS",
        "subtitle": "Built with Class-Based Views, Mixins, and Custom User Auth.",
    }

    # Dynamic context variables (that query the DB per request) go in get_context_data():
    def get_context_data(self, **kwargs) -> dict:
        context = super().get_context_data(**kwargs)
        context["total_posts"] = Post.objects.published().count()
        return context
```

### 3. `RedirectView` (Clean URL Redirects)

Use `RedirectView` when an old URL changes or when redirecting a root path:

```python
from django.views.generic import RedirectView

# Inside urls.py:
# Redirects /articles/ -> /blog/ (302 temporary by default; set permanent=True for 301)
path("articles/", RedirectView.as_view(pattern_name="blog:post-list", permanent=False)),
```

---

## 3. Generic Display & Editing Views (The CRUD Powerhouses)

Django provides **5 Generic Views** in `django.views.generic` that handle 90% of all database CRUD operations:

| Generic View | Purpose | Default `template_name` | Default Template Variable (`context_object_name`) |
| :--- | :--- | :--- | :--- |
| **`ListView`** | Display a list of objects (with optional pagination!). | `<app>/<model>_list.html`<br>*(e.g. `blog/post_list.html`)* | `object_list` AND `<model>_list` *(e.g. `post_list`)* |
| **`DetailView`** | Display a single object looked up by `pk` or `slug`. | `<app>/<model>_detail.html`<br>*(e.g. `blog/post_detail.html`)* | `object` AND `<model>` *(e.g. `post`)* |
| **`CreateView`** | Render a blank `ModelForm` on `GET`; validate, save & redirect on `POST`. | `<app>/<model>_form.html`<br>*(e.g. `blog/post_form.html`)* | `form` |
| **`UpdateView`** | Render a pre-filled `ModelForm` on `GET`; validate, update & redirect on `POST`. | `<app>/<model>_form.html`<br>*(Shares template with `CreateView`!)* | `form` AND `object` / `<model>` |
| **`DeleteView`** | Render confirmation page on `GET`; delete row & redirect on `POST`. | `<app>/<model>_confirm_delete.html` | `object` / `<model>` |

### Two Critical Rules When Configuring Generic CBVs

#### 1. URL Parameter Naming (`pk` or `slug`)

By default, `DetailView`, `UpdateView`, and `DeleteView` look for **`<int:pk>`** (or **`<slug:slug>`**) in your `urls.py` path!

*   If your `urls.py` uses `path("posts/<int:pk>/", ...)`, you don't have to configure anything!
*   If your `urls.py` uses a custom parameter name like `path("posts/<int:post_id>/", ...)`, you simply set **`pk_url_kwarg = "post_id"`** on the CBV class so Django knows which URL parameter holds the Primary Key.

#### 2. `reverse_lazy()` vs. `reverse()` on Class Attributes

When setting `success_url` at the class attribute level (e.g., on `DeleteView`), you **MUST** use **`django.urls.reverse_lazy()`**, NOT `reverse()`!

*   **Why?** Python evaluates class attributes when `views.py` is first imported—*before* `urls.py` has finished loading! Calling `reverse()` at import time crashes with `ImproperlyConfigured: The included URLconf doesn't have any patterns in it`. `reverse_lazy()` waits until the view actually redirects at runtime to resolve the URL.

---

## 4. The 4 Key CBV Methods to Override (Industrial Mastery)

In real-world projects, you rarely use a bare 2-line Generic View. Instead, you customize behavior by overriding **four core methods**. Memorize these four signatures:

### 1. `get_queryset(self)` — Custom Filtering & Query Optimization

Override `get_queryset()` whenever you need to filter rows based on `self.request.GET`, restrict rows to `self.request.user`, or attach `.select_related()` / `.prefetch_related()`:

```python
class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"  # Overrides default 'object_list'
    paginate_by = 10               # Automatic pagination (10 posts per page)!

    def get_queryset(self):
        search_query = self.request.GET.get("q", "").strip()
        return (
            Post.objects.published()
            .search(search_query)
            .select_related("category", "author")
            .prefetch_related("tags")
        )
```

#### How `paginate_by = 10` Works in Templates

Simply adding `paginate_by = 10` to `ListView` automatically slices the SQL query (`LIMIT 10 OFFSET ...`) and injects **`is_paginated`** and **`page_obj`** into your template! Combined with `[Django 5.1+ / 5.2 LTS]` `{% querystring %}`, pagination takes 5 lines of HTML:

```html
{% if is_paginated %}
    <div class="pagination">
        {% if page_obj.has_previous %}
            <a href="{% querystring page=page_obj.previous_page_number %}">&laquo; Prev</a>
        {% endif %}
        <span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>
        {% if page_obj.has_next %}
            <a href="{% querystring page=page_obj.next_page_number %}">Next &raquo;</a>
        {% endif %}
    </div>
{% endif %}
```

---

### 2. `get_context_data(self, **kwargs)` — Passing Extra Variables to Templates

Override `get_context_data()` whenever your template needs extra variables beyond the primary model/list:

```python
    def get_context_data(self, **kwargs) -> dict:
        # 1. ALWAYS call super().get_context_data(**kwargs) FIRST!
        context = super().get_context_data(**kwargs)
        # 2. Add your custom keys to the context dictionary:
        context["search_query"] = self.request.GET.get("q", "").strip()
        context["page_title"] = "Engineering Blog"
        # 3. Return the dictionary:
        return context
```

---

### 3. `form_valid(self, form)` — Custom Logic When a Form Succeeds

On `CreateView` and `UpdateView`, Django automatically calls `form_valid(self, form)` right after `form.is_valid()` returns `True`.
Remember how we used `post = form.save(commit=False)` in our FBV to set `post.author = request.user`? In a CBV, **`form.instance`** is the unsaved model instance!

```python
class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    form_class = PostForm
    template_name = "blog/post_form.html"

    def form_valid(self, form: PostForm) -> HttpResponse:
        # 1. Attach the logged-in user directly to form.instance before saving!
        form.instance.author = self.request.user
        messages.success(self.request, f"Article '{form.instance.title}' created!")
        # 2. super().form_valid(form) saves the instance, saves m2m tags,
        #    and redirects to self.object.get_absolute_url()!
        return super().form_valid(form)
```

---

### 4. `get_object(self, queryset=None)` — Custom Single-Object Lookup Hooks

On `DetailView`, `UpdateView`, and `DeleteView`, `get_object()` fetches the single record from the database. You can override it to perform side effects or custom checks on the fetched object:

```python
class PostDetailView(DetailView):
    model = Post
    template_name = "blog/post_detail.html"
    context_object_name = "post"
    pk_url_kwarg = "post_id"

    def get_object(self, queryset=None) -> Post:
        post: Post = super().get_object(queryset)
        # Enforce draft visibility check
        if (
            post.status != Post.Status.PUBLISHED
            and post.author != self.request.user
            and not self.request.user.is_superuser
        ):
            raise PermissionDenied("This article has not been published yet.")
        # Atomic view counter increment
        Post.objects.filter(id=post.id).update(views_count=F("views_count") + 1)
        post.refresh_from_db(fields=["views_count"])
        return post
```

---

## 5. Mixins: Mastering Multiple Inheritance in CBVs

In Python OOP, a **Mixin** is a small, focused class designed to provide one specific piece of reusable behavior (like requiring login, checking permissions, or adding a flash message) to a CBV via **Multiple Inheritance**.

### The #1 Rule of Mixins: Python's MRO (Left-to-Right Order)

In Python, Method Resolution Order (MRO) reads parent classes **from left to right**.
Because `View` (and `CreateView`, `UpdateView`, etc.) sits at the end of the `dispatch()` chain, **Mixins MUST ALWAYS go to the LEFT of the base Generic View class!**

```python
# CORRECT (Mixins on the LEFT, Generic View on the far RIGHT):
class PostUpdateView(LoginRequiredMixin, UserPassesTestMixin, UpdateView):
    ...

# BROKEN (UpdateView is on the left, so LoginRequiredMixin.dispatch() is NEVER called!):
class BrokenPostUpdateView(UpdateView, LoginRequiredMixin):
    ...
```

---

### Essential Built-In Django Mixins

1.  **`LoginRequiredMixin`** (`from django.contrib.auth.mixins import LoginRequiredMixin`):
    *   The CBV equivalent of `@login_required`. Redirects unauthenticated guests to `LOGIN_URL`.
2.  **`UserPassesTestMixin`** (`from django.contrib.auth.mixins import UserPassesTestMixin`):
    *   Calls a **`def test_func(self) -> bool:`** method that you write. If `test_func()` returns `False`, Django automatically raises `403 Forbidden` (`PermissionDenied`)!
3.  **`PermissionRequiredMixin`** (`from django.contrib.auth.mixins import PermissionRequiredMixin`):
    *   The CBV equivalent of `@permission_required`. Checks `permission_required = "blog.publish_post"`.
4.  **`SuccessMessageMixin`** (`from django.contrib.messages.views import SuccessMessageMixin`):
    *   Automatically triggers `messages.success()` when a `CreateView`, `UpdateView`, or `DeleteView` succeeds (`success_message = "Post '%(title)s' was saved!"`).

#### Version Flag: `[Django 5.1+ / 5.2 LTS / 6.0]` Exempting a CBV from `LoginRequiredMiddleware`

If your project enables `LoginRequiredMiddleware` (from Phase 2.6.4) and you want to make a specific CBV public using `@login_not_required`, decorate the class with `@method_decorator`:

```python
from django.contrib.auth.decorators import login_not_required
from django.utils.decorators import method_decorator

@method_decorator(login_not_required, name="dispatch")
class PublicPostListView(ListView):
    ...
```

---

### Writing Your Own Reusable Custom Mixin (`AuthorRequiredMixin`)

Notice that both `PostUpdateView` and `PostDeleteView` need the exact same ownership check: *"Only the post's author or a superuser is allowed."*
Instead of repeating that code in both views, we write a **Custom Mixin** once!

```python
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin


class AuthorRequiredMixin(LoginRequiredMixin, UserPassesTestMixin):
    """
    Reusable Mixin ensuring the user is logged in AND is either the object's
    author or a superuser. Otherwise returns 403 Forbidden.
    """
    def test_func(self) -> bool:
        obj = self.get_object()
        return obj.author == self.request.user or self.request.user.is_superuser
```

Now any view in your entire project can enforce author ownership simply by inheriting from `AuthorRequiredMixin`!

---

## 6. Middleware: How Global Request/Response Hooks Work

Remember the **Onion Diagram** from Phase 2.1? **Middleware** is a lightweight plugin system that wraps your entire Django application, inspecting or modifying **every `HttpRequest` on the way in** and **every `HttpResponse` on the way out**.

```
               ┌──────────────────────────────────────────┐
               │       Custom RequestTimingMiddleware     │
Request ──────►│  1. start_time = time.perf_counter()     │
               │     │                                    │
               │     ▼                                    │
               │  2. response = self.get_response(request)│──► [ Views / DB ]
               │     │                                    │◄──
               │     ▼                                    │
Response ◄─────│  3. duration = time.perf_counter() - ... │
               │     response["X-Request-Duration-Ms"]    │
               └──────────────────────────────────────────┘
```

### Writing a Custom Middleware Class

In modern Django, a Middleware is a callable class with two methods:

1. **`__init__(self, get_response)`**: Runs **once** when the web server boots up. Stores `self.get_response` (which points to the next middleware in the chain, or the final view).
2. **`__call__(self, request)`**: Runs on **every single HTTP request**.
   *   Code **before** `response = self.get_response(request)` runs on the **Request phase (top-to-bottom)**.
   *   Code **after** `response = self.get_response(request)` runs on the **Response phase (bottom-to-top)**.
   *   **Short-circuiting:** If your middleware returns an `HttpResponse` (e.g., `403 Forbidden` for a blocked IP or `503 Service Unavailable` during maintenance) *without* calling `self.get_response(request)`, the request stops immediately and never reaches the view!

Let's look at a production-ready custom middleware in **`config/middleware.py`**:

```python
# config/middleware.py
import time
from typing import Callable
from django.http import HttpRequest, HttpResponse, JsonResponse


class RequestTimingMiddleware:
    """
    Industrial Middleware that:
    1. Blocks any IP address in a blocklist (short-circuiting before the view).
    2. Measures exact server processing time in milliseconds for every request.
    3. Attaches an 'X-Process-Time-Ms' header to every HTTP response.
    """
    BLOCKED_IPS: set[str] = set()  # e.g., {"203.0.113.99"}

    def __init__(self, get_response: Callable[[HttpRequest], HttpResponse]) -> None:
        self.get_response = get_response

    def __call__(self, request: HttpRequest) -> HttpResponse:
        # --- 1. PRE-VIEW (REQUEST PHASE) ---
        client_ip = request.META.get("REMOTE_ADDR", "")
        if client_ip in self.BLOCKED_IPS:
            return JsonResponse(
                {"error": "Access denied from your IP address."},
                status=403,
            )

        start_time = time.perf_counter()

        # --- 2. HAND OFF TO NEXT MIDDLEWARE / VIEW ---
        response = self.get_response(request)

        # --- 3. POST-VIEW (RESPONSE PHASE) ---
        duration_ms = (time.perf_counter() - start_time) * 1000
        response["X-Process-Time-Ms"] = f"{duration_ms:.2f}ms"

        return response
```

To activate it, you simply append `"config.middleware.RequestTimingMiddleware"` to the `MIDDLEWARE` list in `config/settings.py`!

---

## 7. Django Signals (`pre_save`, `post_save`, `post_delete`) & Best Practices

Django includes a built-in "Observer / Event" dispatcher called **Signals**. Signals allow certain *senders* (like a Model being saved or deleted) to notify a set of *receiver* functions that an action just took place.

### 1. Core Built-In Model Signals (`django.db.models.signals`)

*   **`pre_save`**: Sent right **before** a model's `.save()` method writes to the database.
*   **`post_save`**: Sent right **after** `.save()` finishes writing to the database. Passes a boolean **`created`** (`True` if a new row was inserted via `INSERT`, `False` if an existing row was updated via `UPDATE`).
*   **`pre_delete` / `post_delete`**: Sent right before / after a model instance is deleted.
*   **`m2m_changed`**: Sent when a `ManyToManyField` (like `post.tags`) has items added, removed, or cleared.

---

### 2. How to Write & Register a Signal Properly (`signals.py` + `apps.py`)

Remember in Phase 2.6 when we wanted every new `CustomUser` to automatically get a linked `Profile` row, whether the user was created via `/accounts/register/`, `/admin/`, or `manage.py createsuperuser`?

A **`post_save`** signal on `CustomUser` guarantees a `Profile` is created every time a new user is saved!

#### Step A: Write the receiver in `accounts/signals.py`

```python
# accounts/signals.py
from django.conf import settings
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import Profile


@receiver(post_save, sender=settings.AUTH_USER_MODEL)
def create_Profile_for_new_user(sender, instance, created: bool, **kwargs) -> None:
    """
    Automatically creates a 1:1 Profile whenever a new CustomUser row is created.
    """
    if created:
        Profile.objects.get_or_create(user=instance)
```

#### Step B: Import `signals.py` inside `accounts/apps.py` (`ready()` method)

**Beginner Trap:** If you create `accounts/signals.py` and never import it anywhere, Python never executes the `@receiver` decorator and your signal will **never fire**!
And you cannot import `signals` at the top of `models.py` without risking circular imports.
**Industrial Standard:** Always import your app's `signals` inside the **`ready(self)`** method of **`apps.py`**:

```python
# accounts/apps.py
from django.apps import AppConfig


class AccountsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "accounts"

    def ready(self) -> None:
        # Import signal handlers when Django finishes loading all models
        import accounts.signals  # noqa: F401
```

#### Version Flag: `[Django 5.0+ / 5.2 LTS / 6.0]` Asynchronous Signal Receivers

**In Django 5.0+, 5.2 LTS, and 6.0:** `@receiver` functions can now be **`async def` coroutines**, and custom signals can be dispatched asynchronously using `await my_signal.asend(...)`! If a synchronous `send()` triggers an `async def` receiver, Django automatically adapts it using `async_to_sync`.

---

### 3. Critical Industrial Lesson: When to Use Signals (And When NOT To)

In the Django community, **overusing Signals is considered the #1 architectural anti-pattern**.

#### Why Overusing Signals is Dangerous

1. **Hidden Control Flow ("Spooky Action at a Distance"):** Imagine reading `order.save()` in a view, and mysteriously an invoice is generated, 3 database tables are mutated, and a Slack webhook fires—because 4 different apps attached `post_save` signals to `Order`! A new engineer reading `views.py` or `models.py` has no idea those side effects exist.
2. **Signals Run Synchronously Inside the Same Thread:** Contrary to a common beginner myth, **Django Signals are NOT asynchronous background tasks!** If your `post_save` signal takes 3 seconds to send an email, the user's HTTP response freezes for 3 seconds! (For slow background tasks, we use **Celery** in Phase 4.2, or `transaction.on_commit()`).
3. **Bulk Operations Bypass Signals:** Calling `Post.objects.filter(...).update(...)` or `.bulk_create()` **does NOT trigger `pre_save` or `post_save` signals**!

#### The Industrial Rule of Thumb for Signals

*   **DO NOT use `pre_save` to set a field on the SAME model** (e.g., generating `self.slug` from `self.title` on `Post`). Put that directly inside `Post.save()` so it is explicit and easy to find!
*   **DO NOT use Signals for complex core business workflows** (like processing a checkout order). Put that in an explicit function/service method (e.g., `create_order_and_notify()`).
*   **DO use Signals for decoupled cross-app side effects:**
    *   When App A (`accounts` or a third-party package you don't own) saves a model and App B (`profiles` or `audit_log`) needs to react without modifying App A's code.
    *   Invalidating a cache key when a model is updated or deleted.

---

## Hands-On Implementation
Upgrading `blog`, `accounts` & `config`!

Let's upgrade your `~/projects/django_fundamentals` project right now to use **Generic CBVs**, a custom **`AuthorRequiredMixin`**, a **`PostDeleteView`**, **Custom Middleware**, and **Account Profile Signals**!

### Step 1: Activate the `post_save` Signal in `accounts`

1. Create **`accounts/signals.py`** using the exact code from **Section 2.7.7 (Step A)** above.
2. Update **`accounts/apps.py`** to add the `ready(self)` method from **Step B** above.
3. *(Optional cleanup)* In `accounts/views.py`, you can remove `Profile.objects.get_or_create(user=user)` from `register_view` because the `post_save` signal now creates the `Profile` automatically whenever `form.save()` creates a user!

---

### Step 2: Add `RequestTimingMiddleware`

1. Create **`config/middleware.py`** using the code from **Section 2.7.6** above.
2. Open **`config/settings.py`** and add `"config.middleware.RequestTimingMiddleware"` to the bottom of `MIDDLEWARE`:

```python
# config/settings.py
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    # Custom Industrial Middleware:
    "config.middleware.RequestTimingMiddleware",
]
```

---

### Step 3: Refactor `blog/views.py` to Clean Industrial CBVs (+ `PostDeleteView`!)

Open **`blog/views.py`** and replace its contents with these 5 clean Class-Based Views:

```python
# blog/views.py
from django.contrib import messages
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.core.exceptions import PermissionDenied
from django.db.models import F, QuerySet
from django.http import HttpResponse
from django.urls import reverse_lazy
from django.views.generic import (
    CreateView,
    DeleteView,
    DetailView,
    ListView,
    UpdateView,
)
from .forms import PostForm
from .models import Post


class AuthorRequiredMixin(LoginRequiredMixin, UserPassesTestMixin):
    """
    Reusable Mixin: Requires the user to be logged in AND be either
    the post's author or a superuser.
    """
    def test_func(self) -> bool:
        post: Post = self.get_object()
        return post.author == self.request.user or self.request.user.is_superuser


class PostListView(ListView):
    model = Post
    template_name = "blog/post_list.html"
    context_object_name = "posts"
    paginate_by = 5  # Automatic pagination!

    def get_queryset(self) -> QuerySet[Post]:
        search_query = self.request.GET.get("q", "").strip()
        return (
            Post.objects.published()
            .search(search_query)
            .select_related("category", "author")
            .prefetch_related("tags")
        )

    def get_context_data(self, **kwargs) -> dict:
        context = super().get_context_data(**kwargs)
        context["search_query"] = self.request.GET.get("q", "").strip()
        return context


class PostDetailView(DetailView):
    model = Post
    template_name = "blog/post_detail.html"
    context_object_name = "post"
    pk_url_kwarg = "post_id"

    def get_queryset(self) -> QuerySet[Post]:
        return Post.objects.select_related("category", "author").prefetch_related("tags")

    def get_object(self, queryset=None) -> Post:
        post: Post = super().get_object(queryset)
        if (
            post.status != Post.Status.PUBLISHED
            and post.author != self.request.user
            and not self.request.user.is_superuser
        ):
            raise PermissionDenied("This article has not been published yet.")

        Post.objects.filter(id=post.id).update(views_count=F("views_count") + 1)
        post.refresh_from_db(fields=["views_count"])
        return post


class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    form_class = PostForm
    template_name = "blog/post_form.html"
    extra_context = {"page_title": "Create New Article"}

    def form_valid(self, form: PostForm) -> HttpResponse:
        form.instance.author = self.request.user
        messages.success(self.request, f"Post '{form.instance.title}' was created!")
        return super().form_valid(form)


class PostUpdateView(AuthorRequiredMixin, UpdateView):
    model = Post
    form_class = PostForm
    template_name = "blog/post_form.html"
    pk_url_kwarg = "post_id"

    def get_context_data(self, **kwargs) -> dict:
        context = super().get_context_data(**kwargs)
        context["page_title"] = f"Edit: {self.object.title}"
        return context

    def form_valid(self, form: PostForm) -> HttpResponse:
        messages.success(self.request, f"Changes to '{form.instance.title}' were saved!")
        return super().form_valid(form)


class PostDeleteView(AuthorRequiredMixin, DeleteView):
    model = Post
    template_name = "blog/post_confirm_delete.html"
    context_object_name = "post"
    pk_url_kwarg = "post_id"
    success_url = reverse_lazy("blog:post-list")

    def form_valid(self, form) -> HttpResponse:
        messages.warning(self.request, f"Article '{self.object.title}' was deleted.")
        return super().form_valid(form)
```

---

### Step 4: Update `blog/urls.py` & Add Delete Template + Pagination UI

Update **`blog/urls.py`** to call `.as_view()` on your new CBVs:

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = "blog"

urlpatterns = [
    path("", views.PostListView.as_view(), name="post-list"),
    path("posts/new/", views.PostCreateView.as_view(), name="post-create"),
    path("posts/<int:post_id>/", views.PostDetailView.as_view(), name="post-detail"),
    path("posts/<int:post_id>/edit/", views.PostUpdateView.as_view(), name="post-update"),
    path("posts/<int:post_id>/delete/", views.PostDeleteView.as_view(), name="post-delete"),
]
```

Create **`blog/templates/blog/post_confirm_delete.html`**:

```html
<!-- blog/templates/blog/post_confirm_delete.html -->
{% extends "base.html" %}

{% block title %}Delete {{ post.title }} | {{ block.super }}{% endblock title %}

{% block content %}
    <div class="card" style="border-left: 5px solid #dc2626;">
        <h1>Confirm Deletion</h1>
        <p>Are you sure you want to permanently delete the article <strong>"{{ post.title }}"</strong>?</p>
        <form method="POST">
            {% csrf_token %}
            <button type="submit" class="btn" style="background-color: #dc2626;">Yes, Delete Permanently</button>
            <a href="{{ post.get_absolute_url }}" style="margin-left: 1rem;">Cancel</a>
        </form>
    </div>
{% endblock content %}
```

In **`blog/templates/blog/post_detail.html`**, add Edit and Delete links visible only to the author or superuser (right below `<hr>` or at the bottom of the card):

```html
        {% if user == post.author or user.is_superuser %}
            <div style="margin-top: 1.5rem; padding-top: 1rem; border-top: 1px solid #e2e8f0;">
                <a href="{% url 'blog:post-update' post_id=post.id %}" class="btn">Edit Article</a>
                <a href="{% url 'blog:post-delete' post_id=post.id %}" style="color: #dc2626; margin-left: 1rem;">Delete Article</a>
            </div>
        {% endif %}
```

And at the bottom of **`blog/templates/blog/post_list.html`** (right before `{% endblock content %}`), add pagination controls powered by `ListView.paginate_by` and `[Django 5.1+ / 5.2 LTS]` `{% querystring %}`:

```html
    {% if is_paginated %}
        <div class="card" style="display: flex; justify-content: space-between; align-items: center;">
            {% if page_obj.has_previous %}
                <a href="{% querystring page=page_obj.previous_page_number %}">&larr; Previous Page</a>
            {% else %}
                <span></span>
            {% endif %}

            <span>Page <strong>{{ page_obj.number }}</strong> of {{ page_obj.paginator.num_pages }}</span>

            {% if page_obj.has_next %}
                <a href="{% querystring page=page_obj.next_page_number %}">Next Page &rarr;</a>
            {% else %}
                <span></span>
            {% endif %}
        </div>
    {% endif %}
```

### Test It Live!

1. Run `python manage.py runserver` and open browser DevTools (**Network** tab) on `http://127.0.0.1:8000/blog/`.
2. Click the HTTP response headers for `/blog/`—you will see your custom **`X-Process-Time-Ms: 4.12ms`** header injected by `RequestTimingMiddleware`!
3. Test creating, editing, and deleting a post through your new Class-Based Views!

---

## Knowledge Check

Test your mastery of Class-Based Views, Mixins, Middleware, and Signals:

1. **CBV `.as_view()` & `reverse_lazy()`:**
   * Which method on a CBV inspects `request.method` (`"GET"`, `"POST"`, etc.) and routes the request to `self.get()` or `self.post()`?
   * Why must you use `success_url = reverse_lazy("blog:post-list")` instead of `reverse("blog:post-list")` when defining `success_url` as a class attribute on `DeleteView`?
2. **Overriding CBV Methods:**
   * In `CreateView`, how do you attach `self.request.user` as the `author` of the new object before it is saved to the database?
   * Why is it mandatory to call `context = super().get_context_data(**kwargs)` as the first line inside `get_context_data()`?
3. **Mixins & MRO:**
   * Why does `class MyView(UpdateView, LoginRequiredMixin):` fail to protect the view from unauthenticated users, and how do you fix the inheritance order?
4. **Custom Middleware:**
   * In a custom middleware's `__call__(self, request)` method, how do you "short-circuit" a request (for example, blocking a banned IP address) so the view never executes?
5. **Django Signals:**
   * Why must you import `your_app.signals` inside the `ready(self)` method of `apps.py`?
   * Do Django Signals execute asynchronously in a background thread, or synchronously in the same request thread? And why shouldn't you use a `pre_save` signal just to auto-populate `slug` from `title` on the same model?

---

## Practice Exercise and Milestone Project 2

### Part A: Quick Exercise (Refactor `catalog` Views to CBVs)

1. In `catalog/views.py`, convert your `product_list`, `product_detail`, and `product_create` views into **`ProductListView(ListView)`** (with `paginate_by = 10`), **`ProductDetailView(DetailView)`**, and **`ProductCreateView(LoginRequiredMixin, CreateView)`**.
2. Update `catalog/urls.py` to use `.as_view()`.

---

### Milestone Project 2: Multi-User Publishing / Blog Platform

Look at your roadmap—**you have just completed the entire Phase 2 (Django Core)!**

Right after Phase 2.7 sits **Milestone Project 2: Multi-User Publishing / Blog Platform**.
You already have 80% of this platform running inside `~/projects/django_fundamentals`! To complete **Milestone Project 2**, we can add the final missing feature to our Blog Platform:

*   **Interactive Reader Comments (`Comment` Model & Form):**
    *   A `Comment` model in `blog/models.py` linked via `ForeignKey` to `Post` (`related_name="comments"`) and `ForeignKey` to `settings.AUTH_USER_MODEL` (`related_name="comments"`), with `body`, `is_approved`, and `created_at`.
    *   Rendering approved comments on `PostDetailView` (optimized with `Prefetch`) and allowing logged-in users to submit comments right on the article page!
    *   Moderating comments via `TabularInline` and a bulk `"Approve selected comments"` action in `blog/admin.py`.

---