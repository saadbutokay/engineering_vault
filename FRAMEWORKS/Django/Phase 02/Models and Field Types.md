> [!abstract] Goal
> Understand what a Django model is and how it maps to a database table. Pick the right field type for each piece of data, and use the common field options (`null`, `blank`, `default`, `choices`, `unique`) correctly. By the end you can design a clean single-table model, such as the blog `Post`, that replaces the in-memory `POSTS` list used in Phase 01.

---
## 1. What Is a Model?

A **model** is a Python class that describes one kind of data in your application. Django turns it into a database table.

| Python side | Database side |
|---|---|
| Model class (`Post`) | Table (`blog_post`) |
| Class attribute that is a field (`title`) | Column (`title`) |
| Model instance (`Post(title="Hi")`) | Row |
| Field type (`CharField`) | Column type (`varchar`) |
| Field options (`null=True`) | Column constraints (`NULL`) |

You describe the data in Python and Django generates the SQL. You rarely write `CREATE TABLE` yourself.

```mermaid
flowchart LR
    A["Model class in models.py"] --> B["makemigrations"]
    B --> C["Migration file"]
    C --> D["migrate"]
    D --> E[("Database table")]
    F["Model instance"] <-->|"ORM"| E
```

> [!note]
> The `makemigrations` and `migrate` commands are covered in the next topic. In this note we focus on how to write the model itself.

### 1.1 Why models matter

- A model is the **single source of truth** for the shape of your data.
- The admin, forms, serializers and queries are all built from it.
- Mistakes in models are the most expensive to fix later, because changing a column on a table with real data needs a migration.

---

## 2. Your First Model

Replace the in-memory `POSTS` list from Phase 01 with a real model.

```python
# blog/models.py
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(max_length=200, unique=True)
    body = models.TextField()
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.title
```

### 2.1 Requirements before a model does anything

- The app must be listed in `INSTALLED_APPS` (for example `"blog"`, or `"blog.apps.BlogConfig"`).
- The model must live in the app's `models.py` (or a `models/` package that exports it).
- A migration must be created and applied. Without it the table does not exist.

### 2.2 The automatic primary key

You did not declare an `id`, yet every row has one. Django adds it automatically:

```python
id = models.BigAutoField(primary_key=True)
```

The type comes from the `DEFAULT_AUTO_FIELD` setting, which `startproject` sets to `"django.db.models.BigAutoField"`. You only declare your own primary key if you have a real reason (for example a UUID).

> [!tip]
> Each model has exactly one primary key. If you mark a different field with `primary_key=True`, Django skips the automatic `id`.

---

## 3. Field Types

A field type decides three things: the **database column type**, the **Python type** you get back, and the **default validation and form widget**.

### 3.1 Text

| Field | Use for | Notes |
|---|---|---|
| `CharField` | Short text: names, titles | `max_length` is required |
| `TextField` | Long text: article bodies, descriptions | No length limit enforced by the database |
| `SlugField` | URL-friendly text (`my-first-post`) | Letters, numbers, hyphens, underscores. Indexed by default |
| `EmailField` | Email addresses | A `CharField` with email validation |
| `URLField` | Web addresses | A `CharField` with URL validation (default `max_length=200`) |

### 3.2 Numbers

| Field | Use for | Notes |
|---|---|---|
| `IntegerField` | Whole numbers | Roughly -2.1 billion to 2.1 billion |
| `BigIntegerField` | Very large whole numbers | 64-bit |
| `SmallIntegerField` | Small whole numbers | 16-bit |
| `PositiveIntegerField` | Counts that can't be negative | Adds a check constraint |
| `FloatField` | Scientific measurements | Binary floating point. **Never use for money** |
| `DecimalField` | Money, exact values | Needs `max_digits` and `decimal_places` |

### 3.3 Dates and times

| Field | Python type | Use for |
|---|---|---|
| `DateField` | `datetime.date` | Birthdays, publish dates |
| `DateTimeField` | `datetime.datetime` | Timestamps |
| `TimeField` | `datetime.time` | Opening hours |
| `DurationField` | `datetime.timedelta` | Lengths of time |

### 3.4 Other common types

| Field | Use for | Notes |
|---|---|---|
| `BooleanField` | True/False flags | Give it a `default` |
| `UUIDField` | Unique identifiers | Often with `default=uuid.uuid4` |
| `JSONField` | Flexible structured data | Stored as JSON; queryable on most databases |
| `FileField` | Uploaded files | Stores the **path**, not the file contents |
| `ImageField` | Uploaded images | Requires the Pillow package |
| `GenericIPAddressField` | IPv4/IPv6 addresses | |
| `BinaryField` | Raw bytes | Rarely a good idea |

### 3.5 Relationship fields (preview)

`ForeignKey`, `ManyToManyField` and `OneToOneField` link models together. They are a topic of their own and come after migrations.

### 3.6 Choosing a field: quick decision guide

```mermaid
flowchart TD
    A["What kind of data?"] --> B{"Text?"}
    B -->|"Short, bounded"| C["CharField"]
    B -->|"Long, free-form"| D["TextField"]
    B -->|"URL part"| E["SlugField"]
    A --> F{"Number?"}
    F -->|"Whole"| G["IntegerField family"]
    F -->|"Money or exact"| H["DecimalField"]
    F -->|"Approximate"| I["FloatField"]
    A --> J{"Date or time?"}
    J --> K["DateField / DateTimeField"]
    A --> L{"File?"}
    L --> M["FileField / ImageField"]
```

---

## 4. Field Options

Options are keyword arguments that apply to (almost) every field type.

| Option | Meaning | Default |
|---|---|---|
| `null` | Allow `NULL` in the **database** | `False` |
| `blank` | Allow empty in **validation** (forms, admin) | `False` |
| `default` | Value used when none is given | none |
| `choices` | Restrict to a set of values | none |
| `unique` | No two rows may share this value | `False` |
| `db_index` | Create a database index | `False` |
| `primary_key` | Use this field as the primary key | `False` |
| `editable` | Show in forms and admin | `True` |
| `help_text` | Hint shown in forms and admin | empty |
| `verbose_name` | Human-readable label | derived from field name |
| `validators` | Extra validation functions | none |
| `db_column` | Custom column name | field name |

### 4.1 `null` vs `blank`

These two are confused constantly. They do different jobs.

- `null=True` is about the **database**. The column may store `NULL`.
- `blank=True` is about **validation**. The form or `full_clean()` accepts an empty value.

| Field kind | Optional field setting | Why |
|---|---|---|
| `CharField`, `TextField`, `SlugField`, `EmailField` | `blank=True` only | Empty is stored as `""`. Two ways to say "no value" (`""` and `NULL`) is a source of bugs |
| `IntegerField`, `DecimalField`, `DateField`, `DateTimeField`, `UUIDField` | `null=True, blank=True` | The empty string is not a valid value for these types |
| `BooleanField` | `default=...` | In modern Django use a default. For three states, use `null=True` |
| `ForeignKey` | `null=True, blank=True` | Same reasoning as numbers |

> [!warning]
> The one common exception: an optional text field that also needs `unique=True`. Several `""` values would collide, so use `null=True, blank=True, unique=True` (multiple `NULL`s are allowed in a unique column).

### 4.2 `default`

```python
class Post(models.Model):
    views = models.PositiveIntegerField(default=0)
    tags_cache = models.JSONField(default=list)       # callable: a new list per row
    published_at = models.DateTimeField(default=timezone.now)  # no parentheses
```

> [!danger]
> Two classic bugs:
> - `default=[]` or `default={}` shares **one** mutable object. Use `default=list` / `default=dict`.
> - `default=timezone.now()` calls the function **once at import time**, so every row gets the server start time. Pass the function itself: `default=timezone.now`.

### 4.3 `unique` and `db_index`

- `unique=True` creates a unique constraint and an index. It enforces the rule at the database level, which is the only place it can be reliably enforced.
- `db_index=True` speeds up lookups and sorting on that column. Add it to fields you filter by often. Do not index everything, because each index slows writes and uses disk.

### 4.4 `help_text` and `verbose_name`

```python
title = models.CharField(
    "post title",                       # verbose_name as first positional argument
    max_length=200,
    help_text="Shown in the browser tab and in search results.",
)
```

(`ForeignKey`, `ManyToManyField` and `OneToOneField` take the related model as their first argument, so for those use `verbose_name=` as a keyword.)

---

## 5. Fields in Detail

### 5.1 `CharField` and `TextField`

```python
title = models.CharField(max_length=200)   # max_length required
body = models.TextField()                  # no max_length needed
```

`max_length` is enforced by validation and by the column type on databases that respect it. A `TextField` can also take `max_length`, but that only affects the form widget, not the database.

### 5.2 `DecimalField` for money

```python
price = models.DecimalField(max_digits=8, decimal_places=2)   # up to 999999.99
```

- `max_digits` is the total number of digits.
- `decimal_places` is how many of them come after the point.
- You get back Python `Decimal` objects. Build them from strings (`Decimal("19.99")`), not floats.

> [!warning]
> `0.1 + 0.2` is `0.30000000000000004` with floats. Never store prices, balances or anything legal or financial in a `FloatField`.

### 5.3 Dates and timestamps

```python
created_at = models.DateTimeField(auto_now_add=True)   # set once, on insert
updated_at = models.DateTimeField(auto_now=True)       # set on every save()
published_at = models.DateTimeField(null=True, blank=True)
```

| Option | Behavior | Catch |
|---|---|---|
| `auto_now_add=True` | Set to now when the row is first created | Field becomes non-editable |
| `auto_now=True` | Set to now every time `save()` runs | **Not** updated by `QuerySet.update()` or `bulk_update()` |
| `default=timezone.now` | Default, but editable | Use this when you need to set the value manually |

Keep `USE_TZ = True` in settings. Django then stores timestamps in UTC and gives you timezone-aware datetimes. Use `django.utils.timezone.now()` instead of `datetime.now()`.

### 5.4 `SlugField`

```python
slug = models.SlugField(max_length=200, unique=True)
```

A slug is the readable part of a URL (`/blog/my-first-post/`). Generate it from the title with `django.utils.text.slugify`:

```python
from django.utils.text import slugify

class Post(models.Model):
    ...
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
```

> [!note]
> This simple version can collide when two posts share a title (the `unique=True` constraint will raise an error). Handling collisions is a good practice exercise below.

### 5.5 `UUIDField`

```python
import uuid

public_id = models.UUIDField(default=uuid.uuid4, editable=False, unique=True)
```

Useful when ids appear in URLs and you do not want them to be guessable or sequential.

### 5.6 `JSONField`

```python
settings_blob = models.JSONField(default=dict, blank=True)
```

Good for genuinely flexible data such as third-party payloads or user preferences. If you find yourself always reading the same keys, they should probably be real columns.

### 5.7 `FileField` and `ImageField`

```python
cover = models.ImageField(upload_to="covers/%Y/%m/", blank=True)
attachment = models.FileField(upload_to="attachments/", blank=True)
```

- The database stores only the **relative path**. The file itself goes to `MEDIA_ROOT` (or whichever storage is configured), as covered in the static and media files topic.
- `ImageField` needs Pillow: `pip install Pillow`.
- `upload_to` can contain `strftime` patterns or be a function.

---

## 6. Choices

Use `TextChoices` (or `IntegerChoices`) to restrict a field to a fixed set of values.

```python
class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        PUBLISHED = "published", "Published"
        ARCHIVED = "archived", "Archived"

    status = models.CharField(
        max_length=10,
        choices=Status.choices,
        default=Status.DRAFT,
    )
```

Using it:

```python
post.status = Post.Status.PUBLISHED
post.status                     # "published"
post.get_status_display()       # "Published"
Post.Status.choices             # [("draft", "Draft"), ...]
```

In a template: `{{ post.get_status_display }}`.

| Part | Stored in database | Shown to humans |
|---|---|---|
| `"published"` | Yes | No |
| `"Published"` | No | Yes |

> [!important]
> `choices` is enforced by **validation** (forms, admin, `full_clean()`), not by the database. Plain `save()` will happily store `"nonsense"`. A database `CheckConstraint` is how you enforce it at the lowest level (covered with constraints later in this phase).

Django 5.0 and newer also accept a dictionary or a callable for `choices`, but the `TextChoices` enum style stays the clearest for most code.

---

## 7. Model Methods and the `Meta` Class

### 7.1 Useful methods

```python
from django.urls import reverse

class Post(models.Model):
    ...

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        return reverse("blog:post_detail", kwargs={"slug": self.slug})

    @property
    def is_draft(self):
        return self.status == self.Status.DRAFT
```

| Method | Purpose |
|---|---|
| `__str__` | Readable name in the shell, admin and logs. **Always define it** |
| `get_absolute_url` | Canonical URL of one object. Used by the admin "View on site" link, redirects, templates and sitemaps |
| `@property` | Computed value that reads like a field but is not stored |
| `save()` override | Hook for setting derived fields before writing (keep it small) |

This matches the earlier guideline: put data logic in the model, keep views thin and templates dumb.

### 7.2 The inner `Meta` class

`Meta` holds options about the model itself rather than any one field.

```python
class Post(models.Model):
    ...

    class Meta:
        ordering = ["-created_at"]
        verbose_name = "post"
        verbose_name_plural = "posts"
        indexes = [
            models.Index(fields=["status", "-created_at"]),
        ]
```

| Option | Effect |
|---|---|
| `ordering` | Default order for queries (`-` means descending) |
| `verbose_name`, `verbose_name_plural` | Names in the admin |
| `db_table` | Override the table name (default is `appname_modelname`) |
| `indexes` | Multi-column or custom indexes |
| `constraints` | Database-level rules (`UniqueConstraint`, `CheckConstraint`) |
| `abstract` | Make this a base class with no table of its own |

> [!tip]
> A default `ordering` adds an `ORDER BY` to every query on the model, even where you do not need one. It is convenient for small projects. On large tables prefer ordering explicitly in the queries that need it.

### 7.3 Reusing fields with an abstract base model

Nearly every table wants timestamps. Define them once:

```python
# core/models.py
from django.db import models


class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
```

```python
# blog/models.py
from core.models import TimeStampedModel


class Post(TimeStampedModel):
    title = models.CharField(max_length=200)
    ...
```

`abstract = True` means no table is created for `TimeStampedModel`. Its fields are copied into each child's table.

---

## 8. Validation

> [!warning]
> `save()` does **not** run validation. `Post(title="x" * 5000).save()` skips Django's `max_length` check and may fail only when the database complains (or silently succeed on SQLite).

Validation runs when you call it, or when a `ModelForm` or the admin does it for you.

```python
from django.core.exceptions import ValidationError
from django.core.validators import MinValueValidator, MaxValueValidator

class Review(models.Model):
    rating = models.PositiveSmallIntegerField(
        validators=[MinValueValidator(1), MaxValueValidator(5)],
    )

review = Review(rating=9)
try:
    review.full_clean()          # runs field, clean() and uniqueness checks
except ValidationError as e:
    print(e.message_dict)
```

| Method | What it does |
|---|---|
| `clean_fields()` | Checks each field (type, `max_length`, `blank`, `choices`, validators) |
| `clean()` | Hook for rules that involve several fields. You override it |
| `validate_unique()` | Checks `unique` constraints with a query |
| `full_clean()` | Runs all three |

Rule of thumb: **forms and the admin validate for you; scripts and the shell do not.** Validate user input at the form layer and protect the data with database constraints.

---

## 9. What Django Generates

You can see the SQL behind a model once a migration exists:

```bash
python manage.py makemigrations blog
python manage.py sqlmigrate blog 0001
```

For the `Post` model on SQLite, the output looks roughly like this:

```sql
CREATE TABLE "blog_post" (
    "id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "title" varchar(200) NOT NULL,
    "slug" varchar(200) NOT NULL UNIQUE,
    "body" text NOT NULL,
    "is_published" bool NOT NULL,
    "created_at" datetime NOT NULL,
    "updated_at" datetime NOT NULL
);
```

Things to notice:

- The table name is `blog_post`: app label + `_` + lowercase model name.
- `NOT NULL` is the default because `null=False` is the default.
- Column types differ per database (`varchar`, `text`, `bool` here, but `boolean` on PostgreSQL). Django hides that.

---

## 10. A Quick Look in the Shell

After migrating, try your model interactively. The full ORM comes later in this phase.

```bash
python manage.py shell
```

```python
>>> from blog.models import Post
>>> p = Post(title="Hello", slug="hello", body="First post")
>>> p.save()
>>> p.id
1
>>> p.created_at
datetime.datetime(2025, 1, 10, 9, 30, 12, tzinfo=datetime.timezone.utc)
>>> Post.objects.count()
1
>>> Post.objects.get(slug="hello")
<Post: Hello>
```

`Post.objects` is the default **manager**, the entry point for queries. The `<Post: Hello>` output comes from your `__str__`.

---

## 11. Design Guidelines

| Guideline | Reason |
|---|---|
| Singular, `CapWords` model names (`Post`, not `Posts`) | A model is one row. Django pluralizes in the admin |
| `snake_case` field names | Matches Python and SQL conventions |
| Avoid `null=True` on text fields | One representation of "empty" |
| Use `DecimalField` for money | Exact arithmetic |
| Set `max_length` generously but deliberately | Cheap to allow, annoying to raise later |
| Add `created_at` and `updated_at` everywhere | You will want them for debugging and sorting |
| Prefer explicit `choices` over free text for fixed sets | Consistent data, easy filtering |
| Do not store derived data you can compute | Duplicated data drifts out of sync |
| Think about uniqueness at design time | Cleaning duplicate data later is painful |

> [!important]
> Model changes after the project has real data need migrations, and some of them (such as making a column `NOT NULL` or shortening `max_length`) can fail on existing rows. Spending ten minutes on the design now saves hours later.

---

## 12. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Forgetting `max_length` on `CharField` | System check error on startup | Always set it |
| Using `FloatField` for prices | Rounding errors | `DecimalField` |
| `null=True` on `CharField` | Two kinds of empty (`""` and `NULL`) | `blank=True` only |
| `blank=True` on an `IntegerField` without `null=True` | Form accepts empty, database save fails | Add `null=True` |
| `default=[]` or `default={}` | One shared mutable object | `default=list` / `default=dict` |
| `default=timezone.now()` | Value frozen at import time | `default=timezone.now` |
| Not adding the app to `INSTALLED_APPS` | Model ignored, no migration created | Add it |
| Editing the model but not running `makemigrations` and `migrate` | "no such table/column" errors | Run both after every model change |
| Assuming `save()` validates | Bad data reaches the database | Use forms or `full_clean()` |
| Expecting `auto_now` to change after `QuerySet.update()` | `updated_at` stays old | Set it explicitly in the `update()` call |
| Renaming a field and expecting the data to follow | Django may see it as drop plus add | Answer "yes" when `makemigrations` asks if it was a rename, or use `RenameField` |
| Storing uploaded files in the database | Slow, huge database | `FileField` or `ImageField` stores the path only |
| Forgetting `__str__` | Objects show as `Post object (1)` | Define it |
| Putting `choices` strings all over the code | Typos, no single source | Use `TextChoices` |

---

## 13. Practice Exercises

- Write a `Book` model with title, author name, ISBN (13 characters, unique), page count, price (exact decimal), publication date, and a cover image that is optional.
- Add a `Status` `TextChoices` to `Post` with draft, published, archived. Show `get_status_display()` in a template.
- Create an abstract `TimeStampedModel` and make `Post` inherit from it. Confirm in `sqlmigrate` that no table exists for the abstract class.
- Improve the slug generation in `Post.save()` so duplicate titles produce `my-title`, `my-title-2`, `my-title-3`.
- Create an `Event` model with `starts_at` and `ends_at`. Override `clean()` so that an end before the start raises a `ValidationError`, then trigger it with `full_clean()` in the shell.
- Build a `Product` model with `DecimalField` price and a `PositiveIntegerField` stock. Add validators so the price cannot be negative.
- In the shell, create a `Post` with a 500-character title on SQLite, then call `full_clean()` on it. Compare what `save()` allowed with what validation reports.
- Run `python manage.py sqlmigrate` for each model above and write down which Python option produced which SQL clause.

---

## 14. Resources

- Django docs, Models topic guide: https://docs.djangoproject.com/en/5.2/topics/db/models/
- Django docs, Model field reference: https://docs.djangoproject.com/en/5.2/ref/models/fields/
- Django docs, Model `Meta` options: https://docs.djangoproject.com/en/5.2/ref/models/options/
- Django docs, Model instance reference (`save`, `full_clean`, `__str__`): https://docs.djangoproject.com/en/5.2/ref/models/instances/
- Django docs, Validators: https://docs.djangoproject.com/en/5.2/ref/validators/
- Django docs, Writing your first app, part 2 (models): https://docs.djangoproject.com/en/5.2/intro/tutorial02/
- Django docs, Database notes (per-database behavior): https://docs.djangoproject.com/en/5.2/ref/databases/
- Python docs, `decimal` module: https://docs.python.org/3/library/decimal.html

---

## Summary

> [!success] Key takeaways
> - A model is a Python class that maps to a table. Fields map to columns and instances map to rows. Django adds a `BigAutoField` `id` primary key automatically.
> - Pick the field type for the meaning of the data: `CharField` for short text, `TextField` for long text, `DecimalField` for money, `DateTimeField` for timestamps, `SlugField` for URL parts, `UUIDField` for opaque ids, `FileField` and `ImageField` for uploads.
> - `null` controls the database and `blank` controls validation. For text fields use `blank=True` alone. For numbers, dates and foreign keys use both.
> - Pass callables for mutable or dynamic defaults: `default=list`, `default=timezone.now`, never `[]` or `timezone.now()`.
> - Use `TextChoices` for fixed sets of values. They are validated by forms and the admin, not by the database.
> - Always define `__str__` and usually `get_absolute_url`. Use `Meta` for ordering, names, indexes and constraints, and an abstract base model for shared fields like timestamps.
> - `save()` does not validate. Rely on forms, the admin, `full_clean()` and database constraints.
> - Model design is hard to change once data exists, so think about types, uniqueness and optional fields up front.

---