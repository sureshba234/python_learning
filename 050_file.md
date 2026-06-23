<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Constructors — Part 3: Object Creation Internals

## Table of Contents

1. [Object Creation Lifecycle](#object-creation-lifecycle)
2. [__new__()](#__new__)
3. [__new__ vs __init__](#__new__-vs__init__)
4. [Immutable Types](#immutable-types)
5. [Singleton Pattern](#singleton-pattern)
6. [Metaclasses and Object Creation](#metaclasses-and-object-creation)
7. [Object Lifecycle](#object-lifecycle)
8. [CPython Internals](#cpython-internals)
9. [Debugging Object Creation](#debugging-object-creation)
10. [Performance Considerations](#performance-considerations)
11. [Real-World Examples](#real-world-examples)
12. [Advanced Exercises](#advanced-exercises)
13. [Expert Interview Questions](#expert-interview-questions)
14. [Complete Constructor Cheat Sheet](#complete-constructor-cheat-sheet)
15. [Summary](#summary)

***

## Object Creation Lifecycle

When you write `obj = MyClass()`, Python executes a multi-step process that most developers never see. Understanding this lifecycle is critical for mastering object creation.

### Class Call Process

The instantiation process follows this sequence:

1. **Metaclass lookup**: Python finds the class's metaclass (typically `type`)
2. **`__call__` invocation**: The metaclass's `__call__` method is invoked[^1_1][^1_2]
3. **`__new__` execution**: `MyClass.__new__(MyClass, *args, **kwargs)` creates the instance[^1_3][^1_4]
4. **`__init__` execution**: If `__new__` returns an instance of `MyClass`, `__init__` is called[^1_5][^1_3]
5. **Return**: The initialized object is returned to the caller[^1_4]
```python
class MyClass:
    def __new__(cls, *args, **kwargs):
        print(f"__new__ called with cls={cls}")
        instance = super().__new__(cls)
        return instance
    
    def __init__(self, value):
        print(f"__init__ called with value={value}")
        self.value = value

# Instantiation
obj = MyClass(10)
# Output:
# __new__ called with cls=<class '__main__.MyClass'>
# __init__ called with value=10
```


### Memory Allocation

Memory allocation happens during `__new__`:

- Python calculates required memory using `tp_basicsize` (base size) + `tp_itemsize` × n (for variable-sized types)[^1_6]
- Memory is allocated via `PyObject_MALLOC` (Python's internal memory manager)[^1_6]
- Object headers are initialized: reference count = 1, type pointer set[^1_6]


### Initialization

After memory allocation, `__init__` sets up the object's state:

- Instance attributes are assigned
- Validation logic runs
- `__init__` **always returns `None`** implicitly[^1_4]

***

## __new__()

### Purpose

`__new__` is the **first method called** in object creation. Its job is to **actually create and return a new instance** of the class.[^1_7][^1_4]

Key characteristics:

- It's a **class method** (even without `@classmethod` decorator)[^1_4]
- Receives `cls` as the first argument[^1_4]
- Must return the newly created instance[^1_3][^1_7]


### Syntax

```python
class MyClass:
    def __new__(cls, *args, **kwargs):
        # cls is the class being instantiated
        instance = super().__new__(cls)
        # Can modify instance before returning
        return instance
```


### Return Values

`__new__` must return an instance:


| Return Value | Result |
| :-- | :-- |
| Instance of `cls` | `__init__` is called automatically [^1_4] |
| Different type | `__init__` is **not** called [^1_4] |
| Not an instance | Object creation fails [^1_3] |

```python
class Number:
    def __new__(cls, value):
        instance = super().__new__(cls)
        instance.value = value
        return instance  # Must return instance
    
    def __init__(self, value):
        print("__init__ called")  # Only called if __new__ returns instance
```


***

## __new__ vs __init__

### Differences

| Aspect | `__new__` | `__init__` |
| :-- | :-- | :-- |
| **Purpose** | Creates a new instance [^1_3] | Initializes after creation [^1_3] |
| **When Called** | First, before `__init__` [^1_3][^1_5] | After `__new__` returns instance [^1_3][^1_4] |
| **Return Value** | Must return the instance [^1_3] | Returns `None` implicitly [^1_4] |
| **First Argument** | `cls` (class) [^1_4] | `self` (instance) [^1_4] |
| **Common Usage** | Rarely overridden; immutable objects, singletons [^1_3] | Frequently overridden for initialization [^1_3] |
| **Can Skip `__init__`** | Yes, if doesn't return instance [^1_4] | N/A |

### Responsibilities

**`__new__` responsibilities**:

- Allocate memory for the object[^1_3]
- Create and return the instance[^1_7]
- Control instance creation (singleton, caching, type switching)[^1_4]

**`__init__` responsibilities**:

- Set initial attribute values[^1_3]
- Run validation logic[^1_3]
- Configure object state[^1_4]

```python
class Demo:
    def __new__(cls, value):
        print("1. __new__: Creating instance")
        instance = super().__new__(cls)
        return instance
    
    def __init__(self, value):
        print("2. __init__: Initializing instance")
        self.value = value

obj = Demo(10)
# Output:
# 1. __new__: Creating instance
# 2. __init__: Initializing instance
```


***

## Immutable Types

### Why __new__ is Important

For immutable types (`int`, `str`, `tuple`, `frozenset`), `__new__` is **essential** because:

1. **Value must be set during creation**: Once the object exists, its value cannot change[^1_8]
2. **`__init__` runs after allocation**: By then, the internal state is already fixed[^1_8]
3. **Memory layout is fixed**: Immutable objects often have compact, optimized representations[^1_8]
```python
# Built-in immutable example
class MyInt(int):
    def __new__(cls, value):
        # Must call int.__new__ to create the actual int object
        instance = super().__new__(value)
        return instance
    
    def __init__(self, value):
        # __init__ can't modify the int value
        print(f"Initialized with {value}")
```


### Custom Immutable Classes

Create truly immutable classes using `__new__`:

```python
class ImmutablePoint:
    def __new__(cls, x, y):
        # Create instance
        instance = super().__new__(cls)
        # Set attributes during creation (before __init__)
        instance._x = x
        instance._y = y
        return instance
    
    def __init__(self, x, y):
        # __init__ can't modify _x or _y
        pass
    
    @property
    def x(self):
        return self._x
    
    @property
    def y(self):
        return self._y
    
    def __repr__(self):
        return f"ImmutablePoint({self.x}, {self.y})"

point = ImmutablePoint(10, 20)
print(point)  # ImmutablePoint(10, 20)
# point.x = 30  # This would fail if we added __setattr__
```

**Modern approach using `dataclass(frozen=True)`**:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class DatabaseConfig:
    host: str
    port: int
    name: str
    max_connections: int = 10

config = DatabaseConfig(host="localhost", port=5432, name="myapp")
# config.port = 3306  # Raises FrozenInstanceError [web:26]
```


***

## Singleton Pattern

### Using __new__

The Singleton pattern ensures only one instance exists:

```python
class Singleton:
    _instance = None
    
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance  # Always return the same instance
    
    def __init__(self, value):
        # __init__ runs every time, but instance is reused
        self.value = value

# Usage
s1 = Singleton(10)
s2 = Singleton(20)
print(s1.value)  # 20 (__init__ ran again)
print(s2.value)  # 20
print(s1 is s2)  # True (same instance)
```


### Advantages and Drawbacks

| Advantages | Drawbacks |
| :-- | :-- |
| Guaranteed single instance [^1_9] | Hard to test (global state) [^1_9] |
| Lazy initialization | Conflicts with inheritance [^1_9] |
| Centralized access point | Can hide dependencies [^1_9] |
| Memory efficient for shared resources | Debugging complexity [^1_9] |

**Better Singleton (prevents `__init__` re-run)**:

```python
class Singleton:
    _instance = None
    _initialized = False
    
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    
    def __init__(self, value):
        if not self._initialized:
            self.value = value
            self._initialized = True

s1 = Singleton(10)
s2 = Singleton(20)
print(s1.value)  # 10 (__init__ didn't rerun)
```


***

## Metaclasses and Object Creation

### type.__call__()

When you instantiate a class, Python doesn't call `__new__` directly. Instead:

1. `MyClass()` calls `type.__call__(MyClass, *args, **kwargs)`[^1_2][^1_1]
2. `type.__call__` internally calls:
    - `MyClass.__new__(MyClass, *args, **kwargs)`[^1_1]
    - `MyClass.__init__(instance, *args, **kwargs)` (if `__new__` returned instance)[^1_1]
```python
class MyMeta(type):
    def __call__(cls, *args, **kwargs):
        print(f"MyMeta.__call__ called for {cls}")
        instance = super().__call__(*args, **kwargs)
        return instance

class MyClass(metaclass=MyMeta):
    def __new__(cls, value):
        print(f"MyClass.__new__ called with {value}")
        return super().__new__(cls)
    
    def __init__(self, value):
        print(f"MyClass.__init__ called with {value}")
        self.value = value

obj = MyClass(10)
# Output:
# MyMeta.__call__ called for <class '__main__.MyClass'>
# MyClass.__new__ called with 10
# MyClass.__init__ called with 10
```


### Class Instantiation Process

Full instantiation flow:

```
MyClass()
  ↓
type.__call__(MyClass, *args)
  ↓
MyClass.__new__(MyClass, *args) → returns instance
  ↓
MyClass.__init__(instance, *args)  (only if __new__ returned instance)
  ↓
return instance
```


***

## Object Lifecycle

### Four Stages

| Stage | Description | Key Methods |
| :-- | :-- | :-- |
| **Creation** | Object memory allocated | `__new__` [^1_3][^1_4] |
| **Initialization** | Object state configured | `__init__` [^1_3] |
| **Usage** | Object operates normally | `__getattribute__`, `__call__`, etc. |
| **Destruction** | Object removed from memory | `__del__`, `__finalize__` [^1_10][^1_11] |

### Creation

```python
class Lifecycles:
    def __new__(cls):
        print("1. Creation: __new__")
        return super().__new__(cls)
    
    def __init__(self):
        print("2. Initialization: __init__")

obj = Lifecycles()
```


### Initialization

Attributes are set, validation runs:

```python
class Validated:
    def __init__(self, value):
        if value < 0:
            raise ValueError("Must be positive")
        self.value = value
```


### Usage

Normal object operations occur.

### Destruction

```python
class WithDestructor:
    def __del__(self):
        print("Object being destroyed")

obj = WithDestructor()
del obj  # Triggers __del__
```

**Important**: `__del__` is a **finalizer**, not a guaranteed destructor. It's called when reference count reaches zero or during garbage collection.[^1_11][^1_12]

***

## CPython Internals

### Internal Object Allocation

CPython uses low-level C functions for object creation:

```c
// From CPython source: objimpl.h
PyObject* _PyObject_New(PyTypeObject* type) {
    // 1. Calculate memory size: tp_basicsize + tp_itemsize * n
    Py_ssize_t size = type->tp_basicsize;
    
    // 2. Allocate via PyObject_MALLOC
    PyObject* op = PyObject_MALLOC(size);
    
    // 3. Initialize headers
    op->ob_refcnt = 1;  // Reference count
    op->ob_type = type;  // Type pointer
    
    return op;
}
```


### Memory Creation Workflow

```
1. Class instantiation MyClass()
   ↓
2. type.__call__(MyClass) invoked
   ↓
3. MyClass.__new__(MyClass) called
   ↓
4. super().__new__(cls) → PyObject_New(type)
   ↓
5. Memory allocated (PyObject_MALLOC)
   ↓
6. Object headers initialized (refcnt=1, type set)
   ↓
7. Instance returned to __new__
   ↓
8. __init__(instance) called
   ↓
9. Object ready for use
```

**Garbage collection integration**:

- GC-tracked objects use `_PyObject_GC_New` instead[^1_13]
- Objects linked to double-linked list in `gc.generation0`[^1_13]
- Cycle detection runs when generations fill[^1_10]

***

## Debugging Object Creation

### Tracing with `__new__` and `__init__`

```python
class Tracer:
    def __new__(cls, *args, **kwargs):
        print(f"TRACE: __new__ called with args={args}")
        import traceback
        traceback.print_stack()
        return super().__new__(cls)
    
    def __init__(self, *args, **kwargs):
        print(f"TRACE: __init__ called with args={args}")

obj = Tracer(10, 20)
```


### Using `sys.settrace`

```python
import sys

def trace_function(frame, event, arg):
    if event == 'call':
        code = frame.code
        if code.co_name in ('__new__', '__init__'):
            print(f"{event}: {code.co_name} in {code.co_filename}")
    return trace_function

sys.settrace(trace_function)

class DebugMe:
    def __new__(cls):
        return super().__new__(cls)
    
    def __init__(self):
        self.value = 10

obj = DebugMe()
sys.settrace(None)  # Stop tracing
```


### Interactive Debugging

```python
import pdb

class Debuggable:
    def __new__(cls):
        pdb.set_trace()  # Interactive debugger
        return super().__new__(cls)
```


***

## Performance Considerations

### Benchmarking Constructor Performance

```python
import timeit

class FastConstructor:
    def __init__(self, value):
        self.value = value

class SlowConstructor:
    def __new__(cls, value):
        instance = super().__new__(cls)
        # Extra work in __new__
        for i in range(1000):
            pass
        return instance
    
    def __init__(self, value):
        self.value = value

# Benchmark
fast_time = timeit.timeit(lambda: FastConstructor(10), number=10000)
slow_time = timeit.timeit(lambda: SlowConstructor(10), number=10000)

print(f"Fast: {fast_time:.4f}s, Slow: {slow_time:.4f}s")
```


### Best Practices

| Optimization | Impact |
| :-- | :-- |
| Minimize work in `__new__` | High (called every instantiation) |
| Use `__slots__` for attribute storage | Medium (reduces memory) |
| Avoid unnecessary `super().__new__` calls | Low (required for most classes) |
| Batch attribute initialization | Medium (reduces interpreter overhead) |
| Use `time.perf_counter()` for benchmarks | Critical (accurate timing) [^1_14] |

**Memory optimization with `__slots__`**:

```python
class Optimized:
    __slots__ = ['value', 'name']
    
    def __init__(self, value, name):
        self.value = value
        self.name = name
```


***

## Real-World Examples

### 1. Django's `Metric` (Immutable Configuration)

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class ModelConfig:
    name: str
    version: str
    features: list
    
    def __post_init__(self):
        if not self.name:
            raise ValueError("name required")
```


### 2. SQLAlchemy Connection Pool (Singleton)

```python
class ConnectionPool:
    _instance = None
    
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.connections = []
        return cls._instance
```


### 3. Custom Immutable String

```python
class ImmutableStr(str):
    def __new__(cls, value):
        instance = super().__new__(cls, value)
        return instance
    
    def __init__(self, value):
        pass  # Can't modify str after creation
```


### 4. Factory Pattern with `__new__`

```python
class Shape:
    def __new__(cls, type, *args):
        if cls is Shape:
            # Return specific shape type
            if type == 'circle':
                cls = Circle
            elif type == 'rect':
                cls = Rectangle
        return super().__new__(cls)
    
    def __init__(self, *args):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

class Rect(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

circle = Shape('circle', 10)  # Returns Circle instance
```


***

## Advanced Exercises

### Exercise 1: Caching Constructor

Implement a constructor that caches instances by their first argument:

```python
class Cached:
    _cache = {}
    
    def __new__(cls, key, value):
        if key not in cls._cache:
            instance = super().__new__(cls)
            cls._cache[key] = instance
        else:
            instance = cls._cache[key]
        return instance
    
    def __init__(self, key, value):
        self.value = value

# Test
a = Cached(1, "first")
b = Cached(1, "second")
c = Cached(2, "third")
print(a is b)  # True
print(a is c)  # False
print(a.value)  # "second" (__init__ ran again)
```


### Exercise 2: Type-Switching `__new__`

```python
class Number:
    def __new__(cls, value):
        if isinstance(value, int):
            cls = IntNumber
        elif isinstance(value, float):
            cls = FloatNumber
        return super().__new__(cls)
    
    def __init__(self, value):
        self.value = value

class IntNumber(Number):
    def __init__(self, value):
        super().__init__(value)
        self.type = "int"

class FloatNumber(Number):
    def __init__(self, value):
        super().__init__(value)
        self.type = "float"

i = Number(10)
f = Number(10.5)
print(i.type)  # "int"
print(f.type)  # "float"
```


### Exercise 3: Prevent Multiple `__init__` Runs

```python
class NoRerunInit:
    _initialized = False
    
    def __new__(cls, *args):
        instance = super().__new__(cls)
        return instance
    
    def __init__(self, value):
        if not self._initialized:
            self.value = value
            self._initialized = True

a = NoRerunInit(10)
b = NoRerunInit(20)
print(a.value)  # 10 (not overwritten)
```


***

## Expert Interview Questions

### Question 1: When would you override `__new__` instead of `__init__`?

**Answer**: Override `__new__` when you need to:

- Control instance creation (singleton, caching)[^1_4]
- Create immutable objects[^1_8]
- Return different types based on input[^1_4]
- Prevent `__init__` from running[^1_4]


### Question 2: What happens if `__new__` doesn't return an instance?

**Answer**: `__init__` is **not called**. The returned value becomes the result of instantiation, which may cause errors if it's not the expected type.[^1_4]

### Question 3: Explain the difference between `type.__new__` and `type.__call__`.

**Answer**:

- `type.__new__` creates the class object itself (metaclass level)[^1_1]
- `type.__call__` is invoked when instantiating a class (instance level)[^1_2][^1_1]
- `type.__call__` internally calls `cls.__new__` and `cls.__init__`[^1_1]


### Question 4: How does CPython allocate memory for objects?

**Answer**:

1. Calculate size using `tp_basicsize` + `tp_itemsize` × n[^1_6]
2. Allocate via `PyObject_MALLOC`[^1_6]
3. Initialize `ob_refcnt = 1` and `ob_type`[^1_6]

### Question 5: Can `__init__` be called multiple times?

**Answer**: Yes! `__init__` can be called multiple times on the same instance (unlike `__new__` which is called once). This is why singleton patterns need to guard against re-initialization.[^1_15]

***

## Complete Constructor Cheat Sheet

| Method | Called When | First Argument | Returns | Common Use |
| :-- | :-- | :-- | :-- | :-- |
| `__new__` | Instance creation | `cls` | Instance | Singletons, immutables, type-switching [^1_3][^1_4] |
| `__init__` | After `__new__` returns instance | `self` | `None` | Attribute initialization [^1_3] |
| `__del__` | Object destruction | `self` | `None` | Cleanup/finalization [^1_11] |
| `__call__` | `obj()` invocation | `self` | Any | Making objects callable |
| `type.__new__` | Class creation (metaclass) | `cls` | Class object | Metaclasses [^1_1] |
| `type.__call__` | Class instantiation | `cls` | Instance | Default instantiation [^1_1][^1_2] |

### Key Rules

1. `__new__` **must** return an instance for `__init__` to run[^1_4]
2. `__init__` **always** returns `None`[^1_4]
3. `__new__` is a class method (even without decorator)[^1_4]
4. `__init__` can be called multiple times; `__new__` once per instance[^1_15]
5. For immutable types, use `__new__` to set value[^1_8]

***

## Summary

Python object creation is a **two-phase process**: `__new__` creates the instance, then `__init__` initializes it. Understanding this lifecycle exposes powerful patterns:

- **`__new__`** controls **creation**: singletons, caching, immutable objects, type-switching[^1_3][^1_4]
- **`__init__`** handles **initialization**: attribute setup, validation[^1_3]
- **Metaclasses** intercept instantiation via `type.__call__`[^1_2][^1_1]
- **CPython** allocates memory at C level using `PyObject_New`[^1_6]
- **Immutable types** require `__new__` because value must be set during allocation[^1_8]

Master these internals to write more efficient, flexible, and robust Python code. Whether implementing singletons, creating immutable data classes, or debugging mysterious instantiation behavior, constructor internals are your foundation.
<span style="display:none">[^1_16][^1_17][^1_18][^1_19][^1_20][^1_21][^1_22][^1_23][^1_24][^1_25][^1_26][^1_27][^1_28][^1_29][^1_30]</span>

<div align="center">⁂</div>

[^1_1]: https://stackoverflow.com/questions/12971641/need-to-understand-the-flow-of-init-new-and-call

[^1_2]: https://dev.to/shayan_holakouee/python-metaclasses-whats-actually-happening-when-you-write-class-f15

[^1_3]: https://www.geeksforgeeks.org/python/python-init-vs-new/

[^1_4]: https://www.linkedin.com/posts/ram-shankar-5b9519200_python-pythonprogramming-oop-activity-7402685953037017088-s1JR

[^1_5]: https://stackoverflow.com/questions/8106900/new-and-init-in-python

[^1_6]: https://runebook.dev/en/docs/python/c-api/allocation/c._PyObject_New

[^1_7]: https://dev.to/jaiminbariya/pythons-magic-methods-1imk

[^1_8]: https://stackoverflow.com/questions/45733995/why-do-python-immutable-types-like-int-str-or-tuple-need-to-use-new

[^1_9]: https://stackoverflow.com/questions/6760685/what-is-the-best-way-of-implementing-a-singleton-in-python

[^1_10]: https://mintlify.wiki/python/cpython/internals/garbage-collector

[^1_11]: https://zetcode.com/python/dunder-del/

[^1_12]: https://www.thepythoncodingstack.com/p/python-garbage-collection-reference-counting-and-cyclic

[^1_13]: https://github.com/zpoint/CPython-Internals/blob/master/Interpreter/memory_management/memory_management.md

[^1_14]: https://dev.to/blamsa0mine/python-performance-optimization-a-practical-detailed-guide-1mc7

[^1_15]: https://eli.thegreenplace.net/2012/04/16/python-object-creation-sequence

[^1_16]: https://www.geeksforgeeks.org/python/how-to-use-__call__-method-instead-of-__new__-of-a-metaclass-in-python/

[^1_17]: https://stackoverflow.com/questions/55723864/how-is-memory-set-aside-when-an-object-is-created-out-of-a-class

[^1_18]: https://github.com/zpoint/CPython-Internals/blob/master/BasicObject/type/type.md

[^1_19]: https://fossies.org/dox/Python-3.13.5/objimpl_8h_source.html

[^1_20]: https://typing.python.org/en/latest/spec/constructors.html

[^1_21]: https://github.com/python/cpython/blob/main/Objects/obmalloc.c

[^1_22]: https://stackoverflow.com/questions/14293398/python-objects-life-cycle-tracing

[^1_23]: https://docs.python.org/3/library/dataclasses.html

[^1_24]: https://docs.python.org/2/library/sys.html?highlight=settrace

[^1_25]: https://www.youtube.com/watch?v=I8ov3Phpon4

[^1_26]: https://realcoding.blog/en/2026/01/29/python-dataclass-frozen-immutable/

[^1_27]: https://dev.to/hexshift/tracking-memory-access-patterns-in-python-using-syssettrace-and-custom-3n08

[^1_28]: https://superfastpython.com/benchmark-context-manager/

[^1_29]: https://www.krython.com/tutorial/python/immutability-functional-data-handling

[^1_30]: https://www.davidkdickson.com/2020/10/15/a-basic-python-debugger/

