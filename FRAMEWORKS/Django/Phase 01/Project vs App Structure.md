> [!abstract] Goal
> Understand the difference between a Django **project** and a Django **app**, decide which code belongs in which app, and lay out a codebase that stays clean as it grows (an `apps/` folder, split settings, and common structure patterns).

Django's vocabulary confuses almost every beginner at first. Once the words *project* and *app* are clear, most structural decisions become simple.

---
## 1. Definitions

| Term | Meaning | Analogy |
|---|---|---|
| **Project** | The whole website: configuration plus the set of apps that are switched on | The building |
| **App** | A Python package that implements one feature or area of the site | A room or department in the building |
| **Settings** | The project-level file that decides which apps are active and how they behave | The building's control panel |

- A project has **one** settings module (or one per environment) and **one** root URLconf.
- A project has **many** apps (a few to dozens).
- An app can belong to many projects. `django.contrib.auth` and `django.contrib.admin` are apps used in nearly every Django project.

```mermaid
graph TD
    P["Project: config/<br/>settings, root urls, wsgi/asgi"]
    P --> A1["App: accounts"]
    P --> A2["App: blog"]
    P --> A3["App: comments"]
    P --> A4["Third-party app: django.contrib.admin"]
    P --> A5["Third-party app: rest_framework"]
```

> [!important] The key idea
> The **project** is configuration and wiring. The **apps** hold the actual features. If you find yourself writing business logic in the `config/` package, something is in the wrong place.

---

## 2. What Is an "App", Really?

An app is nothing magical. It is a Python package that Django knows about because it is listed in `INSTALLED_APPS`. Being installed gives it these abilities:

- Its `models.py` models are discovered and get database tables and migrations.
- Its `templates/` folder is searched for templates (when `APP_DIRS` is `True`).
- Its `static/` folder is searched for static files.
- Its `admin.py` registrations show up in the admin site.
- Its `management/commands/` become `manage.py` commands.
- Its `templatetags/` become available to templates.
- Its `AppConfig.ready()` runs at startup (useful for signals).

Without being in `INSTALLED_APPS`, it is just a folder of Python files.

> [!note]
> Django's own docs describe an app as a package that "does something", such as a blog system, a records database, or a polling app, and a project as the collection of configuration and apps for a particular website.

---

## 3. Deciding What Belongs in Which App

### 3.1 The one-sentence test

Describe the app in **one sentence without the word "and"**.

- "Handles user registration, login and profiles." This is acceptable, because it is all about identity.
- "Handles blog posts and payments and email newsletters." This should be three apps.

### 3.2 Signals that you need a separate app

- It has its own **models** that form a cohesive group (for example `Product`, `Category`, `Review`).
- It could be described to a non-programmer as its own feature.
- You could imagine **reusing** it in another project.
- It has its own URL prefix (`/shop/`, `/blog/`, `/account/`).
- Different people or teams could own it.

### 3.3 Signals that you split too much

- Apps with a single model and a single view.
- Two apps that always change together and import each other constantly.
- You cannot explain the difference between two apps.

### 3.4 Signals that an app is too big

- `models.py` or `views.py` is thousands of lines long.
- The app has more than roughly 8 to 10 models that are not tightly related.
- Unrelated changes keep causing merge conflicts in the same files.

```mermaid
flowchart TD
    A["New piece of code"] --> B{"Is it about a feature<br/>that already has an app?"}
    B -- Yes --> C["Put it in that app"]
    B -- No --> D{"Is it a distinct feature<br/>with its own models or URLs?"}
    D -- Yes --> E["Create a new app"]
    D -- No --> F{"Is it shared by many apps?"}
    F -- Yes --> G["Put it in a core or common app"]
    F -- No --> H["Reconsider: probably belongs<br/>to the closest existing app"]
```

### 3.5 Worked example: an online shop

| App | Responsibility | Typical models |
|---|---|---|
| `accounts` | Users, profiles, login-related pages | `User` (custom), `Profile` |
| `catalog` | What can be bought | `Category`, `Product`, `ProductImage` |
| `cart` | Temporary basket before checkout | `Cart`, `CartItem` |
| `orders` | Confirmed purchases | `Order`, `OrderItem` |
| `payments` | Talking to the payment provider | `Payment`, `Refund` |
| `core` | Shared helpers, base templates, abstract models | `TimeStampedModel` (abstract) |

### 3.6 Dependency direction

Apps will depend on each other. Keep the dependencies **one-directional**, like layers.

```mermaid
graph LR
    payments --> orders
    orders --> cart
    orders --> catalog
    cart --> catalog
    orders --> accounts
    catalog --> core
    accounts --> core
```

- `orders` may import from `catalog`. `catalog` must **not** import from `orders`.
- If two apps need each other, either merge them, or extract the shared part into a third app lower in the graph.

> [!tip] Use string references between apps
> When one app's model points to another's, use a string to avoid circular imports and keep the dependency loose:
> ```python
> class OrderItem(models.Model):
>     product = models.ForeignKey("catalog.Product", on_delete=models.PROTECT)
> ```
> The format is `"app_label.ModelName"`. Models are covered in depth in Phase 02. For now just remember the pattern.

---

## 4. What Lives at the Project Level

After `django-admin startproject config .` you have the project package `config/`:

```text
config/
├── __init__.py
├── settings.py     # configuration for everything
├── urls.py         # root URLconf: the front door
├── asgi.py         # entry point for async servers
└── wsgi.py         # entry point for sync servers
```

Things that belong at the project level (outside any single app):

| Item | Why project-level |
|---|---|
| `settings.py` | One configuration for the whole site |
| Root `urls.py` | Decides which app handles which URL prefix |
| `templates/base.html` | Layout shared by all apps |
| `static/` (global CSS, JS, logo) | Assets used site-wide |
| `manage.py` | Entry point for commands |
| `requirements.txt` / `pyproject.toml` | Dependencies of the whole project |
| `.env`, `.gitignore`, `README.md` | Project metadata and secrets handling |

Things that belong **inside an app**: models, views, forms, app-specific URLs, app-specific templates and static files, admin config, tests, and migrations.

To use a project-wide `templates/` and `static/` folder, tell Django about them:

```python
# config/settings.py
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [BASE_DIR / "templates"],   # project-wide templates
        "APP_DIRS": True,                   # plus each app's templates/
        "OPTIONS": {"context_processors": [
            "django.template.context_processors.request",
            "django.contrib.auth.context_processors.auth",
            "django.contrib.messages.context_processors.messages",
        ]},
    },
]

STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]    # project-wide static files
```

---

## 5. Layouts for Growing Projects

### 5.1 Layout A: flat (what you use while learning)

```text
bookshelf/
├── manage.py
├── config/
├── blog/
├── accounts/
├── templates/
│   └── base.html
└── static/
```

- Simplest layout and the Django default.
- Works well for up to about 3 to 6 apps.
- Downside: at the repository root, apps are mixed with config files, docs, Docker files, and so on.

### 5.2 Layout B: an `apps/` folder

```text
bookshelf/
├── manage.py
├── pyproject.toml
├── .env
├── config/
│   ├── __init__.py
│   ├── settings/
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── __init__.py
│   ├── core/
│   ├── accounts/
│   ├── blog/
│   └── comments/
├── templates/
└── static/
```

Benefits: the repo root stays tidy, and it is obvious which folders are *your* apps.

**Creating an app inside `apps/`:**

```bash
mkdir apps/blog
python manage.py startapp blog apps/blog
```

`startapp` accepts an optional target directory, which must already exist. Then fix the app config, because the generated `name` is still `"blog"`:

```python
# apps/blog/apps.py
from django.apps import AppConfig


class BlogConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "apps.blog"          # full Python path (was "blog")
```

Register it and include its URLs with the full path:

```python
# config/settings/base.py
INSTALLED_APPS = [
    # Django
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Local apps
    "apps.core",
    "apps.accounts",
    "apps.blog",
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("apps.blog.urls")),
]
```

Imports now use the full path: `from apps.blog.models import Post`.

> [!note] App label stays short
> Django's **app label** defaults to the last part of `name`, so it is still `blog`. That means `ForeignKey("blog.Post")`, database table names (`blog_post`), and migration references keep working the same way.

> [!warning] Decide early
> Moving apps into `apps/` after you already have migrations and a database means touching `name`, imports, and the `django_migrations` table. Pick a layout at the start of a real project.

### 5.3 Layout C: split settings

As soon as you have more than one environment (development, production, testing), a single `settings.py` becomes awkward. Turn it into a package:

```text
config/
├── __init__.py
├── settings/
│   ├── __init__.py
│   ├── base.py      # everything shared
│   ├── dev.py       # local development
│   ├── prod.py      # production
│   └── test.py      # optional: fast test settings
├── urls.py
├── asgi.py
└── wsgi.py
```

**Steps to convert:**

1. Create the `config/settings/` folder with an empty `__init__.py`.
2. Move `config/settings.py` to `config/settings/base.py`.
3. Fix `BASE_DIR`, because the file is now one level deeper.
4. Create `dev.py` and `prod.py` that import from `base`.
5. Point `manage.py`, `asgi.py`, and `wsgi.py` to the right module.

```python
# config/settings/base.py
from pathlib import Path

# base.py -> settings -> config -> project root
BASE_DIR = Path(__file__).resolve().parent.parent.parent

SECRET_KEY = "replace-me-see-env-vars-later"
DEBUG = False
ALLOWED_HOSTS = []

INSTALLED_APPS = [ ... ]
MIDDLEWARE = [ ... ]
ROOT_URLCONF = "config.urls"
# ... templates, databases, password validators, i18n, static ...
```

```python
# config/settings/dev.py
from .base import *   # noqa: F403

DEBUG = True
ALLOWED_HOSTS = ["localhost", "127.0.0.1"]

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

```python
# config/settings/prod.py
from .base import *   # noqa: F403

DEBUG = False
ALLOWED_HOSTS = ["example.com"]

SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```

```python
# manage.py  (change the default)
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.dev")
```

```python
# config/wsgi.py and config/asgi.py  (production entry points)
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.prod")
```

You can also override per command: `python manage.py runserver --settings=config.settings.test`.

```mermaid
graph TD
    base["base.py<br/>shared settings"]
    dev["dev.py<br/>DEBUG on, SQLite"]
    prod["prod.py<br/>DEBUG off, HTTPS"]
    test["test.py<br/>fast, in-memory"]
    base --> dev
    base --> prod
    base --> test
```

> [!important]
> This section is about **structure** only. Reading secrets and per-environment values from environment variables (so nothing sensitive is hard-coded) comes at the end of this phase, using `django-environ` or `python-decouple`.

---

## 6. Inside a Single App

The generated files are the starting point, not the limit. Here is a mature app:

```text
apps/blog/
├── __init__.py
├── admin.py
├── apps.py
├── forms.py               # added by you
├── models.py
├── urls.py                # added by you
├── views.py
├── services.py            # optional: business logic
├── selectors.py           # optional: complex read queries
├── signals.py             # optional: signal handlers
├── migrations/
├── templates/
│   └── blog/              # namespaced folder
│       ├── post_list.html
│       └── post_detail.html
├── static/
│   └── blog/              # namespaced folder
│       └── blog.css
├── templatetags/
│   ├── __init__.py
│   └── blog_extras.py
├── management/
│   └── commands/
│       └── import_posts.py
└── tests/
    ├── __init__.py
    ├── test_models.py
    ├── test_views.py
    └── test_forms.py
```

### 6.1 Namespace your templates and static files

All apps' `templates/` folders are merged into one search path. If two apps each have `templates/index.html`, Django picks the first one it finds in `INSTALLED_APPS` order, and the other is silently shadowed.

```text
WRONG:  blog/templates/post_list.html
RIGHT:  blog/templates/blog/post_list.html
```

```python
render(request, "blog/post_list.html", context)
```

The same rule applies to `static/`: use `blog/static/blog/blog.css`.

### 6.2 Turn a file into a package when it grows

| Starts as | Becomes | When |
|---|---|---|
| `views.py` | `views/__init__.py`, `post_views.py`, `comment_views.py` | Over roughly 300 to 500 lines |
| `models.py` | `models/__init__.py`, `post.py`, `tag.py` | Many models |
| `tests.py` | `tests/test_*.py` | Right away (do this from the start) |

When splitting `models.py` or `views.py`, re-export the public names in `__init__.py` so imports and Django's model discovery keep working:

```python
# apps/blog/models/__init__.py
from .post import Post
from .tag import Tag

__all__ = ["Post", "Tag"]
```

---

## 7. Common Structure Patterns

| Pattern | Idea | Use when |
|---|---|---|
| **Flat, Django default** | All apps at repo root | Learning, small sites |
| **`apps/` folder** | Group all local apps in one package | Medium and large projects |
| **`core` / `common` app** | Home for abstract models, mixins, shared template tags, utilities | Several apps share helper code |
| **Split settings** | `base`, `dev`, `prod`, `test` modules | Any project with more than one environment |
| **Services layer** | Business rules in `services.py`, views stay thin | Logic is used by views, APIs, and commands |
| **Selectors / queries** | Complex read queries in `selectors.py` | Queries are reused or get long |
| **Domain-based apps** | One app per business concept (`orders`, `billing`) | Recommended default |
| **Layer-based apps** | Apps named `models`, `views`, `forms` | Avoid: it fights Django's design |

> [!tip] "Fat models, thin views" and services
> A view should translate HTTP into a function call and the result back into HTTP. Rules such as "an order cannot be placed with an empty cart" belong in the model or a service function, not in the view. That way the same rule works from a web view, an API endpoint, or a management command.

### What a core app typically holds

```python
# apps/core/models.py
from django.db import models


class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True      # no table; other models inherit the fields
```

Keep `core` small. If it turns into a dumping ground for everything that has no obvious home, the real problem is unclear app boundaries.

---

## 8. How URLs Flow Between Project and Apps

The root URLconf delegates by prefix, and each app owns its own routes.

```python
# config/urls.py
urlpatterns = [
    path("admin/", admin.site.urls),
    path("accounts/", include("apps.accounts.urls")),
    path("blog/", include("apps.blog.urls")),
    path("", include("apps.core.urls")),
]
```

```python
# apps/blog/urls.py
from django.urls import path
from . import views

app_name = "blog"        # URL namespace

urlpatterns = [
    path("", views.post_list, name="post_list"),
    path("<int:pk>/", views.post_detail, name="post_detail"),
]
```

```mermaid
graph LR
    R["Request: /blog/5/"] --> Root["config/urls.py<br/>matches blog/"]
    Root --> App["apps/blog/urls.py<br/>matches 5/"]
    App --> V["views.post_detail"]
```

Setting `app_name` gives names like `blog:post_detail`, which avoids clashes when two apps both define `post_detail`. Routing is covered in detail in its own topic later in this phase.

---

## 9. Renaming and Moving Apps Later

Restructuring is possible but costly, because Django remembers app names in several places:

| Where | What is stored |
|---|---|
| Database tables | `blog_post` (prefix is the app label) |
| `django_migrations` table | App label plus migration name |
| `ContentType` rows | App label plus model name |
| Permissions | Tied to content types |
| Imports and `INSTALLED_APPS` | Python path |

> [!warning]
> Renaming an app that already has data in production requires manual migration work (renaming tables and fixing migration records). In a **new** project with no data, deleting the database and migrations and starting over is fine. In a **live** project, avoid renaming apps and choose names carefully at the start.

---

## 10. Common Mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| One giant app called `main` or `app` holding everything | Unmanageable files, merge conflicts | Split by feature |
| Dozens of tiny single-model apps | Import tangles, boilerplate | Merge related ones |
| Business logic inside `config/` | Project package should be wiring only | Move it into an app |
| Forgetting to add the new app to `INSTALLED_APPS` | No tables, templates not found, admin missing | Register it |
| Not namespacing templates (`templates/index.html`) | Templates shadow each other across apps | `templates/<app>/index.html` |
| Circular imports between apps | `ImportError` at startup | Use string FK references; one-way dependency |
| Using `apps/` folder but leaving `name = "blog"` in `apps.py` | `ModuleNotFoundError` or app not found | Set `name = "apps.blog"` |
| Wrong `BASE_DIR` after moving to `settings/base.py` | Templates, static, or SQLite file not found | Use three `.parent` calls |
| Naming an app like a Python or Django package (`test`, `django`, `admin`) | Import conflicts | Choose distinctive names |
| Putting everything unclear into `core` | `core` becomes a junk drawer | Clarify boundaries |
| Renaming apps after migrations exist | Breaks tables and history | Decide early |
| Layer-based apps (`models`, `views`) | Fights Django's feature-based design | Organize by domain |

---

## 11. Practice Exercises

- Take a "bookshelf" idea (users, books, reviews, reading lists). Write one sentence per app and list the models each would hold. Draw the dependency arrows and check that none are circular.
- Design the app list for three other sites on paper: a forum, a food-delivery service, and a school management system. Check each app against the one-sentence test.
- Convert your Phase 01 project from the flat layout to the `apps/` layout: create `apps/__init__.py`, recreate `blog` with `startapp blog apps/blog`, fix `name` in `apps.py`, update `INSTALLED_APPS` and `include()`, and confirm `runserver` works.
- Convert `config/settings.py` into `config/settings/base.py`, `dev.py`, and `prod.py`. Fix `BASE_DIR`. Run the server with `dev`, then run `python manage.py check --deploy --settings=config.settings.prod` and read the warnings.
- Create a project-wide `templates/base.html` and an app template at `blog/templates/blog/post_list.html` that will later extend it. Verify both are found.
- Deliberately create two templates named `index.html` in two different apps without namespacing, and observe which one Django renders. Then fix it with namespacing.
- Create an `apps/core` app with an abstract `TimeStampedModel`, and run `python manage.py check` to confirm everything is wired correctly.

---

## 12. Resources

- Django docs, Applications reference: https://docs.djangoproject.com/en/5.2/ref/applications/
- Django docs, Reusable apps tutorial: https://docs.djangoproject.com/en/5.2/intro/reusable-apps/
- Django docs, Settings topic guide: https://docs.djangoproject.com/en/5.2/topics/settings/
- Django docs, `startapp` command: https://docs.djangoproject.com/en/5.2/ref/django-admin/#startapp
- Django docs, Deployment checklist (`check --deploy`): https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/
- HackSoft Django Styleguide (services and selectors pattern): https://github.com/HackSoftware/Django-Styleguide
- Book: *Two Scoops of Django* (project layout and settings chapters)

---

## Summary

> [!success] Key takeaways
> - The **project** is configuration and wiring (`config/`). **Apps** hold features. One project, many apps.
> - An app is just a Python package registered in `INSTALLED_APPS`. Registration gives it models, templates, static files, admin, and commands.
> - Pass the one-sentence test: if you need "and" to describe an app, consider splitting it. If two apps cannot be explained separately, consider merging them.
> - Keep app dependencies **one-directional**, and use string references like `"catalog.Product"` for cross-app foreign keys.
> - Put shared layout and assets (`templates/base.html`, `static/`) at the project level, and feature-specific ones inside the app under a namespaced folder (`templates/blog/`).
> - For growing projects, use an `apps/` folder (remember `name = "apps.blog"`) and split settings into `base.py`, `dev.py`, and `prod.py` (remember the `BASE_DIR` fix).
> - Turn big `views.py`, `models.py`, and `tests.py` into packages and re-export names in `__init__.py`.
> - Prefer domain-based apps, keep views thin, and keep `core` small.
> - Choose names and layout early. Renaming apps after data exists is painful.

---