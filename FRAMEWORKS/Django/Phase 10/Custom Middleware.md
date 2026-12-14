> [!abstract] Goal
> Write Django middleware for genuine cross-cutting request/response behaviour, understand middleware ordering, and avoid hiding application logic or breaking async handling.

---

## 1. Middleware's Place

Middleware wraps the request/response lifecycle. It can add request metadata, enforce broad policy, or transform responses across many views. Middleware runs in configured order on the request path and reverse order on the response path. Use decorators or view code when behaviour is endpoint-specific.

| Middleware kind | Example |
|---|---|
| Request metadata | Attach correlation ID |
| Security policy | Restrict broad request condition |
| Response processing | Add safe response header |
| Not middleware | Business workflow or model-specific validation |

> [!note] Running example
> Add a request ID to logs and response headers in `config/middleware.py`. No schema changes.

---

## 2. Core Mechanics: Request ID Middleware

```python
# config/middleware.py
import uuid


class RequestIdMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        request.request_id = uuid.uuid4().hex
        response = self.get_response(request)
        response["X-Request-ID"] = request.request_id
        return response
```

```python
# config/settings.py
MIDDLEWARE = [
    "config.middleware.RequestIdMiddleware",
    # Django middleware follows
]
```

Do not trust a client-supplied request ID without validation and a clear tracing policy. If accepting one, sanitize its format and length; otherwise generate an internal identifier.

> [!important]
> Middleware order affects sessions, authentication, CSRF, and response behaviour. Place custom middleware intentionally and test the complete chain.

---

## 3. Async Middleware

Django supports sync/async middleware adaptation. If middleware is async-capable, declare and implement the correct async callable protocol for the Django version; do not mark a synchronous blocking function as async merely to avoid adaptation. Check Django's middleware documentation for `sync_capable` and `async_capable` details.

---

## 4. Wrong and Right

```python
# WRONG: middleware contains a business rule that only applies to post publishing
class PublishPolicyMiddleware:
    ...
```

```python
# RIGHT: endpoint/service enforces the domain-specific publishing policy
class PublishPostView(...):
    ...
```

> [!warning]
> Middleware errors affect every request and are difficult to localize. Keep middleware small, side-effect-light, and covered by tests.

---

## 5. Testing and Common Mistakes

Test request attributes, response headers, ordering interactions, and exceptions. Test with Django's client so the real configured chain executes.

| Mistake | Fix |
|---|---|
| Wrong order | Add integration tests and review middleware order |
| Blocking I/O per request | Move to async-safe design or background task |
| Trust client input blindly | Validate or generate values internally |
| Business logic in middleware | Put rule in service/view/model boundary |
| Incompatible sync/async callable | Follow Django middleware contract and test ASGI path |

---

## 6. Practice and Resources

- Add request ID middleware; verify response header and log context.
- Test middleware under both WSGI and ASGI if your app uses both.
- Django docs: [Middleware](https://docs.djangoproject.com/en/5.2/topics/http/middleware/)
- Django docs: [Asynchronous middleware](https://docs.djangoproject.com/en/5.2/topics/http/middleware/#asynchronous-support)

---

## Summary

> [!success] Key takeaways
> - Middleware wraps all or many requests and responses.
> - Order and sync/async capability are part of its contract.
> - Use it for small cross-cutting concerns, not business workflows.
> - Validate any client-supplied metadata and test the full chain.
> - Next: Note 03 creates repeatable operational commands with management commands.
