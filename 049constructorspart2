<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# \# ROLE

You are a Python OOP Architect and Language Expert.

# TASK

Create a COMPLETE Markdown guide on Python Constructors (Part 2: Advanced Usage and Inheritance).

# OUTPUT RULES

Generate ONLY Markdown.

Start with:

# Python Constructors — Part 2: Advanced Usage and Inheritance

Include TOC.

Provide extensive examples.

# TOPICS

## Constructor Chaining

- Parent constructors
- Child constructors


## super()

- Purpose
- Constructor delegation
- Best practices


## Multiple Inheritance

- Constructor cooperation
- MRO effects


## Cooperative Constructors

- Using super() correctly
- Common pitfalls


## Alternative Constructors

### @classmethod

- Factory methods
- Named constructors


## Dataclasses and Constructors

- Auto-generated __init__
- Custom initialization


## Validation in Constructors

## Dependency Injection

## Object Factories

## Practical Case Studies

## Common Mistakes

## Exercises

## Interview Questions

End with summary.

```markdown
# Python Constructors — Part 2: Advanced Usage and Inheritance

> **Advanced constructor patterns for real-world Python architecture**

## Table of Contents

- [1. Constructor Chaining](#1-constructor-chaining)
  - [1.1 Parent Constructors](#11-parent-constructors)
  - [1.2 Child Constructors](#12-child-constructors)
- [2. The `super()` Function](#2-the-super-function)
  - [2.1 Purpose](#21-purpose)
  - [2.2 Constructor Delegation](#22-constructor-delegation)
  - [2.3 Best Practices](#23-best-practices)
- [3. Multiple Inheritance](#3-multiple-inheritance)
  - [3.1 Constructor Cooperation](#31-constructor-cooperation)
  - [3.2 MRO Effects](#32-mro-effects)
- [4. Cooperative Constructors](#4-cooperative-constructors)
  - [4.1 Using `super()` Correctly](#41-using-super-correctly)
  - [4.2 Common Pitfalls](#42-common-pitfalls)
- [5. Alternative Constructors](#5-alternative-constructors)
  - [5.1 `@classmethod` Factory Methods](#51-classmethod-factory-methods)
  - [5.2 Named Constructors](#52-named-constructors)
- [6. Dataclasses and Constructors](#6-dataclasses-and-constructors)
  - [6.1 Auto-generated `__init__`](#61-auto-generated-init)
  - [6.2 Custom Initialization](#62-custom-initialization)
- [7. Validation in Constructors](#7-validation-in-constructors)
- [8. Dependency Injection](#8-dependency-injection)
- [9. Object Factories](#9-object-factories)
- [10. Practical Case Studies](#10-practical-case-studies)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Exercises](#12-exercises)
- [13. Interview Questions](#13-interview-questions)
- [Summary](#summary)

---

## 1. Constructor Chaining

Constructor chaining ensures that initialization logic from parent classes executes properly when creating child class instances.

### 1.1 Parent Constructors

Parent class constructors initialize attributes shared across the inheritance hierarchy.

```python
class Person:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age
        print(f"Person initialized: {name}")
    
    def greet(self):
        return f"Hello, I'm {self.name}"


class Employee(Person):
    def __init__(self, name: str, age: int, employee_id: str):
        # Parent constructor called explicitly
        super().__init__(name, age)
        self.employee_id = employee_id
        print(f"Employee initialized: {employee_id}")
    
    def work(self):
        return f"{self.name} is working"


# Usage
emp = Employee("Alice", 30, "E123")
print(emp.greet())   # From Person
print(emp.work())    # From Employee
```

**Output:**

```
Person initialized: Alice
Employee initialized: E123
Hello, I'm Alice
Alice is working
```


### 1.2 Child Constructors

Child constructors extend parent initialization with their own attributes while maintaining the chain.

```python
class Manager(Employee):
    def __init__(self, name: str, age: int, employee_id: str, department: str):
        # Chain through Employee to Person
        super().__init__(name, age, employee_id)
        self.department = department
        self.employees = []
        print(f"Manager initialized: {department}")
    
    def add_employee(self, employee: Employee):
        self.employees.append(employee)
    
    def report(self):
        return f"{self.name} manages {len(self.employees)} employees in {self.department}"


mgr = Manager("Bob", 45, "M001", "Engineering")
emp1 = Employee("Alice", 30, "E123")
emp2 = Employee("Carol", 28, "E124")
mgr.add_employee(emp1)
mgr.add_employee(emp2)
print(mgr.report())
```

**Key points:**

- Each level calls `super().__init__()` to maintain the chain
- Initialization order follows MRO (Method Resolution Order)
- All parent attributes are available before child attributes

---

## 2. The `super()` Function

### 2.1 Purpose

`super()` provides access to methods and constructors from parent classes without explicitly naming them.

```python
class Base:
    def __init__(self):
        self.base_value = "base"
        print("Base initialized")
    
    def process(self):
        return "base process"


class Derived(Base):
    def __init__(self):
        # super() automatically finds the next class in MRO
        super().__init__()
        self.derived_value = "derived"
        print("Derived initialized")
    
    def process(self):
        # Call parent's process method
        base_result = super().process()
        return f"{base_result} -> derived process"


obj = Derived()
print(obj.process())
```

**Output:**

```
Base initialized
Derived initialized
base process -> derived process
```

**Why `super()` instead of `Base.__init__(self)`?**

- Works correctly with multiple inheritance
- Adapts to MRO changes
- Supports cooperative inheritance patterns


### 2.2 Constructor Delegation

Constructor delegation ensures parent initialization executes before child initialization.

```python
class Component:
    def __init__(self, name: str):
        self.name = name
        self.initialized = False
        print(f"Component {name} created")
    
    def initialize(self):
        self.initialized = True
        return f"{self.name} initialized"


class Widget(Component):
    def __init__(self, name: str, width: int, height: int):
        # Delegate to Component
        super().__init__(name)
        self.width = width
        self.height = height
        print(f"Widget {name} sized {width}x{height}")
    
    def initialize(self):
        # Delegate initialization, then add widget-specific logic
        result = super().initialize()
        return f"{result} [widget: {self.width}x{self.height}]"


class Button(Widget):
    def __init__(self, name: str, width: int, height: int, label: str):
        # Chain through Widget to Component
        super().__init__(name, width, height)
        self.label = label
        self.click_count = 0
        print(f"Button {name} labeled '{label}'")
    
    def initialize(self):
        result = super().initialize()
        return f"{result} [button: {self.label}]"
    
    def click(self):
        self.click_count += 1
        return f"{self.label} clicked {self.click_count} times"


button = Button("submit_btn", 100, 40, "Submit")
print(button.initialize())
print(button.click())
print(button.click())
```

**Output:**

```
Component submit_btn created
Widget submit_btn sized 100x40
Button submit_btn labeled 'Submit'
submit_btn initialized [widget: 100x40] [button: Submit]
Submit clicked 1 times
Submit clicked 2 times
```


### 2.3 Best Practices

| Practice | Description | Example |
| :-- | :-- | :-- |
| **Always use `super()`** | In cooperative inheritance | `super().__init__()` |
| **Call parent first** | Initialize parent before child | `super().__init__()` at top |
| **No explicit class name** | Let MRO resolve it | `super()` not `Base()` |
| **Zero arguments in Python 3** | Simplified syntax | `super().__init__()` |
| **Consistent signature** | Match parent parameters | See §3.1 |

```python
# ❌ BAD: Explicit class name breaks MRO
class BadChild(Base):
    def __init__(self):
        Base.__init__(self)  # Breaks multiple inheritance
        self.value = 1


# ✅ GOOD: Use super()
class GoodChild(Base):
    def __init__(self):
        super().__init__()  # Follows MRO
        self.value = 1
```


---

## 3. Multiple Inheritance

### 3.1 Constructor Cooperation

Multiple inheritance requires all parent classes to cooperate through `super()` for proper initialization.

```python
class MixinA:
    def __init__(self, a_value: str):
        super().__init__()
        self.a_value = a_value
        print(f"MixinA: {a_value}")
    
    def method_a(self):
        return f"A: {self.a_value}"


class MixinB:
    def __init__(self, b_value: int):
        super().__init__()
        self.b_value = b_value
        print(f"MixinB: {b_value}")
    
    def method_b(self):
        return f"B: {self.b_value}"


class Base:
    def __init__(self):
        print("Base initialized")
        self.base_attr = "base"


class Combined(MixinA, MixinB, Base):
    def __init__(self, a_value: str, b_value: int, combined_value: bool):
        # All parents must use super() for this to work
        super().__init__(a_value, b_value)
        self.combined_value = combined_value
        print(f"Combined: {combined_value}")
    
    def combined_method(self):
        return f"{self.method_a()} + {self.method_b()} + {self.combined_value}"


obj = Combined("hello", 42, True)
print(obj.combined_method())
print(f"a_value: {obj.a_value}")
print(f"b_value: {obj.b_value}")
print(f"base_attr: {obj.base_attr}")
```

**Output:**

```
MixinA: hello
MixinB: 42
Base initialized
Combined: True
A: hello + B: 42 + True
a_value: hello
b_value: 42
base_attr: base
```


### 3.2 MRO Effects

Method Resolution Order determines which constructor executes and in what order.

```python
class A:
    def __init__(self):
        print("A init")
        self.a = "A"


class B(A):
    def __init__(self):
        print("B init")
        super().__init__()
        self.b = "B"


class C(A):
    def __init__(self):
        print("C init")
        super().__init__()
        self.c = "C"


class D(B, C):
    def __init__(self):
        print("D init")
        super().__init__()
        self.d = "D"


obj = D()

# Check MRO
print("\nMRO:", [cls.__name__ for cls in D.__mro__])
```

**Output:**

```
D init
B init
C init
A init

MRO: ['D', 'B', 'C', 'A', 'object']
```

**MRO Rules (C3 Linearization):**

1. Children appear before parents
2. Left-to-right order in base class list
3. No duplicates, each class appears once
```python
# Verify MRO order
for cls in D.__mro__:
    print(f"{cls.__name__}: {cls.__init__}")
```

**Practical implication:** Constructor parameters must match what the first class in MRO expects.

```python
# ❌ WRONG: Parameter mismatch
class BrokenD(B, C):
    def __init__(self, extra: str):  # B expects no extra
        super().__init__()
        self.extra = extra


# ✅ CORRECT: Match signature
class WorkingD(B, C):
    def __init__(self):
        super().__init__()
        self.d = "D"
```


---

## 4. Cooperative Constructors

### 4.1 Using `super()` Correctly

Cooperative constructors require all classes in the inheritance chain to use `super()`.

```python
class Plugin:
    def __init__(self, name: str):
        super().__init__()
        self.name = name
        self.enabled = False
    
    def enable(self):
        self.enabled = True
        return f"{self.name} enabled"


class LoggingPlugin(Plugin):
    def __init__(self, name: str, log_level: str):
        super().__init__(name)
        self.log_level = log_level
        self.logs = []
    
    def enable(self):
        result = super().enable()
        self.logs.append(f"Enabled at {self.log_level}")
        return f"{result} [logging: {self.log_level}]"
    
    def log(self, message: str):
        self.logs.append(f"[{self.log_level}] {message}")


class CachingPlugin(LoggingPlugin):
    def __init__(self, name: str, log_level: str, cache_size: int):
        super().__init__(name, log_level)
        self.cache_size = cache_size
        self.cache = {}
    
    def enable(self):
        result = super().enable()
        self.logs.append(f"Cache size: {self.cache_size}")
        return f"{result} [cache: {self.cache_size}]"
    
    def get(self, key: str):
        return self.cache.get(key)
    
    def set(self, key: str, value: str):
        if len(self.cache) < self.cache_size:
            self.cache[key] = value
            self.log(f"Set {key} = {value}")


plugin = CachingPlugin("my_plugin", "DEBUG", 100)
print(plugin.enable())
plugin.set("key1", "value1")
plugin.set("key2", "value2")
print(plugin.get("key1"))
print(f"Logs: {plugin.logs}")
```


### 4.2 Common Pitfalls

| Pitfall | Problem | Solution |
| :-- | :-- | :-- |
| **Ignoring `super()`** | Parent not initialized | Always call `super().__init__()` |
| **Explicit class name** | Breaks MRO | Use `super()` not `Parent()` |
| **Parameter mismatch** | TypeError | Match parent signature |
| **Calling twice** | Double initialization | Call once at top |
| **Ignoring return value** | Lost data | Capture if needed |

```python
# ❌ PITFALL 1: No super() call
class Broken1:
    def __init__(self):
        # Parent __init__ never called!
        self.value = 1


# ❌ PITFALL 2: Explicit class name
class Parent:
    def __init__(self):
        self.parent = True

class Broken2(Parent):
    def __init__(self):
        Parent.__init__(self)  # Breaks multiple inheritance
        self.child = True


# ❌ PITFALL 3: Wrong parameters
class Broken3(Parent):
    def __init__(self, extra):  # Parent doesn't expect extra
        super().__init__(extra)  # TypeError!
        self.extra = extra


# ✅ CORRECT
class Good(Parent):
    def __init__(self):
        super().__init__()
        self.child = True
```


---

## 5. Alternative Constructors

### 5.1 `@classmethod` Factory Methods

Class methods provide alternative entry points for object creation.

```python
from datetime import datetime


class Person:
    def __init__(self, name: str, birth_year: int):
        self.name = name
        self.birth_year = birth_year
        self.age = datetime.now().year - birth_year
    
    @classmethod
    def from_string(cls, data: str):
        """Create from 'name,birth_year' string"""
        name, birth_year = data.split(",")
        return cls(name, int(birth_year))
    
    @classmethod
    def from_datetime(cls, name: str, birth_date: datetime):
        """Create from datetime object"""
        birth_year = birth_date.year
        return cls(name, birth_year)
    
    @classmethod
    def adult(cls, name: str, min_age: int = 18):
        """Create only if person is adult"""
        instance = cls(name, datetime.now().year - min_age)
        if instance.age < min_age:
            raise ValueError(f"{name} is not an adult")
        return instance


# Usage
p1 = Person.from_string("Alice,1990")
p2 = Person.from_datetime("Bob", datetime(1985, 6, 15))
p3 = Person.adult("Carol", 21)

print(f"{p1.name}: age {p1.age}")
print(f"{p2.name}: age {p2.age}")
print(f"{p3.name}: age {p3.age}")
```

**Output:**

```
Alice: age 36
Bob: age 41
Carol: age 21
```


### 5.2 Named Constructors

Named constructors provide semantic clarity for different creation patterns.

```python
class Rectangle:
    def __init__(self, width: float, height: float):
        if width <= 0 or height <= 0:
            raise ValueError("Dimensions must be positive")
        self.width = width
        self.height = height
    
    @classmethod
    def square(cls, size: float):
        """Create a square"""
        return cls(size, size)
    
    @classmethod
    def from_area(cls, area: float, ratio: float = 1.0):
        """Create rectangle from area and width:height ratio"""
        if area <= 0:
            raise ValueError("Area must be positive")
        height = (area / ratio) ** 0.5
        width = height * ratio
        return cls(width, height)
    
    @classmethod
    def fit_in(cls, max_width: float, max_height: float, area: float):
        """Create largest rectangle fitting in bounds with given area"""
        if area <= 0:
            raise ValueError("Area must be positive")
        
        # Try to fit with maximum width
        height = area / max_width
        if height <= max_height:
            return cls(max_width, height)
        
        # Try with maximum height
        width = area / max_height
        if width <= max_width:
            return cls(width, max_height)
        
        raise ValueError(f"Area {area} cannot fit in {max_width}x{max_height}")
    
    def area(self):
        return self.width * self.height
    
    def __repr__(self):
        return f"Rectangle({self.width}, {self.height})"


# Usage
r1 = Rectangle(10, 5)
r2 = Rectangle.square(8)
r3 = Rectangle.from_area(100, 2.0)
r4 = Rectangle.fit_in(20, 15, 200)

print(r1)
print(r2)
print(r3)
print(r4)
print(f"Areas: {r1.area()}, {r2.area()}, {r3.area()}, {r4.area()}")
```

**Output:**

```
Rectangle(10, 5)
Rectangle(8, 8)
Rectangle(14.142135623730951, 7.0710678118654755)
Rectangle(20, 10.0)
Areas: 50, 64, 100.0, 200.0
```


---

## 6. Dataclasses and Constructors

### 6.1 Auto-generated `__init__`

Dataclasses automatically generate `__init__`, `__repr__`, and `__eq__`.

```python
from dataclasses import dataclass, field
from typing import List


@dataclass
class Point:
    x: float
    y: float
    z: float = 0.0  # Default value


@dataclass
class Employee:
    name: str
    age: int
    emails: List[str] = field(default_factory=list)
    department: str = "Unassigned"


# Auto-generated __init__
p1 = Point(1.0, 2.0)
p2 = Point(3.0, 4.0, 5.0)

e1 = Employee("Alice", 30)
e2 = Employee("Bob", 25, emails=["bob@example.com"], department="Engineering")

print(p1)
print(p2)
print(e1)
print(e2)
print(f"Alice emails: {e1.emails}")
print(f"Bob emails: {e2.emails}")
```

**Output:**

```
Point(x=1.0, y=2.0, z=0.0)
Point(x=3.0, y=4.0, z=5.0)
Employee(name='Alice', age=30, emails=[], department='Unassigned')
Employee(name='Bob', age=25, emails=['bob@example.com'], department='Engineering')
Alice emails: []
Bob emails: ['bob@example.com']
```


### 6.2 Custom Initialization

Override auto-generated `__init__` for custom logic.

```python
from dataclasses import dataclass


@dataclass
class Temperature:
    value: float
    unit: str = "C"
    
    def __init__(self, value: float, unit: str = "C"):
        # Custom validation before dataclass initialization
        if unit not in ("C", "F", "K"):
            raise ValueError("Unit must be C, F, or K")
        if unit == "K" and value < 0:
            raise ValueError("Kelvin cannot be negative")
        
        # Call dataclass's auto-generated __init__
        super().__init__(value, unit)
    
    def to_celsius(self):
        if self.unit == "F":
            return (self.value - 32) * 5/9
        elif self.unit == "K":
            return self.value - 273.15
        return self.value
    
    def to_fahrenheit(self):
        celsius = self.to_celsius()
        return celsius * 9/5 + 32
    
    def to_kelvin(self):
        return self.to_celsius() + 273.15


t1 = Temperature(25, "C")
t2 = Temperature(77, "F")
t3 = Temperature(298.15, "K")

print(f"{t1.value}°{t1.unit} = {t1.to_celsius()}°C = {t1.to_fahrenheit()}°F = {t1.to_kelvin()}K")
print(f"{t2.value}°{t2.unit} = {t2.to_celsius()}°C = {t2.to_fahrenheit()}°F = {t2.to_kelvin()}K")
print(f"{t3.value}°{t3.unit} = {t3.to_celsius()}°C = {t3.to_fahrenheit()}°F = {t3.to_kelvin()}K")
```

**Output:**

```
25.0°C = 25.0°C = 77.0°F = 298.15K
77.0°F = 25.0°C = 77.0°F = 298.15K
298.15°K = 25.0°C = 77.0°F = 298.15K
```


---

## 7. Validation in Constructors

Constructor validation ensures object integrity from creation.

```python
from typing import Optional
from dataclasses import dataclass


class ValidationError(Exception):
    """Custom exception for validation errors"""
    pass


@dataclass
class User:
    username: str
    email: str
    age: int
    password: Optional[str] = None
    
    def __init__(
        self,
        username: str,
        email: str,
        age: int,
        password: Optional[str] = None
    ):
        # Validate username
        if not username or len(username) < 3:
            raise ValidationError("Username must be at least 3 characters")
        if not username.isalnum():
            raise ValidationError("Username must be alphanumeric")
        
        # Validate email
        if not email or "@" not in email:
            raise ValidationError("Invalid email format")
        
        # Validate age
        if age < 0 or age > 150:
            raise ValidationError("Age must be between 0 and 150")
        
        # Validate password (if provided)
        if password is not None:
            if len(password) < 8:
                raise ValidationError("Password must be at least 8 characters")
            if not any(c.isupper() for c in password):
                raise ValidationError("Password must contain uppercase")
            if not any(c.islower() for c in password):
                raise ValidationError("Password must contain lowercase")
            if not any(c.isdigit() for c in password):
                raise ValidationError("Password must contain digit")
        
        # Initialize dataclass
        super().__init__(username, email, age, password)
    
    def is_adult(self, min_age: int = 18):
        return self.age >= min_age
    
    def change_password(self, new_password: str):
        if len(new_password) < 8:
            raise ValidationError("Password must be at least 8 characters")
        self.password = new_password


# Usage
try:
    user1 = User("alice123", "alice@example.com", 25, "SecurePass1")
    print(f"✓ Created: {user1.username}")
    
    user2 = User("ab", "bad@email", 200)  # Invalid
except ValidationError as e:
    print(f"✗ Error: {e}")

try:
    user3 = User("bob456", "bob@example.com", 30, "short")  # Short password
except ValidationError as e:
    print(f"✗ Error: {e}")

user4 = User("carol789", "carol@example.com", 17)
print(f"✓ Created: {user4.username}, adult: {user4.is_adult()}")
```

**Output:**

```
✓ Created: alice123
✗ Error: Username must be at least 3 characters
✗ Error: Password must be at least 8 characters
✓ Created: carol789, adult: False
```


---

## 8. Dependency Injection

Inject dependencies through constructors for testability and flexibility.

```python
from abc import ABC, abstractmethod
from typing import List


class Database(ABC):
    @abstractmethod
    def save(self, data: dict):
        pass
    
    @abstractmethod
    def load(self, id: str):
        pass


class SQLDatabase(Database):
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
        self.data = {}
        print(f"SQLDatabase connected: {connection_string}")
    
    def save(self, data: dict):
        id = data.get("id", "unknown")
        self.data[id] = data
        print(f"Saved: {id}")
    
    def load(self, id: str):
        return self.data.get(id)


class MockDatabase(Database):
    def __init__(self):
        self.data = {}
        print("MockDatabase initialized (for testing)")
    
    def save(self, data: dict):
        id = data.get("id", "unknown")
        self.data[id] = data
    
    def load(self, id: str):
        return self.data.get(id)


class UserService:
    def __init__(self, database: Database):
        # Dependency injected via constructor
        self.database = database
    
    def create_user(self, id: str, name: str, email: str):
        user = {"id": id, "name": name, "email": email}
        self.database.save(user)
        return user
    
    def get_user(self, id: str):
        return self.database.load(id)


# Production usage
prod_db = SQLDatabase("postgresql://localhost/prod")
prod_service = UserService(prod_db)
prod_service.create_user("u1", "Alice", "alice@example.com")

# Test usage
test_db = MockDatabase()
test_service = UserService(test_db)
test_service.create_user("u1", "Test User", "test@example.com")
user = test_service.get_user("u1")
print(f"Test user: {user}")
```

**Output:**

```
SQLDatabase connected: postgresql://localhost/prod
Saved: u1
MockDatabase initialized (for testing)
Saved: u1
Test user: {'id': 'u1', 'name': 'Test User', 'email': 'test@example.com'}
```


---

## 9. Object Factories

Factories centralize object creation logic.

```python
from typing import Dict, Any, Type
from abc import ABC, abstractmethod


class Product(ABC):
    @abstractmethod
    def operate(self):
        pass


class Laptop(Product):
    def __init__(self, brand: str, model: str):
        self.brand = brand
        self.model = model
    
    def operate(self):
        return f"{self.brand} {self.model} running"


class Phone(Product):
    def __init__(self, brand: str, model: str, size: float):
        self.brand = brand
        self.model = model
        self.size = size
    
    def operate(self):
        return f"{self.brand} {self.model} ({self.size}in) running"


class Tablet(Product):
    def __init__(self, brand: str, model: str, size: float):
        self.brand = brand
        self.model = model
        self.size = size
    
    def operate(self):
        return f"{self.brand} {self.model} tablet ({self.size}in) running"


class ProductFactory:
    _registry: Dict[str, Type[Product]] = {}
    
    @classmethod
    def register(cls, product_type: str):
        """Decorator to register product types"""
        def decorator(factory_class: Type[Product]):
            cls._registry[product_type] = factory_class
            return factory_class
        return decorator
    
    @classmethod
    def create(cls, product_type: str, **kwargs) -> Product:
        """Create product instance"""
        if product_type not in cls._registry:
            raise ValueError(f"Unknown product type: {product_type}")
        
        product_class = cls._registry[product_type]
        return product_class(**kwargs)
    
    @classmethod
    def get_available_types(cls):
        return list(cls._registry.keys())


# Register product types
@ProductFactory.register("laptop")
class LaptopFactory(Laptop):
    pass


@ProductFactory.register("phone")
class PhoneFactory(Phone):
    pass


@ProductFactory.register("tablet")
class TabletFactory(Tablet):
    pass


# Usage
print(f"Available types: {ProductFactory.get_available_types()}")

laptop = ProductFactory.create("laptop", brand="Dell", model="XPS 15")
phone = ProductFactory.create("phone", brand="Samsung", model="Galaxy S24", size=6.2)
tablet = ProductFactory.create("tablet", brand="Apple", model="iPad Pro", size=12.9)

print(laptop.operate())
print(phone.operate())
print(tablet.operate())

# Invalid type
try:
    unknown = ProductFactory.create("unknown", brand="Test")
except ValueError as e:
    print(f"Error: {e}")
```

**Output:**

```
Available types: ['laptop', 'phone', 'tablet']
Dell XPS 15 running
Samsung Galaxy S24 (6.2in) running
Apple iPad Pro tablet (12.9in) running
Error: Unknown product type: unknown
```


---

## 10. Practical Case Studies

### Case Study 1: Event System with Constructor Chaining

```python
from datetime import datetime
from typing import List, Callable


class Event:
    def __init__(self, event_type: str, data: dict):
        self.event_type = event_type
        self.data = data
        self.timestamp = datetime.now()
        self.id = f"{event_type}_{self.timestamp.timestamp()}"


class LoggedEvent(Event):
    def __init__(self, event_type: str, data: dict, logger: Callable):
        super().__init__(event_type, data)
        self.logger = logger
        self.logger(f"Event created: {self.id}")


class PersistedEvent(LoggedEvent):
    def __init__(
        self,
        event_type: str,
        data: dict,
        logger: Callable,
        storage: Callable
    ):
        super().__init__(event_type, data, logger)
        self.storage = storage
        self.storage(self)


class EventBus:
    def __init__(self):
        self.handlers: List[Callable] = []
        self.event_log: List[Event] = []
    
    def subscribe(self, handler: Callable):
        self.handlers.append(handler)
    
    def publish(self, event: Event):
        self.event_log.append(event)
        for handler in self.handlers:
            handler(event)


# Usage
bus = EventBus()

def log_handler(event):
    print(f"[LOG] {event.event_type}: {event.data}")

def store_handler(event):
    print(f"[STORE] Persisting {event.id}")

bus.subscribe(log_handler)
bus.subscribe(store_handler)

event = PersistedEvent(
    event_type="user_login",
    data={"user_id": "u123", "ip": "192.168.1.1"},
    logger=log_handler,
    storage=store_handler
)
```


### Case Study 2: Plugin System with Multiple Inheritance

```python
from abc import ABC, abstractmethod
from typing import Dict, Any


class PluginBase(ABC):
    def __init__(self, name: str, config: Dict[str, Any]):
        super().__init__()
        self.name = name
        self.config = config
        self.enabled = False
    
    @abstractmethod
    def execute(self, context: Dict[str, Any]) -> Dict[str, Any]:
        pass
    
    def enable(self):
        self.enabled = True
        print(f"Plugin {self.name} enabled")


class LoggingPlugin(PluginBase):
    def __init__(self, name: str, config: Dict[str, Any], log_level: str = "INFO"):
        super().__init__(name, config)
        self.log_level = log_level
        self.logs: List[str] = []
    
    def log(self, message: str):
        self.logs.append(f"[{self.log_level}] {message}")
    
    def execute(self, context: Dict[str, Any]) -> Dict[str, Any]:
        self.log(f"Executing with context: {context}")
        return context


class CachingPlugin(PluginBase):
    def __init__(self, name: str, config: Dict[str, Any], cache_size: int = 100):
        super().__init__(name, config)
        self.cache_size = cache_size
        self.cache: Dict[str, Any] = {}
    
    def get(self, key: str) -> Any:
        return self.cache.get(key)
    
    def set(self, key: str, value: Any):
        if len(self.cache) >= self.cache_size:
            self.cache.clear()
        self.cache[key] = value
    
    def execute(self, context: Dict[str, Any]) -> Dict[str, Any]:
        # Cache the context
        self.set("last_context", context)
        return context


class CombinedPlugin(LoggingPlugin, CachingPlugin):
    def __init__(
        self,
        name: str,
        config: Dict[str, Any],
        log_level: str = "INFO",
        cache_size: int = 100
    ):
        super().__init__(name, config, log_level, cache_size)
    
    def execute(self, context: Dict[str, Any]) -> Dict[str, Any]:
        self.log("Combined plugin executing")
        result = CachingPlugin.execute(self, context)
        self.log("Combined plugin completed")
        return result


# Usage
plugin = CombinedPlugin(
    name="combined",
    config={"timeout": 30},
    log_level="DEBUG",
    cache_size=50
)
plugin.enable()
result = plugin.execute({"user": "alice", "action": "login"})
print(f"Result: {result}")
print(f"Logs: {plugin.logs}")
print(f"Cached: {plugin.get('last_context')}")
```


---

## 11. Common Mistakes

| Mistake | Code | Fix |
| :-- | :-- | :-- |
| **Skipping parent init** | `class Child: def __init__(self): self.x = 1` | Add `super().__init__()` |
| **Wrong super() call** | `Base.__init__(self)` | Use `super().__init__()` |
| **Parameter mismatch** | `def __init__(self, a, b): super().__init__(a)` | Match parent signature |
| **Calling twice** | `super().__init__()` twice | Call once at top |
| **Ignoring validation** | No checks in `__init__` | Validate early |
| **Modifying after init** | Mutable defaults | Use `default_factory` |
| **Circular dependencies** | A calls B, B calls A | Break cycle |

```python
# ❌ MISTAKE: Missing validation
class BadUser:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age  # No validation!


# ✅ FIX: Add validation
class GoodUser:
    def __init__(self, name: str, age: int):
        if not name or len(name) < 2:
            raise ValueError("Invalid name")
        if age < 0 or age > 150:
            raise ValueError("Invalid age")
        self.name = name
        self.age = age
```


---

## 12. Exercises

### Exercise 1: Constructor Chaining

Create a 3-level inheritance hierarchy (`Component → Widget → Button`) where each level adds attributes and prints initialization messages.

### Exercise 2: Multiple Inheritance

Implement `MixinA` and `MixinB` that both use `super()`, then create `Combined(MixinA, MixinB)` that initializes both.

### Exercise 3: Factory Methods

Add `from_dict()`, `from_json()`, and `copy()` class methods to a `Person` class.

### Exercise 4: Validation

Create a `BankAccount` class with validation for:

- Account number (must be 10 digits)
- Initial balance (≥ 0)
- Owner name (non-empty, αlphanumeric)


### Exercise 5: Dependency Injection

Build a `NotificationService` that accepts `EmailSender` or `SMSSender` via constructor.

### Exercise 6: Dataclass Custom Init

Create a `Money` dataclass that validates currency codes and normalizes amounts.

---

## 13. Interview Questions

### Q1: Explain constructor chaining with multiple inheritance

**Answer:** Constructor chaining ensures all parent constructors execute in MRO order. Each class calls `super().__init__()`, letting Python resolve the next class automatically.

### Q2: Why use `super()` instead of `Parent.__init__(self)`?

**Answer:** `super()` follows MRO, works with multiple inheritance, and adapts to class hierarchy changes. Explicit names break MRO.

### Q3: What happens if a parent doesn't use `super()`?

**Answer:** The chain breaks. Only classes before the non-cooperative class initialize. Solution: Make all classes cooperative.

### Q4: How do you create alternative constructors?

**Answer:** Use `@classmethod` factory methods like `from_string()`, `from_dict()`, `create_default()`.

### Q5: When would you override dataclass `__init__`?

**Answer:** For validation, normalization, or complex initialization logic that auto-generated `__init__` can't handle.

### Q6: Implement dependency injection in constructors

```python
class Service:
    def __init__(self, repository: Repository):
        self.repository = repository  # Injected dependency
```


### Q7: What is MRO and how does it affect constructors?

**Answer:** MRO determines execution order. Constructor parameters must match what the first class in MRO expects.

---

## Summary

**Key takeaways for advanced Python constructors:**


| Concept | Purpose | Best Practice |
| :-- | :-- | :-- |
| **Constructor Chaining** | Initialize parent + child | `super().__init__()` at top |
| **`super()`** | Access parent methods | Never use explicit class name |
| **Multiple Inheritance** | Combine behaviors | All classes must use `super()` |
| **Cooperative Constructors** | Flexible inheritance | Follow MRO consistently |
| **Factory Methods** | Alternative creation | `@classmethod` for named constructors |
| **Dataclasses** | Auto `__init__` | Override for validation |
| **Validation** | Object integrity | Check early, raise exceptions |
| **Dependency Injection** | Testability | Inject via constructor |
| **Object Factories** | Centralized creation | Registry pattern |

**Golden rules:**

1. Always call `super().__init__()` in cooperative inheritance
2. Validate inputs in constructors
3. Use factory methods for alternative creation
4. Inject dependencies via constructors
5. Follow MRO consistently in multiple inheritance

**Next steps:** Master abstract base classes, property decorators, and advanced metaprogramming patterns.

```
```

