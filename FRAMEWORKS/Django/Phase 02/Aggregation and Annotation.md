> [!abstract] Goal
> Let the database do the counting and summing. Use `aggregate()` to calculate one summary over a whole QuerySet, `annotate()` to attach a calculated value to every row, and `values()` plus `annotate()` to group rows (SQL `GROUP BY`). Filter on calculated values, count conditionally, and avoid the classic trap of inflated counts when several relationships are joined. By the end you can show comment counts on a post list, post counts per category, and a small statistics page for the blog.

---
## 1. Why Aggregate in the Database?
Imagine you want the number of comments on each post. The slow way:

```python
for post in Post.objects.all():
    print(post.title, post.comments.count())     # one extra query per post (N+1)
```

Or loading every row into Python and counting there. Both waste time and memory. A database is built to count, sum and group, so you ask it to do that work in **one query**.

| Tool | Returns | SQL idea |
|---|---|---|
| `aggregate()` | One dictionary of summary values | `SELECT COUNT(*), AVG(...) FROM ...` |
| `annotate()` | The same QuerySet, with an extra attribute on each object | Extra computed column per row |
| `values(...).annotate(...)` | One dictionary per group | `GROUP BY` |

```mermaid
flowchart LR
    A["Many rows"] --> B["aggregate()"]
    B --> C["ONE dict for the whole set"]
    A --> D["annotate()"]
    D --> E["Same rows, each with an extra value"]
    A --> F["values().annotate()"]
    F --> G["One row per group"]
```

The examples use these models from the earlier notes (a `Comment` with `is_approved` and a `Tag` many-to-many are assumed):

```python
class Category(models.Model):      # Post.category, related_name="posts"
    ...

class Post(models.Model):          # fields: title, status, views, category, author, tags, created_at
    ...

class Comment(models.Model):       # Comment.post, related_name="comments"; fields: body, is_approved, created_at
    ...
```

```python
from django.db.models import Count, Sum, Avg, Min, Max, F, Q
```

---

## 2. `aggregate()`: One Summary for the Whole Set

`aggregate()` ends the QuerySet chain. It runs the query immediately and returns a **dictionary**.

```python
Post.objects.aggregate(Avg("views"))
# {"views__avg": 123.4}

Post.objects.aggregate(
    total_posts=Count("id"),
    total_views=Sum("views"),
    average_views=Avg("views"),
    best=Max("views"),
    worst=Min("views"),
)
# {"total_posts": 42, "total_views": 5183, "average_views": 123.4, "best": 980, "worst": 0}
```

- With positional arguments, Django names the key `field__function` (`views__avg`).
- With keyword arguments, **you** choose the key. Prefer keywords, as they read better in code and templates.
- The QuerySet's filters apply first, so you can summarize a subset:

```python
Post.objects.filter(status="published").aggregate(total_views=Sum("views"))
```

### 2.1 The aggregate functions

| Function | Result | Notes |
|---|---|---|
| `Count("field")` | Number of non-null values | `Count("*")` or `Count("pk")` counts rows |
| `Sum("field")` | Total | `None` if there are no rows |
| `Avg("field")` | Average | `None` if there are no rows. Returns a `float` for integer fields |
| `Min("field")` / `Max("field")` | Smallest or largest | Works on numbers, dates and text |
| `StdDev("field")` / `Variance("field")` | Statistics | Available on most databases |

### 2.2 Empty sets and `default`

On an empty set, `Sum`, `Avg`, `Min` and `Max` give `None`, not `0`. That can break arithmetic and templates. Pass `default`:

```python
Post.objects.filter(status="archived").aggregate(total=Sum("views", default=0))
# {"total": 0}
```

`Count` always returns a number, so it needs no default. (Before Django 4.0 people wrapped the aggregate in `Coalesce(Sum("views"), 0)`. That still works.)

### 2.3 Aggregating across a relationship

```python
Comment.objects.aggregate(approved=Count("id", filter=Q(is_approved=True)))
Category.objects.aggregate(total_post_views=Sum("posts__views"))
```

The second query follows the reverse foreign key `posts` and adds up every post's views, across all categories.

### 2.4 Count: `count()` vs `Count()`

| You write | Use |
|---|---|
| "How many rows are in this QuerySet?" | `qs.count()` |
| "How many things, together with other summaries?" | `qs.aggregate(n=Count("id"), ...)` |
| "How many related rows per object?" | `annotate(n=Count("related"))` |

---

## 3. `annotate()`: A Calculated Value on Every Row

`annotate()` returns a **QuerySet** again. Each object gets an extra attribute holding the calculated value.

```python
posts = Post.objects.annotate(comment_count=Count("comments"))

for post in posts:
    print(post.title, post.comment_count)      # no extra query per post
```

It becomes one query with a `LEFT OUTER JOIN` and a `GROUP BY`:

```sql
SELECT blog_post.*, COUNT(blog_comment.id) AS comment_count
FROM blog_post
LEFT OUTER JOIN blog_comment ON blog_comment.post_id = blog_post.id
GROUP BY blog_post.id
```

Posts with no comments are kept, and get `comment_count = 0`.

### 3.1 Using annotations

An annotation behaves like a field in the rest of the QuerySet:

```python
Post.objects.annotate(comment_count=Count("comments")).order_by("-comment_count")[:5]   # most discussed
Post.objects.annotate(comment_count=Count("comments")).filter(comment_count__gte=10)     # at least ten
Post.objects.annotate(n_tags=Count("tags")).values("title", "n_tags")
```

In a template, it is simply `{{ post.comment_count }}`.

> [!warning]
> The annotation name must **not** clash with a field on the model, or Django raises `ValueError: The annotation 'views' conflicts with a field on the model`. Pick names like `comment_count`, `total_views`, `avg_rating`.

### 3.2 Annotating with other expressions

An annotation does not have to be an aggregate. Any expression works, including those from the previous note:

```python
from django.db.models import ExpressionWrapper, FloatField, Value
from django.db.models.functions import Length, Lower, Concat

Post.objects.annotate(
    title_length=Length("title"),
    title_lower=Lower("title"),
    label=Concat("title", Value(" ("), "status", Value(")")),
    score=ExpressionWrapper(F("views") * 1.5, output_field=FloatField()),
)
```

`ExpressionWrapper` tells Django the result type when it cannot work it out, which happens when you mix types (for example an integer field times a float).

### 3.3 `aggregate()` vs `annotate()`

| | `aggregate()` | `annotate()` |
|---|---|---|
| Returns | A dict | A QuerySet |
| Number of results | One | One per row (or per group) |
| Can you chain after it? | No | Yes (`filter`, `order_by`, slicing) |
| Typical use | Statistics page, totals | Per-object counts, rankings |

### 3.4 Aggregating an annotation

To get "the average number of comments per post", annotate first, then aggregate over the annotation:

```python
Post.objects.annotate(n=Count("comments")).aggregate(avg_comments=Avg("n"))
# {"avg_comments": 3.2}
```

---

## 4. Conditional Aggregation

Every aggregate accepts a `filter` argument that limits which rows it counts. This lets you compute several different counts in the **same query**.

```python
Post.objects.annotate(
    comment_count=Count("comments"),
    approved_comments=Count("comments", filter=Q(comments__is_approved=True)),
)
```

```python
Post.objects.aggregate(
    drafts=Count("id", filter=Q(status="draft")),
    published=Count("id", filter=Q(status="published")),
    popular=Count("id", filter=Q(views__gte=1000)),
)
# {"drafts": 4, "published": 38, "popular": 7}
```

That is one scan of the table instead of three `count()` queries.

For a per-row label or a sum that depends on a condition, combine `Case` and `When` (from the previous note) inside the aggregate:

```python
from django.db.models import Case, When, IntegerField

Post.objects.aggregate(
    long_posts=Sum(Case(When(title__regex=r".{50,}", then=1), default=0, output_field=IntegerField()))
)
```

---

## 5. Grouping with `values()` and `annotate()`

To get one result per group, call `values()` with the grouping field **first**, then `annotate()`.

```python
Post.objects.values("status").annotate(n=Count("id"))
# [{"status": "draft", "n": 4}, {"status": "published", "n": 38}]
```

```sql
SELECT status, COUNT(id) AS n FROM blog_post GROUP BY status
```

More examples:

```python
# Posts per category (use the name for display)
Post.objects.values("category__name").annotate(n=Count("id")).order_by("-n")

# Total views per author
Post.objects.values("author__username").annotate(total_views=Sum("views")).order_by("-total_views")

# Posts per month
from django.db.models.functions import TruncMonth

(
    Post.objects
    .annotate(month=TruncMonth("created_at"))
    .values("month")
    .annotate(n=Count("id"))
    .order_by("month")
)
```

### 5.1 The order of `values()` and `annotate()` matters

| Order | Meaning |
|---|---|
| `values("status").annotate(n=Count("id"))` | **Group by** `status`, count each group |
| `annotate(n=Count("comments")).values("title", "n")` | Annotate **each post** first, then pick which columns to return |

The same two methods give different results depending on which comes first.

### 5.2 Ordering interacts with grouping

Fields in `order_by()` are added to the `GROUP BY`. If you order by a field that is not one of the grouped fields, you split your groups.

```python
# Surprising: also groups by created_at
Post.objects.values("status").annotate(n=Count("id")).order_by("created_at")
```

Order by the grouped field or by the annotation (`order_by("-n")`). Clearing the ordering with `.order_by()` is the safe choice when you only want the groups. Since Django 3.1, `Meta.ordering` is **not** applied to `GROUP BY` queries, but explicit `order_by()` calls still are.

---

## 6. Filtering and Aggregation: Order Matters

### 6.1 `filter()` before `annotate()`

A filter placed **before** the annotation restricts the rows that are counted (SQL `WHERE`):

```python
# Count only approved comments, for every post
Post.objects.filter(comments__is_approved=True).annotate(n=Count("comments"))
```

This also removes posts that have no approved comments from the result, because the filter is applied to the join.

### 6.2 `filter()` after `annotate()`

A filter on an **annotation** placed after it becomes a `HAVING` clause:

```python
Post.objects.annotate(n=Count("comments")).filter(n__gte=5)
```

```sql
... GROUP BY blog_post.id HAVING COUNT(blog_comment.id) >= 5
```

### 6.3 Which should I use?

| Goal | Write |
|---|---|
| Posts with at least 5 comments | `annotate(n=Count("comments")).filter(n__gte=5)` |
| Count only approved comments, but keep all posts | `annotate(n=Count("comments", filter=Q(comments__is_approved=True)))` |
| Only posts that have an approved comment, counting just those | `filter(comments__is_approved=True).annotate(n=Count("comments"))` |
| Posts with no comments at all | `annotate(n=Count("comments")).filter(n=0)` or `filter(comments__isnull=True)` |

> [!tip]
> The conditional form (`Count(..., filter=Q(...))`) is the clearest way to keep every parent row and count only some children. It avoids the subtle effects of putting a `filter()` before `annotate()` on the same relation.

---

## 7. Pitfall: Inflated Counts from Multiple Joins

Each relationship you annotate adds a `JOIN`. When you join two "many" relationships, rows multiply.

```python
Post.objects.annotate(
    n_comments=Count("comments"),
    n_tags=Count("tags"),
)
```

If a post has 3 comments and 4 tags, the joined result has 3 x 4 = 12 rows for that post, so both counts come out as **12**. That is wrong, and it gets worse as the data grows.

### 7.1 Fix 1: `distinct=True`

```python
Post.objects.annotate(
    n_comments=Count("comments", distinct=True),
    n_tags=Count("tags", distinct=True),
)
```

It counts each comment and tag only once. `distinct=True` also works for `Sum` and `Avg`, but distinct sums skip repeated **values**, which is rarely what you want.

### 7.2 Fix 2: a subquery

For large tables or for `Sum`, calculate each aggregate in its own subquery so no multiplying join exists:

```python
from django.db.models import OuterRef, Subquery
from django.db.models.functions import Coalesce

comment_count = (
    Comment.objects
    .filter(post=OuterRef("pk"))
    .order_by()
    .values("post")
    .annotate(c=Count("pk"))
    .values("c")
)

posts = Post.objects.annotate(n_comments=Coalesce(Subquery(comment_count), 0))
```

`.order_by()` clears any default ordering (so it does not leak into `GROUP BY`), `.values("post")` sets the grouping, and `Coalesce` turns "no row" into `0`.

> [!important]
> A single `Count()` on a single relation is always safe. The problem only appears with two or more multi-valued relations in the same query, or when you combine an aggregate with a second join from a `filter()`. Always sanity-check totals against a known small data set.

---

## 8. Putting It into Views

### 8.1 Post list with comment counts

```python
# blog/views.py
from django.db.models import Count, Q
from django.shortcuts import render

from .models import Category, Post


def post_list(request):
    posts = (
        Post.objects
        .filter(status=Post.Status.PUBLISHED)
        .select_related("author", "category")
        .annotate(
            comment_count=Count("comments", filter=Q(comments__is_approved=True), distinct=True),
        )
        .order_by("-created_at")
    )
    categories = Category.objects.annotate(
        post_count=Count("posts", filter=Q(posts__status=Post.Status.PUBLISHED)),
    ).order_by("name")
    return render(request, "blog/post_list.html", {"posts": posts, "categories": categories})
```

```html
{% for post in posts %}
  <h2><a href="{{ post.get_absolute_url }}">{{ post.title }}</a></h2>
  <p>{{ post.comment_count }} comment{{ post.comment_count|pluralize }}</p>
{% endfor %}

<ul>
  {% for c in categories %}
    <li>{{ c.name }} ({{ c.post_count }})</li>
  {% endfor %}
</ul>
```

### 8.2 A statistics page

```python
def blog_stats(request):
    totals = Post.objects.aggregate(
        total=Count("id"),
        published=Count("id", filter=Q(status=Post.Status.PUBLISHED)),
        total_views=Sum("views", default=0),
        average_views=Avg("views"),
        top_views=Max("views"),
    )
    top_authors = (
        Post.objects
        .values("author__username")
        .annotate(posts=Count("id"), views=Sum("views"))
        .order_by("-views")[:5]
    )
    return render(request, "blog/stats.html", {"totals": totals, "top_authors": top_authors})
```

Both parts of the page are computed by the database in two queries, however many posts exist.

---

## 9. Other Things Worth Knowing

### 9.1 Annotations are not saved

An annotation lives only on the objects of that QuerySet. It is not a column and is lost when you fetch the object again. If you need a value constantly and cheaply (for example a `comment_count` shown on every list page of a huge table), a **denormalized counter field** kept up to date with `F()` can be faster. It costs you extra code to keep it correct, so measure first.

### 9.2 `aggregate()` on a sliced QuerySet

Aggregating a sliced QuerySet runs the aggregate over a subquery of just those rows:

```python
Post.objects.order_by("-views")[:10].aggregate(Avg("views"))     # average of the top ten
```

### 9.3 `Meta.ordering` and plain aggregates

A default `Meta.ordering` is dropped from simple `aggregate()` queries, so it does not slow them down.

### 9.4 Window functions (preview)

When you want a value **per row** that also depends on other rows without collapsing them (a running total, a rank within a category), use `Window` expressions (`Rank`, `RowNumber`, `Sum` with `over`). They are an advanced topic you can look up when needed:

```python
from django.db.models import Window
from django.db.models.functions import Rank

Post.objects.annotate(
    rank_in_category=Window(Rank(), partition_by=F("category"), order_by=F("views").desc()),
)
```

### 9.5 Reading the SQL

As always, `print(qs.query)` shows the generated query, and the debug toolbar's SQL panel shows what a page really runs. If a count looks too high, look at the `JOIN`s first.

---

## 10. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Looping and calling `post.comments.count()` | N+1 queries | `annotate(n=Count("comments"))` |
| Annotation name equals a field name | `ValueError` about a conflict | Use a distinct name |
| Annotating two multi-valued relations without `distinct=True` | Inflated, multiplied counts | `Count(..., distinct=True)` or subqueries |
| Using `filter()` before `annotate()` on the same relation and expecting all parents | Parents without matches disappear, counts restricted | `Count(..., filter=Q(...))` |
| Expecting `aggregate()` to return a QuerySet | `TypeError` when chaining | It returns a dict, so use `annotate()` if you need more rows |
| `Sum()` on an empty set returns `None` | `TypeError` in arithmetic, blank in templates | `default=0` |
| Calling `.values("x").annotate(...)` but ordering by a different field | Groups split unexpectedly | Order by the group field or the annotation, or `.order_by()` |
| Getting the order of `values()` and `annotate()` wrong | Per-object rows instead of groups (or the reverse) | Group: `values()` first. Per object: `annotate()` first |
| Using `Avg` on an integer field and expecting an integer | Returns a float | Round in Python or use `Round` |
| Aggregating a `FloatField` for money | Rounding errors | Use `DecimalField` |
| Filtering on an annotation name with a typo | `FieldError` | Check the annotation name |
| Computing statistics in Python loops | Slow and memory hungry | Push it down with `aggregate()` or `annotate()` |
| Treating annotations as stored data | Lost on the next fetch | Add a real field if you need persistence |
| Expecting `Count("field")` to count rows where `field` is `NULL` | `NULL` values are not counted | `Count("pk")` to count rows |
| Putting an aggregate query inside a template tag in a loop | Hidden queries | Annotate once in the view |

---

## 11. Practice Exercises

- Use `aggregate()` to get the number of posts, the total, average, minimum and maximum of `views`, and print the dict with your own key names.
- Aggregate on an empty filter (`status="archived"`) with and without `default=0`, and compare the results.
- Annotate each post with its comment count and print the SQL with `qs.query`. Identify the `LEFT OUTER JOIN` and `GROUP BY`.
- Show the five most commented posts, and the posts that have no comments at all.
- Count only approved comments with `Count("comments", filter=Q(comments__is_approved=True))`, and compare it with `filter()` before `annotate()`. Explain the difference.
- Count the posts per category and per status in one query using `values().annotate()`. Then order the result by the count.
- Build a "posts per month" report with `TruncMonth`.
- Annotate posts with both `Count("comments")` and `Count("tags")` without `distinct=True`, check the wrong numbers with a post that has 3 comments and 4 tags, then fix it two ways: with `distinct=True` and with subqueries.
- Use one `aggregate()` with conditional counts to compute drafts, published and popular posts. Compare the query count with three separate `count()` calls.
- Compute the average number of comments per post by annotating and then aggregating.
- Add a statistics view and template that shows totals, the top five authors by views, and a per-category post count.
- Open the debug toolbar on the post list page and compare the SQL query count before and after replacing `post.comments.count` with an annotation.

---

## 12. Resources

- Django docs, Aggregation (topic guide): https://docs.djangoproject.com/en/5.2/topics/db/aggregation/
- Django docs, Aggregate functions reference (`Count`, `Sum`, `Avg`, `Min`, `Max`): https://docs.djangoproject.com/en/5.2/ref/models/querysets/#aggregation-functions
- Django docs, `annotate()` and `aggregate()` in the QuerySet reference: https://docs.djangoproject.com/en/5.2/ref/models/querysets/#annotate
- Django docs, Conditional expressions (`Case`, `When`): https://docs.djangoproject.com/en/5.2/ref/models/conditional-expressions/
- Django docs, Query expressions (`Subquery`, `OuterRef`, `ExpressionWrapper`, `Window`): https://docs.djangoproject.com/en/5.2/ref/models/expressions/
- Django docs, Database functions (`TruncMonth`, `Coalesce`, `Length`): https://docs.djangoproject.com/en/5.2/ref/models/database-functions/
- Django docs, Database access optimization: https://docs.djangoproject.com/en/5.2/topics/db/optimization/

---

## Summary

> [!success] Key takeaways
> - Let the database count, sum and group. One aggregate query beats a Python loop that runs one query per row.
> - `aggregate()` returns a dictionary with one summary for the whole QuerySet. `annotate()` returns a QuerySet in which every object carries a calculated attribute. Use keyword names for clear keys, and `default=0` for empty sets.
> - `values("field").annotate(...)` groups rows (`GROUP BY`). The order of `values()` and `annotate()` changes the meaning, and `order_by()` fields join the grouping.
> - A `filter()` after `annotate()` on an aggregate becomes `HAVING`. A `filter()` before it limits the rows being counted. For "keep every parent, count only some children", use `Count(..., filter=Q(...))`.
> - Joining more than one multi-valued relation multiplies rows and inflates counts. Fix it with `distinct=True` or with `Subquery` per aggregate.
> - Annotations are expressions, so `F`, `Case`/`When`, `Concat`, `Lower`, `ExpressionWrapper` and date truncation functions all work. Annotation names must not clash with model fields.
> - Annotated values exist only on that QuerySet's objects. For constantly needed values, consider a denormalized counter maintained with `F()`, after you have measured.
> - Check the SQL with `qs.query` and the debug toolbar, and validate totals on a small data set before trusting them.
````