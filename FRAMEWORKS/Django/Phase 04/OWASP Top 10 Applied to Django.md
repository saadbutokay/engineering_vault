> [!abstract] Goal
> Translate the OWASP Top 10 risk categories into practical Django review questions and controls, while understanding that framework defaults do not replace application security work.

---

## 1. Risk-Based Security

OWASP Top 10 is an awareness document, not a compliance checklist or exhaustive threat model. Apply its categories to your app's data, users, integrations, and deployment. The exact OWASP list can change by edition; consult the current official version.

| Risk family | Django practice |
|---|---|
| Broken access control | Permission checks, owner-scoped querysets, deny-by-default |
| Cryptographic failures | HTTPS, secure cookies, managed secrets, Django password hashing |
| Injection | ORM and parameterized SQL; validate dynamic identifiers |
| Insecure design | Threat modeling, least privilege, safe workflows |
| Security misconfiguration | `check --deploy`, hardened settings, remove debug tools |
| Vulnerable components | Pin and update Django/dependencies; monitor advisories |
| Authentication failures | Strong password flows, MFA where appropriate, throttling |
| Data integrity failures | Validate signed webhooks and deployment artifacts |
| Logging/monitoring failures | Security logs, alerts, avoid logging secrets |
| SSRF | Validate destinations; restrict outbound network access |

> [!note] Running example
> Apply this review to the `blog` and `tasks` apps. No schema changes.

---

## 2. Core Review Pattern

```text
For every endpoint, ask:
1. Who can reach it before and after login?
2. Which specific object is accessible, and why?
3. What input is accepted and where is it validated?
4. What output or secret can be exposed?
5. What logs and alerts reveal abuse?
```

> [!important]
> Broken access control is often the critical Django failure: a view authenticates the user but fetches an object by ID without checking ownership.

---

## 3. Wrong and Right: Object Access

```python
# WRONG: authenticated user can retrieve any task by changing the URL ID
task = get_object_or_404(Task, pk=pk)
```

```python
# RIGHT: queryset only exposes records owned by this user
task = get_object_or_404(Task, pk=pk, owner=request.user)
```

Other high-value controls include CSRF tokens, template escaping, query parameterization, `ALLOWED_HOSTS`, secure secret handling, dependency updates, and least-privilege database/service accounts.

---

## 4. Review and Testing

Create a threat checklist for each feature; test anonymous access, cross-account object IDs, malformed inputs, upload content, redirect targets, and external service failures. Log security-relevant events without passwords, tokens, session IDs, or sensitive personal data.

| Mistake | Fix |
|---|---|
| Treating Top 10 as a full audit | Build a threat model for actual app assets and flows |
| Trusting login as sufficient access control | Check permission and object ownership |
| Logging tokens or passwords | Redact secrets and limit log access |
| Ignoring package advisories | Maintain and patch dependencies |
| Sending arbitrary URLs from user input | Validate destinations and restrict egress (SSRF) |

---

## 5. Practice and Resources

- Run an OWASP-style review on the Phase 03 Task Manager; try cross-user IDs, unsafe redirects, and untrusted file uploads.
- OWASP: [Top 10](https://owasp.org/www-project-top-ten/)
- Django docs: [Security topics](https://docs.djangoproject.com/en/5.2/topics/security/)
- OWASP: [Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)

---

## Summary

> [!success] Key takeaways
> - OWASP Top 10 is an awareness framework, not a complete security audit.
> - Apply least privilege, input/output safety, secure configuration, and monitoring.
> - Test object-level access with another user's identifiers.
> - Never log credentials, tokens, or session identifiers.
> - Revisit current OWASP guidance as the project and threat landscape change.
> - Next: Note 09 uses Django's deployment checks to catch configuration issues.
