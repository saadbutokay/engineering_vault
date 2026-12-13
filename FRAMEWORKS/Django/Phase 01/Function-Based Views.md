> [!abstract] Goal
> Write views as plain Python functions: receive a request, return a response. Learn the view contract, the common response shortcuts, how to handle different HTTP methods, how to raise errors such as 404 and 403, how to use decorators, and how to structure views so they stay small and testable.

A **function-based view (FBV)** is the simplest and most explicit way to write a Django view. Nothing is hidden: you can read the function from top to bottom and see exactly what happens. Class-based views come later in the roadmap, and they are easier to understand once you are comfortable with FBVs.

---

## 1. The View Contract

A view is any callable that:

1. Takes an `HttpRequest` as its **first** argument.
2. Returns an `HttpResponse` (or a subclass), **or raises an exception**.

```python
# blog/views.py
from django.http import HttpResponse


def hello(request):
    return HttpResponse("Hello, world")
```

```python
# blog/urls.py
from django.urls import path

from . import views

urlpatterns = [
    path("hello/", views.hello, name="hello"),
]
```

```mermaid
graph LR
    A["URL dispatcher"] -->|"request + captured kwargs"| B["view function"]
    B -->|"HttpResponse"| C["Middleware, then browser"]
    B -.->|"raise Http404 / PermissionDenied"| D["Django error handling"]
```

> [!important]
> Pass the function **itself** in `urls.py` (`views.hello`), not the result of calling it (`views.hello()`). Django calls it for you on each request.

### 1.1 Arguments a view receives

| Argument | Source |
|---|---|
| `request` | Always first. Built by Django from the incoming HTTP request |
| Captured values | From the route, as keyword arguments (`pk`, `slug`, `year`, ...) |
| Extra kwargs | From the optional `kwargs` dict in `path()` |

```python
# route: path("<int:year>/<slug:slug>/", views.post_by_year_slug)
def post_by_year_slug(request, year, slug):
    ...
```

---

## 2. Returning Responses

### 2.1 `HttpResponse` and its subclasses

```python
from django.http import (
    HttpResponse,
    HttpResponseRedirect,
    HttpResponseNotFound,
    HttpResponseBadRequest,
    HttpResponseForbidden,
    HttpResponseNotAllowed,
    JsonResponse,
)

def examples(request):
    HttpResponse("OK", content_type="text/plain")        # 200
    HttpResponse("Created", status=201)                  # custom status
    HttpResponseRedirect("/blog/")                       # 302
    HttpResponseNotFound("Nope")                         # 404
    HttpResponseBadRequest("Bad input")                  # 400
    HttpResponseForbidden("Not allowed")                 # 403
    HttpResponseNotAllowed(["GET", "POST"])              # 405 with Allow header
    JsonResponse({"status": "ok"})                       # 200, application/json
```

The exact set of attributes and methods on request and response objects is the next topic. For now the important point is that **every view must return one of these (or raise)**.

### 2.2 `render()`: the workhorse

```python
from django.shortcuts import render


def post_list(request):
    context = {"posts": POSTS, "page_title": "Latest posts"}
    return render(request, "blog/post_list.html", context)
```

`render(request, template_name, context=None, content_type=None, status=None, using=None)` loads the template, renders it with the context dictionary, and returns an `HttpResponse`.

Pass `status=` when the page itself should carry a non-200 code:

```python
return render(request, "blog/form.html", {"errors": errors}, status=400)
```

> [!note]
> Passing `request` to `render()` is what lets context processors (`request`, `user`, `messages`) work in the template.

### 2.3 `redirect()`

```python
from django.shortcuts import redirect

redirect("blog:post_list")                       # by URL name
redirect("blog:post_detail", pk=3)               # name plus arguments
redirect(post)                                   # model instance with get_absolute_url()
redirect("/some/path/")                          # literal URL
redirect("https://example.com/")                 # absolute URL
redirect("blog:post_list", permanent=True)       # 301 instead of 302
```

| Status | Meaning | Use when |
|---|---|---|
| 302 (default) | Temporary redirect | After form submission, login, anything that may change |
| 301 (`permanent=True`) | Permanent redirect | The URL has moved for good (browsers and search engines cache it) |

### 2.4 `JsonResponse`

```python
from django.http import JsonResponse


def api_posts(request):
    data = [{"id": p["id"], "title": p["title"]} for p in POSTS]
    return JsonResponse(data, safe=False)        # safe=False is required for a top-level list


def api_status(request):
    return JsonResponse({"status": "ok"})        # dict: safe=True default is fine
```

### 2.5 Choosing the right response

| You want to | Use |
|---|---|
| Show an HTML page | `render()` |
| Send the user to another URL | `redirect()` |
| Return JSON | `JsonResponse` |
| Return plain text or custom bytes | `HttpResponse` |
| Send a file download | `FileResponse` |
| Return only a status code | `HttpResponse(status=204)` |

---

## 3. Fetching Data: Shortcuts and Errors

### 3.1 In-memory data (no database yet)

The Phase 01 mini project has no database, so the examples here use a list of dictionaries. The view logic is identical when you later swap in the ORM.

```python
# blog/views.py
POSTS = [
    {"id": 1, "title": "Hello Django", "body": "My first post."},
    {"id": 2, "title": "Understanding URLs", "body": "Routing is simple once you see it."},
]


def post_detail(request, pk):
    for post in POSTS:
        if post["id"] == pk:
            return render(request, "blog/post_detail.html", {"post": post})
    raise Http404("Post not found")
```

### 3.2 Raising `Http404`

```python
from django.http import Http404

raise Http404("Post not found")
```

- Django catches it and returns a 404 response.
- With `DEBUG = True` you see the message in the technical 404 page. With `DEBUG = False`, Django renders your `404.html` if you have one.
- Use `raise`, not `return`. Raising stops the function immediately, which keeps the code flat.

### 3.3 `get_object_or_404()` (once you have models)

```python
from django.shortcuts import get_object_or_404, get_list_or_404

post = get_object_or_404(Post, pk=pk, is_published=True)
posts = get_list_or_404(Post, author=author)       # 404 if the list is empty
```

It also accepts a `QuerySet` or a manager as the first argument: `get_object_or_404(Post.objects.published(), pk=pk)`.

### 3.4 Other exceptions with built-in handling

| Exception | Import | Result |
|---|---|---|
| `Http404` | `django.http` | 404 Not Found |
| `PermissionDenied` | `django.core.exceptions` | 403 Forbidden |
| `SuspiciousOperation` | `django.core.exceptions` | 400 Bad Request |
| `BadRequest` | `django.core.exceptions` | 400 Bad Request |
| Any other exception | n/a | 500 Server Error |

```python
from django.core.exceptions import PermissionDenied


def post_edit(request, pk):
    post = get_object_or_404(Post, pk=pk)
    if post.author != request.user:
        raise PermissionDenied          # shows 403.html or the default 403 page
    ...
```

---

## 4. Handling HTTP Methods

One URL often serves more than one method. A view can check `request.method`.

```python
def contact(request):
    if request.method == "POST":
        # handle the submitted form
        ...
        return redirect("blog:contact_done")

    # otherwise treat it as GET: show the empty form
    return render(request, "blog/contact.html")
```

Method values are **uppercase** strings: `"GET"`, `"POST"`, `"PUT"`, `"PATCH"`, `"DELETE"`, `"HEAD"`, `"OPTIONS"`.

### 4.1 The GET / POST / redirect pattern

This is the standard pattern for any HTML form, and it is worth memorizing.

```mermaid
sequenceDiagram
    participant B as Browser
    participant V as View

    B->>V: GET /blog/new/
    V-->>B: 200 HTML form
    B->>V: POST /blog/new/ (form data)
    alt data valid
        V-->>B: 302 redirect to /blog/7/
        B->>V: GET /blog/7/
        V-->>B: 200 the new post
    else data invalid
        V-->>B: 200 or 400, form again with errors
    end
```

The redirect after a successful POST is called **Post/Redirect/Get (PRG)**. It prevents the "resubmit the form?" prompt and duplicate submissions when the user refreshes.

### 4.2 A complete form view without Django forms

Django forms (validation, rendering, model forms) have their own phase. This version uses raw `request.POST` so you can see the mechanics.

```python
# blog/views.py
def post_create(request):
    errors = {}
    title = ""
    body = ""

    if request.method == "POST":
        title = request.POST.get("title", "").strip()
        body = request.POST.get("body", "").strip()

        if not title:
            errors["title"] = "Title is required."
        if len(title) > 200:
            errors["title"] = "Title must be 200 characters or fewer."
        if not body:
            errors["body"] = "Body is required."

        if not errors:
            new_id = max(p["id"] for p in POSTS) + 1
            POSTS.append({"id": new_id, "title": title, "body": body})
            return redirect("blog:post_detail", pk=new_id)

    context = {"errors": errors, "title": title, "body": body}
    status = 400 if errors else 200
    return render(request, "blog/post_form.html", context, status=status)
```

```html
<!-- blog/templates/blog/post_form.html -->
<form method="post">
  {% csrf_token %}

  <label>Title
    <input type="text" name="title" value="{{ title }}">
  </label>
  {% if errors.title %}<p class="error">{{ errors.title }}</p>{% endif %}

  <label>Body
    <textarea name="body">{{ body }}</textarea>
  </label>
  {% if errors.body %}<p class="error">{{ errors.body }}</p>{% endif %}

  <button type="submit">Save</button>
</form>
```

> [!danger] CSRF token
> Every `<form method="post">` that posts to your own site needs `{% csrf_token %}`. Without it, `CsrfViewMiddleware` rejects the request with **403 Forbidden**. Do not "fix" this by disabling the middleware.

> [!warning]
> The in-memory `POSTS` list is shared by the whole server process and resets on restart. It is only a stand-in until Phase 02 introduces the database. Do not use module-level mutable data like this in real code.

### 4.3 Restricting methods with decorators

```python
from django.views.decorators.http import require_GET, require_POST, require_http_methods, require_safe


@require_GET
def post_list(request):
    ...

@require_POST
def post_delete(request, pk):
    ...

@require_http_methods(["GET", "POST"])
def post_create(request):
    ...

@require_safe          # GET and HEAD only
def health(request):
    ...
```

A request with any other method receives **405 Method Not Allowed** with an `Allow` header listing the permitted ones.

| Decorator | Allows |
|---|---|
| `require_GET` | GET |
| `require_POST` | POST |
| `require_safe` | GET, HEAD |
| `require_http_methods([...])` | Any list you give |

> [!important]
> Anything that **changes data** (delete, create, update) must not be reachable by GET. A link such as `<a href="/blog/3/delete/">` that deletes on GET can be triggered by crawlers, browser prefetching, or a malicious image tag. Use a form with POST and a CSRF token.

---

## 5. Using Decorators on Views

Decorators wrap a view to add behaviour before or after it runs.

```python
from django.contrib.auth.decorators import login_required, permission_required
from django.views.decorators.cache import never_cache


@login_required
def dashboard(request):
    ...

@login_required(login_url="/accounts/login/")
def settings_page(request):
    ...

@permission_required("blog.delete_post", raise_exception=True)
def post_delete(request, pk):
    ...

@never_cache
def live_status(request):
    ...
```

- `login_required` redirects anonymous users to `settings.LOGIN_URL` with `?next=<current path>`. Authentication is covered in Phase 04.
- `permission_required(..., raise_exception=True)` gives a 403 instead of redirecting to the login page.

### 5.1 Stacking decorators

Decorators apply from the **bottom up**, so the top one runs first.

```python
@login_required          # runs first: is the user logged in?
@require_POST            # then: is the method POST?
def post_delete(request, pk):
    ...
```

### 5.2 Writing your own decorator

```python
# core/decorators.py
from functools import wraps

from django.core.exceptions import PermissionDenied


def staff_only(view_func):
    @wraps(view_func)                       # keeps the original name and docstring
    def wrapper(request, *args, **kwargs):
        if not request.user.is_staff:
            raise PermissionDenied
        return view_func(request, *args, **kwargs)
    return wrapper
```

```python
@staff_only
def admin_report(request):
    ...
```

Always use `functools.wraps`. Without it the wrapped function loses its `__name__`, which makes debugging and URL introspection confusing.

---

## 6. Sending Data to Templates

The **context** is a dictionary. Its keys become template variable names.

```python
def post_list(request):
    context = {
        "posts": POSTS,
        "page_title": "Latest posts",
        "total": len(POSTS),
    }
    return render(request, "blog/post_list.html", context)
```

```html
<h1>{{ page_title }}</h1>
<p>{{ total }} post{{ total|pluralize }}</p>
```

Tips:

- Pick clear key names. They are the public interface between the view and the template.
- Prepare data in the view (filtering, sorting, counting), and let the template only display it.
- Pass only what the template needs. Avoid `locals()`, which leaks every local variable into the template and hides what the template depends on.

```python
# AVOID
return render(request, "blog/post_list.html", locals())

# PREFER
return render(request, "blog/post_list.html", {"posts": posts})
```

---

## 7. Working With the Request

A brief tour of what views usually read from `request`. The next topic covers the request and response objects in depth.

```python
def search(request):
    query = request.GET.get("q", "")           # /search/?q=django
    page = request.GET.get("page", "1")
    results = [p for p in POSTS if query.lower() in p["title"].lower()] if query else []
    return render(request, "blog/search.html", {"query": query, "results": results})
```

| Attribute | Holds |
|---|---|
| `request.method` | `"GET"`, `"POST"`, ... |
| `request.GET` | Query string parameters (`QueryDict`) |
| `request.POST` | Form data from a POST body (`QueryDict`) |
| `request.user` | The current user (needs authentication middleware) |
| `request.session` | Session dictionary |
| `request.COOKIES` | Cookies sent by the browser |
| `request.headers` | Request headers (case-insensitive) |
| `request.path` | Path without query string |

Always use `.get("key", default)` on `request.GET` and `request.POST`. Square brackets (`request.GET["q"]`) raise `MultiValueDictKeyError` (a 400-style crash) if the key is missing.

---

## 8. Pagination (a Common View Task)

```python
from django.core.paginator import Paginator


def post_list(request):
    paginator = Paginator(POSTS, 5)                       # 5 per page
    page_obj = paginator.get_page(request.GET.get("page"))
    return render(request, "blog/post_list.html", {"page_obj": page_obj})
```

`get_page()` is forgiving: a missing or invalid page number gives page 1, and a number that is too large gives the last page.

```html
{% for post in page_obj %}
  <h2>{{ post.title }}</h2>
{% endfor %}

<nav>
  {% if page_obj.has_previous %}
    <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
  {% endif %}

  Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}

  {% if page_obj.has_next %}
    <a href="?page={{ page_obj.next_page_number }}">Next</a>
  {% endif %}
</nav>
```

---

## 9. Returning Other Kinds of Content

### 9.1 A file download

```python
from django.http import FileResponse


def download_report(request):
    return FileResponse(
        open("reports/summary.pdf", "rb"),
        as_attachment=True,
        filename="summary.pdf",
    )
```

`FileResponse` streams the file and closes it for you.

### 9.2 Plain text and custom headers

```python
def robots_txt(request):
    lines = ["User-agent: *", "Disallow: /admin/"]
    return HttpResponse("\n".join(lines), content_type="text/plain")


def with_headers(request):
    response = HttpResponse("hello")
    response["Cache-Control"] = "max-age=60"
    response["X-Custom"] = "demo"
    return response
```

### 9.3 Empty responses

```python
def ping(request):
    return HttpResponse(status=204)          # 204 No Content
```

---

## 10. Messages: One-Time Feedback

The messages framework stores a note in the session and shows it once on the next page.

```python
from django.contrib import messages


def post_create(request):
    if request.method == "POST":
        # ... validate and save ...
        messages.success(request, "Post created.")
        return redirect("blog:post_list")
    return render(request, "blog/post_form.html")
```

```html
{% if messages %}
  <ul class="messages">
    {% for message in messages %}
      <li class="{{ message.tags }}">{{ message }}</li>
    {% endfor %}
  </ul>
{% endif %}
```

Available levels: `debug`, `info`, `success`, `warning`, `error`. It works because `MessageMiddleware`, `SessionMiddleware`, and the `messages` context processor are enabled by default.

---

## 11. Async Views (Brief)

Django supports `async def` views. They are useful when a view waits on slow I/O such as an HTTP call to another service.

```python
import httpx
from django.http import JsonResponse


async def external_status(request):
    async with httpx.AsyncClient() as client:
        r = await client.get("https://example.com/health")
    return JsonResponse({"upstream": r.status_code})
```

Rules of thumb:

- Run under an ASGI server for the full benefit. Under WSGI, Django runs async views in a temporary event loop.
- Sync-only code (including most ORM calls) cannot be called directly from async views. The ORM has async variants such as `aget()` and `async for`. Django 5.0 added `aget_object_or_404`.
- Do not make a view async "just because". Stay with normal `def` views until you have a real reason. Phase 06 covers this properly.

---

## 12. Organizing Views

### 12.1 Keep views thin

A good FBV reads like an outline:

```python
def post_create(request):
    if request.method == "POST":
        data, errors = validate_post_data(request.POST)       # validation helper
        if not errors:
            post = create_post(**data)                         # business logic elsewhere
            messages.success(request, "Post created.")
            return redirect(post)
        return render(request, "blog/post_form.html", {"errors": errors, **data}, status=400)
    return render(request, "blog/post_form.html")
```

Move validation, business rules, and queries into forms, model methods, managers, or service functions. A view should mainly translate HTTP into function calls and back.

### 12.2 Naming conventions

| Pattern | Example |
|---|---|
| `<model>_<action>` | `post_list`, `post_detail`, `post_create`, `post_update`, `post_delete` |
| Names match URL names | view `post_detail`, URL name `post_detail` |
| Verbs for actions | `publish_post`, `toggle_like` |

### 12.3 Reduce nesting with early returns

```python
# Nested
def post_edit(request, pk):
    if request.user.is_authenticated:
        post = get_object_or_404(Post, pk=pk)
        if post.author == request.user:
            ...
        else:
            return HttpResponseForbidden()
    else:
        return redirect("login")

# Flat with guard clauses
def post_edit(request, pk):
    if not request.user.is_authenticated:
        return redirect("login")
    post = get_object_or_404(Post, pk=pk)
    if post.author != request.user:
        raise PermissionDenied
    ...
```

### 12.4 Splitting a large `views.py`

When the file grows past a few hundred lines, turn it into a package (`views/__init__.py`, `post_views.py`, `comment_views.py`) and re-export names in `__init__.py`, as described for models earlier in this phase.

---

## 13. FBV vs CBV

| | Function-based | Class-based |
|---|---|---|
| Readability | Explicit, linear | Needs knowledge of the base classes |
| Reuse | Via decorators and helper functions | Via inheritance and mixins |
| Common CRUD | You write each step | `ListView`, `DetailView`, `CreateView`, ... do it |
| Method handling | `if request.method == ...` | Separate `get()`, `post()` methods |
| Best for | Learning, custom or unusual flows, small views | Repetitive CRUD pages, shared behaviour |

Both are fully supported and both can coexist in one project. Learn FBVs first so that you understand what class-based views automate.

---

## 14. A Complete Example

```python
# blog/views.py
from django.contrib import messages
from django.http import Http404, JsonResponse
from django.shortcuts import redirect, render
from django.views.decorators.http import require_GET, require_http_methods, require_POST

POSTS = [
    {"id": 1, "title": "Hello Django", "body": "My first post."},
    {"id": 2, "title": "Understanding URLs", "body": "Routing is simple."},
]


def _find_post(pk):
    for post in POSTS:
        if post["id"] == pk:
            return post
    raise Http404("Post not found")


@require_GET
def post_list(request):
    return render(request, "blog/post_list.html", {"posts": POSTS})


@require_GET
def post_detail(request, pk):
    return render(request, "blog/post_detail.html", {"post": _find_post(pk)})


@require_http_methods(["GET", "POST"])
def post_create(request):
    errors = {}
    title = body = ""
    if request.method == "POST":
        title = request.POST.get("title", "").strip()
        body = request.POST.get("body", "").strip()
        if not title:
            errors["title"] = "Title is required."
        if not body:
            errors["body"] = "Body is required."
        if not errors:
            new_id = max((p["id"] for p in POSTS), default=0) + 1
            POSTS.append({"id": new_id, "title": title, "body": body})
            messages.success(request, "Post created.")
            return redirect("blog:post_detail", pk=new_id)
    status = 400 if errors else 200
    return render(
        request, "blog/post_form.html",
        {"errors": errors, "title": title, "body": body},
        status=status,
    )


@require_POST
def post_delete(request, pk):
    post = _find_post(pk)
    POSTS.remove(post)
    messages.success(request, "Post deleted.")
    return redirect("blog:post_list")


@require_GET
def api_posts(request):
    return JsonResponse({"count": len(POSTS), "results": POSTS})
```

```python
# blog/urls.py
from django.urls import path

from . import views

app_name = "blog"

urlpatterns = [
    path("", views.post_list, name="post_list"),
    path("new/", views.post_create, name="post_create"),
    path("api/posts/", views.api_posts, name="api_posts"),
    path("<int:pk>/", views.post_detail, name="post_detail"),
    path("<int:pk>/delete/", views.post_delete, name="post_delete"),
]
```

```html
<!-- delete button inside post_detail.html -->
<form method="post" action="{% url 'blog:post_delete' pk=post.pk %}">
  {% csrf_token %}
  <button type="submit">Delete</button>
</form>
```

---

## 15. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Not returning a response (missing `return`) | `ValueError: The view ... didn't return an HttpResponse object. It returned None` | Return on every code path |
| Forgetting `request` as the first parameter | `TypeError: takes 0 positional arguments but 1 was given` | `def my_view(request, ...)` |
| Parameter name differs from the route's name | `TypeError: got an unexpected keyword argument` | Match names exactly |
| `render("template.html", context)` without `request` | `TypeError` or missing `user` and `request` in the template | `render(request, "template.html", context)` |
| Calling the view in `urls.py` (`views.hello()`) | Error at startup | Pass `views.hello` |
| Returning a `str` or dict instead of a response | `AttributeError` about `.get` on the response | Wrap in `HttpResponse` or `JsonResponse` |
| `JsonResponse([...])` with a list | `TypeError: In order to allow non-dict objects...` | `safe=False` or wrap in a dict |
| `return Http404(...)` instead of `raise` | 500 error | `raise Http404(...)` |
| `request.POST["title"]` when the key may be missing | `MultiValueDictKeyError` | `request.POST.get("title", "")` |
| Missing `{% csrf_token %}` in a POST form | 403 CSRF verification failed | Add the tag |
| Changing data on GET | Accidental deletes by crawlers or prefetch | Require POST |
| Rendering a success page directly after POST | Duplicate submission on refresh | Redirect after success (PRG) |
| Comparing method in lowercase (`"post"`) | Branch never runs | Use `"POST"` |
| Putting heavy logic in the view | Hard to test and reuse | Move to models or services |
| Using `locals()` as context | Leaks variables, unclear dependencies | Build an explicit dict |
| Using mutable module-level data for real state | Lost on restart, shared between users | Use a database or cache |
| Decorators in the wrong order | Check runs after another one unexpectedly | Remember: top decorator runs first |
| Omitting `@wraps` in custom decorators | Wrong function names in debugging | Use `functools.wraps` |
| Assuming `redirect()` follows the redirect itself | Code after it still runs if you do not `return` | Always `return redirect(...)` |

---

## 16. Practice Exercises

- Write a view `hello(request)` returning plain text, a second returning HTML via `HttpResponse("<h1>...</h1>")`, and a third returning JSON. Compare the `Content-Type` headers in the DevTools Network tab.
- Build the in-memory blog from section 14: list, detail, create, delete, and a JSON endpoint. Add the templates and wire the URLs.
- Visit `/blog/999/` and confirm the 404. Then add a `404.html` in the project-level `templates/` folder, set `DEBUG = False` with a valid `ALLOWED_HOSTS`, and see your custom page.
- Remove `{% csrf_token %}` from a form, submit it, read the 403 page, and then restore the tag.
- Try opening `/blog/1/delete/` in the browser address bar (a GET). Confirm you get 405 from `@require_POST`.
- Refactor the create view so that a successful POST redirects, then test by refreshing after a successful submit. Compare with a version that renders directly after POST.
- Write a `search` view reading `request.GET.get("q")` and filter `POSTS` by title, case-insensitively. Show "No results" when empty.
- Add pagination (3 per page) to the list view with Previous and Next links.
- Write a custom decorator `log_calls` that prints the request method and path before running the view. Use `@wraps`.
- Stack `@require_GET` and your own decorator, then swap their order and explain the difference.
- Add `messages.success()` to the create view and display messages in a base template.
- Raise `PermissionDenied` in a view and observe the 403 page. Add a `403.html` template to customize it.
- Add a view that returns a `FileResponse` for a small text file with `as_attachment=True` and watch the `Content-Disposition` header.

---

## 17. Resources

- Django docs, Writing views: https://docs.djangoproject.com/en/5.2/topics/http/views/
- Django docs, Shortcut functions: https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/
- Django docs, View decorators (`require_http_methods`, `never_cache`): https://docs.djangoproject.com/en/5.2/topics/http/decorators/
- Django docs, Request and response objects: https://docs.djangoproject.com/en/5.2/ref/request-response/
- Django docs, Pagination: https://docs.djangoproject.com/en/5.2/topics/pagination/
- Django docs, The messages framework: https://docs.djangoproject.com/en/5.2/ref/contrib/messages/
- Django docs, Cross Site Request Forgery protection: https://docs.djangoproject.com/en/5.2/howto/csrf/
- Django docs, Asynchronous support: https://docs.djangoproject.com/en/5.2/topics/async/
- Django tutorial, Part 3 (views): https://docs.djangoproject.com/en/5.2/intro/tutorial03/

---

## Summary

> [!success] Key takeaways
> - A function-based view is a function that takes `request` (plus captured URL values) and **returns an `HttpResponse` or raises an exception**.
> - Use `render()` for HTML, `redirect()` for redirects, `JsonResponse` for JSON, and `HttpResponse` or `FileResponse` for everything else.
> - Raise `Http404` and `PermissionDenied` to produce error responses. Use `get_object_or_404()` once you have models.
> - Branch on `request.method` (uppercase strings), or restrict methods with `require_GET`, `require_POST`, and `require_http_methods`.
> - Use the **POST, then redirect, then GET** pattern after a successful form submission, and include `{% csrf_token %}` in every POST form.
> - Never change data on a GET request.
> - Read request data with `.get()` and defaults. Build explicit context dictionaries instead of `locals()`.
> - Decorators wrap views (`login_required`, `never_cache`, your own with `functools.wraps`). Stacked decorators run from the top down.
> - Keep views thin: validation and business rules belong in forms, models, or services.
> - FBVs are explicit and ideal for learning. CBVs reduce repetition for standard CRUD pages, and both can live in the same project.

---