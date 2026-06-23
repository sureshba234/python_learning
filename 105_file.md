<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Asyncio Event Loop Deep Dive

A comprehensive guide to understanding the Python asyncio event loop internals, architecture, lifecycle, and best practices for building high-performance asynchronous applications.

***

## Event Loop Architecture

### Components

The asyncio event loop is composed of several critical internal components:


| Component | Purpose |
| :-- | :-- |
| **Task Queue** | Holds scheduled callbacks and tasks ready for execution |
| **Selector/Proactor** | I/O multiplexing mechanism (select/poll/epoll/kqueue on Linux/macOS, Proactor on Windows) |
| **Timer Queue** | Manages delayed callbacks and scheduled execution |
| **Ready Queue** | Tasks whose I/O operations have completed |
| **Coroutine Scheduler** | Tracks and switches between running coroutines |
| **Exception Handler** | Handles exceptions from callbacks and tasks |

### Internal Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    EVENT LOOP CYCLE                          │
├─────────────────────────────────────────────────────────────┤
│  1. Process Timer Queue → Execute expired timers            │
│  2. Process Ready Queue → Execute completed I/O callbacks   │
│  3. Call Selector.poll() → Wait for I/O events (blocking)   │
│  4. Process I/O events → Schedule ready callbacks           │
│  5. Run Task Queue → Execute scheduled callbacks (1 iteration)│
│  6. Repeat until loop stopped or all tasks complete          │
└─────────────────────────────────────────────────────────────┘
```

The event loop runs in a continuous cycle, processing scheduled callbacks, handling I/O events via the selector, and managing timers. Each iteration executes one "tick" of the loop.

***

## Event Loop Lifecycle

### Creation

```python
import asyncio

# Method 1: Using asyncio.new_event_loop()
loop = asyncio.new_event_loop()

# Method 2: Using asyncio.get_event_loop() (deprecated in Python 3.10+)
loop = asyncio.get_event_loop()

# Method 3: Using asyncio.run() (recommended for Python 3.7+)
asyncio.run(my_coroutine())  # Creates and manages loop automatically
```

When created, the event loop initializes:

- Empty task queue
- Empty timer queue
- Selector/proactor instance
- Exception handler (default)
- Debug mode flags (if enabled)


### Running

```python
loop.run_until_complete(my_coroutine())
# or
loop.run_forever()
```

During execution:

- The loop enters a running state (`_running = True`)
- Coroutines are scheduled as tasks
- I/O operations are registered with the selector
- The loop blocks on `selector.poll()` waiting for events


### Stopping

```python
loop.stop()  # Stops the loop after current iteration
```

Calling `stop()`:

- Sets `_running = False`
- Does not immediately terminate; completes current iteration
- Returns control to caller after current batch of callbacks


### Closing

```python
loop.close()  # Permanently closes the loop
```

Closing:

- Cleans up all resources (selectors, file descriptors)
- Sets `_closed = True`
- Prevents any further operations on the loop
- Must be called to avoid resource leaks

```python
# Complete lifecycle example
loop = asyncio.new_event_loop()
try:
    loop.run_until_complete(my_coroutine())
finally:
    loop.close()
```


***

## Loop APIs

### get_running_loop()

```python
import asyncio

async def my_func():
    loop = asyncio.get_running_loop()
    print(f"Running loop: {loop}")
    return loop

asyncio.run(my_func())
```

- Returns the event loop running in the current thread
- **Only works inside a running coroutine** or callback
- Raises `RuntimeError` if no loop is running
- Preferred over `get_event_loop()` in async code


### get_event_loop()

```python
import asyncio

# Deprecated in Python 3.10+ for concurrent use
loop = asyncio.get_event_loop()
```

- Returns the event loop for the current thread
- In Python 3.10+, raises `RuntimeError` if no loop exists
- Uses per-thread loop policy
- **Not recommended** for modern async code; use `get_running_loop()`


### new_event_loop()

```python
import asyncio

loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)
```

- Creates a new event loop instance
- Does not set it as the current loop
- Must be paired with `set_event_loop()` if you want to use it
- Useful for creating multiple loops or custom loop management


### set_event_loop()

```python
import asyncio

loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)

# Now get_event_loop() returns this loop
current = asyncio.get_event_loop()
assert current is loop
```

- Sets the event loop for the current thread
- Used by the loop policy
- Essential for manual loop management
- Thread-specific (each thread has its own loop)

***

## Scheduling

### call_soon()

```python
import asyncio

loop = asyncio.new_event_loop()

def callback(arg):
    print(f"Called with: {arg}")

# Schedule callback to run soon (next iteration)
loop.call_soon(callback, "argument")

loop.run_until_complete(asyncio.sleep(0))
loop.close()
```

- Schedules callback for **immediate execution** in next loop iteration
- No delay; runs before I/O events
- Returns a `Handle` object
- Thread-safe (can be called from other threads)


### call_later()

```python
import asyncio

loop = asyncio.new_event_loop()

def delayed_callback():
    print("Called after delay")

# Schedule callback after 1 second
handle = loop.call_later(1.0, delayed_callback)

# Can cancel before execution
# handle.cancel()

loop.run_until_complete(asyncio.sleep(2))
loop.close()
```

- Schedules callback after **specified delay** (seconds)
- Returns a `Handle` object
- Can be cancelled with `handle.cancel()`
- Uses timer queue internally


### call_at()

```python
import asyncio

loop = asyncio.new_event_loop()

def at_callback():
    print("Called at specific time")

# Get current time and schedule for 1 second later
when = loop.time() + 1.0
handle = loop.call_at(when, at_callback)

loop.run_until_complete(asyncio.sleep(2))
loop.close()
```

- Schedules callback at **specific absolute time** (loop.time())
- `loop.time()` returns monotonic clock (seconds since loop start)
- Returns a `Handle` object
- More precise than `call_later()` for coordinated scheduling

***

## Timers

### Delayed Callbacks

Timers in asyncio are managed through the timer queue:

```python
import asyncio

async def timer_example():
    loop = asyncio.get_running_loop()
    
    # Schedule Multiple timers
    loop.call_later(2.0, lambda: print("2 seconds"))
    loop.call_later(1.0, lambda: print("1 second"))
    loop.call_later(3.0, lambda: print("3 seconds"))
    
    # Wait for all timers to execute
    await asyncio.sleep(3.5)

asyncio.run(timer_example())
```

Timer implementation details:

- Stored in a **heap** for O(1) access to earliest timer
- Sorted by expiration time
- Expired timers moved to ready queue each iteration


### Scheduled Execution

```python
import asyncio

async def scheduled_task(name, delay):
    print(f"{name}: starting")
    await asyncio.sleep(delay)
    print(f"{name}: completed after {delay}s")

async def scheduled_execution():
    # Schedule multiple tasks
    tasks = [
        scheduled_task("Task A", 1.0),
        scheduled_task("Task B", 0.5),
        scheduled_task("Task C", 2.0),
    ]
    
    # Execute all concurrently
    await asyncio.gather(*tasks)

asyncio.run(scheduled_execution())
```

Key differences:

- `call_later()`/`call_at()` → **callbacks** (synchronous)
- `asyncio.sleep()` → **coroutine** (async, can be awaited)
- `asyncio.gather()` → **concurrent execution** of multiple coroutines

***

## Running Coroutines

### run_until_complete()

```python
import asyncio

async def my_coroutine():
    await asyncio.sleep(1)
    return "result"

loop = asyncio.new_event_loop()
try:
    result = loop.run_until_complete(my_coroutine())
    print(f"Result: {result}")
finally:
    loop.close()
```

- Blocks until coroutine completes
- Returns coroutine's result
- Stops loop after completion (does not close)
- Can raise exceptions from coroutine
- **Legacy approach**; prefer `asyncio.run()`


### asyncio.run()

```python
import asyncio

async def my_coroutine():
    await asyncio.sleep(1)
    return "result"

# Modern, recommended approach
result = asyncio.run(my_coroutine())
print(f"Result: {result}")
```

Features:

- **Creates** new event loop automatically
- **Runs** coroutine until completion
- **Closes** loop after completion (with cleanup)
- Handles exceptions gracefully
- Sets up signal handlers
- Configures debug mode if `debug=True`
- Available since Python 3.7

```python
# With debug mode
asyncio.run(my_coroutine(), debug=True)
```


***

## Custom Event Loops

You can create custom event loops by subclassing `asyncio.BaseEventLoop`:

```python
import asyncio
import selectors

class CustomEventLoop(asyncio.SelectorEventLoop):
    """Custom event loop with custom selector"""
    
    def __init__(self, selector=None):
        if selector is None:
            selector = selectors.SelectSelector()
        super().__init__(selector)
    
    def custom_method(self):
        print("Custom loop method")

# Usage
loop = CustomEventLoop()
asyncio.set_event_loop(loop)

async def custom_test():
    loop = asyncio.get_running_loop()
    loop.custom_method()

loop.run_until_complete(custom_test())
loop.close()
```

When creating custom loops:

- Must implement all abstract methods from `BaseEventLoop`
- Typically subclass `SelectorEventLoop` for I/O support
- Used for specialized scheduling or testing scenarios
- Rarely needed in production code

***

## Selector-Based Loops

Python supports multiple selector implementations:


| Selector | Platform | Performance |
| :-- | :-- | :-- |
| `select.select()` | All | Poor (1024 FD limit) |
| `selectors.PollSelector` | All | Good |
| `selectors.EpollSelector` | Linux | Best (epoll) |
| `selectors.KqueueSelector` | macOS/BSD | Best (kqueue) |

```python
import asyncio
import selectors

# Force specific selector
loop = asyncio.SelectorEventLoop(selectors.EpollSelector())
asyncio.set_event_loop(loop)

async def selector_test():
    loop = asyncio.get_running_loop()
    print(f"Selector: {loop._selector}")

loop.run_until_complete(selector_test())
loop.close()
```

Automatic selection (Python chooses best available):

- Linux: `EpollSelector`
- macOS: `KqueueSelector`
- Windows: `ProactorEventLoop` (default)
- Others: `PollSelector`

***

## Proactor Event Loop

Windows default (since Python 3.8):

```python
import asyncio

# Create Proactor loop explicitly
loop = asyncio.ProactorEventLoop()
asyncio.set_event_loop(loop)

async def proactor_test():
    print("Running on Proactor loop")
    await asyncio.sleep(0.1)

loop.run_until_complete(proactor_test())
loop.close()
```

Key characteristics:

- Uses **Windows I/O Completion Ports** (IOCP)
- Asynchronous I/O via overlapped operations
- Better performance for high-concurrency on Windows
- Required for `asyncio.openssl()` on Windows
- Not available on non-Windows platforms

Proactor vs Selector:

- **Selector**: Poll-based, blocking I/O wait
- **Proactor**: Completion-based, non-blocking I/O

***

## Platform Differences

### Linux

```python
import asyncio
import selectors

# Default: EpollSelector
loop = asyncio.new_event_loop()
print(f"Selector type: {type(loop._selector)}")  # EpollSelector
loop.close()
```

- Uses **epoll** (event poll)
- Extremely efficient for many file descriptors
- O(1) complexity for register/unregister
- Default: `asyncio.SelectorEventLoop` with `EpollSelector`


### macOS

```python
import asyncio
import selectors

# Default: KqueueSelector
loop = asyncio.new_event_loop()
print(f"Selector type: {type(loop._selector)}")  # KqueueSelector
loop.close()
```

- Uses **kqueue** (kernel queue)
- Similar performance to epoll
- Default: `asyncio.SelectorEventLoop` with `KqueueSelector`


### Windows

```python
import asyncio

# Default: ProactorEventLoop (Python 3.8+)
loop = asyncio.new_event_loop()
print(f"Loop type: {type(loop)}")  # ProactorEventLoop
loop.close()
```

- Uses **ProactorEventLoop** (IOCP)
- Selector-based loop available but not default
- Requires `asyncio.WindowsSelectorEventLoop` for selector mode
- Better for high-concurrency sockets

```python
# Use selector on Windows (if needed)
loop = asyncio.WindowsSelectorEventLoop()
asyncio.set_event_loop(loop)
```


***

## Debug Mode

Enable debug mode for detailed internal logging:

```python
import asyncio
import time

async def debug_example():
    loop = asyncio.get_running_loop()
    
    # Check debug mode
    print(f"Debug mode: {loop.get_debug()}")
    
    # Slow callback warning
    await asyncio.sleep(0.1)

# Enable debug mode
asyncio.run(debug_example(), debug=True)
```

Debug mode features:

- **Slow callback warnings** (>100ms by default)
- **IO call tracing**
- **Task scheduling traces**
- **Exception context enhancement**
- Set via `loop.set_debug(True)` or `asyncio.run(..., debug=True)`

```python
# Customize slow callback threshold
loop = asyncio.new_event_loop()
loop.set_debug(True)
loop.slow_callback_duration = 0.5  # 500ms

async def slow_callback():
    time.sleep(0.6)  # Will trigger warning

loop.run_until_complete(slow_callback())
loop.close()
```


***

## Internal Scheduling Mechanisms

### Task Queue Implementation

```python
import asyncio

async def scheduling_demo():
    loop = asyncio.get_running_loop()
    
    # Schedule callbacks in order
    loop.call_soon(lambda: print("3rd"))
    loop.call_soon(lambda: print("2nd"))
    loop.call_soon(lambda: print("1st"))
    
    # Execution order: FIFO
    await asyncio.sleep(0)

asyncio.run(scheduling_demo())
```

Internal mechanisms:

- **Task Queue**: Linked list for O(1) enqueue/dequeue
- **Timer Queue**: Heap for O(1) min extraction
- **Ready Queue**: Set for I/O-completed tasks
- **Scheduling Order**:

1. Timers (expired first)
2. Ready (I/O completed)
3. Task queue (FIFO)


### Coroutine State Machine

```python
import asyncio
import inspect

async def coroutine STATES():
    coro = coroutine_STATES()
    
    print(f"State: {inspect.getcoroutinestate(coro)}")  # CREATED
    task = asyncio.create_task(coro)
    print(f"State: {inspect.getcoroutinestate(coro)}")  # PENDING
    
    await asyncio.sleep(0.1)
    print(f"State: {inspect.getcoroutinestate(coro)}")  # RUNNING (during await)

asyncio.run(coroutine_STATES())
```

Coroutine states:

- `CREATED`: Coroutine object created, not scheduled
- `PENDING`: Scheduled as task, waiting to run
- `RUNNING`: Currently executing
- `DONE`: Completed (with result or exception)
- `CLOSED`: Resource cleaned up

***

## Best Practices

### 1. Use `asyncio.run()` for Entry Points

```python
# ✓ Good
async def main():
    await asyncio.gather(task1(), task2())

asyncio.run(main())

# ✗ Bad (legacy)
loop = asyncio.get_event_loop()
loop.run_until_complete(main())
loop.close()
```


### 2. Never Block the Event Loop

```python
# ✗ Bad - blocks loop
async def blocking_bad():
    time.sleep(1)  # Blocks entire loop!

# ✓ Good - non-blocking
async def blocking_good():
    await asyncio.sleep(1)  # Allows other tasks
```


### 3. Use `get_running_loop()` in Async Code

```python
# ✓ Good
async def use_loop():
    loop = asyncio.get_running_loop()
    loop.call_later(1.0, callback)

# ✗ Bad (deprecated)
async def use_loop_old():
    loop = asyncio.get_event_loop()
```


### 4. Proper Loop Cleanup

```python
# ✓ Good
async def main():
    await some_operation()

try:
    asyncio.run(main())
except KeyboardInterrupt:
    print("Interrupted")
```


### 5. Avoid Nested `run()` Calls

```python
# ✗ Bad - raises RuntimeError
async def inner():
    await asyncio.sleep(0.1)

async def outer():
    asyncio.run(inner())  # ERROR!

# ✓ Good
async def inner():
    await asyncio.sleep(0.1)

async def outer():
    await inner()

asyncio.run(outer())
```


***

## Interview Questions

### Basic Questions

1. **What is an event loop and why is it needed in asyncio?**
    - The event loop manages and schedules asynchronous tasks
    - Enables non-blocking I/O by coordinating task execution
    - Single thread handles multiple concurrent operations
2. **Difference between `get_running_loop()` and `get_event_loop()`?**
    - `get_running_loop()`: Only works when loop is running
    - `get_event_loop()`: Gets per-thread loop (deprecated in 3.10+)
    - Use `get_running_loop()` in async code
3. **How does `asyncio.sleep()` differ from `time.sleep()`?**
    - `asyncio.sleep()`: Non-blocking, allows other tasks
    - `time.sleep()`: Blocks entire thread, stops all tasks

### Intermediate Questions

4. **Explain the event loop iteration cycle**
    - Process timers → Execute expired timers
    - Process ready queue → I/O completed callbacks
    - Call selector.poll() → Block waiting for I/O
    - Process I/O events → Schedule callbacks
    - Run task queue → Execute scheduled callbacks
5. **When would you use `call_later()` vs `asyncio.sleep()`?**
    - `call_later()`: Schedule callback (synchronous)
    - `asyncio.sleep()`: Wait in coroutine (async, awaitable)
    - Use `sleep()` for coroutine delays, `call_later()` for callbacks
6. **How does asyncio handle I/O on different platforms?**
    - Linux: epoll (EpollSelector)
    - macOS: kqueue (KqueueSelector)
    - Windows: IOCP (ProactorEventLoop)
    - Automatic selection of best available

### Advanced Questions

7. **What happens when you call `loop.stop()` vs `loop.close()`?**
    - `stop()`: Stops after current iteration, loop still usable
    - `close()`: Permanently closes, cleans resources, unusable after
8. **Explain how the timer queue is implemented internally**
    - Heap structure for O(1) min access
    - Sorted by expiration time
    - Expired timers moved to ready queue
9. **How would you implement a custom event loop?**
    - Subclass `BaseEventLoop` or `SelectorEventLoop`
    - Implement all abstract methods
    - Provide custom selector or scheduling logic
    - Rarely needed; use for specialized cases

***

## Exercises

### Exercise 1: Basic Event Loop Lifecycle

```python
import asyncio

# Task: Create, run, and close an event loop manually
def exercise1():
    loop = asyncio.new_event_loop()
    
    async def my_task():
        print("Task running")
        await asyncio.sleep(0.1)
        return "completed"
    
    try:
        result = loop.run_until_complete(my_task())
        print(f"Result: {result}")
    finally:
        loop.close()
        print("Loop closed")

exercise1()
```


### Exercise 2: Scheduled Callbacks

```python
import asyncio

# Task: Schedule callbacks using call_soon, call_later, call_at
def exercise2():
    loop = asyncio.new_event_loop()
    
    results = []
    
    def callback1():
        results.append("soon")
        print("call_soon executed")
    
    def callback2():
        results.append("later")
        print("call_later executed")
    
    def callback3():
        results.append("at")
        print("call_at executed")
    
    loop.call_soon(callback1)
    loop.call_later(0.2, callback2)
    loop.call_at(loop.time() + 0.1, callback3)
    
    loop.run_until_complete(asyncio.sleep(0.3))
    loop.close()
    
    print(f"Execution order: {results}")

exercise2()
```


### Exercise 3: Multiple Concurrent Tasks

```python
import asyncio
import time

# Task: Create and manage multiple concurrent tasks
async def exercise3():
    async def task(name, delay):
        print(f"{name}: starting")
        start = time.time()
        await asyncio.sleep(delay)
        print(f"{name}: completed after {time.time() - start:.2f}s")
        return name
    
    tasks = [
        task("A", 0.5),
        task("B", 0.3),
        task("C", 0.7),
    ]
    
    results = await asyncio.gather(*tasks)
    print(f"Completed: {results}")

asyncio.run(exercise3())
```


### Exercise 4: Debug Mode Investigation

```python
import asyncio
import time

# Task: Enable debug mode and observe slow callback warnings
async def exercise4():
    loop = asyncio.get_running_loop()
    loop.slow_callback_duration = 0.1  # 100ms
    
    await asyncio.sleep(0.05)  # Fast
    await asyncio.sleep(0.2)   # Slow (triggers warning)

asyncio.run(exercise4(), debug=True)
```


### Exercise 5: Platform Selector Detection

```python
import asyncio
import selectors

# Task: Detect and display the selector type used
def exercise5():
    loop = asyncio.new_event_loop()
    selector_type = type(loop._selector).__name__
    loop_type = type(loop).__name__
    
    print(f"Loop type: {loop_type}")
    print(f"Selector type: {selector_type}")
    
    loop.close()

exercise5()
```


***

## Summary

The asyncio event loop is the core engine powering Python's asynchronous programming model. Key takeaways:

- **Architecture**: Composed of task queue, timer queue, selector/proactor, and ready queue working together in continuous cycles
- **Lifecycle**: Create → Run → Stop → Close, with proper cleanup essential for resource management
- **APIs**: Use `get_running_loop()` in async code, `asyncio.run()` for entry points
- **Scheduling**: `call_soon()` (immediate), `call_later()` (delay), `call_at()` (absolute time)
- **Platform differences**: Linux (epoll), macOS (kqueue), Windows (Proactor)
- **Best practices**: Never block the loop, use `asyncio.run()`, proper cleanup, avoid nested `run()` calls

Understanding these internals enables you to build efficient, high-performance asynchronous applications and debug complex concurrency issues effectively.

