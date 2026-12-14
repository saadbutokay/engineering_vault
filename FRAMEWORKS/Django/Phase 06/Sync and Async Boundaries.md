> [!abstract] Goal
> Cross between synchronous and asynchronous Python safely with `sync_to_async()` and `async_to_sync()`, avoiding event-loop blocking and thread-sensitive ORM hazards.

---

## 1. Why Boundaries Exist

Django and its ecosystem contain synchronous and asynchronous components. A sync function cannot simply be awaited, and an async function cannot be called as a normal result-producing function. Adapters bridge the styles, but every boundary has overhead and can affect thread-local state and database connections.

| Adapter | Direction |
|---|---|
| `sync_to_async(sync_fn)` | Call sync function from async code |
| `async_to_sync(async_fn)` | Call async function from sync code |
| `thread_sensitive=True` | Keep work on a thread compatible with thread-sensitive code (default) |

> [!note] Running example
> Use a synchronous legacy lookup in an async `blog` view. No schema changes.

---

## 2. Core Mechanics: `sync_to_async`

```python
# blog/services.py
from .models import Post


def get_post_summary(pk):
    post = Post.objects.get(pk=pk)
    return {"title": post.title, "slug": post.slug}
```

```python
# blog/views.py
from asgiref.sync import sync_to_async
from django.http import JsonResponse
from .services import get_post_summary


async def post_summary(request, pk):
    summary = await sync_to_async(get_post_summary, thread_sensitive=True)(pk)
    return JsonResponse(summary)
```

What the code above does:

- The complete synchronous ORM operation stays in one sync function.
- `sync_to_async()` runs it through the appropriate executor boundary.
- Returning plain data avoids passing live database connections or lazy objects across boundaries.

> [!important]
> Keep database work inside the sync function. Do not return a lazy queryset and evaluate it later in async code.

---

## 3. `async_to_sync`

Use `async_to_sync()` when a synchronous caller must invoke an async function, for example a synchronous signal callback publishing to a channel layer. Do not call it from a thread already running an event loop; that can raise an error or deadlock.

```python
from asgiref.sync import async_to_sync

result = async_to_sync(async_operation)(value)
```

Prefer designing the call chain consistently instead of repeatedly switching modes.

---

## 4. Wrong and Right

```python
# WRONG: async code directly calls sync ORM or blocks event loop
async def bad_view(request):
    return JsonResponse({"count": Post.objects.count()})
```

```python
# RIGHT: use async ORM or bridge one complete synchronous operation
async def good_view(request):
    count = await Post.objects.acount()
    return JsonResponse({"count": count})
```

> [!warning]
> A bridge does not make blocking code non-blocking; it moves it to a thread. Excessive bridging can exhaust thread pools and erase async benefits.

---

## 5. Testing and Common Mistakes

Test bridged code with realistic thread-sensitive operations and verify exceptions propagate as expected. Use adapters at clear boundaries, not for each expression.

| Mistake | Fix |
|---|---|
| Return lazy queryset across boundary | Materialize needed data inside sync function |
| `async_to_sync` inside running event loop | Await directly in async caller |
| `thread_sensitive=False` for ORM without understanding | Keep default unless safe and measured |
| Bridge every ORM call separately | Group coherent sync work |
| Catch adapter errors and suppress them | Surface and log expected failures appropriately |

---

## 6. Practice and Resources

- Wrap a legacy sync service in one `sync_to_async` boundary; test data and errors.
- Compare async ORM with one bridged synchronous transaction.
- Django docs: [Asynchronous support and adapters](https://docs.djangoproject.com/en/5.2/topics/async/)
- asgiref: [Sync/async adapters](https://github.com/django/asgiref)

---

## Summary

> [!success] Key takeaways
> - Use `sync_to_async` from async callers and `async_to_sync` from sync callers.
> - Keep ORM and transaction work within one deliberate sync boundary when needed.
> - Do not pass lazy querysets or connection-bound objects between modes.
> - Too many bridges add overhead and can exhaust threads.
> - Prefer a consistent async or sync call chain.
> - Next: Note 04 sets up Celery for durable background work.
