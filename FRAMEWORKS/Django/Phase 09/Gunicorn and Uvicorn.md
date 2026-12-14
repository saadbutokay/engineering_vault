> [!abstract] Goal
> Choose and configure a production application server for Django, distinguishing Gunicorn's WSGI role from Uvicorn's ASGI role and sizing workers based on measured workload.

---

## 1. Application Servers

An application server runs Django and accepts requests from a reverse proxy or platform router. Gunicorn is commonly used for WSGI and can also manage Uvicorn workers for ASGI deployments. Uvicorn is an ASGI server. The correct choice depends on whether the app needs async request handling or WebSockets and on the platform's process model.

| Server mode | Interface | Typical use |
|---|---|---|
| Gunicorn sync worker | WSGI | Conventional Django app |
| Uvicorn | ASGI | Async endpoints and ASGI app |
| Gunicorn with Uvicorn worker | ASGI process management | ASGI deployment where supported |

> [!note] Running example
> Serve `config.wsgi:application` or `config.asgi:application` from container port 8000. No schema changes.

---

## 2. Core Mechanics

WSGI command:

```bash
gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 3 --access-logfile - --error-logfile -
```

ASGI command:

```bash
uvicorn config.asgi:application --host 0.0.0.0 --port 8000 --workers 2
```

Worker counts are examples only. Size using memory, CPU, connection limits, queueing, and load-test results. Keep logs on stdout/stderr so the platform can collect them.

> [!important]
> Bind to the container's externally reachable interface (`0.0.0.0`), not loopback-only, when a proxy/platform must connect from another container or host.

---

## 3. Health and Process Management

Use process managers or platform supervisors to restart failed processes and manage graceful shutdown. Expose health/readiness endpoints that distinguish app readiness from basic process liveness. Ensure deployment gives workers time to finish or stop cleanly.

---

## 4. Wrong and Right

```bash
# WRONG: development server and loopback bind in production container
python manage.py runserver 127.0.0.1:8000
```

```bash
# RIGHT: production server bound for proxy access
 gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

> [!warning]
> An overly high worker count can exhaust memory and database connections; an overly low count can queue requests. Measure and tune rather than copying a formula blindly.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| WSGI deployed for WebSockets | Use ASGI server and Channels routing |
| Bind to `127.0.0.1` in container | Bind to `0.0.0.0` |
| No graceful shutdown settings | Configure platform/server timeouts and lifecycle |
| Workers exceed DB capacity | Include all web/Celery workers in connection model |
| No stdout logging | Send structured logs to stdout/stderr |

---

## 6. Practice and Resources

- Run local Gunicorn and Uvicorn against WSGI/ASGI entry points.
- Load-test and tune worker count while monitoring memory and DB connections.
- Gunicorn: [Documentation](https://docs.gunicorn.org/en/stable/)
- Uvicorn: [Deployment](https://www.uvicorn.org/deployment/)
- Django docs: [WSGI deployment](https://docs.djangoproject.com/en/5.2/howto/deployment/wsgi/)
- Django docs: [ASGI deployment](https://docs.djangoproject.com/en/5.2/howto/deployment/asgi/)

---

## Summary

> [!success] Key takeaways
> - Gunicorn commonly serves WSGI; Uvicorn serves ASGI.
> - Use ASGI when async/Channels requirements justify it.
> - Bind to `0.0.0.0` within containers and send logs to stdout.
> - Worker sizing affects memory, throughput, and DB connection limits.
> - Verify health checks and graceful shutdown in deployment.
> - Next: Note 04 adds Nginx as the reverse proxy and TLS edge.
