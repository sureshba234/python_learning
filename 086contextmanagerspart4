<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Context Managers – Part 4

## Advanced Context Managers and contextlib

```markdown
# Python Context Managers – Part 4

## Advanced Context Managers and contextlib

> **Complete expert guide to advanced context managers, contextlib internals, async patterns, thread safety, and production best practices**

---

## Table of Contents

1. [contextlib Module](#contextlib-module)
   - [contextmanager](#contextmanager)
   - [closing](#closing)
   - [suppress](#suppress)
   - [nullcontext](#nullcontext)
   - [redirect_stdout](#redirect_stdout)
   - [redirect_stderr](#redirect_stderr)
   - [ExitStack](#exitstack)
   - [AsyncExitStack](#asyncexitstack)
2. [Dynamic Context Management](#dynamic-context-management)
3. [Context Decorators](#context-decorators)
4. [Reentrant Context Managers](#reentrant-context-managers)
5. [Thread Safety](#thread-safety)
6. [Async Context Managers](#async-context-managers)
7. [async with](#async-with)
8. [Real Async Examples](#real-async-examples)
9. [Advanced Error Handling](#advanced-error-handling)
10. [Performance Analysis](#performance-analysis)
11. [CPython Internals](#cpython-internals)
12. [Production Best Practices](#production-best-practices)
13. [Anti-Patterns](#anti-patterns)
14. [Complete Context Manager Cheat Sheet](#complete-context-manager-cheat-sheet)
15. [Advanced Exercises](#advanced-exercises)
16. [Advanced Interview Questions](#advanced-interview-questions)
17. [Final Summary](#final-summary)

---

## contextlib Module

The `contextlib` module provides utility functions for working with context managers and the `with` statement. It eliminates the need to write boilerplate class-based context managers for common patterns.

### contextmanager

The `@contextmanager` decorator transforms a generator function into a context manager.

```python
from contextlib import contextmanager

@contextmanager
def open_file(filename, mode='r'):
    """Generator-based context manager for file handling"""
    f = open(filename, mode)
    try:
        yield f
    finally:
        f.close()

# Usage
with open_file('example.txt', 'w') as f:
    f.write('Hello, World!')
```

**How it works:**

- Code before `yield` runs in `__enter__`
- The `yield` value is returned from `__enter__`
- Code after `yield` runs in `__exit__`
- Exceptions are raised after `yield` and caught in the wrapper

**Advanced example with exception handling:**

```python
@contextmanager
def transaction(db_connection):
    """Database transaction with rollback on exception"""
    tx = db_connection.begin()
    try:
        yield tx
        tx.commit()
    except Exception:
        tx.rollback()
        raise

# Usage
with transaction(db) as tx:
    tx.execute("INSERT INTO users ...")
    tx.execute("UPDATE accounts ...")
```

**Multiple yields (not recommended but possible):**

```python
@contextmanager
def complex_context():
    setup()
    try:
        yield 1  # __enter__ returns 1
        print("After first yield")
        yield 2  # Second yield - unusual pattern
    finally:
        cleanup()
```


### closing

The `closing` context manager ensures that an object's `.close()` method is called when exiting the `with` block.

```python
from contextlib import closing

class Resource:
    def __init__(self, name):
        self.name = name
        print(f"{name} opened")
    
    def close(self):
        print(f"{self.name} closed")
    
    def use(self):
        print(f"Using {self.name}")

# Usage
with closing(Resource("my-resource")) as r:
    r.use()

# Output:
# my-resource opened
# Using my-resource
# my-resource closed
```

**Use cases:**

- Objects with `.close()` but no context manager protocol
- Database connections without `__enter__`/`__exit__`
- Network sockets from libraries that don't support `with`

```python
from contextlib import closing
import urllib.request

with closing(urllib.request.urlopen('https://example.com')) as response:
    data = response.read()
```


### suppress

The `suppress` context manager ignores specified exceptions, useful for cleanup operations where failures are acceptable.

```python
from contextlib import suppress
import os

# Suppress FileNotFoundError when removing a file
with suppress(FileNotFoundError):
    os.remove('optional_file.txt')

# Suppress multiple exception types
with suppress(FileNotFoundError, PermissionError):
    os.remove('cleanup_file.txt')
```

**Comparison with try/except:**

```python
# Traditional approach
try:
    os.remove('file.txt')
except FileNotFoundError:
    pass

# With suppress
with suppress(FileNotFoundError):
    os.remove('file.txt')
```

**Advanced usage - context for idempotent cleanup:**

```python
@contextmanager
def safe_cleanup(cleanup_func, *exc_types):
    """Wrap any cleanup function to suppress specific exceptions"""
    try:
        yield
    except exc_types:
        pass

# Usage
with safe_cleanup(os.rmdir, FileNotFoundError, OSError):
    os.rmdir('temp_dir')
```


### nullcontext

`nullcontext` is a context manager that does nothing - useful for conditional context management.

```python
from contextlib import nullcontext

# Conditional context management
def process_data(data, use_transaction=False, db=None):
    tx = nullcontext() if not use_transaction else db.transaction()
    
    with tx:
        # Process data
        result = transform(data)
        return result
```

**Real-world pattern - testing vs production:**

```python
def save_to_database(record, enable_logging=True):
    logger = nullcontext() if not enable_logging else LoggingContext()
    
    with logger:
        db.save(record)
```

**Performance benefit:**

```python
# Without nullcontext - conditional with statement
if use_context:
    with some_context():
        do_work()
else:
    do_work()

# With nullcontext - uniform syntax
with some_context() if use_context else nullcontext():
    do_work()
```


### redirect_stdout

`redirect_stdout` temporarily redirects `sys.stdout` to another file object.

```python
from contextlib import redirect_stdout
import sys

with open('output.txt', 'w') as f:
    with redirect_stdout(f):
        print("This goes to output.txt")
        print("Not to console")

print("Back to console")

with open('output.txt', 'r') as f:
    print(f.read())
```

**Advanced: Capturing output for testing**

```python
from contextlib import redirect_stdout
from io import StringIO

def test_function_output():
    captured = StringIO()
    with redirect_stdout(captured):
        my_function()
    return captured.getvalue()

# Usage in tests
output = test_function_output()
assert output.strip() == "Expected output"
```

**Redirecting multiple outputs:**

```python
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO

def capture_both():
    stdout_capture = StringIO()
    stderr_capture = StringIO()
    
    with redirect_stdout(stdout_capture), redirect_stderr(stderr_capture):
        my_function_with_output()
    
    return stdout_capture.getvalue(), stderr_capture.getvalue()
```


### redirect_stderr

Similar to `redirect_stdout` but for `sys.stderr`.

```python
from contextlib import redirect_stderr
import sys

with open('errors.log', 'w') as f:
    with redirect_stderr(f):
        print("Error message", file=sys.stderr)
        # This goes to errors.log
```

**Combined with stdout redirect:**

```python
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO

def run_command_and_capture():
    stdout = StringIO()
    stderr = StringIO()
    
    with redirect_stdout(stdout), redirect_stderr(stderr):
        subprocess.run(['python', '-c', 'print("out"); print("err", file=sys.stderr)'])
    
    return stdout.getvalue(), stderr.getvalue()
```


### ExitStack

`ExitStack` manages a dynamic number of context managers, crucial for managing unknown numbers of resources.

```python
from contextlib import ExitStack

stack = ExitStack()

try:
    # Open first file
    f1 = stack.enter_context(open('file1.txt'))
    
    # Open second file (unknown number at compile time)
    f2 = stack.enter_context(open('file2.txt'))
    
    # Add more resources dynamically
    if condition:
        f3 = stack.enter_context(open('file3.txt'))
    
    # Process all files
    for f in [f1, f2] + ([f3] if condition else []):
        process(f)
        
finally:
    # All contexts exited in reverse order
    stack.close()
```

**Simplified with context:**

```python
from contextlib import ExitStack

def process_files(file_paths):
    with ExitStack() as stack:
        files = []
        for path in file_paths:
            files.append(stack.enter_context(open(path, 'r')))
        
        # Process all files
        for f in files:
            process(f)
    
    # All files automatically closed
```

**ExitStack internals:**

```python
from contextlib import ExitStack

stack = ExitStack()

# Register callbacks directly
def cleanup_resource(name):
    print(f"Cleaning up {name}")

stack.callback(cleanup_resource, "resource1")
stack.callback(cleanup_resource, "resource2")

stack.close()  # Outputs: Cleaning up resource2, Cleaning up resource1
```

**Managing unknown database connections:**

```python
from contextlib import ExitStack

def process_batch(database_urls):
    with ExitStack() as stack:
        connections = []
        for url in database_urls:
            conn = stack.enter_context(DatabaseConnection(url))
            connections.append(conn)
        
        # Process batch with all connections
        for conn in connections:
            conn.execute_batch()
```


### AsyncExitStack

`AsyncExitStack` is the async version of `ExitStack` for managing async context managers.

```python
from contextlib import AsyncExitStack
import asyncio

async def process_async_resources(urls):
    stack = AsyncExitStack()
    
    try:
        clients = []
        for url in urls:
            client = stack.enter_async_context(AioHttpClient(url))
            clients.append(client)
        
        # Use all clients
        for client in clients:
            await client.fetch()
    finally:
        await stack.close()
```

**With async context:**

```python
from contextlib import AsyncExitStack
import asyncio

async def process_files_async(file_paths):
    async with AsyncExitStack() as stack:
        files = []
        for path in file_paths:
            f = stack.enter_async_context(aiofiles.open(path, 'r'))
            files.append(f)
        
        # Process asynchronously
        for f in files:
            content = await f.read()
            await process_content(content)
    
    # All files closed
```

**Real async example with aiohttp:**

```python
from contextlib import AsyncExitStack
import aiohttp
import asyncio

async def fetch_multiple(urls):
    async with AsyncExitStack() as stack:
        session = stack.enter_async_context(aiohttp.ClientSession())
        results = []
        
        for url in urls:
            response = stack.enter_async_context(session.get(url))
            data = await response.read()
            results.append(data)
        
        return results
```


---

## Dynamic Context Management

### ExitStack Internals

`ExitStack` maintains an internal stack of cleanup callbacks:

```python
class ExitStack:
    def __init__(self):
        self._exit_callbacks = []  # Stack of callbacks
    
    def enter_context(self, cm):
        self._exit_callbacks.append(cm.__exit__)
        return cm.__enter__()
    
    def callback(self, func, *args):
        self._exit_callbacks.append(lambda: func(*args))
    
    def close(self):
        while self._exit_callbacks:
            cb = self._exit_callbacks.pop()
            cb()
```

**Key properties:**

- Callbacks executed in reverse order (LIFO)
- Each `enter_context` adds `__exit__` to stack
- `close()` drains the stack
- Exception handling in each callback


### Managing Unknown Numbers of Resources

**Pattern 1: File processing**

```python
from contextlib import ExitStack

def process_variable_files(file_paths):
    """Process any number of files with automatic cleanup"""
    with ExitStack() as stack:
        files = [stack.enter_context(open(p, 'r')) for p in file_paths]
        
        # Process all files
        results = []
        for f in files:
            results.append(f.read())
        
        return results
```

**Pattern 2: Database connections**

```python
from contextlib import ExitStack

def batch_query(db_configs):
    """Query multiple databases with dynamic connection management"""
    with ExitStack() as stack:
        connections = []
        for config in db_configs:
            conn = stack.enter_context(DatabaseConnection(config))
            connections.append(conn)
        
        # Execute queries
        results = []
        for conn in connections:
            results.append(conn.query("SELECT *"))
        
        return results
```

**Pattern 3: Network connections**

```python
from contextlib import ExitStack

def connect_to_services(service_urls):
    """Connect to variable number of services"""
    with ExitStack() as stack:
        clients = []
        for url in service_urls:
            client = stack.enter_context(NetworkClient(url))
            stack.callback(client.register, "cleanup")
            clients.append(client)
        
        # Use all clients
        return [client.ping() for client in clients]
```

**Advanced: Conditional resource management**

```python
from contextlib import ExitStack

def adaptive_processing(data_sources, use_cache=False, use_logging=False):
    with ExitStack() as stack:
        sources = []
        for src in data_sources:
            sources.append(stack.enter_context(DataSource(src)))
        
        if use_cache:
            cache = stack.enter_context(CacheManager())
            stack.callback(cache.flush)
        
        if use_logging:
            logger = stack.enter_context(Logger())
            stack.callback(logger.close)
        
        # Process with optional resources
        return process_with_options(sources, cache, logger)
```


---

## Context Decorators

### ContextDecorator

`ContextDecorator` creates context managers that can be used as decorators.

```python
from contextlib import ContextDecorator

class timed(ContextDecorator):
    """Decorate functions to measure execution time"""
    
    def __enter__(self):
        self.start = time.time()
        return self
    
    def __exit__(self, *exc):
        self.end = time.time()
        self.duration = self.end - self.start
        print(f"Duration: {self.duration:.3f}s")
        return False

# As context manager
with timed():
    process_data()

# As decorator
@timed()
def process_data():
    time.sleep(1)
    return "done"

result = process_data()  # Prints: Duration: 1.001s
```

**Advanced example - transaction decorator:**

```python
from contextlib import ContextDecorator

class transaction(ContextDecorator):
    """Database transaction as decorator"""
    
    def __enter__(self):
        self.tx = self.db.begin()
        return self.tx
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.tx.commit()
        else:
            self.tx.rollback()
        return False

# Usage
@transaction(db)
def transfer_money(from_account, to_account, amount):
    db.decrease(from_account, amount)
    db.increase(to_account, amount)
    return True
```

**Decorator with parameters:**

```python
from contextlib import ContextDecorator

class retry(ContextDecorator):
    """Retry function on failure"""
    
    def __init__(self, max_attempts=3, exceptions=(Exception,)):
        self.max_attempts = max_attempts
        self.exceptions = exceptions
    
    def __enter__(self):
        self.attempt = 0
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            return False
        
        if exc_type in self.exceptions and self.attempt < self.max_attempts:
            self.attempt += 1
            return True  # Retry
        
        return False

@retry(max_attempts=5, exceptions=(ConnectionError,))
def fetch_data(url):
    return http.get(url)
```


---

## Reentrant Context Managers

### Definition

A **reentrant context manager** can be entered multiple times by the same thread, maintaining independent state for each entry.

```python
class ReentrantLock:
    """Reentrant context manager for recursive locking"""
    
    def __init__(self):
        self._count = 0
        self._lock = threading.Lock()
    
    def __enter__(self):
        self._lock.acquire()
        self._count += 1
        return self._count
    
    def __exit__(self, *exc):
        self._count -= 1
        if self._count == 0:
            self._lock.release()
        return False
```


### Examples

**Recursive file counter:**

```python
class ReentrantFileCounter:
    """Count files with reentrant context"""
    
    def __init__(self):
        self.count = 0
        self._lock = threading.Lock()
    
    def __enter__(self):
        self._lock.acquire()
        return self
    
    def __exit__(self, *exc):
        self._lock.release()
        return False
    
    def count_file(self, path):
        self.count += 1
        # Reentrant - can call within same context
        if os.path.isdir(path):
            with self:  # Re-enter
                for item in os.listdir(path):
                    self.count_file(os.path.join(path, item))

counter = ReentrantFileCounter()
with counter:
    counter.count_file('/path')
print(f"Total files: {counter.count}")
```

**Reentrant database transaction:**

```python
class ReentrantTransaction:
    """Support nested transactions"""
    
    def __init__(self, db):
        self.db = db
        self.level = 0
        self.transactions = []
    
    def __enter__(self):
        if self.level == 0:
            self.transactions.append(self.db.begin())
        else:
            # Nested transaction - savepoint
            savepoint = self.transactions[-1].savepoint()
            self.transactions.append(savepoint)
        self.level += 1
        return self.transactions[-1]
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.level -= 1
        tx = self.transactions.pop()
        
        if exc_type is None:
            if self.level == 0:
                tx.commit()
            else:
                tx.release()  # Release savepoint
        else:
            if self.level == 0:
                tx.rollback()
            else:
                tx.rollback()  # Rollback savepoint
        
        return False
```


### Design Patterns

**Pattern 1: Recursive algorithms**

```python
@contextmanager
def recursive_counter():
    """Counter for recursive traversal"""
    count = 0
    try:
        yield lambda: count += 1
    finally:
        pass

def traverse(node, counter):
    counter()  # Increment
    for child in node.children:
        traverse(child, counter)
```

**Pattern 2: Nested resource tracking**

```python
class ResourceTracker:
    """Track nested resource usage"""
    
    def __init__(self):
        self.stack = []
    
    def __enter__(self):
        self.stack.append({})
        return self
    
    def __exit__(self, *exc):
        self.stack.pop()
        return False
    
    def add(self, name, value):
        if self.stack:
            self.stack[-1][name] = value
    
    def get_all(self):
        return self.stack
```


---

## Thread Safety

### Context Managers in Multithreaded Programs

**Thread-safe context manager:**

```python
import threading
from contextlib import contextmanager

class ThreadSafePool:
    """Connection pool with thread-safe context management"""
    
    def __init__(self, max_connections=10):
        self.max = max_connections
        self.available = []
        self.lock = threading.Lock()
        self.condition = threading.Condition(self.lock)
    
    @contextmanager
    def connection(self):
        with self.condition:
            while len(self.available) >= self.max:
                self.condition.wait()
            
            conn = self.available.pop() if self.available else self._create()
        
        try:
            yield conn
        finally:
            with self.condition:
                self.available.append(conn)
                self.condition.notify()

pool = ThreadSafePool()

# Thread-safe usage
def worker():
    with pool.connection() as conn:
        conn.execute("SELECT *")
```

**Per-thread context:**

```python
import threading
from contextlib import contextmanager

_thread_local = threading.local()

@contextmanager
def thread_local_resource():
    """Resource per thread"""
    if not hasattr(_thread_local, 'resource'):
        _thread_local.resource = create_resource()
    
    yield _thread_local.resource
```

**Thread-local state with cleanup:**

```python
import threading

class ThreadStateManager:
    """Manage thread-local state"""
    
    def __init__(self):
        self._local = threading.local()
        self._lock = threading.Lock()
    
    def __enter__(self):
        with self._lock:
            if not hasattr(self._local, 'state'):
                self._local.state = self._create_state()
                self._local.active = True
        return self._local.state
    
    def __exit__(self, *exc):
        with self._lock:
            if hasattr(self._local, 'active') and self._local.active:
                self._cleanup_state(self._local.state)
                del self._local.state
                del self._local.active
        return False
```

**Shared resource with thread isolation:**

```python
import threading
from contextlib import contextmanager

class SharedCache:
    """Cache with thread-local views"""
    
    def __init__(self):
        self._data = {}
        self._lock = threading.RLock()
    
    @contextmanager
    def thread_view(self, thread_id):
        with self._lock:
            if thread_id not in self._data:
                self._data[thread_id] = {}
            view = self._data[thread_id]
        
        try:
            yield view
        finally:
            pass  # View is still in shared cache

cache = SharedCache()

def worker(thread_id):
    with cache.thread_view(thread_id) as view:
        view['key'] = 'value'
```


---

## Async Context Managers

### Complete Protocol

Async context managers implement `__aenter__()` and `__aexit__()` instead of `__enter__()` and `__exit__()`.

```python
class AsyncFile:
    """Async context manager for file operations"""
    
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    async def __aenter__(self):
        self.file = await aiofiles.open(self.filename, self.mode)
        return self.file
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            await self.file.close()
        return False
```

**Execution flow:**

```python
async def use_async_context():
    async with AsyncFile('data.txt', 'r') as f:
        # 1. __aenter__() called, returns f
        content = await f.read()
        # 2. Body executes
        process(content)
    # 3. __aexit__() called, regardless of exception
```

**Exception handling:**

```python
class AsyncResource:
    """Async resource with exception handling"""
    
    async def __aenter__(self):
        self.resource = await create_resource()
        return self.resource
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            print(f"Exception occurred: {exc_type}")
            await self.resource.cleanup_on_error()
        else:
            await self.resource.cleanup()
        
        # Return False to not suppress exception
        return False
```


### Examples

**Basic async file handler:**

```python
import aiofiles

class AsyncFileHandler:
    async def __aenter__(self):
        self.fp = await aiofiles.open('data.txt', 'r')
        return self.fp
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.fp.close()
        return False

async def read_file():
    async with AsyncFileHandler() as f:
        return await f.read()
```

**Async database connection:**

```python
import asyncio

class AsyncDatabase:
    async def __aenter__(self):
        self.conn = await asyncio.create_connection(
            'postgres', 'localhost', 5432
        )
        await self.conn.begin()
        return self.conn
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            await self.conn.commit()
        else:
            await self.conn.rollback()
        await self.conn.close()
        return False

async def query_db():
    async with AsyncDatabase() as conn:
        return await conn.execute("SELECT *")
```

**Async HTTP session:**

```python
import aiohttp

class AsyncSession:
    async def __aenter__(self):
        self.session = aiohttp.ClientSession()
        return self.session
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.session.close()
        return False

async def fetch(url):
    async with AsyncSession() as session:
        response = await session.get(url)
        return await response.text()
```


---

## async with

### Detailed Explanation

`async with` is the async version of `with` for async context managers.

```python
# Synchronous
with sync_context() as value:
    use(value)

# Async
async with async_context() as value:
    await use_async(value)
```

**Execution order:**

```python
async def demo():
    # 1. Call __aenter__()
    obj = await async_cm.__aenter__()
    
    # 2. Bind to variable
    value = obj
    
    # 3. Execute body (can be async)
    await process(value)
    
    # 4. Call __aexit__() regardless of exception
    await async_cm.__aexit__(exc_type, exc_val, exc_tb)
```

**Multiple async contexts:**

```python
async def multiple_contexts():
    async with (
        AsyncFile('a.txt', 'r') as f1,
        AsyncFile('b.txt', 'r') as f2,
        AsyncDatabase() as db
    ):
        data1 = await f1.read()
        data2 = await f2.read()
        await db.save(data1 + data2)
```

**Nested async contexts:**

```python
async def nested_async():
    async with AsyncDatabase() as db:
        async with AsyncFile('data.txt', 'w') as f:
            await f.write(await db.query())
```

**Error propagation:**

```python
async def error_handling():
    try:
        async with AsyncResource() as r:
            await r.do_something()
            raise ValueError("Error")
    except ValueError:
        print("Caught ValueError")
    
    # __aexit__() receives the exception
```


---

## Real Async Examples

### aiofiles

```python
import aiofiles

async def read_large_file(filename):
    async with aiofiles.open(filename, 'r') as f:
        async for line in f:
            process(line)

async def copy_file(src, dst):
    async with aiofiles.open(src, 'r') as f_src:
        async with aiofiles.open(dst, 'w') as f_dst:
            async for line in f_src:
                await f_dst.write(line)
```

**Async file with contextlib:**

```python
from contextlib import contextmanager
import aiofiles

@contextmanager
async def async_file_context(filename, mode='r'):
    f = await aiofiles.open(filename, mode)
    try:
        yield f
    finally:
        await f.close()

async def use():
    async with async_file_context('data.txt') as f:
        content = await f.read()
```


### aiohttp

```python
import aiohttp

async def fetch_json(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.json()

async def download_multiple(urls):
    async with aiohttp.ClientSession() as session:
        tasks = []
        for url in urls:
            tasks.append(session.get(url))
        
        responses = await asyncio.gather(*tasks)
        return [await r.text() for r in responses]
```

**With AsyncExitStack:**

```python
from contextlib import AsyncExitStack

async def fetch_with_cleanup(urls):
    async with AsyncExitStack() as stack:
        session = stack.enter_async_context(aiohttp.ClientSession())
        results = []
        
        for url in urls:
            response = stack.enter_async_context(session.get(url))
            results.append(await response.json())
        
        return results
```


### Database Transactions

```python
import asyncpg

class AsyncTransaction:
    async def __aenter__(self):
        self.conn = await asyncpg.connect(database='db')
        await self.conn.execute('BEGIN')
        return self.conn
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            await self.conn.execute('COMMIT')
        else:
            await self.conn.execute('ROLLBACK')
        await self.conn.close()
        return False

async def transfer_accounts(from_id, to_id, amount):
    async with AsyncTransaction() as conn:
        await conn.execute(
            'UPDATE accounts SET balance = balance - $1 WHERE id = $2',
            amount, from_id
        )
        await conn.execute(
            'UPDATE accounts SET balance = balance + $1 WHERE id = $2',
            amount, to_id
        )
```

**With SQLAlchemy async:**

```python
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from contextlib import asynccontextmanager

engine = create_async_engine('postgresql+asyncpg://user:pass@localhost/db')

@asynccontextmanager
async def session_manager():
    async with AsyncSession(engine) as session:
        try:
            yield session
            await session.commit()
        except:
            await session.rollback()
            raise

async def save_user(user):
    async with session_manager() as session:
        session.add(user)
```


---

## Advanced Error Handling

### Exception Chaining

```python
from contextlib import contextmanager

@contextmanager
def layered_context():
    try:
        yield
    except Exception as e:
        raise RuntimeError("Layer 1 failed") from e

try:
    with layered_context():
        raise ValueError("Original error")
except RuntimeError as e:
    print(e)  # Layer 1 failed
    print(e.__cause__)  # Original error
```

**Async exception chaining:**

```python
class AsyncLayered:
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            raise RuntimeError("Async layer failed") from exc_val
        return False

async def use():
    try:
        async with AsyncLayered():
            raise ValueError("Async error")
    except RuntimeError as e:
        print(f"Caught: {e}")
        print(f"Cause: {e.__cause__}")
```


### Exception Groups

```python
from contextlib import ExitStack

def process_parallel(items):
    stack = ExitStack()
    results = []
    
    try:
        for item in items:
            resource = stack.enter_context(get_resource(item))
            results.append(process(resource))
    except ExceptionGroup as eg:
        print(f"Multiple failures: {len(eg.exceptions)}")
        for exc in eg.exceptions:
            print(f"  - {exc}")
    finally:
        stack.close()
```

**Exception suppression strategies:**

```python
from contextlib import suppress, ExitStack

def safe_cleanup(resources):
    with ExitStack() as stack:
        for r in resources:
            stack.callback(suppress(Exception).__enter__)
            stack.callback(suppress(Exception).__exit__, None, None, None)
        
        # Cleanup all, suppressing errors
        for r in resources:
            try:
                r.close()
            except:
                pass
```

**Custom suppression context:**

```python
@contextmanager
def suppress_all_exceptions(*except_types):
    try:
        yield
    except except_types:
        pass

# Usage
with suppress_all_exceptio
</parameter>
</function>
</tool_call>```

