> [!abstract] Goal
> Use the Django ORM to create, read, update and delete rows without writing SQL. Understand what a manager and a QuerySet are, why QuerySets are lazy, how chaining works, and how to avoid the common performance traps. By the end you can replace the in-memory `POSTS` list from Phase 01 with real database queries in your views.

---
## 1. Managers and QuerySets

Every model gets a default **manager** named `objects`. The manager is the entry point for database queries. Calling a method such as `all()` or `filter()` on it returns a **QuerySet**: a description of a query, plus (once it runs) the rows it fetched.

| Piece | What it is | Example |
|---|---|---|
| Model class | Describes a table | `Post` |
| Manager | Entry point for table-wide operations | `Post.objects` |
| QuerySet | A (usually lazy) collection of rows | `Post.objects.filter(...)` |
| Instance | One row as a Python object | `Post.objects.get(pk=1)` |

```mermaid
flowchart LR
    A["Post.objects (Manager)"] --> B["filter / exclude / order_by"]
    B --> C["QuerySet (no SQL yet)"]
    C -->|"iterate, slice, list, len, bool"| D["SQL runs"]
    D --> E[("Database")]
    E --> F["Model instances"]
```

The examples in this note use this model (the fields from the earlier notes in this phase):

```python
# blog/models.py
from django.conf import settings
from django.db import models
from django.urls import reverse


class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)
    slug = models.SlugField(unique=True)

    def __str__(self):
        return self.name


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        PUBLISHED = "published", "Published"

    title = models.CharField(max_length=200)
    slug = models.SlugField(max_length=200, unique=True)
    body = models.TextField()
    status = models.CharField(max_length=10, choices=Status.choices, default=Status.DRAFT)
    views = models.PositiveIntegerField(default=0)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True, blank=True, related_name="posts")
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name="posts")
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        return reverse("blog:post_detail", kwargs={"slug": self.slug})
```

Try everything below in the shell:

```bash
python manage.py shell
```

```python
>>> from blog.models import Post, Category
```

---

## 2. CRUD Overview

CRUD stands for Create, Read, Update, Delete. Each one maps to SQL and, in a web app, usually to an HTTP method.

| Operation | ORM | SQL | Typical HTTP |
|---|---|---|---|
| Create | `Post.objects.create(...)` or `obj.save()` | `INSERT` | `POST` |
| Read | `Post.objects.filter(...)`, `get(...)` | `SELECT` | `GET` |
| Update | `obj.save()` or `qs.update(...)` | `UPDATE` | `POST`, `PUT`, `PATCH` |
| Delete | `obj.delete()` or `qs.delete()` | `DELETE` | `POST`, `DELETE` |

---

## 3. Create

### 3.1 Three ways to insert a row

```python
# 1. Build, then save
post = Post(title="Hello", slug="hello", body="First post", author=user)
post.save()

# 2. create() builds and saves in one call, and returns the object
post = Post.objects.create(title="Hello", slug="hello", body="First post", author=user)

# 3. Assign attributes after construction
post = Post()
post.title = "Hello"
...
post.save()
```

After `save()` on a new object, `post.pk` is filled in (the database assigns it).

> [!note]
> `save()` does **not** run validation. Forms, the admin and `full_clean()` do. If you create objects from untrusted input, validate first.

### 3.2 `get_or_create` and `update_or_create`

```python
category, created = Category.objects.get_or_create(
    slug="tutorials",
    defaults={"name": "Tutorials"},        # only used when creating
)
```

- It returns a tuple `(object, created)`, where `created` is `True` or `False`.
- The keyword arguments (except `defaults`) are used for the lookup **and** for creation.
- It is race-safe when the lookup fields are covered by a unique constraint. Without one, two simultaneous requests can both create a row.

```python
post, created = Post.objects.update_or_create(
    slug="hello",
    defaults={"title": "Hello again", "body": "Updated"},
)
```

`update_or_create` finds the row by `slug`, updates it with `defaults`, or creates it.

### 3.3 `bulk_create`

Insert many rows in far fewer queries:

```python
Post.objects.bulk_create([
    Post(title=f"Post {i}", slug=f"post-{i}", body="...", author=user)
    for i in range(100)
])
```

> [!warning]
> `bulk_create` does **not** call your model's `save()` method and sends no `pre_save` or `post_save` signals. `auto_now_add` fields are still filled in, but a `save()` override (such as automatic slug generation) is skipped. On some databases the new objects do not get their primary key back.

---

## 4. Read

### 4.1 `all()`

```python
posts = Post.objects.all()       # a QuerySet, not a list
```

### 4.2 `get()`: exactly one row

```python
post = Post.objects.get(pk=1)
post = Post.objects.get(slug="hello")
```

| Situation | Result |
|---|---|
| Exactly one match | The object |
| No match | Raises `Post.DoesNotExist` |
| More than one match | Raises `Post.MultipleObjectsReturned` |

```python
from django.core.exceptions import ObjectDoesNotExist

try:
    post = Post.objects.get(slug=slug)
except Post.DoesNotExist:
    ...
```

`Post.DoesNotExist` is specific to the model. `ObjectDoesNotExist` is the common parent of all of them.

### 4.3 `filter()` and `exclude()`

These return a **new QuerySet**. They can match zero, one or many rows.

```python
Post.objects.filter(status="published")                  # WHERE status = 'published'
Post.objects.exclude(status="draft")                     # WHERE NOT (status = 'draft')
Post.objects.filter(status="published", category=None)   # several keywords are ANDed
```

Lookups add a suffix after double underscores:

| Lookup | Example | SQL idea |
|---|---|---|
| `exact` (default) | `title="Hello"` | `= 'Hello'` |
| `iexact` | `title__iexact="hello"` | case-insensitive equal |
| `contains` / `icontains` | `title__icontains="django"` | `LIKE '%django%'` |
| `startswith` / `endswith` | `title__startswith="How"` | `LIKE 'How%'` |
| `gt`, `gte`, `lt`, `lte` | `views__gte=100` | `>=` |
| `in` | `status__in=["draft", "published"]` | `IN (...)` |
| `isnull` | `category__isnull=True` | `IS NULL` |
| `range` | `created_at__range=(start, end)` | `BETWEEN` |
| `date`, `year`, `month` | `created_at__year=2025` | date parts |

Combining conditions with OR, negation inside a filter, comparing two fields and the full lookup list come in the next topic.

### 4.4 Ordering

```python
Post.objects.order_by("title")                 # ascending
Post.objects.order_by("-created_at")           # descending
Post.objects.order_by("category__name", "-views")   # several keys, can cross relations
Post.objects.order_by()                        # clear any default ordering
```

> [!warning]
> Without an `ordering` (either in `Meta` or via `order_by`), the order of rows is **not guaranteed**, even if it looks stable on SQLite. Always order anything that is paged or shown to users.

### 4.5 Getting one object from a QuerySet

| Method | Returns | If empty |
|---|---|---|
| `first()` | First row (ordered by pk if no ordering) or `None` | `None` |
| `last()` | Last row or `None` | `None` |
| `earliest("field")` / `latest("field")` | Row with smallest or largest value | Raises `DoesNotExist` |
| `get()` | The only matching row | Raises an exception |

```python
latest_post = Post.objects.filter(status="published").first()   # uses Meta.ordering (-created_at)
```

### 4.6 Counting and existence

```python
Post.objects.count()                              # SELECT COUNT(*)
Post.objects.filter(status="draft").exists()      # fast boolean, LIMIT 1
```

| You want | Use | Not |
|---|---|---|
| Is there at least one? | `qs.exists()` | `if qs:` or `len(qs) > 0` |
| How many? (rows not needed) | `qs.count()` | `len(qs)` |
| How many? (rows are loaded anyway) | `len(qs)` | `qs.count()` (an extra query if not cached) |

### 4.7 Slicing

QuerySet slicing uses Python syntax and becomes `LIMIT` and `OFFSET`:

```python
Post.objects.all()[:5]          # first five
Post.objects.all()[5:10]        # rows 6 to 10
Post.objects.all()[0]           # first row (IndexError if empty)
```

- Negative indexes are **not** supported (`qs[-1]` raises an error). Reverse the ordering and take `[0]` instead.
- A sliced QuerySet cannot be filtered or ordered further.
- Slicing does not hit the database until the result is used. Step slicing (`[::2]`) forces evaluation.

### 4.8 Getting only some data

```python
Post.objects.values("id", "title")                  # list-like of dicts
# [{"id": 1, "title": "Hello"}, ...]

Post.objects.values_list("id", "title")             # list-like of tuples
Post.objects.values_list("slug", flat=True)         # flat list of one field
Post.objects.in_bulk([1, 2, 3])                     # {1: <Post>, 2: <Post>, 3: <Post>}
```

| Method | Returns | Use for |
|---|---|---|
| `values()` | Dicts | JSON output, quick reports |
| `values_list()` | Tuples (or flat values) | Collecting ids or one column |
| `only("title", "slug")` | Model instances, deferring other columns | Big text/blob columns you do not need |
| `defer("body")` | Model instances, deferring named columns | Same idea, inverted |

> [!warning]
> With `only()` and `defer()`, touching a deferred field later runs **one extra query per object**. Use them only when you are sure those fields are not used.

---

## 5. QuerySets Are Lazy

Building a QuerySet does not run SQL. The query runs only when you **evaluate** it.

```python
qs = Post.objects.filter(status="published")    # no SQL
qs = qs.exclude(category=None)                  # still no SQL
qs = qs.order_by("-views")                      # still no SQL
for post in qs:                                 # SQL runs here
    print(post.title)
```

### 5.1 What triggers evaluation

| Action | Example |
|---|---|
| Iteration | `for p in qs:` |
| `list()`, `tuple()`, `set()` | `list(qs)` |
| `len()` | `len(qs)` |
| `bool()` / truth tests | `if qs:` |
| Indexing a single item | `qs[0]` |
| Step slicing | `qs[::2]` |
| `repr()` in the shell | typing `qs` |
| Methods that fetch a result | `get`, `first`, `last`, `count`, `exists`, `aggregate`, `in_bulk` |
| Write methods | `update`, `delete`, `bulk_create` |

Templates evaluate QuerySets when they loop over them.

### 5.2 Chaining

Every `filter`, `exclude` or `order_by` returns a **new** QuerySet. The original is unchanged.

```python
published = Post.objects.filter(status="published")
popular = published.filter(views__gte=100)
recent = published.order_by("-created_at")[:5]
```

This is why you can build queries step by step in a view:

```python
def post_list(request):
    posts = Post.objects.filter(status=Post.Status.PUBLISHED)
    q = request.GET.get("q")
    if q:
        posts = posts.filter(title__icontains=q)
    return render(request, "blog/post_list.html", {"posts": posts})
```

### 5.3 The result cache

Once a QuerySet is evaluated, it **stores** its results. Reusing the same QuerySet object does not query again.

```python
posts = Post.objects.all()
print(len(posts))        # query runs, results cached
print(list(posts))       # cache used, no query
posts[0]                 # cache used
```

But a fresh QuerySet queries again, and indexing an **unevaluated** QuerySet queries each time:

```python
posts = Post.objects.all()
posts[0]                 # query (LIMIT 1)
posts[0]                 # another query
```

```python
Post.objects.all()                    # new QuerySet, new query when used
```

> [!tip]
> In a template, `{{ posts.count }}` inside a loop that also iterates `posts` can run an extra `COUNT` query. Pass a prepared number from the view, or use `{{ posts|length }}` after the loop has already filled the cache.

### 5.4 Seeing the SQL

```python
qs = Post.objects.filter(status="published").order_by("-views")
print(qs.query)              # the SQL Django will run
print(qs.explain())          # the database's query plan
```

Turning on SQL logging (`django.db.backends` logger at `DEBUG`) or using the debug toolbar's SQL panel shows every query a page runs.

---

## 6. Update

### 6.1 Update one object: `save()`

```python
post = Post.objects.get(slug="hello")
post.title = "Hello, world"
post.save()
```

`save()` writes **all** fields. To write only some, which is faster and avoids overwriting a column that another request changed:

```python
post.save(update_fields=["title", "updated_at"])
```

> [!note]
> `auto_now` fields are only written if included in `update_fields`. Add `"updated_at"` when you use `update_fields`.

If you suspect the row changed elsewhere, reload it:

```python
post.refresh_from_db()
```

### 6.2 Update many rows: `QuerySet.update()`

```python
count = Post.objects.filter(status="draft").update(status="published")
# returns the number of rows matched
```

This is a **single** `UPDATE` statement. It is fast, but:

- It does **not** call `save()`, so overridden `save()` logic is skipped.
- It sends no `pre_save` / `post_save` signals.
- It does **not** touch `auto_now` fields. Set `updated_at=timezone.now()` yourself if you need it.
- It cannot be called on a sliced QuerySet.

### 6.3 `F()` expressions: update without race conditions

```python
# WRONG: read-modify-write, loses updates under concurrency
post.views = post.views + 1
post.save()

# RIGHT: the database does the arithmetic
from django.db.models import F
Post.objects.filter(pk=post.pk).update(views=F("views") + 1)
```

Two visitors loading the page at the same time both read `views = 10` in the wrong version and both write `11`. The `F()` version becomes `SET views = views + 1` in the database. More on `F()` comes in the next topic.

### 6.4 `bulk_update`

```python
posts = list(Post.objects.filter(status="draft"))
for p in posts:
    p.title = p.title.strip()
Post.objects.bulk_update(posts, ["title"], batch_size=500)
```

Like `bulk_create`, it skips `save()` and signals, and does not update `auto_now`.

---

## 7. Delete

```python
post = Post.objects.get(pk=1)
post.delete()
# returns (rows_deleted, {"blog.Comment": 3, "blog.Post": 1})
```

```python
Post.objects.filter(status="draft", created_at__lt=cutoff).delete()
Post.objects.all().delete()                    # deletes every row
```

> [!danger]
> `Post.objects.all().delete()` removes **every** post. Check the filter, and print the QuerySet's `count()` first when the condition matters. Note that `Post.objects.delete()` (without `all()`) is not allowed, to protect you from mistakes like this.

- The return value is a tuple: the total number of objects deleted, and a dictionary per model, including cascaded rows.
- `on_delete` rules (`CASCADE`, `PROTECT`, `SET_NULL`) are applied by Django, which collects related objects first. Deleting a lot of cascaded rows can be slow.
- `QuerySet.delete()` does not call each instance's own `delete()` method, but it does send `pre_delete` / `post_delete` signals.
- A sliced QuerySet cannot be deleted.

For data you may need back, consider **soft delete**: a boolean or timestamp field such as `deleted_at`, with queries that hide those rows.

---

## 8. Putting It in Views: Replacing `POSTS`

In Phase 01 the views read a module-level list. Now they read the database.

### 8.1 `get_object_or_404`

```python
from django.shortcuts import get_object_or_404, redirect, render

post = get_object_or_404(Post, slug=slug)              # raises Http404 if missing
post = get_object_or_404(Post, slug=slug, status="published")
posts = get_list_or_404(Post, status="published")      # 404 when the list is empty
```

You can also pass a QuerySet as the first argument: `get_object_or_404(Post.objects.select_related("author"), slug=slug)`.

### 8.2 The four views

```python
# blog/views.py
from django.shortcuts import get_object_or_404, redirect, render
from django.utils.text import slugify
from django.views.decorators.http import require_POST

from .models import Post


def post_list(request):
    posts = Post.objects.filter(status=Post.Status.PUBLISHED).select_related("author", "category")
    return render(request, "blog/post_list.html", {"posts": posts})


def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug, status=Post.Status.PUBLISHED)
    return render(request, "blog/post_detail.html", {"post": post})


def post_create(request):
    if request.method == "POST":
        title = request.POST.get("title", "").strip()
        body = request.POST.get("body", "").strip()
        if not title or not body:
            return render(
                request,
                "blog/post_form.html",
                {"error": "Title and body are required.", "title": title, "body": body},
                status=400,
            )
        post = Post.objects.create(
            title=title,
            slug=slugify(title),
            body=body,
            author=request.user,
        )
        return redirect(post)                 # uses get_absolute_url()
    return render(request, "blog/post_form.html")


@require_POST
def post_delete(request, slug):
    post = get_object_or_404(Post, slug=slug)
    post.delete()
    return redirect("blog:post_list")
```

> [!important]
> This `post_create` has no login check and no form class, and the slug can collide with an existing one. Those are deliberate simplifications. Forms and validation come in Phase 03, and login protection in Phase 04. The thin-view rule still holds: the view parses the request, calls the ORM and chooses a response.

### 8.3 What the template sees

```html
{% for post in posts %}
  <h2><a href="{{ post.get_absolute_url }}">{{ post.title }}</a></h2>
  <p>{{ post.author.username }} in {{ post.category.name|default:"Uncategorized" }}</p>
{% empty %}
  <p>No posts yet.</p>
{% endfor %}
```

The QuerySet is evaluated when the `for` loop starts. `select_related` in the view prevents one extra query per post for `author` and `category`.

---

## 9. Performance Habits

| Habit | Why |
|---|---|
| Use `exists()` and `count()` instead of loading rows | One tiny query instead of loading everything |
| Slice (`[:20]`) or paginate large lists | Never load a whole big table into memory |
| `select_related` for foreign keys and one-to-one, `prefetch_related` for many-to-many and reverse keys | Avoids N+1 queries |
| `values()` / `values_list()` for read-only data | Skips building model instances |
| `only()` / `defer()` for rows with huge columns | Less data transferred |
| `update()` and `delete()` on QuerySets for bulk changes | One statement instead of one per row |
| `bulk_create` / `bulk_update` for many writes | Far fewer queries |
| `.iterator(chunk_size=2000)` for very large reads | Streams rows without caching them all |
| Do not query inside a loop | Each iteration becomes a query |
| Check the SQL panel of the debug toolbar | You cannot fix what you cannot see |

```python
# WRONG: query inside a loop (N+1)
for post in Post.objects.all():
    print(post.author.username)

# RIGHT
for post in Post.objects.select_related("author"):
    print(post.author.username)
```

---

## 10. Async Note

Django 4.1 and newer support async versions of the main ORM methods, used in async views: `aget`, `acreate`, `afirst`, `acount`, `aexists`, `asave`, `adelete`, and `async for post in qs`. Iteration and evaluation work inside async code. You must not call blocking ORM methods directly in an `async def` view. Async views are covered in a later phase.

---

## 11. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Using `get()` when several rows may match | `MultipleObjectsReturned` | `filter().first()` or a unique lookup |
| Using `get()` without handling a missing row | `DoesNotExist` becomes a 500 error | `get_object_or_404` in views |
| Treating `filter()` as returning one object | Template shows `<QuerySet [...]>` | `get()` or `first()` for a single object |
| `if qs:` or `len(qs)` just to test emptiness | Loads every row | `qs.exists()` |
| `len(qs)` when you only need the number | Loads every row | `qs.count()` |
| Looping and accessing related objects | N+1 queries | `select_related` / `prefetch_related` |
| Relying on default row order | Order changes between runs | Add `order_by` or `Meta.ordering` |
| Using `qs[-1]` | `ValueError`: negative indexing unsupported | `order_by("-field").first()` |
| Filtering a sliced QuerySet | `TypeError`: cannot filter a sliced query | Filter first, slice last |
| Read-modify-write for counters | Lost updates under concurrency | `F()` expressions with `update()` |
| Assuming `update()` calls `save()` | Custom `save()` logic and `auto_now` skipped | Know the differences, or loop and `save()` |
| Assuming `bulk_create` runs `save()` | Slug generation and signals skipped | Compute fields before the call |
| `get_or_create` without a unique constraint | Duplicate rows under concurrency | Add `unique=True` or `UniqueConstraint` |
| Deleting with the wrong filter | Wrong rows gone | `count()` first, then delete |
| Forgetting `all()` in `Post.objects.all().delete()` | `AttributeError` (a safety feature) | Use `all()` on purpose |
| Passing a QuerySet to `json.dumps` | `TypeError`: not serializable | `list(qs.values(...))` and `JsonResponse(..., safe=False)` |
| Expecting the QuerySet cache to refresh itself | Stale results | Build a new QuerySet or call `refresh_from_db()` for one object |
| Putting heavy queries in templates | Hidden queries, slow pages | Prepare data in the view |

---

## 12. Practice Exercises

- Open the shell and create five posts in three different ways: the constructor plus `save()`, `create()`, and `bulk_create()`. Compare which ones set a slug via `save()`.
- Use `get_or_create` on a `Category` twice with the same slug. Print `created` each time.
- Write queries for: all published posts, all posts with more than 100 views, all posts whose title contains "django" in any case, all posts without a category, the three most viewed posts.
- Print `qs.query` for each of the queries above and match the lookups to the `WHERE` clauses.
- Prove laziness: build a QuerySet, run `len(connection.queries)` (with `DEBUG = True`) before and after iterating it. Then iterate again and see no new query.
- Compare `if qs:`, `qs.exists()`, `len(qs)` and `qs.count()` by counting how many rows each loads.
- Increment `views` with a plain `post.views += 1; post.save()` and then with `F("views") + 1`. Explain the difference in a comment.
- Use `values_list("slug", flat=True)` to build a list of slugs, and `in_bulk()` to fetch three posts by id.
- Delete one post and read the returned tuple. Then delete a post that has comments and see the cascade counts.
- Rewrite your Phase 01 views (`post_list`, `post_detail`, `post_create`, `post_delete`) so they use `Post.objects` instead of the `POSTS` list.
- Add `select_related("author", "category")` to the list view, open the debug toolbar, and compare the SQL query count before and after.
- Write a `bulk_update` that adds a prefix to the titles of all draft posts, and check that `updated_at` did not change.

---

## 13. Resources

- Django docs, Making queries (the main tutorial for the ORM): https://docs.djangoproject.com/en/5.2/topics/db/queries/
- Django docs, QuerySet API reference: https://docs.djangoproject.com/en/5.2/ref/models/querysets/
- Django docs, Model instance reference (`save`, `delete`, `refresh_from_db`): https://docs.djangoproject.com/en/5.2/ref/models/instances/
- Django docs, Managers: https://docs.djangoproject.com/en/5.2/topics/db/managers/
- Django docs, Database access optimization: https://docs.djangoproject.com/en/5.2/topics/db/optimization/
- Django docs, Shortcuts (`get_object_or_404`, `get_list_or_404`): https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/
- Django docs, Query expressions (`F`, `Q`, `Func`): https://docs.djangoproject.com/en/5.2/ref/models/expressions/
- Django docs, Asynchronous support (async ORM): https://docs.djangoproject.com/en/5.2/topics/async/

---

## Summary

> [!success] Key takeaways
> - `Model.objects` is the manager. Its methods return QuerySets, which describe a query and run it only when evaluated.
> - Create with `create()` or `save()`. Use `get_or_create` and `update_or_create` for "find or make", ideally with a unique constraint. `bulk_create` is fast but skips `save()` and signals.
> - Read with `get()` for exactly one row (it raises `DoesNotExist` or `MultipleObjectsReturned`), and `filter()` / `exclude()` for many. Use `order_by`, slicing, `first()`, `values()` and `values_list()` to shape results.
> - QuerySets are lazy, chainable and cached. Iterating, `len()`, `bool()` and indexing trigger SQL. Use `exists()` and `count()` rather than loading rows to answer simple questions.
> - Update one object with `save()` (optionally `update_fields`), many rows with `update()`. `update()` skips `save()`, signals and `auto_now`. Use `F()` for counters so the database does the arithmetic.
> - `delete()` returns how many rows went, including cascades. Always check the filter before a bulk delete.
> - In views, use `get_object_or_404` for single objects, keep queries in the view or model layer, and avoid queries in loops with `select_related` and `prefetch_related`.
> - Print `qs.query` and watch the debug toolbar to see what SQL your code really produces.

---