<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Descriptors — Part 1: Fundamentals

# Table of Contents

1. [Introduction](#introduction)
    - [What are Descriptors?](#what-are-descriptors)
    - [Why Descriptors Exist](#why-descriptors-exist)
    - [History and Motivation](#history-and-motivation)
    - [Relationship with Python Attribute Access](#relationship-with-python-attribute-access)
2. [Descriptor Protocol](#descriptor-protocol)
    - [`__get__()`](#__get__)
    - [`__set__()`](#__set__)
    - [`__delete__()`](#__delete__)
    - [Protocol Rules](#protocol-rules)
    - [Descriptor Lifecycle](#descriptor-lifecycle)
3. [Types of Descriptors](#types-of-descriptors)
    - [Data Descriptors](#data-descriptors)
    - [Non-Data Descriptors](#non-data-descriptors)
    - [Differences](#differences)
    - [Priority Rules](#priority-rules)
4. [Building First Descriptors](#building-first-descriptors)
    - [Read-only descriptor](#read-only-descriptor)
    - [Write-only descriptor](#write-only-descriptor)
    - [Read-write descriptor](#read-write-descriptor)
5. [Attribute Lookup Overview](#attribute-lookup-overview)
    - [Object attributes](#object-attributes)
    - [Class attributes](#class-attributes)
    - [Descriptor participation](#descriptor-participation)
6. [Examples](#examples)
7. [Best Practices](#best-practices)
8. [Common Mistakes](#common-mistakes)
9. [Exercises](#exercises)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)

***

## Introduction

### What are Descriptors?

A **descriptor** is a Python object that implements one or more of the descriptor protocol methods: `__get__()`, `__set__()`, or `__delete__()`. When a descriptor is assigned as a class attribute, Python automatically invokes these methods during attribute access on instances of that class.

Think of descriptors as **hooks** that let you customize what happens when you:

- Read an attribute (`obj.attr`)
- Write an attribute (`obj.attr = value`)
- Delete an attribute (`del obj.attr`)

```python
# Minimal descriptor example
class Descriptor:
    def __get__(self, obj, objtype=None):
        return "called __get__"

class MyClass:
    attr = Descriptor()

obj = MyClass()
print(obj.attr)  # Output: called __get__
```


### Why Descriptors Exist

Descriptors exist to solve several critical problems in Python:

1. **Reusability**: Encapsulate attribute access logic that can be shared across multiple classes
2. **Validation**: Add type checking, range validation, or business rules to attribute assignment
3. **Lazy computation**: Compute values on-demand and cache them
4. **Managed access**: Create read-only, write-only, or computed properties
5. **Framework building**: Enable ORM fields, API serialization, and dependency injection

Without descriptors, you'd need to repeat the same validation/logic in every class or use cumbersome workarounds.

### History and Motivation

Descriptors were introduced in **Python 2.2** as part of the "new style classes" overhaul. This was a fundamental change to Python's object model.

**Timeline:**

- **Python 2.0-2.1**: Classes and instances were separate; attribute access was inconsistent
- **Python 2.2**: Unified classes and instances; introduced descriptors
- **Python 3.x**: Descriptors became the foundation for `property()`, `functools.lru_cache`, and many framework features

**Motivation**: The Python core developers needed a clean, consistent mechanism for:

- Implementing `property()` as a built-in construct
- Supporting methods as descriptors (why `obj.method` returns a bound method)
- Creating a uniform attribute access protocol


### Relationship with Python Attribute Access

Descriptors are deeply integrated into Python's attribute access mechanism. When you access `obj.attr`, Python follows this order:

```
┌─────────────────────────────────────────────────┐
│           Attribute Lookup Order                │
├─────────────────────────────────────────────────┤
│ 1. Check obj.__dict__ for 'attr'                │
│ 2. Check type(obj).__dict__ for 'attr'          │
│    └─ If it's a descriptor: call __get__()      │
│ 3. Check parent classes (inheritance)           │
│ 4. Check __getattr__() if defined               │
└─────────────────────────────────────────────────┘
```

ASCII diagram of descriptor participation:

```
obj.attr access:
    │
    ├─► obj.__dict__ has 'attr'? ──► YES: return obj.__dict__['attr']
    │                                 (instance data wins over descriptors)
    │
    └─► NO
        │
        ├─► type(obj).__dict__ has 'attr'? ──► YES:
        │                                        │
        │                                        ├─► Is descriptor? ──► YES: call descriptor.__get__(obj, type(obj))
        │                                        │                      (descriptor wins over non-descriptor class attrs)
        │                                        │
        │                                        └─► NO: return type(obj).__dict__['attr']
        │
        └─► NO: check parent classes → __getattr__()
```


***

## Descriptor Protocol

The descriptor protocol consists of three methods. A descriptor is any object that implements at least one of them.

### `__get__()`

```python
def __get__(self, obj, objtype=None):
    """
    Called when accessing the descriptor via an instance or class.
    
    Parameters:
        self: The descriptor instance itself
        obj: The instance owning the attribute (None if accessed via class)
        objtype: The class owning the attribute
    
    Returns:
        The value to return for the attribute access
    """
```

**When it's called:**

- `obj.attr` → `descriptor.__get__(obj, type(obj))`
- `MyClass.attr` → `descriptor.__get__(None, MyClass)`

```python
class Greeter:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return "Accessed via class"
        return f"Hello, {obj.name}!"

class Person:
    name = "Alice"
    greet = Greeter()

p = Person()
print(p.greet)        # Hello, Alice!
print(Person.greet)   # Accessed via class
```


### `__set__()`

```python
def __set__(self, obj, value):
    """
    Called when assigning to the descriptor via an instance.
    
    Parameters:
        self: The descriptor instance
        obj: The instance owning the attribute
        value: The value being assigned
    
    Returns:
        None (or any value, but typically ignored)
    """
```

**When it's called:**

- `obj.attr = value` → `descriptor.__set__(obj, value)`

**Important**: `__set__()` is **not** called when assigning via the class (`MyClass.attr = value`).

```python
class Validator:
    def __set__(self, obj, value):
        if not isinstance(value, int):
            raise TypeError("Must be an integer")
        if value < 0:
            raise ValueError("Must be non-negative")
        obj.__dict__[self.name] = value
    
    def __get__(self, obj, objtype=None):
        return obj.__dict__.get(self.name, 0)

# Note: We need to set the name attribute
class NamedValidator(Validator):
    def __set_name__(self, owner, name):
        self.name = name

class Product:
    price = NamedValidator()

p = Product()
p.price = 100      # Valid
print(p.price)     # 100
# p.price = -5     # Raises ValueError
```


### `__delete__()`

```python
def __delete__(self, obj):
    """
    Called when deleting the descriptor via an instance.
    
    Parameters:
        self: The descriptor instance
        obj: The instance owning the attribute
    
    Returns:
        None
    """
```

**When it's called:**

- `del obj.attr` → `descriptor.__delete__(obj)`

```python
class deletable:
    def __set__(self, obj, value):
        obj.__dict__[self.name] = value
    
    def __get__(self, obj, objtype=None):
        return obj.__dict__.get(self.name)
    
    def __delete__(self, obj):
        if self.name in obj.__dict__:
            del obj.__dict__[self.name]
            print(f"Deleted {self.name}")
    
    def __set_name__(self, owner, name):
        self.name = name

class Config:
    api_key = deletable()

c = Config()
c.api_key = "secret123"
print(c.api_key)   # secret123
del c.api_key       # Deleted api_key
print(c.api_key)   # None (or raises AttributeError if you check)
```


### Protocol Rules

| Rule | Description |
| :-- | :-- |
| **At least one method** | A descriptor must implement `__get__`, `__set__`, or `__delete__` |
| **Class attribute** | Descriptors must be assigned as class attributes (not instance attributes) |
| **`obj` is None** | When accessed via class, `obj` parameter is `None` |
| **`__set_name__`** | Optional method called automatically when descriptor is assigned to a class attribute |
| **No return for `__set__`/`__delete__`** | These methods typically return `None`; return values are ignored |

```python
# Correct descriptor
class Valid:
    def __get__(self, obj, objtype=None):
        return 42

# Invalid (not a descriptor - no protocol methods)
class NotADescriptor:
    def some_method(self):
        return 42
```


### Descriptor Lifecycle

```
┌──────────────────────────────────────────────────────┐
│         Descriptor Lifecycle Timeline                │
├──────────────────────────────────────────────────────┤
│ 1. Descriptor class defined                          │
│ 2. Descriptor instance created (often at class def)  │
│ 3. __set_name__() called if defined                  │
│    (when assigned as class attribute)                │
│ 4. Instance of owning class created                  │
│ 5. Attribute access triggers protocol methods        │
│    - obj.attr → __get__(obj, type(obj))              │
│    - obj.attr = v → __set__(obj, v)                  │
│    - del obj.attr → __delete__(obj)                  │
│ 6. Descriptor lives until class/owner is destroyed   │
└──────────────────────────────────────────────────────┘
```

Example showing lifecycle:

```python
class LifecycleDescriptor:
    def __init__(self):
        print("1. Descriptor instance created")
    
    def __set_name__(self, owner, name):
        print(f"3. __set_name__ called: owner={owner.__name__}, name={name}")
        self.name = name
    
    def __get__(self, obj, objtype=None):
        print(f"5. __get__ called: obj={obj}, objtype={objtype}")
        return obj.__dict__.get(self.name, "default")
    
    def __set__(self, obj, value):
        print(f"5. __set__ called: obj={obj}, value={value}")
        obj.__dict__[self.name] = value

print("2. Defining class...")
class MyClass:
    attr = LifecycleDescriptor()

print("4. Creating instance...")
obj = MyClass()

print("5. Accessing attribute...")
print(obj.attr)

print("5. Setting attribute...")
obj.attr = "new_value"
print(obj.attr)
```


***

## Types of Descriptors

Python distinguishes between two types of descriptors based on which protocol methods they implement.

### Data Descriptors

A **data descriptor** implements **at least one** of `__set__()` or `__delete__()` (in addition to potentially having `__get__()`).

```python
class DataDescriptor:
    def __get__(self, obj, objtype=None):
        return "value"
    
    def __set__(self, obj, value):
        pass  # Data descriptor because it has __set__
```

**Characteristics:**

- Can read AND write (or delete) attributes
- Higher priority in attribute lookup
- Used by `property()`, `functools.cached_property`


### Non-Data Descriptors

A **non-data descriptor** implements **only** `__get__()` (no `__set__` or `__delete__`).

```python
class NonDataDescriptor:
    def __get__(self, obj, objtype=None):
        return "value"
    # No __set__ or __delete__ → non-data descriptor
```

**Characteristics:**

- Can only read attributes
- Lower priority in attribute lookup
- Used by functions, methods


### Differences

| Aspect | Data Descriptor | Non-Data Descriptor |
| :-- | :-- | :-- |
| Methods | `__get__` + (`__set__` OR `__delete__`) | Only `__get__` |
| Write support | Yes | No |
| Delete support | Optional | No |
| Priority | Higher | Lower |
| Instance dict override | Cannot be overridden by `obj.__dict__` | Can be overridden by `obj.__dict__` |
| Common examples | `property()`, custom validators | Functions, methods |

```python
# Non-data descriptor: function
class MyClass:
    def method(self):
        return "hello"

obj = MyClass()
print(obj.method)  # Bound method (function is a non-data descriptor)

# Data descriptor: property
class Person:
    @property
    def name(self):
        return self._name

p = Person()
p._name = "Alice"
print(p.name)  # Alice (property is a data descriptor)
```


### Priority Rules

This is the **most critical** concept for understanding descriptor behavior:

```
┌─────────────────────────────────────────────────────────┐
│           Attribute Lookup Priority                     │
├─────────────────────────────────────────────────────────┤
│ When accessing obj.attr:                                │
│                                                         │
│ 1. If attr in obj.__dict__:                             │
│    └─► Return obj.__dict__[attr] (instance wins)       │
│                                                         │
│ 2. If attr in type(obj).__dict__:                       │
│    ├─► If it's a DATA descriptor:                       │
│    │    └─► Call descriptor.__get__(obj, type(obj))    │
│    │         (data descriptor wins over instance dict)  │
│    │                                                     │
│    ├─► If it's a NON-DATA descriptor:                   │
│    │    └─► Check obj.__dict__ again                    │
│    │         (instance dict wins over non-data)         │
│    │                                                     │
│    └─► If it's a regular value:                          │
│         └─► Return type(obj).__dict__[attr]              │
│                                                         │
│ 3. Check parent classes (inheritance)                   │
│                                                         │
│ 4. Call __getattr__() if defined                        │
└─────────────────────────────────────────────────────────┘
```

ASCII visualization:

```
Priority Chart:

Access: obj.attr

┌────────────────────────────────────────────────────┐
│ obj.__dict__ has 'attr'?                            │
│                                                     │
│ YES ──► Is there a DATA descriptor in class?        │
│ │        │                                           │
│ │        YES ──► DATA descriptor WINS               │
│ │        │      (call __get__, ignore instance dict) │
│ │        │                                           │
│ │        NO ──► instance dict WINS                  │
│ │               (return obj.__dict__['attr'])        │
│ │                                           │
│ NO ──► class __dict__ has 'attr'?                   │
│        │                                           │
│        YES ──► Is it a descriptor?                  │
│         │      │                                     │
│         │      YES ──► descriptor WINS               │
│         │      │      (call __get__)                 │
│         │      │                                     │
│         │      NO ──► return class value             │
│         │                                           │
│        NO ──► check inheritance → __getattr__()     │
└────────────────────────────────────────────────────┘
```

**Critical example showing the difference:**

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        return "data descriptor"
    def __set__(self, obj, value):
        pass

class NonDataDesc:
    def __get__(self, obj, objtype=None):
        return "non-data descriptor"

class MyClass:
    data = DataDesc()
    non_data = NonDataDesc()

obj = MyClass()
obj.__dict__['data'] = 'instance data'
obj.__dict__['non_data'] = 'instance data'

print(obj.data)       # "data descriptor" (data descriptor wins)
print(obj.non_data)   # "instance data" (instance dict wins over non-data)
```


***

## Building First Descriptors

Let's build three fundamental descriptor types you'll use in practice.

### Read-only descriptor

A descriptor that allows reading but raises an error on assignment.

```python
class ReadOnly:
    """A read-only descriptor that prevents modification."""
    
    def __init__(self, value):
        self._value = value
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self._value
        return self._value
    
    def __set__(self, obj, value):
        raise AttributeError("Cannot modify read-only attribute")

class Config:
    api_version = ReadOnly("1.0")
    MAX_SIZE = ReadOnly(1000)

c = Config()
print(c.api_version)  # "1.0"
print(Config.api_version)  # "1.0"

# c.api_version = "2.0"  # Raises AttributeError
```

**With storage per instance:**

```python
class ReadOnlyStored:
    """Read-only descriptor that stores value per instance."""
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if self.name not in obj.__dict__:
            obj.__dict__[self.name] = value
        else:
            raise AttributeError(f"Cannot modify read-only attribute '{self.name}'")

class User:
    id = ReadOnlyStored()
    
    def __init__(self, id):
        self.id = id  # First assignment works

u = User(123)
print(u.id)  # 123

# u.id = 456  # Raises AttributeError
```


### Write-only descriptor

A descriptor that allows writing but raises an error on reading.

```python
class WriteOnly:
    """A write-only descriptor that prevents reading."""
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        raise AttributeError("Cannot read write-only attribute")
    
    def __set__(self, obj, value):
        obj.__dict__[self.name] = value

class SecureLog:
    password = WriteOnly()
    
    def login(self, password):
        self.password = password  # Can write
        # print(self.password)  # Cannot read!

log = SecureLog()
log.login("secret123")  # Works
# print(log.password)  # Raises AttributeError
```

**Practical use: logging sensitive data without exposing it:**

```python
class SecretWriteOnly:
    """Write-only descriptor for sensitive data."""
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        raise AttributeError(f"{self.name} is write-only (sensitive)")
    
    def __set__(self, obj, value):
        # Store with masking
        masked = value[:2] + "*" * (len(value) - 2) if len(value) > 2 else "**"
        obj.__dict__[self.name] = (value, masked)

class CreditCard:
    card_number = SecretWriteOnly()
    
    def __init__(self, number):
        self.card_number = number
    
    def get_masked(self):
        return self.card_number[1]  # Return masked version

card = CreditCard("1234567890123456")
# print(card.card_number)  # Raises AttributeError
print(card.get_masked())  # "12****************"
```


### Read-write descriptor

A descriptor that allows both reading and writing, with optional validation.

```python
class Typed:
    """Read-write descriptor with type validation."""
    
    def __init__(self, expected_type):
        self.expected_type = expected_type
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.expected_type):
            raise TypeError(f"{self.name} must be {self.expected_type.__name__}")
        obj.__dict__[self.name] = value

class Person:
    name = Typed(str)
    age = Typed(int)
    
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 30)
print(p.name)  # "Alice"
print(p.age)   # 30

# p.age = "thirty"  # Raises TypeError
```

**With range validation:**

```python
class Range:
    """Read-write descriptor with range validation."""
    
    def __init__(self, min_value, max_value):
        self.min_value = min_value
        self.max_value = max_value
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if value < self.min_value or value > self.max_value:
            raise ValueError(
                f"{self.name} must be between {self.min_value} and {self.max_value}"
            )
        obj.__dict__[self.name] = value

class Thermometer:
    temperature = Range(-50, 150)
    
    def __init__(self, temperature):
        self.temperature = temperature

t = Thermometer(25)
print(t.temperature)  # 25

# t.temperature = 200  # Raises ValueError
```

**Computed attribute descriptor:**

```python
class Computed:
    """Read-write descriptor for computed attributes."""
    
    def __init__(self, func):
        self.func = func
        self.cache_name = f"_computed_{func.__name__}"
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        # Check cache
        if self.cache_name in obj.__dict__:
            return obj.__dict__[self.cache_name]
        # Compute and cache
        result = self.func(obj)
        obj.__dict__[self.cache_name] = result
        return result
    
    def __set__(self, obj, value):
        # Store in cache
        obj.__dict__[self.cache_name] = value
    
    def __delete__(self, obj):
        # Clear cache
        if self.cache_name in obj.__dict__:
            del obj.__dict__[self.cache_name]

class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    width = Computed(lambda self: self._width)
    height = Computed(lambda self: self._height)
    area = Computed(lambda self: self.width * self.height)

r = Rectangle(5, 10)
print(r.area)  # 50 (computed)

r.width = 7  # Can override computed value
print(r.area)  # 70 (recomputed with new width)
```


***

## Attribute Lookup Overview

Understanding how Python looks up attributes is essential for mastering descriptors.

### Object attributes

Object attributes are stored in `obj.__dict__` (for regular classes):

```python
class MyClass:
    def __init__(self):
        self.instance_attr = "instance value"

obj = MyClass()
print(obj.__dict__)  # {'instance_attr': 'instance value'}
print(obj.instance_attr)  # "instance value"
```

**Key point**: Instance attributes are looked up FIRST in `obj.__dict__`.

### Class attributes

Class attributes are stored in `type(obj).__dict__` (or `MyClass.__dict__`):

```python
class MyClass:
    class_attr = "class value"

obj = MyClass()
print(MyClass.__dict__)  # Contains 'class_attr'
print(obj.class_attr)  # "class value" (looks up in class)
```

Accessing via class vs instance:

```python
print(MyClass.class_attr)  # "class value" (direct class access)
print(obj.class_attr)      # "class value" (instance → class lookup)
```


### Descriptor participation

Descriptors participate in attribute lookup when they're class attributes. The lookup order is:

```python
class DataDescriptor:
    def __get__(self, obj, objtype=None):
        return f"data: {obj.__dict__.get('stored', 'none')}"
    def __set__(self, obj, value):
        obj.__dict__['stored'] = value

class NonDataDescriptor:
    def __get__(self, obj, objtype=None):
        return f"non-data: {obj.__dict__.get('stored', 'none')}"

class MyClass:
    data = DataDescriptor()
    non_data = NonDataDescriptor()

obj = MyClass()

# Case 1: No instance attribute
print(obj.data)       # "data: none"
print(obj.non_data)   # "non-data: none"

# Case 2: Set instance attribute
obj.__dict__['data'] = 'instance data'
obj.__dict__['non_data'] = 'instance non-data'

# Case 3: Access with instance attribute present
print(obj.data)       # "data: none" (data descriptor ignores instance dict!)
print(obj.non_data)   # "instance non-data" (non-data yields to instance dict)
```

Complete lookup flowchart:

```
┌──────────────────────────────────────────────────────────────┐
│              Complete Attribute Lookup Flow                  │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  obj.attr                                                    │
│    │                                                          │
│    ├─► 1. obj.__dict__ contains 'attr'?                      │
│    │     │                                                      │
│    │     ├─► YES:                                             │
│    │     │    ├─► Class has DATA descriptor for 'attr'?       │
│    │     │    │    │                                           │
│    │     │    │    ├─► YES: call DATA.__get__(obj, cls)       │
│    │     │    │    │    (descriptor wins)                     │
│    │     │    │    │                                           │
│    │     │    │    └─► NO: return obj.__dict__['attr']        │
│    │     │    │         (instance wins)                      │
│    │     │    │                                               │
│    │     └─► NO:                                             │
│    │         │                                                 │
│    │         ├─► 2. class.__dict__ contains 'attr'?           │
│    │         │    │                                             │
│    │         │    ├─► YES:                                     │
│    │         │    │    ├─► Is DATA descriptor?                 │
│    │         │    │    │    │                                   │
│    │         │    │    │    ├─► YES: call __get__(obj, cls)    │
│    │         │    │    │    │    (descriptor wins)             │
│    │         │    │    │    │                                   │
│    │         │    │    │    ├─► Is NON-DATA descriptor?        │
│    │         │    │    │    │    │                               │
│    │         │    │    │    │    ├─► YES: check obj.__dict__    │
│    │         │    │    │    │    │    (instance may win)        │
│    │         │    │    │    │    │                               │
│    │         │    │    │    │    └─► Regular value: return it   │
│    │         │    │    │    │                                     │
│    │         │    │    └─► NO: continue to inheritance          │
│    │         │    │                                               │
│    │         │    └─► NO:                                       │
│    │         │         │                                         │
│    │         │         ├─► 3. Check parent classes               │
│    │         │         │    (same logic recursively)             │
│    │         │         │                                         │
│    │         │         └─► 4. Call obj.__getattr__('attr')       │
│    │         │              (if defined)                         │
│    │         │                                                     │
│    │         └─► 5. Raise AttributeError                         │
│    │                                                          │
│    └─► Return value                                           │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```


***

## Examples

### Example 1: Type-safe attributes

```python
class typed_attribute:
    def __init__(self, type_):
        self.type_ = type_
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.type_):
            raise TypeError(f"{self.name} must be {self.type_}")
        obj.__dict__[self.name] = value

class Employee:
    name = typed_attribute(str)
    age = typed_attribute(int)
    salary = typed_attribute(float)
    
    def __init__(self, name, age, salary):
        self.name = name
        self.age = age
        self.salary = salary

emp = Employee("Bob", 35, 75000.0)
print(emp.name)  # "Bob"
print(emp.age)   # 35

# emp.age = "thirty"  # TypeError
```


### Example 2: Lazy computation with caching

```python
class lazy:
    def __init__(self, func):
        self.func = func
        self.cache_name = f"_lazy_{func.__name__}"
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        if self.cache_name in obj.__dict__:
            return obj.__dict__[self.cache_name]
        result = self.func(obj)
        obj.__dict__[self.cache_name] = result
        return result

class Database:
    def __init__(self, connection_string):
        self.connection_string = connection_string
        self._cache = {}
    
    @lazy
    def connection(self):
        print("Connecting to database...")
        return f"Connection({self.connection_string})"
    
    @lazy
    def schema(self):
        print("Fetching schema...")
        return ["users", "orders", "products"]

db = Database("postgresql://localhost")
print(db.connection)  # "Connecting to database..." + Connection
print(db.connection)  # Cached - no connection message
print(db.schema)      # "Fetching schema..." + list
print(db.schema)      # Cached
```


### Example 3: Deprecation warning

```python
import warnings

class deprecated:
    def __init__(self, msg=""):
        self.msg = msg
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        warnings.warn(
            f"{self.name} is deprecated: {self.msg}",
            DeprecationWarning,
            stacklevel=2
        )
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        warnings.warn(
            f"{self.name} is deprecated: {self.msg}",
            DeprecationWarning,
            stacklevel=2
        )
        obj.__dict__[self.name] = value

class LegacyAPI:
    old_method = deprecated("Use new_method() instead")
    
    def __init__(self):
        self.old_method = "legacy value"

api = LegacyAPI()
print(api.old_method)  # Shows deprecation warning
api.old_method = "new value"  # Also shows warning
```


### Example 4: Activity pattern (Observer)

```python
class observe:
    def __init__(self, callback):
        self.callback = callback
    
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        old_value = obj.__dict__.get(self.name)
        obj.__dict__[self.name] = value
        self.callback(obj, self.name, old_value, value)

class Person:
    def on_name_change(person, attr, old, new):
        print(f"Name changed: {old} → {new}")
    
    def on_age_change(person, attr, old, new):
        print(f"Age changed: {old} → {new}")
    
    name = observe(Person.on_name_change)
    age = observe(Person.on_age_change)
    
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 30)
p.name = "Bob"   # Name changed: None → Bob
p.age = 31       # Age changed: None → 31
```


### Example 5: Built-in `property()` as descriptor

```python
# property() is a built-in data descriptor
class Person:
    def __init__(self, name):
        self._name = name
    
    @property
    def name(self):
        """Get name with validation."""
        return self._name
    
    @name.setter
    def name(self, value):
        """Set name with validation."""
        if not isinstance(value, str):
            raise TypeError("name must be a string")
        if not value.strip():
            raise ValueError("name cannot be empty")
        self._name = value

p = Person("Alice")
print(p.name)  # "Alice"
p.name = "Bob"  # Valid
# p.name = ""   # Raises ValueError
```

What `property()` looks like internally:

```python
class Property:
    def __init__(self, fget=None, fset=None, fdel=None, doc=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel
        self.__doc__ = doc
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        if self.fget is None:
            raise AttributeError("unreadable attribute")
        return self.fget(obj)
    
    def __set__(self, obj, value):
        if self.fset is None:
            raise AttributeError("can't set attribute")
        self.fset(obj, value)
    
    def __delete__(self, obj):
        if self.fdel is None:
            raise AttributeError("can't delete attribute")
        self.fdel(obj)
    
    def setter(self, fset):
        return type(self)(self.fget, fset, self.fdel, self.__doc__)
    
    def deleter(self, fdel):
        return type(self)(self.fget, self.fset, fdel, self.__doc__)
```


***

## Best Practices

1. **Use `__set_name__` for attribute names**
    - Automatically receive the attribute name when assigned to a class
    - Avoid hardcoding names
```python
class Valid:
    def __set_name__(self, owner, name):
        self.name = name
```

2. **Store data in `obj.__dict__`**
    - Don't use instance attributes directly (causes recursion)
    - Use `obj.__dict__[self.name] = value`
3. **Handle `obj is None` correctly**
    - When accessed via class, `obj` is `None`
    - Decide whether to return descriptor itself or raise error
```python
def __get__(self, obj, objtype=None):
    if obj is None:
        return self  # or raise, or return class-level value
    return obj.__dict__.get(self.name)
```

4. **Choose data vs non-data intentionally**
    - Data descriptor: need validation, computed values, persistence
    - Non-data descriptor: methods, simple read-only access
5. **Document descriptor behavior**
    - Clearly state what happens on read/write/delete
    - Document any side effects or exceptions
6. **Use descriptors for framework code**
    - ORMs, serializers, validation frameworks benefit greatly
    - Avoid overusing in simple application code
7. **Test class vs instance access**
    - Always test `obj.attr` and `MyClass.attr`
    - Verify behavior in both cases

***

## Common Mistakes

### Mistake 1: Infinite recursion

```python
# WRONG - infinite recursion!
class BadDescriptor:
    def __get__(self, obj, objtype=None):
        return obj.name  # This calls __get__ again!
    
    def __set__(self, obj, value):
        obj.name = value  # This calls __set__ again!

# RIGHT - use __dict__ directly
class GoodDescriptor:
    def __set_name__(self, owner, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        obj.__dict__[self.name] = value
```


### Mistake 2: Not handling `obj is None`

```python
# WRONG - crashes when accessed via class
class BrokenDescriptor:
    def __get__(self, obj, objtype=None):
        return obj.__dict__[self.name]  # obj is None!

# RIGHT
class FixedDescriptor:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
```


### Mistake 3: Wrong descriptor type

```python
# WRONG - instance attribute overrides this non-data descriptor
class NonData:
    def __get__(self, obj, objtype=None):
        return "value"

class MyClass:
    attr = NonData()

obj = MyClass()
obj.__dict__['attr'] = 'instance'
print(obj.attr)  # 'instance' (non-data yields to instance)

# RIGHT - use data descriptor if you want to prevent override
class Data:
    def __get__(self, obj, objtype=None):
        return "value"
    def __set__(self, obj, value):
        pass

class MyClass2:
    attr = Data()

obj2 = MyClass2()
obj2.__dict__['attr'] = 'instance'
print(obj2.attr)  # 'value' (data descriptor wins)
```


### Mistake 4: Assigning descriptor to instance

```python
# WRONG - descriptor must be class attribute
class MyClass:
    def __init__(self):
        self.attr = MyDescriptor()  # Instance attribute, not a descriptor!

# RIGHT
class MyClass:
    attr = MyDescriptor()  # Class attribute

obj = MyClass()
```


### Mistake 5: Not validating in `__set__`

```python
# WRONG - no validation
class BadValidator:
    def __set__(self, obj, value):
        obj.__dict__[self.name] = value  # Accepts anything!

# RIGHT
class GoodValidator:
    def __set__(self, obj, value):
        if not isinstance(value, int):
            raise TypeError("Must be int")
        obj.__dict__[self.name] = value
```


***

## Exercises

### Exercise 1: Basic read-only

Create a `ReadOnly` descriptor that stores a value per instance and prevents modification after initial set.

```python
class ReadOnly:
    # Your implementation here
    pass

class Config:
    version = ReadOnly()
    
    def __init__(self, version):
        self.version = version

c = Config("1.0")
print(c.version)  # "1.0"
# c.version = "2.0"  # Should raise AttributeError
```


### Exercise 2: Type validator

Create a `TypeCheck` descriptor that validates types and provides a default value.

```python
class TypeCheck:
    # Your implementation here
    pass

class Point:
    x = TypeCheck(int, 0)
    y = TypeCheck(int, 0)
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(3, 4)
print(p.x, p.y)  # 3, 4
# p.x = "three"  # Should raise TypeError
```


### Exercise 3: Bounded attribute

Create a `Bounded` descriptor that constrains values to a range.

```python
class Bounded:
    # Your implementation with min, max parameters
    pass

class Voltage:
    level = Bounded(0, 100)
    
    def __init__(self, level):
        self.level = level

v = Voltage(50)
print(v.level)  # 50
# v.level = 150  # Should raise ValueError
```


### Exercise 4: Counting descriptor

Create a `Counter` descriptor that tracks how many times an attribute is accessed.

```python
class Counter:
    # Your implementation
    pass

class Website:
    hits = Counter()
    
    def __init__(self):
        self.hits = 0
    
    def visit(self):
        self.hits += 1

w = Website()
w.visit()
w.visit()
print(w.hits)  # Should show 2 (and counter should be 3 due to print access)
```


### Exercise 5: Normalizer

Create a `Normalize` descriptor that automatically normalizes string values (lowercase, strip whitespace).

```python
class Normalize:
    # Your implementation
    pass

class User:
    username = Normalize()
    email = Normalize()
    
    def __init__(self, username, email):
        self.username = username
        self.email = email

u = User("  JOHN  ", "JOHN@EMAIL.COM")
print(u.username)  # "john"
print(u.email)     # "john@email.com"
```


### Exercise 6: Debug descriptor

Create a `Debug` descriptor that logs all attribute access.

```python
class Debug:
    # Your implementation with print logging
    pass

class Cart:
    items = Debug()
    
    def __init__(self):
        self.items = []

c = Cart()
c.items = [1, 2, 3]
print(c.items)
```


### Exercise 7: Combine descriptors

Create a descriptor that combines type checking and range validation.

```python
class TypedRange:
    # Your implementation combining TypeCheck and Bounded
    pass

class Score:
    value = TypedRange(int, 0, 100)
```


***

## Interview Questions

### Question 1: Explain the descriptor protocol

**Q:** What is the descriptor protocol in Python? What methods does it include, and when are they called?

**A:** The descriptor protocol consists of three methods: `__get__()`, `__set__()`, and `__delete__()`. `__get__()` is called when reading an attribute, `__set__()` when writing, and `__delete__()` when deleting. They're called automatically when a descriptor object is assigned as a class attribute and an instance accesses that attribute.

### Question 2: Data vs non-data descriptors

**Q:** What's the difference between data and non-data descriptors? How does this affect attribute lookup priority?

**A:** Data descriptors implement `__set__()` or `__delete__()` (in addition to `__get__()`), while non-data descriptors only implement `__get__()`. Data descriptors have higher priority: they cannot be overridden by instance attributes (`obj.__dict__`). Non-data descriptors can be overridden by instance attributes.

### Question 3: Why does `property()` work?

**Q:** How does Python's `property()` decorator work internally?

**A:** `property()` is a built-in data descriptor. It stores getter, setter, and deleter functions, and implements `__get__()`, `__set__()`, and `__delete__()` to call these functions when the attribute is accessed, assigned, or deleted.

### Question 4: Descriptor lifetime

**Q:** When is a descriptor created, and when does it get destroyed?

**A:** A descriptor instance is typically created when the class is defined (at class definition time). The descriptor lives as a class attribute and is destroyed when the class is destroyed. The descriptor instance itself is shared across all instances of the class.

### Question 5: Implementing read-only

**Q:** How would you implement a read-only attribute using descriptors?

**A:** Create a descriptor with `__get__()` but no `__set__()`. In `__set__()`, raise `AttributeError`. Actually, omit `__set__()` entirely - Python will automatically raise `AttributeError` when trying to set a descriptor without `__set__()`.

### Question 6: Descriptor with instance storage

**Q:** How do you store per-instance data in a descriptor without causing infinite recursion?

**A:** Store data in `obj.__dict__[self.name]` instead of `obj.name`. This avoids triggering the descriptor's `__get__()`/`__set__()` again. Use `__set_name__()` to capture the attribute name.

### Question 7: Accessing via class vs instance

**Q:** What happens when you access a descriptor via the class (`MyClass.attr`) vs an instance (`obj.attr`)?

**A:** When accessed via instance, `__get__(obj, type(obj))` is called with the instance. When accessed via class, `__get__(None, MyClass)` is called with `obj=None`. Descriptors should handle this case appropriately.

### Question 8: Real-world use cases

**Q:** Where are descriptors commonly used in real Python code?

**A:** Descriptors are used in:

- `property()` decorator
- ORM field definitions (SQLAlchemy, Django)
- Validation frameworks (Pydantic)
- `functools.lru_cache`, `functools.cached_property`
- API serialization (marshmallow)
- Dependency injection frameworks


### Question 9: Descriptor inheritance

**Q:** How do descriptors behave with class inheritance?

**A:** Descriptors are found through the normal inheritance mechanism. When accessing `obj.attr`, Python checks the class and all parent classes. The first descriptor found is used. Data descriptors in parent classes work the same as in the child class.

### Question 10: Performance considerations

**Q:** Are there performance concerns with using descriptors?

**A:** Yes. Each attribute access through a descriptor requires a method call, which is slower than direct dictionary access. For high-performance code, consider alternatives. However, descriptors are essential for clean, reusable validation and framework code.

***

## Summary

**Python descriptors** are objects that implement the descriptor protocol (`__get__`, `__set__`, `__delete__`) and customize attribute access for class instances.

### Key takeaways:

1. **Descriptor protocol**: Three methods control attribute access:
    - `__get__(obj, objtype)` → read
    - `__set__(obj, value)` → write
    - `__delete__(obj)` → delete
2. **Two types**:
    - **Data descriptors**: Have `__set__` or `__delete__` → higher priority
    - **Non-data descriptors**: Only `__get__` → lower priority
3. **Lookup priority**:

```
instance __dict__ → data descriptor → non-data descriptor → class attr
```

4. **Best practices**:
    - Use `__set_name__` to get attribute names automatically
    - Store data in `obj.__dict__[name]` to avoid recursion
    - Handle `obj is None` for class-level access
5. **Common uses**:
    - `property()` decorator
    - Type validation
    - Lazy computation with caching
    - Read-only/write-only attributes
    - ORM fields and framework building

Descriptors are fundamental to Python's object model and power many built-in features. Understanding them unlocks the ability to create elegant, reusable attribute management code.

***

**Next part**: Part 2 will cover advanced topics including descriptor composition, metaclasses with descriptors, descriptor chains, and real-world framework patterns.

