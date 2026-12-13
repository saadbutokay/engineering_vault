> [!abstract] Goal
> Understand how Django organizes code into **Model**, **View**, and **Template**, what the framework itself does behind the scenes (the "controller" part), how a request travels through these layers, and how to decide where each piece of code belongs.

Almost every Django feature you will learn later (forms, the admin, DRF, class-based views) plugs into this structure. Learning it now makes the rest of the roadmap much easier to place in your head.

---
## 1. The Big Picture

Django follows a pattern called **MVT**:

| Letter | Layer | Job | Lives in |
|---|---|---|---|
| **M** | Model | Describes the data and talks to the database | `models.py` |
| **V** | View | Receives a request, decides what to do, returns a response | `views.py` |
| **T** | Template | Turns data into HTML for the browser | `templates/` folder |

A fourth piece sits in front of everything: the **URL dispatcher** (`urls.py`). It picks which view handles a given URL.

```mermaid
graph LR
    B["Browser"] -->|"HTTP request"| U["URL dispatcher<br/>urls.py"]
    U --> V["View<br/>views.py"]
    V <-->|"queries"| M["Model<br/>models.py"]
    M <--> D[("Database")]
    V -->|"context data"| T["Template<br/>.html"]
    T -->|"rendered HTML"| V
    V -->|"HTTP response"| B
```

> [!important] The key idea
> Each layer has **one job**. Models know about data. Views know about requests and decisions. Templates know about presentation. Keeping these separate is what makes a Django project easy to change and test.

---

## 2. MVC vs MVT

You will often hear about **MVC** (Model-View-Controller), used by frameworks such as Rails, Laravel, and Spring MVC. Django is very close to MVC, but it names things differently.

| Classic MVC | Django MVT | Notes |
|---|---|---|
| Model | **Model** | Same idea in both |
| View (presentation) | **Template** | The HTML the user sees |
| Controller (logic and routing) | **View** + **URL dispatcher** | Django's "view" is the controller's logic |

- The Django "controller" is partly **the framework itself**: it receives the request, runs middleware, and routes the URL. You write the URL patterns, and Django does the dispatching.
- The Django **View** is not what the user sees. It is a Python function or class that returns a response.
- The Django **Template** is the part that corresponds to the "view" in classic MVC.

> [!note] Do not worry about the naming
> The Django team has said they do not care much about strict MVC labels. What matters is the separation of concerns. If you come from another framework, just remember: **Django view = controller logic, Django template = presentation**.

---

## 3. The Model Layer

A model is a Python class that represents one database table. Each attribute is a column. The model layer handles:

- Defining the structure of your data
- Validating data at the field level
- Querying, creating, updating, and deleting rows through the **ORM**
- Business rules that are about the data itself (methods on the model)

```python
# blog/models.py
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-created_at"]      # newest first

    def __str__(self):
        return self.title
```

Using the ORM instead of writing SQL:

```python
Post.objects.all()                              # SELECT * FROM blog_post
Post.objects.filter(is_published=True)          # ... WHERE is_published = true
Post.objects.get(pk=1)                          # one row, or an exception
Post.objects.create(title="Hi", body="First")   # INSERT
```

> [!note]
> Models and the ORM have their own full phase (Phase 02). Here you only need to see **where the model sits** in the flow. The Phase 01 mini project does not use a database yet, so this example is for understanding the architecture.

---

## 4. The View Layer

A view is a callable that takes an `HttpRequest` and returns an `HttpResponse`. That is the entire contract.

```python
# blog/views.py
from django.shortcuts import get_object_or_404, render

from .models import Post


def post_list(request):
    posts = Post.objects.filter(is_published=True)
    return render(request, "blog/post_list.html", {"posts": posts})


def post_detail(request, pk):
    post = get_object_or_404(Post, pk=pk, is_published=True)
    return render(request, "blog/post_detail.html", {"post": post})
```

What a view typically does, in order:

1. Read input from the request (URL parameters, query string, form data, cookies, the logged-in user).
2. Ask the model layer for data, or ask it to save data.
3. Make decisions (permission checks, redirects, 404 errors).
4. Build a response: render a template, redirect, return JSON, or send a file.

A view does **not** have to use a model or a template:

```python
from django.http import HttpResponse, JsonResponse


def ping(request):
    return HttpResponse("pong")                      # plain text

def status(request):
    return JsonResponse({"status": "ok"})            # JSON, no template
```

> [!tip]
> `render(request, template_name, context)` is a shortcut that loads the template, renders it with the context dictionary, and wraps the result in an `HttpResponse`.

### Function-based vs class-based views

| Style | Example | Good for |
|---|---|---|
| Function-based (FBV) | `def post_list(request): ...` | Learning, custom logic, clarity |
| Class-based (CBV) | `class PostListView(ListView): ...` | Reusing common patterns (lists, forms, CRUD) |

Both are views and both fit MVT equally. The roadmap starts with function-based views, and class-based views come in Phase 03.

---

## 5. The Template Layer

A template is a text file (usually HTML) with placeholders and simple logic that Django fills in using the **context** that the view passes.

```html
<!-- blog/templates/blog/post_list.html -->
<h1>Latest posts</h1>

{% if posts %}
  <ul>
    {% for post in posts %}
      <li>
        <a href="{% url 'blog:post_detail' post.pk %}">{{ post.title }}</a>
        <small>{{ post.created_at|date:"d M Y" }}</small>
      </li>
    {% endfor %}
  </ul>
{% else %}
  <p>No posts yet.</p>
{% endif %}
```

```html
<!-- blog/templates/blog/post_detail.html -->
<h1>{{ post.title }}</h1>
<p>{{ post.body|linebreaks }}</p>
<a href="{% url 'blog:post_list' %}">Back to all posts</a>
```

Template syntax at a glance:

| Syntax | Name | Purpose |
|---|---|---|
| `{{ post.title }}` | Variable | Output a value |
| `{% for %}`, `{% if %}`, `{% url %}` | Tag | Logic and control flow |
| `{{ value\|date:"Y" }}` | Filter | Transform a value for display |
| `{# comment #}` | Comment | Ignored by the renderer |

> [!important] Templates are deliberately limited
> The Django Template Language is not full Python. You cannot run arbitrary code or write complex queries in it. This is intentional: it forces logic into views and models and keeps designers and developers from stepping on each other. The template language gets its own topic later in this phase.

Templates also **auto-escape** output, so `{{ comment.text }}` containing `<script>` is displayed as harmless text instead of running. This is a core defense against XSS.

---

## 6. The URL Dispatcher (the Part Django Does for You)

The dispatcher maps a URL path to a view.

```python
# blog/urls.py
from django.urls import path

from . import views

app_name = "blog"

urlpatterns = [
    path("", views.post_list, name="post_list"),
    path("<int:pk>/", views.post_detail, name="post_detail"),
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("blog/", include("blog.urls")),
]
```

| Request path | Matched by | View called |
|---|---|---|
| `/blog/` | `blog/` then `""` | `post_list(request)` |
| `/blog/3/` | `blog/` then `<int:pk>/` | `post_detail(request, pk=3)` |
| `/blog/abc/` | Nothing matches `<int:pk>` | Django returns 404 |

---

## 7. The Full Request Journey

Here is every step for a visit to `/blog/3/`:

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server (WSGI/ASGI)
    participant MW as Middleware
    participant U as URL dispatcher
    participant V as View
    participant M as Model / ORM
    participant DB as Database
    participant T as Template

    B->>S: GET /blog/3/
    S->>MW: HttpRequest object
    MW->>U: request (after security, session, auth middleware)
    U->>V: post_detail(request, pk=3)
    V->>M: get_object_or_404(Post, pk=3)
    M->>DB: SELECT ... WHERE id = 3
    DB-->>M: row
    M-->>V: Post instance
    V->>T: render with {"post": post}
    T-->>V: HTML string
    V-->>MW: HttpResponse
    MW-->>S: response (headers added, etc.)
    S-->>B: 200 OK + HTML
```

Step by step:

1. The browser sends an HTTP request. The web server hands it to Django through WSGI or ASGI.
2. Django builds an `HttpRequest` object and passes it through **middleware** (security, sessions, authentication, CSRF).
3. The **URL dispatcher** compares the path against `ROOT_URLCONF` (`config.urls`) and any included URLconfs.
4. The matched **view** runs.
5. The view uses **models** to read or write data.
6. The view passes data to a **template** as a context dictionary.
7. The rendered HTML becomes an `HttpResponse`, which flows back out through middleware to the browser.

> [!tip]
> If you cannot find where a page is produced, trace it in this exact order: root `urls.py`, app `urls.py`, view, template. This habit solves most "why is this showing up?" questions.

---

## 8. Building the Whole Thing End to End

Using the `bookshelf` project with the `blog` app from earlier, here is how the pieces connect. Assume `blog` is already in `INSTALLED_APPS`.

**Step 1: define the model** (shown in section 3).

**Step 2: create and apply migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

**Step 3: register the model in the admin so you can add data**

```python
# blog/admin.py
from django.contrib import admin

from .models import Post

admin.site.register(Post)
```

Create a superuser if you have not (`python manage.py createsuperuser`), run the server, visit `/admin/`, and add two or three posts with **Is published** ticked.

**Step 4: write the views** (section 4), **the URLs** (section 6), and **the templates** (section 5).

**Step 5: check the file layout**

```text
bookshelf/
├── manage.py
├── config/
│   ├── settings.py
│   └── urls.py             # includes blog.urls
└── blog/
    ├── models.py           # M
    ├── views.py            # V
    ├── urls.py             # dispatcher
    ├── admin.py
    └── templates/
        └── blog/
            ├── post_list.html    # T
            └── post_detail.html  # T
```

**Step 6: visit `/blog/` and `/blog/1/`** and watch each layer do its part.

---

## 9. Where Does This Code Go?

| Situation | Put it in | Reason |
|---|---|---|
| Field definitions, relationships, `__str__` | Model | It describes the data |
| "A post is visible only if published and the date has passed" | Model method or custom manager | It is a rule about the data |
| Reading `request.GET["page"]` | View | It deals with the request |
| Checking `request.user.is_authenticated` | View (or a decorator) | It is access control for a request |
| Choosing a redirect after a form succeeds | View | It is request/response flow |
| Formatting a date as "05 Mar 2025" | Template filter | It is presentation only |
| Looping to build an HTML list | Template | It is presentation |
| Complex multi-step workflow used by view, API, and command | Service function | Reusable outside the web layer |
| Running a SQL query | Model layer (ORM, manager) | Keeps the database logic in one place |

A helpful rule of thumb:

- **Fat models** (or services): data rules and queries.
- **Thin views**: just coordinate.
- **Dumb templates**: only display.

```python
# GOOD: the rule lives on the model, and views stay short
class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(is_published=True)


class Post(models.Model):
    # ... fields ...
    objects = PostQuerySet.as_manager()


def post_list(request):
    return render(request, "blog/post_list.html", {"posts": Post.objects.published()})
```

---

## 10. Where MVT Fits With Other Django Parts

| Component | Which layer it relates to |
|---|---|
| **Forms** (`forms.py`) | Between view and model: validate input, often generate model instances |
| **Admin** | A ready-made set of views and templates built from your models |
| **Middleware** | Wraps the whole request and response cycle |
| **Signals** | Hooks that react to model events |
| **Context processors** | Add data to every template context automatically |
| **Template tags and filters** | Extend the template layer |
| **Managers and QuerySets** | Extend the model layer |
| **DRF serializers** | Replace the template layer with JSON output in APIs |

```mermaid
graph TD
    Req["Request"] --> MW["Middleware"]
    MW --> URL["URL dispatcher"]
    URL --> View
    View --> Form["Forms (validation)"]
    View --> Model
    Form --> Model
    Model --> DB[("Database")]
    View --> Template
    Template --> Resp["Response"]
    View -.->|"API: serializer instead"| Resp
```

> [!note]
> In a REST API built with DRF (Phase 05), the template is swapped for a **serializer** that outputs JSON. The model and view layers stay conceptually the same. That is the payoff of a clean separation.

---

## 11. Common Mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Putting database queries inside templates (long chains, lookups in loops) | Hidden slow queries, hard to debug | Prepare the data in the view or model |
| Putting HTML strings inside views (`return HttpResponse("<h1>" + ...)`) | Unmaintainable, prone to XSS | Use templates |
| Huge views that validate, query, compute, and format everything | Hard to test or reuse | Move rules to models or services |
| Business rules in the template (`{% if user.age > 17 and ... %}`) | Rules get duplicated and drift | Compute a boolean in the view or model |
| Confusing Django's **View** with the visible page | Misplaced code | View is logic, Template is the page |
| Forgetting to pass a variable in the context | Template shows an empty value silently | Check the context dict keys |
| Wrong template path (`"post_list.html"` instead of `"blog/post_list.html"`) | `TemplateDoesNotExist` | Use the namespaced path |
| Forgetting `request` as the first argument to `render()` | `TypeError` | `render(request, template, context)` |
| Not returning a response from a view | `ValueError: The view ... didn't return an HttpResponse` | Always `return` something |
| Importing views into models or models into templates directly | Circular and tangled dependencies | Keep the flow one way: view uses model |
| Skipping `makemigrations` and `migrate` after editing a model | `no such table` errors | Run both commands |
| Registering URLs but not including the app's `urls.py` in the root | 404 for everything in the app | Add `include()` in `config/urls.py` |

---

## 12. Practice Exercises

- Draw the MVT diagram from memory, then label each arrow with what is being passed (request, queryset, context, HTML, response).
- Build the `Post` list and detail pages from section 8, add posts through the admin, and view them in the browser.
- Add `print("VIEW RUNNING")` to `post_list` and `print("TEMPLATE LOADED")` as a `{% comment %}` check in your template. Confirm that the order of events matches the sequence diagram.
- Write a view `ping` returning `HttpResponse("pong")` and another `status` returning `JsonResponse`. Wire both up and test in the browser and in the DevTools Network tab. Compare the `Content-Type` headers.
- Add `is_published=False` to one post and confirm it does not appear in the list and gives a 404 in the detail view.
- Move the `is_published=True` filter into a custom QuerySet method `published()` and use it from both views.
- Pass a `now` variable (from `django.utils.timezone`) into the list template context and display it. Then remove it and observe the silent empty output.
- Trigger these errors on purpose and read the tracebacks: wrong template name, missing `return` in a view, view not registered in `urls.py`.
- Explain in two sentences to an imaginary friend who knows MVC why Django's "view" is not the same as the MVC "view".

---

## 13. Resources

- Django FAQ, "Django appears to be a MVC framework, but you call the Controller the View": https://docs.djangoproject.com/en/5.2/faq/general/
- Django docs, Writing your first app (Part 1 to 3): https://docs.djangoproject.com/en/5.2/intro/tutorial01/
- Django docs, Views topic guide: https://docs.djangoproject.com/en/5.2/topics/http/views/
- Django docs, Templates topic guide: https://docs.djangoproject.com/en/5.2/topics/templates/
- Django docs, Models topic guide: https://docs.djangoproject.com/en/5.2/topics/db/models/
- Django docs, How Django processes a request: https://docs.djangoproject.com/en/5.2/topics/http/urls/#how-django-processes-a-request
- Django docs, Shortcut functions (`render`, `redirect`, `get_object_or_404`): https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/

---

## Summary

> [!success] Key takeaways
> - Django uses **MVT**: Model (data), View (request logic), Template (presentation), with a **URL dispatcher** routing requests to views.
> - Compared with MVC: Django **View** is the controller logic, Django **Template** is the presentation layer, and the framework itself plays part of the controller role.
> - A **view** is any callable that takes a request and returns a response. It may or may not use models or templates.
> - A **template** only displays data given in the context. The template language is intentionally limited, and it auto-escapes output.
> - The request journey is: server, middleware, URL dispatcher, view, model and database, template, response, middleware, browser.
> - Keep models rich (data rules), views thin (coordination), and templates dumb (display only).
> - Trace any page by following `config/urls.py`, then the app `urls.py`, then the view, then the template.
> - Forms, admin, middleware, signals, and DRF serializers all plug into this same structure.

---