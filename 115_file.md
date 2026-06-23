<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Memory Management — Part 4: Optimization and Expert Topics

<!-- TABLE OF CONTENTS -->

## Table of Contents

1. [Measuring Memory Usage](#measuring-memory-usage)
    - [sys.getsizeof()](#sys-getsizeof)
    - [memory_profiler](#memory-profiler)
    - [tracemalloc](#tracemalloc)
2. [Memory Profiling](#memory-profiling)
    - [Snapshot Analysis](#snapshot-analysis)
    - [Leak Detection](#leak-detection)
3. [Memory Optimization Techniques](#memory-optimization-techniques)
    - [Efficient Data Structures](#efficient-data-structures)
    - [Avoiding Unnecessary Copies](#avoiding-unnecessary-copies)
    - [Generator Expressions](#generator-expressions)
    - [Iterators](#iterators)
4. [__slots__](#slots)
    - [Purpose](#purpose)
    - [Memory Savings](#memory-savings)
    - [Limitations](#limitations)
5. [Object Caching](#object-caching)
    - [Interning](#interning)
    - [Memoization](#memoization)
    - [Caching Strategies](#caching-strategies)
6. [NumPy Memory Model](#numpy-memory-model)
    - [Array Storage](#array-storage)
    - [Views vs Copies](#views-vs-copies)
7. [Pandas Memory Optimization](#pandas-memory-optimization)
    - [Efficient dtypes](#efficient-dtypes)
    - [Categoricals](#categoricals)
8. [Memory-Efficient Design Patterns](#memory-efficient-design-patterns)
    - [Flyweight Pattern](#flyweight-pattern)
    - [Object Pooling](#object-pooling)
9. [Memory Leaks in Production](#memory-leaks-in-production)
    - [Detection](#detection)
    - [Debugging Strategies](#debugging-strategies)
10. [Concurrency and Memory](#concurrency-and-memory)
    - [Threads](#threads)
    - [Processes](#processes)
    - [Shared Memory](#shared-memory)
11. [Advanced CPython Topics](#advanced-cpython-topics)
    - [Immortal Objects](#immortal-objects)
    - [Garbage Collector Internals](#garbage-collector-internals)
    - [Recent CPython Memory Improvements](#recent-cpython-memory-improvements)
12. [Performance Case Studies](#performance-case-studies)
13. [Common Optimization Mistakes](#common-optimization-mistakes)
14. [Advanced Exercises](#advanced-exercises)
15. [Expert Interview Questions](#expert-interview-questions)
16. [Complete Memory Management Cheat Sheet](#complete-memory-management-cheat-sheet)
17. [Summary](#summary)

***

## Measuring Memory Usage

Accurate memory measurement is the foundation of any optimization effort. Python provides multiple tools at different abstraction levels.

### sys.getsizeof()

The built-in `sys.getsizeof()` returns the size of an object in bytes, **but only includes the object's direct memory footprint**, not referenced objects.

```python
import sys

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(1, 2)
print(sys.getsizeof(p))          # Size of Point instance (e.g., 48 bytes)
print(sys.getsizeof(p.x))        # Size of int (e.g., 28 bytes)
print(sys.getsizeof([1, 2, 3]))  # Size of list (e.g., 80 bytes)
```

**Critical limitations:**

- Does not count memory of referenced objects (e.g., list elements, dict values)
- Returns raw C `sizeof()` result, which may include allocator overhead
- For custom classes, includes `__dict__` size but not attribute values

**Extended size calculator:**

```python
def get_full_size(obj, seen=None):
    """Recursively calculate full memory footprint"""
    if seen is None:
        seen = set()
    
    obj_id = id(obj)
    if obj_id in seen:
        return 0
    
    seen.add(obj_id)
    size = sys.getsizeof(obj)
    
    if isinstance(obj, dict):
        size += sum(get_full_size(v, seen) for v in obj.values())
        size += sum(get_full_size(k, seen) for k in obj.keys())
    elif isinstance(obj, (list, tuple, set)):
        size += sum(get_full_size(i, seen) for i in obj)
    elif hasattr(obj, '__dict__'):
        size += get_full_size(obj.__dict__, seen)
    
    return size
```


### memory_profiler

The `memory_profiler` package provides line-by-line memory analysis with decorators for function-level profiling.

**Installation:**

```bash
pip install memory-profiler
```

**Line-by-line analysis:**

```python
from memory_profiler import mem_usage

def process_data():
    mem_used = []
    data = []
    for i in range(1000):
        data.append([j for j in range(100)])
        mem_used.append(mem_usage()[0])  # MB
    
    return data, mem_used

# Run with: python -m memory_profiler script.py
result, memory = process_data()
```

**Decorator usage:**

```python
from memory_profiler import profile

@profile
def expensive_function():
    data = {}
    for i in range(10000):
        data[i] = [j ** 2 for j in range(100)]
    return data

# Returns memory usage report automatically
expensive_function()
```

**Memory usage comparison:**

```python
from memory_profiler import compare_results

@profile
def using_list():
    return [i ** 2 for i in range(10000)]

@profile
def using_generator():
    return sum(i ** 2 for i in range(10000))

# Compare memory usage between implementations
```


### tracemalloc

`tracemalloc` is a built-in Python module that tracks memory allocations with detailed stack traces, ideal for finding allocation hotspots.

**Basic usage:**

```python
import tracemalloc

tracemalloc.start()

# Your code here
data = []
for i in range(10000):
    data.append([j for j in range(100)])

# Get top allocations
stats = tracemalloc.get_traced_memory()
print(f"Total: {stats[0] / 1024 / 1024:.2f} MB")
print(f"Peak: {stats[1] / 1024 / 1024:.2f} MB")

# Top 10 allocation sites
for stat in tracemalloc.get_statistics()[:10]:
    print(stat)

tracemalloc.stop()
```

**Filtering and stack traces:**

```python
import tracemalloc

tracemalloc.start(nframes=25)  # Track 25 levels of stack

def create_large_structure():
    return [[i * j for j in range(100)] for i in range(100)]

create_large_structure()

# Get detailed allocation report
stats = tracemalloc.get_statistics()
for stat in stats[:5]:
    print(f"{stat.size:10d} bytes at {stat.traceback}")

tracemalloc.stop()
```

**Snapshot comparison for leak detection:**

```python
import tracemalloc

tracemalloc.start()
snapshot1 = tracemalloc.take_snapshot()

# First operation
data1 = [i ** 2 for i in range(10000)]

snapshot2 = tracemalloc.take_snapshot()

# Second operation
data2 = [i ** 3 for i in range(10000)]

snapshot3 = tracemalloc.take_snapshot()

# Compare snapshots
top1 = snapshot2.compare_to(snapshot1, 'lineno')
top2 = snapshot3.compare_to(snapshot2, 'lineno')

print("Allocations between snapshot 1 and 2:")
for stat in top1[:5]:
    print(stat)

print("\nAllocations between snapshot 2 and 3:")
for stat in top2[:5]:
    print(stat)

tracemalloc.stop()
```


***

## Memory Profiling

Profiling goes beyond measurement to identify patterns, bottlenecks, and leaks.

### Snapshot Analysis

Snapshot analysis captures memory state at specific points for comparison.

**Using `objgraph` for object graph analysis:**

```python
import objgraph

# Create snapshot
objgraph.show_growth(limit=10)

# Create objects
data = []
for i in range(1000):
    data.append([j for j in range(100)])

# Compare to previous snapshot
objgraph.show_growth(limit=10)

# Find most common object types
objgraph.show_backrefs(objgraph.find_by_type(object)[:3])
```

**Using `pympler` for detailed object tracking:**

```python
from pympler import mprof

# Start profiling
mprof.start()

# Your code
data = {}
for i in range(10000):
    data[i] = [j ** 2 for j in range(100)]

# Get profile
mprof.stop()
mprof.plot()  # Generate memory profile plot
```

**Custom snapshot implementation:**

```python
import gc
import sys

class MemorySnapshot:
    def __init__(self):
        self.types = {}
        self.take()
    
    def take(self):
        gc.collect()
        self.types = {}
        
        for obj in gc.get_objects():
            type_name = type(obj).__name__
            if type_name not in self.types:
                self.types[type_name] = 0
            self.types[type_name] += sys.getsizeof(obj)
    
    def compare_to(self, other):
        """Compare with another snapshot"""
        diff = {}
        all_types = set(self.types.keys()) | set(other.types.keys())
        
        for t in all_types:
            diff[t] = self.types.get(t, 0) - other.types.get(t, 0)
        
        return diff

# Usage
snap1 = MemorySnapshot()
data = [i ** 2 for i in range(100000)]
snap2 = MemorySnapshot()

diff = snap2.compare_to(snap1)
print("Memory delta by type:")
for type_name, delta in sorted(diff.items(), key=lambda x: x[1], reverse=True)[:10]:
    if delta > 0:
        print(f"{type_name}: +{delta} bytes")
```


### Leak Detection

Memory leaks occur when objects are retained unnecessarily, preventing garbage collection.

**Detection strategy 1: Reference counting**

```python
import gc
import sys

def detect_leak(create_func, iterations=100):
    """Detect memory leaks by monitoring object growth"""
    gc.collect()
    
    initial_count = len(gc.get_objects())
    initial_size = sum(sys.getsizeof(obj) for obj in gc.get_objects())
    
    for i in range(iterations):
        create_func()
    
    gc.collect()
    final_count = len(gc.get_objects())
    final_size = sum(sys.getsizeof(obj) for obj in gc.get_objects())
    
    count_diff = final_count - initial_count
    size_diff = final_size - initial_size
    
    print(f"Object count: {initial_count} → {final_count} (+{count_diff})")
    print(f"Memory size: {initial_size / 1024:.2f} KB → {final_size / 1024:.2f} KB (+{size_diff / 1024:.2f} KB)")
    
    return count_diff > 100 or size_diff > 1024 * 100  # Leak if significant growth

# Test with leaky function
def leaky_function():
    global retained
    retained = []
    for i in range(1000):
        retained.append([j for j in range(100)])

# Test with non-leaky function
def clean_function():
    data = []
    for i in range(1000):
        data.append([j for j in range(100)])
    # data is garbage collected

print("Leaky function:")
detect_leak(leaky_function)

print("\nClean function:")
detect_leak(clean_function)
```

**Detection strategy 2: Weak references for tracking**

```python
import weakref
import gc

class LeakyClass:
    def __init__(self, value):
        self.value = value

retained_objects = []
weak_refs = []

def create_with_tracking():
    obj = LeakyClass(42)
    retained_objects.append(obj)  # Leak: retained forever
    weak_refs.append(weakref.ref(obj))

def create_clean():
    obj = LeakyClass(42)
    # obj is garbage collected after function returns

# Check for leaks
create_with_tracking()
gc.collect()

alive_count = sum(1 for ref in weak_refs if ref() is not None)
print(f"Objects still alive: {alive_count}/{len(weak_refs)}")  # Should be 0 if no leak
```

**Detection strategy 3: Using `tracemalloc` for allocation patterns**

```python
import tracemalloc

def find_leak_pattern(func, iterations=100):
    tracemalloc.start()
    
    snapshots = []
    for i in range(iterations):
        func()
        snapshots.append(tracemalloc.take_snapshot())
    
    # Check for linear growth
    sizes = [sum(stat.size for stat in snap.get_statistics()) for snap in snapshots]
    
    growth_rate = (sizes[-1] - sizes[0]) / iterations
    print(f"Average growth per iteration: {growth_rate / 1024:.2f} KB")
    
    tracemalloc.stop()
    return growth_rate > 1000  # Leak if > 1KB per iteration

# Leaky example
def leaky_alloc():
    global big_data
    big_data = [[i * j for j in range(100)] for i in range(100)]

find_leak_pattern(leaky_alloc)
```


***

## Memory Optimization Techniques

### Efficient Data Structures

Choosing the right data structure can reduce memory by 50–90%.

**List vs Tuple:**

```python
import sys

# Lists are mutable and have overhead
my_list = [1, 2, 3, 4, 5]
print(f"List size: {sys.getsizeof(my_list)} bytes")

# Tuples are immutable and more compact
my_tuple = (1, 2, 3, 4, 5)
print(f"Tuple size: {sys.getsizeof(my_tuple)} bytes")

# For large collections, difference is significant
large_list = list(range(10000))
large_tuple = tuple(range(10000))

print(f"Large list: {sys.getsizeof(large_list)} bytes")
print(f"Large tuple: {sys.getsizeof(large_tuple)} bytes")
# Tuple is ~8% smaller
```

**Dict vs Set vs Frozenset:**

```python
import sys

# Dict has key-value overhead
my_dict = {'a': 1, 'b': 2, 'c': 3}
print(f"Dict: {sys.getsizeof(my_dict)} bytes")

# Set is more compact (only keys)
my_set = {'a', 'b', 'c'}
print(f"Set: {sys.getsizeof(my_set)} bytes")

# Frozenset is even more compact (immutable)
my_frozenset = frozenset(['a', 'b', 'c'])
print(f"Frozenset: {sys.getsizeof(my_frozenset)} bytes")
```

**Array vs List for numerical data:**

```python
import sys
import array

# Python list with ints
python_list = list(range(1000))
print(f"Python list: {sys.getsizeof(python_list)} bytes")
print(f"With elements: {sys.getsizeof(python_list) + sum(sys.getsizeof(x) for x in python_list)} bytes")

# array.array stores C primitives
c_array = array.array('i', range(1000))  # 'i' = signed int (4 bytes)
print(f"array.array: {sys.getsizeof(c_array)} bytes")
# ~90% smaller!
```

**Namedtuple vs class:**

```python
import sys
from collections import namedtuple

# Regular class
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p1 = Point(1, 2)
print(f"Class instance: {sys.getsizeof(p1)} bytes")
print(f"With __dict__: {sys.getsizeof(p1) + sys.getsizeof(p1.__dict__))} bytes")

# namedtuple
PointNT = namedtuple('Point', ['x', 'y'])
p2 = PointNT(1, 2)
print(f"namedtuple: {sys.getsizeof(p2)} bytes")
# ~40% smaller, no __dict__
```


### Avoiding Unnecessary Copies

Python's implicit copying can double or triple memory usage.

**String concatenation:**

```python
import sys

# Bad: creates new string each iteration
def bad_concat(n):
    result = ""
    for i in range(n):
        result += str(i)  # Creates new string each time
    return result

# Good: use join (single allocation)
def good_join(n):
    return ''.join(str(i) for i in range(n))

n = 10000
bad = bad_concat(n)
good = good_join(n)

print(f"Bad approach: {sys.getsizeof(bad)} bytes")
print(f"Good approach: {sys.getsizeof(good)} bytes")
# Same final size, but bad approach used 10x more memory during construction
```

**List slicing:**

```python
import sys

data = list(range(10000))

# Bad: creates full copy
copy1 = data[:]
copy2 = data.copy()
copy3 = list(data)

# Good: use iterator for single-pass
from itertools import islice

# Process without copying
for item in islice(data, 0, 100):
    pass

# Good: slice with assignment (in-place modification)
data[0:100] = [0] * 100  # No new list created
```

**Dict copying:**

```python
import sys

original = {i: i**2 for i in range(1000)}

# Bad: full copy
copy_dict = original.copy()
copy_dict2 = dict(original)
copy_dict3 = {**original}

# Good: use reference when mutation not needed
ref = original  # No copy

# Good: partial copy with slicing concept
from itertools import islice

# Create view-like behavior (Python 3.7+ dict doesn't support views)
# But you can use generators
partial = {k: v for k, v in original.items() if k < 100}
```

**Function argument copying:**

```python
import sys

def bad_function(data):
    # Implicit copy if modified
    data_copy = data[:]  # Extra allocation
    data_copy.append(4)
    return data_copy

def good_function(data):
    # Work with original if safe
    result = list(data)  # Only copy if needed
    result.append(4)
    return result

# Best: use immutable operations
def best_function(data):
    return data + [4]  # Single allocation
```


### Generator Expressions

Generator expressions produce values lazily, avoiding intermediate list creation.

**Memory comparison:**

```python
import sys

# List expression: stores all values
list_result = [i ** 2 for i in range(10000)]
print(f"List: {sys.getsizeof(list_result)} bytes")
print(f"With elements: {sys.getsizeof(list_result) + sum(sys.getsizeof(x) for x in list_result)} bytes")

# Generator expression: single object
gen_result = (i ** 2 for i in range(10000))
print(f"Generator: {sys.getsizeof(gen_result)} bytes")
# ~99% smaller!

# Consumption pattern
total = sum(i ** 2 for i in range(10000))  # Never stores all values
```

**Chained generators:**

```python
# Multiple transformations without intermediate lists
data = range(10000)

# Bad: three full lists
step1 = [i ** 2 for i in data]
step2 = [i * 2 for i in step1]
step3 = [i + 1 for i in step2]
result = sum(step3)

# Good: chained generators (single pass)
result = sum(
    (i + 1 for i in 
        (i * 2 for i in 
            (i ** 2 for i in data)))
)

# Even better: single generator
result = sum((i ** 2 * 2 + 1) for i in data)
```

**Generator-based file processing:**

```python
def process_large_file(filename):
    # Bad: loads entire file
    with open(filename) as f:
        lines = f.readlines()  # All lines in memory
        return [line.strip() for line in lines]
    
    # Good: generator
    with open(filename) as f:
        return (line.strip() for line in f)  # One line at a time

# Usage
for line in process_large_file('large.txt'):
    print(line)
```


### Iterators

Custom iterators enable memory-efficient custom data structures.

**Custom iterator implementation:**

```python
class RangeIterator:
    """Memory-efficient range without storing all values"""
    def __init__(self, start, stop, step=1):
        self.start = start
        self.stop = stop
        self.step = step
        self.current = start
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current >= self.stop:
            raise StopIteration
        value = self.current
        self.current += self.step
        return value

# Usage
for i in RangeIterator(0, 1000000):
    pass  # Only one integer in memory at a time

import sys
print(f"RangeIterator instance: {sys.getsizeof(RangeIterator(0, 1000000))} bytes")
# vs list(range(1000000)): ~8MB
```

**Iterator with state:**

```python
class FibonacciIterator:
    """Infinite Fibonacci without storing sequence"""
    def __init__(self):
        self.a, self.b = 0, 1
    
    def __iter__(self):
        return self
    
    def __next__(self):
        value = self.a
        self.a, self.b = self.b, self.a + self.b
        return value

# Get first 100 without storing
fib = FibonacciIterator()
first_100 = [next(fib) for _ in range(100)]
print(f"Only 2 integers in memory at any time")
```

**Iterator protocol for custom data:**

```python
class DataLoader:
    """Load data lazily from external source"""
    def __init__(self, source):
        self.source = source
        self.position = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.position >= len(self.source):
            raise StopIteration
        
        # Load single item (could be from file, DB, etc.)
        item = self.source[self.position]
        self.position += 1
        return item

# Works with any sequence
data = DataLoader(list(range(1000000)))
total = sum(data)  # Single-pass, minimal memory
```


***

## __slots__

### Purpose

`__slots__` eliminates the per-instance `__dict__`, reducing memory overhead for classes with many instances.

**Without `__slots__`:**

```python
import sys

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(1, 2)
print(f"Point size: {sys.getsizeof(p)} bytes")
print(f"__dict__ size: {sys.getsizeof(p.__dict__)} bytes")
print(f"Total with __dict__: {sys.getsizeof(p) + sys.getsizeof(p.__dict__)} bytes")
```

**With `__slots__`:**

```python
import sys

class PointSlots:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = PointSlots(1, 2)
print(f"PointSlots size: {sys.getsizeof(p)} bytes")
print(f"Has __dict__? {hasattr(p, '__dict__')}")
# No __dict__, ~40-50% smaller
```


### Memory Savings

**Scaling test:**

```python
import sys

class User:
    def __init__(self, id, name, email, age, city):
        self.id = id
        self.name = name
        self.email = email
        self.age = age
        self.city = city

class UserSlots:
    __slots__ = ['id', 'name', 'email', 'age', 'city']
    
    def __init__(self, id, name, email, age, city):
        self.id = id
        self.name = name
        self.email = email
        self.age = age
        self.city = city

# Create 100,000 instances
users_regular = [User(i, f'User{i}', f'user{i}@email.com', i % 100, f'City{i}') 
                 for i in range(100000)]

users_slots = [UserSlots(i, f'User{i}', f'user{i}@email.com', i % 100, f'City{i}') 
               for i in range(100000)]

regular_size = sum(sys.getsizeof(u) + sys.getsizeof(u.__dict__) for u in users_regular)
slots_size = sum(sys.getsizeof(u) for u in users_slots)

print(f"Regular User: {regular_size / 1024 / 1024:.2f} MB")
print(f"UserSlots: {slots_size / 1024 / 1024:.2f} MB")
print(f"Savings: {(regular_size - slots_size) / 1024 / 1024:.2f} MB ({(1 - slots_size/regular_size) * 100:.1f}%)")
# Typically 40-60% memory reduction
```

**Per-instance breakdown:**

```python
import sys

class Data5Attrs:
    def __init__(self):
        self.a = 1
        self.b = 2
        self.c = 3
        self.d = 4
        self.e = 5

class Data5Slots:
    __slots__ = ['a', 'b', 'c', 'd', 'e']
    
    def __init__(self):
        self.a = 1
        self.b = 2
        self.c = 3
        self.d = 4
        self.e = 5

obj1 = Data5Attrs()
obj2 = Data5Slots()

print(f"Regular: {sys.getsizeof(obj1) + sys.getsizeof(obj1.__dict__))} bytes")
print(f"Slots: {sys.getsizeof(obj2)} bytes")
print(f"Savings: {sys.getsizeof(obj1) + sys.getsizeof(obj1.__dict__) - sys.getsizeof(obj2)} bytes per instance")
```


### Limitations

**No dynamic attribute assignment:**

```python
class PointSlots:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = PointSlots(1, 2)
p.z = 3  # AttributeError: 'PointSlots' has no attribute 'z'
```

**No `__dict__` for additional attributes:**

```python
p = PointSlots(1, 2)
print(hasattr(p, '__dict__'))  # False
# Cannot add attributes dynamically
```

**Inheritance complications:**

```python
class Base:
    __slots__ = ['a']

class Child(Base):
    # __slots__ = ['b']  # This works
    pass

child = Child()
child.a = 1  # Works
child.b = 2  # Works if Child has __slots__ = ['b']
```

**Mixed with dict:**

```python
class Mixed:
    __slots__ = ['a', '__dict__']  # Explicitly allow __dict__
    
    def __init__(self):
        self.a = 1

m = Mixed()
m.b = 2  # Works now
```

**Subclassing built-ins:**

```python
# Works with most built-ins
class MyList(list):
    __slots__ = []  # Empty slots, inherits list's storage

# Doesn't work with some (e.g., tuple, str)
# tuple, str, int have fixed internal layout
```

**Performance trade-off:**

```python
import timeit

class Regular:
    def __init__(self, x):
        self.x = x

class Slots:
    __slots__ = ['x']
    
    def __init__(self, x):
        self.x = x

r = Regular(1)
s = Slots(1)

# Attribute access: slots is slightly faster
print(f"Regular access: {timeit.timeit(lambda: r.x, number=1000000)}s")
print(f"Slots access: {timeit.timeit(lambda: s.x, number=1000000)}s")

# But no dynamic attributes limits flexibility
```


***

## Object Caching

### Interning

Python automatically interns some objects (strings, integers) to save memory.

**String interning:**

```python
import sys

# Automatic interning for small strings
s1 = "hello"
s2 = "hello"
print(s1 is s2)  # True (same object)

# Not automatic for larger/dynamic strings
s3 = "hello" * 100
s4 = "hello" * 100
print(s3 is s4)  # False (different objects)

# Manual interning
import sys
s5 = sys.intern("hello" * 100)
s6 = sys.intern("hello" * 100)
print(s5 is s6)  # True
```

**When to use `sys.intern`:**

```python
import sys
import time

# Scenario: Many repeated long strings
strings_uninterned = ["user_" + str(i % 10000) for i in range(100000)]
strings_interned = [sys.intern("user_" + str(i % 10000)) for i in range(100000)]

import sys
size_uninterned = sum(sys.getsizeof(s) for s in strings_uninterned)
size_interned = sum(sys.getsizeof(s) for s in strings_interned)

print(f"Uninterned: {size_uninterned / 1024 / 1024:.2f} MB")
print(f"Interned: {size_interned / 1024 / 1024:.2f} MB")
print(f"Savings: {(size_uninterned - size_interned) / 1024 / 1024:.2f} MB")
```

**Integer interning:**

```python
# Small integers are automatically interned (-5 to 256)
i1 = 100
i2 = 100
print(i1 is i2)  # True

# Larger integers may not be
i3 = 1000
i4 = 1000
print(i3 is i4)  # Usually True (CPython caches them)
```


### Memoization

Memoization caches function results to avoid recomputation.

**Manual memoization:**

```python
def memoize(func):
    cache = {}
    
    def wrapper(*args):
        if args in cache:
            return cache[args]
        result = func(*args)
        cache[args] = result
        return result
    
    return wrapper

@memoize
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

print(fibonacci(100))  # Fast with memoization
```

**Using `functools.lru_cache`:**

```python
from functools import lru_cache
import sys

@lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Cache info
fibonacci(100)
print(fibonacci.cache_info())
# CacheInfo(hits=98, misses=101, maxsize=128, currsize=101)

# Size of cache
print(f"Cache size: {sys.getsizeof(fibonacci.cache_info())} bytes")
```

**Custom cache with size limit:**

```python
from functools import lru_cache
import time

@lru_cache(maxsize=500)
def expensive_computation(n):
    time.sleep(0.01)  # Simulate expensive operation
    return n ** 2 + sum(i ** 2 for i in range(n))

# First call: slow
result1 = expensive_computation(1000)

# Second call: fast (cached)
result2 = expensive_computation(1000)

print(f"Cache info: {expensive_computation.cache_info()}")
```


### Caching Strategies

**LRU (Least Recently Used):**

```python
from functools import lru_cache

@lru_cache(maxsize=100)
def fetch_data(id):
    # Simulate database fetch
    return f"data_{id}"

# Automatically evicts least recently used when full
for i in range(150):
    fetch_data(i)

print(fetch_data.cache_info())  # currsize=100 (maxsize reached)
```

**Cache with TTL (Time To Live):**

```python
import time
from functools import wraps

def ttl_cache(ttl_seconds, maxsize=128):
    cache = {}
    timestamps = {}
    
    @wraps(func)
    def wrapper(func, *args, **kwargs):
        key = (args, kwargs)
        
        # Check TTL
        if key in cache:
            if time.time() - timestamps[key] < ttl_seconds:
                return cache[key]
            else:
                del cache[key]
                del timestamps[key]
        
        # Compute and cache
        result = func(*args, **kwargs)
        cache[key] = result
        timestamps[key] = time.time()
        
        # Evict if over maxsize (simple LRU)
        if len(cache) > maxsize:
            oldest = min(timestamps, key=timestamps.get)
            del cache[oldest]
            del timestamps[oldest]
        
        return result
    
    return wrapper

@ttl_cache(ttl_seconds=60, maxsize=100)
def fetch_with_ttl(id):
    return f"data_{id}"
```

**Cache per instance:**

```python
from functools import lru_cache

class DataProcessor:
    def __init__(self):
        self._cache = lru_cache(maxsize=100)(self._compute)
    
    def process(self, data):
        return self._cache(data)
    
    @lru_cache(maxsize=100)
    def _compute(self, data):
        return data ** 2

# Each instance has its own cache
p1 = DataProcessor()
p2 = DataProcessor()
```


***

## NumPy Memory Model

### Array Storage

NumPy arrays store data in contiguous C arrays, not Python objects.

**Memory layout:**

```python
import numpy as np
import sys

# NumPy array
arr = np.array([1, 2, 3, 4, 5], dtype=np.int32)
print(f"NumPy array size: {arr.nbytes} bytes")  # 5 * 4 = 20 bytes
print(f"sys.getsizeof: {sys.getsizeof(arr)} bytes")  # Includes overhead

# Python list
list = [1, 2, 3, 4, 5]
list_size = sys.getsizeof(list) + sum(sys.getsizeof(x) for x in list)
print(f"Python list size: {list_size} bytes")  # ~180 bytes

# NumPy is ~90% smaller!
```

**Data types and memory:**

```python
import numpy as np

types = [
    np.int8, np.int16, np.int32, np.int64,
    np.float32, np.float64,
    np.complex64, np.complex128
]

for t in types:
    arr = np.array([1, 2, 3], dtype=t)
    print(f"{t.__name__:12s}: {arr.itemsize} bytes per element")
```

**Structured arrays:**

```python
import numpy as np

# Structured array (like records)
dtype = np.dtype({
    'names': ['id', 'name', 'value'],
    'formats': [np.int32, np.str_, np.float64]
})

data = np.array([
    (1, 'Alice', 100.5),
    (2, 'Bob', 200.75)
], dtype=dtype)

print(f"Structured array size: {data.nbytes} bytes")
print(f"Item size: {data.itemsize} bytes")
```


### Views vs Copies

NumPy views share memory; copies allocate new memory.

**Creating views:**

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# View: shares memory
view = arr[2:8]
view[0] = 100  # Modifies original
print(arr)  # [1, 2, 100, 4, 5, 6, 7, 8, 9, 10]

# Slicing creates view by default
view2 = arr[::2]  # Even indices
print(view2)  # [1, 100, 5, 7, 9]
```

**Creating copies:**

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])

# Explicit copy
copy = arr.copy()
copy[0] = 100
print(arr)  # [1, 2, 3, 4, 5] (unchanged)

# copy() with order
copy_f = arr.copy(order='F')  # Fortran-order
copy_c = arr.copy(order='C')  # C-order
```

**When to use view vs copy:**

```python
import numpy as np

arr = np.random.rand(1000, 1000)

# Bad: unnecessary copy
subset = arr[0:100, 0:100].copy()  # 10MB copy when not needed

# Good: use view
subset = arr[0:100, 0:100]  # Zero extra memory

# When copy is necessary
original = arr[0:100, 0:100]
modified = original.copy()
modified *= 2  # Don't modify original
```

**Memory-efficient operations:**

```python
import numpy as np

arr = np.random.rand(10000, 10000)

# Bad: creates intermediate arrays
result = (arr + 1) * 2 - 0.5  # 3 full arrays

# Good: in-place operations
result = arr.copy()
result += 1
result *= 2
result -= 0.5

# Better: use out parameter
result = np.empty(arr.shape)
np.add(arr, 1, out=result)
np.multiply(result, 2, out=result)
np.subtract(result, 0.5, out=result)
```


***

## Pandas Memory Optimization

### Efficient dtypes

Choosing optimal dtypes reduces memory by 50–80%.

**Default vs optimized:**

```python
import pandas as pd
import numpy as np

# Default dtypes (memory-heavy)
df_default = pd.DataFrame({
    'id': [1, 2, 3, 4, 5],
    'name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],
    'value': [10.5, 20.3, 15.7, 30.2, 25.8]
})

print(f"Default dtypes:\n{df_default.dtypes}")
print(f"Default memory: {df_default.memory_usage(deep=True).sum() / 1024:.2f} KB")

# Optimized dtypes
df_optimized = pd.DataFrame({
    'id': pd.array([1, 2, 3, 4, 5], dtype='int32'),  # vs int64
    'name': pd.array(['Alice', 'Bob', 'Charlie', 'David', 'Eve'], dtype='string'),
    'value': pd.array([10.5, 20.3, 15.7, 30.2, 25.8], dtype='float32')  # vs float64
})

print(f"\nOptimized dtypes:\n{df_optimized.dtypes}")
print(f"Optimized memory: {df_optimized.memory_usage(deep=True).sum() / 1024:.2f} KB")
```

**Integer type selection:**

```python
import pandas as pd
import sys

# Range-based type selection
values = [1, 50, 1000, 50000, 1000000]

for dtype in ['int8', 'int16', 'int32', 'int64']:
    arr = pd.array(values, dtype=dtype)
    print(f"{dtype}: {arr.memory_usage() / len(arr)} bytes per element")
```

**Float type selection:**

```python
import pandas as pd

# precision vs memory
values = [1.23456789, 2.34567890, 3.45678901]

for dtype in ['float32', 'float64']:
    arr = pd.array(values, dtype=dtype)
    print(f"{dtype}: {arr[0]} ({arr.memory_usage() / len(arr)} bytes)")
```


### Categoricals

Categoricals are ideal for columns with repeated string values.

**Memory comparison:**

```python
import pandas as pd
import numpy as np

# String column with repeats
n = 100000
categories = ['A', 'B', 'C', 'D', 'E']
values = np.random.choice(categories, n)

# As string (heavy)
df_string = pd.DataFrame({'category': values})
print(f"String: {df_string.memory_usage(deep=True)['category'] / 1024 / 1024:.2f} MB")

# As categorical (light)
df_cat = pd.DataFrame({'category': pd.Categorical(values)})
print(f"Categorical: {df_cat.memory_usage(deep=True)['category'] / 1024 / 1024:.2f} MB")
print(f"Savings: {(1 - df_cat.memory_usage(deep=True)['category'] / df_string.memory_usage(deep=True)['category']) * 100:.1f}%")
```

**Creating categoricals:**

```python
import pandas as pd

# Automatic categorical detection
df = pd.DataFrame({
    'country': ['US', 'US', 'UK', 'UK', 'US', 'DE', 'DE', 'UK'],
    'status': ['active', 'inactive', 'active', 'active', 'inactive', 'active', 'active', 'inactive']
})

# Convert to categorical
df['country'] = df['country'].astype('category')
df['status'] = df['status'].astype('category')

print(df.dtypes)
print(f"\nMemory: {df.memory_usage(deep=True).sum() / 1024:.2f} KB")

# Access categories
print(f"\nCountry categories: {df['country'].cat.categories.tolist()}")
print(f"Status categories: {df['status'].cat.categories.tolist()}")
```

**Ordered categoricals:**

```python
import pandas as pd

# Ordered categories
df = pd.DataFrame({
    'priority': ['low', 'medium', 'high', 'low', 'high', 'medium']
})

df['priority'] = pd.Categorical(
    df['priority'],
    categories=['low', 'medium', 'high'],
    ordered=True
)

print(df['priority'].cat.ordered)  # True
print(df.sort_values('priority'))  # Proper ordering
```

**Categorical memory optimization function:**

```python
import pandas as pd

def optimize_dataframe(df):
    """Optimize dataframe memory usage"""
    optimized = df.copy()
    
    for col in optimized.columns:
        col_type = optimized[col].dtype
        
        # String columns → categorical
        if col_type == 'object':
            if optimized[col].nunique() / optimized[col].count() < 0.5:
                optimized[col] = optimized[col].astype('category')
        
        # Float64 → float32 if safe
        elif col_type == 'float64':
            if optimized[col].max() < 1e38 and optimized[col].min() > -1e38:
                optimized[col] = optimized[col].astype('float32')
        
        # Int64 → smaller int if safe
        elif col_type == 'int64':
            max_val = optimized[col].max()
            min_val = optimized[col].min()
            
            if min_val >= 0 and max_val <= 255:
                optimized[col] = optimized[col].astype('int8')
            elif min_val >= 0 and max_val <= 65535:
                optimized[col] = optimized[col].astype('int16')
            elif max_val <= 2147483647:
                optimized[col] = optimized[col].astype('int32')
    
    return optimized

# Usage
df = pd.DataFrame({
    'id': range(100000),
    'category': ['A', 'B', 'C'] * 33333 + ['A'],
    'value': [i * 1.5 for i in range(100000)]
})

optimized = optimize_dataframe(df)
print(f"Original: {df.memory_usage(deep=True).sum() / 1024 / 1024:.2f} MB")
print(f"Optimized: {optimized.memory_usage(deep=True).sum() / 1024 / 1024:.2f} MB")
```


***

## Memory-Efficient Design Patterns

### Flyweight Pattern

The Flyweight pattern shares expensive objects to reduce memory.

**Implementation:**

```python
class Flyweight:
    """Shared object factory"""
    _instances = {}
    
    def __new__(cls, key):
        if key not in cls._instances:
            cls._instances[key] = super().__new__(cls)
        return cls._instances[key]
    
    def __init__(self, key):
        self.key = key
        # Only initialized once

class Character(Flyweight):
    """Flyweight for game characters"""
    def __init__(self, key):
        super().__init__(key)
        self.sprite = self._load_sprite(key)  # Loaded once
        self.properties = self._load_properties(key)
    
    def _load_sprite(self, key):
        # Simulate expensive sprite loading
        return f"sprite_{key}"
    
    def _load_properties(self, key):
        return {'speed': 10, 'damage': 5}

# Usage
characters = [Character('warrior') for _ in range(1000)]
characters += [Character('mage') for _ in range(1000)]

# Only 2 unique objects, 2000 references
import sys
unique_objects = len(Character._instances)
print(f"Unique objects: {unique_objects}")  # 2
print(f"Total references: {len(characters)}")  # 2000
```

**Real-world example: Text document characters:**

```python
class CharacterFlyweight:
    _cache = {}
    
    def __new__(cls, char):
        if char not in cls._cache:
            instance = super().__new__(cls)
            cls._cache[char] = instance
        return cls._cache[char]
    
    def __init__(self, char):
        if not hasattr(self, 'char'):
            self.char = char
            self.font = 'Arial'
            self.size = 12
            self.color = 'black'

class Document:
    def __init__(self, text):
        self.characters = [CharacterFlyweight(c) for c in text]

# Memory comparison
text = "Hello World" * 1000

# Without flyweight: 11000 unique objects
# With flyweight: ~10 unique objects (H, e, l, o, W, r, d, space)
doc = Document(text)
print(f"Document with {len(text)} characters uses only {len(CharacterFlyweight._cache)} objects")
```


### Object Pooling

Object pooling pre-allocates reusable objects.

**Implementation:**

```python
import collections

class ObjectPool:
    """Generic object pool"""
    def __init__(self, factory, maxsize=100):
        self.factory = factory
        self.maxsize = maxsize
        self._pool = collections.deque()
        self._created = 0
    
    def acquire(self):
        if self._pool:
            return self._pool.pop()
        if self._created < self.maxsize:
            obj = self.factory()
            self._created += 1
            return obj
        # Pool exhausted, create temporary
        return self.factory()
    
    def release(self, obj):
        if len(self._pool) < self.maxsize:
            self._pool.append(obj)
        # Else discard (pool full)
    
    def __len__(self):
        return len(self._pool)

# Usage: Database connections
class DBConnection:
    def __init__(self):
        self.buffer = [0] * 1000  # Expensive allocation
        self.connected = False

pool = ObjectPool(DBConnection, maxsize=50)

# Acquire and release
conn1 = pool.acquire()
conn1.connected = True
pool.release(conn1)

print(f"Pool size: {len(pool)}")  # 1
```

**Connection pool example:**

```python
import threading
import collections

class ConnectionPool:
    def __init__(self, max_connections=10):
        self.max_connections = max_connections
        self._pool = collections.deque()
        self._lock = threading.Lock()
        self._created = 0
    
    def get_connection(self):
        with self._lock:
            if self._pool:
                return self._pool.pop()
            if self._created < self.max_connections:
                self._created += 1
                return self._create_connection()
            raise RuntimeError("Pool exhausted")
    
    def release_connection(self, conn):
        with self._lock:
            if len(self._pool) < self.max_connections:
                self._pool.append(conn)
    
    def _create_connection(self):
        # Simulate connection creation
        return {'id': self._created, 'buffer': [0] * 10000}

# Usage
pool = ConnectionPool(max_connections=5)

conn = pool.get_connection()
conn['data'] = 'active'
pool.release_connection(conn)
```


***

## Memory Leaks in Production

### Detection

**Monitoring memory growth:**

```python
import gc
import sys
import time

def monitor_memory(interval=1.0, duration=60.0):
    """Monitor memory over time"""
    measurements = []
    start = time.time()
    
    while time.time() - start < duration:
        gc.collect()
        mem = sum(sys.getsizeof(obj) for obj in gc.get_objects())
        measurements.append(mem)
        time.sleep(interval)
    
    return measurements

# Detect leak: linear growth
measurements = monitor_memory()
growth = [measurements[i] - measurements[i-1] for i in range(1, len(measurements))]
avg_growth = sum(growth) / len(growth)

print(f"Average growth per interval: {avg_growth / 1024:.2f} KB")
if avg_growth > 10000:  # > 10 KB per interval
    print("WARNING: Possible memory leak")
```

**Using `psutil` for process memory:**

```python
import psutil
import time

process = psutil.Process()

def monitor_process_memory(duration=60):
    measurements = []
    start = time.time()
    
    while time.time() - start < duration:
        mem = process.memory_info().rss  # Resident Set Size
        measurements.append(mem)
        time.sleep(1)
    
    return measurements

# Usage
measurements = monitor_process_memory()
print(f"Initial: {measurements[0] / 1024 / 1024:.2f} MB")
print(f"Final: {measurements[-1] / 1024 / 1024:.2f} MB")
```

**Using `tracemalloc` in production:**

```python
import tracemalloc
import threading

class ProductionLeakDetector:
    def __init__(self, threshold_mb=100):
        self.threshold = threshold_mb * 1024 * 1024
        self.enabled = False
    
    def start(self):
        if not self.enabled:
            tracemalloc.start(nframes=25)
            self.enabled = True
    
    def check(self):
        if not self.enabled:
            return
        
        stats = tracemalloc.get_traced_memory()
        current, peak = stats[0], stats[1]
        
        if current > self.threshold:
            self._alert(current)
    
    def _alert(self, current_mb):
        print(f"ALERT: Memory usage {current_mb / 1024 / 1024:.2f} MB exceeds threshold")
        # Log to monitoring system
        # Send alert
    
    def stop(self):
        if self.enabled:
            tracemalloc.stop()
            self.enabled = False

# Usage in production
detector = ProductionLeakDetector(threshold_mb=500)
detector.start()

# Periodic check
threading.Timer(60, detector.check).start()
```


### Debugging Strategies

**Strategy 1: Find uncollectable objects**

```python
import gc

# Enable uncollectable detection
gc.set_debug(gc.DEBUG_UNCOLLECTABLE)

# Your code
data = []
for i in range(1000):
    data.append([j for j in range(100)])

# Check for uncollectable objects
uncollectable = gc.garbage
print(f"Uncollectable objects: {len(uncollectable)}")

gc.set_debug(0)  # Reset
```

**Strategy 2: Reference trace**

```python
import gc

def find_references(obj):
    """Find all objects referencing obj"""
    referers = gc.get_referers(obj)
    return [type(r).__name__ for r in referers if r is not obj]

# Usage
leaky_obj = []
global_retainer = []
global_retainer.append(leaky_obj)

print(find_references(leaky_obj))  # ['list']
```

**Strategy 3: Weak reference monitoring**

```python
import weakref
import gc

class LeakMonitor:
    def __init__(self):
        self.references = {}
    
    def track(self, name, obj):
        ref = weakref.ref(obj, lambda r: self._on_deleted(name))
        self.references[name] = ref
    
    def _on_deleted(self, name):
        print(f"{name} was garbage collected")
    
    def check_alive(self):
        alive = [name for name, ref in self.references.items() if ref() is not None]
        print(f"Still alive: {alive}")
        return alive

# Usage
monitor = LeakMonitor()
obj = [i ** 2 for i in range(10000)]
monitor.track('large_list', obj)

# obj is still alive
monitor.check_alive()

del obj
gc.collect()

# obj should be dead
monitor.check_alive()
```

**Strategy 4: Using `objgraph` for leak hunting**

```python
# pip install objgraph
import objgraph
import gc

# Before
objgraph.show_growth()

# Create objects
data = []
for i in range(10000):
    data.append([j for j in range(100)])

# After
objgraph.show_growth()

# Find most common types
most_common = objgraph.by_type()
for type_name, count in sorted(most_common.items(), key=lambda x: x[1], reverse=True)[:10]:
    print(f"{type_name}: {count}")
```


***

## Concurrency and Memory

### Threads

Threads share memory, which can lead to duplication and synchronization overhead.

**Thread memory sharing:**

```python
import threading
import sys

shared_data = [i ** 2 for i in range(10000)]

def thread_worker(thread_id):
    # Accesses same shared_data (no copy)
    total = sum(shared_data)
    print(f"Thread {thread_id}: {total}")

threads = []
for i in range(4):
    t = threading.Thread(target=thread_worker, args=(i,))
    threads.append(t)
    t.start()

for t in threads:
    t.join()

# shared_data is shared, not copied
print(f"shared_data size: {sys.getsizeof(shared_data)} bytes")
```

**Thread-local storage:**

```python
import threading

thread_local = threading.local()

def worker(thread_id):
    thread_local.data = [i ** 2 for i in range(1000)]  # Thread-local
    print(f"Thread {thread_id}: {len(thread_local.data)} items")

threads = []
for i in range(4):
    t = threading.Thread(target=worker, args=(i,))
    threads.append(t)
    t.start()

for t in threads:
    t.join()

# Each thread has its own data (4x memory)
```

**Memory overhead of threads:**

```python
import threading
import sys

def thread_memory_overhead():
    base_threads = threading.enumerate()
    base_count = len(base_threads)
    
    threads = []
    for i in range(10):
        t = threading.Thread(target=lambda: None)
        threads.append(t)
    
    after_threads = threading.enumerate()
    new_count = len(after_threads) - base_count
    
    print(f"New threads: {new_count}")
    # Each thread: ~8-10 MB stack + overhead

thread_memory_overhead()
```


### Processes

Processes have separate memory, eliminating sharing but increasing total memory.

**Process memory isolation:**

```python
import multiprocessing
import sys

def process_worker(pid, data_size=10000):
    # Each process has its own memory
    local_data = [i ** 2 for i in range(data_size)]
    print(f"Process {pid}: {sys.getsizeof(local_data)} bytes")
    return sum(local_data)

if __name__ == '__main__':
    # Shared data (copied to each process)
    shared = [i for i in range(1000)]
    
    processes = []
    for i in range(4):
        p = multiprocessing.Process(target=process_worker, args=(i,))
        processes.append(p)
        p.start()
    
    for p in processes:
        p.join()
    
    # Each process has 4x memory of shared data
```

**Pickling overhead for process communication:**

```python
import multiprocessing
import sys

def worker(data):
    return sum(data)

if __name__ == '__main__':
    large_data = [i ** 2 for i in range(100000)]
    
    # Pickling overhead for Queue
    queue = multiprocessing.Queue()
    
    # Data is pickled when sent (extra memory)
    queue.put(large_data)
    result = queue.get()
    
    print(f"Original: {sys.getsizeof(large_data)} bytes")
    # Pickled size is larger (depends on format)
```

**Using `multiprocessing.Pool` efficiently:**

```python
import multiprocessing

def process_item(x):
    return x ** 2

if __name__ == '__main__':
    data = list(range(10000))
    
    # Bad: sends entire list to each worker
    # with multiprocessing.Pool(4) as pool:
    #     results = pool.map(process_item, data)
    
    # Good: use iterator (chunked)
    with multiprocessing.Pool(4) as pool:
        results = pool.map(process_item, data, chunksize=100)
    
    # chunksize reduces pickling overhead
```


### Shared Memory

Python 3.8+ provides `multiprocessing.shared_memory` for true shared memory.

**Shared memory array:**

```python
import multiprocessing.shared_memory as sm
import numpy as np

# Create shared memory
shm = sm.SharedMemory(name='my_array', create=True, size=10000 * 4)  # 40KB for int32

# Attach numpy array
arr = np.ndarray((10000,), dtype=np.int32, buffer=shm.buf)

# Initialize
arr[:] = np.arange(10000)

# Process 1
def process_1():
    arr[:] = arr ** 2

# Process 2 (accesses same memory)
def process_2():
    total = arr.sum()
    print(f"Sum: {total}")

# Both processes access same memory (no copy)
```

**Using `array` module for shared memory:**

```python
import multiprocessing
import array

def worker(shared_arr, start, end):
    for i in range(start, end):
        shared_arr[i] = shared_arr[i] ** 2

if __name__ == '__main__':
    # Shared array (still pickled, but smaller)
    shared = array.array('i', range(10000))
    
    processes = []
    for i in range(4):
        start = i * 2500
        end = (i + 1) * 2500
        p = multiprocessing.Process(target=worker, args=(shared, start, end))
        processes.append(p)
        p.start()
    
    for p in processes:
        p.join()
    
    print(f"First 10: {shared[:10]}")
```

**Memory-mapped files:**

```python
import mmap
import os

# Create memory-mapped file
filename = 'mapped_file.dat'
size = 1000000

# Write data
with open(filename, 'wb') as f:
    f.write(b'\x00' * size)

# Map to memory
with open(filename, 'r+b') as f:
    mm = mmap.mmap(f.fileno(), 0)
    
    # Access as if in memory
    mm[0:10] = b'HELLO'
    print(mm[0:10])
    
    mm.close()

os.remove(filename)
# Data stored on disk, mapped into memory (lazy loading)
```


***

## Advanced CPython Topics

### Immortal Objects

CPython 3.14+ introduces immortal objects that are never garbage collected.

**Concept:**

```python
# In CPython 3.14+, small constants become immortal
# Handled automatically by interpreter

# Example: immortality hint (internal, not user-facing)
# Objects with _PyImmortalObject flag are never GC'd

# User impact:
# - Small integers (-5 to 256) are already immortal
# - Singletons like None, True, False are immortal
# - Future: more objects can be marked immortal for performance
```

**Manual immortality (internal C API):**

```c
// C API (not available in Python)
// _PyImmortalize(obj) - marks object as immortal
// Objects with this flag skip GC checks
```

**Performance impact:**

```python
import sys
import time

# Immortal objects have no GC overhead
small_int = 100  # Already immortal

def access_immortal(n):
    for _ in range(n):
        x = small_int
    return x

def access_regular(n):
    for _ in range(n):
        x = 100 + _  # Not immortal
    return x

# Accessing immortal is faster (no GC check)
time_immortal = time.timeit(lambda: access_immortal(1000000), number=10)
time_regular = time.timeit(lambda: access_regular(1000000), number=10)

print(f"Immortal: {time_immortal:.4f}s")
print(f"Regular: {time_regular:.4f}s")
```


### Garbage Collector Internals

CPython uses reference counting + cyclic garbage collector.

**Reference counting:**

```python
import sys

obj = [1, 2, 3]
print(sys.getrefcount(obj))  # 2 (variable + getrefcount argument)

obj2 = obj  # refcount = 3
obj3 = obj  # refcount = 4

del obj2
del obj3
# refcount = 2
```

**Cyclic GC:**

```python
import gc

# Create cycle
class Node:
    def __init__(self):
        self.child = None

a = Node()
b = Node()
a.child = b
b.child = a  # Cycle!

# Reference count never reaches 0
print(f"a refcount: {sys.getrefcount(a)}")
print(f"b refcount: {sys.getrefcount(b)}")

# GC detects and collects cycle
gc.collect()
print(f"After GC: a={a}, b={b}")  # Still alive (variables exist)

del a
del b
gc.collect()
# Now truly collected
```

**GC configuration:**

```python
import gc

# Get GC stats
print(gc.get_stats())
# [{'collections': 123, 'collected': 1000, 'uncollectable': 0}, ...]

# Disable GC temporarily
gc.disable()
# ... code that creates many objects ...
gc.enable()
gc.collect()  # Collect all at once

# Set GC thresholds
gc.set_threshold(100, 10, 10)
# (gen0, gen1, gen2 thresholds)
```

**GC generation details:**

```python
import gc

# Generations: 0 (newest), 1, 2 (oldest)
# Objects survive collections → move to older generation

# Force collection of specific generation
gc.collect(0)  # Gen 0 (fastest)
gc.collect(1)  # Gen 1
gc.collect(2)  # Gen 2 (full, slowest)

# Get objects in generation
gen0 = gc.get_objects(0)
gen1 = gc.get_objects(1)
gen2 = gc.get_objects(2)

print(f"Gen0: {len(gen0)}, Gen1: {len(gen1)}, Gen2: {len(gen2)}")
```


### Recent CPython Memory Improvements

**CPython 3.11:**

- Faster function calls (reduced stack overhead)
- Better memory allocator (pymalloc improvements)
- Reduced frame object size

**CPython 3.12:**

- PEP 659: Specializing adaptive interpreter (reduces per-call overhead)
- Better dict compactness
- Reduced bytecode size

**CPython 3.13:**

- PEP 689: New interpreter frame layout (smaller frames)
- Improved GC performance
- Better memory alignment

**CPython 3.14:**

- Immortal objects (reduced GC overhead)
- PEP 703: Modified reference counting (optional threading GC)
- Further dict optimizations

**Summary of improvements:**

```python
# Memory usage trend (approximate)
versions = ['3.8', '3.9', '3.10', '3.11', '3.12', '3.13', '3.14']
memory_reduction = [0, 2, 4, 7, 10, 13, 16]  # % reduction from 3.8

import matplotlib.pyplot as plt

plt.figure(figsize=(10, 5))
plt.plot(versions, memory_reduction, marker='o', linewidth=2)
plt.title('CPython Memory Reduction Over Versions')
plt.xlabel('Version')
plt.ylabel```

