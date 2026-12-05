**Asynchronous programming and concurrency are software design techniques** that allow an application to handle multiple tasks overlapping in time without getting stuck waiting. First popularized in modern web development to solve slow network bottlenecks, these models let a program pause a task that is waiting for outside data (like a database query or API call) and switch to another active task. Because this eliminates idle waiting time, it dramatically boosts application speed and scalability, making it essential for building high-performance servers, real-time apps, and responsive user interfaces.

**Target model:** Event-driven async/await.

---
## Phase 0: Foundations (2 to 3 days)

- I/O-bound vs CPU-bound workloads
- Concurrency vs parallelism
- Blocking vs non-blocking calls
- Processes vs threads at the OS level
- The GIL: what it protects, what it limits, and the free-threaded build in Python 3.13+
- Race conditions, deadlocks, and starvation
- Measuring first: `time.perf_counter`, basic profiling

## Phase 1: Threading (4 to 5 days)

- `threading.Thread`, `join`, daemon threads
- Shared state problems and `Lock`, `RLock`, `Event`, `Condition`, `Semaphore`
- `queue.Queue` for the producer-consumer pattern
- `concurrent.futures.ThreadPoolExecutor`, `Future`, `as_completed`
- Thread-safety rules of thumb
- Project: a multi-threaded file downloader

## Phase 2: Multiprocessing (4 to 5 days)

- `multiprocessing.Process`, `Pool`, `Queue`, `Pipe`
- `ProcessPoolExecutor`
- Pickling limits and the `if __name__ == "__main__"` guard
- Shared memory (`multiprocessing.shared_memory`, `Value`, `Array`)
- Fork vs spawn start methods
- Project: parallel image or data processing

## Phase 3: asyncio core

- Event loop concept
- `async def`, `await`, coroutines vs tasks vs futures
- `asyncio.run`, `create_task`, `gather`, `sleep`
- Timeouts: `asyncio.timeout`, `wait_for`
- Common mistake: calling blocking code inside a coroutine
- Project: concurrent API caller

## Phase 4: asyncio intermediate

- `asyncio.TaskGroup` and structured concurrency
- Cancellation and `CancelledError` handling
- `asyncio.Semaphore`, `Lock`, `Event`, `Queue`
- Async context managers and `async for`
- Async generators
- Bridging worlds: `asyncio.to_thread`, `loop.run_in_executor`
- Project: async producer-consumer pipeline

## Phase 5: Async I/O in practice

- HTTP: `httpx` or `aiohttp`
- Streams and raw sockets: `asyncio.open_connection`, `start_server`
- Files: `aiofiles`
- Databases: `asyncpg`, async SQLAlchemy
- WebSockets basics
- Project: async web scraper with rate limiting, or a tiny chat server

## Phase 6: Production patterns

- Bounded concurrency and backpressure
- Retries with exponential backoff and jitter
- Graceful shutdown and signal handling
- Logging in concurrent code
- Testing with `pytest-asyncio`
- Debug mode: `PYTHONASYNCIODEBUG=1`, slow-callback warnings
- Avoiding common pitfalls: forgotten awaits, orphaned tasks, swallowed exceptions

## Phase 7: Advanced topics (optional)

- `anyio` and `trio`
- `contextvars` for request-scoped state
- `uvloop`
- Free-threaded Python experiments
- Profiling concurrent programs
- Combining asyncio with process pools

## Phase 8: Bridge to frameworks

- ASGI vs WSGI
- Starlette and FastAPI request lifecycle
- Django async views and their caveats
- Background work: Celery, ARQ, or task queues

## Choosing the right tool

|Workload|Best fit|Reason|
|---|---|---|
|Many network calls, thousands of connections|asyncio|Cheap tasks, single thread, no lock overhead|
|Blocking libraries with I/O|threads|Works with code that cannot be made async|
|Heavy computation|processes|Avoids the GIL, uses all cores|
|Mixed workload|asyncio plus executors|Event loop coordinates, pools do blocking work|