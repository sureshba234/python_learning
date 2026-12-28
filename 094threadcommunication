<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Thread Communication

## Table of Contents

- [Introduction](#introduction)
- [Sharing Data Between Threads](#sharing-data-between-threads)
- [Global Variables](#global-variables)
- [Mutable Objects](#mutable-objects)
- [Shared State Problems](#shared-state-problems)
- [Queue Module](#queue-module)
- [Producer Consumer Pattern](#producer-consumer-pattern)
- [Worker Pools](#worker-pools)
- [Task Queues](#task-queues)
- [Message Passing](#message-passing)
- [Thread-safe Collections](#thread-safe-collections)
- [Data Pipelines](#data-pipelines)
- [Work Distribution](#work-distribution)
- [Thread Coordination](#thread-coordination)
- [Cancellation Patterns](#cancellation-patterns)
- [Graceful Shutdown](#graceful-shutdown)
- [Poison Pill Pattern](#poison-pill-pattern)
- [Real-world Examples](#real-world-examples)
- [Best Practices](#best-practices)
- [Interview Questions](#interview-questions)
- [Exercises](#exercises)
- [Summary](#summary)


## Introduction

Thread communication is about how one thread safely passes data, signals work, and coordinates progress with another thread. In Python, the `queue` module is a standard, thread-safe way to exchange information between multiple producers and consumers. The central idea is simple: avoid letting threads freely mutate the same state unless you are protecting that state carefully.[^1_1]

Good thread communication patterns help you build scrapers, background workers, log processors, and pipelines that are easier to reason about. They also reduce race conditions, deadlocks, and mysterious intermittent bugs. When in doubt, prefer message passing over shared mutable state.

## Sharing Data Between Threads

Threads can communicate by sharing data structures, sending messages, or setting coordination signals. The safest approach is usually to pass messages through a queue, because it already handles synchronization for you. Shared memory can work, but it requires careful locking and discipline.[^1_2][^1_1]

A simple mental model is: one thread produces data, another thread consumes it. Instead of both threads touching the same list or dictionary directly, they hand off work through a controlled channel. This makes the flow easier to test and debug.

### Example

```python
from threading import Thread
from queue import Queue

q = Queue()

def producer():
    for i in range(5):
        q.put(f"item-{i}")

def consumer():
    while True:
        item = q.get()
        if item is None:
            break
        print("processed", item)
        q.task_done()

Thread(target=producer).start()
Thread(target=consumer).start()
```


## Global Variables

Global variables are the most tempting way to share data between threads, but they are also the easiest to misuse. If multiple threads read and write the same global value without synchronization, one thread can overwrite another thread’s work. That can create race conditions that only appear under load.

Globals can still be acceptable for read-only configuration, constants, or references to thread-safe objects. For example, a shared queue object stored in a module-level variable is a common and safe pattern when the queue itself manages synchronization. The key is to keep globals immutable or protected.[^1_1]

### Example

```python
from threading import Thread, Lock

counter = 0
lock = Lock()

def increment():
    global counter
    for _ in range(1000):
        with lock:
            counter += 1

threads = [Thread(target=increment) for _ in range(5)]
for t in threads:
    t.start()
for t in threads:
    t.join()
```


## Mutable Objects

Mutable objects such as lists, dictionaries, and sets are often shared between threads by accident. If one thread appends while another iterates, the results can be inconsistent. Even when operations look simple, the sequence of reads and writes can interleave unpredictably.

If you must share a mutable object, protect every access with a lock or use a thread-safe abstraction. Another option is to avoid mutation altogether and have each thread work on its own copy. This is especially useful for data transformation tasks.

### Example

```python
from threading import Thread, Lock

results = []
lock = Lock()

def worker(value):
    local = value * 2
    with lock:
        results.append(local)
```


## Shared State Problems

Shared state can fail in several ways: race conditions, lost updates, inconsistent reads, and deadlocks. A race condition happens when the result depends on timing. A lost update happens when two threads write based on stale reads.

A common mistake is reading a value, computing a new value, and writing it back without locking the full sequence. Another mistake is assuming that “simple” operations are always atomic. Thread-safe design means thinking in terms of ownership: which thread owns this data, and when does ownership change?

### Example

```python
# Unsafe pattern
balance = 100

def spend(amount):
    global balance
    if balance >= amount:
        balance -= amount
```


## Queue Module

The `queue` module provides synchronized queue classes for multi-producer, multi-consumer scenarios. It is the go-to choice for thread communication in Python because it packages both storage and synchronization into one interface. The main classes are `Queue`, `LifoQueue`, `PriorityQueue`, and `SimpleQueue`.[^1_3][^1_2][^1_1]

Use queues when you want threads to hand work off to each other without sharing the underlying data structure directly. This is the cleanest way to implement task dispatch, pipelines, and background processing. The queue becomes the communication contract.

### Queue

`Queue` is a FIFO structure, meaning first in, first out. It is ideal for work items that should be processed in arrival order. It supports bounded capacity, which helps apply backpressure when producers are faster than consumers.[^1_4][^1_1]

**Example:**

```python
from queue import Queue

q = Queue(maxsize=10)
q.put("job-1")
q.put("job-2")
print(q.get())
```


### LifoQueue

`LifoQueue` behaves like a stack. The newest item comes out first. This is useful for depth-first search tasks, undo-style workflows, or recent-first processing.

**Example:**

```python
from queue import LifoQueue

q = LifoQueue()
q.put("task-a")
q.put("task-b")
print(q.get())  # task-b
```


### PriorityQueue

`PriorityQueue` returns items in priority order. Lower priority numbers are usually retrieved first. This works well for urgent tasks, retries, or scheduled work with different importance levels.

**Example:**

```python
from queue import PriorityQueue

q = PriorityQueue()
q.put((2, "normal"))
q.put((1, "urgent"))
print(q.get())  # (1, 'urgent')
```


### SimpleQueue

`SimpleQueue` is a lightweight unbounded queue. It has a simpler interface than `Queue` and is useful when you do not need `task_done()` or bounded capacity. It is a good fit for straightforward message passing.

**Example:**

```python
from queue import SimpleQueue

q = SimpleQueue()
q.put("hello")
print(q.get())
```


## Producer Consumer Pattern

The producer-consumer pattern splits work into two roles. Producers create items and place them into a queue, while consumers remove items and process them. This pattern is a natural fit for thread communication because the queue acts as a buffer between different speeds of work.[^1_1]

It is especially useful when data arrives in bursts. For example, a network thread can collect URLs quickly while a worker thread downloads and parses them at its own pace. The producer does not need to know how the consumer works.

### Example

```python
from threading import Thread
from queue import Queue
import time

q = Queue()

def producer():
    for i in range(5):
        q.put(i)
        time.sleep(0.1)
    q.put(None)

def consumer():
    while True:
        item = q.get()
        if item is None:
            break
        print("consumed", item)
        q.task_done()
```


## Worker Pools

A worker pool is a group of threads that all consume from the same queue. Each worker pulls the next available task, processes it, and then asks for another one. This distributes work evenly without requiring a central scheduler.

Worker pools are common in file processing, API calls, image resizing, and log analysis. If one worker is slow, the others keep going. The queue provides load balancing automatically because idle workers simply take the next item available.

### Example

```python
from threading import Thread
from queue import Queue

def worker(q):
    while True:
        item = q.get()
        if item is None:
            break
        print("working on", item)
        q.task_done()
```


## Task Queues

Task queues are queues that carry units of work instead of raw data. A task might include an ID, a filename, a URL, or a function argument bundle. The task queue separates scheduling from execution, which is useful when work may be retried or deferred.

In threaded systems, task queues often pair with worker pools. The main thread or a dispatcher adds tasks, and the workers pull them independently. This keeps the application responsive and avoids blocking the main flow.

### Example

```python
from queue import Queue

task_queue = Queue()
task_queue.put({"type": "download", "url": "https://example.com"})
```


## Message Passing

Message passing means threads communicate by sending discrete messages instead of modifying shared variables. This is safer because each message is an explicit event. A message can be a dict, tuple, dataclass, or custom object.

This approach scales well in larger applications. Messages can represent commands, status updates, error reports, or shutdown signals. It also makes logging and debugging easier because you can inspect the exact payload being sent.

### Example

```python
message = {"kind": "progress", "value": 42}
```


## Thread-safe Collections

Thread-safe collections are data structures designed to survive concurrent use without corruption. In Python, the `queue` classes are the main built-in examples for thread-safe communication. They are safer than raw lists or dictionaries for inter-thread handoff.[^1_1]

For other collections, you usually need external synchronization such as locks. A `deque` from `collections` can be useful, but it is not a full communication primitive by itself. The right choice depends on whether you need storage, ordering, blocking, or task tracking.

## Data Pipelines

A data pipeline passes work through several stages, with each stage handled by a different thread or group of threads. For example, one stage reads files, another cleans records, and a third writes results. Queues connect the stages and keep the code modular.

Pipelines work well when each stage has different performance characteristics. One stage can keep producing while another catches up. This structure is often easier to test because each stage has a clear input and output contract.

### Example

```python
# Stage 1 -> Stage 2 -> Stage 3 using queues
```


## Work Distribution

Work distribution means assigning tasks across multiple threads so the total job finishes faster or more predictably. The simplest model is a shared queue and several workers. Each worker competes fairly for the next task, which balances load naturally.

This is a strong fit for independent jobs like resizing images or checking URLs. It is less useful when tasks depend on each other tightly. In that case, pipeline coordination or explicit dependencies may be better.

## Thread Coordination

Thread coordination is about making threads wait for one another in a controlled way. Common tools include `join()`, events, semaphores, conditions, and queues. Coordination is often needed when a thread must not exit before consumers finish processing.

A typical pattern is to wait for the queue to drain, then send shutdown signals, then join all workers. This order avoids losing tasks. Coordination keeps thread communication predictable instead of accidental.

### Example

```python
for t in threads:
    t.join()
```


## Cancellation Patterns

Cancellation tells workers to stop early when work is no longer needed. In threaded programs, cancellation is usually cooperative. A worker periodically checks a flag, event, or special message and exits cleanly if cancellation is requested.

This is useful in user-facing apps where a long job may be aborted. It is also useful in server-side code where downstream failures make remaining work pointless. Cooperative cancellation is safer than forcing threads to die abruptly.

## Graceful Shutdown

Graceful shutdown means stopping threads without losing in-flight work. The usual strategy is to stop accepting new tasks, let workers finish current items, and then signal them to exit. Queues make this easier because they allow producers and consumers to separate naturally.[^1_1]

A good shutdown sequence is: finish producing, drain the queue, send stop signals, and then join workers. This avoids half-processed data and resource leaks. It also makes logs and metrics easier to interpret.

## Poison Pill Pattern

The poison pill pattern uses a special sentinel value to tell consumers to stop. A common sentinel is `None`, provided that `None` is not a valid work item. Each worker exits when it receives the sentinel.

This pattern is simple and very effective in queue-based systems. If you have multiple workers, you usually send one poison pill per worker. That ensures every consumer eventually gets a stop signal.

### Example

```python
STOP = None

q.put(STOP)
```


## Real-world Examples

Thread communication patterns show up everywhere in production systems. The best examples are jobs that are independent, I/O-heavy, or naturally staged. Below are three common scenarios.

### Web scraping

A scraper can use one thread to generate URLs and several worker threads to fetch pages. The URL producer puts links into a queue, and workers retrieve and process them concurrently. This keeps crawling organized and prevents duplicate work.

### Log processing

A log collector can read incoming log lines and send them to parser threads. One stage normalizes timestamps, another extracts fields, and another writes to storage. The pipeline structure keeps each step focused and easy to change.

### Background jobs

A web app can submit background tasks such as email delivery, thumbnail generation, or report creation. The request thread places a job on a queue, and a worker thread handles it later. This keeps the main app responsive even when tasks take a while.

## Best Practices

- Prefer queues over shared mutable globals for communication.[^1_1]
- Keep work items small and explicit.
- Use sentinels or events for shutdown instead of guessing when workers should stop.
- Protect every shared mutable object with a lock.
- Avoid holding locks while doing slow I/O.
- Choose the right queue type: FIFO for normal work, LIFO for stack-like behavior, priority for urgent items, and simple queue for lightweight messaging.[^1_1]
- Make workers idempotent when possible so retries are safe.
- Always test shutdown behavior, not just the happy path.


## Interview Questions

1. What is the difference between shared state and message passing?
2. Why is `Queue` safer than using a plain list between threads?
3. When would you use `LifoQueue` instead of `Queue`?
4. How does `PriorityQueue` decide which task comes first?
5. What is the poison pill pattern?
6. How do you shut down a worker pool gracefully?
7. Why can global variables cause race conditions?
8. What is backpressure, and how can a bounded queue help?
9. What problems does a worker pool solve?
10. How do you know when a thread communication design is thread-safe?

## Exercises

1. Build a producer-consumer program that processes 100 integers with two consumer threads.
2. Convert a shared list-based design into a queue-based design.
3. Add a poison pill shutdown signal to a worker pool.
4. Build a three-stage pipeline: read, transform, write.
5. Use `PriorityQueue` to process urgent tasks before normal ones.
6. Simulate log processing with one producer and multiple parsers.
7. Add graceful shutdown to a background job system.
8. Compare `Queue`, `LifoQueue`, and `SimpleQueue` in a small test program.

## Summary

Thread communication in Python is easiest to reason about when threads pass messages instead of fighting over shared state. The `queue` module provides the core building blocks for safe handoff, worker pools, pipelines, and shutdown signaling. If you design around clear ownership, explicit messages, and cooperative stopping, your threaded programs will be simpler, safer, and much easier to maintain.[^1_1]
<span style="display:none">[^1_10][^1_5][^1_6][^1_7][^1_8][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://docs.python.org/3/library/queue.html

[^1_2]: https://realpython.com/ref/stdlib/queue/

[^1_3]: https://www.w3schools.com/python/ref_module_queue.asp

[^1_4]: https://www.geeksforgeeks.org/python/queue-in-python/

[^1_5]: https://www.youtube.com/watch?v=OtdL6jeyEE4

[^1_6]: https://www.youtube.com/watch?v=rC3AACFCASg

[^1_7]: https://www.geeksforgeeks.org/python/python-communicating-between-threads-set-1/

[^1_8]: https://www.python.digibeatrix.com/en/multithreading-async/python-queue-module-complete-guide/

[^1_9]: https://medium.com/@surve.aasim/thread-synchronization-in-python-using-queue-1be0df535a66

[^1_10]: https://www.cnblogs.com/zhangzhihui/p/18376631

