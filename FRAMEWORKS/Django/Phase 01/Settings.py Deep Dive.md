> [!abstract] Goal
> Understand how Django loads its settings, what every setting in a freshly generated project does, how `INSTALLED_APPS`, `MIDDLEWARE`, and `DATABASES` work in detail, and how to read, inspect, and extend settings safely.

`settings.py` is the control panel of the whole project. Nearly every "why does Django behave like this?" question ends in a setting. Environment variables and per-environment splitting get their own topic at the end of this phase, so here the focus is on **what the settings mean**.

---
## 1. How Django Finds and Loads Settings

Settings are just a Python module with **UPPERCASE** variables. Django finds the module through an environment variable:

```python
# manage.py (generated)
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
```

```mermaid
flowchart TD
    A["manage.py / wsgi.py / asgi.py"] --> B["Sets DJANGO_SETTINGS_MODULE<br/>= config.settings"]
    B --> C["django.conf.settings<br/>(lazy object)"]
    C --> D["Load django.conf.global_settings<br/>(built-in defaults)"]
    D --> E["Overlay values from your module<br/>(UPPERCASE names only)"]
    E --> F["Final settings available everywhere"]
```

Key facts:

- Django has a built-in default for every setting (`django/conf/global_settings.py`). Your file only **overrides** what you need.
- Only names in **UPPERCASE** count. `debug = True` is silently ignored.
- `django.conf.settings` is a **lazy** object: the module is read the first time a setting is accessed.
- A settings file is ordinary Python, so you can compute values, use `if` statements, and import things. Keep it simple anyway.

> [!warning]
> If `DJANGO_SETTINGS_MODULE` is wrong or missing, you get `ImproperlyConfigured: Requested setting ..., but settings are not configured`. Check the dotted path (`config.settings`, not `config/settings.py`).

---

## 2. Reading Settings in Your Code

```python
# RIGHT
from django.conf import settings

if settings.DEBUG:
    ...
```

```python
# WRONG
from config.settings import DEBUG     # bypasses overrides, ties code to one file
```

Why the first form is right:

- It always reflects the **active** settings module (dev, prod, or test).
- It works with `override_settings` in tests.
- It keeps reusable apps independent from your project's package name.

Rules of thumb:

- Treat settings as **read-only** at runtime. Do not assign to `settings.X` in normal code.
- For your own optional settings, give a default: `getattr(settings, "ITEMS_PER_PAGE", 10)`.
- Prefix custom settings with the app name (`BLOG_ITEMS_PER_PAGE`) to avoid clashing with Django or third-party names.

---

## 3. Tour of the Generated File

This is the order of things in a Django 5.2 `settings.py` after `startproject`:

| Setting | Purpose |
|---|---|
| `BASE_DIR` | Absolute path to the project root, used to build other paths |
| `SECRET_KEY` | Secret used for signing (sessions, tokens, password reset links) |
| `DEBUG` | Development mode on or off |
| `ALLOWED_HOSTS` | Hostnames this site may serve |
| `INSTALLED_APPS` | Which apps are active |
| `MIDDLEWARE` | Request and response processing chain |
| `ROOT_URLCONF` | Python path of the root URL module |
| `TEMPLATES` | Template engine configuration |
| `WSGI_APPLICATION` | Path to the WSGI callable |
| `DATABASES` | Database connections |
| `AUTH_PASSWORD_VALIDATORS` | Password strength rules |
| `LANGUAGE_CODE`, `TIME_ZONE`, `USE_I18N`, `USE_TZ` | Language and time behaviour |
| `STATIC_URL` | URL prefix for static files |
| `DEFAULT_AUTO_FIELD` | Type of automatic primary keys |

The rest of this note walks through them in a practical order.

---

## 4. `BASE_DIR`

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent
```

- `__file__` is `config/settings.py`. `.parent` is `config/`. `.parent.parent` is the project root (where `manage.py` lives).
- It is a `pathlib.Path`, so you can join paths with `/`: `BASE_DIR / "templates"`.
- If you move the file deeper (for example `config/settings/base.py`), add another `.parent`.

---

## 5. `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`

### 5.1 `SECRET_KEY`

```python
SECRET_KEY = "django-insecure-..."     # generated for you
```

Used for cryptographic signing: sessions, password reset tokens, signed cookies, CSRF tokens, `django.core.signing`.

> [!danger]
> Never commit a real production `SECRET_KEY` to Git and never share it. Anyone with it can forge signed data. The generated value starts with `django-insecure-` as a reminder that it is for development only. In production it must come from an environment variable (covered at the end of this phase).

Generate a new key:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Changing the key invalidates existing sessions and signed tokens.

### 5.2 `DEBUG`

| `DEBUG = True` | `DEBUG = False` |
|---|---|
| Detailed yellow error page with code, variables, and settings | Plain 500 page (or your custom `500.html`) |
| Django keeps a log of all SQL queries in memory | No query log kept |
| `runserver` serves static files automatically | You must serve static files yourself |
| `ALLOWED_HOSTS` empty means localhost only | `ALLOWED_HOSTS` is enforced |
| Slower and uses more memory over time | Production behaviour |

> [!danger]
> **Never run production with `DEBUG = True`.** The debug page leaks source code, settings, and database details to anyone who triggers an error.

### 5.3 `ALLOWED_HOSTS`

Protects against HTTP Host header attacks. Django rejects requests whose `Host` header is not in the list, with a `400 Bad Request`.

```python
ALLOWED_HOSTS = []                                  # fine while DEBUG=True (allows localhost)
ALLOWED_HOSTS = ["example.com", "www.example.com"]  # production
ALLOWED_HOSTS = [".example.com"]                    # leading dot: example.com and all subdomains
```

Typical symptom of a mistake: after setting `DEBUG = False`, every request returns `Bad Request (400)`. Fill in `ALLOWED_HOSTS`.

---

## 6. `INSTALLED_APPS`

```python
INSTALLED_APPS = [
    # Django built-ins
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Third-party
    # "rest_framework",
    # Local
    "blog",
]
```

### 6.1 What the defaults give you

| App | Provides |
|---|---|
| `django.contrib.admin` | The admin site |
| `django.contrib.auth` | Users, groups, permissions, login and logout |
| `django.contrib.contenttypes` | A registry of models, used by permissions and generic relations |
| `django.contrib.sessions` | Server-side session storage |
| `django.contrib.messages` | One-time "flash" messages |
| `django.contrib.staticfiles` | `collectstatic`, static file discovery, and `runserver` static serving |

### 6.2 Ways to write an entry

```python
"blog"                      # most common: Django finds blog/apps.py automatically
"blog.apps.BlogConfig"      # explicit AppConfig path, also valid
```

Since Django 3.2, if the app has exactly one `AppConfig`, the short form is enough.

### 6.3 Does order matter?

Yes, in a few situations. When two apps provide something with the same name, **the earlier app wins**:

- Templates with the same path (`admin/base_site.html`)
- Static files with the same path
- Management commands with the same name

To override a built-in admin template, put your app **before** `django.contrib.admin`.

Order also matters for apps that must load before others (some third-party packages say so in their docs).

### 6.4 Organize by group

Keep the three groups (Django, third-party, local) with comments. It makes the list easy to audit.

> [!tip]
> A frequent beginner error is forgetting to add a new app. Symptoms: its models produce no migrations, its templates are not found, its admin registrations do not appear.

---

## 7. `MIDDLEWARE`

Middleware is a chain of small components that wrap every request and response.

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

### 7.1 The onion model

On the way **in**, the request passes through the list from **top to bottom**. On the way **out**, the response passes **bottom to top**.

```mermaid
graph TD
    R["Request"] --> M1["SecurityMiddleware"]
    M1 --> M2["SessionMiddleware"]
    M2 --> M3["CommonMiddleware"]
    M3 --> M4["CsrfViewMiddleware"]
    M4 --> M5["AuthenticationMiddleware"]
    M5 --> M6["MessageMiddleware"]
    M6 --> M7["XFrameOptionsMiddleware"]
    M7 --> V["URL dispatcher and View"]
    V -.->|"response goes back up"| M7
    M7 -.-> M1
    M1 -.-> Resp["Response"]
```

### 7.2 What each default does

| Middleware | Job |
|---|---|
| `SecurityMiddleware` | HTTPS redirect, HSTS, and other security headers |
| `SessionMiddleware` | Loads the session and sets `request.session` |
| `CommonMiddleware` | URL normalization (trailing slash redirect with `APPEND_SLASH`), and more |
| `CsrfViewMiddleware` | Rejects unsafe requests (POST, etc.) without a valid CSRF token |
| `AuthenticationMiddleware` | Sets `request.user` (needs sessions first) |
| `MessageMiddleware` | Enables `django.contrib.messages` (needs sessions) |
| `XFrameOptionsMiddleware` | Sets `X-Frame-Options` to block clickjacking |

### 7.3 Order rules

- `AuthenticationMiddleware` must come **after** `SessionMiddleware`, because it reads the user ID from the session.
- `MessageMiddleware` must come after `SessionMiddleware`.
- `SecurityMiddleware` should be near the top so it can redirect early.
- A middleware that short-circuits (returns a response early) stops everything below it from running.

> [!note]
> Django 5.1 added an optional `django.contrib.auth.middleware.LoginRequiredMiddleware` that makes every view require login unless you opt out. It is not in the default list. Authentication is covered in Phase 04.

### 7.3 A minimal custom middleware (to see the shape)

```python
# core/middleware.py
import time


def timing_middleware(get_response):
    # one-time setup when the server starts

    def middleware(request):
        start = time.perf_counter()
        response = get_response(request)          # everything below runs here
        elapsed_ms = (time.perf_counter() - start) * 1000
        response["X-Elapsed-ms"] = f"{elapsed_ms:.1f}"
        return response

    return middleware
```

```python
MIDDLEWARE = [
    "core.middleware.timing_middleware",   # outermost: times everything below
    # ... the defaults ...
]
```

Check the `X-Elapsed-ms` header in the DevTools Network tab.

---

## 8. `ROOT_URLCONF`, `WSGI_APPLICATION`, `ASGI_APPLICATION`

```python
ROOT_URLCONF = "config.urls"
WSGI_APPLICATION = "config.wsgi.application"
# ASGI_APPLICATION = "config.asgi.application"   # add when using async servers or Channels
```

- `ROOT_URLCONF` is the first URL module Django consults for every request.
- `WSGI_APPLICATION` is used by `runserver` and by WSGI servers such as Gunicorn.
- `ASGI_APPLICATION` is used by ASGI servers such as Uvicorn or Daphne. `startproject` creates `asgi.py` but does not set this variable; Phase 06 returns to it.

If you rename the project package, update all three.

---

## 9. `TEMPLATES`

```python
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [BASE_DIR / "templates"],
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

| Key | Meaning |
|---|---|
| `BACKEND` | Template engine. Django's own by default; Jinja2 is supported too |
| `DIRS` | Extra folders searched first (project-wide templates) |
| `APP_DIRS` | Also search each installed app's `templates/` folder |
| `OPTIONS["context_processors"]` | Functions that add variables to **every** template context |

Search order: `DIRS` first, then app folders in `INSTALLED_APPS` order.

The three default context processors give templates `request`, `user` and `perms`, and `messages` without the view passing them.

> [!warning]
> `DIRS` is empty after `startproject`. If you create a project-wide `templates/` folder and forget to add it here, Django raises `TemplateDoesNotExist`.

---

## 10. `DATABASES`

### 10.1 Default: SQLite

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

SQLite is a single file with no server. It is perfect for learning and tests, and acceptable for small sites. It is weak for heavy concurrent writes.

### 10.2 PostgreSQL (the usual production choice)

```bash
pip install "psycopg[binary]"
```

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "bookshelf",
        "USER": "bookshelf_user",
        "PASSWORD": "change-me",        # move to an env var later
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

### 10.3 Supported backends

| Database | `ENGINE` |
|---|---|
| SQLite | `django.db.backends.sqlite3` |
| PostgreSQL | `django.db.backends.postgresql` |
| MySQL / MariaDB | `django.db.backends.mysql` |
| Oracle | `django.db.backends.oracle` |

### 10.4 Useful options

| Option | Meaning |
|---|---|
| `CONN_MAX_AGE` | Seconds to keep a connection open for reuse. `0` (default) closes after each request, `None` keeps it forever |
| `ATOMIC_REQUESTS` | `True` wraps every view in a transaction. If the view raises an error, the changes roll back |
| `OPTIONS` | Backend-specific extras (for example `{"pool": True}` for PostgreSQL connection pooling, Django 5.1+) |
| `TEST` | Settings for the test database |

```python
"default": {
    # ...
    "CONN_MAX_AGE": 60,
    "ATOMIC_REQUESTS": True,
}
```

### 10.5 Multiple databases

The dict allows more than one entry (`"default"`, `"analytics"`, ...) and routers decide which model uses which. This is an advanced topic for Phase 10, but you now know why the setting is a dictionary.

> [!tip]
> After changing `DATABASES`, run `python manage.py migrate` to create the tables in the new database, and `python manage.py dbshell` to open its command-line client.

---

## 11. `AUTH_PASSWORD_VALIDATORS`

```python
AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]
```

These run when users set passwords through Django's forms (and `createsuperuser`). They reject passwords that are too similar to user info, too short (8 by default), very common, or all digits. Pass `"OPTIONS": {"min_length": 12}` to adjust. They do **not** apply when you call `user.set_password()` directly in code.

---

## 12. Language and Time

```python
LANGUAGE_CODE = "en-us"
TIME_ZONE = "UTC"
USE_I18N = True
USE_TZ = True
```

| Setting | Meaning |
|---|---|
| `LANGUAGE_CODE` | Default language for built-in messages and the admin |
| `TIME_ZONE` | Default time zone for display and for naive datetime handling |
| `USE_I18N` | Enable the translation system |
| `USE_TZ` | Store datetimes as timezone-aware (UTC in the database) |

> [!important]
> Keep `USE_TZ = True` and keep `TIME_ZONE = "UTC"` unless you have a strong reason. Store UTC, convert to the user's zone only for display. Mixing naive and aware datetimes is a classic bug source. Use `django.utils.timezone.now()` instead of `datetime.now()`.

---

## 13. Static and Media Files (Overview)

```python
STATIC_URL = "static/"                       # URL prefix in the browser
STATICFILES_DIRS = [BASE_DIR / "static"]     # extra source folders (development)
STATIC_ROOT = BASE_DIR / "staticfiles"       # collectstatic destination (production)

MEDIA_URL = "media/"                         # URL prefix for uploaded files
MEDIA_ROOT = BASE_DIR / "media"              # where uploads are stored
```

| Kind | Meaning | Who creates it |
|---|---|---|
| **Static** | CSS, JS, images that ship with your code | You (developer) |
| **Media** | Files uploaded by users at runtime | Users |

Only `STATIC_URL` is generated for you. The others are added when needed. The full workflow (`{% static %}`, `collectstatic`, serving in production) has its own topic later in this phase.

---

## 14. `DEFAULT_AUTO_FIELD`

```python
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

Sets the type of the implicit `id` primary key when a model does not declare one. `BigAutoField` (64-bit integer) avoids running out of IDs on large tables. Each app's `AppConfig` can also set it, which is why `apps.py` contains the same line.

---

## 15. Other Settings You Will Meet Soon

| Setting | Purpose | Phase |
|---|---|---|
| `AUTH_USER_MODEL` | Custom user model (must be set before the first `migrate`) | 04 |
| `LOGIN_URL`, `LOGIN_REDIRECT_URL`, `LOGOUT_REDIRECT_URL` | Where login-related redirects go | 04 |
| `CSRF_TRUSTED_ORIGINS` | Origins allowed to submit unsafe requests (needed behind HTTPS proxies) | 04, 09 |
| `SESSION_COOKIE_AGE`, `SESSION_ENGINE` | Session lifetime and storage | 04 |
| `EMAIL_BACKEND`, `EMAIL_HOST`, ... | How email is sent | 03 |
| `CACHES` | Cache backends (locmem, Redis) | 07 |
| `LOGGING` | What is logged and where | 08, 09 |
| `REST_FRAMEWORK` | DRF configuration dict | 05 |
| `INTERNAL_IPS` | IPs that may see the debug toolbar | 01 |
| `STORAGES` | File storage backends (static and media) | 01, 09 |

### Security settings for production

| Setting | Typical production value |
|---|---|
| `SECURE_SSL_REDIRECT` | `True` |
| `SESSION_COOKIE_SECURE` | `True` |
| `CSRF_COOKIE_SECURE` | `True` |
| `SECURE_HSTS_SECONDS` | Start small (3600), then raise to a year |
| `SECURE_PROXY_SSL_HEADER` | `("HTTP_X_FORWARDED_PROTO", "https")` when behind a proxy that sets it |

> [!warning]
> Only set `SECURE_PROXY_SSL_HEADER` if your proxy **always** overwrites that header. Otherwise clients can spoof it.

### A basic `LOGGING` example

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"handlers": ["console"], "level": "WARNING"},
    "loggers": {
        "django": {"handlers": ["console"], "level": "INFO"},
    },
}
```

This prints Django's log messages to the terminal. Deeper logging configuration comes later in the roadmap.

---

## 16. Adding a Third-Party Package: A Worked Example

Installing `django-debug-toolbar` touches three settings at once, which shows how they work together.

```bash
pip install django-debug-toolbar
```

```python
# settings.py
INSTALLED_APPS += ["debug_toolbar"]               # 1. register the app

MIDDLEWARE.insert(0, "debug_toolbar.middleware.DebugToolbarMiddleware")   # 2. add middleware

INTERNAL_IPS = ["127.0.0.1"]                      # 3. who sees the toolbar
```

```python
# config/urls.py
from django.urls import include, path

urlpatterns = [
    # ...
    path("__debug__/", include("debug_toolbar.urls")),
]
```

Reload the page: a toolbar appears on the right side with SQL queries, template info, request data, and timings.

> [!note]
> The toolbar requires `DEBUG = True`, `"django.contrib.staticfiles"` in `INSTALLED_APPS`, and a `<body>` tag in your HTML. In a real project, add it only in the development settings (split settings are covered at the end of this phase).

---

## 17. Inspecting and Validating Settings

| Command | What it shows |
|---|---|
| `python manage.py diffsettings` | Only the settings that differ from Django's defaults |
| `python manage.py check` | Finds common configuration problems |
| `python manage.py check --deploy` | Extra production-readiness warnings (security settings) |
| `python manage.py shell` | Then `from django.conf import settings; settings.DEBUG` |
| `python manage.py showmigrations` | Verifies the DB connection and shows migration state |

```python
>>> from django.conf import settings
>>> settings.INSTALLED_APPS
>>> settings.DATABASES["default"]["ENGINE"]
```

### Overriding in tests

```python
from django.test import TestCase, override_settings


class PaginationTests(TestCase):
    @override_settings(BLOG_ITEMS_PER_PAGE=2)
    def test_two_per_page(self):
        ...
```

---

## 18. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Lowercase setting name (`debug = True`) | Setting ignored | Use UPPERCASE |
| Forgot to add app to `INSTALLED_APPS` | No migrations, templates not found, admin missing | Register it |
| `DEBUG = False` with empty `ALLOWED_HOSTS` | `Bad Request (400)` on every page | Fill in `ALLOWED_HOSTS` |
| Real `SECRET_KEY` committed to Git | Anyone can forge signed data | Rotate the key and load it from the environment |
| `DEBUG = True` in production | Leaks code and settings | Force `False` in production settings |
| Wrong middleware order (auth before sessions) | `AssertionError` about `request.session` or `request.user` | Keep sessions first |
| Project `templates/` not in `TEMPLATES["DIRS"]` | `TemplateDoesNotExist` | Add `BASE_DIR / "templates"` |
| Missing comma in a list (`"a" "b"` joins strings) | `ModuleNotFoundError` for a strange name | Check commas in lists |
| `from config.settings import X` in app code | Ignores overrides | `from django.conf import settings` |
| Editing `settings.X = ...` at runtime | Unpredictable, not thread-safe | Treat settings as constants |
| Changing `AUTH_USER_MODEL` after the first migrate | Broken migrations | Decide before the first migrate |
| Using naive `datetime.now()` with `USE_TZ = True` | Warnings and wrong times | Use `timezone.now()` |
| Wrong `BASE_DIR` after moving the file | Templates, static, or SQLite not found | Adjust the number of `.parent` calls |
| Hard-coding database passwords | Secrets in Git | Move to environment variables |

---

## 19. Practice Exercises

- Open `config/settings.py` and write one sentence next to every setting explaining what it does, without looking at this note. Then compare.
- Run `python manage.py diffsettings` and identify which of your settings differ from Django's defaults.
- Open the Python shell and print `settings.BASE_DIR`, `settings.INSTALLED_APPS`, and `settings.MIDDLEWARE`.
- Set `DEBUG = False` with `ALLOWED_HOSTS = []`, run the server, and observe the `400` error. Fix it with `["localhost", "127.0.0.1"]`.
- Temporarily put `AuthenticationMiddleware` above `SessionMiddleware`, load a page, and read the error. Restore the order.
- Write the `timing_middleware` from section 7, register it first, and confirm the `X-Elapsed-ms` header in the DevTools Network tab.
- Add a custom setting `BLOG_ITEMS_PER_PAGE = 5`, read it in a view with `getattr(settings, "BLOG_ITEMS_PER_PAGE", 10)`, and display the value in a template.
- Install `django-debug-toolbar` following section 16 and look at the SQL panel on a page that queries the database.
- Create a project-wide `templates/` folder, add it to `TEMPLATES["DIRS"]`, and render a template from it. Then remove it from `DIRS` and read the error.
- Run `python manage.py check --deploy` and list three warnings it gives. Look up what each setting does in the docs.
- Generate a new `SECRET_KEY` with the one-liner, replace the old one, and observe that you are logged out of the admin.

---

## 20. Resources

- Django docs, Settings topic guide: https://docs.djangoproject.com/en/5.2/topics/settings/
- Django docs, Settings reference (every setting): https://docs.djangoproject.com/en/5.2/ref/settings/
- Django docs, Middleware: https://docs.djangoproject.com/en/5.2/topics/http/middleware/
- Django docs, Middleware reference (built-in classes): https://docs.djangoproject.com/en/5.2/ref/middleware/
- Django docs, Databases: https://docs.djangoproject.com/en/5.2/ref/databases/
- Django docs, Deployment checklist: https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/
- Django Debug Toolbar docs: https://django-debug-toolbar.readthedocs.io/

---

## Summary

> [!success] Key takeaways
> - Settings are UPPERCASE variables in a Python module named by `DJANGO_SETTINGS_MODULE`. Django applies them on top of its built-in defaults.
> - Read settings with `from django.conf import settings`, never by importing your settings file, and treat them as read-only.
> - `SECRET_KEY` must stay secret, `DEBUG` must be `False` in production, and `ALLOWED_HOSTS` must list your real domains.
> - `INSTALLED_APPS` activates apps. Order matters when two apps provide the same template, static file, or command name (earlier wins).
> - `MIDDLEWARE` is an onion: requests go top to bottom, responses bottom to top. Sessions must come before authentication and messages.
> - `TEMPLATES` controls where templates are found (`DIRS`, `APP_DIRS`) and which context processors feed every template.
> - `DATABASES` is a dictionary of connections. SQLite is the default, PostgreSQL is the common production choice, and `CONN_MAX_AGE` and `ATOMIC_REQUESTS` are useful options.
> - Keep `USE_TZ = True` and `TIME_ZONE = "UTC"`, and use `timezone.now()`.
> - Use `diffsettings`, `check`, and `check --deploy` to verify your configuration.
> - Adding a third-party package often means touching `INSTALLED_APPS`, `MIDDLEWARE`, and a URL include together.

---