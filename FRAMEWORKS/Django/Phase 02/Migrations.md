> [!abstract] Goal
> Understand how Django keeps your database schema in sync with your models. Use `makemigrations`, `migrate`, `showmigrations` and `sqlmigrate` confidently, read and write migration files, write a data migration, and change a model safely when the table already contains rows.

---
## 1. What Is a Migration?

A **migration** is a Python file that describes one step in the history of your database schema. Together, an app's migrations are like version control for its tables.

| Concept | Analogy |
|---|---|
| Model change | Editing code |
| `makemigrations` | Writing a commit |
| Migration file | The commit itself |
| `migrate` | Applying commits to a database |
| `django_migrations` table | The record of which commits a database already has |

Models describe the **desired** state. The database has the **current** state. Migrations are the steps that move one to the other.

```mermaid
flowchart LR
    A["Edit models.py"] --> B["makemigrations"]
    B --> C["New file in app/migrations/"]
    C --> D["Review the file"]
    D --> E["migrate"]
    E --> F[("Database schema updated")]
    E --> G["Row added to django_migrations"]
```

### 1.1 Why not just create tables by hand?

- The same history can be replayed on your laptop, a teammate's machine, CI, staging and production.
- Changes are reviewed in pull requests like any other code.
- Django can usually reverse a migration.
- The SQL is generated for your specific database (SQLite, PostgreSQL, MySQL).

---

## 2. The Core Commands

### 2.1 The everyday loop

```bash
python manage.py makemigrations          # detect model changes, write migration files
python manage.py migrate                 # apply unapplied migrations to the database
```

Run both after every model change. Naming the app is safest the first time an app gets migrations:

```bash
python manage.py makemigrations blog
```

### 2.2 Inspection commands

| Command | What it does |
|---|---|
| `python manage.py showmigrations` | Lists every migration, with `[X]` for applied and `[ ]` for not applied |
| `python manage.py showmigrations blog` | Same, for one app |
| `python manage.py showmigrations --plan` | Shows the global order Django would apply them in |
| `python manage.py sqlmigrate blog 0001` | Prints the SQL for one migration, without running it |
| `python manage.py sqlmigrate blog 0002 --backwards` | Prints the SQL to reverse it |
| `python manage.py migrate --plan` | Lists what `migrate` is about to do |
| `python manage.py makemigrations --dry-run` | Shows what would be created, writes nothing |
| `python manage.py makemigrations --dry-run -v 3` | Also prints the file contents |
| `python manage.py makemigrations --check` | Exits with an error code if models have unmigrated changes (good for CI) |
| `python manage.py migrate --check` | Exits with an error code if there are unapplied migrations |

### 2.3 Useful options

```bash
python manage.py makemigrations blog --name add_post_status   # custom file name
python manage.py makemigrations blog --empty --name backfill  # blank file for a data migration
python manage.py migrate blog 0002                            # migrate to a specific point (forwards or backwards)
python manage.py migrate blog zero                            # unapply every migration of the app
```

> [!note]
> The first `migrate` on a new project also creates tables for Django's built-in apps (`auth`, `admin`, `contenttypes`, `sessions`). That is why a fresh `db.sqlite3` already has many tables before you write a single model.

> [!important]
> If you plan a **custom user model**, create it before the very first `migrate`. Swapping the user model after other apps have migrated against the default one is painful. This is covered in the authentication phase.

---

## 3. Anatomy of a Migration File

Migrations live in `blog/migrations/`. The folder must contain an `__init__.py`. File names start with a number and a short description.

```text
blog/
├── migrations/
│   ├── __init__.py
│   ├── 0001_initial.py
│   ├── 0002_post_status.py
│   └── 0003_backfill_slugs.py
└── models.py
```

Here is what `makemigrations` generates for the `Post` model from the previous note:

```python
# blog/migrations/0001_initial.py
from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = []

    operations = [
        migrations.CreateModel(
            name="Post",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name="ID")),
                ("title", models.CharField(max_length=200)),
                ("slug", models.SlugField(max_length=200, unique=True)),
                ("body", models.TextField()),
                ("is_published", models.BooleanField(default=False)),
                ("created_at", models.DateTimeField(auto_now_add=True)),
                ("updated_at", models.DateTimeField(auto_now=True)),
            ],
        ),
    ]
```

| Part | Meaning |
|---|---|
| `initial = True` | This is the first migration of the app |
| `dependencies` | Migrations that must be applied first, as `("app_label", "migration_name")` tuples |
| `operations` | The ordered list of schema changes |

### 3.1 The dependency graph

Migrations form a **graph**, not just a list. Each migration names its parents.

```mermaid
flowchart LR
    A["blog 0001_initial"] --> B["blog 0002_post_status"]
    B --> C["blog 0003_backfill_slugs"]
    D["accounts 0001_initial"] --> E["blog 0004_post_author"]
    C --> E
```

Cross-app dependencies are how Django knows that `blog` needs the `accounts` tables to exist before it can add a foreign key to them. Django resolves the whole graph when you run `migrate`.

### 3.2 How Django knows what is applied

Django stores one row per applied migration in a table named `django_migrations`:

| id | app | name | applied |
|---|---|---|---|
| 1 | blog | 0001_initial | 2025-01-10 09:30:12 |
| 2 | blog | 0002_post_status | 2025-01-12 14:02:45 |

`migrate` compares the files on disk to this table and runs the ones that are missing. Each database (your laptop, production) has its own table, so each tracks its own progress.

---

## 4. Common Operations

Most migrations are generated for you. You should still be able to read them.

| Operation | Produced when you... |
|---|---|
| `CreateModel` | Add a model |
| `DeleteModel` | Remove a model |
| `RenameModel` | Rename a model |
| `AddField` | Add a field |
| `RemoveField` | Remove a field |
| `AlterField` | Change a field's type or options |
| `RenameField` | Rename a field |
| `AddIndex` / `RemoveIndex` | Change `Meta.indexes` |
| `AddConstraint` / `RemoveConstraint` | Change `Meta.constraints` |
| `AlterModelOptions` | Change options such as `ordering` or `verbose_name` |
| `RunPython` | You wrote a data migration |
| `RunSQL` | You wrote raw SQL |

```python
operations = [
    migrations.AddField(
        model_name="post",
        name="status",
        field=models.CharField(
            choices=[("draft", "Draft"), ("published", "Published")],
            default="draft",
            max_length=10,
        ),
    ),
]
```

> [!note]
> Some changes never touch the database. Altering `choices`, `verbose_name`, `help_text` or `Meta.ordering` still produces a migration (Django tracks them in its state), but `sqlmigrate` will show no SQL for it.

---

## 5. Changing a Model Safely

The hard part is not creating tables. It is changing a table that already has rows.

### 5.1 Adding a field

```python
class Post(models.Model):
    ...
    subtitle = models.CharField(max_length=200)     # new, required
```

Run `makemigrations` and Django stops to ask:

```text
It is impossible to add a non-nullable field 'subtitle' to post without specifying a default.
 1) Provide a one-off default now
 2) Quit and manually define a default value in models.py
```

Existing rows need *some* value. Your options:

| Choice | Use when |
|---|---|
| `blank=True` (text) or `null=True, blank=True` (other types) | The field is genuinely optional |
| `default="..."` in the model | A sensible default applies to old and new rows |
| One-off default from the prompt | You only need a value for existing rows, not for future ones |
| Add as nullable, backfill, then make required | The value must be computed per row (section 5.4) |

Django 5.0 added `db_default`, which makes the **database** supply the default:

```python
views = models.PositiveIntegerField(db_default=0)
```

With plain `default=`, Python supplies the value and Django drops the database default after adding the column. With `db_default`, the default stays in the schema, so raw SQL inserts and other programs also get it.

### 5.2 Removing a field

```python
# Removed: subtitle = models.CharField(...)
```

`RemoveField` **deletes the column and its data**. Check that nothing still uses it, and take a backup before applying it to a database you care about.

### 5.3 Renaming a field

Rename it in `models.py`, then run `makemigrations`. Django compares the old and new definitions and asks:

```text
Was post.title renamed to post.headline (a CharField)? [y/N]
```

- Answer **y** and you get `RenameField`, which keeps the data.
- Answer **n** and you get `RemoveField` plus `AddField`, which loses the data.

> [!warning]
> If you rename a field **and** change its options in the same step, Django may not recognize it as a rename. Do them in two separate migrations: rename first, alter second.

### 5.4 Making a field required or unique on a table with data

Suppose posts already exist and you now want a `unique` slug. You cannot add `SlugField(unique=True)` directly: every old row would get the same value and violate the constraint.

The safe pattern has three steps:

```mermaid
flowchart LR
    A["1. Add nullable column"] --> B["2. Backfill with a data migration"]
    B --> C["3. Alter to NOT NULL and unique"]
```

**Step 1: add the field as nullable** (change `models.py`, then `makemigrations`):

```python
slug = models.SlugField(max_length=200, null=True)
```

```python
# blog/migrations/0002_post_slug.py
operations = [
    migrations.AddField(
        model_name="post",
        name="slug",
        field=models.SlugField(max_length=200, null=True),
    ),
]
```

**Step 2: backfill** (create an empty migration with `makemigrations blog --empty --name backfill_slugs`):

```python
# blog/migrations/0003_backfill_slugs.py
from django.db import migrations
from django.utils.text import slugify


def fill_slugs(apps, schema_editor):
    Post = apps.get_model("blog", "Post")          # historical model
    for post in Post.objects.filter(slug__isnull=True):
        base = slugify(post.title) or f"post-{post.pk}"
        slug, n = base, 2
        while Post.objects.filter(slug=slug).exists():
            slug = f"{base}-{n}"
            n += 1
        post.slug = slug
        post.save(update_fields=["slug"])


class Migration(migrations.Migration):

    dependencies = [("blog", "0002_post_slug")]

    operations = [
        migrations.RunPython(fill_slugs, migrations.RunPython.noop),
    ]
```

**Step 3: make it required and unique.** Change the model to the final form and run `makemigrations`:

```python
slug = models.SlugField(max_length=200, unique=True)
```

```python
# blog/migrations/0004_alter_post_slug.py
operations = [
    migrations.AlterField(
        model_name="post",
        name="slug",
        field=models.SlugField(max_length=200, unique=True),
    ),
]
```

> [!tip]
> Keep schema changes and data changes in **separate** migration files. On PostgreSQL, mixing them in one transaction can fail with a "pending trigger events" error. Separate files are also easier to review and to reverse.

### 5.5 Quick reference: risky changes

| Change | Risk | Safer approach |
|---|---|---|
| Add required field, no default | Cannot apply to a table with rows | Provide a default or use the three-step pattern |
| Shorten `max_length` | Fails or truncates if long values exist | Check the longest value first |
| `null=True` to `null=False` | Fails if any `NULL` exists | Backfill first, then alter |
| Add `unique=True` | Fails if duplicates exist | Find and fix duplicates first |
| Change field type (text to integer) | Conversion can fail | Add new column, copy data, remove old |
| Remove a field or model | Data loss | Back up. Deploy code that stops using it first |

---

## 6. Data Migrations

A **data migration** changes rows, not the schema. Use `RunPython`.

```python
from django.db import migrations


def forwards(apps, schema_editor):
    Post = apps.get_model("blog", "Post")
    Post.objects.filter(is_published=True).update(status="published")


def backwards(apps, schema_editor):
    Post = apps.get_model("blog", "Post")
    Post.objects.filter(status="published").update(is_published=True)


class Migration(migrations.Migration):

    dependencies = [("blog", "0005_post_status")]

    operations = [
        migrations.RunPython(forwards, backwards),
    ]
```

### 6.1 Rules for `RunPython`

- Always get models with `apps.get_model("app", "Model")`. **Never** `from blog.models import Post`.
- The function receives `(apps, schema_editor)`.
- Provide a reverse function, or `migrations.RunPython.noop` if reversing needs no action. Without one the migration cannot be unapplied.
- Make it **idempotent** where you can, so a retry does not break anything.
- For very large tables, process in batches or use `update()` instead of loading every row.

> [!important]
> Why not import the real model? A migration must work against the schema **as it was at that point in history**. Your real `Post` model describes today's schema, which may have columns that do not exist yet at migration 0003. `apps.get_model` returns a historical version that matches that moment.

### 6.2 What historical models do not have

- Custom methods and properties you wrote on the model
- Overridden `save()` logic (it will not run)
- Custom managers, unless the manager sets `use_in_migrations = True`
- Signals attached to the real model class

If the data change needs logic, copy that logic into the migration file itself, so the migration never depends on code that might change later.

### 6.3 `RunSQL`

```python
migrations.RunSQL(
    sql="UPDATE blog_post SET status = 'draft' WHERE status IS NULL;",
    reverse_sql=migrations.RunSQL.noop,
)
```

Use it for things the ORM cannot express. Raw SQL is tied to one database engine, so prefer `RunPython` when you can.

---

## 7. Reversing Migrations

Migrate **backwards** by naming an earlier migration:

```bash
python manage.py migrate blog 0002       # unapply everything after 0002
python manage.py migrate blog zero       # unapply all blog migrations
```

- Most schema operations reverse automatically (`AddField` reverses to `RemoveField`).
- `RunPython` and `RunSQL` reverse only if you gave them a reverse step.
- Reversing a `RemoveField` brings back the column, but **not the data** that was in it.

> [!warning]
> Reversing is for development and for deployment rollbacks of recent, simple changes. Treat the reverse of a destructive migration as "the structure comes back, the data does not". A backup is your real undo.

---

## 8. Working in a Team

### 8.1 Rules that prevent most problems

| Rule | Reason |
|---|---|
| Commit migration files to version control | They are part of the codebase. Everyone must run the same history |
| Never edit a migration that has been applied elsewhere | Other databases already ran the old version and will not re-run it |
| Never delete an applied migration to "clean up" | Databases that applied it still expect it to exist |
| Review generated migrations before committing | Check for accidental renames, drops and wrong defaults |
| One logical change per migration | Easier to review and to roll back |
| Run `makemigrations --check` in CI | Catches model changes committed without a migration |
| Run `migrate` as part of every deploy | Code and schema must match |

Editing a migration is fine **only** if it has never left your machine. In that case you can delete it and regenerate it.

### 8.2 Conflicts: two migrations with the same parent

Two developers each add `0003_...` on their own branches. After merging, the graph has two leaf nodes:

```mermaid
flowchart LR
    A["0002"] --> B["0003_add_status (dev A)"]
    A --> C["0003_add_cover (dev B)"]
    B --> D["0004_merge"]
    C --> D
```

`migrate` stops with:

```text
CommandError: Conflicting migrations detected; multiple leaf nodes in the migration graph
```

Fix it by creating a merge migration:

```bash
python manage.py makemigrations --merge
```

If the two changes touch different things, the merge migration is empty and just joins the branches. If they touch the same field, resolve that by hand.

### 8.3 Squashing

Over time an app collects dozens of migrations. You can combine a range into one:

```bash
python manage.py squashmigrations blog 0001 0010
```

The squashed file records which migrations it replaces. Keep the old files until every database has applied them, then remove the old files and the `replaces` line. Squashing is housekeeping, not something to do in a hurry.

---

## 9. Migrations in Production

### 9.1 Deployment order

1. Back up the database.
2. Deploy the new code to a place where it is not yet serving traffic (or put up a maintenance page for risky changes).
3. Run `python manage.py migrate`.
4. Start or switch to the new code.

### 9.2 Transactions

On PostgreSQL and SQLite, each migration runs inside a transaction. If it fails halfway, the changes roll back and the migration is not recorded as applied. MySQL cannot roll back schema changes, so a failure there can leave a half-applied migration that you need to fix by hand.

### 9.3 Large tables and locks

Some schema changes lock the table while they run, which blocks reads or writes on a busy site.

- Adding an index to a large PostgreSQL table: use `AddIndexConcurrently` from `django.contrib.postgres.operations`, and set `atomic = False` on the migration.
- Adding a column with a default, or altering a column type, may rewrite the table on some databases. Test against a copy of production data.
- Do big backfills in batches, outside one giant transaction.

### 9.4 Zero-downtime changes: expand and contract

During a deploy, old and new code can run at the same time. A migration that removes or renames a column breaks the old code instantly. Split the change over several releases:

| Release | Step |
|---|---|
| 1 (expand) | Add the new column as nullable. Code writes to both old and new |
| 2 | Backfill old rows. Code reads from the new column |
| 3 (contract) | Stop using the old column. Then remove it in a later migration |

This is more work than a single `RenameField`, and it is only needed for sites that cannot afford downtime. For a learning project, a plain rename is fine.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `no such table: blog_post` / `relation "blog_post" does not exist` | Migration not applied | `python manage.py migrate` |
| `no such column: blog_post.status` | Model changed, migration missing or not applied | `makemigrations` then `migrate` |
| `No changes detected` after editing a model | App not in `INSTALLED_APPS`, wrong file saved, or no `migrations/` package | Check settings. Run `makemigrations blog` with the app name |
| `table "blog_post" already exists` | Table was created some other way, or the `django_migrations` record is lost | Use `migrate --fake-initial` or `migrate blog 0001 --fake` if you are sure the schema matches |
| `InconsistentMigrationHistory` | A migration was applied before one of its dependencies (often after swapping the user model late) | In development, recreate the database. In production, fix the history deliberately |
| `Conflicting migrations detected` | Two leaf nodes | `makemigrations --merge` |
| `You are trying to add a non-nullable field` | Existing rows need a value | See section 5.1 |
| `IntegrityError: UNIQUE constraint failed` during migrate | Duplicate data before adding `unique=True` | Clean the data first |
| Migration runs forever or locks the site | Large table rewrite or lock | See section 9.3 |

### 10.1 `--fake`

`--fake` records a migration as applied **without running it**. It exists for the rare case where the schema is already correct but Django's record is not (for example, adopting an existing database). Used carelessly it creates exactly the mismatch migrations are meant to prevent.

### 10.2 Starting over in development

While you are the only user of a throwaway SQLite database, you can reset freely:

```bash
# Windows PowerShell / macOS / Linux, from the project root
# 1. delete db.sqlite3
# 2. delete the numbered files in each app's migrations/ (keep __init__.py)
python manage.py makemigrations
python manage.py migrate
```

> [!danger]
> Do this only on a database with no data you care about and migrations nobody else has applied. Never do it on a shared or production project.

---

## 11. Migrations and Tests

When you run the test suite, Django creates a fresh test database and applies all migrations to it. This means:

- A broken migration shows up as a failing test run.
- A long migration history makes tests start more slowly. Squashing helps.
- Data migrations also run in the test database, so heavy backfills slow tests down.

---

## 12. Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Changing models and forgetting `makemigrations` | `no such column` errors at runtime | Run both commands after every model change |
| Running `makemigrations` but not `migrate` | Files exist, database unchanged | Run `migrate` |
| Not committing migration files | Teammates and servers have no history | Commit them. Do not git-ignore `migrations/` |
| Editing an applied migration | Other databases never see the edit | Add a new migration instead |
| Deleting migrations that production already applied | History mismatch | Keep them or squash properly |
| Importing the real model inside `RunPython` | Breaks when the model changes later | `apps.get_model()` |
| No reverse function on `RunPython` | Cannot migrate backwards | Add one or `RunPython.noop` |
| Answering "no" to a rename prompt | Column and data are dropped | Answer "yes" when it is a rename |
| Renaming and altering a field in one step | Detected as remove plus add | Two migrations |
| Mixing schema and data changes in one file | Transaction errors on PostgreSQL | Separate files |
| Adding `unique=True` to a populated column | Migration fails | Three-step pattern |
| Applying a migration to production untested | Surprise locks, failures, data loss | Rehearse on a copy of production data |
| Using `--fake` to silence an error | Schema and records disagree | Find the real cause |
| Ignoring merge conflicts in the migration graph | `migrate` refuses to run | `makemigrations --merge` |

---

## 13. Practice Exercises

- Create the `Post` model, run `makemigrations blog`, then open `0001_initial.py` and identify `dependencies`, `operations` and each field.
- Run `sqlmigrate blog 0001` and match each model option to a SQL clause.
- Run `showmigrations` before and after `migrate`, and note the difference. Then open `db.sqlite3` and look at the `django_migrations` table.
- Add a nullable `subtitle` field, migrate, then change it to required with a default. Compare the two generated migrations.
- Rename `body` to `content`. Answer "yes" to the prompt, then check the migration uses `RenameField`.
- Create several posts, then add a unique `slug` using the three-step pattern from section 5.4. Confirm no data is lost.
- Write a data migration that sets every post's title to title case, with a working reverse function or `noop`.
- Migrate backwards to `0001` with `migrate blog 0001`, check the table with a SQLite browser, then migrate forwards again.
- Create two branches in git that each add a different field, merge them, and resolve the conflict with `makemigrations --merge`.
- Add `makemigrations --check --dry-run` to a shell script or CI step and watch it fail after an unmigrated model change.

---

## 14. Resources

- Django docs, Migrations topic guide: https://docs.djangoproject.com/en/5.2/topics/migrations/
- Django docs, Migration operations reference: https://docs.djangoproject.com/en/5.2/ref/migration-operations/
- Django docs, How to write database migrations: https://docs.djangoproject.com/en/5.2/howto/writing-migrations/
- Django docs, `django-admin` commands (`makemigrations`, `migrate`, `sqlmigrate`, `showmigrations`, `squashmigrations`): https://docs.djangoproject.com/en/5.2/ref/django-admin/
- Django docs, PostgreSQL-specific migration operations: https://docs.djangoproject.com/en/5.2/ref/contrib/postgres/operations/
- Django docs, Writing your first app, part 2: https://docs.djangoproject.com/en/5.2/intro/tutorial02/
- Django docs, Database schema editor: https://docs.djangoproject.com/en/5.2/ref/schema-editor/

---

## Summary

> [!success] Key takeaways
> - A migration is a versioned, reviewable step that moves the database schema toward what your models describe. The loop is edit models, `makemigrations`, review, `migrate`.
> - Django records applied migrations in the `django_migrations` table, and orders them using a dependency graph that can span apps.
> - Use `showmigrations`, `sqlmigrate` and `migrate --plan` to see what is happening before you change a database.
> - Changing a table with data needs thought. Adding a required field needs a default. Making a column unique or non-null on existing rows needs the add-nullable, backfill, then alter pattern.
> - Answer "yes" to rename prompts to keep data, and do not combine a rename with other changes to that field.
> - Data migrations use `RunPython` with `apps.get_model`, never the real model. Always supply a reverse function or `noop`. Keep schema and data changes in separate files.
> - Commit migrations, never edit one that has been applied elsewhere, resolve graph conflicts with `makemigrations --merge`, and check for missing migrations in CI.
> - In production, back up first, run `migrate` on every deploy, watch for table locks on big tables, and use expand and contract for changes that cannot have downtime.

---