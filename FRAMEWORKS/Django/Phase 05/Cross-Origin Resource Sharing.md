> [!abstract] Goal
> Configure CORS with django-cors-headers for trusted browser frontends, distinguish it from authentication and CSRF, and avoid permissive wildcard policies with credentials.

---

## 1. What CORS Is

Browsers enforce the same-origin policy. CORS is a browser mechanism by which a server declares which origins may read cross-origin responses. It does not authenticate callers, block non-browser clients, or replace CSRF protection. Origins include scheme, host, and port.

| Term | Meaning |
|---|---|
| Origin | Scheme + hostname + port, e.g. `https://app.example.com` |
| Preflight | Browser `OPTIONS` request checking allowed method/headers |
| CORS allowlist | Origins permitted to read responses in browsers |
| Credentials | Cookies or HTTP auth included cross-origin |

> [!note] Running example
> Permit a separately hosted frontend to call the `bookshelf` API. No schema changes.

---

## 2. Core Mechanics: django-cors-headers

Install the supported package, then configure middleware high enough to add headers to responses:

```python
# config/settings.py
INSTALLED_APPS += ["corsheaders"]
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    # ... other middleware
]

CORS_ALLOWED_ORIGINS = [
    "https://app.example.com",
]
```

Add only the exact origins that need access. If browser cookies are required, configure credentials deliberately and use a specific allowlist; browsers do not allow wildcard origin with credentialed requests.

> [!important]
> CORS is not access control for the API itself. Every endpoint still needs authentication and permission checks.

---

## 3. CORS vs CSRF

CORS controls whether browser JavaScript can read a cross-origin response. CSRF protects cookie-authenticated state-changing requests from being triggered by another site. A frontend using cookies may need both allowed origins and trusted CSRF origins, plus CSRF tokens.

---

## 4. Wrong and Right

```python
# WRONG: allow every origin and credentials without a defined trust boundary
CORS_ALLOW_ALL_ORIGINS = True
CORS_ALLOW_CREDENTIALS = True
```

```python
# RIGHT: explicitly allow the known frontend origin
CORS_ALLOWED_ORIGINS = ["https://app.example.com"]
CORS_ALLOW_CREDENTIALS = True  # only when cookie-based credentials are intentionally required
```

> [!warning]
> A permissive CORS policy can expose authenticated responses to untrusted websites. CORS does not stop direct requests, so it is not a substitute for permissions.

---

## 5. Testing and Common Mistakes

Test preflight `OPTIONS` and actual requests from allowed and disallowed origins in a browser-like integration setup. Verify response headers and cookie/CSRF behaviour.

| Mistake | Fix |
|---|---|
| Using CORS to protect endpoint data | Add API authentication and permissions |
| Wildcard origins with credentials | Exact origin allowlist |
| Origin missing scheme or port mismatch | Match full origin exactly |
| Forgetting CSRF for cookie auth | Configure CSRF trusted origins and tokens too |
| Misordered middleware | Place `CorsMiddleware` near the top as package docs specify |

---

## 6. Practice and Resources

- Allow local frontend origin only in development and production origin in deployment settings.
- Test preflight and reject an untrusted origin.
- django-cors-headers: [Documentation](https://github.com/adamchainz/django-cors-headers)
- MDN: [CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- Django docs: [CSRF trusted origins](https://docs.djangoproject.com/en/5.2/ref/settings/#csrf-trusted-origins)

---

## Summary

> [!success] Key takeaways
> - CORS is a browser response-reading policy, not authentication.
> - Use a precise origin allowlist and handle credentials intentionally.
> - Cookie-based cross-origin apps also need CSRF protections.
> - Test preflight and actual browser requests.
> - Next: Note 11 standardizes API error responses and custom exceptions.
