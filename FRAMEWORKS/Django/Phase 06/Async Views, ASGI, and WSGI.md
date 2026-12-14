> [!abstract] Goal
> Understand Django's async request support, create an async view safely, and choose between ASGI and WSGI servers according to the application workload.

---

## 1. Async in Django

An async view is declared with `async def` and can await non-blocking I/O, allowing an ASGI server to serve other requests while it waits. A synchronous view is still fully supported. Async is most useful for concurrent I/O and long-lived connections; it does not reduce CPU computation time and does not automatically make synchronous libraries non-blocking.

| Term | Meaning |
|---|---|
| ASGI | Async-capable server interface for Python web apps |
| WSGI | Synchronous server interface |
| Coroutine | Async function that can suspend at `await` |
| Event loop | Runs and schedules coroutines |

> [!note] Running example
> Add a health endpoint in `blog/views.py`; no schema changes.

---

## 2. Core Mechanics: Async View

```python
# blog/views.py
import asyncio
from django.http import JsonResponse


async def health(request):
    await asyncio.sleep(0.01)  # demo only; replace with genuine async I/O
    return JsonResponse({"status": "ok"})
```

```python
# config/asgi.py
import os
from django.core.asgi import get_asgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
application = get_asgi_application()
```

What the code above does:

- `await` yields control while an awaitable operation is pending.
- ASGI supports async request handling; WSGI can adapt async views but incurs sync/async transitions.
- A single async view does not make a WSGI deployment fully async.

> [!important]
> Only await genuinely asynchronous operations. Calling a blocking HTTP client or `time.sleep()` inside `async def` blocks the event loop.

---

## 3. ASGI vs WSGI

| Interface | Typical server | Use when |
|---|---|---|
| WSGI | Gunicorn (sync workers) | Conventional synchronous Django app |
| ASGI | Uvicorn or Daphne | Async views, WebSockets/Channels, long-lived connections |
| ASGI + Django | Uvicorn/Daphne | Application has async-capable workload |

Choose deployment after measuring concurrency and library support. Uvicorn and Daphne are servers; ASGI is the interface. Channels adds protocol routing and consumers for WebSockets.

---

## 4. Wrong and Right

```python
# WRONG: blocking call occupies the event loop
async def slow_view(request):
    time.sleep(5)
    return JsonResponse({"ok": True})
```

```python
# RIGHT: await a non-blocking operation, or move durable work to a task queue
async def async_view(request):
    result = await async_client.fetch_data()
    return JsonResponse({"result": result})
```

> [!warning]
> Synchronous ORM access and blocking libraries inside async code can block or raise `SynchronousOnlyOperation`. Use supported async APIs or a safe sync boundary.

---

## 5. Testing and Common Mistakes

Test async views with Django's client/async client as appropriate, and verify they are deployed under the expected ASGI server. Profile actual latency and concurrency rather than assuming async is faster.

| Mistake | Fix |
|---|---|
| Converting all views to async | Keep sync views when appropriate |
| Blocking call in coroutine | Use async client or bridge; avoid blocking event loop |
| Assuming WSGI is ASGI | Deploy ASGI server for async/Channels needs |
| Using async for CPU-heavy work | Use process workers or specialized compute |

---

## 6. Practice and Resources

- Run the project under WSGI and ASGI; observe compatibility and async behaviour.
- Replace the demo sleep with a real async HTTP client request.
- Django docs: [Asynchronous support](https://docs.djangoproject.com/en/5.2/topics/async/)
- Django docs: [ASGI deployment](https://docs.djangoproject.com/en/5.2/howto/deployment/asgi/)
- Uvicorn: [Deployment](https://www.uvicorn.org/deployment/)
- Daphne: [Documentation](https://github.com/django/daphne)

---

## Summary

> [!success] Key takeaways
> - Async views can improve concurrent I/O handling but do not accelerate CPU work.
> - ASGI supports async; WSGI remains a strong synchronous option.
> - Async code must avoid blocking calls and unsupported sync operations.
> - Uvicorn and Daphne are ASGI servers; Channels adds WebSocket support.
> - Measure the workload before choosing architecture.
> - Next: Note 02 covers async ORM methods and their limits.
