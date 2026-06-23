<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Asyncio Fundamentals

## Table of Contents

1. [Why Async Programming](#why-async-programming)
    - [Blocking vs Non-Blocking](#blocking-vs-non-blocking)
    - [Synchronous Programming](#synchronous-programming)
    - [Concurrent Programming](#concurrent-programming)
    - [Parallelism vs Concurrency](#parallelism-vs-concurrency)
    - [Event-Driven Architecture](#event-driven-architecture)
2. [Asyncio Overview](#asyncio-overview)
    - [What is asyncio](#what-is-asyncio)
    - [History of asyncio](#history-of-asyncio)
    - [When to use asyncio](#when-to-use-asyncio)
    - [When not to use asyncio](#when-not-to-use-asyncio)
3. [Event Loop Basics](#event-loop-basics)
    - [What is an Event Loop](#what-is-an-event-loop)
    - [How Event Loops Work](#how-event-loops-work)
    - [Event Queue](#event-queue)
    - [Task Scheduling](#task-scheduling)
4. [Coroutines](#coroutines)
    - [async keyword](#async-keyword)
    - [await keyword](#await-keyword)
    - [Coroutine objects](#coroutine-objects)
    - [Coroutine lifecycle](#coroutine-lifecycle)
5. [First Async Programs](#first-async-programs)
    - [Basic examples](#basic-examples)
    - [Multiple coroutines](#multiple-coroutines)
    - [Nested coroutines](#nested-coroutines)
6. [Execution Flow](#execution-flow)
    - [How await pauses execution](#how-await-pauses-execution)
    - [Cooperative multitasking](#cooperative-multitasking)
    - [Context switching](#context-switching)
7. [Common Beginner Mistakes](#common-beginner-mistakes)
8. [Best Practices](#best-practices)
9. [Exercises](#exercises)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)

***

## Why Async Programming

### Blocking vs Non-Blocking

**Blocking operations** halt program execution until the operation completes. Think of it like waiting at a coffee shop counter until your drink is ready before you can do anything else.

**Non-blocking operations** return immediately, allowing the program to continue executing other tasks while the operation completes in the background.

```
Blocking:                    Non-Blocking:
[Start Request]              [Start Request]
[Wait...]                    [Continue Other Work]
[Request Done]               [...doing work...]
[Process Result]             [Request Done]
                             [Process Result]
```


### Synchronous Programming

Synchronous programming executes code sequentially, one statement after another. Each operation must complete before the next begins.

```python
# Synchronous example
result1 = fetch_data("url1")  # Blocks here
result2 = fetch_data("url2")  # Waits for result1 first
result3 = fetch_data("url3")  # Waits for result2 first
```

**Problem**: If each fetch takes 2 seconds, total time = 6 seconds.

### Concurrent Programming

Concurrent programming allows multiple tasks to make progress over time, potentially interleaving their execution. Tasks may not run simultaneously but can switch between each other.

```python
# Concurrent example with asyncio
task1 = asyncio.create_task(fetch_data("url1"))
task2 = asyncio.create_task(fetch_data("url2"))
task3 = asyncio.create_task(fetch_data("url3"))

result1 = await task1  # All tasks run concurrently
result2 = await task2
result3 = await task3
```

**Benefit**: Three 2-second fetches complete in ~2 seconds total, not 6.

### Parallelism vs Concurrency

| Aspect | Concurrency | Parallelism |
| :-- | :-- | :-- |
| **Definition** | Multiple tasks making progress over time | Multiple tasks running simultaneously |
| **Execution** | Interleaved on single thread | Simultaneous on multiple threads/CPUs |
| **Goal** | Handle multiple tasks efficiently | Maximize computational throughput |
| **Python asyncio** | ✅ Yes (single thread) | ❌ No (single thread) |
| **Use Case** | I/O-bound operations | CPU-bound operations |

```
Concurrency:          Parallelism:
[T1 T2 T1 T2 T1]      [T1 T1 T1]
                      [T2 T2 T2]
      ═══════
      Single CPU
      
      ══════ ══════
      CPU 1  CPU 2
```


### Event-Driven Architecture

Event-driven architecture is a programming pattern where the flow of execution is determined by events (messages, user actions, I/O completion). The **event loop** is the central component that:

1. Waits for events
2. Dispatches events to handlers
3. Manages task scheduling
```
┌─────────────────────────────────────┐
│         Event Loop                  │
│  ┌───────────────────────────┐      │
│  │  Event Queue              │      │
│  │  • Task A ready           │      │
│  │  • Task B waiting         │      │
│  │  • I/O complete for C     │      │
│  └───────────────────────────┘      │
│         ▲                           │
│         │ Dispatches                │
│  ┌──────┴──────┬──────┬──────────┐  │
│  │ Handler A  │Handler│ Handler C│  │
│  └────────────┴──────┴──────────┘  │
└─────────────────────────────────────┘
```


***

## Asyncio Overview

### What is asyncio

`asyncio` is Python's built-in library for writing concurrent code using the **async/await** pattern. It provides:

- **Event loop**: The core engine that runs async code
- **Coroutines**: Functions defined with `async def`
- **Tasks**: Wrappers for coroutines that schedule them on the event loop
- **Async I/O**: Non-blocking operations for networking, files, etc.

```python
import asyncio

async def main():
    print("Hello")
    await asyncio.sleep(1)
    print("World")

asyncio.run(main())  # Run the async program
```


### History of asyncio

| Version | Python Version | Key Development |
| :-- | :-- | :-- |
| Early concepts | 2.6-3.3 | `yield from` for generators |
| **PEP 3156** | 3.3 | `asyncio` module introduced (Tulip project) |
| Stabilization | 3.4-3.5 | `async`/`await` keywords added (PEP 492) |
| Improvements | 3.6-3.7 | `asyncio.run()` added, API stabilization |
| Modern | 3.8+ | `asyncio.create_task()`, better error handling |

**Key milestone**: Python 3.5 (2015) introduced `async` and `await` as official keywords, making async code more readable.

### When to use asyncio

✅ **Use asyncio for:**


| Scenario | Example |
| :-- | :-- |
| **I/O-bound operations** | Network requests, database queries, file I/O |
| **High concurrency** | Web servers handling 10,000+ connections |
| **Multiple slow operations** | Fetching data from multiple APIs |
| **Real-time applications** | Chat servers, WebSocket handlers |
| **Microservices** | Calling multiple services concurrently |

```python
# Great use case: Fetching from multiple APIs
async def fetch_all_data():
    urls = ["api1.com", "api2.com", "api3.com"]
    tasks = [asyncio.create_task(fetch(url)) for url in urls]
    results = await asyncio.gather(*tasks)  # All fetch concurrently
    return results
```


### When not to use asyncio

❌ **Avoid asyncio for:**


| Scenario | Reason | Alternative |
| :-- | :-- | :-- |
| **CPU-bound tasks** | asyncio is single-threaded | `multiprocessing`, `concurrent.futures` |
| **Simple scripts** | Adds complexity unnecessarily | Regular synchronous code |
| **Blocking I/O libraries** | Doesn't work with blocking calls | Use async-compatible libraries |
| **Thread-heavy code** | Mixing threads and asyncio is complex | Use threads only |
| **Small number of operations** | Overhead outweighs benefits | Synchronous code |

```python
# BAD: CPU-bound task (won't benefit)
async def process_images():  # ❌ Don't do this
    for image in images:
        compress(image)  # CPU-intensive, blocks event loop

# GOOD: Use multiprocessing
from multiprocessing import Pool
def process_images():
    with Pool() as pool:
        results = pool.map(compress, images)  # ✅ Parallel CPU usage
```


***

## Event Loop Basics

### What is an Event Loop

The **event loop** is the core engine of asyncio. It's a loop that:

1. Runs coroutines
2. Handles I/O events
3. Manages task scheduling
4. Executes callbacks
```python
# The event loop is created automatically by asyncio.run()
asyncio.run(main())  # Creates and runs event loop
```

**Analogy**: The event loop is like a restaurant manager who:

- Takes orders (tasks)
- Assigns them to cooks (coroutines)
- Waits for food to be ready (I/O completion)
- Serves customers (executes callbacks)


### How Event Loops Work

```
┌──────────────────────────────────────────┐
│         Event Loop (Infinite Loop)       │
│                                          │
│  ┌────────────────────────────────┐     │
│  │ 1. Check Event Queue            │     │
│  │    - Completed I/O operations   │     │
│  │    - Scheduled tasks            │     │
│  │    - Timer events               │     │
│  └────────────────┬────────────────┘     │
│                   ▼                       │
│  ┌────────────────────────────────┐     │
│  │ 2. Select Next Task to Run      │     │
│  │    - Based on priority         │     │
│  │    - Fair scheduling           │     │
│  └────────────────┬────────────────┘     │
│                   ▼                       │
│  ┌────────────────────────────────┐     │
│  │ 3. Execute Task until await     │     │
│  │    - Runs Python code          │     │
│  │    - Pauses at await           │     │
│  └────────────────┬────────────────┘     │
│                   ▼                       │
│  ┌────────────────────────────────┐     │
│  │ 4. Handle await Result          │     │
│  │    - I/O pending? Add to queue │     │
│  │    - I/O done? Resume task     │     │
│  └────────────────┬────────────────┘     │
│                   │                       │
│  └────────────────┼──────────────────────┘
│                   ▼ (repeat)
└──────────────────────────────────────────┘
```


### Event Queue

The **event queue** (also called task queue) holds pending events:

```python
import asyncio

async def task_a():
    print("A started")
    await asyncio.sleep(1)
    print("A done")

async def task_b():
    print("B started")
    await asyncio.sleep(0.5)
    print("B done")

async def main():
    # Tasks are added to the event queue
    await asyncio.create_task(task_a())
    await asyncio.create_task(task_b())
    
    # Wait for all tasks
    await asyncio.sleep(2)

asyncio.run(main())
```

**Queue states:**

```
Initial:     []
After create: [task_a, task_b]
After A starts: [task_b] (task_a paused at await)
After B completes: [] (task_b done, task_a still paused)
Final:       [] (all done)
```


### Task Scheduling

Asyncio uses **cooperative multitasking** - tasks voluntarily yield control at `await` points.

```python
async def example():
    task1 = asyncio.create_task(coro1())
    task2 = asyncio.create_task(coro2())
    
    # Schedule both tasks
    # Event loop runs them interleaved
```

**Scheduling priorities:**

1. **Ready tasks**: Tasks not blocked at `await`
2. **I/O completion**: Tasks waiting for I/O that just completed
3. **Timer events**: Tasks waiting for `asyncio.sleep()` to finish
```
Time: 0ms    500ms    1000ms   1500ms
      │        │        │        │
Task1 │[running]──┐     │[running]│
      │           │     │         │
Task2 │    ┌──────┘[running]──┐   │
      │    │                  │   │
      └────┴──────────────────┴───┘
           ← Event loop switches →
```


***

## Coroutines

### async keyword

The `async` keyword defines a **coroutine function**. Calling it returns a coroutine object (not the result).

```python
async def my_coroutine():
    print("Hello from coroutine")
    return "result"

# Calling returns a coroutine object, not the result
coro = my_coroutine()  # coro is a coroutine object, not "result"
print(type(coro))  # <class 'coroutine'>
```

**Key properties:**

- Defined with `async def`
- Must be awaited or scheduled to run
- Can contain `await` expressions


### await keyword

The `await` keyword **pauses** the coroutine until the awaited operation completes, then **resumes** with the result.

```python
async def fetch_data():
    print("Fetching...")
    # Pause here until sleep completes
    result = await asyncio.sleep(1, result="data")
    print(f"Got: {result}")
    return result
```

**What await does:**

1. Pauses current coroutine
2. Returns control to event loop
3. Event loop runs other tasks
4. When awaited operation completes, resumes coroutine
5. Returns the result to the `await` expression
```python
# await only works inside async functions
async def good():
    result = await some_async_func()  # ✅ OK

def bad():
    result = await some_async_func()  # ❌ ERROR: await outside async function
```


### Coroutine objects

A **coroutine object** is created when you call an `async def` function:

```python
async def my_func():
    return 42

coro = my_func()  # Creates coroutine object
print(coro)  # <coroutine object my_func at 0x...>
```

**Coroutine object states:**

```
Created:    my_func() → coroutine object (not running)
Pending:    await coro → added to event loop queue
Running:    Event loop executing the coroutine
Completed:  Coroutine returns value
Closed:     Coroutine garbage collected
```

**Important**: You must await or schedule coroutines to run them:

```python
async def main():
    coro = my_func()       # Creates coroutine (not running)
    result = await coro    # Actually runs it
    
    # OR schedule as task
    task = asyncio.create_task(my_func())
    result = await task
```


### Coroutine lifecycle

```
┌─────────────┐
│  Created    │  my_func() called
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Pending    │  await or create_task()
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Running    │  Event loop executing
└──────┬──────┘
       │
       ├─────────┐
       ▼         ▼
┌─────────────┐ ┌─────────────┐
│  Paused     │ │  Completed  │  at await
└──────┬──────┘ └──────┬──────┘
       │               │
       ▼               ▼
┌─────────────┐ ┌─────────────┐
│  Running    │ │  Closed     │  resumed or GC
└─────────────┘ └─────────────┘
```

```python
import asyncio

async def lifecycle_demo():
    print("1. Created and starting")
    await asyncio.sleep(0.1)
    print("2. Paused at await, now resumed")
    await asyncio.sleep(0.1)
    print("3. Paused again, then resumed")
    return "completed"

async def main():
    result = await lifecycle_demo()
    print(f"4. Coroutine completed with: {result}")

asyncio.run(main())
```

**Output:**

```
1. Created and starting
2. Paused at await, now resumed
3. Paused again, then resumed
4. Coroutine completed with: completed
```


***

## First Async Programs

### Basic examples

**Example 1: Simple async function**

```python
import asyncio

async def hello():
    print("Hello")
    await asyncio.sleep(1)  # Non-blocking sleep
    print("World")

asyncio.run(hello())
```

**Example 2: Async with return value**

```python
import asyncio

async def fetch_user(id):
    await asyncio.sleep(0.5)  # Simulate network delay
    return {"id": id, "name": f"User {id}"}

async def main():
    user = await fetch_user(123)
    print(f"Got user: {user}")

asyncio.run(main())
```

**Example 3: Multiple awaits**

```python
import asyncio

async def process():
    print("Step 1")
    await asyncio.sleep(0.1)
    print("Step 2")
    await asyncio.sleep(0.1)
    print("Step 3")
    return "done"

result = asyncio.run(process())
print(f"Result: {result}")
```


### Multiple coroutines

Running multiple coroutines **concurrently**:

```python
import asyncio

async def fetch_data(name, delay):
    print(f"{name}: starting")
    await asyncio.sleep(delay)
    print(f"{name}: done after {delay}s")
    return f"{name}_result"

async def main():
    # Create multiple tasks (they run concurrently)
    task1 = asyncio.create_task(fetch_data("A", 2))
    task2 = asyncio.create_task(fetch_data("B", 1))
    task3 = asyncio.create_task(fetch_data("C", 3))
    
    # Wait for all to complete
    results = await asyncio.gather(task1, task2, task3)
    
    print(f"All results: {results}")

asyncio.run(main())
```

**Output (total time ~3s, not 6s):**

```
A: starting
B: starting
C: starting
B: done after 1s
A: done after 2s
C: done after 3s
All results: ['A_result', 'B_result', 'C_result']
```

**Using `asyncio.gather()` directly:**

```python
import asyncio

async def main():
    # More concise - gather creates tasks automatically
    results = await asyncio.gather(
        fetch_data("A", 2),
        fetch_data("B", 1),
        fetch_data("C", 3)
    )
    return results

asyncio.run(main())
```


### Nested coroutines

Coroutines can call other coroutines:

```python
import asyncio

async def fetch_weather(city):
    await asyncio.sleep(0.5)
    return f"{city}: 25°C"

async def fetch_traffic(city):
    await asyncio.sleep(0.3)
    return f"{city}: 15 min delay"

async def get_city_report(city):
    # Nested: calling coroutines inside coroutine
    weather = await fetch_weather(city)
    traffic = await fetch_traffic(city)
    return f"{city} Report:\n  {weather}\n  {traffic}"

async def main():
    # Get reports for multiple cities concurrently
    reports = await asyncio.gather(
        get_city_report("New York"),
        get_city_report("London"),
        get_city_report("Tokyo")
    )
    
    for report in reports:
        print(report)
        print()

asyncio.run(main())
```

**Output (~0.8s total, not 2.4s):**

```
New York Report:
  New York: 25°C
  New York: 15 min delay

London Report:
  London: 25°C
  London: 15 min delay

Tokyo Report:
  Tokyo: 25°C
  Tokyo: 15 min delay
```


***

## Execution Flow

### How await pauses execution

When a coroutine hits `await`, it:

1. **Pauses** its execution
2. **Returns** control to the event loop
3. **Suspends** at that exact point
4. **Resumes** when the awaited operation completes
```python
async def demo():
    print("A")              # ← Executes
    await asyncio.sleep(1)  # ← Pauses here for 1 second
    print("B")              # ← Resumes here after 1 second
    await asyncio.sleep(1)  # ← Pauses again
    print("C")              # ← Resumes again

# Execution timeline:
# Time 0:   Print "A"
# Time 0:   Pause at first await
# Time 1:   Resume, print "B"
# Time 1:   Pause at second await
# Time 2:   Resume, print "C"
```

**Visual representation:**

```
Coroutine:  [A]───[pause]──────────[B]───[pause]──────────[C]
            │      │                 │      │                 │
Event Loop: │      ▼其他任务运行      │      ▼其他任务运行      │
            │      │                 │      │                 │
Time:       0ms    1000ms           1000ms 2000ms           2000ms
```


### Cooperative multitasking

Asyncio uses **cooperative** multitasking - tasks must voluntarily yield control at `await` points.

```python
# GOOD: Cooperative - yields at await
async def cooperative():
    do_work()
    await asyncio.sleep(0)  # Yield to event loop
    continue_work()

# BAD: Blocking - doesn't yield
async def blocking():
    do_work()
    time.sleep(1)  # ❌ Blocks entire event loop!
    continue_work()
```

**Why cooperative?**

- **Predictable**: Tasks yield at known points
- **Efficient**: No context switching overhead
- **Safe**: No race conditions from forced preemption

```
Cooperative Multitasking:

Task1: [work]──[await]──[work]──[await]──[work]
                │         │
Task2:          [work]──[await]──[work]
                         │
Event:                   ▼
                     Switch here

Only switches at await points (cooperative)
```


### Context switching

**Context switching** is when the event loop switches from one task to another.

```python
import asyncio

async def task(name, delay):
    for i in range(3):
        print(f"{name}: step {i}")
        await asyncio.sleep(delay)  # Context switch point
    print(f"{name}: done")

async def main():
    await asyncio.gather(
        task("A", 0.3),
        task("B", 0.2),
        task("C", 0.4)
    )

asyncio.run(main())
```

**Output (shows interleaving):**

```
A: step 0
B: step 0
C: step 0
B: step 1
A: step 1
C: step 1
B: step 2
A: step 2
C: step 2
B: done
A: done
C: done
```

**Context switch flow:**

```
┌─────────────────────────────────────────┐
│  Task A runs                            │
│  print("A: step 0")                     │
│  await sleep(0.3) ← CONTEXT SWITCH      │
└─────────────────────────────────────────┘
                    ▼
┌─────────────────────────────────────────┐
│  Task B runs (A is paused)              │
│  print("B: step 0")                     │
│  await sleep(0.2) ← CONTEXT SWITCH      │
└─────────────────────────────────────────┘
                    ▼
┌─────────────────────────────────────────┐
│  Task C runs (A and B are paused)       │
│  print("C: step 0")                     │
│  await sleep(0.4) ← CONTEXT SWITCH      │
└─────────────────────────────────────────┘
                    ▼
┌─────────────────────────────────────────┐
│  200ms later: Task B resumes            │
│  print("B: step 1")                     │
└─────────────────────────────────────────┘
```


***

## Common Beginner Mistakes

### 1. Forgetting to await

```python
# ❌ WRONG: Not awaiting
async def main():
    result = my_coroutine()  # Returns coroutine object, not result
    print(result)  # <coroutine object...>

# ✅ CORRECT: Awaiting
async def main():
    result = await my_coroutine()  # Gets actual result
    print(result)
```


### 2. Calling async function without await in wrong place

```python
# ❌ WRONG: In sync function
def sync_func():
    result = await my_coroutine()  # SyntaxError: await in sync function

# ✅ CORRECT: In async function
async def async_func():
    result = await my_coroutine()  # OK
```


### 3. Using blocking calls in async code

```python
# ❌ WRONG: Blocks event loop
async def bad():
    import time
    time.sleep(1)  # Blocks entire event loop!

# ✅ CORRECT: Non-blocking
async def good():
    await asyncio.sleep(1)  # Non-blocking
```


### 4. Not scheduling coroutines as tasks

```python
# ❌ WRONG: Sequential execution
async def bad():
    await fetch_url("url1")  # Waits for url1
    await fetch_url("url2")  # Then waits for url2
    await fetch_url("url3")  # Then waits for url3
    # Total: 3 × 2s = 6s

# ✅ CORRECT: Concurrent execution
async def good():
    task1 = asyncio.create_task(fetch_url("url1"))
    task2 = asyncio.create_task(fetch_url("url2"))
    task3 = asyncio.create_task(fetch_url("url3"))
    results = await asyncio.gather(task1, task2, task3)
    # Total: ~2s
```


### 5. Forget to run with asyncio.run()

```python
# ❌ WRONG: Coroutine never runs
async def main():
    print("Hello")

main()  # Creates coroutine but doesn't run it!

# ✅ CORRECT: Run it
asyncio.run(main())  # Actually executes the coroutine
```


### 6. Mixing sync and async incorrectly

```python
# ❌ WRONG
def sync_wrapper():
    asyncio.run(main())  # Can call from sync, but...
    
# Inside async, don't call async functions without await
async def bad():
    result = some_async_func()  # Missing await!

# ✅ CORRECT
def sync_wrapper():
    asyncio.run(main())  # OK from sync code

async def good():
    result = await some_async_func()  # Await needed
```


### 7. Not handling exceptions in tasks

```python
# ❌ WRONG: Exception silently ignored
async def bad():
    task = asyncio.create_task(failing_coroutine())
    # Exception in task is not caught!

# ✅ CORRECT: Handle exceptions
async def good():
    task = asyncio.create_task(failing_coroutine())
    try:
        await task
    except Exception as e:
        print(f"Task failed: {e}")
```


***

## Best Practices

### 1. Use `asyncio.run()` for entry point

```python
# ✅ Best practice
async def main():
    # Your async code
    pass

if __name__ == "__main__":
    asyncio.run(main())
```


### 2. Prefer `asyncio.gather()` for multiple tasks

```python
# ✅ Concise and concurrent
results = await asyncio.gather(
    fetch_url("url1"),
    fetch_url("url2"),
    fetch_url("url3")
)

# ❌ More verbose, same result
task1 = asyncio.create_task(fetch_url("url1"))
task2 = asyncio.create_task(fetch_url("url2"))
task3 = asyncio.create_task(fetch_url("url3"))
results = await asyncio.gather(task1, task2, task3)
```


### 3. Use `asyncio.create_task()` explicitly when needed

```python
# ✅ When you need task reference
task = asyncio.create_task(background_work())
# Do other work...
await task  # Wait later
```


### 4. Handle exceptions properly

```python
# ✅ With gather
try:
    results = await asyncio.gather(task1, task2, task3)
except Exception as e:
    print(f"Error: {e}")

# ✅ With return_exceptions
results = await asyncio.gather(task1, task2, task3, return_exceptions=True)
for result in results:
    if isinstance(result, Exception):
        print(f"Task failed: {result}")
```


### 5. Use async-compatible libraries

```python
# ❌ Blocking HTTP
import requests
response = requests.get("url")  # Blocks!

# ✅ Async HTTP
import aiohttp
async with aiohttp.ClientSession() as session:
    async with session.get("url") as response:
        data = await response.text()  # Non-blocking
```


### 6. Avoid blocking the event loop

```python
# ❌ Bad: CPU work blocks event loop
async def bad():
    result = expensive_computation()  # Blocks!
    return result

# ✅ Good: Use asyncio for I/O, multiprocessing for CPU
async def good():
    # I/O is async
    data = await fetch_data()
    
    # CPU work in separate process
    from concurrent.futures import ProcessPoolExecutor
    with ProcessPoolExecutor() as executor:
        result = await executor.run_process(expensive_computation, data)
    return result
```


### 7. Use `asyncio.sleep()` instead of `time.sleep()`

```python
# ❌ Blocking
import time
time.sleep(1)  # Blocks entire event loop

# ✅ Non-blocking
await asyncio.sleep(1)  # Allows other tasks to run
```


### 8. Close resources properly

```python
# ✅ Use async context managers
async with aiohttp.ClientSession() as session:
    async with session.get(url) as response:
        data = await response.text()

# ✅ Or cleanup explicitly
session = aiohttp.ClientSession()
try:
    async with session.get(url) as response:
        data = await response.text()
finally:
    await session.close()
```


### 9. Limit concurrent tasks with `Semaphore`

```python
import asyncio

async def fetch_with_limit(urls, limit=5):
    semaphore = asyncio.Semaphore(limit)
    
    async def fetch(url):
        async with semaphore:
            return await fetch_url(url)
    
    tasks = [fetch(url) for url in urls]
    return await asyncio.gather(*tasks)

# Only 5 requests at most concurrently
results = await fetch_with_limit(many_urls, limit=5)
```


### 10. Add timeouts

```python
# ✅ Prevent hanging tasks
try:
    result = await asyncio.wait_for(fetch_data(), timeout=10.0)
except asyncio.TimeoutError:
    print("Request timed out")
```


***

## Exercises

### Exercise 1: Basic Async Function

**Task**: Create an async function that simulates fetching data with a delay.

```python
import asyncio

# TODO: Write async_fetch(user_id) that:
# - Waits 1 second (asyncio.sleep)
# - Returns {"id": user_id, "name": f"User {user_id}"}

async def async_fetch(user_id):
    # Your code here
    pass

async def main():
    user = await async_fetch(123)
    print(f" fetched: {user}")

asyncio.run(main())
```


### Exercise 2: Concurrent Fetches

**Task**: Fetch 5 users concurrently and measure time.

```python
import asyncio
import time

async def fetch_user(user_id):
    await asyncio.sleep(1)  # Simulate 1s network delay
    return {"id": user_id, "name": f"User {user_id}"}

async def main():
    # TODO: Fetch users 1-5 concurrently
    # Measure and print total time
    
    start = time.time()
    # Your code here
    end = time.time()
    
    print(f"Total time: {end - start:.2f}s")
    # Should be ~1s, not 5s

asyncio.run(main())
```


### Exercise 3: Nested Coroutines

**Task**: Create nested async functions for a weather report.

```python
import asyncio

async def get_temperature(city):
    await asyncio.sleep(0.5)
    return f"{city}: 25°C"

async def get_humidity(city):
    await asyncio.sleep(0.3)
    return f"{city}: 60%"

# TODO: Write get_weather_report(city) that:
# - Calls both coroutines
# - Returns formatted report string

async def get_weather_report(city):
    # Your code here
    pass

async def main():
    report = await get_weather_report("London")
    print(report)

asyncio.run(main())
```


### Exercise 4: Error Handling

**Task**: Handle exceptions in async tasks.

```python
import asyncio

async def fetch Possibly_failing(url):
    await asyncio.sleep(0.5)
    if url == "bad.com":
        raise ValueError(f"Failed to fetch {url}")
    return f"Data from {url}"

async def main():
    # TODO: Use gather with return_exceptions=True
    # Handle both successful and failed results
    
    tasks = [
        fetch Possibly_failing("good1.com"),
        fetch Possibly_failing("bad.com"),
        fetch Possibly_failing("good2.com")
    ]
    
    # Your code here

asyncio.run(main())
```


### Exercise 5: Rate Limiting

**Task**: Limit concurrent requests to 3 at most.

```python
import asyncio

async def fetch_with_rate_limit(urls, max_concurrent=3):
    # TODO: Use Semaphore to limit concurrent requests
    
    semaphore = asyncio.Semaphore(max_concurrent)
    
    async def fetch(url):
        # Your code: acquire semaphore, then fetch
        pass
    
    tasks = [fetch(url) for url in urls]
    return await asyncio.gather(*tasks)

async def main():
    urls = ["url1.com", "url2.com", "url3.com", "url4.com", "url5.com"]
    results = await fetch_with_rate_limit(urls)
    print(f Got {len(results)} results)

asyncio.run(main())
```


***

## Interview Questions

### Question 1: Explain the difference between `asyncio.create_task()` and `await`

**Expected Answer:**

- `await`: Pauses the current coroutine until the awaited operation completes. Execution is sequential.
- `create_task()`: Schedules a coroutine to run concurrently without pausing. Returns a Task object immediately.

```python
# Sequential with await
await coro1()  # Waits for coro1
await coro2()  # Then waits for coro2

# Concurrent with create_task
task1 = asyncio.create_task(coro1())
task2 = asyncio.create_task(coro2())
await task1  # Both ran concurrently
await task2
```


### Question 2: What happens when you hit `await` in a coroutine?

**Expected Answer:**

1. The coroutine pauses execution at the `await` point
2. Control is returned to the event loop
3. The event loop can run other tasks
4. When the awaited operation completes, the coroutine resumes
5. The result is returned to the `await` expression

### Question 3: Why can't you use `await` in a regular (non-async) function?

**Expected Answer:**

- `await` requires an event loop to manage the pause/resume cycle
- Regular functions don't have access to the event loop
- Only `async def` functions are coroutine functions that can be suspended
- Using `await` in a sync function raises `SyntaxError: await is only valid in async function`


### Question 4: What is the difference between concurrency and parallelism in asyncio?

**Expected Answer:**

- **Concurrency in asyncio**: Multiple tasks making progress over time on a single thread (cooperative multitasking)
- **Parallelism**: Multiple tasks running simultaneously on multiple threads/CPUs
- asyncio provides **concurrency only** (single-threaded), not parallelism
- For parallelism, use `multiprocessing` or `threading`


### Question 5: How do you run multiple async operations concurrently?

**Expected Answer:**
Use `asyncio.gather()` or `asyncio.create_task()`:

```python
# Method 1: gather (concise)
results = await asyncio.gather(coro1(), coro2(), coro3())

# Method 2: create_task (explicit)
task1 = asyncio.create_task(coro1())
task2 = asyncio.create_task(coro2())
results = await asyncio.gather(task1, task2)
```


### Question 6: What's wrong with using `time.sleep()` in async code?

**Expected Answer:**

- `time.sleep()` is **blocking** - it stops the entire event loop
- No other tasks can run during the sleep
- Use `await asyncio.sleep()` instead, which is **non-blocking**

```python
# Wrong
time.sleep(1)  # Blocks entire event loop

# Right
await asyncio.sleep(1)  # Allows other tasks to run
```


### Question 7: Explain cooperative multitasking in asyncio.

**Expected Answer:**

- Tasks **voluntarily** yield control at `await` points
- Event loop switches tasks only at these explicit yield points
- No forced preemption (unlike threads)
- Benefits: predictable, efficient, safe (no race conditions from preemption)
- Requires developers to use `await` at appropriate points


### Question 8: When should you NOT use asyncio?

**Expected Answer:**

- **CPU-bound tasks**: asyncio is single-threaded; use `multiprocessing`
- **Simple scripts**: Adds unnecessary complexity
- **Blocking libraries**: Doesn't work with blocking I/O
- **Small number of operations**: Overhead outweighs benefits
- **Thread-heavy code**: Mixing threads and asyncio is complex


### Question 9: What is `asyncio.run()` and why is it important?

**Expected Answer:**

- `asyncio.run()` creates and runs the event loop for a coroutine
- It's the **entry point** for async programs
- Automatically handles event loop creation and cleanup
- Can only be called once per program (creates new event loop)

```python
asyncio.run(main())  # Creates event loop, runs main(), cleans up
```


### Question 10: How do you handle exceptions in async tasks?

**Expected Answer:**
Multiple approaches:

```python
# 1. Try-except with await
try:
    result = await risky_coro()
except Exception as e:
    handle_error(e)

# 2. gather with return_exceptions
results = await asyncio.gather(task1, task2, return_exceptions=True)
for result in results:
    if isinstance(result, Exception):
        handle_error(result)

# 3. Try-except with task
task = asyncio.create_task(risky_coro())
try:
    result = await task
except Exception as e:
    handle_error(e)
```


***

## Summary

### Key Concepts Recap

| Concept | What It Is | Key Point |
| :-- | :-- | :-- |
| **Async Programming** | Non-blocking concurrent execution | Perfect for I/O-bound operations |
| **asyncio** | Python's async library | Built-in, no installation needed |
| **Event Loop** | Core engine running async code | Manages task scheduling |
| **Coroutine** | `async def` function | Must be awaited to run |
| **`async`** | Defines coroutine function | Returns coroutine object |
| **`await`** | Pauses until operation completes | Only works in async functions |
| **Task** | Scheduled coroutine | `asyncio.create_task()` |
| **`gather()`** | Run multiple tasks concurrently | `await asyncio.gather()` |

### When to Use Asyncio

✅ **Use for:**

- Network requests (APIs, web scraping)
- Database queries
- File I/O
- Web servers (high concurrency)
- Real-time applications (chat, WebSocket)

❌ **Don't use for:**

- CPU-intensive tasks (use multiprocessing)
- Simple scripts (adds complexity)
- Blocking libraries (won't work)


### Essential Patterns

```python
# 1. Entry point
asyncio.run(main())

# 2. Basic coroutine
async def my_func():
    await asyncio.sleep(1)
    return "result"

# 3. Concurrent execution
results = await asyncio.gather(coro1(), coro2(), coro3())

# 4. Explicit task creation
task = asyncio.create_task(background_work())
result = await task

# 5. Timeout
result = await asyncio.wait_for(coro(), timeout=10.0)

# 6. Rate limiting
semaphore = asyncio.Semaphore(5)
async with semaphore:
    await work()
```


### Common Mistakes to Avoid

1. ❌ `time.sleep()` → ✅ `await asyncio.sleep()`
2. ❌ Missing `await` → ✅ Always await coroutines
3. ❌ Blocking in async → ✅ Use async-compatible libraries
4. ❌ Sequential tasks → ✅ Use `gather()` for concurrency
5. ❌ No error handling → ✅ Use try-except or `return_exceptions=True`

### Next Steps

**After mastering fundamentals:**

1. Learn `asyncio.Queue` for producer-consumer patterns
2. Study `asyncio.StreamReader`/`StreamWriter` for networking
3. Explore async web frameworks (FastAPI, aiohttp)
4. Learn about async database drivers (asyncpg, aiomysql)
5. Understand `asyncio.Stopper` and graceful shutdown
6. Dive into async context managers and iterators

**Resources:**

- Official docs: `docs.python.org/3/library/asyncio.html`
- PEP 3156 (asyncio introduction)
- PEP 492 (async/await syntax)

***

**You've now learned Python asyncio fundamentals from beginner to intermediate level!** 🎉

