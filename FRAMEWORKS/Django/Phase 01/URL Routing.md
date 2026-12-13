> [!abstract] Goal
> Understand how Django maps a URL to a view, write routes with `path()` and `re_path()`, split them across apps with `include()`, give them names, and generate URLs from those names with `reverse()` and `{% url %}` instead of hard-coding paths.

Every page of a Django site is reachable because of a URL pattern. Good routing keeps URLs clean for users and keeps your code free of hard-coded paths.

---
## 1. How Django Resolves a URL

When a request arrives, Django:

1. Takes the **path** of the URL (no domain, no query string). For `https://example.com/blog/3/?page=2` the path is `/blog/3/`.
2. Loads the root URLconf named by the `ROOT_URLCONF` setting (`config.urls`).
3. Reads the `urlpatterns` list **from top to bottom**.
4. Stops at the **first** pattern that matches and calls its view.
5. If nothing matches, it returns a 404 response.

```mermaid
flowchart TD
    A["Request path: /blog/3/"] --> B["config/urls.py<br/>urlpatterns, top to bottom"]
    B --> C{"Pattern 1 matches?<br/>admin/"}
    C -- No --> D{"Pattern 2 matches?<br/>blog/ (include)"}
    D -- Yes --> E["Strip matched part<br/>remaining path: 3/"]
    E --> F["blog/urls.py<br/>urlpatterns"]
    F --> G{"Matches int:pk/ ?"}
    G -- Yes --> H["Call post_detail(request, pk=3)"]
    G -- No --> I["Keep looking, then 404"]
```

> [!important] Key facts
> - The domain, the port, the HTTP method, and the **query string** (`?page=2`) are **not** part of matching. Read the query string in the view with `request.GET`.
> - Order matters: the **first match wins**.
> - A leading slash is not written in patterns. Write `"blog/"`, not `"/blog/"`.

---

## 2. The Root URLconf

After `startproject` the file looks like this:

```python
# config/urls.py
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path("admin/", admin.site.urls),
]
```

`urlpatterns` must be a list (or any iterable) of `path()`, `re_path()`, or `include()` results.

---

## 3. `path()`

```python
path(route, view, kwargs=None, name=None)
```

| Argument | Meaning |
|---|---|
| `route` | The pattern string, optionally with converters such as `<int:pk>` |
| `view` | A function view, or `SomeView.as_view()` for class-based views, or `include(...)` |
| `kwargs` | Optional dict of extra keyword arguments passed to the view |
| `name` | A name for this route, used to generate URLs later |

### 3.1 A simple example

```python
# blog/urls.py
from django.urls import path

from . import views

urlpatterns = [
    path("", views.post_list, name="post_list"),                      # /blog/
    path("about/", views.about, name="about"),                         # /blog/about/
    path("<int:pk>/", views.post_detail, name="post_detail"),          # /blog/3/
    path("<slug:slug>/", views.post_by_slug, name="post_by_slug"),     # /blog/my-first-post/
]
```

```python
# blog/views.py
def post_detail(request, pk):          # pk arrives as an int
    ...

def post_by_slug(request, slug):       # slug arrives as a str
    ...
```

Captured values are passed to the view as **keyword arguments**, so the parameter names in the route and in the view must match.

### 3.2 Path converters

A converter is written as `<converter:name>`. It decides what text matches and what Python type the view receives.

| Converter | Matches | Python type | Example |
|---|---|---|---|
| `str` | Any non-empty text **without** `/` (the default if you omit the converter) | `str` | `<str:username>` or `<username>` |
| `int` | Zero or a positive integer | `int` | `<int:pk>` matches `42` |
| `slug` | Letters, digits, hyphens, underscores | `str` | `<slug:slug>` matches `my-first-post` |
| `uuid` | A formatted UUID in lowercase | `uuid.UUID` | `<uuid:token>` |
| `path` | Any non-empty text **including** `/` | `str` | `<path:file_path>` matches `docs/a/b.txt` |

```python
path("users/<str:username>/", views.profile),
path("files/<path:file_path>", views.download),       # no trailing slash: path can contain slashes
path("tokens/<uuid:token>/", views.use_token),
path("archive/<int:year>/<int:month>/", views.archive),
```

> [!note]
> `int` does not match negative numbers, so `/blog/-1/` is a 404 without any extra code. If a converter does not match, Django simply moves on to the next pattern.

### 3.3 Custom converters

When the built-in ones are not enough, write your own class with a `regex` attribute and two methods.

```python
# blog/converters.py
class FourDigitYearConverter:
    regex = "[0-9]{4}"

    def to_python(self, value):      # URL text -> Python value
        return int(value)

    def to_url(self, value):         # Python value -> URL text
        return f"{value:04d}"
```

```python
# blog/urls.py
from django.urls import path, register_converter

from . import converters, views

register_converter(converters.FourDigitYearConverter, "yyyy")

urlpatterns = [
    path("archive/<yyyy:year>/", views.year_archive, name="year_archive"),
]
```

`to_python` converts matched text for the view, and `to_url` is used when **generating** a URL (section 8).

### 3.4 Passing extra arguments

```python
path("about/", views.page, {"template": "blog/about.html"}, name="about"),
path("terms/", views.page, {"template": "blog/terms.html"}, name="terms"),
```

```python
def page(request, template):
    return render(request, template)
```

This lets one view serve several routes. If a captured value and an extra kwarg have the same name, the extra kwarg wins.

---

## 4. `re_path()`: Regular Expression Routes

Use `re_path()` when a converter cannot express what you need.

```python
from django.urls import re_path

urlpatterns = [
    re_path(r"^archive/(?P<year>[0-9]{4})/$", views.year_archive),
    re_path(r"^articles/(?P<year>[0-9]{4})/(?P<month>0[1-9]|1[0-2])/$", views.month_archive),
    re_path(r"^posts/(?P<slug>[\w-]+)/(?:page-(?P<page>\d+)/)?$", views.post_page),
]
```

Rules:

- Use a raw string (`r"..."`) so backslashes are not interpreted by Python.
- Use **named groups** `(?P<name>...)`. They arrive as keyword arguments. If a pattern mixes named and unnamed groups, the unnamed ones are ignored.
- Every captured value is a **string**. Convert it yourself (`int(year)`).
- With `re_path`, **you** write `^` and `$`. `path()` always matches the full remaining path automatically.
- For the root of an included module, the pattern must not start with `^/`.

| | `path()` | `re_path()` |
|---|---|---|
| Syntax | `<int:pk>` | `(?P<pk>[0-9]+)` |
| Values arrive as | Converted types | Always `str` |
| Readability | High | Lower |
| Use for | About 95 percent of routes | Unusual formats and optional segments |

> [!tip]
> Start with `path()`. Reach for `re_path()` only if you cannot do it with a built-in or custom converter. Many "regex" needs are better handled by validating inside the view.

---

## 5. Order Matters: First Match Wins

```python
urlpatterns = [
    path("<slug:slug>/", views.post_by_slug),
    path("new/", views.post_create),            # NEVER reached: "new" matches the slug pattern first
]
```

```python
urlpatterns = [
    path("new/", views.post_create),            # specific routes first
    path("<slug:slug>/", views.post_by_slug),   # general routes last
]
```

Put **specific** patterns before **general** ones. When a page unexpectedly shows the wrong view, check pattern order first.

---

## 6. `include()`: Splitting URLs Across Apps

`include()` lets the root URLconf delegate a whole prefix to an app.

```python
# config/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("blog/", include("blog.urls")),
    path("accounts/", include("accounts.urls")),
    path("", include("pages.urls")),
]
```

When a request matches the `blog/` prefix, Django **removes** the matched part and passes the remaining text to `blog.urls`.

```mermaid
graph LR
    R["/blog/3/"] --> Root["config/urls.py<br/>matches blog/"]
    Root --> App["blog/urls.py<br/>receives 3/"]
    App --> V["post_detail(request, pk=3)"]
```

You can capture values in the prefix, and they are passed to every view below it:

```python
path("authors/<int:author_id>/", include("authors.urls"))
# authors/urls.py: path("posts/", views.author_posts)
# URL: /authors/7/posts/  ->  author_posts(request, author_id=7)
```

### 6.1 Include a list directly

```python
extra_patterns = [
    path("reports/", views.reports),
    path("charts/", views.charts),
]

urlpatterns = [
    path("stats/", include(extra_patterns)),
]
```

### 6.2 Do not put `$` or an unfinished prefix on `include`

```python
# WRONG (re_path with a $ before include)
re_path(r"^blog/$", include("blog.urls"))

# RIGHT
path("blog/", include("blog.urls"))
```

---

## 7. Named URLs and Namespaces

### 7.1 Why name routes

If you hard-code `/blog/3/` in templates and views, every URL change means a search-and-replace across the project. A **name** lets you refer to the route instead of the path.

```python
path("<int:pk>/", views.post_detail, name="post_detail")
```

### 7.2 Namespaces with `app_name`

Two apps may both define a route called `detail`. A namespace separates them.

```python
# blog/urls.py
from django.urls import path

from . import views

app_name = "blog"                      # the application namespace

urlpatterns = [
    path("", views.post_list, name="post_list"),
    path("<int:pk>/", views.post_detail, name="post_detail"),
]
```

Now the full names are `blog:post_list` and `blog:post_detail`. The format is `namespace:name`.

```python
# shop/urls.py
app_name = "shop"
urlpatterns = [path("<int:pk>/", views.product_detail, name="detail")]
# full name: shop:detail
```

> [!warning]
> After adding `app_name`, every reference to the old bare name (`'post_list'`) breaks with `NoReverseMatch`. Update all `{% url %}` tags and `reverse()` calls to `'blog:post_list'`.

### 7.3 Naming conventions

- Use lowercase with underscores: `post_detail`, `post_create`.
- Be consistent: `<model>_<action>` is a common pattern (`post_list`, `post_detail`, `post_update`, `post_delete`).
- Names must be unique **within a namespace**. If two routes share a name, Django uses the last one defined for reversing.

### 7.4 Instance namespaces (advanced, brief)

If you mount the **same** app twice, `app_name` is the application namespace and `namespace=` on `include` creates separate instances.

```python
urlpatterns = [
    path("blog/", include("blog.urls", namespace="blog")),
    path("news/", include("blog.urls", namespace="news")),   # same app, second instance
]
```

You will rarely need this. When you do not pass `namespace`, it defaults to `app_name`.

---

## 8. Generating URLs From Names

The reverse direction: **name in, URL out**.

```mermaid
graph LR
    subgraph Resolving
        U1["/blog/3/"] -->|"urlpatterns"| N1["view + kwargs"]
    end
    subgraph Reversing
        N2["blog:post_detail + pk=3"] -->|"urlpatterns"| U2["/blog/3/"]
    end
```

### 8.1 In templates: `{% url %}`

```html
<a href="{% url 'blog:post_list' %}">All posts</a>

<a href="{% url 'blog:post_detail' pk=post.pk %}">{{ post.title }}</a>
<a href="{% url 'blog:post_detail' post.pk %}">{{ post.title }}</a>   <!-- positional also works -->

{% url 'blog:post_detail' pk=post.pk as detail_url %}
<a href="{{ detail_url }}?ref=home">Read</a>
```

To add a query string, append it after the tag: `{% url 'blog:post_list' %}?page=2`.

### 8.2 In Python: `reverse()`

```python
from django.urls import reverse

reverse("blog:post_list")                                  # '/blog/'
reverse("blog:post_detail", kwargs={"pk": 3})              # '/blog/3/'
reverse("blog:post_detail", args=[3])                      # '/blog/3/'
```

Use **either** `args` or `kwargs`, never both at once.

### 8.3 Redirects

```python
from django.shortcuts import redirect


def post_create(request):
    # ... save the post ...
    return redirect("blog:post_detail", pk=post.pk)       # accepts a URL name directly
```

`redirect()` also accepts a model instance (calls `get_absolute_url()`) or a literal URL.

### 8.4 `get_absolute_url()` on models

A conventional method that gives each object one canonical URL.

```python
# blog/models.py
from django.db import models
from django.urls import reverse


class Post(models.Model):
    title = models.CharField(max_length=200)

    def get_absolute_url(self):
        return reverse("blog:post_detail", kwargs={"pk": self.pk})
```

```html
<a href="{{ post.get_absolute_url }}">{{ post.title }}</a>
```

```python
return redirect(post)      # uses get_absolute_url()
```

The admin also shows a "View on site" button for models that define it.

### 8.5 `reverse_lazy()`

`reverse()` needs the URLconf to be loaded. At import time (class attributes, default arguments, settings) it may not be, so use the lazy version, which resolves on first use.

```python
from django.urls import reverse_lazy

class PostCreateView(CreateView):
    success_url = reverse_lazy("blog:post_list")      # class attribute, evaluated at import time

LOGIN_URL = reverse_lazy("accounts:login")            # in settings you can also use the plain name string
```

> [!tip]
> Inside a function body, plain `reverse()` is fine. At module or class level, use `reverse_lazy()`.

### 8.6 `NoReverseMatch`

```text
NoReverseMatch: Reverse for 'post_detail' with arguments '()' and keyword arguments '{'pk': 3}' not found.
```

Causes, in the order you should check them:

1. Missing namespace (`'post_detail'` instead of `'blog:post_detail'`).
2. The route's `name` is misspelled or not defined.
3. Wrong arguments: the route needs `pk` but you passed `id`, or you passed none.
4. The argument value does not satisfy the converter (for example `pk="abc"` for `<int:pk>`).
5. The app's URLs are not included in the root URLconf.

---

## 9. Trailing Slashes and `APPEND_SLASH`

Django's convention is URLs that **end with a slash**: `/blog/`, `/blog/3/`.

- `CommonMiddleware` with `APPEND_SLASH = True` (the default) redirects `/blog` to `/blog/` **if** `/blog` matches no pattern but `/blog/` does.
- The redirect works for GET. For POST the data would be lost, so in `DEBUG` mode Django raises an error telling you to post to the URL with the slash.
- If you want a URL without a slash (for example a file download), define the pattern without it: `path("files/<path:p>", ...)`.

> [!note]
> `/blog/3` and `/blog/3/` are technically different URLs. Choose one style and stay consistent. Django's built-in tools assume the slash style.

---

## 10. Inspecting Routes with `resolve()`

The opposite of `reverse()`: given a path, find out what Django would call.

```python
>>> from django.urls import resolve
>>> match = resolve("/blog/3/")
>>> match.func                # <function post_detail ...>
>>> match.kwargs              # {'pk': 3}
>>> match.url_name            # 'post_detail'
>>> match.app_names           # ['blog']
>>> match.namespace           # 'blog'
>>> match.view_name           # 'blog:post_detail'
```

Try this in `python manage.py shell` whenever a URL goes to the wrong view. In a request, the same information is on `request.resolver_match`.

Another handy tool: with `django-extensions` installed, `python manage.py show_urls` lists every route in the project.

---

## 11. Error Handlers

Django has four overridable error views. Define them in the **root** URLconf module.

```python
# config/urls.py
handler400 = "core.views.bad_request"
handler403 = "core.views.permission_denied"
handler404 = "core.views.page_not_found"
handler500 = "core.views.server_error"
```

```python
# core/views.py
from django.shortcuts import render


def page_not_found(request, exception):
    return render(request, "404.html", status=404)
```

Simpler: put a `404.html` and a `500.html` in your project-level `templates/` folder. When `DEBUG = False`, Django uses them automatically. With `DEBUG = True`, you see the technical 404 page, which lists every pattern that was tried. This is useful for debugging.

---

## 12. Serving Media and Static in Development

During development you can add routes for uploaded files:

```python
# config/urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... your routes ...
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

This helper does nothing when `DEBUG = False`. In production, the web server serves media instead. The full workflow comes in the static and media topic later in this phase.

---

## 13. Designing Good URLs

| Guideline | Good | Bad |
|---|---|---|
| Use nouns and hierarchy | `/blog/posts/3/comments/` | `/getComments?post=3` |
| Lowercase with hyphens | `/blog/my-first-post/` | `/Blog/My_First_Post/` |
| Stable and meaningful | `/products/blue-shirt/` | `/p.php?id=8271&c=3` |
| No file extensions | `/about/` | `/about.html` |
| Keep it short and readable | `/blog/2025/` | `/blog/archive/year/list/2025/` |
| Do not leak implementation | `/contact/` | `/views/contact_view/` |

Let the **HTTP method** express the action (GET to read, POST to create) instead of putting verbs in the URL (`/delete-post/3/`). For HTML forms, which only send GET and POST, Django view conventions use separate URLs such as `/blog/3/delete/`, which is perfectly normal.

> [!tip]
> For public pages, a slug (`/blog/my-first-post/`) is nicer for people and search engines than a numeric id. A common pattern is `/blog/<int:pk>/<slug:slug>/` or a unique slug field.

---

## 14. A Complete Example

```text
bookshelf/
├── config/
│   └── urls.py
└── blog/
    ├── urls.py
    └── views.py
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

```python
# blog/urls.py
from django.urls import path

from . import views

app_name = "blog"

urlpatterns = [
    path("", views.post_list, name="post_list"),
    path("new/", views.post_create, name="post_create"),
    path("<int:pk>/", views.post_detail, name="post_detail"),
    path("<int:pk>/edit/", views.post_update, name="post_update"),
    path("<int:pk>/delete/", views.post_delete, name="post_delete"),
    path("archive/<int:year>/", views.year_archive, name="year_archive"),
]
```

| Request | Resolved to |
|---|---|
| `GET /blog/` | `post_list` |
| `GET /blog/new/` | `post_create` |
| `GET /blog/7/` | `post_detail(pk=7)` |
| `GET /blog/7/edit/` | `post_update(pk=7)` |
| `GET /blog/archive/2025/` | `year_archive(year=2025)` |
| `GET /blog/abc/` | 404 (`int` does not match) |

```html
<nav>
  <a href="{% url 'blog:post_list' %}">Posts</a>
  <a href="{% url 'blog:post_create' %}">New post</a>
</nav>

{% for post in posts %}
  <a href="{% url 'blog:post_detail' pk=post.pk %}">{{ post.title }}</a>
  <a href="{% url 'blog:post_update' pk=post.pk %}">Edit</a>
{% endfor %}
```

---

## 15. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Leading slash in route (`path("/blog/", ...)`) | Route never matches | Write `"blog/"` |
| Forgetting the trailing slash in a pattern | `/blog/3/` gives 404 | Add the slash consistently |
| Parameter name differs between route and view | `TypeError: unexpected keyword argument` | Make names identical |
| General pattern placed above a specific one | Specific route is never reached | Specific first, general last |
| App `urls.py` not included in the root | 404 for the whole app | Add `include()` |
| Forgetting `app_name`, then using `'blog:...'` | `NoReverseMatch` or "not a registered namespace" | Define `app_name` |
| Adding `app_name` but leaving bare names in templates | `NoReverseMatch` | Use `namespace:name` everywhere |
| Hard-coding URLs (`href="/blog/3/"`) | Breaks when routes change | Use `{% url %}` or `reverse()` |
| `re_path` without `^` and `$` | Matches unintended URLs | Anchor the pattern |
| Expecting `int` values from `re_path` | `TypeError` in arithmetic | Convert strings yourself |
| Using `reverse()` at class or module level | `ImproperlyConfigured` or circular import | Use `reverse_lazy()` |
| Passing both `args` and `kwargs` to `reverse` | `ValueError` | Use only one |
| Expecting the query string to be matched | Pattern with `?page=` never matches | Read `request.GET` |
| Duplicate route names in one namespace | Wrong URL generated | Keep names unique |
| `$` before `include()` in `re_path` | Nothing below it matches | Use `path()` or drop the `$` |
| POSTing to a URL without a slash | `RuntimeError` in DEBUG | Post to the slash version |

---

## 16. Practice Exercises

- Write routes for a blog with list, detail (by `pk`), detail (by `slug`), create, update, delete, and a year archive. Predict which URL goes to which view, then verify with `resolve()` in the shell.
- Visit a URL that does not match anything with `DEBUG = True` and read the technical 404 page listing the patterns that were tried.
- Swap the order of `"new/"` and `"<slug:slug>/"`. Visit `/blog/new/` and explain what happens. Restore the order.
- Add `app_name = "blog"`, then deliberately leave one bare `{% url 'post_list' %}` in a template. Read the `NoReverseMatch` error, then fix it.
- Create a custom `yyyy` converter and use it for the archive route. Confirm that `/blog/archive/25/` is a 404 and `/blog/archive/2025/` works.
- Write one `re_path` route that matches `/blog/2025/03/` with a month restricted to 01 to 12, and convert the values to `int` in the view.
- Use one view for `/blog/about/` and `/blog/terms/` by passing a different `template` kwarg from the route.
- Add `get_absolute_url()` to the `Post` model and use `{{ post.get_absolute_url }}` and `redirect(post)`.
- Use `reverse()` in `python manage.py shell` to print five URLs from names. Then try one with the wrong kwarg name and read the error.
- Add a project-level `404.html`, set `DEBUG = False` with a proper `ALLOWED_HOSTS`, and visit a missing URL.
- Mount `blog.urls` at two prefixes with different `namespace` values and reverse both.
- Test the trailing slash behaviour: visit `/blog` and watch the 301 redirect in the DevTools Network tab.

---

## 17. Resources

- Django docs, URL dispatcher: https://docs.djangoproject.com/en/5.2/topics/http/urls/
- Django docs, `django.urls` functions (`path`, `re_path`, `include`, `reverse`, `resolve`): https://docs.djangoproject.com/en/5.2/ref/urls/
- Django docs, `django.urls` utility functions: https://docs.djangoproject.com/en/5.2/ref/urlresolvers/
- Django docs, `{% url %}` template tag: https://docs.djangoproject.com/en/5.2/ref/templates/builtins/#url
- Django docs, Writing your first app, Part 1 (views and URLs): https://docs.djangoproject.com/en/5.2/intro/tutorial01/
- Django docs, Customizing error views: https://docs.djangoproject.com/en/5.2/topics/http/views/#customizing-error-views
- Django docs, `APPEND_SLASH`: https://docs.djangoproject.com/en/5.2/ref/settings/#append-slash
- Python docs, `re` module (for `re_path`): https://docs.python.org/3/library/re.html

---

## Summary

> [!success] Key takeaways
> - Django matches the **path only** (no domain, no query string) against `urlpatterns` from top to bottom, and the **first match wins**.
> - `path()` with converters (`str`, `int`, `slug`, `uuid`, `path`) covers most needs. Captured values reach the view as keyword arguments of the converted type.
> - `re_path()` uses regular expressions, needs named groups, and always passes strings. Use it only when `path()` cannot do the job.
> - `include()` delegates a prefix to an app's `urls.py`, which keeps each app's routes inside the app.
> - Put specific routes before general ones.
> - Give every route a `name` and set `app_name` in each app so names become `namespace:name`.
> - Never hard-code URLs. Use `{% url 'ns:name' ... %}` in templates and `reverse()`, `redirect()`, or `get_absolute_url()` in Python. Use `reverse_lazy()` at module or class level.
> - `NoReverseMatch` usually means a missing namespace, a wrong name, or wrong arguments.
> - `resolve()` and `request.resolver_match` show what a URL maps to, which helps debug routing.
> - Follow the trailing-slash convention, rely on `APPEND_SLASH`, and put `404.html` and `500.html` in your templates folder for production error pages.

---