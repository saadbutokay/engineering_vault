> [!abstract] Goal
> Make Celery tasks recover from transient failures with bounded retries, distinguish retryable from permanent errors, and ensure duplicate executions do not duplicate side effects.

---

## 1. Reliable Task Design

A Celery task may fail, be retried, or be delivered more than once. Idempotency means repeating the operation has the same intended outcome as doing it once. Use bounded exponential backoff for transient failures, record durable outcomes, and make external side effects idempotent with provider idempotency keys where possible.

| Term | Meaning |
|---|---|
| Retry | Re-execute a task after a classified failure |
| Backoff | Increasing delay between retries |
| Idempotent | Repeated execution does not create repeated effects |
| Dead letter / failure queue | Place for tasks that cannot be completed automatically |

> [!note] Running example
> Retry a notification task in `blog/tasks.py`. No schema changes in the simple example.

---

## 2. Core Mechanics: Bounded Retry

```python
# blog/tasks.py
from celery import shared_task
from requests.exceptions import RequestException


@shared_task(bind=True, autoretry_for=(RequestException,), retry_backoff=True,
             retry_backoff_max=600, retry_jitter=True, max_retries=5)
def notify_subscriber(self, post_id, subscriber_id):
    post = Post.objects.get(pk=post_id)
    subscriber = Subscriber.objects.get(pk=subscriber_id)
    send_provider_email(
        to=subscriber.email,
        subject=post.title,
        idempotency_key=f"post-{post.pk}-subscriber-{subscriber.pk}",
    )
```

`autoretry_for` should include only transient errors. Do not retry validation errors or permanently invalid addresses. Use a stable idempotency key supported by the email provider; if unavailable, maintain delivery records with a unique constraint.

> [!important]
> A retry repeats the function from its beginning. Any side effect before the failure may happen again.

---

## 3. Error Handling Strategy

Classify failure as transient (network timeout, temporary provider outage), permanent (invalid input, deleted object), or unknown. Set connection and task timeouts, retry transient errors with jitter, cap attempts, log task ID and safe context, and alert on exhausted retries.

---

## 4. Wrong and Right

```python
# WRONG: retry every exception forever, including permanent failures
@shared_task(bind=True, max_retries=None)
def unsafe_task(self, payload):
    process(payload)
```

```python
# RIGHT: retry classified transient errors with bounds and backoff
@shared_task(autoretry_for=(TemporaryServiceError,), retry_backoff=True,
             retry_jitter=True, max_retries=5)
def robust_task(payload):
    process_idempotently(payload)
```

> [!warning]
> Unbounded retries can overload a failing service and grow the queue indefinitely. Use bounded retries, backoff, jitter, and operational alerts.

---

## 5. Testing and Common Mistakes

Test success, transient failure then success, permanent failure without retry, duplicate delivery, and exhausted retry handling. Mock external providers and assert idempotency keys or unique delivery records.

| Mistake | Fix |
|---|---|
| Side effect before retry point | Make side effect idempotent or record completion |
| Retry every exception | Retry only transient failures |
| No maximum retries | Bound attempts and alert |
| No timeout on external call | Configure connection/read timeouts |
| Logging secrets in task args | Log task ID and redacted context only |

---

## 6. Practice and Resources

- Simulate a transient provider error and assert bounded retries.
- Deliver the same task twice and prove only one business outcome occurs.
- Celery docs: [Task retries](https://docs.celeryq.dev/en/stable/userguide/tasks.html#retrying)
- Celery docs: [Task delivery and reliability](https://docs.celeryq.dev/en/stable/userguide/tasks.html)

---

## Summary

> [!success] Key takeaways
> - Expect failures and duplicate execution; exactly-once effects are not a default guarantee.
> - Retry only transient errors with backoff, jitter, timeouts, and a maximum.
> - Design tasks idempotently and protect external side effects with idempotency keys.
> - Monitor exhausted retries and queue growth.
> - Test duplicates and failure paths, not only the happy path.
> - Next: Note 07 uses Channels for bidirectional WebSockets.
