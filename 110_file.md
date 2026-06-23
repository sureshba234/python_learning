<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Asyncio Error Handling, Cancellation and Debugging

## Exception Handling

Asyncio exceptions work similarly to regular Python exceptions but require special care due to the asynchronous execution model. Exceptions raised in coroutines must be awaited properly to be caught .

```python
import asyncio

async def risky_task():
    await asyncio.sleep(1)
    raise ValueError("Something failed!")

async def main():
    try:
        await risky_task()
    except ValueError as e:
        print(f"Caught exception: {e}")

asyncio.run(main())
```

Key principles:

- Always await coroutines to catch their exceptions
- Use `try-except` blocks around async calls
- Exceptions in background tasks won't propagate unless you await them


## Common Asyncio Exceptions

### CancelledError

`asyncio.CancelledError` is raised when a task is cancelled. This is special because it's used for cancellation propagation and must be handled carefully .

```python
import asyncio

async def long_running():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("Task was cancelled!")
        # Clean up resources here
        raise  # Must re-raise to complete cancellation

async def main():
    task = asyncio.create_task(long_running())
    await asyncio.sleep(1)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("Task cancelled successfully")

asyncio.run(main())
```


### TimeoutError

`asyncio.TimeoutError` is raised when an operation exceeds its timeout limit .

```python
import asyncio

async def slow_operation():
    await asyncio.sleep(10)
    return "Done"

async def main():
    try:
        result = await asyncio.wait_for(slow_operation(), timeout=2.0)
    except asyncio.TimeoutError:
        print("Operation timed out!")

asyncio.run(main())
```


## Cancellation

### Task Cancellation

Task cancellation is the primary mechanism for stopping async operations:

```python
import asyncio

async def cancellable_task():
    try:
        for i in range(10):
            print(f"Working... {i}")
            await asyncio.sleep(1)
    except asyncio.CancelledError:
        print("Task cancelled, cleaning up...")
        raise

async def main():
    task = asyncio.create_task(cancellable_task())
    await asyncio.sleep(3)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("Task successfully cancelled")

asyncio.run(main())
```


### Cooperative Cancellation

Cooperative cancellation means the task must cooperatively respond to cancellation by checking for `CancelledError` and cleaning up:

```python
async def cooperative_cancel():
    try:
        await some_long_operation()
    except asyncio.CancelledError:
        # Clean up resources
        cleanup()
        # Re-raise to complete cancellation
        raise
```

Important: Never swallow `CancelledError` without re-raising it, as this prevents proper cancellation propagation.

## Timeouts

### wait_for()

`asyncio.wait_for()` is the classic way to add timeouts:

```python
import asyncio

async def slow_task():
    await asyncio.sleep(5)
    return "completed"

async def main():
    try:
        result = await asyncio.wait_for(slow_task(), timeout=2.0)
        print(result)
    except asyncio.TimeoutError:
        print("Timed out!")

asyncio.run(main())
```


### timeout()

The `asyncio.timeout()` context manager (Python 3.11+) provides a more modern approach:

```python
import asyncio

async def task():
    await asyncio.sleep(3)
    return "done"

async def main():
    try:
        with asyncio.timeout(2.0):
            result = await task()
            print(result)
    except asyncio.TimeoutError:
        print("Operation timed out")

asyncio.run(main())
```

Benefits of `timeout()`:

- Cleaner syntax with context manager
- Automatically handles timeout scope
- Works with multiple async operations in the same block


## Shielding

### shield()

`asyncio.shield()` protects a task from cancellation:

```python
import asyncio

async def critical_operation():
    print("Starting critical work...")
    await asyncio.sleep(5)
    print("Critical work completed!")
    return "success"

async def main():
    protected = asyncio.shield(critical_operation())
    
    try:
        await asyncio.wait_for(protected, timeout=2.0)
    except asyncio.TimeoutError:
        print("Outer timeout hit, but critical operation continues...")
        # Wait for protected task to complete
        result = await protected
        print(f"Result: {result}")

asyncio.run(main())
```

Key points:

- Shielded tasks ignore cancellation from outside
- You must still await the shielded task to get its result
- Cancellation can still be sent directly to the shielded task


## Error Propagation

Errors in async tasks propagate differently based on how you create and await them:

```python
import asyncio

async def failing_task():
    await asyncio.sleep(1)
    raise RuntimeError("Task failed!")

async def main():
    # Direct await - exception propagates immediately
    try:
        await failing_task()
    except RuntimeError as e:
        print(f"Direct await caught: {e}")
    
    # Task created but not awaited - exception stored in task
    task = asyncio.create_task(failing_task())
    await asyncio.sleep(1.5)
    try:
        await task  # Exception now propagates
    except RuntimeError as e:
        print(f"Task await caught: {e}")

asyncio.run(main())
```

Best practices:

- Always await tasks to catch exceptions
- Use `asyncio.gather()` with `return_exceptions=True` for multiple tasks
- Handle exceptions in background tasks within the task itself


## Retry Strategies

### Basic Retry with Manual Loop

```python
import asyncio
import random

async def retry_operation(operation, max_retries=3, delay=1.0):
    for attempt in range(max_retries):
        try:
            return await operation()
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            print(f"Attempt {attempt + 1} failed: {e}, retrying...")
            await asyncio.sleep(delay * (attempt + 1))  # Exponential backoff

async def unstable_operation():
    if random.random() < 0.7:
        raise ValueError("Random failure")
    return "success"

async def main():
    try:
        result = await retry_operation(unstable_operation)
        print(f"Result: {result}")
    except Exception as e:
        print(f"All retries failed: {e}")

asyncio.run(main())
```


### Using aiohttp-style Retry

```python
async def retry_with_timeout(operation, timeout=5.0, max_retries=3):
    for attempt in range(max_retries):
        try:
            return await asyncio.wait_for(operation(), timeout=timeout)
        except (asyncio.TimeoutError, Exception) as e:
            if attempt == max_retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)  # Exponential backoff
```


## Logging Async Applications

Proper logging in async applications requires attention to task context:

```python
import asyncio
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(task_name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

async def logged_task(name):
    logger.info(f"Task {name} starting")
    try:
        await asyncio.sleep(1)
        logger.info(f"Task {name} completing")
    except Exception as e:
        logger.error(f"Task {name} failed: {e}")
        raise

async def main():
    tasks = [
        logged_task("A"),
        logged_task("B"),
        logged_task("C")
    ]
    await asyncio.gather(*tasks)

asyncio.run(main())
```

Key logging practices:

- Include task names in log messages
- Use structured logging with task context
- Log at appropriate levels (INFO for progress, ERROR for failures)
- Handle exceptions and log them before re-raising


## Debug Mode

Asyncio has a built-in debug mode that adds extra checks and logging:

```python
import asyncio

# Enable debug mode
asyncio.run(main(), debug=True)

# Or set via environment variable
# PYTHONASYNCIODEBUG=1 python script.py
```

Debug mode features:

- Detects slow callbacks (over 100ms)
- Validates task scheduling
- Shows additional error context
- Tracks coroutine creation sites

```python
import asyncio
import time

async def slow_callback():
    await asyncio.sleep(0.2)  # Slow callback

async def main():
    await slow_callback()

# Run with debug mode
asyncio.run(main(), debug=True)
```


## Tracing Tasks

Track task execution and state:

```python
import asyncio
import traceback

class TracedTask:
    def __init__(self, coro, name=None):
        self.coro = coro
        self.name = name or str(coro)
        self.task = None
        self.created_at = None
        self.completed_at = None
        
    def create(self):
        self.created_at = time.time()
        self.task = asyncio.create_task(self.coro)
        self.task.add_done_callback(self._on_done)
        return self.task
    
    def _on_done(self, task):
        self.completed_at = time.time()
        if task.exception():
            print(f"Task {self.name} failed: {task.exception()}")
        else:
            print(f"Task {self.name} completed in {self.completed_at - self.created_at}s")

async def traced_example():
    traced = TracedTask(asyncio.sleep(1), "sleep_task")
    task = traced.create()
    await task

asyncio.run(traced_example())
```


## Detecting Leaks

Common async leak patterns and detection:

```python
import asyncio

async def leak_detector():
    # Check for pending tasks
    pending = asyncio.all_tasks()
    print(f"Pending tasks: {len(pending)}")
    
    # Check for unclosed events
    loop = asyncio.get_event_loop()
    print(f"Task count: {len(asyncio.all_tasks(loop))}")

async def task_with_leak():
    # Common leak: not awaiting a task
    asyncio.create_task(asyncio.sleep(10))  # Lost task!
    await asyncio.sleep(1)

async def main():
    await task_with_leak()
    await leak_detector()

asyncio.run(main())
```

Leak detection strategies:

- Track all created tasks
- Use `asyncio.all_tasks()` to find pending tasks
- Ensure all tasks are awaited or cancelled
- Check for unclosed resources (files, connections)


## Diagnosing Stuck Coroutines

When coroutines get stuck, use these techniques:

```python
import asyncio
import inspect

async def stuck_detector():
    loop = asyncio.get_event_loop()
    
    for task in asyncio.all_tasks(loop):
        if task.done():
            continue
        
        coro = task.coro
        print(f"Task: {task}")
        print(f"Coroutine: {coro}")
        
        # Get coroutine stack
        if inspect.iscoroutine(coro):
            try:
                frame = sys.getframe(0)
                print(f"State: {coro.__name__}")
            except:
                pass

async def potentially_stuck():
    print("Starting...")
    await asyncio.sleep(100)  # Potentially stuck
    print("Done")

async def main():
    task = asyncio.create_task(potentially_stuck())
    await asyncio.sleep(1)
    await stuck_detector()
    task.cancel()

asyncio.run(main())
```

Diagnosis tools:

- `asyncio.all_tasks()` to list all tasks
- `inspect.iscoroutine()` to check coroutine state
- Log task creation and completion points
- Use debug mode to detect slow callbacks


## Production Debugging

Production debugging requires careful strategies:

```python
import asyncio
import logging
import signal

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class ProductionApp:
    def __init__(self):
        self.tasks = []
        self.shutdown = False
        
    async def start_task(self, name, coro):
        task = asyncio.create_task(coro)
        task.add_done_callback(lambda t: self._on_task_done(name, t))
        self.tasks.append((name, task))
        logger.info(f"Started task: {name}")
        return task
    
    def _on_task_done(self, name, task):
        if task.exception():
            logger.error(f"Task {name} failed: {task.exception()}")
        else:
            logger.info(f"Task {name} completed")
    
    async def shutdown(self):
        logger.info("Shutting down...")
        self.shutdown = True
        
        for name, task in self.tasks:
            if not task.done():
                logger.info(f"Cancelling task: {name}")
                task.cancel()
        
        for name, task in self.tasks:
            if not task.done():
                try:
                    await task
                except asyncio.CancelledError:
                    pass
        
        logger.info("Shutdown complete")

async def worker(name):
    app = ProductionApp()
    
    async def work():
        while not app.shutdown:
            logger.info(f"{name} working...")
            await asyncio.sleep(1)
    
    await app.start_task(name, work())
    await asyncio.sleep(3)
    await app.shutdown()

async def main():
    await asyncio.gather(
        worker("worker-1"),
        worker("worker-2")
    )

asyncio.run(main())
```

Production practices:

- Track all tasks explicitly
- Implement proper shutdown handlers
- Log task lifecycle events
- Handle cancellation gracefully
- Use structured logging with context


## Best Practices

### Exception Handling

- Always await coroutines to catch exceptions
- Use `try-except` around async calls
- Handle `CancelledError` carefully—re-raise it


### Cancellation

- Implement cleanup in `CancelledError` handlers
- Never swallow `CancelledError` without re-raising
- Use `shield()` only when truly necessary


### Timeouts

- Prefer `asyncio.timeout()` (Python 3.11+) for cleaner syntax
- Use exponential backoff for retries
- Always handle `TimeoutError`


### Logging

- Include task names in log messages
- Use structured logging with async context
- Log exceptions before re-raising


### Task Management

- Track all created tasks
- Always await or cancel tasks
- Use `asyncio.gather()` with `return_exceptions=True` for multiple tasks


### General

- Enable debug mode in development
- Implement graceful shutdown
- Test cancellation scenarios
- Monitor for pending tasks and leaks


## Interview Questions

1. **How do you catch exceptions from async tasks?**
    - Answer: Always await the task/coroutine. Exceptions only propagate when awaited.
2. **What's the difference between `wait_for()` and `timeout()`?**
    - Answer: `wait_for()` wraps a single coroutine; `timeout()` is a context manager (3.11+) that works with multiple operations in a block.
3. **How do you properly handle `CancelledError`?**
    - Answer: Clean up resources in the handler, then re-raise `CancelledError` to complete cancellation.
4. **When would you use `shield()`?**
    - Answer: When you need a task to continue despite external cancellation (e.g., critical cleanup operations).
5. **How do you detect async task leaks?**
    - Answer: Use `asyncio.all_tasks()` to find pending tasks, track task creation, ensure all tasks are awaited or cancelled.
6. **What is cooperative cancellation?**
    - Answer: Tasks must cooperatively respond to cancellation by catching `CancelledError`, cleaning up, and re-raising it.
7. **How do you implement retry with timeout?**
    - Answer: Combine `wait_for()` or `timeout()` with a retry loop and exponential backoff.
8. **Why is debug mode important in asyncio?**
    - Answer: It detects slow callbacks, validates scheduling, and provides extra error context.

## Exercises

### Exercise 1: Basic Exception Handling

```python
import asyncio

async def divide(a, b):
    await asyncio.sleep(0.1)
    return a / b

async def main():
    # Task: Handle division by zero exception
    try:
        result = await divide(10, 0)
        print(f"Result: {result}")
    except Exception as e:
        print(f"Caught: {e}")

asyncio.run(main())
```


### Exercise 2: Timeout with Retry

```python
import asyncio

async def unstable_api():
    await asyncio.sleep(0.1)
    raise ConnectionError("API failed")

async def retry_with_timeout(operation, timeout=0.5, max_retries=3):
    # Task: Implement retry with timeout and exponential backoff
    pass

async def main():
    try:
        result = await retry_with_timeout(unstable_api)
        print(f"Success: {result}")
    except Exception as e:
        print(f"All retries failed: {e}")

asyncio.run(main())
```


### Exercise 3: Cancellation with Cleanup

```python
import asyncio

async def long_download():
    # Task: Implement cleanup when cancelled
    for i in range(10):
        print(f"Downloading... {i}")
        await asyncio.sleep(0.5)
    return "completed"

async def main():
    task = asyncio.create_task(long_download())
    await asyncio.sleep(1.5)
    task.cancel()
    
    try:
        await task
    except asyncio.CancelledError:
        print("Download cancelled")

asyncio.run(main())
```


### Exercise 4: Shielded Critical Operation

```python
import asyncio

async def critical_cleanup():
    # Task: Make this operation shielded from cancellation
    print("Starting cleanup...")
    await asyncio.sleep(2)
    print("Cleanup complete!")
    return "clean"

async def main():
    # Task: Use shield() to protect cleanup from timeout
    protected = asyncio.shield(critical_cleanup())
    
    try:
        await asyncio.wait_for(protected, timeout=1.0)
    except asyncio.TimeoutError:
        print("Timeout hit, but cleanup continues...")
        result = await protected
        print(f"Result: {result}")

asyncio.run(main())
```


### Exercise 5: Task Leak Detection

```python
import asyncio

async def leaky_function():
    # Task: Identify and fix the leak
    asyncio.create_task(asyncio.sleep(10))  # Lost task!
    await asyncio.sleep(1)

async def main():
    await leaky_function()
    # Task: Check for pending tasks
    pending = asyncio.all_tasks()
    print(f"Pending tasks: {len(pending)}")

asyncio.run(main())
```


***

## Summary

Asyncio error handling and debugging require understanding several key concepts: exceptions must be awaited to propagate, cancellation is cooperative and requires careful `CancelledError` handling, timeouts can be implemented with `wait_for()` or `timeout()`, and `shield()` protects tasks from cancellation. Best practices include always tracking tasks, implementing proper cleanup, using structured logging with task context, enabling debug mode in development, and testing cancellation scenarios. Production systems need explicit task management, graceful shutdown handlers, and leak detection via `asyncio.all_tasks()`. Mastering these patterns ensures reliable, debuggable async applications.

