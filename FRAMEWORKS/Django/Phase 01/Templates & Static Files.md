Our views returned raw HTML strings written directly inside Python (`HttpResponse("<h1>Welcome...</h1>")`). In a real application, mixing hundreds of lines of HTML inside Python functions is unmaintainable.

In **Server-Side Rendering (SSR)**, your Python View fetches data from the database, hands that data (called the **Context**) to a dedicated HTML **Template**, and Django's template engine merges them into a finished HTML page before sending it over the network to the browser.

```
┌──────────────────┐    1. Context Dict     ┌───────────────────────┐
│  View (views.py) │ ─────────────────────► │  Django Template      │
│  posts = [...]   │  {"posts": posts,      │  Engine (DTL)         │
│                  │   "user": request.user}│  Merges Data + HTML   │
└──────────────────┘                        └───────────┬───────────┘
                                                        │ 2. Pure HTML String
                                                        ▼
                                            ┌───────────────────────┐
                                            │  HttpResponse (200)   │
                                            │  Sent to Browser      │
                                            └───────────────────────┘
```

---
## 0. Configuring Where Django Looks for Templates
Before writing our first template, let's understand how Django finds `.html` files.

Open **`config/settings.py`** and look at the `TEMPLATES` setting:
```python
# config/settings.py
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        # 1. Project-level templates folder (e.g., base.html, 404.html, includes/)
        "DIRS": [BASE_DIR / "templates"],
        # 2. Also look inside each installed app's "templates/" subfolder!
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]
```

#### Version Flag: `[Django 5.2 LTS+]` `context_processors` Clean-Up
Notice `"django.template.context_processors.debug"` is **no longer included** by default in new Django 5.2+ projects (or was simplified) and `"django.template.context_processors.request"` is at the top. Context processors are functions that automatically inject variables (like `{{ request }}` and `{{ user }}`) into **every** template automatically!

### Industrial Folder Structure for Templates (Avoiding Name Collisions!)
Notice two settings above:

1. **`"DIRS": [BASE_DIR / "templates"]`**: Tells Django to check a top-level `templates/` folder in your project root for shared layouts like `base.html`.
2. **`"APP_DIRS": True`**: Tells Django to also check inside every app's `templates/` directory.

#### The Classic Beginner Bug: Template Name Collision
Because Django merges all app `templates/` folders into one search list, if `blog/templates/list.html` and `catalog/templates/list.html` have the same path, **Django will always load whichever app is listed first in `INSTALLED_APPS`!**

**Industrial Solution — Always Namespace App Templates:**

Put a subfolder named after the app *inside* the app's `templates/` folder:
```
django_fundamentals/
├── config/
├── templates/                      <-- Project-wide shared templates (BASE_DIR / "templates")
│   ├── base.html                   <-- Master layout
│   └── includes/                   <-- Shared partials
│       ├── _navbar.html
│       └── _footer.html
├── pages/
│   └── templates/
│       └── pages/                  <-- Namespaced folder!
│           └── home.html           <-- Referenced as "pages/home.html"
└── blog/
    └── templates/
        └── blog/                   <-- Namespaced folder!
            ├── post_list.html      <-- Referenced as "blog/post_list.html"
            └── post_detail.html    <-- Referenced as "blog/post_detail.html"
```

---
## 1. Django Template Language (DTL)

Django has its own deliberately clean template syntax called the **Django Template Language (DTL)**.

**Philosophy of DTL:** Templates are for **presentation logic** (loops, simple conditionals, formatting dates/strings), **NOT business logic**. You cannot run raw Python code, import modules, or execute database queries directly inside a DTL template.

### The `render()` Shortcut in `views.py`

To render a template from a view, use `django.shortcuts.render`:

```python
from django.http import HttpRequest, HttpResponse
from django.shortcuts import render

def post_detail(request: HttpRequest, post_id: int) -> HttpResponse:
    context = {
        "post": {
            "id": post_id,
            "title": "Mastering Django 5.2 LTS",
            "body": "Django makes backend web development fast and secure.",
            "tags": ["python", "django", "backend"],
        },
        "is_featured": True,
    }
    # render(request, template_path, context_dict, status=200)
    return render(request, "blog/post_detail.html", context)
```

---

### 1. Context Variables: `{{ variable }}` and The Dot (`.`) Lookup

In DTL, double curly braces **`{{ ... }}`** tell Django: *"Evaluate this variable and print its value into the HTML."*

To access nested data, DTL uses a single universal **dot (`.`) operator**. When Django sees `{{ post.title }}`, it automatically tries these lookups in order:

1. **Dictionary lookup:** `post["title"]`
2. **Attribute / Property lookup:** `post.title`
3. **Method call (no arguments):** `post.title()`
4. **List index lookup:** `post.0` (equivalent to `post[0]` in Python)

```html
<!-- Accessing dictionary keys or model attributes -->
<h1>{{ post.title }}</h1>

<!-- Accessing the first item of a list: post["tags"][0] -->
<p>Primary Tag: {{ post.tags.0 }}</p>

<!-- Accessing the current logged-in user (injected by auth context processor) -->
<p>Viewing as: {{ request.user.username }}</p>
```

**Note:** If a variable does not exist (e.g., `{{ post.non_existent_key }}`), Django **does not crash**. Instead, it silently outputs an empty string `""` so a missing display field never causes a `500 Internal Server Error` in production.

---

### 2. Automatic XSS Protection (Auto-Escaping)

What if a malicious user submits a comment containing JavaScript:
`<script>stealSessionCookie()</script>`?

If Django injected that raw string into the HTML page, every visitor's browser would execute the hacker's script! This is called **Cross-Site Scripting (XSS)**.

**By default, Django automatically escapes every `{{ variable }}`:**

*   `<` becomes `&lt;`
*   `>` becomes `&gt;`
*   `"` becomes `&quot;`

So the browser safely displays the literal text `<script>...` on screen without executing it!

**Security Rule:**

*   Never use the `{{ user_input|safe }}` filter or `{% autoescape off %}` on data that came from a user!
*   If you need to pass a Python dictionary or list safely into a `<script>` tag for frontend JavaScript to read, **always use Django's built-in `json_script` filter**:

    ```html
    {{ post|json_script:"post-data" }}
    <script>
        const post = JSON.parse(document.getElementById("post-data").textContent);
    </script>
    ```

---

### 3. Template Tags: `{% tag %}`

Curly braces with percent signs **`{% ... %}`** control logic: conditionals, loops, URL generation, and template inheritance.

#### A. Conditionals: `{% if %}`, `{% elif %}`, `{% else %}`

```html
{% if user.is_authenticated %}
    <p>Welcome back, <strong>{{ user.username }}</strong>!</p>
{% elif is_guest_allowed %}
    <p>Welcome, Guest! <a href="/login/">Log in</a></p>
{% else %}
    <p>Access restricted.</p>
{% endif %}
```

*(Supported operators inside `{% if %}`: `==`, `!=`, `<`, `>`, `<=`, `>=`, `in`, `not in`, `is`, `is not`, `and`, `or`, `not`).*

#### B. Loops: `{% for ... in ... %}` and `{% empty %}`

Industrial templates **always** use `{% empty %}` inside `{% for %}` loops! If the list is empty, Django automatically renders the `{% empty %}` block instead of requiring an outer `{% if posts %}` check:

```html
<ul>
    {% for post in posts %}
        <li>
            <!-- forloop.counter starts at 1 (use forloop.counter0 for 0-based) -->
            <span>#{{ forloop.counter }}</span>
            <a href="{% url 'blog:post-detail' post_id=post.id %}">
                {{ post.title }}
            </a>
            {% if forloop.first %}
                <span class="badge">Newest!</span>
            {% endif %}
        </li>
    {% empty %}
        <li>No blog posts have been published yet.</li>
    {% endfor %}
</ul>
```

#### C. Dynamic URLs: `{% url %}` and `{% querystring %}`

Just like `reverse()` in Python, `{% url %}` looks up URL routes by name inside HTML:

```html
<!-- Route with no parameters -->
<a href="{% url 'blog:post-list' %}">All Posts</a>

<!-- Route with keyword parameters -->
<a href="{% url 'blog:post-detail' post_id=post.id %}">Read More</a>
```

#### Version Flag: `[Django 5.1+ / 5.2 LTS / 6.0]` The `{% querystring %}` Template Tag

Suppose a user is on `/blog/?q=django&sort=newest` and clicks "Page 2". If you write `<a href="?page=2">`, you **lose** `q=django&sort=newest`!

*   **In Django 5.2 LTS and Django 6.0:** Use the built-in **`{% querystring %}`** tag! It reads `request.GET`, updates or removes specific keys, and preserves all other existing query parameters automatically:

    ```html
    <!-- Preserves ?q=django&sort=newest and sets/replaces page=2! -->
    <a href="{% querystring page=2 %}">Page 2</a>

    <!-- Setting a parameter to None removes it from the query string: -->
    <a href="{% querystring page=None %}">Reset Pagination</a>
    ```

*   *Alternative in Django 5.0 and earlier:* You had to write a custom template tag (`@register.simple_tag`) using `request.GET.copy()` and `.urlencode()`.

---

### 4. Template Filters: `{{ variable|filter }}`

Filters transform a variable's value right before displaying it, using the pipe **`|`** character. You can even **chain** filters together (`{{ post.title|lower|truncatewords:3 }}`).

| Filter Example | Input Value | Output in HTML | Purpose |
| :--- | :--- | :--- | :--- |
| `{{ title\|lower }}` | `"Hello World"` | `"hello world"` | Lowercase string |
| `{{ title\|upper }}` | `"Hello World"` | `"HELLO WORLD"` | Uppercase string |
| `{{ title\|title }}` | `"django 5.2 guide"` | `"Django 5.2 Guide"` | Title-case words |
| `{{ body\|truncatewords:3 }}` | `"Django is a great framework"` | `"Django is a …"` | Shorten long previews |
| `{{ body\|truncatechars:10 }}` | `"Django is a great"` | `"Django is…"` | Shorten by character count |
| `{{ created_at\|date:"M d, Y" }}` | `datetime(2025, 5, 10)` | `"May 10, 2025"` | Format `date` / `datetime` |
| `{{ bio\|default:"No bio yet." }}` | `""` or `None` | `"No bio yet."` | Fallback when falsy/empty |
| `{{ tags\|length }}` | `["py", "dj"]` | `2` | Length of list/string (`len()`) |
| `{{ count\|pluralize }}` | `1` vs `5` | `""` vs `"s"` | `"{{ count }} comment{{ count\|pluralize }}"` |

---

## 2. Template Inheritance (`base.html`, `{% extends %}`, `{% block %}`)

Imagine your website has 40 pages. Every single page needs the same `<!DOCTYPE html>`, `<head>`, CSS links, navigation bar, and footer. If you copy-paste that boilerplate into 40 `.html` files and later need to add a link to the navbar, you would have to edit 40 files!

Django solves this with **Template Inheritance**—which works just like Python Class Inheritance!

```
┌──────────────────────────────────────────────────────────┐
│  templates/base.html (Parent Template)                   │
│  ┌────────────────────────────────────────────────────┐  │
│  │ <head><title>{% block title %}...{% endblock %}    │  │
│  │ <nav>Shared Navbar</nav>                           │  │
│  │ <main>                                             │  │
│  │    {% block content %}                             │  │
│  │       (Child templates inject their HTML here!)    │  │
│  │    {% endblock content %}                          │  │
│  │ </main>                                            │  │
│  │ <footer>Shared Footer</footer>                     │  │
│  └────────────────────────────────────────────────────┘  │
└────────────────────────────▲─────────────────────────────┘
                             │ {% extends "base.html" %}
┌────────────────────────────┴─────────────────────────────┐
│  blog/templates/blog/post_list.html (Child Template)     │
│  Only defines {% block title %} and {% block content %}! │
└──────────────────────────────────────────────────────────┘
```

### 1. Creating the Master `templates/base.html`

Create the directory `templates/` in your project root (`~/projects/django_fundamentals/templates/base.html`):

```html
<!-- templates/base.html -->
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Child templates can override this title block -->
    <title>{% block title %}Industrial Django 5.2{% endblock title %}</title>
    <link rel="stylesheet" href="{% static 'css/main.css' %}">
    <!-- Optional hook for page-specific CSS -->
    {% block extra_css %}{% endblock extra_css %}
</head>
<body>
    <!-- Reusable Navbar Component -->
    {% include "includes/_navbar.html" %}

    <main class="container">
        <!-- Main page content goes here -->
        {% block content %}
        {% endblock content %}
    </main>

    <!-- Reusable Footer Component -->
    {% include "includes/_footer.html" %}

    {% block extra_js %}{% endblock extra_js %}
</body>
</html>
```

### 2. Extending `base.html` in a Child Template

Now look how clean and concise `blog/templates/blog/post_list.html` is:

```html
<!-- blog/templates/blog/post_list.html -->
{% extends "base.html" %}

{% block title %}Blog Posts | {{ block.super }}{% endblock title %}

{% block content %}
    <h1>Latest Articles</h1>
    <!-- Page-specific content goes here! -->
{% endblock content %}
```

#### Rules of Template Inheritance:

1. **`{% extends "base.html" %}` MUST be the very first tag** in the child template.
2. Any HTML written *outside* of a `{% block %}` in a child template is ignored by Django.
3. **`{{ block.super }}`**: Just like `super()` in Python OOP! In `{% block title %}Blog Posts | {{ block.super }}{% endblock %}`, it keeps the parent's default title (`"Industrial Django 5.2"`) and prepends `"Blog Posts | "` to produce `"Blog Posts | Industrial Django 5.2"`.
4. **Readability Tip:** Always name your closing tag (`{% endblock content %}`) so you can easily tell which block is closing in large templates.

---

## 3. Reusable Components (`{% include %}` & Template Partials)

While **`{% extends %}`** defines the outer skeleton of a page, **`{% include %}`** lets you extract small, reusable UI snippets (like a navbar, footer, alert banner, or post card) and drop them into any template.

### 1. Using `{% include %}` (With `with` and `only`)

By convention, developers prefix partial files with an underscore (`_navbar.html`, `_post_card.html`) so it is obvious they are not full standalone pages.

```html
<!-- 1. Basic include (receives the entire context of the parent template) -->
{% include "includes/_navbar.html" %}

<!-- 2. Industrial Isolated Component: passing specific variables with 'with ... only' -->
<!-- 'only' prevents the partial from accidentally depending on global context variables! -->
{% for post in posts %}
    {% include "blog/includes/_post_card.html" with item=post show_tags=True only %}
{% endfor %}
```

#### Version Flag: `[Django 6.0]` Native Template Partials (`{% partialdef %}` & `{% partial %}`)

Sometimes you have a small snippet of HTML repeated 2 or 3 times inside the *same* file (or rendered separately for HTMX/AJAX requests), and creating a whole separate `_file.html` just for 8 lines of HTML feels like clutter.

*   **In `[Django 6.0+]`:** Django natively includes **`{% partialdef %}`** and **`{% partial %}`** right out of the box! You can define a reusable component inline inside the same template file and render it either via `{% partial name %}` or directly from a view using `render(request, "blog/post_list.html#post-card", context)`:

    ```html
    {# [Django 6.0+] Native inline partial definition #}
    {% partialdef post_card %}
        <article class="card">
            <h2>{{ post.title }}</h2>
        </article>
    {% endpartialdef post_card %}

    {# Reuse it anywhere in the same template: #}
    {% for post in posts %}
        {% partial post_card %}
    {% endfor %}
    ```

*   **Alternative on `[Django 5.2 LTS]`:**
    1. **Built-in:** Extract the snippet into a separate file (`_post_card.html`) and use `{% include "blog/includes/_post_card.html" %}`.
    2. **Exact 6.0 Syntax on 5.2 LTS:** Install the official package `pip install django-template-partials` (written by Django Fellow Carlton Gibson—the exact code that was merged into Django 6.0 core!).

---

## 4. Static Files vs. Media Files (CRITICAL BACKEND DISTINCTION)

One of the most common points of confusion for beginners is the difference between **Static Files** and **Media Files**.

| Feature | **Static Files (`STATIC_*`)** | **Media Files (`MEDIA_*`)** |
| :--- | :--- | :--- |
| **Who creates them?** | **You (the developer)** while building the app. | **Your users** uploading files while the app is running in production. |
| **Examples** | CSS stylesheets (`main.css`), JavaScript (`app.js`), company logo (`logo.svg`), UI icons. | User profile avatars (`alice.jpg`), uploaded resumes (`cv.pdf`), product photos. |
| **Tracked in Git?** | **YES** (committed to your Git repository). | **NEVER!** (Added to `.gitignore`; stored in AWS S3 / Cloudflare R2 in production). |
| **Security Trust Level** | **Trusted** (written by your engineering team). | **Untrusted** (must validate file size, extension, and never execute as code!). |

---

### 1. Managing Static Files (`STATIC_URL`, `STATICFILES_DIRS`, `STATIC_ROOT`)

To configure static files cleanly in **`config/settings.py`**, you must understand three settings:

```python
# config/settings.py

# 1. STATIC_URL: The URL prefix browsers use to request static files
# e.g., http://127.0.0.1:8000/static/css/main.css
STATIC_URL = "static/"

# 2. STATICFILES_DIRS: Additional project-level folders where YOU write static files
# (Django also automatically checks inside every app's "static/<app_name>/" folder)
STATICFILES_DIRS = [
    BASE_DIR / "static",
]

# 3. STATIC_ROOT: The single deployment folder where 'python manage.py collectstatic'
# copies ALL static files (yours + Django Admin's CSS/JS) for Nginx/WhiteNoise in production.
# NEVER write your own files directly inside STATIC_ROOT (staticfiles/)!
STATIC_ROOT = BASE_DIR / "staticfiles"
```

#### How `collectstatic` Works in Production:

```
┌─────────────────────────┐
│ BASE_DIR / "static/"    │ ──┐
│ (Your main.css, app.js) │   │
└─────────────────────────┘   │
                              ├──► (python manage.py collectstatic) ──► ┌──────────────────────────┐
┌─────────────────────────┐   │                                         │ BASE_DIR / "staticfiles" │
│ blog/static/blog/       │ ──┤                                         │ (STATIC_ROOT)            │
└─────────────────────────┘   │                                         │ Served by WhiteNoise/CDN │
                              │                                         └──────────────────────────┘
┌─────────────────────────┐   │
│ django.contrib.admin    │ ──┘
│ (Admin CSS & JS)        │
└─────────────────────────┘
```

#### Referencing Static Files in Templates: `{% load static %}`

Never hardcode `<link href="/static/css/main.css">`! Why? Because in production, your static files might be hosted on a CDN (`https://cdn.example.com/static/css/main.css.a8f92b.css`). Always use the `{% static %}` tag:

```html
{% load static %}

<link rel="stylesheet" href="{% static 'css/main.css' %}">
<img src="{% static 'images/logo.png' %}" alt="Company Logo">
```

---

### 2. Managing Media Files (`MEDIA_URL`, `MEDIA_ROOT`)

When users upload profile pictures or documents (via `ImageField` or `FileField` on a Model), Django needs to know where to store them on disk during development and what URL prefix to give them:

Add these two lines to **`config/settings.py`**:

```python
# config/settings.py

# 1. URL prefix for user-uploaded files (e.g., http://127.0.0.1:8000/media/avatars/alice.jpg)
MEDIA_URL = "media/"

# 2. Local directory on disk where uploaded files are saved during development
MEDIA_ROOT = BASE_DIR / "media"
```

And in **`config/urls.py`**, tell Django's development server to serve those uploaded files **only when `settings.DEBUG` is `True`** (in production, Nginx or AWS S3 serves them):

```python
# config/urls.py
from django.conf import settings
from django.conf.urls.static import static
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("pages.urls")),
    path("blog/", include("blog.urls")),
]

# Serve user-uploaded media files locally ONLY during development (DEBUG=True)
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

#### Version Flag: `[Django 5.1+ / 5.2 LTS / 6.0]` The `STORAGES` Setting

*   **In Django 5.2 LTS and Django 6.0:** Storage backends for both uploaded media files (`"default"`) and static files (`"staticfiles"`) are configured in a single unified **`STORAGES`** dictionary in `settings.py`:

    ```python
    # Default built-in configuration in Django 5.2 LTS / 6.0:
    STORAGES = {
        "default": {
            "BACKEND": "django.core.files.storage.FileSystemStorage",
        },
        "staticfiles": {
            "BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage",
        },
    }
    ```

*   *Historical Note:* The old settings `DEFAULT_FILE_STORAGE` and `STATICFILES_STORAGE` (used in Django 3.x / 4.0) were deprecated in 4.2 and **completely removed in Django 5.1**. If you see an older tutorial using `STATICFILES_STORAGE = ...`, always translate it into `STORAGES["staticfiles"]["BACKEND"]`!

---

## Hands-On Implementation

Let's upgrade our `~/projects/django_fundamentals` project right now to use real Templates, Template Inheritance, Reusable Includes, and Static CSS!

### Step 1: Update `config/settings.py`

Open `config/settings.py` and ensure `TEMPLATES["DIRS"]` and your static/media settings are configured:

```python
# config/settings.py (verify / update these sections)

# Inside TEMPLATES:
# "DIRS": [BASE_DIR / "templates"],

STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"

MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"
```

### Step 2: Create Your Static CSS File

Create the directory and file `static/css/main.css`:

```bash
mkdir -p static/css
```

```css
/* static/css/main.css */
body {
    font-family: system-ui, -apple-system, sans-serif;
    margin: 0;
    background-color: #f8fafc;
    color: #0f172a;
}
.navbar {
    background-color: #092e20; /* Classic Django Green */
    padding: 1rem 2rem;
    display: flex;
    gap: 1.5rem;
}
.navbar a {
    color: #ffffff;
    text-decoration: none;
    font-weight: 600;
}
.container {
    max-width: 860px;
    margin: 2rem auto;
    padding: 0 1rem;
}
.card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 1.25rem;
    margin-bottom: 1rem;
}
.badge {
    background: #dcfce7;
    color: #166534;
    padding: 0.2rem 0.6rem;
    border-radius: 4px;
    font-size: 0.85rem;
}
.footer {
    text-align: center;
    padding: 2rem;
    color: #64748b;
    border-top: 1px solid #e2e8f0;
    margin-top: 3rem;
}
```

### Step 3: Create Shared Templates (`base.html`, `_navbar.html`, `_footer.html`)

Create the folders:

```bash
mkdir -p templates/includes
mkdir -p pages/templates/pages
mkdir -p blog/templates/blog/includes
```

Create **`templates/includes/_navbar.html`**:

```html
<!-- templates/includes/_navbar.html -->
<header>
    <nav class="navbar">
        <a href="{% url 'pages:home' %}">Django 5.2 App</a>
        <a href="{% url 'blog:post-list' %}">Blog</a>
        <a href="{% url 'pages:health-check' %}">API Health</a>
    </nav>
</header>
```

Create **`templates/includes/_footer.html`**:

```html
<!-- templates/includes/_footer.html -->
<footer class="footer">
    <p>&copy; {% now "Y" %} Industrial Django Backend. Powered by Python 3.12+.</p>
</footer>
```

*(Make sure `templates/base.html` matches the code we wrote in section **2.2.2** above!)*

### Step 4: Create Namespaced App Templates

Create **`pages/templates/pages/home.html`**:

```html
<!-- pages/templates/pages/home.html -->
{% extends "base.html" %}

{% block title %}Home | {{ block.super }}{% endblock title %}

{% block content %}
    <div class="card">
        <h1>{{ headline }}</h1>
        <p>{{ subtitle|capfirst }}</p>
        <p>
            <a href="{% url 'blog:post-list' %}">Explore {{ total_posts }} blog article{{ total_posts|pluralize }} &rarr;</a>
        </p>
    </div>
{% endblock content %}
```

Create reusable card **`blog/templates/blog/includes/_post_card.html`**:

```html
<!-- blog/templates/blog/includes/_post_card.html -->
<article class="card">
    <h2>
        <a href="{% url 'blog:post-detail' post_id=post.id %}">
            {{ post.title|title }}
        </a>
    </h2>
    <p>{{ post.summary|truncatewords:15 }}</p>
    <p>
        <small>Published: {{ post.published_at|date:"M d, Y" }}</small>
        {% for tag in post.tags %}
            <span class="badge">{{ tag|lower }}</span>
        {% endfor %}
    </p>
</article>
```

Create **`blog/templates/blog/post_list.html`**:

```html
<!-- blog/templates/blog/post_list.html -->
{% extends "base.html" %}

{% block title %}All Articles | {{ block.super }}{% endblock title %}

{% block content %}
    <h1>Engineering Blog</h1>

    <!-- Search form using GET -->
    <form action="{% url 'blog:post-list' %}" method="GET" style="margin-bottom: 1.5rem;">
        <input type="text" name="q" value="{{ search_query }}" placeholder="Search articles...">
        <button type="submit">Search</button>
        {% if search_query %}
            <!-- [Django 5.1+ / 5.2 LTS] querystring tag removes 'q' cleanly! -->
            <a href="{% querystring q=None %}">Clear</a>
        {% endif %}
    </form>

    {% for post in posts %}
        {% include "blog/includes/_post_card.html" with post=post only %}
    {% empty %}
        <div class="card">
            <p>No articles matched your search "{{ search_query }}".</p>
        </div>
    {% endfor %}
{% endblock content %}
```

Create **`blog/templates/blog/post_detail.html`**:

```html
<!-- blog/templates/blog/post_detail.html -->
{% extends "base.html" %}

{% block title %}{{ post.title }} | {{ block.super }}{% endblock title %}

{% block content %}
    <article class="card">
        <p><a href="{% url 'blog:post-list' %}">&larr; Back to all articles</a></p>
        <h1>{{ post.title }}</h1>
        <p><small>Published on {{ post.published_at|date:"F j, Y" }}</small></p>
        <hr>
        <p>{{ post.summary }}</p>
        <div>
            {% for tag in post.tags %}
                <span class="badge">#{{ tag }}</span>
            {% endfor %}
        </div>
    </article>
{% endblock content %}
```

### Step 5: Update `pages/views.py` and `blog/views.py` to Use `render()`

Update `home_view` in **`pages/views.py`**:

```python
# pages/views.py (update home_view)
from django.http import HttpRequest, HttpResponse
from django.shortcuts import render

def home_view(request: HttpRequest) -> HttpResponse:
    context = {
        "headline": "Welcome to Industrial Django 5.2 LTS",
        "subtitle": "clean architecture with server-side templates and static assets.",
        "total_posts": 2,
    }
    return render(request, "pages/home.html", context)
```

Update **`blog/views.py`**:

```python
# blog/views.py
from datetime import date
from django.http import Http404, HttpRequest, HttpResponse
from django.shortcuts import render

MOCK_POSTS = {
    1: {
        "id": 1,
        "title": "Mastering Python 3.12 Type Hints and Internals",
        "slug": "mastering-python-3-12",
        "summary": "Python 3.12 introduces faster comprehensions, cleaner type parameter syntax, and improved error messages for backend engineers.",
        "published_at": date(2025, 4, 10),
        "tags": ["Python", "Backend", "Performance"],
    },
    2: {
        "id": 2,
        "title": "Django 5.2 LTS Architecture & Composite Keys",
        "slug": "django-5-2-lts-architecture",
        "summary": "Explore Long-Term Support features in Django 5.2 including CompositePrimaryKey, auto-imported shell models, and querystring tags.",
        "published_at": date(2025, 5, 1),
        "tags": ["Django", "Architecture", "ORM"],
    },
}


def post_list(request: HttpRequest) -> HttpResponse:
    search_query = request.GET.get("q", "").strip()
    posts = list(MOCK_POSTS.values())

    if search_query:
        posts = [
            p for p in posts
            if search_query.lower() in p["title"].lower()
            or search_query.lower() in p["summary"].lower()
        ]

    context = {
        "posts": posts,
        "search_query": search_query,
    }
    return render(request, "blog/post_list.html", context)


def post_detail(request: HttpRequest, post_id: int) -> HttpResponse:
    post = MOCK_POSTS.get(post_id)
    if post is None:
        raise Http404(f"Post #{post_id} does not exist.")

    return render(request, "blog/post_detail.html", {"post": post})
```

Run `python manage.py runserver` and visit `http://127.0.0.1:8000/` and `http://127.0.0.1:8000/blog/`! You now have a styled, multi-page Django application with template inheritance, reusable components, search filtering, and static CSS!

---

## Knowledge Check

Test your understanding of Templates and Static Files:

1. **Template Namespacing:** Why do we place `post_list.html` inside `blog/templates/blog/post_list.html` instead of directly inside `blog/templates/post_list.html`?
2. **DTL Dot Lookup & Missing Variables:** What happens if you write `{{ post.author_name }}` in a template, and `post` is a dictionary `{"title": "Hello"}` that doesn't have an `"author_name"` key? Does Django raise a `KeyError`?
3. **Security (XSS):** How does Django protect your site if a user sets their username to `<script>alert('hacked')</script>` and you render `{{ user.username }}` in a template?
4. **Template Inheritance vs Inclusion:** What is the difference between `{% extends "base.html" %}` and `{% include "includes/_navbar.html" %}`? And what does `{{ block.super }}` do?
5. **Static vs Media Files:**
   * What is the difference between `STATICFILES_DIRS` and `STATIC_ROOT`?
   * Which files belong in Git (`STATIC` or `MEDIA`), and which files are uploaded by end-users at runtime?

---

## Hands-On Practice Exercise

Extend the `catalog` app you created in the Phase 2.1 exercise:

1. Create the namespaced template folder `catalog/templates/catalog/`.
2. Create `catalog/templates/catalog/product_list.html` that:
   * Extends `"base.html"`.
   * Overrides `{% block title %}` to `"Product Catalog | {{ block.super }}"`.
   * Uses `{% for product in products %} ... {% empty %} ... {% endfor %}` to display each product's name, category, and price.
   * Links each product to its detail page using `{% url 'catalog:product-detail' product_id=product.id %}`.
3. Add a link to `{% url 'catalog:product-list' %}` inside `templates/includes/_navbar.html` so you can navigate between Home, Blog, and Catalog from any page!
