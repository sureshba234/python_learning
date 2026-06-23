<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Metaclasses — Part 1: Foundations

```markdown
# Python Metaclasses — Part 1: Foundations

A comprehensive guide to understanding metaclasses in Python, from foundational concepts to practical applications.

---

## Table of Contents

1. [Introduction](#introduction)
   - [What is a Metaclass?](#what-is-a-metaclass)
   - [Why Metaclasses Exist](#why-metaclasses-exist)
   - [Everything is an Object](#everything-is-an-object)
   - [Classes are Objects](#classes-are-objects)
   - [Why Classes Need a Type](#why-classes-need-a-type)

2. [type()](#type)
   - [type() as an inspector](#type-as-an-inspector)
   - [type() as a class factory](#type-as-a-class-factory)
   - [Creating classes dynamically](#creating-classes-dynamically)

3. [Class Creation Process](#class-creation-process)
   - [Source code to class object](#source-code-to-class-object)
   - [Namespace creation](#namespace-creation)
   - [Executing class body](#executing-class-body)
   - [Creating class object](#creating-class-object)

4. [Understanding type](#understanding-type)
   - [Object hierarchy](#object-hierarchy)
   - [object](#object)
   - [type](#type)
   - [Relationship between them](#relationship-between-them)

5. [Dynamic Class Creation](#dynamic-class-creation)
   - [Creating classes manually](#creating-classes-manually)
   - [Adding attributes dynamically](#adding-attributes-dynamically)
   - [Adding methods dynamically](#adding-methods-dynamically)

6. [Practical Examples](#practical-examples)
   - [Dynamic models](#dynamic-models)
   - [Dynamic configuration classes](#dynamic-configuration-classes)

7. [Best Practices](#best-practices)

8. [Common Mistakes](#common-mistakes)

9. [Exercises](#exercises)

10. [Interview Questions](#interview-questions)

11. [Summary](#summary)

---

## Introduction

### What is a Metaclass?

A **metaclass** is the "class" of a class. Just as a class defines how an object behaves, a metaclass defines how a class behaves. In Python, when you create a class, Python doesn't just create a regular object—it creates a class object, and that class object has a type. That type is the metaclass.

```python
class MyClass:
    pass

# MyClass is a class object
# type(MyClass) is the metaclass
print(type(MyClass))  # <class 'type'>
```

The default metaclass in Python is `type`. When you don't specify a metaclass, Python uses `type` to create your class.

### Why Metaclasses Exist

Metaclasses exist to provide **control over class creation**. They allow you to:

- Automatically modify classes when they're created
- Enforce coding standards or patterns
- Implement design patterns like ORM mappings
- Create APIs that feel natural to use
- Add metadata or attributes to classes automatically

```python
# Without metaclass: manual modification
class User:
    name = "John"
    age = 30

User.metadata = {"created": "2024-01-01"}

# With metaclass: automatic modification
class MetaWithMetadata(type):
    def __new__(mcls, name, bases, namespace):
        namespace["metadata"] = {"created": "2024-01-01"}
        return super().__new__(mcls, name, bases, namespace)

class User(metaclass=MetaWithMetadata):
    name = "John"
    age = 30

print(User.metadata)  # {"created": "2024-01-01"} - automatically added!
```


### Everything is an Object

Python follows a fundamental principle: **everything is an object**. This includes:

- Variables and values
- Functions
- Classes
- Modules
- Even types themselves

```python
# All of these are objects
x = 5
def my_func(): pass
class MyClass: pass
import os

print(type(x))        # <class 'int'>
print(type(my_func))  # <class 'function'>
print(type(MyClass))  # <class 'type'>
print(type(os))       # <class 'module'>

# Even types are objects
print(type(int))      # <class 'type'>
print(type(str))      # <class 'type'>
print(type(type))     # <class 'type'>
```


### Classes are Objects

Classes themselves are objects. When you define a class, Python creates a class object that you can:

- Pass as an argument
- Store in variables
- Add attributes to
- Create instances from

```python
class MyClass:
    pass

# Classes are objects - we can do this:
obj = MyClass  # Store class in variable
print(obj)     # <class 'MyClass'>

instance = obj()  # Create instance using the variable
print(instance)   # <MyClass object at 0x...>

# Add attributes to class dynamically
MyClass.new_attr = "Hello"
print(MyClass.new_attr)  # Hello

# Pass class as argument
def create_and_print(cls):
    instance = cls()
    print(f"Created {cls.__name__}")

create_and_print(MyClass)  # Created MyClass
```


### Why Classes Need a Type

Just as instances need a class to define their behavior, **classes need a type (metaclass) to define how they behave**. This creates a consistent object model:

```
Instance <-- Class --> Metaclass
   obj     -->  MyClass  -->  type
```

```python
# The relationship
class MyClass:
    pass

# Instance → Class
instance = MyClass()
print(type(instance))  # <class 'MyClass'>

# Class → Metaclass
print(type(MyClass))   # <class 'type'>

# Consistency: everything has a type
print(type(5))         # <class 'int'>
print(type("hello"))   # <class 'str'>
print(type(MyClass))   # <class 'type'>
```

Without metaclasses, Python's object model would be inconsistent. Classes would be special objects without a type, breaking the "everything is an object" principle.

---

## type()

### type() as an inspector

The `type()` function serves as an **inspector** that reveals the type of any object:

```python
# Checking types of various objects
print(type(42)))              # <class 'int'>
print(type(3.14)))            # <class 'float'>
print(type("hello")))         # <class 'str'>
print(type(True)))            # <class 'bool'>
print(type(None)))            # <class 'NoneType'>

# Checking types of functions and classes
def my_func(): pass
class MyClass: pass

print(type(my_func))          # <class 'function'>
print(type(MyClass))          # <class 'type'>

# Checking types of instances
instance = MyClass()
print(type(instance))         # <class 'MyClass'>

# type() with isinstance() for type checking
print(isinstance(42, int))    # True
print(isinstance("hello", str))  # True
print(isinstance(instance, MyClass))  # True
```


### type() as a class factory

`type()` can **create classes dynamically** when called with three arguments:

```python
# type(name, bases, namespace)
# name: string name of the class
# bases: tuple of base classes
# namespace: dictionary containing class attributes

# Create a simple class
MyClass = type('MyClass', (), {'attr': 'value'})

instance = MyClass()
print(instance.attr)  # value
print(type(instance))  # <class 'MyClass'>

# Create a class with base classes
class Base:
    def base_method(self):
        return "from base"

Derived = type('Derived', (Base,), {'derived_attr': 'derived'})

derived_instance = Derived()
print(derived_instance.base_method())  # from base
print(derived_instance.derived_attr)   # derived

# Create a class with methods
class_with_method = type(
    'ClassWithMethod',
    (),
    {
        'greet': lambda self: f"Hello from {self.__class__.__name__}"
    }
)

obj = class_with_method()
print(obj.greet())  # Hello from ClassWithMethod
```


### Creating classes dynamically

Dynamic class creation is powerful for **runtime flexibility**:

```python
# Factory function for creating classes
def create_class(class_name, attributes=None, methods=None, bases=()):
    """Create a class dynamically with given attributes and methods."""
    
    namespace = {}
    
    # Add attributes
    if attributes:
        namespace.update(attributes)
    
    # Add methods
    if methods:
        namespace.update(methods)
    
    # Create class using type()
    return type(class_name, bases, namespace)

# Example 1: Simple data class
Person = create_class(
    'Person',
    attributes={
        'name': 'John',
        'age': 30
    }
)

p = Person()
print(p.name, p.age)  # John 30

# Example 2: Class with methods
Calculator = create_class(
    'Calculator',
    methods={
        'add': lambda self, a, b: a + b,
        'subtract': lambda self, a, b: a - b,
        'multiply': lambda self, a, b: a * b
    }
)

calc = Calculator()
print(calc.add(5, 3))        # 8
print(calc.subtract(10, 4))  # 6
print(calc.multiply(7, 6))   # 42

# Example 3: Class inheriting from base
class Animal:
    def speak(self):
        return "Some sound"

Dog = create_class(
    'Dog',
    attributes={'sound': 'Bark'},
    methods={
        'speak': lambda self: self.sound
    },
    bases=(Animal,)
)

dog = Dog()
print(dog.speak())  # Bark
```


---

## Class Creation Process

### Source code to class object

Understanding how Python transforms class source code into a class object:

```python
# What happens when you write:
class MyClass:
    attr1 = "value1"
    
    def method1(self):
        return "method1"

# Step-by-step process:
# 1. Python parses the source code
# 2. Creates a namespace dictionary
# 3. Executes the class body in that namespace
# 4. Calls the metaclass to create the class object

# You can see the namespace that's created:
def show_namespace():
    namespace = {}
    
    # Simulate class body execution
    exec("""
attr1 = "value1"
    
def method1(self):
    return "method1"
    """, namespace)
    
    print("Namespace after executing class body:")
    for key, value in namespace.items():
        print(f"  {key}: {value}")

show_namespace()
```


### Namespace creation

Python creates a **namespace dictionary** to hold class attributes:

```python
# The namespace is a dictionary
class MyClass:
    attr1 = "value1"
    attr2 = 42
    
    def method1(self):
        return "method1"

# Access the namespace via __dict__
print(MyClass.__dict__)
# Contains: attr1, attr2, method1, __module__, __qualname__, etc.

print("\nClass attributes:")
print(f"attr1: {MyClass.attr1}")
print(f"attr2: {MyClass.attr2}")
print(f"method1: {MyClass.method1}")

# The namespace is created before the class object exists
class_debug = type('DebugClass', (), {
    'x': 10,
    'y': 20,
    'add': lambda self: self.x + self.y
})

debug_obj = class_debug()
print(f"\nDynamic class: x={debug_obj.x}, y={debug_obj.y}")
print(f"add(): {debug_obj.add()}")
```


### Executing class body

The class body is **executed as code** in the namespace:

```python
# Class body execution happens in order
class ExecutionOrder:
    print("1. First line in class body")
    
    attr1 = "first"
    print("2. After attr1")
    
    attr2 = "second"
    print("3. After attr2")
    
    def method(self):
        return "method"
    
    print("4. After method definition")

print("\nClass created!")
print(f"attr1: {ExecutionOrder.attr1}")
print(f"attr2: {ExecutionOrder.attr2}")

# Using exec() to simulate class body execution
def simulate_class_execution():
    namespace = {}
    
    code = """
x = 10
y = 20

def multiply(self):
    return self.x * self.y

class_name = "SimulatedClass"
"""
    
    exec(code, namespace)
    
    print("\nNamespace after exec:")
    for key in namespace:
        print(f"  {key}: {namespace[key]}")
    
    return namespace

simulate_class_execution()
```


### Creating class object

After executing the class body, Python calls the **metaclass** to create the class object:

```python
# Custom metaclass to see what happens
class CreationLogger(type):
    def __new__(mcls, name, bases, namespace):
        print(f"\n=== Creating class: {name} ===")
        print(f"Bases: {bases}")
        print(f"Namespace keys: {list(namespace.keys())}")
        print(f"Namespace contents:")
        for key, value in namespace.items():
            if not key.startswith('_'):
                print(f"  {key}: {value}")
        
        # Create the class object
        cls = super().__new__(mcls, name, bases, namespace)
        print(f"=== Class {name} created ===\n")
        return cls

# This will trigger the logger
class LoggedClass(metaclass=CreationLogger):
    attr1 = "value1"
    attr2 = 42
    
    def method(self):
        return "method"

# Use the class
obj = LoggedClass()
print(f"Created instance: {obj}")
print(f"attr1: {obj.attr1}")
print(f"method(): {obj.method()}")
```


---

## Understanding type

### Object hierarchy

Python's object hierarchy forms a **consistent system**:

```
                    type (metaclass)
                    /
                   /
          object (base class)
          /      \
         /        \
    int()       str()       MyClass()
    (instance)  (instance)  (instance)
      |           |           |
      int         str         MyClass
    (class)     (class)     (class)
      |           |           |
      type        type        type
    (metaclass) (metaclass) (metaclass)
```

```python
# Exploring the hierarchy
print("=== Instances and their classes ===")
print(f"type(5): {type(5)}")          # int
print(f"type('hello'): {type('hello')}")  # str
print(f"type(True): {type(True)}")    # bool

print("\n=== Classes and their metaclasses ===")
print(f"type(int): {type(int)}")      # type
print(f"type(str): {type(str)}")      # type
print(f"type(bool): {type(bool)}")    # type

class MyClass:
    pass

print(f"type(MyClass): {type(MyClass)}")  # type

print("\n=== object and type relationship ===")
print(f"type(object): {type(object)}")    # type
print(f"type(type): {type(type)}")        # type
print(f"object is base of all: {isinstance(5, object)}")  # True
```


### object

`object` is the **base class of all classes** in Python:

```python
# object is the ultimate base class
class EmptyClass:
    pass

print(f"isinstance(EmptyClass(), object): {isinstance(EmptyClass(), object)}")
print(f"isinstance(5, object): {isinstance(5, object)}")
print(f"isinstance('hello', object): {isinstance('hello', object)}")

# All classes inherit from object
print(f"\nEmptyClass.__bases__: {EmptyClass.__bases__}")  # (<class 'object'>,)

# object provides basic methods
obj = object()
print(f"\nobject() methods:")
print(f"  __str__: {obj.__str__()}")
print(f"  __repr__: {obj.__repr__()}")
print(f"  __hash__: {obj.__hash__()}")

# Custom class inherits object's methods
class MyClass:
    pass

my_obj = MyClass()
print(f"\nMyClass() inherits from object:")
print(f"  __str__: {my_obj.__str__()}")
print(f"  __repr__: {my_obj.__repr__()}")
```


### type

`type` is the **default metaclass** and a class itself:

```python
# type is the metaclass of all classes
print(f"type(int): {type(int)}")      # type
print(f"type(str): {type(str)}")      # type
print(f"type(MyClass): {type(MyClass)}")  # type

class MyClass:
    pass

# type is also a class - you can create instances of it
print(f"\ntype is a class:")
print(f"  isinstance(type, object): {isinstance(type, object)}")
print(f"  type().__class__: {type().__class__}")

# type itself has type (metaclass is type)
print(f"\ntype's metaclass:")
print(f"  type(type): {type(type)}")  # type

# self-referential: type's metaclass is type
print(f"  type is metaclass of itself: {type(type) is type}")
```


### Relationship between them

The relationship between `object` and `type` is **fundamental and circular**:

```python
# The circular relationship
print("=== The object-type relationship ===")
print(f"type(object): {type(object)}")        # type
print(f"type(type): {type(type)}")            # type
print(f"isinstance(object, type): {isinstance(object, type)}")  # True
print(f"isinstance(type, object): {isinstance(type, object)}")  # True

# Visual representation
print("\n=== Visual diagram ===")
print("""
    object (class)          type (metaclass)
         |                       |
         | type()                | isinstance()
         ↓                       ↓
      type (metaclass)      object (class)
      
    Both are instances of each other!
    - type(object) == type
    - isinstance(type, object) == True
""")

# Every class is:
# 1. An instance of its metaclass (usually type)
# 2. A subclass of object

class MyClass:
    pass

print("\n=== MyClass properties ===")
print(f"isinstance(MyClass, type): {isinstance(MyClass, type)}")  # True
print(f"isinstance(MyClass(), object): {isinstance(MyClass(), object)}")  # True
print(f"MyClass.__bases__: {MyClass.__bases__}")  # (<class 'object'>,)
```


---

## Dynamic Class Creation

### Creating classes manually

Manual class creation using `type()` gives you **full control**:

```python
# Manual class creation step by step

# Step 1: Define the namespace
namespace = {
    'attr1': 'value1',
    'attr2': 42,
    'greet': lambda self: f"Hello, I'm {self.__class__.__name__}"
}

# Step 2: Create the class
ManualClass = type('ManualClass', (), namespace)

# Step 3: Use the class
instance = ManualClass()
print(f"attr1: {instance.attr1}")
print(f"attr2: {instance.attr2}")
print(f"greet(): {instance.greet()}")

# More complex example with inheritance
class Base:
    def base_method(self):
        return "base method"

namespace2 = {
    'derived_attr': 'derived value',
    'derived_method': lambda self: "derived method"
}

DerivedClass = type('DerivedClass', (Base,), namespace2)

derived = DerivedClass()
print(f"\nDerived class:")
print(f"  base_method(): {derived.base_method()}")
print(f"  derived_method(): {derived.derived_method()}")
print(f"  derived_attr: {derived.derived_attr}")
```


### Adding attributes dynamically

Add attributes to classes **after creation**:

```python
class MyClass:
    pass

# Add attribute to class
MyClass.new_attr = "Added dynamically"
print(f"MyClass.new_attr: {MyClass.new_attr}")

# All instances get the attribute
obj1 = MyClass()
obj2 = MyClass()
print(f"obj1.new_attr: {obj1.new_attr}")
print(f"obj2.new_attr: {obj2.new_attr}")

# Add attribute to specific instance
obj1.instance_attr = "Only for obj1"
print(f"\nobj1.instance_attr: {obj1.instance_attr}")
print(f"obj2 has instance_attr?: {hasattr(obj2, 'instance_attr')}")

# Add attribute using setattr()
setattr(MyClass, 'another_attr', 123)
print(f"\nsetattr result: {MyClass.another_attr}")

# Dynamic attribute creation in a loop
class DynamicAttrs:
    pass

for i in range(5):
    setattr(DynamicAttrs, f'attr_{i}', i * 10)

obj = DynamicAttrs()
for i in range(5):
    print(f"  attr_{i}: {obj.attr_{i}}")
```


### Adding methods dynamically

Add methods to classes **dynamically**:

```python
class Calculator:
    pass

# Add method to class
def add(self, a, b):
    return a + b

def subtract(self, a, b):
    return a - b

Calculator.add = add
Calculator.subtract = subtract

calc = Calculator()
print(f"add(5, 3): {calc.add(5, 3)}")
print(f"subtract(10, 4): {calc.subtract(10, 4)}")

# Add method using setattr()
setattr(Calculator, 'multiply', lambda self, a, b: a * b)
print(f"multiply(7, 6): {calc.multiply(7, 6)}")

# Add method to instance (only affects that instance)
def instance_method(self):
    return "Only for this instance"

calc.instance_method = instance_method
print(f"\ncalc.instance_method(): {calc.instance_method(calc)}")

# Another instance doesn't have it
calc2 = Calculator()
print(f"calc2 has instance_method?: {hasattr(calc2, 'instance_method')}")
```


---

## Practical Examples

### Dynamic models

Create **dynamic data models** for various use cases:

```python
# Example 1: Dynamic ORM-like model
class ModelMeta(type):
    def __new__(mcls, name, bases, namespace):
        # Add automatic attributes
        namespace['_fields'] = []
        namespace['_data'] = {}
        
        # Collect field names
        for key, value in namespace.items():
            if not key.startswith('_') and not callable(value):
                namespace['_fields'].append(key)
        
        return super().__new__(mcls, name, bases, namespace)

class Model(metaclass=ModelMeta):
    def __setitem__(self, key, value):
        self._data[key] = value
    
    def __getitem__(self, key):
        return self._data.get(key)
    
    def __repr__(self):
        return f"{self.__class__.__name__}({self._data})"

# Create dynamic models
class User(Model):
    name = None
    age = None
    email = None

class Product(Model):
    name = None
    price = None
    quantity = None

# Use the models
user = User()
user['name'] = 'John'
user['age'] = 30
user['email'] = 'john@example.com'

print(f"User: {user}")
print(f"User fields: {User._fields}")

product = Product()
product['name'] = 'Laptop'
product['price'] = 999.99
product['quantity'] = 5

print(f"Product: {product}")
print(f"Product fields: {Product._fields}")

# Example 2: Dynamic API response model
def create_response_model(class_name, fields):
    """Create a model for API responses."""
    namespace = {
        '_fields': fields,
        '_data': {}
    }
    
    for field in fields:
        namespace[field] = None
    
    namespace['__init__'] = lambda self, data=None: self._data.update(data or {})
    namespace['__repr__'] = lambda self: f"{class_name}({self._data})"
    
    return type(class_name, (), namespace)

# Create models for different API endpoints
UserResponse = create_response_model('UserResponse', ['id', 'username', 'email'])
ProductResponse = create_response_model('ProductResponse', ['id', 'name', 'price'])

user_resp = UserResponse()
user_resp.__init__({'id': 1, 'username': 'john_doe', 'email': 'john@example.com'})

print(f"\nAPI User: {user_resp}")
```


### Dynamic configuration classes

Create **configuration classes** dynamically:

```python
# Example 1: Configuration from dictionary
def create_config_class(config_name, config_dict):
    """Create a configuration class from a dictionary."""
    
    namespace = {
        '__doc__': f'Configuration class: {config_name}'
    }
    
    # Add all config items as attributes
    for key, value in config_dict.items():
        namespace[key] = value
    
    # Add __repr__ for nice display
    namespace['__repr__'] = lambda self: f"{config_name}({self.__dict__})"
    
    return type(config_name, (), namespace)

# Configuration dictionary
app_config = {
    'debug': True,
    'host': 'localhost',
    'port': 8000,
    'database': 'postgresql://localhost/mydb',
    'max_connections': 100
}

# Create config class
Config = create_config_class('AppConfig', app_config)

# Use it
config = Config()
print(f"Config: {config}")
print(f"Debug: {config.debug}")
print(f"Host: {config.host}")
print(f"Port: {config.port}")

# Example 2: Nested configuration
def create_nested_config(config_dict, parent_name='Config'):
    """Create nested configuration classes."""
    
    config_classes = {}
    
    for key, value in config_dict.items():
        if isinstance(value, dict):
            # Create nested config class
            nested_name = f"{parent_name}{key.capitalize()}"
            nested_config = create_config_class(nested_name, value)
            config_classes[key] = nested_config
            config_classes[key + '_class'] = nested_config
    
    # Create main config class
    namespace = {}
    for key, value in config_dict.items():
        if isinstance(value, dict):
            namespace[key] = config_classes[key]()
        else:
            namespace[key] = value
    
    MainConfig = type(parent_name, (), namespace)
    return MainConfig()

# Nested configuration
nested_config = {
    'database': {
        'host': 'localhost',
        'port': 5432,
        'name': 'mydb'
    },
    'api': {
        'host': '0.0.0.0',
        'port': 8000,
        'timeout': 30
    },
    'debug': True
}

app_config_obj = create_nested_config(nested_config)
print(f"\nNested Config:")
print(f"  Database host: {app_config_obj.database.host}")
print(f"  Database port: {app_config_obj.database.port}")
print(f"  API host: {app_config_obj.api.host}")
print(f"  API port: {app_config_obj.api.port}")
print(f"  Debug: {app_config_obj.debug}")
```


---

## Best Practices

### When to use metaclasses

Use metaclasses when you need **class-level automation**:

```python
# GOOD USE CASES:

# 1. ORM frameworks (like Django, SQLAlchemy)
class ORMMeta(type):
    def __new__(mcls, name, bases, namespace):
        # Auto-register fields for ORM
        fields = {}
        for key, value in namespace.items():
            if not key.startswith('_') and not callable(value):
                fields[key] = value
        namespace['_fields'] = fields
        return super().__new__(mcls, name, bases, namespace)

class Model(metaclass=ORMMeta):
    pass

class User(Model):
    name = "John"
    age = 30

print(f"User fields: {User._fields}")

# 2. API serialization
class SerializeMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['_serializable'] = [
            key for key, value in namespace.items()
            if not key.startswith('_') and not callable(value)
        ]
        return super().__new__(mcls, name, bases, namespace)

class Serializable(metaclass=SerializeMeta):
    def to_dict(self):
        return {key: getattr(self, key) for key in self._serializable}

class Event(Serializable):
    title = "Meeting"
    date = "2024-01-01"

event = Event()
print(f"Event dict: {event.to_dict()}")

# 3. Plugin systems
class PluginMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['is_plugin'] = True
        namespace['plugin_name'] = name
        return super().__new__(mcls, name, bases, namespace)

class Plugin(metaclass=PluginMeta):
    pass

class MyPlugin(Plugin):
    pass

print(f"MyPlugin is plugin: {MyPlugin.is_plugin}")
print(f"MyPlugin name: {MyPlugin.plugin_name}")
```


### When NOT to use metaclasses

Avoid metaclasses for **simple cases**:

```python
# BAD USE CASES (use alternatives):

# 1. Simple attribute addition → use __init__ or class attributes
# DON'T:
class BadMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['added'] = True
        return super().__new__(mcls, name, bases, namespace)

class BadClass(metaclass=BadMeta):
    pass

# DO:
class GoodClass:
    added = True

# 2. Simple method injection → use mixins or inheritance
# DON'T:
class MethodMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['common_method'] = lambda self: "common"
        return super().__new__(mcls, name, bases, namespace)

class WithMethod(metaclass=MethodMeta):
    pass

# DO:
class CommonMixin:
    def common_method(self):
        return "common"

class WithMixin(CommonMixin):
    pass

# 3. Simple validation → use __init__ or property
# DON'T:
class ValidateMeta(type):
    def __new__(mcls, name, bases, namespace):
        # Complex validation logic
        return super().__new__(mcls, name, bases, namespace)

# DO:
class Validated:
    def __init__(self, value):
        if value < 0:
            raise ValueError("Value must be positive")
        self.value = value
```


---

## Common Mistakes

### Mistake 1: Confusing class and metaclass

```python
# WRONG: Thinking the class is the metaclass
class MyClass:
    pass

# This is the class, not the metaclass
print(f"MyClass: {MyClass}")

# This is the metaclass
print(f"type(MyClass): {type(MyClass)}")  # type

# Correct:
instance = MyClass()
print(f"Instance's class: {type(instance)}")  # MyClass
print(f"Class's metaclass: {type(MyClass)}")  # type
```


### Mistake 2: Incorrect metaclass syntax

```python
# WRONG: Old syntax
class WrongMeta(type):
    pass

class WrongClass(WrongMeta):  # This makes WrongMeta a base class!
    pass

# RIGHT: Modern syntax (Python 3+)
class RightMeta(type):
    pass

class RightClass(metaclass=RightMeta):  # This sets RightMeta as metaclass
    pass

print(f"WrongClass metaclass: {type(WrongClass)}")  # WrongMeta (base class)
print(f"RightClass metaclass: {type(RightClass)}")  # RightMeta (metaclass)
```


### Mistake 3: Not calling super() in metaclass

```python
# WRONG: Not calling super().__new__()
class BrokenMeta(type):
    def __new__(mcls, name, bases, namespace):
        # Missing super() call!
        namespace['broken'] = True
        # No return statement or super() call

# This will fail or create broken classes

# RIGHT: Always call super()
class CorrectMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['correct'] = True
        return super().__new__(mcls, name, bases, namespace)

class CorrectClass(metaclass=CorrectMeta):
    pass

print(f"CorrectClass.correct: {CorrectClass.correct}")
```


### Mistake 4: Metaclass conflicts

```python
# WRONG: Multiple metaclasses in inheritance
class MetaA(type):
    pass

class MetaB(type):
    pass

# This causes a conflict!
# class ConflictA(metaclass=MetaA):
#     pass
# class ConflictB(metaclass=MetaB):
#     pass
# class Conflict(ConflictA, ConflictB):  # Error!

# RIGHT: Create a combined metaclass
class MetaCombined(MetaA, MetaB):
    pass

class CombinedA(metaclass=MetaCombined):
    pass

class CombinedB(metaclass=MetaCombined):
    pass

class Combined(CombinedA, CombinedB):  # Works!
    pass
```


---

## Exercises

### Exercise 1: Basic understanding

```python
# 1. What is type(MyClass) for any class MyClass?
# 2. What is type(5)?
# 3. What is type(type)?

class MyClass:
    pass

# Fill in the answers:
answer1 = type(MyClass)  # ?
answer2 = type(5)        # ?
answer3 = type(type)     # ?

print(f"1. {answer1}")
print(f"2. {answer2}")
print(f"3. {answer3}")
```


### Exercise 2: Dynamic class creation

```python
# Create a class dynamically with:
# - Name: "DynamicPerson"
# - Attributes: name, age
# - Method: greet() that returns "Hello, I'm {name}"

# Your code here:
DynamicPerson = type('DynamicPerson', (), {
    'name': 'John',
    'age': 30,
    'greet': lambda self: f"Hello, I'm {self.name}"
})

person = DynamicPerson()
print(f"Name: {person.name}")
print(f"Age: {person.age}")
print(f"Greet: {person.greet()}")
```


### Exercise 3: Simple metaclass

```python
# Create a metaclass that adds a 'created_by' attribute to all classes

class CreatedByMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['created_by'] = 'Metaclass Magic'
        return super().__new__(mcls, name, bases, namespace)

class AutoClass(metaclass=CreatedByMeta):
    pass

print(f"AutoClass.created_by: {AutoClass.created_by}")
```


### Exercise 4: Method injection metaclass

```python
# Create a metaclass that automatically adds a 'to_dict()' method

class ToDictMeta(type):
    def __new__(mcls, name, bases, namespace):
        def to_dict(self):
            return {key: getattr(self, key) for key in namespace 
                    if not key.startswith('_') and not callable(namespace[key])}
        namespace['to_dict'] = to_dict
        return super().__new__(mcls, name, bases, namespace)

class DataClass(metaclass=ToDictMeta):
    name = "Test"
    value = 123

obj = DataClass()
print(f"to_dict(): {obj.to_dict()}")
```


### Exercise 5: Class validator

```python
# Create a metaclass that validates classes have a 'required' attribute

class RequiredMeta(type):
    def __new__(mcls, name, bases, namespace):
        if 'required' not in namespace:
            raise TypeError(f"{name} must have a 'required' attribute")
        return super().__new__(mcls, name, bases, namespace)

class ValidClass(metaclass=RequiredMeta):
    required = True

# This should fail:
# class InvalidClass(metaclass=RequiredMeta):
#     pass

print(f"ValidClass.required: {ValidClass.required}")
```


---

## Interview Questions

### Question 1: Basic Concept

**What is a metaclass in Python? Explain the relationship between objects, classes, and metaclasses.**

<details>
<summary>Solution</summary>

A metaclass is the "class" of a class. It defines how a class behaves, just as a class defines how an object behaves.

Relationship:
- Objects are instances of classes
- Classes are instances of metaclasses (usually `type`)
- Everything in Python is an object

```python
class MyClass:
    pass

instance = MyClass()
print(type(instance))  # MyClass (class)
print(type(MyClass))   # type (metaclass)
```
</details>

### Question 2: type() function

**Explain the two uses of the `type()` function and demonstrate creating a class dynamically.**

<details>
<summary>Solution</summary>

`type()` has two uses:
1. As an inspector: `type(obj)` returns the type of an object
2. As a class factory: `type(name, bases, namespace)` creates a class

```python
# As inspector
print(type(5))  # int

# As class factory
MyClass = type('MyClass', (), {'attr': 'value'})
instance = MyClass()
print(instance.attr)  # value
```
</details>

### Question 3: Metaclass syntax

**How do you specify a metaclass in Python 3? Show an example.**

<details>
<summary>Solution</summary>

In Python 3, use the `metaclass` keyword argument:

```python
class MyMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace['meta_attr'] = 'added by metaclass'
        return super().__new__(mcls, name, bases, namespace)

class MyClass(metaclass=MyMeta):
    pass

print(MyClass.meta_attr)  # added by metaclass
```
</details>

### Question 4: Class creation process

**Describe the steps Python takes to create a class from source code.**

<details>
<summary>Solution</summary>

1. Parse the source code
2. Create a namespace dictionary
3. Execute the class body in that namespace
4. Call the metaclass's `__new__()` to create the class object
5. Call the metaclass's `__init__()` to initialize the class

```python
class DebugMeta(type):
    def __new__(mcls, name, bases, namespace):
        print(f"Creating {name} with namespace: {list(namespace.keys())}")
        return super().__new__(mcls, name, bases, namespace)

class DebugClass(metaclass=DebugMeta):
    attr1 = "value"
    def method(self): pass
```
</details>

### Question 5: Practical application

**When would you use metaclasses? Give a real-world example.**

<details>
<summary>Solution</summary>

Use metaclasses for class-level automation:

Real-world example: ORM (Object-Relational Mapping)

```python
class ORMMeta(type):
    def __new__(mcls, name, bases, namespace):
        fields = {k: v for k, v in namespace.items() 
                  if not k.startswith('_') and not callable(v)}
        namespace['_fields'] = fields
        return super().__new__(mcls, name, bases, namespace)

class Model(metaclass=ORMMeta):
    pass

class User(Model):
    name = ""
    age = 0

print(User._fields)  # {'name': '', 'age': 0}
```

Used in Django models, SQLAlchemy, etc.
</details>

### Question 6: object and type

**Explain the relationship between `object` and `type`. Why is it circular?**

<details>
<summary>Solution</summary>

The relationship is circular:
- `type(object)` is `type` (object's metaclass is type)
- `isinstance(type, object)` is `True` (type is an instance of object)
- `type(type)` is `type` (type's metaclass is itself)

```python
print(type(object))      # type
print(isinstance(type, object))  # True
print(type(type))        # type
```

This maintains consistency: everything is an object, including types themselves.
</details>

---

## Summary

### Key Takeaways

1. **Metaclass is the class of a class**: It defines how classes behave, just as classes define how objects behave.
2. **Default metaclass is `type`**: Every class you create without specifying a metaclass uses `type` as its metaclass.
3. **Everything is an object**: Including classes themselves, which are instances of their metaclass.
4. **`type()` has dual purpose**:
    - Inspector: `type(obj)` returns the type
    - Factory: `type(name, bases, namespace)` creates a class
5. **Class creation process**:
    - Parse source code
    - Create namespace dictionary
    - Execute class body
    - Call metaclass to create class object
6. **object-type relationship**: Circular and fundamental to Python's object model.

### When to Use Metaclasses

✅ **Use when**:

- Building ORM frameworks
- Creating API serialization
- Implementing plugin systems
- Automatic class modification

❌ **Don't use when**:

- Simple attribute addition (use `__init__`)
- Simple method injection (use mixins)
- Simple validation (use properties)


### Next Steps

In **Part 2**, we'll explore:

- Metaclass methods (`__new__`, `__init__`, `__call__`)
- Advanced metaclass patterns
- Metaclass inheritance
- Real-world frameworks using metaclasses

```
Part 1: Foundations (This guide)
    ↓
Part 2: Advanced Metaclasses
    ↓
Part 3: Metaclasses in Real Frameworks
```


---

**Remember**: Metaclasses are powerful but should be used judiciously. As the Python community says: "Metaclasses are deeper magic than 99% of users should ever worry about." - Guido van Rossum

Start with understanding, practice with the exercises, and you'll master metaclasses!

```
```

