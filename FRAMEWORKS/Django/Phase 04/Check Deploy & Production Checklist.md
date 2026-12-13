> [!abstract] Goal
> Run Django's production system checks, interpret their warnings, and use them as one part of a deliberate deployment review.

---

## 1. What Deployment Checks Do

`manage.py check --deploy` runs Django's deployment-specific checks against the settings module active in that command. It detects common risky settings, such as debug mode and missing security options. It cannot inspect infrastructure, code logic, secrets exposure, DNS, TLS termination, or every vulnerability.

| Command | Purpose |
|---|---|
| `python manage.py check` | General project checks |
| `python manage.py check --deploy` | Deployment-oriented checks |
| `python manage.py diffsettings` | Inspect settings differences (review output for secrets) |

> [!note] Running example
> Run from the `bookshelf` project with the production settings module selected. No schema changes.

---

## 2. Core Mechanics

```bash
DJANGO_SETTINGS_MODULE=config.settings.production python manage.py check --deploy
```

Or configure your deployment environment so the command naturally loads production settings. Read each warning and resolve it; do not suppress checks to make CI green.

```python
# Example production settings (adapt to actual proxy and hosting setup)
DEBUG = False
ALLOWED_HOSTS = ["example.com", "www.example.com"]
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 3600  # start cautiously; increase only after validation
```

> [!important]
> Do not blindly enable `SECURE_SSL_REDIRECT` or HSTS before confirming TLS and proxy configuration; a bad setup can lock out users or cause redirect loops.

---

## 3. Deployment Review Checklist

- `DEBUG=False`; correct `ALLOWED_HOSTS`; no secrets in repository.
- HTTPS works end-to-end; secure session and CSRF cookies enabled.
- HSTS rollout is deliberate and domain-wide implications understood.
- CSRF trusted origins are exact HTTPS origins, not broad wildcards.
- Database backups, least-privilege credentials, and migration plan exist.
- Static/media files use production serving/storage; uploads are not executable.
- Logging and error reporting redact sensitive data.
- Dependencies are patched; admin protected; rate limits configured.
- `check --deploy` runs in deployment CI against production settings.

---

## 4. Wrong and Right

```bash
# WRONG: run with development settings, then assume production is secure
python manage.py check --deploy
```

```bash
# RIGHT: explicitly select the production settings configuration
DJANGO_SETTINGS_MODULE=config.settings.production python manage.py check --deploy
```

> [!warning]
> Passing the checks does not certify the application. A broken access-control view can pass every system check. Pair static checks with tests, infrastructure review, and security testing.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Checks run against dev settings | Set production settings module in CI |
| Suppressing warnings without review | Resolve or document a justified exception |
| `DEBUG=True` in production | Set false and verify error pages do not expose tracebacks |
| Overly broad `ALLOWED_HOSTS` | List only intended hostnames |
| HSTS preload enabled too early | Roll out incrementally after HTTPS verification |

---

## 6. Practice and Resources

- Configure a separate production settings module and run `check --deploy`.
- Save the output, resolve each warning, and add the command to CI.
- Django docs: [Deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)
- Django docs: [System checks](https://docs.djangoproject.com/en/5.2/topics/checks/)

---

## Summary

> [!success] Key takeaways
> - `check --deploy` is a useful detector, not a full audit.
> - Run it against production settings in CI.
> - Configure hosts, HTTPS, cookies, CSRF origins, secrets, storage, and backups deliberately.
> - Test TLS/proxy behaviour before redirects or HSTS rollout.
> - Resolve warnings rather than hiding them.
> - Next: Note 10 explains HTTPS, HSTS, and secure-cookie settings.
