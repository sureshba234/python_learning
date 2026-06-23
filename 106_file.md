<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Asyncio Tasks and Futures

## Introduction

Asyncio tasks and futures are foundational constructs in Python's asynchronous programming model, enabling non-blocking concurrent execution of code. Tasks represent scheduled executions of coroutines, while Futures are low-level objects representing eventual results. Understanding their interplay is critical for building efficient, scalable async applications .

***

## Tasks

### What is a Task

A **Task** is a higher-level wrapper around a coroutine that schedules its execution on an asyncio event loop. It encapsulates the coroutine's state, manages its lifecycle, and provides methods to interact with its result or cancellation status. Tasks are essential for running coroutines concurrently .

### Task Lifecycle

1. **Creation**: A task is created using `asyncio.create_task()` or `asyncio.ensure_future()`.
2. **Scheduling**: The event loop schedules the task for execution.
3. **Execution**: The coroutine runs until it hits an `await`, yielding control back to the loop.
4. **Completion**: The coroutine finishes, returning a result or raising an exception.
5. **Cleanup**: The task is marked as done, and its result/exception becomes accessible.

### Task States

| State | Description |
| :-- | :-- |
| `PENDING` | Task is created but not yet executed |
| `RUNNING` | Task is currently being executed by the event loop |
| `DONE` | Task has completed (successfully or with error) |

A task transitions from `PENDING` → `RUNNING` → `DONE` automatically .

***

## Creating Tasks

### `create_task()`

```python
import asyncio

async def my_coro():
    return 42

task = asyncio.create_task(my_coro())
```

- **Purpose**: Schedules a coroutine for execution and returns a `Task`.
- **Requirement**: Must be called within an async context (e.g., inside another coroutine or `asyncio.run()`).
- **Advantage**: More explicit and preferred in modern asyncio code .


### `ensure_future()`

```python
task = asyncio.ensure_future(my_coro())
```

- **Purpose**: Accepts a coroutine, future, or task and ensures it's wrapped as a `Future`/`Task`.
- **Flexibility**: Can be called outside async contexts (e.g., in regular functions).
- **Legacy**: Older API; `create_task()` is generally preferred now .

***

## Task Management

### `cancel()`

```python
task.cancel()
```

- Sends a cancellation request to the task.
- The task receives a `CancelledError` at the next `await`.
- Use `try/except asyncio.CancelledError` to handle cleanup gracefully .


### `done()`

```python
if task.done():
    print("Task completed")
```

- Returns `True` if the task is in the `DONE` state.
- Useful for checking completion without blocking .


### `result()`

```python
try:
    value = task.result()
except asyncio.CancelledError:
    ...
except Exception as e:
    ...
```

- Returns the coroutine's return value if done successfully.
- Raises `CancelledError` if cancelled, or the original exception if it failed .


### `exception()`

```python
exc = task.exception()
```

- Returns the exception raised by the task, or `None` if no exception.
- Does not raise the exception (unlike `result()`) .

***

## Futures

### What is a Future

A **Future** is a low-level object representing an eventual result of an asynchronous operation. It acts as a promise: code can `await` it, and later set its result or exception manually. Tasks are a specialized subclass of Futures .

### Internal Behavior

- Futures are managed by the event loop.
- They support callbacks via `add_callback()`.
- When awaited, they pause the coroutine until the result is set.
- Results are set using `set_result()` or errors via `set_exception()` .


### Future States

Same as tasks: `PENDING`, `RUNNING`, `DONE`.

***

## Task vs Future

| Aspect | Task | Future |
| :-- | :-- | :-- |
| **Creation** | Automatically schedules coroutine | Result set manually |
| **Usage** | High-level, coroutine wrapper | Low-level, for custom async ops |
| **API** | `create_task()`, `ensure_future()` | `Future()`, `set_result()` |
| **Subclass** | `Task` is a subclass of `Future` | Base class |
| **Best For** | Running coroutines | Integrating with external APIs |

Tasks are preferred for running coroutines; Futures are for custom asynchronous interfaces .

***

## Scheduling Tasks

Tasks are automatically scheduled on the event loop upon creation. You can also schedule them explicitly:

```python
loop = asyncio.get_event_loop()
task = loop.create_task(my_coro())
```

Or use `asyncio.run_coroutine_threadsafe()` for cross-thread scheduling .

***

## Background Tasks

Background tasks run independently without direct await:

```python
async def background():
    while True:
        await asyncio.sleep(1)
        print("Heartbeat")

task = asyncio.create_task(background())
# Do not await; let it run in background
```

- Use for monitoring, logging, or periodic cleanup.
- Ensure proper cancellation on app shutdown .

***

## Waiting for Tasks

### `await task`

```python
result = await task
```

- Blocks until task completes.
- Returns result or raises exception.


### `asyncio.wait()`

```python
done, pending = await asyncio.wait([task1, task2], timeout=5)
```

- Waits for multiple tasks.
- Returns done and pending sets.


### `asyncio.gather()`

```python
results = await asyncio.gather(task1, task2, return_exceptions=True)
```

- Aggregates results from multiple tasks.
- `return_exceptions=True` prevents early failure .

***

## Task Monitoring

Monitor task progress using:

```python
import asyncio

async def monitor(tasks):
    for t in tasks:
        while not t.done():
            await asyncio.sleep(0.5)
            print(f"Task {t.get_name()}: {t.get_state()}")
```

- Use `get_name()`, `get_state()`, `done()`, `exception()` for inspection .

***

## Handling Results

```python
try:
    result = await task
    print("Success:", result)
except asyncio.CancelledError:
    print("Cancelled")
except Exception as e:
    print("Error:", e)
```

- Always handle `CancelledError` explicitly.
- Use `return_exceptions=True` in `gather()` to collect all results .

***

## Error Propagation

- Exceptions in tasks propagate to the `await` point.
- Unawaited tasks that raise exceptions log warnings on cleanup.
- Use `try/except` inside coroutines or handle at `await` .

***

## Memory Considerations

- **Unawaited tasks**: Can accumulate and cause memory leaks.
- **Long-running background tasks**: Must be cancelled on shutdown.
- **Cyclic references**: Avoid storing task references in coroutines indefinitely.
- Use `task.cancel()` and `await task` to ensure cleanup .

***

## Advanced Examples

### Concurrent API Calls

```python
import asyncio
import aiohttp

async def fetch(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.text()

urls = ["https://api.example.com/1", "https://api.example.com/2"]
tasks = [asyncio.create_task(fetch(u)) for u in urls]
results = await asyncio.gather(*tasks)
```


### Task with Timeout

```python
try:
    result = await asyncio.wait_for(task, timeout=5)
except asyncio.TimeoutError:
    task.cancel()
    print("Timeout")
```


### Graceful Shutdown

```python
async def main():
    task = asyncio.create_task(background())
    await asyncio.sleep(10)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("Background stopped")

asyncio.run(main())
```


***

## Best Practices

| Practice | Reason |
| :-- | :-- |
| Use `create_task()` over `ensure_future()` | More explicit, modern API |
| Always await or gather tasks | Prevent unawaited task warnings |
| Handle `CancelledError` | Enable graceful cleanup |
| Cancel background tasks on shutdown | Avoid memory leaks |
| Use `return_exceptions=True` in `gather()` | Collect all results, not just first error |
| Name tasks with `get_name()` | Improve debugging and monitoring |


***

## Interview Questions

1. **What is the difference between a Task and a Future?**
2. **How do you cancel a task, and what happens inside the coroutine?**
3. **Explain `asyncio.gather()` vs `asyncio.wait()`**.
4. **What happens if you don't await a task that raises an exception?**
5. **How do you handle timeouts for async tasks?**
6. **Why is it important to cancel background tasks on shutdown?**
7. **What is `CancelledError`, and when is it raised?**
8. **How can you monitor task progress in asyncio?**

***

## Exercises

1. Create two tasks that sleep for different durations and gather their results.
2. Write a background task that logs every 2 seconds. Cancel it after 10 seconds.
3. Use `wait_for()` to timeout a task that sleeps for 10 seconds.
4. Create tasks that raise exceptions and use `gather(return_exceptions=True)` to collect them.
5. Implement a task monitor that prints state changes every 0.5 seconds.

***

## Summary

Asyncio tasks and futures empower Python developers to write non-blocking, concurrent code efficiently. Tasks automate coroutine scheduling and lifecycle management, while futures provide a low-level mechanism for custom asynchronous operations. Mastering task creation, cancellation, error handling, and monitoring is essential for building robust async applications. Following best practices—like always awaiting tasks, handling `CancelledError`, and cleaning up background tasks—prevents common pitfalls such as memory leaks and unhandled exceptions.

