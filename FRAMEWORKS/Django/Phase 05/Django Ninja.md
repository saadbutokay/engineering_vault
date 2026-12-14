> [!abstract] Goal
> Understand where Django Ninja fits as an alternative API framework, compare its typed endpoint style with DRF, and choose based on project needs rather than novelty.

---

## 1. What Django Ninja Is

Django Ninja is a Django API framework built around Python type hints and schema validation, with OpenAPI documentation generation. It can be a good fit for typed, concise APIs and async-aware workflows. DRF remains a mature choice with a broad ecosystem, extensive authentication/permission integrations, browsable API, and established patterns.

| Consideration | DRF | Django Ninja |
|---|---|---|
| Style | Serializers and class/function API views | Type-hinted operations and schemas |
| Ecosystem | Very large, mature | Smaller and evolving |
| OpenAPI | Add-on such as drf-spectacular | Built-in schema workflow |
| Existing Django familiarity | Strong alignment with Django CBVs/auth | Familiar Django models with distinct API style |

> [!note] Running example
> Optional comparison for the `bookshelf` project. Do not add both frameworks without a concrete need.

---

## 2. Minimal Shape

```python
# blog/ninja_api.py (illustrative; use current Ninja docs for exact API)
from ninja import NinjaAPI, Schema

api = NinjaAPI()


class PostOut(Schema):
    id: int
    title: str


@api.get("/posts", response=list[PostOut])
def list_posts(request):
    return Post.objects.filter(status="published")
```

Mount the API in Django URLs per the current official docs. Apply authentication, permissions, query scoping, pagination, and error handling explicitly; type hints do not secure an endpoint.

> [!important]
> Async syntax does not make blocking ORM or network calls safe in an async context. Follow Django's async-safety guidance and framework documentation.

---

## 3. Decision Guide

Choose Ninja when its typed schema style and built-in OpenAPI fit a new API and the team accepts its ecosystem. Choose DRF when you benefit from existing DRF packages, serializer/view patterns, or an established DRF codebase. Evaluate compatibility with your Django version and required auth integrations.

---

## 4. Wrong and Right

```python
# WRONG: choose a framework because a benchmark or trend says it is faster
# without checking auth, permissions, async behaviour, or team support.
```

```python
# RIGHT: compare required features, version compatibility, operations, and team expertise
# then build a small vertical slice and test its security and documentation.
```

---

## 5. Practice and Resources

- Implement one read-only endpoint with both DRF and Ninja in a disposable branch; compare schema, permission, and test ergonomics.
- Django Ninja: [Official documentation](https://django-ninja.dev/)
- Django docs: [Asynchronous support](https://docs.djangoproject.com/en/5.2/topics/async/)
- DRF docs: [Official documentation](https://www.django-rest-framework.org/)

---

## Summary

> [!success] Key takeaways
> - Django Ninja is an optional typed-schema API framework, not a mandatory DRF replacement.
> - DRF offers a mature ecosystem; Ninja offers a distinct type-hint-first workflow.
> - Typing and OpenAPI generation do not replace authorization or input validation.
> - Evaluate compatibility, operational needs, and team familiarity with a small prototype.
> - Next: Note 13 combines the phase topics in a reading-list API project.
