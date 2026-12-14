> [!abstract] Goal
> Choose between server-driven HTML with HTMX and Alpine.js or a separate React/Vue frontend consuming a Django API, accounting for complexity, deployment, authentication, and accessibility.

---

## 1. Two Integration Models

HTMX enhances server-rendered pages by requesting HTML fragments for interactions; Alpine.js adds lightweight client-side behaviour. React/Vue SPAs render a separate client app that typically consumes a REST API. Neither approach is universally superior. Choose based on interaction complexity, team skills, SEO needs, deployment topology, and API reuse.

| Model | Strength | Cost |
|---|---|---|
| Django templates + HTMX | Fast server-driven workflow and simple deployment | HTML fragments and progressive-enhancement discipline |
| HTMX + Alpine | Small client-side interactions without full SPA | Must manage state carefully across server/client |
| React/Vue SPA + DRF API | Rich client UX and independent frontend lifecycle | API auth, CORS, build/deploy, duplicated validation/state |

> [!note] Running example
> Add inline post editing in `blog`. No schema changes.

---

## 2. Core Mechanics: HTMX Fragment

```html
{# blog/templates/blog/post_row.html #}
<tr id="post-{{ post.pk }}">
    <td>{{ post.title }}</td>
    <td><button hx-get="{% url 'post-edit-fragment' post.pk %}"
                hx-target="#post-{{ post.pk }}" hx-swap="outerHTML">Edit</button></td>
</tr>
```

The server returns an HTML fragment for the target. Validate and authorize the request exactly as for a full page; HTMX headers are not authentication. Keep forms accessible and functional without JavaScript where practical.

---

## 3. SPA API Boundary

A React/Vue frontend usually consumes DRF endpoints. Decide cookie/session vs token auth, CORS and CSRF policy, API versioning, error schema, and deployment origin. A same-site deployment can simplify cookie security; cross-origin credentialed requests require exact CORS/CSRF configuration.

---

## 4. Wrong and Right

```html
{# WRONG: treat HX-Request as proof user may edit the post #}
{% if request.headers.HX-Request %}...{% endif %}
```

```python
# RIGHT: authorize on the server regardless of frontend request style
post = get_object_or_404(Post.objects.filter(author=request.user), pk=pk)
```

> [!warning]
> Frontend choice does not change the trust boundary. Browser state, hidden buttons, and custom headers are user-controlled.

---

## 5. Testing and Common Mistakes

Test full-page and fragment responses, authorization, keyboard/accessibility behaviour, and API contracts. Avoid tests tied only to exact frontend implementation details.

| Mistake | Fix |
|---|---|
| Separate SPA without API contract | Define versioned API and schema |
| Cross-origin cookies without CSRF plan | Design session/CSRF/CORS together |
| HTMX header used as permission | Enforce server-side authorization |
| Duplicate validation in client only | Validate again on Django server |
| Fragment inaccessible without JS | Provide progressive enhancement where practical |

---

## 6. Practice and Resources

- Implement one HTMX edit interaction and test the fragment endpoint's permission rules.
- Compare deployment and auth complexity with a small React/Vue client.
- HTMX: [Documentation](https://htmx.org/docs/)
- Alpine.js: [Documentation](https://alpinejs.dev/start-here)
- React: [Documentation](https://react.dev/learn)
- Vue: [Documentation](https://vuejs.org/guide/)

---

## Summary

> [!success] Key takeaways
> - HTMX keeps most rendering server-side; SPA clients consume explicit APIs.
> - Choose based on UX needs, team capability, deployment, and API reuse.
> - Authentication, authorization, CSRF, and validation remain server responsibilities.
> - Test fragments and full-page/API contracts, including accessibility.
> - No frontend header or hidden control proves a request is trusted.
> - Next: Note 12 explores Django source and contribution workflows.
