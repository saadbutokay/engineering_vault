> [!abstract] Goal
> Use Django Channels and ASGI to accept WebSocket connections, authenticate users, authorize room membership, and broadcast events through a production channel layer.

---

## 1. What Channels Adds

WebSockets provide a persistent, bidirectional connection: client and server can send messages at any time. Django Channels extends ASGI with routing, consumers, and channel layers. A channel layer coordinates events between processes; Redis is a common production backend. A WebSocket connection must be authenticated and authorized just like an HTTP endpoint.

| Term | Meaning |
|---|---|
| Consumer | Async or sync handler for a connection scope |
| ASGI application | Routes HTTP and WebSocket protocols |
| Channel layer | Inter-process event broadcast mechanism |
| Group | Named set of channels for fan-out |

> [!note] Running example
> Add a `post.<id>` live-update group in `blog`. No model changes.

---

## 2. Core Mechanics: Consumer and Routing

Install compatible `channels` and `channels-redis` versions per official docs. Configure ASGI and Redis layer in the project's settings.

```python
# blog/consumers.py
import json
from channels.generic.websocket import AsyncWebsocketConsumer


class PostUpdatesConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        user = self.scope["user"]
        if not user.is_authenticated:
            await self.close(code=4401)
            return
        self.group_name = f"post.{self.scope['url_route']['kwargs']['post_id']}"
        await self.channel_layer.group_add(self.group_name, self.channel_name)
        await self.accept()

    async def disconnect(self, close_code):
        if hasattr(self, "group_name"):
            await self.channel_layer.group_discard(self.group_name, self.channel_name)

    async def post_update(self, event):
        await self.send(text_data=json.dumps(event["payload"]))
```

```python
# blog/routing.py
from django.urls import path
from .consumers import PostUpdatesConsumer

websocket_urlpatterns = [
    path("ws/posts/<int:post_id>/", PostUpdatesConsumer.as_asgi()),
]
```

The consumer above demonstrates authenticated connection only; production must also verify that the user can view the specific post before joining its group.

> [!important]
> Group names are not authorization. Check permission/ownership before subscribing, and validate every incoming client message.

---

## 3. ASGI Protocol Routing

Use `ProtocolTypeRouter` with Django HTTP application and WebSocket URL routing. Wrap the WebSocket route in `AuthMiddlewareStack` for session-based identity; configure origin validation (such as `AllowedHostsOriginValidator`) and use HTTPS/WSS in production. Follow the Channels version's current deployment docs.

---

## 4. Wrong and Right

```python
# WRONG: any authenticated user can subscribe to any private post ID
await self.channel_layer.group_add(f"post.{post_id}", self.channel_name)
```

```python
# RIGHT: verify access before joining the post group
post = await database_sync_to_async(get_post_for_user)(post_id, self.scope["user"])
if post is None:
    await self.close(code=4403)
    return
```

> [!warning]
> WebSocket messages do not automatically receive Django CSRF protection like cookie-authenticated HTTP forms. Validate origin, authenticate the connection, authorize each channel, and validate message content.

---

## 5. Testing and Common Mistakes

Use `WebsocketCommunicator` to test connect, disconnect, rejection, and message delivery. Test cross-user room access and verify Redis channel layer works across processes.

| Mistake | Fix |
|---|---|
| In-memory channel layer in production | Use Redis-backed channel layer |
| No origin validation | Use Channels origin validators and HTTPS |
| Trusting group name as secret | Enforce membership authorization |
| Skipping disconnect cleanup | Discard channel from groups |
| Broadcasting sensitive payloads | Minimize payload and scope group membership |

---

## 6. Practice and Resources

- Build a post-update stream and test authenticated access with WebsocketCommunicator.
- Attempt to connect as a user who cannot view the post; assert rejection.
- Channels docs: [Introduction](https://channels.readthedocs.io/en/stable/introduction.html)
- Channels docs: [Authentication](https://channels.readthedocs.io/en/stable/topics/authentication.html)
- Channels docs: [Channel layers](https://channels.readthedocs.io/en/stable/topics/channel_layers.html)

---

## Summary

> [!success] Key takeaways
> - WebSockets are persistent and bidirectional; Channels integrates them through ASGI.
> - Authenticate and authorize connections and messages; group names are not security.
> - Use origin validation and a shared Redis channel layer in production.
> - Test connection rejection, authorization, and multi-process delivery.
> - Next: Note 08 sends email through Celery instead of blocking a request.
