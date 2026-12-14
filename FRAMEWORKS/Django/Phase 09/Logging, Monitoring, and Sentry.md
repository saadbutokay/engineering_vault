> [!abstract] Goal
> Instrument Django with structured logs, service metrics, health checks, and error reporting while protecting user data and avoiding alert noise.


---

## 1. Observability Signals

Logs explain discrete events; metrics show trends and saturation; traces connect work across services; error monitoring groups exceptions. A production system needs all of them in proportion to its risk and scale. Correlate requests with a request ID while excluding credentials and sensitive payloads.

| Signal | Answers |
|---|---|
| Structured logs | What happened and with what context? |
| Metrics | How often, how slow, and how saturated? |
| Traces | Where did time go across components? |
| Sentry/error tracking | Which exceptions recur and affect users? |
| Health checks | Is the service ready/lively? |

> [!note] Running example
> Configure Python logging and Sentry for `bookshelf`. No schema changes.

---

## 2. Core Mechanics: Structured Logging

```python
# config/settings/production.py
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {"console": {"class": "logging.StreamHandler"}},
    "root": {"handlers": ["console"], "level": "INFO"},
}
```

```python
# blog/services.py
import logging
logger = logging.getLogger(__name__)


def publish_post(post):
    logger.info("post_published", extra={"post_id": post.pk})
```

Use a JSON formatter/collector in production if supported by your platform. Configure retention, access control, and redaction. Do not log passwords, authorization headers, session IDs, reset tokens, or payment data.

> [!important]
> Error reports can include request data and local variables. Configure Sentry scrubbing and sampling before collecting production events.

---

## 3. Sentry and Monitoring

Initialize the SDK using DSN from a secret/environment, release identifier, and environment label. Capture exceptions and performance traces selectively; avoid high sampling costs. Add alerts for error-rate spikes, latency, queue backlog, DB saturation, disk, and failed scheduled tasks.

---

## 4. Wrong and Right

```python
# WRONG: log entire request headers/body and exception, including credentials
logger.exception("failed request %s", request.headers)
```

```python
# RIGHT: log a safe event and stable identifiers only
logger.exception("payment_provider_failed", extra={"order_id": order.pk, "request_id": request_id})
```

> [!warning]
> Logs are long-lived and widely searched; treat them as sensitive data stores with strict access and retention rules.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Logs only on local disk | Send stdout/stderr to centralized collection |
| No correlation ID | Add request/task IDs to logs |
| Log secrets or PII | Redact and minimize |
| Alert on every exception | Group, sample, and define actionable alerts |
| No queue/database metrics | Monitor dependencies and backlog |

---

## 6. Practice and Resources

- Add structured logs for request failures and task IDs.
- Configure Sentry in staging and verify secret scrubbing.
- Python docs: [Logging](https://docs.python.org/3/library/logging.html)
- Sentry: [Django integration](https://docs.sentry.io/platforms/python/integrations/django/)
- Django docs: [Logging](https://docs.djangoproject.com/en/5.2/topics/logging/)

---

## Summary

> [!success] Key takeaways
> - Combine logs, metrics, traces, error reports, and health checks.
> - Use structured events and request/task correlation IDs.
> - Redact credentials and minimize personal data in all telemetry.
> - Alert on user impact and dependency saturation, not every raw event.
> - Test collection and scrubbing in staging.
> - Next: Note 09 plans database backups and production migrations.
