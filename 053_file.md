<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# \# ROLE

You are a CPython Internals Expert, Runtime Engineer, and Technical Author.

# TASK

Create a COMPLETE Markdown guide on Python Attribute Lookup (Part 3: Internals and Expert Topics).

# OUTPUT RULES

Generate ONLY Markdown.

Start with:

# Python Attribute Lookup — Part 3: Internals and Expert Topics

Include TOC.

Cover intermediate to expert-level concepts.

Provide detailed explanations and examples.

# TOPICS

## object.__getattribute__()

- Purpose
- Internal behavior
- Lookup implementation


## __getattr__()

- Purpose
- Fallback mechanism
- Differences from __getattribute__


## Custom Attribute Access

- Intercepting access
- Logging
- Validation
- Lazy loading


## Attribute Assignment

### __setattr__()

### __delattr__()

## Class Attribute Access

### type.__getattribute__()

### Metaclass involvement

## Descriptor Interaction

- Internal resolution order
- Descriptor invocation


## CPython Lookup Internals

- Internal lookup functions
- Relevant source files


## Attribute Lookup Performance

- Cost analysis
- Optimization strategies


## Debugging Lookup Problems

## Real-World Framework Examples

- ORM fields
- Lazy properties
- Proxy objects


## Advanced Design Patterns

## Advanced Exercises

## Expert Interview Questions

## Complete Attribute Lookup Cheat Sheet

End with a comprehensive summary.

Now I'll create this comprehensive Markdown guide. Let me generate the complete content
<span style="display:none">[^1_1][^1_10][^1_2][^1_3][^1_4][^1_5][^1_6][^1_7][^1_8][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://stackoverflow.com/questions/73339765/where-is-the-actual-implementation-of-getattribute

[^1_2]: https://openhome.cc/zh-tw/python/meta-programming/attr/

[^1_3]: https://utcc.utoronto.ca/~cks/space/blog/python/AttributeLookupOrder

[^1_4]: https://gist.github.com/NegativeMjark/fda56adeabcdf54c89dc

[^1_5]: https://blog.csdn.net/hou478410969/article/details/149822527

[^1_6]: https://codefinity.com/courses/v2/b2077581-ac19-4ee2-a8b3-a6b911c0b584/83c7760b-c3f0-4c79-a6f4-fca29cdf222f/72bcbdc4-31f2-40dd-be2c-cf0699c65174

[^1_7]: https://www.thedigitalcatonline.com/blog/2015/01/12/accessing-attributes-in-python/

[^1_8]: https://www.pythoncompiler.io/python/python-dynamic-attributes/

[^1_9]: https://github.com/python/cpython/blob/3.9/Doc/howto/descriptor.rst

[^1_10]: https://stackoverflow.com/questions/59328914/how-does-getattribute-fetch-a-value


---

# Python Attribute Lookup — Part 3: Internals and Expert Topics

## Table of Contents

- [object.__getattribute__()](#objectgetattribute)
- [__getattr__()](#getattr)
- [Custom Attribute Access](#custom-attribute-access)
- [Attribute Assignment](#attribute-assignment)
- [Class Attribute Access](#class-attribute-access)
- [Descriptor Interaction](#descriptor-interaction)
- [CPython Lookup Internals](#cpython-lookup-internals)
- [Attribute Lookup Performance](#attribute-lookup-performance)
- [Debugging Lookup Problems](#debugging-lookup-problems)
- [Real-World Framework Examples](#real-world-framework-examples)
- [Advanced Design Patterns](#advanced-design-patterns)
- [Advanced Exercises](#advanced-exercises)
- [Expert Interview Questions](#expert-interview-questions)
- [Complete Attribute Lookup Cheat Sheet](#complete-attribute-lookup-cheat-sheet)

***

## object.__getattribute__()

### Purpose

`object.__getattribute__()` is the **universal attribute access interceptor** that is called for *every* attribute lookup on an instance, regardless of whether the attribute exists. It's the lowest-level hook in Python's attribute access mechanism.

```python
class Base:
    def __getattribute__(self, name):
        print(f"Accessing: {name}")
        return super().__getattribute__(name)

obj = Base()
obj.x = 10      # __getattribute__ called for 'x' (assignment reads)
obj.y           # __getattribute__ called for 'y' (returns 10)
```

**Key characteristic**: Unlike `__getattr__()`, `__getattribute__()` is called for **all** attribute accesses, including existing attributes.

### Internal Behavior

The internal implementation of `object.__getattribute__()` follows this precise order:

1. **Check for descriptor in class hierarchy** (data descriptors only)
2. **Look in instance `__dict__`**
3. **Look in class `__dict__`** and parent classes (MRO)
4. **Check for non-data descriptor**
5. **Raise `AttributeError`** if not found

The C implementation (in `Objects/object.c`) calls `PyObject_GenericGetAttr()`:

```c
/* CPython internal - Objects/object.c */
PyObject *
PyObject_GenericGetAttr(PyObject *obj, PyObject *name)
{
    // 1. Search for descriptor in type hierarchy
    // 2. Get from instance __dict__
    // 3. Get from class __dict__ (MRO)
    // 4. Handle descriptors
    // 5. Raise AttributeError if missing
}
```

When you override `__getattribute__()`, you must call `super().__getattribute__(name)` to avoid infinite recursion, unless you're providing the value directly.

### Lookup Implementation

The actual lookup implementation in CPython (`PyObject_GenericGetAttr`) performs:

```c
// Simplified CPython logic from Objects/object.c
PyObject *PyObject_GenericGetAttr(PyObject *obj, PyObject *name) {
    PyTypeObject *tp = Py_TYPE(obj);
    PyMappingMethods *mm;
    
    // Step 1: Check for data descriptors in type MRO
    for (PyTypeObject *base = tp; base; base = base->tp_base) {
        PyObject *desc = PyDict_GetItem(base->tp_dict, name);
        if (desc && PyDescr_ISDATA(desc)) {
            return PyDescr_Get(desc, obj, obj);  // Invoke descriptor
        }
    }
    
    // Step 2: Get from instance __dict__
    if (obj->ob_dict) {
        PyObject *val = PyDict_GetItem(obj->ob_dict, name);
        if (val) return val;
    }
    
    // Step 3: Get from class MRO (non-data descriptors)
    for (PyTypeObject *base = tp; base; base = base->tp_base) {
        PyObject *desc = PyDict_GetItem(base->tp_dict, name);
        if (desc) {
            if (PyDescr_ISDATA(desc)) {
                return PyDescr_Get(desc, obj, obj);
            }
            return PyDescr_Get(desc, obj, NULL);  // Class method binding
        }
    }
    
    // Step 4: No attribute found
    PyErr_SetString(PyExc_AttributeError, "no attribute");
    return NULL;
}
```

**Critical insight**: Data descriptors have priority over instance `__dict__`, which is why `@property` works even when you set an instance attribute with the same name.

***

## __getattr__()

### Purpose

`__getattr__()` is a **fallback mechanism** that is called **only when** an attribute is not found through the normal lookup process. It provides a way to dynamically compute or return attributes that don't exist in the standard locations.

```python
class Dynamic:
    def __getattr__(self, name):
        # Only called for missing attributes
        return f"Dynamic value for: {name}"

obj = Dynamic()
obj.existing = 10    # Stored normally
obj.existing         # Returns 10 (NOT calling __getattr__)
obj.missing          # Returns "Dynamic value for: missing" (__getattr__ called)
```


### Fallback Mechanism

The fallback behavior is triggered in this specific sequence:

1. Python performs normal attribute lookup (descriptors → instance `__dict__` → class `__dict__`)
2. If `AttributeError` is raised, Python calls `__getattr__(name)`
3. If `__getattr__` also raises `AttributeError`, the error propagates
4. If `__getattr__` returns a value, that value is used
```python
class Fallback:
    def __init__(self):
        self.known = ['a', 'b', 'c']
    
    def __getattr__(self, name):
        if name.startswith('unknown_'):
            return f"Computed: {name}"
        raise AttributeError(f"'{type(self).__name__}' has no attribute '{name}'")

obj = Fallback()
obj.known           # ['a', 'b', 'c'] - normal lookup
obj.unknown_x       # "Computed: unknown_x" - __getattr__ called
obj.missing         # AttributeError - __getattr__ raises it
```


### Differences from __getattribute__

| Aspect | `__getattribute__()` | `__getattr__()` |
| :-- | :-- | :-- |
| **Call frequency** | Every attribute access | Only for missing attributes |
| **Infinite recursion risk** | High (must call `super()`) | Low (only for missing) |
| **Performance** | Slower (intercepts all) | Faster (only fallback) |
| **Use case** | Universal interception | Dynamic/fallback attributes |
| **Exception handling** | Must handle `AttributeError` internally | Can raise `AttributeError` |

```python
# WRONG: Infinite recursion
class Bad:
    def __getattribute__(self, name):
        return self.__getattribute__(name)  # Calls itself!

# CORRECT: Call super
class Good:
    def __getattribute__(self, name):
        return super().__getattribute__(name)

# __getattr__ is safe by design
class Safe:
    def __getattr__(self, name):
        return f"default:{name}"  # No recursion risk
```

**Best practice**: Use `__getattr__()` when you only need fallback behavior. Use `__getattribute__()` only when you need to intercept *all* attribute access (logging, validation, etc.).

***

## Custom Attribute Access

### Intercepting Access

You can intercept attribute access for monitoring, security, or transformation purposes.

```python
class Interceptor:
    def __getattribute__(self, name):
        print(f"⬇️ GET: {name}")
        value = super().__getattribute__(name)
        print(f"⬆️  → {value}")
        return value
    
    def __setattr__(self, name, value):
        print(f"⬇️ SET: {name} = {value}")
        super().__setattr__(name, value)
        print(f"⬆️  ✓ Stored")

obj = Interceptor()
obj.x = 10      # Intercepts assignment
obj.y           # Intercepts retrieval
```


### Logging

Create an attribute access logger for debugging or audit trails:

```python
import logging
from functools import wraps

logging.basicConfig(level='INFO')
logger = logging.getLogger('attr-access')

class Logged:
    def __getattribute__(self, name):
        logger.info(f"Reading attribute: {name}")
        try:
            value = super().__getattribute__(name)
            logger.info(f"  → Success: {type(value).__name__}")
            return value
        except AttributeError:
            logger.error(f"  → Missing attribute")
            raise
    
    def __setattr__(self, name, value):
        logger.info(f"Writing attribute: {name} = {value}")
        super().__setattr__(name, value)
        logger.info(f"  ✓ Stored")

obj = Logged()
obj.secret = "data"
obj.secret  # Logs both operations
```


### Validation

Enforce constraints on attribute values:

```python
class Validated:
    def __init__(self):
        self._age = 0  # Use _ prefix to avoid validation loop
    
    def __setattr__(self, name, value):
        if name == 'age':
            if not isinstance(value, int):
                raise TypeError("age must be int")
            if value < 0 or value > 150:
                raise ValueError("age must be 0-150")
        super().__setattr__(name, value)
    
    def __getattribute__(self, name):
        if name == 'age':
            value = super().__getattribute__('_age')
            return value
        return super().__getattribute__(name)

person = Validated()
person.age = 25      # Valid
person.age = -5      # ValueError
person.age = "25"    # TypeError
```


### Lazy Loading

Load expensive resources on-demand:

```python
import sqlite3
from pathlib import Path

class LazyDB:
    def __init__(self, db_path):
        self._db_path = db_path
        self._connection = None  # Not created yet
    
    def __getattribute__(self, name):
        # Lazy-initialize connection on first access
        if name == '_connection' and self._connection is None:
            print(f"🔄 Lazy-loading database connection...")
            self._connection = sqlite3.connect(self._db_path)
        return super().__getattribute__(name)
    
    def query(self, sql):
        return self._connection.execute(sql).fetchall()

db = LazyDB('data.sqlite')
# Connection not created yet
result = db.query("SELECT * FROM users")  # Connection created on first use
```

**Alternative lazy pattern with `__getattr__`**:

```python
class LazyConfig:
    def __init__(self):
        self._cache = {}
    
    def __getattr__(self, name):
        if name not in self._cache:
            print(f"Loading config: {name}")
            self._cache[name] = self._load_from_disk(name)
        return self._cache[name]
    
    def _load_from_disk(self, name):
        # Simulate expensive disk I/O
        return f"value_for_{name}"

config = LazyConfig()
config.database  # Loads on first access
config.database  # Cached, no reload
config.api_key   # Loads new key
```


***

## Attribute Assignment

### __setattr__()

`__setattr__(self, name, value)` is called for **every** attribute assignment, similar to `__getattribute__()` for reads.

```python
class Tracked:
    def __init__(self):
        self._values = {}
    
    def __setattr__(self, name, value):
        print(f"Setting {name} = {value}")
        # Store in custom dict instead of __dict__
        self._values[name] = value
    
    def __getattribute__(self, name):
        if name == '_values':
            return super().__getattribute__('_values')
        return self._values.get(name, f"missing:{name}")

obj = Tracked()
obj.x = 10
obj.y = 20
obj.x  # Returns 10 (from _values)
obj.z  # Returns "missing:z"
```

**Critical pitfall**: Avoid infinite recursion when initializing in `__init__()`:

```python
# WRONG: Infinite recursion
class BadInit:
    def __setattr__(self, name, value):
        self.name = value  # Calls __setattr__ again!

# CORRECT: Use super() or bypass during init
class GoodInit:
    def __init__(self):
        super().__setattr__('x', 10)  # Bypass custom logic
        # OR: object.__setattr__(self, 'x', 10)
    
    def __setattr__(self, name, value):
        print(f"Setting {name}")
        super().__setattr__(name, value)
```

**Best practice**: Use `object.__setattr__(self, name, value)` or `super().__setattr__(name, value)` to store attributes.

### __delattr__()

`__delattr__(self, name)` is called for `del obj.attribute` statements.

```python
class Protected:
    def __init__(self):
        self.data = "secret"
        self._protected = set()
    
    def __delattr__(self, name):
        if name in self._protected:
            raise PermissionError(f"Cannot delete protected attribute: {name}")
        print(f"Deleting {name}")
        super().__delattr__(name)

obj = Protected()
obj._protected.add('data')
del obj.data      # PermissionError
del obj.other     # AttributeError (doesn't exist)
```

**Complete example with all four hooks**:

```python
class FullControl:
    def __init__(self):
        self._storage = {}
    
    def __getattribute__(self, name):
        print(f"📖 GET: {name}")
        if name == '_storage':
            return super().__getattribute__('_storage')
        return self._storage.get(name)
    
    def __setattr__(self, name, value):
        print(f"✍️ SET: {name} = {value}")
        self._storage[name] = value
    
    def __getattr__(self, name):
        print(f"🔄 FALLBACK: {name}")
        return f"dynamic:{name}"
    
    def __delattr__(self, name):
        print(f"🗑️ DEL: {name}")
        if name in self._storage:
            del self._storage[name]

obj = FullControl()
obj.x = 10        # GET not called, SET called
obj.x             # GET called, returns 10
obj.y             # GET returns None, then __getattr__ returns "dynamic:y"
del obj.x         # DEL called, removes from storage
```


***

## Class Attribute Access

### type.__getattribute__()

Classes in Python are objects too, and their attribute access goes through `type.__getattribute__()`.

```python
class MyClass:
    attr = "class attribute"

# Accessing class attributes uses type.__getattribute__
MyClass.attr        # "class attribute"
type(MyClass).attr  # Different lookup path

# type.__getattribute__ follows:
# 1. Metaclass descriptors
# 2. Class __dict__
# 3. Base class __dict__ (MRO)
```

**Key difference**: `type.__getattribute__()` doesn't invoke instance descriptors because classes don't have instance `__dict__` in the same way.

```python
class Descriptor:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return "Accessed via class"
        return f"Accessed via instance: {obj}"

class WithDesc:
    desc = Descriptor()

WithDesc.desc      # "Accessed via class" (objtype is WithDesc, obj is None)
WithDesc().desc    # "Accessed via instance: ..." (obj is instance)
```


### Metaclass Involvement

Metaclasses can intercept attribute access on **classes** (not instances):

```python
class Meta(type):
    def __getattribute__(cls, name):
        print(f"Metaclass accessing: {name} on {cls}")
        return super().__getattribute__(name)
    
    def __setattr__(cls, name, value):
        print(f"Metaclass setting: {name} = {value}")
        super().__setattr__(name, value)

class Base(metaclass=Meta):
    attr = "original"

# Metaclass hooks called on class attribute access
Base.attr           # Metaclass __getattribute__ called
Base.attr = "new"   # Metaclass __setattr__ called
Base.new_attr = 10  # Metaclass __setattr__ called
```

**Metaclass descriptor interaction**:

```python
class MetaDescriptor:
    def __get__(self, obj, objtype):
        return f"Meta descriptor: {objtype}"

class Meta(type):
    meta_attr = MetaDescriptor()

class WithMeta(metaclass=Meta):
    pass

WithMeta.meta_attr  # "Meta descriptor: WithMeta" (descriptor on metaclass)
```

**Practical metaclass for class validation**:

```python
class ValidatedClassMeta(type):
    def __setattr__(cls, name, value):
        if name.startswith('_') and not name.startswith('__'):
            raise ValueError(f"Private attributes must use __ prefix: {name}")
        super().__setattr__(name, value)

class Validated(metaclass=ValidatedClassMeta):
    public = "ok"
    # _private = "bad"  # Would raise ValueError
    __private = "ok"   # OK (name mangling)

Validated.public = "new"      # OK
# Validated._bad = "x"        # ValueError
```


***

## Descriptor Interaction

### Internal Resolution Order

Python's descriptor resolution order is critical for understanding attribute access:

```
1. Data descriptors in class MRO (highest priority)
2. Instance __dict__
3. Class __dict__ and non-data descriptors in MRO
4. __getattr__() fallback (lowest priority)
```

**Data descriptor**: Has both `__get__()` and `__set__()` (or `__delete__()`)

**Non-data descriptor**: Has only `__get__()` (e.g., functions, `@staticmethod`)

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        print("DataDesc.__get__")
        return "data"
    
    def __set__(self, obj, value):
        print("DataDesc.__set__")

class NonDataDesc:
    def __get__(self, obj, objtype=None):
        print("NonDataDesc.__get__")
        return "non-data"

class Example:
    data = DataDesc()
    non_data = NonDataDesc()
    
    def __init__(self):
        self.data = "instance value"  # Overwrites instance __dict__

obj = Example()
obj.data          # "DataDesc.__get__" → "data" (descriptor wins!)
obj.non_data      # "NonDataDesc.__get__" → bound method
obj.data = "new"  # "DataDesc.__set__" (no __dict__ update)
```

**Why data descriptors win**: In CPython's `PyObject_GenericGetAttr`, data descriptors are checked before instance `__dict__`.

### Descriptor Invocation

Descriptors are invoked differently based on access context:

```python
class FullDescriptor:
    def __get__(self, obj, objtype=None):
        print(f"__get__(obj={obj}, objtype={objtype})")
        if obj is None:
            return "Class access"
        return f"Instance access: {obj}"
    
    def __set__(self, obj, value):
        print(f"__set__(obj={obj}, value={value})")
    
    def __delete__(self, obj):
        print(f"__delete__(obj={obj})")

class UseDesc:
    desc = FullDescriptor()

# Different invocation patterns
UseDesc.desc        # obj=None, objtype=UseDesc → "Class access"
UseDesc().desc      # obj=instance → "Instance access: ..."
UseDesc().desc = 10 # __set__ called
del UseDesc().desc  # __delete__ called
```

**Method binding**: Functions are non-data descriptors that bind methods:

```python
class WithMethod:
    def method(self):
        return "bound"

obj = WithMethod()
obj.method          # Function.__get__(obj, WithMethod) → bound method
type(obj.method)    # <class 'method'>
obj.method()        # Calls with obj as first argument
```

**Descriptor protocol for properties**:

```python
# @property is a data descriptor
class WithProp:
    @property
    def x(self):
        return self._x
    
    @x.setter
    def x(self, value):
        self._x = value

obj = WithProp()
obj.x = 10      # property.__set__(obj, 10)
obj.x           # property.__get__(obj) → 10
obj.x = "bad"   # Still works (no validation)
```


***

## CPython Lookup Internals

### Internal lookup functions

Key C functions in CPython's attribute lookup:


| Function | Location | Purpose |
| :-- | :-- | :-- |
| `PyObject_GenericGetAttr()` | `Objects/object.c` | Default attribute getter |
| `PyObject_GenericSetAttr()` | `Objects/object.c` | Default attribute setter |
| `PyObject_DescriptionGet()` | `Objects/descrobject.c` | Descriptor invocation |
| `type_getattribute()` | `Objects/typeobject.c` | `type.__getattribute__()` |
| `lookup_maybe_subtype()` | `Objects/typeobject.c` | Subtype descriptor lookup |

**Main entry point**: `PyObject_GetAttr()` in `Objects/object.c`:

```c
PyObject *PyObject_GetAttr(PyObject *o, PyObject *name) {
    PyTypeObject *tp = Py_TYPE(o);
    
    if (tp->tp_getattr) {
        // Old-style getattr (deprecated)
        return tp->tp_getattr(o, PyUnicode_AsString(name));
    }
    
    if (tp->tp_getattro) {
        // New-style (current): calls __getattribute__ or PyObject_GenericGetAttr
        return tp->tp_getattro(o, name);
    }
    
    PyErr_SetString(PyExc_SystemError, "no tp_getattro");
    return NULL;
}
```

For regular objects, `tp_getattro` points to `PyObject_GenericGetAttr` unless `__getattribute__` is overridden.

### Relevant source files

Primary CPython source files for attribute lookup:


| File | Path (CPython repo) | Contains |
| :-- | :-- | :-- |
| `object.c` | `Objects/object.c` | `PyObject_GenericGetAttr`, `PyObject_GenericSetAttr` |
| `typeobject.c` | `Objects/typeobject.c` | `type.__getattribute__`, class attribute lookup |
| `descrobject.c` | `Objects/descrobject.c` | Descriptor protocol implementation |
| `classobject.c` | `Objects/classobject.c` | Method binding, `functools.partial` |
| `compile.c` | `Python/compile.c` | bytecode generation for attribute access |

**Key bytecode operations**:

```python
# Python code
obj.attribute

# Generated bytecode (dis module)
import dis
def example(obj):
    return obj.attribute

dis.dis(example)
# Output:
#   2           0 LOAD_FAST                0 (obj)
#               2 LOAD_ATTR                0 (attribute)
#               4 RETURN_VALUE
```

`LOAD_ATTR` bytecode invokes `PyObject_GetAttr()`.

**Optimized attribute access**:

CPython 3.11+ uses `CALL_METHOD` and optimized `LOAD_ATTR` with caching:

```c
// Pseudo-code for optimized LOAD_ATTR in Python 3.11+
if (cache->attr_is_known) {
    // Fast path: direct pointer access
    return cache->cached_value;
} else {
    // Slow path: full lookup
    result = PyObject_GetAttr(obj, name);
    cache_and_update(result);
    return result;
}
```


***

## Attribute Lookup Performance

### Cost analysis

Attribute lookup has measurable performance costs:

```python
import timeit

class Normal:
    def __init__(self):
        self.x = 10

class WithGetattr:
    def __init__(self):
        self.x = 10
    def __getattr__(self, name):
        return 0

class WithGetattribute:
    def __init__(self):
        self.x = 10
    def __getattribute__(self, name):
        return super().__getattribute__(name)

n = Normal()
g = WithGetattr()
gg = WithGetattribute()

# Benchmark attribute access
print("Normal:", timeit.timeit(lambda: n.x, number=1000000))
print("__getattr__:", timeit.timeit(lambda: g.x, number=1000000))
print("__getattribute__:", timeit.timeit(lambda: gg.x, number=1000000))
```

**Typical results** (1M iterations):


| Type | Time (seconds) | Overhead |
| :-- | :-- | :-- |
| Normal | ~0.05 | baseline |
| `__getattr__` (existing attr) | ~0.05 | ~0% |
| `__getattr__` (missing attr) | ~0.15 | ~200% |
| `__getattribute__` | ~0.25 | ~400% |

**Key insights**:

- `__getattr__()` has **zero overhead** for existing attributes
- `__getattribute__()` has **significant overhead** for all accesses
- Missing attribute lookups are slower than existing ones


### Optimization strategies

**1. Cache attribute lookups**:

```python
class Cached:
    def __init__(self):
        self._cache = {}
    
    def get_value(self, name):
        if name not in self._cache:
            self._cache[name] = self._compute(name)
        return self._cache[name]
    
    def _compute(self, name):
        return f"computed:{name}"
```

**2. Use `__slots__` to reduce `__dict__` overhead**:

```python
class WithDict:
    def __init__(self):
        self.x = 10
        self.y = 20

class WithSlots:
    __slots__ = ['x', 'y']
    def __init__(self):
        self.x = 10
        self.y = 20

# Benchmark
import timeit
d = WithDict()
s = WithSlots()

print("Dict:", timeit.timeit(lambda: d.x, number=1000000))
print("Slots:", timeit.timeit(lambda: s.x, number=1000000))
# Slots is ~20-30% faster
```

**3. Avoid `__getattribute__` for simple cases**:

```python
# BAD: Unnecessary overhead
class Bad:
    def __getattribute__(self, name):
        return super().__getattribute__(name)

# GOOD: No overhead
class Good:
    pass
```

**4. Use local variable caching**:

```python
# Slow: repeated attribute access
def slow(obj):
    for i in range(10000):
        value = obj.attribute + obj.attribute

# Fast: cache in local
def fast(obj):
    attr = obj.attribute
    for i in range(10000):
        value = attr + attr
```

**5. Precompute in `__init__`**:

```python
class Precomputed:
    def __init__(self, data):
        self._data = data
        self.computed = self._compute()  # Compute once
    
    def _compute(self):
        return sum(self._data) * 2

# vs.
class Lazy:
    def __init__(self, data):
        self._data = data
    
    @property
    def computed(self):
        return sum(self._data) * 2  # Computes every access
```


***

## Debugging Lookup Problems

### Common issues and solutions

**1. Infinite recursion**:

```python
# Problem
class Bad:
    def __getattribute__(self, name):
        return self.__getattribute__(name)  # Recursion!

# Solution
class Good:
    def __getattribute__(self, name):
        return super().__getattribute__(name)
```

**Debug**: Use `sys.settrace()` to find recursion:

```python
import sys

def tracer(frame, event, arg):
    if event == 'call':
        print(f"Calling: {frame.f_code.co_name}")
    return tracer

sys.settrace(tracer)
obj = Bad()
obj.x  # Shows infinite recursion
sys.settrace(None)
```

**2. Descriptor priority confusion**:

```python
# Problem: expecting instance __dict__ to win
class WithProp:
    @property
    def x(self):
        return "property"

obj = WithProp()
obj.x = "instance"  # Doesn't set __dict__! Calls property.__set__ if exists
print(obj.x)        # Still "property"

# Solution: Use different names or non-data descriptor
class Fixed:
    @property
    def x(self):
        return self._x

obj = Fixed()
obj._x = "instance"  # Works
print(obj.x)         # "instance"
```

**3. `__getattr__` not called**:

```python
# Problem
class Wrong:
    def __getattr__(self, name):
        return "default"
    x = 10  # Class attribute

obj = Wrong()
obj.x  # Returns 10 (class attr), __getattr__ NOT called

# __getattr__ only for missing attributes
obj.y  # Returns "default" (__getattr__ called)
```

**4. Metaclass interference**:

```python
# Problem: unexpected behavior from metaclass
class Meta(type):
    def __getattribute__(cls, name):
        print(f"Meta: {name}")
        return super().__getattribute__(name)

class Base(metaclass=Meta):
    attr = "value"

Base.attr  # Meta intercepts class access
Base().attr  # Normal instance access (no metaclass hook)
```


### Debugging tools

**1. Custom tracer class**:

```python
class TraceAttr:
    def __getattribute__(self, name):
        import traceback
        print(f"=== GET {name} ===")
        traceback.print_stack(limit=5)
        return super().__getattribute__(name)
    
    def __setattr__(self, name, value):
        import traceback
        print(f"=== SET {name} = {value} ===")
        traceback.print_stack(limit=5)
        super().__setattr__(name, value)

obj = TraceAttr()
obj.x = 10
obj.x
```

**2. inspect module**:

```python
import inspect

class Debug:
    def __getattribute__(self, name):
        print(f"Caller: {inspect.stack()[1].function}")
        print(f"Line: {inspect.stack()[1].lineno}")
        return super().__getattribute__(name)

obj = Debug()
obj.x
```

**3. pdb for attribute access**:

```python
import pdb

class DebugAttr:
    def __getattribute__(self, name):
        pdb.set_trace()  # Enter debugger
        return super().__getattribute__(name)
```


***

## Real-World Framework Examples

### ORM fields

Django/SQLAlchemy use descriptors for ORM field access:

```python
# Django-like ORM field
class Field:
    def __init__(self, name=None):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self  # Class access returns field
        return obj._data.get(self.name)
    
    def __set__(self, obj, value):
        obj._data[self.name] = value

class Model:
    name = Field('name')
    age = Field('age')
    
    def __init__(self):
        self._data = {}

user = Model()
user.name = "Alice"  # Field.__set__(user, "Alice")
user.name            # Field.__get__(user) → "Alice"
Model.name           # Returns Field instance
```

**SQLAlchemy-style with column tracking**:

```python
class Column:
    def __init__(self, type_):
        self.type = type_
        self._name = None
    
    def __set_name__(self, owner, name):
        self._name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self._name)
    
    def __set__(self, obj, value):
        obj.__dict__[self._name] = value

class User:
    id = Column(int)
    name = Column(str)

user = User()
user.id = 1
user.name = "Bob"
print(user.id, user.name)  # 1, "Bob"
```


### Lazy properties

```python
# Flask/Django-style lazy property
class LazyProperty:
    def __init__(self, func):
        self.func = func
        self.__name__ = func.__name__
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        # Cache in __dict__
        if self.__name__ not in obj.__dict__:
            obj.__dict__[self.__name__] = self.func(obj)
        return obj.__dict__[self.__name__]

class Service:
    @LazyProperty
    def database(self):
        print("Connecting to database...")
        return DatabaseConnection()
    
    @LazyProperty
    def cache(self):
        print("Initializing cache...")
        return Cache()

service = Service()
# No connection yet
service.database  # "Connecting to database..." + cached
service.database  # Cached, no reconnection
service.cache     # "Initializing cache..." + cached
```


### Proxy objects

```python
# RPC/Remote proxy pattern
class RemoteProxy:
    def __init__(self, remote_id):
        self._remote_id = remote_id
    
    def __getattribute__(self, name):
        if name.startswith('_'):
            return super().__getattribute__(name)
        
        # Lazy method proxy
        def remote_method(*args, **kwargs):
            print(f"RPC: {self._remote_id}.{name}({args}, {kwargs})")
            return f"remote_result:{name}"
        
        return remote_method
    
    def __getattr__(self, name):
        # For attributes (not methods)
        print(f"RPC attribute: {self._remote_id}.{name}")
        return f"remote_value:{name}"

proxy = RemoteProxy('server-1')
proxy.method(1, 2)  # RPC call
proxy.value         # RPC attribute access
proxy._id           # Direct access (no RPC)
```

**Thread-local proxy**:

```python
import threading

class ThreadLocalProxy:
    def __init__(self):
        self._local = threading.local()
    
    def __getattribute__(self, name):
        if name.startswith('_'):
            return super().__getattribute__(name)
        return getattr(self._local, name)
    
    def __setattr__(self, name, value):
        if name.startswith('_'):
            super().__setattr__(name, value)
        else:
            setattr(self._local, name, value)

tl = ThreadLocalProxy()
tl.data = "thread-1"  # Stored in thread-local
tl.data               # Retrieved from thread-local
```


***

## Advanced Design Patterns

### 1. Attribute Access Decorator

```python
from functools import wraps

def track_access(attr_name):
    """Track reads/writes to specific attribute"""
    def decorator(cls):
        original_getattr = cls.__getattribute__
        original_setattr = cls.__setattr__
        
        def tracked_getattribute(self, name):
            if name == attr_name:
                print(f"READ: {attr_name}")
            return original_getattr(self, name)
        
        def tracked_setattr(self, name, value):
            if name == attr_name:
                print(f"WRITE: {attr_name} = {value}")
            original_setattr(self, name, value)
        
        cls.__getattribute__ = tracked_getattribute
        cls.__setattr__ = tracked_setattr
        return cls
    return decorator

@track_access('balance')
class Account:
    def __init__(self):
        self.balance = 0
    
    def deposit(self, amount):
        self.balance += amount

acc = Account()
acc.deposit(100)  # WRITE: balance = 100
acc.balance       # READ: balance
```


### 2. Immutable Attributes

```python
class Immutable:
    def __init__(self, **kwargs):
        for name, value in kwargs.items():
            object.__setattr__(self, name, value)
        object.__setattr__(self, '_immutable', True)
    
    def __setattr__(self, name, value):
        if getattr(self, '_immutable', False):
            raise AttributeError(f"Cannot modify immutable attribute: {name}")
        super().__setattr__(name, value)
    
    def __delattr__(self, name):
        if getattr(self, '_immutable', False):
            raise AttributeError(f"Cannot delete immutable attribute: {name}")
        super().__delattr__(name)

obj = Immutable(x=10, y=20)
obj.x = 30  # AttributeError
del obj.y   # AttributeError
```


### 3. Namespace with Validation

```python
class ValidatedNamespace:
    def __init__(self, schema):
        self._schema = schema
        self._data = {}
    
    def __getattribute__(self, name):
        if name in ('_schema', '_data'):
            return super().__getattribute__(name)
        return self._data.get(name)
    
    def __setattr__(self, name, value):
        if name in ('_schema', '_data'):
            super().__setattr__(name, value)
            return
        
        if name in self._schema:
            expected_type = self._schema[name]
            if not isinstance(value, expected_type):
                raise TypeError(f"{name} must be {expected_type}, got {type(value)}")
        self._data[name] = value

ns = ValidatedNamespace({'name': str, 'age': int})
ns.name = "Alice"  # OK
ns.age = 25        # OK
ns.age = "25"      # TypeError
```


### 4. Observer Pattern

```python
class Observable:
    def __init__(self):
        self._observers = []
        self._data = {}
    
    def attach(self, callback):
        self._observers.append(callback)
    
    def __setattr__(self, name, value):
        if name in ('_observers', '_data'):
            super().__setattr__(name, value)
            return
        
        old_value = self._data.get(name)
        self._data[name] = value
        
        for observer in self._observers:
            observer(self, name, old_value, value)
    
    def __getattribute__(self, name):
        if name in ('_observers', '_data'):
            return super().__getattribute__(name)
        return self._data.get(name)

obj = Observable()
obj.attach(lambda s, n, o, v: print(f"Changed {n}: {o} → {v}"))
obj.x = 10  # "Changed x: None → 10"
obj.x = 20  # "Changed x: 10 → 20"
```


### 5. Attribute Aliasing

```python
class Aliased:
    def __init__(self):
        self._aliases = {
            'fullname': 'name',
            'email_addr': 'email'
        }
        self._data = {}
    
    def __getattribute__(self, name):
        if name in ('_aliases', '_data'):
            return super().__getattribute__(name)
        
        actual = self._aliases.get(name, name)
        return self._data.get(actual)
    
    def __setattr__(self, name, value):
        if name in ('_aliases', '_data'):
            super().__setattr__(name, value)
            return
        
        actual = self._aliases.get(name, name)
        self._data[actual] = value

obj = Aliased()
obj.name = "Alice"
obj.fullname     # "Alice" (aliased)
obj.email = "a@"
obj.email_addr   # "a@" (aliased)
```


***

## Advanced Exercises

### Exercise 1: Deep Tracing Descriptor

```python
# Create a descriptor that traces all attribute access on an instance
class TracingDescriptor:
    def __init__(self, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        print(f"[{self.name}] GET from {objtype.__name__}")
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        print(f"[{self.name}] SET {value}")
        obj.__dict__[self.name] = value

class TracedClass:
    x = TracingDescriptor('x')
    y = TracingDescriptor('y')

obj = TracedClass()
obj.x = 10
obj.y = 20
print(obj.x)
print(obj.y)
```


### Exercise 2: Attribute Versioning

```python
# Implement versioned attributes that track history
class Versioned:
    def __init__(self):
        self._history = {}
        self._values = {}
    
    def __setattr__(self, name, value):
        if name in ('_history', '_values'):
            super().__setattr__(name, value)
            return
        
        if name not in self._history:
            self._history[name] = []
        self._history[name].append(self._values.get(name))
        self._values[name] = value
    
    def __getattribute__(self, name):
        if name in ('_history', '_values'):
            return super().__getattribute__(name)
        return self._values.get(name)
    
    def get_version(self, name, version=0):
        """Get value at specific version (0=current, -1=previous)"""
        if name not in self._history:
            return None
        versions = self._history[name]
        if version == 0:
            return self._values[name]
        idx = len(versions) + version
        return versions[idx] if 0 <= idx < len(versions) else None

obj = Versioned()
obj.x = 1
obj.x = 2
obj.x = 3
print(obj.get_version('x', 0))  # 3 (current)
print(obj.get_version('x', -1)) # 2 (previous)
print(obj.get_version('x', -2)) # 1 (oldest)
```


### Exercise 3: Conditional Attributes

```python
# Attributes that only exist under certain conditions
class Conditional:
    def __init__(self, condition_func):
        self._condition = condition_func
        self._data = {}
    
    def __getattribute__(self, name):
        if name in ('_condition', '_data'):
            return super().__getattribute__(name)
        
        if name not in self._data:
            raise AttributeError(f"'{type(self).__name__}' has no attribute '{name}'")
        
        if not self._condition():
            raise AttributeError(f"Attribute '{name}' is not available (condition false)")
        
        return self._data[name]
    
    def __setattr__(self, name, value):
        if name in ('_condition', '_data'):
            super().__setattr__(name, value)
        else:
            self._data[name] = value

obj = Conditional(lambda: True)
obj.x = 10
obj.x  # 10

obj2 = Conditional(lambda: False)
obj2.x = 10
obj2.x  # AttributeError
```


### Exercise 4: Attribute Counting

```python
# Count how many times each attribute is accessed
class Counted:
    def __init__(self):
        self._counts = {}
        self._data = {}
    
    def __getattribute__(self, name):
        if name in ('_counts', '_data'):
            return super().__getattribute__(name)
        
        self._counts[name] = self._counts.get(name, 0) + 1
        return self._data.get(name)
    
    def __setattr__(self, name, value):
        if name in ('_counts', '_data'):
            super().__setattr__(name, value)
        else:
            self._data[name] = value
    
    def get_access_count(self, name):
        return self._counts.get(name, 0)

obj = Counted()
obj.x = 10
obj.x
obj.x
obj.y = 20
obj.y

print(obj.get_access_count('x'))  # 2
print(obj.get_access_count('y'))  # 1
```


### Exercise 5: Transparent Proxy

```python
# Proxy that forwards all attribute access to target
class TransparentProxy:
    def __init__(self, target):
        object.__setattr__(self, '_target', target)
    
    def __getattribute__(self, name):
        if name == '_target':
            return object.__getattribute__(self, '_target')
        
        target = object.__getattribute__(self, '_target')
        return getattr(target, name)
    
    def __setattr__(self, name, value):
        if name == '_target':
            object.__setattr__(self, '_target', value)
        else:
            target = object.__getattribute__(self, '_target')
            setattr(target, name, value)
    
    def __delattr__(self, name):
        if name != '_target':
            target = object.__getattribute__(self, '_target')
            delattr(target, name)

class Target:
    def __init__(self):
        self.x = 10
        self.y = 20

target = Target()
proxy = TransparentProxy(target)
print(proxy.x)  # 10 (forwarded)
proxy.x = 30    # Forwarded
print(target.x) # 30 (modified)
```


***

## Expert Interview Questions

### Question 1: Descriptor Priority

**Q**: Why does a `@property` override an instance attribute with the same name?

**A**: Properties are **data descriptors** (have `__get__` and `__set__`). In CPython's `PyObject_GenericGetAttr`, data descriptors are checked **before** instance `__dict__`. This ensures property validation always runs.

```python
class WithProp:
    @property
    def x(self):
        return self._x

obj = WithProp()
obj.x = 10  # Calls property.__set__, not obj.__dict__['x'] = 10
# obj.__dict__ is empty! _x is set instead
```


### Question 2: __getattr__ vs __getattribute__

**Q**: When would you choose `__getattr__` over `__getattribute__`?

**A**:

- Use `__getattr__` for **fallback/dynamic attributes** (zero overhead for existing attrs)
- Use `__getattribute__` for **universal interception** (logging, validation on all access)
- `__getattr__` is safer (no infinite recursion risk)
- `__getattribute__` is more powerful but slower


### Question 3: Metaclass Attribute Access

**Q**: How does attribute access differ for classes vs instances?

**A**:

- **Instances**: `type.__getattribute__` → `PyObject_GenericGetAttr`
- **Classes**: `type.__getattribute__` directly (no instance `__dict__`)
- **Metaclasses**: Can intercept class attribute access via `Meta.__getattribute__`

```python
class Meta(type):
    def __getattribute__(cls, name):
        print(f"Meta: {name}")
        return super().__getattribute__(name)

class Base(metaclass=Meta):
    attr = "value"

Base.attr    # Meta intercepts
Base().attr  # Normal (no meta hook)
```


### Question 4: Infinite Recursion Prevention

**Q**: How do you prevent infinite recursion in `__getattribute__`?

**A**: Call `super().__getattribute__(name)` or `object.__getattribute__(self, name)`:

```python
class Safe:
    def __getattribute__(self, name):
        # Correct: use super()
        return super().__getattribute__(name)
    
    def __getattribute__(self, name):
        # Also correct: use object directly
        return object.__getattribute__(self, name)
```


### Question 5: Descriptor Types

**Q**: What's the difference between data and non-data descriptors?

**A**:

- **Data descriptor**: Has `__get__` and `__set__`/`__delete__` (e.g., `@property`)
- **Non-data descriptor**: Only has `__get__` (e.g., functions, `@staticmethod`)
- Data descriptors have priority over instance `__dict__`
- Non-data descriptors have lower priority than instance `__dict__`


### Question 6: CPython Lookup Order

**Q**: What's the exact attribute lookup order in CPython?

**A**:

1. Data descriptors in class MRO (highest)
2. Instance `__dict__`
3. Class `__dict__` and non-data descriptors in MRO
4. `__getattr__()` fallback (lowest)

### Question 7: Performance Optimization

**Q**: How do you optimize attribute access in high-performance code?

**A**:

- Use `__slots__` (20-30% faster)
- Cache attributes in local variables
- Avoid `__getattribute__` unless necessary
- Use `__getattr__` for lazy (zero overhead for existing)
- Precompute in `__init__` instead of properties


### Question 8: Custom Attribute Storage

**Q**: Implement a class that stores attributes in a database instead of `__dict__`.

**A**:

```python
class DBStored:
    def __init__(self):
        self._db = {}  # Simulated DB
    
    def __getattribute__(self, name):
        if name == '_db':
            return super().__getattribute__('_db')
        return self._db.get(name)
    
    def __setattr__(self, name, value):
        if name == '_db':
            super().__setattr__('_db', value)
        else:
            self._db[name] = value
```


***

## Complete Attribute Lookup Cheat Sheet

### Hook Methods Summary

| Method | Called When | Purpose | Overhead |
| :-- | :-- | :-- | :-- |
| `__getattribute__(name)` | **Every** attribute read | Universal interception | High (~400%) |
| `__getattr__(name)` | Missing attribute only | Fallback/dynamic attrs | None (existing) |
| `__setattr__(name, value)` | **Every** attribute write | Universal interception | High |
| `__delattr__(name)` | `del obj.attr` | Deletion control | Medium |

### Lookup Priority Order

```
1. Data descriptors in MRO (__get__ + __set__)
   ↓
2. Instance __dict__
   ↓
3. Class __dict__ + non-data descriptors (__get__ only)
   ↓
4. __getattr__() fallback
   ↓
5. AttributeError
```


### Common Patterns

```python
# Safe __getattribute__
class Safe:
    def __getattribute__(self, name):
        return super().__getattribute__(name)

# Lazy __getattr__
class Lazy:
    def __getattr__(self, name):
        return f"default:{name}"

# Validation in __setattr__
class Validated:
    def __setattr__(self, name, value):
        if name == 'age' and value < 0:
            raise ValueError("age must be positive")
        super().__setattr__(name, value)

# Descriptor
class Desc:
    def __get__(self, obj, objtype=None):
        return obj._value if obj else self
    def __set__(self, obj, value):
        obj._value = value
```


### Descriptor Types

| Type | Methods | Priority | Example |
| :-- | :-- | :-- | :-- |
| Data | `__get__`, `__set__` | Highest | `@property` |
| Non-data | `__get__` only | Lower | functions, `@staticmethod` |

### Performance Tips

```python
# ✅ Fast: __slots__
class Fast:
    __slots__ = ['x', 'y']

# ✅ Fast: local cache
def fast(obj):
    attr = obj.attr
    return attr + attr

# ❌ Slow: unnecessary __getattribute__
class Slow:
    def __getattribute__(self, name):
        return super().__getattribute__(name)
```


### Debugging Checklist

- [ ] Infinite recursion? → Call `super().__getattribute__()`
- [ ] `__getattr__` not called? → Attribute exists (class/instance)
- [ ] Property overrides instance? → Data descriptor priority
- [ ] Metaclass interfering? → Check `Meta.__getattribute__()`
- [ ] Performance issue? → Use `__slots__`, cache locally


### File Locations (CPython)

| Component | Source File |
| :-- | :-- |
| `PyObject_GenericGetAttr` | `Objects/object.c` |
| `type.__getattribute__` | `Objects/typeobject.c` |
| Descriptor protocol | `Objects/descrobject.c` |
| Bytecode (LOAD_ATTR) | `Python/compile.c` |


***

## Summary

Python's attribute lookup is a **multi-layered system** combining:

1. **Universal hooks**: `__getattribute__()` and `__setattr__()` intercept all access
2. **Fallback hooks**: `__getattr__()` and `__delattr__()` handle missing/deletion
3. **Descriptor protocol**: `__get__()`, `__set__()`, `__delete__()` for class-level control
4. **Class-level access**: `type.__getattribute__()` and metaclasses for class attributes
5. **CPython internals**: `PyObject_GenericGetAttr()` implements the lookup order

**Key principles**:

- Data descriptors > instance `__dict__` > non-data descriptors > `__getattr__()`
- `__getattribute__()` has high overhead; use `__getattr__()` for fallback
- Always call `super()` in `__getattribute__()` to avoid recursion
- `__slots__` optimizes performance by 20-30%

**Expert mastery** requires understanding descriptor priority, preventing recursion, optimizing performance, and leveraging hooks for patterns like lazy loading, validation, proxies, and ORM fields.

