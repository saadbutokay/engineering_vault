> [!abstract] Goal
> Return predictable API errors with appropriate HTTP status codes, use DRF validation and exception handling, and avoid leaking internal details to clients.

---

## 1. Error Responses Are Part of the Contract

DRF converts serializer validation errors, permission failures, missing objects, and many Django exceptions into API responses. A stable error shape helps clients recover and makes failures observable. Never expose tracebacks, secrets, SQL, or internal infrastructure details in production responses.

| Failure | Typical status |
|---|---|
| Serializer validation | 400 |
| Unauthenticated | 401 or 403, depending on auth class |
| Permission denied | 403 |
| Missing resource | 404 |
| Throttled | 429 |
| Unexpected server error | 500 with generic public message |

> [!note] Running example
> Add a domain exception for a publishing workflow in `blog`. No schema changes.

---

## 2. Core Mechanics: Raise APIException

```python
# blog/api_exceptions.py
from rest_framework.exceptions import APIException


class PublishingUnavailable(APIException):
    status_code = 409
    default_detail = "Publishing is temporarily unavailable."
    default_code = "publishing_unavailable"
```

```python
# blog/api_views.py
from rest_framework import status
from rest_framework.response import Response


def publish_post(request, post):
    if not request.user.has_perm("blog.change_post"):
        raise PermissionDenied("You cannot publish this post.")
    if not publishing_enabled():
        raise PublishingUnavailable()
    post.status = "published"
    post.save(update_fields=["status"])
    return Response({"status": "published"}, status=status.HTTP_200_OK)
```

Use `ValidationError` for invalid input, `PermissionDenied` for access denial, `NotFound` for missing resources, and custom `APIException` subclasses for domain-level failures.

> [!important]
> Do not catch broad `Exception` and return 200 or a raw exception string. Unexpected errors should be logged server-side and return a generic 500 response.

---

## 3. Validation Error Shape

Serializer errors are typically field-keyed, for example `{ "title": ["This field is required."] }`. Document the shape and keep it consistent. If building a custom exception handler, call DRF's `exception_handler` first to preserve standard handling, then add safe metadata such as a request ID.

---

## 4. Wrong and Right

```python
# WRONG: leaks internal exception details to client
try:
    perform_operation()
except Exception as exc:
    return Response({"error": str(exc)}, status=500)
```

```python
# RIGHT: let unexpected errors reach Django's handler; log safely and return generic 500
perform_operation()
```

> [!warning]
> Exception strings can disclose SQL, file paths, credentials, or internal service responses. Keep detail in protected logs, not client output.

---

## 5. Testing and Common Mistakes

Test status code and response structure for invalid input, denied access, missing objects, throttling, and domain errors. Assert that production responses contain no traceback or secret content.

| Mistake | Fix |
|---|---|
| Returning 200 for errors | Use correct HTTP status |
| Catching every exception | Handle expected exceptions; let unexpected ones surface to logging |
| Returning `str(exc)` | Generic client message; protected server logs |
| Inconsistent validation shape | Document and preserve a stable contract |
| Custom handler bypasses DRF default | Delegate to DRF `exception_handler` first |

---

## 6. Practice and Resources

- Add a domain exception with a stable `default_code` and test its response.
- Verify a serializer error and 404 remain in your documented response format.
- DRF docs: [Exceptions](https://www.django-rest-framework.org/api-guide/exceptions/)
- DRF docs: [Responses](https://www.django-rest-framework.org/api-guide/responses/)

---

## Summary

> [!success] Key takeaways
> - Error codes, status, and response structure are part of the API contract.
> - Use DRF validation and exception classes rather than ad hoc responses.
> - Do not expose unexpected exception details to clients.
> - Test validation, auth, missing-resource, throttling, and domain failures.
> - Next: Note 12 compares optional Django Ninja with DRF.
