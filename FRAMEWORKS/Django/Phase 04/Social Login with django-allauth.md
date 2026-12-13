> [!abstract] Goal
> Add OAuth-based social sign-in with django-allauth while keeping provider credentials secret, validating redirect configuration, and treating provider profile data as external input.

---

## 1. What Social Login Adds

Social login delegates identity verification to an external provider using OAuth. django-allauth integrates provider flows with Django users, sessions, and account management. It does not remove the need for local authorization, ownership checks, secure callbacks, or account-linking decisions.

| Term | Meaning |
|---|---|
| OAuth provider | External service that authorizes identity access |
| Client ID | Public application identifier |
| Client secret | Confidential credential; never commit it |
| Callback URL | Provider redirect endpoint registered exactly with provider |
| Account linking | Association between provider identity and local account |

> [!note] Running example
> This is an optional integration for the `bookshelf` project. It adds packages and settings, but no tutorial-mandated model migration; follow the installed allauth version's migration guidance.

---

## 2. Core Setup Pattern

Install a currently supported django-allauth release and follow its version-specific quickstart; settings and app requirements can change between releases. The following shows the configuration shape, not a substitute for that version's official instructions.

```python
# config/settings.py (illustrative; verify current allauth setup docs)
INSTALLED_APPS += [
    "allauth",
    "allauth.account",
    "allauth.socialaccount",
]

MIDDLEWARE += [
    "allauth.account.middleware.AccountMiddleware",
]
```

```python
# config/urls.py
from django.urls import include, path

urlpatterns = [
    path("accounts/", include("allauth.urls")),
]
```

Configure a provider through the supported allauth provider app and credentials store (database `SocialApp` or environment-backed configuration, as supported). Register the exact callback URL at the provider, use HTTPS in production, and keep secrets outside source control.

> [!important]
> Do not paste real OAuth secrets into code, chat, or committed settings. Use environment variables or a secrets manager and rotate exposed credentials.

---

## 3. Flow and Trust Boundaries

```mermaid
sequenceDiagram
    participant U as User
    participant D as Django and allauth
    participant P as Provider
    U->>D: Choose social sign-in
    D-->>U: Redirect to provider
    U->>P: Authenticate and consent
    P-->>D: Callback with authorization code
    D->>P: Exchange code for tokens
    P-->>D: Verified provider response
    D-->>U: Local session established
```

Validate callback URL, state/CSRF protections, requested scopes, and account-linking behaviour. Request only the provider scopes the app needs.

---

## 4. Wrong and Right

```python
# WRONG: commit provider secrets and accept arbitrary return URLs
SOCIAL_CLIENT_SECRET = "paste-secret-here"
```

```python
# RIGHT: load secret from environment and validate allowed callback/redirect URLs
import os

SOCIAL_CLIENT_SECRET = os.environ["SOCIAL_CLIENT_SECRET"]
```

> [!warning]
> A compromised OAuth secret can let an attacker impersonate the application to the provider. Rotate secrets immediately if exposed and review provider logs.

---

## 5. Testing and Operational Checklist

Test callback success, denied consent, invalid state, existing-account linking, and unverified email handling. Use provider sandbox credentials and mock provider calls for automated tests. Do not test by committing a personal OAuth token.

- Restrict redirect URIs at provider dashboard.
- Enforce HTTPS for production callbacks.
- Decide whether provider email must be verified.
- Audit account linking and unlinking paths.
- Django docs: [Authentication customization](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/)
- django-allauth: [Official documentation](https://docs.allauth.org/en/latest/)

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Following old setup snippets blindly | Middleware/settings mismatch | Use docs matching installed allauth version |
| Broad callback or redirect URLs | Redirect attacks or account compromise | Register exact HTTPS URLs |
| Trusting email without verification policy | Account linking risk | Require verified email where appropriate |
| Asking for excessive scopes | Unnecessary data access | Minimize scopes |
| Committing provider secret | Credential leak | Environment/secrets manager; rotate if exposed |

---

## 7. Practice and Resources

- Add one provider in a sandbox app, complete the flow, and test denied consent.
- Review allauth's current setup docs and identify version-specific required settings.
- django-allauth: [Documentation](https://docs.allauth.org/en/latest/)
- OAuth: [OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)

---

## Summary

> [!success] Key takeaways
> - Social login is an external identity flow, not a replacement for authorization.
> - Follow docs matching the installed django-allauth release.
> - Keep secrets private, use exact HTTPS callbacks, and minimize scopes.
> - Define verified-email and account-linking rules deliberately.
> - Test failure paths as well as successful login.
> - Next: Note 07 covers Django's built-in defenses against common web attacks.
