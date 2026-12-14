> [!abstract] Goal
> Separate application static assets from user uploads and choose WhiteNoise, object storage, and/or a CDN for production delivery with safe cache and access policies.

---

## 1. Static vs Media

Static files ship with the app (CSS, JavaScript, images) and are collected by `collectstatic`. Media files are uploaded by users and need storage lifecycle, access controls, size/type validation, and backup policy. They should not be treated as static assets or stored only inside an ephemeral container filesystem.

| Data | Typical production approach |
|---|---|
| Static assets | WhiteNoise or object storage + CDN |
| User media | S3-compatible object storage or persistent volume for small deployment |
| Private uploads | Authenticated download endpoint or signed URLs |

> [!note] Running example
> Configure `bookshelf` static and media settings. No schema changes.

---

## 2. Core Mechanics: Static and Media Settings

```python
# config/settings/production.py
STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
MEDIA_URL = "https://media.example.com/"
```

Run `python manage.py collectstatic --noinput` during build/deploy. For object storage, configure a maintained storage backend and credentials using environment/secrets, then define public/private access and CDN behaviour. Do not assume all uploads should be public.

> [!important]
> Never store user uploads only inside a replaceable web container. Container replacement can permanently lose files.

---

## 3. WhiteNoise vs Object Storage/CDN

WhiteNoise is simple for serving versioned static assets from the application deployment. Object storage/CDN separates asset traffic from app workers and is appropriate for scale/global delivery. Media requires more careful access and content policies than static CSS/JS.

---

## 4. Wrong and Right

```python
# WRONG: media uploaded into an ephemeral container path and served as if it were static
MEDIA_ROOT = BASE_DIR / "media"
```

```python
# RIGHT: persist uploads in a durable storage backend and configure access explicitly
# Use an object-storage backend or durable volume with backup and access policy.
```

> [!warning]
> Publicly serving arbitrary user uploads can expose private data or enable active content risks. Validate, restrict, and serve from an isolated domain or controlled download path where needed.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Forget `collectstatic` | Add to release pipeline |
| Treat uploads as static assets | Configure durable media storage separately |
| Public bucket by default | Define access policy and signed URLs for private content |
| No upload validation | Check size/content and isolate execution context |
| Cache hashed static files too briefly | Use fingerprinted names and long cache headers |

---

## 6. Practice and Resources

- Deploy static files with WhiteNoise or a CDN and inspect hashed URLs.
- Upload a file, replace the web container, and verify the file remains available.
- Django docs: [Static files deployment](https://docs.djangoproject.com/en/5.2/howto/static-files/deployment/)
- Django docs: [File storage](https://docs.djangoproject.com/en/5.2/topics/files/)
- Django docs: [Storage API](https://docs.djangoproject.com/en/5.2/ref/files/storage/)

---

## Summary

> [!success] Key takeaways
> - Static assets and user uploads have different lifecycles and access needs.
> - Run `collectstatic` and serve hashed assets through WhiteNoise or CDN.
> - Store media durably outside replaceable containers.
> - Decide public vs private upload access explicitly.
> - Test persistence across deploys and enforce upload security.
> - Next: Note 06 automates tests and deploys with GitHub Actions.
