> [!abstract] Goal
> Turn Django's built-in admin into a usable dashboard — with `ModelAdmin` customisation, inlines, actions, filters, and search — so you can manage `Post` data without building pages for it.

---

## 1. What the Django Admin Is

The Django admin is a built-in web interface for managing models — listing, creating, editing, and deleting objects — without writing any views or templates. You register models with `ModelAdmin` classes that control what appears in list views, detail forms, filters, and search. It is included in every project and is the fastest way to inspect and manage data during development.

It works like the back office of a shop: the storefront (your views) serves customers, the back office (the admin) manages stock.

| Term | Meaning |
|---|---|
| `ModelAdmin` | Class that customises how a model appears in the admin |
| `admin.site.register()` | Registers a model (and optionally its `ModelAdmin`) with the admin |
| Inline | A child model edited on its parent's admin page |
| Action | A bulk operation applied to selected objects in the list view |
| `list_display` | Columns shown in the admin list view |

```mermaid
flowchart LR
    A["Staff opens /admin/"] --> B["List view with filters and search"]
    B --> C["Detail form with inlines"]
    C --> D["Save updates the database"]
```

> [!note] Running example
> This note builds on the `Post` and `Comment` models in the `blog` app from Notes 01–06. No schema change — no `makemigrations` needed. Admin code lives in `blog/admin.py`. The admin app must be in `INSTALLED_APPS` (it is in a fresh project).

---

## 2. Core Mechanics: The Smallest Working Admin

Show it before explaining it. Register the model with a customised admin class.

```python
# blog/admin.py
from django.contrib import admin

from .models import Post


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "status", "author", "published_at"]
    list_filter = ["status", "published_at"]
    search_fields = ["title", "body"]
    ordering = ["-published_at"]
    prepopulated_fields = {"slug": ("title",)}
```

What the code above does:

- `@admin.register(Post)` registers the model with `PostAdmin` — no separate `register()` call needed.
- `list_display` shows title, status, author, and date as list columns.
- `list_filter` adds sidebar filters for status and date.
- `search_fields` enables the search box across title and body.
- `prepopulated_fields` auto-fills the slug from the title as you type.

> [!important]
> The admin is a real interface to your data, not a toy. Protect it with authentication (Phase 04) and never expose it publicly without HTTPS and strong passwords.

### 2.1 Inlines: Editing Children on the Parent Page

```python
# blog/admin.py
from django.contrib import admin

from .models import Comment, Post


class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1
    autocomplete_fields = ["author"]


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "status", "author", "published_at"]
    list_filter = ["status", "published_at"]
    search_fields = ["title", "body"]
    ordering = ["-published_at"]
    prepopulated_fields = {"slug": ("title",)}
    inlines = [CommentInline]
```

What the code above does:

- `CommentInline` embeds comment editing inside the post page — no separate comment admin needed.
- `TabularInline` shows comments as a compact table; `StackedInline` shows them as stacked cards.
- `extra = 1` shows one empty comment form for adding new comments.
- `autocomplete_fields` turns the author dropdown into a searchable widget.

### 2.2 Actions: Bulk Operations

```python
# blog/admin.py
from django.contrib import admin, messages

from .models import Post


@admin.action(description="Publish selected posts")
def publish_posts(modeladmin, request, queryset):
    updated = queryset.update(status="published")
    messages.success(request, f"{updated} post(s) published.")


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "status", "author", "published_at"]
    actions = [publish_posts]
```

What the code above does:

- Actions appear in the list view's action dropdown and apply to selected objects.
- `queryset.update()` performs the bulk update in one query — no per-object `save()`.
- `messages.success()` confirms the action (Note 09) — the admin renders messages natively.

---

## 3. Reference: ModelAdmin Options

| Option | Purpose | Default | Notes |
|---|---|---|---|
| `list_display` | Columns in the list view | All fields | Can include methods and callable attributes |
| `list_display_links` | Columns that link to the detail page | First column | Set to `None` to disable |
| `list_filter` | Sidebar filters | `[]` | Fields, dates, and `FieldListFilter` subclasses |
| `search_fields` | Fields searched by the search box | `[]` | Prefix `^` for starts-with, `=` for exact |
| `ordering` | Default list ordering | `[]` | `["-published_at"]` for newest first |
| `list_editable` | Columns editable inline in the list | `[]` | Must also be in `list_display` |
| `list_per_page` | Rows per list page | `100` | Lower it for wide tables |
| `readonly_fields` | Fields shown but not editable | `[]` | Also works for methods |
| `fields` / `fieldsets` | Which fields appear, and grouped how | All fields | `fieldsets` groups fields under headings |
| `exclude` | Fields hidden from the form | `[]` | Prefer `fields` for explicitness |
| `inlines` | Child models edited on this page | `[]` | See Section 2.1 |
| `actions` | Bulk operations for selected objects | Built-in delete | See Section 2.2 |
| `autocomplete_fields` | Searchable dropdowns | `[]` | Requires `search_fields` on the related admin |
| `date_hierarchy` | Date drill-down in the list view | `None` | Set to `"published_at"` for date navigation |
| `prepopulated_fields` | Auto-fill one field from others | `{}` | Typically slug from title |
| `save_model()` | Customise saving | Default save | Set `obj.author = request.user` here |

> [!tip]
> Add `list_editable = ["status"]` to change a post's status directly from the list view — no need to open the detail page. It is the fastest way to triage content.

---

## 4. Flow: How the Admin Handles a Request

```mermaid
sequenceDiagram
    participant S as Staff
    participant A as Admin
    participant DB as Database
    S->>A: GET /admin/blog/post/
    A->>DB: Query with filters and ordering
    DB-->>A: Rows
    A-->>S: List view
    S->>A: POST edited form
    A->>A: Validate form
    A->>DB: Save object and inlines
    DB-->>A: Saved
    A-->>S: Redirect to list with message
```

Walk through the diagram:

1. The list view applies `list_filter`, `search_fields`, and `ordering` to the queryset.
2. The detail form validates like any `ModelForm` (Note 04) — model validation applies here too (Note 05).
3. Saving writes the object and its inlines together, then redirects with a success message.

> [!important]
> The admin uses the same forms and validation as your views. A rule on the model (Note 05) is enforced in the admin automatically — another reason validation belongs on the model, not in views.

---

## 5. Decision: Admin, Custom Views, or Both

```mermaid
flowchart TD
    A["What does the page need to do?"] --> B{"Is it internal data management?"}
    B -->|Yes| C["Use the admin"]
    B -->|No| D{"Is it user-facing content?"}
    D -->|Yes| E["Build custom views"]
    D -->|No| F["Use the admin for staff, views for users"]
```

| Situation | Best tool | Why |
|---|---|---|
| Staff managing posts and comments | Admin with inlines | Built-in CRUD, filters, and search |
| Publishing workflow (draft to published) | Admin action | Bulk publish in one click |
| Public blog pages | Custom views (Note 01) | Full control over design and URLs |
| Data inspection during development | Admin | Faster than the shell for browsing |

| Good use | Bad use |
|---|---|
| `PostAdmin` with inlines for comments | Building custom CRUD views for staff-only management |
| Admin for internal tools | Exposing the admin as the public interface |

---

## 6. Comparison: Wrong Way and Right Way

```python
# WRONG: default admin — every field shown, no filters, no search, unusable at scale
from django.contrib import admin

from .models import Post

admin.site.register(Post)
```

```python
# RIGHT: customised admin — focused columns, filters, search, and inlines
from django.contrib import admin

from .models import Post


class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "status", "author", "published_at"]
    list_filter = ["status", "published_at"]
    search_fields = ["title", "body"]
    ordering = ["-published_at"]
    inlines = [CommentInline]
```

> [!warning]
> The default admin fails silently at scale: with 500 posts and no search or filters, staff scroll through an unfiltered list of every field. Customisation is not polish — it is what makes the admin usable.

```python
# WRONG: action loops in Python, calling save() per object — slow and skips bulk behaviour
def publish_posts(modeladmin, request, queryset):
    for post in queryset:
        post.status = "published"
        post.save()
```

```python
# RIGHT: single bulk update query
def publish_posts(modeladmin, request, queryset):
    queryset.update(status="published")
```

---

## 7. Worked Example: Before and After

**Step 1: starting point.** A registered model with the default admin.

```python
# blog/admin.py (before)
from django.contrib import admin

from .models import Post

admin.site.register(Post)
```

```text
List view: every field as a column, no filters, no search.
Detail view: every field in one long form, comments managed on a separate page.
```

**Step 2: the change.** Add a `ModelAdmin` with list, filter, search, and inlines.

```python
# blog/admin.py (after)
from django.contrib import admin

from .models import Comment, Post


class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "status", "author", "published_at"]
    list_filter = ["status", "published_at"]
    search_fields = ["title", "body"]
    ordering = ["-published_at"]
    prepopulated_fields = {"slug": ("title",)}
    inlines = [CommentInline]
```

**Step 3: result.**

```text
List view: 4 focused columns, status/date filters, search box, newest first.
Detail view: slug auto-filled from title, comments editable inline.
Staff manage posts and comments from one page.
```

The same data, the same database — but the admin went from a raw dump to a working dashboard.

---

## 8. Putting It Together

```python
# blog/admin.py
from django.contrib import admin, messages

from .models import Comment, Post


class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1
    autocomplete_fields = ["author"]


@admin.action(description="Publish selected posts")
def publish_posts(modeladmin, request, queryset):
    updated = queryset.update(status="published")
    messages.success(request, f"{updated} post(s) published.")


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ["title", "status", "author", "published_at"]
    list_filter = ["status", "published_at"]
    search_fields = ["title", "body"]
    ordering = ["-published_at"]
    prepopulated_fields = {"slug": ("title",)}
    inlines = [CommentInline]
    actions = [publish_posts]

    def save_model(self, request, obj, form, change):
        if not obj.author_id:
            obj.author = request.user
        super().save_model(request, obj, form, change)
```

Design notes:

- `save_model()` sets the author for posts created in the admin — the same rule as `form_valid()` in Note 02, enforced at the admin layer.
- `autocomplete_fields` requires `search_fields` on the related model's admin — add it to the `User` admin or register a custom one.
- The admin needs a superuser to log in: `python manage.py createsuperuser`.

---

## 9. Testing the Admin

```python
from django.contrib.auth import get_user_model
from django.test import TestCase
from django.urls import reverse

from blog.models import Post

User = get_user_model()


class PostAdminTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.admin_user = User.objects.create_superuser(username="admin", password="pw")
        cls.post = Post.objects.create(title="Hello", slug="hello", status="draft")

    def test_admin_list_requires_login(self):
        response = self.client.get(reverse("admin:blog_post_changelist"))
        self.assertEqual(response.status_code, 302)

    def test_admin_list_shows_post(self):
        self.client.force_login(self.admin_user)
        response = self.client.get(reverse("admin:blog_post_changelist"))
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "Hello")

    def test_publish_action(self):
        self.client.force_login(self.admin_user)
        response = self.client.post(
            reverse("admin:blog_post_changelist"),
            {"action": "publish_posts", "_selected_action": [str(self.post.pk)]},
        )
        self.assertEqual(response.status_code, 302)
        self.post.refresh_from_db()
        self.assertEqual(self.post.status, "published")
```

- Test the admin through its named URLs (`admin:blog_post_changelist`) with `force_login`.
- Actions are tested by POSTing `action` and `_selected_action` — assert on database state.
- A trap: non-superusers need explicit permissions (`view_post`, `change_post`) to access the admin.

---

## 10. Debugging Checklist

1. Model missing from the admin — `admin.site.register()` or `@admin.register()` missing, or the app missing from `INSTALLED_APPS`.
2. `ImproperlyConfigured` on `autocomplete_fields` — the related model's admin lacks `search_fields`.
3. Inline not showing — the child model has no foreign key to the parent, or `inlines` is misspelled.
4. Action missing from the dropdown — the function is not listed in `actions`, or `@admin.action` is missing.
5. `NoReverseMatch` for admin URLs in tests — the admin URLs are not included in the root `urls.py` (`path("admin/", admin.site.urls)`).
6. Login fails — no superuser exists; run `python manage.py createsuperuser`.

---

## 11. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Registering without a `ModelAdmin` | Default admin: unusable at scale | Always write a custom `ModelAdmin` |
| Forgetting `search_fields` with `autocomplete_fields` | `ImproperlyConfigured` error | Add `search_fields` to the related admin |
| Looping `save()` in actions | Slow; skips bulk behaviour | Use `queryset.update()` |
| Building custom staff CRUD views | Weeks of work duplicating the admin | Customise the admin instead |
| Exposing the admin publicly without protection | Data breach risk | HTTPS, strong passwords, Phase 04 auth |
| Forgetting `createsuperuser` | Cannot log in to the admin | Run `python manage.py createsuperuser` |

---

## 12. Practice Exercises

- Easy: register `Post` with `list_display`, `list_filter`, and `search_fields`; browse `/admin/`.
- Easy: add `prepopulated_fields` and watch the slug fill from the title.
- Medium: add a `CommentInline` and manage comments from the post page.
- Medium: write a publish action and test it with the POST pattern from Section 9.
- Medium: add `list_editable = ["status"]` and change a status from the list view.
- Hard: combine this note with Note 05 — verify a model validation rule fires in the admin.
- Hard: build the Task Manager admin dashboard (Note 12).

---

## 13. Resources

- Django docs, [the Django admin site guide](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/)
- Django docs, [ModelAdmin reference](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/#modeladmin-objects)
- Django docs, [admin actions](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/actions/)
- Django docs, [admin inlines](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/#django.contrib.admin.TabularInline)

---

## Summary

> [!success] Key takeaways
> - Register models with a custom `ModelAdmin` — the default admin does not scale.
> - `list_display`, `list_filter`, `search_fields`, and `ordering` make the list view usable.
> - Inlines edit children on the parent page; actions run bulk operations with `queryset.update()`.
> - The admin reuses forms and model validation, so model rules apply automatically.
> - Test admin pages and actions through named URLs with `force_login`.
> - Next: Note 11 moves reusable template logic into custom tags and filters.
