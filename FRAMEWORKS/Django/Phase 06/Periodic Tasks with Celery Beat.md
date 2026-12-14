> [!abstract] Goal
> Schedule recurring Celery tasks with Beat, choose a schedule storage approach, and avoid duplicate schedulers and overlapping periodic work.

---

## 1. What Beat Does

Celery Beat is a scheduler that publishes tasks on a schedule; Celery workers execute them. Beat is not itself a worker. Only one scheduler should own a given schedule unless coordination is explicitly designed, or duplicate task messages may be published.

| Component | Responsibility |
|---|---|
| Beat | Decides when to enqueue scheduled task |
| Broker | Delivers task message |
| Worker | Runs task |
| Schedule | Interval, crontab, or persisted database entry |

> [!note] Running example
> Schedule a daily cleanup task in `blog/tasks.py`. No model changes for static schedules.

---

## 2. Core Mechanics: Static Schedule

```python
# blog/tasks.py
from celery import shared_task


@shared_task
def expire_old_drafts():
    cutoff = timezone.now() - timedelta(days=90)
    Post.objects.filter(status="draft", updated_at__lt=cutoff).delete()
```

```python
# config/settings.py
from celery.schedules import crontab

CELERY_BEAT_SCHEDULE = {
    "expire-old-drafts-daily": {
        "task": "blog.tasks.expire_old_drafts",
        "schedule": crontab(hour=3, minute=0),
    },
}
```

Run exactly one Beat scheduler with `celery -A config beat -l INFO` plus one or more workers. For schedules managed by administrators, use a maintained database scheduler extension such as django-celery-beat, following its setup and migration instructions.

> [!important]
> Run one Beat instance per schedule domain. Multiple schedulers can enqueue the same periodic job multiple times.

---

## 3. Time Zones and Overlap

Enable timezone-aware scheduling and choose Django's `TIME_ZONE` / Celery timezone intentionally. A task that takes longer than its schedule interval can overlap; use a distributed lock or task-level idempotency if overlap is unsafe.

---

## 4. Wrong and Right

```text
WRONG: start Beat in every web worker process, creating many schedulers.
```

```text
RIGHT: run one managed Beat process and a separate worker pool; monitor both.
```

> [!warning]
> Schedule publication is not an execution guarantee. Broker outages, worker downtime, and duplicate delivery need monitoring and recovery policy.

---

## 5. Testing and Common Mistakes

Test the task's business behaviour directly; separately verify Beat schedule registration and deployment process configuration. In staging, confirm expected fire time and timezone.

| Mistake | Fix |
|---|---|
| Multiple Beat processes | Enforce singleton scheduler deployment |
| Naive/incorrect timezone | Set timezone-aware configuration and test schedule |
| Long task overlaps | Lock, make idempotent, or adjust cadence |
| No monitoring | Alert on missed schedule and queue backlog |

---

## 6. Practice and Resources

- Add a nightly cleanup schedule and verify it enqueues at the expected timezone.
- Simulate a long-running task and decide whether overlap is safe.
- Celery docs: [Periodic tasks](https://docs.celeryq.dev/en/stable/userguide/periodic-tasks.html)
- django-celery-beat: [Documentation](https://django-celery-beat.readthedocs.io/en/latest/)

---

## Summary

> [!success] Key takeaways
> - Beat schedules messages; workers execute them.
> - Run a single scheduler for a schedule set.
> - Configure timezone intentionally and plan for task overlap.
> - Monitor queue, scheduler, and task outcomes.
> - Next: Note 06 covers retries, failures, and idempotency.
