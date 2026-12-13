> [!abstract] Goal
> Connect models to each other with `ForeignKey`, `ManyToManyField` and `OneToOneField`. Choose the right `on_delete` behavior, name reverse relations with `related_name`, work with related objects in the shell and in queries, and avoid the classic mistakes (clashing reverse names, wrong `on_delete`, adding a required foreign key to a table with rows). By the end you can model the blog with authors, categories, tags and comments.

---
## 1. Why Relationships?

Real data is connected. A post has an author. A comment belongs to a post. A post can have many tags, and a tag can belong to many posts. In a relational database these links are stored as **foreign keys**: a column that holds the primary key of a row in another table.

Django offers three relationship fields:

| Field | Relationship | Example |
|---|---|---|
| `ForeignKey` | Many-to-one | Many comments belong to one post |
| `ManyToManyField` | Many-to-many | Posts have many tags, tags have many posts |
| `OneToOneField` | One-to-one | One user has one profile |

```mermaid
erDiagram
    USER ||--o{ POST : writes
    CATEGORY |o--o{ POST : groups
    POST ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
    POST }o--o{ TAG : "tagged with"
    USER ||--o| PROFILE : has
```

Read `||--o{` as "one to zero-or-many". The diagram above is the schema we build in this note.

---

## 2. ForeignKey (Many-to-One)

The foreign key lives on the **"many"** side. Many comments, one post, so the field goes on `Comment`.

```python
# blog/models.py
from django.db import models


class Post(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()

    def __str__(self):
        return self.title


class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"Comment {self.pk} on {self.post_id}"
```

### 2.1 What Django creates

| Python | Database |
|---|---|
| `post = ForeignKey(Post, ...)` | A column named `post_id` |
| The column type | Same as `Post`'s primary key (`bigint`) |
| Constraint | A foreign key constraint and an index on `post_id` |

You get two ways to read it:

```python
comment.post        # the full Post object (runs a query the first time)
comment.post_id     # just the integer, no query
```

You can assign either way:

```python
comment = Comment(post=post, body="Nice")      # with an object
comment = Comment(post_id=3, body="Nice")      # with a raw id
```

> [!tip]
> Use `comment.post_id` when you only need the id. It avoids a database query.

### 2.2 Required arguments

- The first argument is the related model (a class or a string, see section 7).
- `on_delete` is **required**. It states what happens to this row when the row it points to is deleted.

---

## 3. `on_delete`

When a post is deleted, what happens to its comments? You decide per relationship.

| Option | When the referenced row is deleted | Typical use |
|---|---|---|
| `CASCADE` | Delete this row too | Comments of a post, items of an order |
| `PROTECT` | Refuse. Raises `ProtectedError` | Do not delete an author who still has posts |
| `RESTRICT` | Refuse, unless the row is also being deleted through another cascade. Raises `RestrictedError` | Subtle cases with two cascade paths |
| `SET_NULL` | Set this column to `NULL` (needs `null=True`) | Optional link, such as the category of a post |
| `SET_DEFAULT` | Set to the field's `default` (needs a `default`) | Fall back to a placeholder row |
| `SET(value_or_callable)` | Set to a given value | Point to a "deleted user" row |
| `DO_NOTHING` | Do nothing in Django, so the database may raise an `IntegrityError` | Rare. You handle it yourself |

```python
from django.conf import settings

class Post(models.Model):
    author = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.PROTECT,          # cannot delete a user who has posts
        related_name="posts",
    )
    category = models.ForeignKey(
        "Category",
        on_delete=models.SET_NULL,         # post survives, category becomes empty
        null=True,
        blank=True,
        related_name="posts",
    )
```

### 3.1 How to choose

```mermaid
flowchart TD
    A["Child row can't exist without the parent?"] -->|"Yes"| B["CASCADE"]
    A -->|"No"| C{"Losing the parent should be blocked?"}
    C -->|"Yes"| D["PROTECT"]
    C -->|"No"| E{"Link is optional?"}
    E -->|"Yes"| F["SET_NULL with null=True"]
    E -->|"No"| G["SET_DEFAULT or SET"]
```

> [!danger]
> `CASCADE` is convenient and dangerous. Deleting one `User` can silently delete their posts, those posts' comments, and so on down the chain. For data you care about (orders, invoices, audit records), prefer `PROTECT`, and consider soft deletion (an `is_active` or `deleted_at` field) instead of real deletes.

> [!note]
> In Django 5.2, `on_delete` is carried out by Django's ORM in Python, not by a database `ON DELETE` rule. Raw SQL `DELETE` statements, or `QuerySet._raw_delete`, bypass it.

### 3.2 `SET_NULL` needs `null=True`

```python
category = models.ForeignKey("Category", on_delete=models.SET_NULL)   # WRONG
```

Django reports a system check error (`fields.E320`) because it cannot store `NULL` in a non-null column. Add `null=True` (and `blank=True` if forms may leave it empty).

---

## 4. Reverse Access and `related_name`

A foreign key works in **both directions**. From a `Comment` you can reach its `Post`. From a `Post` you can reach all its comments, through a **reverse accessor** that Django creates for you.

### 4.1 The default name

Without `related_name`, the reverse accessor is the lowercase model name plus `_set`:

```python
post.comment_set.all()          # all comments of this post
post.comment_set.count()
post.comment_set.create(body="Hi")
```

### 4.2 A better name

Set `related_name` for readable code:

```python
class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name="comments")
```

```python
post.comments.all()
post.comments.filter(is_approved=True)
post.comments.create(body="Hi")        # sets post automatically
```

`post.comments` is a **related manager**. It behaves like `Comment.objects`, but scoped to this post.

### 4.3 Related name options

| Argument | Effect |
|---|---|
| `related_name="comments"` | Reverse accessor is `post.comments`, and the query name is also `comments` |
| `related_name="+"` | **No** reverse relation at all |
| `related_name="%(class)s_items"` | Template for abstract base classes, where each child gets its own name |
| `related_query_name="comment"` | Name used in query lookups, if you want it different from the accessor |

### 4.4 Clashing reverse names

If a model has two foreign keys to the same model, the default reverse names collide:

```python
class Message(models.Model):
    sender = models.ForeignKey(User, on_delete=models.CASCADE)      # reverse: user.message_set
    recipient = models.ForeignKey(User, on_delete=models.CASCADE)   # reverse: user.message_set  (clash)
```

Django refuses to start (`fields.E304` / `fields.E305`). The fix is a distinct `related_name` on each:

```python
sender = models.ForeignKey(User, on_delete=models.CASCADE, related_name="sent_messages")
recipient = models.ForeignKey(User, on_delete=models.CASCADE, related_name="received_messages")
```

> [!tip]
> Make a habit of writing `related_name` on every foreign key. Use the **plural of the model on the "many" side**: `posts`, `comments`, `orders`.

---

## 5. ManyToManyField

Use it when both sides can have many of the other. Define it on **one** side only.

```python
class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)

    def __str__(self):
        return self.name


class Post(models.Model):
    ...
    tags = models.ManyToManyField(Tag, blank=True, related_name="posts")
```

### 5.1 What Django creates

A hidden **join table** (also called an association or through table):

| Table | Columns |
|---|---|
| `blog_post` | `id`, `title`, ... |
| `blog_tag` | `id`, `name` |
| `blog_post_tags` | `id`, `post_id`, `tag_id` (unique together) |

There is no column on `Post` or `Tag` for the relation. It lives only in the join table.

### 5.2 Working with it

```python
post = Post.objects.get(pk=1)
django = Tag.objects.get(name="django")
python = Tag.objects.get(name="python")

post.tags.add(django, python)       # link
post.tags.remove(python)            # unlink
post.tags.set([django])             # replace all links with exactly these
post.tags.clear()                   # remove all links
post.tags.all()                     # the Tag objects
django.posts.all()                  # reverse direction, thanks to related_name
post.tags.create(name="orm")        # create a Tag and link it in one step
```

> [!warning]
> A many-to-many link needs **both rows to exist**. You cannot call `post.tags.add(...)` on an unsaved `Post`. Save first, then add. Passing `tags=[...]` to the constructor does not work either.

### 5.3 Notes on the options

- `null=True` has **no effect** on a `ManyToManyField`. Use `blank=True` to allow "no tags" in forms.
- `add()` is safe to repeat. Adding an existing link does nothing.
- Changes to links are written immediately. There is no `save()` step for them.

### 5.4 A custom join table with `through`

Sometimes the link itself carries data: when it happened, who made it, a rank. Define the join table yourself:

```python
class Post(models.Model):
    ...
    likes = models.ManyToManyField(
        settings.AUTH_USER_MODEL,
        through="Like",
        related_name="liked_posts",
        blank=True,
    )


class Like(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["post", "user"], name="unique_like_per_user_post"),
        ]
```

```python
post.likes.add(user)                                 # works when extra fields have defaults
post.likes.add(user, through_defaults={"..."})       # supply values for extra through fields
Like.objects.filter(user=user).order_by("-created_at")   # query the link rows directly
```

> [!important]
> Decide on `through` **before** the first migration. Changing a plain many-to-many into one with a custom through model later is awkward, because Django cannot alter it in place and you must migrate the data by hand.

---

## 6. OneToOneField

A one-to-one is a foreign key with a **unique** constraint. Each row can be linked to at most one row on the other side.

```python
# accounts/models.py
from django.conf import settings
from django.db import models


class Profile(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="profile",
    )
    bio = models.TextField(blank=True)
    website = models.URLField(blank=True)
```

The reverse side returns **one object**, not a manager:

```python
user.profile.bio          # a single Profile, not a queryset
profile.user.username
```

If no profile exists, `user.profile` raises `Profile.RelatedObjectDoesNotExist` (a subclass of `ObjectDoesNotExist`). Catch it, or use `hasattr(user, "profile")`, or create profiles reliably when users are created.

Typical uses:

- Extending a model you do not control (the user) with extra data
- Splitting rarely used or heavy columns out of a main table
- **Multi-table inheritance**, where Django uses a hidden one-to-one parent link

> [!note]
> If you are designing your own user model from the start (recommended, covered in the authentication phase), you can often put profile fields straight on it and skip `Profile` entirely.

---

## 7. Referencing Models

The first argument to a relationship field can be a class or a string.

| Form | Meaning |
|---|---|
| `Post` | The class, which must already be defined above in the file |
| `"Post"` | A model in the **same app**, resolved lazily |
| `"blog.Post"` | `app_label.ModelName`, usable from any app |
| `"self"` | The model itself (self-referential) |
| `settings.AUTH_USER_MODEL` | The project's user model, as a string |

Strings solve two problems: **ordering** (referring to a model defined further down) and **circular imports** (two apps referring to each other).

```python
class Post(models.Model):
    category = models.ForeignKey("Category", on_delete=models.SET_NULL, null=True, blank=True)
    # Category is defined below this class. A string is fine.
```

### 7.1 Referring to the user model

```python
# WRONG: ties your app to the default user model
from django.contrib.auth.models import User
author = models.ForeignKey(User, on_delete=models.CASCADE)

# RIGHT in models.py
from django.conf import settings
author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)

# RIGHT in views, forms and other runtime code
from django.contrib.auth import get_user_model
User = get_user_model()
```

### 7.2 Self-referential relationships

```python
class Comment(models.Model):
    post = models.ForeignKey("Post", on_delete=models.CASCADE, related_name="comments")
    parent = models.ForeignKey(
        "self",
        on_delete=models.CASCADE,
        null=True,
        blank=True,
        related_name="replies",       # threaded comments
    )
    body = models.TextField()
```

```python
top_level = post.comments.filter(parent__isnull=True)
replies = comment.replies.all()
```

For a symmetric many-to-many on the same model (friends, "related posts"), `ManyToManyField("self")` is symmetrical by default. For a directional relation such as "follows", pass `symmetrical=False`:

```python
following = models.ManyToManyField("self", symmetrical=False, related_name="followers", blank=True)
```

---

## 8. Querying Across Relationships

Double underscores follow a relationship in a lookup. Django turns it into a SQL `JOIN`.

```python
# Forward: from the model that holds the field
Comment.objects.filter(post__title__icontains="django")
Post.objects.filter(author__username="ana")
Post.objects.filter(category__name="Tutorials")

# Reverse: from the other side (uses related_name, or the model name by default)
Post.objects.filter(comments__is_approved=True).distinct()
User.objects.filter(posts__isnull=False).distinct()
Tag.objects.filter(posts__title__startswith="Intro")

# Many-to-many
Post.objects.filter(tags__name="django")
Post.objects.filter(tags__name__in=["django", "python"]).distinct()
```

> [!warning]
> Filtering through a "many" relation can return the **same row several times**, once per matching related row. Add `.distinct()` when duplicates appear.

The full set of lookups, filtering, `Q` objects and aggregation come in the next topics. For now remember that `__` crosses a relationship.

### 8.1 Creating related objects

```python
post = Post.objects.create(title="Hello", body="...", author=user)
comment = Comment.objects.create(post=post, body="First!")
post.comments.create(body="Second!")                # post is filled in for you
```

---

## 9. The N+1 Query Problem (Preview)

Each time you touch a relationship that has not been loaded, Django runs another query.

```python
for post in Post.objects.all():          # 1 query for posts
    print(post.author.username)          # +1 query per post
```

With 100 posts that is **101 queries**. Two tools fix it:

| Tool | Works for | How |
|---|---|---|
| `select_related("author", "category")` | `ForeignKey`, `OneToOneField` | SQL `JOIN`, one query |
| `prefetch_related("tags", "comments")` | `ManyToManyField`, reverse `ForeignKey` | One extra query per relation, joined in Python |

```python
posts = (
    Post.objects
    .select_related("author", "category")
    .prefetch_related("tags")
)
```

The same problem appears in templates: `{{ post.author.username }}` inside a `{% for %}` loop. The debug toolbar's SQL panel shows the repeated queries. Both tools are explored properly in the performance part of this phase.

---

## 10. Relationships and Migrations

### 10.1 Adding a foreign key to a table that has rows

```python
class Post(models.Model):
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT)   # new, required
```

Existing posts have no author, so `makemigrations` asks for a one-off default. Typical choices:

| Approach | Notes |
|---|---|
| Make it nullable: `null=True, blank=True` | Simple, and correct if "no author" is valid |
| Provide a one-off default (for example the id of an admin user) | Works if such a row exists in every database |
| Add as nullable, backfill with a data migration, then alter to required | The safest pattern, from the migrations note |

### 10.2 Dependencies

A foreign key to another app adds a dependency to the migration (for example `("accounts", "0001_initial")`). This is why circular app dependencies cause trouble. If app A and app B both need foreign keys to each other, move the shared model to a third app, or use one string reference and keep the dependency one-directional.

### 10.3 Changing `on_delete` or `related_name`

Both changes produce an `AlterField` migration. They normally involve no SQL (the ORM enforces `on_delete`), so they are cheap and safe.

---

## 11. Design Guidelines

| Guideline | Reason |
|---|---|
| Put the `ForeignKey` on the "many" side | That is where the column lives |
| Always set `related_name` | Readable reverse access and no clashes |
| Choose `on_delete` deliberately | The default thinking "CASCADE" can destroy data |
| Use `settings.AUTH_USER_MODEL` for user links | Keeps the app reusable with a custom user |
| Use `through` when the link has its own data | Plain many-to-many cannot store extra columns |
| Add a `UniqueConstraint` on through models | Prevents duplicate links such as double likes |
| Prefer one-to-one for optional extension data | Keeps the main table lean |
| Do not use many-to-many where a foreign key is enough | Join tables cost extra queries |
| Avoid deep cascade chains on important data | One delete can ripple far |
| Think about reverse queries before naming | `user.posts.all()` reads better than `user.post_set.all()` |

---

## 12. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Omitting `on_delete` | `TypeError` at import time (it is required) | Always specify it |
| `SET_NULL` without `null=True` | System check error | Add `null=True` |
| Two foreign keys to the same model without `related_name` | Reverse accessor clash, project fails to start | Give each a distinct `related_name` |
| `post.tags.add(...)` before `post.save()` | `ValueError` | Save first |
| Passing a many-to-many list to the constructor | Error or ignored | Create the object, then `add()` or `set()` |
| Putting the `ManyToManyField` on both models | Two separate join tables | Define it on one side only |
| Importing `User` directly in models | Breaks with a custom user model | `settings.AUTH_USER_MODEL` |
| Relying on `CASCADE` everywhere | Surprise mass deletions | Use `PROTECT` or soft delete for important data |
| Reading `user.profile` when none exists | `RelatedObjectDoesNotExist` | Create profiles reliably or catch the exception |
| Looping and accessing `obj.related` | N+1 queries | `select_related` / `prefetch_related` |
| Forgetting `.distinct()` after filtering across a many relation | Duplicate rows | Add `.distinct()` |
| Using `ForeignKey` where `OneToOneField` is meant | Several rows can link to the same parent | Use `OneToOneField` |
| Converting plain M2M to `through` after data exists | Migration cannot do it automatically | Decide early, or migrate data manually |
| Circular imports between apps' models | `ImportError` | String references like `"blog.Post"` |
| Hard-coding `post_set` in many places, then adding `related_name` | Code breaks | Set `related_name` from the start |

---

## 13. Practice Exercises

- Add `Category` (name, slug) and link `Post` to it with `SET_NULL`. Create categories and posts in the shell, then delete a category and check what happens to its posts.
- Add `Comment` with a `ForeignKey` to `Post`, first without `related_name`. Use `post.comment_set`, then add `related_name="comments"` and update the code.
- Change `Post.author` to `PROTECT`. In the shell, try to delete a user who has posts and catch the `ProtectedError`.
- Add `tags = ManyToManyField(Tag, blank=True, related_name="posts")`. Practice `add`, `remove`, `set`, `clear`, and read `blog_post_tags` in a SQLite browser.
- Build a `Like` model with `through` and a `UniqueConstraint`. Try to like the same post twice and observe what happens.
- Create a `Profile` with `OneToOneField` to the user. Write a small helper that returns `user.profile` or creates it if missing.
- Make comments threaded using a self-referential `parent` field. Print a post's comments as an indented tree in the shell.
- Write queries: all posts by a given username, all comments on posts tagged "django" (use `distinct()`), all users with at least one approved comment.
- Run the post list loop with the debug toolbar open, count the SQL queries, then add `select_related` and `prefetch_related` and count again.
- Add a required foreign key to a table that already has rows using the three-step nullable, backfill, alter pattern.

---

## 14. Resources

- Django docs, Models: relationships (topic guide): https://docs.djangoproject.com/en/5.2/topics/db/models/#relationships
- Django docs, Many-to-one relationships: https://docs.djangoproject.com/en/5.2/topics/db/examples/many_to_one/
- Django docs, Many-to-many relationships: https://docs.djangoproject.com/en/5.2/topics/db/examples/many_to_many/
- Django docs, One-to-one relationships: https://docs.djangoproject.com/en/5.2/topics/db/examples/one_to_one/
- Django docs, Related objects reference (`add`, `set`, `remove`, `clear`): https://docs.djangoproject.com/en/5.2/ref/models/relations/
- Django docs, `ForeignKey`, `ManyToManyField`, `OneToOneField` field reference: https://docs.djangoproject.com/en/5.2/ref/models/fields/#module-django.db.models.fields.related
- Django docs, Lookups that span relationships: https://docs.djangoproject.com/en/5.2/topics/db/queries/#lookups-that-span-relationships
- Django docs, Customizing authentication (`AUTH_USER_MODEL`): https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#substituting-a-custom-user-model

---

## Summary

> [!success] Key takeaways
> - `ForeignKey` is many-to-one and lives on the "many" side. Django stores it in a `<field>_id` column. `ManyToManyField` uses a hidden join table. `OneToOneField` is a foreign key with a unique constraint.
> - `on_delete` is required and decides what happens to related rows. Use `CASCADE` for true children, `PROTECT` for data you must not lose, and `SET_NULL` (with `null=True`) for optional links.
> - Relationships work in both directions. Set `related_name` so reverse access reads well (`post.comments`, `user.posts`), and to avoid clashes when two keys point at the same model.
> - Many-to-many links are managed with `add`, `remove`, `set` and `clear`, and need saved objects on both sides. Use `through` with a `UniqueConstraint` when the link carries its own data, and decide that early.
> - Reference other models with strings (`"blog.Post"`, `"self"`) to avoid ordering and circular import problems, and use `settings.AUTH_USER_MODEL` for the user.
> - `__` follows relationships in lookups. Add `.distinct()` when joins duplicate rows.
> - Accessing relations in a loop causes N+1 queries. `select_related` fixes foreign and one-to-one, and `prefetch_related` fixes many-to-many and reverse foreign keys.
> - Adding a required foreign key to a populated table needs a nullable-backfill-alter migration.

---