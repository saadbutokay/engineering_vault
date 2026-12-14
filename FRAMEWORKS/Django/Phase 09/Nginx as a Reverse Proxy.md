> [!abstract] Goal
> Understand Nginx's role in front of Django, configure proxy forwarding and upload limits carefully, and preserve correct HTTPS and client-address information.

---

## 1. Reverse Proxy Role

A reverse proxy accepts client traffic and forwards it to application servers. Nginx can terminate TLS, serve static assets, buffer requests, enforce body limits, and route traffic to Gunicorn/Uvicorn. Managed platforms often provide the proxy layer, so do not add Nginx unless you control or need that layer.

| Proxy task | Why it matters |
|---|---|
| TLS termination | HTTPS and certificate handling |
| Proxy forwarding | Route to app server |
| Static delivery | Reduce work on Django |
| Request limits/timeouts | Protect service and support uploads |
| Forwarded headers | Tell Django original scheme/host/client IP |

> [!note] Running example
> Nginx proxies to `web:8000` in a private container network. No schema changes.

---

## 2. Core Mechanics: Proxy Configuration Shape

```nginx
server {
    listen 80;
    server_name example.com;

    location /static/ {
        alias /srv/static/;
        expires 30d;
    }

    location / {
        proxy_pass http://web:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 60s;
    }
}
```

This is an illustrative HTTP proxy snippet, not a complete TLS production configuration. Configure HTTPS certificates, redirect policy, security headers, upload `client_max_body_size`, and trusted proxy handling for your environment.

> [!important]
> Django should trust forwarded scheme/IP headers only when the proxy is trusted and overwrites client-supplied values.

---

## 3. Proxy and Django Settings

Configure `SECURE_PROXY_SSL_HEADER` only when the proxy guarantees its header. Ensure `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, and HTTPS redirect settings match the actual public host and proxy topology. Prevent direct public access to the app server if Nginx is intended to be the only ingress.

---

## 4. Wrong and Right

```nginx
# WRONG: expose proxy target and trust arbitrary forwarded headers from the public internet
proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
```

```nginx
# RIGHT: set the forwarded scheme from the trusted proxy's own connection
proxy_set_header X-Forwarded-Proto $scheme;
```

> [!warning]
> Incorrect proxy headers can create HTTPS redirect loops, insecure cookie behaviour, incorrect client IP logging, or host-header vulnerabilities.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| App port publicly exposed | Keep backend on private network |
| Trust client-provided forwarded headers | Overwrite at trusted proxy |
| Upload limit too small | Set documented size limit at proxy and Django |
| Proxy timeout below legitimate request duration | Tune based on request design; move long work to Celery |
| Nginx added on managed host that already proxies | Understand platform ingress first |

---

## 6. Practice and Resources

- Place Nginx and web containers on a private Compose network.
- Test host, scheme, client IP, large upload, and timeout behaviour.
- Nginx: [Reverse proxy guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- Django docs: [Deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)

---

## Summary

> [!success] Key takeaways
> - Nginx can terminate TLS, proxy requests, and serve static files.
> - Trust forwarded headers only from controlled infrastructure.
> - Keep app servers private and coordinate proxy limits with Django settings.
> - Long-running work belongs in background tasks, not proxy timeout increases.
> - Test the full ingress path, not just direct app requests.
> - Next: Note 05 configures static and media storage for production.
