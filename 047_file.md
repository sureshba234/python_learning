<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Descriptors — Part 4: Advanced Internals

```markdown
# Python Descriptors — Part 4: Advanced Internals and Expert Topics

> **Part Series**: This is the fourth and most advanced part in our comprehensive guide on Python descriptors.  
> **Prerequisites**: Familiarity with Parts 1–3 (basics, data/non-data descriptors, practical patterns).

---

## Table of Contents

1. [__set_name__()](#set_name)
2. [Descriptor Storage Strategies](#descriptor-storage)
3. [Descriptors and __slots__](#descriptors-slots)
4. [Descriptors and Metaclasses](#descriptors-metaclasses)
5. [Descriptor Design Patterns](#descriptor-patterns)
6. [CPython Descriptor Internals](#cpython-internals)
7. [Performance Considerations](#performance)
8. [Debugging Descriptor Systems](#debugging)
9. [Advanced Framework Usage](#framework-usage)
10. [Common Design Mistakes](#common-mistakes)
11. [Advanced Exercises](#advanced-exercises)
12. [Expert Interview Questions](#interview-questions)
13. [Complete Descriptor Cheat Sheet](#cheat-sheet)
14. [Summary](#summary)

---

## __set_name__() {#set_name}

### Purpose

`__set_name__()` is a special method called **automatically during class creation** when a descriptor is assigned as a class attribute. It allows the descriptor to:

- Know the **name** it was assigned to
- Access the **owner class**
- Perform **initialization** or **validation** based on the attribute name

This method is defined on the **descriptor class**, not on instances.

### Lifecycle

The lifecycle of `__set_name__()` is:

1. Python parses the class body
2. Finds descriptor instances as class attributes
3. Calls `descriptor.__set_name__(owner_class, attribute_name)`
4. Descriptor can store name/owner for later use

```python
class DescriptorWithName:
    def __init__(self):
        self.name = None
        self.owner = None
    
    def __set_name__(self, owner, name):
        self.owner = owner
        self.name = name
        print(f"Descriptor {name} assigned to class {owner.__name__}")
    
    def __get__(self, instance, owner):
        return f"{self.owner.__name__}.{self.name} = {instance.__dict__.get(self.name)}"
    
    def __set__(self, instance, value):
        instance.__dict__[self.name] = value

class Person:
    age = DescriptorWithName()
    name = DescriptorWithName()

p = Person()
p.age = 25
p.name = "Alice"

print(p.age)    # Person.age = 25
print(p.name)   # Person.name = Alice
```


### Examples

#### Validation with Name Context

```python
class ValidatedField:
    def __set_name__(self, owner, name):
        self.name = name
        self.owner = owner
    
    def __set__(self, instance, value):
        if self.name == "age" and value < 0:
            raise ValueError(f"{self.owner.__name__}.{self.name} cannot be negative")
        if self.name == "email" and "@" not in value:
            raise ValueError(f"{self.owner.__name__}.{self.name} must contain @")
        instance.__dict__[self.name] = value
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance.__dict__[self.name]

class User:
    age = ValidatedField()
    email = ValidatedField()

u = User()
u.age = 30        # OK
u.email = "test@example.com"  # OK
# u.age = -5      # ValueError
# u.email = "bad" # ValueError
```


#### Auto-generating Docstrings

```python
class DocstringField:
    def __set_name__(self, owner, name):
        self.name = name
        self.__doc__ = f"Auto-generated field: {owner.__name__}.{name}"

class Product:
    price = DocstringField()
    quantity = DocstringField()

print(Product.price.__doc__)  # Auto-generated field: Product.price
```


---

## Descriptor Storage Strategies {\#descriptor-storage}

Descriptors can store data in various locations. Choosing the right strategy affects:

- Memory usage
- Performance
- Thread safety
- Debugging complexity


### Instance Dictionaries

**Most common**: Store data in `instance.__dict__[key]`

```python
class SimpleDescriptor:
    def __set__(self, instance, value):
        instance.__dict__[self.name] = value
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance.__dict__[self.name]
```

**Pros**: Simple, intuitive, works with `__slots__` false
**Cons**: Memory overhead per instance, not thread-safe by default

### Private Names

Store data with **private keys** to avoid accidental overwrites:

```python
class PrivateDescriptor:
    def __set_name__(self, owner, name):
        self._private_name = f"_{name}"
    
    def __set__(self, instance, value):
        instance.__dict__[self._private_name] = value
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance.__dict__.get(self._private_name)

class Config:
    api_key = PrivateDescriptor()

c = Config()
c.api_key = "secret123"
print(c.__dict__)  # {'_api_key': 'secret123'}
```

**Pros**: Avoids name collisions, clearer separation
**Cons**: Slightly less intuitive, requires knowing private name

### Weak References

Use `weakref` for **lazy/cached descriptors** that shouldn't prevent garbage collection:

```python
import weakref

class LazyCachedDescriptor:
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        
        cache = instance.__dict__.get(f"_cache_{self.name}")
        if cache is None:
            # Compute lazy value
            value = self._compute(instance)
            # Store with weak reference to instance
            cache = weakref.ref(instance, lambda _: None)
            instance.__dict__[f"_cache_{self.name}"] = value
            return value
        return cache
    
    def _compute(self, instance):
        return f"Computed for {instance}"

class Data:
    value = LazyCachedDescriptor()

d = Data()
print(d.value)  # Computed for <Data object>
```

**Pros**: Prevents memory leaks in long-lived caches
**Cons**: Complex, overhead of weakref, not always necessary

---

## Descriptors and __slots__ {\#descriptors-slots}

### Interaction

`__slots__` **replaces** instance dictionaries with a fixed set of attributes. Descriptors must align with slot definitions.

```python
class SlotDescriptor:
    def __set__(self, instance, value):
        # Use slot name directly, not __dict__
        instance.__setattr__(self.name, value)
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance.__getattr__(self.name)

class Person:
    __slots__ = ['name', 'age']
    name = SlotDescriptor()
    age = SlotDescriptor()

p = Person()
p.name = "Bob"
p.age = 30
print(p.name, p.age)  # Bob 30
```


### Behavior

| Scenario | With `__dict__` | With `__slots__` |
| :-- | :-- | :-- |
| Descriptor stores in `__dict__` | ✅ Works | ❌ Fails (no `__dict__`) |
| Descriptor uses `__setattr__` | ✅ Works | ✅ Works |
| Memory per instance | ~48 bytes + dict | ~48 bytes (fixed) |
| Attribute error handling | Dynamic | Strict (only slots allowed) |

```python
# Fails with __slots__:
class BadDescriptor:
    def __set__(self, instance, value):
        instance.__dict__[self.name] = value  # ❌ No __dict__

class Broken:
    __slots__ = ['x']
    x = BadDescriptor()

b = Broken()
# b.x = 1  # AttributeError: 'Broken' object has no attribute '__dict__'
```


### Performance

**`__slots__` + descriptors** = **faster attribute access** and **lower memory**:

```python
import timeit

class NormalDescriptor:
    def __set__(self, instance, value):
        instance.__dict__[self.name] = value
    def __get__(self, instance, owner):
        return instance.__dict__[self.name]

class SlotsDescriptor:
    def __set__(self, instance, value):
        instance.__setattr__(self.name, value)
    def __get__(self, instance, owner):
        return instance.__getattr__(self.name)

class NormalClass:
    x = NormalDescriptor()

class SlotsClass:
    __slots__ = ['x']
    x = SlotsDescriptor()

n = NormalClass()
s = SlotsClass()

print(timeit.timeit(lambda: n.x = 1, number=100000))  # Slower
print(timeit.timeit(lambda: s.x = 1, number=100000))  # Faster
```

**Key**: `__slots__` eliminates `__dict__` lookup overhead.

---

## Descriptors and Metaclasses {\#descriptors-metaclasses}

### Descriptor Creation

Metaclasses control **when** and **how** descriptors are created during class construction.

```python
class DescriptorMeta(type):
    def __new__(mcls, name, bases, namespace):
        # Process descriptors before class creation
        for attr_name, attr_value in namespace.items():
            if isinstance(attr_value, Descriptor):
                attr_value.__set_name__(name, attr_name)
        return super().__new__(mcls, name, bases, namespace)

class Descriptor:
    def __set_name__(self, owner, name):
        self.owner = owner
        self.name = name
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return f"{owner.__name__}.{self.name}"

class MyClass(metaclass=DescriptorMeta):
    x = Descriptor()
    y = Descriptor()

print(MyClass.x)  # MyClass.x
print(MyClass.y)  # MyClass.y
```


### Class Construction

Metaclasses can **inject**, **modify**, or **validate** descriptors:

```python
class ValidationMeta(type):
    def __new__(mcls, name, bases, namespace):
        for attr_name, attr_value in namespace.items():
            if isinstance(attr_value, ValidatedDescriptor):
                if not attr_value.validate(attr_name, namespace.get(attr_name)):
                    raise TypeError(f"Invalid {attr_name}")
        return super().__new__(mcls, name, bases, namespace)

class ValidatedDescriptor:
    def validate(self, name, value):
        return value is not None
    
    def __set__(self, instance, value):
        instance.__dict__[self.name] = value
    
    def __get__(self, instance, owner):
        return instance.__dict__[self.name]

class Required(metaclass=ValidationMeta):
    name = ValidatedDescriptor()
    # age = ValidatedDescriptor()  # Would fail if age not set
```


---

## Descriptor Design Patterns {\#descriptor-patterns}

### Lazy Loading

Load data only when accessed:

```python
class Lazy:
    def __set_name__(self, owner, name):
        self.name = name
        self.cache_key = f"_lazy_{name}"
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        cache = instance.__dict__.get(self.cache_key)
        if cache is None:
            cache = self.load(instance)
            instance.__dict__[self.cache_key] = cache
        return cache
    
    def load(self, instance):
        return f"Loaded for {instance}"

class API:
    data = Lazy()

api = API()
print(api.data)  # Loaded for <API object>
print(api.data)  # Cached, no reload
```


### Computed Fields

Fields computed from other attributes:

```python
class Computed:
    def __set_name__(self, owner, name):
        self.name = name
        self.dependencies = []
    
    def depends_on(self, *field_names):
        self.dependencies = field_names
        return self
    
    def compute(self, instance):
        kwargs = {name: getattr(instance, name) for name in self.dependencies}
        return self._compute(**kwargs)
    
    def _compute(self, **kwargs):
        raise NotImplementedError
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return self.compute(instance)

class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    area = Computed().depends_on('width', 'height')
    
    def _compute(self, width, height):
        return width * height

r = Rectangle(5, 10)
print(r.area)  # 50
```


### Caching

Cache expensive computations:

```python
import functools

class Cached:
    def __set_name__(self, owner, name):
        self.name = name
        self.cache_key = f"_cached_{name}"
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        cache = instance.__dict__.get(self.cache_key)
        if cache is None:
            cache = self.compute(instance)
            instance.__dict__[self.cache_key] = cache
        return cache
    
    def compute(self, instance):
        raise NotImplementedError

class Math:
    @Cached()
    def fibonacci(self, n):
        if n < 2:
            return n
        return self.fibonacci(n-1) + self.fibonacci(n-2)

m = Math()
print(m.fibonacci(10))  # Cached result
```


### Validation Systems

Chain validators:

```python
class Validator:
    def __set_name__(self, owner, name):
        self.name = name
    
    def validate(self, value):
        return True
    
    def __set__(self, instance, value):
        if not self.validate(value):
            raise ValueError(f"Invalid {self.name}: {value}")
        instance.__dict__[self.name] = value
    
    def __get__(self, instance, owner):
        return instance.__dict__[self.name]

class NotEmpty(Validator):
    def validate(self, value):
        return value and len(value) > 0

class Positive(Validator):
    def validate(self, value):
        return value > 0

class Product:
    name = NotEmpty()
    price = Positive()

p = Product()
p.name = "Apple"
p.price = 10
# p.name = ""  # ValueError
# p.price = -5 # ValueError
```


---

## CPython Descriptor Internals {\#cpython-internals}

### How CPython Implements Descriptors

CPython stores descriptors in:

- **Class dictionaries** (`PyDictObject`)
- **Type objects** (`PyTypeObject`)
- **Method tables** (`PyMethodDef`)

The descriptor protocol is implemented in `object_getattribute()` and `type_getattribute()`.

### Internal Lookup Process

Attribute lookup order in CPython:

1. Check **instance dict** (`ob_dict`)
2. Check **class dict** for data descriptor with `__set__`
3. Check **class dict** for any descriptor (`__get__`)
4. Check **parent classes** (inheritance)
5. Check **instance dict** again
```c
// Simplified CPython logic (object.c)
PyObject *
PyObject_GenericGetAttr(PyObject *obj, PyObject *name)
{
    // 1. Instance dict
    value = PyDict_GetItem(obj->ob_dict, name);
    if (value) return value;
    
    // 2. Class dict - data descriptor
    descr = PyType_GetSlot(Py_TYPE(obj), Py_SLOT_GETATTR);
    if (descr && descr->descr_set) {
        return descr->descr_get(obj);
    }
    
    // 3. Class descriptor
    if (descr && descr->descr_get) {
        return descr->descr_get(obj);
    }
    
    // ... inheritance chain
}
```


### Method Descriptors

Methods are **non-data descriptors** using `method_descriptor`:

```python
class MyClass:
    def method(self):
        pass

# MyClass.method is a method_descriptor
type(MyClass.method)  # <class 'method_descriptor'>
```

CPython uses `PyMethodDescrObject` for bound method creation.

### Member Descriptors

Used for **C-level struct fields** in extension types:

```python
import sys

# sys.version is a member_descriptor
type(sys.version)  # <class 'member_descriptor'>
```

Defined in C with `PyMemberDef`:

```c
static PyMemberDef sys_members[] = {
    {"version", T_STRING, OFFSET(sys_version), READONLY, NULL},
    {0}
};
```


### Get-Set Descriptors

Full descriptor with `__get__`, `__set__`, `__delete__`:

```python
class FullDescriptor:
    def __get__(self, instance, owner): ...
    def __set__(self, instance, value): ...
    def __delete__(self, instance): ...

# CPython: PyGetSetDescrObject
```


---

## Performance Considerations {\#performance}

### Cost of Descriptor Calls

Descriptor calls add **overhead** vs direct dict access:


| Access Type | Time (ns) | Overhead |
| :-- | :-- | :-- |
| Direct `obj.x` | ~50 ns | Baseline |
| Non-data descriptor | ~70 ns | +40% |
| Data descriptor | ~90 ns | +80% |
| Descriptor + validation | ~150 ns | +200% |

```python
import timeit

class Direct:
    def __init__(self):
        self.x = 1

class Descriptor:
    def __get__(self, instance, owner):
        return instance.__dict__['x']
    def __set__(self, instance, value):
        instance.__dict__['x'] = value

class WithDescriptor:
    x = Descriptor()

d = Direct()
w = WithDescriptor()

print(timeit.timeit(lambda: d.x, number=1000000))  # ~0.05s
print(timeit.timeit(lambda: w.x, number=1000000))  # ~0.07s
```


### Optimization Strategies

1. **Cache results** for expensive computations
2. **Use `__slots__`** to eliminate `__dict__` overhead
3. **Avoid validation** in tight loops
4. **Use non-data descriptors** for read-only fields
5. **Inline simple descriptors** when performance critical
```python
# Optimized: cache in __init__
class Optimized:
    def __init__(self):
        self._cached_value = self._compute()
    
    def _compute(self):
        return sum(range(10000))
    
    @property
    def value(self):
        return self._cached_value
```


---

## Debugging Descriptor Systems {\#debugging}

### Common Debugging Techniques

1. **Print descriptor calls**:
```python
class DebugDescriptor:
    def __get__(self, instance, owner):
        print(f"GET: {owner.__name__}.{self.name}")
        return instance.__dict__[self.name]
    
    def __set__(self, instance, value):
        print(f"SET: {owner.__name__}.{self.name} = {value}")
        instance.__dict__[self.name] = value
```

2. **Inspect descriptor chain**:
```python
def inspect_descriptors(cls):
    for name, attr in cls.__dict__.items():
        if hasattr(attr, '__get__') or hasattr(attr, '__set__'):
            print(f"{name}: {type(attr).__name__}")

inspect_descriptors(Person)
```

3. **Use `getattr_static`** (from `inspect`):
```python
from inspect import getattr_static

desc = getattr_static(Person, 'age')
print(type(desc))  # Descriptor type
```

4. **Trace attribute access**:
```python
import sys

def trace_attr(obj, name, value):
    print(f"ACCESS: {obj.__name__}.{name}")

sys.settrace(trace_attr)
```


### Common Bugs

| Bug | Cause | Fix |
| :-- | :-- | :-- |
| `AttributeError` | Descriptor not in class dict | Ensure descriptor is class attribute |
| Infinite loop | Descriptor calls itself | Use `instance.__dict__` directly |
| Wrong value | Descriptor stores in wrong instance | Use `instance` parameter, not class |
| Missing `__set_name__` | Descriptor doesn't know name | Implement `__set_name__` |


---

## Advanced Framework Usage {\#framework-usage}

### ORMs

Descriptors are core to **ORM field definition**:

```python
# Django-style field descriptor
class Field:
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance._data[self.name]
    
    def __set__(self, instance, value):
        instance._data[self.name] = value

class Model:
    def __init__(self):
        self._data = {}

class User(Model):
    name = Field()
    email = Field()

u = User()
u.name = "Alice"
u.email = "alice@example.com"
```


### Dependency Injection

Descriptors for **auto-wiring dependencies**:

```python
class Inject:
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        if self.name not in instance.__dict__:
            instance.__dict__[self.name] = self.resolve(instance)
        return instance.__dict__[self.name]
    
    def resolve(self, instance):
        # Inject dependency
        return f"Injected {self.name}"

class Service:
    db = Inject()
    cache = Inject()

s = Service()
print(s.db)  # Injected db
print(s.cache)  # Injected cache
```


### Validation Frameworks

Chain validators with descriptors:

```python
class Validated:
    def __init__(self, *validators):
        self.validators = validators
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __set__(self, instance, value):
        for v in self.validators:
            if not v.validate(value):
                raise ValueError(f"{self.name}: {v.error}")
        instance.__dict__[self.name] = value
    
    def __get__(self, instance, owner):
        return instance.__dict__[self.name]

class NotEmpty:
    def validate(self, value):
        return value and len(value) > 0
    error = "Cannot be empty"

class Positive:
    def validate(self, value):
        return value > 0
    error = "Must be positive"

class Order:
    item = Validated(NotEmpty())
    quantity = Validated(Positive())
```


---

## Common Design Mistakes {\#common-mistakes}

| Mistake | Example | Fix |
| :-- | :-- | :-- |
| **Storing in class instead of instance** | `self.x = value` in `__set__` | Use `instance.__dict__[name]` |
| **Missing `instance is None` check** | Always returns instance value | Return descriptor itself when `instance is None` |
| **Infinite recursion** | `return self.__get__(...)` | Use `instance.__dict__` directly |
| **Ignoring `__set_name__`** | Descriptor doesn't know name | Implement `__set_name__` |
| **Data descriptor blocking methods** | Descriptor with `__set__` overrides method | Use non-data descriptor for read-only |
| **Not handling `__delete__`** | Cannot delete attribute | Implement `__delete__` if needed |
| **Memory leaks in caches** | Unbounded cache in descriptor | Use `weakref` or size limit |

```python
# Bad: stores in class
class Bad:
    def __set__(self, instance, value):
        self.value = value  # ❌ Class attribute

# Good: stores in instance
class Good:
    def __set__(self, instance, value):
        instance.__dict__[self.name] = value  # ✅ Instance attribute
```


---

## Advanced Exercises {\#advanced-exercises}

### Exercise 1: Thread-Safe Descriptor

```python
import threading

class ThreadSafeDescriptor:
    def __set_name__(self, owner, name):
        self.name = name
        self.lock = threading.Lock()
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        with self.lock:
            return instance.__dict__[self.name]
    
    def __set__(self, instance, value):
        with self.lock:
            instance.__dict__[self.name] = value

class Counter:
    value = ThreadSafeDescriptor()

c = Counter()
c.value = 0
# Thread-safe increments
```


### Exercise 2: Versioned Descriptor

```python
class VersionedDescriptor:
    def __set_name__(self, owner, name):
        self.name = name
        self.history = []
    
    def __set__(self, instance, value):
        old = instance.__dict__.get(self.name)
        self.history.append((old, value))
        instance.__dict__[self.name] = value
    
    def __get__(self, instance, owner):
        return instance.__dict__[self.name]
    
    def get_history(self, instance):
        return self.history

class Document:
    content = VersionedDescriptor()

d = Document()
d.content = "v1"
d.content = "v2"
print(d.content)  # v2
print(d.content.get_history(d))  # [(None, 'v1'), ('v1', 'v2')]
```


### Exercise 3: Descriptor Composition

```python
class Composed:
    def __init__(self, *descriptors):
        self.descriptors = descriptors
    
    def __set_name__(self, owner, name):
        for d in self.descriptors:
            d.__set_name__(owner, name)
        self.name = name
    
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return self.descriptors[-1].__get__(instance, owner)
    
    def __set__(self, instance, value):
        for d in self.descriptors:
            if hasattr(d, '__set__'):
                d.__set__(instance, value)

validate_and_cache = Composed(Validator(), Cached())

class Data:
    value = validate_and_cache
```


---

## Expert Interview Questions {\#interview-questions}

1. **Explain the difference between data and non-data descriptors. How does this affect attribute lookup?**
2. **When would you implement `__set_name__()`? What issues does it solve?**
3. **How do descriptors interact with `__slots__`? What changes in storage strategy?**
4. **Describe CPython's attribute lookup order. Where are descriptors checked?**
5. **How would you build a thread-safe descriptor? What pitfalls exist?**
6. **Explain how ORMs use descriptors for field definition. What patterns are common?**
7. **What are member descriptors and method descriptors? When does CPython use them?**
8. **How would you debug a descriptor that returns the wrong value?**
9. **Design a descriptor that caches computations but supports cache eviction.**
10. **What are common mistakes when implementing descriptors? How do you avoid them?**

---

## Complete Descriptor Cheat Sheet {\#cheat-sheet}

### Descriptor Types

| Type | Methods | Use Case |
| :-- | :-- | :-- |
| **Data** | `__get__`, `__set__`, `__delete__` | Mutable attributes, validation |
| **Non-data** | `__get__` only | Read-only, computed fields |
| **Method** | `__get__` (bound method) | Class methods |
| **Member** | C-level `PyMemberDef` | Extension types |

### Key Methods

```python
class Descriptor:
    def __init__(self): ...          # Initialize descriptor
    def __set_name__(self, owner, name): ...  # Called on class creation
    def __get__(self, instance, owner): ...   # Get attribute
    def __set__(self, instance, value): ...   # Set attribute
    def __delete__(self, instance): ...       # Delete attribute
```


### Lookup Order

```
1. Instance dict (for non-descriptors)
2. Data descriptor (with __set__) in class
3. Any descriptor (__get__) in class
4. Inheritance chain
5. Instance dict (fallback)
```


### Common Patterns

| Pattern | Descriptor Type | Key Feature |
| :-- | :-- | :-- |
| Property | Data | `@property` decorator |
| Lazy load | Data | Cache in `__dict__` |
| Validation | Data | Check before `__set__` |
| Computed | Non-data | Compute in `__get__` |
| Caching | Data | Store result in `__dict__` |

### Performance Tips

- Use `__slots__` for memory efficiency
- Cache expensive computations
- Avoid validation in tight loops
- Use non-data for read-only fields


### Debugging Checklist

- ✅ Descriptor is class attribute
- ✅ `instance is None` check in `__get__`
- ✅ Store in `instance.__dict__`, not class
- ✅ Implement `__set_name__` if name needed
- ✅ No infinite recursion

---

## Summary

Python descriptors are a **powerful, low-level mechanism** for controlling attribute access. This advanced part covered:

- **`__set_name__()`**: Automatic initialization during class creation
- **Storage strategies**: Instance dicts, private names, weak references
- **`__slots__` interaction**: Memory efficiency, storage changes
- **Metaclasses**: Descriptor creation and class construction control
- **Design patterns**: Lazy loading, computed fields, caching, validation
- **CPython internals**: Lookup order, method/member descriptors
- **Performance**: Overhead, optimization strategies
- **Debugging**: Techniques and common bugs
- **Framework usage**: ORMs, dependency injection, validation
- **Common mistakes**: Storage, recursion, missing checks
- **Exercises \& interview questions**: Practical mastery

**Key takeaways**:

1. Descriptors enable **reusable attribute logic** across classes
2. **Data vs non-data** determines lookup priority
3. **`__set_name__()`** provides name context automatically
4. **`__slots__`** requires `__setattr__`/`__getattr__` instead of `__dict__`
5. **CPython** checks descriptors in a specific order during attribute lookup
6. **Performance** matters: cache, avoid validation in loops, use `__slots__`
7. **Debugging** requires inspecting descriptor chain and trace access

Master descriptors to build **robust frameworks, ORMs, and validation systems** with clean, reusable code.

---

> **Next Steps**: Explore Python's `dataclasses`, `typing`, and framework-specific descriptor usage (Django, SQLAlchemy). Practice by implementing your own ORM field system.

```
```

