> [!abstract] Goal
> Choose the right DRF endpoint abstraction — `APIView`, generic views, or `ViewSet` — and use routers to create consistent URL patterns without hiding important behaviour.

---
## 1. Endpoint Abstraction Choices

`APIView` offers explicit HTTP methods and full control. Generic views combine common CRUD behaviour with queryset and serializer attributes. `ViewSet` groups actions around a resource and routers generate standard routes. Choose the least abstract option that stays clear and allows authorization to be explicit.

| Tool | Good for |
|---|---|
| `@api_view` | Small function endpoint |
| `APIView` | Custom method-by-method behaviour |
| `ListAPIView`, `CreateAPIView`, etc. | Focused standard CRUD endpoint |
| `ModelViewSet` | Standard CRUD resource with router |
| `SimpleRouter` | Automatic list/detail route registration |

> [!note] Running example
> Build a published `Post` read API in `blog`. No schema changes.

---

## 2. Core Mechanics: Generic List and Detail

```python
# blog/api_views.py
from rest_framework.generics import ListAPIView, RetrieveAPIView
from rest_framework.permissions import AllowAny

from .models import Post
from .serializers import PostSerializer


class PostListApiView(ListAPIView):
    serializer_class = PostSerializer
    permission_classes = [AllowAny]

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")


class PostDetailApiView(RetrieveAPIView):
    serializer_class = PostSerializer
    permission_classes = [AllowAny]
    lookup_field = "slug"

    def get_queryset(self):
        return Post.objects.filter(status="published")
```

```python
# blog/api_urls.py
from django.urls import path
from .api_views import PostDetailApiView, PostListApiView

urlpatterns = [
    path("posts/", PostListApiView.as_view(), name="api-post-list"),
    path("posts/<slug:slug>/", PostDetailApiView.as_view(), name="api-post-detail"),
]
```

> [!important]
> `get_queryset()` is the natural place to enforce visibility and ownership. Do not expose `Post.objects.all()` by accident.

---

## 3. ModelViewSet and Router

```python
# blog/api_views.py
from rest_framework.viewsets import ModelViewSet


class PostViewSet(ModelViewSet):
    serializer_class = PostSerializer

    def get_queryset(self):
        return Post.objects.filter(status="published").order_by("-published_at")

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)
```

```python
# blog/api_urls.py
from rest_framework.routers import SimpleRouter

router = SimpleRouter()
router.register("posts", PostViewSet, basename="post")
urlpatterns = router.urls
```

`ModelViewSet` supplies list, retrieve, create, update, partial update, and destroy actions. Restrict methods with narrower mixins or `http_method_names` if the resource should be read-only.

---

## 4. Wrong and Right

```python
# WRONG: unrestricted ViewSet returns every record and allows all CRUD methods
class PostViewSet(ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer
```

```python
# RIGHT: scope data and customize trusted ownership on creation
class PostViewSet(ModelViewSet):
    serializer_class = PostSerializer

    def get_queryset(self):
        return Post.objects.filter(author=self.request.user)

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)
```

> [!warning]
> Routers generate routes, not security. A router-backed viewset still needs permissions, queryset scoping, and serializer field controls.

---

## 5. Decision and Testing

Use APIView for unusual workflows, generics for standard single-purpose endpoints, and ViewSets when resource CRUD operations share policies and serializers. Test every action the router exposes, including detail routes and methods users should not have.

```python
from rest_framework.test import APITestCase
from rest_framework.reverse import reverse


class PostViewSetTests(APITestCase):
    def test_post_collection_is_available(self):
        response = self.client.get(reverse("post-list"))
        self.assertEqual(response.status_code, 200)
```

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| `ModelViewSet` for one read-only endpoint | Unneeded write surface | Use `ListAPIView` / `ReadOnlyModelViewSet` |
| Forgetting router `basename` with dynamic queryset | Router cannot infer model name | Set `basename` explicitly |
| Assuming router secures views | Unauthorized CRUD exposed | Add permission classes and scoped queryset |
| Overriding `get_queryset()` without filtering | Data leak | Filter by status, owner, or role explicitly |

---

## 7. Practice and Resources

- Implement the same list endpoint as APIView and generic view; compare clarity.
- Register a ViewSet and enumerate router URLs; disable methods you do not need.
- DRF docs: [APIView](https://www.django-rest-framework.org/api-guide/views/)
- DRF docs: [Generic views](https://www.django-rest-framework.org/api-guide/generic-views/)
- DRF docs: [ViewSets and routers](https://www.django-rest-framework.org/api-guide/viewsets/)

---

## Summary

> [!success] Key takeaways
> - APIView maximizes control; generics reuse focused CRUD; ViewSets bundle resource actions.
> - Routers generate URLs but do not add authorization.
> - Scope querysets and set trusted fields in `perform_create()`.
> - Expose only the HTTP actions the resource needs.
> - Test all generated actions and access boundaries.
> - Next: Note 05 configures session, token, and JWT authentication.
