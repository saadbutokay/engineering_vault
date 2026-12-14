> [!abstract] Goal
> Protect production data with verified backups and restores, and deploy database migrations through a controlled release process that accounts for locks, runtime compatibility, and rollback limits.

---

## 1. Backups and Migrations

A backup is useful only if it can be restored within acceptable time and data-loss objectives. Database migrations alter schema and sometimes data; they can lock tables or make old application code incompatible. Treat backups, migration sequencing, and code release as one operational plan.

| Concept | Meaning |
|---|---|
| RPO | Maximum acceptable data loss measured in time |
| RTO | Maximum acceptable recovery time |
| Backup | Recoverable copy or continuous recovery point |
| Migration | Versioned schema/data change |
| Expand-contract | Add compatible schema first, migrate usage, remove old schema later |

> [!note] Running example
> PostgreSQL production database for `bookshelf`. No code changes needed for the concepts.

---

## 2. Core Mechanics: Safe Migration Workflow

```text
1. Review generated migration and SQL.
2. Back up or verify point-in-time recovery before risky change.
3. Apply backward-compatible schema expansion.
4. Deploy code that supports old and new schema.
5. Backfill data in bounded, resumable batches if needed.
6. Switch reads/writes, observe, then remove obsolete columns in a later release.
```

Run migrations once as a controlled release job, not independently in every web worker. For large tables, estimate lock and rewrite impact on the actual database version.

> [!important]
> A reverse migration is not always a safe rollback: data may be lost or transformed. Backward-compatible expand-contract releases are safer than relying on `migrate app previous`.

---

## 3. Backup and Restore Operations

Use managed database backups or PostgreSQL-native backups/PITR as appropriate. Encrypt backups, restrict access, define retention, and regularly perform restore drills into an isolated environment. Document RPO/RTO and the person/process authorized to restore.

---

## 4. Wrong and Right

```text
WRONG: assume a green backup job means recovery works; never test restore.
```

```text
RIGHT: periodically restore into an isolated database, verify application data, and record recovery time.
```

> [!warning]
> Production migration failures can cause data loss or prolonged outage. Do not run unreviewed migrations under traffic without a backup and compatibility plan.

---

## 5. Common Mistakes

| Mistake | Fix |
|---|---|
| Backup never restored | Schedule restore drills |
| Migration runs in all workers | Use one release command/job |
| Destructive schema and code change together | Expand-contract over multiple releases |
| Large backfill in one transaction | Use bounded resumable batches |
| No recovery objectives | Define RPO/RTO and test them |

---

## 6. Practice and Resources

- Restore a staging backup and measure time/data integrity.
- Practice an expand-contract field rename across two code releases.
- Django docs: [Migrations](https://docs.djangoproject.com/en/5.2/topics/migrations/)
- Django docs: [Migration operations](https://docs.djangoproject.com/en/5.2/ref/migration-operations/)
- PostgreSQL: [Backup and restore](https://www.postgresql.org/docs/current/backup.html)

---

## Summary

> [!success] Key takeaways
> - A backup is proven only through restore testing.
> - Define RPO/RTO, retention, encryption, and access controls.
> - Apply production migrations once with a reviewed release plan.
> - Use expand-contract for compatibility and separate destructive changes.
> - Do not assume every migration can be reversed safely.
> - Next: Note 10 covers zero-downtime releases and rollback.
