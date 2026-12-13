> [!abstract] Goal
> Understand the difference between **static files** (CSS, JavaScript, images that ship with your code) and **media files** (files uploaded by users), configure both correctly, use `{% static %}` in templates, serve them during development, and know how they are collected and served in production.

Every real website needs a stylesheet, a logo, or an uploaded avatar. Django treats these two categories very differently, and most "my CSS does not load" or "my uploads return 404" problems come from mixing them up.

---
## 1. Static vs Media

| | Static files | Media files |
|---|---|---|
| Examples | `site.css`, `app.js`, `logo.png`, fonts | Profile pictures, post cover images, PDF attachments |
| Who creates them | You, the developer | Users, at runtime |
| Part of the repository | Yes (committed to Git) | No (ignored by Git) |
| Changes when | You deploy new code | Users upload or delete |
| Trusted | Yes, you wrote them | **No**, treat as untrusted input |
| Settings | `STATIC_URL`, `STATICFILES_DIRS`, `STATIC_ROOT` | `MEDIA_URL`, `MEDIA_ROOT` |
| Template tag | `{% static 'path' %}` | `{{ obj.field.url }}` |
| Managed by | `django.contrib.staticfiles` | File fields and the storage API |

```mermaid
graph LR
    subgraph Static
        S1["You write CSS, JS, images"] --> S2["Stored in static/ folders"]
        S2 --> S3["Referenced with {% static %}"]
    end
    subgraph Media
        M1["User uploads a file"] --> M2["Saved under MEDIA_ROOT"]
        M2 --> M3["Referenced with obj.field.url"]
    end
```

> [!important] The key idea
> Static files are part of your **code**. Media files are part of your **data**. Keep them in separate folders, separate URL prefixes, and (in production) separate storage locations.

---

## 2. Static Files

### 2.1 Requirements

- `"django.contrib.staticfiles"` must be in `INSTALLED_APPS` (it is by default).
- `STATIC_URL` must be defined (`startproject` generates it).

```python
# config/settings.py
STATIC_URL = "static/"
```

### 2.2 The settings

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

STATIC_URL = "static/"                          # URL prefix in the browser
STATICFILES_DIRS = [BASE_DIR / "static"]        # extra folders to search (project-wide assets)
STATIC_ROOT = BASE_DIR / "staticfiles"          # collectstatic target (production)
```

| Setting | Meaning | When it matters |
|---|---|---|
| `STATIC_URL` | URL prefix used when generating static URLs (`/static/css/site.css`) | Always |
| `STATICFILES_DIRS` | Additional source folders besides app `static/` folders | When you have project-wide assets |
| `STATIC_ROOT` | **One** output folder that `collectstatic` copies everything into | Production |
| `STATICFILES_FINDERS` | Which finders look for files (rarely changed) | Advanced |
| `STORAGES["staticfiles"]` | Which storage backend handles static files | Production tuning |

> [!warning]
> `STATIC_ROOT` is a **destination**, not a source. Never put it inside `STATICFILES_DIRS`, and never edit files in it by hand. Django refuses to run `collectstatic` if they overlap.

### 2.3 Where to put static files

There are two places, and both can be used in the same project.

```text
bookshelf/
├── manage.py
├── config/
├── static/                         # project-wide (listed in STATICFILES_DIRS)
│   ├── css/
│   │   └── site.css
│   ├── js/
│   │   └── site.js
│   └── img/
│       └── logo.png
└── blog/
    └── static/
        └── blog/                   # namespaced by app name
            ├── blog.css
            └── cover-default.jpg
```

| Location | Use for |
|---|---|
| Project `static/` folder | Site-wide CSS, JS, logo, fonts |
| `<app>/static/<app>/` | Assets that belong to one app (and travel with it if the app is reused) |

**Namespace app static files** (`blog/static/blog/blog.css`). All static folders are merged into one virtual folder, so two apps with `static/style.css` would collide and one would be silently hidden. This is the same rule as for templates.

### 2.4 How Django finds a static file

Finders search in order and use the **first** match:

```mermaid
flowchart TD
    A["{% static 'css/site.css' %}"] --> B["FileSystemFinder<br/>searches STATICFILES_DIRS"]
    B -->|"not found"| C["AppDirectoriesFinder<br/>searches each app's static/ folder<br/>in INSTALLED_APPS order"]
    C -->|"not found"| D["404 at runtime"]
```

Default finders:

```python
STATICFILES_FINDERS = [
    "django.contrib.staticfiles.finders.FileSystemFinder",
    "django.contrib.staticfiles.finders.AppDirectoriesFinder",
]
```

Check where a file would come from:

```bash
python manage.py findstatic css/site.css
python manage.py findstatic css/site.css --verbosity 2    # shows searched locations
```

A folder can be given a URL prefix using a tuple:

```python
STATICFILES_DIRS = [
    BASE_DIR / "static",
    ("downloads", BASE_DIR / "public_files"),    # served at /static/downloads/...
]
```

---

## 3. Using Static Files in Templates

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Bookshelf</title>
  <link rel="stylesheet" href="{% static 'css/site.css' %}">
  <link rel="icon" href="{% static 'img/favicon.ico' %}">
</head>
<body>
  <img src="{% static 'img/logo.png' %}" alt="Bookshelf logo">
  <script src="{% static 'js/site.js' %}" defer></script>
</body>
</html>
```

The tag turns a relative path into a full URL: `{% static 'css/site.css' %}` becomes `/static/css/site.css`.

Rules:

- Put `{% load static %}` at the top of **every** template that uses `{% static %}`. In a child template, put it **after** `{% extends %}`, because loaded libraries are not inherited.
- Use the path **relative to the static folder**, not the file system path.
- The path is case-sensitive on Linux servers even if it works on Windows or macOS.

Store a URL in a variable:

```html
{% static 'img/logo.png' as logo_url %}
<img src="{{ logo_url }}" alt="Logo">
```

For app assets use the namespaced path:

```html
<link rel="stylesheet" href="{% static 'blog/blog.css' %}">
```

Hard-coding `/static/css/site.css` works only until `STATIC_URL` changes (for example when you move to a CDN or add hashed filenames). Always use the tag.

### 3.1 Static files referenced from CSS

Inside a CSS file, use **relative** URLs so they work wherever the static URL points:

```css
/* static/css/site.css */
body {
  background: url("../img/pattern.png");
}
@font-face {
  font-family: "Inter";
  src: url("../fonts/inter.woff2") format("woff2");
}
```

---

## 4. Serving Static Files in Development

With `DEBUG = True` and `django.contrib.staticfiles` installed, `runserver` serves static files automatically straight from the source folders. There is no need to run `collectstatic` or to add URL patterns.

```bash
python manage.py runserver
# http://127.0.0.1:8000/static/css/site.css
```

| Behaviour | Detail |
|---|---|
| Works only when | `DEBUG = True` |
| Skip it with | `python manage.py runserver --nostatic` |
| Not suitable for | Production (slow, not hardened) |
| Under other servers (Gunicorn, Uvicorn) | Does **not** work automatically |

> [!tip]
> If a new CSS change does not show up, the browser may be using a cached copy. Hard-reload (Ctrl+Shift+R or Cmd+Shift+R) or tick **Disable cache** in the DevTools Network tab.

---

## 5. Static Files in Production

When `DEBUG = False`, Django no longer serves static files. Something else has to: a web server (Nginx), a CDN, cloud storage, or a middleware like WhiteNoise.

```mermaid
flowchart LR
    A["Source files<br/>static/ and app static/"] -->|"python manage.py collectstatic"| B["STATIC_ROOT<br/>one flat folder"]
    B --> C["Served by Nginx / CDN / WhiteNoise<br/>at STATIC_URL"]
    D["Browser"] -->|"GET /static/css/site.css"| C
```

### 5.1 `collectstatic`

```bash
python manage.py collectstatic
python manage.py collectstatic --noinput        # no confirmation prompt (CI, Docker)
python manage.py collectstatic --clear          # delete old files in STATIC_ROOT first
```

It copies every static file from every finder, including the **admin's** CSS and JS and those of third-party apps, into `STATIC_ROOT`. This is why the admin looks unstyled in production until static files are set up.

Run it on every deployment, and do **not** commit `STATIC_ROOT` (`staticfiles/`) to Git. It is generated output.

### 5.2 Option A: WhiteNoise (simple and popular)

WhiteNoise lets the Django process serve its own static files efficiently, with compression and caching headers. It is a good fit for small and medium sites and platforms such as Render, Railway, Fly.io, and Heroku.

```bash
pip install whitenoise
```

```python
# settings.py
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",       # right after SecurityMiddleware
    # ... the rest ...
]

STATIC_URL = "static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

STORAGES = {
    "default": {
        "BACKEND": "django.core.files.storage.FileSystemStorage",
    },
    "staticfiles": {
        "BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage",
    },
}
```

`CompressedManifestStaticFilesStorage` does two useful things: it compresses files (gzip and Brotli if available), and it renames them with a content hash (see section 5.4).

> [!note]
> `STATICFILES_STORAGE` was the old setting name. It was deprecated in Django 4.2 and **removed in Django 5.1**. Use `STORAGES` as shown.

### 5.3 Option B: Nginx or another web server

```nginx
server {
    listen 80;
    server_name example.com;

    location /static/ {
        alias /srv/bookshelf/staticfiles/;       # STATIC_ROOT
        expires 30d;
        add_header Cache-Control "public";
    }

    location /media/ {
        alias /srv/bookshelf/media/;             # MEDIA_ROOT
    }

    location / {
        proxy_pass http://127.0.0.1:8000;        # Gunicorn / Uvicorn
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The web server answers static requests directly from disk and only forwards dynamic requests to Django. This is the classic, fast setup (deployment is covered in Phase 09).

### 5.4 Option C: CDN or cloud storage

Set `STATIC_URL` to a full URL and let a storage backend (for example `django-storages` for S3) upload the collected files:

```python
STATIC_URL = "https://cdn.example.com/static/"
```

### 5.5 Cache busting with hashed filenames

Browsers cache static files aggressively. If you change `site.css` but keep the same name, visitors may keep seeing the old one. `ManifestStaticFilesStorage` (and WhiteNoise's manifest variant) solves this by adding a hash of the contents to the filename:

```text
css/site.css  ->  css/site.3f9a1c2b7e4d.css
```

```python
STORAGES = {
    "default": {"BACKEND": "django.core.files.storage.FileSystemStorage"},
    "staticfiles": {
        "BACKEND": "django.contrib.staticfiles.storage.ManifestStaticFilesStorage",
    },
}
```

- `{% static 'css/site.css' %}` automatically outputs the hashed name by reading a `staticfiles.json` manifest created by `collectstatic`.
- The file can then be cached "forever", because a changed file gets a **new** name.
- References inside CSS files (`url(...)`) are rewritten too.

> [!warning]
> With a manifest storage and `DEBUG = False`, referencing a file that does not exist (or before running `collectstatic`) raises `ValueError: Missing staticfiles manifest entry for '...'`. Run `collectstatic` first, and check the path for typos.

### 5.6 Production checklist for static files

- `DEBUG = False`
- `STATIC_ROOT` set, and `collectstatic` run during deployment
- Something serves `STATIC_URL` (WhiteNoise, Nginx, or a CDN)
- Hashed filenames or sensible cache headers
- `staticfiles/` listed in `.gitignore`

---

## 6. Media Files

Media files are **uploaded by users** and stored while the site runs.

### 6.1 Settings

```python
# config/settings.py
MEDIA_URL = "media/"                       # URL prefix in the browser
MEDIA_ROOT = BASE_DIR / "media"            # folder on disk where uploads are stored
```

| Setting | Meaning |
|---|---|
| `MEDIA_URL` | URL prefix used to build links to uploaded files (`/media/covers/a.jpg`) |
| `MEDIA_ROOT` | Absolute file system path where uploads are saved |

> [!danger]
> `MEDIA_ROOT` and `STATIC_ROOT` must be **different** folders, and `MEDIA_URL` must differ from `STATIC_URL`. Mixing them lets `collectstatic --clear` delete user uploads.

### 6.2 Model fields (preview)

Models get their own phase. Here is just enough to see how media works.

```bash
pip install Pillow            # required for ImageField
```

```python
# blog/models.py
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=200)
    cover = models.ImageField(upload_to="covers/%Y/%m/", blank=True)
    attachment = models.FileField(upload_to="attachments/", blank=True)

    def __str__(self):
        return self.title
```

| Field | Purpose |
|---|---|
| `FileField` | Any uploaded file |
| `ImageField` | A file that must be a valid image (needs Pillow). Adds `width` and `height` support |
| `upload_to` | Sub-folder under `MEDIA_ROOT`. Supports `strftime` codes (`%Y/%m/`) or a function |

The database stores only the **relative path** (`covers/2025/03/cat.jpg`). The file itself lives in `MEDIA_ROOT`.

Access in code and templates:

```python
post.cover.name      # 'covers/2025/03/cat.jpg'
post.cover.url       # '/media/covers/2025/03/cat.jpg'
post.cover.path      # absolute path on disk (local storage only)
post.cover.size      # bytes
```

```html
{% if post.cover %}
  <img src="{{ post.cover.url }}" alt="{{ post.title }}">
{% endif %}
```

Always check `{% if post.cover %}`. Calling `.url` on an empty field raises `ValueError`.

### 6.3 A custom `upload_to` function

```python
import uuid
from pathlib import Path


def cover_path(instance, filename):
    ext = Path(filename).suffix.lower()
    return f"covers/{instance.pk or 'new'}/{uuid.uuid4().hex}{ext}"


class Post(models.Model):
    cover = models.ImageField(upload_to=cover_path, blank=True)
```

Renaming uploads to random names prevents collisions and avoids trusting the original filename.

### 6.4 Handling the upload in a form

An upload needs the right form attributes (see the request objects topic for `request.FILES`):

```html
<form method="post" enctype="multipart/form-data">
  {% csrf_token %}
  <input type="file" name="cover" accept="image/*">
  <button type="submit">Upload</button>
</form>
```

With a Django `ModelForm`, pass `request.FILES` as the second argument:

```python
form = PostForm(request.POST, request.FILES)
if form.is_valid():
    form.save()
```

Without `enctype="multipart/form-data"` and `request.FILES`, the file is silently dropped.

### 6.5 Serving media in development

`runserver` does **not** serve media automatically. Add a URL pattern, active only in debug mode:

```python
# config/urls.py
from django.conf import settings
from django.conf.urls.static import static
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("blog/", include("blog.urls")),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

The `static()` helper returns an empty list when `DEBUG = False`, so it is harmless in production.

### 6.6 Serving media in production

> [!important]
> Django should **not** serve uploaded files in production. Let Nginx (section 5.3), a CDN, or cloud storage do it.

| Approach | Notes |
|---|---|
| Nginx `location /media/` with `alias` | Simple, works for a single server |
| Object storage (S3, Google Cloud Storage, Azure) through `django-storages` | Needed when you run several servers or containers, because local disk is not shared and is often wiped on redeploy |
| Private files (invoices, documents) | Serve through a Django view that checks permissions, or use signed, expiring URLs |

```python
# Example shape of a cloud setup (details in the deployment phase)
STORAGES = {
    "default": {"BACKEND": "storages.backends.s3.S3Storage"},
    "staticfiles": {"BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage"},
}
```

The `default` storage is what `FileField` uses, and `staticfiles` is what `collectstatic` uses. They can differ.

---

## 7. The `STORAGES` Setting

Since Django 4.2 one setting controls all file storage backends:

```python
STORAGES = {
    "default": {                                   # used by FileField / ImageField (media)
        "BACKEND": "django.core.files.storage.FileSystemStorage",
    },
    "staticfiles": {                               # used by collectstatic and {% static %}
        "BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage",
    },
}
```

| Old setting | Status |
|---|---|
| `DEFAULT_FILE_STORAGE` | Removed in Django 5.1 |
| `STATICFILES_STORAGE` | Removed in Django 5.1 |
| `STORAGES` | Current way |

Using the storage API directly in code:

```python
from django.core.files.base import ContentFile
from django.core.files.storage import default_storage

path = default_storage.save("notes/hello.txt", ContentFile(b"hello"))
default_storage.exists(path)       # True
default_storage.url(path)          # '/media/notes/hello.txt'
default_storage.delete(path)
```

Because code goes through the storage API, switching from local disk to S3 needs no change in your models or views.

---

## 8. Upload Security

Uploaded files are **untrusted input**. Treat them like any other user data.

| Risk | Defense |
|---|---|
| Huge files exhaust disk or memory | Limit size in the form or view (and at Nginx with `client_max_body_size`). Django's `DATA_UPLOAD_MAX_MEMORY_SIZE` does not cap file sizes, so validate size yourself |
| Fake extension or content type | Do not trust `uploaded.name` or `content_type`. `ImageField` validates that the file is a real image. For other types, check the content too |
| Path traversal in filenames (`../../x`) | Django storage sanitizes names. Better, generate your own names (section 6.3) |
| Executable uploads (`.php`, `.py`, `.sh`) | Never serve the media folder with script execution enabled, and restrict allowed extensions |
| HTML or SVG with scripts served from your domain (stored XSS) | Do not allow HTML uploads, or serve user files from a **separate domain**, and sanitize SVG |
| Overwriting other users' files | Random or unique filenames |
| Private files accessible to anyone | Serve through a permission-checking view or signed URLs |

```python
from django.core.exceptions import ValidationError
from django.core.validators import FileExtensionValidator


def validate_file_size(file):
    limit_mb = 5
    if file.size > limit_mb * 1024 * 1024:
        raise ValidationError(f"File too large. Maximum size is {limit_mb} MB.")


class Post(models.Model):
    attachment = models.FileField(
        upload_to="attachments/",
        validators=[
            FileExtensionValidator(allowed_extensions=["pdf", "txt"]),
            validate_file_size,
        ],
        blank=True,
    )
```

> [!warning]
> `FileExtensionValidator` checks only the **name**. It stops mistakes, not attackers. For sensitive cases, inspect the content (for example with `python-magic`) and consider virus scanning.

---

## 9. Putting It Together: A Styled Page With a Logo

**Layout**

```text
bookshelf/
├── config/settings.py
├── static/
│   ├── css/site.css
│   └── img/logo.png
└── templates/
    └── base.html
```

**Settings**

```python
STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"

MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"
```

**`static/css/site.css`**

```css
body { font-family: system-ui, sans-serif; margin: 0; }
header { background: #1f2937; color: white; padding: 1rem; display: flex; gap: 1rem; align-items: center; }
header img { height: 32px; }
main { max-width: 48rem; margin: 2rem auto; padding: 0 1rem; }
```

**`templates/base.html`**

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{% block title %}Bookshelf{% endblock %}</title>
  <link rel="stylesheet" href="{% static 'css/site.css' %}">
</head>
<body>
  <header>
    <img src="{% static 'img/logo.png' %}" alt="Bookshelf logo">
    <strong>Bookshelf</strong>
  </header>
  <main>{% block content %}{% endblock %}</main>
</body>
</html>
```

Start the server, open the page, and in the DevTools Network tab confirm that `site.css` and `logo.png` are requested from `/static/...` with status `200`.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Page loads but has no styling | Wrong `{% static %}` path, or file not found | Open the CSS URL directly, run `findstatic` |
| `Invalid block tag: 'static'` | Missing `{% load static %}` in that template | Add it (after `{% extends %}` in children) |
| `/static/...` returns 404 in development | Folder not in `STATICFILES_DIRS`, wrong subfolder, or `DEBUG = False` | Check settings and the file path |
| Everything 404s under Gunicorn or Uvicorn in development | Only `runserver` serves static automatically | Use `runserver`, or add WhiteNoise |
| Admin has no CSS in production | `collectstatic` not run, or nothing serves `STATIC_URL` | Run it and configure WhiteNoise or Nginx |
| `ValueError: Missing staticfiles manifest entry` | Manifest storage, file missing or `collectstatic` not run | Run `collectstatic`, fix the path |
| `ImproperlyConfigured: You're using the staticfiles app without having set the STATIC_ROOT` | `collectstatic` run with no `STATIC_ROOT` | Set `STATIC_ROOT` |
| CSS edited but browser shows old version | Browser cache | Hard reload, or use hashed filenames |
| File works on Windows or macOS, 404 on Linux | Filename case differs | Match case exactly |
| Uploaded image 404 in development | Missing `static(settings.MEDIA_URL, ...)` in `urls.py` | Add it |
| Uploaded image 404 in production | Nothing serves `/media/` | Configure Nginx or cloud storage |
| `request.FILES` empty or file not saved | No `enctype="multipart/form-data"`, or `request.FILES` not passed to the form | Fix the form and view |
| `ValueError: The 'cover' attribute has no file associated with it` | Calling `.url` on an empty field | Wrap in `{% if post.cover %}` |
| `Cannot use ImageField because Pillow is not installed` | Missing dependency | `pip install Pillow` |
| Uploads disappear after redeploy | Stored on an ephemeral container disk | Use a persistent volume or object storage |
| `collectstatic` refuses to run | `STATIC_ROOT` inside `STATICFILES_DIRS` | Use separate folders |

---

## 11. Common Mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Hard-coding `/static/...` in templates | Breaks when `STATIC_URL` changes or hashing is used | Use `{% static %}` |
| Confusing `STATIC_ROOT` with `STATICFILES_DIRS` | `collectstatic` errors or lost files | Dirs = sources, Root = output |
| Editing files inside `STATIC_ROOT` | Overwritten on the next `collectstatic` | Edit the originals |
| Committing `staticfiles/` or `media/` to Git | Bloated repo, leaked user data | Add both to `.gitignore` |
| Un-namespaced app static files | Files from different apps shadow each other | `app/static/app/...` |
| Relying on `runserver` static serving in production | Does not work with `DEBUG = False` | WhiteNoise, Nginx, or CDN |
| Serving media with Django in production | Slow and not designed for it | Web server or cloud storage |
| Using the same folder for static and media | `collectstatic --clear` can wipe uploads | Separate roots and URLs |
| Trusting the uploaded filename or content type | Path tricks, malicious files | Generate names and validate content |
| Allowing HTML or SVG uploads on the main domain | Stored XSS | Block them, or serve from another domain |
| No size limit on uploads | Disk and memory exhaustion | Validate and limit at the web server too |
| Forgetting `enctype="multipart/form-data"` | File never arrives | Add it to the form |
| Using `STATICFILES_STORAGE` or `DEFAULT_FILE_STORAGE` | Ignored on Django 5.1 and newer | Use `STORAGES` |
| Forgetting `{% load static %}` in child templates | `TemplateSyntaxError` | Load per template |
| Storing uploads on local disk with several servers | Each server sees different files | Shared storage such as S3 |
| Leaving `MEDIA_ROOT` unset | Uploads land in the working directory | Set it explicitly |
| Calling `.url` on an empty file field | `ValueError` | Check `{% if obj.field %}` |
| Not running `collectstatic` in the deploy pipeline | Unstyled production site | Add it to deployment steps |

---

## 12. Practice Exercises

- Create a project-wide `static/` folder with `css/site.css` and `img/logo.png`. Add it to `STATICFILES_DIRS` and use both in `base.html` with `{% static %}`.
- Add an app-level stylesheet at `blog/static/blog/blog.css` and load it only on blog pages through an `extra_head` block.
- Run `python manage.py findstatic css/site.css` and `findstatic blog/blog.css --verbosity 2`. Read which folders were searched.
- Create `static/style.css` in two different apps without namespacing. Request `/static/style.css` and see which one wins. Fix it with namespacing.
- Open the DevTools Network tab, reload the page, and note the status code and size of each static file. Then reload normally and compare with a hard reload to see `304` responses and caching.
- Set `DEBUG = False` with a proper `ALLOWED_HOSTS` and observe that CSS and the admin styling disappear under `runserver`. Then run `runserver --insecure` to see the effect, and return `DEBUG` to `True`.
- Set `STATIC_ROOT`, run `python manage.py collectstatic`, and look inside `staticfiles/`. Identify the `admin/` folder and your own files.
- Install WhiteNoise, add the middleware and `STORAGES`, run `collectstatic`, and serve the site with `DEBUG = False`. Check that files get hashed names in the page source.
- Misspell a static path with the manifest storage active and read the `Missing staticfiles manifest entry` error.
- Add `MEDIA_URL`, `MEDIA_ROOT`, and the development `static()` URL pattern. Install Pillow, add an `ImageField` to a model (preview of the next phase), upload an image through the admin, and display it with `{{ post.cover.url }}`.
- Write an `upload_to` function that stores files under a random UUID name and keeps only the lowercase extension.
- Add validators for a 2 MB size limit and for allowed extensions on a `FileField`. Try uploading a 5 MB file and a `.exe` file.
- Use `default_storage.save()`, `.exists()`, `.url()`, and `.delete()` in `python manage.py shell` to see the storage API.
- Write an Nginx `location` block (on paper) that serves `/static/` and `/media/` from the correct folders.
- Add `staticfiles/`, `media/`, and `.env` to `.gitignore` and confirm with `git status` that they are ignored.

---

## 13. Resources

- Django docs, Managing static files: https://docs.djangoproject.com/en/5.2/howto/static-files/
- Django docs, Deploying static files: https://docs.djangoproject.com/en/5.2/howto/static-files/deployment/
- Django docs, `staticfiles` reference (`collectstatic`, `findstatic`, finders, storages): https://docs.djangoproject.com/en/5.2/ref/contrib/staticfiles/
- Django docs, Managing files (`FileField`, `FieldFile`, storage API): https://docs.djangoproject.com/en/5.2/topics/files/
- Django docs, File uploads: https://docs.djangoproject.com/en/5.2/topics/http/file-uploads/
- Django docs, `STORAGES` setting: https://docs.djangoproject.com/en/5.2/ref/settings/#std-setting-STORAGES
- Django docs, `FileField` and `ImageField`: https://docs.djangoproject.com/en/5.2/ref/models/fields/#filefield
- WhiteNoise documentation: https://whitenoise.readthedocs.io/
- django-storages documentation: https://django-storages.readthedocs.io/
- Pillow documentation: https://pillow.readthedocs.io/
- MDN, HTTP caching: https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching

---

## Summary

> [!success] Key takeaways
> - **Static files** are your CSS, JS, and images that ship with the code. **Media files** are user uploads. They use different settings, URLs, folders, and (in production) different storage.
> - Static settings: `STATIC_URL` (URL prefix), `STATICFILES_DIRS` (extra source folders), `STATIC_ROOT` (the `collectstatic` output). Never mix `STATIC_ROOT` with the source folders.
> - Put project-wide assets in a top-level `static/` folder and app assets in `app/static/app/` (namespaced). Reference them with `{% load static %}` and `{% static 'path' %}`, never with hard-coded URLs.
> - In development `runserver` serves static files automatically when `DEBUG = True`. In production run `collectstatic` and have WhiteNoise, Nginx, or a CDN serve `STATIC_ROOT`.
> - Hashed filenames (`ManifestStaticFilesStorage` or WhiteNoise's manifest storage) enable long caching and avoid stale files. Run `collectstatic` before using them.
> - Media settings: `MEDIA_URL` and `MEDIA_ROOT`. Use `FileField` and `ImageField` (Pillow needed) with `upload_to`, read the link with `obj.field.url`, and check that the field is not empty first.
> - Serve media in development with `static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)` under `if settings.DEBUG`. In production use a web server or cloud storage, never Django itself.
> - Forms that upload files need `enctype="multipart/form-data"` and `request.FILES`.
> - Use the `STORAGES` setting (Django 4.2+). `STATICFILES_STORAGE` and `DEFAULT_FILE_STORAGE` were removed in Django 5.1.
> - Uploads are untrusted: limit size, validate type and content, rename files, never allow executable or HTML uploads on your main domain, and protect private files with permission checks or signed URLs.
> - Keep `staticfiles/` and `media/` out of Git.

---