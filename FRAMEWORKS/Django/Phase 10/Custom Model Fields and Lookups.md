> [!abstract] Goal
> Extend Django's ORM with a custom model field or lookup only when built-in fields and expressions cannot represent a repeated domain requirement cleanly.

---

## 1. Extension Cost

A custom field maps a Python value to database storage and participates in migrations, forms, and serialization. A custom lookup adds query syntax to a field type. These extensions become long-lived schema and compatibility contracts, so prefer built-in fields, validators, database constraints, and expressions when they suffice.

| Extension | Responsibility |
|---|---|
| Custom field | Python/database conversion and migration serialization |
| Custom lookup | SQL expression for a query operation |
| Custom transform | Convert a field expression before another lookup |

> [!note] Running example
> Illustrate a reusable normalized text lookup for `Post.title`. No schema change for lookup only.

---

## 2. Core Mechanics: Custom Lookup Shape

```python
# blog/lookups.py
from django.db.models import Lookup, CharField
from django.db.models.functions import Lower


@CharField.register_lookup
class CaseInsensitiveExact(Lookup):
    lookup_name = "iexact_custom"

    def as_sql(self, compiler, connection):
        lhs, lhs_params = compiler.compile(Lower(self.lhs))
        rhs, rhs_params = self.process_rhs(compiler, connection)
        return f"{lhs} = LOWER({rhs})", lhs_params + rhs_params
```

Register lookups early, for example in `AppConfig.ready()`, while avoiding database access at import time. The SQL compiler and backend differences make this advanced code; rely on parameterized expression APIs and test all supported database backends.

> [!important]
> Never interpolate user-controlled SQL into `as_sql()`. Return SQL structure from trusted code and bind values through parameters.

---

## 3. Custom Field Requirements

A custom field must define database type/conversion behaviour and serialize correctly into migrations (`deconstruct()`). If it changes storage schema, write migrations and test schema editor behaviour. Custom fields should be stable and documented before publishing a reusable app.

---

## 4. Wrong and Right

```python
# WRONG: interpolate lookup value directly into SQL string
return f"{lhs} = '{user_value}'", []
```

```python
# RIGHT: use compiler expressions and parameters for values
lhs, lhs_params = compiler.compile(self.lhs)
rhs, rhs_params = self.process_rhs(compiler, connection)
return f"{lhs} = {rhs}", lhs_params + rhs_params
```

> [!warning]
> ORM extension bugs can cause SQL injection, backend incompatibility, and migration breakage. Build only for a real repeated requirement and test against supported database backends.

---

## 5. Testing and Common Mistakes

Test query results, generated SQL parameters, migration serialization, and supported backend behaviour. Use Django's ORM expression APIs rather than hand-building SQL where possible.

| Mistake | Fix |
|---|---|
| Custom field duplicates `SlugField`/built-in | Prefer built-in field or validator |
| Missing migration serialization | Implement and test `deconstruct()` |
| SQL interpolation | Bind values via ORM/compiler params |
| Register lookup in request path | Register once at app initialization |
| Only test SQLite | Test all supported production backends |

---

## 6. Practice and Resources

- Write a custom lookup and test result plus query parameters.
- Create a custom field only if a domain value truly requires custom DB conversion; test makemigrations round-trip.
- Django docs: [Custom model fields](https://docs.djangoproject.com/en/5.2/howto/custom-model-fields/)
- Django docs: [Custom lookups](https://docs.djangoproject.com/en/5.2/howto/custom-lookups/)
- Django docs: [Query expressions](https://docs.djangoproject.com/en/5.2/ref/models/expressions/)

---

## Summary

> [!success] Key takeaways
> - Prefer built-in fields and expressions unless a repeated domain need justifies extension.
> - Custom fields must serialize reliably into migrations.
> - Custom lookup SQL must parameterize values and be backend-aware.
> - Register extensions during app setup, not per request.
> - Test migrations, SQL, and every supported database backend.
> - Next: Note 05 addresses isolation and ownership in multi-tenant systems.
