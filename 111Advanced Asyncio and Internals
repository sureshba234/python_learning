<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Advanced Asyncio and Internals

## Asyncio Architecture

```mermaid
flowchart TB
    subgraph UserLayer ["User Code Layer"]
        Coroutines[Coroutines & Async Functions]
        Tasks[Task Objects]
        Awaitables[Awaitable Objects]
    end
    
    subgraph AsyncioCore ["Asyncio Core Layer"]
        EV[Event Loop]
        Scheduler[Task Scheduler]
        Futures[Future Objects]
        ContextVars[Context Variables]
    end
    
    subgraph CPythonInternals ["CPython Internals"]
        GIL[GIL]
        CExtensions[C Extensions]
        MemoryMgr[Memory Manager]
        ThreadPool[Thread Pool]
    end
    
    Coroutines --> Tasks
    Tasks --> EV
    Awaitables --> Futures
    EV --> Scheduler
    Scheduler --> Futures
    EV --> ContextVars
    EV --> CExtensions
    EV --> ThreadPool
    GIL --> EV
    MemoryMgr --> Futures
```

Asyncio is built on a **single-threaded event loop** paradigm with support for concurrent execution through cooperative scheduling. The architecture consists of three layers:


| Layer | Components | Responsibility |
| :-- | :-- | :-- |
| User Layer | Coroutines, Tasks, Awaitables | High-level async code |
| Core Layer | Event Loop, Scheduler, Futures | Async runtime management |
| CPython Internals | GIL, C Extensions, Memory | System-level operations |

The event loop is the central coordinator that manages all async operations, scheduling callbacks, and handling I/O events through platform-specific mechanisms (select/poll/epoll/kqueue).

## Event Loop Internals

The event loop (`asyncio.BaseEventLoop`) is implemented as a state machine with these core components:

```python
# Simplified event loop structure (conceptual)
class EventLoop:
    def __init__(self):
        self._ready = []          # Callback queue
        self._scheduled = {}      # Scheduled tasks (dict: handle -> when)
        self._running = False
        self._stopping = False
        self._callbacks = []      # System callbacks
        self._selector = None     # I/O selector (select/poll/epoll)
        self._context = None      # Context vars context
    
    def run_forever(self):
        self._running = True
        while self._running:
            # 1. Handle system callbacks
            self._process_callbacks()
            
            # 2. Run ready callbacks
            self._run_ready()
            
            # 3. Wait for I/O events
            self._selector.select(timeout)
            
            # 4. Process I/O events
            self._process_io_events()
            
            # 5. Check for stopping
            if self._stopping:
                self._running = False
```


### Event Loop Polling Mechanisms

Different platforms use different I/O multiplexing:


| Platform | Mechanism | Asyncio Implementation |
| :-- | :-- | :-- |
| Linux | epoll | `SelectorEventLoop` |
| macOS | kqueue | `SelectorEventLoop` |
| Windows | SelectPoler/Proactor | `SelectorEventLoop` / `ProactorEventLoop` |
| BSD | kqueue | `SelectorEventLoop` |

The loop uses `select.select()`, `poll.poll()`, `epoll.epoll()`, or `kqueue.kqueue()` depending on availability, with epoll being most efficient for high-concurrency scenarios .

### Internal Callback Queue

```mermaid
flowchart LR
    A[Task IO Completion] --> B[Add to _ready queue]
    B --> C[Event Loop Poll]
    C --> D[Execute _ready callbacks]
    D --> E[Resume Coroutines]
    E --> F[Schedule Next I/O]
```

The `_ready` queue is a FIFO deque where callbacks are added when:

- I/O operations complete
- Tasks are scheduled
- Futures are resolved
- Timers expire


## Scheduler Internals

The task scheduler manages task execution through a priority-based system:

```mermaid
flowchart TD
    A[Task Created] --> B[Add to _scheduled dict]
    B --> C[Compute priority (when)]
    C --> D{Priority < now?}
    D -->|Yes| E[Move to _ready queue]
    D -->|No| F[Wait for timer]
    E --> G[Event Loop Executes]
    G --> H[Task.__step() called]
    H --> I{Coroutine Yielded?}
    I -->|Yes| J[Await Future/Coroutine]
    I -->|No| K[Task Complete]
    J --> L[Register callback on Future]
    L --> M[Future resolves → callback added to _ready]
```


### Task Scheduling Algorithm

```python
# Conceptual task scheduling
def schedule_task(task, when=None):
    if when is None:
        # Immediate execution
        self._ready.append(task)
    else:
        # Scheduled execution
        self._scheduled[task] = when
    
    # Re-sort scheduled tasks by priority
    self._scheduled = dict(sorted(self._scheduled.items(), key=lambda x: x[1]))
```

Tasks are scheduled using:

- **Immediate**: `call_soon()`, `call_soon_threadsafe()`
- **Delayed**: `call_later(delay)`, `call_at(when)`
- **I/O-bound**: `add_reader()`, `add_writer()`


## Coroutine State Machine

Coroutines are implemented as generator-based state machines with these states:

```mermaid
stateDiagram-v2
    [*] --> Created: coroutine() called
    Created --> Suspended: await expression
    Suspended --> Running: Event loop resumes
    Running --> Suspended: await expression
    Running --> Completed: No more awaits
    Completed --> [*]: result returned
    Suspended --> Cancelled: task.cancel()
    Cancelled --> [*]
```


### Coroutine Internal States

| State | Internal Representation | Trigger |
| :-- | :-- | :-- |
| Created | `coroutine` object | `async def` function called |
| Suspended | `coroutine` with `gi_frame` | `await` expression reached |
| Running | Frame active on stack | Event loop resumes coroutine |
| Completed | `gi_closed` = True | Coroutine returns |
| Cancelled | `CancelledError` raised | `task.cancel()` called |

```python
# Coroutine state inspection
import inspect

async def example():
    await asyncio.sleep(1)
    return "done"

coro = example()
print(inspect.getstate(coro))  # 'created'
await coro
print(inspect.getstate(coro))  # 'closed'
```


## Awaitable Protocol

The awaitable protocol defines objects that can be used in `await` expressions:

```python
# Awaitable protocol interface
class Awaitable:
    def __await__(self):
        """
        Must return an iterator that yields:
        - None: suspend until resumed
        - Future: suspend until Future resolves
        - Coroutine: suspend until Coroutine completes
        
        Returns iterator yielding suspend points.
        """
        raise NotImplementedError
```


### `__await__()` Implementation Details

```python
class CustomAwaitable:
    def __init__(self, value):
        self._value = value
        self._future = asyncio.Future()
    
    def __await__(self):
        # Must return an iterator
        yield self._future  # Suspend until future resolves
        return self._value
    
    def resolve(self, value):
        self._value = value
        self._future.set_result(value)
```

The `__await__()` method must return an iterator. When the event loop encounters an awaitable:

1. Calls `awaitable.__await__()` to get iterator
2. Calls `iterator.__next__()` to get first yield
3. If yielded value is a Future, registers callback
4. When Future resolves, callback calls `iterator.__next__()` again
5. Repeat until iterator raises `StopIteration`

## Custom Awaitables

Creating custom awaitables requires implementing the awaitable protocol:

```python
import asyncio
from typing import Any, Iterator, Union
from asyncio import Future

class RateLimitedAwaitable:
    """Awaitable that enforces rate limiting"""
    
    def __init__(self, func, *args, limiter: asyncio.Semaphore):
        self._func = func
        self._args = args
        self._limiter = limiter
        self._result = None
    
    def __await__(self) -> Iterator[Union[None, Future]]:
        # Acquire rate limit semaphore
        yield self._limiter.acquire()
        
        # Execute function
        self._result = self._func(*self._args)
        
        # Release semaphore
        yield self._limiter.release()
        
        return self._result

# Usage
async def fetch_data(url):
    limiter = asyncio.Semaphore(10)  # Max 10 concurrent requests
    return await RateLimitedAwaitable(http_get, url, limiter)
```


### Generator-Based Awaitables

```python
def generator_awaitable(value):
    """Generator function that becomes awaitable"""
    yield asyncio.sleep(1)  # Suspend
    yield asyncio.sleep(1)  # Suspend again
    return value * 2

async def use_generator():
    result = await generator_awaitable(5)
    return result  # 10
```


## Custom Task Implementations

### Custom Task Class

```python
import asyncio
from asyncio import Task, Future
from typing import Any, Coroutine

class LoggingTask(Task):
    """Task with logging and metrics"""
    
    def __init__(
        self,
        coro: Coroutine[Any, Any, Any],
        *,
        name: str = None,
        loop: asyncio.AbstractEventLoop = None
    ):
        super().__init__(coro, loop=loop, name=name)
        self._start_time = loop.time()
        self._steps = 0
        
    def __step(self, exc: Any = None) -> None:
        """Override step for logging"""
        self._steps += 1
        print(f"[{self.get_name()}] Step {self._steps}")
        
        if exc is not None:
            print(f"[{self.get_name()}] Exception: {exc}")
        
        super().__step__(exc)
    
    def get_metrics(self) -> dict:
        return {
            'name': self.get_name(),
            'steps': self._steps,
            'duration': self.loop.time() - self._start_time
        }

# Usage
async def worker(id: int):
    await asyncio.sleep(0.1)
    return f"worker {id} done"

loop = asyncio.get_event_loop()
task = LoggingTask(worker(1), name="worker-1", loop=loop)
result = await task
print(task.get_metrics())
```


### Task Group Implementation

```python
class TaskGroup:
    """Structured concurrency task group"""
    
    def __init__(self):
        self._tasks = []
        self._exceptions = []
        self._been_closed = False
    
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.wait_all()
        if self._exceptions:
            raise ExceptionGroup("TaskGroup errors", self._exceptions)
        return False
    
    def create_task(self, coro):
        if self._been_closed:
            raise RuntimeError("TaskGroup closed")
        
        task = asyncio.create_task(coro)
        task.add_done_callback(self._handle_done)
        self._tasks.append(task)
        return task
    
    def _handle_done(self, task: asyncio.Task):
        if task.cancelled():
            self._exceptions.append(task.cancelled())
        elif task.exception():
            self._exceptions.append(task.exception())
    
    async def wait_all(self):
        await asyncio.gather(*self._tasks, return_exceptions=True)
        self._been_closed = True

# Usage
async def structured_concurrency():
    async with TaskGroup() as group:
        t1 = group.create_task(fetch_url("https://api.example.com/1"))
        t2 = group.create_task(fetch_url("https://api.example.com/2"))
        t3 = group.create_task(fetch_url("https://api.example.com/3"))
    
    # All tasks complete or fail together
```


## Context Variables

Context variables provide per-context state isolation in async code:

```python
import asyncio
from contextvars import ContextVar

# Define context variable
request_id = ContextVar('request_id', default=None)

async def handle_request():
    # Set context variable for this request
    token = request_id.set(f"req-{asyncio.get_event_loop().time()}")
    
    try:
        await process_data()
    finally:
        # Reset context variable
        request_id.reset(token)

async def process_data():
    # Access context variable
    current_id = request_id.get()
    print(f"Processing with request ID: {current_id}")
```


### Context Variables Internals

```mermaid
flowchart TD
    A[Async Function Called] --> B[Create Context Copy]
    B --> C[Context Variables Scoped]
    C --> D[Task Executes]
    D --> E[Context Variable Set]
    E --> F[Value Bound to Context]
    F --> G[Task Schedules Callback]
    G --> H[Callback Runs in Same Context]
    H --> I[Context Variable Accessible]
```

Context variables are implemented as a tree structure where:

- Each context is a node
- Child contexts inherit parent variables
- `set()` creates a new branch
- `reset()` returns to parent branch

```python
# Context inspection
import contextvars

ctx = contextvars.copy_context()
print(ctx)  # Context({...})

token = request_id.set("value")
new_ctx = contextvars.copy_context()
print(request_id.get(new_ctx))  # "value"

request_id.reset(token)
print(request_id.get(ctx))  # None (default)
```


## Async Context Managers

Async context managers enable async setup/teardown with `async with`:

```python
import asyncio
from typing import Any, AsyncIterator

class AsyncDatabaseConnection:
    """Async database connection manager"""
    
    def __init__(self, url: str):
        self.url = url
        self.connection = None
    
    async def __aenter__(self) -> 'AsyncDatabaseConnection':
        """Async setup - called when entering 'async with'"""
        print(f"Connecting to {self.url}")
        self.connection = await self._connect()
        return self
    
    async def __aexit__(self, 
                      exc_type: Any, 
                      exc_val: Any, 
                      exc_tb: Any) -> bool:
        """Async teardown - called when exiting 'async with'"""
        print(f"Closing connection to {self.url}")
        if self.connection:
            await self._disconnect()
            self.connection = None
        
        # Return False to propagate exceptions, True to suppress
        return False
    
    async def _connect(self) -> Any:
        # Simulate async connection
        await asyncio.sleep(0.1)
        return {"connected": True, "url": self.url}
    
    async def _disconnect(self) -> None:
        # Simulate async disconnect
        await asyncio.sleep(0.05)
    
    def query(self, sql: str) -> Any:
        return f"Executing: {sql}"

# Usage
async def use_db():
    async with AsyncDatabaseConnection("postgresql://localhost/db") as db:
        result = db.query("SELECT * FROM users")
        print(result)
```


### Async Context Manager Protocol

| Method | Signature | When Called |
| :-- | :-- | :-- |
| `__aenter__` | `async def __aenter__(self) -> T` | Before entering `async with` block |
| `__aexit__` | `async def __aexit__(self, exc_type, exc_val, exc_tb) -> bool` | After exiting `async with` block |

```python
# Using asynccontextmanager decorator
from contextlib import asynccontextmanager

@asynccontextmanager
async def async_resource(name: str):
    """Factory for async context managers"""
    print(f"Acquiring {name}")
    resource = await acquire_resource(name)
    
    try:
        yield resource
    finally:
        print(f"Releasing {name}")
        await release_resource(resource)

async def use_resource():
    async with async_resource("database") as db:
        await db.query("SELECT * FROM users")
```


## Async Iterators

Async iterators enable async iteration with `async for`:

```python
import asyncio
from typing import Any, AsyncIterator

class AsyncRange:
    """Async iterator that yields numbers 0 to n-1"""
    
    def __init__(self, n: int):
        self.n = n
        self.current = 0
    
    def __aiter__(self) -> AsyncIterator[int]:
        """Return async iterator (called once at start of async for)"""
        return self
    
    async def __anext__(self) -> int:
        """Return next value (called repeatedly)"""
        if self.current >= self.n:
            raise StopAsyncIteration
        
        # Simulate async operation
        await asyncio.sleep(0.01)
        
        value = self.current
        self.current += 1
        return value

# Usage
async def use_async_range():
    async for i in AsyncRange(5):
        print(i)  # 0, 1, 2, 3, 4
```


### Async Iterator Protocol

| Method | Signature | Purpose |
| :-- | :-- | :-- |
| `__aiter__` | `def __aiter__(self) -> AsyncIterator[T]` | Returns async iterator object |
| `__anext__` | `async def __anext__(self) -> T` | Returns next value or raises `StopAsyncIteration` |

```python
# Async generator (simpler syntax)
async def async_range(n: int):
    """Async generator for range"""
    for i in range(n):
        await asyncio.sleep(0.01)
        yield i

async def use_async_gen():
    async for i in async_range(5):
        print(i)
```


### Async Iterator with Buffers

```python
class AsyncBufferedReader:
    """Async iterator reading from buffer"""
    
    def __init__(self, buffer: asyncio.Queue):
        self.buffer = buffer
    
    def __aiter__(self):
        return self
    
    async def __anext__(self):
        try:
            # Wait for item with timeout
            item = await asyncio.wait_for(self.buffer.get(), timeout=1.0)
            return item
        except asyncio.TimeoutError:
            raise StopAsyncIteration

# Usage
async def buffer_example():
    queue = asyncio.Queue()
    
    # Producer
    async def producer():
        for i in range(5):
            await queue.put(i)
            await asyncio.sleep(0.1)
    
    # Consumer
    async def consumer():
        async for item in AsyncBufferedReader(queue):
            print(f"Consumed: {item}")
    
    await asyncio.gather(producer(), consumer())
```


## Structured Concurrency

Structured concurrency organizes async tasks into lifecycles with clear boundaries:

```mermaid
flowchart TD
    A[Nursery/TaskGroup Created] --> B[Tasks Spawned]
    B --> C{All Tasks Complete?}
    C -->|Yes| D[Nursery Exits]
    C -->|No - Exception| E[CANCEL ALL CHILD TASKS]
    E --> D
    D --> F[Parent Continues]
```


### Key Principles

1. **Explicit lifecycle**: Tasks are created and joined in explicit scopes
2. **Automatic cancellation**: Exceptions cancel all children
3. **Error propagation**: Exceptions bubble up through scopes
4. **No orphaned tasks**: All tasks must be joined
```python
import asyncio
from typing import Any, Coroutine, List

class Nursery:
    """Structured concurrency nursery"""
    
    def __init__(self):
        self.tasks: List[asyncio.Task] = []
        self.exceptions: List[Exception] = []
        self.cancelled = False
    
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, 
                       exc_type: Any, 
                       exc_val: Any, 
                       exc_tb: Any) -> bool:
        # Cancel all tasks if exception occurred
        if exc_type is not None:
            self.cancelled = True
            for task in self.tasks:
                task.cancel()
        
        # Wait for all tasks
        results = await asyncio.gather(
            *self.tasks, 
            return_exceptions=True
        )
        
        # Collect exceptions
        for result in results:
            if isinstance(result, Exception):
                self.exceptions.append(result)
        
        # Propagate exception if we had one
        if exc_type is not None:
            return False  # Don't suppress
        
        # Raise if we collected exceptions
        if self.exceptions:
            raise ExceptionGroup("Nursery errors", self.exceptions)
        
        return False
    
    def start(self, coro: Coroutine):
        if self.cancelled:
            raise RuntimeError("Nursery cancelled")
        
        task = asyncio.create_task(coro)
        self.tasks.append(task)
        return task

# Usage with structured concurrency
async def structured_example():
    async with Nursery() as nursery:
        t1 = nursery.start(fetch_url("https://api.example.com/1"))
        t2 = nursery.start(fetch_url("https://api.example.com/2"))
        t3 = nursery.start(fetch_url("https://api.example.com/3"))
    
    # All tasks complete together or fail together
    print("All requests completed")
```


### asyncio.TaskGroup (Python 3.11+)

```python
import asyncio

async def task_group_example():
    async with asyncio.TaskGroup() as tg:
        tg.create_task(fetch_url("https://api.example.com/1"))
        tg.create_task(fetch_url("https://api.example.com/2"))
        tg.create_task(fetch_url("https://api.example.com/3"))
    
    # All tasks complete or task group raises ExceptionGroup
```


## Performance Optimization

### Optimization Strategies

| Strategy | Technique | Impact |
| :-- | :-- | :-- |
| Reduce awaits | Batch operations, minimize yield points | 20-40% faster |
| Avoid context switches | Use `asyncio.gather()` instead of sequential awaits | 30-50% faster |
| Optimize I/O | Use connection pooling, batch requests | 50-100% faster |
| Memory efficiency | Use `asyncio.Queue` with maxsize, avoid large buffers | Reduced GC pressure |
| CPU optimization | Use `to_thread()` for CPU-bound work | Prevents blocking |

### Reducing Await Points

```python
# Bad: Excessive awaits
async def bad_implementation():
    result1 = await fetch_user(1)
    result2 = await fetch_user(2)
    result3 = await fetch_user(3)
    result4 = await fetch_user(4)
    result5 = await fetch_user(5)
    return combine(result1, result2, result3, result4, result5)

# Good: Batched awaits
async def good_implementation():
    users = await asyncio.gather(
        fetch_user(1), fetch_user(2), fetch_user(3),
        fetch_user(4), fetch_user(5)
    )
    return combine(*users)

# Better: Single await with batching
async def best_implementation():
    users = await fetch_users_batch([1, 2, 3, 4, 5])
    return combine(*users)
```


### Connection Pooling

```python
import asyncio
from aiohttp import ClientSession, TCPConnector

class ConnectionPool:
    """Async connection pool"""
    
    def __init__(self, 
                 base_url: str, 
                 max_connections: int = 100):
        self.base_url = base_url
        self.connector = TCPConnector(limit=max_connections)
        self.session = None
    
    async def __aenter__(self):
        self.session = ClientSession(
            connector=self.connector,
            base_url=self.base_url
        )
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self.session:
            await self.session.close()
    
    async def get(self, path: str):
        return await self.session.get(path)

# Usage
async def use_pool():
    async with ConnectionPool("https://api.example.com") as pool:
        results = await asyncio.gather(
            pool.get("/users/1"),
            pool.get("/users/2"),
            pool.get("/users/3"),
            pool.get("/users/4"),
            pool.get("/users/5")
        )
```


## Profiling Async Applications

### Async Profiling Tools

```python
import asyncio
import time
from typing import Any, Coroutine
import functools

class AsyncProfiler:
    """Profile async function execution"""
    
    def __init__(self):
        self.timings = {}
    
    def profile(self, func: Coroutine):
        """Profile a coroutine"""
        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            start = time.perf_counter()
            try:
                result = await func(*args, **kwargs)
                end = time.perf_counter()
                
                func_name = func.__name__
                self.timings[func_name] = self.timings.get(func_name, 0) + (end - start)
                
                return result
            except Exception as e:
                end = time.perf_counter()
                func_name = func.__name__
                self.timings[func_name] = self.timings.get(func_name, 0) + (end - start)
                raise
        
        return wrapper
    
    def report(self):
        """Print profiling report"""
        print("Async Profiling Report:")
        for func, duration in sorted(self.timings.items(), key=lambda x: x[1], reverse=True):
            print(f"  {func}: {duration:.4f}s")

# Usage
async def profile_example():
    profiler = AsyncProfiler()
    
    @profiler.profile
    async def fetch_user(id: int):
        await asyncio.sleep(0.1)
        return {"id": id}
    
    @profiler.profile
    async def fetch_posts(user_id: int):
        await asyncio.sleep(0.05)
        return [{"user_id": user_id, "id": i} for i in range(3)]
    
    @profiler.profile
    async def process_user(id: int):
        user = await fetch_user(id)
        posts = await fetch_posts(user["id"])
        return {"user": user, "posts": posts}
    
    await asyncio.gather(
        process_user(1), process_user(2), process_user(3)
    )
    
    profiler.report()
```


### Using aioprofiler

```bash
pip install aioprofiler
```

```python
import asyncio
from aioprofiler import AsyncProfiler

async def profile_with_aio():
    profiler = AsyncProfiler()
    
    async with profiler.span("fetch_users"):
        users = await fetch_users_batch([1, 2, 3])
    
    async with profiler.span("fetch_posts"):
        posts = await fetch_posts_batch(users)
    
    profiler.print_report()
```


### Memory Profiling

```python
import asyncio
import tracemalloc

async def profile_memory():
    tracemalloc.start()
    
    # Async operations
    results = await asyncio.gather(
        fetch_large_dataset(1),
        fetch_large_dataset(2),
        fetch_large_dataset(3)
    )
    
    # Get memory stats
    stats = tracemalloc.get_top_statistics(10)
    print("Memory Usage:")
    for stat in stats:
        print(f"  {stat.traceback}: {stat.size / 1024 / 1024:.2f} MB")
    
    tracemalloc.stop()
```


## Memory Management

### Async Memory Patterns

```mermaid
flowchart TD
    A[Coroutine Created] --> B[Frame Object Allocated]
    B --> C[Generator State Stored]
    C --> D{Await Reached?}
    D -->|Yes| E[Frame Suspended, State Saved]
    D -->|No| F[Frame Completed]
    E --> G[Future Callback Registered]
    G --> H[Future Resolves]
    H --> I[Frame Resumed]
    I --> D
    F --> J[Frame GC'd]
```


### Memory Leak Prevention

```python
import asyncio
from typing import Any, Set

class MemorySafeTaskManager:
    """Prevent task reference leaks"""
    
    def __init__(self):
        self._tasks: Set[asyncio.Task] = set()
        self._completed: Set[asyncio.Task] = set()
    
    def create_task(self, coro):
        task = asyncio.create_task(coro)
        self._tasks.add(task)
        
        # Auto-remove from set when completed
        task.add_done_callback(self._on_task_done)
        return task
    
    def _on_task_done(self, task: asyncio.Task):
        self._tasks.discard(task)
        self._completed.add(task)
        
        # Limit completed tasks to prevent memory growth
        if len(self._completed) > 1000:
            self._completed.clear()
    
    async def wait_all(self):
        if self._tasks:
            await asyncio.gather(*self._tasks, return_exceptions=True)

# Usage
async def safe_task_management():
    manager = MemorySafeTaskManager()
    
    for i in range(100):
        manager.create_task(worker(i))
    
    await manager.wait_all()
    print(f"Completed: {len(manager._completed)} tasks")
```


### Coroutine Frame Cleanup

```python
import asyncio
import gc

async def cleanup_example():
    # Create many coroutines
    coroutines = []
    for i in range(10000):
        coro = worker(i)
        coroutines.append(coro)
    
    # Execute and cleanup
    await asyncio.gather(*coroutines)
    
    # Force garbage collection
    gc.collect()
    
    # Verify cleanup
    print(f"Gen objects remaining: {gc.get_count()}")

async def worker(i):
    await asyncio.sleep(0.001)
    return i
```


## Interaction with Threads

### Async-to-Thread Integration

```python
import asyncio
import concurrent.futures

async def thread_integration():
    loop = asyncio.get_event_loop()
    
    # Method 1: asyncio.to_thread() (Python 3.9+)
    result1 = await asyncio.to_thread(cpu_bound_function, 100)
    
    # Method 2: run_in_executor()
    executor = concurrent.futures.ThreadPoolExecutor(max_workers=4)
    result2 = await loop.run_in_executor(executor, cpu_bound_function, 200)
    
    # Method 3: run_in_default_executor()
    result3 = await loop.run_in_default_executor(cpu_bound_function, 300)
    
    return result1, result2, result3

def cpu_bound_function(n):
    """CPU-bound function that blocks"""
    total = 0
    for i in range(n * 1000000):
        total += i
    return total
```


### `asyncio.to_thread()` Internals

```python
# Simplified to_thread implementation
async def to_thread(func, *args, **kwargs):
    loop = asyncio.get_event_loop()
    
    # Create future for thread result
    future = loop.create_future()
    
    def thread_worker():
        try:
            result = func(*args, **kwargs)
            loop.call_soon_threadsafe(future.set_result, result)
        except Exception as e:
            loop.call_soon_threadsafe(future.set_exception, e)
    
    # Run in default thread pool
    thread = threading.Thread(target=thread_worker)
    thread.start()
    
    # Wait for result without blocking event loop
    return await future
```


### `run_in_executor()` Comparison

| Method | Thread Pool | Use Case | Performance |
| :-- | :-- | :-- | :-- |
| `to_thread()` | Default (max_workers=5) | Quick CPU-bound tasks | Fastest setup |
| `run_in_executor()` | Custom ThreadPoolExecutor | Controlled concurrency | Best for production |
| `run_in_default_executor()` | Default executor | Legacy code | Slower |

```python
# Custom executor with backpressure
async def controlled_thread_execution():
    loop = asyncio.get_event_loop()
    
    # Custom executor with limits
    executor = concurrent.futures.ThreadPoolExecutor(
        max_workers=10,
        thread_name_prefix="worker"
    )
    
    # Semaphore for backpressure
    semaphore = asyncio.Semaphore(5)
    
    async def controlled_task(func, *args):
        async with semaphore:
            return await loop.run_in_executor(executor, func, *args)
    
    # Submit tasks with backpressure
    results = await asyncio.gather(
        controlled_task(cpu_work, 1),
        controlled_task(cpu_work, 2),
        controlled_task(cpu_work, 3),
        controlled_task(cpu_work, 4),
        controlled_task(cpu_work, 5),
        controlled_task(cpu_work, 6),  # Will wait for semaphore
    )
    
    executor.shutdown(wait=True)
    return results
```


## Interaction with Multiprocessing

### Async Multiprocessing Patterns

```python
import asyncio
import multiprocessing as mp
from multiprocessing import Process, Queue

async def multiprocess_integration():
    # Create multiprocessing queue
    queue = mp.Queue()
    
    # Spawn worker processes
    processes = []
    for i in range(4):
        p = Process(target=worker_process, args=(i, queue))
        p.start()
        processes.append(p)
    
    # Collect results asynchronously
    results = []
    for i in range(100):
        result = await queue.get()  # Blocks! Use async wrapper
        results.append(result)
    
    # Cleanup
    for p in processes:
        p.terminate()
    
    return results

def worker_process(pid: int, queue: Queue):
    """Multiprocessing worker"""
    for i in range(25):
        result = {"pid": pid, "id": i, "data": i * 2}
        queue.put(result)
```


### Async Multiprocessing Queue Wrapper

```python
import asyncio
import multiprocessing as mp

class AsyncQueue:
    """Async wrapper for multiprocessing.Queue"""
    
    def __init__(self, maxsize: int = 0):
        self._queue = mp.Queue(maxsize=maxsize)
        self._reader = None
        self._writer = None
    
    async def put(self, item):
        """Async put"""
        # Use thread to avoid blocking
        await asyncio.to_thread(self._queue.put, item)
    
    async def get(self):
        """Async get"""
        return await asyncio.to_thread(self._queue.get)
    
    def close(self):
        self._queue.close()

async def async_multiprocess():
    queue = AsyncQueue(maxsize=100)
    
    # Spawn processes
    processes = []
    for i in range(4):
        p = mp.Process(target=worker, args=(i, queue))
        p.start()
        processes.append(p)
    
    # Collect results asynchronously
    results = []
    for i in range(100):
        result = await queue.get()
        results.append(result)
    
    # Cleanup
    queue.close()
    for p in processes:
        p.terminate()
    
    return results

def worker(pid: int, queue: AsyncQueue):
    for i in range(25):
        queue.put({"pid": pid, "id": i})
```


### asyncio.Process (Python 3.8+)

```python
import asyncio

async def subprocess_example():
    # Create subprocess
    process = await asyncio.create_subprocess_exec(
        "python", "-c", "print('hello'); import time; time.sleep(1)",
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    
    # Read output asynchronously
    stdout, stderr = await process.communicate()
    
    print(f"Output: {stdout.decode()}")
    print(f"Exit code: {process.returncode}")

async def subprocess_streaming():
    process = await asyncio.create_subprocess_exec(
        "tail", "-f", "/var/log/syslog",
        stdout=asyncio.subprocess.PIPE
    )
    
    # Stream output
    reader = asyncio.StreamReader()
    protocol = asyncio.StreamReaderProtocol(reader)
    process.stdout.set_protocol(protocol)
    
    async for line in reader:
        print(f"LOG: {line.decode()}", flush=True)
```


## CPython Asyncio Design

### Core Design Principles

1. **Single-threaded event loop**: All async code runs in one thread
2. **Cooperative scheduling**: Coroutines explicitly yield with `await`
3. **Non-blocking I/O**: I/O operations don't block the event loop
4. **Future-based**: All async operations return Future objects
5. **Context isolation**: Context variables provide per-task state

### Implementation Architecture

```mermaid
flowchart TB
    subgraph CLevel ["C Level (CPython)"]
        GIL[GIL]
        CCoroutine[PyCoroObject]
        CFuture[PyFutureObject]
        CEventLoop[EventLoop C Struct]
    end
    
    subgraph PythonLevel ["Python Level"]
        AsyncDef[async def]
        Await[await]
        Task[asyncio.Task]
        Future[asyncio.Future]
    end
    
    subgraph PlatformLevel ["Platform Level"]
        Selector[select/poll/epoll]
        Signals[Signal Handlers]
        Threads[Thread Pool]
    end
    
    AsyncDef --> CCoroutine
    Await --> CFuture
    Task --> CEventLoop
    Future --> CFuture
    CEventLoop --> Selector
    CEventLoop --> Signals
    CEventLoop --> Threads
    GIL --> CCoroutine
    GIL --> CFuture
    GIL --> CEventLoop
```


### Key C Structures

```c
// Simplified C structures (conceptual)
typedef struct {
    PyObject_HEAD
    PyObject *gi_code;          // Code object
    PyObject *gi_frame;         // Frame object
    PyObject *gi_waiting;       // What we're awaiting
    PyObject *gi_result;        // Result value
    int gi_closed;              // Whether closed
} PyCoroObject;

typedef struct {
    PyObject_HEAD
    PyObject *fu_result;        // Result value
    PyObject *fu_exception;     // Exception value
    PyObject *fu_callbacks;     // Callback list
    int fu_done;                // Whether completed
    int fu_cancelled;           // Whether cancelled
} PyFutureObject;
```


### Coroutine Implementation

```python
# How async def becomes a coroutine
import dis

async def example():
    await asyncio.sleep(1)
    return "done"

# Disassemble to see opcode
dis.dis(example)

# Output shows:
#   0 LOAD_CONST               1 (None)
#   2 MAKE_COROUTINE           0
#   4 RETURN_VALUE
```

The `MAKE_COROUTINE` opcode creates a `PyCoroObject` with:

- Code object
- Frame for execution
- State machine for suspension/resumption


## Production Architectures

### Microservices Async Architecture

```mermaid
flowchart TB
    subgraph APIGateway ["API Gateway"]
        Gateway[Async HTTP Gateway]
        RateLimit[Rate Limiter]
    end
    
    subgraph ServiceLayer ["Service Layer"]
        UserSvc[User Service]
        OrderSvc[Order Service]
        PaymentSvc[Payment Service]
    end
    
    subgraph DataLayer ["Data Layer"]
        Redis[Redis Cache]
        DB[PostgreSQL]
        Queue[Redis Queue]
    end
    
    Gateway --> RateLimit
    RateLimit --> UserSvc
    RateLimit --> OrderSvc
    RateLimit --> PaymentSvc
    UserSvc --> Redis
    UserSvc --> DB
    OrderSvc --> DB
    OrderSvc --> Queue
    PaymentSvc --> DB
```


### Async HTTP Service Pattern

```python
import asyncio
from aiohttp import web
from typing import Dict, Any

class AsyncService:
    """Production async service pattern"""
    
    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self.db_pool = None
        self.cache = None
        self.task_group = None
    
    async def startup(self):
        """Initialize resources"""
        # Create DB connection pool
        self.db_pool = await create_db_pool(self.config['database'])
        
        # Initialize cache
        self.cache = await create_redis_client(self.config['redis'])
        
        # Create task group for background tasks
        self.task_group = asyncio.TaskGroup()
    
    async def shutdown(self):
        """Cleanup resources"""
        if self.task_group:
            await self.task_group.__aexit__(None, None, None)
        
        if self.cache:
            await self.cache.close()
        
        if self.db_pool:
            await self.db_pool.close()
    
    async def handle_request(self, request: web.Request):
        """Async request handler"""
        try:
            # Async database query
            user = await self.db_pool.fetchone(
                "SELECT * FROM users WHERE id = %s",
                request.query['user_id']
            )
            
            # Async cache check
            cache_key = f"user:{user['id']}"
            cached = await self.cache.get(cache_key)
            
            if cached:
                return web.json_response(cached)
            
            # Process and cache
            result = await self.process_user(user)
            await self.cache.set(cache_key, result, expire=300)
            
            return web.json_response(result)
        
        except Exception as e:
            return web.json_response(
                {"error": str(e)}, 
                status=500
            )

# Application factory
def create_app():
    app = web.Application()
    service = AsyncService(load_config())
    
    app.on_startup.append(lambda app: service.startup())
    app.on_shutdown.append(lambda app: service.shutdown())
    
    app.add_routes([
        web.get('/users/{user_id}', service.handle_request)
    ])
    
    return app
```


### Background Task Manager

```python
import asyncio
from typing import Callable, Any, Coroutine

class BackgroundTaskManager:
    """Manage background async tasks"""
    
    def __init__(self, max_concurrent: int = 100):
        self.semaphore = asyncio.Semaphore(max_concurrent)
        self.tasks = set()
        self.errors = []
    
    async def submit(self, coro: Coroutine):
        """Submit background task"""
        task = asyncio.create_task(self._run_with_semaphore(coro))
        self.tasks.add(task)
        task.add_done_callback(self._on_task_done)
        return task
    
    async def _run_with_semaphore(self, coro: Coroutine):
        """Run with concurrency limit"""
        async with self.semaphore:
            return await coro
    
    def _on_task_done(self, task: asyncio.Task):
        """Handle task completion"""
        self.tasks.discard(task)
        
        if task.cancelled():
            self.errors.append(task.cancelled())
        elif task.exception():
            self.errors.append(task.exception())
    
    async def wait_all(self, timeout: float = None):
        """Wait for all tasks"""
        if not self.tasks:
            return
        
        try:
            await asyncio.wait(
                self.tasks, 
                timeout=timeout,
                return_when=asyncio.ALL_COMPLETED
            )
        except asyncio.TimeoutError:
            # Cancel remaining tasks
            for task in self.tasks:
                task.cancel()
```


## Large Scale Async Systems

### High-Concurrency Patterns

```python
import asyncio
from asyncio import Semaphore, Queue
from typing import Any, Coroutine

class RateLimitedFetcher:
    """Rate-limited concurrent fetcher"""
    
    def __init__(self, 
                 rate_limit: int = 100,
                 timeout: float = 30.0):
        self.rate_limit = rate_limit
        self.timeout = timeout
        self.semaphore = Semaphore(rate_limit)
        self.results = []
        self.errors = []
    
    async def fetch(self, url: str) -> Any:
        """Fetch single URL with rate limiting"""
        async with self.semaphore:
            try:
                return await asyncio.wait_for(
                    self._do_fetch(url),
                    timeout=self.timeout
                )
            except Exception as e:
                self.errors.append({"url": url, "error": str(e)})
                return None
    
    async def _do_fetch(self, url: str) -> Any:
        """Actual fetch implementation"""
        # Use aiohttp or similar
        async with aiohttp.ClientSession() as session:
            async with session.get(url) as response:
                return await response.text()
    
    async def fetch_all(self, urls: list[str]) -> list[Any]:
        """Fetch all URLs with rate limiting"""
        tasks = [self.fetch(url) for url in urls]
        return await asyncio.gather(*tasks)

# Usage
async def large_scale_fetch():
    fetcher = RateLimitedFetcher(rate_limit=100)
    
    urls = [f"https://api.example.com/data/{i}" for i in range(10000)]
    
    results = await fetcher.fetch_all(urls)
    print(f"Completed: {len(results)} requests")
    print(f"Errors: {len(fetcher.errors)}")
```


### Async Worker Pool

```python
import asyncio
from asyncio import Queue, Semaphore
from typing import Any, Callable, Coroutine

class AsyncWorkerPool:
    """Pool of async workers"""
    
    def __init__(self, 
                 num_workers: int = 10,
                 max_queue_size: int = 1000):
        self.num_workers = num_workers
        self.queue = Queue(maxsize=max_queue_size)
        self.semaphore = Semaphore(num_workers)
        self.workers = []
        self.shutdown = False
    
    async def start(self):
        """Start worker pool"""
        for i in range(self.num_workers):
            worker = asyncio.create_task(self._worker(i))
            self.workers.append(worker)
    
    async def stop(self):
        """Stop worker pool"""
        self.shutdown = True
        for worker in self.workers:
            worker.cancel()
        await asyncio.gather(*self.workers, return_exceptions=True)
    
    async def submit(self, item: Any):
        """Submit item to queue"""
        if self.shutdown:
            raise RuntimeError("Pool is shutting down")
        await self.queue.put(item)
    
    async def _worker(self, worker_id: int):
        """Worker coroutine"""
        while not self.shutdown:
            try:
                item = await asyncio.wait_for(
                    self.queue.get(), 
                    timeout=1.0
                )
                
                async with self.semaphore:
                    await self._process(item, worker_id)
                
                self.queue.task_done()
            
            except asyncio.TimeoutError:
                continue
            except Exception as e:
                print(f"Worker {worker_id} error: {e}")
    
    async def _process(self, item: Any, worker_id: int):
        """Process item (override this)"""
        await asyncio.sleep(0.1)
        print(f"Worker {worker_id} processed: {item}")

# Usage
async def worker_pool_example():
    pool = AsyncWorkerPool(num_workers=20, max_queue_size=10000)
    pool.start()
    
    # Submit work
    for i in range(5000):
        await pool.submit(i)
    
    # Wait for completion
    await pool.queue.join()
    await pool.stop()
```


### Circuit Breaker Pattern

```python
import asyncio
from enum import Enum
from typing import Any, Coroutine

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, reject requests
    HALF_OPEN = "half_open"  # Testing if recovered

class CircuitBreaker:
    """Async circuit breaker"""
    
    def __init__(self,
                 failure_threshold: int = 5,
                 recovery_timeout: float = 30.0,
                 half_open_max_calls: int = 3):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_max_calls = half_open_max_calls
        
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time = None
        self.half_open_calls = 0
    
    async def call(self, coro: Coroutine) -> Any:
        """Execute coroutine with circuit breaker"""
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                self.half_open_calls = 0
            else:
                raise CircuitBreakerOpenError("Circuit breaker is open")
        
        try:
            result = await coro
            self._on_success()
            return result
        
        except Exception as e:
            self._on_failure()
            raise
    
    def _should_attempt_reset(self) -> bool:
        """Check if enough time passed for reset"""
        if self.last_failure_time is None:
            return True
        return (asyncio.get_event_loop().time() - self.last_failure_time) >= self.recovery_timeout
    
    def _on_success(self):
        """Handle successful call"""
        if self.state == CircuitState.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.half_open_max_calls:
                self.state = CircuitState.CLOSED
                self.failure_count = 0
                self.success_count = 0
        else:
            self.failure_count = max(0, self.failure_count - 1)
    
    def _on_failure(self):
        """Handle failed call"""
        self.failure_count += 1
        self.last_failure_time = asyncio.get_event_loop().time()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN

class CircuitBreakerOpenError(Exception):
    """Circuit breaker open error"""
    pass

# Usage
async def circuit_breaker_example():
    breaker = CircuitBreaker(failure_threshold=3)
    
    async def unstable_service():
        if random.random() < 0.3:
            raise ServiceError("Service unavailable")
        return "success"
    
    for i in range(20):
        try:
            result = await breaker.call(unstable_service())
            print(f"Call {i}: {result}")
        except CircuitBreakerOpenError:
            print(f"Call {i}: Circuit breaker open")
        except ServiceError:
            print(f"Call {i}: Service error")
```


## Interview Questions

### Core Concepts

1. **What is the difference between `asyncio.create_task()` and `asyncio.ensure_future()`?**
    - `create_task()` returns a Task, schedules immediately
    - `ensure_future()` returns a Future, can wrap existing awaitable
2. **Explain the event loop's select/poll/epoll mechanism**
    - Event loop uses OS I/O multiplexing
    - Linux: epoll (most efficient)
    - macOS/BSD: kqueue
    - Windows: SelectPoler/Proactor
3. **How does `await` work internally?**
    - Calls awaitable's `__await__()` method
    - Gets iterator, calls `__next__()`
    - Yields Future/Coroutine, registers callback
    - Callback resumes iterator when resolved
4. **What is structured concurrency and why is it important?**
    - Tasks organized in explicit lifecycles
    - Automatic cancellation on errors
    - Prevents orphaned tasks
    - Clear error propagation

### Advanced Questions

5. **Implement a custom awaitable with rate limiting**

```python
class RateLimitedAwaitable:
    def __init__(self, func, semaphore):
        self.func = func
        self.semaphore = semaphore
    
    def __await__(self):
        yield self.semaphore.acquire()
        result = self.func()
        yield self.semaphore.release()
        return result
```

6. **How do context variables work in async code?**
    - Tree structure of contexts
    - Each task has isolated context
    - `set()` creates branch, `reset()` returns to parent
    - Prevents state leakage between tasks
7. **Explain asyncio's memory management for coroutines**
    - Coroutine frames allocated on creation
    - Frames suspended at await, state saved
    - Frames garbage collected when closed
    - Watch for reference leaks in task callbacks
8. **When would you use `to_thread()` vs `run_in_executor()`?**
    - `to_thread()`: Quick CPU-bound, default pool (5 workers)
    - `run_in_executor()`: Controlled concurrency, custom pool
    - Use semaphore for backpressure with custom executor

## Advanced Exercises

### Exercise 1: Custom Async Iterator with Backpressure

```python
import asyncio
from asyncio import Queue, Semaphore

class BackpressureAsyncIterator:
    """Async iterator with producer/consumer backpressure"""
    
    def __init__(self, max_buffer: int = 100):
        self.queue = Queue(maxsize=max_buffer)
        self.producer_done = False
    
    async def produce(self, items: list):
        """Producer coroutine"""
        for item in items:
            await self.queue.put(item)
        self.producer_done = True
    
    def __aiter__(self):
        return self
    
    async def __anext__(self):
        if self.producer_done and self.queue.empty():
            raise StopAsyncIteration
        
        try:
            return await asyncio.wait_for(
                self.queue.get(), 
                timeout=1.0
            )
        except asyncio.TimeoutError:
            if self.producer_done:
                raise StopAsyncIteration
            raise

# Implement producer/consumer with backpressure
async def exercise1():
    iterator = BackpressureAsyncIterator(max_buffer=50)
    
    # Producer
    async def producer():
        await iterator.produce(range(1000))
    
    # Consumer
    async def consumer():
        count = 0
        async for item in iterator:
            count += 1
            await asyncio.sleep(0.001)  # Simulate processing
        print(f"Consumed {count} items")
    
    await asyncio.gather(producer(), consumer())
```


### Exercise 2: Async Rate Limiter with Token Bucket

```python
import asyncio
import time
from typing import Any, Coroutine

class TokenBucketRateLimiter:
    """Token bucket rate limiter for async"""
    
    def __init__(self, 
                 rate: float,  # tokens per second
                 capacity: int):  # max tokens
        self.rate = rate
        self.capacity = capacity
        self.tokens = capacity
        self.last_update = time.time()
        self.semaphore = asyncio.Semaphore(1)
    
    async def acquire(self):
        """Acquire token with rate limiting"""
        async with self.semaphore:
            # Refill tokens based on time passed
            now = time.time()
            elapsed = now - self.last_update
            self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
            self.last_update = now
            
            if self.tokens >= 1:
                self.tokens -= 1
                return True
            
            # Calculate wait time
            wait_time = (1 - self.tokens) / self.rate
            await asyncio.sleep(wait_time)
            
            self.tokens = 0
            self.last_update = time.time()
            return True
    
    async def call(self, coro: Coroutine) -> Any:
        """Rate-limited coroutine execution"""
        await self.acquire()
        return await coro

# Implement rate-limited API client
async def exercise2():
    limiter = TokenBucketRateLimiter(rate=10.0, capacity=20)
    
    async def fetch_api(endpoint: str):
        await asyncio.sleep(0.01)
        return {"endpoint": endpoint, "status": "ok"}
    
    endpoints = [f"/api/{i}" for i in range(100)]
    
    tasks = [
        limiter.call(fetch_api(endpoint))
        for endpoint in endpoints
    ]
    
    results = await asyncio.gather(*tasks)
    print(f"Fetched {len(results)} endpoints with rate limiting")
```


### Exercise 3: Async Connection Pool with LRU

```python
import asyncio
from asyncio import Lock
from collections import OrderedDict
from typing import Any, Callable

class AsyncConnectionPool:
    """Async connection pool with LRU eviction"""
    
    def __init__(self, 
                 factory: Callable,
                 max_size: int = 10,
                 ttl: float = 300.0):
        self.factory = factory
        self.max_size = max_size
        self.ttl = ttl
        
        self.connections = OrderedDict()
        self.lock = Lock()
        self.available = asyncio.Queue(maxsize=max_size)
    
    async def acquire(self):
        """Acquire connection from pool"""
        async with self.lock:
            # Try to get existing connection
            if self.connections:
                # LRU: get first (oldest) connection
                conn, created_at = self.connections.popitem(last=False)
                self.connections[conn] = created_at  # Mark as recently used
                return conn
            
            # Create new connection
            if self.available.qsize() < self.max_size:
                conn = await self.factory()
                self.connections[conn] = asyncio.get_event_loop().time()
                return conn
            
            # Pool full, wait for connection
        return await self.available.get()
    
    async def release(self, conn: Any):
        """Release connection to pool"""
        async with self.lock:
            if conn in self.connections:
                # Update LRU timestamp
                self.connections[conn] = asyncio.get_event_loop().time()
        
        self.available.put_nowait(conn)
    
    async def close_all(self):
        """Close all connections"""
        async with self.lock:
            for conn in self.connections:
                await self.factory_close(conn)
            self.connections.clear()
        
        while not self.available.empty():
            conn = await self.available.get()
            await self.factory_close(conn)

# Implement connection pool
async def exercise3():
    async def create_connection():
        await asyncio.sleep(0.01)
        return {"id": asyncio.get_event_loop().time()}
    
    async def close_connection(conn):
        await asyncio.sleep(0.005)
    
    pool = AsyncConnectionPool(
        factory=create_connection,
        max_size=5,
        ttl=60.0
    )
    
    # Override close for testing
    pool.factory_close = close_connection
    
    async def worker(id: int):
        conn = await pool.acquire()
        await asyncio.sleep(0.05)
        await pool.release(conn)
        return id
    
    tasks = [worker(i) for i in range(20)]
    results = await asyncio.gather(*tasks)
    
    await pool.close_all()
    print(f"Completed {len(results)} workers with connection pooling")
```


## Complete Asyncio Cheat Sheet

### Core Functions

```python
# Event loop
asyncio.run(coro)           # Run coroutine (main entry)
asyncio.get_event_loop()    # Get current loop
loop.run_forever()          # Run loop forever
loop.stop()                 # Stop loop

# Task creation
asyncio.create_task(coro)   # Create task (preferred)
asyncio.ensure_future(coro) # Create future/task
loop.create_task(coro)      # Create task on loop

# Scheduling
loop.call_soon(cb, *args)        # Schedule immediately
loop.call_later(delay, cb, *args) # Schedule after delay
loop.call_at(when, cb, *args)    # Schedule at time

# I/O
loop.add_reader(fd, cb, *args)   # Add read callback
loop.add_writer(fd, cb, *args)   # Add write callback

# Threading
await asyncio.to_thread(fn, *args)          # Run in thread (3.9+)
await loop.run_in_executor(exp, fn, *args)  # Custom executor
await loop.run_in_default_executor(fn, *args)  # Default executor
```


### Async/Await Patterns

```python
# Basic async
async def func():
    await something()
    return result

# Parallel execution
results = await asyncio.gather(coro1, coro2, coro3)
results = await asyncio.gather(*coros, return_exceptions=True)

# Concurrent with timeout
result = await asyncio.wait_for(coro, timeout=5.0)

# Wait for multiple
done, pending = await asyncio.wait(coros, timeout=5.0)

# First complete
result = await asyncio.first_awaitable(coro1, coro2, coro3)
```


### Context Managers \& Iterators

```python
# Async context manager
async with resource:
    await do_something()

# Async iterator
async for item in iterator:
    process(item)

# Custom async context manager
class AsyncResource:
    async def __aenter__(self): ...
    async def __aexit__(self, exc_type, exc_val, exc_tb): ...

# Custom async iterator
class AsyncIterator:
    def __aiter__(self): ...
    async def __anext__(self): ...

# Async generator decorator
@asynccontextmanager
async def resource():
    await acquire()
    try:
        yield value
    finally:
        await release()
```


### Primitives

```python
# Semaphore
sem = asyncio.Semaphore(10)
async with sem:
    await critical()

# Lock
lock = asyncio.Lock()
async with lock:
    await modify_shared()

# Event
event = asyncio.Event()
await event.wait()
event.set()
event.clear()

# Condition
cond = asyncio.Condition()
async with cond:
    await cond.wait()
    cond.notify()

# Queue
q = asyncio.Queue(maxsize=100)
await q.put(item)
item = await q.get()
q.task_done()
await q.join()

# Event loop barrier
barrier = asyncio.Barrier(10)
await barrier.wait()
```


### Context Variables

```python
from contextvars import ContextVar

var = ContextVar('name', default=None)
token = var.set('value')
value = var.get()
var.reset(token)
```


### Task Management

```python
# Task methods
task = asyncio.create_task(coro)
await task
task.cancel()
task.cancel(msg="reason")
task.done()
task.cancelled()
task.exception()
task.result()
task.get_name()
task.set_name("name")

# Task groups (3.11+)
async with asyncio.TaskGroup():
    tg.create_task(coro1)
    tg.create_task(coro2)
```


### Subprocess

```python
# Create subprocess
proc = await asyncio.create_subprocess_exec(
    "cmd", "arg1", "arg2",
    stdout=asyncio.subprocess.PIPE
)

# Communicate
stdout, stderr = await proc.communicate()

# Stream
reader = asyncio.StreamReader()
proc.stdout.set_protocol(StreamReaderProtocol(reader))
async for line in reader:
    process(line)
```


### Error Handling

```python
# Cancel error handling
try:
    await coro
except asyncio.CancelledError:
    # Handle cancellation
    pass

# Timeout error
try:
    await asyncio.wait_for(coro, timeout=5.0)
except asyncio.TimeoutError:
    # Handle timeout
    pass

# Exception group (3.11+)
try:
    async with asyncio.TaskGroup():
        ...
except ExceptionGroup as eg:
    for exc in eg.exceptions:
        handle(exc)
```


### Performance Tips

```python
# Batch awaits
results = await asyncio.gather(*coros)

# Reduce await points
async def batch_fetch(ids):
    return await fetch_batch(ids)  # Single await

# Connection pooling
async with aiohttp.ClientSession() as session:
    results = await asyncio.gather(
        session.get(url1),
        session.get(url2),
        session.get(url3)
    )

# Backpressure
sem = asyncio.Semaphore(100)
async with sem:
    await critical_work()

# Thread for CPU-bound
result = await asyncio.to_thread(cpu_bound, data)
```


***

## Expert Summary

Advanced asyncio mastery requires understanding three layers: **user code** (coroutines, tasks, awaitables), **core runtime** (event loop, scheduler, futures), and **CPython internals** (GIL, C structures, memory). The event loop is a single-threaded state machine using OS I/O multiplexing (epoll/kqueue/select) to coordinate non-blocking operations. Coroutines implement a cooperative scheduling model where `await` suspends execution by yielding to the event loop, which resumes them when their awaited Future resolves.

Key architectural patterns include **structured concurrency** (explicit task lifecycles with automatic cancellation), **context variables** (per-task state isolation), and **async primitives** (semaphores, locks, queues for coordination). Performance optimization focuses on reducing await points, batching operations with `gather()`, connection pooling, and using `to_thread()` for CPU-bound work. Production systems require **circuit breakers**, **rate limiting**, **backpressure**, and **proper error handling** with `ExceptionGroup`.

Memory management requires watching for coroutine frame leaks, task reference cycles, and unchecked queue growth. The async ecosystem integrates with threads via executors and with multiprocessing via queue wrappers or `asyncio.create_subprocess_exec()`. Modern Python 3.11+ adds `asyncio.TaskGroup` for structured concurrency, making async code more robust and maintainable at scale.

