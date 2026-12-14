> [!abstract] Goal
> Deliver email through Celery outside the request-response path, handle provider failures with bounded retries, and enqueue only after the database transaction commits.

---

## 1. Why Async Email

Email providers can be slow or unavailable. Sending inside a view increases response time and can fail after a database operation already succeeded. A Celery task moves delivery to a worker, where retries, timeouts, monitoring, and idempotency can be handled independently.

| Concern | Approach |
|---|---|
| Slow provider | Queue a Celery task |
| Database commit race | Enqueue via `transaction.on_commit()` |
| Temporary outage | Bounded retry with backoff |
| Duplicate message | Idempotency key or delivery record |

> [!note] Running example
> Send a post-published notification from `blog`. No schema changes for the simple version.

---

## 2. Core Mechanics

```python
# blog/tasks.py
from celery import shared_task
from django.core.mail import send_mail


@shared_task(bind=True, autoretry_for=(TemporaryMailError,), retry_backoff=True,
             retry_jitter=True, max_retries=4)
def send_post_notice(self, post_id, recipient):
    post = Post.objects.get(pk=post_id)
    send_mail(
        subject=f"New post: {post.title}",
        message=f"Read the post at {post.get_absolute_url()}",
        from_email=None,
        recipient_list=[recipient],
        fail_silently=False,
    )
```

```python
# blog/views.py
from django.db import transaction
from .tasks import send_post_notice


def publish_post(post, recipient):
    post.status = "published"
    post.save(update_fields=["status"])
    transaction.on_commit(lambda: send_post_notice.delay(post.pk, recipient))
```

Configure Django's email backend and credentials through deployment secrets. Be careful about passing recipient addresses into broker payloads and logs; minimize and protect personally identifiable information.

> [!important]
> Use `on_commit()` so a task cannot send a notice about a database change that later rolls back.

---

## 3. Template-Based Email

Use Django's template rendering for text and HTML variants; escape user-generated content. For important mail, provide a plain-text fallback, handle unsubscribe/preferences, and record delivery status without storing unnecessary sensitive content.

---

## 4. Wrong and Right

```python
# WRONG: synchronous email blocks the user request
send_mail(subject, body, from_email, [recipient])
```

```python
# RIGHT: enqueue after successful commit
transaction.on_commit(lambda: send_post_notice.delay(post.pk, recipient))
```

> [!warning]
> Queueing is not the same as delivery. Monitor task failures, provider bounces, and retry exhaustion; do not tell users email was delivered merely because it was enqueued.

---

## 5. Testing and Common Mistakes

Test task content and recipient with Django's locmem email backend; test queueing separately by mocking `.delay()` or using eager mode in unit tests. Use integration tests for actual broker/worker and staging provider delivery.

| Mistake | Fix |
|---|---|
| Email sent before transaction commit | Use `on_commit()` |
| No email timeout or provider policy | Configure provider client timeout and retries |
| Logging recipient/token content | Redact and minimize PII |
| Assuming enqueue means sent | Track delivery status and monitor provider outcomes |
| Duplicate retries send duplicate mail | Use provider idempotency key or unique delivery record |

---

## 6. Practice and Resources

- Queue a post notification and verify the view returns before the task completes.
- Simulate provider failure and test retry bounds.
- Django docs: [Sending email](https://docs.djangoproject.com/en/5.2/topics/email/)
- Celery docs: [Django integration](https://docs.celeryq.dev/en/stable/django/first-steps-with-django.html)

---

## Summary

> [!success] Key takeaways
> - Put slow email delivery in a background task.
> - Enqueue after transaction commit and pass minimal serializable data.
> - Retry temporary failures with limits and idempotency safeguards.
> - Distinguish queued from delivered and monitor provider outcomes.
> - Next: Note 09 uses SSE for one-way live updates.
