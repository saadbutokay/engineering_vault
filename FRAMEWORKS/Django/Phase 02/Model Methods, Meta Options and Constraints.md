> [!abstract] Goal
> Learn how to give a model behavior (methods), configure it (the `Meta` class), and protect its data (constraints). By the end you should know which rules belong in Python, which belong in the database, and which tool validates what.

---
## 1. A Model Is Data Plus Behavior

A Django model class does three jobs:

| Job | Where it lives | Example |
|---|---|---|
| Describe the data | Fields | `title = models.CharField(...)` |
| Describe behavior | Methods and properties | `post.publish()`, `post.reading_time` |
| Describe configuration and rules | `class Meta` | `ordering`, `indexes`, `constraints` |

This note covers the second and third jobs. It follows the "fat models, thin views, dumb templates" decision: logic about one object belongs on the model, not in the view or the template.

> [!note] Running example
> We keep using the `Post` model from earlier notes. For this note we add one field, `published_at`, a nullable `DateTimeField`. Run `makemigrations` and `migrate` after adding it.

---

## 2. Model Methods

### 2.1 Built-in methods you already have

| Method | What it does |
|---|---|
| `save()` | INSERT or UPDATE this row |
| `delete()` | Delete this row (and cascade) |
| `refresh_from_db()` | Reload field values from the database |
| `full_clean()` | Run all validation (fields, `clean()`, uniqueness, constraints) |
| `get_FOO_display()` | Human label for a field with `choices` |
| `get_next_by_FOO()` / `get_previous_by_FOO()` | Neighbor rows by a date field |

### 2.2 `__str__`

Always define it. It controls how the object appears in the admin, the shell, and error messages.

```python
def __str__(self):
    return self.title
```

> [!tip]
> Keep `__str__` cheap. Never touch a related object in it (for example `self.author.username`) unless you are sure the admin and your queries will use `select_related`, or you will create N+1 queries in list pages.

### 2.3 `get_absolute_url()`

Gives each object one canonical URL. The admin uses it for the "View on site" link, and you can use it in templates and `redirect(post)`.

```python
from django.urls import reverse

def get_absolute_url(self):
    return reverse("blog:post_detail", kwargs={"slug": self.slug})
```

This assumes the `post_detail` route takes a slug. Adjust the kwargs to match your URL pattern.

### 2.4 Business methods and properties

Use a **property** for a cheap read-only value and a **method** for an action or anything with arguments.

```python
from django.utils import timezone
from django.utils.functional import cached_property


class Post(models.Model):
    # fields omitted

    @property
    def is_published(self):
        return self.status == self.Status.PUBLISHED

    @cached_property
    def reading_time(self):
        words = len(self.body.split())
        return max(1, round(words / 200))

    def publish(self):
        self.status = self.Status.PUBLISHED
        self.published_at = timezone.now()
        self.save(update_fields=["status", "published_at", "updated_at"])
```

Notes on the code above:

- `cached_property` computes once per instance and stores the result. Use it for anything non-trivial.
- A property cannot be used in `filter()` or `order_by()`. Those need real database columns or annotations.
- `update_fields` writes only the listed columns. If a field uses `auto_now` (like `updated_at`), you must include it in `update_fields` or it will not be saved.

### 2.5 Overriding `save()`

Override `save()` when something must be computed every time an object is stored, such as a slug.

```python
from django.utils.text import slugify


def save(self, *args, **kwargs):
    if not self.slug:
        self.slug = slugify(self.title)
    if self.status == self.Status.PUBLISHED and self.published_at is None:
        self.published_at = timezone.now()
    super().save(*args, **kwargs)
```

Rules for overriding `save()`:

- Always call `super().save(*args, **kwargs)`, and always do it.
- Pass `*args, **kwargs` through so `update_fields`, `using`, and `force_insert` keep working.
- If a caller passes `update_fields`, only those columns are written. A slug you set inside `save()` will be lost unless it is in the list.
- Do not send emails, call external APIs, or enqueue jobs inside `save()`. A slow or failing side effect would break every save, and the transaction may still roll back afterwards.

> [!warning] When your `save()` does NOT run
> These bypass `save()` completely, so your custom logic is skipped:
> - `QuerySet.update()`
> - `bulk_create()` and `bulk_update()`
> - Raw SQL
> - Fixtures loaded with `loaddata` (they save with `raw=True`, but `save()` of the model is not called in the usual way)
>
> Anything that **must** always hold needs a database constraint, not just a `save()` override.

### 2.6 Overriding `delete()`

The same trap applies: `QuerySet.delete()` (for example `Post.objects.filter(...).delete()`) does **not** call your model's `delete()` method. Cascades from related objects also skip it. For cleanup after deletion, prefer a signal such as `post_delete` or a service function, as discussed in the signals note.

### 2.7 `clean()` and validation

`clean()` is for rules that involve several fields of one object.

```python
from django.core.exceptions import ValidationError


def clean(self):
    super().clean()
    if self.status == self.Status.PUBLISHED and not self.body.strip():
        raise ValidationError({"body": "A published post cannot have an empty body."})
```

> [!important] `save()` does not call `clean()`
> Validation runs only when something calls `full_clean()`. `ModelForm.is_valid()` and the admin do this for you. Plain `Post.objects.create(...)` and `post.save()` do not. If you build objects in code and want validation, call `post.full_clean()` yourself before saving.

`full_clean()` runs these steps in order:

```mermaid
flowchart TD
    A["ModelForm.is_valid() or obj.full_clean()"] --> B["clean_fields(): field validators, max_length, choices"]
    B --> C["clean(): your cross-field rules"]
    C --> D["validate_unique(): unique and unique_together checks"]
    D --> E["validate_constraints(): Meta.constraints"]
    E -->|"valid, the view calls save()"| F["Your save() override"]
    F --> G["super().save()"]
    G --> H["Database enforces NOT NULL, UNIQUE, CHECK, FOREIGN KEY"]
```

The top half is friendly Python validation that produces form errors. The bottom half is the database acting as the last line of defense.

---

## 3. The `Meta` Class

`class Meta` holds options about the model as a whole, not about one field.

```python
class Post(models.Model):
    # fields and methods omitted

    class Meta:
        ordering = ["-created_at"]
        verbose_name = "post"
        verbose_name_plural = "posts"
        get_latest_by = "published_at"
        indexes = [
            models.Index(
                fields=["status", "-published_at"],
                name="blog_post_status_pub_idx",
            ),
        ]
        permissions = [
            ("publish_post", "Can publish post"),
        ]
```

### 3.1 The options you will use most

| Option | Purpose | Creates SQL change? |
|---|---|---|
| `ordering` | Default `ORDER BY` for every query | No |
| `verbose_name`, `verbose_name_plural` | Human names in the admin and forms | No |
| `get_latest_by` | Field used by `latest()` and `earliest()` | No |
| `permissions` | Extra permissions beyond add, change, delete, view | No (adds rows when you run `migrate`) |
| `default_permissions` | Which of the four default permissions to create | No |
| `default_related_name` | Default `related_name` for relations defined on this model | No |
| `db_table` | Custom table name (default is `app_model`, e.g. `blog_post`) | Yes (renames table) |
| `indexes` | Extra database indexes | Yes |
| `constraints` | Database-enforced rules | Yes |
| `managed = False` | Django will not create or alter the table | Not managed |
| `abstract = True` | Base class only, no table | No table |

> [!note]
> Options that make no SQL change still generate a migration (an `AlterModelOptions` operation) so the migration state stays in sync. That is normal.

### 3.2 `ordering`

```python
class Meta:
    ordering = ["-created_at", "title"]
```

- A leading `-` means descending.
- It applies to every query on the model, including related managers like `category.posts.all()`.
- It also decides which row `first()` and `last()` return when you did not call `order_by()`.
- It adds an `ORDER BY` even where you do not need one, which costs time on large tables. Remove it for one query with `.order_by()` (no arguments).

> [!tip]
> On big tables, many teams leave `ordering` off the model and order explicitly in each query. For small to medium projects, a default ordering is convenient and fine.

### 3.3 `get_latest_by`

```python
Post.objects.latest()      # newest by published_at
Post.objects.earliest()    # oldest by published_at
```

Without `get_latest_by`, you must pass the field every time: `latest("created_at")`. Both methods raise `DoesNotExist` if the table is empty.

### 3.4 `verbose_name`

Django guesses plural names by adding an "s". That fails for words like "Category" (it would say "Categorys"). Set it explicitly:

```python
class Category(models.Model):
    name = models.CharField(max_length=100)

    class Meta:
        verbose_name_plural = "categories"
```

### 3.5 `indexes`

```python
indexes = [
    models.Index(fields=["status", "-published_at"], name="blog_post_status_pub_idx"),
]
```

- Index names must be unique across the whole database and at most 30 characters.
- The order of fields in a composite index matters.
- This note only shows the syntax. When an index helps, how to read a query plan, and partial or functional indexes are covered in the database indexes topic later in this phase.

### 3.6 `permissions`

```python
permissions = [("publish_post", "Can publish post")]
```

Creates a custom permission you can check with `user.has_perm("blog.publish_post")`. Using permissions in views and the admin is covered in the auth phase.

### 3.7 `managed = False`

Use this when the table is created and owned outside Django, such as a legacy table or a database view. Django will read and write through the model but will never create, alter, or drop the table in migrations.

### 3.8 Legacy options to avoid

| Option | Status | Use instead |
|---|---|---|
| `unique_together` | Discouraged by the docs | `UniqueConstraint` |
| `index_together` | Removed in Django 5.1 | `Meta.indexes` |

---

## 4. Constraints

A constraint is a rule the **database** enforces. Even if a developer forgets validation, a bulk write skips `save()`, or another service writes to the same database, the rule still holds.

Constraints go in `Meta.constraints`:

```python
from django.db.models import F, Q
from django.db.models.functions import Lower


class Meta:
    constraints = [
        models.UniqueConstraint(
            Lower("title"),
            "author",
            name="blog_post_unique_lower_title_per_author",
            violation_error_message="You already have a post with this title.",
        ),
        models.CheckConstraint(
            condition=Q(status="draft") | Q(published_at__isnull=False),
            name="blog_post_published_requires_date",
            violation_error_message="A published post needs a publish date.",
        ),
    ]
```

> [!important] Use `condition=`, not `check=`
> `CheckConstraint(check=...)` was deprecated in Django 5.1. Use `condition=...` in Django 5.2 and newer.

### 4.1 `UniqueConstraint`

| Argument | Meaning |
|---|---|
| `fields=[...]` | Columns that must be unique together |
| `*expressions` | Functional uniqueness, such as `Lower("title")` |
| `name` | Required, must be unique in the database |
| `condition=Q(...)` | Partial uniqueness: only rows matching the condition count |
| `deferrable` | Check at end of transaction instead of per statement (PostgreSQL) |
| `include=[...]` | Extra columns stored in the index (mainly PostgreSQL) |
| `nulls_distinct` | Whether NULLs count as distinct values (PostgreSQL 15+ for non-default) |
| `violation_error_message` | Message shown in forms and `ValidationError` |
| `violation_error_code` | Error code (added in Django 5.0) |

Examples:

```python
# Same title not allowed twice for one author
models.UniqueConstraint(fields=["author", "title"], name="blog_post_unique_author_title")

# Only one draft per title per author, published posts are unrestricted
models.UniqueConstraint(
    fields=["author", "title"],
    condition=Q(status="draft"),
    name="blog_post_unique_draft_title",
)
```

### 4.2 `CheckConstraint`

A check constraint tests a condition on the columns of a single row.

```python
class Product(models.Model):
    price = models.DecimalField(max_digits=10, decimal_places=2)
    sale_price = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)

    class Meta:
        constraints = [
            models.CheckConstraint(
                condition=Q(price__gte=0),
                name="shop_product_price_non_negative",
            ),
            models.CheckConstraint(
                condition=Q(sale_price__isnull=True) | Q(sale_price__lt=F("price")),
                name="shop_product_sale_below_price",
            ),
        ]
```

A check constraint can only look at columns of the same row. It cannot compare against other rows or other tables.

### 4.3 Constraints and validation

Since Django 4.1, `full_clean()` also calls `validate_constraints()`. That means `ModelForm` and the admin turn a violated constraint into a normal form error, using your `violation_error_message`, instead of a crash.

Two limits to know:

- If a constraint involves a field that is **excluded** from the form (for example `author`, which you set in the view), Django skips checking that constraint during form validation. The database will still reject the bad row, so you get an `IntegrityError` at save time.
- To get friendly errors in that case, set the field on the instance and call `full_clean()` yourself, or catch `IntegrityError` and show an error message.

```python
from django.db import IntegrityError, transaction

try:
    with transaction.atomic():
        post.save()
except IntegrityError:
    form.add_error(None, "Could not save: this title is already used.")
```

The inner `atomic()` keeps the outer transaction usable after the error. Transactions are covered in depth in their own note.

### 4.4 Naming constraints in abstract bases

If the same constraint is defined on an abstract base class, use interpolation so each child gets a unique name:

```python
name="%(app_label)s_%(class)s_price_non_negative"
```

Django replaces `%(app_label)s` and `%(class)s` with real values for each concrete model. This also works for index names.

### 4.5 Adding a constraint to a table that already has data

`makemigrations` creates an `AddConstraint` operation. When you `migrate`, the database checks every existing row. If any row breaks the rule, the migration fails.

Fix it in this order:

1. Find the bad rows with a query (for example `Post.objects.filter(status="published", published_at__isnull=True)`).
2. Fix them, by a data migration or a one-off script.
3. Then add the constraint.

---

## 5. Which Tool for Which Rule

| Rule | Best tool | Why |
|---|---|---|
| Value must be a valid email, within a length, or in a set of choices | Field options and validators | Simple, per field |
| Two fields on one object must agree, with a friendly error | `clean()` | Runs in forms and admin |
| Must be true no matter how data is written | `CheckConstraint` or `UniqueConstraint` | Enforced by the database |
| Value derived from other fields on every save | `save()` override | One place for the logic |
| Rule spans multiple rows or tables | Transaction plus locking, or unique constraints | `CheckConstraint` cannot see other rows |
| Side effect after a save (email, cache clear) | Service function, `on_commit`, or a signal | Keep `save()` fast and predictable |

Most important rules deserve **both** layers: a `clean()` or form check for a good error message, and a constraint as the safety net.

```mermaid
flowchart TD
    A["New rule"] --> B{"Must it hold even for bulk writes and raw SQL?"}
    B -->|Yes| C["Database constraint"]
    B -->|No| D{"Does it involve several fields of one object?"}
    C --> E["Also add clean() for a friendly error"]
    D -->|Yes| F["clean()"]
    D -->|No| G["Field validator or field option"]
```

---

## 6. Putting It Together

```python
from django.conf import settings
from django.core.exceptions import ValidationError
from django.db import models
from django.db.models import Q
from django.db.models.functions import Lower
from django.urls import reverse
from django.utils import timezone
from django.utils.functional import cached_property
from django.utils.text import slugify


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        PUBLISHED = "published", "Published"

    title = models.CharField(max_length=200)
    slug = models.SlugField(max_length=220, unique=True, blank=True)
    body = models.TextField()
    status = models.CharField(
        max_length=10, choices=Status.choices, default=Status.DRAFT
    )
    views = models.PositiveIntegerField(default=0)
    published_at = models.DateTimeField(null=True, blank=True, editable=False)
    category = models.ForeignKey(
        "Category", null=True, blank=True,
        on_delete=models.SET_NULL, related_name="posts",
    )
    author = models.ForeignKey(
        settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name="posts",
    )
    tags = models.ManyToManyField("Tag", blank=True, related_name="posts")
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        get_latest_by = "published_at"
        indexes = [
            models.Index(
                fields=["status", "-published_at"],
                name="blog_post_status_pub_idx",
            ),
        ]
        constraints = [
            models.UniqueConstraint(
                Lower("title"),
                "author",
                name="blog_post_unique_lower_title_per_author",
                violation_error_message="You already have a post with this title.",
            ),
            models.CheckConstraint(
                condition=Q(status="draft") | Q(published_at__isnull=False),
                name="blog_post_published_requires_date",
                violation_error_message="A published post needs a publish date.",
            ),
        ]

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        return reverse("blog:post_detail", kwargs={"slug": self.slug})

    @property
    def is_published(self):
        return self.status == self.Status.PUBLISHED

    @cached_property
    def reading_time(self):
        return max(1, round(len(self.body.split()) / 200))

    def clean(self):
        super().clean()
        if self.is_published and not self.body.strip():
            raise ValidationError({"body": "A published post cannot have an empty body."})

    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        if self.is_published and self.published_at is None:
            self.published_at = timezone.now()
        super().save(*args, **kwargs)
```

Design notes:

- `published_at` is `editable=False`, so forms do not show it and `save()` fills it in. The check constraint is the safety net if some other code path sets the status without a date.
- The slug logic does not handle two titles that produce the same slug. The `unique=True` option will raise an error in that case. Adding a numeric suffix is one of the practice exercises.
- The composite index is a typical "list published posts, newest first" index.

---

## 7. Common Mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Expecting `save()` to call `clean()` | Invalid data gets stored | Call `full_clean()` or use a ModelForm |
| Putting must-always-hold rules only in `save()` | `update()` and `bulk_create()` skip them | Add a database constraint |
| Forgetting `super().save()` | Nothing is saved, no error | Always call it |
| Dropping `*args, **kwargs` in `save()` | `update_fields` and `force_insert` break | Pass them through |
| `update_fields` without `updated_at` | `auto_now` field is not updated | Include it in the list |
| Sending emails inside `save()` | Slow saves, emails sent even if the transaction rolls back | Use `transaction.on_commit()` or a service function |
| Using `check=` on `CheckConstraint` | Deprecation warning, removed in a later version | Use `condition=` |
| Duplicate constraint or index names | Migration or `check` errors | Use unique, descriptive names, or `%(class)s` interpolation |
| Adding a constraint with bad existing data | `migrate` fails | Clean the data first |
| Relying on `ordering` for big tables | Extra sorting cost on every query | Order explicitly, or call `.order_by()` to clear it |
| Using `unique_together` in new code | Legacy API, fewer features | Use `UniqueConstraint` |
| Heavy work in `__str__` | N+1 queries in the admin | Keep it to local fields |

---

## 8. Practice Exercises

- Add `published_at` to `Post`, run `makemigrations`, and read the generated migration file.
- Add the two constraints from this note. Try to break each one in the shell with `Post.objects.create(...)` and observe the `IntegrityError`.
- Call `full_clean()` on a `Post` that violates the check constraint and read the `ValidationError`.
- Prove that `Post.objects.filter(...).update(status="published")` skips your `save()` override and is stopped by the check constraint instead.
- Improve the slug logic so duplicate titles produce `my-title`, `my-title-2`, `my-title-3`.
- Add a `publish()` method that uses `update_fields`, then confirm `updated_at` changes only when you include it.
- Add `verbose_name_plural` to `Category` and check the admin sidebar.
- Add the `Product` check constraints and write a test for each using `assertRaises(IntegrityError)` inside `transaction.atomic()`.

---

## 9. Resources

- Django docs, models and model methods: https://docs.djangoproject.com/en/5.2/topics/db/models/
- Django docs, model Meta options: https://docs.djangoproject.com/en/5.2/ref/models/options/
- Django docs, constraints reference: https://docs.djangoproject.com/en/5.2/ref/models/constraints/
- Django docs, model instance reference (`save`, `full_clean`): https://docs.djangoproject.com/en/5.2/ref/models/instances/
- Django docs, indexes reference: https://docs.djangoproject.com/en/5.2/ref/models/indexes/
- Django docs, validators: https://docs.djangoproject.com/en/5.2/ref/validators/

---

## Summary

> [!success] Key takeaways
> - Models hold data, behavior (methods and properties), and configuration (`Meta`).
> - Define `__str__` and `get_absolute_url()` on every model. Keep `__str__` cheap.
> - Use `@property` for cheap reads and `@cached_property` for computed values. Neither can be used in queries.
> - Override `save()` carefully: call `super()`, pass `*args, **kwargs`, and remember `update()`, `bulk_create()`, and raw SQL skip it.
> - `save()` does not validate. `full_clean()`, ModelForms, and the admin do, in this order: fields, `clean()`, uniqueness, constraints.
> - `Meta` controls ordering, names, `get_latest_by`, indexes, permissions, and table behavior. Most options produce a migration even when no SQL changes.
> - Use `UniqueConstraint` and `CheckConstraint(condition=...)` for rules that must always hold. Give each a unique name.
> - Constraints are also checked during `full_clean()`, but constraints on fields excluded from a form are skipped there. Catch `IntegrityError` or validate manually.
> - Use both layers for important rules: `clean()` for friendly errors, a constraint as the safety net.
> - Clean existing data before adding a constraint to a populated table.

---