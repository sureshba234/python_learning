<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Context Managers – Part 1

## Foundations and Core Concepts


***

## Table of Contents

1. [Why Context Managers Exist](#why-context-managers-exist)
2. [Traditional Resource Handling](#traditional-resource-handling)
3. [Introduction to Context Managers](#introduction-to-context-managers)
4. [with Statement](#with-statement)
5. [Context Manager Lifecycle](#context-manager-lifecycle)
6. [Built-in Context Managers](#built-in-context-managers)
7. [Context Manager Protocol Overview](#context-manager-protocol-overview)
8. [Common Use Cases](#common-use-cases)
9. [Summary](#summary)
10. [Exercises](#exercises)
11. [Interview Questions](#interview-questions)

***

## Why Context Managers Exist

### The Resource Management Problem

In programming, resources are limited assets that your code needs to operate:

- **File descriptors** (typically limited to 1024 per process)
- **Database connections** (pool-limited)
- **Network sockets** (system-limited)
- **Memory allocations** (RAM-limited)
- **Locks and threads** (OS-limited)

When resources aren't properly released, serious problems occur:

```
Resource Leak → System Degradation → Application Crash
```


### Manual Cleanup Issues

**Traditional approach (without context managers):**

```python
file = open('data.txt', 'r')
try:
    content = file.read()
    # Process content
finally:
    file.close()  # Must remember to call this!
```

**Problems with manual cleanup:**


| Issue | Description | Consequence |
| :-- | :-- | :-- |
| **Forgotten cleanup** | Developer forgets `close()` | File descriptor leak |
| **Early returns** | Multiple return paths before cleanup | Resource left open |
| **Exception safety** | Exception before cleanup call | Resource never released |
| **Code duplication** | Cleanup repeated everywhere | Maintenance nightmare |
| **Readability** | Cleanup logic mixed with business logic | Hard to understand |

### Memory Leaks

When objects aren't properly cleaned up:

```python
# Problematic code
def process_large_file():
    data = []
    file = open('huge.txt')
    for line in file:
        data.append(line)
        if some_condition(line):
            return data  # file.close() never called!
    file.close()
```

**Result:** File descriptor remains open, memory not freed

### File Descriptor Leaks

Operating systems limit file descriptors per process:

```bash
# Linux default limit
ulimit -n  # Often 1024
```

Leaking file descriptors:

```python
# Bad: opening files without closing
for filename in file_list:
    f = open(filename)
    process(f)
    # f.close() never called!
```

**Eventually:** `OSError: [Errno 24] Too many open files`

### Exception Safety

**Without context managers:**

```python
def risky_operation():
    conn = database.connect()
    result = conn.execute("DANGEROUS QUERY")  # May raise exception!
    conn.close()  # Never reached if exception occurs
    return result
```

**Problem:** If `execute()` raises an exception, `conn.close()` is skipped, leaving the database connection open .

***

## Traditional Resource Handling

### try/finally Pattern

The most common manual cleanup approach:

```python
resource = acquire_resource()
try:
    # Use resource
    result = resource.do_work()
    return result
finally:
    # Always cleanup, even if exception occurs
    resource.release()
```

**Complete example with files:**

```python
file = open('data.txt', 'r')
try:
    content = file.read()
    processed = content.upper()
    print(processed)
finally:
    file.close()
```

**Output:**

```
HELLO WORLD
```


### Cleanup Patterns

**Pattern 1: Single resource**

```python
lock = threading.Lock()
lock.acquire()
try:
    # Critical section
    modify_shared_data()
finally:
    lock.release()
```

**Pattern 2: Multiple resources**

```python
file1 = open('a.txt')
file2 = open('b.txt')
try:
    data1 = file1.read()
    data2 = file2.read()
    combine(data1, data2)
finally:
    file2.close()  # Must close in reverse order
    file1.close()
```

**Pattern 3: Nested resources**

```python
conn = db.connect()
try:
    cursor = conn.cursor()
    try:
        cursor.execute("SELECT * FROM users")
        results = cursor.fetchall()
    finally:
        cursor.close()
finally:
    conn.close()
```


### Drawbacks of Traditional Approach

| Drawback | Impact |
| :-- | :-- |
| **Verbose** | 5-10 lines of boilerplate per resource |
| **Error-prone** | Easy to forget `close()` or place it incorrectly |
| **Not reusable** | Same pattern copied everywhere |
| **Poor readability** | Business logic obscured by cleanup code |
| **No composition** | Hard to combine multiple resources safely |
| **Maintainability** | Changing cleanup logic requires updating everywhere |

**Example showing verbosity:**

```python
# Without context manager (15 lines)
def process_database():
    conn = sqlite3.connect('db.sqlite')
    cursor = conn.cursor()
    try:
        cursor.execute("SELECT * FROM users")
        users = cursor.fetchall()
        result = []
        for user in users:
            result.append(user[1])
        return result
    finally:
        cursor.close()
        conn.close()

# With context manager (5 lines)
def process_database():
    with sqlite3.connect('db.sqlite') as conn:
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM users")
        return [user[1] for user in cursor.fetchall()]
```


***

## Introduction to Context Managers

### Definition

A **context manager** is a Python object that defines the runtime context to be established when executing a `with` statement. It encapsulates resource setup and cleanup logic into a reusable, exception-safe pattern .

**Formal definition:** A context manager is an object that implements the *context manager protocol* — methods `__enter__()` and `__exit__()` .

### Purpose

Context managers solve the resource management problem by:

1. **Automating setup** — Acquire resources automatically
2. ** automating cleanup** — Release resources automatically
3. **Ensuring exception safety** — Cleanup happens even on errors
4. **Improving readability** — Clean, concise syntax
5. **Enabling composition** — Combine multiple resources safely

### Benefits

| Benefit | Description | Example Impact |
| :-- | :-- | :-- |
| **Automatic cleanup** | Resources released automatically | No manual `close()` needed |
| **Exception safety** | Cleanup on exceptions | No leaked resources |
| **Reduced boilerplate** | Less repetitive code | 60-70% code reduction |
| **Better readability** | Clear intent | `with open(...)` is obvious |
| **Encapsulation** | Setup/cleanup hidden | Reusable patterns |
| **Composition** | Nest multiple resources | `with a, b, c:` |

**Before vs After:**

```python
# BEFORE: 12 lines, error-prone
file = open('data.txt')
try:
    content = file.read()
    if content:
        return content.upper()
    else:
        return None
finally:
    file.close()

# AFTER: 4 lines, safe
with open('data.txt') as file:
    content = file.read()
    return content.upper() if content else None
```


### Readability Improvements

Context managers make code **self-documenting**:

```python
# Unclear without context manager
def transfer_data():
    src = open('source.txt')
    dst = open('dest.txt', 'w')
    try:
        data = src.read()
        dst.write(data)
    finally:
        dst.close()
        src.close()

# Clear with context manager
def transfer_data():
    with open('source.txt') as src:
        with open('dest.txt', 'w') as dst:
            dst.write(src.read())
```

**Key improvements:**

- `with open(...)` immediately signals "file will be closed"
- No boilerplate obscuring the logic
- Nested resources are visually clear
- Intent is obvious: "read from src, write to dst"

***

## with Statement

### Syntax

**Basic syntax:**

```python
with EXPR as VARIABLE:
    # Code using the resource
```

**Multiple context managers:**

```python
with EXPR1 as VAR1, EXPR2 as VAR2:
    # Code using both resources
```

**Equivalent to:**

```python
# with statement
with open('file.txt') as f:
    content = f.read()

# Without (manual equivalent)
f = open('file.txt')
try:
    content = f.read()
finally:
    f.close()
```

**Examples:**

```python
# Single context manager
with open('data.txt', 'r') as file:
    content = file.read()

# Multiple context managers
with open('input.txt') as inp, open('output.txt', 'w') as out:
    out.write(inp.read())

# Without variable binding
with threading.Lock():
    # Lock acquired and released
    modify_shared_state()
```


### Execution Flow

**Step-by-step execution:**

```
┌─────────────────────────────────────────────────┐
│  with EXPR as VAR:                               │
│      BODY                                        │
└─────────────────────────────────────────────────┘

Step 1: Evaluate EXPR → context_manager object
Step 2: Call context_manager.__enter__() → VAR
Step 3: Execute BODY
Step 4: Call context_manager.__exit__(exception_info)
```

**Detailed flow diagram:**

```
                    ┌────────────────────┐
                    │  with statement    │
                    │  begins            │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  Evaluate expression│
                    │  open('file.txt')  │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  Call __enter__()  │
                    │  returns file obj  │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  Bind to variable  │
                    │  as file           │
                    └─────────┬──────────┘
                              │
                              ▼
        ┌───────────────────────────────────────┐
        │                                       │
        ▼                                       │
┌──────────────┐    Normal     ┌────────────────┐
│  Execute     │──completion──▶│  Call __exit__()│
│  BODY        │               │  with None     │
└──────────────┘               └────────────────┘
        │                                       │
        │ Exception                             │
        ▼                                       │
┌──────────────┐    ┌────────────────┐          │
│  Execute     │──▶│  Call __exit__()│          │
│  BODY raises │    │  with exception│          │
└──────────────┘    │  info          │          │
                    └────────────────┘          │
                              │                 │
                              └─────────────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  with statement    │
                    │  ends              │
                    └────────────────────┘
```

**Code example showing flow:**

```python
class Trace:
    def __enter__(self):
        print("1. __enter__() called - entering context")
        return "resource"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("3. __exit__() called - exiting context")
        if exc_type:
            print(f"   Exception: {exc_type.__name__}: {exc_val}")
        return False

print("0. with statement begins")
with Trace() as resource:
    print(f"2. Inside with block, resource = {resource}")
print("4. After with block")
```

**Output:**

```
0. with statement begins
1. __enter__() called - entering context
2. Inside with block, resource = resource
3. __exit__() called - exiting context
4. After with block
```


### Scope Behavior

**Variable scope in with statement:**

```python
# Variable is accessible AFTER with block
with open('data.txt') as file:
    content = file.read()

print(content)  # ✓ Works - content persists
print(file)     # ✓ Works - file persists (but closed!)
```

**Important:** The variable bound by `as` is NOT limited to the with block:

```python
with open('test.txt') as f:
    data = f.read()

# f and data are both accessible here
print(f.closed)  # True - file is closed
print(data)      # Content is still available
```

**Exception scope:**

```python
try:
    with open('data.txt') as f:
        result = f.read()
        raise ValueError("Oops!")
except ValueError:
    print("Exception caught")
    # f is still closed here, even though exception occurred
```

**Multiple with statements:**

```python
# Each with has its own scope
with open('a.txt') as a:
    data_a = a.read()

with open('b.txt') as b:
    data_b = b.read()

# Both a and b are closed, but data_a and data_b persist
```


***

## Context Manager Lifecycle

A context manager has **three distinct phases** that guarantee safe resource handling.

### Complete Lifecycle Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CONTEXT MANAGER LIFECYCLE                    │
└─────────────────────────────────────────────────────────────────────┘

    ┌──────────────┐
    │  Phase 1:    │
    │  ENTER       │
    │  __enter__() │
    └──────┬───────┘
           │
           │ Returns resource
           ▼
    ┌─────────────────────────────────┐
    │  Resource acquired              │
    │  - File opened                  │
    │  - Lock acquired                │
    │  - Connection established       │
    │  - Setting changed              │
    └──────────────┬──────────────────┘
                   │
                   │ Bind to 'as' variable
                   ▼
    ┌──────────────┐
    │  Phase 2:    │
    │  EXECUTION   │
    │  BODY        │
    └──────┬───────┘
           │
           │ Execute with block code
           │
    ┌──────┴──────┐
    │  Normal     │         Exception
    │  Completion │           Raised
    └──────┬──────┘           │
           │                  │
           ▼                  ▼
    ┌──────────────┐    ┌──────────────┐
    │  Phase 3:    │    │  Phase 3:    │
    │  EXIT        │    │  EXIT        │
    │  __exit__(   │    │  __exit__(   │
    │    None)     │    │    exc_info) │
    └──────┬───────┘    └──────┬───────┘
           │                   │
           ▼                   ▼
    ┌─────────────────────────────────┐
    │  Resource cleaned up            │
    │  - File closed                  │
    │  - Lock released                │
    │  - Connection closed            │
    │  - Setting restored             │
    └─────────────────────────────────┘
```


### 1. Enter Phase

**What happens:**

```python
# Step 1: Expression is evaluated
context_manager = EXPR

# Step 2: __enter__() is called
resource = context_manager.__enter__()

# Step 3: Resource is bound to variable (if 'as' used)
as VARIABLE = resource
```

**Purpose:**

- Acquire the resource
- Set up the runtime context
- Return the resource for use in the body

**Example:**

```python
with open('data.txt') as file:
    # file is the return value from __enter__()
    content = file.read()
```

**Behind the scenes:**

```python
# What __enter__() does for open():
def __enter__(self):
    # Actually open the file
    self._file = os.open(self._filename)
    # Return the file object for use in with block
    return self
```

**Return value:**

- `__enter__()` can return **any object**
- This becomes the value of the `as` variable
- Common to return the resource itself

```python
class MyResource:
    def __enter__(self):
        print("Acquiring resource...")
        self.data = "resource data"
        return self  # Return itself
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Releasing resource...")

with MyResource() as resource:
    print(resource.data)  # "resource data"
```

**Output:**

```
Acquiring resource...
resource data
Releasing resource...
```


### 2. Execution Phase

**What happens:**

```python
# After __enter__() returns
RESOURCE = __enter__()

# Execute the with block body
with BODY:
    # This code runs here
    use(RESOURCE)
```

**Key characteristics:**

- The resource is **fully acquired** and ready
- The `as` variable is **bound** and accessible
- Code in the body can **raise exceptions**
- The body executes **normally** or **abnormally**

**Example:**

```python
with open('data.txt') as file:
    # Execution phase - file is open and ready
    content = file.read()       # Normal operation
    processed = content.upper()  # Processing
    print(processed)            # Output
```

**Output:**

```
HELLO WORLD
```

**Exception during execution:**

```python
with open('data.txt') as file:
    content = file.read()
    raise ValueError("Something went wrong!")  # Exception raised
    # __exit__() is called with exception info
```

**Output:**

```
ValueError: Something went wrong!
```

*(Note: `__exit__()` is still called, closing the file)*

### 3. Exit Phase

**What happens:**

```python
# After body completes (normally or with exception)
context_manager.__exit__(exc_type, exc_val, exc_tb)
```

**Parameters to `__exit__()`:**


| Parameter | Type | Value (Normal) | Value (Exception) |
| :-- | :-- | :-- | :-- |
| `exc_type` | `type` | `None` | Exception class (e.g., `ValueError`) |
| `exc_val` | `object` | `None` | Exception instance |
| `exc_tb` | `traceback` | `None` | Traceback object |

**Purpose:**

- Release the resource
- Clean up the runtime context
- Optionally suppress exceptions

**Example:**

```python
class Trace:
    def __enter__(self):
        print("Enter: Acquiring resource")
        return "resource"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Exit: Releasing resource")
        if exc_type:
            print(f"Exit: Exception occurred - {exc_type.__name__}: {exc_val}")
        return False  # Don't suppress exception

print("=== Normal completion ===")
with Trace() as r:
    print(f"Using: {r}")

print("\n=== Exception during execution ===")
try:
    with Trace() as r:
        print(f"Using: {r}")
        raise ValueError("Test error")
except ValueError:
    print("Exception handled")
```

**Output:**

```
=== Normal completion ===
Enter: Acquiring resource
Using: resource
Exit: Releasing resource

=== Exception during execution ===
Enter: Acquiring resource
Using: resource
Exit: Releasing resource
Exit: Exception occurred - ValueError: Test error
Exception handled
```

**Exception suppression:**

```python
class SuppressErrors:
    def __enter__(self):
        print("Enter")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Exit: Suppressing {exc_type.__name__}")
        return True  # Suppress the exception

with SuppressErrors():
    print("Before exception")
    raise ValueError("This will be suppressed")
print("After with - exception was suppressed!")
```

**Output:**

```
Enter
Before exception
Exit: Suppressing ValueError
After with - exception was suppressed!
```

**Complete flow example:**

```python
class FullTrace:
    def __enter__(self):
        print("PHASE 1: __enter__() - Acquiring resource")
        self.resource = "active resource"
        return self.resource
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("PHASE 3: __exit__() - Cleaning up")
        self.resource = None
        if exc_type:
            print(f"  Exception: {exc_type.__name__}: {exc_val}")
        return False

print("PHASE 2: Execution phase")
with FullTrace() as resource:
    print(f"  Inside with block: {resource}")
print("After with block")
```

**Output:**

```
PHASE 2: Execution phase
PHASE 1: __enter__() - Acquiring resource
  Inside with block: active resource
PHASE 3: __exit__() - Cleaning up
After with with block
```


***

## Built-in Context Managers

Python provides many built-in context managers in standard library modules.

### open() - File Context Manager

**Most common built-in context manager.**

```python
with open('data.txt', 'r') as file:
    content = file.read()
    print(content)
```

**Output:**

```
Hello, World!
This is a test file.
```

**Explanation:**


| Aspect | Description |
| :-- | :-- |
| **Resource** | File descriptor |
| **__enter__()** | Opens the file, returns file object |
| **__exit__()** | Closes the file automatically |
| **Exception safety** | File closed even if exception occurs |

**Multiple operations:**

```python
with open('output.txt', 'w') as f:
    f.write('Line 1\n')
    f.write('Line 2\n')
    f.write('Line 3\n')

# File is automatically closed here
print(f.closed)  # True
```

**Reading lines:**

```python
with open('data.txt', 'r') as file:
    for line in file:
        print(line.strip())
```

**Output:**

```
Hello, World!
This is a test file.
```


### threading.Lock() - Lock Context Manager

**For thread-safe code.**

```python
import threading

lock = threading.Lock()
shared_counter = 0

def safe_increment():
    with lock:
        # Lock acquired here
        shared_counter += 1
        # Lock released here automatically
```

**Explanation:**


| Aspect | Description |
| :-- | :-- |
| **Resource** | Thread lock |
| **__enter__()** | Calls `lock.acquire()` |
| **__exit__()** | Calls `lock.release()` |
| **Exception safety** | Lock released even on exception |

**Thread synchronization example:**

```python
import threading

lock = threading.Lock()
result = []

def add_to_result(value):
    with lock:
        # Only one thread can execute this at a time
        result.append(value)
        print(f"Added {value}, result = {result}")

threads = []
for i in range(5):
    t = threading.Thread(target=add_to_result, args=(i,))
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(f"Final result: {result}")
```

**Output:**

```
Added 0, result = [0]
Added 1, result = [0, 1]
Added 2, result = [0, 1, 2]
Added 3, result = [0, 1, 2, 3]
Added 4, result = [0, 1, 2, 3, 4]
Final result: [0, 1, 2, 3, 4]
```


### decimal.localcontext() - Decimal Context Manager

**For temporary decimal precision changes.**

```python
from decimal import Decimal, localcontext

# Default precision
print(Decimal('1') / Decimal('3'))
```

**Output:**

```
0.33333333333333333333333333333333333333333333333333
```

```python
# Temporary precision change
with localcontext() as ctx:
    ctx.prec = 5  # Set precision to 5 digits
    result = Decimal('1') / Decimal('3')
    print(result)

# Precision restored after with block
print(Decimal('1') / Decimal('3'))
```

**Output:**

```
0.33333
0.33333333333333333333333333333333333333333333333333
```

**Explanation:**


| Aspect | Description |
| :-- | :-- |
| **Resource** | Decimal context settings |
| **__enter__()** | Saves current context, applies new settings |
| **__exit__()** | Restores original context |
| **Exception safety** | Settings restored even on exception |

**Multiple settings:**

```python
from decimal import Decimal, localcontext, ROUND_HALF_UP

with localcontext() as ctx:
    ctx.prec = 3
    ctx.rounding = ROUND_HALF_UP
    result = Decimal('2.555')
    print(result.quantize(Decimal('0.01')))

# Original settings restored
print(Decimal('2.555').quantize(Decimal('0.01')))
```

**Output:**

```
2.56
2.56
```


### tempfile - Temporary File Context Managers

**For safe temporary file creation.**

```python
import tempfile

# Temporary file (automatically deleted)
with tempfile.TemporaryFile() as tmp:
    tmp.write(b'Temporary data')
    tmp.seek(0)
    content = tmp.read()
    print(content)

# File is closed AND deleted after with block
print(tmp.closed)  # True
# tmp exists no more - automatically deleted
```

**Output:**

```
b'Temporary data'
True
```

**Temporary directory:**

```python
import tempfile
import os

with tempfile.TemporaryDirectory() as tmpdir:
    filepath = os.path.join(tmpdir, 'test.txt')
    
    with open(filepath, 'w') as f:
        f.write('Temporary file content')
    
    print(f"Created: {filepath}")
    print(f"Exists: {os.path.exists(filepath)}")

# Directory and all contents deleted
print(f"Exists after: {os.path.exists(filepath)}")
```

**Output:**

```
Created: /tmp/tmpabc123/test.txt
Exists: True
Exists after: False
```

**Explanation:**


| Aspect | Description |
| :-- | :-- |
| **Resource** | Temporary file/directory |
| **__enter__()** | Creates file/directory, returns path |
| **__exit__()** | Deletes file/directory automatically |
| **Exception safety** | Cleanup happens even on exception |

### sqlite3 - Database Connection Context Manager

**For database connections.**

```python
import sqlite3

with sqlite3.connect('example.db') as conn:
    cursor = conn.cursor()
    cursor.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER, name TEXT)")
    cursor.execute("INSERT INTO users VALUES (1, 'Alice')")
    cursor.execute("SELECT * FROM users")
    results = cursor.fetchall()
    print(results)

# Connection automatically closed
print(f"Connection closed: {conn.closed}")
```

**Output:**

```
[(1, 'Alice')]
Connection closed: True
```

**Explanation:**


| Aspect | Description |
| :-- | :-- |
| **Resource** | Database connection |
| **__enter__()** | Returns connection |
| **__exit__()** | Calls `conn.close()` |
| **Exception safety** | Connection closed even on exception |

**With transaction handling:**

```python
import sqlite3

with sqlite3.connect('example.db') as conn:
    conn.execute("CREATE TABLE IF NOT EXISTS products (id INTEGER, name TEXT, price REAL)")
    
    try:
        conn.execute("INSERT INTO products VALUES (1, 'Laptop', 999.99)")
        conn.execute("INSERT INTO products VALUES (2, 'Phone', 499.99)")
        conn.commit()
        print("Transactions committed")
    except Exception:
        conn.rollback()
        print("Transaction rolled back")
    
    cursor = conn.execute("SELECT * FROM products")
    for row in cursor:
        print(row)
```

**Output:**

```
Transactions committed
(1, 'Laptop', 999.99)
(2, 'Phone', 499.99)
```


***

## Context Manager Protocol Overview

This section introduces the **core protocol** without deep internals.

### The Two Methods

Context managers implement two special methods:

```python
class ContextManager:
    def __enter__(self):
        # Setup code
        # Return resource for 'as' variable
        return resource
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Cleanup code
        # Return False to not suppress exceptions, True to suppress
        return False
```


### __enter__()

**Purpose:** Establish the runtime context.

**What it does:**

1. Acquire the resource
2. Set up the context
3. Return the resource (optional)

**Return value:**

- Returned value becomes the `as` variable
- Can return `self` or any other object
- If not used with `as`, return value is ignored

**Simple example:**

```python
class SimpleContext:
    def __enter__(self):
        print("Setting up...")
        return "resource value"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Cleaning up...")

with SimpleContext() as value:
    print(f"Got: {value}")
```

**Output:**

```
Setting up...
Got: resource value
Cleaning up...
```


### __exit__()

**Purpose:** Clean up the runtime context.

**Parameters:**

```python
def __exit__(self, exc_type, exc_val, exc_tb):
    # exc_type: Exception class or None
    # exc_val: Exception instance or None
    # exc_tb: Traceback object or None
```

**What it does:**

1. Release the resource
2. Clean up the context
3. Optionally suppress exceptions

**Return value:**


| Return | Effect |
| :-- | :-- |
| `False` or `None` | Exception propagates (normal) |
| `True` | Exception is suppressed |

**Example with exception handling:**

```python
class ExceptionDemo:
    def __enter__(self):
        print("Enter")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Exit: exc_type={exc_type}, exc_val={exc_val}")
        return False  # Don't suppress

try:
    with ExceptionDemo():
        print("Before exception")
        raise ValueError("Test")
except ValueError:
    print("Exception caught")
```

**Output:**

```
Enter
Before exception
Exit: exc_type=<class 'ValueError'>, exc_val=Test
Exception caught
```


### Complete Protocol Example

```python
class FileContext:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        print(f"Opening {self.filename}...")
        self.file = open(self.filename, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Closing {self.filename}...")
        if self.file:
            self.file.close()
        if exc_type:
            print(f"Exception: {exc_type.__name__}: {exc_val}")
        return False

# Usage
with FileContext('test.txt', 'w') as f:
    f.write('Hello, World!')

print("File closed:", f.closed)
```

**Output:**

```
Opening test.txt...
Closing test.txt...
File closed: True
```


***

## Common Use Cases

Context managers are used extensively in real Python code.

### Files

**Reading files:**

```python
# Reading entire file
with open('data.txt', 'r') as file:
    content = file.read()

# Reading line by line
with open('data.txt', 'r') as file:
    for line in file:
        process(line)

# Reading all lines
with open('data.txt', 'r') as file:
    lines = file.readlines()
```

**Writing files:**

```python
# Writing text
with open('output.txt', 'w') as file:
    file.write('Line 1\n')
    file.write('Line 2\n')

# Writing binary
with open('image.png', 'wb') as file:
    file.write(binary_data)
```

**Multiple files:**

```python
# Copy file
with open('source.txt', 'r') as src:
    with open('dest.txt', 'w') as dst:
        dst.write(src.read())

# Or more compactly
with open('source.txt') as src, open('dest.txt', 'w') as dst:
    dst.write(src.read())
```


### Databases

**SQLite:**

```python
import sqlite3

with sqlite3.connect('database.db') as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE age > 18")
    adults = cursor.fetchall()
```

**PostgreSQL (with psycopg2):**

```python
import psycopg2

with psycopg2.connect("dbname=test user=postgres") as conn:
    with conn.cursor() as cursor:
        cursor.execute("SELECT * FROM products")
        products = cursor.fetchall()
```

**MySQL:**

```python
import mysql.connector

with mysql.connector.connect(host='localhost', database='store') as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM orders")
    orders = cursor.fetchall()
```


### Network Connections

**HTTP requests:**

```python
import urllib.request

with urllib.request.urlopen('https://api.example.com/data') as response:
    data = response.read()
    # Connection closed automatically
```

**Socket connections:**

```python
import socket

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
    sock.connect(('localhost', 8080))
    sock.sendall(b'Hello')
    response = sock.recv(1024)
```

**FTP connections:**

```python
from ftplib import FTP

with FTP('ftp.example.com') as ftp:
    ftp.login('user', 'password')
    ftp.retrlines('GET', 'file.txt')
```


### Locks

**Thread locks:**

```python
import threading

lock = threading.Lock()

def thread_function():
    with lock:
        # Critical section - only one thread at a time
        modify_shared_state()
```

**RLocks (reentrant locks):**

```python
import threading

rlock = threading.RLock()

def recursive_function(depth):
    with rlock:
        if depth > 0:
            recursive_function(depth - 1)
```

**Semaphores:**

```python
import threading

sem = threading.Semaphore(3)  # Allow 3 concurrent accesses

def limited_access():
    with sem:
        # Only 3 threads here at once
        use_resource()
```


### Temporary Settings

**Decimal context:**

```python
from decimal import localcontext, Decimal

with localcontext() as ctx:
    ctx.prec = 10
    result = Decimal('1') / Decimal('3')
```

**Temporary directory:**

```python
import tempfile

with tempfile.TemporaryDirectory() as tmpdir:
    # Safe temporary workspace
    process_in_tmpdir(tmpdir)
```

**Temporary file:**

```python
import tempfile

with tempfile.NamedTemporaryFile(mode='w', delete=False) as tmp:
    tmp.write('Temporary content')
    tmp_name = tmp.name

# File still exists (delete=False), can use tmp_name
```

**Environment variables (with contextlib):**

```python
from contextlib import contextmanager
import os

@contextmanager
def setenv(key, value):
    original = os.environ.get(key)
    os.environ[key] = value
    try:
        yield
    finally:
        if original:
            os.environ[key] = original
        else:
            del os.environ[key]

with setenv('DEBUG', 'true'):
    # DEBUG is 'true' here
    run_debug_code()

# DEBUG restored to original
```


***

## Summary

### Key Takeaways

| Concept | Description |
| :-- | :-- |
| **Why context managers exist** | Solve resource management, prevent leaks, ensure exception safety |
| **Traditional approach** | `try/finally` is verbose, error-prone, not reusable |
| **Definition** | Object implementing `__enter__()` and `__exit__()` |
| **Purpose** | Automated setup/cleanup, exception safety, readability |
| **with syntax** | `with EXPR as VAR: BODY` |
| **Lifecycle** | Enter → Execution → Exit (3 phases) |
| **Built-ins** | `open()`, `Lock()`, `localcontext()`, `tempfile`, `sqlite3` |
| **Protocol** | `__enter__()` returns resource, `__exit__()` cleans up |
| **Use cases** | Files, databases, networks, locks, settings |

### Benefits Recap

1. **Automatic cleanup** - No manual `close()` needed
2. **Exception safety** - Cleanup happens on errors
3. **Less boilerplate** - 60-70% code reduction
4. **Better readability** - Clear, self-documenting code
5. **Reusability** - Patterns encapsulated once, used everywhere
6. **Composition** - Combine multiple resources safely

### When to Use Context Managers

✅ **Use when:**

- Managing files, databases, network connections
- Acquiring/releasing locks
- Temporary settings changes
- Any resource that needs cleanup
- Code with multiple return paths or exceptions

❌ **Don't use when:**

- No cleanup needed
- Simple one-line operations
- Already using framework-provided management

***

## Exercises

### Exercise 1: Basic File Reading

**Task:** Read a file using a context manager and print its content.

```python
# Create a test file first
with open('test.txt', 'w') as f:
    f.write('Hello, World!\n')
    f.write('This is a test.\n')

# Your task: Read and print the file content
# [Write your code here]
```

**Solution:**

```python
with open('test.txt', 'r') as f:
    content = f.read()
    print(content)
```

**Output:**

```
Hello, World!
This is a test.
```


***

### Exercise 2: File Copy

**Task:** Copy content from one file to another using context managers.

```python
# Create source file
with open('source.txt', 'w') as f:
    f.write('Line 1\nLine 2\nLine 3\n')

# Your task: Copy source.txt to destination.txt
# [Write your code here]
```

**Solution:**

```python
with open('source.txt', 'r') as src, open('destination.txt', 'w') as dst:
    dst.write(src.read())

# Verify
with open('destination.txt', 'r') as f:
    print(f.read())
```

**Output:**

```
Line 1
Line 2
Line 3
```


***

### Exercise 3: Count Lines

**Task:** Count the number of lines in a file.

```python
with open('text.txt', 'w') as f:
    f.write('Line 1\nLine 2\nLine 3\nLine 4\nLine 5\n')

# Your task: Count lines
# [Write your code here]
```

**Solution:**

```python
with open('text.txt', 'r') as f:
    line_count = sum(1 for line in f)
    print(f"Number of lines: {line_count}")
```

**Output:**

```
Number of lines: 5
```


***

### Exercise 4: Thread-Safe Counter

**Task:** Create a thread-safe counter using Lock context manager.

```python
import threading

# Your task: Create a thread-safe counter
# [Write your code here]
```

**Solution:**

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    for _ in range(1000):
        with lock:
            counter += 1

threads = [threading.Thread(target=increment) for _ in range(5)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"Final counter: {counter}")
```

**Output:**

```
Final counter: 5000
```


***

### Exercise 5: Custom Context Manager

**Task:** Create a custom context manager that prints timing information.

```python
# Your task: Create a TimeContext class
# [Write your code here]
```

**Solution:**

```python
import time

class TimeContext:
    def __enter__(self):
        self.start = time.time()
        print("Starting...")
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        end = time.time()
        print(f"Finished in {end - self.start:.4f} seconds")
        return False

with TimeContext():
    time.sleep(0.5)
    print("Doing work...")
```

**Output:**

```
Starting...
Doing work...
Finished in 0.5012 seconds
```


***

### Exercise 6: Database Query

**Task:** Query a SQLite database using context manager.

```python
import sqlite3

# Create database
with sqlite3.connect('test.db') as conn:
    conn.execute("CREATE TABLE IF NOT EXISTS products (id INTEGER, name TEXT, price REAL)")
    conn.execute("INSERT INTO products VALUES (1, 'Apple', 1.50)")
    conn.execute("INSERT INTO products VALUES (2, 'Banana', 0.75)")
    conn.commit()

# Your task: Query all products with price > 1.00
# [Write your code here]
```

**Solution:**

```python
with sqlite3.connect('test.db') as conn:
    cursor = conn.execute("SELECT name, price FROM products WHERE price > 1.00")
    for row in cursor:
        print(f"{row[0]}: $${row[1]}")
```

**Output:**

```
Apple: $$1.5
```


***

## Interview Questions

### Question 1: Basic Understanding

**Q:** What is a context manager in Python, and what problem does it solve?

**A:** A context manager is an object that implements the `__enter__()` and `__exit__()` methods. It solves the resource management problem by automatically handling setup and cleanup, ensuring exception safety, and reducing boilerplate code. Without context managers, developers must manually manage resources with `try/finally`, which is error-prone and verbose.

***

### Question 2: Syntax

**Q:** Write the syntax for a `with` statement with multiple context managers.

**A:**

```python
with EXPR1 as VAR1, EXPR2 as VAR2:
    # Code using both resources
    use(VAR1, VAR2)
```

**Example:**

```python
with open('input.txt') as inp, open('output.txt', 'w') as out:
    out.write(inp.read())
```


***

### Question 3: Lifecycle

**Q:** Describe the three phases of context manager lifecycle.

**A:**

1. **Enter phase:** `__enter__()` is called, resource is acquired, return value is bound to `as` variable
2. **Execution phase:** The `with` block body is executed (normally or with exception)
3. **Exit phase:** `__exit__()` is called with exception info (or `None`), resource is cleaned up

***

### Question 4: Exception Safety

**Q:** How do context managers ensure exception safety?

**A:** Context managers guarantee that `__exit__()` is called even when an exception occurs in the `with` block. The Python interpreter automatically calls `__exit__()` with the exception information (`exc_type`, `exc_val`, `exc_tb`) before propagating the exception. This ensures resources are always cleaned up.

***

### Question 5: Protocol Implementation

**Q:** Write a simple context manager class from scratch.

**A:**

```python
class MyContext:
    def __enter__(self):
        print("Entering context")
        return "resource"
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Exiting context")
        if exc_type:
            print(f"Exception: {exc_type.__name__}")
        return False

with MyContext() as resource:
    print(f"Got: {resource}")
```


***

### Question 6: Return Value

**Q:** What does `__exit__()` return, and what is the effect?

**A:** `__exit__()` returns a boolean:

- `False` or `None`: Exception propagates (normal behavior)
- `True`: Exception is suppressed (not propagated)

```python
class Suppress:
    def __enter__(self):
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        return True  # Suppress all exceptions

with Suppress():
    raise ValueError("This won't propagate")
print("No exception caught!")
```


***

### Question 7: Built-in Examples

**Q:** List 5 built-in context managers in Python.

**A:**

1. `open()` - File handling
2. `threading.Lock()` - Thread synchronization
3. `decimal.localcontext()` - Decimal precision
4. `tempfile.TemporaryFile()` - Temporary files
5. `sqlite3.connect()` - Database connections

***

### Question 8: Real-world Usage

**Q:** When would you use a context manager instead of try/finally?

**A:** Use context managers when:

- Code is repeated across the project (reusability)
- Readability is important (clearer intent)
- Multiple resources need composition
- Exception safety is critical
- You want to encapsulate setup/cleanup logic

Use try/finally only when context managers aren't available or for very simple, one-off cases.

***

### Question 9: Common Mistake

**Q:** What's wrong with this code?

```python
file = open('data.txt')
content = file.read()
# Missing file.close()
```

**A:** The file is never closed, causing a file descriptor leak. This should use a context manager:

```python
with open('data.txt') as file:
    content = file.read()
# File automatically closed here
```


***

### Question 10: Performance

**Q:** Are context managers slower than try/finally?

**A:** Context managers have minimal overhead compared to try/finally. The performance difference is negligible (< 1%). The benefits (readability, safety, reusability) far outweigh the tiny performance cost. In modern Python, context managers are the recommended approach.

***

**End of Part 1**

*Next: Part 2 will cover `contextlib`, `@contextmanager` decorator, and advanced patterns.*

