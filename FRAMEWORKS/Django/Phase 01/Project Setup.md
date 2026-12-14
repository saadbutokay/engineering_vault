> [!abstract] Goal
> Go from an empty folder to a running Django project with a clean, repeatable setup: an isolated virtual environment, a project created with `django-admin startproject`, an app created with `startapp`, and a first page served in the browser. Understand every file that gets generated, so nothing in your project is a mystery.

Use [[Django Project Structure Cheatsheet|this]] : Django Project Structure Cheatsheet.

---
## 1. Prerequisites

| Requirement | Check with | Notes |
|---|---|---|
| Python 3.12 or newer | `python --version` (Windows: `py --version`) | Django 5.2 supports Python 3.10 to 3.13 |
| `pip` | `python -m pip --version` | Ships with Python |
| Git | `git --version` | For version control |
| A code editor | | VS Code or PyCharm |
| A terminal | | PowerShell, Terminal, or any shell |

> [!note] Which Django version?
> **Django 5.2** is an LTS (long-term support) release, receiving security fixes for years. LTS versions are the safest choice for learning and for production projects. Newer feature releases appear roughly every eight months. Check the supported Python versions for the release you install in the official "What Python version can I use with Django?" FAQ.

On Linux you may need extra packages for `venv`:

```bash
sudo apt install python3-venv python3-pip     # Debian / Ubuntu
```

---

## 2. Why a Virtual Environment

A **virtual environment** is an isolated folder containing its own Python interpreter link and its own installed packages.

| Without a venv | With a venv |
|---|---|
| Every project shares one global set of packages | Each project has its own packages |
| Project A needs Django 4.2, Project B needs 5.2: conflict | Each project pins its own version |
| `pip install` can break system tools (especially on Linux and macOS) | Global Python stays untouched |
| "It works on my machine" | Dependencies are reproducible from a file |

```mermaid
flowchart LR
    G[Global Python] --- N[Never install project packages here]
    P1[Project A<br/>.venv: Django 4.2] --> G
    P2[Project B<br/>.venv: Django 5.2] --> G
```

> [!important] Rule
> One project, one virtual environment. Never `pip install django` globally.

---

## 3. Step-by-Step: Create the Environment

### 3.1 Create the project folder

```bash
mkdir bookshelf
cd bookshelf
```

### 3.2 Create the virtual environment

```bash
python -m venv .venv          # macOS / Linux (use python3 if python is not found)
py -m venv .venv              # Windows
```

This creates a `.venv/` folder. The name `.venv` is a widely used convention, and editors detect it automatically.

### 3.3 Activate it

| OS / Shell | Command |
|---|---|
| macOS / Linux (bash, zsh) | `source .venv/bin/activate` |
| Windows PowerShell | `.venv\Scripts\Activate.ps1` |
| Windows cmd | `.venv\Scripts\activate.bat` |
| fish | `source .venv/bin/activate.fish` |

When active, your prompt shows `(.venv)`:

```
(.venv) $ 
```

Verify that you are using the venv's Python:

```bash
which python            # macOS / Linux: .../bookshelf/.venv/bin/python
where python            # Windows: ...\bookshelf\.venv\Scripts\python.exe
python -c "import sys; print(sys.prefix)"
```

> [!warning] PowerShell: "running scripts is disabled on this system"
> Run this once, then activate again:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```

Deactivate any time with:

```bash
deactivate
```

> [!tip] Activation is per terminal
> Every new terminal window needs `activate` again. If you see `ModuleNotFoundError: No module named 'django'` or `django-admin: command not found`, the most likely cause is that the environment is not active. In VS Code, also select the interpreter (`Ctrl/Cmd + Shift + P`, then **Python: Select Interpreter**, choose the one in `.venv`) so the editor and its integrated terminal use it.

### 3.4 Install Django

```bash
python -m pip install --upgrade pip
python -m pip install "Django>=5.2,<5.3"      # stay on the 5.2 LTS line
```

Or simply `python -m pip install django` for the latest release.

Verify:

```bash
python -m django --version
pip list
```

`pip list` shows Django plus its small dependencies (`asgiref`, `sqlparse`, and `tzdata` on Windows).

### 3.5 Record dependencies

```bash
pip freeze > requirements.txt
```

A teammate (or your server) recreates the same environment with:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

| Approach | When to use it |
|---|---|
| `pip freeze > requirements.txt` | Simple, fine for learning and small projects |
| Separate `requirements/base.txt`, `dev.txt`, `prod.txt` | Common in real projects (dev tools are not deployed) |
| `pip-tools` (`pip-compile`) | Pinned, reproducible dependency files from a short list |
| **`uv`** | A very fast modern tool that replaces `pip` and `venv` |
| Poetry, PDM | Full project and dependency managers |

Quick look at `uv` (optional):

```bash
pip install uv
uv venv                      # create .venv
uv pip install django        # install into it
# or the project workflow:
uv init
uv add django
uv run python manage.py runserver
```

Everything in the rest of this note works the same with any of these tools. Learn plain `venv` and `pip` first.

---

## 4. Create the Project: `django-admin startproject`

### 4.1 The command

```bash
django-admin startproject config .
```

| Part | Meaning |
|---|---|
| `django-admin` | Django's command-line utility (installed with Django) |
| `startproject` | The subcommand that generates a project skeleton |
| `config` | The name of the **inner project package** (holds settings and URLs) |
| `.` | Create it in the **current folder** instead of making a new nested one |

> [!important] Do not forget the dot
> Without it, `django-admin startproject config` creates `config/` containing another `config/` folder, which is confusing:
> ```
> bookshelf/
> └── config/            <- outer folder
>     ├── manage.py
>     └── config/        <- inner package
> ```
> With the dot, `manage.py` sits next to the `config/` package, at the root of your repository.

### 4.2 Naming the project package

Many tutorials use `mysite` or the project name. Using **`config`** (or `core`, `project`) for the settings package is a popular convention because the name stays the same across all your projects and does not get confused with your apps.

Rules for the name:
- It must be a **valid Python identifier**: letters, digits, underscores, not starting with a digit. No hyphens or spaces.
- It must **not clash** with a Python or Django module. Do not name it `django`, `test`, `site`, `json`, or `logging`.

### 4.3 What was generated

```
bookshelf/
├── .venv/                 (your virtual environment, not part of Django)
├── manage.py
├── requirements.txt       (you created this)
└── config/
    ├── __init__.py
    ├── asgi.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

| File | Purpose |
|---|---|
| `manage.py` | The command-line entry point for **this** project. You run everything through it. |
| `config/__init__.py` | Empty file marking the folder as a Python package |
| `config/settings.py` | All configuration: apps, middleware, database, templates, static files, security |
| `config/urls.py` | The **root URL configuration**, where routing starts |
| `config/wsgi.py` | Entry point for synchronous production servers (Gunicorn, uWSGI) |
| `config/asgi.py` | Entry point for async-capable servers (Uvicorn, Daphne) and WebSockets |

### 4.4 `manage.py` vs `django-admin`

| | `django-admin` | `manage.py` |
|---|---|---|
| Scope | General, works anywhere | Specific to **your project** |
| Settings | You must set `DJANGO_SETTINGS_MODULE` yourself | Sets it automatically |
| Use for | `startproject` (before a project exists) | Everything else |

```python
# manage.py (simplified)
import os
import sys

def main():
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
    from django.core.management import execute_from_command_line
    execute_from_command_line(sys.argv)

if __name__ == "__main__":
    main()
```

The key line is `DJANGO_SETTINGS_MODULE`, which tells Django which settings file to load. When you split settings into dev and prod later, this is what you change.

> [!note] Run `manage.py` from its own folder
> `python manage.py ...` only works in the directory that contains `manage.py`. Running it from elsewhere gives `can't open file 'manage.py'`.

### 4.5 `wsgi.py` and `asgi.py`

```python
# config/wsgi.py (simplified)
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
application = get_wsgi_application()
```

They expose a module-level object called `application`, which the production server imports and calls for each request. You rarely edit these files, but you will point Gunicorn or Uvicorn at them: `gunicorn config.wsgi` or `uvicorn config.asgi:application`.

---

## 5. A First Look at `settings.py`

Open `config/settings.py`. The next notes in this phase cover it in depth. For now, know what each section is for.

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = "django-insecure-..."          # signs sessions, tokens, cookies
DEBUG = True                                # detailed error pages (never True in production)
ALLOWED_HOSTS = []                          # hosts this site may serve

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]

MIDDLEWARE = [ ... ]                        # the middleware onion

ROOT_URLCONF = "config.urls"                # where URL routing starts

TEMPLATES = [ ... ]                         # template engine configuration

WSGI_APPLICATION = "config.wsgi.application"

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}

AUTH_PASSWORD_VALIDATORS = [ ... ]

LANGUAGE_CODE = "en-us"
TIME_ZONE = "UTC"
USE_I18N = True
USE_TZ = True

STATIC_URL = "static/"

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

| Setting | What it does |
|---|---|
| `BASE_DIR` | Absolute path to the project root. Build other paths from it. |
| `SECRET_KEY` | Cryptographic signing key. **Must stay secret** in production. |
| `DEBUG` | `True` shows detailed errors and serves static files in dev. Must be `False` in production. |
| `ALLOWED_HOSTS` | List of host names Django will serve when `DEBUG=False` |
| `INSTALLED_APPS` | Every app Django should load. **Your apps must be listed here.** |
| `MIDDLEWARE` | Request and response processing layers |
| `ROOT_URLCONF` | Dotted path to the root `urls.py` |
| `TEMPLATES` | Where Django finds templates and which context processors run |
| `DATABASES` | Database connection(s). SQLite by default. |
| `USE_TZ` | Store datetimes as timezone-aware UTC. Keep this `True`. |
| `STATIC_URL` | URL prefix for static files |
| `DEFAULT_AUTO_FIELD` | Type of auto-created primary keys (`BigAutoField` = 64-bit integer `id`) |

> [!danger] Do not commit your real SECRET_KEY or run with DEBUG=True in production
> The generated key is fine for local learning. Before you deploy, load secrets from environment variables (covered later in this phase with `django-environ` or `python-decouple`).

---

## 6. Run the Server and Apply Initial Migrations

### 6.1 First run

```bash
python manage.py runserver
```

Typical output:

```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migration(s). Your project may not work properly until you
apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

Django version 5.2, using settings 'config.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK (or CONTROL-C on macOS and Linux).
```

Open <http://127.0.0.1:8000/>. You will see Django's welcome page with a rocket, which confirms the installation works.

| Detail | Explanation                                                         |
| -------------------- | ------------------------------------------------------------------- |
| `StatReloader` | The dev server restarts automatically when you edit Python files    |
| System checks | Django validates your settings and models on startup                |
| Unapplied migrations | The built-in apps (auth, admin, sessions) need their tables created |
| `127.0.0.1:8000` | Localhost, port 8000                                                |

Stop the server with `Ctrl + C`.

### 6.2 Server options

```bash
python manage.py runserver 8080               # different port
python manage.py runserver 0.0.0.0:8000       # reachable from your network (add host to ALLOWED_HOSTS)
python manage.py runserver --noreload         # disable auto-reload
```

> [!warning] `runserver` is for development only
> It is not secure or efficient enough for production. Production uses Gunicorn or Uvicorn behind Nginx.

### 6.3 Apply the built-in migrations

```bash
python manage.py migrate
```

This creates `db.sqlite3` and the tables for Django's built-in apps (users, groups, permissions, sessions, admin log, content types). Run `runserver` again and the warning disappears.

```bash
python manage.py showmigrations     # list migrations and which are applied
```

> [!important] Custom user model: decide before your first real migrate
> Django lets you replace the built-in `User` model with your own, but **only cleanly before the first `migrate`** of a project. In a throwaway learning project the default is fine. In any real project, create a custom user model first (covered in Phase 04). Switching later is painful.

### 6.4 Create an admin user

```bash
python manage.py createsuperuser
```

Enter a username, email (optional), and password. Run the server and visit <http://127.0.0.1:8000/admin/> to log into Django's built-in admin site.

---

## 7. Create an App: `startapp`

### 7.1 Project vs app

| | Project | App |
|---|---|---|
| What | The whole website: configuration and wiring | One focused piece of functionality |
| Created by | `startproject` (once) | `startapp` (many times) |
| Contains | `settings.py`, root `urls.py`, `wsgi.py`, `asgi.py` | `models.py`, `views.py`, `admin.py`, migrations, templates |
| Example | `bookshelf` | `blog`, `accounts`, `catalog`, `payments`, `api` |

A project is a collection of apps plus configuration. An app is a Python package that does one job and could in principle be reused in other projects. The next note covers how to decide where code belongs.

### 7.2 The command

```bash
python manage.py startapp blog
```

Result:

```
bookshelf/
├── manage.py
├── config/
│   └── ...
└── blog/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── migrations/
    │   └── __init__.py
    ├── models.py
    ├── tests.py
    └── views.py
```

| File | Purpose |
|---|---|
| `__init__.py` | Marks the folder as a Python package |
| `admin.py` | Register models with the Django admin site |
| `apps.py` | The app's configuration class (`BlogConfig`) |
| `migrations/` | Auto-generated database change history for this app's models |
| `models.py` | Database models (tables as Python classes) |
| `tests.py` | Tests (you will later replace this with a `tests/` package or `pytest` files) |
| `views.py` | Request handlers (functions or classes that return responses) |

Files you will add yourself soon:

| File / folder | Purpose |
|---|---|
| `urls.py` | The app's own URL patterns (Django does **not** create it) |
| `forms.py` | Form classes |
| `templates/blog/` | HTML templates for this app |
| `static/blog/` | CSS, JS, images for this app |
| `templatetags/` | Custom template tags and filters |
| `management/commands/` | Custom `manage.py` commands |
| `signals.py`, `services.py`, `selectors.py` | Optional organization of logic |

### 7.3 App naming rules

- Short, lowercase, a valid Python identifier (`blog`, `accounts`, `order_items` is acceptable but keep it simple)
- Usually a **plural noun or a domain word** (`products`, `payments`)
- Must not clash with an installed package (do not name an app `django`, `test`, or `json`)
- Choose carefully: renaming an app later means touching migrations and database table names

### 7.4 The app config

```python
# blog/apps.py
from django.apps import AppConfig

class BlogConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "blog"
```

`name` is the full Python path to the app. If you put apps in a subpackage (for example `apps/blog/`), it would be `"apps.blog"`.

### 7.5 Register the app (do not skip)

An app that is not in `INSTALLED_APPS` is invisible to Django: its models get no tables, its templates are not found, and its admin registrations are ignored.

```python
# config/settings.py
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",

    # Local apps
    "blog",                       # simple form
    # "blog.apps.BlogConfig",     # explicit config class (equivalent)
]
```

Both forms work. The short form (`"blog"`) is the modern convention and Django finds `BlogConfig` automatically.

---

## 8. Your First Page: View, URL, and Include

### 8.1 Write a view

```python
# blog/views.py
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello from the blog app!")
```

### 8.2 Create the app's URL file

```python
# blog/urls.py   (you create this file)
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
]
```

### 8.3 Include it in the root URL configuration

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("blog.urls")),        # everything else goes to the blog app
]
```

Visit <http://127.0.0.1:8000/> and you should see the message.

```mermaid
flowchart LR
    B[Browser: GET /] --> R[config/urls.py<br/>ROOT_URLCONF]
    R -->|"include('blog.urls')"| A[blog/urls.py]
    A -->|"path('', views.home)"| V[blog/views.py: home]
    V --> Resp[HttpResponse]
    Resp --> B
```

### 8.4 Mount the app under a prefix

```python
path("blog/", include("blog.urls")),
```

Now the page lives at `/blog/`. The app's own `urls.py` stays unchanged, which is the main benefit of `include()`: an app does not need to know where it is mounted.

### 8.5 Add a second page with a URL parameter

```python
# blog/views.py
def greet(request, name):
    return HttpResponse(f"Hello, {name}!")

# blog/urls.py
urlpatterns = [
    path("", views.home, name="home"),
    path("hello/<str:name>/", views.greet, name="greet"),
]
```

Visit `/hello/Ali/`. URL routing is covered fully in a later note in this phase.

---

## 9. Essential `manage.py` Commands

```bash
python manage.py                      # list all available commands
python manage.py help runserver       # help for one command
```

| Command | Purpose |
|---|---|
| `runserver` | Start the development server |
| `startapp <name>` | Create a new app |
| `makemigrations` | Generate migration files from model changes |
| `migrate` | Apply migrations to the database |
| `showmigrations` | List migrations and their state |
| `sqlmigrate <app> <number>` | Show the SQL for a migration |
| `createsuperuser` | Create an admin account |
| `changepassword <user>` | Reset a user's password |
| `shell` | Python shell with Django loaded (ORM experiments) |
| `dbshell` | Open the database's own SQL shell |
| `check` | Validate the project (`check --deploy` for production readiness) |
| `test` | Run tests |
| `collectstatic` | Gather static files for production |
| `diffsettings` | Show how your settings differ from Django's defaults |
| `inspectdb` | Generate models from an existing database |
| `dumpdata` / `loaddata` | Export and import data as fixtures |
| `clearsessions` | Delete expired sessions |

Typical daily workflow:

```mermaid
flowchart LR
    A[Edit models.py] --> B[makemigrations]
    B --> C[migrate]
    C --> D[runserver and test in browser]
    D --> A
```

---

## 10. Version Control Setup

Initialize Git and add a `.gitignore` **before** your first commit so you never commit secrets or junk.

```bash
git init
```

`.gitignore`:

```gitignore
# Virtual environment
.venv/
venv/
env/

# Python
__pycache__/
*.py[cod]
*.egg-info/

# Django
db.sqlite3
db.sqlite3-journal
*.log
media/
staticfiles/

# Secrets and local configuration
.env
.env.*
!.env.example

# Editors and OS
.vscode/
.idea/
.DS_Store
Thumbs.db

# Testing and tooling
.coverage
htmlcov/
.pytest_cache/
.mypy_cache/
.ruff_cache/
```

```bash
git add .
git commit -m "Initial Django project with blog app"
```

| Commit | Do not commit |
|---|---|
| `manage.py`, `config/`, apps, `requirements.txt`, `.gitignore`, `README.md`, migrations | `.venv/`, `db.sqlite3`, `.env`, `media/`, `staticfiles/`, `__pycache__/` |

> [!important] Do commit your migrations
> Migration files are part of your code. They describe how to build the database schema, and your teammates and production servers need them. Never add `migrations/` to `.gitignore`.

> [!tip] Add a README
> Document how to set the project up: create the venv, install requirements, run `migrate`, run the server. If you cannot rebuild your project from the README on a fresh machine, the setup is not reproducible.

---

## 11. Recommended Layout for Your Learning Projects

```
bookshelf/                 <- repository root
├── .git/
├── .gitignore
├── .venv/                 (ignored)
├── README.md
├── requirements.txt
├── manage.py
├── config/                <- project package (settings, urls, wsgi, asgi)
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── blog/                  <- an app
│   ├── migrations/
│   ├── templates/blog/
│   ├── static/blog/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── tests.py
├── templates/             <- project-wide templates (base.html)
└── static/                <- project-wide static files
```

Later notes expand this into larger layouts (an `apps/` folder, split settings, and so on). Start simple.

---

## 12. The Whole Setup in One Go

```bash
mkdir bookshelf && cd bookshelf
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "Django>=5.2,<5.3"
django-admin startproject config .
python manage.py startapp blog
# add "blog" to INSTALLED_APPS, create blog/urls.py, include it in config/urls.py
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
pip freeze > requirements.txt
git init
```

---

## 13. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `django-admin: command not found` | venv not active, or Django not installed | Activate the venv, run `pip install django` |
| `ModuleNotFoundError: No module named 'django'` | Wrong Python interpreter | Activate `.venv`, select it in your editor |
| `can't open file 'manage.py'` | Wrong directory | `cd` to the folder containing `manage.py` |
| `CommandError: ... is not a valid project name` | Name has hyphens, starts with a digit, or clashes with a module | Pick a valid identifier |
| `CommandError: 'config' conflicts with the name of an existing Python module` | Name clash | Choose another name |
| Welcome page does not appear, 404 at `/` | You added a URL pattern and removed the default page, or no route for `""` | Add `path("", ...)` or visit a defined URL |
| `ModuleNotFoundError: No module named 'blog'` in `urls.py` | Typo, or app folder is not at the project root | Check the folder name and `manage.py` location |
| Model has no table | App not in `INSTALLED_APPS`, or migrations not run | Register the app, then `makemigrations` and `migrate` |
| `Error: That port is already in use` | Another server is running | Stop it, or use another port: `runserver 8001` |
| `DisallowedHost` / 400 error | Host not in `ALLOWED_HOSTS` | Add it (needed when `DEBUG=False`, or using a custom host) |
| `TemplateDoesNotExist` | App not installed or template in the wrong folder | See the templates note later in this phase |
| PowerShell blocks activation | Execution policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Changes to code are not reflected | Server stopped, or error during reload | Check the terminal for a traceback |
| Python version too old for Django | Using an outdated interpreter | Install Python 3.12+ and recreate the venv |

---

## 14. Common Mistakes

- Installing Django globally instead of in a virtual environment
- Forgetting to activate the venv in a new terminal
- Running `startproject` without the trailing `.` and ending up with nested folders
- Naming the project or an app after a Python module (`test`, `django`, `json`)
- Creating an app but forgetting to add it to `INSTALLED_APPS`
- Forgetting to create `urls.py` in the app and then forgetting `include()`
- Committing `.venv`, `db.sqlite3`, or secrets to Git
- Ignoring `migrations/` in `.gitignore`
- Not saving dependencies to `requirements.txt`
- Running `manage.py` from the wrong directory
- Using `runserver` in production
- Leaving `DEBUG = True` and the default `SECRET_KEY` in a deployed site
- Running the first `migrate` on a real project before deciding on a custom user model
- Putting all code into one giant app, or creating a new app for every tiny feature
- Editing files inside `.venv` or the installed Django package instead of your own code

---

## 15. Practice Exercises

### A. Environment

- Create a folder, a venv, activate it, and confirm with `which python` or `where python` that it points inside `.venv`.
- Install Django, run `python -m django --version`, and run `pip list`.
- Create a second venv in another folder and install a different Django version. Confirm that the two do not interfere. Switch between them by activating each.
- Run `pip freeze > requirements.txt`, delete the `.venv`, recreate it, and reinstall from the file.
- Deactivate the venv and try `django-admin --version`. Observe the error, then reactivate.

### B. Project and app

- Run `django-admin startproject config .` and inspect every generated file. Read `manage.py`, `wsgi.py`, `asgi.py`, and `settings.py` from top to bottom.
- Run `startproject` **without** the dot in a scratch folder to see the nested structure, then delete it.
- Run `python manage.py runserver`, open the welcome page, then run `migrate` and see the warning disappear.
- Create a superuser and log into `/admin/`. Look at the Users and Groups sections.
- Create an app called `blog`, register it, and build the "Hello" page with `views.py`, `blog/urls.py`, and `include()`.
- Mount the app at `/blog/` and then at `/`. Confirm the URL changes without editing `blog/urls.py`.
- Add a `/hello/<name>/` route and a view that uses the name.
- Create a second app called `pages` with an `/about/` route. Include both apps in the root `urls.py`.

### C. Explore

- Run `python manage.py` with no arguments and read the command list. Run `help migrate`.
- Run `python manage.py check`, then break something (a typo in `INSTALLED_APPS`) and run `check` again.
- Run `python manage.py diffsettings` and see what differs from the defaults.
- Open `db.sqlite3` with a GUI such as DB Browser for SQLite and list the tables created by `migrate`.
- Run `python manage.py shell` and try `from django.conf import settings; print(settings.BASE_DIR)`.
- Inspect the request to `/`, and match it against the `runserver` log line.
- Run `python manage.py runserver 0.0.0.0:8000` and open the site from your phone using your computer's LAN IP (add the IP to `ALLOWED_HOSTS`).

### D. Version control

- Run `git init`, write a `.gitignore`, and check with `git status` that `.venv` and `db.sqlite3` are not listed.
- Make an initial commit, then a second commit after adding a view.
- Create a `README.md` with setup instructions and test them by cloning the repository into a new folder and following your own steps.

---

## 16. Resources

- [Django docs: Quick install guide](https://docs.djangoproject.com/en/5.2/intro/install/)
- [Django docs: Writing your first Django app, Part 1](https://docs.djangoproject.com/en/5.2/intro/tutorial01/)
- [Django docs: django-admin and manage.py](https://docs.djangoproject.com/en/5.2/ref/django-admin/)
- [Django docs: Applications](https://docs.djangoproject.com/en/5.2/ref/applications/)
- [Django docs: Settings reference](https://docs.djangoproject.com/en/5.2/ref/settings/)
- [Python docs: `venv`](https://docs.python.org/3/library/venv.html)
- [uv documentation](https://docs.astral.sh/uv/)
- [gitignore.io](https://www.toptal.com/developers/gitignore): generate `.gitignore` files
- Book: *Two Scoops of Django*, chapters on project layout and settings

---

## Summary

> [!success] Key takeaways
> 1. Always work inside a **virtual environment** (`python -m venv .venv`), activate it in every terminal, and record dependencies in `requirements.txt`.
> 2. `django-admin startproject config .` creates the **project**: `manage.py` plus a package with `settings.py`, `urls.py`, `wsgi.py`, and `asgi.py`. The trailing dot avoids a nested folder.
> 3. `manage.py` is your project-specific command runner. It sets `DJANGO_SETTINGS_MODULE` for you. Run it from the folder where it lives.
> 4. `python manage.py runserver` starts the **development-only** server, and `migrate` creates the tables for Django's built-in apps. Decide on a custom user model **before** the first migrate in a real project.
> 5. `python manage.py startapp blog` creates an **app**: a focused package with models, views, admin, and migrations. An app is **inactive until added to `INSTALLED_APPS`**.
> 6. A page needs three links in the chain: a **view**, a **URL pattern** in the app's `urls.py`, and an `include()` in the root `urls.py`.
> 7. A project is configuration plus a collection of apps. Apps should each do one job.
> 8. Initialize **Git** with a proper `.gitignore` early. Commit migrations, never commit `.venv`, `db.sqlite3`, secrets, or `.env` files.
> 9. Most setup errors come from an inactive venv, the wrong directory, an unregistered app, or a missing `include()`.

---