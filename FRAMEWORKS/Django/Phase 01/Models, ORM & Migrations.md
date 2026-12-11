Welcome to the most important module in Django backend engineering.

We stored our blog posts in a Python dictionary (`MOCK_POSTS`). If you restarted the server, any new data vanished. Now, we replace temporary memory with permanent **Relational Database Tables** powered by **Django Models**, **Migrations**, and the **Django ORM**.

---
## 1. Django Models, Field Types & Field Arguments

A **Django Model** is a Python class that inherits from `django.db.models.Model`.

*   **Each Model class** represents **one table** in your database.
*   **Each class attribute** represents **one column (field)** in that table.
*   **Each object instance** of that class represents **one row (record)** in that table.

```
Python Code (blog/models.py)                 Database Table (blog_post)
┌──────────────────────────────────┐         ┌────┬───────────────┬──────────────┐
│ class Post(models.Model):        │  ORM    │ id │ title         │ is_published │
│     title = models.CharField(..) │ ──────► ├────┼───────────────┼──────────────┤
│     is_published = models.Bool.. │         │ 1  │ "Django 5.2"  │ true         │
└──────────────────────────────────┘         └────┴───────────────┴──────────────┘
```

*(Note: Notice how Django automatically names the database table `<app_name>_<model_name>`, e.g., `blog_post`!)*

---
### 1. Essential Field Types

Here are the core field types you will use in 99% of industrial Django applications:

| Django Field | SQL Equivalent | Python Type | Use Case & Required Arguments |
| :--- | :--- | :--- | :--- |
| **`BigAutoField`** | `BIGINT PRIMARY KEY` | `int` | **Added automatically** as `id` to every model unless you specify `primary_key=True` on another field. |
| **`CharField`** | `VARCHAR(n)` | `str` | Short strings (titles, names, codes). **Requires `max_length=n`**. |
| **`TextField`** | `TEXT` | `str` | Long text of unlimited length (article bodies, descriptions, comments). |
| **`SlugField`** | `VARCHAR(n)` (Indexed) | `str` | URL-safe strings (`"django-5-2-guide"`). Defaults to `max_length=50` and automatically creates a DB index. |
| **`EmailField`** | `VARCHAR(254)` | `str` | A `CharField` that automatically validates email format using `EmailValidator`. |
| **`IntegerField`** | `INTEGER` | `int` | Whole numbers (`-2,147,483,648` to `2,147,483,647`). Also `PositiveIntegerField` (`>= 0`) and `BigIntegerField`. |
| **`DecimalField`** | `NUMERIC(p, s)` | `Decimal` | **Mandatory for money/currency!** Requires `max_digits` (total digits) and `decimal_places` (digits after `.`). E.g., `max_digits=10, decimal_places=2` stores up to `99,999,999.99`. |
| **`BooleanField`** | `BOOLEAN` | `bool` | `True` or `False`. (If you need `True`, `False`, or `None`, use `BooleanField(null=True)`). |
| **`DateField`** | `DATE` | `datetime.date` | Calendar date (`2025-05-10`). |
| **`DateTimeField`** | `TIMESTAMPTZ` | `datetime.datetime` | Exact timestamp with timezone (`2025-05-10 14:30:00+00:00`). |
| **`UUIDField`** | `UUID` / `CHAR(32)` | `uuid.UUID` | Universally Unique Identifier (`default=uuid.uuid4, editable=False`). Great for public-facing IDs so competitors can't guess your user count! |
| **`ImageField`** | `VARCHAR(100)` | `ImageFieldFile` | Stores the relative file path in the DB (e.g., `"posts/cover.jpg"`) while saving the actual image file in `MEDIA_ROOT`. *(Requires `pip install Pillow`)*. |

---

### 2. Field Arguments (And the Famous `null=True` vs `blank=True` Rule!)

Every field accepts keyword arguments that control database constraints and form/admin validation:

#### The #1 Django Interview Question: `null=True` vs. `blank=True`

*   **`null=True` is for the DATABASE (SQL level):**
    *   By default, Django sets `null=False` (`NOT NULL` in SQL) on every column.
    *   Setting `null=True` tells the database: *"This column is allowed to store `NULL` (Python `None`)."*
*   **`blank=True` is for VALIDATION (Forms & Django Admin level):**
    *   By default, Django sets `blank=False`, meaning forms require the user to fill in the field.
    *   Setting `blank=True` tells Django Forms/Admin: *"A user is allowed to leave this input field empty when submitting a form."*

#### Critical Industrial Rule: Never Use `null=True` on `CharField` or `TextField`

Why? In Python/SQL, if you put `null=True, blank=True` on a `CharField`, your database now has **two different representations for "no data"**: `NULL` and the empty string `""`!

*   **For Text Fields (`CharField`, `TextField`, `EmailField`, `SlugField`):** Making a text field optional uses **`blank=True` ONLY** (keep `null=False`). Empty values are stored consistently as `""`.
    *   *One Exception:* If a text field is both optional AND `unique=True` (e.g., an optional `phone_number`), you *must* use `unique=True, null=True, blank=True` because SQL allows multiple `NULL`s in a `UNIQUE` column, but rejects multiple empty strings `""`!
*   **For Non-Text Fields (`IntegerField`, `DecimalField`, `DateTimeField`, `ForeignKey`):** Making them optional requires **BOTH `null=True, blank=True`** (because `""` is not a valid integer or date in SQL!).

#### Other Essential Field Arguments

*   **`default` vs. `db_default`**:
    *   `default="draft"`: Django assigns `"draft"` in Python memory when creating a model instance. Supports callables like `default=uuid.uuid4` or `default=timezone.now` *(Note: pass the function `timezone.now` **without** parentheses `()`, otherwise it evaluates only once when the server starts!)*.
    *   **`db_default` `[Django 5.0+ / 5.2 LTS / 6.0]`:** Writes a true SQL `DEFAULT` clause into the database schema itself (e.g., `views_count = models.PositiveIntegerField(db_default=0)`).
*   **`unique=True`**: Enforces a SQL `UNIQUE` constraint (and automatically creates a database index on that column).
*   **`db_index=True`**: Creates a B-Tree index on the column so `.filter()` and `.order_by()` queries run in `O(log N)` time instead of scanning the entire table.
*   **`auto_now_add=True` vs. `auto_now=True`** (Used on `DateTimeField` / `DateField`):
    *   `auto_now_add=True`: Sets the timestamp **once** when the row is first created (`created_at`).
    *   `auto_now=True`: Updates the timestamp **every single time** `.save()` is called on the model (`updated_at`).
*   **`choices` (Using `models.TextChoices` / `models.IntegerChoices`)**:
    restricts a field to a fixed set of valid values and gives you clean Python enum constants:

```python
from django.db import models

class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "DF", "Draft"          # ("DB_VALUE", "Human-Readable Label")
        PUBLISHED = "PB", "Published"
        ARCHIVED = "AR", "Archived"

    status = models.CharField(
        max_length=2,
        choices=Status,                # [Django 5.0+ / 5.2 LTS] Pass the class directly!
        default=Status.DRAFT,
    )
    # In Python, you can now write:
    # post.status == Post.Status.PUBLISHED  (clean, no magic strings!)
    # post.get_status_display()             (returns "Published")
```

#### Version Flag: `[Django 5.0+ / 5.2 LTS]` Passing `choices`

In **Django 5.2 LTS and 6.0**, you can pass the `TextChoices` class directly (`choices=Status`) or even a plain Python dictionary (`choices={"DF": "Draft", "PB": "Published"}`). In Django 4.2 and earlier, you had to write `choices=Status.choices`.

---

## 2. Database Relationships in Code

In Phase 1 and 2.0, we learned the three relational database relationships (`1:N`, `1:1`, `M:N`). Now let's see how to write them in Django and how to navigate them in **both directions** using **`related_name`**.

### 1. `ForeignKey` (One-to-Many / `1:N`)

Remember: **The `ForeignKey` always goes on the "Many" model.**

*   One `Category` has many `Posts`. → `Post` gets `category = models.ForeignKey(Category, ...)`.
*   One `User` (Author) writes many `Posts`. → `Post` gets `author = models.ForeignKey(settings.AUTH_USER_MODEL, ...)`.

#### `on_delete` Rules (Mandatory on Every `ForeignKey` and `OneToOneField`)

1.  **`models.CASCADE`**: When the parent (`User`) is deleted, automatically delete all their child records (`Posts`).
2.  **`models.PROTECT`**: Prevent deletion of the parent (`Category`) if any `Post` still points to it (raises `ProtectedError`).
3.  **`models.RESTRICT`**: Similar to `PROTECT`, but allows deletion if the child objects are also being deleted in the same transaction via another `CASCADE` path.
4.  **`models.SET_NULL`**: If the parent is deleted, set the Foreign Key column on the child to `NULL` (**Requires `null=True` on the `ForeignKey`!**).
5.  **`models.SET_DEFAULT`**: If the parent is deleted, set the Foreign Key to its `default` value (**Requires `default=...` on the `ForeignKey`!**).

---

### 2. Mastering `related_name` (Forward vs. Reverse Lookups)

This is one of the most important concepts in the Django ORM.

Suppose `Post` has a ForeignKey to `Category`:

```python
class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(
        Category,
        on_delete=models.PROTECT,
        related_name="posts",  # <-- Look what this unlocks on Category!
    )
```

```
                 FORWARD LOOKUP (post.category)
        ┌──────────────────────────────────────────────┐
        │                                              ▼
┌──────────────────────┐                      ┌──────────────────────┐
│  Post (Many)         │                      │  Category (One)      │
│  category = FK(...)  │                      │  name = "Backend"    │
└──────────────────────┘                      └──────────────────────┘
        ▲                                              │
        └──────────────────────────────────────────────┘
                 REVERSE LOOKUP (category.posts.all())
                 (Controlled by related_name="posts"!)
```

*   **Forward Lookup (`Post` → `Category`):** Since `category` is defined directly on `Post`, you simply write `my_post.category.name`.
*   **Reverse Lookup (`Category` → all its `Posts`):** `Category` does not have a `posts` attribute written in its class body!
    *   If you **omit `related_name`**, Django invents a clunky default name by appending `_set`: `my_category.post_set.all()`.
    *   If you **explicitly set `related_name="posts"`**, you get a crystal-clear, Pythonic reverse attribute: **`my_category.posts.all()`**!
    *   **Industrial Best Practice:** **Always** set an explicit, plural `related_name` on every `ForeignKey` and `ManyToManyField`! (And if you ever want to disable reverse lookup completely, set `related_name="+"`).

---

### 3. `OneToOneField` (One-to-One / `1:1`)

A `OneToOneField` is identical to a `ForeignKey(..., unique=True)`, except the reverse lookup returns a **single object** directly (`user.profile`) instead of a manager (`user.profiles.all()`):

```python
from django.conf import settings
from django.db import models

class AuthorProfile(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="author_profile",
    )
    bio = models.TextField(blank=True)
    website = models.URLField(blank=True)

# Usage:
# Forward: profile.user.username
# Reverse: user.author_profile.bio
```

---

### 4. `ManyToManyField` (Many-to-Many / `M:N`) & Custom `through` Models

#### Case A: Simple Many-to-Many (Django Auto-Creates the Junction Table)

If a `Post` has many `Tags` and a `Tag` belongs to many `Posts`, and you don't need to store extra columns on the relationship itself:

```python
class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(max_length=50, unique=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    # Put ManyToManyField on whichever model feels most natural to edit (Post), NOT both!
    tags = models.ManyToManyField(Tag, related_name="posts", blank=True)

# Usage:
# Forward: post.tags.all()  |  post.tags.add(tag1, tag2)  |  post.tags.remove(tag1)
# Reverse: tag.posts.all()
```

#### Case B: Custom `through` Model (When the Relationship Has Extra Columns!)

What if you are building a Course Platform where a `Student` enrolls in a `Course` (`M:N`), **AND** you need to store **when they enrolled** (`enrolled_at`) and **their final grade** (`grade`)?

You define the junction table explicitly as a Django Model and pass **`through="Enrollment"`**:

```python
class Course(models.Model):
    title = models.CharField(max_length=200)

class Student(models.Model):
    name = models.CharField(max_length=150)
    courses = models.ManyToManyField(
        Course,
        through="Enrollment",
        related_name="students",
    )

class Enrollment(models.Model):
    # [Django 5.2 LTS+] Composite Primary Key on (student_id, course_id)!
    pk = models.CompositePrimaryKey("student_id", "course_id")

    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    grade = models.CharField(max_length=2, blank=True)
```

#### Version Flag: `[Django 5.2 LTS+]` `models.CompositePrimaryKey`

*   **In Django 5.2 LTS and Django 6.0:** You can use `pk = models.CompositePrimaryKey("student_id", "course_id")` on join/through tables so the database uses `(student_id, course_id)` as the true Primary Key without needing a redundant auto-incrementing `id` column! *(Note: Models using `CompositePrimaryKey` currently cannot be registered directly as editable standalone models in the Django Admin, though they work great in ORM queries: `Enrollment.objects.get(pk=(student.id, course.id))`)*.
*   *Alternative on Django 5.2 LTS (and required if editing `Enrollment` in the Django Admin):* Keep the standard `id` Primary Key and add a `UniqueConstraint` inside `class Meta`:

    ```python
    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["student", "course"],
                name="unique_student_course_enrollment",
            )
        ]
    ```

---

## 3. Migrations: How Django Tracks Schema Changes

In Django, you **never** log into PostgreSQL or SQLite and type `ALTER TABLE blog_post ADD COLUMN views INT` manually.

Instead, Django uses a version-control system for your database schema called **Migrations**.

```
┌──────────────────────┐   1. makemigrations   ┌───────────────────────────────┐
│  blog/models.py      │ ────────────────────► │ blog/migrations/0001_...py    │
│  (Python Classes)    │   Generates Blueprint │ (Migration Plan in Git)       │
└──────────────────────┘                       └───────────────┬───────────────┘
                                                               │ 2. migrate
                                                               │ Executes SQL!
                                                               ▼
                                               ┌───────────────────────────────┐
                                               │ Database (SQLite / Postgres)  │
                                               │ + django_migrations log table │
                                               └───────────────────────────────┘
```

### The 4 Essential Migration Commands

1.  **`python manage.py makemigrations`**
    *   Inspects your `models.py` files across all apps, compares them to your existing `migrations/` files, and writes a new numbered migration file (e.g., `blog/migrations/0001_initial.py`).
    *   **Important:** `makemigrations` **does NOT touch your database!** It only writes the Python blueprint file (which you **must commit to Git**).
2.  **`python manage.py migrate`**
    *   Checks the special `django_migrations` table in your database to see which migration files have already been applied, translates any unapplied migrations into SQL (`CREATE TABLE`, `ALTER TABLE`), executes them inside a transaction, and records their completion.
3.  **`python manage.py showmigrations`**
    *   Displays a checklist (`[X]` applied, `[ ]` unapplied) of all migrations across every app in your project.
4.  **`python manage.py sqlmigrate blog 0001`**
    *   **Industrial Pro Tool:** Prints the **exact raw SQL statements** (`CREATE TABLE ...`, `CREATE INDEX ...`) that migration `0001` in the `blog` app will execute on your database, without actually running it!

### Resolving Migration Conflicts in a Team (`--merge`)

What happens when Developer Alice and Developer Bob both pull from `main` (which is at `0003`) and both run `makemigrations` on their own branches?

*   Alice creates `0004_add_post_views.py` (parent: `0003`).
*   Bob creates `0004_add_post_subtitle.py` (parent: `0003`).

When both branches are merged, Django stops and says: **`CommandError: Conflicting migrations detected; multiple leaf nodes in the migration graph`**.

**How to fix it:**

1. If their changes don't touch the same field in a conflicting way, simply run:

   ```bash
   python manage.py makemigrations --merge
   ```

   Django creates a tiny merge migration (`0005_merge_...py`) that joins both `0004` branches back into a single timeline!

2. **Even Better Team Habit:** Before merging a Pull Request, if `main` has new migrations, roll back your local branch migration (`python manage.py migrate blog 0003`), delete your local `0004` file, pull `main`, and re-run `python manage.py makemigrations` so the history stays completely linear!

---

## 4. Django ORM & QuerySets (Deep Dive)

Every Django Model automatically gets a default Manager attribute named **`.objects`**. You use `Model.objects` to build **QuerySets**—objects that represent a collection of rows from your database.

### 1. CRUD Operations (Create, Read, Update, Delete)

#### A. CREATE (Inserting Rows)

```python
# Method 1: .create() -> Instantiates AND saves to DB in 1 step! (Most common)
cat = Category.objects.create(name="Backend Engineering", slug="backend-engineering")

# Method 2: Instantiate in Python memory first, then call .save()
post = Post(
    title="Mastering Django ORM",
    slug="mastering-django-orm",
    category=cat,
)
post.save()  # <-- Executes SQL INSERT INTO blog_post ...

# Method 3: .get_or_create() -> Prevents duplicate errors!
# Returns a tuple: (object, created_boolean)
tag, created = Tag.objects.get_or_create(
    slug="python",
    defaults={"name": "Python"},  # Used only if creating a new row
)
```

#### B. READ (Querying Rows)

```python
# 1. Fetch ALL rows (SELECT * FROM blog_post)
all_posts = Post.objects.all()

# 2. Fetch a SINGLE row with .get()
# WARNING: .get() raises TWO exceptions you must know:
#    - Post.DoesNotExist: if 0 rows match
#    - Post.MultipleObjectsReturned: if 2+ rows match!
try:
    single_post = Post.objects.get(slug="mastering-django-orm")
except Post.DoesNotExist:
    single_post = None

# Alternative: .filter().first() returns the first matching object or None (never raises DoesNotExist!)
single_post = Post.objects.filter(slug="mastering-django-orm").first()

# 3. Filter matching rows (.filter()) and Exclude rows (.exclude())
published_posts = Post.objects.filter(status=Post.Status.PUBLISHED)
non_archived = Post.objects.exclude(status=Post.Status.ARCHIVED)
```

#### C. UPDATE (Modifying Rows)

```python
# Method 1: Update a single Python instance (runs .save() and updates auto_now fields)
post.title = "Mastering Django 5.2 ORM"
# Best Practice: Pass update_fields so SQL only updates that 1 column instead of all 15 columns!
post.save(update_fields=["title", "updated_at"])

# Method 2: Bulk SQL UPDATE on a QuerySet (1 single SQL query for 10,000 rows!)
# Note: QuerySet.update() executes immediately at the SQL level and does NOT call .save()!
rows_updated = Post.objects.filter(status=Post.Status.DRAFT).update(
    status=Post.Status.PUBLISHED
)
```

#### D. DELETE (Removing Rows)

```python
# Delete a single instance:
post.delete()

# Bulk delete all rows matching a filter:
Post.objects.filter(status=Post.Status.ARCHIVED).delete()
```

---

### 2. Field Lookups (`__<lookup>`) & Spanning Relationships

In Django ORM, double underscores **`__`** inside `.filter()`, `.exclude()`, or `.get()` translate directly into SQL `WHERE` operators and `JOIN`s!

| Django Field Lookup | SQL Equivalent | Example |
| :--- | :--- | :--- |
| `field="val"` (or `field__exact="val"`) | `WHERE field = 'val'` | `Post.objects.filter(slug="django-orm")` |
| `field__iexact="val"` | `WHERE UPPER(field) = UPPER('val')` | `User.objects.filter(username__iexact="Alice")` |
| `field__contains="orm"` | `WHERE field LIKE '%orm%'` | Case-sensitive substring match |
| `field__icontains="orm"` | `WHERE field ILIKE '%orm%'` | **Case-insensitive search** (`Post.objects.filter(title__icontains="django")`) |
| `field__gt` / `__gte` / `__lt` / `__lte` | `>`, `>=`, `<`, `<=` | `Post.objects.filter(views_count__gte=100)` |
| `field__in=[...]` | `WHERE field IN (...)` | `Post.objects.filter(status__in=["DF", "PB"])` |
| `field__range=(start, end)` | `WHERE field BETWEEN a AND b` | `Post.objects.filter(views_count__range=(10, 50))` |
| `field__isnull=True` | `WHERE field IS NULL` | `Post.objects.filter(published_at__isnull=True)` |
| `date_field__year=2025` | Extract year from date | `Post.objects.filter(created_at__year=2025)` |

#### Spanning Relationships Across Tables (`__` Performs Automatic SQL `JOIN`s!)

Want all posts whose `Category` has `slug="backend-engineering"`, or all posts tagged with `"python"`? Just follow the field names across models using `__`:

```python
# Automatically performs an INNER JOIN between blog_post and blog_category!
backend_posts = Post.objects.filter(category__slug="backend-engineering")

# Works in reverse too! Find all Categories that have at least one post with 1000+ views:
popular_categories = Category.objects.filter(posts__views_count__gte=1000).distinct()
```

*(Notice `.distinct()`—when joining across a `1:N` or `M:N` relationship, a category with 3 popular posts would appear 3 times without `.distinct()`!)*

---

### 3. QuerySet Chaining & Lazy Evaluation (CRITICAL CONCEPT)

How many database queries does the following code execute?

```python
qs = Post.objects.filter(status=Post.Status.PUBLISHED)          # Query 1? NO!
qs = qs.filter(title__icontains="django")                       # Query 2? NO!
qs = qs.exclude(views_count=0)                                  # Query 3? NO!
qs = qs.order_by("-created_at")                                 # Query 4? NO!
```

**Answer: ZERO database queries!**

**QuerySets are LAZY.** Creating, filtering, excluding, and ordering a QuerySet merely builds a SQL query blueprint in Python memory without ever touching the database!

```
qs = Post.objects.filter(...)     ──► [ Python Memory Only: Builds SQL Blueprint ]
qs = qs.order_by("-created_at")   ──► [ Appends ORDER BY to SQL Blueprint        ]
                                                     │
for post in qs:  (Iteration!)     ───────────────────┴──► [ NOW SQL Executes Once! ]
```

#### When Does a QuerySet Actually Execute SQL?

1. **Iteration:** `for post in qs:` (or rendering `{% for post in posts %}` in a template!).
2. **Slicing with step / Indexing:** `qs[0]` or `qs[:5]` (translates to `LIMIT 5` in SQL!).
3. **Converting to `list()` or `bool()`:** `list(qs)` or `if qs:`.
4. **Calling `.count()`, `.exists()`, `.first()`, `.last()`, or `.aggregate()`.**

#### Performance Tip: Never use `if len(qs) > 0:` or `if qs:` just to check if records exist

*   `len(qs)` downloads **every single matching row** from PostgreSQL into Python RAM just to count them!
*   Instead, use **`qs.count()`** (executes a tiny `SELECT COUNT(*)`) or **`qs.exists()`** (executes a lightning-fast `SELECT 1 ... LIMIT 1`)!

---

### 4. Complex Queries: `Q` Objects & `F` Expressions

#### A. `Q` Objects (`|` OR, `&` AND, `~` NOT)

When you pass multiple keyword arguments to `.filter(a=1, b=2)`, Django always joins them with **`AND`**. What if you need an **`OR`** query (e.g., *"Search where query is in `title` **OR** in `summary`"* )? Use **`django.db.models.Q`**:

```python
from django.db.models import Q

search = "django"

# | means OR, & means AND, ~ means NOT
posts = Post.objects.filter(
    Q(title__icontains=search) | Q(summary__icontains=search),
    ~Q(status=Post.Status.ARCHIVED),  # AND NOT Archived!
)
```

#### B. `F` Expressions (Database-Level Operations Without Race Conditions!)

Suppose two users view a blog post at the exact same millisecond, and your view runs this naive Python code:

```python
# DANGEROUS RACE CONDITION!
post = Post.objects.get(id=1)     # Both User A and User B read views_count = 10
post.views_count += 1             # Both calculate 10 + 1 = 11 in Python RAM
post.save()                       # Both save 11 to the DB! (1 view was lost!)
```

With **`django.db.models.F`**, you tell the database to increment the column directly inside SQL (`SET views_count = views_count + 1`)—atomically and safely!

```python
from django.db.models import F

# INDUSTRIAL ATOMIC INCREMENT (No race condition!):
Post.objects.filter(id=1).update(views_count=F("views_count") + 1)

# You can also use F() to compare two columns on the SAME row!
# Find all posts that were edited after they were first created:
edited_posts = Post.objects.filter(updated_at__gt=F("created_at"))
```

---

### 5. Aggregations (`.aggregate()`) & Annotations (`.annotate()`)

What is the difference between **`.aggregate()`** and **`.annotate()`**?

*   **`.aggregate()`** collapses the **entire QuerySet** into a **single summary Python dictionary** (e.g., total views across the whole site).
*   **`.annotate()`** calculates a value **for each individual object** in the QuerySet and attaches it as a brand-new attribute on every object (SQL `GROUP BY`)!

```python
from django.db.models import Avg, Count, Max, Min, Sum

# 1. .aggregate() -> Returns ONE dict summarizing all rows:
stats = Post.objects.aggregate(
    total_posts=Count("id"),
    total_views=Sum("views_count", default=0),
    avg_views=Avg("views_count", default=0),
    max_views=Max("views_count", default=0),
)
# Returns: {'total_posts': 12, 'total_views': 4500, 'avg_views': 375.0, 'max_views': 1200}

# 2. .annotate() -> Adds a calculated attribute ('post_count') to EVERY Category object!
categories = Category.objects.annotate(
    post_count=Count("posts")
).order_by("-post_count")

for cat in categories:
    print(f"{cat.name}: {cat.post_count} posts")
```

---

## 5. Customizing Models: Methods, `Meta`, Constraints & Managers

In industrial Django ("Fat Models, Thin Views"), domain behaviors and reusable query filters belong on the Model and its Manager, not scattered across views.

### 1. Model Methods, `@property`, and Overriding `.save()`

*   **`__str__(self)`**: **Mandatory on every model!** Defines how a row is printed in the terminal, shell, and Django Admin.
*   **`get_absolute_url(self)`**: Standard Django method using `reverse()` to return the canonical URL of that specific record.
*   **Overriding `.save()`**: Used when you want to auto-generate a field (like a `slug` from a `title`) before saving to the DB.

### 2. The Inner `class Meta` (Ordering, Indexes & Constraints)

Inside any Model, `class Meta:` configures table-level metadata:

```python
from django.db import models
from django.db.models import Q

class Post(models.Model):
    # ... fields ...

    class Meta:
        ordering = ["-created_at"]            # Default ORDER BY (newest first)
        verbose_name = "Blog Post"            # Singular name in Admin
        verbose_name_plural = "Blog Posts"    # Plural name in Admin
        indexes = [
            # Composite index for our most common filter + sort query!
            models.Index(fields=["status", "-created_at"], name="idx_post_status_created"),
        ]
        constraints = [
            # Enforce at the SQL database level that views_count can never be negative:
            models.CheckConstraint(
                condition=Q(views_count__gte=0),
                name="post_views_count_non_negative",
            ),
        ]
```

#### Version Flag: `[Django 5.1+ / 5.2 LTS / 6.0]` `CheckConstraint(condition=...)` vs `unique_together`

1. **`CheckConstraint` Keyword Change:** In **Django 5.1, 5.2 LTS, and 6.0**, the parameter on `models.CheckConstraint` is named **`condition=Q(...)`**. *(In Django 5.0 and earlier, it was named `check=Q(...)`; `check=` was deprecated in 5.1 and removed in Django 6.0!)*
2. **`UniqueConstraint` vs `unique_together`:** While the legacy `unique_together = [["author", "slug"]]` still works, modern industrial Django always uses **`models.UniqueConstraint(fields=["author", "slug"], name="...")`** inside `Meta.constraints` because it supports partial conditional uniqueness (`condition=Q(...)`) and custom error messages!

---

### 3. Custom Model Managers & QuerySets (`models.QuerySet.as_manager()`)

Instead of repeating `Post.objects.filter(status=Post.Status.PUBLISHED)` in 20 different views, define a **Custom QuerySet** so you can write **`Post.objects.published()`** anywhere—and even chain it!

```python
class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status=Post.Status.PUBLISHED)

    def search(self, query: str):
        if not query:
            return self
        return self.filter(
            Q(title__icontains=query) | Q(summary__icontains=query)
        )

class Post(models.Model):
    # ... fields ...
    # Convert our custom QuerySet into the model's Manager!
    objects = PostQuerySet.as_manager()

# Look how clean and chainable your views become now:
# Post.objects.published().search("django")
```

---

## Hands-On Implementation: Upgrading `blog` to a Real Database!

Let's put everything in Phase 2.3 into action inside your `~/projects/django_fundamentals` project.

### Step 1: Write `blog/models.py`

Open **`blog/models.py`** and replace its contents with this complete, industrial-grade schema:

```python
# blog/models.py
from django.db import models
from django.db.models import Q
from django.urls import reverse
from django.utils import timezone
from django.utils.text import slugify


class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)
    slug = models.SlugField(max_length=100, unique=True)
    description = models.TextField(blank=True)

    class Meta:
        verbose_name = "Category"
        verbose_name_plural = "Categories"
        ordering = ["name"]

    def __str__(self) -> str:
        return self.name


class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(max_length=50, unique=True)

    class Meta:
        ordering = ["name"]

    def __str__(self) -> str:
        return self.name


class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status=Post.Status.PUBLISHED)

    def search(self, query: str):
        if not query:
            return self
        return self.filter(
            Q(title__icontains=query)
            | Q(summary__icontains=query)
            | Q(body__icontains=query)
        )


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "DF", "Draft"
        PUBLISHED = "PB", "Published"
        ARCHIVED = "AR", "Archived"

    title = models.CharField(max_length=200)
    slug = models.SlugField(max_length=220, unique=True, blank=True)
    summary = models.CharField(max_length=350)
    body = models.TextField()

    # Relationships:
    # 1. One-to-Many: One Category has many Posts
    category = models.ForeignKey(
        Category,
        on_delete=models.PROTECT,
        related_name="posts",
    )
    # 2. Many-to-Many: One Post has many Tags, one Tag has many Posts
    tags = models.ManyToManyField(
        Tag,
        related_name="posts",
        blank=True,
    )

    status = models.CharField(
        max_length=2,
        choices=Status,
        default=Status.DRAFT,
    )
    # [Django 5.0+ / 5.2 LTS] Database-level default!
    views_count = models.PositiveIntegerField(db_default=0)

    published_at = models.DateTimeField(default=timezone.now)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    # Custom chainable QuerySet Manager
    objects = PostQuerySet.as_manager()

    class Meta:
        ordering = ["-published_at"]
        indexes = [
            models.Index(fields=["status", "-published_at"], name="idx_post_status_pub"),
        ]
        constraints = [
            # [Django 5.1+ / 5.2 LTS / 6.0] Uses condition= (not legacy check=)
            models.CheckConstraint(
                condition=Q(views_count__gte=0),
                name="chk_post_views_non_negative",
            ),
        ]

    def __str__(self) -> str:
        return f"{self.title} ({self.get_status_display()})"

    def save(self, *args, **kwargs):
        # Automatically generate a slug from the title if none was provided
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)

    def get_absolute_url(self) -> str:
        return reverse("blog:post-detail", kwargs={"post_id": self.id})

    @property
    def reading_time_minutes(self) -> int:
        word_count = len(self.body.split())
        return max(1, round(word_count / 200))
```

---

### Step 2: Generate, Inspect, and Apply Migrations

Run these commands in your terminal inside `~/projects/django_fundamentals`:

```bash
# 1. Create the migration blueprint for the blog app
python manage.py makemigrations blog

# 2. Inspect the exact SQL that Django generated for migration 0001!
python manage.py sqlmigrate blog 0001

# 3. Apply all migrations to create the tables in db.sqlite3
python manage.py migrate

# 4. Verify all migrations are checked [X]
python manage.py showmigrations
```

---

### Step 3: Populate Real Database Records Using `manage.py shell`

Open the Django interactive shell:

```bash
python manage.py shell -v 2
```

*(Notice how **Django 5.2 LTS** prints that it automatically imported `Category`, `Tag`, and `Post` from `blog.models` for you!)*

Paste this into the shell to create real rows in your database:

```python
# Create Categories
cat_backend, _ = Category.objects.get_or_create(
    slug="backend",
    defaults={"name": "Backend Engineering", "description": "Server-side architecture"}
)

# Create Tags
tag_py, _ = Tag.objects.get_or_create(slug="python", defaults={"name": "Python"})
tag_dj, _ = Tag.objects.get_or_create(slug="django", defaults={"name": "Django"})
tag_orm, _ = Tag.objects.get_or_create(slug="orm", defaults={"name": "ORM"})

# Create Post 1 (Notice slug is auto-generated by our custom .save()!)
p1, _ = Post.objects.get_or_create(
    title="Mastering Python 3.12 Type Hints and Internals",
    defaults={
        "summary": "Python 3.12 introduces faster comprehensions and cleaner type syntax.",
        "body": "Python 3.12 brings major ergonomics and performance wins for backend systems...",
        "category": cat_backend,
        "status": Post.Status.PUBLISHED,
    }
)
p1.tags.set([tag_py, tag_dj])

# Create Post 2
p2, _ = Post.objects.get_or_create(
    title="Django 5.2 LTS ORM & Migrations Deep Dive",
    defaults={
        "summary": "Explore QuerySets, lazy evaluation, F expressions, and composite keys.",
        "body": "The Django ORM translates expressive Python classes into parameterized SQL...",
        "category": cat_backend,
        "status": Post.Status.PUBLISHED,
    }
)
p2.tags.set([tag_dj, tag_orm])

# Test your Custom QuerySet Manager!
print("Published count:", Post.objects.published().count())
exit()
```

---

### Step 4: Upgrade `blog/views.py` and Templates to Use the Database!

Now open **`blog/views.py`** and replace `MOCK_POSTS` with real ORM queries (including `get_object_or_404` and an atomic `F("views_count") + 1` counter!):

```python
# blog/views.py
from django.db.models import F
from django.http import HttpRequest, HttpResponse
from django.shortcuts import get_object_or_404, render
from .models import Post


def post_list(request: HttpRequest) -> HttpResponse:
    search_query = request.GET.get("q", "").strip()

    # Chain our custom QuerySet methods: .published() and .search()!
    posts = (
        Post.objects.published()
        .search(search_query)
        .select_related("category")
        .prefetch_related("tags")
    )

    context = {
        "posts": posts,
        "search_query": search_query,
    }
    return render(request, "blog/post_list.html", context)


def post_detail(request: HttpRequest, post_id: int) -> HttpResponse:
    # get_object_or_404 automatically raises Http404 if no published post matches!
    post = get_object_or_404(
        Post.objects.published().select_related("category").prefetch_related("tags"),
        id=post_id,
    )

    # Atomically increment views_count in the database using an F() expression!
    Post.objects.filter(id=post.id).update(views_count=F("views_count") + 1)
    # Refresh in-memory value so the template shows the updated count
    post.refresh_from_db(fields=["views_count"])

    return render(request, "blog/post_detail.html", {"post": post})
```

And in **`blog/templates/blog/post_detail.html`**, update the body and metadata lines so you can see the category, view count, reading time, and full body:

```html
<!-- blog/templates/blog/post_detail.html -->
{% extends "base.html" %}

{% block title %}{{ post.title }} | {{ block.super }}{% endblock title %}

{% block content %}
    <article class="card">
        <p><a href="{% url 'blog:post-list' %}">&larr; Back to all articles</a></p>
        <span class="badge">{{ post.category.name }}</span>
        <h1>{{ post.title }}</h1>
        <p>
            <small>
                Published on {{ post.published_at|date:"F j, Y" }}
                &bull; {{ post.reading_time_minutes }} min read
                &bull; {{ post.views_count }} view{{ post.views_count|pluralize }}
            </small>
        </p>
        <hr>
        <p><strong>{{ post.summary }}</strong></p>
        <p>{{ post.body|linebreaks }}</p>
        <div>
            {% for tag in post.tags.all %}
                <span class="badge">#{{ tag.name }}</span>
            {% endfor %}
        </div>
    </article>
{% endblock content %}
```

*(Also in `blog/templates/blog/includes/_post_card.html`, change `{% for tag in post.tags %}` to **`{% for tag in post.tags.all %}`** because `post.tags` is now a ManyToMany Manager!)*

Run `python manage.py runserver` and click on a blog post—every time you refresh the detail page, watch the database view counter atomically increment!

---

## Knowledge Check

Test your mastery of Django's Data Layer:

1. **`null=True` vs `blank=True`:**
   * What is the difference between `null=True` and `blank=True`?
   * Why should you **avoid** putting `null=True` on a `CharField` or `TextField`?
2. **Relationships & `related_name`:**
   * An `Author` writes many `Books`, and each `Book` has one `Author`. Which model gets the `models.ForeignKey`?
   * If `Book` defines `author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")`, how do you fetch all books written by `author_instance`? What would the attribute name have been if you omitted `related_name`?
3. **Lazy Evaluation & Performance:**
   * How many SQL queries run when you execute `qs = Post.objects.filter(status="PB").order_by("-created_at")`?
   * Why is `if qs.exists():` much faster and safer for memory than `if len(qs) > 0:`?
4. **`Q` Objects vs `F` Expressions:**
   * When do you need a `Q()` object instead of standard `.filter(a=1, b=2)` keyword arguments?
   * Why is `Product.objects.filter(id=5).update(stock=F("stock") - 1)` safer than reading `product.stock` into Python, subtracting `1`, and calling `product.save()`?
5. **`.aggregate()` vs `.annotate()`:** What is the difference between what `.aggregate(Count("posts"))` returns versus what `.annotate(post_count=Count("posts"))` returns?

---

## Hands-On Practice Exercise

Upgrade your **`catalog`** app (from the Phase 2.1 & 2.2 exercises) to use real database Models!

1. **In `catalog/models.py`, create two models:**
   * **`Brand`**:
     * `name`: `CharField(max_length=100, unique=True)`
     * `slug`: `SlugField(max_length=100, unique=True)`
     * `__str__` returning `self.name`.
   * **`Product`**:
     * `name`: `CharField(max_length=200)`
     * `slug`: `SlugField(max_length=200, unique=True)`
     * `description`: `TextField(blank=True)` (Notice: `blank=True` without `null=True`!)
     * `price`: `DecimalField(max_digits=10, decimal_places=2)`
     * `stock`: `PositiveIntegerField(db_default=0)`
     * `is_available`: `BooleanField(default=True)`
     * `brand`: `ForeignKey(Brand, on_delete=models.CASCADE, related_name="products")`
     * `created_at`: `DateTimeField(auto_now_add=True)`
     * Add a `CheckConstraint` in `class Meta` ensuring `price__gte=0` (`condition=Q(price__gte=0)`).
2. **Run Migrations:**
   * `python manage.py makemigrations catalog`
   * `python manage.py sqlmigrate catalog 0001` (Inspect the SQL!)
   * `python manage.py migrate`
3. **In `python manage.py shell`:**
   * Create 2 `Brand` records and 3 `Product` records.
   * Run an `.annotate()` query on `Brand` to print each brand's name, its total number of products (`Count("products")`), and the average price of its products (`Avg("products__price")`).
