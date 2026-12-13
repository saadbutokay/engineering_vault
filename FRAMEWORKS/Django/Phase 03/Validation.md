> [!abstract] Goal
> Reject bad data at the right layer — field-level, form-level, and model-level — using `clean_<field>()`, `clean()`, and custom validators, so invalid input never reaches the database.

---

## 1. What Validation Is

Validation is Django's system for checking submitted data before it is saved. It runs in layers: field cleaning (type conversion and built-in checks), field-level hooks (`clean_<field>()`), form-level hooks (`clean()`), and finally model validation (`full_clean()`). Each layer can raise `ValidationError` to reject the data with a message the user sees next to the field.

It works like airport security: bags are checked at the door, then at the gate, then before loading — each layer catches what the previous one missed.

| Term | Meaning |
|---|---|
| `ValidationError` | Exception raised to reject data; its message becomes a field or form error |
| `clean_<field>()` | Hook that validates one field after its built-in cleaning |
| `clean()` | Hook that validates the form as a whole, across fields |
| Validator | A reusable callable that raises `ValidationError` for bad values |
| `full_clean()` | Model method that runs model validation; called by `ModelForm.is_valid()` |

```mermaid
flowchart LR
    A["Raw submitted data"] --> B["Field cleaning and built-in checks"]
    B --> C["clean_field hooks"]
    C --> D["clean form hook"]
    D --> E["Model full_clean"]
    E --> F["Save or re-render with errors"]
```

> [!note] Running example
> This note builds on the `Post` model and `PostForm` from Note 04 in the `blog` app. No schema change — no `makemigrations` needed. Validation code lives in `blog/forms.py` and `blog/models.py`.

---

## 2. Core Mechanics: The Smallest Working Validation

Show it before explaining it. This form rejects titles containing a banned word.

```python
# blog/forms.py
from django import forms
from django.core.exceptions import ValidationError

from .models import Post

BANNED_WORDS = ["spam", "clickbait"]


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]

    def clean_title(self):
        title = self.cleaned_data["title"]
        for word in BANNED_WORDS:
            if word in title.lower():
                raise ValidationError(f'The word "{word}" is not allowed in titles.')
        return title
```

What the code above does:

- `clean_title()` runs after the field's built-in cleaning, so `self.cleaned_data["title"]` is already a clean string.
- Raising `ValidationError` attaches the message to the `title` field and makes `is_valid()` return `False`.
- Returning the value is mandatory — the return value becomes the final cleaned value.

> [!important]
> `clean_<field>()` must return the cleaned value. Returning nothing silently sets the field to `None`.

### 2.1 Form-Level Validation with `clean()`

```python
# blog/forms.py
from django import forms
from django.core.exceptions import ValidationError

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]

    def clean(self):
        cleaned_data = super().clean()
        title = cleaned_data.get("title", "")
        body = cleaned_data.get("body", "")
        if title and title.lower() not in body.lower():
            raise ValidationError("The body must mention the title.")
        return cleaned_data
```

What the code above does:

- `clean()` sees all fields together, so it can enforce cross-field rules.
- `super().clean()` must be called first — it runs field cleaning and populates `cleaned_data`.
- Use `.get()` with a default: if a field failed cleaning, it is absent from `cleaned_data`.
- A `ValidationError` raised here becomes a non-field error, shown at the top of the form.

### 2.2 Custom Validators

```python
# blog/validators.py
from django.core.exceptions import ValidationError


def validate_no_banned_words(value):
    for word in ["spam", "clickbait"]:
        if word in value.lower():
            raise ValidationError(f'The word "{word}" is not allowed.')


def validate_min_words(value, minimum=3):
    if len(value.split()) < minimum:
        raise ValidationError(f"Must contain at least {minimum} words.")
```

```python
# blog/forms.py
from django import forms

from .validators import validate_min_words, validate_no_banned_words


class PostForm(forms.ModelForm):
    body = forms.CharField(validators=[validate_no_banned_words, validate_min_words])

    class Meta:
        model = Post
        fields = ["title", "body", "status"]
```

What the code above does:

- Validators are plain callables — reusable across forms and model fields.
- Declaring a field in the form overrides the model field's form field, so `Meta.fields` still picks it up.
- The same validator can be attached to a model field, where it runs on `full_clean()` (Section 2.3).

### 2.3 Model-Level Validation

```python
# blog/models.py
from django.core.exceptions import ValidationError
from django.db import models

from .validators import validate_no_banned_words


class Post(models.Model):
    title = models.CharField(max_length=200, validators=[validate_no_banned_words])
    # other fields omitted

    def clean(self):
        if self.status == "published" and not self.body.strip():
            raise ValidationError("Published posts must have a body.")
        super().clean()

    def save(self, *args, **kwargs):
        self.full_clean()
        super().save(*args, **kwargs)
```

What the code above does:

- Model field validators run whenever `full_clean()` runs — including from `ModelForm.is_valid()`.
- `Post.clean()` enforces rules that must hold no matter which form or code path saves the object.
- Overriding `save()` to call `full_clean()` protects against direct `Post.objects.create()` calls that bypass forms.

> [!important]
> `ModelForm.is_valid()` already calls `instance.full_clean()`, so model validation runs in forms automatically. Overriding `save()` to call `full_clean()` is extra protection for code paths that skip forms — use it deliberately, not by default.

---

## 3. Reference: Where Each Check Belongs

| Layer | Hook | Error attaches to | Use when |
|---|---|---|---|
| Field built-in | `max_length`, `required`, `EmailField`, etc. | The field | Type and format checks |
| Field hook | `clean_<field>()` | The field | Rules about one field's value |
| Form hook | `clean()` | The whole form (non-field error) | Rules spanning multiple fields |
| Form field validators | `validators=[...]` on a form field | The field | Reusable checks on form input |
| Model field validators | `validators=[...]` on a model field | The field | Rules that must hold everywhere the model is saved |
| Model hook | `Post.clean()` | The model (non-field error) | Invariants that must always hold |

> [!tip]
> Put a rule at the highest layer that still covers every path that needs it. A rule that must hold in the admin, the shell, and forms belongs on the model. A rule that only matters for one form belongs in that form.

---

## 4. Flow: The Order Validation Runs

```mermaid
sequenceDiagram
    participant F as Form
    participant H as clean_field hooks
    participant C as clean hook
    participant M as Model full_clean
    F->>F: Field built-in cleaning
    F->>H: clean_title, clean_body
    H-->>F: Cleaned values or errors
    F->>C: clean runs
    C-->>F: Cross-field check
    F->>M: full_clean on instance
    M-->>F: Model errors or OK
    F-->>F: is_valid True or False
```

Walk through the diagram:

1. Built-in field cleaning runs first — type conversion, `max_length`, `required`.
2. `clean_<field>()` hooks run per field, in field order.
3. `clean()` runs last at form level, with all cleaned values available.
4. `ModelForm.is_valid()` then calls `instance.full_clean()`, running model validators and `Post.clean()`.

> [!important]
> A field that fails cleaning is removed from `cleaned_data`. That is why `clean()` must use `.get()` — direct indexing raises `KeyError` for failed fields.

---

## 5. Decision: Form Validation or Model Validation

```mermaid
flowchart TD
    A["New validation rule"] --> B{"Must hold even without the form?"}
    B -->|Yes| C["Put it on the model"]
    B -->|No| D{"Is it about one field?"}
    D -->|Yes| E["Use clean_field or a validator"]
    D -->|No| F["Use clean for cross-field rules"]
```

| Situation | Best tool | Why |
|---|---|---|
| Title must not contain banned words | Model field validator | Must hold in admin, shell, and forms |
| Body must mention the title | Form `clean()` | Cross-field rule for this form only |
| Published posts need a body | Model `clean()` | An invariant of the data itself |
| Search query must be at least 2 characters | Plain form `clean_q()` | Form-only concern, no model involved |

| Good use | Bad use |
|---|---|
| Validator reused on model field and form field | Same check copy-pasted into three forms |
| `clean()` using `.get()` with defaults | `clean()` indexing `cleaned_data["title"]` directly |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: validation in the view — bypassed by the admin, shell, and every other form
def post_create(request):
    form = PostForm(request.POST)
    if form.is_valid():
        if "spam" in form.cleaned_data["title"].lower():
            return render(request, "blog/post_form.html", {"error": "Bad title."})
        form.save()
        return redirect("post-list")
    return render(request, "blog/post_form.html", {"form": form})
```

```python
# RIGHT: validation in the form and model — every path that saves is checked
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]

    def clean_title(self):
        title = self.cleaned_data["title"]
        if "spam" in title.lower():
            raise ValidationError("The word \"spam\" is not allowed in titles.")
        return title
```

> [!warning]
> View-level validation fails silently for every other entry point: the admin, `manage.py shell`, imports, and future forms all save without the check. Validation belongs in forms and models, never in views.

```python
# WRONG: clean() indexes cleaned_data directly and crashes when a field failed
def clean(self):
    title = self.cleaned_data["title"]  # KeyError if title failed cleaning
    body = self.cleaned_data["body"]
    ...
```

```python
# RIGHT: clean() uses .get() so failed fields are handled gracefully
def clean(self):
    cleaned_data = super().clean()
    title = cleaned_data.get("title", "")
    body = cleaned_data.get("body", "")
    if title and title.lower() not in body.lower():
        raise ValidationError("The body must mention the title.")
    return cleaned_data
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** A form with no custom validation — banned words reach the database.

```python
# blog/forms.py (before)
from django import forms

from .models import Post


class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ["title", "body", "status"]
```

```python
# Shell
>>> form = PostForm(data={"title": "spam spam spam", "body": "Hello", "status": "draft"})
>>> form.is_valid()
True
>>> form.save()
<Post: spam spam spam>
```

**Step 2: the change.** Add a reusable validator on the model field so every path is covered.

```python
# blog/validators.py (after)
from django.core.exceptions import ValidationError


def validate_no_banned_words(value):
    for word in ["spam", "clickbait"]:
        if word in value.lower():
            raise ValidationError(f'The word "{word}" is not allowed.')
```

```python
# blog/models.py (after)
class Post(models.Model):
    title = models.CharField(max_length=200, validators=[validate_no_banned_words])
    # other fields omitted
```

**Step 3: result.**

```text
>>> form = PostForm(data={"title": "spam spam spam", "body": "Hello", "status": "draft"})
>>> form.is_valid()
False
>>> form.errors
{'title': ['The word "spam" is not allowed.']}
```

The same rule now protects the form, the admin, and the shell — because it lives on the model, where the data lives.

---

## 8. Putting It Together

```python
# blog/validators.py
from django.core.exceptions import ValidationError


def validate_no_banned_words(value):
    for word in ["spam", "clickbait"]:
        if word in value.lower():
            raise ValidationError(f'The word "{word}" is not allowed.')


def validate_min_words(value, minimum=3):
    if len(value.split()) < minimum:
        raise ValidationError(f"Must contain at least {minimum} words.")
```

```python
# blog/forms.py
from django import forms
from django.core.exceptions import ValidationError

from .models import Post
from .validators import validate_min_words


class PostForm(forms.ModelForm):
    body = forms.CharField(validators=[validate_min_words])

    class Meta:
        model = Post
        fields = ["title", "body", "status"]

    def clean_title(self):
        title = self.cleaned_data["title"]
        if title.lower().startswith("test"):
            raise ValidationError('Titles must not start with "test".')
        return title

    def clean(self):
        cleaned_data = super().clean()
        title = cleaned_data.get("title", "")
        body = cleaned_data.get("body", "")
        if title and body and title.lower() not in body.lower():
            raise ValidationError("The body must mention the title.")
        return cleaned_data
```

Design notes:

- `validate_min_words` is form-only (body length is a UX rule, not a data invariant), so it lives on the form field.
- Banned words live on the model field (Section 7) because they must hold everywhere.
- Cross-field rules live in `clean()` with `.get()` — never direct indexing.

---

## 9. Testing Validation

```python
from django.test import TestCase

from blog.forms import PostForm


class PostFormValidationTests(TestCase):
    def test_banned_word_in_title_is_rejected(self):
        form = PostForm(data={"title": "spam offer", "body": "spam offer inside", "status": "draft"})
        self.assertFalse(form.is_valid())
        self.assertIn("title", form.errors)

    def test_body_must_mention_title(self):
        form = PostForm(data={"title": "Hello", "body": "Something else entirely", "status": "draft"})
        self.assertFalse(form.is_valid())
        self.assertIn("__all__", form.errors)

    def test_valid_post_passes(self):
        form = PostForm(data={"title": "Hello", "body": "Hello world, this is a post", "status": "draft"})
        self.assertTrue(form.is_valid())
```

- Test each layer separately: one test per rule, asserting on the error key.
- Cross-field errors appear under `"__all__"` in `form.errors` — assert on that key.
- A trap: model validators do not run on `Post.objects.create()`. Test them through the form or `full_clean()`, not through direct creation.

---

## 10. Debugging Checklist

1. `KeyError` inside `clean()` — a field failed cleaning and is absent from `cleaned_data`; use `.get()`.
2. Validation never runs — you called `form.save()` without `is_valid()`, or accessed `cleaned_data` directly.
3. `clean_<field>()` returns `None` — you forgot `return value`; the field becomes `None` silently.
4. Model rule not enforced in the shell — `objects.create()` skips `full_clean()`; call `post.full_clean()` explicitly or override `save()`.
5. Error message not shown in the template — non-field errors need `{{ form.non_field_errors }}`; field errors need `{{ form.title.errors }}`.
6. Validator runs twice — it is declared on both the model field and the form field; declare it once, on the model.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Validating in the view | Admin, shell, and other forms bypass the check | Validate in the form or model |
| Forgetting `return` in `clean_<field>()` | Field silently becomes `None` | Always return the cleaned value |
| Indexing `cleaned_data` in `clean()` | `KeyError` when a field failed cleaning | Use `.get()` with defaults |
| Forgetting `super().clean()` | Field cleaning never runs; `cleaned_data` empty | Call `super().clean()` first |
| Expecting `objects.create()` to validate | Invalid data saved silently | Use forms, or call `full_clean()` / override `save()` |
| Duplicating a rule in every form | Rules drift apart over time | Extract a validator and attach it to the model field |

---

## 12. Practice Exercises

- Easy: add `clean_title()` rejecting titles under 5 characters; verify the error appears.
- Easy: add a cross-field rule in `clean()` and confirm it shows as a non-field error.
- Medium: break it on purpose — remove `return` from `clean_title()` and write down what happens.
- Medium: move a form rule onto the model and verify the admin enforces it too.
- Medium: write a test for each validation layer (field, form, model).
- Hard: combine this note with Note 06 — validate a formset as a whole with `clean()`.
- Hard: apply validation to the Task Manager mini-project (Note 12).

---

## 13. Resources

- Django docs, [form and field validation](https://docs.djangoproject.com/en/5.2/ref/forms/validation/)
- Django docs, [model field validation and validators](https://docs.djangoproject.com/en/5.2/ref/models/fields/#field-validators)
- Django docs, [model instance methods — full_clean](https://docs.djangoproject.com/en/5.2/ref/models/instances/#django.db.models.Model.full_clean)
- Django docs, [ValidationError reference](https://docs.djangoproject.com/en/5.2/ref/exceptions/#validationerror)

---

## Summary

> [!success] Key takeaways
> - Validation runs in layers: built-in cleaning, `clean_<field>()`, `clean()`, then model `full_clean()`.
> - `clean_<field>()` must return the value; `clean()` must call `super()` and use `.get()`.
> - Put rules on the model when they must hold everywhere; put form-only rules in the form.
> - `ModelForm.is_valid()` runs model validation automatically; `objects.create()` does not.
> - Test each layer separately and assert on error keys, not message strings.
> - Next: Note 06 extends forms to many related objects at once with formsets.
