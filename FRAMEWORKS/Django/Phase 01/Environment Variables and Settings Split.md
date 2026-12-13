> [!abstract] Goal
> Keep secrets and environment-specific values out of your code by reading them from **environment variables** (and `.env` files in development), use `django-environ` or `python-decouple` to read and convert them, and organize settings into `base`, `dev`, `prod`, and `test` modules so each environment gets the right configuration.

The same codebase runs on your laptop, in CI, and on a production server. What changes between them is **configuration**: the secret key, the database address, whether debug mode is on, which hosts are allowed. That configuration must not be hard-coded in a file that lives in Git.

---
## 1. The Problem

A freshly generated `settings.py` mixes two kinds of values:

| Kind | Examples | Should it be in Git? |
|---|---|---|
| **Code-like constants** | `INSTALLED_APPS`, `MIDDLEWARE`, `ROOT_URLCONF`, `TEMPLATES` structure | Yes |
| **Secrets** | `SECRET_KEY`, database password, API keys, email password | **Never** |
| **Environment-specific values** | `DEBUG`, `ALLOWED_HOSTS`, database host, `CSRF_TRUSTED_ORIGINS`, Redis URL | No fixed value: differs per environment |

Hard-coding the second and third kinds causes real damage:

- A leaked `SECRET_KEY` lets an attacker forge sessions and signed tokens.
- A committed database password gives anyone with repository access (or a public fork) the production database.
- `DEBUG = True` left on in production leaks source code and settings through error pages.
- Editing `settings.py` on the server by hand makes deployments unrepeatable.

```mermaid
graph TD
    Code["Same codebase (Git)"] --> Dev["Development<br/>DEBUG on, SQLite, dummy key"]
    Code --> CI["CI / Testing<br/>fast settings, test DB"]
    Code --> Stg["Staging<br/>production-like, test data"]
    Code --> Prod["Production<br/>DEBUG off, PostgreSQL, real secrets"]
    Env["Environment variables<br/>(different per environment)"] --> Dev
    Env --> CI
    Env --> Stg
    Env --> Prod
```

> [!important] The principle
> This is the "config" rule of the **twelve-factor app** methodology: store configuration in the **environment**, strictly separated from code. The code is identical everywhere, and only the environment differs.

---

## 2. Environment Variables Basics

An environment variable is a named string that the operating system gives to every process it starts.

```bash
# Linux and macOS (current shell session only)
export DJANGO_DEBUG=True
echo $DJANGO_DEBUG

# Windows PowerShell
$env:DJANGO_DEBUG = "True"
echo $env:DJANGO_DEBUG

# Windows cmd
set DJANGO_DEBUG=True
```

Python reads them through `os.environ`:

```python
import os

os.environ["SECRET_KEY"]                 # KeyError if missing
os.environ.get("DEBUG", "False")         # default if missing
os.getenv("DEBUG", "False")              # same as above
```

Facts that cause most bugs:

- Every value is a **string**. `"False"`, `"0"`, and `""` are all different strings, and `bool("False")` is `True`.
- Variables set in one terminal are not visible in another, and they disappear when the session ends (unless stored in a profile file, service definition, or similar).
- A child process inherits the variables of its parent, so `python manage.py runserver` sees what your shell exported.
- Names are conventionally `UPPER_SNAKE_CASE`.

### 2.1 Without any library

You can already do everything with the standard library:

```python
# settings.py
import os

SECRET_KEY = os.environ["SECRET_KEY"]                       # required: crash if missing
DEBUG = os.environ.get("DEBUG", "False") == "True"          # manual conversion
ALLOWED_HOSTS = [h for h in os.environ.get("ALLOWED_HOSTS", "").split(",") if h]
```

This works but gets repetitive, and typing `export` for ten variables on every new terminal is tedious. That is what `.env` files and helper libraries solve.

---

## 3. `.env` Files

A `.env` file is a plain text file of `KEY=value` lines, kept in the project root **for local development**. A library loads it into the environment when Django starts.

```bash
# .env  (never committed)
SECRET_KEY=dev-only-not-secret-change-me
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
EMAIL_HOST_PASSWORD=
```

Syntax notes:

- One `KEY=value` per line, no spaces around `=` (safest).
- Lines starting with `#` are comments.
- Quotes are optional. Use them if the value has spaces or special characters: `GREETING="hello world"`.
- Values have no types. Everything is text until you convert it.

### 3.1 Commit a template, not the real file

```bash
# .env.example  (committed: documents which variables exist)
SECRET_KEY=change-me
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

```text
# .gitignore
.env
.env.*
!.env.example
```

A new developer copies `.env.example` to `.env`, fills in real values, and the project runs. This also acts as living documentation of every variable the app expects.

> [!danger]
> Add `.env` to `.gitignore` **before** the first commit that could contain it. Removing a file later does not remove it from Git history, and a secret that was ever pushed must be treated as compromised.

### 3.2 Real environment vs `.env`

In production you usually have **no `.env` file at all**. The platform (Docker, systemd, Render, Railway, Kubernetes, GitHub Actions) injects real environment variables. Your code must work both ways, and the libraries below do this by letting real environment variables take priority over the file.

---

## 4. `django-environ`

An all-in-one library: reads `.env`, converts types, and parses URLs for databases, caches, and email.

```bash
pip install django-environ
```

### 4.1 Setup in `settings.py`

```python
# config/settings.py
from pathlib import Path

import environ

BASE_DIR = Path(__file__).resolve().parent.parent

env = environ.Env(
    # (type, default) pairs; used when the variable is absent
    DEBUG=(bool, False),
)

# Load BASE_DIR/.env if it exists. Real environment variables win over the file.
environ.Env.read_env(BASE_DIR / ".env")

SECRET_KEY = env("SECRET_KEY")                       # required: ImproperlyConfigured if missing
DEBUG = env("DEBUG")                                 # bool, default False
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS", default=[])
CSRF_TRUSTED_ORIGINS = env.list("CSRF_TRUSTED_ORIGINS", default=[])

DATABASES = {
    "default": env.db("DATABASE_URL", default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}"),
}
```

### 4.2 Typed getters

| Call | Input in `.env` | Result |
|---|---|---|
| `env("NAME")` | `NAME=abc` | `"abc"` (str) |
| `env.str("NAME", default="x")` | | str with a default |
| `env.bool("DEBUG", default=False)` | `DEBUG=True` (also `1`, `yes`, `on`, `true`) | `True` |
| `env.int("PORT", default=8000)` | `PORT=5432` | `5432` |
| `env.float("RATE")` | `RATE=0.5` | `0.5` |
| `env.list("HOSTS")` | `HOSTS=a.com,b.com` | `["a.com", "b.com"]` |
| `env.dict("OPTS")` | `OPTS=a=1,b=2` | `{"a": "1", "b": "2"}` |
| `env.path("DIR")` | `DIR=/var/data` | `Path` object |
| `env.url("API")` | | Parsed URL |
| `env.db("DATABASE_URL")` | `postgres://u:p@host:5432/name` | Django `DATABASES` dict |
| `env.cache("CACHE_URL")` | `redis://localhost:6379/1` | Django `CACHES` dict |
| `env.email("EMAIL_URL")` | `smtp+tls://user:pw@host:587` | Email settings dict |

### 4.3 URL-style settings

```bash
DATABASE_URL=postgres://bookshelf_user:s3cret@localhost:5432/bookshelf
CACHE_URL=redis://localhost:6379/1
```

```python
DATABASES = {"default": env.db()}              # reads DATABASE_URL by default
CACHES = {"default": env.cache()}              # reads CACHE_URL by default
```

One variable replaces five database fields, which is convenient because most hosting platforms hand you a single `DATABASE_URL`.

> [!warning]
> If a password contains special characters (`@`, `/`, `:`, `#`), **URL-encode** them (`@` becomes `%40`) or parsing breaks. A password such as `p@ss/word` should be written `p%40ss%2Fword`.

---

## 5. `python-decouple`

A smaller library with one job: read config from the environment or a file, and cast it.

```bash
pip install python-decouple
```

```python
# config/settings.py
from decouple import Csv, config

SECRET_KEY = config("SECRET_KEY")                                   # required
DEBUG = config("DEBUG", default=False, cast=bool)
ALLOWED_HOSTS = config("ALLOWED_HOSTS", default="localhost", cast=Csv())
EMAIL_PORT = config("EMAIL_PORT", default=587, cast=int)
```

- It looks for `.env` (or `settings.ini`) starting in the directory of the calling file and moving upward.
- A real environment variable beats the file.
- `cast=bool` understands `True`, `False`, `1`, `0`, `yes`, `no`, `on`, `off`.
- `Csv()` splits comma-separated text into a list (`Csv(cast=int)` also converts each item).
- No database URL parser is included. Add `dj-database-url` for that:

```bash
pip install dj-database-url
```

```python
import dj_database_url

DATABASES = {
    "default": dj_database_url.config(
        default="sqlite:///db.sqlite3",       # used when DATABASE_URL is not set
        conn_max_age=60,
    )
}
```

---

## 6. Which Approach to Use

| | `os.environ` only | `django-environ` | `python-decouple` |
|---|---|---|---|
| Extra dependency | None | Yes | Yes (+ `dj-database-url` for DB URLs) |
| Reads `.env` | No (needs `export`) | Yes | Yes |
| Type casting | Manual | Built in | Built in (`cast=`) |
| DB, cache, email URLs | Manual | Built in | Separate package |
| Learning curve | Lowest | Low | Lowest of the libraries |
| Typical choice | Tiny scripts, Docker-only projects | Django-focused projects | Framework-agnostic preference |

Both libraries are widely used and either is fine. Pick one per project and stay consistent. This note's later examples use `django-environ`, and translating them to `python-decouple` is straightforward.

> [!tip]
> A `.env` file is a **development convenience**, not a deployment mechanism. In production prefer variables injected by the platform, and treat the file as optional.

---

## 7. Splitting Settings by Environment

Environment variables handle **values**. Splitting settings handles **structure**: some settings only make sense in one environment (debug toolbar in development, HTTPS enforcement in production, an in-memory password hasher for tests).

```text
config/
├── __init__.py
├── settings/
│   ├── __init__.py
│   ├── base.py        # everything shared, reads env variables
│   ├── dev.py         # local development
│   ├── prod.py        # production
│   └── test.py        # automated tests
├── urls.py
├── asgi.py
└── wsgi.py
```

```mermaid
graph TD
    ENV["Environment variables / .env"]
    base["base.py<br/>shared settings"]
    dev["dev.py"]
    prod["prod.py"]
    test["test.py"]
    ENV --> base
    base --> dev
    base --> prod
    base --> test
```

### 7.1 Converting a single `settings.py`

1. Create `config/settings/` with an empty `__init__.py`.
2. Move `config/settings.py` to `config/settings/base.py`.
3. Add one more `.parent` to `BASE_DIR`, because the file is one level deeper.
4. Create `dev.py`, `prod.py`, and `test.py` that start with `from .base import *`.
5. Point `manage.py`, `wsgi.py`, and `asgi.py` at the right module.

### 7.2 `base.py`

```python
# config/settings/base.py
from pathlib import Path

import environ

# base.py -> settings -> config -> project root
BASE_DIR = Path(__file__).resolve().parent.parent.parent

env = environ.Env()
environ.Env.read_env(BASE_DIR / ".env")          # harmless if the file does not exist

SECRET_KEY = env("SECRET_KEY")                    # no default: fail loudly when missing
DEBUG = False                                     # safe default; dev.py turns it on
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS", default=[])

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # local apps
    "blog",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "config.urls"
WSGI_APPLICATION = "config.wsgi.application"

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

DATABASES = {
    "default": env.db("DATABASE_URL", default=f"sqlite:///{BASE_DIR / 'db.sqlite3'}"),
}

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]

LANGUAGE_CODE = "en-us"
TIME_ZONE = "UTC"
USE_I18N = True
USE_TZ = True

STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"
MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

Guidelines for `base.py`:

- Put in `base.py` anything that is true in **every** environment.
- Make the safe choice the default (`DEBUG = False`). It should be hard to run insecurely by accident.
- Give secrets **no default**, so a missing variable fails at startup with a clear message instead of running with a weak value.

### 7.3 `dev.py`

```python
# config/settings/dev.py
from .base import *   # noqa: F403

DEBUG = True
ALLOWED_HOSTS = ["localhost", "127.0.0.1"]
INTERNAL_IPS = ["127.0.0.1"]

# Print emails to the terminal instead of sending them
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"

# Development-only tools
INSTALLED_APPS += ["debug_toolbar"]                                        # noqa: F405
MIDDLEWARE.insert(0, "debug_toolbar.middleware.DebugToolbarMiddleware")    # noqa: F405
```

Because `debug_toolbar` is added only here, production does not need the package installed and never loads it. Its URL include also belongs in development only:

```python
# config/urls.py
from django.conf import settings
from django.urls import include, path

urlpatterns = [
    # ... your routes ...
]

if settings.DEBUG:
    urlpatterns += [path("__debug__/", include("debug_toolbar.urls"))]
```

### 7.4 `prod.py`

```python
# config/settings/prod.py
from .base import *   # noqa: F403

DEBUG = False

# Require explicit values in production
ALLOWED_HOSTS = env.list("ALLOWED_HOSTS")                     # noqa: F405  (no default: must be set)
CSRF_TRUSTED_ORIGINS = env.list("CSRF_TRUSTED_ORIGINS", default=[])   # noqa: F405

# HTTPS and cookie security
SECURE_SSL_REDIRECT = env.bool("SECURE_SSL_REDIRECT", default=True)   # noqa: F405
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = env.int("SECURE_HSTS_SECONDS", default=0)       # noqa: F405
SECURE_HSTS_INCLUDE_SUBDOMAINS = SECURE_HSTS_SECONDS > 0
SECURE_HSTS_PRELOAD = False
SECURE_CONTENT_TYPE_NOSNIFF = True

# Only if a reverse proxy ALWAYS sets and overwrites this header
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")

# Persistent database connections
DATABASES["default"]["CONN_MAX_AGE"] = 60                              # noqa: F405

# Real email
EMAIL_HOST = env("EMAIL_HOST", default="")                             # noqa: F405
EMAIL_PORT = env.int("EMAIL_PORT", default=587)                        # noqa: F405
EMAIL_HOST_USER = env("EMAIL_HOST_USER", default="")                   # noqa: F405
EMAIL_HOST_PASSWORD = env("EMAIL_HOST_PASSWORD", default="")           # noqa: F405
EMAIL_USE_TLS = True
```

> [!warning]
> Turn on HSTS gradually. Start with a small `SECURE_HSTS_SECONDS` (for example 3600), confirm everything works over HTTPS, then raise it to a year (31536000). Browsers remember the setting, so a mistake is hard to undo.

### 7.5 `test.py`

```python
# config/settings/test.py
import os

os.environ.setdefault("SECRET_KEY", "test-only-insecure-key")    # lets base.py import in CI

from .base import *   # noqa: E402, F403

DEBUG = False
ALLOWED_HOSTS = ["testserver", "localhost"]

# Much faster tests: weak hasher, in-memory email, in-memory SQLite
PASSWORD_HASHERS = ["django.contrib.auth.hashers.MD5PasswordHasher"]
EMAIL_BACKEND = "django.core.mail.backends.locmem.EmailBackend"
DATABASES = {"default": {"ENGINE": "django.db.backends.sqlite3", "NAME": ":memory:"}}
```

Never use the weak hasher outside tests.

### 7.6 Choosing the settings module

```python
# manage.py: default to development for day-to-day work
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.dev")
```

```python
# config/wsgi.py and config/asgi.py: default to production
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.prod")
```

`setdefault` only applies when the variable is **not already set**, so the environment can always override it:

```bash
# Linux and macOS
DJANGO_SETTINGS_MODULE=config.settings.test python manage.py test

# or per command
python manage.py check --deploy --settings=config.settings.prod
python manage.py test --settings=config.settings.test
```

In a real deployment, set `DJANGO_SETTINGS_MODULE=config.settings.prod` explicitly in the server's environment instead of relying on the default in `wsgi.py`.

| Entry point | Default module | Who changes it |
|---|---|---|
| `manage.py` | `config.settings.dev` | `--settings` flag or env var |
| `wsgi.py` / `asgi.py` | `config.settings.prod` | `DJANGO_SETTINGS_MODULE` in the server environment |
| Tests | `config.settings.test` | `--settings` flag, `pytest.ini`, or env var in CI |

---

## 8. The `SECRET_KEY`

### 8.1 Generate a strong one

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Generate a **different** key for each environment. A key used in development should never be the production key.

Python's `secrets` module also works: `python -c "import secrets; print(secrets.token_urlsafe(50))"`.

### 8.2 Rotating a key

Changing `SECRET_KEY` invalidates sessions, password reset links, and anything signed with it. To rotate gradually, Django (4.1 and newer) supports a list of old keys that are still accepted for verification:

```python
SECRET_KEY = env("SECRET_KEY")
SECRET_KEY_FALLBACKS = env.list("SECRET_KEY_FALLBACKS", default=[])
```

Put the new key in `SECRET_KEY` and move the old one into `SECRET_KEY_FALLBACKS`. Remove the old key after the old sessions and tokens have expired.

### 8.3 If a secret leaks

1. **Rotate it immediately** (new key, new database password, new API token). Deleting the commit is not enough.
2. Revoke the old credential at the provider.
3. Check logs for misuse.
4. Remove the secret from Git history (tools such as `git filter-repo`), but treat it as compromised regardless.
5. Add a secret scanner (for example `gitleaks`, or GitHub's secret scanning) and a pre-commit hook to catch the next one early.

---

## 9. Where Environment Variables Come From in Real Deployments

| Platform | How variables are provided |
|---|---|
| Local development | `.env` file loaded by `django-environ` or `python-decouple` |
| Docker run | `docker run -e SECRET_KEY=... image` or `--env-file .env.prod` |
| Docker Compose | `environment:` or `env_file:` in `docker-compose.yml` |
| systemd service | `Environment=` or `EnvironmentFile=/etc/bookshelf.env` in the unit file |
| Heroku, Render, Railway, Fly.io | Dashboard or CLI "config vars" or "secrets" |
| Kubernetes | `Secret` and `ConfigMap` objects mounted as environment variables |
| GitHub Actions | Repository **Secrets**, exposed with `env:` in the workflow |
| Cloud secret managers | AWS Secrets Manager, GCP Secret Manager, Vault, injected at start-up |

```yaml
# docker-compose.yml (excerpt)
services:
  web:
    build: .
    env_file: .env.prod            # file kept on the server, NOT in Git
    environment:
      DJANGO_SETTINGS_MODULE: config.settings.prod
```

```yaml
# GitHub Actions (excerpt)
env:
  DJANGO_SETTINGS_MODULE: config.settings.test
  SECRET_KEY: ci-only-not-secret
```

> [!note]
> Environment variables are not perfectly secret: they can show up in process listings, crash reports, or `docker inspect`. For high-security setups, use a dedicated secret manager. For most projects, platform-managed variables are a big improvement over secrets in code.

---

## 10. Single `settings.py` with Environment Variables vs Split Modules

Both are legitimate. Choose by project size.

| | One `settings.py` driven by env vars | Split modules (`base`/`dev`/`prod`) |
|---|---|---|
| Files | One | Several |
| Differences between environments | Values only | Values **and** structure (different apps, middleware, backends) |
| Risk | Many `if env == "prod"` branches in one file | Duplicated settings if poorly organized |
| Fits | Small to medium projects, Docker and PaaS | Projects with real dev/prod differences, larger teams |
| Common hybrid | | `base.py` reads env vars; thin `dev.py` and `prod.py` add overrides |

The recommended middle path, used throughout this note: **`base.py` reads secrets and endpoints from the environment, and small per-environment modules add structural differences.**

Avoid these anti-patterns:

- A `local_settings.py` imported at the bottom with `try/except ImportError` (hidden overrides, hard to reason about).
- Long `if DEBUG:` ladders spread across one giant file.
- A `settings_prod.py` that is a full copy of `settings_dev.py` (the copies drift apart).

---

## 11. Validating Configuration

```bash
python manage.py check                                           # general problems
python manage.py check --deploy --settings=config.settings.prod  # production readiness
python manage.py diffsettings --settings=config.settings.prod    # what differs from Django defaults
```

`check --deploy` warns about missing HTTPS redirects, insecure cookies, a weak `SECRET_KEY`, `DEBUG = True`, and missing HSTS. Run it in CI against your production settings module, with dummy environment values, so regressions are caught before deployment.

```python
# A tiny fail-fast guard in prod.py
if DEBUG:
    raise RuntimeError("DEBUG must be False in production")
if SECRET_KEY.startswith("django-insecure-"):
    raise RuntimeError("Replace the insecure development SECRET_KEY")
```

Failing at startup is better than running in an insecure state.

---

## 12. Putting It Together: Bookshelf Setup Walkthrough

1. Install the library:

```bash
pip install django-environ
pip freeze > requirements.txt
```

2. Create `.env.example` (committed) and `.env` (ignored) in the project root:

```bash
# .env
SECRET_KEY=dev-key-generated-with-the-one-liner
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

3. Create the `config/settings/` package with `base.py`, `dev.py`, `prod.py`, `test.py` (sections 7.2 to 7.5).
4. Update `manage.py` (`config.settings.dev`) and `wsgi.py` and `asgi.py` (`config.settings.prod`).
5. Run the checks:

```bash
python manage.py check
python manage.py runserver
python manage.py check --deploy --settings=config.settings.prod
```

6. Confirm `git status` does not list `.env`.

Settings flow at runtime:

```mermaid
sequenceDiagram
    participant M as manage.py
    participant S as config.settings.dev
    participant B as base.py
    participant E as .env + OS environment
    M->>M: set DJANGO_SETTINGS_MODULE (if unset)
    M->>S: import settings
    S->>B: from .base import *
    B->>E: read_env(.env), env("SECRET_KEY") ...
    E-->>B: values (OS variables win over file)
    B-->>S: shared settings
    S-->>M: shared + dev overrides (DEBUG=True, toolbar)
```

---

## 13. Common Mistakes

| Mistake | Symptom or risk | Fix |
|---|---|---|
| Committing `.env` | Secrets exposed in Git history | Ignore it from the start, rotate if leaked |
| `DEBUG = os.environ.get("DEBUG", False)` | The string `"False"` is truthy, so debug stays on | Use `env.bool()` or `cast=bool` |
| `bool(os.environ["DEBUG"])` | Any non-empty string is `True` | Compare to known values or use the library cast |
| Giving `SECRET_KEY` a default in production code | Server runs with a known key | No default, fail at startup |
| Reusing the same `SECRET_KEY` across environments | A dev leak compromises production | Generate one per environment |
| Wrong `BASE_DIR` after moving to `settings/base.py` | Templates, static, `.env`, or SQLite not found | Use three `.parent` calls |
| Forgetting to update `DJANGO_SETTINGS_MODULE` after the split | `ModuleNotFoundError: config.settings` or wrong settings in use | Update `manage.py`, `wsgi.py`, `asgi.py`, and tooling |
| `ALLOWED_HOSTS=a.com, b.com` with spaces when the library does not strip them | Host rejected with 400 | Use `a.com,b.com` and test it |
| Putting `https://` in `ALLOWED_HOSTS` | Host header never matches | Hosts only: `example.com` |
| Forgetting the scheme in `CSRF_TRUSTED_ORIGINS` | Django refuses to start or POSTs fail with 403 | `https://example.com` |
| Special characters in a `DATABASE_URL` password | Parsing errors or wrong credentials | URL-encode the password |
| Expecting `.env` changes to apply without a restart | Old value still used | Restart the server (the file is read at startup) |
| Real environment variable silently overriding `.env` | "My `.env` change does nothing" | Check `echo $VAR` in the shell (OS variables win) |
| Relying on a `.env` file inside a Docker image | Secrets baked into image layers | Inject at runtime, exclude `.env` in `.dockerignore` |
| `from .base import *` without noting overrides | Hard to track which setting is final | Keep per-environment files short, use `diffsettings` |
| Debug toolbar left in production `INSTALLED_APPS` | Extra attack surface and missing package error | Add it only in `dev.py` |
| Weak password hasher outside tests | Easily cracked password hashes | Only in `test.py` |
| `SECURE_SSL_REDIRECT=True` on a server not behind HTTPS | Infinite redirect loop | Enable only when HTTPS is actually served or proxied correctly |
| Setting `SECURE_PROXY_SSL_HEADER` without a trusted proxy | Clients can spoof HTTPS | Only if the proxy always overwrites the header |
| No `.env.example` | New developers cannot tell what to set | Commit a template with fake values |
| Printing settings in logs or error reports | Secrets leak into logs | Never log `settings` or environment dumps |

---

## 14. Practice Exercises

- Run `export SECRET_KEY=abc` (or the Windows equivalent) in your terminal, then run `python -c "import os; print(os.environ['SECRET_KEY'])"`. Open a new terminal and run it again to see that the variable is gone.
- Show the boolean trap: in a Python shell, run `bool("False")` and `bool("")`, then write the correct conversion with `== "True"` and with `env.bool`.
- Install `django-environ`, create `.env` and `.env.example`, add `.env` to `.gitignore`, and confirm with `git status` that it is not tracked.
- Move `SECRET_KEY`, `DEBUG`, and `ALLOWED_HOSTS` of your project into `.env` and read them with `env()`. Delete `SECRET_KEY` from `.env` and read the error message.
- Generate a fresh secret key with the one-liner and put it in `.env`. Confirm you are logged out of the admin because sessions are signed with the old key.
- Set `DATABASE_URL` to a SQLite path, then (optionally) to a local PostgreSQL URL, and run `python manage.py showmigrations` to see which database is used.
- Convert `config/settings.py` into `config/settings/base.py`, `dev.py`, `prod.py`, and `test.py`. Fix `BASE_DIR` and confirm templates and static files still load.
- Add `django-debug-toolbar` only in `dev.py` and verify it is absent when running with `--settings=config.settings.prod`.
- Run `python manage.py check --deploy --settings=config.settings.prod` with dummy environment values, list every warning, and fix at least three.
- Add the fail-fast guard from section 11 to `prod.py` and trigger it deliberately with `DEBUG=True`.
- Override a value from the shell: run `ALLOWED_HOSTS=example.com python manage.py diffsettings` and observe that the real environment variable beats the `.env` file.
- Repeat the setup with `python-decouple` and `dj-database-url` in a scratch project and compare it with `django-environ`.
- Write a `Dockerfile` and `docker-compose.yml` excerpt (on paper) that passes `DJANGO_SETTINGS_MODULE` and an `env_file`, and a `.dockerignore` that excludes `.env`.
- Practice a leak drill: pretend a key was pushed. Write the ordered list of steps you would take and why deleting the commit is not enough.

---

## 15. Resources

- Django docs, Settings topic guide: https://docs.djangoproject.com/en/5.2/topics/settings/
- Django docs, Deployment checklist: https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/
- Django docs, `SECRET_KEY` and `SECRET_KEY_FALLBACKS`: https://docs.djangoproject.com/en/5.2/ref/settings/#secret-key
- Django docs, Security settings (`SECURE_*`, cookies, HSTS): https://docs.djangoproject.com/en/5.2/topics/security/
- django-environ documentation: https://django-environ.readthedocs.io/
- python-decouple on PyPI: https://pypi.org/project/python-decouple/
- dj-database-url on PyPI: https://pypi.org/project/dj-database-url/
- The Twelve-Factor App, Config: https://12factor.net/config
- Python docs, `os.environ`: https://docs.python.org/3/library/os.html#os.environ
- gitleaks (secret scanning): https://github.com/gitleaks/gitleaks

---

## Summary

> [!success] Key takeaways
> - Keep **code** in Git and **configuration** in the environment. Secrets and environment-specific values must never be hard-coded in committed files.
> - Environment variables are always **strings**. Convert deliberately: `bool("False")` is `True`, so use `env.bool()` or `cast=bool`.
> - A `.env` file is a development convenience. Commit `.env.example`, ignore `.env`, and in production let the platform inject real variables, which take priority over the file.
> - `django-environ` reads `.env`, converts types (`bool`, `int`, `list`), and parses `DATABASE_URL`, `CACHE_URL`, and email URLs. `python-decouple` is the lighter alternative (add `dj-database-url` for database URLs).
> - Give secrets **no default** so a missing value fails at startup, and make safe values (`DEBUG = False`) the default.
> - Split settings into `base.py` (shared, reads env vars), `dev.py` (debug, console email, debug toolbar), `prod.py` (HTTPS, secure cookies, required hosts), and `test.py` (fast hashers, in-memory DB). Remember the extra `.parent` in `BASE_DIR`.
> - Select the module with `DJANGO_SETTINGS_MODULE`: `dev` by default in `manage.py`, `prod` for `wsgi.py` and `asgi.py`, overridable by the environment or `--settings`.
> - Use a different `SECRET_KEY` for each environment, rotate with `SECRET_KEY_FALLBACKS`, and treat any leaked secret as compromised: rotate first, clean history second.
> - Validate with `check`, `check --deploy`, and `diffsettings`, and add fail-fast guards in production settings.
> - Avoid `local_settings.py` hacks, copied settings files, and secrets baked into Docker images.

---