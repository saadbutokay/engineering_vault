> [!abstract] Goal
> Design resource-oriented endpoints with clear HTTP methods, status codes, representations, and consistent error behaviour before implementing them in DRF.

---
## 1. What REST Means in Practice

REST is an architectural style for networked systems, not a rule that every endpoint must be CRUD. In a typical JSON API, URLs identify resources, HTTP methods express operations, status codes communicate outcomes, and representations carry data. Good design is predictable, cache-aware where appropriate, and explicit about permissions and errors.

| Concept | Meaning |
|---|---|
| Resource | A named entity such as `/posts/` or `/posts/42/` |
| Representation | JSON or another format describing a resource |
| Idempotent method | Repeating the same request has the same intended effect (`GET`, `PUT`, `DELETE`) |
| Safe method | Intended not to change server state (`GET`, `HEAD`, `OPTIONS`) |
| Status code | Standard outcome category, such as 200, 201, 400, 403, 404 |

> [!note] Running example
> Design an API for `Post` in the `blog` app. No schema change.

---

## 2. Core Mechanics: Resource Routes and Methods

| Request | Meaning | Typical response |
|---|---|---|
| `GET /api/v1/posts/` | List accessible posts | `200 OK` |
| `POST /api/v1/posts/` | Create a post | `201 Created` + `Location` or representation |
| `GET /api/v1/posts/42/` | Retrieve one post | `200 OK` |
| `PUT /api/v1/posts/42/` | Replace a resource | `200 OK` or `204 No Content` |
| `PATCH /api/v1/posts/42/` | Partially update | `200 OK` |
| `DELETE /api/v1/posts/42/` | Delete | `204 No Content` |

```mermaid
flowchart LR
    A["HTTP request"] --> B["Resource URL and method"]
    B --> C["Authorization and validation"]
    C --> D["Status plus representation"]
```

> [!important]
> A `GET` endpoint must not perform state-changing work. Browsers, crawlers, caches, and monitoring tools may make GET requests automatically.

---

## 3. API Design Patterns

- Use plural nouns for collections: `/posts/`, `/posts/{id}/`.
- Use query parameters for filtering and pagination: `?status=published&page=2`.
- Use nested routes only when the relationship is meaningful and bounded; avoid deep URL trees.
- Use `PATCH` for partial updates; define clearly whether `PUT` requires all writable fields.
- Return consistent field names, timestamps, and error structures.
- Design permissions and ownership before exposing list/detail routes.

| Status | Common meaning |
|---|---|
| 200 | Successful read or update with body |
| 201 | Resource created |
| 204 | Success with no response body |
| 400 | Invalid request data |
| 401 | Missing or invalid authentication credentials |
| 403 | Authenticated but not permitted (or access denied by policy) |
| 404 | Resource absent or intentionally concealed |
| 429 | Rate limit exceeded |

---

## 4. Wrong and Right

```python
# WRONG: GET endpoint mutates state when a link or crawler opens it
path("posts/<int:pk>/publish/", publish_post, name="publish-post")
```

```python
# RIGHT: state change uses an unsafe method and enforces authorization
# Use a POST/PATCH endpoint protected by authentication and publish permission.
```

> [!warning]
> Method choice affects CSRF, caching, retries, and user expectations. Do not use GET for destructive actions.

---

## 5. Testing and Practice

Write down the contract for each route: method, authentication requirement, allowed fields, response status, and error body. Test status codes and response shape, and verify repeat requests behave as intended for idempotent methods.

- Design endpoints for list, detail, create, partial update, and delete.
- Decide which fields are read-only and which are writable.
- DRF docs: [Requests and responses](https://www.django-rest-framework.org/tutorial/2-requests-and-responses/)
- MDN: [HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- MDN: [HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

---

## Summary

> [!success] Key takeaways
> - URLs identify resources; methods express operations; status codes communicate outcomes.
> - Keep GET safe and use POST/PATCH/DELETE for state changes.
> - Define writable fields, permissions, and error behaviour as part of the API contract.
> - Prefer predictable collection/detail routes and query parameters for list controls.
> - Test contract details, including error responses and repeat-request behaviour.
> - Next: Note 02 configures DRF and builds the first API endpoint.
