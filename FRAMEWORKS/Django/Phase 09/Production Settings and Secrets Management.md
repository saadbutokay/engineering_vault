> [!abstract] Goal
> Configure Django for production with explicit settings, environment-specific values, protected secrets, and deployment checks without committing credentials or weakening security.

---

## 1. Production Configuration

Production settings differ from local settings in debug mode, hostnames, security headers, database credentials, email, storage, and logging. Settings should be deterministic and fail clearly when a required secret is missing. Environment variables provide configuration; a secrets manager is preferable for high-value or frequently rotated secrets.

| Value | Handling |
|---|---|
| `SECRET_KEY` | Secret; random, unique per environment, rotate if exposed |
| `DEBUG` | Always `False` in production |
| `ALLOWED_HOSTS` | Exact hostnames serving the app |
| Database credentials | Secret/environment or managed secret store |
| Provider tokens | Secret store; least privilege and rotation |
| Public configuration | Environment-specific non-secret values |

> [!note] Running example
> Use `config/settings/production.py` or equivalent for `bookshelf`. No schema changes.

---

## 2. Core Mechanics

```python
# config/settings/production.py
import os

DEBUG = False
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
ALLOWED_HOSTS = os.environ["DJANGO_ALLOWED_HOSTS"].split(",")

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "5432"),
    }
}
```

Use a validated settings package or split settings modules, but keep shared defaults clear. Avoid silently falling back to development values when production variables are absent.

> [!important]
> Never put real secrets in source control, Docker image layers, build logs, client-side JavaScript, or a public issue. If exposed, revoke and rotate them.

---

## 3. Environment and Deployment Checks

Run `python manage.py check --deploy` with the production settings module. Configure secure cookies, HTTPS redirect, HSTS, CSRF trusted origins, logging, email, and storage according to the actual proxy and host. Keep development-only packages out of production settings.

---

## 4. Wrong and Right

```python
# WRONG: production can fall back to insecure defaults
DEBUG = os.environ.get("DEBUG", "True") == "True"
SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "dev-key").
```

```python
# RIGHT: production explicitly disables debug and requires the secret
DEBUG = False
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
```

> [!warning]
> A missing environment variable should stop startup, not cause the app to run with a known development secret or debug mode.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Committed `.env` secrets | Ignore local env files and use managed secrets |
| `DEBUG=True` production | Set false and test error responses |
| Wildcard/incorrect hosts | List exact hostnames |
| One secret across environments | Separate secrets and rotate independently |
| Build-time secret baked into image | Inject at runtime from secret store |

---

## 6. Practice and Resources

- Create production settings requiring mandatory environment variables.
- Run `check --deploy` with that module in CI.
- Django docs: [Deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)
- Django docs: [Settings](https://docs.djangoproject.com/en/5.2/topics/settings/)
- OWASP: [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

## Summary

> [!success] Key takeaways
> - Production configuration must be explicit and fail closed.
> - Keep secrets out of code and image layers; inject them at runtime.
> - Set `DEBUG=False`, exact hosts, HTTPS, secure cookies, and real database credentials.
> - Run deployment checks using production settings.
> - Rotate any credential that has been exposed.
> - Next: Note 02 packages Django, PostgreSQL, Redis, and Celery with Docker Compose.
