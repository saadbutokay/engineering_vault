> [!abstract] Goal
> Configure Django and its proxy environment to use HTTPS, protect cookies, and roll out HSTS safely without causing redirect loops or locking out a domain.

---

## 1. Transport Security

HTTPS encrypts traffic between clients and the TLS endpoint. Secure cookies restrict cookie transmission to HTTPS. HSTS tells browsers to use HTTPS for future requests to a host. These controls depend on correct certificates, reverse-proxy configuration, and trustworthy host/origin settings.

| Control | Effect |
|---|---|
| HTTPS/TLS | Encrypts traffic and authenticates the server |
| `SECURE_SSL_REDIRECT` | Redirects HTTP requests to HTTPS |
| `SESSION_COOKIE_SECURE` | Sends session cookie only over HTTPS |
| `CSRF_COOKIE_SECURE` | Sends CSRF cookie only over HTTPS |
| HSTS | Browser remembers HTTPS-only policy for a duration |
| `SECURE_PROXY_SSL_HEADER` | Trusts a proxy header to identify HTTPS requests |

> [!note] Running example
> Production deployment only; no model changes. Configure the TLS terminator and Django settings as a single system.

---

## 2. Core Settings

```python
# config/settings/production.py
DEBUG = False
ALLOWED_HOSTS = ["example.com"]
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 3600
SECURE_HSTS_INCLUDE_SUBDOMAINS = False
SECURE_HSTS_PRELOAD = False
```

Start HSTS with a short duration after confirming HTTPS works. Increase gradually; include subdomains and preload only after confirming every relevant hostname supports HTTPS and the long-term commitment is acceptable.

> [!important]
> HSTS can persist in browsers even after server settings change. Do not enable long durations, `includeSubDomains`, or preload as a copy-paste default.

---

## 3. Reverse Proxy Considerations

If TLS ends at a trusted reverse proxy, Django may receive HTTP internally. Configure the proxy to overwrite forwarded-protocol headers, and set Django's `SECURE_PROXY_SSL_HEADER` only when the proxy is trusted and cannot be spoofed by clients. Configure `USE_X_FORWARDED_HOST` only with a controlled proxy too.

```python
# Only when the trusted proxy overwrites this header reliably
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
```

---

## 4. Wrong and Right

```python
# WRONG: trust a client-controlled forwarded-proto header without a trusted proxy
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
```

```python
# RIGHT: configure only when infrastructure strips incoming values and sets the header itself
# Confirm this behaviour in reverse-proxy configuration before enabling the setting.
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
```

> [!warning]
> Incorrect proxy trust can make Django believe an insecure request is HTTPS, weakening security decisions, or create redirect loops. Verify through the actual deployment path.

---

## 5. Testing and Rollout

Verify certificate validity, HTTP-to-HTTPS redirects, secure cookie flags, CSRF POST behaviour, and proxy headers in staging. Enable HSTS incrementally and inspect `Strict-Transport-Security`. Test every subdomain before `includeSubDomains`.

| Mistake | Fix |
|---|---|
| Secure cookies on a plain HTTP production endpoint | Fix TLS; do not disable secure flags as a workaround |
| HSTS preload enabled casually | Start with short max-age, no preload |
| Trusting untrusted forwarded headers | Restrict proxy and overwrite headers |
| `ALLOWED_HOSTS = ["*"]` | List intended hostnames |

---

## 6. Practice and Resources

- Inspect response headers in staging and verify secure cookie attributes.
- Test proxy HTTPS detection and redirect behaviour from outside the network.
- Django docs: [Security middleware settings](https://docs.djangoproject.com/en/5.2/ref/middleware/#module-django.middleware.security)
- Django docs: [Deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)
- MDN: [Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)

---

## Summary

> [!success] Key takeaways
> - TLS, Django settings, and proxy configuration must agree.
> - Use secure session and CSRF cookies in production.
> - Roll out HSTS slowly; subdomains and preload are consequential commitments.
> - Trust forwarded protocol headers only from controlled infrastructure.
> - Verify real response headers and redirects in staging.
> - Next: Note 11 adds rate limiting and brute-force controls.
