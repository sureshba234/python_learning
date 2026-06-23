<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Memory Management — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What is Memory Management?](#what-is-memory-management)
    - [Why Memory Management Matters](#why-memory-management-matters)
    - [Memory in High-Level Languages vs Low-Level Languages](#memory-in-high-level-languages-vs-low-level-languages)
    - [Python's Memory Model Overview](#python's-memory-model-overview)
2. [Python Objects](#python-objects)
    - [Everything is an Object](#everything-is-an-object)
    - [Object Identity](#object-identity)
    - [Object Type](#object-type)
    - [Object Value](#object-value)
3. [Names and References](#names-and-references)
    - [Variables are References](#variables-are-references)
    - [Assignment Semantics](#assignment-semantics)
    - [Reference Graphs](#reference-graphs)
4. [Memory Layout Basics](#memory-layout-basics)
    - [Stack vs Heap](#stack-vs-heap)
    - [Where Python Objects Live](#where-python-objects-live)
    - [Function Call Frames](#function-call-frames)
5. [Object Lifecycle](#object-lifecycle)
    - [Creation](#creation)
    - [Usage](#usage)
    - [Reference Changes](#reference-changes)
    - [Destruction](#destruction)
6. [Mutable vs Immutable Objects](#mutable-vs-immutable-objects)
    - [Memory implications](#memory-implications)
    - [Sharing behavior](#sharing-behavior)
7. [Object Identity](#object-identity-1)
    - [id()](#id)
    - [is vs ==](#is-vs-)
8. [Interning](#interning)
    - [Integer interning](#integer-interning)
    - [String interning](#string-interning)
    - [Optimization effects](#optimization-effects)
9. [Memory Visualization Examples](#memory-visualization-examples)
10. [Common Mistakes](#common-mistakes)
11. [Best Practices](#best-practices)
12. [Exercises](#exercises)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)

***

## Introduction

### What is Memory Management?

Memory management is the process of allocating, tracking, and freeing memory during program execution. In Python, this includes:

- **Allocation**: Creating space for new objects
- **Tracking**: Keeping count of how many references point to each object
- **Freeing**: Reclaiming memory when objects are no longer needed

```python
# Memory allocation happens automatically
x = [1, 2, 3]  # A list object is allocated in memory
```


### Why Memory Management Matters

Efficient memory management is critical for:


| Aspect | Impact |
| :-- | :-- |
| **Performance** | Poor management causes slowdowns from excessive allocation/deallocation |
| **Memory leaks** | Objects not freed when unused cause memory to grow indefinitely |
| **Scalability** | Large applications need predictable memory behavior |
| **Correctness** | Accessing freed memory causes crashes or undefined behavior |

```python
# Memory leak example: objects kept alive unnecessarily
def leak():
    data = []
    while True:
        data.append([i] * 1000)  # Never freed
```


### Memory in High-Level Languages vs Low-Level Languages

| Feature | Low-Level (C, C++) | High-Level (Python) |
| :-- | :-- | :-- |
| **Control** | Manual (`malloc`/`free`) | Automatic |
| **Safety** | Prone to bugs (buffer overflow) | Safe, bounded |
| **Speed** | Faster (no overhead) | Slower (interpreter overhead) |
| **Complexity** | Developer manages everything | Runtime manages automatically |

```c
// C: Manual memory management
int *arr = malloc(10 * sizeof(int));  // Allocate
free(arr);  // Must manually free
```

```python
# Python: Automatic memory management
arr = [0] * 10  # Allocate
# No need to free - garbage collector handles it
```


### Python's Memory Model Overview

Python uses a **private heap** managed by the memory manager:

```
┌─────────────────────────────────────┐
│         Python Private Heap         │
│  ┌─────────┐ ┌─────────┐ ┌───────┐ │
│  │ Object  │ │ Object  │ │ Object│ │
│  │   1     │ │   2     │ │   3   │ │
│  └─────────┘ └─────────┘ └───────┘ │
│                                     │
│  ┌───────────────────────────────┐  │
│  │      Block Allocator          │  │
│  │  (small objects < 512 bytes)  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

Key components:

- **Object allocator**: Manages small objects (< 512 bytes) in blocks
- **Garbage collector**: Handles reference counting + cyclic garbage detection
- **Memory manager**: Allocates large objects from system heap

```python
import sys

# Check object size
x = 42
print(sys.getsizeof(x))  # 28 bytes on 64-bit Python
```


***

## Python Objects

### Everything is an Object

In Python, **all data is an object**. Even basic types like integers, strings, and functions are objects with:

- Memory location
- Type information
- Reference count
- Value

```python
# All are objects
x = 42              # int object
y = "hello"         # str object
z = [1, 2, 3]       # list object
f = len             # function object
t = True            # bool object

print(type(x))  # <class 'int'>
print(type(y))  # <class 'str'>
```


### Object Identity

Each object has a unique **identity** (its memory address):

```python
x = 42
y = 42

print(id(x))  # e.g., 140234567890
print(id(y))  # Same as x if interning occurs
```

Identity is:

- Unique during object lifetime
- Constant for the object's life
- Accessed via `id()` function


### Object Type

Every object has a **type** that determines:

- What operations are valid
- How memory is structured
- What methods are available

```python
x = 42
print(type(x))        # <class 'int'>
print(x.__class__)    # Same as type(x)

# Type is part of object's memory layout
import sys
print(sys.getsizeof(x))  # Size depends on type
```


### Object Value

The **value** is the actual data stored in the object:

```python
x = 42          # Value is 42
x = 100         # Value changes to 100 (new object created)

# For mutable objects, value can change in-place
lst = [1, 2, 3]
lst.append(4)   # Value changes, same object
print(lst)      # [1, 2, 3, 4]
```


***

## Names and References

### Variables are References

In Python, **variables are names that reference objects**, not containers:

```
┌──────────┐      ┌──────────────────┐
│   Name   │      │    Object        │
│   "x"    │─────►│  id: 140234567   │
│ (variable)│      │  type: int       │
└──────────┘      │  value: 42       │
                  │  refcount: 1     │
                  └──────────────────┘
```

```python
x = 42      # Create int object, bind name "x" to it
y = x       # y now references the SAME object

print(id(x) == id(y))  # True - same object
```


### Assignment Semantics

Assignment in Python **never copies data**:

```python
# No copying happens
a = [1, 2, 3]
b = a        # b references same list

b.append(4)
print(a)     # [1, 2, 3, 4] - a sees the change!

# To copy, explicitly request it
c = a.copy()  # or c = list(a)
c.append(5)
print(a)     # [1, 2, 3, 4] - a unchanged
```

Assignment types:


| Operation | What happens |
| :-- | :-- |
| `x = y` | `x` references same object as `y` |
| `x = 5` | Create new int object, bind `x` |
| `x += 1` | For ints: create new object; for lists: modify in-place |

### Reference Graphs

Multiple names can reference the same object, forming a **reference graph**:

```
┌─────┐       ┌──────────────────┐       ┌─────┐
│  x  │──────►│    List Object   │──────►│  y  │
└─────┘       │  id: 140234567   │       └─────┘
              │  refcount: 2     │
              └──────────────────┘
                       ▲
                       │
                  ┌─────┐
                  │  z  │
                  └─────┘
```

```python
x = [1, 2, 3]
y = x
z = x

print(sys.getrefcount(x))  # 4 (includes getrefcount's temporary reference)
```

Reference counting:

- Each object has a `refcount` field
- Incremented when new reference created
- Decreased when reference deleted
- Object destroyed when `refcount == 0`

***

## Memory Layout Basics

### Stack vs Heap

| Memory Region | Stack | Heap |
| :-- | :-- | :-- |
| **Purpose** | Function calls, local variables | Dynamic object allocation |
| **Management** | Automatic (push/pop) | Manual (by runtime) |
| **Speed** | Fast | Slower |
| **Size** | Fixed, small | Large, dynamic |
| **Lifetime** | Function scope | Object scope |

```
┌──────────────────┐
│      Stack       │  ← Function frames, local variables
├──────────────────┤
│      Heap        │  ← Python objects (int, str, list, etc.)
├──────────────────┤
│    System        │  ← OS-managed memory
└──────────────────┘
```

```python
def example():
    # Local variables on stack
    x = 42          # int object on heap, x on stack
    lst = [1, 2]    # list object on heap, lst on stack
    return x        # Return value, stack cleanup after
```


### Where Python Objects Live

**All Python objects live on the heap**:

```
Stack (function scope)          Heap (object storage)
┌──────────────┐                ┌──────────────────┐
│ Frame for f  │                │                  │
│ x ───────────┼───────────────►│ int object (42)  │
│ y ───────────┼───────────────►│ list object [...]│
└──────────────┘                └──────────────────┘
```

```python
def f():
    x = 42        # x on stack, int object on heap
    y = [1, 2]    # y on stack, list object on heap
    return x

f()               # Stack frame destroyed, but...
                  # Heap objects freed only when refcount == 0
```

Key points:

- **Names/variables**: Stored on stack (in function frames)
- **Objects**: Always on heap
- **Lifetime**: Objects persist until no references exist


### Function Call Frames

Each function call creates a **frame** on the stack:

```
┌─────────────────────────────────┐
│ Frame for f()                   │
│  x = 42 (stack slot)            │
│  y = [1, 2] (stack slot)        │
│  local_vars dict                │
└─────────────────────────────────┘
         ▼
┌─────────────────────────────────┐
│ Frame for g() (called by f)     │
│  a = 100 (stack slot)           │
│  b = "hello" (stack slot)       │
└─────────────────────────────────┘
```

```python
def g(a, b):
    return a + len(b)

def f():
    x = 42
    y = g(100, "hello")  # New frame created for g
    return x + y

result = f()
```

Frame contents:

- Local variables (stack slots)
- Function arguments
- Return value slot
- Pointer to caller's frame

***

## Object Lifecycle

### Creation

Objects are created when:

1. Literal values are evaluated
2. Expressions produce new values
3. Constructors are called
```python
# Creation via literals
x = 42              # int object created
y = "hello"         # str object created
z = [1, 2, 3]       # list object created

# Creation via constructor
lst = list()        # Empty list object created
dct = dict()        # Empty dict object created

# Creation via expression
result = 10 + 20    # New int object (30) created
```


### Usage

Objects are used through their references:

```python
x = 42
y = x + 10          # Read x, create new object (52)

lst = [1, 2, 3]
lst.append(4)       # Modify lst (same object, new value)
first = lst[0]      # Read from lst
```


### Reference Changes

References change when:

- New assignment occurs
- Function returns values
- References are deleted

```python
# New assignment
x = 42      # x → int(42)
x = 100     # x → int(100), int(42) refcount decreases

# Function return
def make_list():
    return [1, 2]  # list object created, returned

lst = make_list()  # lst now references returned list

# Delete reference
del lst           # lst removed, list refcount decreases
```

Reference count changes:

```
Before: x → obj (refcount=1)
x = y   → x → obj2, obj (refcount=0) → freed!
        → y → obj2 (refcount=2 if other refs exist)
```


### Destruction

Objects are destroyed when `refcount == 0`:

```python
x = [1, 2, 3]     # refcount = 1
y = x             # refcount = 2
del x             # refcount = 1
del y             # refcount = 0 → object destroyed!
```

Destruction process:

1. `refcount` reaches 0
2. Object's `__del__` method called (if defined)
3. Memory freed back to allocator
4. If cyclic refs exist, garbage collector handles later
```python
class Tracked:
    def __del__(self):
        print("Object destroyed!")

obj = Tracked()     # Created
del obj             # "Object destroyed!" printed
```


***

## Mutable vs Immutable Objects

### Memory implications

| Type | Examples | Memory Behavior |
| :-- | :-- | :-- |
| **Immutable** | `int`, `str`, `tuple`, `frozenset` | Value changes create NEW objects |
| **Mutable** | `list`, `dict`, `set`, `bytearray` | Value changes modify SAME object |

```python
# Immutable: new object created
x = 42          # obj1: int(42)
x = x + 1       # obj2: int(43) created, x → obj2
                # obj1 refcount decreases

# Mutable: same object modified
lst = [1, 2]    # obj1: list([1, 2])
lst.append(3)   # obj1 modified to list([1, 2, 3])
                # Same object, different value
```

Memory visualization:

```
Immutable (int):
  x = 42   →  [obj: int(42)]
  x = 43   →  [obj: int(42)]  [obj: int(43)] ← x

Mutable (list):
  lst = [1,2]  →  [obj: list([1,2])] ← lst
  lst.append(3)→  [obj: list([1,2,3])] ← lst (same object)
```


### Sharing behavior

Immutable objects can be **safely shared**:

```python
# Safe sharing: immutable
x = 42
y = x
z = x

# All reference same object (interning may occur)
print(id(x) == id(y) == id(z))  # True

# No risk: modifying one doesn't affect others
x = 100  # Creates new object, y and z unchanged
```

Mutable objects have **dangerous sharing**:

```python
# Dangerous sharing: mutable
lst1 = [1, 2, 3]
lst2 = lst1
lst3 = lst1

# All reference same object
lst2.append(4)
print(lst1)  # [1, 2, 3, 4] - lst1 sees the change!
print(lst3)  # [1, 2, 3, 4] - lst3 also affected
```

When to copy:

```python
# Copy when you need independent mutable objects
original = [1, 2, 3]
copy1 = original.copy()    # Independent list
copy2 = list(original)     # Independent list
copy3 = original[:]        # Independent list (slice)
```


***

## Object Identity

### id()

The `id()` function returns an object's unique identifier (memory address):

```python
x = 42
print(id(x))  # e.g., 140234567890 (memory address)

y = x
print(id(y))  # Same as id(x) - same object

z = 42
print(id(z))  # May be same as id(x) due to interning
```

Key properties:

- **Unique**: No two objects have same `id()` during lifetime
- **Constant**: `id()` doesn't change for object's life
- **Implementation-dependent**: Actually returns memory address in CPython

```python
# id() proves object identity
a = [1, 2]
b = [1, 2]

print(id(a))  # Different addresses
print(id(b))  # Different from a
print(a == b) # True (same value)
print(a is b) # False (different objects)
```


### is vs ==

| Operator | What it checks | Use case |
| :-- | :-- | :-- |
| `==` | Value equality | "Do these have same value?" |
| `is` | Identity equality | "Are these the same object?" |

```python
# Value equality (==)
x = [1, 2, 3]
y = [1, 2, 3]

print(x == y)  # True - same values
print(x is y)  # False - different objects

# Identity equality (is)
a = [1, 2, 3]
b = a

print(a == b)  # True - same values
print(a is b)  # True - same object!

# Common mistake: comparing to None
value = None
if value is None:    # CORRECT
    print("None")

if value == None:    # WRONG (though works)
    print("None")
```

When to use each:

```python
# Use == for value comparison
if user_age == 18:      # Check if age is 18
    print("Adult")

# Use is for identity comparison
if result is None:      # Check if result is None object
    print("No result")

if flag is True:        # Check if flag is True object
    print("True flag")

# Strings: careful with interning
s1 = "hello"
s2 = "hello"
s3 = "".join(["hel", "lo"])

print(s1 == s2)  # True - same value
print(s1 is s2)  # True - interning (same object)
print(s1 == s3)  # True - same value
print(s1 is s3)  # False - different objects (no interning)
```


***

## Interning

### Integer interning

CPython **interns small integers** (typically -5 to 256):

```python
# Small integers are interned
a = 42
b = 42

print(a is b)  # True - same object!

# Large integers are NOT interned
x = 1000000
y = 1000000

print(x is y)  # False - different objects
```

Why? Small integers are used so frequently that sharing them saves memory.

```python
import sys

# Check if same object
print(sys.getrefcount(42))  # High count (many references)
print(sys.getrefcount(1000000))  # Lower count
```


### String interning

Python **auto-interns some strings** and allows manual interning:

```python
# Auto-interned: simple strings
s1 = "hello"
s2 = "hello"

print(s1 is s2)  # True - auto-interned

# NOT auto-interned: complex strings
t1 = "".join(["hel", "lo"])
t2 = "".join(["hel", "lo"])

print(t1 is t2)  # False - different objects

# Manual interning
import sys
u1 = sys.intern("hello world")
u2 = sys.intern("hello world")

print(u1 is u2)  # True - manually interned
```

When strings are auto-interned:

- String literals in code
- Strings that look like identifiers
- Strings used as dictionary keys

```python
# Auto-interned cases
x = "variable_name"     # Looks like identifier
y = "variable_name"

print(x is y)  # True

# Dictionary keys are interned
d = {"key": 1}
key = "key"

print(key is d.keys().__iter__().__next__())  # May be True
```


### Optimization effects

Interning optimizes:

- **Memory**: Shared objects reduce total memory
- **Speed**: Identity comparison (`is`) is faster than value comparison (`==`)

```python
# Performance difference
import timeit

# Without interning (different objects)
s1 = "".join(["a"] * 100)
s2 = "".join(["a"] * 100)

# With interning (same object)
s3 = sys.intern("a" * 100)
s4 = sys.intern("a" * 100)

# Identity check is faster
time_is = timeit.timeit(lambda: s3 is s4, number=100000)
time_eq = timeit.timeit(lambda: s3 == s4, number=100000)

print(f"is: {time_is:.4f}s, ==: {time_eq:.4f}s")  # is is faster
```

When to use `sys.intern()`:

```python
# Good candidates for interning
# - Many repeated strings
# - Strings used in comparisons
# - Dictionary keys

from sys import intern

def process_data(strings):
    # Intern repeated strings
    interned = {intern(s): 0 for s in strings}
    
    for s in strings:
        interned[intern(s)] += 1
    
    return interned
```


***

## Memory Visualization Examples

### Example 1: Simple assignment

```python
x = 42
```

```
Memory state:
┌──────┐      ┌──────────────────┐
│ "x"  │─────►│ int object       │
│ (name│      │ id: 140234567    │
│ on   │      │ type: int        │
│ stack│      │ value: 42        │
└──────┘      │ refcount: 1      │
              └──────────────────┘
```


### Example 2: Multiple references

```python
a = [1, 2, 3]
b = a
c = a
```

```
Memory state:
┌────┐       ┌────────────────────┐       ┌────┐
│ "a"│───────►│ list object        │───────►│ "b"│
└────┘       │ id: 140234567      │       └────┘
             │ type: list         │
             │ value: [1,2,3]     │
             │ refcount: 3        │
             └────────────────────┘
                     ▲
                     │
                ┌────┐
                │ "c"│
                └────┘
```


### Example 3: Mutable modification

```python
lst = [1, 2]
lst.append(3)
```

```
Before:
┌──────┐      ┌──────────────────┐
│ "lst"│─────►│ list object      │
└──────┘      │ value: [1, 2]    │
              └──────────────────┘

After:
┌──────┐      ┌──────────────────┐
│ "lst"│─────►│ list object      │
└──────┘      │ value: [1, 2, 3] │
              │ (same object!)   │
              └──────────────────┘
```


### Example 4: Immutable reassignment

```python
x = 42
x = x + 1
```

```
Before:
┌────┐      ┌──────────────────┐
│ "x"│─────►│ int object       │
└────┘      │ value: 42        │
            └──────────────────┘

After:
┌────┐      ┌──────────────────┐      ┌──────────────────┐
│ "x"│─────►│ int object       │      │ int object       │
└────┘      │ value: 43        │      │ value: 42        │
            └──────────────────┘      │ (refcount: 0)    │
                                      └──────────────────┘
                                      ← Will be freed!
```


### Example 5: String interning

```python
s1 = "hello"
s2 = "hello"
```

```
Memory state (with interning):
┌──────┐       ┌──────────────────┐       ┌──────┐
│ "s1" │───────►│ str object       │───────►│ "s2" │
└──────┘       │ value: "hello"   │       └──────┘
               │ id: 140234567    │
               │ refcount: 2      │
               └──────────────────┘
```


***

## Common Mistakes

### Mistake 1: Assuming assignment copies

```python
# WRONG: Thinking this copies the list
original = [1, 2, 3]
copy = original  # This does NOT copy!

copy.append(4)
print(original)  # [1, 2, 3, 4] - original changed!

# CORRECT: Explicit copy
original = [1, 2, 3]
copy = original.copy()  # or list(original) or original[:]

copy.append(4)
print(original)  # [1, 2, 3] - original unchanged
```


### Mistake 2: Using `is` instead of `==`

```python
# WRONG: Using is for value comparison
age = 18
if age is 18:  # May work due to interning, but WRONG
    print("Adult")

# CORRECT: Use == for value comparison
if age == 18:
    print("Adult")

# Exception: is is correct for None
value = None
if value is None:  # CORRECT
    print("No value")
```


### Mistake 3: Mutable default arguments

```python
# WRONG: Mutable default argument
def add_item(item, lst=[]):  # Same list reused!
    lst.append(item)
    return lst

print(add_item(1))  # [1]
print(add_item(2))  # [1, 2] - Previous item still there!

# CORRECT: Use None and create new list
def add_item(item, lst=None):
    if lst is None:
        lst = []
    lst.append(item)
    return lst

print(add_item(1))  # [1]
print(add_item(2))  # [2] - New list each time
```


### Mistake 4: Not understanding reference sharing

```python
# WRONG: Unintended sharing
data = [[1, 2], [3, 4]]
shallow = data  # Shallow copy - same inner lists

shallow[0].append(99)
print(data)  # [[1, 2, 99], [3, 4]] - data changed!

# CORRECT: Deep copy for independent nested structures
import copy
data = [[1, 2], [3, 4]]
deep = copy.deepcopy(data)

deep[0].append(99)
print(data)  # [[1, 2], [3, 4]] - data unchanged
```


### Mistake 5: Memory leaks with global references

```python
# WRONG: Global reference preventing cleanup
cache = []

def process():
    data = [i * 1000 for i in range(10000)]
    cache.append(data)  # Never removed!
    return len(data)

# Memory grows indefinitely

# CORRECT: Limit cache size or use LRU
cache = []
MAX_SIZE = 100

def process():
    data = [i * 1000 for i in range(1000)]
    if len(cache) >= MAX_SIZE:
        cache.pop(0)
    cache.append(data)
    return len(data)
```


***

## Best Practices

### Practice 1: Use `==` for value comparison, `is` for identity

```python
# Good
if age == 18:           # Value comparison
    print("Adult")

if result is None:      # Identity comparison
    print("No result")

if flag is True:        # Identity comparison
    print("True")
```


### Practice 2: Copy mutable objects when needed

```python
# Good
original = [1, 2, 3]
independent = original.copy()  # or list(original)

# For nested structures
import copy
deep_copy = copy.deepcopy(original)
```


### Practice 3: Avoid mutable default arguments

```python
# Good
def add_item(item, lst=None):
    if lst is None:
        lst = []
    lst.append(item)
    return lst
```


### Practice 4: Use `sys.intern()` for repeated strings

```python
# Good for string-heavy code
from sys import intern

def count_words(texts):
    word_counts = {}
    for text in texts:
        for word in text.split():
            word = intern(word)  # Intern for faster comparison
            word_counts[word] = word_counts.get(word, 0) + 1
    return word_counts
```


### Practice 5: Limit global references

```python
# Good
from collections import OrderedDict

class LimitedCache:
    def __init__(self, max_size=100):
        self.cache = OrderedDict()
        self.max_size = max_size
    
    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.max_size:
            self.cache.popitem(last=False)  # Remove oldest
```


### Practice 6: Use generators for large data

```python
# Bad: Creates large list in memory
def get_numbers():
    return [i * 1000 for i in range(1000000)]

# Good: Generator yields one at a time
def get_numbers():
    for i in range(1000000):
        yield i * 1000

# Usage
for num in get_numbers():
    process(num)  # Only one number in memory at a time
```


### Practice 7: Delete unused references

```python
# Good: Explicit cleanup for large objects
def process_large_file():
    data = load_large_file()
    result = process(data)
    del data  # Free memory early
    return result
```


***

## Exercises

### Exercise 1: Reference counting

```python
import sys

x = [1, 2, 3]
print(f"Initial refcount: {sys.getrefcount(x) - 1}")  # -1 for getrefcount's temp ref

y = x
print(f"After y = x: {sys.getrefcount(x) - 1}")

z = x
print(f"After z = x: {sys.getrefcount(x) - 1}")

del y
print(f"After del y: {sys.getrefcount(x) - 1}")
```

**Question**: What are the refcount values at each step?

### Exercise 2: Identity vs equality

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)  # ?
print(a is b)  # ?
print(a == c)  # ?
print(a is c)  # ?
```

**Question**: Fill in the output. What do these results tell you?

### Exercise 3: Mutable vs immutable

```python
# Part A
x = 42
y = x
x = x + 1
print(f"x = {x}, y = {y}")  # What are the values?

# Part B
lst1 = [1, 2]
lst2 = lst1
lst1.append(3)
print(f"lst1 = {lst1}, lst2 = {lst2}")  # What are the values?
```

**Question**: Explain why Part A and Part B have different behaviors.

### Exercise 4: String interning

```python
import sys

s1 = "hello"
s2 = "hello"
s3 = sys.intern("hello")
s4 = "".join(["hel", "lo"])

print(s1 is s2)  # ?
print(s1 is s3)  # ?
print(s1 is s4)  # ?
print(s1 == s4)  # ?
```

**Question**: Predict the output and explain interning behavior.

### Exercise 5: Memory leak detection

```python
# This function has a memory leak
def leaky_function():
    data = []
    for i in range(10000):
        data.append([j * 100 for j in range(100)])
    # data is never cleaned up
    return len(data)

# Call it many times
for _ in range(100):
    leaky_function()
```

**Question**:

1. Identify the memory leak
2. Fix the function
3. Explain why your fix works

### Exercise 6: Reference graph

```python
a = [1, 2]
b = [a, a]
c = b[0]
d = b[1]

# Draw the reference graph
# What is the refcount of the list [1, 2]?
```

**Question**: Draw the reference graph and calculate refcount.

***

## Interview Questions

### Question 1: Explain Python's memory management

**Prompt**: "How does Python manage memory? What happens when you create an object?"

**Expected answer**:

- Python uses a private heap managed by memory manager
- Objects allocated on heap, names on stack
- Reference counting tracks object usage
- Garbage collector handles cyclic references
- Object destroyed when refcount reaches 0


### Question 2: `is` vs `==`

**Prompt**: "When would you use `is` instead of `==`? Give examples."

**Expected answer**:

- `is`: checks identity (same object), use for `None`, `True`, `False`
- `==`: checks value equality, use for data comparison
- Example: `if x is None:` not `if x == None:`


### Question 3: Mutable default arguments

**Prompt**: "What's wrong with this code? How do you fix it?"

```python
def add_item(item, lst=[]):
    lst.append(item)
    return lst
```

**Expected answer**:

- Same list object reused across calls
- Fix: use `lst=None` and create new list inside function


### Question 4: Reference counting

**Prompt**: "What is reference counting? How does it work in Python?"

**Expected answer**:

- Each object has refcount field
- Incremented when new reference created
- Decreased when reference deleted
- Object freed when refcount == 0
- Cyclic references handled by garbage collector


### Question 5: Interning

**Prompt**: "What is interning? When does Python intern strings?"

**Expected answer**:

- Interning: sharing identical objects to save memory
- Auto-interned: literals, identifier-like strings, dict keys
- Manual: `sys.intern()` for performance
- Small integers (-5 to 256) are also interned


### Question 6: Memory leak

**Prompt**: "How do you detect and fix memory leaks in Python?"

**Expected answer**:

- Detection: `tracemalloc`, `objgraph`, `memory_profiler`
- Common causes: global references, circular refs, unclosed resources
- Fix: delete unused refs, use `weakref`, limit cache sizes


### Question 7: Stack vs Heap

**Prompt**: "Where do Python variables live? Where do Python objects live?"

**Expected answer**:

- Variables (names): on stack (in function frames)
- Objects: always on heap
- Lifetime: stack variables die when function returns; objects die when refcount == 0


### Question 8: Mutable vs Immutable

**Prompt**: "What's the difference between mutable and immutable objects? How does this affect memory?"

**Expected answer**:

- Mutable: can change in-place (list, dict, set)
- Immutable: changes create new objects (int, str, tuple)
- Memory: mutable shares dangerously; immutable shares safely
- Example: `lst1 = lst2` shares list; `x = y` may share int (interning)

***

## Summary

Python memory management is **automatic** but understanding it is crucial for writing efficient, correct code:


| Concept | Key Point |
| :-- | :-- |
| **Objects** | All data is an object on the heap with identity, type, and value |
| **References** | Variables are names referencing objects; assignment doesn't copy |
| **Memory layout** | Names on stack, objects on heap |
| **Lifecycle** | Create → Use → Reference changes → Destroy (refcount=0) |
| **Mutable vs Immutable** | Mutable: modify in-place; Immutable: create new object |
| **Identity** | `id()` returns memory address; `is` checks identity, `==` checks value |
| **Interning** | Small ints and some strings are shared for memory/speed optimization |

**Best practices**:

- Use `==` for values, `is` for `None`/`True`/`False`
- Copy mutable objects when independence needed
- Avoid mutable default arguments
- Use generators for large data
- Delete unused references explicitly

Mastering these fundamentals prepares you for Part 2: **Garbage Collection, Memory Optimization, and Advanced Techniques**.

