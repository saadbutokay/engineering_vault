> [!abstract] Goal
> Create reusable `manage.py` commands for operational and batch work with clear arguments, validation, transactions, and testable business logic.

---

## 1. When to Use a Command

Management commands provide a stable CLI entry point for imports, cleanup, and maintenance tasks. They are suitable for operator-triggered or scheduled work, not as a replacement for Celery when jobs need distributed execution, retries, or request-triggered asynchronous processing.

| Use case | Tool |
|---|---|
| One-off import or admin task | Management command |
| Scheduled batch on one process | Command via scheduler or Celery Beat |
| Durable distributed background task | Celery |
| Database migration | Django migration, not ad hoc command |

> [!note] Running example
> Create `blog/management/commands/rebuild_post_index.py`. No schema change.

---

## 2. Core Mechanics

```python
# blog/management/commands/rebuild_post_index.py
from django.core.management.base import BaseCommand, CommandError

from blog.services import rebuild_post_index


class Command(BaseCommand):
    help = "Rebuild the search index for published posts."

    def add_arguments(self, parser):
        parser.add_argument("--dry-run", action="store_true")
        parser.add_argument("--batch-size", type=int, default=500)

    def handle(self, *args, **options):
        batch_size = options["batch_size"]
        if batch_size < 1:
            raise CommandError("--batch-size must be positive")
        count = rebuild_post_index(batch_size=batch_size, dry_run=options["dry_run"])
        self.stdout.write(self.style.SUCCESS(f"Processed {count} posts"))
```

Run `python manage.py rebuild_post_index --dry-run --batch-size 250`. Use `self.stdout`/`self.stderr` rather than `print()` so output is testable.

> [!important]
> Batch long jobs and make them resumable. A command can be interrupted or run twice.

---

## 3. Command Design

Use typed arguments, clear help text, dry-run for destructive work, progress output, and stable exit codes. Keep domain logic in a service that can be tested without invoking the command parser. Use `transaction.atomic()` only around bounded units of work.

---

## 4. Wrong and Right

```python
# WRONG: command deletes data without confirmation, dry run, or bounded scope
Post.objects.all().delete()
```

```python
# RIGHT: require explicit filter, provide dry-run, and report affected row count
if not options["confirm"]:
    raise CommandError("Pass --confirm to perform deletion")
```

> [!warning]
> Operational commands can affect production data. Validate arguments, log scope, and require deliberate confirmation for destructive actions.

---

## 5. Testing and Common Mistakes

Use `call_command()` to test command output, exit behaviour, and side effects. Test service logic separately. Include dry-run and invalid-argument cases.

| Mistake | Fix |
|---|---|
| `print()` output | Use `self.stdout`/`self.stderr` |
| Entire dataset loaded in memory | Stream/query in batches |
| No dry-run for destructive work | Add preview and explicit confirmation |
| Business logic trapped in `handle()` | Delegate to tested service |
| Command not idempotent | Use checkpoints/unique constraints and safe re-runs |

---

## 6. Practice and Resources

- Build an import command with validation, dry-run, and batch size.
- Test it with `call_command()` and assert both output and DB changes.
- Django docs: [Custom management commands](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/)

---

## Summary

> [!success] Key takeaways
> - Management commands provide a CLI for operational application work.
> - Keep command parsing thin and business logic testable elsewhere.
> - Make batch jobs bounded, resumable, and safe to re-run.
> - Use clear output and dry-run/confirmation for destructive work.
> - Choose Celery when distributed retries and queue semantics are needed.
> - Next: Note 04 creates reusable model fields and lookups.
