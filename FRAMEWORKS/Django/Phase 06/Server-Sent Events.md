> [!abstract] Goal
> Understand SSE as a lightweight, server-to-client streaming option, implement a basic Django streaming response, and account for authentication, reconnection, buffering, and deployment limits.

---

## 1. What SSE Is

Server-Sent Events keep an HTTP response open and stream event text from server to browser. The browser's `EventSource` reconnects automatically and supports event IDs. SSE is one-way (server to client), unlike WebSockets, which are bidirectional. It is suitable for progress, notifications, and feeds when client-to-server messages can use ordinary HTTP requests.

| Feature | SSE | WebSocket |
|---|---|---|
| Direction | Server to client | Bidirectional |
| Transport | Long-lived HTTP response | WebSocket protocol |
| Browser reconnect | Built into EventSource | Application-specific |
| Typical use | Progress and notifications | Chat and interactive sessions |

> [!note] Running example
> Stream progress events from a Django view. No schema changes.

---

## 2. Core Mechanics: Streaming Response

```python
# blog/views.py
import json
import time
from django.http import StreamingHttpResponse


def progress_stream(request):
    def events():
        for percent in (0, 25, 50, 75, 100):
            payload = json.dumps({"percent": percent})
            yield f"event: progress\ndata: {payload}\n\n"
            time.sleep(1)  # demo only; blocking generator occupies a worker/thread

    response = StreamingHttpResponse(events(), content_type="text/event-stream")
    response["Cache-Control"] = "no-cache"
    response["X-Accel-Buffering"] = "no"
    return response
```

```javascript
const source = new EventSource("/progress/");
source.addEventListener("progress", (event) => {
  const data = JSON.parse(event.data);
  console.log(data.percent);
});
```

The basic example demonstrates framing only. Production streams should be driven by real events, avoid blocking sleeps, send keepalives where needed, authorize the connection, and coordinate proxy buffering and timeouts.

> [!important]
> A streaming response occupies resources for the connection lifetime. For many concurrent clients, verify server/proxy support and capacity; consider Channels or a managed event service.

---

## 3. SSE Event Format

Each event is UTF-8 text with fields such as `data:`, optional `event:`, `id:`, and `retry:`; a blank line terminates an event. Avoid sending secrets because browser code can inspect the stream. Native `EventSource` does not support arbitrary authorization headers; use same-origin secure cookies or an appropriate client strategy.

---

## 4. Wrong and Right

```python
# WRONG: infinite blocking loop without heartbeat, authorization, or shutdown behaviour
while True:
    yield "data: update\n\n"
    time.sleep(1)
```

```python
# RIGHT: bounded demonstration; production uses a cancellable event source and async-capable infrastructure
for update in event_source:
    yield format_sse(update)
```

> [!warning]
> Reverse proxies may buffer or terminate streams. Configure and test the complete path; a successful local response does not prove production streaming works.

---

## 5. Testing and Common Mistakes

Test content type, event framing, authorization, client disconnect handling, and reconnection/event IDs. Use integration tests through the actual proxy for buffering and timeout behaviour.

| Mistake | Fix |
|---|---|
| Using SSE for client-to-server messages | Use normal HTTP POST or WebSockets |
| Blocking generator sleeps | Use async/event-driven source; provision suitable server |
| Proxy buffers stream | Disable buffering where appropriate and verify end-to-end |
| No access check | Authenticate and authorize stream subscription |
| Unbounded per-client resources | Set limits, heartbeat, cleanup, and capacity planning |

---

## 6. Practice and Resources

- Build a same-origin progress stream and confirm incremental browser events.
- Test disconnect/reconnect through staging proxy.
- MDN: [Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- Django docs: [StreamingHttpResponse](https://docs.djangoproject.com/en/5.2/ref/request-response/#streaminghttpresponse-objects)

---

## Summary

> [!success] Key takeaways
> - SSE streams server-to-client events over HTTP; WebSockets support two-way messages.
> - `StreamingHttpResponse` is a basic mechanism, not a full high-scale event architecture.
> - Plan authentication, reconnects, buffering, timeouts, and resource use.
> - Test the real proxy and server path.
> - Next: Note 10 combines a background task and live progress update.
