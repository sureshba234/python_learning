<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Metaclasses — Part 3: Advanced Class Creation Hooks

> **Part 3 of the Python Metaclasses series**: This guide covers advanced class creation hooks that complement traditional metaclass patterns, including `__prepare__()`, `__init_subclass__()`, `__class_getitem__()`, `__mro_entries__()`, and their interaction with decorators, descriptors, and multiple inheritance.

***

## Table of Contents

1. [__prepare__()](#__prepare__)
    - [Purpose](#purpose)
    - [Namespace customization](#namespace-customization)
    - [Ordered namespaces](#ordered-namespaces)
2. [__init_subclass__()](#__init_subclass__)
    - [Purpose](#purpose-1)
    - [Usage](#usage)
    - [Alternatives to metaclasses](#alternatives-to-metaclasses)
3. [__class_getitem__()](#__class_getitem__)
    - [Generic classes](#generic-classes)
    - [Type hinting support](#type-hinting-support)
4. [__mro_entries__()](#__mro_entries__)
    - [Purpose](#purpose-2)
    - [Dynamic inheritance](#dynamic-inheritance)
5. [Class Decorators vs Metaclasses](#class-decorators-vs-metaclasses)
    - [Comparison](#comparison)
    - [Use cases](#use-cases)
6. [Metaclasses vs __init_subclass__](#metaclasses-vs-init_subclass)
    - [Advantages](#advantages)
    - [Disadvantages](#disadvantages)
7. [Descriptor Interaction](#descriptor-interaction)
    - [Metaclasses and descriptors](#metaclasses-and-descriptors)
8. [Multiple Inheritance](#multiple-inheritance)
    - [Metaclass conflicts](#metaclass-conflicts)
    - [Conflict resolution](#conflict-resolution)
9. [Framework Examples](#framework-examples)
    - [ORM systems](#orm-systems)
    - [Validation systems](#validation-systems)
10. [Exercises](#exercises)
11. [Interview Questions](#interview-questions)
12. [Summary](#summary)

***

## __prepare__()

### Purpose

The `__prepare__()` method is a **static method** called on a metaclass *before* `__new__()` and `__init__()` during class creation. It returns the namespace (typically a dict) that will hold class attributes during class body execution.

```python
class Meta(type):
    @classmethod
    def __prepare__(metacls, name, bases):
        print(f"Preparing for class: {name}")
        return {}  # Return the namespace
    
    def __new__(metacls, name, bases, namespace):
        print(f"Creating class: {name}")
        return super().__new__(metacls, name, bases, namespace)
```

`__prepare__()` receives:

- `metacls`: The metaclass itself
- `name`: The class being created
- `bases`: The base classes tuple


### Namespace customization

`__prepare__()` allows you to return a **custom namespace object** instead of the standard dict:

```python
from collections import OrderedDict

class OrderedMeta(type):
    @classmethod
    def __prepare__(metacls, name, bases):
        return OrderedDict()
    
    def __new__(metacls, name, bases, namespace):
        # namespace is now an OrderedDict
        print(f"Class {name} has ordered attributes:")
        for key, value in namespace.items():
            if not key.startswith('_'):
                print(f"  {key}: {value}")
        return super().__new__(metacls, name, bases, namespace)
    
    def __init__(cls, name, bases, namespace):
        super().__init__(name, bases, namespace)

class Point(metaclass=OrderedMeta):
    x = 10
    y = 20
    z = 30
```

Output:

```
Class Point has ordered attributes:
  x: 10
  y: 20
  z: 30
```


### Ordered namespaces

Ordered namespaces are crucial for frameworks that need to **preserve attribute declaration order**:

```python
class SchemaMeta(type):
    @classmethod
    def __prepare__(metacls, name, bases):
        return OrderedDict()
    
    def __new__(metacls, name, bases, namespace):
        # Preserve order for schema fields
        schema = OrderedDict()
        for key, value in namespace.items():
            if not key.startswith('_') and not key.startswith('method_'):
                schema[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._schema_fields = schema
        return cls

class UserForm(metaclass=SchemaMeta):
    username = str
    email = str
    age = int
    password = str

print(UserForm._schema_fields)
# OrderedDict([('username', str), ('email', str), ('age', int), ('password', str)])
```


***

## __init_subclass__()

### Purpose

`__init_subclass__()` is a **class method** automatically called when a class is subclassed. It provides a hook for customizing subclass creation without requiring a metaclass.

```python
class Base:
    def __init_subclass__(cls, **kwargs):
        print(f"Subclass created: {cls.__name__}")
        # Custom initialization logic
        cls.registered = True
        super().__init_subclass__(**kwargs)

class Child(Base):
    pass

# Output: Subclass created: Child
```


### Usage

Common use cases for `__init_subclass__()`:

```python
# 1. Automatic registration pattern
class Plugin:
    _plugins = []
    
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls._plugins.append(cls)
        cls.name = kwargs.get('name', cls.__name__)

class EmailPlugin(Plugin, name='email'):
    pass

class FTPPlugin(Plugin, name='ftp'):
    pass

print(Plugin._plugins)  # [EmailPlugin, FTPPlugin]
```

```python
# 2. Validation at subclass creation
class ValidatedBase:
    required_attrs = ['name']
    
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        
        # Validate required attributes exist
        missing = [attr for attr in cls.required_attrs 
                   if not hasattr(cls, attr)]
        if missing:
            raise TypeError(f"{cls.__name__} missing required attrs: {missing}")
        
        cls.validated = True

class GoodSubclass(ValidatedBase):
    name = "test"

# class BadSubclass(ValidatedBase):  # Would raise TypeError
#     pass
```

```python
# 3. Configuration passing
class Configurable:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls.config = kwargs

class APIConfig(Configurable, api_key='secret', timeout=30):
    pass

print(APIConfig.config)  # {'api_key': 'secret', 'timeout': 30}
```


### Alternatives to metaclasses

`__init_subclass__()` is often a **simpler alternative** to metaclasses:


| Aspect | `__init_subclass__()` | Metaclass |
| :-- | :-- | :-- |
| Complexity | Low (single method) | High (multiple methods) |
| Inheritance | Works with normal inheritance | Requires `metaclass=` keyword |
| Keyword args | Clean syntax (`Class(arg=1)`) | Less intuitive |
| Flexibility | Limited to subclass hook | Full class creation control |
| Use case | Simple initialization | Complex class transformation |

```python
# Simple case: use __init_subclass__()
class Registry:
    def __init_subclass__(cls):
        Registry.children.append(cls)
    children = []

class A(Registry): pass
class B(Registry): pass

# Complex case: use metaclass
class TransformMeta(type):
    def __new__(metacls, name, bases, namespace):
        # Transform all method names to uppercase
        for key, value in namespace.items():
            if callable(value) and not key.startswith('_'):
                namespace[key.upper()] = value
                del namespace[key]
        return super().__new__(metacls, name, bases, namespace)

class Transformer(metaclass=TransformMeta):
    def process(self): pass
    def validate(self): pass

print(Transformer.PROCESS)  # Method exists with uppercase name
```


***

## __class_getitem__()

### Generic classes

`__class_getitem__()` enables **class-level subscripting** syntax, essential for generic type classes:

```python
# Without __class_getitem__ (old way)
class Container:
    pass

# Requires: Container[int] to work via metaclass
```

```python
# With __class_getitem__()
class GenericContainer:
    @classmethod
    def __class_getitem__(cls, item):
        print(f"Subscripting {cls.__name__} with {item}")
        return f"GenericContainer[{item}]"

result = GenericContainer[int]
print(result)  # GenericContainer[int]

result2 = GenericContainer[str]
print(result2)  # GenericContainer[str]
```

Real-world usage with `typing.Generic`:

```python
from typing import Generic, TypeVar

T = TypeVar('T')

class ListLike(Generic[T]):
    @classmethod
    def __class_getitem__(cls, item):
        # Called for ListLike[int] syntax
        return super().__class_getitem__(item)
    
    def __init__(self):
        self.items = []

# This works because Generic implements __class_getitem__
my_list = ListLike[int]()
print(type(my_list))  # ListLike[int]
```


### Type hinting support

`__class_getitem__()` is **automatically called** by type checkers and `typing` module:

```python
from typing import get_type_hints

class Response:
    @classmethod
    def __class_getitem__(cls, item):
        return f"Response[{item}]"

hints = get_type_hints(lambda: Response[str])
# Type checkers see Response[str] as valid syntax
```

Custom type builder:

```python
class FieldType:
    @classmethod
    def __class_getitem__(cls, item):
        """Create typed field: FieldType[int], FieldType[str]"""
        class TypedField(cls):
            type_hint = item
            
            def validate(self, value):
                if not isinstance(value, item):
                    raise TypeError(f"Expected {item}, got {type(value)}")
                return value
        
        TypedField.__name__ = f"{cls.__name__}[{item.__name__}]"
        return TypedField

# Usage
IntField = FieldType[int]
StrField = FieldType[str]

field = IntField()
field.validate(42)  # OK
# field.validate("hello")  # TypeError
```


***

## __mro_entries__()

### Purpose

`__mro_entries__()` is called **during class creation** when a class appears in the bases tuple. It allows a class to **substitute itself** with different classes in the inheritance chain, effectively modifying the Method Resolution Order (MRO).

```python
class Alias:
    def __mro_entries__(self, bases):
        print(f"Replacing Alias with actual bases: {bases}")
        return (str, int)  # Substitute with real classes

class MyClass(Alias()):
    pass

# MyClass actually inherits from str and int, not Alias
print(MyClass.__mro__)
```


### Dynamic inheritance

Useful for **factory patterns** and **virtual base classes**:

```python
# Factory that returns different classes based on config
class ConfigurableBase:
    def __init__(self, **config):
        self.config = config
    
    def __mro_entries__(self, bases):
        # Return actual base classes based on config
        if self.config.get('type') == 'list':
            return (list, object)
        elif self.config.config.get('type') == 'dict':
            return (dict, object)
        else:
            return (object,)

# Usage
ListBase = ConfigurableBase(type='list')
DictBase = ConfigurableBase(type='dict')

class MyList(ListBase):
    pass

class MyDict(DictBase):
    pass

print(isinstance(MyList(), list))  # True
print(isinstance(MyDict(), dict))  # True
```

Real-world example: **Abstract base class with concrete substitution**:

```python
from abc import ABC

class VirtualABC:
    def __mro_entries__(self, bases):
        # Replace virtual class with actual ABC
        return (ABC,)

class MyAbstract(VirtualABC()):
    def method(self):
        raise NotImplementedError

# MyAbstract actually inherits from ABC
print(isinstance(MyAbstract(), ABC))  # True
```


***

## Class Decorators vs Metaclasses

### Comparison

| Aspect | Class Decorator | Metaclass |
| :-- | :-- | :-- |
| **When applied** | After class creation | During class creation |
| **Syntax** | `@decorator` above class | `metaclass=Meta` in class header |
| **Control level** | Post-creation modification | Full creation control |
| **Inheritance** | Not automatically inherited | Automatically inherited |
| **Multiple** | Can stack multiple decorators | Single metaclass per class |
| **Complexity** | Lower | Higher |
| **Best for** | Simple transformations | Complex class architecture |

```python
# Class decorator example
def add_method(cls):
    def new_method(self):
        return "Added method"
    cls.new_method = new_method
    return cls

@add_method
class MyClass:
    pass

print(MyClass().new_method())  # "Added method"
```

```python
# Metaclass example
class AddMethodMeta(type):
    def __new__(metacls, name, bases, namespace):
        namespace['new_method'] = lambda self: "Added in metaclass"
        return super().__new__(metacls, name, bases, namespace)

class MyClass(metaclass=AddMethodMeta):
    pass

print(MyClass().new_method())  # "Added in metaclass"
```


### Use cases

**Use class decorators when:**

- Adding simple methods or attributes
- Registering classes in a registry
- Modifying class after creation
- Stacking multiple transformations

```python
# Multiple decorators
def register(registry):
    def decorator(cls):
        registry.append(cls)
        return cls
    return decorator

def add_logging(cls):
    cls.logged = True
    return cls

registry = []

@register(registry)
@add_logging
class Service:
    pass

print(Service.logged)  # True
print(registry)  # [Service]
```

**Use metaclasses when:**

- Intercepting class creation itself
- Enforcing inheritance constraints
- Automatically transforming namespace
- Building framework-level infrastructure
- Needing inheritance of behavior

```python
# Framework-level: automatic validation
class ValidatedMeta(type):
    def __new__(metacls, name, bases, namespace):
        # Auto-add validation for all attributes
        validators = {}
        for key, value in namespace.items():
            if not key.startswith('_'):
                validators[key] = value
                namespace[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._validators = validators
        return cls

class Model(metaclass=ValidatedMeta):
    username = str
    age = int

print(Model._validators)  # {'username': str, 'age': int}
```


***

## Metaclasses vs __init_subclass__

### Advantages

**Metaclass advantages:**

- Full control over class creation (`__new__`, `__init__`, `__prepare__`)
- Automatically inherited by subclasses
- Can transform namespace before class creation
- Better for complex framework architecture

```python
class FrameworkMeta(type):
    def __new__(metacls, name, bases, namespace):
        # Auto-register all methods
        methods = [k for k, v in namespace.items() 
                   if callable(v) and not k.startswith('_')]
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._framework_methods = methods
        cls.registered = True
        return cls

class BaseModel(metaclass=FrameworkMeta):
    def save(self): pass
    def delete(self): pass
    def load(self): pass

class User(BaseModel):
    def update(self): pass

print(User._framework_methods)  # ['update']
print(User.registered)  # True
```

**`__init_subclass__()` advantages:**

- Cleaner syntax for subclass hooks
- No metaclass declaration needed
- Better for simple initialization
- Works with normal inheritance

```python
class SimpleBase:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls.initialized = True
        cls.config = kwargs

class Child(SimpleBase, debug=True, timeout=30):
    pass

print(Child.initialized)  # True
print(Child.config)  # {'debug': True, 'timeout': 30}
```


### Disadvantages

**Metaclass disadvantages:**

- More complex implementation
- Requires `metaclass=` keyword
- Can conflict with multiple inheritance
- Harder to understand for beginners

**`__init_subclass__()` disadvantages:**

- Only hooks subclass creation (not full control)
- Cannot modify namespace before creation
- Limited to initialization logic
- Not inherited if metaclass is present

```python
# Conflict: metaclass overrides __init_subclass__
class Meta(type):
    def __new__(metacls, name, bases, namespace):
        print(f"Metaclass creating {name}")
        return super().__new__(metacls, name, bases, namespace)

class BaseWithInit:
    def __init_subclass__(cls):
        print(f"__init_subclass__ called for {cls.__name__}")

# This uses metaclass, __init_subclass__ is bypassed
class Child(BaseWithInit, metaclass=Meta):
    pass

# Output: "Metaclass creating Child"
# __init_subclass__ is NOT called
```


***

## Descriptor Interaction

### Metaclasses and descriptors

Metaclasses can **automatically register** or **transform** descriptors:

```python
from abc import ABC

class ValidatedDescriptor:
    def __init__(self, type_hint):
        self.type_hint = type_hint
        self.value = None
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.value
    
    def __set__(self, obj, value):
        if not isinstance(value, self.type_hint):
            raise TypeError(f"Expected {self.type_hint}, got {type(value)}")
        self.value = value

class ValidatedMeta(type):
    def __new__(metacls, name, bases, namespace):
        # Auto-wrap non-descriptor attributes with descriptors
        for key, value in namespace.items():
            if not key.startswith('_') and not isinstance(value, (ValidatedDescriptor, type)):
                if value == str:
                    namespace[key] = ValidatedDescriptor(str)
                elif value == int:
                    namespace[key] = ValidatedDescriptor(int)
        
        return super().__new__(metacls, name, bases, namespace)

class User(metaclass=ValidatedMeta):
    username = str
    age = int

user = User()
user.username = "alice"  # OK
user.age = 25  # OK
# user.username = 123  # TypeError
```

Metaclass creating descriptors automatically:

```python
class DescriptorMeta(type):
    def __new__(metacls, name, bases, namespace):
        # Find all method decorators and create descriptors
        decorators = {}
        for key, value in namespace.items():
            if hasattr(value, '_descriptor'):
                decorators[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        
        # Attach descriptor registry
        cls._descriptors = decorators
        return cls

class Descriptor:
    def __init__(self, func):
        self.func = func
        self._descriptor = True
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        def wrapper(*args):
            print(f"Calling {self.func.__name__} on {obj}")
            return self.func(obj, *args)
        return wrapper

class Service(metaclass=DescriptorMeta):
    @Descriptor
    def process(self):
        return "processed"

service = Service()
print(service.process())  # Calls with logging
print(Service._descriptors)  # {'process': Descriptor instance}
```


***

## Multiple Inheritance

### Metaclass conflicts

When classes with **different metaclasses** are combined, Python raises a `TypeError`:

```python
class MetaA(type):
    pass

class MetaB(type):
    pass

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

# This fails: metaclass conflict
# class C(A, B):  # TypeError
#     pass
```


### Conflict resolution

**Solution 1: Create a combined metaclass**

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

# Create combined metaclass
class MetaCombined(MetaA, MetaB):
    pass

class C(A, B, metaclass=MetaCombined):
    pass

c = C()
print(c.method_a())  # "A"
print(c.method_b())  # "B"
```

**Solution 2: Use a common base metaclass**

```python
class BaseMeta(type):
    def common(self):
        return "common"

class MetaA(BaseMeta):
    def method_a(self):
        return "A"

class MetaB(BaseMeta):
    def method_b(self):
        return "B"

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

class C(A, B):  # No conflict - both inherit from BaseMeta
    pass

c = C()
print(c.common())  # "common"
print(c.method_a())  # "A"
print(c.method_b())  # "B"
```

**Solution 3: Metaclass with `__mro_entries__()`**

```python
class VirtualMeta(type):
    def __mro_entries__(self, bases):
        return (object,)

class Base(metaclass=VirtualMeta):
    pass

class A(Base):
    pass

class B(Base):
    pass

class C(A, B):  # Works - VirtualMeta resolves conflict
    pass
```


***

## Framework Examples

### ORM systems

Metaclasses are fundamental to **ORM frameworks** like SQLAlchemy:

```python
class Column:
    def __init__(self, type):
        self.type = type
        self.name = None
    
    def __set_name__(self, owner, name):
        self.name = name

class ORMMeta(type):
    def __new__(metacls, name, bases, namespace):
        # Collect all Column definitions
        columns = {}
        for key, value in namespace.items():
            if isinstance(value, Column):
                columns[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._columns = columns
        cls._table_name = name.lower()
        return cls

class Model(metaclass=ORMMeta):
    id = Column(int)
    name = Column(str)

# ORM metadata auto-collected
print(Model._table_name)  # "model"
print(Model._columns)  
# {'id': Column(int), 'name': Column(str)}

# Usage
class User(Model):
    email = Column(str)
    age = Column(int)

print(User._table_name)  # "user"
print(User._columns)  
# {'email': Column(str), 'age': Column(int)}
```

Complete ORM example with validation:

```python
class Validator:
    def __init__(self, func):
        self.func = func
    
    def __call__(self, instance, value):
        return self.func(instance, value)

class ValidatedORMMeta(type):
    def __new__(metacls, name, bases, namespace):
        validators = {}
        for key, value in namespace.items():
            if isinstance(value, Validator):
                validators[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._validators = validators
        return cls

class Entity(metaclass=ValidatedORMMeta):
    id = Column(int)
    name = Column(str)

@Validator
def name_validator(instance, value):
    if len(value) < 3:
        raise ValueError("Name too short")
    return value

class Person(Entity):
    name = name_validator
    age = Column(int)

print(Person._validators)  # {'name': Validator}
```


### Validation systems

```python
from typing import TypeVar, Generic

T = TypeVar('T')

class ValidationError(Exception):
    pass

class Field(Generic[T]):
    def __init__(self, type_hint: T, required: bool = True):
        self.type_hint = type_hint
        self.required = required
        self.value = None
    
    def validate(self, value):
        if self.required and value is None:
            raise ValidationError(f"Field required")
        if value is not None and not isinstance(value, self.type_hint):
            raise ValidationError(f"Expected {self.type_hint}, got {type(value)}")
        self.value = value
        return value
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.value
    
    def __set__(self, obj, value):
        self.validate(value)

class ValidationMeta(type):
    def __new__(metacls, name, bases, namespace):
        fields = {}
        for key, value in namespace.items():
            if isinstance(value, Field):
                fields[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._fields = fields
        return cls

class ValidatedModel(metaclass=ValidationMeta):
    username = Field(str, required=True)
    age = Field(int, required=False)

# Auto-validation
model = ValidatedModel()
model.username = "alice"  # OK
model.age = 25  # OK
# model.username = None  # ValidationError
# model.username = 123  # ValidationError

print(ValidatedModel._fields)
# {'username': Field[str], 'age': Field[int]}
```


***

## Exercises

### Exercise 1: Ordered Schema Builder

Create a metaclass that preserves attribute order and auto-generates a `to_dict()` method:

```python
# Your solution here
class OrderedSchemaMeta(type):
    @classmethod
    def __prepare__(metacls, name, bases):
        return OrderedDict()
    
    def __new__(metacls, name, bases, namespace):
        schema = OrderedDict()
        for key, value in namespace.items():
            if not key.startswith('_'):
                schema[key] = value
        
        def to_dict(self):
            return {k: getattr(self, k) for k in schema.keys()}
        
        namespace['_schema'] = schema
        namespace['to_dict'] = to_dict
        
        return super().__new__(metacls, name, bases, namespace)

class User(metaclass=OrderedSchemaMeta):
    name = str
    email = str
    age = int

user = User()
user.name = "Alice"
user.email = "alice@example.com"
user.age = 30

print(user.to_dict())
# OrderedDict([('name', 'Alice'), ('email', 'alice@example.com'), ('age', 30)])
```


### Exercise 2: Automatic Registration

Use `__init_subclass__()` to create a plugin registry:

```python
class Plugin:
    _registry = []
    
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls._registry.append(cls)
        cls.plugin_name = kwargs.get('name', cls.__name__)

class EmailPlugin(Plugin, name='email'):
    def send(self): pass

class FTPPlugin(Plugin, name='ftp'):
    def upload(self): pass

print(Plugin._registry)  # [EmailPlugin, FTPPlugin]
print(EmailPlugin.plugin_name)  # "email"
```


### Exercise 3: Generic Type Builder

Implement `__class_getitem__()` for a custom generic:

```python
class Result:
    @classmethod
    def __class_getitem__(cls, item):
        class TypedResult(cls):
            type_hint = item
            
            def __init__(self, value):
                if not isinstance(value, item):
                    raise TypeError(f"Expected {item}")
                self.value = value
        
        TypedResult.__name__ = f"Result[{item.__name__}]"
        return TypedResult

IntResult = Result[int]
res = IntResult(42)
print(res.value)  # 42
# res = IntResult("hello")  # TypeError
```


### Exercise 4: Metaclass Conflict Resolution

Create a combined metaclass for multiple inheritance:

```python
class MetaA(type):
    def a_method(self):
        return "A"

class MetaB(type):
    def b_method(self):
        return "B"

class A(metaclass=MetaA):
    pass

class B(metaclass=MetaB):
    pass

class MetaCombined(MetaA, MetaB):
    pass

class C(A, B, metaclass=MetaCombined):
    pass

c = C()
print(c.a_method())  # "A"
print(c.b_method())  # "B"
```


***

## Interview Questions

### Question 1: Explain the class creation lifecycle

**Answer:**

```
1. `__prepare__()` (metaclass) → Returns namespace dict
2. Class body executes → Populates namespace
3. `__new__()` (metaclass) → Creates class object
4. `__init__()` (metaclass) → Initializes class
5. `__init_subclass__()` (base class) → Called for subclasses
```

```python
class LifecycleMeta(type):
    @classmethod
    def __prepare__(metacls, name, bases):
        print(f"1. __prepare__ for {name}")
        return {}
    
    def __new__(metacls, name, bases, namespace):
        print(f"3. __new__ for {name}")
        return super().__new__(metacls, name, bases, namespace)
    
    def __init__(cls, name, bases, namespace):
        print(f"4. __init__ for {name}")
        super().__init__(name, bases, namespace)

class Base:
    def __init_subclass__(cls):
        print(f"5. __init_subclass__ for {cls.__name__}")

class Child(Base, metaclass=LifecycleMeta):
    pass
```


### Question 2: When would you use `__prepare__()` vs `__new__()`?

**Answer:**

- `__prepare__()`: Return custom namespace (e.g., `OrderedDict`) before class body executes
- `__new__()`: Transform namespace after class body executes, create class object

```python
class OrderedMeta(type):
    @classmethod
    def __prepare__(metacls, name, bases):
        # Before: return ordered namespace
        return OrderedDict()
    
    def __new__(metacls, name, bases, namespace):
        # After: namespace is already ordered, transform it
        namespace['_ordered'] = True
        return super().__new__(metacls, name, bases, namespace)
```


### Question 3: How do you resolve metaclass conflicts?

**Answer:** Three approaches:

1. **Combined metaclass**: `class MetaCombined(MetaA, MetaB): pass`
2. **Common base metaclass**: Both inherit from `BaseMeta`
3. **`__mro_entries__()`**: Substitute virtual class with real bases
```python
# Approach 1
class MetaCombined(MetaA, MetaB):
    pass

class C(A, B, metaclass=MetaCombined):
    pass
```


### Question 4: Compare class decorators and metaclasses

**Answer:**

- **Class decorators**: Post-creation, stackable, simpler, not inherited
- **Metaclasses**: During creation, full control, inherited, complex

```python
# Decorator: simple transformation
def add_method(cls):
    cls.new_method = lambda self: "added"
    return cls

@add_method
class A:
    pass

# Metaclass: framework architecture
class Meta(type):
    def __new__(metacls, name, bases, namespace):
        namespace['new_method'] = lambda self: "metaclass"
        return super().__new__(metacls, name, bases, namespace)

class B(metaclass=Meta):
    pass
```


### Question 5: Implement a validation metaclass

**Answer:**

```python
class ValidatedMeta(type):
    def __new__(metacls, name, bases, namespace):
        validators = {}
        for key, value in namespace.items():
            if not key.startswith('_') and isinstance(value, type):
                validators[key] = value
        
        cls = super().__new__(metacls, name, bases, namespace)
        cls._validators = validators
        
        def __init__(self, **kwargs):
            for field, type_hint in validators.items():
                if field in kwargs:
                    if not isinstance(kwargs[field], type_hint):
                        raise TypeError(f"{field} must be {type_hint}")
                    setattr(self, field, kwargs[field])
        
        cls.__init__ = __init__
        return cls

class User(metaclass=ValidatedMeta):
    name = str
    age = int

user = User(name="Alice", age=30)  # OK
# user = User(name="Alice", age="thirty")  # TypeError
```


***

## Summary

Python provides **multiple advanced hooks** for class creation beyond traditional metaclasses:


| Hook | Purpose | When called |
| :-- | :-- | :-- |
| `__prepare__()` | Return custom namespace | Before class body |
| `__init_subclass__()` | Subclass initialization hook | When subclassing |
| `__class_getitem__()` | Enable `Class[type]` syntax | On subscripting |
| `__mro_entries__()` | Substitute in inheritance | During base resolution |

**Key takeaways:**

1. **`__prepare__()`** enables ordered namespaces for frameworks needing attribute order preservation
2. **`__init_subclass__()`** is a simpler alternative to metaclasses for subclass hooks
3. **`__class_getitem__()`** is essential for generic type classes and type hinting
4. **`__mro_entries__()`** allows dynamic inheritance and factory patterns
5. **Class decorators** are simpler for post-creation transformations; **metaclasses** for full creation control
6. **Metaclass conflicts** in multiple inheritance require combined metaclasses or common bases
7. **Descriptors** can be automatically registered/transformed by metaclasses
8. **ORM and validation frameworks** heavily rely on metaclasses for auto-collection of metadata

Choose the right tool based on complexity: use `__init_subclass__()` for simple initialization, class decorators for post-creation modifications, and metaclasses for framework-level architecture requiring full control over class creation.

