> [!abstract] Goal
> Test serializer validation and API endpoint contracts with DRF's `APIClient`, including JSON parsing, authentication, permissions, and response shape.

---

## 1. Serializer vs API Test

Serializer tests isolate field conversion and validation. API tests exercise routing, authentication, permissions, throttling, serializers, and response rendering together. DRF's `APIClient` extends Django's test client with API-friendly authentication and format support.

| Test style | Covers |
|---|---|
| Direct serializer | Validation and representation |
| `APIClient` request | Full request/response contract |
| `force_authenticate()` | Bypass auth mechanism for permission-focused test |
| Token/session request | Exercise the actual authentication flow |

> [!note] Running example
> Test `PostSerializer` and `/api/v1/posts/` in `blog`. No schema changes.

---

## 2. Core Mechanics

```python
# blog/tests/test_serializers.py
from blog.api_serializers import PostSerializer


def test_owner_is_read_only():
    serializer = PostSerializer(data={
        "title": "A post",
        "slug": "a-post",
        "body": "Post body",
        "status": "draft",
        "author": 999,
    })
    assert serializer.is_valid(), serializer.errors
    assert "author" not in serializer.validated_data
```

```python
# blog/tests/test_api.py
import pytest
from django.urls import reverse
from rest_framework.test import APIClient


@pytest.mark.django_db
def test_create_post_assigns_authenticated_author(user):
    client = APIClient()
    client.force_authenticate(user=user)
    response = client.post(
        reverse("api-post-list"),
        {"title": "Hello", "slug": "hello", "body": "Text", "status": "draft"},
        format="json",
    )
    assert response.status_code == 201
    assert response.data["author"] == user.username
```

`force_authenticate()` is useful for isolating permission and view behaviour; use separate tests for the real login/token flow.

> [!important]
> Include `format="json"` for JSON requests. Without it, content type and parsing may differ from the API contract.

---

## 3. Authentication and APIClient

Use `client.credentials(HTTP_AUTHORIZATION="Bearer ...")` to send headers or `client.login()` for session-based tests. Clear credentials after tests if reusing a client. Test 401/403 behaviour according to the configured authentication classes.

---

## 4. Wrong and Right

```python
# WRONG: force_authenticate in every test, then claim JWT login works
client.force_authenticate(user=user)
```

```python
# RIGHT: isolate authorization tests with force_authenticate and separately test token issuance/usage
response = client.post(reverse("token_obtain_pair"), {"username": user.username, "password": password})
assert response.status_code == 200
client.credentials(HTTP_AUTHORIZATION=f"Bearer {response.data['access']}")
```

> [!warning]
> `force_authenticate()` bypasses the real authentication mechanism. It cannot catch token configuration, expiry, or header parsing bugs.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Testing only serializer | Add endpoint test for URL/auth/rendering |
| Using force auth for token tests | Exercise actual token obtain and refresh endpoints |
| Missing JSON format | Specify `format="json"` |
| Assert exact response formatting | Assert data fields, status, and content type |
| Forget cross-user cases | Test list and object isolation |

---

## 6. Practice and Resources

- Test valid and invalid serializer data directly.
- Test anonymous, authenticated, and wrong-owner API requests.
- DRF docs: [Testing](https://www.django-rest-framework.org/api-guide/testing/)
- Django docs: [Test client](https://docs.djangoproject.com/en/5.2/topics/testing/tools/#the-test-client)

---

## Summary

> [!success] Key takeaways
> - Test serializer rules directly and endpoint contracts through `APIClient`.
> - `force_authenticate()` is for focused authorization tests, not auth-flow proof.
> - Use `format="json"` and assert status, data, and access outcomes.
> - Test actual token/session workflows separately.
> - Include cross-user tests for private data.
> - Next: Note 04 compares fixtures with factories.
