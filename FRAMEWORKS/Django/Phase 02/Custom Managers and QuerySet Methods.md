> [!abstract] Goal
> Move repeated query logic out of views and into the model layer. Understand what a manager is, write a custom `QuerySet` with chainable methods such as `published()` and `with_related()`, attach it with `as_manager()` or `from_queryset()`, add manager-only helpers, and avoid the traps of default managers that hide rows. By the end you can write `Post.objects.published().with_related().search("django")` and fix a performance or visibility rule in exactly one place.

---
## 1. The Problem: Query Logic Gets Copied
Without custom managers, the same conditions end up pasted into many views:

```python
# blog/views.py
def post_list(request):
    posts = Post.objects.filter(status="published").select_related("author", "category")
    ...

def category_detail(request, slug):
    posts = Post.objects.filter(status="published", category__slug=slug).select_related("author", "category")
    ...

def feed(request):
    posts = Post.objects.filter(status="publishd")        # typo, silently returns nothing
    ...
```

Problems:

- A rule such as "what counts as published" lives in many places. Changing it means hunting them all down.
- Typos in string values are not caught.
- Performance fixes (`select_related`) have to be repeated everywhere.
- Views get long, and the logic cannot be tested without going through a request.

The fix follows the rule from earlier notes: **fat models, thin views**. Name each query idea once, in the model layer.

---

## 2. What a Manager Is

Every model class has a **manager**: the interface through which database query operations are provided. If you do not declare one, Django adds `objects`, an instance of `django.db.models.Manager`.

| Piece | Role |
|---|---|
| `Manager` | Entry point on the **class** (`Post.objects`). Table-wide operations |
| `QuerySet` | A lazy, chainable query. Returned by manager methods such as `filter()` |
| Custom QuerySet method | A reusable, chainable step (`published()`) |
| Custom manager method | A table-level helper that is not a query step (`create_draft()`) |

```mermaid
flowchart LR
    A["Post.objects (Manager)"] --> B["PostQuerySet"]
    B -->|".published()"| C["PostQuerySet"]
    C -->|".with_related()"| D["PostQuerySet"]
    D -->|"iterate"| E[("SQL runs")]
```

Two facts worth remembering:

- Managers are reachable from the **class**, not from instances. `Post.objects.all()` works, `post.objects` raises `AttributeError`.
- The manager methods `all`, `filter`, `exclude`, `get`, `create` and so on are really **QuerySet** methods that the manager forwards to a fresh QuerySet.

---

## 3. Custom QuerySet Methods (The Preferred Way)

Subclass `QuerySet`, add methods that **return a QuerySet**, and attach it to the model.

```python
# blog/models.py
from django.db import models
from django.db.models import Count, Q
from django.urls import reverse


class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status=self.model.Status.PUBLISHED)

    def drafts(self):
        return self.filter(status=self.model.Status.DRAFT)

    def by_author(self, user):
        return self.filter(author=user)

    def in_category(self, slug):
        return self.filter(category__slug=slug)

    def popular(self, min_views=100):
        return self.filter(views__gte=min_views)

    def search(self, term):
        term = (term or "").strip()
        if not term:
            return self
        return self.filter(Q(title__icontains=term) | Q(body__icontains=term))

    def with_related(self):
        return self.select_related("author", "category").prefetch_related("tags")

    def with_comment_count(self):
        return self.annotate(
            comment_count=Count("comments", filter=Q(comments__is_approved=True), distinct=True)
        )


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "Draft"
        PUBLISHED = "published", "Published"

    # ... fields from earlier notes ...

    objects = PostQuerySet.as_manager()
```

`PostQuerySet.as_manager()` builds a manager that has every public method of the QuerySet, so the same methods work on the manager and chain with each other:

```python
Post.objects.published()
Post.objects.published().popular(500)
Post.objects.published().in_category("tutorials").search("django").with_related().with_comment_count()
```

### 3.1 Why `self.model`?

Inside a QuerySet, `self.model` is the model class. Using `self.model.Status.PUBLISHED` avoids importing `Post` into the QuerySet class (which is defined **above** `Post`) and keeps the class reusable for abstract bases.

### 3.2 Rules for good QuerySet methods

| Rule | Reason |
|---|---|
| Return a QuerySet (usually `self.filter(...)`) | Keeps the chain going |
| Name methods after the meaning (`published`, `visible_to`) | Reads like a sentence at the call site |
| Do not evaluate inside (`list()`, `len()`, `.count()`) unless the method is a terminal one | Evaluation ends the chain and hits the database early |
| Return `self` (not `None`) when a filter does not apply | `search("")` should leave the QuerySet unchanged |
| Keep each method small and single-purpose | Methods combine; big ones do not |

A **terminal** method (one that returns a number, an object or a dict) is fine when it is clearly a final answer:

```python
class PostQuerySet(models.QuerySet):
    def total_views(self):
        return self.aggregate(total=models.Sum("views", default=0))["total"]
```

```python
Post.objects.published().total_views()
```

### 3.3 Visibility rules in one place

The most valuable use: a permission-like rule that must be applied consistently.

```python
class PostQuerySet(models.QuerySet):
    def visible_to(self, user):
        if user.is_staff:
            return self
        if user.is_authenticated:
            return self.filter(Q(status=self.model.Status.PUBLISHED) | Q(author=user))
        return self.published()
```

```python
def post_detail(request, slug):
    post = get_object_or_404(Post.objects.visible_to(request.user), slug=slug)
```

Now "who can see what" is defined once and can be unit tested.

---

## 4. Custom Managers

A **manager** class is the right place for behavior that is not a chainable query step: creating objects with special rules, or changing the base set of rows.

### 4.1 Manager-only helpers

```python
from django.utils.text import slugify


class PostManager(models.Manager):
    def create_draft(self, *, title, body, author):
        slug = self._unique_slug(title)
        return self.create(title=title, slug=slug, body=body, author=author)

    def _unique_slug(self, title):
        base = slugify(title) or "post"
        slug, n = base, 2
        while self.filter(slug=slug).exists():
            slug = f"{base}-{n}"
            n += 1
        return slug
```

```python
post = Post.objects.create_draft(title="Hello", body="...", author=user)
```

Django's own `User.objects.create_user()` is the same idea.

### 4.2 Changing the starting QuerySet with `get_queryset()`

```python
class PublishedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(status="published")
```

```python
class Post(models.Model):
    ...
    objects = models.Manager()
    published = PublishedManager()
```

```python
Post.published.all()          # only published posts
Post.objects.all()            # every post
```

This works, but it has weaknesses compared with QuerySet methods (section 7). The QuerySet-method style is usually the better design.

### 4.3 Combining a QuerySet with extra manager methods: `from_queryset()`

`as_manager()` gives you a manager with **only** the QuerySet's methods. When you also want manager-only helpers, build the manager from the QuerySet and subclass it:

```python
class PostManager(models.Manager.from_queryset(PostQuerySet)):
    def create_draft(self, *, title, body, author):
        ...


class Post(models.Model):
    ...
    objects = PostManager()
```

Now `Post.objects.published()` and `Post.objects.create_draft(...)` both exist.

| Goal | Use |
|---|---|
| Only chainable query methods | `objects = PostQuerySet.as_manager()` |
| Query methods plus manager-only helpers | `PostManager(models.Manager.from_queryset(PostQuerySet))` |
| Only a changed starting set of rows | `get_queryset()` override (use with care) |

> [!note]
> `from_queryset()` copies every public QuerySet method (names not starting with an underscore) onto the manager. If a QuerySet method should **not** be available on the manager, set `queryset_only = True` on that method. Methods whose names start with an underscore are never copied.

---

## 5. Managers and Relationships

Reverse relationships build their related manager from the **default manager's class**, so your custom methods are available there too:

```python
category.posts.published()                  # custom method on a reverse foreign key
user.posts.published().with_comment_count()
tag.posts.published()                       # many-to-many reverse
```

This is a good reason to put logic in a QuerySet and attach it with `as_manager()` or `from_queryset()`: the same vocabulary works from every direction.

```python
# In a view
category = get_object_or_404(Category, slug=slug)
posts = category.posts.published().with_related()
```

> [!tip]
> The related manager already filters on `category=category`. You do not need `in_category()` there. That method is for starting from `Post.objects`.

---

## 6. Default Manager, Base Manager and Multiple Managers

You can declare several managers on one model:

```python
class Post(models.Model):
    objects = PostManager()
    all_posts = models.Manager()
```

| Concept | Meaning |
|---|---|
| **Default manager** | The **first** manager declared on the model (or the one named in `Meta.default_manager_name`). Available as `Post._default_manager` |
| **Base manager** | A plain `Manager` (unless `Meta.base_manager_name` says otherwise). Django uses it to fetch related objects by foreign key and during certain internal operations. Available as `Post._base_manager` |

The default manager is used by many parts of Django that never see your name for it:

| Feature | Which manager it uses |
|---|---|
| `get_object_or_404(Post, ...)` | Default manager (when you pass the model class) |
| The admin | Default manager |
| Reverse related managers (`category.posts`) | Class of the default manager |
| Generic class-based views (Phase 03) | Default manager |
| `dumpdata` | Base manager (all rows are dumped) |
| Following a forward foreign key (`comment.post`) | Base manager |

```python
class Meta:
    default_manager_name = "objects"      # choose explicitly instead of relying on order
```

### 6.1 Migrations and managers

Managers are **not** included in migrations by default. If a data migration needs custom manager methods, set `use_in_migrations = True` on the manager class. Most projects never need this, because data migrations should use simple, self-contained queries.

---

## 7. Why Filtering the Default Manager Is Risky

Suppose the default manager hides unpublished posts:

```python
class Post(models.Model):
    objects = PublishedManager()         # default manager that filters
```

Everything that uses the default manager now sees only published rows:

- The **admin** cannot list or edit drafts.
- `get_object_or_404(Post, pk=...)` returns 404 for a draft, even for its author.
- Reverse relations such as `category.posts.all()` hide drafts.
- It is easy to forget that `Post.objects.count()` is not the real total.
- Soft-delete variants are worse. A hidden "deleted" row can still block a unique constraint, and `on_delete` collectors may behave in surprising ways.

> [!warning]
> The Django documentation advises against filtering out rows in the **default** manager. Keep `objects` returning everything, and make filters explicit and named: `Post.objects.published()`.

If you do want a filtered manager, keep it as a **second** manager with its own name and declare an unfiltered one first:

```python
class Post(models.Model):
    objects = PostManager()                      # default, unfiltered
    published_only = PublishedManager()          # opt-in
```

### 7.1 A soft-delete sketch

```python
class SoftDeleteQuerySet(models.QuerySet):
    def alive(self):
        return self.filter(deleted_at__isnull=True)

    def dead(self):
        return self.filter(deleted_at__isnull=False)

    def soft_delete(self):
        return self.update(deleted_at=timezone.now())
```

```python
class Article(models.Model):
    deleted_at = models.DateTimeField(null=True, blank=True)
    objects = SoftDeleteQuerySet.as_manager()
```

```python
Article.objects.alive()
Article.objects.filter(author=user).soft_delete()
```

Because `alive()` is an explicit call, nothing in Django's internals is surprised, and the rule still lives in one place.

---

## 8. Using Managers in Views and Templates

```python
# blog/views.py
def post_list(request):
    posts = (
        Post.objects
        .published()
        .search(request.GET.get("q"))
        .with_related()
        .with_comment_count()
    )
    return render(request, "blog/post_list.html", {"posts": posts})


def post_detail(request, slug):
    post = get_object_or_404(Post.objects.visible_to(request.user).with_related(), slug=slug)
    return render(request, "blog/post_detail.html", {"post": post})
```

The views now say **what** they want, and the model layer says **how**. When you later change `published()` (for example to also require `published_at <= now`), every page follows.

> [!important]
> Keep queries out of templates. A template should receive already-built QuerySets. Calling `.filter()` or `.count` on relations inside a loop recreates the N+1 problem.

### 8.1 Model methods vs QuerySet methods

| Question | Put it in |
|---|---|
| "Facts about one object" (`is_draft`, `get_absolute_url`, `reading_time`) | Model method or property |
| "A selection of many objects" (`published`, `popular`) | QuerySet method |
| "Create or fetch with special rules" | Manager method |
| "A workflow over several models" (publish a post, notify followers, send email) | A service function, covered later |

---

## 9. Type Hints and Editors

`as_manager()` is dynamic, so editors may not know `Post.objects.published` exists. Two common helps:

```python
class Post(models.Model):
    objects: PostQuerySet = PostQuerySet.as_manager()     # annotation for editors
```

Projects that use a type checker usually add `django-stubs`, which understands managers built from QuerySets with a little extra configuration. This is optional for a learning project.

---

## 10. Testing

Custom query logic is easy to test because it needs no HTTP request:

```python
from django.test import TestCase

from blog.models import Post


class PostQuerySetTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.user = User.objects.create_user("ana", password="x")
        cls.draft = Post.objects.create(title="D", slug="d", body="b", author=cls.user, status="draft")
        cls.live = Post.objects.create(title="L", slug="l", body="b", author=cls.user, status="published")

    def test_published_hides_drafts(self):
        self.assertQuerySetEqual(Post.objects.published(), [self.live])

    def test_search_empty_term_returns_everything(self):
        self.assertEqual(Post.objects.search("").count(), 2)

    def test_visible_to_anonymous_sees_only_published(self):
        from django.contrib.auth.models import AnonymousUser
        self.assertQuerySetEqual(Post.objects.visible_to(AnonymousUser()), [self.live])

    def test_with_related_query_count(self):
        with self.assertNumQueries(2):
            for post in Post.objects.with_related():
                post.author.username
                list(post.tags.all())
```

`assertQuerySetEqual` compares a QuerySet to a list (use `ordered=False` when the order is not defined).

---

## 11. Design Guidelines

| Guideline | Reason |
|---|---|
| Prefer QuerySet methods over manager methods for anything chainable | They work at the start of a query **and** in the middle of one, and on related managers |
| Keep `objects` unfiltered | Admin, 404 shortcuts and relations behave as everyone expects |
| One method, one idea | `published()` and `popular()` combine; `published_and_popular()` does not scale |
| Name for meaning, not implementation | `visible_to(user)` survives rule changes, `filter_status_and_author()` does not |
| Put performance helpers in methods (`with_related`) | Fix N+1 once, for every caller |
| Do not hide expensive queries behind innocent names | A method that evaluates the QuerySet should say so |
| Do not put request or HTTP code in managers | Pass in what you need (a user, a term). Keep them framework-light |
| Write tests for rules (`visible_to`, `published`) | They are business rules, and they change |
| Avoid a giant QuerySet class | If it grows past a screen or two, split by purpose (mixins) or move workflows into services |

### 11.1 Reusing a QuerySet via mixins

```python
class TimeStampedQuerySet(models.QuerySet):
    def recent(self, days=7):
        return self.filter(created_at__gte=timezone.now() - timedelta(days=days))


class PostQuerySet(TimeStampedQuerySet):
    def published(self):
        ...
```

Any model with `created_at` can reuse `TimeStampedQuerySet`.

---

## 12. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Method returns a list or `None` instead of a QuerySet | Chaining fails (`'list' object has no attribute 'filter'`) | Return `self.filter(...)` |
| Evaluating inside a chainable method (`list(self.filter(...))`) | Extra query and a broken chain | Return the QuerySet |
| Filtering inside the default manager's `get_queryset()` | Admin and `get_object_or_404` hide rows | Keep `objects` unfiltered, add explicit methods |
| Declaring a filtered manager first | It becomes the default manager | Declare the unfiltered manager first or set `default_manager_name` |
| Using `as_manager()` and expecting manager-only helpers | `AttributeError` | `Manager.from_queryset(...)` plus a subclass |
| Defining the helper on the manager but wanting to chain it | `QuerySet` has no such method | Put chainable logic on the QuerySet |
| Referencing the model class inside the QuerySet above the model | `NameError` at import | Use `self.model` |
| Accessing `post.objects` on an instance | `AttributeError: Manager isn't accessible via Post instances` | Use `Post.objects` |
| `search()` that returns `none()` for an empty term | Empty search page shows nothing | Return `self` when there is nothing to filter |
| Duplicated logic in views and in the manager | Rules drift apart | Delete the view copy and call the method |
| Assuming `bulk_create` or `update()` go through a manager's custom `create` | The custom logic is skipped | Know which paths call it |
| Giant methods that mix filters, annotations and ordering | Cannot be recombined | Split into small steps |
| Combining `with_comment_count()` and another annotation on a second many-to-many without `distinct` | Inflated counts | Use `distinct=True` or subqueries (see aggregation) |
| Forgetting that the custom QuerySet applies to related managers only if it is on the default manager | `category.posts.published()` fails | Make the QuerySet-backed manager the default |
| Putting request objects into manager methods | Hard to test, hidden coupling | Pass plain values (a user, a string) |

---

## 13. Practice Exercises

- Create a `PostQuerySet` with `published()`, `drafts()`, `popular(min_views)` and `search(term)`, attach it with `as_manager()`, and use each method in the shell.
- Chain all four methods in one expression and print `qs.query` to see the single SQL statement.
- Add `with_related()` and `with_comment_count()`. Count the queries on the post list page before and after, using the debug toolbar.
- Write `visible_to(user)` for anonymous visitors, logged-in users and staff, then add tests for all three cases.
- Replace every `Post.objects.filter(status=...)` in your Phase 01 views with the named methods, and confirm the pages still behave the same.
- Call `category.posts.published()` and `user.posts.drafts()` from the shell and explain why the custom methods exist on those related managers.
- Turn the QuerySet into a manager with `from_queryset()` and add a `create_draft()` helper that generates a unique slug.
- Make a deliberately filtered default manager, then open the admin and a `get_object_or_404` view. Observe what disappears, then fix it by moving the filter into an explicit method.
- Build a `SoftDeleteQuerySet` with `alive()`, `dead()` and `soft_delete()` for a new `Article` model, and test that `soft_delete()` does not remove rows.
- Add a `recent(days)` method in a reusable `TimeStampedQuerySet` and use it from two different models.
- Write a test using `assertNumQueries` that proves `with_related()` keeps the query count constant when the number of posts grows.

---

## 14. Resources

- Django docs, Managers: https://docs.djangoproject.com/en/5.2/topics/db/managers/
- Django docs, QuerySet API reference: https://docs.djangoproject.com/en/5.2/ref/models/querysets/
- Django docs, Model `Meta` options (`default_manager_name`, `base_manager_name`): https://docs.djangoproject.com/en/5.2/ref/models/options/
- Django docs, Making queries: https://docs.djangoproject.com/en/5.2/topics/db/queries/
- Django docs, Database access optimization: https://docs.djangoproject.com/en/5.2/topics/db/optimization/
- Django docs, Testing tools (`assertQuerySetEqual`, `assertNumQueries`): https://docs.djangoproject.com/en/5.2/topics/testing/tools/
- Django docs, Writing migrations (managers in migrations): https://docs.djangoproject.com/en/5.2/topics/migrations/#model-managers

---

## Summary

> [!success] Key takeaways
> - A manager is the class-level entry point for queries (`Post.objects`). A QuerySet is the lazy, chainable object it returns. Managers are not reachable from instances.
> - Put reusable, chainable query logic in a custom `QuerySet` subclass and attach it with `as_manager()`. This gives you `Post.objects.published().popular().with_related()` and also works on related managers such as `category.posts`.
> - Use `Manager.from_queryset(...)` plus a subclass when you also need manager-only helpers such as `create_draft()`.
> - Methods should return QuerySets, be small and named for meaning, and return `self` when a filter does not apply. Use `self.model` instead of naming the model class.
> - Keep the default manager unfiltered. A filtered default manager hides rows from the admin, `get_object_or_404` and related lookups. Prefer explicit methods (`published()`, `alive()`) or a second, separately named manager.
> - Rules such as `visible_to(user)` and performance helpers such as `with_related()` belong in one place, so every view benefits and changes are made once.
> - Facts about one object go on model methods, selections of many on QuerySet methods, creation rules on manager methods, and multi-model workflows in services.
> - Query logic is easy to unit test without HTTP. Test the rules and use `assertNumQueries` to protect performance.

---