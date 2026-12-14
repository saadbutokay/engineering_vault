> [!abstract] Goal
> Install and configure DRF, understand `Request` and `Response`, and create a minimal JSON endpoint with the browsable API enabled for development.

---
## 1. What DRF Adds

DRF builds on Django's request/response and URL systems. It provides content negotiation, serializers, authentication, permissions, throttling, pagination, and a browsable API. It is an application toolkit: you still choose endpoint behaviour and security policy.

| DRF component | Role |
|---|---|
| `APIView` | Class-based endpoint with DRF request/response handling |
| `Request` | Parsed request with `request.data` |
| `Response` | Content-negotiated API response |
| Renderer | Converts response data to JSON or browsable HTML |
| Parser | Converts incoming content type into Python data |

> [!note] Running example
> Add DRF to `bookshelf` and expose published `Post` records. No schema changes.

---

## 2. Core Mechanics: Install and Configure

```bash
pip install djangorestframework
```

```python
# config/settings.py
INSTALLED_APPS += ["rest_framework"]

REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticatedOrReadOnly",
    ],
}
```

```python
# blog/api.py
from rest_framework.decorators import api_view
from rest_framework.response import Response

from .models import Post


@api_view(["GET"])
def post_list(request):
    posts = Post.objects.filter(status="published").values("id", "title", "slug")
    return Response(list(posts))
```

```python
# config/urls.py
from django.urls import path
from blog.api import post_list

urlpatterns = [path("api/v1/posts/", post_list, name="api-post-list")]
```

What the code above does:

- `@api_view` wraps an FBV with DRF request parsing and method handling.
- `Response` supports renderer negotiation; JSON is the common API renderer.
- Global settings provide defaults, while views can override them.

> [!important]
> Do not expose `.values()` output as an accidental long-term schema. Use serializers to explicitly define fields and validation (Note 03).

---

## 3. DRF Request and Response

Use `request.data` for parsed JSON, form, or multipart request bodies; use `request.query_params` for query-string parameters. Return `Response(data, status=...)`, not Django's `JsonResponse`, when using DRF's API features.

---

## 4. Wrong and Right

```python
# WRONG: raw model serialization exposes unintended fields and couples output to schema
return Response(list(Post.objects.values()))
```

```python
# RIGHT: explicitly serialize allowed fields with a serializer
return Response(PostListSerializer(posts, many=True).data)
```

> [!warning]
> Adding a model field can unintentionally expose it when returning every field. API response fields are a public contract; make them explicit.

---

## 5. Testing the First Endpoint

```python
from rest_framework.test import APITestCase
from rest_framework.reverse import reverse


class PostApiTests(APITestCase):
    def test_post_list_returns_json(self):
        response = self.client.get(reverse("api-post-list"), format="json")
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response["Content-Type"], "application/json")
```

Use `APITestCase`/`APIClient` for DRF requests and assert status, content type, and schema. A trap: if browsable API is enabled, a request without JSON `Accept` can render HTML.

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Missing `rest_framework` app | DRF configuration unavailable | Add to `INSTALLED_APPS` |
| Using `request.POST` for JSON | Empty data for JSON body | Use `request.data` |
| Returning raw model dictionaries | Accidental field exposure | Use serializers |
| Treating browsable API as production docs | Incomplete/incorrect contract | Add OpenAPI schema (Note 09) |

---

## 7. Practice and Resources

- Install DRF and return one list endpoint through `Response`.
- Try JSON and browsable API rendering with different `Accept` headers.
- DRF docs: [Quickstart](https://www.django-rest-framework.org/tutorial/quickstart/)
- DRF docs: [Requests and responses](https://www.django-rest-framework.org/api-guide/requests/)
- DRF docs: [Responses](https://www.django-rest-framework.org/api-guide/responses/)

---

## Summary

> [!success] Key takeaways
> - DRF provides parsing, rendering, serializers, auth, permissions, throttling, and pagination.
> - Use `request.data`, `request.query_params`, and DRF `Response`.
> - Make response fields explicit with serializers.
> - Test API status, content type, and response contract.
> - Browsable API is useful for development, not a substitute for formal schema docs.
> - Next: Note 03 defines serializers and validation.
