> [!abstract] Goal
> Compare shared-schema, schema-per-tenant, and database-per-tenant strategies, and design tenant resolution, queryset isolation, and operational controls to prevent cross-tenant data exposure.


---

## 1. What Multi-Tenancy Means

Multi-tenancy serves multiple customer organizations from one application while isolating their data and configuration. Shared-schema tenancy adds a tenant foreign key to rows; schema-per-tenant and database-per-tenant provide different isolation and operational trade-offs. No strategy is secure by default: every request path, background job, admin, cache key, and export must preserve tenant context.

| Strategy | Strength | Cost |
|---|---|---|
| Shared schema + tenant FK | Simple operations and migrations | Application must enforce isolation everywhere |
| Schema per tenant | Stronger namespace separation | Migration and connection complexity |
| Database per tenant | Isolation and restore flexibility | Higher operational overhead |

> [!note] Running example
> Add tenant ownership to an app's records conceptually. Tenant schema/migration package selection is outside this note.

---

## 2. Core Mechanics: Shared-Schema Scoping

```python
# blog/models.py
class Tenant(models.Model):
    name = models.CharField(max_length=200)


class Post(models.Model):
    tenant = models.ForeignKey(Tenant, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
```

```python
# blog/views.py
from django.shortcuts import get_object_or_404


def tenant_posts(request):
    tenant = request.tenant  # Set by trusted tenant-resolution middleware
    return Post.objects.filter(tenant=tenant)


def tenant_post_detail(request, pk):
    return get_object_or_404(Post, pk=pk, tenant=request.tenant)
```

Resolve tenant from a verified hostname, authenticated membership, or another trusted mapping. Do not trust a client-provided tenant ID as proof of membership.

> [!important]
> Tenant isolation is an authorization boundary. Scope every query and write, including admin, API, Celery jobs, cache entries, search indexes, and exports.

---

## 3. Tenant Context Across Systems

Include tenant identity in cache keys, task payloads, audit logs, search documents, and storage paths. Background tasks must re-check tenant ownership and not rely on request-local middleware state. Database constraints can reinforce tenant uniqueness and relationships but do not replace application authorization.

---

## 4. Wrong and Right

```python
# WRONG: fetch globally and trust submitted tenant value
post = get_object_or_404(Post, pk=pk)
post.tenant_id = request.data["tenant_id"]
```

```python
# RIGHT: scope by trusted tenant context and validate membership
post = get_object_or_404(Post, pk=pk, tenant=request.tenant)
```

> [!danger]
> A missing tenant filter can expose one customer's data to another. Test cross-tenant access for every endpoint and background job; do not rely on UI hiding.

---

## 5. Testing and Common Mistakes

Create at least two tenants in tests and attempt cross-tenant list, detail, update, delete, admin, and export requests. Test tenant switching and custom domains. Review every new query for tenant scope.

| Mistake | Fix |
|---|---|
| Trust tenant ID from request | Resolve from trusted host/membership |
| Scope reads but not writes | Apply tenant checks to create/update/delete |
| Cache keys omit tenant | Include tenant identifier in cache namespace |
| Celery tasks lack tenant context | Pass tenant ID explicitly and revalidate |
| Admin bypasses isolation | Provide tenant-aware admin/queryset policies |

---

## 6. Practice and Resources

- Add shared-schema tenant FK and scoped query methods.
- Write cross-tenant API tests covering list and object routes.
- OWASP: [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- Django docs: [Database routing](https://docs.djangoproject.com/en/5.2/topics/db/multi-db/)

---

## Summary

> [!success] Key takeaways
> - Multi-tenancy requires explicit isolation across every system boundary.
> - Shared schema is operationally simple but depends on correct tenant scoping.
> - Resolve tenant context from trusted information, not arbitrary client IDs.
> - Carry tenant context into tasks, cache, search, storage, and admin.
> - Test with multiple tenants and adversarial cross-tenant requests.
> - Next: Note 06 follows a request and query through Django internals.
