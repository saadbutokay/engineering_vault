> [!abstract] Goal
> Select and configure DRF authentication schemes, understand session, token, and JWT trade-offs, and protect credentials and token lifecycle appropriately.

---

## 1. Authentication Schemes

Authentication identifies the caller and sets `request.user` and `request.auth`; permissions decide what that caller may do. Session authentication suits same-origin browser apps. DRF's built-in token auth uses a long-lived token per user. JWT uses signed, time-limited access tokens and usually refresh tokens via SimpleJWT.

| Scheme | Best fit | Key trade-off |
|---|---|---|
| Session | Server-rendered or same-origin browser clients | Cookie-based; unsafe requests require CSRF protection |
| DRF Token | Simple first-party clients | Long-lived token lifecycle/revocation is limited by default |
| JWT (SimpleJWT) | API clients needing short-lived bearer tokens | Token theft and refresh/revocation design require care |

> [!note] Running example
> Configure DRF in `config/settings.py`; JWT library is `djangorestframework-simplejwt`. No schema changes for session/JWT; token auth creates token records if using DRF's built-in app.

---

## 2. Core Mechanics: Authentication Configuration

```python
# config/settings.py
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

```python
# config/urls.py
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView
from django.urls import path

urlpatterns += [
    path("api/token/", TokenObtainPairView.as_view(), name="token_obtain_pair"),
    path("api/token/refresh/", TokenRefreshView.as_view(), name="token_refresh"),
]
```

Install SimpleJWT and configure `SIMPLE_JWT` lifetimes and signing key according to official docs. Keep signing secrets private and separate from `SECRET_KEY` where the security model calls for it.

> [!important]
> Session authentication uses CSRF protection for unsafe requests. Do not disable CSRF as a workaround. Bearer tokens must be sent over HTTPS and stored safely by clients.

---

## 3. Token and JWT Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: Credentials to token endpoint
    A-->>C: Short-lived access and refresh tokens
    C->>A: Bearer access token
    A-->>C: Protected response
    C->>A: Refresh token when needed
    A-->>C: New access token
```

Use short access-token lifetimes. Decide refresh rotation, blacklist/revocation strategy, logout semantics, and client storage. A JWT is not encrypted by default; its payload can be read by anyone holding it.

---

## 4. Wrong and Right

```http
# WRONG: transmit bearer token in URL query string
GET /api/posts/?token=secret-token
```

```http
# RIGHT: send bearer token in Authorization header over HTTPS
Authorization: Bearer eyJ...
```

> [!warning]
> Tokens in URLs leak through browser history, logs, referrers, and monitoring. Treat access and refresh tokens as passwords.

---

## 5. Testing Authentication

```python
from rest_framework.test import APITestCase
from rest_framework.reverse import reverse


class AuthenticationTests(APITestCase):
    def test_private_endpoint_requires_authentication(self):
        response = self.client.get(reverse("task-list"))
        self.assertIn(response.status_code, (401, 403))
```

Test each scheme independently: session login + CSRF, invalid/expired JWT, refresh behaviour, and protected endpoint response. The exact 401 vs 403 depends on configured authentication classes and whether an authentication challenge is provided.

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Treating auth as authorization | Users access others' records | Add permissions and scoped querysets |
| Long-lived bearer tokens | Stolen token remains useful | Short expiry, rotation, secure storage, revocation plan |
| Token in URL or logs | Credential leak | Authorization header; redact logs |
| Session auth without CSRF | Cross-site request risk | Keep CSRF middleware and token flow |
| Exposing token endpoint to unlimited attempts | Credential stuffing | Rate-limit and monitor |

---

## 7. Practice and Resources

- Configure session auth for browsable API and JWT for a test client; compare request behaviour.
- Test invalid credentials, expired token, refresh, and owner-scoped data.
- DRF docs: [Authentication](https://www.django-rest-framework.org/api-guide/authentication/)
- SimpleJWT: [Documentation](https://django-rest-framework-simplejwt.readthedocs.io/en/latest/)
- OWASP: [JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)

---

## Summary

> [!success] Key takeaways
> - Authentication establishes identity; permissions authorize actions and objects.
> - Session, token, and JWT solve different client and lifecycle needs.
> - Keep bearer tokens out of URLs; use HTTPS and secure client storage.
> - Configure short lifetimes and a refresh/revocation policy deliberately.
> - Test CSRF, invalid credentials, expiry, and ownership separately.
> - Next: Note 06 adds permissions, throttling, and rate controls.
