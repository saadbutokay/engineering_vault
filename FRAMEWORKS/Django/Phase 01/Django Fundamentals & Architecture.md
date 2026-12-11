Now we move from concepts into writing real **Django** code. In this lesson, you will learn how Django is architected, set up an industrial-grade project structure on **Python 3.12+ / Django 5.2 LTS**, trace the exact path of an HTTP request through the framework, and build your first URL routes and Views.

---
## 1. Philosophy: What is a Web Framework?

If you wanted to build a web server in raw Python without a framework, you would have to manually:

1. Open a network socket and parse raw HTTP text bytes.
2. Write regular expressions to match URL paths like `/products/42/`.
3. Manage database connection pools and write raw SQL queries.
4. Build a session/cookie cryptography system for user logins.
5. Defend against SQL Injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).

A **Web Framework** is a reusable collection of battle-tested code that handles all of that infrastructure for you, so you can focus on writing your application's unique business logic.

### "Batteries-Included" (Django) vs. Micro-Frameworks (Flask / FastAPI)

In the Python ecosystem, frameworks fall into two philosophies:

| Feature | **Django ("Batteries-Included")** | **Micro-Frameworks (Flask / FastAPI)** |
| :--- | :--- | :--- |
| **Core Philosophy** | Gives you **everything** out of the box in one unified, official package. | Gives you only URL routing and request/response handling; you assemble the rest. |
| **Database ORM** | Built-in (**Django ORM** + **Migrations**). | None built-in (you install SQLAlchemy + Alembic separately). |
| **Authentication** | Built-in (`User` model, sessions, permissions, groups, password hashing). | None built-in (you build it or install third-party libraries). |
| **Admin Dashboard** | Built-in (**Django Admin**—instant CRUD UI for your database). | None built-in. |
| **Security** | Built-in (CSRF, XSS, Clickjacking, SQLi protection enabled by default). | Must be configured manually or via extensions. |
| **Project Structure** | Standardized—every Django codebase looks familiar to any Django engineer. | Unopinionated—every team invents their own folder structure. |
| **Best Use Cases** | Full-featured web apps, SaaS platforms, E-commerce, Content systems, large team REST APIs (with DRF). | Lightweight microservices, pure async I/O proxies, ML model inference wrappers. |

#### Version Flag: Python & Django Version Matrix

*   **`[Django 5.2 LTS]`** (Released April 2025, Long-Term Support until April 2028): Supports **Python 3.10, 3.11, 3.12, 3.13, and 3.14**. This is the current industrial production standard.
*   **`[Django 6.0]`**: Drops Python 3.10 and 3.11; **requires Python 3.12 or newer**. Since we are using **Python 3.12+**, your environment is 100% compatible with both Django 5.2 LTS and Django 6.0!

---

## 2. Architecture: Understanding MVT vs. MVC

For decades, software engineers have used a design pattern called **MVC (Model-View-Controller)** to separate data from user interfaces.

Django follows this exact same separation of concerns, but calls it **MVT (Model-View-Template)**.

### Why the Different Name?

In traditional MVC, the developer writes the **Controller** (the code that receives a request and decides what to do). In Django, the framework itself acts as the "Controller" (via its URL dispatcher), and the Python function/class you write to handle a request is called a **View**.

| Traditional MVC Term | **Django MVT Term** | Responsibility in Django |
| :--- | :--- | :--- |
| **Model** | **Model (`models.py`)** | **The Data Layer.** Defines your database tables, relationships, and business rules using Python classes. |
| **View** | **Template (`templates/*.html`)** | **The Presentation Layer.** Defines *how* data looks to the user (HTML files with placeholders). *(In Phase 3 DRF, Serializers replace Templates to output JSON).* |
| **Controller** | **View (`views.py`) + URLconf (`urls.py`)** | **The Logic Layer (The Chef).** Receives the `HttpRequest`, talks to the **Model** to fetch/save data, and chooses which **Template** (or JSON) to return as an `HttpResponse`. |

```
                       ┌──────────────────────────────────────┐
                       │          DJANGO FRAMEWORK            │
                       │                                      │
┌──────────────┐       │  1. Request    ┌──────────────────┐  │       ┌──────────────┐
│              │ ──────┼──────────────► │   View           │ ◄┼─────► │  Model       │
│   Browser    │       │                │   (views.py)     │  │  2.   │  (models.py) │
│   (Client)   │       │                └────────┬─────────┘  │ Query └──────┬───────┘
│              │ ◄─────┼──────────────┐          │ 3. Pass    │              │
└──────────────┘       │  4. Rendered │          ▼    Data    │              ▼
                       │     Response │ ┌──────────────────┐  │       ┌──────────────┐
                       │              └─┤   Template       │  │       │  Database    │
                       │                │   (*.html)       │  │       │  (Postgres)  │
                       │                └──────────────────┘  │       └──────────────┘
                       └──────────────────────────────────────┘
```

**The Restaurant Analogy:**

*   **Model (`models.py`):** The **Walk-in Fridge / Pantry** where raw ingredients (database records) are stored and organized.
*   **View (`views.py`):** The **Chef** who takes your order (`HttpRequest`), grabs ingredients from the fridge (`Model`), and cooks the meal.
*   **Template (`*.html`):** The **Plating & Presentation** that makes the meal look appealing before it is served to the customer's table (`HttpResponse`).

---

## 3. Setup: Installing Django, `django-admin`, and `manage.py`

Let's set up your first Django project using industrial best practices.

### Step 1: Create Project Directory & Virtual Environment

Open your terminal and run:

```bash
# 1. Create a workspace directory
mkdir -p ~/projects/django_fundamentals
cd ~/projects/django_fundamentals

# 2. Create a Python 3.12+ virtual environment named .venv
python3 -m venv .venv

# 3. Activate the virtual environment
# On Linux / macOS:
source .venv/bin/activate
# On Windows (PowerShell):
# .venv\Scripts\Activate.ps1

# 4. Upgrade pip and install Django 5.2 LTS
pip install --upgrade pip
pip install "Django>=5.2,<6.0"

# 5. Verify installation and version
python -m django --version
# Output: 5.2.x

# 6. Freeze dependencies
pip freeze > requirements.txt
```

---

### Step 2: `django-admin` vs. `manage.py` (And the Industrial `config .` Pattern)

When you install Django, it gives you a command-line tool called **`django-admin`**.

#### Beginner vs. Industrial Project Creation

If you run `django-admin startproject mysite` (without a dot at the end), Django creates a confusing double-nested folder: `mysite/mysite/settings.py`.

**Industrial Best Practice:** Name your configuration package **`config`** (or `core`) and put a **dot (`.`)** at the end of the command! This tells Django: *"Create the project right here in my current folder without creating an extra wrapper directory."*

Run this inside `~/projects/django_fundamentals`:

```bash
django-admin startproject config .
```

Look at your clean directory tree now:

```
django_fundamentals/          <-- Your Git repository root
├── .venv/                    <-- Virtual environment (ignored in .gitignore)
├── requirements.txt          <-- Pinned packages
├── manage.py                 <-- Your project control script!
└── config/                   <-- Project-wide configuration package
    ├── __init__.py
    ├── asgi.py               <-- Async Server Gateway Interface entry point
    ├── settings.py           <-- Master configuration file
    ├── urls.py               <-- Root URL table of contents
    └── wsgi.py               <-- Web Server Gateway Interface entry point
```

#### What is the difference between `django-admin` and `manage.py`?

*   **`django-admin`**: The global CLI tool installed with Django. You only use it **once** at the very beginning to run `django-admin startproject config .`.
*   **`manage.py`**: A thin wrapper script around `django-admin` created inside your project root. Before running any command, `manage.py` automatically points the `DJANGO_SETTINGS_MODULE` environment variable to `"config.settings"`.
*   **Rule:** Once your project is created, **always use `python manage.py <command>`**, never `django-admin`.

Let's test your server right now:
```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser—you will see the famous Django rocket launch page! Press `Ctrl + C` in your terminal to stop the server.

#### Version Flag: `[Django 5.2 LTS+]` Automatic Model Imports in `manage.py shell`

When you run `python manage.py shell` to open an interactive Python prompt connected to your project:

*   **In Django 5.2 LTS and Django 6.0:** Django **automatically imports all models** from all your installed apps right when the shell starts! You can immediately type `User.objects.all()` without writing `from django.contrib.auth.models import User`. (Run `python manage.py shell -v 2` to see the list of auto-imported objects).
*   *Alternative in Django 5.1 and earlier:* You had to manually type `from myapp.models import MyModel` every time you opened the shell, or install `django-extensions` (`shell_plus`).

---

## 4. Project vs. App: Django's Modular Architecture

One of the most important concepts in Django is the difference between a **Project** and an **App**:

*   **A Project (`config/`)**: The entire website and its global configuration (`settings.py`, root `urls.py`, server entry points). A project is a collection of settings and multiple **Apps**.
*   **An App (`pages/`, `blog/`, `accounts/`, `orders/`)**: A self-contained Python package that does **one specific job** in your system.

    ```
    ┌─────────────────────────────────────────────────────────────────────────┐
    │                    DJANGO PROJECT (config/)                             │
    │         Global settings.py, Root urls.py, wsgi.py, asgi.py              │
    ├─────────────────────┬─────────────────────┬─────────────────────────────┤
    │   App 1: accounts/  │   App 2: catalog/   │   App 3: orders/            │
    │   - models.py       │   - models.py       │   - models.py               │
    │   - views.py        │   - views.py        │   - views.py                │
    │   - urls.py         │   - urls.py         │   - urls.py                 │
    │   - tests.py        │   - tests.py        │   - tests.py                │
    └─────────────────────┴─────────────────────┴─────────────────────────────┘
    ```

**Why split a Project into multiple Apps?**

Imagine putting 100 database tables into a single `models.py` file and 300 endpoints into a single `views.py` file—it would be a 15,000-line nightmare! Splitting by domain (`accounts`, `catalog`, `orders`, `payments`) keeps every file small, focused, and modular.

---

### Creating Your First App (`startapp`)

Let's create an app called **`pages`** (for our core pages and health checks) and an app called **`blog`** (for articles):

```bash
python manage.py startapp pages
python manage.py startapp blog
```

Let's inspect the files Django generated inside `blog/` and `config/`:

#### 1. Inside `config/` (Project Configuration Files)

*   **`settings.py`**: The brain of your project. Controls `INSTALLED_APPS`, `MIDDLEWARE`, `DATABASES`, `TEMPLATES`, `SECRET_KEY`, and `DEBUG`.
*   **`urls.py`**: The master URL routing table (maps top-level URL prefixes like `/blog/` to specific apps).
*   **`wsgi.py` (Web Server Gateway Interface)**: The synchronous entry point used by production servers like **Gunicorn** to serve your Django app.
*   **`asgi.py` (Asynchronous Server Gateway Interface)**: The modern asynchronous entry point used by servers like **Uvicorn** or **Daphne** (supports both synchronous HTTP, async views, and WebSockets).

#### 2. Inside `blog/` (App Files)

*   **`apps.py`**: Holds the configuration class for this app (`BlogConfig`).
*   **`models.py`**: Where you define database tables (`class Post(models.Model):`).
*   **`views.py`**: Where you write request handler functions or classes.
*   **`admin.py`**: Where you register your models so they appear in the Django Admin dashboard.
*   **`tests.py`**: Where you write automated unit and integration tests for this app.
*   **`migrations/`**: A folder where Django stores auto-generated Python files that track changes to your `models.py` database schema.

---

### The Golden Rule After Running `startapp`: Register It in `INSTALLED_APPS`!

Creating an app with `startapp` only creates the folder on disk—Django doesn't know it exists until you register it in **`config/settings.py`**!

Open `config/settings.py` and find `INSTALLED_APPS`. Industrial teams split `INSTALLED_APPS` into three clean sections (or simply group custom apps at the bottom):

```python
# config/settings.py

INSTALLED_APPS = [
    # 1. Default Django Apps (Batteries Included!)
    "django.contrib.admin",         # The built-in Admin site
    "django.contrib.auth",          # Authentication system (Users, Groups, Permissions)
    "django.contrib.contenttypes",  # Tracks all models installed in your project
    "django.contrib.sessions",      # Session framework (stateful login cookies)
    "django.contrib.messages",      # One-time flash notifications ("Profile saved!")
    "django.contrib.staticfiles",   # Manages CSS, JavaScript, and static images

    # 2. Third-Party Apps (e.g., rest_framework, django_filters - added later)

    # 3. Local Project Apps (Always use the explicit AppConfig path!)
    "pages.apps.PagesConfig",
    "blog.apps.BlogConfig",
]
```

---

## 5. The Request Lifecycle: How a Request Travels Through Django

Every time a user visits a URL or an app calls your API, the HTTP request travels through a strict, predictable pipeline inside Django. Memorize this flow—it will help you debug 99% of backend issues:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        THE DJANGO REQUEST LIFECYCLE                         │
└─────────────────────────────────────────────────────────────────────────────┘

  [ 1. Client Browser / Mobile App ]
                 │
                 │  HTTP Request (GET /blog/posts/42/)
                 ▼
  [ 2. Web Server: WSGI (wsgi.py) or ASGI (asgi.py) ]
                 │  Translates raw network bytes into a Python HttpRequest object
                 ▼
  [ 3. Request Middleware Peel (settings.MIDDLEWARE top-to-bottom) ]
                 │  - SecurityMiddleware (HTTPS checks)
                 │  - SessionMiddleware (Reads 'sessionid' cookie)
                 │  - CsrfViewMiddleware (Verifies CSRF security token on POST)
                 │  - AuthenticationMiddleware (Attaches 'request.user'!)
                 ▼
  [ 4. Root URL Router (config/urls.py -> blog/urls.py) ]
                 │  Matches '/blog/posts/42/' -> extracts id=42 -> calls view!
                 ▼
  [ 5. The View (blog/views.py -> post_detail(request, id=42)) ]
                 │
                 ├──────► [ 6a. Model (blog/models.py) ] ◄──► [ Database ]
                 │              Fetches Post #42 from DB
                 │
                 └──────► [ 6b. Template (templates/...) or JSON ]
                                Injects Post #42 data into HTML or JSON
                 │
                 │  Returns HttpResponse / JsonResponse object
                 ▼
  [ 7. Response Middleware Peel (settings.MIDDLEWARE bottom-to-top) ]
                 │  Sets cookies, compresses headers, adds security headers
                 ▼
  [ 8. Web Server (WSGI / ASGI) -> Client Browser ]
```

**Notice Step 3 & Step 7 (Middleware works like an Onion):**

*   On the way **IN** (Request), Django runs `MIDDLEWARE` from **top to bottom**. That is why `SessionMiddleware` *must* appear above `AuthenticationMiddleware` in `settings.py`—Django must read the session cookie first before it can figure out which `request.user` is logged in!
*   On the way **OUT** (Response), Django runs `MIDDLEWARE` in reverse, from **bottom to top**.

---

## 6. URL Routing: Path Converters, `include()`, and `reverse()`

When a request finishes passing through Middleware, Django opens **`config/urls.py`** and scans the `urlpatterns` list **from top to bottom**, stopping at the very first route that matches.

### 1. Path Converters (Capturing Dynamic Values from the URL)

Instead of hardcoding `/blog/posts/1/`, `/blog/posts/2/`, etc., you use **angle brackets `<converter:variable_name>`** to capture segments of the URL and pass them directly as keyword arguments into your View function!

| Path Converter | What It Matches | Python Type Passed to View | Example URL Pattern | Example Matching URL |
| :--- | :--- | :--- | :--- | :--- |
| **`<int:name>`** | Zero or any positive integer | `int` | `"posts/<int:post_id>/"` | `/posts/42/` → `post_id = 42` |
| **`<str:name>`** | Any non-empty string (excluding `/`) | `str` | `"users/<str:username>/"` | `/users/alice/` → `username = "alice"` |
| **`<slug:name>`** | ASCII letters, numbers, hyphens `-`, underscores `_` | `str` | `"articles/<slug:slug>/"` | `/articles/django-5-2-guide/` |
| **`<uuid:name>`** | A formatted UUID string | `uuid.UUID` | `"orders/<uuid:order_id>/"` | `/orders/550e8400-e29b-.../` |
| **`<path:name>`** | Any non-empty string, **including `/`** | `str` | `"files/<path:file_path>/"` | `/files/docs/2025/report.pdf/` |

**Industrial Best Practice — Always End URL Paths with a Trailing Slash (`/`):**

In Django, always write `"posts/<int:post_id>/"` (with a trailing `/`). Because Django's `APPEND_SLASH = True` setting is enabled by default, if a user visits `/posts/42` (without the slash), Django automatically redirects them (`301`) to `/posts/42/`.

---

### 2. Modular Routing with `include()` and URL Namespaces (`app_name`)

Never dump all of your project's URLs into `config/urls.py`. Instead:

1. Each app (`pages/`, `blog/`) gets its own `urls.py` file.
2. `config/urls.py` delegates URL prefixes to each app using **`include()`**.

Let's wire up `config/urls.py` and `blog/urls.py`:

```python
# config/urls.py (Root URLconf)
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    # Delegate root paths "" to the pages app
    path("", include("pages.urls")),
    # Delegate anything starting with "blog/" to the blog app!
    path("blog/", include("blog.urls")),
]
```

Now create a new file **`blog/urls.py`**:

```python
# blog/urls.py
from django.urls import path
from . import views

# Defining app_name creates a "URL Namespace" so route names never collide across apps!
# e.g., "blog:post-detail" vs "shop:post-detail"
app_name = "blog"

urlpatterns = [
    # Matches: GET /blog/
    path("", views.post_list, name="post-list"),

    # Matches: GET /blog/posts/42/
    path("posts/<int:post_id>/", views.post_detail, name="post-detail"),

    # Matches: GET /blog/articles/intro-to-django/
    path("articles/<slug:post_slug>/", views.post_by_slug, name="post-by-slug"),
]
```

**Notice how `include()` strips the prefix:**

When a request arrives for `/blog/posts/42/`:

1. `config/urls.py` matches `"blog/"`, chops `"blog/"` off the front, and hands the remaining `"posts/42/"` to `blog/urls.py`.
2. `blog/urls.py` matches `"posts/<int:post_id>/"` and calls `views.post_detail(request, post_id=42)`.

---

### 3. Why We Name URLs: `reverse()` and `{% url %}` (Never Hardcode URLs!)

Suppose you hardcode the URL `"/blog/posts/42/"` in 50 different Python files and HTML templates. Next month, your product manager says: *"Change `/blog/posts/` to `/articles/read/`."* You would have to hunt down and fix 50 files!

Because we gave our route `name="post-detail"` inside `app_name = "blog"`, we can ask Django to **look up the URL dynamically by its name**:

*   **In Python code (`views.py`, `models.py`, `tests.py`):** Use `django.urls.reverse()`
*   **In HTML Templates (`*.html`):** Use `{% url 'blog:post-detail' post_id=42 %}`

    ```python
    from django.urls import reverse

    # 1. Simple URL lookup with no parameters:
    url1 = reverse("blog:post-list")
    # Returns: "/blog/"

    # 2. URL lookup with path parameters (using kwargs or args):
    url2 = reverse("blog:post-detail", kwargs={"post_id": 42})
    # Returns: "/blog/posts/42/"
    ```

#### Version Flag: `[Django 5.2 LTS+]` `query` and `fragment` Parameters in `reverse()`

Building URLs with query strings (`?page=2&sort=newest`) or anchor fragments (`#comments`) used to be awkward in Django.

*   **In Django 5.2 LTS and Django 6.0:** `reverse()` (and `redirect()`) natively accept **`query`** and **`fragment`** keyword arguments!

    ```python
    # [Django 5.2 LTS+] Clean, built-in query string and fragment generation:
    url = reverse(
        "blog:post-detail",
        kwargs={"post_id": 42},
        query={"page": 2, "highlight": "orm"},
        fragment="comments",
    )
    # Returns: "/blog/posts/42/?page=2&highlight=orm#comments"
    ```

*   *Alternative in Django 5.1 and earlier:* You had to manually import `urlencode` from `urllib.parse` and format strings:

    ```python
    from urllib.parse import urlencode
    base_url = reverse("blog:post-detail", kwargs={"post_id": 42})
    url = f"{base_url}?{urlencode({'page': 2, 'highlight': 'orm'})}#comments"
    ```

---

## 7. Function-Based Views (FBVs): `HttpRequest` & `HttpResponse`

A **Function-Based View (FBV)** is the simplest, most explicit way to handle a request in Django. Every FBV obeys **two strict rules**:

1. Its **first parameter** must always be **`request`** (an `HttpRequest` object), followed by any parameters captured from the URL.
2. It **must return** an **`HttpResponse`** object (or a subclass like `JsonResponse`, or raise an HTTP exception like `Http404`).

---

### 1. Inspecting the `HttpRequest` Object

When Django calls your view, the `request` object contains everything the client sent:

| Attribute / Method | Type | What It Contains & Example |
| :--- | :--- | :--- |
| **`request.method`** | `str` | Uppercase HTTP verb: `"GET"`, `"POST"`, `"PUT"`, `"DELETE"`. |
| **`request.GET`** | `QueryDict` | Dictionary-like object of URL query parameters (`?search=django&page=2`). Use `request.GET.get("search", "")`. |
| **`request.POST`** | `QueryDict` | Form data submitted via an HTML `<form method="POST">`. *(Note: Does NOT contain JSON payloads!)* |
| **`request.body`** | `bytes` | The raw HTTP request payload bytes. Used when parsing raw JSON (`json.loads(request.body)`). |
| **`request.headers`** | `HttpHeaders` | Case-insensitive dictionary of HTTP headers (`request.headers.get("User-Agent")`, `request.headers.get("Authorization")`). |
| **`request.COOKIES`** | `dict` | Dictionary of all cookies sent by the browser. |
| **`request.FILES`** | `MultiValueDict` | Uploaded files from `<form enctype="multipart/form-data">`. |
| **`request.user`** | `User` / `AnonymousUser` | Attached by `AuthenticationMiddleware`. Has `request.user.is_authenticated`. |
| **`request.path`** | `str` | Full path without domain or query string (e.g., `"/blog/posts/42/"`). |

#### Version Flag: `[Django 5.1+ / 5.2 LTS]` Content Negotiation with `request.get_preferred_type()`

*   **In Django 5.2 LTS and Django 6.0:** If a single view wants to return HTML to browsers and JSON to API clients based on the client's `Accept` header, you can call:

    ```python
    preferred = request.get_preferred_type(["text/html", "application/json"])
    ```

*   *Alternative in Django 5.0 and earlier:* You could only check one media type at a time with `request.accepts("application/json")`.

---

### 2. Returning `HttpResponse` and `JsonResponse`

Let's write real, runnable Function-Based Views inside **`pages/views.py`** and **`blog/views.py`**!

#### A. Writing `pages/urls.py` and `pages/views.py`

First, create **`pages/urls.py`**:

```python
# pages/urls.py
from django.urls import path
from . import views

app_name = "pages"

urlpatterns = [
    path("", views.home_view, name="home"),
    path("health/", views.health_check_view, name="health-check"),
    path("inspect/", views.request_inspector_view, name="inspect"),
]
```

Now open **`pages/views.py`** and write your views:

```python
# pages/views.py
from datetime import datetime, timezone
from django.http import HttpRequest, HttpResponse, JsonResponse


def home_view(request: HttpRequest) -> HttpResponse:
    """
    A basic Function-Based View returning an HTML HttpResponse.
    """
    html_content = """
    <!DOCTYPE html>
    <html>
    <head><title>Django 5.2 LTS</title></head>
    <body>
        <h1>Welcome to Industrial Django 5.2 LTS!</h1>
        <p>Visit <a href="/blog/">/blog/</a> or <a href="/health/">/health/</a>.</p>
    </body>
    </html>
    """
    return HttpResponse(html_content, content_type="text/html", status=200)


def health_check_view(request: HttpRequest) -> JsonResponse:
    """
    Industrial health check endpoint used by load balancers (AWS ALB, Kubernetes).
    Returns a 200 OK JSON payload.
    """
    payload = {
        "status": "healthy",
        "framework": "Django 5.2 LTS",
        "timestamp": datetime.now(timezone.utc),  # JsonResponse serializes datetime automatically!
    }
    return JsonResponse(payload, status=200)


def request_inspector_view(request: HttpRequest) -> JsonResponse:
    """
    Inspects HttpRequest attributes (method, query params, headers) and echoes them back as JSON.
    Try visiting: /inspect/?search=python&tag=backend&tag=django
    """
    return JsonResponse({
        "method": request.method,
        "path": request.path,
        "single_query_param_search": request.GET.get("search", "default_none"),
        "multi_query_param_tags": request.GET.getlist("tag"),
        "user_agent": request.headers.get("User-Agent", "unknown"),
        "preferred_content_type": request.get_preferred_type(["text/html", "application/json"]),
    })
```

---

#### B. Writing `blog/views.py` (Dynamic URLs, `reverse()`, `Http404`, and `POST` JSON parsing)

Now open **`blog/views.py`** and add views that handle URL path parameters, `404` errors, and `GET` vs `POST`:

```python
# blog/views.py
import json
from django.http import Http404, HttpRequest, HttpResponse, JsonResponse
from django.urls import reverse
from django.views.decorators.csrf import csrf_exempt

# Temporary in-memory mock data (In Phase 2.3, this moves to a real Database Model!)
MOCK_POSTS = {
    1: {"id": 1, "title": "Mastering Python 3.12", "slug": "mastering-python-3-12"},
    2: {"id": 2, "title": "Django 5.2 LTS Architecture", "slug": "django-5-2-lts-architecture"},
}


def post_list(request: HttpRequest) -> JsonResponse:
    """
    Handles GET /blog/ (list posts) and POST /blog/ (create a new post from JSON).
    """
    if request.method == "GET":
        # Optional filtering via ?q=...
        search_query = request.GET.get("q", "").lower()
        posts = list(MOCK_POSTS.values())

        if search_query:
            posts = [p for p in posts if search_query in p["title"].lower()]

        # Add a dynamically generated detail URL to each post using reverse()!
        results = [
            {
                **post,
                "url": reverse(
                    "blog:post-detail",
                    kwargs={"post_id": post["id"]},
                    query={"source": "list"},  # [Django 5.2 LTS+] query dict!
                ),
            }
            for post in posts
        ]
        # Note: JsonResponse requires safe=False only if the top-level object is a list.
        # Industrial APIs almost always wrap lists inside a top-level dict: {"count": ..., "results": [...]}
        return JsonResponse({"count": len(results), "results": results}, status=200)

    # If the client sent an unsupported HTTP method (like DELETE or PUT on /blog/)
    return JsonResponse({"error": f"Method {request.method} not allowed."}, status=405)


def post_detail(request: HttpRequest, post_id: int) -> JsonResponse:
    """
    Handles GET /blog/posts/<int:post_id>/
    Notice how 'post_id' is automatically converted to a Python 'int' by <int:post_id>!
    """
    post = MOCK_POSTS.get(post_id)
    if post is None:
        return JsonResponse(
            {"error": f"Post with id={post_id} not found."},
            status=404,
        )

    return JsonResponse({
        "post": post,
        "source_param": request.GET.get("source"),
    })


def post_by_slug(request: HttpRequest, post_slug: str) -> HttpResponse:
    """
    Handles GET /blog/articles/<slug:post_slug>/
    Demonstrates raising Django's built-in Http404 exception for HTML pages.
    """
    for post in MOCK_POSTS.values():
        if post["slug"] == post_slug:
            return HttpResponse(f"<h1>{post['title']}</h1><p>Slug: {post_slug}</p>")

    # Raising Http404 automatically returns an HTTP 404 Not Found response!
    raise Http404(f"No article found matching slug '{post_slug}'")
```

### Test It Live!

Run `python manage.py runserver` in your terminal and visit these URLs in your browser (or via `curl`):

1. `http://127.0.0.1:8000/` → Renders your HTML home page.
2. `http://127.0.0.1:8000/health/` → Returns your `200 OK` JSON health check with an ISO timestamp.
3. `http://127.0.0.1:8000/inspect/?search=django&tag=web&tag=api` → Inspects `request.GET`, `getlist()`, and headers.
4. `http://127.0.0.1:8000/blog/` → Lists posts with dynamically generated URLs from `reverse()`.
5. `http://127.0.0.1:8000/blog/?q=5.2` → Filters posts by query parameter!
6. `http://127.0.0.1:8000/blog/posts/2/?source=list` → Captures `<int:post_id>` (`2`) and returns Post #2.
7. `http://127.0.0.1:8000/blog/posts/999/` → Returns `404 Not Found` JSON error.

---

## Knowledge Check

Test your grasp of Django's architecture and fundamentals:

1. **Architecture (MVT vs MVC):** In traditional MVC, the **View** is the visual UI and the **Controller** is the logic layer. In Django's MVT, what is the visual UI called, and what is the request-handling logic layer called?
2. **Project vs App:** Why did we run `django-admin startproject config .` (with a trailing dot `.`) instead of `django-admin startproject config`? And what file must you always edit right after running `python manage.py startapp myapp`?
3. **Request Lifecycle & Middleware:** When an HTTP Request enters Django, does `MIDDLEWARE` execute from top-to-bottom or bottom-to-top? What about when the `HttpResponse` leaves Django?
4. **URL Routing:**
   * If you define `path("users/<int:user_id>/", views.profile)` and someone visits `/users/alice/`, will Django call `views.profile`? Why or why not?
   * What is the advantage of using `reverse("blog:post-detail", kwargs={"post_id": 5})` instead of hardcoding `"/blog/posts/5/"`?
5. **Views & `JsonResponse`:** Why is it better to return `JsonResponse({"results": [1, 2, 3]})` (a dictionary at the top level) rather than `JsonResponse([1, 2, 3])` (a raw list at the top level)?

---

## Hands-On Practice Exercise

Inside your `~/projects/django_fundamentals` project, complete this mini-challenge:

1. **Create a New App:**
   * Run `python manage.py startapp catalog` and register `"catalog.apps.CatalogConfig"` in `config/settings.py`.
2. **Create `catalog/urls.py` and Include It:**
   * Set `app_name = "catalog"`.
   * Wire `"catalog/"` in `config/urls.py` using `include("catalog.urls")`.
3. **Build Two Views in `catalog/views.py`:**
   * **View 1 (`product_list` at `/catalog/products/`):**
     * Returns a `JsonResponse` containing a list of 3 mock products (each with `id`, `name`, `category`, and `price`).
     * Support an optional query parameter `?category=electronics` using `request.GET.get("category")` to filter the returned list.
     * Include a `"detail_url"` key on each product generated via `reverse("catalog:product-detail", kwargs={"product_id": ...})`.
   * **View 2 (`product_detail` at `/catalog/products/<int:product_id>/`):**
     * Looks up the product by `product_id`. If found, returns `JsonResponse(product, status=200)`. If not found, returns `JsonResponse({"error": "Product not found"}, status=404)`.
