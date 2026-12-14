> [!abstract] Goal
> Serve static assets efficiently in production using Django's staticfiles pipeline, WhiteNoise for suitable deployments, or object storage/CDN for larger workloads.

---

## 1. Static vs Media

Static files are application assets (CSS, JavaScript, logos); media files are user uploads. `collectstatic` gathers static files into `STATIC_ROOT`. WhiteNoise can serve compressed, cache-busted static assets directly from a Django deployment. A CDN or object storage is often appropriate for larger traffic, global distribution, or media files.

| Setting / tool | Role |
|---|---|
| `STATIC_URL` | Public URL prefix |
| `STATIC_ROOT` | Collected production static directory |
| `collectstatic` | Copies assets from apps and configured sources |
| WhiteNoise | Serves versioned static files from app deployment |
| CDN | Edge-caches static assets near users |

> [!note] Running example
> Configure production static delivery for `bookshelf`. No schema changes.

---

## 2. Core Mechanics: Collectstatic and WhiteNoise

```python
# config/settings/production.py
STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
```

Add WhiteNoise following its current installation guide, typically after Django's `SecurityMiddleware`, configure its storage backend for compressed manifest files, then run:

```bash
python manage.py collectstatic --noinput
```

Use the exact storage backend and setting syntax supported by the installed Django/WhiteNoise versions. Manifest storage rewrites asset references to content-hashed filenames, enabling long-lived cache headers.

> [!important]
> Do not use Django's development static file serving in production. `runserver` static serving is for development only.

---

## 3. CDN and Cache Headers

A CDN can serve hashed static assets with long TTLs because content changes produce new filenames. HTML should generally have shorter freshness rules so it references current asset names. Ensure deployment publishes collected assets before new HTML references them.

---

## 4. Wrong and Right

```text
WRONG: serve unversioned app CSS with a one-year immutable cache header; clients cannot see updates.
```

```text
RIGHT: use content-hashed filenames, cache them long-term, and deploy manifest/static assets consistently.
```

> [!warning]
> A mismatch between manifest and deployed assets can cause 404s after rollout. Deploy collected static assets atomically or keep old hashed files during transition.

---

## 5. Testing and Common Mistakes

Run `collectstatic` in CI/deploy, verify the manifest exists, test representative asset URLs, and inspect compression and cache headers. Test CSP and integrity policies if relevant.

| Mistake | Fix |
|---|---|
| Missing `STATIC_ROOT` | Configure collection target |
| Forgetting `collectstatic` | Include in build/deploy pipeline |
| Serving media as static | Use dedicated media storage and upload policy |
| Long cache for unhashed files | Use hashed assets or shorter TTL |
| WhiteNoise/CDN cache stale after release | Versioned filenames and coordinated deployment |

---

## 6. Practice and Resources

- Run collectstatic and inspect generated filenames and manifest.
- Compare response size and headers with compression enabled.
- Django docs: [Static files deployment](https://docs.djangoproject.com/en/5.2/howto/static-files/deployment/)
- WhiteNoise: [Documentation](https://whitenoise.readthedocs.io/en/stable/)
- Django docs: [Staticfiles](https://docs.djangoproject.com/en/5.2/ref/contrib/staticfiles/)

---

## Summary

> [!success] Key takeaways
> - Static assets and user media have different security and serving needs.
> - `collectstatic` gathers assets; use WhiteNoise or a CDN in production.
> - Content-hashed filenames enable safe long-lived caching.
> - Deploy assets and HTML consistently to avoid manifest 404s.
> - Verify asset responses and cache headers after deployment.
> - Next: Note 10 applies the phase tools in a measurable performance audit.
