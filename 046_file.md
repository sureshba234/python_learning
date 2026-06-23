<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Descriptors — Part 3: Built-in Descriptors and Applications

## Table of Contents

1. [Built-in Descriptor Examples](#built-in-descriptor-examples)
    - [property](#property)
    - [staticmethod](#staticmethod)
    - [classmethod](#classmethod)
2. [Functions as Descriptors](#functions-as-descriptors)
3. [Validation Descriptors](#validation-descriptors)
4. [Managed Attributes](#managed-attributes)
5. [Logging Descriptors](#logging-descriptors)
6. [ORM-style Descriptors](#orm-style-descriptors)
7. [Framework Use Cases](#framework-use-cases)
8. [Real-world Projects](#real-world-projects)
9. [Best Practices](#best-practices)
10. [Exercises](#exercises)
11. [Interview Questions](#interview-questions)
12. [Summary](#summary)

***

## Built-in Descriptor Examples

Python provides three built-in descriptors that you use daily: `property`, `staticmethod`, and `classmethod`. Understanding their internal implementation reveals how Python's attribute access works.

### property

The `property` decorator creates managed attributes with getter, setter, and deleter methods.

#### Internal working

```python
# property is a descriptor class
class property:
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
```

When you access `obj.attribute`:

1. Python finds `attribute` in the class's `__dict__`
2. It detects `property` has `__get__`
3. Calls `property.__get__(obj, cls)` which invokes `fget(obj)`

#### Recreating property

```python
class MyProperty:
    """Custom property implementation"""
    
    def __init__(self, fget=None, fset=None, fdel=None, doc=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel
        self.__doc__ = doc
        self.__name__ = 'my_property'
    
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
    
    def getter(self, fget):
        return MyProperty(fget, self.fset, self.fdel, self.__doc__)
    
    def setter(self, fset):
        return MyProperty(self.fget, fset, self.fdel, self.__doc__)
    
    def deleter(self, fdel):
        return MyProperty(self.fget, self.fset, fdel, self.__doc__)


class Person:
    def __init__(self, name):
        self._name = name
    
    @MyProperty
    def name(self):
        """Get name"""
        return self._name
    
    @name.setter
    def name(self, value):
        """Set name with validation"""
        if not isinstance(value, str):
            raise TypeError("Name must be a string")
        self._name = value


person = Person("Alice")
print(person.name)  # Alice
person.name = "Bob"
print(person.name)  # Bob
```


### staticmethod

`staticmethod` creates methods that don't receive the instance or class as their first argument.

#### Internal implementation

```python
class staticmethod:
    def __init__(self, func):
        self.__func__ = func
    
    def __get__(self, obj, objtype=None):
        # Returns the function directly without binding
        return self.__func__
```

Key point: `__get__` returns the function unchanged, so no binding occurs.

#### Recreating staticmethod

```python
class MyStaticMethod:
    """Custom staticmethod implementation"""
    
    def __init__(self, func):
        self.__func__ = func
    
    def __get__(self, obj, objtype=None):
        return self.__func__
    
    def __call__(self, *args, **kwargs):
        return self.__func__(*args, **kwargs)


class MathUtils:
    @MyStaticMethod
    def add(x, y):
        return x + y
    
    @MyStaticMethod
    def multiply(x, y):
        return x * y


print(MathUtils.add(5, 3))      # 8
print(MathUtils.multiply(4, 7))  # 28

# Also works from instance
math = MathUtils()
print(math.add(10, 20))  # 30
```


### classmethod

`classmethod` creates methods that receive the class as their first argument instead of the instance.

#### Internal implementation

```python
class classmethod:
    def __init__(self, func):
        self.__func__ = func
    
    def __get__(self, obj, objtype=None):
        if objtype is None:
            objtype = type(obj)
        # Returns a bound method that passes objtype as first argument
        return functools.partial(self.__func__, objtype)
```

The implementation uses `functools.partial` to bind the class as the first argument.

#### Recreating classmethod

```python
import functools

class MyClassMethod:
    """Custom classmethod implementation"""
    
    def __init__(self, func):
        self.__func__ = func
    
    def __get__(self, obj, objtype=None):
        if objtype is None:
            objtype = type(obj)
        if objtype is None:
            raise TypeError("Cannot determine class")
        return functools.partial(self.__func__, objtype)
    
    def __call__(self, *args, **kwargs):
        return self.__func__(*args, **kwargs)


class Database:
    _connection_count = 0
    
    @MyClassMethod
    def create_connection(cls):
        cls._connection_count += 1
        return f"Connection {cls._connection_count}"
    
    @MyClassMethod
    def get_connection_count(cls):
        return cls._connection_count


print(Database.create_connection())  # Connection 1
print(Database.create_connection())  # Connection 2
print(Database.get_connection_count())  # 2

# Works from instance too
db = Database()
print(db.create_connection())  # Connection 3
```


***

## Functions as Descriptors

Functions are descriptors that enable Python's method binding mechanism.

### Method binding process

When you access a function through an instance:

```python
class Person:
    def greet(self):
        return f"Hello, I'm {self.name}"


person = Person()
person.name = "Alice"

# Accessing person.greet triggers method binding
print(type(person.greet))  # <class 'method'>
print(person.greet())      # Hello, I'm Alice

# Direct class access returns the function
print(type(Person.greet))  # <class 'function'>
print(Person.greet(person))  # Hello, I'm Alice
```

The binding process:

1. Python finds `greet` in `Person.__dict__`
2. Detects it's a function (has `__get__`)
3. Calls `function.__get__(person, Person)`
4. Returns a `bound_method` object that wraps `(person, greet)`

### Bound methods

```python
class Calculator:
    def add(self, x, y):
        return x + y
    
    @staticmethod
    def static_add(x, y):
        return x + y
    
    @classmethod
    def class_info(cls):
        return f"Calculator class: {cls.__name__}"


calc = Calculator()

# Bound method: instance is bound as first argument
add_method = calc.add
print(add_method(5, 3))  # 8
print(add_method.__self__)  # Calculator instance
print(add_method.__func__)  # Original function

# Static method: no binding
static_add_method = calc.static_add
print(static_add_method(5, 3))  # 8
print(type(static_add_method))  # <class 'function'>

# Class method: class is bound
class_info_method = calc.class_info
print(class_info_method())  # Calculator class: Calculator
print(class_info_method.__self__)  # Calculator class
```


***

## Validation Descriptors

Descriptors excel at adding validation logic to attributes.

### Type checking

```python
class Typed:
    """Descriptor that enforces type"""
    
    def __init__(self, type_):
        self.type_ = type_
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        if not isinstance(value, self.type_):
            raise TypeError(f"Expected {self.type_.__name__}, got {type(value).__name__}")
        self.data[id(obj)] = value


class Product:
    name = Typed(str)
    price = Typed(float)
    quantity = Typed(int)
    
    def __init__(self, name, price, quantity):
        self.name = name
        self.price = price
        self.quantity = quantity


product = Product("Laptop", 999.99, 10)
print(product.name)   # Laptop
print(product.price)  # 999.99

# Type validation
try:
    product.price = "999.99"  # Should fail
except TypeError as e:
    print(f"Error: {e}")  # Expected float, got str
```


### Range validation

```python
class Range:
    """Descriptor that enforces value range"""
    
    def __init__(self, min_value=None, max_value=None):
        self.min_value = min_value
        self.max_value = max_value
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        if self.min_value is not None and value < self.min_value:
            raise ValueError(f"Value must be >= {self.min_value}")
        if self.max_value is not None and value > self.max_value:
            raise ValueError(f"Value must be <= {self.max_value}")
        self.data[id(obj)] = value


class Temperature:
    celsius = Range(-273.15, 1000)  # Absolute zero to practical max
    
    def __init__(self, celsius):
        self.celsius = celsius


temp = Temperature(25.5)
print(temp.celsius)  # 25.5

try:
    temp.celsius = -300  # Below absolute zero
except ValueError as e:
    print(f"Error: {e}")  # Value must be >= -273.15
```


### String validation

```python
class String:
    """Descriptor with string validation options"""
    
    def __init__(self, min_length=None, max_length=None, 
                 pattern=None, allowed=None):
        self.min_length = min_length
        self.max_length = max_length
        self.pattern = pattern
        self.allowed = allowed
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        if not isinstance(value, str):
            raise TypeError("Expected string")
        
        if self.min_length is not None and len(value) < self.min_length:
            raise ValueError(f"String must be at least {self.min_length} characters")
        
        if self.max_length is not None and len(value) > self.max_length:
            raise ValueError(f"String must be at most {self.max_length} characters")
        
        if self.pattern and not re.match(self.pattern, value):
            raise ValueError(f"String doesn't match pattern: {self.pattern}")
        
        if self.allowed and value not in self.allowed:
            raise ValueError(f"String must be one of: {self.allowed}")
        
        self.data[id(obj)] = value


class User:
    username = String(min_length=3, max_length=20, pattern=r'^[a-zA-Z0-9_]+$')
    status = String(allowed=['active', 'inactive', 'pending'])
    email = String(max_length=100, pattern=r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$')
    
    def __init__(self, username, status, email):
        self.username = username
        self.status = status
        self.email = email


user = User("john_doe", "active", "john@example.com")
print(user.username)  # john_doe

try:
    user.username = "ab"  # Too short
except ValueError as e:
    print(f"Error: {e}")  # String must be at least 3 characters

try:
    user.status = "deleted"  # Not allowed
except ValueError as e:
    print(f"Error: {e}")  # String must be one of: ['active', 'inactive', 'pending']
```


***

## Managed Attributes

Descriptors enable sophisticated attribute management patterns.

### Computed attributes

```python
class Computed:
    """Descriptor for computed attributes"""
    
    def __init__(self, func):
        self.func = func
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        if id(obj) not in self.data:
            self.data[id(obj)] = self.func(obj)
        return self.data[id(obj)]
    
    def __set__(self, obj, value):
        raise AttributeError("Can't set computed attribute")


class Circle:
    def __init__(self, radius):
        self.radius = radius
    
    @Computed
    def area(self):
        return 3.14159 * self.radius ** 2
    
    @Computed
    def perimeter(self):
        return 2 * 3.14159 * self.radius


circle = Circle(5)
print(circle.area)      # 78.53975
print(circle.perimeter)  # 31.4159

# Cannot set computed attribute
try:
    circle.area = 100
except AttributeError as e:
    print(f"Error: {e}")  # Can't set computed attribute
```


### Lazy attributes

```python
class Lazy:
    """Descriptor for lazy evaluation"""
    
    def __init__(self, func):
        self.func = func
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        obj_id = id(obj)
        if obj_id not in self.data:
            print(f"Computing lazy attribute for {obj_id}")
            self.data[obj_id] = self.func(obj)
        
        return self.data[obj_id]
    
    def __set__(self, obj, value):
        raise AttributeError("Can't set lazy attribute")


class DataSource:
    def __init__(self, url):
        self.url = url
        self._data = None
    
    @Lazy
    def data(self):
        print(f"Loading data from {self.url}")
        # Simulate expensive operation
        return {"loaded": True, "source": self.url}


source = DataSource("https://api.example.com/data")
print("Before access")
print(source.data)  # Loads on first access
print("After access")
print(source.data)  # Returns cached value
```


### Cached attributes

```python
class Cached:
    """Descriptor with explicit cache clearing"""
    
    def __init__(self, func):
        self.func = func
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        obj_id = id(obj)
        if obj_id not in self.data:
            self.data[obj_id] = self.func(obj)
        
        return self.data[obj_id]
    
    def __set__(self, obj, value):
        self.data[id(obj)] = value
    
    def __delete__(self, obj):
        obj_id = id(obj)
        if obj_id in self.data:
            del self.data[obj_id]
    
    def clear_cache(self, obj):
        obj_id = id(obj)
        if obj_id in self.data:
            del self.data[obj_id]


class Employee:
    def __init__(self, base_salary, bonus_rate):
        self.base_salary = base_salary
        self.bonus_rate = bonus_rate
    
    @Cached
    def annual_salary(self):
        return self.base_salary * 12 * (1 + self.bonus_rate)


emp = Employee(5000, 0.1)
print(emp.annual_salary)  # 66000.0

# Update and clear cache
emp.bonus_rate = 0.2
Cached.clear_cache(emp)  # Clear cache manually
print(emp.annual_salary)  # 72000.0 (recomputed)
```


***

## Logging Descriptors

Descriptors can track attribute access for debugging and monitoring.

```python
class Logged:
    """Descriptor that logs all access"""
    
    def __init__(self, name):
        self.name = name
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        print(f"GET {self.name} on {objtype.__name__}")
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        print(f"SET {self.name} = {value} on {type(obj).__name__}")
        self.data[id(obj)] = value
    
    def __delete__(self, obj):
        print(f"DELETE {self.name} on {type(obj).__name__}")
        obj_id = id(obj)
        if obj_id in self.data:
            del self.data[obj_id]


class Account:
    balance = Logged("balance")
    owner = Logged("owner")
    
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance


account = Account("Alice", 1000)

print(account.balance)  # Logs GET
account.balance = 1500   # Logs SET
print(account.balance)  # Logs GET again
del account.owner        # Logs DELETE
```

Advanced logging with timestamps:

```python
import logging
from datetime import datetime

class LoggedAdvanced:
    """Descriptor with timestamped logging"""
    
    def __init__(self, name, log_level=logging.INFO):
        self.name = name
        self.data = {}
        self.log_level = log_level
        self.logger = logging.getLogger(__name__)
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        
        timestamp = datetime.now().isoformat()
        value = self.data.get(id(obj))
        self.logger.log(
            self.log_level,
            f"[{timestamp}] GET {self.name} = {value} on {objtype.__name__}"
        )
        return value
    
    def __set__(self, obj, value):
        timestamp = datetime.now().isoformat()
        self.logger.log(
            self.log_level,
            f"[{timestamp}] SET {self.name} = {value} on {type(obj).__name__}"
        )
        self.data[id(obj)] = value


# Configure logging
logging.basicConfig(level=logging.INFO, format='%message%')

class Inventory:
    quantity = LoggedAdvanced("quantity")
    price = LoggedAdvanced("price")
    
    def __init__(self, quantity, price):
        self.quantity = quantity
        self.price = price


item = Inventory(100, 29.99)
item.quantity = 150
print(item.price)
```


***

## ORM-style Descriptors

Descriptors mimic ORM field behavior for database mapping.

```python
class Field:
    """ORM-style field descriptor"""
    
    def __init__(self, column_type, nullable=False, default=None):
        self.column_type = column_type
        self.nullable = nullable
        self.default = default
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj), self.default)
    
    def __set__(self, obj, value):
        if value is None and not self.nullable:
            raise ValueError(f"{self.column_type} field cannot be null")
        
        if value is not None and not isinstance(value, self.column_type):
            raise TypeError(f"Expected {self.column_type}, got {type(value)}")
        
        self.data[id(obj)] = value


class Model:
    """Base ORM model"""
    
    def to_dict(self):
        return {
            name: getattr(self, name)
            for name in self.__dict__
            if not name.startswith('_')
        }
    
    def __repr__(self):
        attrs = ", ".join(f"{k}={v}" for k, v in self.to_dict().items())
        return f"{self.__class__.__name__}({attrs})"


class User(Model):
    id = Field(int, default=0)
    username = Field(str, nullable=False)
    email = Field(str, nullable=False)
    age = Field(int, nullable=True, default=0)
    active = Field(bool, default=True)


user = User()
user.id = 1
user.username = "alice"
user.email = "alice@example.com"
user.age = 25
user.active = True

print(user)  # User(id=1, username=alice, email=alice@example.com, age=25, active=True)
print(user.to_dict())  # {'id': 1, 'username': 'alice', ...}

# Validation
try:
    user.age = "25"  # Should be int
except TypeError as e:
    print(f"Error: {e}")
```

Advanced ORM with query building:

```python
class QueryField:
    """Field with query building support"""
    
    def __init__(self, column_name, column_type):
        self.column_name = column_name
        self.column_type = column_type
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        self.data[id(obj)] = value


class QueryBuilder:
    def __init__(self, model_class):
        self.model_class = model_class
        self.conditions = []
    
    def where(self, field_name, value):
        self.conditions.append(f"{field_name} = {value}")
        return self
    
    def build(self):
        return f"SELECT * FROM {self.model_class.__name__} WHERE " + " AND ".join(self.conditions)


class Product:
    id = QueryField("id", int)
    name = QueryField("name", str)
    price = QueryField("price", float)


# Usage
product = Product()
product.id = 1
product.name = "Laptop"
product.price = 999.99

query = QueryBuilder(Product).where("id", 1).where("price", 999.99)
print(query.build())  # SELECT * FROM Product WHERE id = 1 AND price = 999.99
```


***

## Framework Use Cases

### Django

Django heavily uses descriptors for model fields:

```python
# Django's model field pattern (simplified)
class DjangoField:
    def __init__(self, verbose_name=None, unique=False):
        self.verbose_name = verbose_name
        self.unique = unique
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        if self.unique and value in self.data.values():
            raise ValueError("Value must be unique")
        self.data[id(obj)] = value


class Model:
    def __init__(self, **kwargs):
        for field_name, value in kwargs.items():
            setattr(self, field_name, value)


class Person(Model):
    name = DjangoField(verbose_name="Full Name", unique=True)
    age = DjangoField(verbose_name="Age")


person1 = Person(name="Alice", age=30)
person2 = Person(name="Bob", age=25)

try:
    person3 = Person(name="Alice", age=28)  # Duplicate name
except ValueError as e:
    print(f"Error: {e}")  # Value must be unique
```


### SQLAlchemy

SQLAlchemy uses descriptors for column mapping:

```python
class Column:
    """SQLAlchemy-style column descriptor"""
    
    def __init__(self, type_, primary_key=False):
        self.type_ = type_
        self.primary_key = primary_key
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        if not isinstance(value, self.type_):
            raise TypeError(f"Expected {self.type_}, got {type(value)}")
        self.data[id(obj)] = value


class Table:
    _columns = {}
    
    def __init_subclass__(cls):
        for name, attr in cls.__dict__.items():
            if isinstance(attr, Column):
                cls._columns[name] = attr


class User(Table):
    id = Column(int, primary_key=True)
    name = Column(str)
    email = Column(str)


user = User()
user.id = 1
user.name = "Alice"
user.email = "alice@example.com"

print(User._columns)  # {'id': Column, 'name': Column, 'email': Column}
```


### Dataclasses

Python's `dataclasses` module uses descriptors internally:

```python
from dataclasses import dataclass, field
from typing import ClassVar

# dataclasses create descriptors for validation
@dataclass
class Product:
    name: str
    price: float = field(default=0.0)
    quantity: int = field(default=0)
    
    def total(self):
        return self.price * self.quantity


product = Product("Laptop", 999.99, 10)
print(product.total())  # 9999.9

# Dataclasses enforce type checking at runtime with validation
try:
    invalid = Product("Test", "invalid", 5)  # price should be float
except (TypeError, ValueError) as e:
    print(f"Error: {e}")
```

Custom dataclass field with descriptor:

```python
class ValidatedField:
    """Custom field with validation in dataclass style"""
    
    def __init__(self, validator=None, default=None):
        self.validator = validator
        self.default = default
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj), self.default)
    
    def __set__(self, obj, value):
        if self.validator and not self.validator(value):
            raise ValueError(f"Value {value} doesn't pass validation")
        self.data[id(obj)] = value


@dataclass
class Employee:
    name: str
    salary = ValidatedField(lambda x: x > 0, default=0)
    age = ValidatedField(lambda x: 0 <= x <= 150, default=0)


emp = Employee("Alice", salary=50000, age=30)
print(emp.salary)  # 50000

try:
    emp.salary = -1000  # Invalid
except ValueError as e:
    print(f"Error: {e}")  # Value -1000 doesn't pass validation
```


***

## Real-world Projects

### Project 1: Configuration Manager

```python
class ConfigKey:
    """Descriptor for configuration keys with validation"""
    
    def __init__(self, type_, required=True, default=None):
        self.type_ = type_
        self.required = required
        self.default = default
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        value = self.data.get(id(obj), self.default)
        if value is None and self.required:
            raise KeyError(f"Required config key missing")
        return value
    
    def __set__(self, obj, value):
        if value is not None and not isinstance(value, self.type_):
            raise TypeError(f"Expected {self.type_.__name__}, got {type(value).__name__}")
        self.data[id(obj)] = value


class AppConfig:
    debug = ConfigKey(bool, default=False)
    port = ConfigKey(int, required=True)
    database_url = ConfigKey(str, required=True)
    max_connections = ConfigKey(int, default=10)


config = AppConfig()
config.port = 8000
config.database_url = "postgresql://localhost/db"
config.debug = True

print(f"Debug: {config.debug}")  # True
print(f"Port: {config.port}")    # 8000
print(f"Max connections: {config.max_connections}")  # 10
```


### Project 2: API Response Validator

```python
class APIField:
    """Descriptor for API response fields"""
    
    def __init__(self, type_, nullable=False, required=True):
        self.type_ = type_
        self.nullable = nullable
        self.required = required
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        value = self.data.get(id(obj))
        if value is None:
            if self.required:
                raise ValueError("Required field missing from API response")
            return None
        return value
    
    def __set__(self, obj, value):
        if value is not None:
            if not isinstance(value, self.type_):
                raise TypeError(f"Expected {self.type_.__name__}")
            if value is None and not self.nullable:
                raise ValueError("Field cannot be null")
        self.data[id(obj)] = value


class APIUserResponse:
    id = APIField(int, required=True)
    username = APIField(str, required=True)
    email = APIField(str, nullable=True)
    age = APIField(int, nullable=True)


# Simulate API response
response = APIUserResponse()
response.id = 123
response.username = "alice_dev"
response.email = "alice@example.com"
response.age = 28

print(response.username)  # alice_dev
print(response.email)     # alice@example.com
```


### Project 3: Form Validation

```python
class FormField:
    """Descriptor for form field validation"""
    
    def __init__(self, validators=None, required=True):
        self.validators = validators or []
        self.required = required
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        if value is None and self.required:
            raise ValueError("Required field")
        
        for validator in self.validators:
            if not validator(value):
                raise ValueError(validator.__name__)
        
        self.data[id(obj)] = value


def not_empty(value):
    return len(str(value)) > 0


def is_email(value):
    import re
    return re.match(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$', value)


def positive_int(value):
    return isinstance(value, int) and value > 0


class RegistrationForm:
    username = FormField([not_empty], required=True)
    email = FormField([not_empty, is_email], required=True)
    age = FormField([positive_int], required=False)


form = RegistrationForm()
form.username = "john_doe"
form.email = "john@example.com"
form.age = 25

print(form.username)  # john_doe
```


### Project 4: Audit Trail

```python
class Audited:
    """Descriptor that tracks all changes with audit trail"""
    
    def __init__(self, name):
        self.name = name
        self.data = {}
        self.history = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        obj_id = id(obj)
        old_value = self.data.get(obj_id)
        
        # Record change
        if obj_id not in self.history:
            self.history[obj_id] = []
        
        self.history[obj_id].append({
            'field': self.name,
            'old_value': old_value,
            'new_value': value,
            'timestamp': datetime.now().isoformat()
        })
        
        self.data[obj_id] = value
    
    def get_history(self, obj):
        obj_id = id(obj)
        return self.history.get(obj_id, [])


class Order:
    status = Audited("status")
    total = Audited("total")
    customer = Audited("customer")


order = Order()
order.status = "pending"
order.total = 99.99
order.customer = "Alice"

order.status = "shipped"
order.total = 109.99

# Get audit trail
for change in order.status.get_history(order):
    print(change)
```


***

## Best Practices

### When to use descriptors

| Use Case | Good for Descriptors | Alternative |
| :-- | :-- | :-- |
| Attribute validation | ✅ Yes | `@property` |
| Type enforcement | ✅ Yes | `dataclasses` |
| Computed attributes | ✅ Yes | `@property` |
| Lazy evaluation | ✅ Yes | `@property` + cache |
| Simple getters/setters | ❌ No | `@property` |
| One-off validation | ❌ No | Manual check |

### Performance considerations

```python
# Descriptor overhead
import timeit

class Descriptor:
    def __get__(self, obj, objtype=None):
        return 42
    
    def __set__(self, obj, value):
        pass


class WithDescriptor:
    value = Descriptor()


class WithoutDescriptor:
    def __init__(self):
        self.value = 42


# Descriptor is slower but more flexible
print(timeit.timeit(lambda: WithDescriptor().value, number=100000))
print(timeit.timeit(lambda: WithoutDescriptor().value, number=100000))
```


### Common pitfalls

```python
# Pitfall 1: Not storing per-instance data
class BadDescriptor:
    def __get__(self, obj, objtype=None):
        return "shared"  # All instances share this!
    
    def __set__(self, obj, value):
        pass  # Doesn't store per-instance


# Pitfall 2: Forgetting to return self from class access
class BetterDescriptor:
    def __init__(self):
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self  # Return descriptor for class access
        return self.data.get(id(obj))


# Pitfall 3: Not handling __delete__
class IncompleteDescriptor:
    def __get__(self, obj, objtype=None):
        pass
    
    def __set__(self, obj, value):
        pass
    
    # Missing __delete__ - can't delete attribute


# Best practice: Complete descriptor
class CompleteDescriptor:
    def __init__(self):
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj))
    
    def __set__(self, obj, value):
        self.data[id(obj)] = value
    
    def __delete__(self, obj):
        obj_id = id(obj)
        if obj_id in self.data:
            del self.data[obj_id]
```


### Documentation pattern

```python
class ValidatedDescriptor:
    """
    Descriptor that validates attribute values.
    
    Attributes:
        validator: Function that returns True for valid values
        default: Default value if not set
        required: Whether value must be set
    
    Example:
        class Person:
            age = ValidatedDescriptor(
                validator=lambda x: 0 <= x <= 150,
                default=0,
                required=False
            )
    """
    
    def __init__(self, validator, default=None, required=True):
        self.validator = validator
        self.default = default
        self.required = required
        self.data = {}
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.data.get(id(obj), self.default)
    
    def __set__(self, obj, value):
        if value is None and self.required:
            raise ValueError("Required")
        if value is not None and not self.validator(value):
            raise ValueError("Invalid value")
        self.data[id(obj)] = value
```


***

## Exercises

### Exercise 1: Password Descriptor

Create a descriptor that validates passwords:

- Minimum length of 8 characters
- Must contain at least one digit
- Must contain at least one uppercase letter
- Store hashed password instead of plain text

```python
import hashlib

class Password:
    # Your implementation here
    pass


class User:
    password = Password()


user = User()
user.password = "SecurePass1"
print(user.password)  # Should show hashed value
```


### Exercise 2: Decimal Precision Descriptor

Create a descriptor that enforces decimal precision:

```python
class DecimalPrecision:
    # Enforce specific decimal places
    pass


class Product:
    price = DecimalPrecision(precision=2)


product = Product()
product.price = 99.999  # Should round to 99.99
```


### Exercise 3: Read-Only Descriptor

Create a read-only descriptor:

```python
class ReadOnly:
    # Allow set only once
    pass


class Config:
    version = ReadOnly("1.0.0")


config = Config()
print(config.version)  # 1.0.0
# config.version = "2.0.0"  # Should raise error
```


### Exercise 4: Event Emitter Descriptor

Create a descriptor that triggers callbacks on change:

```python
class EventEmitter:
    # Call callbacks when value changes
    pass


class Server:
    status = EventEmitter()


def on_status_change(obj, old, new):
    print(f"Status changed: {old} -> {new}")


server = Server()
server.status.callbacks.append(on_status_change)
server.status = "running"  # Should trigger callback
```


### Exercise 5: Composite Validator Descriptor

Combine multiple validators:

```python
class CompositeValidator:
    # Chain multiple validators
    pass


def not_empty(value): ...
def no_whitespace(value): ...
def max_length(value): ...


class Username:
    value = CompositeValidator([not_empty, no_whitespace, max_length(20)])
```


***

## Interview Questions

### Question 1: Explain descriptor protocol

**Q:** What is the descriptor protocol and how does it work?

**A:** The descriptor protocol defines three methods:

- `__get__(obj, type)`: Called on attribute access
- `__set__(obj, value)`: Called on attribute assignment
- `__delete__(obj)`: Called on `del attribute`

Python checks the class's `__dict__` for the attribute. If found and it has `__get__`, it's a descriptor and Python calls `__get__` instead of returning the value directly.

### Question 2: Data vs non-data descriptors

**Q:** What's the difference between data and non-data descriptors?

**A:**

- **Data descriptors**: Have both `__get__` and `__set__` (or `__delete__`)
- **Non-data descriptors**: Only have `__get__`

Data descriptors override instance attributes. Non-data descriptors don't. This explains why `@property` (data) overrides `self.x = 5` but methods (non-data) don't.

### Question 3: Implement property

**Q:** Implement your own `property` decorator.

```python
class MyProperty:
    def __init__(self, fget, fset=None, fdel=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return self.fget(obj)
    
    def __set__(self, obj, value):
        if self.fset is None:
            raise AttributeError("Can't set attribute")
        self.fset(obj, value)
```


### Question 4: Descriptor cache issue

**Q:** Why must descriptors store data per-instance, not as class attributes?

**A:** Descriptors live in the class `__dict__`. If they store data as `self.value`, all instances share the same value. Must use `id(obj)` to create per-instance storage:

```python
self.data[id(obj)] = value  # Per-instance
```


### Question 5: Method binding

**Q:** How does Python bind methods using descriptors?

**A:** Functions are non-data descriptors with `__get__`. When accessing `obj.method`:

1. Find `method` in `obj.__class__.__dict__`
2. Call `function.__get__(obj, obj.__class__)`
3. Returns `bound_method` wrapping `(obj, function)`

### Question 6: Real-world use case

**Q:** Where do you see descriptors in real frameworks?

**A:**

- **Django**: Model fields validate and serialize data
- **SQLAlchemy**: Column descriptors map to database columns
- **Pydantic**: Type validation using descriptors
- **Dataclasses**: Field descriptors for default values


### Question 7: Performance trade-off

**Q:** Are descriptors slower than regular attributes?

**A:** Yes, slightly. Each access requires a method call (`__get__`). For simple cases, use `@property` or regular attributes. Use descriptors for reusable validation logic across multiple attributes.

### Question 8: Descriptor inheritance

**Q:** How do descriptors behave with inheritance?

**A:** Descriptors follow normal attribute lookup:

1. Check class `__dict__`
2. Check parent classes
3. If descriptor found, call `__get__`
```python
class Base:
    value = MyDescriptor()


class Child(Base):
    pass


child = Child()
child.value = 42  # Works via inheritance
```


***

## Summary

Python descriptors are a powerful mechanism for customizing attribute access. This part covered:

**Built-in descriptors**: `property`, `staticmethod`, and `classmethod` are descriptors you use daily. Understanding their implementation reveals Python's attribute binding mechanics.

**Functions as descriptors**: Functions enable method binding through `__get__`, creating bound methods that automatically pass the instance.

**Validation descriptors**: Create reusable validation logic for type checking, range validation, and string validation that applies across multiple attributes.

**Managed attributes**: Implement computed, lazy, and cached attributes that calculate values on-demand and manage state efficiently.

**Framework patterns**: Django, SQLAlchemy, and dataclasses all use descriptors for model fields, column mapping, and field validation.

**Best practices**: Use descriptors for reusable attribute logic, store data per-instance using `id(obj)`, and document thoroughly. Avoid for simple cases where `@property` suffices.

Descriptors transform Python from a simple attribute language to a sophisticated system for attribute management, validation, and customization. Master them to write cleaner, more maintainable code.

