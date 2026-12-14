> [!abstract] Goal
> Understand rolling and blue-green release patterns, design backward-compatible schema changes, and make deployments safe for in-flight requests and background workers.

---

## 1. What Zero Downtime Requires

Zero-downtime deployment aims to keep the service available while new code is released. It requires compatible database changes, health checks, graceful process shutdown, readiness routing, and a rollback plan. Not every platform or architecture can guarantee literal zero interruption; define the acceptable service level.

| Pattern | Shape |
|---|---|
| Rolling | Replace instances gradually |
| Blue-green | Run old and new environments, switch traffic |
| Expand-contract | Deploy compatible schema and code in stages |
| Canary | Send a small share of traffic to new release first |

> [!note] Running example
> Deploy `bookshelf` web and Celery processes with a schema change. No schema changes in this note.

---

## 2. Core Release Sequence

```mermaid
flowchart LR
    A["Expand schema"] --> B["Deploy compatible code"]
    B --> C["Health-check new instances"]
    C --> D["Shift traffic gradually"]
    D --> E["Backfill and observe"]
    E --> F["Contract schema later"]
```

During rollout, old and new processes may run simultaneously. Both must understand the database schema and queued task payload formats. Version Celery task payloads or keep task arguments backward-compatible across deployments.

> [!important]
> Database rollback and application rollback are separate problems. A rolled-back app must still work with the schema and data left by the migration.

---

## 3. Background Worker Compatibility

Drain or gracefully stop workers during deployments where needed. Old queued tasks may execute on new code, so preserve task compatibility or version task names/payloads. Ensure scheduled tasks do not run twice during overlapping deployments.

---

## 4. Wrong and Right

```text
WRONG: rename/drop a database column and deploy code expecting the new name in one atomic release under live traffic.
```

```text
RIGHT: add new column, dual-write/read compatibly, backfill, switch usage, then remove old column in a later release.
```

> [!warning]
> A destructive migration can break old instances still serving requests during a rolling deploy. Plan schema and code compatibility across the full overlap window.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Deploy app and destructive migration together | Expand-contract across releases |
| No readiness health check | Route only to ready instances |
| Kill worker with tasks in progress | Graceful shutdown and queue visibility |
| Old task messages break new worker | Keep payload compatibility or version |
| Rollback assumes data reversal | Define rollback boundary and recovery plan |

---

## 6. Practice and Resources

- Design a rename migration using expand-contract and demonstrate old/new app compatibility.
- Deploy a staging release with rolling replacement and test health checks.
- Django docs: [Migrations](https://docs.djangoproject.com/en/5.2/topics/migrations/)
- Kubernetes: [Rolling updates](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/)
- AWS: [Blue/green deployments](https://docs.aws.amazon.com/whitepapers/latest/overview-deployment-options/bluegreen-deployments.html)

---

## Summary

> [!success] Key takeaways
> - Zero downtime depends on compatibility across app, schema, workers, and traffic routing.
> - Use health-checked rolling, blue-green, or canary patterns as appropriate.
> - Expand-contract migrations preserve compatibility during overlap.
> - Queued Celery messages can outlive the code version that produced them.
> - Define rollback and recovery independently from deployment mechanics.
> - Next: Note 11 assembles a deployment runbook.
