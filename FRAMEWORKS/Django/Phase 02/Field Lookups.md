> [!abstract] Goal
> Go beyond simple `filter(field=value)`. Use the full set of field lookups (text, number, date, null, membership), combine conditions with `Q` objects (AND, OR, NOT), compare and calculate with `F` expressions, and build filters dynamically from user input without opening a security hole. By the end you can write a search and filter page for the blog with a handful of readable queries.

---
## 1. Anatomy of a Lookup
A keyword argument to `filter()`, `exclude()` or `get()` has the shape:

```text
field_path __ lookup = value
```

```python
Post.objects.filter(title__icontains="django")
#                   ^^^^^  ^^^^^^^^^^
#                   field  lookup
```

- The **field path** can cross relationships using more double underscores: `author__profile__bio`.
- The **lookup** is the last part and says how to compare. If you leave it out, Django uses `exact`.
- The **value** is escaped and passed to the database as a parameter, so lookups are safe from SQL injection.

```mermaid
flowchart LR
    A["category"] --> B["__"]
    B --> C["name"]
    C --> D["__"]
    D --> E["istartswith"]
    E --> F["= 'tut'"]
```

`Post.objects.filter(category__name__istartswith="tut")` follows `Post.category`, reads `Category.name`, then applies `istartswith`.

The examples use the `Post`, `Category` and `Comment` models from the earlier notes. Try them in `python manage.py shell`.

### 1.1 The `pk` shortcut

`pk` always means "the primary key field", whatever its real name is.

```python
Post.objects.get(pk=1)
Post.objects.filter(pk__in=[1, 2, 3])
```

---

## 2. Lookup Reference

### 2.1 Equality and text

| Lookup | Example | SQL idea |
|---|---|---|
| `exact` (default) | `title="Hello"` | `= 'Hello'` |
| `iexact` | `title__iexact="hello"` | case-insensitive `=` |
| `contains` | `title__contains="Django"` | `LIKE '%Django%'` |
| `icontains` | `title__icontains="django"` | case-insensitive `LIKE` |
| `startswith` / `istartswith` | `title__startswith="How"` | `LIKE 'How%'` |
| `endswith` / `iendswith` | `slug__endswith="-guide"` | `LIKE '%-guide'` |
| `regex` / `iregex` | `title__iregex=r"^(how|why)\b"` | database regular expression |

> [!note]
> On SQLite, `contains`, `startswith` and `endswith` are **not** case-sensitive for ASCII text, because SQLite's `LIKE` ignores case. On PostgreSQL they are. Use the `i` versions when you mean case-insensitive, so the code behaves the same everywhere.

`contains` searches are fine for small tables, but a leading wildcard (`LIKE '%word%'`) cannot use a normal index. For real search on big tables use PostgreSQL full-text search or a search engine (covered in a later phase).

### 2.2 Comparison and ranges

| Lookup | Example | SQL idea |
|---|---|---|
| `gt` | `views__gt=100` | `> 100` |
| `gte` | `views__gte=100` | `>= 100` |
| `lt` | `views__lt=10` | `< 10` |
| `lte` | `views__lte=10` | `<= 10` |
| `range` | `views__range=(10, 100)` | `BETWEEN 10 AND 100` (inclusive) |

```python
from datetime import timedelta
from django.utils import timezone

week_ago = timezone.now() - timedelta(days=7)
Post.objects.filter(created_at__gte=week_ago)
```

### 2.3 Membership

```python
Post.objects.filter(status__in=["draft", "published"])
Post.objects.filter(pk__in=[1, 2, 3])
```

`in` also accepts another QuerySet, which becomes a **subquery**:

```python
staff_posts = Post.objects.filter(author__in=User.objects.filter(is_staff=True))
```

An empty list is fine: `filter(pk__in=[])` returns an empty QuerySet without error.

### 2.4 `NULL` checks

```python
Post.objects.filter(category__isnull=True)      # IS NULL
Post.objects.filter(category__isnull=False)     # IS NOT NULL
Post.objects.filter(category=None)              # same as isnull=True
```

> [!warning]
> Never write `category__exact=None` thinking it is special. Django translates `=None` into `IS NULL` for you, but other comparisons with `NULL` (such as `views__gt=None`) are errors. Use `isnull` to be explicit.

### 2.5 Dates and times

| Lookup | Example |
|---|---|
| `date` | `created_at__date=timezone.localdate()` |
| `year` | `created_at__year=2025` |
| `month` | `created_at__month=3` |
| `day` | `created_at__day=15` |
| `week` | `created_at__week=10` (ISO week number) |
| `week_day` | `created_at__week_day=2` (1 is Sunday, 7 is Saturday) |
| `quarter` | `created_at__quarter=1` |
| `hour`, `minute`, `second` | `created_at__hour__gte=9` |
| `time` | `created_at__time__gte=time(9, 0)` |

```python
Post.objects.filter(created_at__year=2025, created_at__month=3)
```

> [!important]
> With `USE_TZ = True`, these lookups for `DateTimeField` use the **current time zone** (set by `TIME_ZONE` or activated per request), not UTC. A post created at 23:30 UTC may belong to "tomorrow" in your zone. Use `timezone.localdate()` and `timezone.now()` rather than `date.today()` and `datetime.now()`.

> [!tip]
> `created_at__year=2025` becomes an index-friendly range comparison, and `created_at__gte=...` with `created_at__lt=...` works the same way. Lookups such as `__month` or `__hour` apply a function to the column, so a plain index cannot help. For large tables, prefer explicit ranges.

### 2.6 Transforms

Some lookups can be preceded by a **transform**, which changes the value before comparing it.

```python
Post.objects.filter(title__length__gt=50)          # LENGTH(title) > 50
Post.objects.filter(title__lower__startswith="how")
```

`lower`, `upper` and `length` are available on text fields, and the date parts in 2.5 are transforms too. `Lower`, `Length` and others are also usable as functions (section 8).

### 2.7 `JSONField` lookups

```python
# profile.preferences is a JSONField
Profile.objects.filter(preferences__theme="dark")            # key lookup
Profile.objects.filter(preferences__notifications__email=True)
Profile.objects.filter(preferences__has_key="theme")
Profile.objects.filter(preferences__contains={"theme": "dark"})
```

Support for individual JSON lookups varies slightly between databases. Test on the database you deploy to.

### 2.8 Spanning relationships

```python
Comment.objects.filter(post__author__username="ana")        # forward, through two foreign keys
Post.objects.filter(comments__body__icontains="thanks")      # reverse, uses related_name
Post.objects.filter(tags__name__in=["django", "python"])     # many-to-many
```

### 2.9 Multi-valued relationships: one `filter()` or two?

With a "many" relationship, the position of conditions matters.

```python
# One filter call: conditions must be true for the SAME comment
Post.objects.filter(comments__is_approved=True, comments__body__icontains="thanks")

# Two filter calls: each condition can be satisfied by a DIFFERENT comment
Post.objects.filter(comments__is_approved=True).filter(comments__body__icontains="thanks")
```

The first finds posts with an approved comment that also contains "thanks". The second finds posts that have *some* approved comment and *some* (possibly different) comment containing "thanks". Both can return duplicate posts, so add `.distinct()`.

---

## 3. `exclude()` and Negation

```python
Post.objects.exclude(status="draft")
Post.objects.exclude(status="draft", category__isnull=True)    # NOT (draft AND no category)
```

Several arguments inside one `exclude()` are combined with AND, and the whole group is negated. This often surprises people:

| Call | Meaning |
|---|---|
| `exclude(a=1, b=2)` | Rows where **not** (a is 1 **and** b is 2) |
| `exclude(a=1).exclude(b=2)` | Rows where a is not 1 **and** b is not 2 |

Django handles `NULL` for you in `exclude()` on nullable fields, so `exclude(category__name="News")` still includes posts that have no category at all.

---

## 4. Q Objects: AND, OR, NOT

Keyword arguments in `filter()` are always ANDed. For OR and for more complex logic, wrap conditions in `Q`.

```python
from django.db.models import Q

Post.objects.filter(Q(status="published") | Q(author=request.user))     # OR
Post.objects.filter(Q(status="published") & Q(views__gte=100))           # AND (same as comma)
Post.objects.filter(~Q(status="draft"))                                  # NOT
```

| Operator | Meaning |
|---|---|
| `\|` | OR |
| `&` | AND |
| `~` | NOT |

```mermaid
flowchart TD
    A["filter(...)"] --> B["Q(status='published')"]
    A --> C["OR"]
    C --> D["Q(author=me) AND ~Q(is_hidden=True)"]
```

### 4.1 Grouping with parentheses

Python operator precedence is `~`, then `&`, then `|`. Use parentheses to be clear:

```python
# Published posts that are either popular or by me
Post.objects.filter(
    Q(status="published") & (Q(views__gte=1000) | Q(author=request.user))
)
```

### 4.2 Mixing `Q` with keyword arguments

```python
Post.objects.filter(
    Q(title__icontains="django") | Q(body__icontains="django"),
    status="published",
)
```

> [!warning]
> Positional `Q` objects must come **before** keyword arguments. `filter(status="published", Q(...))` is a syntax error.

### 4.3 A search box

```python
def post_list(request):
    posts = Post.objects.filter(status=Post.Status.PUBLISHED).select_related("author")
    q = request.GET.get("q", "").strip()
    if q:
        posts = posts.filter(
            Q(title__icontains=q)
            | Q(body__icontains=q)
            | Q(author__username__icontains=q)
            | Q(category__name__icontains=q)
        )
    return render(request, "blog/post_list.html", {"posts": posts, "q": q})
```

An OR across several joined tables can return a row more than once when it matches through a "many" relation. Foreign keys that point at one row (author, category) do not cause duplicates. Many-to-many or reverse relations do, so add `.distinct()` there.

### 4.4 Building a `Q` dynamically

Start from an empty `Q()` and combine. An empty `Q()` is ignored when combined with others.

```python
terms = q.split()
query = Q()
for term in terms:
    query &= Q(title__icontains=term) | Q(body__icontains=term)   # every word must appear somewhere
posts = Post.objects.filter(query)
```

For "any of these fields" you can use `functools.reduce`:

```python
import operator
from functools import reduce

fields = ["title", "body", "author__username"]
query = reduce(operator.or_, (Q(**{f"{field}__icontains": q}) for field in fields))
posts = Post.objects.filter(query)
```

> [!note]
> `reduce` raises an error on an empty list, so make sure `fields` is never empty. Starting from `Q()` and using `|=` in a loop avoids that.

---

## 5. F Expressions

An `F()` object is a **reference to a field's value inside the database**. It lets the database compare or calculate with columns, without pulling the data into Python first.

```python
from django.db.models import F
```

### 5.1 Comparing two fields

```python
# Posts edited after they were created
Post.objects.filter(updated_at__gt=F("created_at"))

# Comments whose author is the post's author
Comment.objects.filter(author=F("post__author"))
```

`F` can follow relationships with the same `__` syntax, which adds a join.

### 5.2 Arithmetic

```python
Post.objects.filter(views__gt=F("likes_count") * 10)
Post.objects.update(views=F("views") + 1)
Post.objects.update(price=F("price") * 1.10)           # in a model with a price field
```

Supported operators: `+`, `-`, `*`, `/`, `%`, `**`.

Dates work with `timedelta`:

```python
from datetime import timedelta

# Posts updated more than a day after creation
Post.objects.filter(updated_at__gt=F("created_at") + timedelta(days=1))
```

### 5.3 Atomic counters

```python
# WRONG: read-modify-write. Two requests at once lose an increment.
post.views = post.views + 1
post.save()

# RIGHT: one UPDATE, calculated by the database
Post.objects.filter(pk=post.pk).update(views=F("views") + 1)
```

The SQL is `UPDATE blog_post SET views = views + 1 WHERE id = ...`. Because the database does the addition in one statement, concurrent requests cannot overwrite each other.

You can also use `F` with `save()`:

```python
post.views = F("views") + 1
post.save(update_fields=["views"])
post.refresh_from_db(fields=["views"])      # now views holds a number again
```

> [!warning]
> After `save()` with an `F` expression, the attribute on the Python object is still the expression, not a number. Call `refresh_from_db()` before reading or reusing it. Also note that repeating the same save without reloading increments twice.

### 5.4 Ordering and nulls

```python
Post.objects.order_by(F("published_at").desc(nulls_last=True))
Post.objects.order_by(F("category__name").asc(nulls_first=True))
```

`nulls_first` and `nulls_last` control where `NULL` values appear. Without them, the position depends on the database.

### 5.5 `F` with `annotate`

```python
Post.objects.annotate(age=timezone.now() - F("created_at"))
```

Annotation, aggregation and grouping get their own topic next. Here, just note that `F` is the building block for computed columns.

---

## 6. Related Expressions

`F` is one of several **query expressions** in `django.db.models`. These are the ones you will meet early.

| Expression | Purpose | Example |
|---|---|---|
| `Value` | A constant in a query | `Value("draft")` |
| `Func` family | Database functions | `Lower("title")`, `Length("body")` |
| `Coalesce` | First non-null value | `Coalesce("subtitle", Value(""))` |
| `Concat` | Join strings | `Concat("first_name", Value(" "), "last_name")` |
| `Case` / `When` | Conditional value (SQL `CASE`) | see below |
| `Exists` | Subquery that yields true or false | see below |
| `OuterRef` | Refers to the outer query inside a subquery | see below |

```python
from django.db.models import Case, When, Value, IntegerField, Exists, OuterRef
from django.db.models.functions import Lower, Length, Coalesce

# Compute a label per row
Post.objects.annotate(
    size=Case(
        When(views__gte=1000, then=Value("popular")),
        When(views__gte=100, then=Value("rising")),
        default=Value("new"),
    )
)

# Sort case-insensitively
Post.objects.order_by(Lower("title"))

# Posts that have at least one approved comment
approved = Comment.objects.filter(post=OuterRef("pk"), is_approved=True)
Post.objects.filter(Exists(approved))
```

`Exists` is usually faster and cleaner than joining across a reverse relation and then calling `distinct()`.

---

## 7. Dynamic Filters from Request Data

A typical list page lets users filter by category, status, a date and a search term. Build the QuerySet step by step, adding conditions only when a value is present.

```python
def post_list(request):
    posts = Post.objects.filter(status=Post.Status.PUBLISHED).select_related("author", "category")

    category = request.GET.get("category")
    min_views = request.GET.get("min_views")
    since = request.GET.get("since")
    q = request.GET.get("q", "").strip()

    if category:
        posts = posts.filter(category__slug=category)

    if min_views and min_views.isdigit():
        posts = posts.filter(views__gte=int(min_views))

    if since:
        parsed = parse_date(since)             # from django.utils.dateparse import parse_date
        if parsed:
            posts = posts.filter(created_at__date__gte=parsed)

    if q:
        posts = posts.filter(Q(title__icontains=q) | Q(body__icontains=q))

    return render(request, "blog/post_list.html", {"posts": posts})
```

Because QuerySets are lazy and chainable, the database receives **one** query combining everything.

### 7.1 Never pass raw request data as lookups

> [!danger]
> This is a serious vulnerability:
> ```python
> Post.objects.filter(**request.GET.dict())      # NEVER
> ```
> A visitor can request `?author__password__startswith=pbkdf2` and probe private fields through relationships, one character at a time. Lookups are part of your **query language**, so the user must never choose them.

A safe pattern uses an allow-list that maps query parameters to lookups you wrote:

```python
ALLOWED_FILTERS = {
    "category": "category__slug",
    "status": "status",
    "author": "author__username",
}

filters = {
    lookup: request.GET[param]
    for param, lookup in ALLOWED_FILTERS.items()
    if request.GET.get(param)
}
posts = Post.objects.filter(**filters)
```

The same rule applies to sorting. Do not pass `request.GET["sort"]` to `order_by()` directly:

```python
SORTS = {"newest": "-created_at", "popular": "-views", "title": "title"}
posts = posts.order_by(SORTS.get(request.GET.get("sort"), "-created_at"))
```

> [!tip]
> Phase 03 covers Django forms. A small form class is the best place to validate and clean filter parameters (types, ranges, allowed choices), and libraries such as `django-filter` build on the same ideas.

---

## 8. Combining QuerySets

```python
published = Post.objects.filter(status="published")
mine = Post.objects.filter(author=request.user)

published | mine            # OR of the two (same model, no slicing)
published & mine            # AND
published.union(mine)       # SQL UNION, can combine different shapes
published.intersection(mine)
published.difference(mine)
```

`|` and `&` merge the conditions into one `WHERE`. `union()`, `intersection()` and `difference()` use SQL set operators, so afterwards you can only use a few methods (such as `order_by`, `values` and slicing). Prefer one QuerySet with `Q` when it fits.

---

## 9. Custom Lookups (Preview)

You can register your own lookup for a field type, for example `__ne` for "not equal":

```python
from django.db.models import Field, Lookup


@Field.register_lookup
class NotEqual(Lookup):
    lookup_name = "ne"

    def as_sql(self, compiler, connection):
        lhs, lhs_params = self.process_lhs(compiler, connection)
        rhs, rhs_params = self.process_rhs(compiler, connection)
        return f"{lhs} <> {rhs}", lhs_params + rhs_params
```

```python
Post.objects.filter(status__ne="draft")
```

You rarely need this. `exclude()` and `~Q()` cover most cases, but it shows that lookups are extensible.

---

## 10. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Misspelling a lookup (`title__icontain`) | `FieldError: Unsupported lookup` | Check the reference table |
| Using `exact` with `None` expecting a value match | Becomes `IS NULL` | Use `isnull` to be explicit |
| `filter(a=1 | b=2)` | Python `|` on values, wrong result or error | `filter(Q(a=1) | Q(b=2))` |
| Putting keyword arguments before `Q` arguments | `SyntaxError` | `Q` objects first |
| Forgetting parentheses mixing `&` and `|` | Unexpected precedence | Add parentheses |
| Expecting `exclude(a=1, b=2)` to mean "a is not 1 and b is not 2" | It negates the AND group | Chain two `exclude()` calls |
| Two `filter()` calls on a many relation when one was meant | Conditions match different related rows | Put them in one `filter()` |
| No `.distinct()` after filtering through a many relation | Duplicate rows | Add `.distinct()` |
| `post.views += 1; post.save()` | Lost updates under concurrency | `F("views") + 1` with `update()` |
| Reading a field after `save()` with an `F` expression | You see the expression, not a number | `refresh_from_db()` |
| `date.today()` or `datetime.now()` in queries | Naive values and time zone bugs | `timezone.now()`, `timezone.localdate()` |
| `contains` assumed case-sensitive on SQLite | Different results than PostgreSQL | Use `icontains` when you want case-insensitive |
| `filter(**request.GET.dict())` | Users probe private data | Allow-list parameters |
| Passing `request.GET["sort"]` to `order_by` | Users can sort by private fields | Map to allowed values |
| `__month` / `__hour` lookups on huge tables | Full table scans | Use range comparisons |
| Slicing a QuerySet and then using `|` or `&` | `TypeError` | Combine first, slice last |
| Using `reduce(operator.or_, [])` | `TypeError` on empty input | Start from `Q()` |

---

## 11. Practice Exercises

- Write queries for: posts with "django" in the title (any case), posts whose slug ends with "-guide", posts created in March 2025, posts created in the last 7 days, and posts with no category.
- Use `__in` with a list of slugs, then with a QuerySet subquery of staff users.
- Print `qs.query` for each lookup in the table in section 2 and match each one to its SQL operator.
- Use `Q` to find posts that are published **or** written by the current user. Then add "and not hidden" using `~Q`.
- Build a search view that matches any word in the title or body, and add `.distinct()` when you include a many-to-many tag lookup.
- Demonstrate the multi-valued relationship rule with comments: run the single `filter()` form and the chained form, then compare their results and the SQL.
- Add a `likes_count` field, then write a query for posts where `views` is greater than ten times `likes_count`.
- Increment a view counter with `F()`, then show in the shell that the instance still holds an expression until you call `refresh_from_db()`.
- Order posts case-insensitively with `Lower("title")` and put posts without a category last with `F(...).asc(nulls_last=True)`.
- Use `Case` and `When` to label posts as "popular", "rising" or "new" by their `views`.
- Use `Exists` and `OuterRef` to list posts that have at least one approved comment, and compare the SQL with the `distinct()` version.
- Build the filtering view from section 7 with an allow-list for filters and sorting, and test that `?author__password__startswith=x` has no effect.

---

## 12. Resources

- Django docs, Making queries: field lookups, `Q`, `F`: https://docs.djangoproject.com/en/5.2/topics/db/queries/
- Django docs, Field lookups reference: https://docs.djangoproject.com/en/5.2/ref/models/querysets/#field-lookups
- Django docs, Query expressions (`F`, `Value`, `Case`, `When`, `Exists`, `OuterRef`): https://docs.djangoproject.com/en/5.2/ref/models/expressions/
- Django docs, Database functions (`Lower`, `Length`, `Coalesce`, `Concat`): https://docs.djangoproject.com/en/5.2/ref/models/database-functions/
- Django docs, Querying `JSONField`: https://docs.djangoproject.com/en/5.2/topics/db/queries/#querying-jsonfield
- Django docs, Custom lookups: https://docs.djangoproject.com/en/5.2/howto/custom-lookups/
- Django docs, Time zones: https://docs.djangoproject.com/en/5.2/topics/i18n/timezones/
- django-filter documentation: https://django-filter.readthedocs.io/

---

## Summary

> [!success] Key takeaways
> - A lookup has the form `field_path__lookup=value`. Without a lookup, `exact` is used. `__` also follows relationships, and values are always sent as safe parameters.
> - Know the families: text (`icontains`, `startswith`, `iexact`), comparison (`gt`, `gte`, `lt`, `lte`, `range`), membership (`in`, also with a subquery), `isnull`, and date parts (`year`, `month`, `date`). Use `i` variants when you want case-insensitive behavior on every database.
> - In a single `filter()`, conditions on a many relation must match the same related row. Chained `filter()` calls may match different ones. Add `.distinct()` when joins duplicate rows.
> - `Q` objects give you OR (`|`), AND (`&`) and NOT (`~`). Use parentheses, place `Q` before keyword arguments, and build dynamic conditions by combining `Q()` objects in a loop.
> - `F` refers to a column inside the database. Use it to compare fields, calculate values, and update counters atomically instead of read-modify-write in Python. Refresh the instance after saving an `F` expression.
> - `Case`/`When`, `Exists`/`OuterRef`, `Coalesce`, `Lower` and friends are query expressions that push logic into the database.
> - Treat lookups and ordering as part of your query language. Never pass `request.GET` straight into `filter()` or `order_by()`. Use allow-lists, and validate input with forms.
> - Use `timezone.now()` and `timezone.localdate()` for date queries, and prefer explicit ranges over `__month` or `__hour` on large tables.

---