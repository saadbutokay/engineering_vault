> [!abstract] Goal
> Introduce API changes predictably with a versioning strategy and publish an OpenAPI schema with drf-spectacular so clients can discover and test the contract.

---

## 1. Versioning and API Docs

Versioning communicates compatibility boundaries; it is not required for every API from day one. Choose one strategy and keep it consistent. OpenAPI describes paths, methods, parameters, schemas, authentication, and responses; Swagger UI or ReDoc renders that schema for humans.

| Strategy | Example | Notes |
|---|---|---|
| URL path | `/api/v1/posts/` | Visible, easy to route and cache |
| Accept header | `Accept: application/json; version=1.0` | Keeps URLs clean but less obvious |
| Query parameter | `?version=1` | Easy to test; can be awkward in caching |

> [!note] Running example
> Version routes and schema for the `blog` API. No schema changes.

---

## 2. Core Mechanics: drf-spectacular

Install `drf-spectacular` and follow its current setup instructions. Configure schema class and URLs:

```python
# config/settings.py
INSTALLED_APPS += ["drf_spectacular"]
REST_FRAMEWORK["DEFAULT_SCHEMA_CLASS"] = "drf_spectacular.openapi.AutoSchema"
SPECTACULAR_SETTINGS = {
    "TITLE": "Bookshelf API",
    "DESCRIPTION": "Versioned API for posts and reading lists.",
    "VERSION": "1.0.0",
}
```

```python
# config/urls.py
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from django.urls import include, path

urlpatterns += [
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="swagger-ui"),
    path("api/v1/", include("blog.api_urls")),
]
```

Control who can access docs in production; schema endpoints can reveal API surface and authentication details.

> [!important]
> Generate and inspect the schema in CI. A successful schema endpoint does not guarantee the documented contract is accurate.

---

## 3. Versioning Configuration

DRF supports versioning classes including `URLPathVersioning`, `NamespaceVersioning`, and `AcceptHeaderVersioning`. URL path versioning is approachable for public APIs. Keep old versions supported for a defined window and document deprecation dates.

```python
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.URLPathVersioning",
    "DEFAULT_VERSION": "v1",
    "ALLOWED_VERSIONS": ["v1"],
}
```

---

## 4. Wrong and Right

```text
WRONG: change the meaning of an existing field without warning; old clients silently break.
```

```text
RIGHT: make compatible additions where possible; use a new version for breaking changes, publish deprecation and migration guidance.
```

> [!warning]
> A version number does not make breaking changes safe if the old version is changed in place. Keep version behaviour isolated and tested.

---

## 5. Testing and Common Mistakes

Validate generated OpenAPI in CI, inspect request and response schemas, ensure auth requirements are declared, and test every supported version. Add serializer/view annotations only where inference is insufficient.

| Mistake | Fix |
|---|---|
| No version plan | Define compatibility and deprecation policy before clients depend on API |
| Docs exposed without review | Restrict or intentionally publish docs |
| Generated schema inaccurate | Annotate and test contract; validate schema in CI |
| Breaking change in old version | Add a new version and migration window |

---

## 6. Practice and Resources

- Add `/api/v1/`, generate OpenAPI, and inspect one endpoint's fields and auth scheme.
- Make a documented breaking-change proposal and decide how to version it.
- DRF docs: [Versioning](https://www.django-rest-framework.org/api-guide/versioning/)
- drf-spectacular: [Documentation](https://drf-spectacular.readthedocs.io/en/latest/)
- OpenAPI: [Specification](https://spec.openapis.org/oas/latest.html)

---

## Summary

> [!success] Key takeaways
> - Versioning protects clients from breaking changes; pick a strategy deliberately.
> - URL path versioning is clear and easy to test for many APIs.
> - OpenAPI documents the contract; drf-spectacular can generate schema and Swagger UI.
> - Validate schema accuracy and access policy in CI.
> - Next: Note 10 configures CORS for browser clients on other origins.
