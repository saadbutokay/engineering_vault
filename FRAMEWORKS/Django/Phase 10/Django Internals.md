> [!abstract] Goal
> Trace a request through Django's handler and middleware, understand how QuerySets compile into database work, and use the app registry safely during startup.


---

## 1. Why Learn Internals

Knowing internals helps debug behaviour and choose stable extension points. A request enters a WSGI/ASGI handler, passes middleware, resolves a URL, executes a view, and returns through response middleware. QuerySets build lazy expression trees that compile into SQL when evaluated. The app registry tracks installed apps and model classes after setup.

| Internal | Why it matters |
|---|---|
| Request handler/middleware | Ordering, exception conversion, sync/async adaptation |
| URL resolver | Route matching and view dispatch |
| Query compiler | QuerySet-to-SQL behaviour and backend operations |
| App registry | Model discovery, app config, startup readiness |

> [!note] Running example
> Inspect a request to `blog` and a `Post` queryset; no schema changes.

---

## 2. Core Mechanics: Trace the Request

```mermaid
sequenceDiagram
    participant S as Server
    participant H as Django handler
    participant M as Middleware
    participant U as URL resolver
    participant V as View
    participant D as Database
    S->>H: HTTP scope/request
    H->>M: Request middleware
    M->>U: Resolve path
    U->>V: Call matched view
    V->>D: Evaluate QuerySet
    D-->>V: Rows
    V-->>M: Response
    M-->>S: Final response
```

Use Django's documented hooks and public APIs before depending on private internals. Read source at the exact Django release tag you deploy, because internal implementation details can change.

> [!important]
> A QuerySet is lazy until evaluated. Iteration, `list()`, `len()`, truth testing, or some representation operations can trigger SQL.

---

## 3. App Registry

App configs are loaded during Django setup; model classes are registered with the app registry. `AppConfig.ready()` is for registration tasks such as signals and checks, not database queries. Import-time database access can fail during migrations, tests, or startup and can create circular imports.

---

## 4. Wrong and Right

```python
# WRONG: query the database while importing an app module
ACTIVE_POSTS = list(Post.objects.filter(status="published"))
```

```python
# RIGHT: perform query at request/task time after app setup
 def get_active_posts():
    return Post.objects.filter(status="published")
```

> [!warning]
> Private internal APIs are not stable contracts. If a solution depends on internals, isolate it, pin support versions, and add focused compatibility tests.

---

## 5. Exploring Source and Common Mistakes

Start with an observable behaviour, use documentation to locate the relevant component, then inspect source and tests in the deployed Django tag. Avoid reading the entire repository linearly.

| Mistake | Fix |
|---|---|
| Assume QuerySet evaluates on creation | Know evaluation triggers and inspect queries |
| Database work in `ready()` | Register hooks only; query at runtime |
| Depend on private symbols | Prefer documented extension APIs |
| Read `main` branch only | Inspect deployed release tag |
| No regression test for internal workaround | Add version-focused tests and note support range |

---

## 6. Practice and Resources

- Trace middleware and URL resolver for a request in a debugger.
- Inspect the SQL produced by a queryset and find the compiler/backend layer.
- Django docs: [Request and response](https://docs.djangoproject.com/en/5.2/ref/request-response/)
- Django docs: [Application registry](https://docs.djangoproject.com/en/5.2/ref/applications/)
- Django source: [GitHub](https://github.com/django/django)

---

## Summary

> [!success] Key takeaways
> - Follow request, middleware, resolver, view, response, and database execution stages.
> - QuerySets are lazy and compile into SQL on evaluation.
> - App registry readiness governs safe model discovery and startup hooks.
> - Avoid database work during imports or `ready()`.
> - Prefer public APIs and inspect source for the exact deployed version.
> - Next: Note 07 chooses PostgreSQL full-text search or Elasticsearch.
