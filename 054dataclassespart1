<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Dataclasses — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What are Dataclasses?](#what-are-dataclasses)
    - [Why Dataclasses Exist](#why-dataclasses-exist)
    - [Problems They Solve](#problems-they-solve)
    - [History (PEP 557)](#history-pep-557)
2. [Creating Dataclasses](#creating-dataclasses)
    - [@dataclass](#dataclass)
    - [Fields](#fields)
    - [Default values](#default-values)
3. [Generated Methods](#generated-methods)
    - [__init__()](#init)
    - [__repr__()](#repr)
    - [__eq__()](#eq)
4. [Field Types](#field-types)
    - [Required fields](#required-fields)
    - [Optional fields](#optional-fields)
    - [Default values](#default-values-1)
    - [default_factory](#default_factory)
5. [Type Hints](#type-hints)
    - [Why type hints matter](#why-type-hints-matter)
    - [Supported types](#supported-types)
6. [Comparing Dataclasses](#comparing-dataclasses)
    - [Equality behavior](#equality-behavior)
    - [Ordering](#ordering)
7. [Dataclass Parameters](#dataclass-parameters)
    - [init](#init-1)
    - [repr](#repr-1)
    - [eq](#eq-1)
    - [order](#order)
    - [frozen](#frozen)
8. [Practical Examples](#practical-examples)
    - [User model](#user-model)
    - [Product model](#product-model)
    - [Configuration model](#configuration-model)
9. [Common Mistakes](#common-mistakes)
10. [Best Practices](#best-practices)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Introduction

### What are Dataclasses?

Dataclasses are a special feature in Python (introduced in Python 3.7) that automatically generate common methods like `__init__()`, `__repr__()`, and `__eq__()` for your classes. They reduce boilerplate code by letting you define classes that primarily store data without writing repetitive method implementations .

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int
```

This single decorator creates a class with all the basic methods you'd normally write manually.

### Why Dataclasses Exist

Before dataclasses, Python developers faced a dilemma:

- **Regular classes**: Required writing `__init__()`, `__repr__()`, `__eq__()` manually for simple data containers
- **Dicts**: Too flexible, no type safety, no method support
- **Named tuples**: Immutable and less readable for complex data

Dataclasses fill the middle ground: they provide type-safe, readable data containers with automatic method generation .

### Problems They Solve

| Problem Before Dataclasses | Solution with Dataclasses |
| :-- | :-- |
| Writing `__init__()` for every data class | Automatically generated |
| Manual `__repr__()` implementation | Auto-generated readable output |
| Custom `__eq__()` for equality checks | Auto-compares all fields |
| Boilerplate code repetition | Single decorator does it all |
| No type safety with dicts | Full type hint support |

### History (PEP 557)

Dataclasses were introduced in **Python 3.7** through **PEP 557** (Proposed Enhancement Proposal 557), authored by Eric Vane. The proposal was accepted in 2017 and became part of the standard library in the `dataclasses` module .

Key milestones:

- **Python 3.7**: Initial implementation with `@dataclass` decorator
- **Python 3.10**: Added `__post_init__()` support and improved frozen behavior
- **Python 3.11**: Enhanced type checking and `default_factory` improvements

***

## Creating Dataclasses

### @dataclass

The `@dataclass` decorator is applied to a class definition to automatically generate methods. It must be imported from the `dataclasses` module.

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float
    z: float = 0.0  # Default value
```

**Important rules:**

- All fields must have type hints (except those with defaults)
- Fields with defaults must come after fields without defaults
- The decorator can be used with or without parentheses

```python
# Valid: with parentheses (no arguments)
@dataclass()
class Valid:
    name: str

# Valid: without parentheses
@dataclass
class AlsoValid:
    age: int
```


### Fields

Fields are the attributes defined in your dataclass with type hints. They represent the data your class stores.

```python
from dataclasses import dataclass

@dataclass
class Book:
    title: str          # Required field
    author: str         # Required field
    pages: int          # Required field
    isbn: str = ""      # Optional field with default
```

**Field ordering rule:** Fields without defaults must come before fields with defaults.

```python
# ❌ Invalid: default before non-default
@dataclass
class Invalid:
    name: str = "John"
    age: int            # Error!
```

```python
# ✅ Valid: non-default before default
@dataclass
class Valid:
    age: int
    name: str = "John"  # OK
```


### Default values

Default values are assigned directly in the field definition:

```python
from dataclasses import dataclass

@dataclass
class Task:
    title: str
    priority: int = 1           # Integer default
    completed: bool = False     # Boolean default
    tags: list = []             # ⚠️ Problematic! See default_factory
```

**Warning about mutable defaults:** Using `[]` or `{}` as defaults causes all instances to share the same object:

```python
task1 = Task("Task 1")
task2 = Task("Task 2")
task1.tags.append("important")

print(task2.tags)  # ['important'] - Both share the same list!
```

Use `default_factory` for mutable defaults (covered later).

***

## Generated Methods

### __init__()

The `@dataclass` decorator automatically generates an `__init__()` method that initializes all fields.

```python
from dataclasses import dataclass

@dataclass
class Rectangle:
    width: float
    height: float

rect = Rectangle(10.0, 5.0)
print(rect.width)   # 10.0
print(rect.height)  # 5.0
```

The generated `__init__()` signature:

```python
def __init__(self, width: float, height: float) -> None:
    self.width = width
    self.height = height
```

**With defaults:**

```python
@dataclass
class Circle:
    radius: float
    color: str = "red"

circle1 = Circle(5.0)           # color defaults to "red"
circle2 = Circle(5.0, "blue")   # color is "blue"
```


### __repr__()

Auto-generated `__repr__()` returns a readable string representation showing all fields.

```python
from dataclasses import dataclass

@dataclass
class User:
    username: str
    email: str
    age: int

user = User("john_doe", "john@example.com", 30)
print(repr(user))
# User(username='john_doe', email='john@example.com', age=30)

print(user)
# User(username='john_doe', email='john@example.com', age=30)
```

The format is: `ClassName(field1=value1, field2=value2, ...)`

**Custom repr:** You can disable auto-generation and write your own:

```python
@dataclass(repr=False)
class SecretUser:
    username: str
    password: str
    
    def __repr__(self) -> str:
        return f"SecretUser(username='{self.username}', password='***hidden***')"
```


### __eq__()

Auto-generated `__eq__()` compares two dataclass instances by comparing all their fields.

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p1 = Point(3, 4)
p2 = Point(3, 4)
p3 = Point(5, 6)

print(p1 == p2)  # True (all fields match)
print(p1 == p3)  # False (fields differ)
```

Comparison works recursively for nested dataclasses:

```python
@dataclass
class Line:
    start: Point
    end: Point

line1 = Line(Point(0, 0), Point(1, 1))
line2 = Line(Point(0, 0), Point(1, 1))
line3 = Line(Point(0, 0), Point(2, 2))

print(line1 == line2)  # True
print(line1 == line3)  # False
```


***

## Field Types

### Required fields

Required fields have no default value and must be provided when creating an instance.

```python
from dataclasses import dataclass

@dataclass
class Employee:
    employee_id: int      # Required
    name: str             # Required
    department: str       # Required

# Must provide all three
emp = Employee(1001, "Alice Smith", "Engineering")

# Missing argument raises error
# emp_invalid = Employee(1001, "Alice Smith")  # TypeError!
```


### Optional fields

Optional fields have default values and can be omitted during instantiation.

```python
from dataclasses import dataclass

@dataclass
class Product:
    name: str
    price: float
    quantity: int = 0           # Optional with default
    description: str = ""       # Optional with default
    in_stock: bool = True       # Optional with default

# All these are valid
p1 = Product("Laptop", 999.99)
p2 = Product("Laptop", 999.99, 10)
p3 = Product("Laptop", 999.99, 10, "High-performance laptop")
p4 = Product("Laptop", 999.99, 10, "High-performance laptop", False)
```

Using `Optional` type hint (from `typing` module):

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class User:
    username: str
    email: str
    phone: Optional[str] = None  # Can be str or None
```

```python
user1 = User("alice", "alice@example.com")          # phone is None
user2 = User("bob", "bob@example.com", "555-1234")  # phone is "555-1234"
```


### Default values

Default values can be any literal or expression:

```python
from dataclasses import dataclass
from datetime import datetime

@dataclass
class LogEntry:
    message: str
    level: str = "INFO"
    timestamp: datetime = datetime.now()  # ⚠️ Problem! See default_factory
    retry_count: int = 0
    tags: list = []  # ⚠️ Problem! See default_factory
```

**Important:** Default values are evaluated at class definition time, not instance creation time. For mutable objects or dynamic values, use `default_factory`.

### default_factory

`default_factory` is a function called for each instance to create the default value. Essential for mutable defaults.

```python
from dataclasses import dataclass, field

@dataclass
class Task:
    title: str
    tags: list = field(default_factory=list)
    dependencies: set = field(default_factory=set)
    metadata: dict = field(default_factory=dict)
```

```python
task1 = Task("Task 1")
task2 = Task("Task 2")

task1.tags.append("important")
print(task2.tags)  # [] - Each instance has its own list!
```

**With custom factory functions:**

```python
from dataclasses import dataclass, field
from datetime import datetime

def get_current_time() -> datetime:
    return datetime.now()

@dataclass
class Event:
    name: str
    created_at: datetime = field(default_factory=get_current_time)

event1 = Event("Meeting")
event2 = Event("Conference")

print(event1.created_at)  # Different times
print(event2.created_at)  # Different times
```

**Using `字段` shortcut:**

```python
from dataclasses import dataclass, fields

# The field() function is used for default_factory
@dataclass
class ShoppingCart:
    items: list = field(default_factory=list)
    prices: dict = field(default_factory=dict)
```


***

## Type Hints

### Why type hints matter

Type hints in dataclasses:

- Enable **static type checking** with tools like `mypy`, `pyright`
- Provide **better IDE support** (autocomplete, documentation)
- Make code **more readable** and self-documenting
- Are **required** for dataclass fields (without defaults)

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str       # Type hint required
    age: int        # Type hint required
    # height: float  # ❌ Error: missing type hint
```

Type checkers catch errors before runtime:

```python
person = Person("Alice", "30")  # ❌ mypy catches: str instead of int
```


### Supported types

Dataclasses support all standard Python type hints:

**Basic types:**

```python
from dataclasses import dataclass

@dataclass
class Basics:
    name: str
    age: int
    price: float
    is_active: bool
    count: None
```

**From `typing` module:**

```python
from dataclasses import dataclass
from typing import Optional, List, Dict, Tuple, Set

@dataclass
class Advanced:
    tags: List[str]
    metadata: Dict[str, int]
    coordinates: Tuple[float, float]
    unique_ids: Set[int]
    phone: Optional[str] = None
```

**Generic types:**

```python
from dataclasses import dataclass
from typing import TypeVar, Generic

T = TypeVar('T')

@dataclass
class Stack(Generic[T]):
    items: List[T] = field(default_factory=list)
```

**Nested dataclasses:**

```python
from dataclasses import dataclass

@dataclass
class Address:
    street: str
    city: str
    zip_code: str

@dataclass
class User:
    name: str
    address: Address  # Nested dataclass
```

```python
addr = Address("123 Main St", "Hyderabad", "500001")
user = User("Charanteja", addr)
```

**Custom classes:**

```python
from dataclasses import dataclass

class Price:
    def __init__(self, amount: float, currency: str):
        self.amount = amount
        self.currency = currency

@dataclass
class Product:
    name: str
    price: Price  # Custom class as field type
```


***

## Comparing Dataclasses

### Equality behavior

By default, dataclasses use auto-generated `__eq__()` that compares all fields:

```python
from dataclasses import dataclass

@dataclass
class Item:
    name: str
    price: float

item1 = Item("Laptop", 999.99)
item2 = Item("Laptop", 999.99)
item3 = Item("Laptop", 1099.99)

print(item1 == item2)  # True (all fields equal)
print(item1 == item3)  # False (price differs)
```

Equality is **reflexive**, **symmetric**, and **transitive**:

- `item1 == item1` → True
- If `item1 == item2`, then `item2 == item1`
- If `item1 == item2` and `item2 == item3`, then `item1 == item3`

**With `eq=False`:**

```python
@dataclass(eq=False)
class NoEquality:
    name: str

obj1 = NoEquality("test")
obj2 = NoEquality("test")
print(obj1 == obj2)  # False (uses default object equality)
```


### Ordering

By default, dataclasses don't support ordering operators (`<`, `>`, `<=`, `>=`). Enable with `order=True`:

```python
from dataclasses import dataclass

@dataclass(order=True)
class Product:
    name: str
    price: float

p1 = Product("Laptop", 999.99)
p2 = Product("Phone", 499.99)
p3 = Product("Tablet", 699.99)

print(p1 < p2)   # False (999.99 > 499.99)
print(p2 < p3)   # True (499.99 < 699.99)
print(p1 > p3)   # True
```

**Ordering compares fields in definition order:**

```python
@dataclass(order=True)
class Item:
    category: str
    price: float

item1 = Item("A", 100)
item2 = Item("B", 50)

print(item1 < item2)  # True ("A" < "B", category compared first)
```

**Important:** When `order=True`, you must also provide `eq=True` (auto-enforced).

**Custom ordering:** Disable auto-ordering and implement your own:

```python
from dataclasses import dataclass

@dataclass
class Product:
    name: str
    price: float
    
    def __lt__(self, other: Product) -> bool:
        return self.price < other.price

p1 = Product("Laptop", 999.99)
p2 = Product("Phone", 499.99)

print(p1 < p2)  # False
```


***

## Dataclass Parameters

The `@dataclass` decorator accepts several parameters to control generated methods:

```python
@dataclass(init=True, repr=True, eq=True, order=False, frozen=False)
class MyClass:
    field: str
```


### init

Controls whether `__init__()` is generated (default: `True`).

```python
from dataclasses import dataclass

@dataclass(init=False)
class NoInit:
    name: str

# obj = NoInit("test")  # ❌ TypeError: NoInit() takes no arguments
```

Use when you want custom initialization:

```python
@dataclass(init=False)
class CustomInit:
    name: str
    age: int
    
    def __init__(self, name: str, birth_year: int):
        self.name = name
        self.age = 2024 - birth_year
```


### repr

Controls whether `__repr__()` is generated (default: `True`).

```python
from dataclasses import dataclass

@dataclass(repr=False)
class NoRepr:
    secret: str
    
    def __repr__(self) -> str:
        return "NoRepr(secret='***')"

obj = NoRepr("password123")
print(obj)  # NoRepr(secret='***')
```


### eq

Controls whether `__eq__()` is generated (default: `True`).

```python
from dataclasses import dataclass

@dataclass(eq=False)
class NoEquality:
    id: int

obj1 = NoEquality(1)
obj2 = NoEquality(1)
print(obj1 == obj2)  # False (uses object identity)
```


### order

Controls whether ordering methods (`__lt__`, `__le__`, `__gt__`, `__ge__`) are generated (default: `False`).

```python
from dataclasses import dataclass

@dataclass(order=True)
class Ordered:
    value: int

o1 = Ordered(10)
o2 = Ordered(20)

print(o1 < o2)   # True
print(o1 <= o2)  # True
print(o1 > o2)   # False
```

**Constraint:** `order=True` requires `eq=True` (enforced automatically).

### frozen

Makes the dataclass instance immutable (default: `False`).

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: float
    y: float

p = Point(3.0, 4.0)
print(p.x)  # 3.0

# p.x = 5.0  # ❌ FrozenError: can't set attribute
```

**Frozen dataclasses:**

- Cannot modify attributes after creation
- Are hashable (can be used in sets/dict keys)
- Raise `FrozenError` on modification attempts

```python
@dataclass(frozen=True)
class Config:
    api_key: str
    timeout: int = 30

config = Config("secret-key-123")
configs = {config}  # ✅ Can be in set (hashable)
```

**With defaults in frozen:**

```python
@dataclass(frozen=True)
class Immutable:
    name: str
    created_at: float = field(default_factory=lambda: 0.0)
```

**Note:** `frozen=True` doesn't prevent modification of mutable fields:

```python
@dataclass(frozen=True)
class MutableInFrozen:
    tags: list = field(default_factory=list)

obj = MutableInFrozen()
obj.tags.append("item")  # ✅ Works (list itself is modified, not attribute)
```


***

## Practical Examples

### User model

```python
from dataclasses import dataclass, field
from typing import Optional, List
from datetime import datetime

@dataclass
class User:
    id: int
    username: str
    email: str
    age: Optional[int] = None
    phone: Optional[str] = None
    is_active: bool = True
    tags: List[str] = field(default_factory=list)
    created_at: datetime = field(default_factory=datetime.now)
    
    def add_tag(self, tag: str) -> None:
        self.tags.append(tag)
    
    def deactivate(self) -> None:
        self.is_active = False

# Usage
user = User(
    id=1,
    username="charanteja",
    email="charanteja@example.com",
    age=25,
    tags=["python", "developer"]
)

user.add_tag("hyderabad")
print(user)
# User(id=1, username='charanteja', email='charanteja@example.com', 
#      age=25, phone=None, is_active=True, tags=['python', 'developer', 'hyderabad'], 
#      created_at=datetime.datetime(...))
```


### Product model

```python
from dataclasses import dataclass, field
from typing import List, Dict
from decimal import Decimal

@dataclass(order=True)
class Product:
    id: int
    name: str
    price: Decimal
    quantity: int = 0
    categories: List[str] = field(default_factory=list)
    attributes: Dict[str, str] = field(default_factory=dict)
    in_stock: bool = True
    
    def add_category(self, category: str) -> None:
        if category not in self.categories:
            self.categories.append(category)
    
    def add_attribute(self, key: str, value: str) -> None:
        self.attributes[key] = value
    
    def get_total_value(self) -> Decimal:
        return self.price * self.quantity

# Usage
product = Product(
    id=101,
    name="Wireless Keyboard",
    price=Decimal("49.99"),
    quantity=50,
    categories=["electronics", "computers"],
    attributes={"color": "black", "brand": "TechCorp"},
    in_stock=True
)

product.add_category("office")
print(product.get_total_value())  # 2499.50
print(product)
```


### Configuration model

```python
from dataclasses import dataclass, field
from typing import Optional, Dict
from dataclasses import field

@dataclass(frozen=True)
class DatabaseConfig:
    host: str
    port: int = 5432
    database: str = "default_db"
    username: str = "admin"
    password: Optional[str] = None
    pool_size: int = 10
    timeout: int = 30
    options: Dict[str, str] = field(default_factory=dict)

@dataclass(frozen=True)
class APIConfig:
    base_url: str
    timeout: int = 30
    retries: int = 3
    headers: Dict[str, str] = field(default_factory=dict)
    api_key: Optional[str] = None

@dataclass(frozen=True)
class ApplicationConfig:
    debug: bool = False
    log_level: str = "INFO"
    database: DatabaseConfig = field(default_factory=lambda: DatabaseConfig("localhost"))
    api: APIConfig = field(default_factory=lambda: APIConfig("https://api.example.com"))

# Usage
config = ApplicationConfig(debug=True, log_level="DEBUG")

print(config.database.host)  # localhost
print(config.api.base_url)   # https://api.example.com
print(config.debug)          # True

# config.debug = False  # ❌ FrozenError: can't set attribute
```


***

## Common Mistakes

### 1. Field order violation

```python
# ❌ Wrong: default before non-default
@dataclass
class Invalid:
    name: str = "John"
    age: int  # TypeError!
```

```python
# ✅ Correct: non-default before default
@dataclass
class Valid:
    age: int
    name: str = "John"
```


### 2. Mutable default values

```python
# ❌ Wrong: shared mutable default
@dataclass
class Bad:
    tags: list = []

obj1 = Bad()
obj2 = Bad()
obj1.tags.append("item")
print(obj2.tags)  # ['item'] - Shared!
```

```python
# ✅ Correct: use default_factory
@dataclass
class Good:
    tags: list = field(default_factory=list)
```


### 3. Missing type hints

```python
# ❌ Wrong: missing type hint
@dataclass
class Invalid:
    name = "John"  # TypeError: no type hint
```

```python
# ✅ Correct: add type hint
@dataclass
class Valid:
    name: str = "John"
```


### 4. Using `order=True` without understanding

```python
# ❌ Confusing: compares first field only
@dataclass(order=True)
class Product:
    category: str
    price: float

p1 = Product("A", 1000)
p2 = Product("B", 10)
print(p1 < p2)  # True ("A" < "B"), ignores price!
```


### 5. Modifying frozen dataclasses

```python
# ❌ Wrong: trying to modify frozen
@dataclass(frozen=True)
class Point:
    x: int
    y: int

p = Point(3, 4)
p.x = 5  # FrozenError!
```


### 6. Nested mutable in frozen

```python
# ⚠️ Trap: frozen doesn't protect nested mutables
@dataclass(frozen=True)
class Config:
    options: dict = field(default_factory=dict)

cfg = Config()
cfg.options["key"] = "value"  # ✅ Works (nested dict modified)
```


***

## Best Practices

### 1. Always use type hints

```python
# ✅ Good
@dataclass
class User:
    name: str
    age: int
    email: Optional[str] = None

# ❌ Bad
@dataclass
class User:
    name = "John"
    age = 30
```


### 2. Use `default_factory` for mutable types

```python
# ✅ Good
@dataclass
class Task:
    tags: List[str] = field(default_factory=list)
    metadata: Dict[str, str] = field(default_factory=dict)

# ❌ Bad
@dataclass
class Task:
    tags: List[str] = []
    metadata: Dict[str, str] = {}
```


### 3. Choose `frozen=True` for immutable data

```python
# ✅ Good for configuration, constants, mathematical values
@dataclass(frozen=True)
class Point:
    x: float
    y: float

@dataclass(frozen=True)
class Config:
    api_key: str
    timeout: int
```


### 4. Use `order=True` only when meaningful

```python
# ✅ Good: natural ordering exists
@dataclass(order=True)
class Product:
    price: Decimal
    name: str

# ❌ Bad: confusing ordering
@dataclass(order=True)
class User:
    name: str
    email: str
    age: int
```


### 5. Add methods for business logic

```python
# ✅ Good: dataclass with methods
@dataclass
class Rectangle:
    width: float
    height: float
    
    def area(self) -> float:
        return self.width * self.height
    
    def perimeter(self) -> float:
        return 2 * (self.width + self.height)
```


### 6. Use `__post_init__` for validation

```python
from dataclasses import dataclass

@dataclass
class User:
    username: str
    age: int
    
    def __post_init__(self) -> None:
        if len(self.username) < 3:
            raise ValueError("Username must be at least 3 characters")
        if self.age < 0:
            raise ValueError("Age cannot be negative")
```


### 7. Prefer dataclasses over dicts for structured data

```python
# ✅ Good: type-safe, readable
@dataclass
class Point:
    x: float
    y: float

point = Point(3.0, 4.0)
print(point.x)  # Clear attribute access

# ❌ Bad: error-prone
point_dict = {"x": 3.0, "y": 4.0}
print(point_dict["x"])  # No type safety
```


***

## Exercises

### Exercise 1: Basic Dataclass

Create a dataclass `Book` with fields: `title` (str), `author` (str), `pages` (int), and `isbn` (str, optional with default "").

### Exercise 2: Default Factory

Create a dataclass `Task` with fields: `title` (str), `priority` (int, default 1), and `tags` (List[str], use `default_factory`).

### Exercise 3: Frozen Dataclass

Create a frozen dataclass `Coordinate` with `latitude` (float) and `longitude` (float). Add a method `distance_from_origin()` that returns the distance.

### Exercise 4: Ordering

Create an ordered dataclass `Product` with `name` (str) and `price` (Decimal). Create 3 products and sort them by price.

### Exercise 5: Nested Dataclasses

Create `Address` dataclass (street, city, zip_code) and `User` dataclass (name, email, address). Create a user with an address.

### Exercise 6: Validation with `__post_init__`

Create a dataclass `Email` with `email` (str). Add `__post_init__` to validate the email contains "@".

### Exercise 7: Custom Methods

Create a dataclass `Rectangle` with `width` and `height`. Add methods: `area()`, `perimeter()`, and `is_square()`.

### Exercise 8: Optional Fields

Create a dataclass `Employee` with `employee_id` (int), `name` (str), `department` (str), `salary` (Optional[float] = None), and `phone` (Optional[str] = None).

***

## Interview Questions

### Question 1: What are dataclasses and when should you use them?

**Expected answer:** Dataclasses automatically generate common methods (`__init__`, `__repr__`, `__eq__`) for data-holding classes. Use them for simple data containers instead of writing boilerplate code. Avoid them for classes with complex behavior.

### Question 2: Explain the field ordering rule in dataclasses.

**Expected answer:** Fields without defaults must come before fields with defaults. This is required because Python's `__init__` parameters must follow this order.

### Question 3: Why use `default_factory` instead of mutable defaults?

**Expected answer:** Mutable defaults like `[]` are shared across all instances. `default_factory` creates a new object for each instance, preventing unintended sharing.

### Question 4: What does `frozen=True` do? What are its limitations?

**Expected answer:** `frozen=True` makes instances immutable (raises `FrozenError` on modification). Limitation: It doesn't prevent modification of nested mutable objects.

### Question 5: How does `order=True` work? What are its requirements?

**Expected answer:** `order=True` generates `__lt__`, `__le__`, `__gt__`, `__ge__` methods that compare fields in definition order. Requirement: Must have `eq=True` (auto-enforced).

### Question 6: When would you set `init=False` or `eq=False`?

**Expected answer:**

- `init=False`: When you need custom initialization logic
- `eq=False`: When equality should use object identity instead of field comparison


### Question 7: What is `__post_init__` and when would you use it?

**Expected answer:** `__post_init__` is called after auto-generated `__init__`. Use it for validation, computed fields, or side effects that depend on initialized fields.

### Question 8: Compare dataclasses vs regular classes vs dicts.

**Expected answer:**

- **Regular classes**: Full control, but boilerplate
- **Dicts**: Flexible, no type safety
- **Dataclasses**: Middle ground - type-safe, minimal boilerplate, auto methods


### Question 9: How do you make a dataclass hashable?

**Expected answer:** Use `frozen=True` (makes it immutable and auto-hashable). Regular dataclasses are not hashable by default.

### Question 10: What happens when you compare dataclasses with nested dataclasses?

**Expected answer:** Comparison is recursive - nested dataclasses are compared by their fields. `__eq__` compares all fields including nested ones.

***

## Summary

Python dataclasses (introduced in **Python 3.7** via **PEP 557**) are a powerful feature that eliminates boilerplate code for data-holding classes. The `@dataclass` decorator automatically generates `__init__()`, `__repr__()`, and `__eq__()` methods, letting you define classes with just field declarations and type hints.

**Key takeaways:**

- **Always use type hints** for all fields (required by dataclasses)
- **Use `default_factory`** for mutable defaults (`list`, `dict`, `set`)
- **Field order matters**: non-default fields before default fields
- **`frozen=True`** creates immutable instances (hashable, safe for constants)
- **`order=True`** enables comparison operators (`<`, `>`, etc.)
- **`__post_init__`** allows validation and post-initialization logic

Dataclasses are ideal for **models, configurations, DTOs, and mathematical values** where you need type safety without boilerplate. They bridge the gap between dictionaries (flexible but unsafe) and regular classes (safe but verbose).

**Next steps:** Part 2 will cover advanced topics like `field()` metadata, custom transforms, inheritance, and integration with serialization libraries.

***

*Guide created for Python developers learning dataclasses from fundamentals to advanced patterns.*

