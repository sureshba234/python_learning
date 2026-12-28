<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Context Managers – Part 3

# Custom Context Managers

## Table of Contents

1. [Building Class-Based Context Managers](#building-class-based-context-managers)
2. [Resource Manager Examples](#resource-manager-examples)
3. [Stateful Context Managers](#stateful-context-managers)
4. [Reusable Context Managers](#reusable-context-managers)
5. [One-Time Use Context Managers](#one-time-use-context-managers)
6. [Context Managers as APIs](#context-managers-as-apis)
7. [Generator-Based Context Managers](#generator-based-context-managers)
8. [Comparing Approaches](#comparing-approaches)
9. [Debugging Context Managers](#debugging-context-managers)
10. [Testing Context Managers](#testing-context-managers)
11. [Real-World Design Patterns](#real-world-design-patterns)
12. [Summary](#summary)
13. [Exercises](#exercises)
14. [Interview Questions](#interview-questions)

***

## Building Class-Based Context Managers

Class-based context managers are the most explicit and flexible way to create custom context managers. You implement two methods: `__enter__()` and `__exit__()`.

### Complete Implementation

```python
class MyContextManager:
    def __enter__(self):
        """
        Called when entering the 'with' block.
        
        Returns:
            The value that gets assigned to the variable after 'as'.
            Can return self or any other object.
        """
        print("Entering context")
        # Initialize resources here
        self.resource = "initialized"
        return self  # Return self so 'as manager' gives us the instance
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """
        Called when exiting the 'with' block.
        
        Args:
            exc_type: Exception class (None if no exception occurred)
            exc_val: Exception instance (None if no exception occurred)
            exc_tb: Exception traceback (None if no exception occurred)
        
        Returns:
            False: Exception propagates normally
            True: Exception is suppressed (not propagated)
        """
        print("Exiting context")
        # Clean up resources here
        self.resource = None
        
        # If an exception occurred, you can handle it
        if exc_type is not None:
            print(f"Exception occurred: {exc_val}")
            # Return False to propagate, True to suppress
        
        return False  # Propagate any exceptions
```


### Line-by-Line Explanation

```python
class MyContextManager:
    # Define a new class for our context manager
    
    def __enter__(self):
        # Special method called at the start of 'with' block
        # No parameters except self
        
        print("Entering context")
        # Any initialization code goes here
        
        self.resource = "initialized"
        # Store state on the instance for later use
        
        return self
        # Return value becomes the variable after 'as'
        # Example: with MyContextManager() as manager:
        
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Special method called at end of 'with' block
        # Always called, even if exception occurs
        
        # exc_type - The exception class (e.g., ValueError, TypeError)
        # exc_val - The exception instance with message
        # exc_tb - The traceback object showing where it happened
        
        print("Exiting context")
        # Cleanup code goes here
        
        self.resource = None
        # Release resources
        
        if exc_type is not None:
            # Exception occurred - handle if needed
            print(f"Exception: {exc_type.__name__}: {exc_val}")
        
        return False
        # False = let exception propagate
        # True = suppress exception (don't propagate)
```


### Usage Example

```python
with MyContextManager() as manager:
    print(f"Resource: {manager.resource}")
    # Do work here

print(f"After context: {manager.resource}")
# Output: None (cleanup happened)
```


***

## Resource Manager Examples

### 1. File Manager

```python
class FileManager:
    """Safe file handling with automatic closing."""
    
    def __init__(self, filename, mode='r'):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        print(f"Opening file: {self.filename}")
        self.file = open(self.filename, self.mode)
        return self.file  # Return the file object
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Closing file: {self.filename}")
        if self.file:
            self.file.close()
        return False  # Propagate exceptions

# Usage
with FileManager('data.txt', 'r') as f:
    content = f.read()
    print(content)
# File automatically closed
```


### 2. Database Manager

```python
import sqlite3

class DatabaseManager:
    """Manage database connections and transactions."""
    
    def __init__(self, db_path):
        self.db_path = db_path
        self.connection = None
        self.cursor = None
    
    def __enter__(self):
        print(f"Connecting to database: {self.db_path}")
        self.connection = sqlite3.connect(self.db_path)
        self.cursor = self.connection.cursor()
        return self.cursor
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            print("Committing transaction")
            self.connection.commit()
        else:
            print("Rolling back transaction due to error")
            self.connection.rollback()
        
        print("Closing database connection")
        if self.connection:
            self.connection.close()
        
        return False

# Usage
with DatabaseManager('example.db') as db:
    db.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER, name TEXT)')
    db.execute('INSERT INTO users VALUES (1, "Alice")')
# Transaction committed automatically
```


### 3. API Connection Manager

```python
import requests
from contextlib import suppress

class APIConnectionManager:
    """Manage API connections with retry logic."""
    
    def __init__(self, base_url, max_retries=3):
        self.base_url = base_url
        self.max_retries = max_retries
        self.session = None
        self.retry_count = 0
    
    def __enter__(self):
        print(f"Creating API session for: {self.base_url}")
        self.session = requests.Session()
        self.session.headers.update({'Authorization': 'Bearer token'})
        return self.session
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Closing API session (retries: {self.retry_count})")
        if self.session:
            self.session.close()
        
        # Suppress connection errors during cleanup
        if exc_type is not None:
            self.retry_count += 1
            if self.retry_count < self.max_retries:
                print(f"Retrying... ({self.retry_count}/{self.max_retries})")
                return True  # Suppress exception to allow retry
        
        return False

# Usage
with APIConnectionManager('https://api.example.com') as api:
    response = api.get('/users')
    print(response.json())
```


### 4. Lock Manager

```python
import threading

class LockManager:
    """Manage thread locks automatically."""
    
    def __init__(self):
        self.lock = threading.Lock()
        self.acquired = False
    
    def __enter__(self):
        print("Acquiring lock")
        self.lock.acquire()
        self.acquired = True
        return self.lock
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.acquired:
            print("Releasing lock")
            self.lock.release()
            self.acquired = False
        return False

# Usage with threads
lock_manager = LockManager()

def worker():
    with lock_manager:
        print("Worker: Working with locked resource")

thread1 = threading.Thread(target=worker)
thread2 = threading.Thread(target=worker)
thread1.start()
thread2.start()
thread1.join()
thread2.join()
```


### 5. Configuration Manager

```python
class ConfigurationManager:
    """Manage temporary configuration changes."""
    
    def __init__(self, config_dict, updates):
        self.config_dict = config_dict
        self.updates = updates
        self.original_values = {}
    
    def __enter__(self):
        print("Applying temporary configuration")
        for key, value in self.updates.items():
            # Save original value
            if key in self.config_dict:
                self.original_values[key] = self.config_dict[key]
            self.config_dict[key] = value
        return self.config_dict
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Restoring original configuration")
        # Restore all original values
        for key, original_value in self.original_values.items():
            self.config_dict[key] = original_value
        # Remove any new keys that weren't original
        for key in self.updates:
            if key not in self.original_values:
                self.config_dict.pop(key, None)
        return False

# Usage
config = {'debug': False, 'timeout': 30}
print(f"Original: {config}")

with ConfigurationManager(config, {'debug': True, 'timeout': 60}):
    print(f"Inside context: {config}")
    # Do work with temporary config

print(f"After context: {config}")
# Configuration restored automatically
```


***

## Stateful Context Managers

Stateful context managers track state during the context lifetime.

### Example: Tracking Execution State

```python
class StateTracker:
    """Track state throughout context lifetime."""
    
    def __init__(self):
        self.state = 'initial'
        self.entries = []
        self.errors = []
    
    def __enter__(self):
        self.state = 'active'
        self.entries.append({
            'action': 'enter',
            'timestamp': 'now',
            'state': self.state
        })
        print(f"State changed to: {self.state}")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.state = 'completed'
        else:
            self.state = 'error'
            self.errors.append({
                'type': exc_type.__name__,
                'message': str(exc_val)
            })
        
        self.entries.append({
            'action': 'exit',
            'timestamp': 'now',
            'state': self.state,
            'error': exc_type is not None
        })
        
        print(f"State changed to: {self.state}")
        print(f"Total entries: {len(self.entries)}")
        print(f"Errors: {len(self.errors)}")
        
        return False

# Usage
tracker = StateTracker()

with tracker:
    print(f"Current state: {tracker.state}")
    tracker.entries.append({'action': 'work', 'data': 'processing'})
    print(f"Entries count: {len(tracker.entries)}")

print(f"Final state: {tracker.state}")
print(f"All entries: {tracker.entries}")
```


### Example: Profiling Execution Time

```python
import time

class ProfileTimer:
    """Track execution time and state."""
    
    def __init__(self, operation_name):
        self.operation_name = operation_name
        self.start_time = None
        self.end_time = None
        self.duration = None
        self.state = 'not_started'
    
    def __enter__(self):
        self.start_time = time.time()
        self.state = 'running'
        print(f"Starting: {self.operation_name}")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.end_time = time.time()
        self.duration = self.end_time - self.start_time
        
        if exc_type is None:
            self.state = 'completed'
        else:
            self.state = 'failed'
        
        print(f"Finished: {self.operation_name}")
        print(f"Duration: {self.duration:.4f} seconds")
        print(f"Final state: {self.state}")
        
        return False

# Usage
with ProfileTimer("data_processing") as profiler:
    time.sleep(0.5)
    print("Processing data...")

print(f"Profiler state: {profiler.state}")
print(f"Duration: {profiler.duration:.4f}s")
```


***

## Reusable Context Managers

### Patterns for Reusability

```python
class ReusableDatabaseConnection:
    """Database connection that can be reused across multiple 'with' blocks."""
    
    def __init__(self, db_path):
        self.db_path = db_path
        self.connection = None
        self.usage_count = 0
    
    def __enter__(self):
        if self.connection is None:
            print("Creating new connection")
            self.connection = sqlite3.connect(self.db_path)
        else:
            print("Using existing connection")
        
        self.usage_count += 1
        print(f"Usage count: {self.usage_count}")
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Don't close connection - keep it reusable
        # Only close when explicitly done
        print(f"Exiting block (connection kept open)")
        return False
    
    def close(self):
        """Explicitly close the connection."""
        if self.connection:
            print("Closing connection")
            self.connection.close()
            self.connection = None

# Usage - reusable across multiple with blocks
db = ReusableDatabaseConnection('shared.db')

with db:
    db.execute('SELECT 1')

with db:
    db.execute('SELECT 2')

db.close()  # Explicit cleanup
```


### Pitfalls to Avoid

```python
# PITFALL 1: Modifying shared state without cleanup
class BadStateManager:
    """Don't do this - state not restored properly."""
    
    def __init__(self, config):
        self.config = config
        self.original = None
    
    def __enter__(self):
        self.config['debug'] = True
        return self.config
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # BUG: Only removes if exists, doesn't restore original
        self.config.pop('debug', None)
        return False

# PITFALL 2: Not handling exceptions in __enter__
class BadEnterHandler:
    """Don't do this - exceptions in __enter__ leave resources."""
    
    def __enter__(self):
        resource = open('file.txt')
        # If this line fails, file is never closed
        self.process(resource)
        return resource
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.resource.close()
        return False

# BETTER: Use try/except in __enter__
class GoodEnterHandler:
    """Proper exception handling."""
    
    def __enter__(self):
        try:
            resource = open('file.txt')
            self.process(resource)
            return resource
        except Exception:
            # Clean up if something fails
            if hasattr(self, 'resource'):
                resource.close()
            raise
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if hasattr(self, 'resource'):
            self.resource.close()
        return False
```


***

## One-Time Use Context Managers

One-time use context managers should not be reused after the `with` block exits.

### Example: Temporary File

```python
import tempfile
import os

class TemporaryFileManager:
    """One-time use temporary file manager."""
    
    def __init__(self, suffix='.txt'):
        self.suffix = suffix
        self.temp_file = None
        self.filename = None
        self.used = False
    
    def __enter__(self):
        if self.used:
            raise RuntimeError("TemporaryFileManager can only be used once")
        
        self.temp_file = tempfile.NamedTemporaryFile(
            suffix=self.suffix,
            delete=False
        )
        self.filename = self.temp_file.name
        print(f"Created temporary file: {self.filename}")
        return self.temp_file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.temp_file:
            self.temp_file.close()
        
        if self.filename and os.path.exists(self.filename):
            os.remove(self.filename)
            print(f"Deleted temporary file: {self.filename}")
        
        self.used = True
        return False

# Usage
with TemporaryFileManager(suffix='.log') as temp:
    temp.write('Temporary data')
    temp.flush()
    print(f"File: {temp.name}")

# Can't reuse
try:
    with TemporaryFileManager() as temp2:
        temp2.write('data')
    with TemporaryFileManager() as temp2:  # This will fail
        temp2.write('data')
except RuntimeError as e:
    print(f"Error: {e}")
```


### Behavior Explanation

One-time use context managers:

- Track usage state internally
- Raise exceptions on reuse
- Clean up resources completely on first exit
- Are ideal for temporary resources (files, locks, transactions)

***

## Context Managers as APIs

### Design Considerations

```python
# GOOD API DESIGN: Clear, predictable, documented

class TransactionManager:
    """
    Database transaction manager with clear API.
    
    Example:
        with TransactionManager(db) as tx:
            tx.execute('INSERT INTO users ...')
            tx.execute('UPDATE accounts ...')
        # Automatically commits on success, rolls back on error
    """
    
    def __init__(self, database, auto_commit=True):
        """
        Args:
            database: Database connection object
            auto_commit: Whether to auto-commit on success
        """
        self.database = database
        self.auto_commit = auto_commit
        self.transaction_started = False
    
    def __enter__(self):
        self.database.execute('BEGIN TRANSACTION')
        self.transaction_started = True
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None and self.auto_commit:
            self.database.execute('COMMIT')
        else:
            self.database.execute('ROLLBACK')
        
        self.transaction_started = False
        return False
    
    def execute(self, query):
        """Execute a query within the transaction."""
        if not self.transaction_started:
            raise RuntimeError("No active transaction")
        return self.database.execute(query)

# BAD API DESIGN: Ambiguous, error-prone

class BadTransactionManager:
    """Don't do this - unclear behavior."""
    
    def __init__(self, db):
        self.db = db
    
    def __enter__(self):
        self.db.begin()
        return self.db
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Unclear: What happens if exception occurs?
        # Unclear: Does it auto-commit or rollback?
        self.db.end()
        return True  # Suppresses ALL exceptions - dangerous!
```


### API Design Principles

| Principle | Description | Example |
| :-- | :-- | :-- |
| **Clear purpose** | One obvious use case | `TransactionManager` for DB transactions |
| **Predictable behavior** | Same inputs → same outputs | Always commits on success |
| **Explicit options** | No hidden defaults | `auto_commit=True` parameter |
| **Proper error handling** | Exceptions propagate correctly | Return `False` from `__exit__` |
| **Documentation** | Clear docstrings with examples | Show usage in docstring |
| **State safety** | Can detect invalid states | Check `transaction_started` |


***

## Generator-Based Context Managers

Generator-based context managers use `@contextmanager` from the `contextlib` module. They're simpler for many use cases.

### Introduction to `contextlib`

```python
from contextlib import contextmanager
```


### The `@contextmanager` Decorator

```python
@contextmanager
def my_generator_context_manager():
    """
    Generator-based context manager.
    
    Lifecycle:
    1. Generator starts executing until first 'yield'
    2. Value after 'yield' is returned by __enter__()
    3. Code executes inside 'with' block
    4. Generator resumes after 'yield' when exiting
    5. Any exception is raised at 'yield' point
    """
    
    # SETUP: Runs when entering 'with' block
    print("Setting up resource")
    resource = "initialized"
    
    # Yield the value that __enter__() returns
    yield resource
    
    # CLEANUP: Runs when exiting 'with' block
    print("Cleaning up resource")
    resource = None
```


### Complete Example with Exception Handling

```python
from contextlib import contextmanager

@contextmanager
def safe_file_manager(filename, mode='r'):
    """File manager with exception handling."""
    
    file = None
    try:
        print(f"Opening file: {filename}")
        file = open(filename, mode)
        print("File opened successfully")
        yield file  # Return value for 'as' clause
    except FileNotFoundError:
        print(f"File not found: {filename}")
        raise  # Re-raise the exception
    except PermissionError:
        print(f"Permission denied: {filename}")
        raise
    finally:
        if file:
            print(f"Closing file: {filename}")
            file.close()
        else:
            print("File was never opened, skipping close")

# Usage
with safe_file_manager('data.txt') as f:
    content = f.read()
    print(content)
```


### Yield Behavior

```python
@contextmanager
def yield_value_example():
    """Demonstrating yield behavior."""
    
    print("1. Before yield - setup")
    value = "setup_complete"
    
    # The value after yield is what __enter__() returns
    yielded_value = yield value
    
    # This receives the value passed to generator.close() or exception
    print(f"3. After yield - received: {yielded_value}")
    
    print("4. Cleanup complete")

# Usage
with yield_value_example() as v:
    print(f"2. Inside context: {v}")
    # v = "setup_complete"
```


### Execution Flow Diagram

```
@contextmanager decorator
        ↓
def my_context():
        ↓
[SETUP CODE]
print("Setting up")
resource = create_resource()
        ↓
    yield resource  ←─── __enter__() returns here
        │              (value returned to 'as' variable)
        │
        ├─────────── 'with' block executes here ───────────┐
        │                                                  │
        ↓                                                  ↓
[CLEANUP CODE]                    Exception occurs here?
print("Cleaning up")                    ↓
resource.close()                    Yes ↓ No
        ↓                              ↓     ↓
    Generator ends              raise  ←─── return
        ↓                           (exception        False
        ↓                            propagates)
__exit__() called                      ↓
        ↓                         Cleanup still runs
(returns False by default)           ↓
        ↓                      (finally block)
Exception propagates              cleanup runs
(normally)                          ↓
                                     ↓
                              Exception suppressed?
                                    Yes ↓ No
                                         ↓     ↓
                                    return   return
                                    True     False
```


### Complete Execution Flow Example

```python
from contextlib import contextmanager

@contextmanager
def execution_flow_demo(name):
    """Demonstrate complete execution flow."""
    
    print(f"[ENTER] Starting {name}")
    state = "active"
    
    try:
        yield state
        print(f"[EXIT] Normal exit from {name}")
    except Exception as e:
        print(f"[EXIT] Exception in {name}: {e}")
        raise  # Re-raise to propagate
    finally:
        print(f"[CLEANUP] Cleaning up {name}")
        state = "cleaned"

# Case 1: Normal execution
print("=== Case 1: Normal ===")
with execution_flow_demo("normal") as s:
    print(f"Inside: {s}")
print("After normal\n")

# Case 2: Exception
print("=== Case 2: Exception ===")
try:
    with execution_flow_demo("exception") as s:
        print(f"Inside: {s}")
        raise ValueError("Test error")
except ValueError:
    print("Exception caught\n")

# Case 3: Exception suppressed
@contextmanager
def suppressed_exception_demo():
    print("[ENTER] Setup")
    try:
        yield
        print("[EXIT] No exception")
    except Exception:
        print("[EXIT] Exception suppressed")
        return  # Suppress by not re-raising
    finally:
        print("[CLEANUP]")

print("=== Case 3: Suppressed ===")
with suppressed_exception_demo():
    raise RuntimeError("Should be suppressed")
print("After suppressed (no exception caught)")
```


***

## Comparing Approaches

### Class-Based vs Generator-Based

| Aspect | Class-Based | Generator-Based |
| :-- | :-- | :-- |
| **Syntax** | More verbose, explicit | Concise, Pythonic |
| **State** | Instance attributes (`self.xxx`) | Local variables |
| **Multiple yields** | Not supported | Supported (advanced) |
| **Parameters** | Via `__init__` | Via function args |
| **Readability** | Clear for complex logic | Clear for simple logic |
| **Extensibility** | Easy to add methods | Limited |
| **Performance** | Slightly faster | Slightly slower |
| **Best for** | Complex state, multiple operations | Simple setup/cleanup |

### Advantages and Disadvantages

#### Class-Based

**Advantages:**

- Full control over lifecycle
- Can add methods and properties
- Better for complex state management
- More explicit and debuggable
- Can implement other protocols

**Disadvantages:**

- More code to write
- Need to manage `self` state
- Slightly more complex mental model
- Harder to read for simple cases


#### Generator-Based

**Advantages:**

- Less code, more concise
- Natural flow (setup → yield → cleanup)
- Local variables for state
- Pythonic and familiar
- Built exception handling

**Disadvantages:**

- Can't add methods easily
- Limited to single generator
- Harder to debug (generator state)
- Multiple yields can be confusing
- Less explicit for complex logic


### Performance Comparison

```python
import time
from contextlib import contextmanager

# Class-based
class ClassFileManager:
    def __init__(self, filename):
        self.filename = filename
        self.file = None
    
    def __enter__(self):
        self.file = open(self.filename, 'r')
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.file.close()
        return False

# Generator-based
@contextmanager
def gen_file_manager(filename):
    file = open(filename, 'r')
    try:
        yield file
    finally:
        file.close()

# Performance test
def benchmark(manager_class, iterations=10000):
    start = time.time()
    for _ in range(iterations):
        with manager_class('test.txt') as f:
            pass
    end = time.time()
    return end - start

# Create test file
with open('test.txt', 'w') as f:
    f.write('test')

class_time = benchmark(ClassFileManager)
gen_time = benchmark(gen_file_manager)

print(f"Class-based: {class_time:.4f}s")
print(f"Generator-based: {gen_time:.4f}s")
print(f"Difference: {(gen_time - class_time) / class_time * 100:.2f}%")
```

**Typical Results:**

- Class-based: ~0.15s for 10,000 iterations
- Generator-based: ~0.18s for 10,000 iterations
- Difference: ~20% slower for generator-based (negligible for most apps)


### Maintainability Comparison

```python
# Class-based: Easy to extend
class ExtensibleManager:
    def __init__(self, config):
        self.config = config
        self.resource = None
        self.metrics = []
    
    def __enter__(self):
        self.resource = self.create_resource()
        self.metrics.append('entered')
        return self.resource
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.metrics.append('exited')
        self.cleanup()
        return False
    
    def create_resource(self):
        """Custom method - easy to override."""
        return "resource"
    
    def cleanup(self):
        """Custom cleanup - easy to modify."""
        self.resource = None
    
    def get_metrics(self):
        """Additional functionality."""
        return self.metrics

# Generator-based: Harder to extend
@contextmanager
def basic_manager(config):
    resource = "resource"
    try:
        yield resource
    finally:
        resource = None
    # Can't add methods or extend easily
```


***

## Debugging Context Managers

### Common Bugs

```python
# BUG 1: Not returning False in __exit__
class Bug1Manager:
    def __enter__(self):
        return "resource"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Missing return statement - returns None (treated as False)
        # But explicit is better
        print("Cleanup")

# BUG 2: Suppressing exceptions unintentionally
class Bug2Manager:
    def __enter__(self):
        return "resource"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Cleanup")
        return True  # BUG: Suppresses ALL exceptions

# BUG 3: Resource not cleaned up on exception in __enter__
class Bug3Manager:
    def __enter__(self):
        self.resource = open('file.txt')
        # If next line fails, file is never closed
        self.process(self.resource)
        return self.resource
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.resource.close()  # BUG: Crashes if __enter__ failed
        return False

# BUG 4: Using generator-based with multiple yields incorrectly
@contextmanager
def bug4_manager():
    yield "first"
    yield "second"  # BUG: Second yield never reached in normal flow

# BUG 5: Not handling exceptions in generator-based
@contextmanager
def bug5_manager():
    resource = create_resource()
    yield resource
    # BUG: If exception occurs, resource not cleaned up
    resource.close()
```


### Detection Techniques

```python
# TECHNIQUE 1: Use try/except in tests
def test_exception_propagation():
    class TestManager:
        def __enter__(self):
            return self
        
        def __exit__(self, exc_type, exc_val, exc_tb):
            return False  # Should propagate
    
    try:
        with TestManager():
            raise ValueError("Test")
        print("BUG: Exception was suppressed")
    except ValueError:
        print("OK: Exception propagated correctly")

# TECHNIQUE 2: Check cleanup happened
def test_cleanup():
    class CleanupManager:
        def __init__(self):
            self.cleaned = False
        
        def __enter__(self):
            return self
        
        def __exit__(self, exc_type, exc_val, exc_tb):
            self.cleaned = True
            return False
    
    manager = CleanupManager()
    with manager:
        pass
    
    assert manager.cleaned, "Cleanup didn't happen"
    print("OK: Cleanup verified")

# TECHNIQUE 3: Trace execution with logging
import logging

logging.basicConfig(level=logging.DEBUG)

class TracedManager:
    def __enter__(self):
        logging.debug("__enter__ called")
        return "resource"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        logging.debug(f"__exit__ called: exc_type={exc_type}")
        return False

with TracedManager():
    logging.info("Inside context")
```


### Logging Strategies

```python
import logging
from contextlib import contextmanager

# Setup logging
logger = logging.getLogger('contextmanager')
logger.setLevel(logging.DEBUG)
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter('%(levelname)s: %(message)s'))
logger.addHandler(handler)

# Class-based with logging
class LoggedFileManager:
    def __init__(self, filename):
        self.filename = filename
        self.file = None
    
    def __enter__(self):
        logger.debug(f"Opening file: {self.filename}")
        try:
            self.file = open(self.filename, 'r')
            logger.info(f"File opened successfully: {self.filename}")
            return self.file
        except Exception as e:
            logger.error(f"Failed to open file: {e}")
            raise
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        logger.debug(f"Closing file: {self.filename}")
        if self.file:
            self.file.close()
            logger.info(f"File closed: {self.filename}")
        
        if exc_type:
            logger.error(f"Exception during file operation: {exc_val}")
        
        return False

# Generator-based with logging
@contextmanager
def logged_context_manager(resource_name):
    logger.debug(f"Creating resource: {resource_name}")
    resource = f"resource_{resource_name}"
    
    try:
        logger.info(f"Resource ready: {resource}")
        yield resource
        logger.info(f"Resource usage completed: {resource_name}")
    except Exception as e:
        logger.error(f"Exception using resource: {e}")
        raise
    finally:
        logger.debug(f"Cleaning up resource: {resource_name}")
        resource = None
        logger.info(f"Resource cleaned up: {resource_name}")

# Usage
with LoggedFileManager('data.txt') as f:
    logger.info("Reading file")
    content = f.read()

with logged_context_manager('database') as db:
    logger.info(f"Using {db}")
```


***

## Testing Context Managers

### Unit Testing

```python
import unittest
from contextlib import contextmanager

class FileManager:
    def __init__(self, filename):
        self.filename = filename
        self.file = None
    
    def __enter__(self):
        self.file = open(self.filename, 'r')
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()
        return False

class FileManagerTest(unittest.TestCase):
    
    def test_file_opened(self):
        """Test that file is opened in __enter__."""
        # Create test file
        with open('test.txt', 'w') as f:
            f.write('test content')
        
        manager = FileManager('test.txt')
        file = manager.__enter__()
        
        self.assertFalse(file.closed)
        self.assertEqual(file.read(), 'test content')
        
        manager.__exit__(None, None, None)
    
    def test_file_closed(self):
        """Test that file is closed in __exit__."""
        with open('test.txt', 'w') as f:
            f.write('test')
        
        manager = FileManager('test.txt')
        file = manager.__enter__()
        manager.__exit__(None, None, None)
        
        self.assertTrue(file.closed)
    
    def test_returns_file_object(self):
        """Test that __enter__ returns the file object."""
        with open('test.txt', 'w') as f:
            f.write('test')
        
        with FileManager('test.txt') as f:
            self.assertIsInstance(f, type(open('test.txt')))

unittest.main(module=None, exit=False, verbosity=2)
```


### Mocking

```python
import unittest
from unittest.mock import Mock, patch, MagicMock
from contextlib import contextmanager

class DatabaseManager:
    def __init__(self, db_url):
        self.db_url = db_url
        self.connection = None
    
    def __enter__(self):
        self.connection = Mock()
        self.connection.execute = Mock(return_value=[1, 2, 3])
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.connection:
            self.connection.close()
        return False

class DatabaseManagerTest(unittest.TestCase):
    
    @patch('module.sqlite3.connect')
    def test_with_mocked_connection(self, mock_connect):
        """Test with mocked database connection."""
        mock_conn = Mock()
        mock_connect.return_value = mock_conn
        
        with DatabaseManager('test.db') as db:
            result = db.execute('SELECT * FROM users')
            self.assertEqual(result, [1, 2, 3])
        
        mock_conn.close.assert_called_once()
    
    def test_generator_with_mock(self):
        """Test generator-based with mocking."""
        @contextmanager
        def mock_context():
            resource = Mock()
            resource.value = 42
            yield resource
            resource.value = None
        
        with mock_context() as r:
            self.assertEqual(r.value, 42)
        
        # Can't easily check cleanup with Mock in generator
        # but we can test the behavior

unittest.main(module=None, exit=False, verbosity=2)
```


### Exception Testing

```python
import unittest
from contextlib import contextmanager, suppress

class TransactionManager:
    def __init__(self):
        self-committed = False
        self-rolled_back = False
    
    def __enter__(self):
        print("BEGIN TRANSACTION")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            print("COMMIT")
            self-committed = True
        else:
            print("ROLLBACK")
            self-rolled_back = True
        return False

class TransactionManagerExceptionTest(unittest.TestCase):
    
    def test_commit_on_success(self):
        """Test that transaction commits on success."""
        manager = TransactionManager()
        
        with manager:
            pass  # No exception
        
        self.assertTrue(manager-committed)
        self.assertFalse(manager-rolled_back)
    
    def test_rollback_on_exception(self):
        """Test that transaction rolls back on exception."""
        manager = TransactionManager()
        
        try:
            with manager:
                raise ValueError("Test error")
        except ValueError:
            pass
        
        self.assertFalse(manager-committed)
        self.assertTrue(manager-rolled_back)
    
    def test_exception_propagation(self):
        """Test that exceptions propagate correctly."""
        manager = TransactionManager()
        
        with self.assertRaises(ValueError):
            with manager:
                raise ValueError("Should propagate")
        
        # Verify rollback happened even with propagation
        self.assertTrue(manager-rolled_back)
    
    def test_exception_suppression(self):
        """Test exception suppression behavior."""
        @contextmanager
        def suppressing_manager():
            try:
                yield
            except Exception:
                print("Suppressing exception")
                return  # Suppress by not re-raising
        
        with suppressing_manager():
            with self.assertRaises(suppress):
                raise RuntimeError("Test")
        
        # Exception was suppressed, not propagated
        print("Exception was suppressed")

unittest.main(module=None, exit=False, verbosity=2)
```


***

## Real-World Design Patterns

### 1. Transaction Pattern

```python
from contextlib import contextmanager

@contextmanager
def database_transaction(connection):
    """
    Transaction pattern: BEGIN → work → COMMIT/ROLLBACK.
    
    Usage:
        with database_transaction(db) as tx:
            tx.execute('INSERT INTO users ...')
            tx.execute('UPDATE accounts ...')
        # Automatically commits or rolls back
    """
    connection.execute('BEGIN')
    try:
        yield connection
        connection.execute('COMMIT')
    except Exception:
        connection.execute('ROLLBACK')
        raise

# Usage with real database
import sqlite3

conn = sqlite3.connect('example.db')

with database_transaction(conn) as db:
    db.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER, name TEXT)')
    db.execute('INSERT INTO users VALUES (1, "Alice")')
    db.execute('INSERT INTO users VALUES (2, "Bob")')

conn.close()
```


### 2. Resource Pool Pattern

```python
import threading
from contextlib import contextmanager
from queue import Queue

class ResourcePool:
    """Pool of reusable resources with context manager."""
    
    def __init__(self, factory, max_size=5):
        self.factory = factory
        self.max_size = max_size
        self.pool = Queue(maxsize=max_size)
        self.lock = threading.Lock()
    
    def acquire(self):
        """Get a resource from pool or create new one."""
        try:
            return self.pool.get()
        except:
            return self.factory()
    
    def release(self, resource):
        """Return resource to pool."""
        with self.lock:
            if self.pool.qsize() < self.max_size:
                self.pool.put(resource)
            else:
                # Pool full, discard resource
                if hasattr(resource, 'close'):
                    resource.close()

@contextmanager
def pooled_resource(pool):
    """Context manager for pool-acquired resources."""
    resource = pool.acquire()
    try:
        yield resource
    finally:
        pool.release(resource)

# Usage
def create_connection():
    print("Creating new connection")
    return MockConnection()

class MockConnection:
    def __init__(self):
        self.id = id(self)
    def close(self):
        print(f"Closing connection {self.id}")

pool = ResourcePool(create_connection, max_size=2)

# First use - creates new connection
with pooled_resource(pool) as conn1:
    print(f"Using connection {conn1.id}")

# Second use - might reuse or create new
with pooled_resource(pool) as conn2:
    print(f"Using connection {conn2.id}")

# Third use - pool might be full
with pooled_resource(pool) as conn3:
    print(f"Using connection {conn3.id}")
```


### 3. Temporary State Pattern

```python
from contextlib import contextmanager

@contextmanager
def temporary_state(obj, attribute, new_value):
    """
    Temporarily change an object's attribute, then restore it.
    
    Usage:
        class Config:
            debug = False
        
        config = Config()
        
        with temporary_state(config, 'debug', True):
            assert config.debug == True
        
        assert config.debug == False  # Restored
    """
    # Save original value
    original_value = getattr(obj, attribute, None)
    had_attribute = hasattr(obj, attribute)
    
    # Set new value
    setattr(obj, attribute, new_value)
    
    try:
        yield
    finally:
        # Restore original value
        if had_attribute:
            setattr(obj, attribute, original_value)
        else:
            # Attribute didn't exist before, delete it
            delattr(obj, attribute)

# Usage examples
class Settings:
    debug = False
    timeout = 30

settings = Settings()

print(f"Original: debug={settings.debug}, timeout={settings.timeout}")

with temporary_state(settings, 'debug', True):
    print(f"Inside: debug={settings.debug}")
    assert settings.debug == True

print(f"After: debug={settings.debug}")
assert settings.debug == False  # Restored

# Temporary addition of new attribute
with temporary_state(settings, 'new_feature', 'enabled'):
    print(f"New feature: {settings.new_feature}")
    assert settings.new_feature == 'enabled'

# Attribute removed after context
assert not hasattr(settings, 'new_feature')
```


***

## Summary

### Key Takeaways

| Concept | Description | Best Use Case |
| :-- | :-- | :-- |
| **Class-based** | Implement `__enter__()` and `__exit__()` | Complex state, multiple methods |
| **Generator-based** | Use `@contextmanager` with `yield` | Simple setup/cleanup |
| **Stateful** | Track state during context | Profiling, logging, tracking |
| **Reusable** | Can be used multiple times | Connection pools, shared resources |
| **One-time** | Single use only | Temporary files, transactions |
| **Exception handling** | Return `False` to propagate, `True` to suppress | Most cases: propagate exceptions |

### When to Use Each Approach

**Use Class-Based When:**

- You need multiple methods on the context manager
- State management is complex
- You need to extend or inherit from the manager
- Performance is critical (slightly faster)

**Use Generator-Based When:**

- Setup and cleanup are simple
- You want concise, readable code
- No need for additional methods
- Quick prototyping


### Best Practices

1. **Always return `False`** from `__exit__()` unless you intentionally want to suppress exceptions
2. **Clean up in `finally`** blocks to ensure cleanup happens even on exceptions
3. **Document clearly** with docstrings showing usage examples
4. **Test exception behavior** to verify exceptions propagate correctly
5. **Avoid shared state bugs** by properly saving and restoring original values

***

## Exercises

### Exercise 1: Basic Class-Based Manager

Create a class-based context manager that counts how many times code runs inside the `with` block.

```python
# Your implementation here
class CounterManager:
    pass

# Test
with CounterManager() as counter:
    print("First line")
    print("Second line")

print(f"Count: {counter.count}")  # Should print 2
```


### Exercise 2: Generator-Based File Reader

Create a generator-based context manager that reads a file and returns its lines as a list.

```python
from contextlib import contextmanager

@contextmanager
def file_reader(filename):
    pass

# Test
with file_reader('data.txt') as lines:
    print(f"Read {len(lines)} lines")
```


### Exercise 3: Stateful Timer

Create a context manager that measures and reports execution time.

```python
# Should output execution time automatically
with Timer("operation"):
    time.sleep(0.5)
    print("Done")
# Output: "operation took 0.50 seconds"
```


### Exercise 4: Exception Handling Manager

Create a manager that catches specific exceptions and returns a default value instead.

```python
# Should return 0 instead of raising exception
with CatchException(ValueError, default=0):
    result = int("not a number")
print(result)  # 0
```


### Exercise 5: Resource Pool

Implement a simple resource pool with context manager support.

```python
pool = ResourcePool(max_size=3)

# Should acquire from pool
with pool.acquire() as resource1:
    print(f"Resource: {resource1.id}")

# Should reuse or create new
with pool.acquire() as resource2:
    print(f"Resource: {resource2.id}")
```


### Exercise 6: Transaction with Rollback

Create a transaction manager that simulates database operations with rollback.

```python
class FakeDB:
    def __init__(self):
        self.data = []
    
    def execute(self, op):
        self.data.append(op)
        return op

db = FakeDB()

with Transaction(db):
    db.execute('INSERT user1')
    db.execute('INSERT user2')
    raise Exception("Rollback!")

# Should have empty data after rollback
assert len(db.data) == 0
```


### Exercise 7: Logging Context Manager

Create a manager that logs all operations inside the `with` block.

```python
with Logger("my_operation"):
    print("Step 1")
    print("Step 2")

# Should log:
# [my_operation] Started
# [my_operation] Step 1
# [my_operation] Step 2
# [my_operation] Completed (duration: 0.001s)
```


***

## Interview Questions

### Question 1: Explain the Context Manager Protocol

**Q:** What is the context manager protocol in Python? What methods must be implemented?

**A:** The context manager protocol consists of two methods:

- `__enter__()`: Called when entering the `with` block. Returns the value assigned to the variable after `as`.
- `__exit__(exc_type, exc_val, exc_tb)`: Called when exiting the `with` block. Receives exception information if an exception occurred. Returns `False` to propagate exceptions, `True` to suppress them.


### Question 2: Class-Based vs Generator-Based

**Q:** When would you choose class-based over generator-based context managers? What are the trade-offs?

**A:** Choose class-based when:

- You need multiple methods or complex state management
- You need to extend/inherit the manager
- Performance is critical

Choose generator-based when:

- Setup/cleanup is simple
- You want concise, readable code
- Quick prototyping

Trade-offs: Class-based is more verbose but extensible; generator-based is concise but limited.

### Question 3: Exception Handling

**Q:** What happens if an exception occurs inside a `with` block? How does `__exit__()` handle it?

**A:** When an exception occurs:

1. `__exit__(exc_type, exc_val, exc_tb)` is called with exception details
2. If `__exit__()` returns `False`, the exception propagates
3. If `__exit__()` returns `True`, the exception is suppressed
4. Cleanup code in `__exit__()` always runs (use `try/finally` for safety)

### Question 4: Multiple Yields

**Q:** Can a generator-based context manager have multiple `yield` statements? What happens?

**A:** Yes, but it's unusual. Multiple yields create multiple "pauses" in execution:

```python
@contextmanager
def multi_yield():
    yield "first"   # Enters with block here
    yield "second"  # Second yield - unusual!
    yield "third"
```

The second and third yields only execute if the code explicitly re-enters the generator (rare). Typically, use one yield.

### Question 5: Resource Cleanup

**Q:** How do you ensure resources are cleaned up even if an exception occurs in `__enter__()`?

**A:** Use `try/except/finally` in `__enter__()`:

```python
def __enter__(self):
    try:
        self.resource = create_resource()
        self.process(self.resource)
        return self.resource
    except Exception:
        # Clean up if something fails
        if self.resource:
            self.resource.close()
        raise  # Re-raise the exception
```


### Question 6: `contextlib` Utilities

**Q:** What other utilities does `contextlib` provide besides `@contextmanager`?

**A:** Key utilities:

- `@contextmanager`: Generator-based context managers
- `suppress()`: Suppress specific exceptions
- `redirect_stdout()`: Redirect stdout temporarily
- `redirect_stderr()`: Redirect stderr temporarily
- `enter_context()`: Work with multiple context managers
- `AsyncContextManager`: For async context managers


### Question 7: Async Context Managers

**Q:** How do async context managers differ from regular ones?

**A:** Async context managers use:

- `__aenter__()` instead of `__enter__()`
- `__aexit__()` instead of `__exit__()`
- `async with` instead of `with`
- `async yield` in generator-based async managers

```python
class AsyncDBManager:
    async def __aenter__(self):
        self.conn = await create_connection()
        return self.conn
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.conn.close()
        return False

async with AsyncDBManager() as db:
    await db.query()
```


### Question 8: Testing Context Managers

**Q:** How do you test that a context manager properly cleans up resources?

**A:** Test strategies:

1. **Mock the resource**: Verify cleanup method is called
2. **State tracking**: Use flags to track cleanup
3. **Exception testing**: Verify cleanup happens even with exceptions
4. **Resource validation**: Check resource is actually closed/released
```python
def test_cleanup():
    manager = ResourceManager()
    with manager:
        pass
    assert manager.is_cleaned, "Cleanup didn't happen"
```


### Question 9: Designing API Context Managers

**Q:** What considerations matter when designing context managers as public APIs?

**A:** Key considerations:

- **Clear purpose**: One obvious use case
- **Predictable behavior**: Same inputs → same outputs
- **Explicit options**: No hidden defaults
- **Proper error handling**: Exceptions propagate correctly
- **Documentation**: Clear docstrings with examples
- **State safety**: Detect invalid states
- **Thread safety**: Handle concurrent access


### Question 10: Real-World Patterns

**Q:** Describe the transaction pattern and how context managers implement it.

**A:** Transaction pattern:

1. **BEGIN**: Start transaction in `__enter__()`
2. **Work**: Execute operations in `with` block
3. **COMMIT/ROLLBACK**: Commit on success, rollback on error in `__exit__()`
```python
@contextmanager
def transaction(conn):
    conn.execute('BEGIN')
    try:
        yield conn
        conn.execute('COMMIT')
    except:
        conn.execute('ROLLBACK')
        raise
```

This ensures atomic operations with automatic rollback on errors.

