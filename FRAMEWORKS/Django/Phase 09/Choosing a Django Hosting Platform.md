> [!abstract] Goal
> Compare VPS, Render, Railway, Fly.io, and AWS deployment approaches using operational requirements, and choose a platform without treating a provider name as an architecture.

---

## 1. Choose by Requirements

Hosting options trade control for managed operations. A VPS gives flexibility but requires server maintenance. PaaS platforms reduce operational work but constrain runtime and networking choices. AWS offers broad primitives and control but demands more architecture and operations expertise. Product features, pricing, regions, data residency, reliability, and team capacity change over time; verify current provider docs and costs.

| Option | Typical fit | Operational responsibility |
|---|---|---|
| VPS | Small app, learning infrastructure | OS patching, proxy, backups, monitoring |
| Render/Railway/Fly.io | Managed app deployment | Platform config plus app operations |
| AWS | Custom scale/networking/compliance needs | Broad infrastructure and service management |

> [!note] Running example
> Deploy `bookshelf` with PostgreSQL, Redis, web and Celery worker processes. No schema changes.

---

## 2. Deployment Evaluation Checklist

- PostgreSQL and Redis availability, persistence, backups, and restore process.
- Separate web, worker, scheduler, and release/migration process types.
- HTTPS, custom domains, secret handling, private networking.
- Persistent media/object storage, outbound email, background tasks.
- Logs, metrics, alerts, health checks, deploy rollbacks.
- Region, compliance, pricing at expected traffic, and exit/migration path.

> [!important]
> Verify whether the platform's filesystem is ephemeral. Never rely on local container disk for durable uploads or database files.

---

## 3. Core Deployment Shape

```text
Internet -> platform ingress / reverse proxy -> Django web process
                                      -> PostgreSQL managed database
                                      -> Redis managed service
                                      -> Celery worker and scheduler
Static assets -> CDN or WhiteNoise
Uploads -> object storage
```

Each platform has distinct process definitions, health checks, environment variables, and release commands. Follow the current provider's Django guide rather than copying a generic dashboard recipe.

---

## 4. Wrong and Right

```text
WRONG: choose the cheapest advertised tier without considering database, egress, worker, backup, and monitoring costs.
```

```text
RIGHT: cost the complete architecture and test restore, worker execution, and deploy rollback before launch.
```

> [!warning]
> Platform pricing and product features change. Treat provider comparisons as a decision framework, not a fixed price ranking.

---

## 5. Practice and Resources

- Create a staging environment with separate database and secrets.
- Test a background worker, scheduled task, upload persistence, and database restore.
- Render: [Django deployment guide](https://render.com/docs/deploy-django)
- Railway: [Django deployment guides](https://docs.railway.com/)
- Fly.io: [Django guides](https://fly.io/docs/django/)
- AWS: [Django on AWS](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django.html)

---

## Summary

> [!success] Key takeaways
> - Choose a platform based on requirements and team operations capacity.
> - Evaluate DB/Redis, workers, storage, secrets, backups, observability, and costs together.
> - Treat local container disk as ephemeral unless explicitly documented otherwise.
> - Provider features and pricing change; verify official docs at decision time.
> - Prove backups, restores, workers, and rollback on staging.
> - Next: Note 08 adds logging, monitoring, and error reporting.
