<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Asyncio Synchronization and Coordination

## Race Conditions

A race condition occurs when multiple async tasks access and manipulate shared data concurrently, and the final outcome depends on the unpredictable timing of their execution. In asyncio, this happens when tasks don't properly synchronize access to shared resources.

```python
# Race condition example
import asyncio

counter = 0

async def increment():
    for _ in range(10000):
        counter += 1  # Unsafe: race condition

async def main():
    await asyncio.gather(increment(), increment())
    print(f"Expected: 20000, Got: {counter}")

asyncio.run(main())
```

The counter will likely be less than 20000 because tasks interleave unpredictably during the read-modify-write operation .

## Locks

### asyncio.Lock

An `asyncio.Lock` is a synchronization primitive that prevents multiple tasks from accessing a shared resource simultaneously.

```python
import asyncio

counter = 0
lock = asyncio.Lock()

async def safe_increment():
    for _ in range(10000):
        async with lock:
            counter += 1  # Safe: protected by lock

async def main():
    await asyncio.gather(safe_increment(), safe_increment())
    print(f"Expected: 20000, Got: {counter}")

asyncio.run(main())
```

**Key properties:**

- Only one task can hold the lock at a time
- Uses `async with` for automatic acquisition and release
- Prevents race conditions by ensuring atomic access


## Events

### asyncio.Event

An `asyncio.Event` allows tasks to wait for a signal that something has happened. It's similar to a flag that can be set or cleared.

```python
import asyncio

event = asyncio.Event()

async def waiter(name):
    print(f"{name}: waiting for event")
    await event.wait()
    print(f"{name}: event received!")

async def sender():
    await asyncio.sleep(1)
    print("Setting event")
    event.set()

async def main():
    await asyncio.gather(
        waiter("Task 1"),
        waiter("Task 2"),
        sender()
    )

asyncio.run(main())
```

**Methods:**

- `event.wait()`: Blocks until event is set
- `event.set()`: Sets the event to True, unblocking all waiters
- `event.clear()`: Clears the event to False
- `event.is_set()`: Returns True if event is set


## Conditions

### asyncio.Condition

An `asyncio.Condition` allows tasks to wait for a certain condition to become true while holding a lock. It's more flexible than a simple Event.

```python
import asyncio

condition = asyncio.Condition()
data = None

async def producer():
    await asyncio.sleep(1)
    async with condition:
        data = "Ready data"
        condition.notify()
        print("Produced data")

async def consumer():
    async with condition:
        while data is None:
            await condition.wait()
        print(f"Consumed: {data}")

async def main():
    await asyncio.gather(producer(), consumer())

asyncio.run(main())
```

**Methods:**

- `async with condition:`: Acquires the underlying lock
- `condition.wait()`: Waits until notified (must be inside `async with`)
- `condition.notify()`: Unblocks one waiting task
- `condition.notify_all()`: Unblocks all waiting tasks


## Semaphores

Semaphores limit the number of tasks that can access a resource concurrently.

### Semaphore

```python
import asyncio

semaphore = asyncio.Semaphore(2)  # Allow 2 concurrent tasks

async def limited_task(name):
    async with semaphore:
        print(f"{name}: starting")
        await asyncio.sleep(1)
        print(f"{name}: finishing")

async def main():
    await asyncio.gather(
        limited_task("Task 1"),
        limited_task("Task 2"),
        limited_task("Task 3"),
        limited_task("Task 4")
    )

asyncio.run(main())
```


### BoundedSemaphore

A `BoundedSemaphore` is like a regular Semaphore but raises an error if you try to release it more times than acquired.

```python
import asyncio

bounded_sem = asyncio.BoundedSemaphore(2)

async def task(name):
    async with bounded_sem:
        print(f"{name}: working")
        await asyncio.sleep(0.5)

async def main():
    await asyncio.gather(task("A"), task("B"), task("C"))

asyncio.run(main())
```

**Use cases:**

- Limiting database connections
- Controlling API request rate
- Managing pool resources


## Barriers

A barrier (introduced in Python 3.11) allows multiple tasks to wait for each other before proceeding.

```python
import asyncio

barrier = asyncio.Barrier(3)  # 3 tasks must reach here

async def worker(name):
    print(f"{name}: starting phase 1")
    await asyncio.sleep(0.5)
    print(f"{name}: reaching barrier")
    await barrier.wait()  # All 3 tasks wait here
    print(f"{name}: starting phase 2")

async def main():
    await asyncio.gather(
        worker("Worker 1"),
        worker("Worker 2"),
        worker("Worker 3")
    )

asyncio.run(main())
```

**Key properties:**

- All tasks must call `wait()` before any proceed
- Useful for coordinating parallel phases
- Raises `asyncio.BrokenBarrier` if barrier is broken


## Coordination Patterns

### Producer-Consumer Pattern

```python
import asyncio

queue = asyncio.Queue()
producer_count = 0
consumer_count = 0

async def producer(id):
    for i in range(5):
        await queue.put((id, i))
        producer_count += 1
    await queue.put(None)  # Signal done

async def consumer(id):
    while True:
        item = await queue.get()
        if item is None:
            queue.put_nowait(None)  # Pass signal to other consumers
            break
        consumer_count += 1
        queue.task_done()

async def main():
    await asyncio.gather(
        producer(1),
        consumer(1),
        consumer(2)
    )

asyncio.run(main())
```


### Reader-Writer Pattern

```python
import asyncio

class ReaderWriter:
    def __init__(self):
        self.lock = asyncio.Lock()
        self.data = None
        self.readers = 0
        
    async def read(self, reader_id):
        async with self.lock:
            self.readers += 1
        try:
            await asyncio.sleep(0.1)
            print(f"Reader {reader_id}: {self.data}")
        finally:
            async with self.lock:
                self.readers -= 1
    
    async def write(self, writer_id, value):
        async with self.lock:
            while self.readers > 0:
                await asyncio.sleep(0.01)
            self.data = value
            print(f"Writer {writer_id}: wrote {value}")

async def main():
    rw = ReaderWriter()
    await asyncio.gather(
        rw.read(1), rw.read(2), rw.write(1, "new data"), rw.read(3)
    )

asyncio.run(main())
```


## Shared Resources

Shared resources require careful synchronization to prevent race conditions.

```python
import asyncio

class SharedCounter:
    def __init__(self):
        self.value = 0
        self.lock = asyncio.Lock()
    
    async def increment(self):
        async with self.lock:
            self.value += 1
    
    async def get_value(self):
        async with self.lock:
            return self.value

async def worker(counter, name):
    for _ in range(1000):
        await counter.increment()
    print(f"{name} finished")

async def main():
    counter = SharedCounter()
    await asyncio.gather(
        worker(counter, "Worker 1"),
        worker(counter, "Worker 2"),
        worker(counter, "Worker 3")
    )
    print(f"Final value: {await counter.get_value()}")

asyncio.run(main())
```

**Best practices for shared resources:**

- Always protect with locks
- Minimize locked sections
- Use thread-safe data structures when available


## Preventing Deadlocks

A deadlock occurs when tasks are blocked waiting for each other indefinitely.

### Common causes:

1. **Nested locks**: Task A holds Lock1, waits for Lock2; Task B holds Lock2, waits for Lock1
2. **Missing release**: Lock acquired but not released
3. **Circular dependencies**: Task A → B → C → A

### Prevention strategies:

```python
import asyncio

# BAD: Potential deadlock
lock1 = asyncio.Lock()
lock2 = asyncio.Lock()

async def task_a():
    async with lock1:
        await asyncio.sleep(0.1)
        async with lock2:  # Might deadlock with task_b
            print("Task A")

async def task_b():
    async with lock2:
        await asyncio.sleep(0.1)
        async with lock1:  # Might deadlock with task_a
            print("Task B")

# GOOD: Use timeout or ordered locking
async def task_a_safe():
    async with lock1:
        await asyncio.sleep(0.1)
        try:
            async with asyncio.timeout(0.5):
                async with lock2:
                    print("Task A safe")
        except asyncio.TimeoutError:
            print("Task A: couldn't acquire lock2")

# GOOD: Lock ordering (always acquire in same order)
async def task_a_ordered():
    async with lock1:
        await asyncio.sleep(0.1)
        async with lock2:
            print("Task A ordered")

async def task_b_ordered():
    async with lock1:  # Same order as task_a
        await asyncio.sleep(0.1)
        async with lock2:
            print("Task B ordered")
```

**Deadlock prevention techniques:**

- Use `asyncio.timeout()` for lock acquisition
- Establish lock ordering rules
- Avoid nested locks when possible
- Use `try-except` for lock acquisition


## Preventing Starvation

Starvation occurs when a task never gets access to a resource because other tasks consistently get it first.

### Solutions:

```python
import asyncio

# Fair semaphore using asyncio.Semaphore
semaphore = asyncio.Semaphore(2)
queue = asyncio.Queue()

async def fair_worker(id):
    await queue.put(id)
    async with semaphore:
        await queue.get()
        queue.task_done()
        print(f"Worker {id}: working")
        await asyncio.sleep(0.5)

# Using asyncio.Lock with fairness
lock = asyncio.Lock()
waiting_tasks = []

async def fair_lock_worker(id):
    waiting_tasks.append(id)
    try:
        async with lock:
            waiting_tasks.remove(id)
            print(f"Worker {id}: acquired lock")
            await asyncio.sleep(0.3)
    finally:
        if id in waiting_tasks:
            waiting_tasks.remove(id)
```

**Starvation prevention:**

- Use fair queue-based locks
- Implement timeout mechanisms
- Round-robin scheduling
- Limit maximum wait time


## Cancellation Safety

Tasks can be cancelled externally, and you must handle cleanup properly.

```python
import asyncio

class CancellableResource:
    def __init__(self):
        self.lock = asyncio.Lock()
        self.data = []
    
    async def use_resource(self):
        async with self.lock:
            try:
                self.data.append("working")
                await asyncio.sleep(1)
                return "success"
            except asyncio.CancelledError:
                self.data.remove("working")
                raise  # Must re-raise CancelledError
            finally:
                if "working" in self.data:
                    self.data.remove("working")

async def main():
    resource = CancellableResource()
    task = asyncio.create_task(resource.use_resource())
    
    await asyncio.sleep(0.5)
    task.cancel()
    
    try:
        await task
    except asyncio.CancelledError:
        print("Task cancelled cleanly")

asyncio.run(main())
```

**Cancellation safety rules:**

- Always use `try-except-CancelledError` or `async with`
- Re-raise `CancelledError` after cleanup
- Use `finally` blocks for guaranteed cleanup
- Avoid holding locks during cancellation


## Resource Management

Proper resource management ensures resources are released even when errors occur.

```python
import asyncio
from contextlib import asynccontextmanager

@asynccontextmanager
async def managed_resource(name):
    print(f"Acquiring {name}")
    resource = {"name": name, "active": True}
    try:
        yield resource
    finally:
        resource["active"] = False
        print(f"Releasing {name}")

async def use_resource(name):
    async with managed_resource(name) as resource:
        print(f"Using {resource['name']}")
        await asyncio.sleep(1)
        print(f"{resource['name']} done")

async def main():
    await asyncio.gather(
        use_resource("Resource A"),
        use_resource("Resource B")
    )

asyncio.run(main())
```

**Resource management patterns:**

- Use `async with` for automatic cleanup
- Create async context managers with `@asynccontextmanager`
- Implement `__aenter__` and `__aexit__` for custom classes
- Always release locks in `finally` blocks


## Practical Examples

### Example 1: Rate-Limited API Caller

```python
import asyncio
import aiohttp

class RateLimiter:
    def __init__(self, max_requests: int, time_window: float):
        self.semaphore = asyncio.Semaphore(max_requests)
        self.time_window = time_window
        self.timestamps = []
    
    async def call(self, url):
        async with self.semaphore:
            await self._wait_for_window()
            async with aiohttp.ClientSession() as session:
                async with session.get(url) as response:
                    return response.json()
    
    async def _wait_for_window(self):
        now = asyncio.get_event_loop().time()
        self.timestamps = [t for t in self.timestamps if now - t < self.time_window]
        if len(self.timestamps) >= self.semaphore._value:
            await asyncio.sleep(self.time_window - (now - self.timestamps[0]))
        self.timestamps.append(now)

# Usage
limiter = RateLimiter(max_requests=5, time_window=1.0)
```


### Example 2: Database Connection Pool

```python
import asyncio

class ConnectionPool:
    def __init__(self, max_connections: int):
        self.semaphore = asyncio.Semaphore(max_connections)
        self.connections = []
    
    async def get_connection(self):
        async with self.semaphore:
            if self.connections:
                conn = self.connections.pop()
            else:
                conn = await self._create_connection()
            return conn
    
    async def release_connection(self, conn):
        async with self.semaphore:
            self.connections.append(conn)
    
    async def _create_connection(self):
        await asyncio.sleep(0.1)
        return {"id": len(self.connections) + 1}

pool = ConnectionPool(max_connections=3)
```


### Example 3: Parallel File Processing with Barrier

```python
import asyncio

async def process_file(barrier, file_id):
    print(f"File {file_id}: reading")
    await asyncio.sleep(0.3)
    print(f"File {file_id}: processing phase 1")
    await barrier.wait()
    print(f"File {file_id}: processing phase 2")
    await asyncio.sleep(0.3)
    print(f"File {file_id}: done")

async def main():
    barrier = asyncio.Barrier(4)
    await asyncio.gather(
        process_file(barrier, 1),
        process_file(barrier, 2),
        process_file(barrier, 3),
        process_file(barrier, 4)
    )

asyncio.run(main())
```


## Best Practices

1. **Minimize locked sections**: Only protect what's necessary
2. **Use async with**: Always use `async with` for automatic lock release
3. **Avoid nested locks**: They increase deadlock risk
4. **Use timeouts**: Prevent indefinite blocking with `asyncio.timeout()`
5. **Choose the right primitive**:
    - Lock: mutual exclusion
    - Event: one-time signaling
    - Condition: condition-based waiting
    - Semaphore: limit concurrent access
    - Barrier: synchronize multiple tasks
6. **Handle cancellation**: Always cleanup on `CancelledError`
7. **Test concurrent code**: Use stress tests with many tasks
8. **Document synchronization**: Comment why synchronization is needed

## Interview Questions

### Question 1: Explain race conditions in asyncio

**Answer**: Race conditions occur when multiple tasks access shared data concurrently without proper synchronization, leading to unpredictable results. Use `asyncio.Lock` to protect shared resources.

### Question 2: When would you use Semaphore vs Lock?

**Answer**: Use `Lock` for mutual exclusion (one task at a time). Use `Semaphore` when you want to allow multiple tasks (up to N) to access a resource concurrently.

### Question 3: How do you prevent deadlocks in asyncio?

**Answer**:

- Use lock ordering
- Add timeouts with `asyncio.timeout()`
- Avoid nested locks
- Use `try-except` for lock acquisition


### Question 4: What's the difference between Event and Condition?

**Answer**: `Event` is a simple flag for one-time signaling. `Condition` allows waiting for a condition while holding a lock, with `notify()` and `notify_all()`.

### Question 5: How does Barrier work?

**Answer**: `Barrier` waits for N tasks to reach it before any proceed. All tasks call `wait()`, and only when all N have called it, they all proceed simultaneously.

### Question 6: Implement a rate limiter using asyncio primitives

**Answer**: Use `Semaphore` to limit concurrent requests and track timestamps to enforce time windows.

### Question 7: What is cancellation safety?

**Answer**: Ensuring resources are properly cleaned up when tasks are cancelled. Re-raise `CancelledError` after cleanup, use `finally` blocks.

## Exercises

### Exercise 1: Fix the Race Condition

```python
# BUGGY: Fix this race condition
import asyncio

counter = 0

async def increment():
    for _ in range(1000):
        counter += 1

async def main():
    await asyncio.gather(increment(), increment(), increment())
    print(f"Counter: {counter}")  # Not 3000!

asyncio.run(main())
```

**Solution**: Add `asyncio.Lock()` to protect the counter increment.

### Exercise 2: Producer-Consumer with Event

```python
# Implement producer-consumer using Event
import asyncio

# Create your implementation here
# Producer sets event when data is ready
# Consumer waits for event before consuming
```


### Exercise 3: Limited Concurrent Connections

```python
# Use Semaphore to limit to 3 concurrent database connections
import asyncio

semaphore = asyncio.Semaphore(3)

async def query_database(id):
    # Implement with semaphore
    pass

async def main():
    await asyncio.gather(
        query_database(1), query_database(2), 
        query_database(3), query_database(4),
        query_database(5)
    )
```


### Exercise 4: Implement a Fair Lock

```python
# Create a lock that provides fair access using a queue
import asyncio

class FairLock:
    def __init__(self):
        self.queue = asyncio.Queue()
        self.lock = asyncio.Lock()
    
    async def acquire(self):
        # Implement fair acquisition
        pass
    
    async def release(self):
        # Implement fair release
        pass
```


### Exercise 5: Barrier-based Pipeline

```python
# Create a 3-stage pipeline where all items must complete stage 1 before any proceed to stage 2
import asyncio

async def pipeline_item(barrier, item_id, stage):
    # Implement pipeline with barrier synchronization
    pass
```


## Summary

Asyncio synchronization primitives are essential for coordinating concurrent tasks and preventing race conditions. **Locks** provide mutual exclusion, **Events** enable one-time signaling, **Conditions** support condition-based waiting, **Semaphores** limit concurrent access, and **Barriers** synchronize multiple tasks at a point. Key principles include minimizing locked sections, using `async with` for automatic cleanup, avoiding nested locks, adding timeouts, and handling cancellation properly. Choosing the right primitive for your coordination pattern and following best practices ensures safe, efficient, and deadlock-free asynchronous code.

