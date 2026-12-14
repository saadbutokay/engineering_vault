> [!abstract] Goal
> Create test data with explicit pytest fixtures or reusable factories, choosing factory_boy or model_bakery based on readability, relationships, and test intent.

---

## 1. Test Data Strategies

Fixtures provide named reusable setup; factories generate model instances with sensible defaults and relationships. `factory_boy` offers explicit declarative factories and sequences; `model_bakery` quickly fills model fields with generated data. Neither should obscure the scenario a test is asserting.

| Strategy | Strength | Trade-off |
|---|---|---|
| Inline object creation | Very explicit | Repetition |
| pytest fixture | Reuse setup and dependencies | Fixture indirection can hide setup |
| factory_boy | Rich, readable domain factories | More configuration |
| model_bakery | Fast generation with little setup | Defaults can make test data less explicit |

> [!note] Running example
> Build `User` and `Post` test data for `blog`. No schema changes.

---

## 2. Core Mechanics: factory_boy

```python
# blog/tests/factories.py
import factory
from django.contrib.auth import get_user_model
from blog.models import Post


class UserFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = get_user_model()

    username = factory.Sequence(lambda n: f"reader-{n}")


class PostFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Post

    title = factory.Sequence(lambda n: f"Post {n}")
    slug = factory.Sequence(lambda n: f"post-{n}")
    author = factory.SubFactory(UserFactory)
```

```python
post = PostFactory(status="published")
```

A fixture can wrap a factory when it names a meaningful scenario, such as `published_post` or `editor_user`.

> [!important]
> Factory defaults should satisfy model constraints but should not silently encode the behaviour under test. Override relevant values in the test for clarity.

---

## 3. model_bakery Example

```python
from model_bakery import baker

post = baker.make("blog.Post", status="published")
```

Use baker for quick setup when model fields are numerous. For complex relationships, business defaults, or readable domain scenarios, explicit factory classes often communicate intent better.

---

## 4. Wrong and Right

```python
# WRONG: one global mutable object shared and modified by several tests
SHARED_POST = Post.objects.create(title="Shared", slug="shared")
```

```python
# RIGHT: each test gets isolated data through a fixture/factory
@pytest.fixture
def published_post(db):
    return PostFactory(status="published")
```

> [!warning]
> Shared mutable data creates order-dependent tests. Factories should create fresh instances per test unless using immutable setup intentionally.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Factory creates invalid data | Encode valid defaults and test invalid data explicitly |
| Too much fixture indirection | Keep scenario setup visible in test |
| Sequence collisions | Use unique sequences for unique fields |
| Bakery hides important values | Set behavior-relevant fields explicitly |
| Reuse mutable DB objects across tests | Create fresh records per test |

---

## 6. Practice and Resources

- Create factories for user, post, and comment; use them for list and ownership tests.
- Write one scenario with factory_boy and one with model_bakery; compare readability.
- factory_boy: [Documentation](https://factoryboy.readthedocs.io/en/stable/)
- model_bakery: [Documentation](https://model-bakery.readthedocs.io/en/latest/)
- pytest: [Fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)

---

## Summary

> [!success] Key takeaways
> - Fixtures organize reusable setup; factories generate valid scenario data.
> - factory_boy offers explicit reusable domain factories; model_bakery is quick for complex models.
> - Keep test intent visible and data isolated.
> - Do not let factory defaults hide the values relevant to the assertion.
> - Next: Note 05 mocks external services without mocking your own business logic.
