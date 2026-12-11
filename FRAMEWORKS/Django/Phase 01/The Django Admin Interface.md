When you launch a real product, your users aren't the only ones interacting with your database. Content editors, customer support agents, and operations teams need an internal "back-office" dashboard to inspect orders, moderate comments, publish articles, and fix data.

In micro-frameworks, building an internal back-office dashboard takes weeks of frontend and backend work. In Django, **the Admin Interface comes built right out of the box**. By writing just a few lines in `admin.py`, Django inspects your `models.py` schema and generates a secure, full-featured CRUD dashboard automatically.

```
┌──────────────────────────────────────────────────────────────────────┐
│                     DJANGO ADMIN ARCHITECTURE                        │
└──────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────┐          ┌─────────────────────────────────┐
  │  blog/models.py     │          │  blog/admin.py                  │
  │  - Category         │ ───────► │  - CategoryAdmin (ModelAdmin)   │
  │  - Tag              │  Schema  │  - TagAdmin (ModelAdmin)        │
  │  - Post             │          │  - PostAdmin (ModelAdmin)       │
  └─────────────────────┘          └────────────────┬────────────────┘
                                                    │
                                                    ▼
                                   ┌─────────────────────────────────┐
                                   │  Built-in Admin Site (/admin/)  │
                                   │  - List View (Search, Filter)   │
                                   │  - Add/Edit Forms (Validation)  │
                                   │  - Bulk Actions & Audit Log     │
                                   └─────────────────────────────────┘
```

---
## 1. Setup: Creating a Superuser & Registering Models

Look at your `config/settings.py` and `config/urls.py`:

*   `"django.contrib.admin"` is already in `INSTALLED_APPS`.
*   `path("admin/", admin.site.urls)` is already in `config/urls.py`.

### Step 1: Create Your Superuser Account

Only staff accounts (`is_staff=True`) can log into `/admin/`, and a **Superuser** (`is_superuser=True`) automatically has permission to view, add, edit, and delete every model.

In your terminal (inside `~/projects/django_fundamentals` with `.venv` active), run:

```bash
python manage.py createsuperuser
```

Follow the prompts:

*   **Username:** `admin`
*   **Email address:** `admin@example.com`
*   **Password:** *(Type a password—note that characters won't echo on screen for security)*

Now start your server (`python manage.py runserver`) and visit **`http://127.0.0.1:8000/admin/`**. Log in with your new credentials!

Right now, you will only see **Groups** and **Users** (from `django.contrib.auth`). Where are `Category`, `Tag`, and `Post`? We must register them in **`blog/admin.py`**!

---

### Step 2: Registering Models (`admin.site.register` vs. `@admin.register`)

There are two ways to register a model in `admin.py`:

```python
# Way 1: Basic registration (gives you a bare-bones default admin)
from django.contrib import admin
from .models import Post

admin.site.register(Post)
```

```python
# Way 2: Industrial Standard — The @admin.register() Decorator + ModelAdmin subclass!
from django.contrib import admin
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    pass
```

**Industrial Rule:** Always use **`@admin.register(ModelName)`** with a custom **`ModelAdmin`** class (Way 2). Even if you start with `pass`, you will almost always customize how columns, search bars, and filters behave.

#### Version Flag: `[Django 5.2 LTS]` `CompositePrimaryKey` Limitation in Admin

Remember `models.CompositePrimaryKey` introduced in **Django 5.2 LTS**?

*   In **Django 5.2 LTS**, a model that uses `CompositePrimaryKey` **cannot** be registered directly in the Django Admin (doing so raises `admin.E039: ModelAdmin doesn't support models with a CompositePrimaryKey`).
*   **5.2 LTS Workaround:** If you need to manage a join/through table directly inside the Django Admin, use the standard auto-incrementing `id` Primary Key alongside `models.UniqueConstraint(fields=["col1", "col2"], name="...")` in `class Meta`.

---

## 2. Customizing the List View (The "ChangeList" Page)

When you click on **Blog Posts** in `/admin/`, Django displays a table of all rows. By default, it only shows a single column containing the output of your model's `__str__()` method.

Let's transform that single-column list into a powerhouse data table using `ModelAdmin` options:

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Blog Posts                                              [ + Add Blog Post ]│
├────────────────────────────────────────────────────────────────────────────┤
│   [ Search title, summary... ] [Search]   3 results (Show counts)          │
│ Action: [ Publish selected posts ▼ ] [Go]  1 of 3 selected                 │
├────┬───────────────────────────┬──────────┬───────────┬───────┬────────────┤
│ [x]│ TITLE                     │ CATEGORY │ STATUS    │ VIEWS │ PUBLISHED  │
├────┼───────────────────────────┼──────────┼───────────┼───────┼────────────┤
│ [x]│ Django 5.2 ORM Deep Dive  │ Backend  │ Published │ 142   │ May 10     │
│ [ ]│ Mastering Python 3.12     │ Backend  │ Published │ 89    │ Apr 10     │
└────┴───────────────────────────┴──────────┴───────────┴───────┴────────────┘
                                                       ▲
                                                       │ Right Sidebar:
                                                       │ FILTER BY STATUS:
                                                       │ - All (3)
                                                       │ - Published (2)
                                                       │ - Draft (1)
```

### 1. `list_display` & Custom Columns with `@admin.display`

*   **`list_display`**: A tuple/list of field names or method names to display as columns on the list page.
*   **`@admin.display`**: A decorator that lets you format custom methods as columns with a custom column header (`description`), database sorting (`ordering`), or a green/red checkmark icon (`boolean=True`).

```python
from django.contrib import admin
from django.db.models import Count
from .models import Category, Post

@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ["name", "slug", "post_count"]

    def get_queryset(self, request):
        # INDUSTRIAL PERFORMANCE RULE:
        # Annotate the count in 1 SQL query instead of running a separate COUNT()
        # query for every single row in the admin table!
        qs = super().get_queryset(request)
        return qs.annotate(_post_count=Count("posts"))

    @admin.display(description="Total Posts", ordering="_post_count")
    def post_count(self, obj: Category) -> int:
        return obj._post_count
```

#### Critical Industrial Habit: Avoid N+1 Queries in `list_display`

If you put a `ForeignKey` field (like `"category"`) or a custom method that queries related objects into `list_display`, Django will execute **1 extra SQL query per row** (100 rows = 101 queries!).

*   **For `ForeignKey` fields:** Set **`list_select_related = ["category"]`** on your `ModelAdmin` (Django will automatically fetch the related category in 1 `INNER JOIN` query!).
*   **For aggregated counts:** Override **`get_queryset(self, request)`** with `.annotate()` as shown in `CategoryAdmin` above!

---

### 2. `list_filter` & Facet Counts (`show_facets`)

*   **`list_filter`**: Adds a filter sidebar on the right side of the page. Works great for `BooleanField`, `choices` fields, `DateField`/`DateTimeField`, and `ForeignKey` fields:

    ```python
    list_filter = ["status", "category", "published_at", "tags"]
    ```

#### Version Flag: `[Django 5.0+ / 5.2 LTS / 6.0]` Filter Facet Counts (`show_facets`)

Have you noticed how modern e-commerce filters show the exact number of matching items in parentheses next to each filter option, like **`Published (12)`** and **`Draft (3)`**?

*   **In Django 5.0+, 5.2 LTS, and 6.0:** This is built into the Django Admin via **`show_facets`**!
    *   `admin.ShowFacets.ALLOW` *(Default)*: Shows a *"Show counts"* toggle link in the UI (adds `?_facets=True` to the URL).
    *   `admin.ShowFacets.ALWAYS`: Always displays the `(count)` next to every filter option automatically!
    *   `admin.ShowFacets.NEVER`: Disables facet counts (useful on tables with 10+ million rows where extra `COUNT` queries are slow).

    ```python
    class PostAdmin(admin.ModelAdmin):
        show_facets = admin.ShowFacets.ALWAYS
    ```

*   *Alternative in Django 4.2 and earlier:* Required writing custom `SimpleListFilter` classes to manually calculate counts.

---

### 3. `search_fields`, `ordering`, and `date_hierarchy`

*   **`search_fields`**: Adds a search box at the top of the list page.
    *   Supports spanning relationships with `__` (e.g., `"category__name"`).
    *   By default, uses case-insensitive substring matching (`ILIKE '%term%'`).
    *   **Prefix Modifiers:**
        *   `"^title"` → Starts-with search (`ILIKE 'term%'`—much faster on large indexed tables!).
        *   `"=slug"` → Exact match (`iexact`).

    ```python
    search_fields = ["title", "summary", "=slug", "category__name"]
    ```

*   **`ordering`**: Default sort order in the Admin table (`ordering = ["-published_at"]`).
*   **`date_hierarchy`**: Adds a clickable Year → Month → Day drill-down bar right above the table (`date_hierarchy = "published_at"`). *(Note: takes a single field name string, not a list!).*
*   **`list_per_page`**: Controls pagination size (default is `100`; setting `list_per_page = 25` keeps pages snappy).

---

## 3. Customizing the Add / Edit Form View

When you click on a specific `Post` to edit it, `ModelAdmin` gives you deep control over how the form is laid out and how fields behave:

### 1. `prepopulated_fields` (Live Slug Auto-Generation)

Instead of typing `"mastering-django-5-2"` manually into the `slug` box, `prepopulated_fields` injects JavaScript into the Admin page so the `slug` field types itself in real time as you type the `title`!

```python
prepopulated_fields = {"slug": ("title",)}
```

### 2. `readonly_fields` (Protecting Audit & Computed Data)

Fields with `auto_now=True` or `auto_now_add=True` (`created_at`, `updated_at`) are not editable by default and won't even appear on the form unless you list them in `readonly_fields`. You can also put model `@property` methods (like `reading_time_minutes`) in `readonly_fields`!

```python
readonly_fields = ["views_count", "reading_time_minutes", "created_at", "updated_at"]
```

### 3. `fieldsets` (Organizing Large Forms into Sections)

Instead of dumping 15 inputs in one long vertical list, `fieldsets` lets you group related fields into titled boxes—and even make advanced sections collapsible (`"classes": ["collapse"]`)!

```python
fieldsets = [
    (
        "Content",  # Section Title (or None for no header)
        {
            "fields": ["title", "slug", "summary", "body"],
            "description": "Main article content and URL slug.",
        },
    ),
    (
        "Classification & Publishing",
        {
            "fields": ["category", "tags", "status", "published_at"],
        },
    ),
    (
        "Metrics & Audit Timestamps",
        {
            "fields": ["views_count", "reading_time_minutes", "created_at", "updated_at"],
            "classes": ["collapse"],  # Starts collapsed/hidden until clicked!
        },
    ),
]
```

### 4. `filter_horizontal` & `autocomplete_fields` (The Production Lifesaver!)

*   **`filter_horizontal = ["tags"]`**: Replaces the tiny, awkward `<select multiple>` box for a `ManyToManyField` with a sleek dual-panel "Available Tags ↔ Chosen Tags" widget with a live search box!
*   **`autocomplete_fields = ["category"]`**:
    *   **Production Horror Story:** Suppose your `users` or `categories` table has **200,000 rows**. By default, Django renders a `ForeignKey` as a standard HTML `<select>` dropdown containing **all 200,000 `<option>` tags**! Opening the Admin edit page will freeze your server and crash your browser tab!
    *   **The Fix:** Add `autocomplete_fields = ["category"]` on `PostAdmin` (requires `search_fields` to be defined on `CategoryAdmin`). Now Django renders an AJAX search dropdown (powered by Select2) that loads only 10 matching results at a time!

---

## 4. Custom Admin Actions (`@admin.action`)

Above the table in the Admin list view is the **Action** dropdown (which includes *"Delete selected..."* by default). You can add your own bulk operations using the **`@admin.action`** decorator!

When a staff member selects 20 draft posts and clicks your custom action, Django passes three arguments to your method: `(self, request, queryset)`:

```python
from django.contrib import admin, messages
from django.http import HttpRequest
from django.db.models import QuerySet
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    # Register the action methods here:
    actions = ["make_published", "make_archived"]

    @admin.action(description="Mark selected posts as Published")
    def make_published(self, request: HttpRequest, queryset: QuerySet[Post]) -> None:
        # Perform a single fast SQL UPDATE query!
        updated_count = queryset.update(status=Post.Status.PUBLISHED)
        self.message_user(
            request,
            f"Successfully published {updated_count} post(s).",
            messages.SUCCESS,
        )

    @admin.action(description="Archive selected posts")
    def make_archived(self, request: HttpRequest, queryset: QuerySet[Post]) -> None:
        updated_count = queryset.update(status=Post.Status.ARCHIVED)
        self.message_user(
            request,
            f"Moved {updated_count} post(s) to Archive.",
            messages.WARNING,
        )
```

---

## 5. Editing Related Models Together: `TabularInline` & `StackedInline`

Suppose you open the **Backend Engineering** `Category` inside `/admin/`. Wouldn't it be convenient to see—and even edit or add—the `Posts` belonging to that `Category` right on the same screen?

Or on an E-Commerce `Order` page, seeing all the `OrderItems` in a table right inside the `Order` page?

Django provides **Inlines** for any model that has a `ForeignKey` pointing to the parent model:

| Inline Class | Visual Layout | Best Used When... |
| :--- | :--- | :--- |
| **`admin.TabularInline`** | Compact **horizontal spreadsheet rows** (1 row per child record). | The child model has only a few fields (or you use `fields` to show just 3–4 columns). |
| **`admin.StackedInline`** | Full **vertical form blocks** stacked on top of each other. | The child model has many fields or large `TextField` inputs. |

```python
class PostInline(admin.TabularInline):
    model = Post
    # Only show these key fields in the compact inline table:
    fields = ["title", "slug", "status", "views_count", "published_at"]
    readonly_fields = ["views_count"]
    prepopulated_fields = {"slug": ("title",)}
    extra = 0              # Don't show 3 empty blank rows at the bottom by default
    show_change_link = True  # Adds a clickable link to jump to the full Post edit page!
```

Then you simply attach `inlines = [PostInline]` inside `CategoryAdmin`!

---

## Hands-On Implementation: Building a Production `blog/admin.py`

Open **`blog/admin.py`** in your `~/projects/django_fundamentals` project and replace its contents with this complete implementation:

```python
# blog/admin.py
from django.contrib import admin, messages
from django.db.models import Count, QuerySet
from django.http import HttpRequest
from .models import Category, Post, Tag

# Customize the global Admin header and browser tab titles
admin.site.site_header = "Industrial Django 5.2 Administration"
admin.site.site_title = "Django 5.2 Admin Portal"
admin.site.index_title = "Back-Office Management Dashboard"


class PostInline(admin.TabularInline):
    """
    Allows viewing and quick-editing Posts directly inside their parent Category page.
    """
    model = Post
    fields = ["title", "slug", "status", "views_count", "published_at"]
    readonly_fields = ["views_count"]
    prepopulated_fields = {"slug": ("title",)}
    extra = 0
    show_change_link = True


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ["name", "slug", "post_count"]
    search_fields = ["name", "description"]
    prepopulated_fields = {"slug": ("name",)}
    inlines = [PostInline]

    def get_queryset(self, request: HttpRequest) -> QuerySet[Category]:
        qs = super().get_queryset(request)
        return qs.annotate(_post_count=Count("posts"))

    @admin.display(description="Posts Count", ordering="_post_count")
    def post_count(self, obj: Category) -> int:
        return obj._post_count


@admin.register(Tag)
class TagAdmin(admin.ModelAdmin):
    list_display = ["name", "slug", "post_count"]
    search_fields = ["name"]
    prepopulated_fields = {"slug": ("name",)}

    def get_queryset(self, request: HttpRequest) -> QuerySet[Tag]:
        qs = super().get_queryset(request)
        return qs.annotate(_post_count=Count("posts"))

    @admin.display(description="Tagged Posts", ordering="_post_count")
    def post_count(self, obj: Tag) -> int:
        return obj._post_count


@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    # 1. List View Configuration
    list_display = [
        "title",
        "category",
        "status",
        "is_popular",
        "views_count",
        "published_at",
    ]
    list_select_related = ["category"]  # Prevents N+1 SQL queries on category!
    list_filter = ["status", "category", "tags", "published_at"]
    show_facets = admin.ShowFacets.ALWAYS  # [Django 5.0+ / 5.2 LTS] Always show filter counts!
    search_fields = ["title", "summary", "body", "category__name"]
    ordering = ["-published_at"]
    date_hierarchy = "published_at"
    list_per_page = 25

    # 2. Form View Configuration
    prepopulated_fields = {"slug": ("title",)}
    autocomplete_fields = ["category"]  # AJAX search box instead of giant <select>
    filter_horizontal = ["tags"]        # Dual-panel selector for ManyToMany tags
    readonly_fields = [
        "views_count",
        "reading_time_minutes",
        "created_at",
        "updated_at",
    ]

    fieldsets = [
        (
            "Article Content",
            {
                "fields": ["title", "slug", "summary", "body"],
            },
        ),
        (
            "Taxonomy & Publishing",
            {
                "fields": ["category", "tags", "status", "published_at"],
            },
        ),
        (
            "Engagement & System Metadata",
            {
                "fields": [
                    "views_count",
                    "reading_time_minutes",
                    "created_at",
                    "updated_at",
                ],
                "classes": ["collapse"],
            },
        ),
    ]

    # 3. Custom Computed Column with Boolean Icon
    @admin.display(description="Popular (10+ Views)", boolean=True, ordering="views_count")
    def is_popular(self, obj: Post) -> bool:
        return obj.views_count >= 10

    # 4. Custom Bulk Actions
    actions = ["make_published", "make_draft", "make_archived"]

    @admin.action(description="Publish selected posts")
    def make_published(self, request: HttpRequest, queryset: QuerySet[Post]) -> None:
        updated = queryset.update(status=Post.Status.PUBLISHED)
        self.message_user(
            request,
            f"{updated} post(s) were marked as Published.",
            messages.SUCCESS,
        )

    @admin.action(description="Revert selected posts to Draft")
    def make_draft(self, request: HttpRequest, queryset: QuerySet[Post]) -> None:
        updated = queryset.update(status=Post.Status.DRAFT)
        self.message_user(
            request,
            f"{updated} post(s) were reverted to Draft.",
            messages.INFO,
        )

    @admin.action(description="Archive selected posts")
    def make_archived(self, request: HttpRequest, queryset: QuerySet[Post]) -> None:
        updated = queryset.update(status=Post.Status.ARCHIVED)
        self.message_user(
            request,
            f"{updated} post(s) were moved to Archive.",
            messages.WARNING,
        )
```

### Try It Out Live!

Run `python manage.py runserver` and visit **`http://127.0.0.1:8000/admin/`**:

1. Click **Blog Posts**:
   * See the filter sidebar on the right showing exact facet counts like `Published (2)`.
   * See the green/red boolean icon under **Popular (10+ Views)**.
   * Select a post, open the **Action** dropdown, and test **Revert selected posts to Draft**!
2. Click **Add Blog Post**:
   * Type a Title and watch the **Slug** field auto-populate in real time.
   * Try the **Category** AJAX autocomplete search box and the **Tags** dual-panel selector.
   * Click **Engagement & System Metadata (Show)** at the bottom to expand the collapsible fieldset!
3. Click **Categories** → **Backend Engineering**:
   * See all of its `Posts` rendered in a compact **`TabularInline`** table right at the bottom of the Category page!

---

## Knowledge Check

Test your understanding of the Django Admin:

1. **Performance (`N+1` in Admin):** If `Post` has `category = models.ForeignKey(Category, ...)` and you add `"category"` to `PostAdmin.list_display`, what performance problem happens when rendering 100 posts? Which single `ModelAdmin` attribute fixes it?
2. **`autocomplete_fields` vs Default `<select>`:** Why is using `autocomplete_fields = ["author"]` critical in production when your `User` table grows to 500,000 rows? What attribute must be configured on the target `UserAdmin` for `autocomplete_fields` to work?
3. **`readonly_fields`:** Why does adding `"created_at"` (`auto_now_add=True`) directly to `fieldsets` raise a `FieldError` unless you also include `"created_at"` in `readonly_fields`?
4. **Custom Columns (`@admin.display`):** What three keyword arguments can you pass to `@admin.display(...)` to:
   * Change the column header text?
   * Allow clicking the column header to sort rows?
   * Render `True`/`False` as a green checkmark or red X icon?
5. **`TabularInline` vs `StackedInline`:** When can you use an Inline between Model A and Model B, and which of the two models gets `inlines = [...]` in its `ModelAdmin` (the Parent/"One" model or the Child/"Many" model)?

---

## Hands-On Practice Exercise

Build a complete Admin interface for your **`catalog`** app (`Brand` and `Product` from Phase 2.3) inside **`catalog/admin.py`**:

1. **Create `ProductInline(admin.TabularInline)`:**
   * Display `name`, `slug`, `price`, `stock`, and `is_available`.
   * Set `extra = 0` and `show_change_link = True`.
2. **Register `BrandAdmin` (`@admin.register(Brand)`):**
   * Show `name`, `slug`, and a custom annotated `product_count` column in `list_display`.
   * Add `search_fields = ["name"]` and `prepopulated_fields = {"slug": ("name",)}`.
   * Attach `inlines = [ProductInline]`.
3. **Register `ProductAdmin` (`@admin.register(Product)`):**
   * Set `list_display = ["name", "brand", "price", "stock", "is_available", "in_stock_status"]`.
   * Set `list_select_related = ["brand"]` and `show_facets = admin.ShowFacets.ALWAYS`.
   * Add `list_filter = ["is_available", "brand", "created_at"]`.
   * Add `search_fields = ["name", "description", "brand__name"]`.
   * Use `autocomplete_fields = ["brand"]` and `prepopulated_fields = {"slug": ("name",)}`.
   * Write a `@admin.display(boolean=True, description="In Stock?")` method `in_stock_status(self, obj)` that returns `obj.stock > 0`.
   * Write a `@admin.action(description="Mark selected products Out of Stock")` action that updates `stock=0` and `is_available=False`.
