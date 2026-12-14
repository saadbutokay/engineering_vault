> [!abstract] Goal
> Test Celery task business logic, retry behaviour, and queue integration at the correct level without mistaking eager execution for a real worker test.

---

## 1. Test Levels for Celery

A task function can be tested directly for business behaviour. Celery's eager mode runs tasks synchronously and is useful for some tests, but it does not exercise broker delivery, worker processes, acknowledgements, or production serialization. Use a separate integration environment for those behaviours.

| Test level | Verifies |
|---|---|
| Direct task call | Business logic and database effects |
| Eager mode | Task wrapper behaviour in process |
| Mock `.delay()` | View enqueues expected task |
| Broker/worker integration | Serialization, routing, worker execution, retry delivery |

> [!note] Running example
> Test `notify_post_published` in `blog/tasks.py`. No schema changes.

---

## 2. Core Mechanics: Direct Task Test

```python
# blog/tests/test_tasks.py
import pytest
from blog.tasks import notify_post_published


@pytest.mark.django_db
def test_notification_task_marks_post_notified(post, mocker):
    send = mocker.patch("blog.tasks.send_notification")
    notify_post_published.run(post.pk)
    send.assert_called_once()
```

For bound tasks, call `.run()` or the task object in a way that matches the behaviour under test. Mock external boundaries; keep the database and task logic real.

> [!important]
> Eager mode is not proof that Redis/RabbitMQ, worker startup, serialization, or retry configuration works in deployment.

---

## 3. Test Enqueueing

```python
from unittest.mock import patch

@patch("blog.views.notify_post_published.delay")
def test_publish_enqueues_after_commit(delay, client, post):
    # Use a transaction-aware test when asserting on_commit callbacks.
    ...
```

When testing `transaction.on_commit()`, use `captureOnCommitCallbacks()` in Django `TestCase` or a pytest-django transactional strategy appropriate to the behaviour. Verify the task receives IDs and safe primitive arguments.

---

## 4. Wrong and Right

```python
# WRONG: enable eager mode globally and assume real worker behaviour is tested
CELERY_TASK_ALWAYS_EAGER = True
```

```python
# RIGHT: use eager/direct tests for task logic and a separate broker-worker integration test
```

> [!warning]
> A task can pass eagerly but fail in production because an argument is not JSON serializable, a queue is misrouted, or the worker lacks an installed app.

---

## 5. Retries and Common Mistakes

Test the retry policy by injecting a known transient exception and asserting retry count/backoff configuration or task retry behaviour. Avoid sleeps and actual retries in unit tests. Test idempotency by invoking the task twice and checking one business outcome.

| Mistake | Fix |
|---|---|
| Only test `.delay()` returns | Test task effects and worker integration |
| Eager mode treated as full integration | Add Redis/RabbitMQ worker test |
| Real retry waits in unit suite | Mock transient error/retry boundary |
| Duplicate delivery ignored | Invoke twice and assert idempotent outcome |
| `on_commit` callback never exercised | Capture callbacks or use transaction-aware test |

---

## 6. Practice and Resources

- Unit-test task logic directly with external services mocked.
- Test view-to-task enqueue and transaction commit behaviour.
- Run one integration test using actual broker and worker in CI/staging.
- Celery docs: [Testing](https://docs.celeryq.dev/en/stable/userguide/testing.html)
- Django docs: [Capturing transaction callbacks](https://docs.djangoproject.com/en/5.2/topics/testing/tools/#django.test.TestCase.captureOnCommitCallbacks)

---

## Summary

> [!success] Key takeaways
> - Test task logic, enqueueing, and broker-worker integration separately.
> - Eager mode does not emulate a production worker and broker.
> - Use transaction-aware tests for `on_commit()` callbacks.
> - Test retry and duplicate-delivery behaviour without sleeping.
> - Keep task arguments serializable and idempotent.
> - Next: Note 07 distinguishes integration tests from unit tests.
