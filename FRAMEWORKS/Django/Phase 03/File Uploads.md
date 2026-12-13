> [!abstract] Goal
> Accept file uploads safely — with `FileField`, `upload_to`, `request.FILES`, and size and type validation — and serve the files back through `MEDIA_URL` in development.

---
## 1. What File Uploads Are
A file upload is a form submission where the browser sends a file alongside the form data. Django handles it with three pieces: a `FileField` (or `ImageField`) on the model and form, `enctype="multipart/form-data"` on the HTML form, and `request.FILES` in the view. Uploaded files are saved to disk under `MEDIA_ROOT` and served from `MEDIA_URL`.

It works like a parcel drop-off: the form is the label, the file is the parcel, and the storage backend is the warehouse.

| Term | Meaning |
|---|---|
| `FileField` | Model and form field for uploaded files |
| `ImageField` | `FileField` that also validates the file is an image |
| `upload_to` | Directory (relative to `MEDIA_ROOT`) where files are stored |
| `MEDIA_ROOT` | Filesystem directory where uploads are saved |
| `MEDIA_URL` | URL prefix from which uploads are served |
| `request.FILES` | Dictionary of uploaded files, separate from `request.POST` |

```mermaid
flowchart LR
    A["Browser sends file"] --> B["Form validates size and type"]
    B --> C["Storage saves to MEDIA_ROOT"]
    C --> D["File served from MEDIA_URL"]
```

> [!note] Running example
> This note adds a `cover_image` field to the `Post` model in the `blog` app. This changes the schema — run `python manage.py makemigrations` and `python manage.py migrate` after adding the field. `MEDIA_ROOT` and `MEDIA_URL` are added to `config/settings.py`.

---

## 2. Core Mechanics: The Smallest Working Upload

Show it before explaining it. First, the model field and settings.

```python
# blog/models.py
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=200)
    cover_image = models.ImageField(upload_to="posts/covers/", blank=True)
    # other fields omitted
```

```python
# config/settings.py
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

```python
# config/urls.py
from django.conf import settings
from django.conf.urls.static import static
from django.urls import path

urlpatterns = [
    # ... other patterns
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

What the code above does:

- `upload_to="posts/covers/"` stores files under `media/posts/covers/` with a randomised name.
- `MEDIA_ROOT` is where files live on disk; `MEDIA_URL` is how the browser reaches them.
- The `static()` helper serves uploads only in development (`DEBUG=True`) — production uses a web server or CDN (Phase 09).

> [!important]
> `MEDIA_URL` and `STATIC_URL` are different settings. Uploads use `MEDIA_*`; CSS and JS use `STATIC_*`. Mixing them up is a classic silent failure.

### 2.1 The Form and View

```python
# blog/forms.py
from django import forms

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "cover_image"]
```

```python
# blog/views.py
from django.shortcuts import redirect, render

from .forms import PostForm


def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST, request.FILES)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

```html
{# blog/templates/blog/post_form.html #}
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

What the code above does:

- The form is bound to both `request.POST` (text fields) and `request.FILES` (the file).
- `enctype="multipart/form-data"` is mandatory — without it, the browser sends only the file name, not the file.
- `form.save()` writes the file to storage and saves the path on the model.

### 2.2 Displaying the Uploaded File

```html
{# blog/templates/blog/post_detail.html #}
{% if post.cover_image %}
    <img src="{{ post.cover_image.url }}" alt="{{ post.title }} cover">
{% endif %}
```

What the code above does:

- `post.cover_image.url` builds the full URL from `MEDIA_URL` plus the stored path.
- The `{% if %}` guard prevents an error when no image was uploaded (`blank=True`).
- Accessing `.url` on an empty field raises `ValueError` — always guard it.

---

## 3. Reference: Upload Options and Validation

| Option | Purpose | Default | Notes |
|---|---|---|---|
| `upload_to` | Storage directory | Required | Use a callable for per-instance paths |
| `blank=True` | Allow no file | `False` | Pair with `null=True` only for non-file fields |
| `max_length` | Max length of the stored path | `100` | Increase if paths get long |
| `validators` | Size and type checks | `[]` | Use `FileExtensionValidator` and a size validator |
| `storage` | Storage backend | Default filesystem | S3 and other backends in Phase 09 |
| `DATA_UPLOAD_MAX_MEMORY_SIZE` | In-memory limit before disk spooling | `2.5 MB` | Files above this are written to disk |
| `FILE_UPLOAD_MAX_MEMORY_SIZE` | Per-file memory limit | `2.5 MB` | Tune for large uploads |
| `DATA_UPLOAD_MAX_NUMBER_FILES` | Max files per request | `100` | Protection against abuse |

```python
# blog/validators.py
from django.core.exceptions import ValidationError
from django.core.validators import FileExtensionValidator


def validate_max_size(value, max_mb=5):
    if value.size > max_mb * 1024 * 1024:
        raise ValidationError(f"File must be under {max_mb} MB.")


image_validator = FileExtensionValidator(allowed_extensions=["jpg", "jpeg", "png", "webp"])
```

```python
# blog/models.py
from django.db import models

from .validators import image_validator, validate_max_size


class Post(models.Model):
    cover_image = models.ImageField(
        upload_to="posts/covers/",
        blank=True,
        validators=[image_validator, validate_max_size],
    )
```

> [!tip]
> `ImageField` checks that the file is a valid image (it opens the file with Pillow). `FileExtensionValidator` checks the extension. Use both: the extension check gives a friendly error, the image check catches renamed non-images. Pillow must be installed for `ImageField` to work.

---

## 4. Flow: What Happens When a File Is Submitted

```mermaid
sequenceDiagram
    participant C as Client
    participant V as View
    participant F as Form
    participant S as Storage
    C->>V: POST multipart with file
    V->>F: PostForm(request.POST, request.FILES)
    F->>F: Validate file size and type
    F-->>V: is_valid True or False
    V->>F: save
    F->>S: Write file to MEDIA_ROOT
    S-->>F: Stored path
    F-->>V: Instance
    V-->>C: Redirect
```

Walk through the diagram:

1. The browser encodes the submission as multipart data — text fields and files travel separately.
2. The form validates the file (size, extension, image validity) before anything is written.
3. `save()` writes the file to storage, then saves the path on the model instance.

> [!important]
> Files are written to storage during `save()`, not during validation. An invalid form never writes a file — but a valid form that fails later (for example, a database error) can leave an orphan file on disk. Handle orphans with a cleanup task in production.

---

## 5. Decision: FileField, ImageField, or a Storage Backend

```mermaid
flowchart TD
    A["What is being uploaded?"] --> B{"Must it be an image?"}
    B -->|Yes| C["Use ImageField"]
    B -->|No| D{"Any file type allowed?"}
    D -->|Yes| E["Use FileField with extension validator"]
    D -->|No| F["Use FileField with strict validators"]
```

| Situation | Best tool | Why |
|---|---|---|
| Post cover image | `ImageField` + extension validator | Validates real image content |
| Task attachment (any document) | `FileField` + size validator | Any type, but bounded size |
| Avatars | `ImageField` + per-user `upload_to` | Organised storage, image-only |
| Production uploads at scale | Custom storage backend (S3) | Filesystem storage does not scale — Phase 09 |

| Good use | Bad use |
|---|---|
| `upload_to="posts/covers/"` with randomised names | `upload_to=""` (files pile up in `MEDIA_ROOT`) |
| Size and extension validators on the model | Trusting the browser's file picker to filter types |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: no enctype, so the browser sends only the file name — the file never arrives
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

```python
# RIGHT: multipart encoding, so the file content travels with the form
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

> [!warning]
> A missing `enctype` fails silently: the form submits, validation passes (the field looks empty), and the file is lost. No error, no warning — just missing uploads. This is the most common upload bug.

```python
# WRONG: view binds only POST, so request.FILES is ignored and the file is lost
form = PostForm(request.POST)
```

```python
# RIGHT: view binds both POST and FILES
form = PostForm(request.POST, request.FILES)
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** A post with no image — the detail page shows text only.

```python
# blog/models.py (before)
class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
```

**Step 2: the change.** Add the field, the form field, and the template display.

```python
# blog/models.py (after)
class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    cover_image = models.ImageField(upload_to="posts/covers/", blank=True)
```

```text
$ python manage.py makemigrations
$ python manage.py migrate
```

```html
{# blog/templates/blog/post_detail.html (after) #}
{% if post.cover_image %}
    <img src="{{ post.cover_image.url }}" alt="{{ post.title }} cover">
{% endif %}
```

**Step 3: result.**

```text
Upload a PNG -> saved to media/posts/covers/cover_abc123.png
Detail page  -> <img src="/media/posts/covers/cover_abc123.png">
No image     -> no <img> tag, no error
```

The field, the form, and the template each changed by a few lines — but all three are required. A model field without the form field is unreachable; a form field without `enctype` never arrives.

---

## 8. Putting It Together

```python
# blog/models.py
from django.db import models

from .validators import image_validator, validate_max_size


class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    cover_image = models.ImageField(
        upload_to="posts/covers/",
        blank=True,
        validators=[image_validator, validate_max_size],
    )
```

```python
# blog/forms.py
from django import forms

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "cover_image"]
```

```python
# blog/views.py
from django.shortcuts import redirect, render

from .forms import PostForm


def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST, request.FILES)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

```html
{# blog/templates/blog/post_form.html #}
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

Design notes:

- Validators live on the model field so the admin and shell enforce them too (Note 05).
- `blank=True` makes the upload optional; pair it with the `{% if %}` guard in templates.
- Production serving (Nginx, S3, CDN) is Phase 09 — the `static()` helper here is development-only.

---

## 9. Testing File Uploads

```python
from django.core.files.uploadedfile import SimpleUploadedFile
from django.test import TestCase
from django.urls import reverse

from blog.models import Post


class PostUploadTests(TestCase):
    def test_post_with_cover_image(self):
        image = SimpleUploadedFile("cover.png", b"fake-png-bytes", content_type="image/png")
        response = self.client.post(
            reverse("post-create"),
            {"title": "With image", "body": "Hello world post", "cover_image": image},
        )
        self.assertEqual(response.status_code, 302)
        post = Post.objects.get(title="With image")
        self.assertTrue(post.cover_image.name.startswith("posts/covers/"))

    def test_oversized_image_is_rejected(self):
        big = SimpleUploadedFile("big.png", b"x" * (6 * 1024 * 1024), content_type="image/png")
        response = self.client.post(
            reverse("post-create"),
            {"title": "Too big", "body": "Hello world post", "cover_image": big},
        )
        self.assertEqual(response.status_code, 200)  # form re-rendered with errors
        self.assertFalse(Post.objects.filter(title="Too big").exists())
```

- Use `SimpleUploadedFile` to simulate uploads without real files on disk.
- Assert on the stored path prefix, not the exact filename (Django randomises it).
- A trap: `ImageField` validation opens the file with Pillow, so `b"fake-png-bytes"` fails image validation. Use a real minimal PNG byte string, or test with `FileField` models.

---

## 10. Debugging Checklist

1. File never arrives, no error — missing `enctype="multipart/form-data"` in the template.
2. `request.FILES` empty but `request.POST` has data — the view bound only `request.POST`; add `request.FILES`.
3. `ValueError: The 'cover_image' attribute has no file associated with it` — template accessed `.url` without an `{% if %}` guard.
4. Image shows as broken link — `MEDIA_URL`/`MEDIA_ROOT` misconfigured, or the `static()` helper missing from `urls.py`.
5. `ImportError: Pillow` — `ImageField` requires Pillow; run `pip install Pillow`.
6. Upload works in development but 404s in production — expected: `static()` serving is development-only; production needs Nginx or S3 (Phase 09).

> [!danger]
> Never trust an uploaded file's name or extension alone. Validate content (`ImageField`/Pillow), size, and extension — and never store uploads in a directory that is executed as code. An attacker uploading a `.py` or `.html` file into an executable path is a remote code execution hole.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Missing `enctype="multipart/form-data"` | File silently lost; form looks empty | Add it to every file-upload form |
| Binding only `request.POST` | `request.FILES` ignored; file lost | Bind `PostForm(request.POST, request.FILES)` |
| Accessing `.url` without a guard | `ValueError` when no file uploaded | Wrap in `{% if post.cover_image %}` |
| Confusing `MEDIA_URL` with `STATIC_URL` | Files 404 while static files work | Uploads use `MEDIA_*` settings |
| No size or type validation | Disk filled with huge or malicious files | Add size and extension validators |
| Forgetting Pillow for `ImageField` | `ImportError` on validation | `pip install Pillow` |

---

## 12. Practice Exercises

- Easy: reproduce the cover image upload and confirm the file lands in `media/posts/covers/`.
- Easy: upload with no file and confirm the detail page renders without errors.
- Medium: break it on purpose — remove `enctype` and write down what happens.
- Medium: add a 5 MB size validator and test an oversized upload.
- Medium: write a test with `SimpleUploadedFile` that asserts the stored path.
- Hard: combine this note with Note 06 — attach a file through an inline formset.
- Hard: apply uploads to the Task Manager mini-project (task attachments).

---

## 13. Resources

- Django docs, [file uploads guide](https://docs.djangoproject.com/en/5.2/topics/files/)
- Django docs, [FileField reference](https://docs.djangoproject.com/en/5.2/ref/models/fields/#filefield)
- Django docs, [managing files](https://docs.djangoproject.com/en/5.2/topics/files/#managing-files)
- Django docs, [how to manage static files](https://docs.djangoproject.com/en/5.2/howto/static-files/)

---

## Summary

> [!success] Key takeaways
> - Uploads need three things together: a file field, `enctype="multipart/form-data"`, and `request.FILES`.
> - `upload_to` organises storage under `MEDIA_ROOT`; `MEDIA_URL` serves it in development.
> - Validate size and type on the model field so every path is covered.
> - Guard every `.url` access with `{% if %}` — empty fields raise `ValueError`.
> - Test with `SimpleUploadedFile` and assert on stored paths and database state.
> - Next: Note 08 paginates long lists so pages stay fast and readable.
