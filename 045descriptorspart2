<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Descriptors — Part 2: Attribute Lookup and Mechanics

## Table of Contents

1. [Python Attribute Resolution](#python-attribute-resolution)
    - How attribute access works
    - Lookup order
    - Instance dictionaries
    - Class dictionaries
    - Inheritance lookup
2. [Descriptor Precedence Rules](#descriptor-precedence-rules)
    - Data descriptor precedence
    - Instance attribute precedence
    - Non-data descriptor precedence
3. [object.__getattribute__()](#objectgetattribute)
    - Internal behavior
    - Descriptor interaction
4. [__getattr__()](#getattr)
    - Difference from __getattribute__
    - Descriptor interaction
5. [Class Attribute Access](#class-attribute-access)
    - Access through class
    - Access through instance
6. [Method Binding](#method-binding)
    - Functions as descriptors
    - Bound methods
    - Unbound methods
7. [How Methods Actually Work](#how-methods-actually-work)
    - Function objects
    - Method objects
    - Automatic self binding
8. [Deep Attribute Resolution Examples](#deep-attribute-resolution-examples)
9. [Debugging Descriptor Behavior](#debugging-descriptor-behavior)
10. [Common Pitfalls](#common-pitfalls)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Python Attribute Resolution

### How attribute access works

When you access an attribute using `obj.attribute`, Python follows a precise lookup chain called the **attribute resolution protocol**. This process is governed by the `object.__getattribute__()` method, which implements the descriptor protocol behind the scenes.

The lookup happens in this order:

1. Check if the attribute exists in the class's `__dict__` (or its parent classes' `__dict__`)
2. If found in class dict, check if it's a **data descriptor** (has `__set__` or `__delete__`)
3. If data descriptor found, call its `__get__()` method
4. Otherwise, check if the attribute exists in the instance's `__dict__`
5. If found in instance dict, return the value
6. If not found in instance dict, check for **non-data descriptor** (only has `__get__`)
7. If non-data descriptor found, call its `__get__()` method
8. Otherwise, raise `AttributeError`

### Lookup order

The complete attribute lookup order for `instance.attr`:

```
1. Class __dict__ (and __mro__ for inheritance)
   ├─ Data descriptors (have __set__ or __delete__) → call __get__()
   ├─ Non-data descriptors (only __get__) → call __get__()
   └─ Regular attributes → return value

2. Instance __dict__
   └─ Regular attributes → return value

3. Raise AttributeError if not found
```

**Key insight**: Data descriptors override instance attributes, but non-data descriptors do not.

### Instance dictionaries

Every Python object that supports attribute assignment has an `__dict__` attribute (unless `__slots__` is defined):

```python
class Person:
    def __init__(self, name):
        self.name = name  # Stored in instance __dict__

p = Person("Alice")
print(p.__dict__)  # {'name': 'Alice'}
print(p.name)      # 'Alice' - looked up in instance __dict__
```

The instance dictionary stores **instance attributes** only, not class attributes or methods.

### Class dictionaries

Classes also have a `__dict__` that stores:

- Class attributes
- Methods (which are function objects)
- Descriptors

```python
class Person:
    species = "Human"  # Class attribute
    
    def greet(self):   # Method (function object)
        return "Hello"

print(Person.__dict__["species"])  # 'Human'
print(Person.__dict__["greet"])    # function object
```

Methods are stored as **function objects** in the class dictionary. When accessed through an instance, they become **bound methods** via the descriptor protocol.

### Inheritance lookup

When an attribute isn found in the instance's class, Python searches through the **Method Resolution Order (MRO)**:

```python
class Animal:
    def speak(self):
        return "Animal sound"

class Dog(Animal):
    def speak(self):
        return "Bark"

dog = Dog()
print(dog.speak())  # 'Bark' - found in Dog class first
```

The MRO is stored in `__mro__`:

```python
print(Dog.__mro__)  
# (<class 'Dog'>, <class 'Animal'>, <class 'object'>)
```

Python searches each class in MRO order until it finds the attribute or raises `AttributeError`.

***

## Descriptor Precedence Rules

The precedence rules are the heart of descriptor behavior. Understanding these is critical for mastering Python attributes.

### Data descriptor precedence

**Data descriptors** (have `__set__` or `__delete__`) have the **highest priority**:

```python
class DataDescriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor value"
    
    def __set__(self, obj, value):
        print(f"Setting {value}")

class MyClass:
    attr = DataDescriptor()

obj = MyClass()
obj.__dict__["attr"] = "instance value"  # Can set in __dict__

print(obj.attr)  # 'descriptor value' - descriptor wins!
```

**Rule**: Data descriptor `__get__()` > instance `__dict__`

### Instance attribute precedence

Instance attributes only win when there's **no data descriptor**:

```python
class NonDataDescriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor value"

class MyClass:
    attr = NonDataDescriptor()

obj = MyClass()
obj.__dict__["attr"] = "instance value"

print(obj.attr)  # 'instance value' - instance wins!
```

**Rule**: Instance `__dict__` > non-data descriptor `__get__()`

### Non-data descriptor precedence

**Non-data descriptors** (only have `__get__`) have the **lowest priority**:

```python
class OnlyGet:
    def __get__(self, obj, objtype=None):
        return "from descriptor"

class MyClass:
    attr = OnlyGet()

obj = MyClass()
print(obj.attr)  # 'from descriptor'
```

But if an instance attribute exists:

```python
obj.__dict__["attr"] = "from instance"
print(obj.attr)  # 'from instance' - instance wins!
```

**Summary table**:


| Scenario | Priority Order |
| :-- | :-- |
| Data descriptor exists | Data descriptor > instance `__dict__` > non-data descriptor |
| Only non-data descriptor | Instance `__dict__` > non-data descriptor |
| No descriptor | Instance `__dict__` > class attribute |


***

## object.__getattribute__()

### Internal behavior

`object.__getattribute__()` is the **builtin method** that implements attribute access. It's called automatically for every `obj.attr` access:

```python
class MyClass:
    attr = 42

obj = MyClass()
obj.__dict__["attr"] = 100

# This calls object.__getattribute__(obj, "attr")
print(obj.attr)  # 100
```

You can call it explicitly:

```python
print(object.__getattribute__(obj, "attr"))  # 100
```


### Descriptor interaction

`__getattribute__()` is the **orchestrator** of descriptor protocol:

1. It searches the class hierarchy (MRO)
2. For each attribute found, it checks if it's a descriptor
3. If data descriptor → calls `descriptor.__get__(obj, type)`
4. If not found in class → checks instance `__dict__`
5. If not found in instance → checks for non-data descriptor
6. If non-data descriptor → calls `descriptor.__get__(obj, type)`
7. Otherwise → raises `AttributeError`

**Critical point**: When you override `__getattribute__()` in a class, you **bypass** the normal descriptor protocol unless you explicitly call it:

```python
class MyClass:
    def __getattribute__(self, name):
        # This bypasses descriptors!
        if name == "attr":
            return "custom"
        # Must call parent to get normal behavior:
        return object.__getattribute__(self, name)

class Descriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor"

MyClass.attr = Descriptor()

obj = MyClass()
print(obj.attr)  # 'custom' - our override wins!
```


***

## __getattr__()

### Difference from __getattribute__

`__getattr__()` is a **fallback** method called **only when** the attribute is not found through normal lookup:


| Method | When called | Purpose |
| :-- | :-- | :-- |
| `__getattribute__()` | Always (every attribute access) | Primary attribute lookup |
| `__getattr__()` | Only when attribute not found | Fallback / dynamic attributes |

```python
class MyClass:
    def __getattribute__(self, name):
        print(f"__getattribute__ called for {name}")
        return object.__getattribute__(self, name)
    
    def __getattr__(self, name):
        print(f"__getattr__ called for {name}")
        return f"default_{name}"

obj = MyClass()
obj.__dict__["existing"] = "value"

print(obj.existing)  # __getattribute__ only, returns "value"
print(obj.nonexistent)  # __getattribute__ then __getattr__, returns "default_nonexistent"
```


### Descriptor interaction

`__getattr__()` is **NOT called** if a descriptor is found:

```python
class Descriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor value"

class MyClass:
    attr = Descriptor()
    
    def __getattr__(self, name):
        return f"default_{name}"

obj = MyClass()
print(obj.attr)  # 'descriptor value' - __getattr__ NOT called!
```

But `__getattr__()` is called if descriptor lookup fails:

```python
class MyClass:
    def __getattr__(self, name):
        return f"default_{name}"

obj = MyClass()
print(obj.attr)  # 'default_attr' - __getattr__ called
```

**Key difference**: `__getattribute__()` intercepts **all** access (including descriptors), while `__getattr__()` is only a **fallback** after normal lookup fails.

***

## Class Attribute Access

### Access through class

When accessing `Class.attr` (not `instance.attr`):

```python
class Descriptor:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return "accessed through class"
        return f"accessed through instance: {obj}"

class MyClass:
    attr = Descriptor()

print(MyClass.attr)  # 'accessed through class'
obj = MyClass()
print(obj.attr)      # 'accessed through instance: <MyClass object>'
```

**Important**: When accessed through class, `obj` is `None` in `__get__()`.

### Access through instance

When accessing `instance.attr`:

```python
class MyClass:
    attr = 42

obj = MyClass()
print(obj.attr)  # 42 - looks up in class __dict__
```

The instance `__dict__` is checked **after** the class `__dict__` (unless data descriptor exists).

***

## Method Binding

### Functions as descriptors

**All functions in classes are non-data descriptors**. They have only `__get__()`, not `__set__()` or `__delete__()`:

```python
class MyClass:
    def method(self):
        return "hello"

print(type(MyClass.__dict__["method"]))  # 'function'
print(hasattr(MyClass.__dict__["method"], "__get__"))  # True
print(hasattr(MyClass.__dict__["method"], "__set__"))  # False
```

Functions implement `__get__()` to create **bound methods**.

### Bound methods

When you access a method through an instance:

```python
class MyClass:
    def method(self):
        return f"self = {self}"

obj = MyClass()
bound_method = obj.method
print(type(bound_method))  # 'method'
print(bound_method())      # 'self = <MyClass object>'
```

Python automatically binds `obj` to `self`:

```python
# This is what happens internally:
bound_method = obj.method
bound_method()  # equivalent to MyClass.method(obj)
```


### Unbound methods

In Python 3, **unbound methods don't exist** as a separate type. Accessing through class gives the function:

```python
class MyClass:
    def method(self):
        return "hello"

print(type(MyClass.method))  # 'function' (not 'method')
# MyClass.method()  # Error! needs self argument
MyClass.method(MyClass())  # Works: manually pass self
```

In Python 2, `MyClass.method` returned an "unbound method" object, but this was removed in Python 3.

***

## How Methods Actually Work

### Function objects

Functions are ordinary Python objects:

```python
def my_func(x):
    return x * 2

print(type(my_func))  # 'function'
print(my_func.__get__)  # descriptor for binding
```

Functions have these descriptor attributes:

- `__get__()` - creates bound methods
- `__call__()` - allows calling the function
- `__dict__()` - function's own attribute dictionary


### Method objects

When a function is bound to an instance, it becomes a **method object**:

```python
class MyClass:
    def method(self):
        return self

obj = MyClass()
method_obj = obj.method

print(type(method_obj))  # 'method'
print(method_obj.__self__)  # <MyClass object> - the bound instance
print(method_obj.__func__)  # function object - the original function
```

The method object wraps:

- `__self__`: the instance it's bound to
- `__func__`: the original function


### Automatic self binding

The `__get__()` implementation for functions:

```python
# Conceptual implementation (simplified):
class Function:
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self  # Access through class
        return Method(self, obj)  # Access through instance

class Method:
    def __init__(self, func, obj):
        self.__func__ = func
        self.__self__ = obj
    
    def __call__(self, *args):
        return self.__func__(self.__self__, *args)
```

When you call `obj.method()`:

1. `obj.method` triggers `Function.__get__(obj, type)` → returns `Method(func, obj)`
2. `Method.__call__(*args)` executes → calls `func(obj, *args)`

***

## Deep Attribute Resolution Examples

### Example 1: Data descriptor vs instance attribute

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        return "data descriptor"
    
    def __set__(self, obj, value):
        print(f"Setting to {value}")

class MyClass:
    attr = DataDesc()

obj = MyClass()
obj.__dict__["attr"] = "instance value"

print(obj.attr)  # 'data descriptor' - descriptor wins!
obj.attr = "new"  # Calls DataDesc.__set__()
```

**Step-by-step**:

1. `obj.attr` → call `object.__getattribute__(obj, "attr")`
2. Search `MyClass.__dict__` → found `attr = DataDesc()`
3. Check if data descriptor → yes (has `__set__`)
4. Call `DataDesc.__get__(obj, MyClass)` → returns "data descriptor"
5. Instance `__dict__["attr"]` is **ignored**

### Example 2: Non-data descriptor vs instance attribute

```python
class NonDataDesc:
    def __get__(self, obj, objtype=None):
        return "non-data descriptor"

class MyClass:
    attr = NonDataDesc()

obj = MyClass()
obj.__dict__["attr"] = "instance value"

print(obj.attr)  # 'instance value' - instance wins!
```

**Step-by-step**:

1. `obj.attr` → call `object.__getattribute__(obj, "attr")`
2. Search `MyClass.__dict__` → found `attr = NonDataDesc()`
3. Check if data descriptor → no (only `__get__`)
4. Search `obj.__dict__` → found `attr = "instance value"`
5. Return "instance value"

### Example 3: Inheritance with descriptors

```python
class Base:
    attr = "base value"

class Descriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor value"

class Child(Base):
    attr = Descriptor()

obj = Child()
print(obj.attr)  # 'descriptor value' - Child's descriptor wins
```

**Step-by-step**:

1. Search `Child.__dict__` → found `attr = Descriptor()`
2. It's a non-data descriptor
3. Check `obj.__dict__` → not found
4. Call `Descriptor.__get__(obj, Child)` → returns "descriptor value"

### Example 4: Multiple inheritance with descriptors

```python
class A:
    attr = "from A"

class B:
    def __get__(self, obj, objtype=None):
        return "from B"

class C(A, B):
    pass

obj = C()
print(obj.attr)  # 'from A' - A comes before B in MRO
```

**MRO**: `C → A → B → object`

```python
print(C.__mro__)  # [C, A, B, object]
```

A's regular attribute is found before B's descriptor.

### Example 5: Data descriptor in parent, instance in child

```python
class Parent:
    attr = DataDesc()

class Child(Parent):
    pass

obj = Child()
obj.__dict__["attr"] = "child instance"

print(obj.attr)  # 'data descriptor' - parent's data descriptor wins
```


### Example 6: Method (function descriptor)

```python
class MyClass:
    def method(self):
        return f"self = {self}"

obj = MyClass()

# Access through instance
bound = obj.method
print(type(bound))  # 'method'
print(bound())      # 'self = <MyClass object>'

# Access through class
func = MyClass.method
print(type(func))   # 'function'
print(func(obj))    # 'self = <MyClass object>'
```

**Step-by-step for `obj.method()`**:

1. `obj.method` → `object.__getattribute__(obj, "method")`
2. Search `MyClass.__dict__` → found `method = function`
3. It's a non-data descriptor (function has `__get__`)
4. Check `obj.__dict__` → not found
5. Call `function.__get__(obj, MyClass)` → returns `Method(function, obj)`
6. Call `Method.__call__()` → executes `function(obj)`

***

## Debugging Descriptor Behavior

### Use `__getattribute__()` tracing

```python
class Tracer:
    def __getattribute__(self, name):
        print(f"Getting {name}")
        try:
            value = object.__getattribute__(self, name)
            print(f"  Found: {value} (type: {type(value).__name__})")
            
            # Check if descriptor
            if hasattr(value, "__get__"):
                print(f"  Is descriptor: has __get__")
                if hasattr(value, "__set__"):
                    print(f"  Data descriptor: has __set__")
                else:
                    print(f"  Non-data descriptor: no __set__")
            
            return value
        except AttributeError:
            print(f"  Not found")
            raise

class MyClass(Tracer):
    attr = 42
    
    def method(self):
        return "hello"

obj = MyClass()
obj.__dict__["extra"] = "instance"

print(obj.attr)
print(obj.method)
print(obj.extra)
print(obj.nonexistent)
```


### Inspect dictionaries directly

```python
class MyClass:
    attr = 42

obj = MyClass()

print("Class dict:", MyClass.__dict__["attr"])
print("Instance dict:", obj.__dict__)

# Check if descriptor
import types
print("Is descriptor:", isinstance(MyClass.__dict__["attr"], types.DescriptorType))
```


### Use `inspect` module

```python
import inspect

class MyClass:
    attr = 42
    def method(self): pass

print(inspect.ismethod(MyClass.method))  # False (function)
print(inspect.ismethod(MyClass().method))  # True (bound method)
print(inspect.isfunction(MyClass.method))  # True
```


***

## Common Pitfalls

### Pitfall 1: Assuming instance attributes override everything

```python
# WRONG: Thinking this will override descriptor
class Descriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor"
    def __set__(self, obj, value):
        pass

class MyClass:
    attr = Descriptor()

obj = MyClass()
obj.__dict__["attr"] = "instance"  # Set in __dict__
print(obj.attr)  # 'descriptor' - data descriptor wins!
```


### Pitfall 2: Forgetting `obj is None` for class access

```python
class Descriptor:
    def __get__(self, obj, objtype=None):
        # obj is None when accessed through class!
        return obj

class MyClass:
    attr = Descriptor()

print(MyClass.attr)  # None (not an error!)
print(MyClass().attr)  # <MyClass object>
```


### Pitfall 3: Overriding `__getattribute__()` without calling parent

```python
# WRONG: This breaks descriptor protocol
class MyClass:
    def __getattribute__(self, name):
        return "always this"  # Never calls parent!

class Descriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor"

MyClass.attr = Descriptor()
print(MyClass().attr)  # 'always this' - descriptor ignored!
```


### Pitfall 4: Confusing `__getattr__()` with `__getattribute__()`

```python
class MyClass:
    def __getattr__(self, name):  # Wrong method!
        return "fallback"
    
    attr = 42

obj = MyClass()
print(obj.attr)  # 42 - __getattr__ NOT called for existing attributes
```


### Pitfall 5: Not understanding method binding

```python
class MyClass:
    def method(self):
        return self

obj = MyClass()
method = obj.method

# Calling without parentheses
print(method)  # <bound method MyClass.method of ...>

# Forgot to pass self when calling through class
print(MyClass.method())  # Error! needs self
```


***

## Exercises

### Exercise 1: Simple Descriptor

Create a descriptor that validates age (must be 0-120):

```python
# Your code here
class AgeDescriptor:
    pass

class Person:
    age = AgeDescriptor()

p = Person()
p.age = 25  # Should work
p.age = 150  # Should raise ValueError
```


### Exercise 2: Data vs Non-data

Create both a data descriptor and non-data descriptor, then demonstrate the precedence:

```python
# Your code here
```


### Exercise 3: Inheritance Chain

```python
class Base:
    attr = "base"

class Middle(Base):
    pass

class Child(Middle):
    attr = "child"

obj = Child()
print(obj.attr)  # What?

# Now add a descriptor to Middle
# What changes?
```


### Exercise 4: Method Inspector

Create a descriptor that logs all method calls:

```python
# Your code here
class MethodLogger:
    pass
```


### Exercise 5: Custom `__getattribute__`

Override `__getattribute__()` to add prefix to all attribute names:

```python
# Your code here - careful to call parent!
class Prefixed:
    pass
```


***

## Interview Questions

### Question 1: Descriptor Precedence

**Q**: What's the output?

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        return "data"
    def __set__(self, obj, value):
        pass

class NonDataDesc:
    def __get__(self, obj, objtype=None):
        return "non-data"

class MyClass:
    attr = DataDesc()

obj = MyClass()
obj.__dict__["attr"] = "instance"
print(obj.attr)
```

**A**: `"data"` - data descriptor overrides instance attribute.

### Question 2: Method Binding

**Q**: Explain what happens when you call `obj.method()` on a class method.

**A**:

1. Attribute lookup finds `method` in class `__dict__` as a function
2. Function's `__get__(obj, type)` creates a `Method` object bound to `obj`
3. Calling `Method.__call__()` executes `function(obj, *args)`
4. `self` is automatically bound to `obj`

### Question 3: `__getattr__` vs `__getattribute__`

**Q**: When is each called?

**A**:

- `__getattribute__()`: Always called for every attribute access
- `__getattr__()`: Only called when attribute not found through normal lookup


### Question 4: Data vs Non-data

**Q**: What distinguishes them and why does it matter?

**A**:

- Data descriptor: has `__set__` or `__delete__`
- Non-data descriptor: only has `__get__`
- Data descriptors override instance attributes; non-data don't


### Question 5: Class vs Instance Access

**Q**: What's `obj` in `__get__(obj, objtype)` when accessing through class?

**A**: `obj` is `None` when accessed through class (`Class.attr`).

### Question 6: Breaking Descriptors

**Q**: What happens if you override `__getattribute__()` without calling `object.__getattribute__()`?

**A**: Descriptor protocol is bypassed; descriptors won't work.

***

## Summary

Python's attribute resolution is a **precise, ordered protocol** governed by `object.__getattribute__()`:

### Key Rules

1. **Lookup order**: Class `__dict__` (MRO) → Instance `__dict__`
2. **Data descriptors** (have `__set__`/`__delete__`): Override instance attributes
3. **Non-data descriptors** (only `__get__`): Don't override instance attributes
4. **Methods** are non-data descriptors that create bound methods via `__get__()`

### Precedence Hierarchy

```
Data descriptor.__get__() 
    > instance.__dict__
    > non-data descriptor.__get__()
    > class attribute
```


### Critical Distinctions

| Concept | Difference |
| :-- | :-- |
| `__getattribute__()` vs `__getattr__()` | Primary vs fallback |
| Data vs non-data descriptor | `__set__`/`__delete__` presence |
| Class vs instance access | `obj is None` for class access |
| Function vs method | Method is bound function |

### Mental Model

Think of attribute access as a **filter chain**:

1. Search class hierarchy (MRO)
2. If descriptor found → call its `__get__()`
3. If not in class → check instance `__dict__`
4. If still not found → check for non-data descriptor
5. If nothing → `AttributeError`

Mastering descriptors means understanding this **exact order** and when each rule applies.

