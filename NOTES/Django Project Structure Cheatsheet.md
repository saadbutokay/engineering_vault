# `venv`, `uv`, `Poetry` (macOS)
Legend: **1** = yes / do this, **0** = no / avoid this.

|                         | **venv + pip**        | **uv**           | **poetry**       |
| ----------------------- | --------------------- | ---------------- | ---------------- |
| Lockfile                | 0 (`pip freeze`)      | 1 `uv.lock`      | 1 `poetry.lock`  |
| Manages Python versions | 0                     | 1                | 0                |
| Speed                   | slow                  | very fast        | medium           |
| Needs install           | 0 (ships with Python) | 1                | 1                |
| Config                  | `requirements.txt`    | `pyproject.toml` | `pyproject.toml` |
### The command prefix
Every `python manage.py ...` command below is written bare. Add the prefix for your tool:

|Tool|Prefix|Example|
|---|---|---|
|venv|none (after `source .venv/bin/activate`)|`python manage.py runserver`|
|uv|`uv run`|`uv run python manage.py runserver`|
|Poetry|`poetry run`|`poetry run python manage.py runserver`|

---
## 1. Setup
pick one block.

### A. venv + pip
```bash
mkdir mysite && cd mysite
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install django
django-admin startproject config .          # trailing dot matters
python manage.py startapp blog
pip freeze > requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver                  # http://127.0.0.1:8000
```

### B. uv
```bash
mkdir mysite && cd mysite
uv init --bare                              # pyproject.toml only
uv python pin 3.12                          # optional
uv add django
uv run django-admin startproject config .
uv run python manage.py startapp blog
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

### C. Poetry
```bash
mkdir mysite && cd mysite
poetry config virtualenvs.in-project true   # one-time, puts .venv in the project
poetry init --no-interaction
poetry env use 3.12                         # optional
poetry add django
poetry run django-admin startproject config .
poetry run python manage.py startapp blog
poetry run python manage.py migrate
poetry run python manage.py createsuperuser
poetry run python manage.py runserver
```

A Django project is an app, not a library, so tell Poetry not to package it. Add this to `pyproject.toml`:
```toml
[tool.poetry]
package-mode = false
```
Add `.venv/` to `.gitignore`. Decide on a custom user model before the first `migrate` (see section 10).

### Resulting layout
```
mysite/
  manage.py
  pyproject.toml / requirements.txt
  uv.lock / poetry.lock
  .env                  # secrets (not committed)
  config/               # project package
    settings.py  urls.py  asgi.py  wsgi.py
  blog/                 # an app
    models.py  views.py  admin.py  tests.py  migrations/
    urls.py             # create this
    forms.py            # create this
    templates/blog/     # create this
    static/blog/        # create this
  templates/            # project-wide templates
    base.html
  static/               # project-wide static files
```

---
## 2. Dependency commands side by side

|Task|venv + pip|uv|Poetry|
|---|---|---|---|
|Create env|`python3 -m venv .venv`|`uv venv` (automatic with `uv add`)|`poetry install` (automatic)|
|Activate|`source .venv/bin/activate`|not needed (`uv run`)|not needed (`poetry run`)|
|Add package|`pip install X`|`uv add X`|`poetry add X`|
|Add dev package|`pip install X` (use `requirements-dev.txt`)|`uv add --dev X`|`poetry add --group dev X`|
|Remove package|`pip uninstall X`|`uv remove X`|`poetry remove X`|
|Install from lock|`pip install -r requirements.txt`|`uv sync`|`poetry install`|
|Save/lock|`pip freeze > requirements.txt`|automatic (`uv lock`)|automatic (`poetry lock`)|
|Upgrade all|`pip install -U -r requirements.txt`|`uv lock --upgrade && uv sync`|`poetry update`|
|Upgrade one|`pip install -U X`|`uv lock --upgrade-package X`|`poetry update X`|
|Show tree|`pip list` / `pipdeptree`|`uv tree`|`poetry show --tree`|
|Run command|`python ...`|`uv run python ...`|`poetry run python ...`|
|Shell|`source .venv/bin/activate`|`source .venv/bin/activate`|`eval $(poetry env activate)` (Poetry 2)|
|Production install|`pip install -r requirements.txt`|`uv sync --frozen --no-dev`|`poetry install --only main`|
|Export requirements|n/a|`uv export --no-dev -o requirements.txt`|`poetry export -o requirements.txt` (needs plugin)|
|Python version|`python3.12 -m venv .venv`|`uv python install 3.12`|`poetry env use 3.12`|

**`venv` tip:** keep two files, `requirements.txt` (runtime) and `requirements-dev.txt` (starts with `-r requirements.txt`, then pytest, ruff, etc.). Pin exact versions with `pip freeze`, or use `pip-tools` (`pip-compile`) for a real lock.

---
## 3. `manage.py` commands
```bash
python manage.py runserver 0.0.0.0:8000
python manage.py startapp <name>
python manage.py makemigrations [app]
python manage.py migrate
python manage.py showmigrations
python manage.py sqlmigrate blog 0001        # show SQL
python manage.py migrate blog 0001           # roll back to a migration
python manage.py createsuperuser
python manage.py changepassword <user>
python manage.py shell                       # django-extensions gives shell_plus
python manage.py dbshell
python manage.py check
python manage.py check --deploy              # production checklist
python manage.py test
python manage.py test blog.tests.TestX.test_y
python manage.py collectstatic
python manage.py dumpdata blog > data.json
python manage.py loaddata data.json
python manage.py flush                       # wipe all data
```

---
## 4. `settings.py` essentials
```python
from pathlib import Path
import os

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ["SECRET_KEY"]
DEBUG = os.environ.get("DEBUG", "0") == "1"
ALLOWED_HOSTS = os.environ.get("ALLOWED_HOSTS", "localhost,127.0.0.1").split(",")

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # local
    "blog",
]

TEMPLATES = [{
    "BACKEND": "django.template.backends.django.DjangoTemplates",
    "DIRS": [BASE_DIR / "templates"],
    "APP_DIRS": True,
    "OPTIONS": {"context_processors": [
        "django.template.context_processors.request",
        "django.contrib.auth.context_processors.auth",
        "django.contrib.messages.context_processors.messages",
    ]},
}]

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}

LANGUAGE_CODE = "en-us"
TIME_ZONE = "UTC"
USE_TZ = True

STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"         # collectstatic target

MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"                # user uploads

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"

LOGIN_URL = "login"
LOGIN_REDIRECT_URL = "home"
LOGOUT_REDIRECT_URL = "home"
```

### Generate a secret key
```bash
python -c "from django.core.management.utils import get_random_secret_key as g; print(g())"
```

### `.env` loading
Install `django-environ` (see section 15 for per-tool commands).
```python
import environ
env = environ.Env(DEBUG=(bool, False))
environ.Env.read_env(BASE_DIR / ".env")
SECRET_KEY = env("SECRET_KEY")
DEBUG = env("DEBUG")
DATABASES = {"default": env.db("DATABASE_URL", default="sqlite:///db.sqlite3")}
```

```
# .env
SECRET_KEY=change-me
DEBUG=1
DATABASE_URL=postgres://user:pass@localhost:5432/mydb
```

---
## 5. Models
```python
# blog/models.py
from django.conf import settings
from django.db import models
from django.urls import reverse


class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)

    class Meta:
        verbose_name_plural = "categories"
        ordering = ["name"]

    def __str__(self):
        return self.name


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        PUBLISHED = "pub", "Published"

    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    body = models.TextField(blank=True)
    status = models.CharField(max_length=5, choices=Status, default=Status.DRAFT)
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="posts")
    categories = models.ManyToManyField(Category, blank=True, related_name="posts")
    image = models.ImageField(upload_to="posts/", blank=True)   # needs Pillow
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created"]

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        return reverse("post_detail", kwargs={"slug": self.slug})
```

After any model change:
```bash
python manage.py makemigrations
python manage.py migrate
```

### Common fields
```python
CharField(max_length=...)   TextField()        SlugField()
IntegerField()              BigIntegerField()  FloatField()
DecimalField(max_digits=8, decimal_places=2)
BooleanField(default=False)
DateField()  DateTimeField()  TimeField()
EmailField()  URLField()  UUIDField(default=uuid.uuid4, editable=False)
FileField(upload_to="")  ImageField(upload_to="")
JSONField()
ForeignKey(Other, on_delete=models.CASCADE)
OneToOneField(Other, on_delete=models.CASCADE)
ManyToManyField(Other)
```

### Field options
```python
null=True          # DB allows NULL
blank=True         # forms allow empty
default=...        unique=True        db_index=True
choices=...        help_text="..."    verbose_name="..."
editable=False     validators=[...]
```

Rule of thumb: text fields use `blank=True` only. Non-text fields that may be empty use both `null=True` and `blank=True`.

`on_delete`: `CASCADE`, `PROTECT`, `SET_NULL` (needs `null=True`), `SET_DEFAULT`, `SET(...)`, `DO_NOTHING`.

---
## 6. ORM queries
```python
from blog.models import Post

# Create
p = Post.objects.create(title="Hi", slug="hi", author=user)
Post.objects.bulk_create([Post(...), Post(...)])

# Read
Post.objects.all()
Post.objects.get(pk=1)                 # DoesNotExist / MultipleObjectsReturned
Post.objects.filter(status="pub")
Post.objects.exclude(status="draft")
Post.objects.first();  Post.objects.last()
Post.objects.count();  Post.objects.exists()
Post.objects.order_by("-created", "title")
Post.objects.values("id", "title")
Post.objects.values_list("title", flat=True)
Post.objects.all()[:10]                      # LIMIT 10
Post.objects.get_or_create(slug="x", defaults={...})
Post.objects.update_or_create(slug="x", defaults={...})

# Update / delete
Post.objects.filter(status="draft").update(status="pub")
p.delete()

# Lookups
title__contains="x"   title__icontains="x"   title__startswith="x"
id__in=[1, 2]         created__gte=date      created__year=2025
author__username="ann"                       # across relations
body__isnull=True

# Q, F, aggregation
from django.db.models import Q, F, Count, Avg, Sum
Post.objects.filter(Q(title__icontains="a") | Q(body__icontains="a"))
Post.objects.filter(~Q(status="draft"))
Post.objects.update(views=F("views") + 1)
Post.objects.aggregate(total=Count("id"))
Category.objects.annotate(n=Count("posts")).filter(n__gt=1)

# Avoid N+1 queries
Post.objects.select_related("author")             # FK / one-to-one
Post.objects.prefetch_related("categories")       # M2M / reverse FK

# Related managers
user.posts.all()
post.categories.add(cat); post.categories.remove(cat); post.categories.set([...])

# Transactions
from django.db import transaction
with transaction.atomic():
    ...
```
QuerySets are lazy and cached.

---
## 7. Views and URLs

### Function-based views
```python
# blog/views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.http import JsonResponse
from .models import Post
from .forms import PostForm

def home(request):
    posts = Post.objects.filter(status="pub").select_related("author")
    return render(request, "blog/home.html", {"posts": posts})

def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug)
    return render(request, "blog/post_detail.html", {"post": post})

@login_required
def post_create(request):
    form = PostForm(request.POST or None, request.FILES or None)
    if request.method == "POST" and form.is_valid():
        post = form.save(commit=False)
        post.author = request.user
        post.save()
        form.save_m2m()                      # needed after commit=False
        return redirect(post)
    return render(request, "blog/post_form.html", {"form": form})
```

### Class-based views
```python
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin
from django.urls import reverse_lazy

class PostList(ListView):
    model = Post
    template_name = "blog/home.html"       # default: blog/post_list.html
    context_object_name = "posts"          # default: object_list
    paginate_by = 10
    queryset = Post.objects.filter(status="pub")

class PostDetail(DetailView):
    model = Post

class PostCreate(LoginRequiredMixin, CreateView):
    model = Post
    fields = ["title", "slug", "body"]
    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)

class PostDelete(LoginRequiredMixin, UserPassesTestMixin, DeleteView):
    model = Post
    success_url = reverse_lazy("home")
    def test_func(self):
        return self.get_object().author == self.request.user
```

### URLs
```python
# blog/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("", views.PostList.as_view(), name="home"),
    path("new/", views.PostCreate.as_view(), name="post_create"),
    path("<slug:slug>/", views.PostDetail.as_view(), name="post_detail"),
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path("admin/", admin.site.urls),
    path("accounts/", include("django.contrib.auth.urls")),
    path("", include("blog.urls")),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
Path converters: `<int:id>`, `<str:name>`, `<slug:slug>`, `<uuid:id>`, `<path:p>`.

Namespacing: set `app_name = "blog"` in `blog/urls.py`, then `reverse("blog:post_detail", kwargs={"slug": "x"})` or `{% url 'blog:post_detail' post.slug %}`.

---
## 8. Templates

### base.html
```django
{% load static %}
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{% block title %}My Site{% endblock %}</title>
  <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
  <nav>
    <a href="{% url 'home' %}">Home</a>
    {% if user.is_authenticated %}
      <form method="post" action="{% url 'logout' %}">{% csrf_token %}<button>Log out</button></form>
    {% else %}
      <a href="{% url 'login' %}">Log in</a>
    {% endif %}
  </nav>

  {% for message in messages %}<p class="{{ message.tags }}">{{ message }}</p>{% endfor %}

  {% block content %}{% endblock %}
</body>
</html>
```

### Child template
```django
{% extends "base.html" %}
{% block title %}Posts{% endblock %}
{% block content %}
  {% for post in posts %}
    <h2><a href="{{ post.get_absolute_url }}">{{ post.title }}</a></h2>
    <p>{{ post.body|truncatewords:30 }}</p>
    <small>{{ post.created|date:"Y-m-d" }} by {{ post.author }}</small>
  {% empty %}
    <p>No posts yet.</p>
  {% endfor %}
{% endblock %}
```

### Syntax
```django
{{ variable }}                  {{ obj.attr }}   {{ dict.key }}   {{ list.0 }}
{{ value|default:"none" }}      {{ value|lower }}   {{ value|length }}
{{ html|safe }}                 {# comment #}
{% if x and not y %}...{% elif z %}...{% else %}...{% endif %}
{% for x in xs %}{{ forloop.counter }}{% endfor %}
{% with total=items|length %}{{ total }}{% endwith %}
{% url 'name' arg %}            {% static 'path' %}      {% csrf_token %}
```
Templates auto-escape HTML. Use `|safe` only on trusted content.

---
## 9. Forms
```python
# blog/forms.py
from django import forms
from .models import Post

class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "slug", "body", "categories", "image"]
        widgets = {"body": forms.Textarea(attrs={"rows": 5})}

    def clean_slug(self):
        slug = self.cleaned_data["slug"]
        if slug == "admin":
            raise forms.ValidationError("Reserved.")
        return slug

class ContactForm(forms.Form):
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

```python
<form method="post" enctype="multipart/form-data">   {# enctype only for uploads #}
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Save</button>
</form>
```
Using `fields = "__all__"` on user-facing forms: 0. List fields explicitly: 1.

---
## 10. Auth

### Custom user model (do this first)
```bash
python manage.py startapp accounts
```

```python
# accounts/models.py
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    pass
```

```python
# settings.py
AUTH_USER_MODEL = "accounts.User"
```
Reference users with `settings.AUTH_USER_MODEL` in models and `get_user_model()` in code.

### Built-in views and signup
`include("django.contrib.auth.urls")` provides `login`, `logout`, `password_change`, `password_reset`. Create `templates/registration/login.html`. Logout requires POST in Django 5+.

```python
from django.contrib.auth.forms import UserCreationForm
from django.views.generic import CreateView
from django.urls import reverse_lazy

class Signup(CreateView):
    form_class = UserCreationForm
    template_name = "registration/signup.html"
    success_url = reverse_lazy("login")
```

### Access control
```python
@login_required
@permission_required("blog.add_post", raise_exception=True)
request.user.is_authenticated / is_staff / is_superuser
request.user.has_perm("blog.add_post")
```

Dev email: `EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"`

---
## 11. Admin
```python
# blog/admin.py
from django.contrib import admin
from .models import Post, Category

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ("title", "author", "status", "created")
    list_filter = ("status", "created")
    search_fields = ("title", "body")
    prepopulated_fields = {"slug": ("title",)}
    raw_id_fields = ("author",)
    date_hierarchy = "created"
    list_editable = ("status",)
    readonly_fields = ("created", "updated")

admin.site.register(Category)
```

---
## 12. Static and media

|Setting|Purpose|
|---|---|
|`STATIC_URL`|URL prefix for static files|
|`STATICFILES_DIRS`|extra source dirs in dev|
|`STATIC_ROOT`|`collectstatic` output for production|
|`MEDIA_URL` / `MEDIA_ROOT`|user uploads|

WhiteNoise for production (install per section 15):
```python
MIDDLEWARE.insert(1, "whitenoise.middleware.WhiteNoiseMiddleware")   # after SecurityMiddleware
STORAGES = {
    "default": {"BACKEND": "django.core.files.storage.FileSystemStorage"},
    "staticfiles": {"BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage"},
}
```

---
## 13. Messages, pagination, signals
```python
from django.contrib import messages
messages.success(request, "Saved.")     # info, warning, error

from django.core.paginator import Paginator
page = Paginator(Post.objects.all(), 10).get_page(request.GET.get("page"))

# blog/signals.py (import it in AppConfig.ready())
from django.db.models.signals import post_save
from django.dispatch import receiver

@receiver(post_save, sender=Post)
def on_save(sender, instance, created, **kwargs): ...
```

---
## 14. Testing
```python
# blog/tests.py
from django.test import TestCase
from django.urls import reverse
from django.contrib.auth import get_user_model
from .models import Post

class PostTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.user = get_user_model().objects.create_user("ann", password="pw12345!")
        cls.post = Post.objects.create(title="T", slug="t", author=cls.user, status="pub")

    def test_home(self):
        r = self.client.get(reverse("home"))
        self.assertEqual(r.status_code, 200)
        self.assertContains(r, "T")

    def test_create_requires_login(self):
        r = self.client.get(reverse("post_create"))
        self.assertEqual(r.status_code, 302)
```

```bash
python manage.py test
python manage.py test --parallel --keepdb
```

With pytest (install `pytest pytest-django` as dev deps):
```toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "config.settings"
python_files = ["tests.py", "test_*.py"]
```

Run with `pytest` (prefixed by `uv run` or `poetry run` as needed).

---
## 15. Useful packages (install per tool)

|Package|Purpose|
|---|---|
|`djangorestframework`|REST APIs|
|`django-environ`|env config|
|`psycopg[binary]`|PostgreSQL driver|
|`pillow`|ImageField|
|`whitenoise gunicorn`|production serving|
|`django-debug-toolbar` (dev)|query inspector|
|`django-extensions` (dev)|shell_plus|
|`pytest pytest-django ruff` (dev)|tests and lint|
|`django-allauth`|social/email auth|
|`django-cors-headers`|CORS for APIs|
|`celery redis`|background tasks|

```bash
# venv + pip
pip install django-environ "psycopg[binary]" pillow whitenoise gunicorn
pip install django-debug-toolbar pytest pytest-django ruff   # dev
pip freeze > requirements.txt

# uv
uv add django-environ "psycopg[binary]" pillow whitenoise gunicorn
uv add --dev django-debug-toolbar pytest pytest-django ruff

# Poetry
poetry add django-environ "psycopg[binary]" pillow whitenoise gunicorn
poetry add --group dev django-debug-toolbar pytest pytest-django ruff
```

### DRF minimal API
```python
# blog/serializers.py
from rest_framework import serializers
class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ["id", "title", "slug", "body"]

# blog/api.py
from rest_framework import viewsets
class PostViewSet(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer

# config/urls.py
from rest_framework.routers import DefaultRouter
router = DefaultRouter(); router.register("posts", PostViewSet)
urlpatterns += [path("api/", include(router.urls))]
```

Add `"rest_framework"` to `INSTALLED_APPS`.

---
## 16. PostgreSQL on Mac

```bash
brew install postgresql@16
brew services start postgresql@16
createdb mydb
```

```python
DATABASES = {"default": {
    "ENGINE": "django.db.backends.postgresql",
    "NAME": "mydb", "USER": "me", "PASSWORD": "", "HOST": "localhost", "PORT": "5432",
}}
```

---
## 17. Production
```bash
python manage.py check --deploy
```

```python
DEBUG = False
ALLOWED_HOSTS = ["example.com"]
SECRET_KEY = os.environ["SECRET_KEY"]
CSRF_TRUSTED_ORIGINS = ["https://example.com"]
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")   # behind a proxy
```

### Deploy commands per tool
```bash
# venv + pip
pip install -r requirements.txt
python manage.py collectstatic --noinput
python manage.py migrate --noinput
gunicorn config.wsgi:application --bind 0.0.0.0:8000

# uv
uv sync --frozen --no-dev
uv run python manage.py collectstatic --noinput
uv run python manage.py migrate --noinput
uv run gunicorn config.wsgi:application --bind 0.0.0.0:8000

# Poetry
poetry install --only main
poetry run python manage.py collectstatic --noinput
poetry run python manage.py migrate --noinput
poetry run gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

### Checklist
- Secrets from environment: 1
- Real database (Postgres), not SQLite: 1
- HTTPS only: 1
- Static files served (WhiteNoise, nginx, or CDN): 1
- Lockfile committed (`uv.lock`, `poetry.lock`, or pinned `requirements.txt`): 1
- Error monitoring (Sentry) and backups: 1
- `DEBUG=True` in production: 0
- `.env` or `db.sqlite3` committed: 0

### `.gitignore`
```
.venv/
.env
db.sqlite3
staticfiles/
media/
__pycache__/
*.pyc
```

---
## 18. Logging (console)
```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"handlers": ["console"], "level": "INFO"},
    "loggers": {"django.db.backends": {"level": "WARNING"}},   # DEBUG prints SQL
}
```

---
## 19. Daily workflow
```bash
# venv
source .venv/bin/activate
python manage.py runserver
python manage.py makemigrations && python manage.py migrate
python manage.py test
ruff check . && ruff format .

# uv
uv run python manage.py runserver
uv run python manage.py makemigrations && uv run python manage.py migrate
uv run python manage.py test
uv run ruff check . && uv run ruff format .

# Poetry
poetry run python manage.py runserver
poetry run python manage.py makemigrations && poetry run python manage.py migrate
poetry run python manage.py test
poetry run ruff check . && poetry run ruff format .
```

Then commit: `git add -A && git commit -m "..."`

---
## 20. Gotchas
```
Tooling
1. Poetry "No file/folder found for package": add package-mode = false under [tool.poetry].
2. venv: forgot to activate, so pip installs globally (or fails with "externally-managed-environment" on Homebrew Python).
3. venv: requirements.txt out of date; rerun pip freeze after every install.
4. uv/Poetry: running bare "python manage.py" uses the wrong interpreter; use the run prefix or activate .venv.
5. VS Code does not see packages: select the interpreter at ./.venv/bin/python.
6. pillow or psycopg fails to build on Mac: xcode-select --install, or use psycopg[binary].
7. Mixing tools in one project (pip install inside a uv or Poetry env): 0. Pick one.

Django
8. App not in INSTALLED_APPS: models, templates, migrations are ignored.
9. Changed models without makemigrations: "no such column" or "no such table".
10. Missing {% csrf_token %} in a POST form: 403 error.
11. Template not found: path must be blog/templates/blog/x.html, with APP_DIRS=True.
12. Static files 404 in production: run collectstatic and configure serving.
13. File upload not saving: need enctype="multipart/form-data" and request.FILES.
14. commit=False with M2M: call form.save_m2m().
15. N+1 queries: select_related / prefetch_related.
16. Custom user model added after first migrate: reset the DB and migrations.
17. Mutable field defaults: use default=list, never default=[].
18. Time zones: use django.utils.timezone.now(), not datetime.now().
19. Editing applied migrations on shared branches: 0. Create a new migration.
```

---