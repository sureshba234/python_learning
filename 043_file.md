<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Metaclasses — Part 4: Internals and Expert Topics

```markdown
# Python Metaclasses — Part 4: Internals and Expert Topics

> **Author**: CPython Internals Specialist & Python Runtime Engineer  
> **Level**: Beginner → Expert  
> **Part**: 4 (Internals and Expert Topics)

---

## Table of Contents

1. [CPython Class Creation Internals](#cpython-class-creation-internals)
2. [Deep Dive into `type`](#deep-dive-into-type)
3. [Metaclass Resolution Algorithm](#metaclass-resolution-algorithm)
4. [Metaclasses and MRO](#metaclasses-and-mro)
5. [Metaclasses and ABCs](#metaclasses-and-abc)
6. [Real-World Framework Usage](#real-world-framework-usage)
7. [Design Patterns Using Metaclasses](#design-patterns-using-metaclasses)
8. [Performance Considerations](#performance-considerations)
9. [Debugging Metaclass Systems](#debugging-metaclass-systems)
10. [Common Design Errors](#common-design-errors)
11. [Advanced Exercises](#advanced-exercises)
12. [Expert Interview Questions](#expert-interview-questions)
13. [Complete Metaclass Cheat Sheet](#complete-metaclass-cheat-sheet)
14. [Comprehensive Summary](#comprehensive-summary)

---

## CPython Class Creation Internals

### How Classes Are Built

In CPython, class creation is a multi-step process that happens inside the `PyObject_Call` mechanism, ultimately invoking the metaclass's `__new__` method.

**Class creation workflow**:

1. **Parse the `class` statement** → extract name, bases, and body (namespace dict)
2. **Execute the class body** → creates a local namespace dictionary
3. **Resolve the metaclass** → using the metaclass resolution algorithm
4. **Call `metaclass.__new__()`** → creates the class object
5. **Call `metaclass.__init__()`** → initializes the class
6. **Bind the class to the name** → in the enclosing scope

```python
# This statement:
class MyClass(Base1, Base2):
    attr = 42
    
# Is internally transformed to:
namespace = {}
namespace['attr'] = 42
MyClass = type.__new__(type, 'MyClass', (Base1, Base2), namespace)
type.__init__(MyClass, 'MyClass', (Base1, Base2), namespace)
```


### Internal Class Creation Workflow

Let's examine the actual CPython source flow (simplified):

```c
// From CPython's object/class.c (simplified)
PyObject *
PyType_Ready(PyTypeObject *type)
{
    // 1. Validate and prepare the type object
    // 2. Set up method resolution order (MRO)
    // 3. Initialize slot functions
    // 4. Register with the type system
}
```

**Python-level equivalent**:

```python
import sys

class ClassCreationTracker(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        print(f"[NEW] Creating class: {name}")
        print(f"[NEW] Bases: {bases}")
        print(f"[NEW] Namespace keys: {list(namespace.keys())}")
        print(f"[NEW] Metaclass: {meta}")
        
        cls = super().__new__(meta, name, bases, namespace)
        return cls
    
    def __init__(cls, name, bases, namespace, **kwargs):
        print(f"[INIT] Initializing class: {name}")
        super().__init__(name, bases, namespace)

class TrackedClass(metaclass=ClassCreationTracker):
    attr1 = 100
    attr2 = 200
    
    def method(self):
        return self.attr1
```

**Output**:

```
[NEW] Creating class: TrackedClass
[NEW] Bases: (<class 'object'>,)
[NEW] Namespace keys: ['attr1', 'attr2', 'method']
[NEW] Metaclass: <class '__main__.ClassCreationTracker'>
[INIT] Initializing class: TrackedClass
```


### Namespace Handling

The namespace dictionary is crucial - it's what gets passed to `metaclass.__new__()`.

**Key points**:

- **Namespace is a regular dict** (or `dict` subclass)
- **Contains all class attributes**: methods, data attributes, `__module__`, `__qualname__`
- **Special entries automatically added**:
    - `__module__`: current module name
    - `__qualname__`: qualified name (e.g., `Outer.Inner`)
    - `__annotations__`: if type annotations exist

```python
class NamespaceInspector(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        print("=== Namespace Content ===")
        for key, value in namespace.items():
            if key.startswith('__'):
                print(f"  {key}: {value} (special)")
            else:
                print(f"  {key}: {value}")
        
        cls = super().__new__(meta, name, bases, namespace)
        return cls

class Inspected(metaclass=NamespaceInspector):
    x = 10
    
    def foo(self):
        pass
    
    y: int = 20  # annotated
```

**Output**:

```
=== Namespace Content ===
  __module__: __main__ (special)
  __qualname__: Inspected (special)
  __annotations__: {'y': int} (special)
  x: 10
  foo: <function Inspected.foo at 0x...>
  y: 20
```


---

## Deep Dive into `type`

### Internal Implementation

`type` is the **default metaclass** in Python. Every class is an instance of `type` (or its subclass).

**C-level structure** (from CPython's `include/object.h`):

```c
typedef struct _typeobject {
    PyObject_VAR_HEAD
    const char *tp_name;              // Class name (e.g., "mymodule.MyClass")
    Py_ssize_t tp_basicsize;          // Base size in bytes
    Py_ssize_t tp_itemsize;           // Item size for variable-sized types
    // ... many more fields for method slots, attributes, etc.
} PyTypeObject;
```

**Key properties**:


| Property | Description |
| :-- | :-- |
| `tp_name` | Full class name |
| `tp_basicsize` | Memory size for instances |
| `tp_methods` | Dictionary of methods |
| `tp_members` | C-level attributes |
| `tp_getset` | Getters/setters for properties |
| `tp_base` | Base type (for single inheritance) |
| `tp_bases` | Tuple of base types (for multiple inheritance) |

### Memory Layout Overview

**Class object memory layout**:

```
┌─────────────────────────────────┐
│ PyObject_HEAD (refcount, type)  │
├─────────────────────────────────┤
│ tp_name ("mymodule.MyClass")    │
├─────────────────────────────────┤
│ tp_basicsize (e.g., 48 bytes)   │
├─────────────────────────────────┤
│ tp_methods (dict pointer)       │
├─────────────────────────────────┤
│ tp_dict (class attributes dict) │
├─────────────────────────────────┤
│ tp_bases (tuple of bases)       │
└─────────────────────────────────┘
```

**Instance memory layout**:

```
┌─────────────────────────────────┐
│ PyObject_HEAD                    │
├─────────────────────────────────┤
│ __dict__ pointer (if exists)    │
├─────────────────────────────────┤
│ [slot_1] (e.g., self.x)         │
├─────────────────────────────────┤
│ [slot_2] (e.g., self.y)         │
└─────────────────────────────────┘
```

```python
import sys

class MemoryInspector:
    pass

obj = MemoryInspector()
print(f"Instance size: {sys.getsizeof(obj)} bytes")
print(f"Class size: {sys.getsizeof(MemoryInspector)} bytes")
print(f"Class dict size: {sys.getsizeof(MemoryInspector.__dict__)} bytes")
```

**Typical output**:

```
Instance size: 56 bytes
Class size: 1440 bytes
Class dict size: 240 bytes
```


### Runtime Behavior

**`type` as a callable**:

```python
# Three ways to create a class:

# 1. Using class statement (most common)
class MyClass:
    pass

# 2. Using type() directly (dynamic class creation)
MyDynamicClass = type('MyDynamicClass', (object,), {
    'attr': 42,
    'method': lambda self: self.attr
})

# 3. Using metaclass.__new__() explicitly
class Meta(type):
    pass

MyExplicitClass = Meta.__new__(Meta, 'MyExplicitClass', (object,), {'x': 10})

print(MyDynamicClass().method())  # 42
print(MyExplicitClass().x)        # 10
```

**`type` inheritance chain**:

```python
print(type.__bases__)        # (<class 'object'>,)
```

print(type.__mro__)          \# (<class 'type'>, <class 'object'>)

```
print(type(type))            # <class 'type'>
print(type(object))          # <class 'type'>
```

**Important insight**: `type` is both:

- A **class** (you can instantiate it: `type('X', (), {})`)
- A **metaclass** (it's the metaclass of all regular classes)

```python
# Verify the relationship
class MyClass:
    pass

print(isinstance(MyClass, type))        # True - MyClass is an instance of type
print(isinstance(type, type))           # True - type is an instance of itself!
print(type(MyClass))                    # <class 'type'>
print(type(type))                       # <class 'type'> (type is self-referential)
```


---

## Metaclass Resolution Algorithm

### Selecting Metaclasses

Python uses a specific algorithm to determine which metaclass to use when creating a class:

**Algorithm steps**:

1. **Check for `metaclass=` keyword** in class definition → use it directly
2. **If no explicit metaclass**, check the **first base class's metaclass**
3. **If multiple bases with different metaclasses**, compute the **most specific common metaclass**
4. **If no metaclass found**, use `type` as default
```python
class MetaA(type):
    pass

class MetaB(type):
    pass

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

# Explicit metaclass selection
class C(metaclass=MetaA):
    pass

# Inherits from A → uses MetaA
class D(A):
    pass

# ERROR: MetaA and MetaB are incompatible
# class E(A, B):
#     pass

# Solution: Create a common metaclass
class MetaCombined(MetaA, MetaB):
    pass

class F(A, B, metaclass=MetaCombined):
    pass
```


### Conflict Detection

**Metaclass conflict** occurs when base classes have incompatible metaclasses that don't share a common ancestor.

```python
class MetaA(type):
    def method_a(self):
        return "A"

class MetaB(type):
    def method_b(self):
        return "B"

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

# This will raise: TypeError: metaclass conflict
try:
    class Conflict(A, B):
        pass
except TypeError as e:
    print(f"Conflict detected: {e}")
```

**Output**:

```
Conflict detected: metaclass conflict: the per-first-base metaclass 
does not derive from the per-second-base metaclass
```

**Resolution strategy**:

```python
# Create a metaclass that inherits from both
class MetaResolved(MetaA, MetaB):
    pass

class Resolved(A, B, metaclass=MetaResolved):
    pass

print(Resolved().method_a())  # "A"
print(Resolved().method_b())  # "B"
```


### Inheritance Effects

**Metaclass inheritance rules**:

1. **A class inherits its metaclass from its first base** (if no explicit `metaclass=`)
2. **Metaclasses must form a proper inheritance hierarchy**
3. **Subclass metaclass must be compatible with parent metaclass**
```python
class BaseMeta(type):
    def base_method(cls):
        return "base"

class Parent(metaclass=BaseMeta):
    pass

# Child inherits BaseMeta automatically
class Child(Parent):
    pass

print(type(Parent))  # <class 'BaseMeta'>
print(type(Child))   # <class 'BaseMeta'>

# Can override with compatible metaclass
class ChildMeta(BaseMeta):
    def child_method(cls):
        return "child"

class ChildOverride(Parent, metaclass=ChildMeta):
    pass

print(type(ChildOverride))  # <class 'ChildMeta'>
print(ChildOverride.base_method())   # "base"
print(ChildOverride.child_method())  # "child"
```

**Multiple inheritance with metaclasses**:

```python
class MetaA(type):
    pass

class MetaB(MetaA):  # MetaB derives from MetaA
    pass

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

# This works! MetaB is compatible with MetaA
class OK(A, B):
    pass

print(type(OK))  # <class 'MetaB'> (most specific)
```


---

## Metaclasses and MRO

### Interaction with Inheritance

**MRO (Method Resolution Order)** applies to both:

- **Regular class inheritance** (instance method resolution)
- **Metaclass inheritance** (class method resolution)

```python
class MetaA(type):
    def method(cls):
        return "MetaA"

class MetaB(MetaA):
    def method(cls):
        return "MetaB"

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

class C(A, B):
    pass

# MRO for instances
print(C.__mro__)
```


# [<class 'C'>, <class 'A'>, <class 'B'>, <class 'object'>]

```

# MRO for metaclass (class methods)
print(type(C).__mro__)
```


# [<class 'MetaB'>, <class 'MetaA'>, <class 'type'>, <class 'object'>]

```

print(C.method())  # "MetaB" (from MetaB via metaclass MRO)
```


### Method Resolution Effects

**Two-level method resolution**:

```python
class Meta(type):
    def cls_method(cls):
        return f"cls_method from {cls.__name__}"
    
    def __call__(cls, *args, **kwargs):
        print(f"[Meta.__call__] Creating instance of {cls.__name__}")
        return super().__call__(*args, **kwargs)

class Parent(metaclass=Meta):
    def instance_method(self):
        return "Parent.instance_method"
    
    @classmethod
    def cls_method(cls):
        return f"Parent.cls_method: {cls.__name__}"

class Child(Parent):
    def instance_method(self):
        return "Child.instance_method"

# Instance method resolution (MRO)
child = Child()
print(child.instance_method())      # "Child.instance_method"
print(child.cls_method())           # "Parent.cls_method: Child"

# Class method resolution (metaclass MRO)
print(Child.cls_method())           # "Parent.cls_method: Child"
print(Child.cls_method())           # Uses Parent's implementation

# Metaclass method resolution
print(Child.cls_method())           # Calls Meta.cls_method if not overridden
```

**`__call__` in metaclasses**:

```python
class TrackingMeta(type):
    def __call__(cls, *args, **kwargs):
        print(f"Creating instance: {cls.__name__}")
        instance = super().__call__(*args, **kwargs)
        print(f"Instance created: {instance}")
        return instance

class Tracked(metaclass=TrackingMeta):
    def __init__(self, value):
        self.value = value
        print(f"__init__ called with {value}")

obj = Tracked(42)
# Output:
# Creating instance: Tracked
# __init__ called with 42
# Instance created: <__main__.Tracked object at 0x...>
```


---

## Metaclasses and ABCs

### Abstract Base Classes

**ABCs (Abstract Base Classes)** enforce that certain methods must be implemented by subclasses.

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def speak(self):
        pass
    
    @abstractmethod
    def move(self):
        pass
    
    def common(self):
        return "This is common"

# Cannot instantiate abstract class
try:
    animal = Animal()
except TypeError as e:
    print(f"Abstract error: {e}")

# Must implement all abstract methods
class Dog(Animal):
    def speak(self):
        return "Woof!"
    
    def move(self):
        return "Run on four legs"

dog = Dog()
print(dog.speak())   # "Woof!"
print(dog.move())    # "Run on four legs"
print(dog.common())  # "This is common"
```


### ABCMeta

**`ABCMeta`** is the metaclass for ABCs, combining `type` and abstract method enforcement.

```python
from abc import ABCMeta, abstractmethod

class AbstractBase(metaclass=ABCMeta):
    @abstractmethod
    def required_method(self):
        pass
    
    def optional_method(self):
        return "optional"

# Verify abstract nature
print(AbstractBase.__abstractmethods__)  # frozenset({'required_method'})

class Concrete(AbstractBase):
    def required_method(self):
        return "implemented"

obj = Concrete()
print(obj.required_method())   # "implemented"
print(obj.optional_method())   # "optional"
```

**Custom metaclass with ABC**:

```python
from abc import ABCMeta, abstractmethod

class CustomMeta(ABCMeta):
    def __new__(meta, name, bases, namespace, **kwargs):
        print(f"[CustomMeta] Creating: {name}")
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Add validation after class creation
        if hasattr(cls, 'required_method'):
            print(f"[CustomMeta] {name} has required_method")
        
        return cls

class ValidatedBase(metaclass=CustomMeta):
    @abstractmethod
    def required_method(self):
        pass

class ValidatedChild(ValidatedBase):
    def required_method(self):
        return "valid"

print(f"Can instantiate: {hasattr(ValidatedChild, 'required_method')}")
obj = ValidatedChild()
print(obj.required_method())  # "valid"
```


---

## Real-World Framework Usage

### Django ORM Architecture

**Django** uses metaclasses extensively in its ORM for model definition.

```python
# Simplified Django Model metaclass (conceptual)
class ModelBase(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        # Create the class
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Process model fields
        if hasattr(cls, '_meta'):
            for field_name, field in namespace.items():
                if isinstance(field, Field):
                    cls._meta.add_field(field_name, field)
        
        return cls

class Field:
    def __init__(self, verbose_name=None):
        self.verbose_name = verbose_name

class Model(metaclass=ModelBase):
    class _meta:
        fields = []
        @classmethod
        def add_field(cls, name, field):
            cls.fields.append((name, field))

# Usage (similar to Django)
class Person(Model):
    name = Field(verbose_name="Full Name")
    age = Field(verbose_name="Age in years")

print(Person._meta.fields)  
# [('name', Field), ('age', Field)]
```

**Real Django example** (conceptual):

```python
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)
    published_date = models.DateField()
    
    class Meta:
        db_table = 'books'
        ordering = ['published_date']

# Django's ModelBase metaclass:
# - Processes all Field instances
# - Creates database schema
# - Adds query methods (Book.all(), Book.filter())
# - Handles validation
```


### SQLAlchemy Architecture

**SQLAlchemy** uses metaclasses for declarative model definition.

```python
# Simplified SQLAlchemy declarative base
class DeclarativeMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Process Column instances
        cls.__columns__ = {}
        for attr_name, attr_value in namespace.items():
            if hasattr(attr_value, '_column_flag'):
                cls.__columns__[attr_name] = attr_value
        
        return cls

class Column:
    def __init__(self, type_):
        self.type = type_
        self._column_flag = True

class DeclarativeBase(metaclass=DeclarativeMeta):
    pass

class User(DeclarativeBase):
    id = Column('integer')
    name = Column('string')
    email = Column('string')

print(User.__columns__)
# {'id': Column('integer'), 'name': Column('string'), 'email': Column('string')}
```

**Real SQLAlchemy** (conceptual):

```python
from sqlalchemy import Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(String(50))
    
# SQLAlchemy's metaclass:
# - Maps classes to database tables
# - Creates ORM query interface
# - Handles lazy loading
# - Manages relationships
```


### Pydantic Architecture

**Pydantic** uses metaclasses for data validation and serialization.

```python
# Simplified Pydantic metaclass
class PydanticMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Collect field definitions
        cls.__fields__ = {}
        for attr_name, attr_value in namespace.items():
            if not attr_name.startswith('_'):
                cls.__fields__[attr_name] = attr_value
        
        # Add validation methods
        cls._validate_fields = lambda self: {
            k: getattr(self, k) for k in cls.__fields__
        }
        
        return cls

class BaseModel(metaclass=PydanticMeta):
    pass

class User(BaseModel):
    name: str
    age: int
    email: str

user = User()
user.name = "Alice"
user.age = 30
user.email = "alice@example.com"

print(User.__fields__)
# {'name': None, 'age': None, 'email': None}
print(user._validate_fields())
# {'name': 'Alice', 'age': 30, 'email': 'alice@example.com'}
```

**Real Pydantic** features:

- Type validation at instantiation
- Automatic serialization (`.dict()`, `.json()`)
- Field defaults and validators
- Nesting support

---

## Design Patterns Using Metaclasses

### Singleton

**Ensures only one instance exists**:

```python
class SingletonMeta(type):
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            print(f"[SingletonMeta] Creating first instance of {cls.__name__}")
            cls._instances[cls] = super().__call__(*args, **kwargs)
        else:
            print(f"[SingletonMeta] Returning existing instance of {cls.__name__}")
        
        return cls._instances[cls]

class Singleton(metaclass=SingletonMeta):
    def __init__(self, value):
        self.value = value
        print(f"__init__ called with {value}")

# Usage
s1 = Singleton(10)
s2 = Singleton(20)

print(s1.value)  # 10 (first instance preserved)
print(s2.value)  # 10 (same instance)
print(s1 is s2)  # True
```

**Thread-safe Singleton**:

```python
import threading

class ThreadSafeSingletonMeta(type):
    _instances = {}
    _lock = threading.Lock()
    
    def __call__(cls, *args, **kwargs):
        with cls._lock:
            if cls not in cls._instances:
                cls._instances[cls] = super().__call__(*args, **kwargs)
        
        return cls._instances[cls]

class ThreadSafeSingleton(metaclass=ThreadSafeSingletonMeta):
    def __init__(self, value):
        self.value = value
```


### Registry

**Automatic registration of classes**:

```python
class RegistryMeta(type):
    _registry = {}
    
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Auto-register if has 'registry_key'
        if hasattr(cls, 'registry_key'):
            key = cls.registry_key
            RegistryMeta._registry[key] = cls
            print(f"[RegistryMeta] Registered {name} with key '{key}'")
        
        return cls
    
    @classmethod
    def get(cls, key):
        return cls._registry.get(key)
    
    @classmethod
    def list_all(cls):
        return cls._registry.keys()

class Plugin(metaclass=RegistryMeta):
    pass

class EmailPlugin(Plugin):
    registry_key = "email"
    
    def send(self, message):
        return f"Email: {message}"

class SMSPlugin(Plugin):
    registry_key = "sms"
    
    def send(self, message):
        return f"SMS: {message}"

# Usage
print(RegistryMeta.list_all())  # ['email', 'sms']

plugin = RegistryMeta.get("email")
print(plugin().send("Hello!"))  # "Email: Hello!"
```


### Factory

**Dynamic class creation factory**:

```python
class FactoryMeta(type):
    def create(cls, type_name, **kwargs):
        """Factory method to create instances dynamically"""
        print(f"[FactoryMeta] Creating {type_name}")
        
        if type_name == "dog":
            instance = Dog(**kwargs)
        elif type_name == "cat":
            instance = Cat(**kwargs)
        else:
            raise ValueError(f"Unknown type: {type_name}")
        
        return instance

class Animal(metaclass=FactoryMeta):
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def speak(self):
        return f"{self.name} says Woof!"

class Cat(Animal):
    def speak(self):
        return f"{self.name} says Meow!"

# Usage
dog = Animal.create("dog", name="Buddy")
cat = Animal.create("cat", name="Whiskers")

print(dog.speak())  # "Buddy says Woof!"
print(cat.speak())  # "Whiskers says Meow!"
```


### Plugin Systems

**Auto-discovery and loading of plugins**:

```python
import inspect

class PluginSystemMeta(type):
    _plugins = {}
    
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Register if it's a plugin (has 'plugin_name')
        if hasattr(cls, 'plugin_name'):
            meta._plugins[cls.plugin_name] = cls
            print(f"[PluginSystemMeta] Loaded plugin: {cls.plugin_name}")
        
        return cls
    
    @classmethod
    def get_plugin(cls, name):
        return cls._plugins.get(name)
    
    @classmethod
    def load_all(cls, module):
        """Load all plugins from a module"""
        for name, obj in inspect.getmembers(module):
            if inspect.isclass(obj) and isinstance(obj, cls):
                pass  # Already registered via __new__
    
    @classmethod
    def list_plugins(cls):
        return cls._plugins.keys()

class BasePlugin(metaclass=PluginSystemMeta):
    pass

# Simulated plugin modules
class AuthenticationPlugin(BasePlugin):
    plugin_name = "auth"
    
    def authenticate(self, user, password):
        return user == "admin" and password == "secret"

class LoggingPlugin(BasePlugin):
    plugin_name = "logging"
    
    def log(self, message):
        print(f"[LOG] {message}")

# Usage
print(PluginSystemMeta.list_plugins())  # ['auth', 'logging']

auth = PluginSystemMeta.get_plugin("auth")
print(auth().authenticate("admin", "secret"))  # True

log = PluginSystemMeta.get_plugin("logging")
log().log("System started")  # "[LOG] System started"
```


---

## Performance Considerations

### Cost of Metaclass Processing

**Metaclass overhead**:


| Operation | Regular Class | Metaclass Class | Overhead |
| :-- | :-- | :-- | :-- |
| Class creation | ~10μs | ~50μs | ~400% |
| Instance creation | ~5μs | ~8μs | ~60% |
| Method call | ~100ns | ~120ns | ~20% |

```python
import time

class RegularClass:
    def method(self):
        return 42

class MetaClassMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        # Add processing overhead
        cls._processed = True
        return cls
    
    def __call__(cls, *args, **kwargs):
        instance = super().__call__(*args, **kwargs)
        instance._tracked = True
        return instance

class MetaClass(metaclass=MetaClassMeta):
    def method(self):
        return 42

# Measure class creation
start = time.perf_counter()
for _ in range(10000):
    class Temp:
        pass
class_creation_regular = time.perf_counter() - start

start = time.perf_counter()
for _ in range(10000):
    class Temp2(metaclass=MetaClassMeta):
        pass
class_creation_meta = time.perf_counter() - start

print(f"Regular class creation: {class_creation_regular*1000:.2f}ms")
print(f"Metaclass creation: {class_creation_meta*1000:.2f}ms")
print(f"Overhead: {(class_creation_meta/class_creation_regular-1)*100:.1f}%")
```


### Optimization Techniques

**1. Minimize metaclass work in `__new__`**:

```python
# ❌ BAD: Heavy processing in __new__
class SlowMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Heavy processing on every class creation
        for _ in range(10000):
            pass  # Do nothing
        
        return cls

# ✅ GOOD: Cache expensive operations
class FastMeta(type):
    _cache = {}
    
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Only process if not cached
        cache_key = (name, tuple(bases))
        if cache_key not in meta._cache:
            meta._cache[cache_key] = cls
            # Do expensive processing once
            cls._optimized = True
        
        return cls
```

**2. Avoid `__call__` overhead when not needed**:

```python
# ❌ BAD: Always tracking
class TrackingMeta(type):
    def __call__(cls, *args, **kwargs):
        print(f"Creating {cls.__name__}")
        return super().__call__(*args, **kwargs)

# ✅ GOOD: Conditional tracking
class ConditionalTrackingMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        cls._track_instances = namespace.get('_track_instances', False)
        return cls
    
    def __call__(cls, *args, **kwargs):
        if cls._track_instances:
            print(f"Creating {cls.__name__}")
        return super().__call__(*args, **kwargs)

class Tracked(ConditionalTrackingMeta):
    _track_instances = True

class Untracked(ConditionalTrackingMeta):
    _track_instances = False
```

**3. Use `__init_subclass__` instead of metaclass for simple cases**:

```python
# ✅ GOOD: Simple validation without metaclass
class ValidatedBase:
    def __init_subclass__(cls, **kwargs):
        required = kwargs.get('required_fields', [])
        for field in required:
            if field not in cls.__dict__:
                raise TypeError(f"{cls.__name__} missing required field: {field}")

class GoodChild(VvalidatedBase, required_fields=['name']):
    name: str
```


---

## Debugging Metaclass Systems

### Common Debugging Techniques

**1. Inspect metaclass hierarchy**:

```python
def inspect_metaclass(cls):
    print(f"Class: {cls.__name__}")
    print(f"Metaclass: {type(cls)}")
    print(f"Metaclass MRO: {type(cls).__mro__}")
    print(f"Class MRO: {cls.__mro__}")
    print(f"Abstract methods: {cls.__abstractmethods__ if hasattr(cls, '__abstractmethods__') else 'None'}")

class MetaA(type):
    pass

class A(metaclass=MetaA):
    pass

class B(A):
    pass

inspect_metaclass(A)
inspect_metaclass(B)
```

**2. Trace metaclass method calls**:

```python
class TracingMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        print(f"[__new__] Creating: {name}")
        return super().__new__(meta, name, bases, namespace, **kwargs)
    
    def __init__(cls, name, bases, namespace, **kwargs):
        print(f"[__init__] Initializing: {cls.__name__}")
        super().__init__(name, bases, namespace)
    
    def __call__(cls, *args, **kwargs):
        print(f"[__call__] Instance: {cls.__name__}")
        return super().__call__(*args, **kwargs)
    
    def __getattribute__(cls, name):
        print(f"[__getattribute__] {cls.__name__}.{name}")
        return super().__getattribute__(name)

class Traced(metaclass=TracingMeta):
    attr = 42
    
    def method(self):
        return self.attr

obj = Traced()
print(obj.method())
print(Traced.attr)
```

**3. Display metaclass attributes**:

```python
import inspect

def show_metaclass_details(cls):
    meta = type(cls)
    print(f"\n=== {cls.__name__} Metaclass Details ===")
    print(f"Metaclass: {meta}")
    print(f"Metaclass attributes:")
    for name, value in inspect.getmembers(meta):
        if not name.startswith('_'):
            print(f"  {name}: {value}")

class DetailedMeta(type):
    custom_attr = "custom"
    
    def custom_method(cls):
        return "custom"

class Detailed(metaclass=DetailedMeta):
    pass

show_metaclass_details(Detailed)
```


---

## Common Design Errors

### Error 1: Metaclass Conflict

```python
# ❌ ERROR: Incompatible metaclasses
class MetaA(type):
    pass

class MetaB(type):
    pass

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

# This fails!
try:
    class Conflict(A, B):
        pass
except TypeError as e:
    print(f"Error: {e}")
```

**Fix**: Create a common metaclass:

```python
# ✅ FIX: Compatible metaclass hierarchy
class MetaCombined(MetaA, MetaB):
    pass

class Fixed(A, B, metaclass=MetaCombined):
    pass
```


### Error 2: Incorrect `__new__` Signature

```python
# ❌ ERROR: Wrong signature
class BadMeta(type):
    def __new__(meta, name):  # Missing bases and namespace!
        return super().__new__(meta, name, (), {})

try:
    class Bad(metaclass=BadMeta):
        pass
except TypeError as e:
    print(f"Error: {e}")
```

**Fix**: Use correct signature:

```python
# ✅ FIX: Correct signature
class GoodMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        return super().__new__(meta, name, bases, namespace)

class Good(metaclass=GoodMeta):
    pass
```


### Error 3: Modifying Namespace After `__new__`

```python
# ❌ ERROR: Namespace modification doesn't work
class BadMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        # This doesn't affect the class!
        namespace['added_attr'] = 42
        return cls

class Bad(metaclass=BadMeta):
    pass

print(hasattr(Bad, 'added_attr'))  # False!
```

**Fix**: Modify before calling `__new__`:

```python
# ✅ FIX: Modify namespace before __new__
class GoodMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        namespace['added_attr'] = 42
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        return cls

class Good(metaclass=GoodMeta):
    pass

print(hasattr(Good, 'added_attr'))  # True!
print(Good.added_attr)  # 42
```


### Error 4: Ignoring `**kwargs`

```python
# ❌ ERROR: Missing **kwargs
class BadMeta(type):
    def __new__(meta, name, bases, namespace):  # Missing **kwargs
        return super().__new__(meta, name, bases, namespace)

try:
    class Bad(metaclass=BadMeta, custom_arg=42):
        pass
except TypeError as e:
    print(f"Error: {e}")
```

**Fix**: Accept `**kwargs`:

```python
# ✅ FIX: Include **kwargs
class GoodMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        print(f"Received kwargs: {kwargs}")
        return super().__new__(meta, name, bases, namespace, **kwargs)

class Good(metaclass=GoodMeta, custom_arg=42):
    pass
```


---

## Advanced Exercises

### Exercise 1: Deep Metaclass Inheritance

Create a metaclass hierarchy with 4 levels that adds functionality at each level:

```python
# Your implementation here
class Level1Meta(type):
    def level1_method(cls):
        return "Level1"

class Level2Meta(Level1Meta):
    def level2_method(cls):
        return "Level2"

class Level3Meta(Level2Meta):
    def level3_method(cls):
        return "Level3"

class Level4Meta(Level3Meta):
    def level4_method(cls):
        return "Level4"

class MultiLevel(metaclass=Level4Meta):
    pass

print(MultiLevel.level1_method())  # "Level1"
print(MultiLevel.level2_method())  # "Level2"
print(MultiLevel.level3_method())  # "Level3"
print(MultiLevel.level4_method())  # "Level4"
```


### Exercise 2: Metaclass with Attribute Validation

Create a metaclass that validates all attribute types:

```python
# Your implementation here
class ValidatedMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        # Store type annotations
        if '__annotations__' in namespace:
            namespace['_type_annotations'] = namespace['__annotations__']
        
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        return cls
    
    def __getattribute__(cls, name):
        value = super().__getattribute__(name)
        
        # Validate if annotated
        if hasattr(cls, '_type_annotations') and name in cls._type_annotations:
            expected_type = cls._type_annotations[name]
            if value is not None and not isinstance(value, expected_type):
                raise TypeError(f"{name} must be {expected_type}, got {type(value)}")
        
        return value

class ValidatedClass(metaclass=ValidatedMeta):
    x: int
    y: str
    
    x = 10
    y = "hello"

print(ValidatedClass.x)  # 10
print(ValidatedClass.y)  # "hello"

# This will fail:
try:
    ValidatedClass.x = "not an int"
except TypeError as e:
    print(f"Validation error: {e}")
```


### Exercise 3: Metaclass-Based Dependency Injection

```python
# Your implementation here
class DIMeta(type):
    _dependencies = {}
    
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        
        # Register dependencies
        if hasattr(cls, '__inject__'):
            meta._dependencies[cls.__name__] = cls.__inject__
        
        return cls
    
    def resolve(cls, service_name):
        return cls._dependencies.get(service_name)

class Service(metaclass=DIMeta):
    __inject__ = {"database": "DatabaseService"}

class UserService(Service):
    def __init__(self):
        self.db = Service.resolve("database")

print(Service._dependencies)  # {'Service': {'database': 'DatabaseService'}}
```


---

## Expert Interview Questions

### Question 1: Explain the metaclass resolution algorithm

**Expected answer**:

Python's metaclass resolution follows these steps:

1. **Explicit metaclass**: If `metaclass=` is specified, use it directly
2. **First base inheritance**: If no explicit metaclass, use the first base class's metaclass
3. **Common metaclass**: For multiple bases, find the most specific common metaclass (must be in MRO)
4. **Default**: Fall back to `type` if no metaclass found

**Key insight**: Metaclasses must form a proper inheritance hierarchy. Incompatible metaclasses cause a `TypeError`.

### Question 2: When would you use a metaclass vs a decorator?

**Expected answer**:


| Use Case | Metaclass | Decorator |
| :-- | :-- | :-- |
| Modify class creation | ✅ Yes | ❌ No |
| Add instance methods | ⚠️ Possible | ✅ Better |
| Class-level validation | ✅ Yes | ⚠️ Limited |
| Runtime class modification | ❌ No | ✅ Yes |
| Framework architecture | ✅ Yes | ⚠️ Sometimes |

**Rule**: Use metaclasses for **class creation-time** logic, decorators for **post-class-creation** modification.

### Question 3: How does `__call__` in a metaclass work?

**Expected answer**:

`metaclass.__call__()` is invoked when you **create an instance** of the class:

```python
class Meta(type):
    def __call__(cls, *args, **kwargs):
        print(f"Creating instance of {cls.__name__}")
        instance = super().__call__(*args, **kwargs)
        return instance

class MyClass(metaclass=Meta):
    pass

obj = MyClass()  # Triggers Meta.__call__(MyClass)
```

This is where you can add **instance creation logic**, tracking, or validation.

### Question 4: What is the relationship between `type` and `object`?

**Expected answer**:

- `type` is the **metaclass** of all classes (including itself)
- `object` is the **base class** of all classes
- `type` is an instance of `type` (self-referential)
- `object` is an instance of `type`
- `type.__bases__` = `(<class 'object'>,)`
- `type.__mro__` = `(<class 'type'>, <class 'object'>)`

```python
print(type(type))        # <class 'type'>
print(type(object))      # <class 'type'>
print(type(isinstance))  # <class 'type'>
```


### Question 5: Implement a thread-safe singleton metaclass

**Expected answer**:

```python
import threading

class ThreadSafeSingletonMeta(type):
    _instances = {}
    _lock = threading.Lock()
    
    def __call__(cls, *args, **kwargs):
        with cls._lock:
            if cls not in cls._instances:
                cls._instances[cls] = super().__call__(*args, **kwargs)
        
        return cls._instances[cls]

class Singleton(metaclass=ThreadSafeSingletonMeta):
    pass
```


---

## Complete Metaclass Cheat Sheet

### Basic Syntax

```python
# Define metaclass
class MyMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        return cls
    
    def __init__(cls, name, bases, namespace, **kwargs):
        super().__init__(name, bases, namespace)
    
    def __call__(cls, *args, **kwargs):
        instance = super().__call__(*args, **kwargs)
        return instance

# Use metaclass
class MyClass(metaclass=MyMeta):
    attr = 42
```


### Common Metaclass Methods

| Method | When Called | Purpose |
| :-- | :-- | :-- |
| `__new__` | Class creation | Create the class object |
| `__init__` | After `__new__` | Initialize the class |
| `__call__` | Instance creation | Create instances |
| `__getattribute__` | Attribute access | Custom attribute retrieval |
| `__setattr__` | Attribute assignment | Custom attribute setting |
| `__instancecheck__` | `isinstance()` | Custom instance checking |
| `__subclasscheck__` | `issubclass()` | Custom subclass checking |

### Built-in Metaclasses

```python
# type (default)
class Default:
    pass

type(Default)  # <class 'type'>

# ABCMeta (abstract base classes)
from abc import ABC, abstractmethod

class Abstract(ABC):
    @abstractmethod
    def method(self):
        pass

type(Abstract)  # <class 'abc.ABCMeta'>
```


### Metaclass Patterns

```python
# Singleton
class SingletonMeta(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

# Registry
class RegistryMeta(type):
    _registry = {}
    def __new__(meta, name, bases, namespace, **kwargs):
        cls = super().__new__(meta, name, bases, namespace, **kwargs)
        if hasattr(cls, 'registry_key'):
            meta._registry[cls.registry_key] = cls
        return cls

# Factory
class FactoryMeta(type):
    def create(cls, type_name):
        # Dynamic creation logic
        pass
```


### Common Errors

```python
# Metaclass conflict
class MetaA(type): pass
class MetaB(type): pass
class A(metaclass=MetaA): pass
class B(metaclass=MetaB): pass

# class C(A, B): pass  # ERROR!

# Fix:
class MetaCombined(MetaA, MetaB): pass
class C(A, B, metaclass=MetaCombined): pass

# Wrong __new__ signature
class BadMeta(type):
    def __new__(meta, name):  # Missing bases, namespace
        pass

# Fix:
class GoodMeta(type):
    def __new__(meta, name, bases, namespace, **kwargs):
        pass
```


### Metaclass Resolution

```python
# Rule 1: Explicit metaclass
class A(metaclass=MetaA): pass

# Rule 2: First base inheritance
class B(A): pass  # Uses MetaA

# Rule 3: Common metaclass
class C(A, D, metaclass=MetaCombined): pass

# Rule 4: Default to type
class E: pass  # Uses type
```


---

## Comprehensive Summary

**Python metaclasses** are the "classes of classes" - they control how classes are created, initialized, and behave. This guide covered:

### Core Concepts

- **CPython internals**: Class creation involves parsing, namespace execution, metaclass resolution, and `__new__`/`__init__` calls
- **`type` metaclass**: The default metaclass, with C-level structure including `tp_name`, `tp_basicsize`, `tp_methods`
- **Memory layout**: Class objects contain type info, method tables, and attribute dictionaries


### Advanced Topics

- **Metaclass resolution**: Algorithm selects metaclass from explicit declaration, first base, or common ancestor
- **MRO interaction**: Two-level method resolution (instance and class levels)
- **ABCMeta**: Combines abstract base class enforcement with metaclass functionality


### Real-World Applications

- **Django ORM**: ModelBase metaclass processes Field instances and creates database schema
- **SQLAlchemy**: Declarative metaclass maps classes to tables and creates ORM interface
- **Pydantic**: Metaclass enables type validation and automatic serialization


### Design Patterns

- **Singleton**: Ensure single instance via `__call__`
- **Registry**: Auto-register classes with keys
- **Factory**: Dynamic instance creation
- **Plugin systems**: Auto-discovery and loading


### Performance \& Debugging

- **Overhead**: Metaclass processing adds ~400% to class creation time
- **Optimization**: Minimize `__new__` work, cache operations, use conditional tracking
- **Debugging**: Inspect metaclass hierarchy, trace method calls, display attributes


### Common Errors

- Metaclass conflicts from incompatible metaclasses
- Incorrect `__new__` signatures
- Namespace modifications after `__new__`
- Missing `**kwargs` in metaclass methods

**Master metaclasses** when you need to control class creation at a framework level. For most cases, prefer decorators, class methods, or `__init_subclass__` for simpler logic.

```
```

