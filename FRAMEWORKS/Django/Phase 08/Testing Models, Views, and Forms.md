> [!abstract] Goal
> Test Django model rules, form validation, and view behaviour with pytest-django, covering both successful use and important failure/access paths.

---

## 1. What to Test at Each Layer

Model tests verify model methods, constraints, and relationships. Form tests verify accepted and rejected data. View tests verify routing, permissions, status codes, and rendered behaviour. Keep tests focused: a form validation test usually does not need an HTTP request; a view test should verify the integrated request path.

| Layer | Good assertions |
|---|---|
| Model | Methods, constraints, relationships, `__str__` |
| Form | `is_valid()`, error fields, cleaned values |
| View | Status, redirect, response context, access control |

> [!note] Running example
> Use `Post` and `PostForm` in `blog`. No schema changes.

---

## 2. Core Mechanics: Form and View Tests

```python
# blog/tests/test_forms.py
import pytest
from blog.forms import PostForm


def test_post_form_rejects_missing_title():
    form = PostForm(data={"body": "Text", "status": "draft"})
    assert not form.is_valid()
    assert "title" in form.errors
```

```python
# blog/tests/test_views.py
import pytest
from django.urls import reverse


@pytest.mark.django_db
def test_post_list_returns_200(client):
    response = client.get(reverse("post-list"))
    assert response.status_code == 200
```

Use named URLs rather than hard-coded paths. Include database setup only for behaviour that depends on stored records.

> [!important]
> Assert on behaviour and error keys, not implementation details or exact framework-generated message wording unless the message itself is the feature.

---

## 3. Model and Constraint Tests

Test model methods and database constraints separately. A database uniqueness constraint should be tested against the real test database backend; catching `IntegrityError` requires a transaction boundary so the test database can recover cleanly.

```python
@pytest.mark.django_db
def test_post_str_representation(post):
    assert str(post) == post.title
```

---

## 4. Wrong and Right

```python
# WRONG: test only that a response exists; it could be a 403, 404, or error page
response = client.get(reverse("post-list"))
assert response
```

```python
# RIGHT: assert the contract that matters
response = client.get(reverse("post-list"))
assert response.status_code == 200
assert "posts" in response.context
```

> [!warning]
> A test that only checks truthiness can pass while the user-facing behaviour is broken. Assert status, data, and access outcome explicitly.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Test every layer in one huge test | Keep unit, form, and request tests focused |
| Hard-coded URL paths | Use `reverse()` |
| Exact full validation messages | Assert error key/code or stable contract |
| Skip negative/access tests | Test anonymous and unauthorized behaviour |
| Use `objects.create()` expecting validation | Model `save()` does not call `full_clean()` by default |

---

## 6. Practice and Resources

- Test a model method, valid/invalid form, and anonymous view separately.
- Add tests for owner-only access and invalid form re-render.
- Django docs: [Testing tools](https://docs.djangoproject.com/en/5.2/topics/testing/tools/)
- Django docs: [Model instance validation](https://docs.djangoproject.com/en/5.2/ref/models/instances/#validating-objects)

---

## Summary

> [!success] Key takeaways
> - Test models, forms, and views at the layer where each behaviour belongs.
> - Cover both accepted and rejected inputs and permission paths.
> - Use URL reversing and meaningful assertions.
> - Database constraints need database-backed tests.
> - `save()` does not automatically call model `full_clean()`.
> - Next: Note 03 tests API serializers and endpoints with DRF's APIClient.
