> [!abstract] Goal
> Render HTML forms with Django, validate submitted data with `is_valid()`, and save it to models with `ModelForm` — without ever trusting `request.POST` directly.

---
## 1. What Forms Are

A Django form is a Python class that knows three jobs: render HTML inputs, validate submitted data, and (for `ModelForm`) save it to a model. A plain `Form` handles data that does not map to a model — search boxes, contact forms, login forms. A `ModelForm` maps its fields to a model's fields and can create or update instances with `save()`.

It works like a customs form: the form defines what must be declared, checks it, and only then lets it through.

| Term | Meaning |
|---|---|
| `Form` | Validates data without a model; you handle the result yourself |
| `ModelForm` | Binds fields to a model; `save()` creates or updates the instance |
| Bound form | A form constructed with data (`PostForm(request.POST)`); it can be validated |
| Unbound form | A form constructed without data (`PostForm()`); it only renders |
| `cleaned_data` | The validated, type-converted data, available after `is_valid()` returns `True` |
| Widget | The HTML control for a field, such as `TextInput` or `Select` |

```mermaid
flowchart LR
    A["User submits form"] --> B["Form validates data"]
    B -->|Valid| C["ModelForm saves object"]
    B -->|Invalid| D["Form re-renders with errors"]
```

> [!note] Running example
> This note builds on the `Post` model in the `blog` app (`title`, `slug`, `body`, `author`, `status`, `published_at`). No schema change — no `makemigrations` needed. Forms live in `blog/forms.py`.

---

## 2. Core Mechanics: The Smallest Working ModelForm

Show it before explaining it. This form creates and edits posts.

```python
# blog/forms.py
from django import forms

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]
        widgets = {
            "body": forms.Textarea(attrs={"rows": 8}),
        }
```

```python
# blog/views.py
from django.shortcuts import redirect, render

from .forms import PostForm


def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

```html
{# blog/templates/blog/post_form.html #}
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
```

What the code above does:

- `Meta.model` + `Meta.fields` generate form fields from the model — no manual field declarations.
- `widgets` customises the HTML control for `body` (a textarea instead of a text input).
- On POST, the form is bound to `request.POST` and validated with `is_valid()`.
- Only a valid form is saved; an invalid form re-renders with errors attached.
- `{% csrf_token %}` is mandatory — without it, Django rejects every POST with 403.

> [!important]
> Never call `form.save()` before `form.is_valid()`. `is_valid()` populates `cleaned_data` and `errors`; saving first skips validation entirely.

### 2.1 Plain Form vs ModelForm

```python
# blog/forms.py
from django import forms


class SearchForm(forms.Form):
    q = forms.CharField(max_length=100, required=False, label="Search")


class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

```python
# blog/views.py
from django.shortcuts import render

from .forms import SearchForm


def post_search(request):
    form = SearchForm(request.GET)
    posts = []
    if form.is_valid():
        query = form.cleaned_data["q"]
        posts = Post.objects.filter(title__icontains=query)
    return render(request, "blog/post_search.html", {"form": form, "posts": posts})
```

What the code above does:

- `SearchForm` and `ContactForm` are plain forms — no model involved.
- `form.cleaned_data["q"]` gives you the validated value; `request.GET["q"]` would give you raw, unvalidated input.
- `ModelForm` (Section 2) is for data that becomes a model instance.

### 2.2 Editing an Existing Object

```python
# blog/views.py
from django.shortcuts import get_object_or_404, redirect, render

from .forms import PostForm
from .models import Post


def post_update(request, slug):
    post = get_object_or_404(Post, slug=slug)
    if request.method == "POST":
        form = PostForm(request.POST, instance=post)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm(instance=post)
    return render(request, "blog/post_form.html", {"form": form})
```

What the code above does:

- Passing `instance=post` pre-fills the form with the object's current values.
- On POST, the same instance is updated — no duplicate object is created.
- Omitting `instance` on POST would create a new post instead of editing.

---

## 3. Reference: Fields, Widgets, and Meta Options

| Field / Option | Purpose | Default | Notes |
|---|---|---|---|
| `CharField` | Short text | `max_length` required | Use for titles, slugs, names |
| `TextField` | Long text | — | Renders as `Textarea` by default in `ModelForm` |
| `EmailField` | Email with format validation | — | Rejects malformed addresses |
| `IntegerField` | Whole numbers | — | `min_value`/`max_value` add range checks |
| `BooleanField` | Checkbox | `required=False` in forms | Unchecked boxes submit nothing — handle with care |
| `ChoiceField` | Dropdown from `choices` | — | Use `ModelChoiceField` for model relations |
| `ModelChoiceField` | Dropdown of model instances | — | `queryset` controls which objects appear |
| `DateField` / `DateTimeField` | Date/time input | — | Pair with a date picker widget for UX |
| `FileField` / `ImageField` | File upload | — | See Note 07 |
| `Meta.fields` | Which model fields the form exposes | Required | `"__all__"` is convenient but leaks fields — list explicitly |
| `Meta.widgets` | Override the HTML control per field | Auto-chosen | `Textarea`, `Select`, `DateInput`, etc. |
| `Meta.exclude` | Fields to leave out | `None` | Prefer `fields` over `exclude` for explicitness |
| `Meta.labels` / `Meta.help_text` | Custom label and hint per field | Model defaults | Overrides model `verbose_name` and `help_text` |
| `__init__` | Customise the form per request | — | Set `self.fields["author"].queryset`, disable fields, etc. |

> [!tip]
> List `Meta.fields` explicitly. `"__all__"` will happily expose `author`, `status`, and any field you add later — including ones you never intended users to edit.

---

## 4. Flow: The Form Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant V as View
    participant F as Form
    participant DB as Database
    C->>V: POST with data
    V->>F: PostForm(request.POST)
    F->>F: is_valid runs field and form cleaning
    F-->>V: True or False
    V->>F: save
    F->>DB: INSERT or UPDATE
    DB-->>F: Saved instance
    F-->>V: Instance
    V-->>C: Redirect
```

Walk through the diagram:

1. The view binds the form to `request.POST` (and `request.FILES` for uploads — Note 07).
2. `is_valid()` runs field-level cleaning, then `clean_<field>()`, then `clean()`, then model validation (Note 05).
3. Only on `True` does the view call `save()`. On `False`, the form re-renders with `form.errors` populated.

> [!important]
> `is_valid()` is the gate. The pattern is always: bind, check `is_valid()`, then save or re-render. Any other order is a bug.

---

## 5. Decision: Form, ModelForm, or No Form

```mermaid
flowchart TD
    A["What happens to the data?"] --> B{"Does it become a model instance?"}
    B -->|Yes| C["Use ModelForm"]
    B -->|No| D{"Does it need validation?"}
    D -->|Yes| E["Use plain Form"]
    D -->|No| F["Read request.GET directly"]
```

| Situation | Best tool | Why |
|---|---|---|
| Create or edit a `Post` | `ModelForm` | Fields, validation, and save come from the model |
| Search box, contact form, login form | Plain `Form` | Validation without a model |
| One query parameter, no validation needed | `request.GET` | A form class is overkill |
| Form with custom per-user querysets | `ModelForm` + `__init__` | Override `__init__` to scope `ModelChoiceField` |

| Good use | Bad use |
|---|---|
| `PostForm(request.POST, instance=post)` for editing | `PostForm(request.POST)` for editing (creates a duplicate) |
| `form.cleaned_data["title"]` after `is_valid()` | `request.POST["title"]` with manual checks |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: trusts raw POST data, skips validation, crashes on missing keys
def post_create(request):
    post = Post.objects.create(
        title=request.POST["title"],
        body=request.POST["body"],
    )
    return redirect("post-list")
```

```python
# RIGHT: form validates, converts, and saves; errors re-render automatically
def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

> [!warning]
> The WRONG version fails silently in the worst way: it saves whatever the browser sent — overlong titles, invalid choices, empty required fields — and raises `KeyError` (500) when a key is missing. The form version fails visibly, with field errors the user can fix.

```python
# WRONG: saves before validating
form = PostForm(request.POST)
post = form.save()  # ValidationError or invalid data saved
```

```python
# RIGHT: validate first, save second
form = PostForm(request.POST)
if form.is_valid():
    post = form.save()
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** Manual validation that duplicates what Django already does.

```python
# blog/views.py (before)
def post_create(request):
    if request.method == "POST":
        title = request.POST.get("title", "").strip()
        if not title:
            return render(request, "blog/post_form.html", {"error": "Title is required."})
        if len(title) > 200:
            return render(request, "blog/post_form.html", {"error": "Title too long."})
        Post.objects.create(title=title, body=request.POST.get("body", ""))
        return redirect("post-list")
    return render(request, "blog/post_form.html", {})
```

**Step 2: the change.** Replace manual checks with a `ModelForm`.

```python
# blog/forms.py (after)
from django import forms

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]
```

```python
# blog/views.py (after)
def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

**Step 3: result.**

```text
Empty title  -> "This field is required." (field error, form re-rendered)
Title > 200  -> "Ensure this value has at most 200 characters." (field error)
Valid data   -> saved and redirected to post-list
```

The form version handles every field, every error message, and the re-render — and it stays correct when you add fields to the model.

---

## 8. Putting It Together

```python
# blog/forms.py
from django import forms

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]
        widgets = {
            "body": forms.Textarea(attrs={"rows": 8}),
        }
        help_texts = {
            "status": "Drafts are visible only to you.",
        }


class SearchForm(forms.Form):
    q = forms.CharField(max_length=100, required=False, label="Search")
```

```python
# blog/views.py
from django.shortcuts import redirect, render

from .forms import PostForm


def post_create(request):
    if request.method == "POST":
        form = PostForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("post-list")
    else:
        form = PostForm()
    return render(request, "blog/post_form.html", {"form": form})
```

```html
{# blog/templates/blog/post_form.html #}
{% extends "base.html" %}
{% block content %}
<h1>New post</h1>
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>
{% endblock %}
```

Design notes:

- `author` is deliberately excluded from `Meta.fields` — Note 02 sets it in `form_valid()` from `request.user`.
- `help_texts` improves UX without touching the model.
- Custom validation rules belong in Note 05, not in the view.

---

## 9. Testing Forms

```python
from django.test import TestCase

from blog.forms import PostForm


class PostFormTests(TestCase):
    def test_valid_data_is_accepted(self):
        form = PostForm(data={"title": "Hello", "body": "World", "status": "draft"})
        self.assertTrue(form.is_valid())
        post = form.save()
        self.assertEqual(post.title, "Hello")

    def test_missing_title_is_rejected(self):
        form = PostForm(data={"body": "World", "status": "draft"})
        self.assertFalse(form.is_valid())
        self.assertIn("title", form.errors)

    def test_overlong_title_is_rejected(self):
        form = PostForm(data={"title": "x" * 201, "body": "World", "status": "draft"})
        self.assertFalse(form.is_valid())
        self.assertIn("title", form.errors)
```

- Test the form in isolation (no client needed) for validation rules.
- Assert on `form.errors` keys, not exact message strings — messages can change.
- A trap: `form.save()` on an invalid form raises `ValueError`. Always assert `is_valid()` first in tests.

---

## 10. Debugging Checklist

1. Form always invalid with no visible errors — render `{{ form.errors }}` or `{{ form.non_field_errors }}` in the template; errors exist but are not displayed.
2. 403 CSRF failure on POST — missing `{% csrf_token %}` in the template.
3. `ValueError: The Post could not be changed because it has not been saved` — you called `form.save()` on an invalid form, or `instance` handling went wrong.
4. Editing creates a duplicate instead of updating — `instance=post` missing on POST.
5. Field missing from the form — not listed in `Meta.fields`, or listed in `Meta.exclude`.
6. `cleaned_data` raises `AttributeError` — you accessed it before `is_valid()` returned `True`.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Reading `request.POST` directly | No validation; `KeyError` on missing keys; bad data saved | Use a form and `cleaned_data` |
| Calling `save()` before `is_valid()` | Invalid data saved or `ValueError` | Always gate with `if form.is_valid():` |
| Forgetting `{% csrf_token %}` | Every POST fails with 403 | Add it to every POST form |
| Using `fields = "__all__"` | Sensitive fields exposed to users | List fields explicitly |
| Forgetting `instance=` when editing | Duplicates created instead of updates | Pass `instance=post` on GET and POST |
| Accessing `cleaned_data` on an invalid form | `KeyError` for fields that failed cleaning | Check `is_valid()` first; use `form.errors` otherwise |

---

## 12. Practice Exercises

- Easy: reproduce `PostForm` and create a post through the browser.
- Easy: submit an empty title and confirm the field error appears.
- Medium: break it on purpose — remove `{% csrf_token %}` and write down the error.
- Medium: edit an existing post and verify no duplicate is created.
- Medium: write a test that proves an overlong title is rejected.
- Hard: combine this note with Note 01 — use `form_class = PostForm` in `PostCreateView`.
- Hard: apply `ModelForm` to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [working with forms guide](https://docs.djangoproject.com/en/5.2/topics/forms/)
- Django docs, [ModelForm reference](https://docs.djangoproject.com/en/5.2/ref/forms/models/)
- Django docs, [form and field validation](https://docs.djangoproject.com/en/5.2/ref/forms/validation/)
- Django docs, [form field reference](https://docs.djangoproject.com/en/5.2/ref/forms/fields/)

---

## Summary

> [!success] Key takeaways
> - `Form` validates without a model; `ModelForm` validates and saves to a model.
> - The pattern is always: bind, `is_valid()`, then `save()` or re-render.
> - Pass `instance=` when editing so the form updates instead of duplicating.
> - List `Meta.fields` explicitly and include `{% csrf_token %}` in every POST form.
> - Test forms in isolation by asserting on `is_valid()` and `form.errors`.
> - Next: Note 05 adds custom validation rules on top of the built-in checks.
