> [!abstract] Goal
> Use Django bulk operations to reduce database round trips for large writes while understanding which model hooks, signals, and per-object behaviours they skip.

---

## 1. Why Bulk Operations

Saving objects one at a time causes many database round trips. `bulk_create()` inserts many rows efficiently; `bulk_update()` updates selected fields for many objects. These methods bypass each object's `save()` method and do not emit `pre_save`/`post_save` signals for each object. They also have backend-specific limitations.

| Method | Use |
|---|---|
| `bulk_create(objs, batch_size=...)` | Insert many objects |
| `bulk_update(objs, fields, batch_size=...)` | Update fields on many existing objects |
| `QuerySet.update()` | Same field update across a filtered queryset in SQL |

> [!note] Running example
> Import many `Post` rows into `blog`. No schema changes.

---

## 2. Core Mechanics

```python
# Bulk insert
posts = [Post(title=f"Post {i}", slug=f"post-{i}", status="draft") for i in range(1000)]
created = Post.objects.bulk_create(posts, batch_size=500)
```

```python
# Bulk update
for post in posts:
    post.status = "published"
Post.objects.bulk_update(posts, ["status"], batch_size=500)
```

Use `batch_size` to control SQL parameter size and memory. Primary-key population and conflict handling vary by database/version; check the backend-specific docs. Validate and normalize inputs before bulk writes because model `save()` and `full_clean()` are not automatically run.

> [!important]
> Bulk operations are not equivalent to calling `save()` repeatedly. If correctness depends on model overrides or signals, implement that logic explicitly before bulk-writing.

---

## 3. Which Bulk API

Use `QuerySet.update()` when every matching row gets the same values. Use `bulk_update()` when each existing instance has different values. Use `bulk_create()` for inserts. Wrap related multi-step operations in `transaction.atomic()` where all-or-nothing behaviour is required.

---

## 4. Wrong and Right

```python
# WRONG: expect save overrides and signals to run for each object
Post.objects.bulk_create(posts)
```

```python
# RIGHT: validate and apply required business logic before bulk operation
for post in posts:
    post.full_clean()
Post.objects.bulk_create(posts, batch_size=500)
```

> [!warning]
> Calling `full_clean()` in a Python loop restores validation but can be expensive; design imports with clear validation and database constraints, and measure throughput.

---

## 5. Testing and Common Mistakes

Test row counts, field values, constraints, and whether required side effects are explicitly handled. Test on the production database engine because conflict and returning behaviour can differ.

| Mistake | Fix |
|---|---|
| Expect signals to fire | Handle bulk side effects explicitly |
| Assume `save()` override runs | Validate and set fields beforehand |
| Very large unbatched insert | Set batch size and manage memory |
| Ignore unique constraints | Handle integrity/conflict outcomes |
| Use bulk operation when per-object logic matters | Use individual saves or an explicit service pipeline |

---

## 6. Practice and Resources

- Benchmark 10,000 inserts with per-row save versus `bulk_create`.
- Add a unique constraint and test duplicate import handling.
- Django docs: [QuerySet bulk operations](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#bulk-create)
- Django docs: [bulk_update](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#bulk-update)

---

## Summary

> [!success] Key takeaways
> - Bulk operations reduce round trips and can dramatically improve write throughput.
> - They bypass per-object `save()` hooks and save signals.
> - Validate, normalize, and handle side effects explicitly.
> - Batch writes and test on the actual database backend.
> - Use bulk APIs only when their lifecycle semantics fit the operation.
> - Next: Note 08 covers pagination at scale and cursor pagination.
