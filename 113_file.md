<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Memory Management — Part 2: Reference Counting and Garbage Collection

## Table of Contents

1. [Reference Counting](#reference-counting)
    - [What is Reference Counting?](#what-is-reference-counting)
    - [Why CPython Uses It](#why-cpython-uses-it)
    - [Reference Counter Mechanics](#reference-counter-mechanics)
2. [Reference Count Change](#reference-count-change)
    - [Assignment](#assignment)
    - [Function Calls](#function-calls)
    - [Containers](#containers)
    - [Circular References](#circular-references)
3. [sys.getrefcount()](#sysgetrefcount)
    - [Usage](#usage)
    - [Caveats](#caveats)
4. [Object Destruction](#object-destruction)
    - [When objects are destroyed](#when-objects-are-destroyed)
    - [__del__()](#del)
5. [Circular References](#circular-references-1)
    - [Why they occur](#why-they-occur)
    - [Examples](#examples)
    - [Problems](#problems)
6. [Garbage Collection](#garbage-collection)
    - [Why GC exists](#why-gc-exists)
    - [GC architecture](#gc-architecture)
7. [gc Module](#gc-module)
    - [gc.collect()](#gccollect)
    - [gc.get_objects()](#gcget_objects)
    - [gc.get_referrers()](#gcget_referrers)
    - [gc.get_referents()](#gcget_referents)
8. [Generational Garbage Collection](#generational-garbage-collection)
    - [Generation 0](#generation-0)
    - [Generation 1](#generation-1)
    - [Generation 2](#generation-2)
9. [Tuning Garbage Collection](#tuning-garbage-collection)
10. [Memory Leaks](#memory-leaks)

- [Causes](#causes)
- [Detection](#detection)

11. [Weak References](#weak-references)

- [weakref module](#weakref-module)
- [WeakValueDictionary](#weakvaluedictionary)
- [WeakKeyDictionary](#weakkeydictionary)

12. [Practical Examples](#practical-examples)
13. [Best Practices](#best-practices)
14. [Exercises](#exercises)
15. [Interview Questions](#interview-questions)
16. [Summary](#summary)

***

## Reference Counting

### What is Reference Counting?

Reference counting is a memory management technique where each object maintains a count of how many references point to it. When the reference count drops to zero, the object is immediately deallocated. In CPython, every object has a `ob_refcnt` field in its structure that tracks this count .

```python
import sys

a = []
print(sys.getrefcount(a))  # Shows reference count (note: getrefcount adds 1 temporarily)
```


### Why CPython Uses It

CPython chooses reference counting as its primary memory management strategy because:

- **Immediate deallocation**: Objects are freed immediately when no longer needed, not at some unpredictable later time
- **Deterministic behavior**: Developers can predict when objects will be destroyed
- **Simplicity**: The algorithm is straightforward to implement and understand
- **Low overhead**: Reference count updates are simple integer operations

However, reference counting alone cannot handle circular references, which necessitates an additional garbage collector.

### Reference Counter Mechanics

Every CPython object has this internal structure:

```c
typedef struct _object {
    Py_ssize_t ob_refcnt;  // Reference count
    struct _typeobject *ob_type;  // Type pointer
} PyObject;
```

Reference count operations:

- **Increment**: When a new reference is created (`Py_INCREF()`)
- **Decrement**: When a reference is destroyed (`Py_DECREF()`)
- **Deallocation**: When count reaches 0, the object's `free()` function is called

```python
# Visualizing reference count changes
a = 42          # Reference count = 1
b = a           # Reference count = 2
c = [a, b]      # Reference count = 3 (list contains two references)
del b           # Reference count = 2
del c[0]        # Reference count = 1
del a           # Reference count = 0 → object destroyed
```


## Reference Count Change

### Assignment

Assignments create new references to the same object:

```python
x = 100          # refcount(x) = 1
y = x            # refcount(x) = 2
z = y            # refcount(x) = 3

import sys
print(sys.getrefcount(x) - 1)  # Subtract 1 because getrefcount() temporarily adds a reference
# Output: 3
```

**Important**: Python caches small integers, so `x = 1; y = 1` might reference the same object.

### Function Calls

Function calls affect reference counts in predictable ways:

```python
def demo(x):
    # x has refcount += 1 when passed to function
    return x

a = []
print(sys.getrefcount(a) - 1)  # 1

result = demo(a)
# Inside demo: refcount(a) = 2
# After demo returns: refcount(a) = 1 (result references same object)
```

**Key points**:

- Parameters increment reference count when passed
- Return values maintain the reference
- Local variables inside functions create additional references


### Containers

Containers (lists, dicts, tuples, sets) hold references to their elements:

```python
# List
lst = [1, 2, 3]
# refcount(1) += 1, refcount(2) += 1, refcount(3) += 1

# Dictionary
d = {'a': 1, 'b': 2}
# refcount(1) += 1, refcount(2) += 1
# Keys also increment reference counts for strings 'a' and 'b'

# Tuple (immutable, but still holds references)
tup = (1, 2, 3)
# Same reference count behavior as list

# Removing from container
lst.remove(1)
# refcount(1) -= 1
```

```python
import sys

obj = object()
lst = [obj]
print(sys.getrefcount(obj) - 1)  # 1 (list holds one reference)

lst.append(obj)
print(sys.getrefcount(obj) - 1)  # 2 (list holds two references to same object)
```


### Circular References

Circular references are the primary limitation of pure reference counting:

```python
class Node:
    def __init__(self, value):
        self.value = value
        self.partner = None

a = Node(1)
b = Node(2)

a.partner = b  # refcount(b) += 1
b.partner = a  # refcount(a) += 1

# Now both have refcount >= 1 even though no external references exist
del a
del b

# Objects NOT destroyed! Reference counts never reach 0
# This is a memory leak without garbage collection
```


## sys.getrefcount()

### Usage

The `sys.getrefcount()` function returns the current reference count of an object:

```python
import sys

obj = []
print(sys.getrefcount(obj))  # Returns 2, not 1!
```


### Caveats

**Critical caveat**: `getrefcount()` adds a temporary reference when called, so the returned value is always **1 higher** than the actual count:

```python
import sys

obj = object()
actual_count = sys.getrefcount(obj) - 1
print(actual_count)  # 1

# In function calls
def check_ref(obj):
    return sys.getrefcount(obj) - 1

print(check_ref(obj))  # 1 (parameter adds reference, but we subtract 1)
```

**Other caveats**:

- Some objects are cached/interned (small integers, certain strings)
- CPython internals may create temporary references
- The count includes all references, including from C extensions


## Object Destruction

### When objects are destroyed

Objects are destroyed immediately when their reference count reaches zero:

```python
def create_object():
    obj = []
    # obj will be destroyed when function returns
    return "done"

result = create_object()
# [] is destroyed here (refcount → 0)
```

**Immediate destruction examples**:

```python
# Temporary object
[1, 2, 3].append(4)  # List created and destroyed immediately

# Function return
def get_list():
    return [1, 2, 3]

get_list()  # List destroyed immediately after return
```


### __del__()

The `__del__()` method is called when an object is about to be destroyed:

```python
class Resource:
    def __init__(self, name):
        self.name = name
        print(f"{name} created")
    
    def __del__(self):
        print(f"{self.name} destroyed")

r = Resource("file1")
# Output: file1 created

del r
# Output: file1 destroyed
```

**Important warnings about `__del__()`**:

1. **May not be called**: If circular references exist and GC is disabled
2. **Exception handling**: Exceptions in `__del__()` are ignored (printed to stderr)
3. **Delayed destruction**: Objects with `__del__()` may not be immediately freed
4. **Cannot resurrect**: Resurrecting objects in `__del__()` causes unpredictable behavior
```python
class BadDel:
    def __del__(self):
        global resurrected
        resurrected = BadDel()  # Don't do this!

obj = BadDel()
del obj  # Unpredictable behavior
```


## Circular References

### Why they occur

Circular references occur when two or more objects reference each other, creating a cycle:

```python
# Common patterns:
# 1. Parent-child relationships
# 2. Partner/mate relationships
# 3. Callback registries
# 4. Cache with self-references
```


### Examples

**Example 1: Parent-child**

```python
class Node:
    def __init__(self, name):
        self.name = name
        self.parent = None
        self.children = []

parent = Node("parent")
child = Node("child")

parent.children.append(child)  # parent → child
child.parent = parent          # child → parent

# Circular reference created!
del parent
del child
# Without GC: objects never destroyed
```

**Example 2: Callback registry**

```python
class EventEmitter:
    def __init__(self):
        self.callbacks = []
    
    def subscribe(self, callback):
        self.callbacks.append(callback)  # EventEmitter holds callback

class Handler:
    def __init__(self, emitter):
        emitter.subscribe(self.on_event)  # Handler held by emitter
        self.emitter = emitter            # emitter held by Handler

emitter = EventEmitter()
handler = Handler(emitter)

# Circular: emitter → handler (via callback) → emitter
del emitter
del handler
# Memory leak without GC
```

**Example 3: Simple two-object cycle**

```python
a = []
b = []
a.append(b)
b.append(a)

# a references b, b references a
del a
del b
# Neither destroyed without GC
```


### Problems

Circular references cause:

1. **Memory leaks**: Objects never freed by reference counting alone
2. **Resource exhaustion**: File handles, database connections not released
3. **Performance degradation**: Accumulating dead objects
4. **Unexpected behavior**: Objects persist when logically "dead"
```python
import gc
import sys

# Without GC enabled
gc.disable()

a = []
b = []
a.append(b)
b.append(a)

print(sys.getrefcount(a))  # High count, never reaches 0

del a
del b

# Objects still in memory!
print(len(gc.get_objects()))  # Shows objects still present
```


## Garbage Collection

### Why GC exists

Garbage collection exists in CPython to handle what reference counting cannot:


| Issue | Reference Counting | Garbage Collection |
| :-- | :-- | :-- |
| Normal deallocation | ✓ Immediate | – |
| Circular references | ✗ Fails | ✓ Handles |
| Memory leaks | ✗ Occurs | ✓ Prevents |
| Deterministic timing | ✓ Yes | ✗ Periodic |

GC specifically targets **cyclic garbage** – groups of objects that reference each other but have no external references.

### GC architecture

CPython's garbage collector is a **cyclic garbage collector** integrated with reference counting:

```
┌─────────────────────────────────────────┐
│          CPython Memory Management      │
├─────────────────────────────────────────┤
│  Reference Counting (primary)           │
│  • Immediate deallocation               │
│  • Handles most objects                 │
│  • ob_refcnt field                      │
├─────────────────────────────────────────┤
│  Cyclic Garbage Collector (secondary)   │
│  • Handles circular references          │
│  • Generational algorithm               │
│  • Runs periodically                    │
│  • gc module interface                  │
└─────────────────────────────────────────┘
```

**Key components**:

1. **Reference counting**: Primary mechanism, runs continuously
2. **GC heap**: Tracks objects eligible for garbage collection
3. **Generational collector**: Organizes objects by age
4. **Finalizer graph**: Handles `__del__()` methods

## gc Module

The `gc` module provides an interface to CPython's garbage collector.

### gc.collect()

Manually trigger garbage collection:

```python
import gc

# Collect all generations
garbage_count = gc.collect()
print(f"Collected {garbage_count} objects")

# Collect specific generation
garbage_count = gc.collect(0)  # Only generation 0
```

**Return value**: Number of objects collected.

### gc.get_objects()

Return a list of all objects currently tracked by the GC:

```python
import gc

all_objects = gc.get_objects()
print(f"Total tracked objects: {len(all_objects)}")

# Filter by type
list_objects = [obj for obj in all_objects if isinstance(obj, list)]
print(f"List objects: {len(list_objects)}")
```

**Use case**: Memory profiling, detecting leaks.

### gc.get_referrers()

Return objects that reference the given object:

```python
import gc

obj = []
referrers = gc.get_referrers(obj)
print(f"Objects referencing obj: {len(referrers)}")

for ref in referrers:
    print(f"  - {type(ref).__name__}: {ref}")
```

**Use case**: Debugging why objects aren't being freed.

### gc.get_referents()

Return objects that the given object references:

```python
import gc

lst = [1, 2, 3]
referents = gc.get_referents(lst)
print(f"Objects referenced by lst: {referents}")
# Output: [1, 2, 3]
```

**Use case**: Understanding object relationships.

## Generational Garbage Collection

CPython uses a **generational garbage collector** to improve performance by assuming "the weak confutation hypothesis": most objects die young.

### Generation 0

- **New objects**: All new objects start in generation 0
- **Frequent collection**: Collected most often
- **Threshold**: 700 objects (default)
- **Cost**: Fastest collection

```python
import gc

# Generation 0 threshold
print(gc.get_threshold())  # (700, 10, 10)
```


### Generation 1

- **Survivors**: Objects that survive gen 0 collection move to gen 1
- **Less frequent**: Collected less often than gen 0
- **Threshold**: 10 collections of gen 0
- **Cost**: Medium


### Generation 2

- **Long-lived**: Objects surviving gen 1 move to gen 2
- **Rare collection**: Collected least often
- **Threshold**: 10 collections of gen 1
- **Cost**: Most expensive but rare

**Collection algorithm**:

```python
# Default thresholds
gc.get_threshold()  # (700, 10, 10)

# Collection triggers:
# - Gen 0: Every 700 new objects
# - Gen 1: Every 10 gen 0 collections
# - Gen 2: Every 10 gen 1 collections
```

**Visual flow**:

```
New Object → Generation 0
    ↓ (survives collection)
Generation 1
    ↓ (survives collection)
Generation 2 (long-lived)
```


## Tuning Garbage Collection

Adjust GC behavior for specific use cases:

```python
import gc

# Get current thresholds
print(gc.get_threshold())  # (700, 10, 10)

# Set new thresholds (gen0, gen1, gen2)
gc.set_threshold(1000, 20, 20)

# Disable automatic collection
gc.disable()

# Enable automatic collection
gc.enable()

# Get collection statistics
stats = gc.get_stats()
print(stats)  # [{'collections': 15, 'collected': 100, 'uncollectable': 0}, ...]
```

**Tuning strategies**:


| Scenario | Recommendation |
| :-- | :-- |
| Short-lived objects | Increase gen 0 threshold |
| Long-running process | Decrease thresholds (more frequent collection) |
| Memory-intensive | Disable GC if no circular refs |
| Real-time system | Manual collection at safe points |

```python
# Example: Optimizing for batch processing
import gc

gc.disable()  # No automatic collection

# Process large batch
for item in large_dataset:
    process(item)

# Single collective at end
collected = gc.collect()
print(f"Collected {collected} objects")
```


## Memory Leaks

### Causes

In Python, memory leaks typically occur from:

1. **Circular references** (without GC)
2. **Global caches** that grow indefinitely
3. **Unbounded lists/dicts** accumulating objects
4. **C extensions** with manual memory management
5. **Weak reference misunderstandings**
```python
# Leak 1: Global cache
global_cache = {}

def process(data):
    global_cache[data] = process_result(data)  # Never cleaned!
    return global_cache[data]

# Leak 2: Unbounded list
class EventLog:
    def __init__(self):
        self.events = []
    
    def log(self, event):
        self.events.append(event)  # Never removed!

# Leak 3: Circular reference (if GC disabled)
import gc
gc.disable()

a = []
b = []
a.append(b)
b.append(a)
# Never freed!
```


### Detection

Detect memory leaks using:

```python
import gc
import sys

# Method 1: Track object count over time
def detect_leak():
    initial_count = len(gc.get_objects())
    
    for i in range(1000):
        process_data()
    
    final_count = len(gc.get_objects())
    print(f"Leaked {final_count - initial_count} objects")

# Method 2: Find objects with referrers
def find_leaked_objects():
    all_objs = gc.get_objects()
    for obj in all_objs:
        referrers = gc.get_referrers(obj)
        if len(referrers) > 2:  # Unexpected many referrers
            print(f"Potentially leaked: {type(obj).__name__}")

# Method 3: Use tracemalloc (Python 3.4+)
import tracemalloc

tracemalloc.start()
# ... run code ...
stats = tracemalloc.take_snapshot()
top_stats = stats.statistics('lineno')[:20]
```

**External tools**:

- `memory_profiler` package
- `objgraph` for object graph visualization
- `guppy` heap analyzer


## Weak References

Weak references allow objects to be referenced without increasing their reference count.

### weakref module

```python
import weakref

class Node:
    def __init__(self, value):
        self.value = value

obj = Node(42)
weak = weakref.ref(obj)

print(weak())  # Get original object
print(obj.value)  # 42

del obj
print(weak())  # None (object destroyed)
```

**Key behaviors**:

- Weak references don't prevent object destruction
- Return `None` when object is dead
- Useful for callbacks, caches, and avoiding cycles


### WeakValueDictionary

A dictionary where values are weakly referenced:

```python
import weakref

cache = weakref.WeakValueDictionary()

cache['key1'] = large_object()
print(cache['key1'])  # Original object

# If no other references to large_object, it's destroyed
# cache['key1'] now returns None (raises KeyError on access)
```

**Use case**: Caches that don't prevent memory cleanup.

```python
import weakref

def create_cache():
    return weakref.WeakValueDictionary()

cache = create_cache()
cache['data'] = [1, 2, 3, 4, 5] * 10000

# Object may be garbage collected if no other references
del cache['data']
```


### WeakKeyDictionary

A dictionary where keys are weakly references:

```python
import weakref

class CustomKey:
    def __init__(self, name):
        self.name = name

key = CustomKey("important")
cache = weakref.WeakKeyDictionary()

cache[key] = "value"

del key  # Key destroyed
# cache[key] now inaccessible (key garbage collected)
```

**Use case**: Metadata associated with objects without preventing their destruction.

```python
import weakref

class Widget:
    def __init__(self, name):
        self.name = name

metadata = weakref.WeakKeyDictionary()

widget1 = Widget("button")
widget2 = Widget("label")

metadata[widget1] = {"color": "red"}
metadata[widget2] = {"color": "blue"}

del widget1
# metadata[widget1] automatically removed
```


## Practical Examples

### Example 1: Reference Counting Visualization

```python
import sys

def show_refcount(obj, name):
    count = sys.getrefcount(obj) - 1
    print(f"{name}: refcount = {count}")

# Demonstration
a = [1, 2, 3]
show_refcount(a, "a")  # 1

b = a
show_refcount(a, "a")  # 2
show_refcount(b, "b")  # 2

c = [a, b]
show_refcount(a, "a")  # 4 (a, b, c[0], c[1])

del b
show_refcount(a, "a")  # 3

del c
show_refcount(a, "a")  # 1

del a
# Object destroyed (refcount → 0)
```


### Example 2: Circular Reference Detection

```python
import gc

class Node:
    def __init__(self, name):
        self.name = name
        self.parent = None
        self.children = []
    
    def add_child(self, child):
        self.children.append(child)
        child.parent = self  # Creates circular reference

# Create tree
root = Node("root")
child1 = Node("child1")
child2 = Node("child2")

root.add_child(child1)
root.add_child(child2)

# Check for circular references
print(f"root children: {root.children}")
print(f"child1 parent: {child1.parent.name}")

# Without GC, these would leak
del root
del child1
del child2

# Force collection
collected = gc.collect()
print(f"Collected {collected} objects")
```


### Example 3: Memory Leak with Cache

```python
import weakref
import sys

# Leak: Unbounded cache
class BadCache:
    def __init__(self):
        self.cache = {}
    
    def get(self, key):
        if key not in self.cache:
            self.cache[key] = create_large_object()
        return self.cache[key]

# Fixed: Weak value cache
class GoodCache:
    def __init__(self):
        self.cache = weakref.WeakValueDictionary()
    
    def get(self, key):
        if key not in self.cache:
            self.cache[key] = create_large_object()
        return self.cache[key]

def create_large_object():
    return [0] * 1000000

# Test
bad = BadCache()
bad.get("key1")
print(f"Bad cache size: {len(bad.cache)}")  # Grows forever

good = GoodCache()
good.get("key1")
print(f"Good cache size: {len(good.cache)}")  # Objects can be freed
```


### Example 4: GC Statistics

```python
import gc

# Enable GC
gc.enable()

# Create objects with circular references
class A:
    def __init__(self):
        self.b = None

class B:
    def __init__(self):
        self.a = None

# Create 1000 circular pairs
for i in range(1000):
    a = A()
    b = B()
    a.b = b
    b.a = a

# Collect and show stats
collected = gc.collect()
stats = gc.get_stats()

print(f"Collected: {collected} objects")
for i, gen_stats in stats:
    print(f"Generation {i}: {gen_stats['collections']} collections, "
          f"{gen_stats['collected']} collected, "
          f"{gen_stats['uncollectable']} uncollectable")
```


## Best Practices

### Reference Counting

1. **Understand ownership**: Know who holds references to your objects
2. **Avoid unnecessary copies**: Each copy increases reference count
3. **Use `del` consciously**: Explicitly remove references when needed
4. **Be aware of caching**: Small integers and strings may be shared

### Circular References

1. **Use weak references**: For parent-child or partner relationships
2. **Break cycles explicitly**: Set references to `None` when done
3. **Enable GC**: Don't disable unless you have no circular references
4. **Document relationships**: Make circular dependencies clear in code

### Garbage Collection

1. **Don't disable GC**: Unless absolutely necessary and verified safe
2. **Manual collection**: In long-running processes at safe points
3. **Monitor memory**: Use `gc.get_objects()` for profiling
4. **Tune thresholds**: Based on your application's object lifecycle

### Memory Management

```python
# ✓ Good: Explicit cleanup
def process_file(path):
    f = open(path)
    try:
        return f.read()
    finally:
        f.close()  # Explicit cleanup

# ✓ Good: Weak reference for callbacks
import weakref

class EventEmitter:
    def __init__(self):
        self._callbacks = weakref.WeakSet()
    
    def subscribe(self, callback):
        self._callbacks.add(callback)

# ✓ Good: Clear circular references
class Node:
    def __init__(self):
        self.parent = None
        self.children = []
    
    def cleanup(self):
        self.parent = None  # Break cycle
        self.children.clear()

# ✗ Bad: Unbounded cache
global_cache = {}
def cached_compute(x):
    if x not in global_cache:
        global_cache[x] = compute(x)
    return global_cache[x]

# ✓ Good: Weak value cache
cache = weakref.WeakValueDictionary()
def cached_compute(x):
    if x not in cache:
        cache[x] = compute(x)
    return cache[x]
```


## Exercises

### Exercise 1: Reference Count Tracking

```python
import sys

def exercise1():
    a = [1, 2, 3]
    print(f"Initial: {sys.getrefcount(a) - 1}")
    
    b = a
    c = [a, b]
    print(f"After b=a, c=[a,b]: {sys.getrefcount(a) - 1}")
    
    del b
    print(f"After del b: {sys.getrefcount(a) - 1}")
    
    c[0] = None
    print(f"After c[0]=None: {sys.getrefcount(a) - 1}")
    
    del c
    del a
    # What happens here?
```

**Question**: What is the reference count at each step? When is the list destroyed?

### Exercise 2: Circular Reference Breaker

```python
class Node:
    def __init__(self, name):
        self.name = name
        self.parent = None
        self.children = []

def exercise2():
    root = Node("root")
    child1 = Node("child1")
    child2 = Node("child2")
    
    root.children.append(child1)
    child1.parent = root
    
    root.children.append(child2)
    child2.parent = root
    
    # Task: Write a method to break all circular references
    # and verify objects can be garbage collected
    
    import gc
    gc.collect()
    print(f"Objects before cleanup: {len(gc.get_objects())}")
    
    # YOUR CODE HERE: Break cycles
    
    del root
    del child1
    del child2
    
    gc.collect()
    print(f"Objects after cleanup: {len(gc.get_objects())}")
```


### Exercise 3: Memory Leak Detector

```python
import gc
import weakref

class LeakyCache:
    def __init__(self):
        self.cache = {}
    
    def get(self, key):
        if key not in self.cache:
            self.cache[key] = [0] * 100000
        return self.cache[key]

def exercise3():
    # Task: Detect the memory leak and fix it
    
    cache = LeakyCache()
    
    initial = len(gc.get_objects())
    
    for i in range(100):
        cache.get(f"key{i}")
    
    final = len(gc.get_objects())
    
    print(f"Leaked: {final - initial} objects")
    
    # Fix: Use WeakValueDictionary instead
    # Verify leak is fixed
```


### Exercise 4: GC Tuning

```python
import gc
import time

def exercise4():
    # Task: Experiment with different GC thresholds
    
    original = gc.get_threshold()
    
    # Test 1: Default thresholds
    gc.set_threshold(*original)
    start = time.time()
    for i in range(10000):
        obj = [0] * 100
    default_time = time.time() - start
    
    # Test 2: Higher gen0 threshold
    gc.set_threshold(10000, 10, 10)
    start = time.time()
    for i in range(10000):
        obj = [0] * 100
    high_gen0_time = time.time() - start
    
    print(f"Default: {default_time:.4f}s")
    print(f"High gen0: {high_gen0_time:.4f}s")
    
    # Question: Which is faster and why?
```


## Interview Questions

### Question 1: Explain Reference Counting

**Q**: How does CPython's reference counting work, and what are its limitations?

**Expected Answer**:

- Each object has `ob_refcnt` tracking number of references
- `Py_INCREF()` on new reference, `Py_DECREF()` on reference removal
- Object destroyed immediately when count reaches 0
- **Limitation**: Cannot handle circular references (requires GC)


### Question 2: Circular References

**Q**: What happens when two objects reference each other in Python? How is this handled?

**Expected Answer**:

- Reference counts never reach 0 (each holds reference to other)
- Pure reference counting fails → memory leak
- CPython's cyclic GC detects and collects these cycles
- Can also use `weakref` to break cycles


### Question 3: sys.getrefcount() Caveat

**Q**: Why does `sys.getrefcount(obj)` return 1 more than the actual reference count?

**Expected Answer**:

- `getrefcount()` passes object as parameter, creating temporary reference
- This increments count before measurement
- Solution: Subtract 1 from returned value
- `actual_count = sys.getrefcount(obj) - 1`


### Question 4: GC Generations

**Q**: Why does Python use generational garbage collection? Explain the three generations.

**Expected Answer**:

- Based on "weak confutation hypothesis": most objects die young
- **Gen 0**: New objects, collected frequently (threshold: 700)
- **Gen 1**: Survived gen 0, collected less often (threshold: 10 gen 0 collections)
- **Gen 2**: Long-lived, collected rarely (threshold: 10 gen 1 collections)
- Improves performance by focusing on likely-to-die objects


### Question 5: Weak References

**Q**: When would you use `weakref` instead of regular references? Provide examples.

**Expected Answer**:

- **Callbacks**: Don't prevent callback object from being destroyed
- **Caches**: Allow cached objects to be freed when memory needed
- **Parent-child**: Parent holds weak ref to child (or vice versa) to avoid cycles
- **Metadata**: Associate data with objects without preventing their destruction


### Question 6: __del__() Problems

**Q**: What are the dangers of using `__del__()` methods?

**Expected Answer**:

- May not be called if circular references exist (and GC disabled)
- Exceptions in `__del__()` are ignored (silent failures)
- Objects with `__del__()` may not be immediately freed
- Cannot safely resurrect objects in `__del__()`
- Better to use `with` statement or explicit cleanup methods


### Question 7: Memory Leak Detection

**Q**: How would you detect a memory leak in a Python application?

**Expected Answer**:

- Use `gc.get_objects()` to track object count over time
- Use `gc.get_referrers()` to find what's holding references
- Use `tracemalloc` for allocation tracking
- External tools: `memory_profiler`, `objgraph`, `guppy`
- Look for unbounded caches, global lists, or circular references


### Question 8: GC Tuning

**Q**: When would you tune garbage collection thresholds, and how?

**Expected Answer**:

- **Short-lived object processing**: Increase gen 0 threshold
- **Long-running services**: Decrease thresholds for more frequent collection
- **Real-time systems**: Manual collection at safe points
- Use `gc.set_threshold(gen0, gen1, gen2)`
- Monitor with `gc.get_stats()`
- Only tune after measuring performance impact


### Question 9: Reference Count in Practice

**Q**: Given this code, what is the reference count of the list at each step?

```python
import sys
a = [1, 2, 3]
b = a
c = [a, b]
del b
c[0] = 42
```

**Expected Answer**:

- `a = [1, 2, 3]`: count = 1
- `b = a`: count = 2
- `c = [a, b]`: count = 4 (a, b, c, c)
- `del b`: count = 3
- `c[0] = 42`: count = 2 (a, c)


### Question 10: Preventing Memory Leaks

**Q**: Design a cache that doesn't cause memory leaks.

**Expected Answer**:

```python
import weakref

class SafeCache:
    def __init__(self):
        self.cache = weakref.WeakValueDictionary()
    
    def get(self, key):
        if key not in self.cache:
            self.cache[key] = compute_value(key)
        return self.cache[key]
    
    def clear(self):
        self.cache.clear()
```

Key points:

- Use `WeakValueDictionary` instead of regular dict
- Values can be garbage collected when no other references exist
- Explicit `clear()` method for manual cleanup
- Document cache behavior for users


## Summary

Python's memory management combines **reference counting** (primary) with **cyclic garbage collection** (secondary):


| Aspect | Reference Counting | Garbage Collection |
| :-- | :-- | :-- |
| **Mechanism** | `ob_refcnt` field | Generational cyclic collector |
| **Deallocation** | Immediate when count=0 | Periodic, non-deterministic |
| **Handles** | Most objects | Circular references only |
| **Overhead** | Minimal (integer ops) | Higher (periodic scans) |
| **Limitations** | Fails on cycles | Non-deterministic timing |

**Key takeaways**:

1. **Reference counting** is CPython's primary mechanism, providing immediate, deterministic deallocation
2. **Circular references** break pure reference counting, requiring the cyclic GC
3. **`sys.getrefcount()`** returns count+1 due to temporary reference parameter
4. **Generational GC** optimizes performance by collecting young objects more frequently
5. **Weak references** (`weakref`) prevent circular references and enable safe caches
6. **Memory leaks** in Python typically stem from unbounded caches or disabled GC with cycles
7. **Best practices**: Use weak references for cycles, enable GC, monitor memory, and prefer explicit cleanup over `__del__()`

Understanding these mechanisms enables you to write memory-efficient Python code and debug memory-related issues effectively.

