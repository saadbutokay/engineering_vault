> [!abstract] Goal
> Reduce credential-stuffing and abuse risks by combining Django authentication, rate limits, monitoring, and deployment-level controls without relying on one control as a complete defense.

---

## 1. Why Rate Limits Matter

Attackers automate repeated login attempts, password resets, and expensive endpoints. Django's core authentication does not provide a complete per-IP or per-account rate-limiting policy. Add controls at the application edge or use a maintained package, and design for shared NATs, proxies, and distributed attackers.

| Control | What it helps with |
|---|---|
| Per-IP throttling | High-volume attempts from one address |
| Per-account throttling | Repeated attempts against one username |
| Progressive delay / lockout | Slows repeated guessing |
| MFA | Limits damage from stolen passwords |
| Monitoring and alerts | Detects attack patterns |
| CAPTCHA / challenge | Adds friction after suspicious behaviour |

> [!note] Running example
> Protect login and password reset routes in the `bookshelf` project. No schema changes required for a middleware or proxy-based limiter.

---

## 2. Core Strategy

Use a maintained, actively supported rate-limiting solution compatible with the current Django release, or implement limits at a trusted reverse proxy/WAF. Define limits for IP and account identifiers, store counters in shared storage (usually Redis), return appropriate status and retry guidance, and ensure proxy IP handling is correct.

```text
Login request -> normalize account key -> count attempts in shared store
             -> under threshold: authenticate
             -> over threshold: slow or reject, log event, alert if needed
```

> [!important]
> Never trust `X-Forwarded-For` from arbitrary clients. Only use client IP values inserted by a trusted proxy that strips client-supplied forwarding headers.

---

## 3. Lockout and Enumeration Trade-offs

Account-only lockouts can be abused to deny service to a victim. IP-only limits are bypassed by distributed botnets and can punish users behind shared networks. Combine limits, use progressive delays, avoid revealing whether an account exists, and give users a recovery path. Do not permanently lock accounts solely due to unauthenticated attempts.

---

## 4. Wrong and Right

```python
# WRONG: naive in-process counter disappears on restart and differs across workers
attempts[username] = attempts.get(username, 0) + 1
```

```python
# RIGHT: use a maintained limiter backed by shared storage or a trusted edge service
# Configure the chosen solution per its current documentation; define IP and account policies.
```

> [!warning]
> A hand-rolled counter in process memory provides a false sense of security with multiple workers, restarts, and distributed traffic. Use shared storage and test the proxy's actual client-IP behaviour.

---

## 5. Monitoring and Tests

Test that repeated requests cross the threshold, counters are shared across application workers, legitimate recovery remains possible, and successful login clears or decays counters according to policy. Log rate-limit events without passwords or raw tokens. Alert on spikes, not every individual failed login.

| Mistake | Fix |
|---|---|
| Only IP-based limits | Add account-key and behavioural protections |
| Permanent lockout on failed login | Use bounded delays and safe recovery |
| In-memory counters | Shared cache or edge limiter |
| Logging submitted passwords | Redact credentials entirely |
| Trusting arbitrary forwarded IP | Configure trusted proxy chain only |

---

## 6. Practice and Resources

- Choose an actively maintained limiter compatible with your stack; document thresholds and failure mode if Redis is unavailable.
- Test login burst behaviour and password-reset enumeration.
- Django docs: [Cache framework](https://docs.djangoproject.com/en/5.2/topics/cache/)
- OWASP: [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- OWASP: [Credential Stuffing Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)

---

## Summary

> [!success] Key takeaways
> - Django auth alone is not a full brute-force defense.
> - Combine shared-storage or edge rate limits, monitoring, recovery, and MFA where appropriate.
> - Avoid denial-of-service-prone permanent account lockouts.
> - Trust forwarded IP headers only from controlled proxies.
> - Test both attack resistance and legitimate user recovery.
> - Next: Note 12 builds a secure multi-user task manager using these controls.
