> [!abstract] Goal
> Store uploaded media in a backend independent of Django model code, configure cloud storage securely with django-storages, and distinguish public assets from private user files.

---

## 1. Storage Abstraction

Django's storage API lets `FileField` use local filesystem or remote object storage. `django-storages` provides integrations for cloud providers such as S3-compatible services. Model code can remain storage-agnostic, but URL generation, permissions, CDN, lifecycle, and deletion behaviour vary by backend and configuration.

| Concern | Decision |
|---|---|
| Storage backend | Local, S3-compatible, or other provider |
| Access | Public, private, or signed URLs |
| Naming | Randomized/unique names and organization |
| Lifecycle | Retention, deletion, backup, legal requirements |
| Credentials | Instance role/workload identity or secret manager |

> [!note] Running example
> Configure task attachments in production with an S3-compatible backend. No schema change if a `FileField` already exists.

---

## 2. Core Mechanics: Configure Storage

Install a compatible `django-storages` extra and follow current backend documentation. Configuration style depends on Django and package versions; current Django supports `STORAGES` for named storage backends.

```python
# config/settings/production.py (configuration shape; check current provider backend docs)
STORAGES = {
    "default": {
        "BACKEND": "storages.backends.s3.S3Storage",
        "OPTIONS": {
            "bucket_name": os.environ["MEDIA_BUCKET"],
            "region_name": os.environ.get("AWS_REGION"),
            "default_acl": None,
            "querystring_auth": True,
        },
    },
    "staticfiles": {
        "BACKEND": "django.contrib.staticfiles.storage.ManifestStaticFilesStorage",
    },
}
```

Use workload identity/role credentials where possible. Set bucket policy, CORS, encryption, lifecycle, and signed URL expiry deliberately. Static storage may instead use WhiteNoise/CDN; do not assume the media backend should serve static files too.

> [!important]
> Never commit cloud access keys or make a private media bucket public merely to fix broken links.

---

## 3. Public and Private Files

Public images can use CDN URLs and long cache lifetimes. Private files should require authorization and use short-lived signed URLs or an authenticated application download endpoint. Validate uploaded content, size, and file names; avoid executing uploaded content from the application origin.

---

## 4. Wrong and Right

```python
# WRONG: expose every upload publicly to avoid configuring access
DEFAULT_FILE_STORAGE = "public_bucket_everything"
```

```python
# RIGHT: choose public/private policy per data class and authorize downloads
# Use private object storage plus short-lived signed URLs for sensitive documents.
```

> [!warning]
> A storage URL is not an authorization check by itself. Long-lived public URLs can leak private files through logs, links, or referrers.

---

## 5. Testing and Common Mistakes

Use a temporary/local storage backend for unit tests, and integration-test upload, URL, permissions, and deletion behaviour in a sandbox bucket. Verify storage migrations and provider behaviour before deploying.

| Mistake | Fix |
|---|---|
| Public bucket for private uploads | Private policy and signed URLs |
| Hard-coded credentials | Role identity or secret manager |
| Configuration from old django-storages tutorial | Follow installed version docs |
| No lifecycle/deletion policy | Define retention and cleanup behaviour |
| Trust file extension only | Validate content and size |

---

## 6. Practice and Resources

- Configure private media bucket in staging and test signed URL expiry.
- Replace local storage in tests with a temporary storage backend.
- Django docs: [File storage API](https://docs.djangoproject.com/en/5.2/ref/files/storage/)
- django-storages: [Documentation](https://django-storages.readthedocs.io/en/latest/)
- AWS: [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)

---

## Summary

> [!success] Key takeaways
> - Django storage backends separate file handling from model logic.
> - django-storages configuration varies by version and provider; follow current docs.
> - Public and private uploads need different access and cache policies.
> - Prefer workload identity/secret management over static keys.
> - Test permissions, URLs, expiry, and deletion in a sandbox.
> - Next: Note 09 localizes Django applications for language and region.
