> [!abstract] Goal
> Use `Serializer` and `ModelSerializer` to validate incoming API data and convert model instances into stable, explicit representations, including controlled nested data.

---

## 1. What Serializers Do

A serializer converts complex Python objects into primitive data suitable for rendering and validates primitive input before creating or updating objects. A plain `Serializer` defines every field and operation explicitly; `ModelSerializer` derives fields and basic create/update behaviour from a model. Neither removes the need to choose safe writable fields.

| Term | Meaning |
|---|---|
| `serializer.data` | Validated output representation |
| `serializer.is_valid()` | Runs deserialization and validation |
| `validated_data` | Type-converted input, available after valid result |
| `errors` | Field and non-field validation errors |
| `many=True` | Serialize a collection |

> [!note] Running example
> Build `PostSerializer` for the `Post` model. No schema changes.

---

## 2. Core Mechanics: ModelSerializer

```python
# blog/serializers.py
from rest_framework import serializers

from .models import Post


class PostSerializer(serializers.ModelSerializer):
    author = serializers.StringRelatedField(read_only=True)

    class Meta:
        model = Post
        fields = ["id", "title", "slug", "body", "status", "author", "published_at"]
        read_only_fields = ["id", "author", "published_at"]
```

```python
# Create flow
serializer = PostSerializer(data=request.data)
serializer.is_valid(raise_exception=True)
post = serializer.save(author=request.user)
```

What the code above does:

- `Meta.fields` is an allowlist for public API output and input.
- `read_only_fields` prevents clients from assigning protected values.
- `save(author=...)` injects trusted server-side ownership after validation.

> [!important]
> Never accept `author`, `owner`, or permission-related fields from untrusted input unless the API explicitly authorizes that assignment.

---

## 3. Plain Serializer and Custom Validation

```python
class ContactSerializer(serializers.Serializer):
    email = serializers.EmailField()
    message = serializers.CharField(max_length=2000)

    def validate_message(self, value):
        if "spam" in value.lower():
            raise serializers.ValidationError("Message contains a prohibited term.")
        return value

    def validate(self, attrs):
        if attrs["email"].endswith(".invalid"):
            raise serializers.ValidationError({"email": "Unsupported email domain."})
        return attrs
```

Use `validate_<field>()` for one field and `validate()` for cross-field rules. Validators should be deterministic and avoid side effects.

---

## 4. Nested Serializers

```python
class CommentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Comment
        fields = ["id", "body", "author"]
        read_only_fields = ["id", "author"]


class PostDetailSerializer(serializers.ModelSerializer):
    comments = CommentSerializer(many=True, read_only=True)

    class Meta:
        model = Post
        fields = ["id", "title", "body", "comments"]
```

Nested read-only representation is straightforward. Writable nested input requires explicit `create()`/`update()` semantics, transaction handling, and decisions about deletion and ownership; do not assume `ModelSerializer` saves nested objects automatically.

---

## 5. Wrong and Right

```python
# WRONG: all model fields exposed, including future sensitive fields
class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = "__all__"
```

```python
# RIGHT: explicitly allow public fields and mark protected ones read-only
class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ["id", "title", "slug", "body", "status"]
        read_only_fields = ["id"]
```

> [!warning]
> `fields="__all__"` silently expands the API whenever the model changes. A private model field can become public without any API code change.

---

## 6. Testing Serializers

```python
from rest_framework.test import APISimpleTestCase


class ContactSerializerTests(APISimpleTestCase):
    def test_invalid_email_is_rejected(self):
        serializer = ContactSerializer(data={"email": "bad", "message": "Hello"})
        self.assertFalse(serializer.is_valid())
        self.assertIn("email", serializer.errors)
```

Test valid and invalid data, read-only field behaviour, nested output, and owner assignment in the view. Assert error keys rather than brittle full message text.

---

## 7. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Not calling `is_valid()` | Invalid input reaches save | Validate before `save()` |
| Accessing `validated_data` before validation | Attribute/error misuse | Call `is_valid()` first |
| Exposing `fields="__all__"` | Sensitive fields leak later | Explicit field allowlist |
| Assuming nested writes are automatic | Child rows not saved or inconsistent | Implement explicit nested save logic |
| Accepting owner from request | User forges ownership | Set owner from authenticated request |

---

## 8. Practice and Resources

- Create a `ModelSerializer` with explicit read-only fields; test forged owner input.
- Add nested read-only comments, then decide what a safe writable nested contract would require.
- DRF docs: [Serializers](https://www.django-rest-framework.org/api-guide/serializers/)
- DRF docs: [Nested relationships](https://www.django-rest-framework.org/api-guide/relations/#nested-relationships)

---

## Summary

> [!success] Key takeaways
> - Serializers transform output and validate input.
> - Use explicit field allowlists; mark server-owned values read-only.
> - `is_valid()` must precede access to `validated_data` or `save()`.
> - Nested reads are simple; nested writes need explicit transaction and lifecycle rules.
> - Test validation, read-only fields, and ownership assignment.
> - Next: Note 04 compares APIView, generics, ViewSets, and routers.
