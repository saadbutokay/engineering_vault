> [!abstract] Goal
> Prepare Django applications for translated text and locale-specific formatting using translation functions, message catalogs, language preferences, and localized dates/numbers.


---

## 1. i18n and l10n

Internationalization (i18n) makes text and formats adaptable to multiple locales. Localization (l10n) supplies language-specific translations, date formats, number formats, and conventions. Django uses gettext message catalogs and locale middleware. Translation and locale are not only template concerns: forms, emails, APIs, URLs, and database content choices matter too.

| Term | Meaning |
|---|---|
| `gettext` / `_` | Mark text for translation |
| `LocaleMiddleware` | Select active language from request/preferences |
| `makemessages` | Extract marked strings to PO catalogs |
| `compilemessages` | Compile catalogs for runtime |
| `USE_L10N` | Localization behaviour (settings evolve by Django version) |

> [!note] Running example
> Translate labels in `blog` and add language support settings. No schema changes.

---

## 2. Core Mechanics: Mark Text and Configure

```python
# blog/forms.py
from django import forms
from django.utils.translation import gettext_lazy as _


class ContactForm(forms.Form):
    subject = forms.CharField(label=_("Subject"))
```

```python
# config/settings.py
from django.utils.translation import gettext_lazy as _

LANGUAGE_CODE = "en"
LANGUAGES = [("en", _("English")), ("fr", _("French"))]
MIDDLEWARE = [
    # SessionMiddleware must precede LocaleMiddleware.
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.locale.LocaleMiddleware",
    # CommonMiddleware and remaining middleware
]
```

Create catalogs with `django-admin makemessages -l fr`, translate `.po` files, then run `django-admin compilemessages`. Confirm gettext tooling is installed in build environments.

> [!important]
> Mark user-visible strings in Python and templates; do not translate user-generated content automatically or translate database values used as stable identifiers.

---

## 3. Pluralization and Context

Use `ngettext` for singular/plural forms and contextual translation (`pgettext`) when the same word has different meanings. Keep interpolation safe and provide translators with context. Localize date/number presentation while storing timestamps consistently (typically UTC-aware datetimes).

---

## 4. Wrong and Right

```python
# WRONG: concatenate translated fragments and make grammar impossible to translate
message = _( "You have ") + str(count) + _(" posts")
```

```python
# RIGHT: use plural-aware translation with interpolation
message = ngettext("You have %(count)s post", "You have %(count)s posts", count) % {"count": count}
```

> [!warning]
> Do not expose translation keys as business logic. Language selection and translated labels are presentation concerns; stored codes should remain stable.

---

## 5. Testing and Common Mistakes

Test key localized pages under at least one non-default language, verify language negotiation and fallback, and avoid asserting translated text in every unrelated functional test.

| Mistake | Fix |
|---|---|
| Missing middleware order | Session before LocaleMiddleware |
| String concatenation | Use plural/context-aware translation functions |
| Forget compilemessages | Compile catalogs during build/deploy |
| Localize stored machine identifiers | Store stable codes; translate labels |
| Assume timezone equals language | Configure locale and timezone separately |

---

## 6. Practice and Resources

- Translate a form label and a plural message into a second language.
- Verify locale date/number formatting while timestamps remain timezone-aware.
- Django docs: [Internationalization and localization](https://docs.djangoproject.com/en/5.2/topics/i18n/)
- Django docs: [Translation functions](https://docs.djangoproject.com/en/5.2/topics/i18n/translation/)

---

## Summary

> [!success] Key takeaways
> - i18n prepares text and behaviour for localization; l10n supplies locale-specific presentation.
> - Mark strings, extract catalogs, translate, and compile messages.
> - Use plural/context translation APIs and preserve stable machine codes.
> - Locale and timezone are separate configuration concerns.
> - Test language negotiation and fallback.
> - Next: Note 10 packages reusable Django apps for installation elsewhere.
