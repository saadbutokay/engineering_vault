> [!abstract] Goal
> Test how Django components work together across database, middleware, authentication, email, queue, and external service boundaries, keeping integration tests focused and repeatable.

---

## 1. What Integration Tests Cover

Integration tests exercise multiple real components at once: URL routing, middleware, ORM, templates, authentication, or a real broker. They catch wiring problems that unit tests with mocks cannot. They are slower and more operationally sensitive, so keep them purposeful and use isolated test resources.

| Test class | Example |
|---|---|
| Django integration | Login, post form, database row, redirect |
| API integration | Auth header, permissions, serializer, database |
| Service integration | Test broker/worker or payment sandbox |
| End-to-end | Browser journey across deployed stack |

> [!note] Running example
> Test blog publish flow across HTTP view, database, and queued task. No schema changes.

---

## 2. Core Mechanics: End-to-End Request Through Test Client

```python
import pytest
from django.urls import reverse


@pytest.mark.django_db
def test_author_creates_post_and_is_redirected(client, author):
    client.force_login(author)
    response = client.post(
        reverse("post-create"),
        {"title": "Integration", "slug": "integration", "body": "Body", "status": "draft"},
        follow=True,
    )
    assert response.status_code == 200
    assert Post.objects.filter(author=author, slug="integration").exists()
    assert list(response.redirect_chain)
```

Use the Django test client for HTTP integration without a real network server. Add separate real-service tests for Redis, Celery workers, and provider sandboxes when those components' behaviour is in scope.

> [!important]
> Integration test databases and external services must be isolated from developer and production data.

---

## 3. Database and Transaction Behaviour

Use ordinary DB test markers for most integration tests. Use transactional tests when testing transaction commits, callbacks, locks, or behaviour that requires real commits. Do not run concurrent test suites against the same mutable external database or Redis namespace without isolation.

---

## 4. Wrong and Right

```text
WRONG: integration test sends real payment, email, or production webhook as part of normal CI.
```

```text
RIGHT: use isolated test databases and sandbox/test provider environments with dedicated credentials.
```

> [!warning]
> Misconfigured integration tests can charge real cards, send real customer emails, or mutate production records. Use explicit test credentials and fail closed when they are missing.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Integration tests too broad and slow | Keep scenario focused and split layers |
| Shared external test resources | Isolate database/schema/cache/queue per run |
| Non-deterministic timing sleeps | Poll with bounded condition or use synchronous test hook |
| Real production credentials | Use sandbox secrets and guard environment |
| Skip service health checks | Fail early with clear dependency diagnostics |

---

## 6. Practice and Resources

- Test a complete create/list path with authentication and database.
- Add one broker-worker integration job using isolated Redis.
- Django docs: [Testing tools](https://docs.djangoproject.com/en/5.2/topics/testing/tools/)
- pytest-django: [Database testing](https://pytest-django.readthedocs.io/en/latest/database.html)

---

## Summary

> [!success] Key takeaways
> - Integration tests catch wiring issues across real Django components.
> - Use real service dependencies only when the test aims to validate them.
> - Isolate databases, queues, credentials, and provider accounts.
> - Use transactional tests for actual commit/locking behaviour.
> - Avoid flaky timing and production side effects.
> - Next: Note 08 uses coverage to find untested code.
