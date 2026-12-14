> [!abstract] Goal
> Containerize a Django application and define a local multi-service stack with Docker Compose, separating web, PostgreSQL, Redis, and Celery while keeping secrets and persistent data outside disposable containers.

---

## 1. Containers and Compose

A container packages an application process and its dependencies into a repeatable image. Docker Compose describes multiple services, networks, volumes, and configuration for local development or a small deployment. Containers are not virtual machines, and containerization does not automatically make an app secure or production-ready.

| Component | Role |
|---|---|
| Image | Immutable build artifact |
| Container | Running instance of an image |
| Compose service | Managed process such as `web`, `db`, `redis`, `worker` |
| Volume | Persistent data outside container lifecycle |

> [!note] Running example
> Create a local Compose stack for `bookshelf`. Production deployment requires additional security, monitoring, backup, and orchestration decisions.

---

## 2. Core Mechanics: Dockerfile and Compose

```dockerfile
# Dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --create-home appuser && chown -R appuser:appuser /app
USER appuser
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
```

```yaml
# compose.yaml (development-oriented example)
services:
  web:
    build: .
    command: python manage.py runserver 0.0.0.0:8000
    ports: ["8000:8000"]
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: bookshelf
      POSTGRES_USER: bookshelf
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes: ["postgres_data:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookshelf -d bookshelf"]
      interval: 5s
      timeout: 5s
      retries: 5
  redis:
    image: redis:7
  worker:
    build: .
    command: celery -A config worker -l INFO
    env_file: .env
    depends_on: [db, redis]
volumes:
  postgres_data:
```

This illustrates service relationships, not hardened production configuration. Add a Celery broker URL, networking policy, resource limits, health checks, and appropriate secret injection for the environment.

> [!important]
> Use named volumes for local database persistence. Container filesystem data is otherwise disposable when the container is removed.

---

## 3. Build Hygiene

Use `.dockerignore` for `.git`, virtual environments, caches, `.env`, and local databases. Pin base image versions, scan dependencies/images, rebuild regularly, and use multi-stage builds where useful. Do not copy secrets into the image with `COPY . .`—exclude them first.

---

## 4. Wrong and Right

```dockerfile
# WRONG: run as root and bake secret into image
ENV DJANGO_SECRET_KEY="real-secret"
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

```dockerfile
# RIGHT: non-root runtime; inject configuration at runtime; use production server
USER appuser
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
```

> [!warning]
> Never use Django's development `runserver` for production traffic. Compose `depends_on` alone may not guarantee readiness; use health checks and application retries.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| No persistent DB volume | Add named volume and backup plan |
| Secrets copied into image | `.dockerignore` and runtime secrets |
| Running as root | Use non-root user |
| Unpinned base image | Pin and update intentionally |
| `depends_on` mistaken for readiness | Health checks and retry logic |
| Single dev Compose used unchanged in production | Separate and harden production deployment |

---

## 6. Practice and Resources

- Build the web, DB, Redis, and worker services; verify container-to-container DNS names.
- Delete/recreate the DB container and confirm named volume data persists.
- Docker: [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- Docker: [Compose documentation](https://docs.docker.com/compose/)
- Docker: [Build best practices](https://docs.docker.com/build/building/best-practices/)

---

## Summary

> [!success] Key takeaways
> - Images package software; Compose wires processes, networks, and volumes.
> - Use persistent volumes for local state and runtime secret injection.
> - Run as non-root and use production servers, not `runserver`.
> - Health checks, retries, security scans, and backups still matter.
> - A development Compose file is not automatically production-ready.
> - Next: Note 03 selects Gunicorn or Uvicorn for serving Django.
