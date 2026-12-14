> [!abstract] Goal
> Enforce API access rules with permission classes and limit request rates with throttles, while understanding that throttling is an abuse-control mechanism rather than a complete security boundary.

---

## 1. Permissions and Throttles

Permission classes decide whether a request may proceed, and may also decide whether an individual object can be accessed. Throttles constrain request rates by user or IP. DRF throttles use Django's cache and are useful for basic policy; their cache operations are not guaranteed to be perfectly atomic under high concurrency.

| Tool | Purpose |
|---|---|
| `IsAuthenticated` | Require login |
| `IsAuthenticatedOrReadOnly` | Public safe methods, authenticated writes |
| `DjangoModelPermissions` | Map methods to model permissions |
| Custom `BasePermission` | Domain-specific authorization |
| `AnonRateThrottle` / `UserRateThrottle` | Rate classes by identity |

> [!note] Running example
> Protect the `Post` API; no schema changes.

---

## 2. Core Mechanics: Ownership Permission

```python
# blog/api_permissions.py
from rest_framework.permissions import BasePermission, SAFE_METHODS


class IsAuthorOrReadOnly(BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        return obj.author_id == request.user.id
```

```python
# blog/api_views.py
from rest_framework.permissions import IsAuthenticatedOrReadOnly

class PostViewSet(ModelViewSet):
    permission_classes = [IsAuthenticatedOrReadOnly, IsAuthorOrReadOnly]
    # Also scope get_queryset where object visibility is private.
```

Object permission checks do not automatically filter list results; `get_queryset()` must scope list data. Create operations have no object yet, so set owner in `perform_create()`.

> [!important]
> Object-level permission classes are not list filters. Restrict list querysets separately and set trusted ownership on creation.

---

## 3. Throttling Configuration

```python
# config/settings.py
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "30/hour",
        "user": "1000/hour",
    },
}
```

Use named `ScopedRateThrottle` for sensitive scopes such as login or expensive search. Tune using real traffic and account for shared IPs, proxies, cache availability, and distributed attackers. For high-stakes abuse protection use a trusted gateway/WAF or dedicated limiter too.

---

## 4. Wrong and Right

```python
# WRONG: permission checks writes but list leaks all users' private posts
permission_classes = [IsAuthorOrReadOnly]
queryset = Post.objects.all()
```

```python
# RIGHT: queryset scopes visibility; permission checks object modifications
permission_classes = [IsAuthenticatedOrReadOnly, IsAuthorOrReadOnly]

def get_queryset(self):
    return Post.objects.filter(status="published")
```

> [!warning]
> Rate limits are not an authorization mechanism. A user who is under the rate limit still must pass permission and ownership checks.

---

## 5. Testing and Common Mistakes

Test read/write permission matrix, list scoping, create owner assignment, and throttle response `429`. Avoid brittle tests that depend on shared cache state across tests; use isolated cache or reset counters.

| Mistake | Fix |
|---|---|
| Object permission only | Filter list queryset too |
| Trusting client-provided owner | Set it from `request.user` |
| Assuming DRF throttles stop sophisticated attacks | Add edge controls and monitoring |
| Rate too strict for shared IPs | Analyze legitimate traffic and use user-aware limits |
| Tests share throttle cache | Reset or isolate cache between tests |

---

## 6. Practice and Resources

- Add owner-only writes and public reads; test owner and stranger paths.
- Add a scoped throttle to a search endpoint and assert a 429 response.
- DRF docs: [Permissions](https://www.django-rest-framework.org/api-guide/permissions/)
- DRF docs: [Throttling](https://www.django-rest-framework.org/api-guide/throttling/)

---

## Summary

> [!success] Key takeaways
> - Permission classes enforce access; querysets scope list visibility; create hooks set ownership.
> - Object permissions do not filter list endpoints.
> - Throttling helps control usage but is not a complete anti-abuse boundary.
> - Test all roles, methods, list visibility, and rate exhaustion.
> - Next: Note 07 adds filtering, search, and ordering.
