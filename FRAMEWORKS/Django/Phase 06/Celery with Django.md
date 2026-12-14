> [!abstract] Goal
> Configure Celery with Django and a message broker, define a task, enqueue it from application code, and run a worker independently of web requests.

---

## 1. What Celery Does

Celery is a distributed task queue. Django publishes messages to a broker such as Redis or RabbitMQ; workers consume and execute tasks outside the web process. The web request can return quickly while work continues. A broker is not the same as a result backend, and durable delivery/acknowledgement semantics depend on configuration.

| Component | Role |
|---|---|
| Producer | Django code calling `task.delay()` / `apply_async()` |
| Broker | Holds queued messages (Redis or RabbitMQ) |
| Worker | Executes tasks |
| Result backend | Optional storage for task results/state |

> [!note] Running example
> Add Celery to `bookshelf` and send a post notification. No schema changes for the basic example.

---

## 2. Core Mechanics: Celery App and Task

Install Celery and the chosen Redis client or RabbitMQ dependencies. Configure broker URL through environment settings.

```python
# config/celery.py
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
app = Celery("config")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

```python
# config/__init__.py
from .celery import app as celery_app

__all__ = ("celery_app",)
```

```python
# config/settings.py
import os
CELERY_BROKER_URL = os.environ.get("CELERY_BROKER_URL", "redis://127.0.0.1:6379/0")
CELERY_TASK_SERIALIZER = "json"
CELERY_ACCEPT_CONTENT = ["json"]
CELERY_RESULT_SERIALIZER = "json"
```

```python
# blog/tasks.py
from celery import shared_task


@shared_task
def notify_post_published(post_id):
    # Load current data by ID; do not serialize a model instance into the queue.
    post = Post.objects.get(pk=post_id)
    send_notification(post)
```

Enqueue with `notify_post_published.delay(post.pk)`. Run a worker with `celery -A config worker -l INFO` and start the broker separately.

> [!important]
> Pass stable, serializable identifiers to tasks, not request objects, model instances, or secrets.

---

## 3. Enqueue After Database Commit

If a task depends on a row created in the current transaction, enqueue it with `transaction.on_commit()` so the worker cannot race ahead of the commit.

```python
from django.db import transaction

transaction.on_commit(lambda: notify_post_published.delay(post.pk))
```

---

## 4. Wrong and Right

```python
# WRONG: send email inline in the request; slow provider blocks response
send_email_to_all_subscribers(post)
```

```python
# RIGHT: enqueue durable work after commit
transaction.on_commit(lambda: notify_post_published.delay(post.pk))
```

> [!warning]
> A task queue does not guarantee exactly-once execution. Messages can be delivered more than once; task logic should tolerate duplicates (Note 06).

---

## 5. Testing and Common Mistakes

In unit tests, use Celery eager mode only when testing task logic synchronously; it does not prove broker/worker integration. Use integration tests or a staging environment to verify the actual broker and worker.

| Mistake | Fix |
|---|---|
| Worker not running | Start and monitor a worker process |
| Wrong app autodiscovery | Ensure `config/__init__.py` exports Celery app and app is installed |
| Enqueue before transaction commit | Use `transaction.on_commit()` |
| Passing model object | Pass primary key and reload in task |
| Untrusted pickle payloads | Prefer JSON and trusted broker access |

---

## 6. Practice and Resources

- Send one email task through Redis and observe worker logs.
- Stop the worker, enqueue a task, then restart and observe broker behaviour.
- Celery docs: [First steps with Django](https://docs.celeryq.dev/en/stable/django/first-steps-with-django.html)
- Celery docs: [Tasks](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- Redis: [Documentation](https://redis.io/docs/latest/)

---

## Summary

> [!success] Key takeaways
> - Celery separates web requests from background execution using a broker and workers.
> - Send serializable identifiers and reload current model data inside tasks.
> - Use `transaction.on_commit()` when tasks rely on uncommitted rows.
> - Assume tasks may run more than once; design idempotently.
> - Eager tests are not broker/worker integration tests.
> - Next: Note 05 schedules periodic work with Celery Beat.
