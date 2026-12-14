> [!abstract] Goal
> Use Django's async ORM interfaces such as `aget()`, `acreate()`, and `async for`, while knowing which operations remain synchronous and how transactions affect async code.

---

## 1. Async ORM Basics

Django provides async variants for many QuerySet operations, generally by prefixing the method with `a`, and async iteration for querysets. Query construction remains lazy and can often be written the same way; evaluation must use an async-capable operation in an async context. Async ORM support and backend behaviour evolve, so check the version-specific docs for the operation you need.

| Sync | Async form |
|---|---|
| `get()` | `aget()` |
| `create()` | `acreate()` |
| `first()` | `afirst()` |
| `count()` | `acount()` |
| `exists()` | `aexists()` |
| `for obj in qs` | `async for obj in qs` |

> [!note] Running example
> Query `Post` in the `blog` app from an async view. No schema changes.

---

## 2. Core Mechanics

```python
# blog/views.py
from django.http import JsonResponse
from django.shortcuts import aget_object_or_404

from .models import Post


async def post_detail(request, slug):
    post = await aget_object_or_404(Post, slug=slug, status="published")
    return JsonResponse({"title": post.title, "slug": post.slug})
```

```python
# Async queryset iteration
async def post_titles(request):
    titles = []
    async for post in Post.objects.filter(status="published").aiterator(chunk_size=200):
        titles.append(post.title)
    return JsonResponse({"titles": titles})
```

What the code above does:

- `aget_object_or_404()` performs asynchronous retrieval in supported Django versions.
- `async for` evaluates the queryset asynchronously.
- `aiterator()` streams in chunks instead of loading all rows at once.

> [!important]
> Do not call synchronous queryset evaluation such as `list(qs)` or `qs.get()` directly inside an async view. Use the async variant or move the complete sync operation to a bridge.

---

## 3. Async Create and Updates

```python
post = await Post.objects.acreate(title="Async example", slug="async-example")
count = await Post.objects.filter(status="published").acount()
exists = await Post.objects.filter(slug="async-example").aexists()
```

Not every feature is supported asynchronously in every version/backend. Django's transaction support remains a key limitation in async contexts: for transaction-dependent work, put the entire transactional operation in one synchronous function and call it with `sync_to_async()`.

---

## 4. Wrong and Right

```python
# WRONG: synchronous ORM evaluation inside async context
async def view(request):
    post = Post.objects.get(pk=1)
    return JsonResponse({"title": post.title})
```

```python
# RIGHT: async ORM evaluation
async def view(request):
    post = await Post.objects.aget(pk=1)
    return JsonResponse({"title": post.title})
```

> [!warning]
> Adding `async` to the view while leaving synchronous database calls in place can block execution or raise a runtime safety exception. Async support is per operation, not magic.

---

## 5. Testing and Common Mistakes

Use async test support for coroutine views and verify actual query behaviour with the selected database backend. Test missing rows and exceptions. Avoid asserting that async is inherently faster; benchmark under realistic concurrent I/O.

| Mistake | Fix |
|---|---|
| Calling sync ORM method in async view | Use async variant |
| Assuming every ORM API is async | Check version-specific support |
| Wrapping each tiny ORM call individually | Consider one coherent sync function for unsupported sequences |
| Using async ORM inside unsupported transaction flow | Bridge transaction block to sync code |

---

## 6. Practice and Resources

- Rewrite a `get()` view using `aget()` and async not-found handling.
- Iterate a queryset with `async for`; compare memory and latency to `list()`.
- Django docs: [Asynchronous queries](https://docs.djangoproject.com/en/5.2/topics/async/#queries-the-orm)
- Django docs: [QuerySet API reference](https://docs.djangoproject.com/en/5.2/ref/models/querysets/)

---

## Summary

> [!success] Key takeaways
> - Many ORM operations have async variants such as `aget`, `acreate`, and `acount`.
> - Evaluate async querysets with `await` or `async for`.
> - Verify operation and backend support in the Django version you target.
> - Transaction-dependent work may need a synchronous function via `sync_to_async`.
> - Test correctness and benchmark under realistic concurrency.
> - Next: Note 03 handles boundaries between sync and async code.
