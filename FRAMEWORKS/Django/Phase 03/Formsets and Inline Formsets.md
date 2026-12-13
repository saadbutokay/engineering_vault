> [!abstract] Goal
> Edit many related objects on a single page — comments on a post, subtasks on a task — with formsets and inline formsets, including the management form and validation that make them work.

---
## 1. What Formsets Are

A formset is a collection of forms rendered and validated together — for example, ten comment forms on one page. An inline formset is a formset bound to a parent object: editing a `Post` and its `Comment` objects at the same time, where each comment automatically points at the post. Django generates both from factories: `formset_factory`, `modelformset_factory`, and `inlineformset_factory`.

It works like a hotel registration sheet: one sheet, many guests, each row validated separately but submitted together.

| Term | Meaning |
|---|---|
| Formset | A set of forms rendered, validated, and saved together |
| Inline formset | A formset for a child model, bound to a parent instance |
| Management form | Hidden fields (`TOTAL_FORMS`, `INITIAL_FORMS`, etc.) that tell Django how many forms were submitted |
| `extra` | Number of empty forms shown for adding new objects |
| `can_delete` | Whether forms may be marked for deletion with a checkbox |

```mermaid
flowchart LR
    A["Parent form plus child forms"] --> B["Management form counts forms"]
    B --> C["Each form validated"]
    C --> D["Parent and children saved together"]
```

> [!note] Running example
> This note builds on the `Post` model in the `blog` app and adds a `Comment` model (`post` foreign key, `author`, `body`). Adding the model requires `python manage.py makemigrations` and `python manage.py migrate`.

---

## 2. Core Mechanics: The Smallest Working Inline Formset

Show it before explaining it. First, the child model.

```python
# blog/models.py
from django.conf import settings
from django.db import models


class Comment(models.Model):
    post = models.ForeignKey("blog.Post", on_delete=models.CASCADE, related_name="comments")
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    body = models.TextField()

    def __str__(self):
        return f"Comment by {self.author} on {self.post.title}"
```

```python
# blog/forms.py
from django.forms import inlineformset_factory

from .models import Comment, Post

CommentFormSet = inlineformset_factory(
    Post,
    Comment,
    fields=["body"],
    extra=2,
    can_delete=True,
)
```

```python
# blog/views.py
from django.shortcuts import get_object_or_404, redirect, render

from .forms import CommentFormSet


def post_comments(request, slug):
    post = get_object_or_404(Post, slug=slug)
    if request.method == "POST":
        formset = CommentFormSet(request.POST, instance=post)
        if formset.is_valid():
            formset.save()
            return redirect("post-detail", slug=post.slug)
    else:
        formset = CommentFormSet(instance=post)
    return render(request, "blog/post_comments.html", {"post": post, "formset": formset})
```

```html
{# blog/templates/blog/post_comments.html #}
<form method="post">
    {% csrf_token %}
    {{ formset.management_form }}
    {% for form in formset %}
        {{ form.id }}
        {{ form.as_p }}
        {% if form.can_delete %}{{ form.DELETE }} Delete{% endif %}
    {% endfor %}
    <button type="submit">Save comments</button>
</form>
```

What the code above does:

- `inlineformset_factory(Post, Comment, ...)` builds a formset where every comment is tied to the post.
- `extra=2` shows two empty forms for new comments; `can_delete=True` adds a delete checkbox to existing ones.
- `instance=post` binds the formset to the parent — saved comments automatically get `post=post`.
- `{{ formset.management_form }}` is mandatory — without it, Django cannot count the submitted forms.

> [!important]
> Always render `{{ formset.management_form }}`. Omitting it is the number one formset bug: the formset raises `ManagementForm data is missing` on every POST.

### 2.1 The Three Factories

```python
# blog/forms.py
from django import forms
from django.forms import formset_factory, inlineformset_factory, modelformset_factory

from .models import Comment, Post

# 1. Plain formset: forms with no model (e.g. a survey, a bulk importer)
SurveyFormSet = formset_factory(SurveyForm, extra=3)

# 2. Model formset: forms bound to a model, but not to a parent instance
PostFormSet = modelformset_factory(Post, fields=["title", "status"], extra=2)

# 3. Inline formset: child forms bound to a parent instance (this note's main tool)
CommentFormSet = inlineformset_factory(Post, Comment, fields=["body"], extra=2)
```

What each one does:

- `formset_factory` — for data with no model behind it.
- `modelformset_factory` — for editing many model instances at once, without a parent.
- `inlineformset_factory` — for editing children through their parent. Use this whenever a foreign key exists.

---

## 3. Reference: Factory Options

| Option | Purpose | Default | Notes |
|---|---|---|---|
| `extra` | Empty forms for new objects | `3` | `0` when editing only existing objects |
| `can_delete` | Show a delete checkbox per form | `False` | Requires `{{ form.DELETE }}` in the template |
| `can_delete_extra` | Allow deleting extra (new) forms | `True` | Only relevant with `can_delete=True` |
| `max_num` / `min_num` | Limits on the number of forms | `None` | Enforced during validation |
| `validate_max` / `validate_min` | Raise errors when limits are exceeded | `False` | Set `True` to turn limits into validation errors |
| `prefix` | Prefix for form field names | Auto-generated | Set when two formsets share one page |
| `formset` | Custom formset class | Default | Use for formset-level `clean()` validation |
| `fields` / `exclude` | Which child fields to expose | Required for inline | Exclude the parent FK — it is set automatically |
| `widgets` | Custom widgets per field | Auto-chosen | Same as `ModelForm.Meta.widgets` |

> [!tip]
> When a page has two formsets (for example, comments and tags on one post), give each a distinct `prefix` so their field names do not collide.

---

## 4. Flow: How a Formset Submission Works

```mermaid
sequenceDiagram
    participant C as Client
    participant V as View
    participant FS as Formset
    participant DB as Database
    C->>V: POST with management form and forms
    V->>FS: CommentFormSet(request.POST, instance=post)
    FS->>FS: Read TOTAL_FORMS from management form
    FS->>FS: Validate each form
    FS-->>V: is_valid True or False
    V->>FS: save
    FS->>DB: INSERT new, UPDATE changed, DELETE marked
    DB-->>FS: Saved
    FS-->>V: Parent instance
    V-->>C: Redirect
```

Walk through the diagram:

1. The management form tells Django how many forms were submitted — including empty extra forms.
2. Each form is validated individually; empty extra forms are skipped unless they contain data.
3. `save()` inserts new objects, updates changed ones, and deletes forms marked with the delete checkbox — all in one call.

> [!important]
> Empty extra forms are ignored only if they are completely empty. A form with partial data (a body but no author) is validated and can fail — that is correct behaviour, not a bug.

---

## 5. Decision: Formset, Inline Formset, or Separate Pages

```mermaid
flowchart TD
    A["Editing related objects"] --> B{"Is there a parent object?"}
    B -->|Yes| C["Use inline formset"]
    B -->|No| D{"Are the objects the same model?"}
    D -->|Yes| E["Use model formset"]
    D -->|No| F["Use separate forms or pages"]
```

| Situation | Best tool | Why |
|---|---|---|
| Edit a post and its comments together | Inline formset | Children are bound to the parent instance |
| Bulk-edit ten posts at once | Model formset | Same model, no parent |
| Survey with five unrelated questions | Plain formset | No model behind the data |
| One comment per page | Single form | A formset of one is ceremony |

| Good use | Bad use |
|---|---|
| `extra=2` for adding comments on the post page | `extra=10` (slow page, mostly empty forms) |
| `can_delete=True` with `{{ form.DELETE }}` rendered | `can_delete=True` without rendering the checkbox (deletion unreachable) |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: management form missing, so every POST crashes
# blog/post_comments.html
<form method="post">
    {% csrf_token %}
    {% for form in formset %}
        {{ form.as_p }}
    {% endfor %}
    <button type="submit">Save</button>
</form>
```

```python
# RIGHT: management form rendered first, so Django can count the forms
<form method="post">
    {% csrf_token %}
    {{ formset.management_form }}
    {% for form in formset %}
        {{ form.as_p }}
    {% endfor %}
    <button type="submit">Save</button>
</form>
```

> [!warning]
> A missing management form fails loudly (`ManagementForm data is missing or has been tampered with`) — but only on POST, so the bug hides until someone submits. Render it first, always.

```python
# WRONG: parent form and formset validated separately, so one can save without the other
def post_update(request, slug):
    post = get_object_or_404(Post, slug=slug)
    form = PostForm(request.POST, instance=post)
    formset = CommentFormSet(request.POST, instance=post)
    if form.is_valid():
        form.save()  # Saved even if the formset is invalid
    if formset.is_valid():
        formset.save()
```

```python
# RIGHT: both must be valid before anything is saved
def post_update(request, slug):
    post = get_object_or_404(Post, slug=slug)
    form = PostForm(request.POST, instance=post)
    formset = CommentFormSet(request.POST, instance=post)
    if form.is_valid() and formset.is_valid():
        form.save()
        formset.save()
        return redirect("post-detail", slug=post.slug)
    return render(request, "blog/post_form.html", {"form": form, "formset": formset})
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** One comment per page — tedious for adding several at once.

```python
# blog/views.py (before)
def comment_create(request, slug):
    post = get_object_or_404(Post, slug=slug)
    if request.method == "POST":
        form = CommentForm(request.POST)
        if form.is_valid():
            comment = form.save(commit=False)
            comment.post = post
            comment.author = request.user
            comment.save()
            return redirect("post-detail", slug=post.slug)
    else:
        form = CommentForm()
    return render(request, "blog/comment_form.html", {"form": form})
```

**Step 2: the change.** Replace it with an inline formset on the post page.

```python
# blog/views.py (after)
def post_comments(request, slug):
    post = get_object_or_404(Post, slug=slug)
    if request.method == "POST":
        formset = CommentFormSet(request.POST, instance=post)
        if formset.is_valid():
            formset.save()
            return redirect("post-detail", slug=post.slug)
    else:
        formset = CommentFormSet(instance=post)
    return render(request, "blog/post_comments.html", {"post": post, "formset": formset})
```

**Step 3: result.**

```text
One page now adds, edits, and deletes comments together.
Existing comments pre-filled; two empty forms ready for new ones.
No manual post/author assignment — the inline formset handles the FK.
```

The single-comment view still has its place (a dedicated comment page), but the common case — managing comments on the post — is now one formset.

---

## 8. Putting It Together

```python
# blog/forms.py
from django import forms
from django.core.exceptions import ValidationError
from django.forms import BaseInlineFormSet, inlineformset_factory

from .models import Comment, Post


class CommentFormSet(BaseInlineFormSet):
    def clean(self):
        # At least one comment must have a body.
        bodies = [
            form.cleaned_data.get("body", "")
            for form in self.forms
            if form.cleaned_data
        ]
        if bodies and not any(b.strip() for b in bodies):
            raise ValidationError("At least one comment needs text.")


CommentFormSet = inlineformset_factory(
    Post,
    Comment,
    fields=["body"],
    extra=2,
    can_delete=True,
    formset=CommentFormSet,
)
```

```python
# blog/views.py
from django.shortcuts import get_object_or_404, redirect, render

from .forms import CommentFormSet


def post_comments(request, slug):
    post = get_object_or_404(Post, slug=slug)
    if request.method == "POST":
        formset = CommentFormSet(request.POST, instance=post)
        if formset.is_valid():
            formset.save()
            return redirect("post-detail", slug=post.slug)
    else:
        formset = CommentFormSet(instance=post)
    return render(request, "blog/post_comments.html", {"post": post, "formset": formset})
```

Design notes:

- The custom `CommentFormSet.clean()` validates the set as a whole — the formset equivalent of form-level `clean()` (Note 05).
- `author` is excluded from `fields` here for brevity; in a real app, set it in the view or via a custom form's `save()` — never trust a submitted author field.
- `prefix` is left for the Task Manager mini-project, where two formsets share a page.

---

## 9. Testing Formsets

```python
from django.contrib.auth import get_user_model
from django.test import TestCase
from django.urls import reverse

from blog.models import Comment, Post

User = get_user_model()


class CommentFormSetTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.user = User.objects.create_user(username="u", password="pw")
        cls.post = Post.objects.create(title="T", slug="t", status="draft", author=cls.user)

    def _management_data(self, total, initial=0):
        return {
            "comments-TOTAL_FORMS": str(total),
            "comments-INITIAL_FORMS": str(initial),
            "comments-MIN_NUM_FORMS": "0",
            "comments-MAX_NUM_FORMS": "1000",
        }

    def test_adding_a_comment_through_the_formset(self):
        self.client.force_login(self.user)
        data = {
            **self._management_data(total=1),
            "comments-0-body": "First comment",
        }
        response = self.client.post(reverse("post-comments", kwargs={"slug": "t"}), data)
        self.assertEqual(response.status_code, 302)
        self.assertEqual(Comment.objects.count(), 1)
        self.assertEqual(Comment.objects.first().post, self.post)
```

- POST tests must include the management form fields — without them the test fails exactly like the real bug.
- Assert on database state (`Comment.objects.count()`), not just the redirect.
- A trap: the prefix in field names (`comments-0-body`) must match the formset's prefix. If you set a custom `prefix`, update the test data accordingly.

---

## 10. Debugging Checklist

1. `ManagementForm data is missing` — `{{ formset.management_form }}` not rendered, or the form is missing `method="post"`.
2. Formset always invalid with no visible errors — render `{{ formset.non_form_errors }}` and each form's errors; formset-level errors hide otherwise.
3. New comments saved with the wrong parent — `instance=post` missing when constructing the formset.
4. Delete checkbox does nothing — `can_delete=True` set but `{{ form.DELETE }}` not rendered.
5. Empty forms cause validation errors — a form has partial data; empty extra forms are skipped only when completely empty.
6. Two formsets interfere — missing `prefix` on one of them; field names collide.

> [!danger]
> Never save a parent form and its formset independently. If the parent saves and the formset fails, you have half-written data. Gate both saves behind `if form.is_valid() and formset.is_valid():` — or wrap them in `transaction.atomic()` (Phase 02, Note 11).

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Forgetting `management_form` | `ManagementForm data is missing` on every POST | Render `{{ formset.management_form }}` first |
| Forgetting `instance=post` | Children saved without a parent, or `IntegrityError` | Pass the parent instance on GET and POST |
| Saving parent and formset separately | Half-written data when one fails | Require both valid before saving either |
| `can_delete` without rendering `DELETE` | Deletion unreachable in the UI | Render `{{ form.DELETE }}` for each form |
| Including the parent FK in `fields` | Users can reassign children to other parents | Exclude the FK; the formset sets it |
| Two formsets without prefixes | Field names collide; data mixes | Set a distinct `prefix` per formset |

---

## 12. Practice Exercises

- Easy: reproduce the comment formset and add two comments on one page.
- Easy: delete an existing comment with the checkbox and confirm it is gone.
- Medium: break it on purpose — remove the management form and write down the error.
- Medium: add a formset-level `clean()` rule and test it.
- Medium: write a POST test including management form data.
- Hard: combine this note with Note 04 — edit a post and its comments on one page with both valid.
- Hard: apply inline formsets to the Task Manager mini-project (subtasks on a task).

---

## 13. Resources

- Django docs, [formsets guide](https://docs.djangoproject.com/en/5.2/topics/forms/formsets/)
- Django docs, [inline formsets](https://docs.djangoproject.com/en/5.2/topics/forms/modelforms/#inline-formsets)
- Django docs, [formset reference](https://docs.djangoproject.com/en/5.2/ref/forms/formsets/)

---

## Summary

> [!success] Key takeaways
> - A formset edits many forms together; an inline formset binds children to a parent instance.
> - Always render `{{ formset.management_form }}` and pass `instance=parent` on GET and POST.
> - Validate the parent form and the formset together — save only when both are valid.
> - `extra` controls empty forms; `can_delete` needs `{{ form.DELETE }}` rendered.
> - Test formsets with full management form data and assert on database state.
> - Next: Note 07 handles file uploads, which need `request.FILES` and a different form encoding.
