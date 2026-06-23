<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python classmethod and staticmethod — Part 2: Advanced Topics and Internals

## Table of Contents

1. [Alternative Constructors](#alternative-constructors)
2. [Inheritance Behavior](#inheritance-behavior)
3. [Dataclasses and Class Methods](#dataclasses-and-class-methods)
4. [Generic Classes and Class Methods](#generic-classes-and-class-methods)
5. [Descriptor Foundations](#descriptor-foundations)
6. [How @classmethod Works Internally](#how-classmethod-works-internally)
7. [How @staticmethod Works Internally](#how-staticmethod-works-internally)
8. [Reimplementing classmethod](#reimplementing-classmethod)
9. [Reimplementing staticmethod](#reimplementing-staticmethod)
10. [Attribute Lookup Interaction](#attribute-lookup-interaction)
11. [CPython Internals](#cpython-internals)
12. [Performance Considerations](#performance-considerations)
13. [Design Patterns](#design-patterns)
14. [Common Anti-Patterns](#common-anti-patterns)
15. [Debugging Method Binding Issues](#debugging-method-binding-issues)
16. [Advanced Exercises](#advanced-exercises)
17. [Expert Interview Questions](#expert-interview-questions)
18. [Complete Cheat Sheet](#complete-cheat-sheet)

***

## Alternative Constructors

### Using @classmethod

`@classmethod` is the go-to tool for creating alternative constructors that enable flexible object initialization.

#### Factory Methods

Factory methods create instances based on different input scenarios:

```python
from datetime import datetime

class Event:
    def __init__(self, name, start_time, end_time):
        self.name = name
        self.start_time = start_time
        self.end_time = end_time
    
    @classmethod
    def from_datetime_string(cls, name, start_str, end_str, format="%Y-%m-%d %H:%M"):
        """Create Event from datetime strings"""
        start = datetime.strptime(start_str, format)
        end = datetime.strptime(end_str, format)
        return cls(name, start, end)
    
    @classmethod
    def all_day(cls, name, date_str, format="%Y-%m-%d"):
        """Create an all-day event"""
        date = datetime.strptime(date_str, format)
        start = date.replace(hour=0, minute=0)
        end = date.replace(hour=23, minute=59)
        return cls(name, start, end)
    
    @classmethod
    def from_duration(cls, name, start_str, duration_minutes, format="%Y-%m-%d %H:%M"):
        """Create Event from start time and duration"""
        start = datetime.strptime(start_str, format)
        end = start.replace(minute=start.minute + duration_minutes)
        return cls(name, start, end)

# Usage
event1 = Event.from_datetime_string(
    "Meeting", 
    "2024-06-22 09:00", 
    "2024-06-22 10:30"
)

event2 = Event.all_day("Conference", "2024-06-23")

event3 = Event.from_duration(
    "Workshop", 
    "2024-06-22 14:00", 
    90
)
```


#### Named Constructors

Named constructors provide semantic clarity for different construction patterns:

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    @classmethod
    def square(cls, side):
        """Create a square with equal sides"""
        return cls(side, side)
    
    @classmethod
    def from_area(cls, area, ratio=1.0):
        """Create rectangle from area and width:height ratio"""
        width = (area * ratio) ** 0.5
        height = width / ratio
        return cls(width, height)
    
    @classmethod
    def from_diagonal(cls, diagonal, ratio=1.0):
        """Create rectangle from diagonal length and ratio"""
        width = diagonal * (ratio / (1 + ratio**2)) ** 0.5
        height = width / ratio
        return cls(width, height)

# Usage
rect1 = Rectangle(5, 3)
rect2 = Rectangle.square(10)
rect3 = Rectangle.from_area(50, ratio=2.0)
rect4 = Rectangle.from_diagonal(10, ratio=1.5)
```


#### Parsing Methods

Parsing methods convert string representations into objects:

```python
import json
from typing import Optional

class Person:
    def __init__(self, name: str, age: int, email: Optional[str] = None):
        self.name = name
        self.age = age
        self.email = email
    
    @classmethod
    def from_json(cls, json_str: str):
        """Create Person from JSON string"""
        data = json.loads(json_str)
        return cls(data["name"], data["age"], data.get("email"))
    
    @classmethod
    def from_dict(cls, data: dict):
        """Create Person from dictionary"""
        return cls(data["name"], data["age"], data.get("email"))
    
    @classmethod
    def from_csv_line(cls, line: str):
        """Create Person from CSV line: name,age,email"""
        parts = line.strip().split(",")
        name, age = parts[0], int(parts[1])
        email = parts[2] if len(parts) > 2 else None
        return cls(name, age, email)
    
    @classmethod
    def create_anonymous(cls):
        """Create an anonymous person"""
        return cls("Unknown", 0)

# Usage
person1 = Person.from_json('{"name": "Alice", "age": 30, "email": "alice@example.com"}')
person2 = Person.from_dict({"name": "Bob", "age": 25})
person3 = Person.from_csv_line("Charlie,40,charlie@example.com")
person4 = Person.create_anonymous()
```


#### Configuration Loading

Configuration loading creates objects from configuration sources:

```python
import yaml
from pathlib import Path

class DatabaseConfig:
    def __init__(self, host: str, port: int, username: str, password: str):
        self.host = host
        self.port = port
        self.username = username
        self.password = password
    
    @classmethod
    def from_yaml_file(cls, filepath: str):
        """Load config from YAML file"""
        with Path(filepath).open() as f:
            data = yaml.safe_load(f)
        return cls(**data)
    
    @classmethod
    def from_env(cls, prefix: str = "DB"):
        """Load config from environment variables"""
        import os
        return cls(
            host=os.getenv(f"{prefix}_HOST", "localhost"),
            port=int(os.getenv(f"{prefix}_PORT", "5432")),
            username=os.getenv(f"{prefix}_USERNAME", "user"),
            password=os.getenv(f"{prefix}_PASSWORD", "pass")
        )
    
    @classmethod
    def development(cls):
        """Create development configuration"""
        return cls("localhost", 5432, "dev_user", "dev_pass")
    
    @classmethod
    def production(cls, host: str):
        """Create production configuration"""
        return cls(host, 5432, "prod_user", "prod_pass")

# Usage
config1 = DatabaseConfig.development()
config2 = DatabaseConfig.production("db.example.com")
```


***

## Inheritance Behavior

### Class Methods

#### Dynamic Dispatch

Class methods exhibit dynamic dispatch - they receive the actual class being called, not the class where they're defined:

```python
class Base:
    @classmethod
    def create(cls):
        """Create instance - uses dynamic dispatch"""
        return cls()
    
    @classmethod
    def info(cls):
        return f"Class: {cls.__name__}"

class Child(Base):
    @classmethod
    def info(cls):
        """Override to add custom info"""
        return f"{super().info()}, Type: Child"

# Dynamic dispatch in action
base_obj = Base.create()  # Creates Base instance
child_obj = Child.create()  # Creates Child instance!

print(Base.info())  # "Class: Base"
print(Child.info())  # "Class: Child, Type: Child"
```


#### Subclass Behavior

Subclasses automatically inherit and benefit from dynamic dispatch:

```python
class Shape:
    def __init__(self, color="white"):
        self.color = color
    
    @classmethod
    def create_white(cls):
        return cls("white")
    
    @classmethod
    def create_black(cls):
        return cls("black")
    
    @classmethod
    def description(cls):
        return f"Shape: {cls.__name__}"

class Circle(Shape):
    def __init__(self, radius=1, color="white"):
        super().__init__(color)
        self.radius = radius
    
    @classmethod
    def description(cls):
        return f"Circle with radius {self.radius if hasattr(self, 'radius') else '?'}"

class Square(Shape):
    def __init__(self, side=1, color="white"):
        super().__init__(color)
        self.side = side

# Subclass automatically gets correct cls
circle = Circle.create_white()  # Circle instance, not Shape
square = Square.create_black()  # Square instance, not Shape

print(Circle.description())  # "Shape: Circle"
print(Square.description())  # "Shape: Square"
```


### Static Methods

#### Inheritance Behavior

Static methods don't participate in dynamic dispatch - they receive no automatic class reference:

```python
class Base:
    @staticmethod
    def helper():
        """Static helper - no cls available"""
        return "Base helper"
    
    @staticmethod
    def create():
        """Cannot create instances without explicit class name"""
        return Base()  # Must use Base explicitly

class Child(Base):
    @staticmethod
    def helper():
        return "Child helper"

# Static methods behave like regular functions
print(Base.helper())  # "Base helper"
print(Child.helper())  # "Child helper" (if overridden)

# Cannot use dynamic dispatch
base_obj = Base.create()  # Works
child_obj = Child.create()  # Still creates Base instance!
```


#### Method Overriding

Static methods can be overridden but don't have dynamic binding:

```python
class Logger:
    @staticmethod
    def log(message):
        print(f"[LOG] {message}")
    
    @staticmethod
    def create_console_logger():
        return ConsoleLogger()

class ConsoleLogger(Logger):
    @staticmethod
    def log(message):
        print(f"[CONSOLE] {message}")
    
    # This still returns Logger, not ConsoleLogger!
    # @staticmethod
    # def create_console_logger():
    #     return Logger()  # Wrong!

# Override with classmethod for proper behavior
class BetterLogger:
    @classmethod
    def log(cls, message):
        print(f"[{cls.__name__}] {message}")
    
    @classmethod
    def create(cls):
        return cls()

class BetterConsoleLogger(BetterLogger):
    @classmethod
    def log(cls, message):
        print(f"[CONSOLE] {message}")

# Now works correctly
logger1 = BetterLogger.create()  # BetterLogger
logger2 = BetterConsoleLogger.create()  # BetterConsoleLogger!
```


***

## Dataclasses and Class Methods

Dataclasses work seamlessly with class methods for alternative constructors:

```python
from dataclasses import dataclass
from typing import Optional
from datetime import datetime

@dataclass
class Product:
    name: str
    price: float
    quantity: int = 0
    created_at: Optional[datetime] = None
    
    @classmethod
    def from_dict(cls, data: dict):
        """Create from dictionary"""
        return cls(
            name=data["name"],
            price=data["price"],
            quantity=data.get("quantity", 0),
            created_at=data.get("created_at")
        )
    
    @classmethod
    def create_sample(cls, name: str = "Sample", price: float = 0.0):
        """Create a sample product"""
        return cls(name=name, price=price, quantity=100)
    
    @classmethod
    def from_json_string(cls, json_str: str):
        """Create from JSON string"""
        import json
        data = json.loads(json_str)
        return cls.from_dict(data)
    
    def apply_discount(self, percentage: float):
        """Apply discount to price"""
        self.price = self.price * (1 - percentage / 100)

# Usage
product1 = Product("Laptop", 999.99, 10)
product2 = Product.from_dict({
    "name": "Phone",
    "price": 499.99,
    "quantity": 50
})
product3 = Product.create_sample("Test Product", 9.99)
product4 = Product.from_json_string('{"name": "Tablet", "price": 299.99}')

print(product1)  # Product(name='Laptop', price=999.99, quantity=10, created_at=None)
print(product2)  # Product(name='Phone', price=499.99, quantity=50, created_at=None)
```

Advanced dataclass with validation:

```python
from dataclasses import dataclass
from typing import List
import re

@dataclass
class User:
    username: str
    email: str
    age: int
    roles: List[str] = []
    
    @classmethod
    def create_admin(cls, username: str, email: str, age: int):
        """Create admin user with default roles"""
        return cls(username, email, age, roles=["admin", "user"])
    
    @classmethod
    def create_guest(cls, username: str):
        """Create guest user"""
        return cls(username, f"{username}@guest.local", 0, roles=["guest"])
    
    @classmethod
    def from_registration_form(cls, username: str, email: str, age_str: str):
        """Create from registration form data with validation"""
        if not re.match(r"[a-zA-Z0-9_]{3,20}", username):
            raise ValueError("Invalid username")
        
        if not re.match(r"[^@]+@[^@]+\.[^@]+", email):
            raise ValueError("Invalid email")
        
        try:
            age = int(age_str)
            if age < 0 or age > 150:
                raise ValueError("Invalid age")
        except ValueError:
            raise ValueError("Age must be a number")
        
        return cls(username, email, age)
    
    def is_adult(self):
        return self.age >= 18

# Usage
admin = User.create_admin("admin_user", "admin@example.com", 30)
guest = User.create_guest("guest123")
user = User.from_registration_form("john_doe", "john@example.com", "25")

print(admin)  # User(username='admin_user', email='admin@example.com', age=30, roles=['admin', 'user'])
print(guest)  # User(username='guest123', email='guest123@guest.local', age=0, roles=['guest'])
```


***

## Generic Classes and Class Methods

Generic classes leverage classmethods for type-safe factory methods:

```python
from typing import TypeVar, Generic, List, Optional

T = TypeVar('T')

class Container(Generic[T]):
    def __init__(self, value: T):
        self.value = value
    
    @classmethod
    def empty(cls):
        """Create empty container - returns Container[Any]"""
        return cls(None)
    
    @classmethod
    def from_list(cls, items: List[T]):
        """Create container from list (first item)"""
        if not items:
            return cls.empty()
        return cls(items[0])
    
    @classmethod
    def create_default(cls):
        """Create with default value for type"""
        return cls(None)

# Usage with specific types
int_container = Container[int](42)
str_container = Container[str]("hello")

# Factory methods preserve type
int_from_list = Container[int].from_list([1, 2, 3])  # Container[int]
str_from_list = Container[str].from_list(["a", "b"])  # Container[str]

print(int_container.value)  # 42
print(int_from_list.value)  # 1
```

Advanced generic with type conversion:

```python
from typing import TypeVar, Generic, Callable

T = TypeVar('T')
U = TypeVar('U')

class DataProcessor(Generic[T]):
    def __init__(self, data: T):
        self.data = data
    
    @classmethod
    def from_string(cls, data: str, converter: Callable[str, T]):
        """Create from string with converter function"""
        return cls(converter(data))
    
    @classmethod
    def from_json(cls, json_str: str):
        """Create from JSON (assumes dict)"""
        import json
        return cls(json.loads(json_str))
    
    def transform(self, func: Callable[T, U]) -> 'DataProcessor[U]':
        """Transform data to new type"""
        return DataProcessor[U](func(self.data))

# Usage
int_processor = DataProcessor[int].from_string("42", int)
float_processor = DataProcessor[float].from_string("3.14", float)
dict_processor = DataProcessor.from_json('{"key": "value"}')

# Transform preserves generic nature
transformed = int_processor.transform(lambda x: x * 2)  # DataProcessor[int]
str_transformed = int_processor.transform(lambda x: str(x))  # DataProcessor[str]

print(int_processor.data)  # 42
print(transformed.data)  # 84
print(str_transformed.data)  # "42"
```


***

## Descriptor Foundations

### Functions as Descriptors

Functions in Python are descriptors that implement `__get__`:

```python
class MyClass:
    def method(self):
        return "method"

# Functions are descriptors
func = MyClass.method
print(type(func))  # <class 'function'>

# Accessing via class returns the function itself
print(MyClass.method)  # <function method at ...>

# Accessing via instance returns a bound method
obj = MyClass()
print(obj.method)  # <bound method MyClass.method of ...>
```


### Bound Methods

Bound methods wrap the function with the instance:

```python
class Calculator:
    def add(self, a, b):
        return a + b
    
    @staticmethod
    def multiply(a, b):
        return a * b
    
    @classmethod
    def info(cls):
        return f"Calculator: {cls.__name__}"

calc = Calculator()

# Bound method: function + instance
add_method = calc.add
print(add_method)  # <bound method Calculator.add of ...>
print(add_method(5, 3))  # 8 (instance automatically passed as self)

# Static method: no binding
mul_method = calc.multiply
print(mul_method)  # <function multiply at ...>
print(mul_method(5, 3))  # 15 (no automatic argument)

# Class method: bound to class
info_method = calc.info
print(info_method)  # <bound method Calculator.info of Calculator>
print(info_method())  # "Calculator: Calculator" (class automatically passed as cls)
```


### Method Binding Process

The binding process happens during attribute access:

```python
class DescriptorDemo:
    def __get__(self, obj, objtype=None):
        print(f"__get__ called: obj={obj}, objtype={objtype}")
        return self
    
    def method(self):
        return "method"

class MyClass:
    demo = DescriptorDemo()
    
    def regular_method(self):
        return "regular"

obj = MyClass()

# Accessing descriptor
print(obj.demo)  # __get__ called with obj and objtype

# Accessing regular method
print(obj.regular_method)  # Function's __get__ binds to obj
```


***

## How @classmethod Works Internally

### Descriptor Behavior

`@classmethod` creates a descriptor that binds the class:

```python
class MyClass:
    @classmethod
    def cls_method(cls):
        return f"Class: {cls.__name__}"

# Internally, classmethod is a descriptor
method_descriptor = MyClass.__dict__['cls_method']
print(type(method_descriptor))  # <class 'classmethod'>

# The descriptor's __get__ returns a bound method
print(method_descriptor.__get__(None, MyClass))  # <bound method MyClass.cls_method of MyClass>

# Calling it passes cls automatically
print(MyClass.cls_method())  # "Class: MyClass"
```


### cls Binding Mechanism

The binding mechanism:

```python
import types

class MyClass:
    @classmethod
    def create(cls, value):
        return cls(value)
    
    def __init__(self, value):
        self.value = value

# Examine the classmethod descriptor
descriptor = MyClass.__dict__['create']
print(f"Descriptor type: {type(descriptor)}")  # classmethod

# Get the original function
original_func = descriptor.__func__
print(f"Original function: {original_func}")  # <function MyClass.create at ...>

# When accessed via class, __get__ binds cls
bound_method = descriptor.__get__(None, MyClass)
print(f"Bound method: {bound_method}")  # <bound method MyClass.create of MyClass>

# Calling the bound method passes cls
result = bound_method(42)
print(f"Result value: {result.value}")  # 42 (creates MyClass instance)

# Verify it's actually a MyClass instance
print(f"Is MyClass: { isinstance(result, MyClass) }")  # True
```

Complete internal implementation:

```python
class MyClass:
    @classmethod
    def info(cls):
        return cls.__name__

# Step-by-step internal process
print("1. Access via class:")
print(f"   MyClass.info = {MyClass.info}")

print("\n2. Access via instance:")
obj = MyClass()
print(f"   obj.info = {obj.info}")

print("\n3. Both return same bound method:")
print(f"   Same? {MyClass.info == obj.info}")  # True

print("\n4. Calling passes cls automatically:")
print(f"   MyClass.info() = {MyClass.info()}")
print(f"   obj.info() = {obj.info()}")
```


***

## How @staticmethod Works Internally

### Descriptor Behavior

`@staticmethod` creates a descriptor that doesn't bind anything:

```python
class MyClass:
    @staticmethod
    def static_method():
        return "static"

# Staticmethod is also a descriptor
descriptor = MyClass.__dict__['static_method']
print(f"Descriptor type: {type(descriptor)}")  # staticmethod

# __get__ returns the original function without binding
original_func = descriptor.__func__
print(f"Original function: {original_func}")

# Access via class
print(f"MyClass.static_method = {MyClass.static_method}")  # <function static_method at ...>

# Access via instance
obj = MyClass()
print(f"obj.static_method = {obj.static_method}")  # <function static_method at ...>

# Both return the same unbound function
print(f"Same? {MyClass.static_method == obj.static_method}")  # True
```


### Why No Binding Occurs

Static methods don't bind because they're designed to be independent:

```python
class MathUtils:
    @staticmethod
    def add(a, b):
        return a + b
    
    @staticmethod
    def multiply(a, b):
        return a * b
    
    def regular_method(self, x):
        return x * 2

# Static methods are just functions
print(MathUtils.add(5, 3))  # 8
print(MathUtils.multiply(5, 3))  # 15

obj = MathUtils()
print(obj.add(5, 3))  # 8 (no self passed!)
print(obj.multiply(5, 3))  # 15

# Verify no binding
add_func = MathUtils.add
print(f"Type: {type(add_func)}")  # function (not bound method)
print(f"add_func.__self__ exists? {hasattr(add_func, '__self__')}")  # False

# Regular methods do bind
regular_func = obj.regular_method
print(f"Type: {type(regular_func)}")  # bound method
print(f"regular_func.__self__ = {regular_func.__self__}")  # MathUtils instance
```


***

## Reimplementing classmethod

Build a simplified version from scratch:

```python
class MyClassMethod:
    """Simplified classmethod implementation"""
    
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        """Bind the class to the function"""
        if objtype is None:
            objtype = type(obj)
        
        # Create a bound method that passes objtype as first argument
        def bound_method(*args, **kwargs):
            return self.func(objtype, *args, **kwargs)
        
        # Make it look like a method
        bound_method.__name__ = self.func.__name__
        bound_method.__doc__ = self.func.__doc__
        bound_method.__class__ = type(self.func)
        
        return bound_method

# Usage
class MyClass:
    @MyClassMethod
    def create(cls, value):
        return cls(value)
    
    @MyClassMethod
    def info(cls):
        return f"Class: {cls.__name__}"
    
    def __init__(self, value):
        self.value = value

# Test
obj1 = MyClass.create(42)
obj2 = MyClass.create(100)

print(MyClass.info())  # "Class: MyClass"
print(obj1.value)  # 42
print(obj2.value)  # 100

# Works with subclasses too
class SubClass(MyClass):
    @MyClassMethod
    def info(cls):
        return f"SubClass: {cls.__name__}, value={self.value if hasattr(self, 'value') else '?'}"

sub = SubClass.create(50)
print(SubClass.info())  # "SubClass: SubClass, value=?"
print(sub.value)  # 50
```

Complete implementation with better binding:

```python
import types

class MyClassMethod:
    """More complete classmethod implementation"""
    
    def __init__(self, func):
        self.func = func
        self.__name__ = func.__name__
        self.__doc__ = func.__doc__
    
    def __get__(self, obj, objtype=None):
        """Return a bound method that passes the class"""
        if objtype is None:
            objtype = type(obj)
        
        # Create a proper bound method
        def bound(*args, **kwargs):
            return self.func(objtype, *args, **kwargs)
        
        # Wrap as a proper method
        return types.MethodType(bound, objtype)

# Test with inheritance
class Base:
    @MyClassMethod
    def create(cls, value):
        return cls(value)
    
    def __init__(self, value):
        self.value = value

class Child(Base):
    pass

# Dynamic dispatch works
base_obj = Base.create(1)  # Base instance
child_obj = Child.create(2)  # Child instance!

print(type(base_obj))  # Base
print(type(child_obj))  # Child
print(base_obj.value)  # 1
print(child_obj.value)  # 2
```


***

## Reimplementing staticmethod

Build a simplified version from scratch:

```python
class MyStaticMethod:
    """Simplified staticmethod implementation"""
    
    def __init__(self, func):
        self.func = func
        self.__name__ = func.__name__
        self.__doc__ = func.__doc__
    
    def __get__(self, obj, objtype=None):
        """Return the function without binding"""
        # No binding - just return the original function
        return self.func

# Usage
class MathUtils:
    @MyStaticMethod
    def add(a, b):
        return a + b
    
    @MyStaticMethod
    def multiply(a, b):
        return a * b
    
    @MyStaticMethod
    def power(base, exp):
        return base ** exp

# Test
print(MathUtils.add(5, 3))  # 8
print(MathUtils.multiply(5, 3))  # 15
print(MathUtils.power(2, 8))  # 256

# Works via instance too
obj = MathUtils()
print(obj.add(10, 20))  # 30
print(obj.multiply(10, 20))  # 200
```

Complete implementation:

```python
class MyStaticMethod:
    """Complete staticmethod implementation"""
    
    def __init__(self, func):
        self.func = func
        self.__name__ = func.__name__
        self.__doc__ = func.__doc__
        self.__module__ = func.__module__
    
    def __get__(self, obj, objtype=None):
        """Return function unchanged - no binding"""
        return self.func
    
    def __call__(self, *args, **kwargs):
        """Directly call the function"""
        return self.func(*args, **kwargs)

# Test inheritance
class Base:
    @MyStaticMethod
    def helper():
        return "Base helper"

class Child(Base):
    @MyStaticMethod
    def helper():
        return "Child helper"

print(Base.helper())  # "Base helper"
print(Child.helper())  # "Child helper" (overridden, not dynamic dispatch)
```


***

## Attribute Lookup Interaction

### Lookup Sequence

Attribute lookup follows a specific order:

```python
class MyClass:
    def method(self):
        return "instance"
    
    @classmethod
    def cls_method(cls):
        return "class"
    
    @staticmethod
    def static_method():
        return "static"

obj = MyClass()

# Lookup sequence for regular method:
# 1. Check instance __dict__
# 2. Check class __dict__ -> find function
# 3. Function.__get__(obj, MyClass) -> bound method

# Lookup sequence for classmethod:
# 1. Check instance __dict__
# 2. Check class __dict__ -> find classmethod descriptor
# 3. classmethod.__get__(obj, MyClass) -> bound method with cls

# Lookup sequence for staticmethod:
# 1. Check instance __dict__
# 2. Check class __dict__ -> find staticmethod descriptor
# 3. staticmethod.__get__(obj, MyClass) -> unbound function

print(obj.method())  # "instance" (bound to obj)
print(obj.cls_method())  # "class" (bound to MyClass)
print(obj.static_method())  # "static" (no binding)
```


### Descriptor Precedence

Descriptors have precedence in attribute lookup:

```python
class CustomDescriptor:
    def __get__(self, obj, objtype=None):
        return "descriptor value"

class MyClass:
    descriptor = CustomDescriptor()
    
    def method(self):
        return "method"
    
    @classmethod
    def cls_method(cls):
        return "cls"
    
    @staticmethod
    def static_method():
        return "static"

obj = MyClass()

# Descriptor takes precedence over instance attributes
obj.descriptor = "instance value"
print(obj.descriptor)  # "descriptor value" (descriptor wins!)

# But not in class __dict__
print(MyClass.descriptor)  # "descriptor value"

# Methods still work normally
print(obj.method())  # "method"
print(obj.cls_method())  # "cls"
print(obj.static_method())  # "static"
```

Complete lookup flow:

```python
class LookupDemo:
    def __getattribute__(self, name):
        """Custom attribute access to show lookup"""
        print(f"Looking up: {name}")
        
        # Check instance dict
        if name in self.__dict__:
            print(f"  -> Found in instance __dict__: {self.__dict__[name]}")
            return self.__dict__[name]
        
        # Check class dict
        for cls in type(self).__mro__:
            if name in cls.__dict__:
                attr = cls.__dict__[name]
                print(f"  -> Found in {cls.__name__}.__dict__: {attr}")
                
                # If it's a descriptor, call __get__
                if hasattr(attr, '__get__'):
                    result = attr.__get__(self, type(self))
                    print(f"  -> Descriptor __get__ returned: {result}")
                    return result
                
                # If it's a function, bind it
                if isinstance(attr, type(lambda: None)):
                    result = attr.__get__(self, type(self))
                    print(f"  -> Function bound to: {result}")
                    return result
        
        raise AttributeError(name)

obj = LookupDemo()
obj.instance_attr = "instance"

print("\nAccessing instance_attr:")
print(obj.instance_attr)

print("\nAccessing method:")
obj.method = lambda: "lambda"
print(obj.method)
```


***

## CPython Internals

### Internal Implementation

CPython's `classmethod` and `staticmethod` are implemented in C:

```python
# Key concepts from CPython source (object.c, classobject.c)

# classmethod descriptor structure (simplified):
"""
typedef struct {
    PyObject_HEAD
    PyObject *cm_func;      // The original function
    PyObject *cm_class;     // The class (set during __get__)
} classmethod_object;
"""

# classmethod.__get__ implementation (conceptual):
"""
When accessed:
1. Get the original function (cm_func)
2. Create a bound method with cls as __self__
3. Return the bound method
"""

# staticmethod descriptor structure (simplified):
"""
typedef struct {
    PyObject_HEAD
    PyObject *sm_func;      // The original function
} staticmethod_object;
"""

# staticmethod.__get__ implementation (conceptual):
"""
When accessed:
1. Return the original function unchanged (sm_func)
2. No binding occurs
"""
```


### Relevant Source Code Concepts

Key CPython concepts:

```python
# From CPython's typeobject.c - method binding:

"""
1. Functions implement tp_getattr as PyMethod_Get
2. When a function is accessed via instance:
   - PyMethod_New(func, instance) creates bound method
   - Bound method stores func + instance

3. classmethod implements tp_getattr as PyClassMethod_Get
   - Creates method with class as __self__
   - PyMethod_New(func, class)

4. staticmethod implements tp_getattr as PyStaticMethod_Get
   - Returns func directly
   - No wrapping, no binding
"""

# Descriptor protocol in CPython:
class DescriptorExample:
    """
    CPython checks for these slots in order:
    1. tp_getattro (general attribute access)
    2. __get__ (descriptor protocol)
    3. __dict__ (instance/class attributes)
    """
    
    def __get__(self, obj, objtype=None):
        print("__get__ called")
        return self
    
    def __set__(self, obj, value):
        print("__set__ called")

class Test:
    desc = DescriptorExample()

t = Test()
print(t.desc)  # __get__ called
```

Real CPython internals exploration:

```python
import inspect

class MyClass:
    @classmethod
    def cls_method(cls):
        return cls.__name__
    
    @staticmethod
    def static_method():
        return "static"

# Examine the actual classmethod object
cls_desc = MyClass.__dict__['cls_method']
static_desc = MyClass.__dict__['static_method']

print(f"classmethod type: {type(cls_desc)}")  # classmethod
print(f"staticmethod type: {type(static_desc)}")  # staticmethod

# Access the underlying function
print(f"classmethod.__func__: {cls_desc.__func__}")
print(f"staticmethod.__func__: {static_desc.__func__}")

# Verify they're the same function object
print(f"Same function? {cls_desc.__func__ == static_desc.__func__}")  # False (different functions)

# Check the descriptor protocol
print(f"classmethod has __get__: {hasattr(cls_desc, '__get__')}")  # True
print(f"staticmethod has __get__: {hasattr(static_desc, '__get__')}")  # True
```


***

## Performance Considerations

### classmethod Performance

```python
import timeit

class PerformanceTest:
    @classmethod
    def cls_method(cls):
        return cls.__name__
    
    @staticmethod
    def static_method():
        return "static"
    
    def regular_method(self):
        return "regular"

obj = PerformanceTest()

# Measure classmethod
cls_time = timeit.timeit(lambda: PerformanceTest.cls_method(), number=100000)
cls_instance_time = timeit.timeit(lambda: obj.cls_method(), number=100000)

# Measure staticmethod
static_time = timeit.timeit(lambda: PerformanceTest.static_method(), number=100000)
static_instance_time = timeit.timeit(lambda: obj.static_method(), number=100000)

# Measure regular method
regular_time = timeit.timeit(lambda: obj.regular_method(), number=100000)

print(f"classmethod (class): {cls_time:.4f}s")
print(f"classmethod (instance): {cls_instance_time:.4f}s")
print(f"staticmethod (class): {static_time:.4f}s")
print(f"staticmethod (instance): {static_instance_time:.4f}s")
print(f"regular method: {regular_time:.4f}s")

# Results insight:
# - classmethod via class: fastest (no instance lookup)
# - classmethod via instance: slightly slower (instance lookup + binding)
# - staticmethod: consistent (no binding overhead)
# - regular method: similar to classmethod via instance
```


### staticmethod Performance

```python
import timeit

class MathOps:
    @staticmethod
    def add(a, b):
        return a + b
    
    def add_regular(self, a, b):
        return a + b

obj = MathOps()

# Static method
static_time = timeit.timeit(lambda: MathOps.add(5, 3), number=1000000)
static_instance_time = timeit.timeit(lambda: obj.add(5, 3), number=1000000)

# Regular method
regular_time = timeit.timeit(lambda: obj.add_regular(5, 3), number=1000000)

print(f"staticmethod (class): {static_time:.4f}s")
print(f"staticmethod (instance): {static_instance_time:.4f}s")
print(f"regular method: {regular_time:.4f}s")

# staticmethod is slightly faster than regular method
# because it doesn't create a bound method object
```


### Optimization Tips

```python
# 1. Use staticmethod for pure functions (no class/instance needed)
class Utils:
    @staticmethod
    def parse_int(s: str):
        return int(s)

# 2. Use classmethod when you need the class (factories, inheritance)
class Base:
    @classmethod
    def create(cls):
        return cls()

# 3. Avoid classmethod via instance (slightly slower)
class Slow:
    @classmethod
    def method(cls):
        return cls.__name__

obj = Slow()
# Slow: obj.method()  # instance lookup
# Fast: Slow.method()  # class lookup

# 4. Cache classmethod results if called frequently
class Cached:
    _cache = {}
    
    @classmethod
    def get_config(cls, key):
        if key not in cls._cache:
            cls._cache[key] = cls._load_config(key)
        return cls._cache[key]
    
    @classmethod
    def _load_config(cls, key):
        return {"key": key, "value": f"config_{key}"}
```


***

## Design Patterns

### Factory Pattern

```python
from typing import Type, Dict, Any

class Product:
    def __init__(self, name: str):
        self.name = name
    
    def __repr__(self):
        return f"Product({self.name})"

class ProductFactory:
    _registry: Dict[str, Type[Product]] = {}
    
    @classmethod
    def register(cls, name: str, product_class: Type[Product]):
        """Register a product type"""
        cls._registry[name] = product_class
    
    @classmethod
    def create(cls, name: str, **kwargs) -> Product:
        """Factory method - creates product by name"""
        if name not in cls._registry:
            raise ValueError(f"Unknown product: {name}")
        
        product_class = cls._registry[name]
        return product_class(**kwargs)
    
    @classmethod
    def get_available_products(cls):
        """List all registered products"""
        return list(cls._registry.keys())

# Register product types
class Laptop(Product):
    def __init__(self, name: str, ram: int, storage: int):
        super().__init__(name)
        self.ram = ram
        self.storage = storage
    
    def __repr__(self):
        return f"Laptop({self.name}, RAM={self.ram}GB)"

class Phone(Product):
    def __init__(self, name: str, camera: int, battery: int):
        super().__init__(name)
        self.camera = camera
        self.battery = battery
    
    def __repr__(self):
        return f"Phone({self.name}, Camera={self.camera}MP)"

ProductFactory.register("laptop", Laptop)
ProductFactory.register("phone", Phone)

# Usage
laptop = ProductFactory.create("laptop", name="MacBook", ram=16, storage=512)
phone = ProductFactory.create("phone", name="iPhone", camera=12, battery=3000)

print(laptop)  # Laptop(MacBook, RAM=16GB)
print(phone)  # Phone(iPhone, Camera=12MP)
print(ProductFactory.get_available_products())  # ['laptop', 'phone']
```


### Registry Pattern

```python
from typing import Dict, Callable, Any

class Registry:
    _registry: Dict[str, Callable] = {}
    
    @classmethod
    def register(cls, name: str):
        """Decorator to register a function/class"""
        def decorator(func):
            cls._registry[name] = func
            return func
        return decorator
    
    @classmethod
    def get(cls, name: str) -> Callable:
        """Get registered function/class"""
        if name not in cls._registry:
            raise KeyError(f"Unknown registry entry: {name}")
        return cls._registry[name]
    
    @classmethod
    def list_all(cls):
        """List all registered names"""
        return list(cls._registry.keys())
    
    @classmethod
    def clear(cls):
        """Clear all registry entries"""
        cls._registry.clear()

# Register functions
@Registry.register("greet")
def greet(name):
    return f"Hello, {name}!"

@Registry.register("calculate")
def calculate(op, a, b):
    if op == "+":
        return a + b
    elif op == "-":
        return a - b
    elif op == "*":
        return a * b
    elif op == "/":
        return a / b
    raise ValueError(f"Unknown operation: {op}")

# Register classes
@Registry.register("user")
class User:
    def __init__(self, name):
        self.name = name

# Usage
print(Registry.get("greet")("Alice"))  # Hello, Alice!
print(Registry.get("calculate")("+", 5, 3))  # 8
print(Registry.get("calculate")("*", 5, 3))  # 15

user = Registry.get("user")("Bob")
print(user.name)  # Bob

print(Registry.list_all())  # ['greet', 'calculate', 'user']
```


### Plugin Systems

```python
from typing import Dict, Type, Any
from abc import ABC, abstractmethod

class Plugin(ABC):
    name: str
    
    @abstractmethod
    def execute(self, *args, **kwargs):
        pass

class PluginManager:
    _plugins: Dict[str, Type[Plugin]] = {}
    
    @classmethod
    def register(cls, plugin_class: Type[Plugin]):
        """Register a plugin class"""
        cls._plugins[plugin_class.name] = plugin_class
    
    @classmethod
    def create(cls, name: str, **kwargs) -> Plugin:
        """Create plugin instance by name"""
        if name not in cls._plugins:
            raise ValueError(f"Unknown plugin: {name}")
        return cls._plugins[name](**kwargs)
    
    @classmethod
    def execute(cls, name: str, *args, **kwargs):
        """Execute plugin by name"""
        plugin = cls.create(name, **kwargs)
        return plugin.execute(*args, **kwargs)
    
    @classmethod
    def list_plugins(cls):
        """List all registered plugins"""
        return list(cls._plugins.keys())
    
    @classmethod
    def load_from_module(cls, module):
        """Load all plugins from a module"""
        for attr in module.__dict__.values():
            if isinstance(attr, type) and Plugin in attr.__bases__:
                cls.register(attr)

# Example plugins
class LogPlugin(Plugin):
    name = "logger"
    
    def execute(self, message: str, level: str = "INFO"):
        return f"[{level}] {message}"

class TransformPlugin(Plugin):
    name = "transformer"
    
    def execute(self, text: str, operation: str = "upper"):
        if operation == "upper":
            return text.upper()
        elif operation == "lower":
            return text.lower()
        elif operation == "reverse":
            return text[::-1]
        raise ValueError(f"Unknown operation: {operation}")

class ValidatePlugin(Plugin):
    name = "validator"
    
    def execute(self, value: Any, rules: list):
        results = []
        for rule in rules:
            if rule == "not_empty":
                results.append(bool(value))
            elif rule == "is_string":
                results.append(isinstance(value, str))
            elif rule == "is_positive":
                results.append(isinstance(value, (int, float)) and value > 0)
        return results

# Register plugins
PluginManager.register(LogPlugin)
PluginManager.register(TransformPlugin)
PluginManager.register(ValidatePlugin)

# Usage
print(PluginManager.execute("logger", "System started", level="INFO"))
# [INFO] System started

print(PluginManager.execute("transformer", "hello world", operation="upper"))
# HELLO WORLD

print(PluginManager.execute("transformer", "Hello", operation="reverse"))
# olleH

print(PluginManager.execute("validator", "test", ["not_empty", "is_string"]))
# [True, True]

print(PluginManager.list_plugins())
# ['logger', 'transformer', 'validator']
```


***

## Common Anti-Patterns

### 1. Using @staticmethod When @classmethod is Needed

```python
# ANTI-PATTERN: Can't use in subclasses properly
class Base:
    @staticmethod
    def create():
        return Base()  # Always returns Base, not subclass!

class Child(Base):
    pass

# Child.create() returns Base, not Child!
child = Child.create()
print(type(child))  # Base (wrong!)

# FIX: Use @classmethod
class BaseFixed:
    @classmethod
    def create(cls):
        return cls()  # Returns correct subclass!

class ChildFixed(BaseFixed):
    pass

child_fixed = ChildFixed.create()
print(type(child_fixed))  # ChildFixed (correct!)
```


### 2. Using @classmethod When @staticmethod is Better

```python
# ANTI-PATTERN: Unnecessary class reference
class MathUtils:
    @classmethod
    def add(cls, a, b):  # cls is never used!
        return a + b

# FIX: Use @staticmethod
class MathUtilsFixed:
    @staticmethod
    def add(a, b):  # No unnecessary cls
        return a + b
```


### 3. Calling Classmethods via Instance

```python
# ANTI-PATTERN: Slightly slower, confusing
class Data:
    @classmethod
    def info(cls):
        return cls.__name__

data = Data()
info = data.info()  # Works but confusing - why via instance?

# FIX: Call via class
info_fixed = Data.info()  # Clearer and slightly faster
```


### 4. Overriding Staticmethods Incorrectly

```python
# ANTI-PATTERN: Expecting dynamic dispatch
class Base:
    @staticmethod
    def helper():
        return "base"

class Child(Base):
    @staticmethod
    def helper():
        return "child"

# Child.helper() works, but no inheritance relationship
print(Base.helper())  # "base"
print(Child.helper())  # "child"

# Can't use in parent methods
class BaseWithFactory:
    @staticmethod
    def create():
        return Base()  # Can't use Child here!
    
    @staticmethod
    def helper():
        return "base"

class ChildWithFactory(BaseWithFactory):
    @staticmethod
    def helper():
        return "child"

# Parent's create still returns Base
obj = BaseWithFactory.create()
print(type(obj))  # Base

# FIX: Use @classmethod for factories
class BaseFixedFactory:
    @classmethod
    def create(cls):
        return cls()  # Now works with subclasses!
```


### 5. Mixing Instance and Class Methods

```python
# ANTI-PATTERN: Confusing method types
class Mixed:
    def regular(self):
        return "instance"
    
    @classmethod
    def cls_method(cls):
        return "class"
    
    @staticmethod
    def static_method():
        return "static"
    
    def another_method(self):
        # Confusing: which to call?
        self.regular()  # instance
        self.cls_method()  # class (but called via instance!)
        self.static_method()  # static

# FIX: Be explicit about intent
class Clear:
    def process(self, data):
        """Instance method - needs instance state"""
        return self._state + data
    
    @classmethod
    def create_default(cls):
        """Class method - creates instance"""
        return cls()
    
    @staticmethod
    def validate(data):
        """Static method - no class/instance needed"""
        return bool(data)
```


***

## Debugging Method Binding Issues

### Issue 1: cls Not Being Passed

```python
def debug_classmethod(cls, func):
    """Decorator to debug classmethod binding"""
    def wrapper(*args, **kwargs):
        print(f"cls: {cls}")
        print(f"args: {args}")
        print(f"kwargs: {kwargs}")
        return func(cls, *args, **kwargs)
    return wrapper

class DebugClass:
    @debug_classmethod
    def create(cls, value):
        return cls(value)
    
    def __init__(self, value):
        self.value = value

# Debug output
obj = DebugClass.create(42)
# cls: DebugClass
# args: (42,)
# kwargs: {}
```


### Issue 2: Wrong Class in Subclass

```python
class Base:
    @classmethod
    def create(cls):
        print(f"Creating: {cls}")
        return cls()

class Child(Base):
    pass

# Test dynamic dispatch
base = Base.create()
child = Child.create()

print(f"base type: {type(base)}")  # Base
print(f"child type: {type(child)}")  # Child (correct!)

# If you get wrong class, check:
# 1. Are you using @classmethod?
# 2. Are you calling via subclass?
# 3. Did you override without cls?
```


### Issue 3: Staticmethod Not Working

```python
class DebugStatic:
    @staticmethod
    def helper(a, b):
        return a + b

# Debug: verify no binding
helper = DebugStatic.helper
print(f"Type: {type(helper)}")  # function (not bound method)
print(f"Has __self__: {hasattr(helper, '__self__')}")  # False

# Common mistake: forgetting arguments
try:
    result = DebugStatic.helper()  # TypeError!
except TypeError as e:
    print(f"Error: {e}")  # helper() missing 2 required arguments

# Fix: provide all arguments
result = DebugStatic.helper(5, 3)
print(f"Result: {result}")  # 8
```


### Issue 4: Method Resolution Order

```python
class A:
    @classmethod
    def method(cls):
        return "A"

class B:
    @classmethod
    def method(cls):
        return "B"

class C(A, B):
    pass

# Check MRO
print(C.__mro__)  # [C, A, B, object]
print(C.method())  # "A" (first in MRO)

# Override to change
class COverride(A, B):
    @classmethod
    def method(cls):
        return "C"

print(COverride.method())  # "C"
```


### Debugging Tools

```python
import inspect

class MethodDebugger:
    @staticmethod
    def inspect_method(cls, method_name):
        """Inspect a method's binding"""
        method = getattr(cls, method_name)
        descriptor = cls.__dict__[method_name]
        
        print(f"Method: {method_name}")
        print(f"  Type: {type(method)}")
        print(f"  Descriptor type: {type(descriptor)}")
        print(f"  Has __self__: {hasattr(method, '__self__')}")
        if hasattr(method, '__self__'):
            print(f"  __self__: {method.__self__}")
        print(f"  __func__: {method.__func__ if hasattr(method, '__func__') else 'N/A'}")
    
    @staticmethod
    def compare_methods(cls):
        """Compare all method types in a class"""
        print(f"\nMethods in {cls.__name__}:")
        for name, attr in cls.__dict__.items():
            if isinstance(attr, (classmethod, staticmethod)) or isinstance(attr, type(lambda: None)):
                inspector = MethodDebugger()
                inspector.inspect_method(cls, name)

class Example:
    @classmethod
    def cls_method(cls):
        return "class"
    
    @staticmethod
    def static_method():
        return "static"
    
    def regular_method(self):
        return "regular"

MethodDebugger.compare_methods(Example)
```


***

## Advanced Exercises

### Exercise 1: Multi-Constructor Pattern

```python
from typing import Optional, Union
from datetime import datetime

class DateTimeRange:
    def __init__(self, start: datetime, end: datetime):
        if start > end:
            raise ValueError("Start must be before end")
        self.start = start
        self.end = end
    
    @classmethod
    def from_strings(cls, start_str: str, end_str: str, format: str = "%Y-%m-%d"):
        """Create from date strings"""
        start = datetime.strptime(start_str, format)
        end = datetime.strptime(end_str, format)
        return cls(start, end)
    
    @classmethod
    def from_timestamps(cls, start_ts: float, end_ts: float):
        """Create from Unix timestamps"""
        start = datetime.fromtimestamp(start_ts)
        end = datetime.fromtimestamp(end_ts)
        return cls(start, end)
    
    @classmethod
    def today(cls):
        """Create range for today"""
        now = datetime.now()
        start = now.replace(hour=0, minute=0, second=0)
        end = now.replace(hour=23, minute=59, second=59)
        return cls(start, end)
    
    @classmethod
    def week(cls, weeks: int = 1):
        """Create range for multiple weeks"""
        end = datetime.now()
        start = end.replace(hour=0, minute=0) - timedelta(days=weeks * 7)
        return cls(start, end)
    
    def duration(self):
        """Get duration in days"""
        return (self.end - self.start).days
    
    def __repr__(self):
        return f"DateTimeRange({self.start}, {self.end})"

from datetime import timedelta

# Usage
range1 = DateTimeRange.from_strings("2024-01-01", "2024-01-31")
range2 = DateTimeRange.from_timestamps(1704067200, 1706745600)
range3 = DateTimeRange.today()
range4 = DateTimeRange.week(2)

print(range1)
print(range2.duration())
print(range3)
print(range4.duration())
```


### Exercise 2: Builder Pattern with Classmethods

```python
from typing import List, Optional

class QueryBuilder:
    def __init__(self, table: str):
        self.table = table
        self.columns: List[str] = ["*"]
        self.conditions: List[str] = []
        self.order_by: Optional[str] = None
        self.limit: Optional[int] = None
    
    @classmethod
    def select(cls, table: str):
        """Start a SELECT query"""
        return cls(table)
    
    @classmethod
    def insert(cls, table: str, data: dict):
        """Start an INSERT query"""
        builder = cls(table)
        builder.columns = list(data.keys())
        builder._insert_data = data
        return builder
    
    @classmethod
    def update(cls, table: str):
        """Start an UPDATE query"""
        return cls(table)
    
    def column(self, *cols: str):
        """Add columns"""
        self.columns = list(cols)
        return self
    
    def where(self, condition: str):
        """Add WHERE condition"""
        self.conditions.append(condition)
        return self
    
    def order(self, column: str, direction: str = "ASC"):
        """Add ORDER BY"""
        self.order_by = f"{column} {direction}"
        return self
    
    def limit_rows(self, n: int):
        """Add LIMIT"""
        self.limit = n
        return self
    
    def build(self):
        """Build final SQL query"""
        if hasattr(self, '_insert_data'):
            # INSERT
            cols = ", ".join(self.columns)
            vals = ", ".join(str(v) for v in self._insert_data.values())
            return f"INSERT INTO {self.table} ({cols}) VALUES ({vals})"
        
        # SELECT
        cols = ", ".join(self.columns)
        query = f"SELECT {cols} FROM {self.table}"
        
        if self.conditions:
            query += f" WHERE { ' AND '.join(self.conditions) }"
        
        if self.order_by:
            query += f" ORDER BY {self.order_by}"
        
        if self.limit:
            query += f" LIMIT {self.limit}"
        
        return query

# Usage
query1 = QueryBuilder.select("users").column("id", "name").where("age > 18").order("name").limit_rows(10)
print(query1.build())

query2 = QueryBuilder.insert("users", {"name": "Alice", "age": 30})
print(query2.build())

query3 = QueryBuilder.select("products").where("price < 100").order("price", "DESC").limit_rows(5)
print(query3.build())
```


### Exercise 3: Configuration System

```python
from typing import Dict, Any, Optional
import json
from pathlib import Path

class Config:
    def __init__(self, data: Dict[str, Any]):
        self._data = data
    
    @classmethod
    def from_json_file(cls, filepath: str):
        """Load from JSON file"""
        with Path(filepath).open() as f:
            data = json.load(f)
        return cls(data)
    
    @classmethod
    def from_json_string(cls, json_str: str):
        """Load from JSON string"""
        data = json.loads(json_str)
        return cls(data)
    
    @classmethod
    def from_dict(cls, data: Dict[str, Any]):
        """Load from dictionary"""
        return cls(data)
    
    @classmethod
    def default(cls):
        """Create default configuration"""
        return cls({
            "debug": False,
            "log_level": "INFO",
            "max_connections": 100
        })
    
    @classmethod
    def development(cls):
        """Create development configuration"""
        return cls({
            "debug": True,
            "log_level": "DEBUG",
            "max_connections": 10
        })
    
    @classmethod
    def production(cls):
        """Create production configuration"""
        return cls({
            "debug": False,
            "log_level": "WARNING",
            "max_connections": 500
        })
    
    def get(self, key: str, default: Any = None) -> Any:
        """Get configuration value"""
        return self._data.get(key, default)
    
    def set(self, key: str, value: Any):
        """Set configuration value"""
        self._data[key] = value
    
    def to_json(self):
        """Export to JSON string"""
        return json.dumps(self._data)
    
    def __repr__(self):
        return f"Config({self._data})"

# Usage
config1 = Config.default()
config2 = Config.development()
config3 = Config.production()

print(config1.get("debug"))  # False
print(config2.get("debug"))  # True
print(config3.get("max_connections"))  # 500

config2.set("debug", False)
print(config2.get("debug"))  # False

config4 = Config.from_dict({"debug": True, "api_key": "secret"})
print(config4.get("api_key"))  # "secret"
```


***

## Expert Interview Questions

### Question 1: Explain the difference between @classmethod and @staticmethod

```python
# Expected answer:
# @classmethod receives the class as first argument (cls), enabling:
# - Factory methods that return correct subclass instances
# - Access to class variables
# - Dynamic dispatch in inheritance

# @staticmethod receives no automatic argument, behaving like:
# - Plain functions in a class namespace
# - No access to class or instance
# - No dynamic dispatch

class Example:
    class_var = "class"
    
    @classmethod
    def cls_method(cls):
        return cls.class_var  # Can access class
    
    @staticmethod
    def static_method():
        return "static"  # No cls available
```


### Question 2: When would you use @classmethod for alternative constructors?

```python
# Expected answer: When you need:
# 1. Different initialization patterns (from_string, from_dict, from_json)
# 2. Factory methods that respect inheritance
# 3. Validation during construction

class User:
    @classmethod
    def from_email(cls, email: str):
        username = email.split("@")[0]
        return cls(username, email)
    
    @classmethod
    def from_oauth(cls, oauth_data: dict):
        return cls(oauth_data["name"], oauth_data["email"])
```


### Question 3: How does dynamic dispatch work with @classmethod?

```python
# Expected answer:
# When calling Child.cls_method(), cls is Child, not Base
# This enables proper subclass behavior in factory methods

class Base:
    @classmethod
    def create(cls):
        return cls()  # Returns correct subclass

class Child(Base):
    pass

child = Child.create()  # Child instance, not Base
```


### Question 4: Implement your own classmethod decorator

```python
# Expected implementation:
class MyClassMethod:
    def __init__(self, func):
        self.func = func
    
    def __get__(self, obj, objtype=None):
        if objtype is None:
            objtype = type(obj)
        
        def bound(*args, **kwargs):
            return self.func(objtype, *args, **kwargs)
        
        return bound
```


### Question 5: Why doesn't @staticmethod bind to class or instance?

```python
# Expected answer:
# @staticmethod is designed to be independent of class/instance
# It's a namespace utility for functions related to the class
# No binding reduces overhead and makes it clear the method doesn't use class/instance state
```


### Question 6: What are common anti-patterns with classmethod/staticmethod?

```python
# Expected answers:
# 1. Using @staticmethod when @classmethod needed for inheritance
# 2. Using @classmethod when @staticmethod is sufficient (unnecessary cls)
# 3. Calling classmethods via instance (confusing)
# 4. Expecting dynamic dispatch with @staticmethod
```


### Question 7: Explain descriptor protocol for classmethod/staticmethod

```python
# Expected answer:
# Both implement __get__(obj, objtype):
# - classmethod: returns bound method with cls=objtype
# - staticmethod: returns original function unchanged
# Descriptors have priority in attribute lookup
```


***

## Complete Cheat Sheet

### Quick Reference

| Feature | @classmethod | @staticmethod | Regular Method |
| :-- | :-- | :-- | :-- |
| First argument | `cls` (class) | None | `self` (instance) |
| Access class vars | ✅ Yes | ❌ No | ✅ Yes (via self.__class__) |
| Access instance vars | ❌ No | ❌ No | ✅ Yes |
| Dynamic dispatch | ✅ Yes | ❌ No | ✅ Yes |
| Call via class | ✅ Yes | ✅ Yes | ⚠️ Needs instance |
| Call via instance | ✅ Yes | ✅ Yes | ✅ Yes |
| Best for | Factories, alternatives | Utility functions | Instance operations |

### When to Use

```python
# ✅ Use @classmethod for:
@classmethod
def create(cls):          # Factory method
    return cls()

@classmethod
def from_string(cls, s):  # Alternative constructor
    return cls.parse(s)

@classmethod
def info(cls):            # Class-level info
    return cls.__name__

# ✅ Use @staticmethod for:
@staticmethod
def add(a, b):            # Pure utility function
    return a + b

@staticmethod
def validate(data):       # Validation without state
    return bool(data)

@staticmethod
def format_name(name):    # String manipulation
    return name.title()

# ✅ Use regular method for:
def process(self, data):  # Instance operations
    self.data = data
    return self.transform()
```


### Common Patterns

```python
# Factory Pattern
@classmethod
def create_default(cls):
    return cls()

# Registry Pattern
@classmethod
def register(cls, name, func):
    cls._registry[name] = func

# Alternative Constructors
@classmethod
def from_json(cls, json_str):
    import json
    return cls.from_dict(json.loads(json_str))

@classmethod
def from_dict(cls, data):
    return cls(**data)

# Configuration Loading
@classmethod
def development(cls):
    return cls(debug=True)

@classmethod
def production(cls):
    return cls(debug=False)
```


### Performance Tips

```python
# Fastest: classmethod via class
MyClass.cls_method()

# Slightly slower: classmethod via instance
obj.cls_method()  # Instance lookup + binding

# Consistent: staticmethod (no binding overhead)
MyClass.static_method()
obj.static_method()

# Avoid: unnecessary classmethod
@classmethod
def add(cls, a, b):  # cls unused!
    return a + b

# Better: staticmethod
@staticmethod
def add(a, b):
    return a + b
```


### Debugging Checklist

```python
# Issue: Wrong class in subclass
# Check: Are you using @classmethod?
# Fix: classmethod gives dynamic dispatch

# Issue: cls not passed
# Check: How are you calling the method?
# Fix: Call via class: MyClass.method()

# Issue: staticmethod TypeError
# Check: Did you provide all arguments?
# Fix: staticmethod needs all args explicit

# Issue: Expected dynamic dispatch
# Check: Are you using @staticmethod?
# Fix: Use @classmethod for factories
```


### CPython Internals Summary

```python
# classmethod:
# - Descriptor with __get__ binding cls
# - Returns bound method: func(cls, ...)
# - Implementation: PyClassMethod_Get

# staticmethod:
# - Descriptor with __get__ returning func
# - No binding: returns func(...)
# - Implementation: PyStaticMethod_Get

# Attribute lookup order:
# 1. Instance __dict__
# 2. Class __dict__ (with descriptor __get__)
# 3. Parent classes (MRO)
```


### Final Summary

`@classmethod` and `@staticmethod` are essential tools for professional Python development:

**@classmethod** enables:

- Factory methods with proper inheritance
- Alternative constructors (from_string, from_dict, from_json)
- Configuration loading (development(), production())
- Registry and plugin systems
- Dynamic dispatch in subclasses

**@staticmethod** provides:

- Utility functions in class namespace
- Pure functions without class/instance state
- Validation helpers
- String formatting utilities
- Mathematical operations

**Key differences**:

- classmethod receives `cls`, staticmethod receives nothing
- classmethod has dynamic dispatch, staticmethod doesn't

