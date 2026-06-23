<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Constructors — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What is a Constructor?](#what-is-a-constructor)
    - [Why Constructors Exist](#why-constructors-exist)
    - [Object Initialization](#object-initialization)
    - [Constructor vs Method](#constructor-vs-method)
2. [The `__init__()` Method](#the-init-method)
    - [Purpose](#purpose)
    - [Syntax](#syntax)
    - [Parameters](#parameters)
    - [The `self` Parameter](#the-self-parameter)
3. [Creating Objects](#creating-objects)
    - [Object Creation Process](#object-creation-process)
    - [Constructor Invocation](#constructor-invocation)
4. [Instance Attributes](#instance-attributes)
    - [Initializing Attributes](#initializing-attributes)
    - [Dynamic Attribute Creation](#dynamic-attribute-creation)
5. [Constructor Parameters](#constructor-parameters)
    - [Positional Arguments](#positional-arguments)
    - [Keyword Arguments](#keyword-arguments)
    - [Default Arguments](#default-arguments)
    - [Variable-Length Arguments](#variable-length-arguments)
6. [Multiple Constructors](#multiple-constructors)
    - [Constructor Overloading Alternatives](#constructor-overloading-alternatives)
    - [Default Parameters](#default-parameters)
    - [Class Methods as Alternative Constructors](#class-methods-as-alternative-constructors)
7. [Common Patterns](#common-patterns)
    - [Configuration Objects](#configuration-objects)
    - [Data Models](#data-models)
    - [User Objects](#user-objects)
8. [Common Mistakes](#common-mistakes)
9. [Best Practices](#best-practices)
10. [Exercises](#exercises)
11. [Interview Questions](#interview-questions)
12. [Summary](#summary)

***

## Introduction

### What is a Constructor?

A **constructor** is a special method that automatically runs when you create a new object (instance) of a class. It initializes the object's state by setting up instance attributes and preparing the object for use.

In Python, the constructor is the `__init__()` method. When you call a class like `MyClass()`, Python:

1. Creates a new empty object
2. Calls `__init__()` on that object
3. Returns the initialized object
```python
class Person:
    def __init__(self, name):
        self.name = name

person = Person("Alice")  # __init__() runs automatically
print(person.name)  # Output: Alice
```


### Why Constructors Exist

Constructors exist to ensure objects are **properly initialized** before use. Without constructors:

- Objects might have undefined or random attribute values
- Code would need manual initialization after every object creation
- Objects could be used in an invalid state
- Code would be more error-prone and harder to read

```python
# Without constructor (bad practice)
class Person:
    pass

person = Person()
person.name = "Alice"  # Must initialize manually
person.age = 30        # Could forget to set this!

# With constructor (good practice)
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

person = Person("Alice", 30)  # Always initialized correctly
```


### Object Initialization

**Object initialization** is the process of setting up an object's initial state. This includes:

- Setting instance attributes to specific values
- Validating input parameters
- Establishing relationships with other objects
- Setting default values for optional attributes
- Performing any setup required for the object to function

```python
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        # Validation
        if initial_balance < 0:
            raise ValueError("Initial balance cannot be negative")
        
        # Initialize attributes
        self.owner = owner
        self.balance = initial_balance
        self.transactions = []
        
        # Setup
        self.transactions.append({
            'type': 'open',
            'amount': initial_balance,
            'date': '2024-01-01'
        })

account = BankAccount("Alice", 1000)
print(account.balance)  # Output: 1000
print(account.transactions)  # Shows opening transaction
```


### Constructor vs Method

| Aspect | Constructor | Method |
| :-- | :-- | :-- |
| **Name** | Always `__init__()` | Any valid name (e.g., `calculate()`, `update()`) |
| **When called** | Automatically during object creation | Manually when explicitly called |
| **Purpose** | Initialize object state | Perform actions on object |
| **Return value** | Always returns the new object (implicitly) | Returns whatever the method returns |
| **Invocation** | `MyClass()` | `object.method()` |

```python
class Calculator:
    # Constructor - initializes the object
    def __init__(self, initial_value=0):
        self.value = initial_value
    
    # Method - performs an action
    def add(self, number):
        self.value += number
        return self.value
    
    # Another method
    def reset(self):
        self.value = 0

# Constructor called automatically
calc = Calculator(10)  # __init__() runs

# Methods called manually
calc.add(5)   # Returns 15
calc.reset()  # Returns None, sets value to 0
```


***

## The `__init__()` Method

### Purpose

The `__init__()` method serves as Python's constructor with these key purposes:

1. **Initialize instance attributes** - Set up the object's data
2. **Validate inputs** - Check that parameters are valid
3. **Set default values** - Provide defaults for optional attributes
4. **Establish object state** - Ensure object is ready for use
5. **Perform setup operations** - Initialize resources, connections, etc.
```python
class Product:
    def __init__(self, name, price, quantity=0):
        # Validation
        if price < 0:
            raise ValueError("Price cannot be negative")
        
        # Initialize attributes
        self.name = name
        self.price = price
        self.quantity = quantity
        
        # Setup - calculate initial total
        self.total_value = price * quantity
```


### Syntax

The standard syntax for `__init__()` is:

```python
def __init__(self, param1, param2, ...):
    self.attribute1 = param1
    self.attribute2 = param2
    # ... more initialization
```

**Key syntax rules:**

- Must be named exactly `__init__` (double underscores before and after)
- Must be defined inside a class
- First parameter is always `self`
- No return statement needed (implicitly returns `None`)
- Can have any number of parameters after `self`

```python
class Example:
    # Correct syntax
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    # Incorrect syntax (wrong name)
    def init(self, name):
        self.name = name
    
    # Incorrect syntax (missing self)
    def __init__(name):
        self.name = name  # Error! 'self' not defined
```


### Parameters

`__init__()` parameters define what information is required to create an object:

- **First parameter**: Always `self` (the object being created)
- **Additional parameters**: Any values needed for initialization
- **Types**: Can accept any Python type (strings, numbers, lists, objects, etc.)
- **Defaults**: Can have default values for optional parameters

```python
class Book:
    def __init__(self, title, author, pages=None, isbn=None):
        self.title = title
        self.author = author
        self.pages = pages
        self.isbn = isbn
        self.reading_progress = 0

# Using required parameters only
book1 = Book("1984", "George Orwell")

# Using all parameters
book2 = Book("1984", "George Orwell", pages=328, isbn="9780451524935")
```


### The `self` Parameter

**`self`** represents the **instance of the class** being created. It's the first parameter in `__init__()` and all instance methods.

**What `self` does:**

- Refers to the specific object being created
- Allows access to the object's attributes and methods
- Connects attributes to the instance

**Important rules:**

- `self` is automatically passed by Python (you don't pass it when calling)
- Must be the first parameter in `__init__()`
- Use `self.attribute_name` to create/access instance attributes

```python
class Person:
    def __init__(self, name):
        # self refers to the new object being created
        self.name = name  # Create attribute 'name' on this object
        self.age = None   # Initialize with default value
        self.friends = [] # Initialize empty list
    
    def greet(self):
        # self refers to the object calling the method
        return f"Hi, I'm {self.name}"

# Creating objects
person1 = Person("Alice")  # self = the new Alice object
person2 = Person("Bob")    # self = the new Bob object

print(person1.name)  # Output: Alice
print(person2.name)  # Output: Bob
```

**Why `self` is explicit:**

Python makes `self` explicit (unlike JavaScript's implicit `this`) for clarity:

```python
class Counter:
    def __init__(self):
        self.count = 0
    
    def increment(self):
        self.count += 1  # Clear which object's count we're modifying
        return self.count

counter = Counter()
counter.increment()  # Explicitly calling on 'counter' object
```


***

## Creating Objects

### Object Creation Process

Object creation in Python follows these steps:

1. **Class call** - You call the class like a function: `MyClass()`
2. **New object** - Python creates a new empty object of that class
3. **Constructor call** - Python automatically calls `__init__()` on the new object
4. **Initialization** - `__init__()` sets up the object's attributes
5. **Return** - Python returns the initialized object
```python
class Dog:
    def __init__(self, name, breed):
        print(f"Creating dog: {name}")
        self.name = name
        self.breed = breed
        print(f"Dog {name} is ready!")

# Step-by-step object creation
print("Starting object creation...")
my_dog = Dog("Buddy", "Golden Retriever")
print(f"Object created: {my_dog}")
print(f"Dog name: {my_dog.name}")
```

**Output:**

```
Starting object creation...
Creating dog: Buddy
Dog Buddy is ready!
Object created: <Dog object at 0x...>
Dog name: Buddy
```


### Constructor Invocation

The constructor is **automatically invoked** when you create an object. You don't call `__init__()` directly.

```python
class Car:
    def __init__(self, make, model):
        self.make = make
        self.model = model
        print(f"Car {make} {model} initialized")

# Constructor invoked automatically
car1 = Car("Toyota", "Camry")  # __init__() runs here
car2 = Car("Honda", "Civic")   # __init__() runs here

# WRONG: Don't call __init__() directly
# car1.__init__("Ford", "F-150")  # Avoid this!
```

**When constructor is called:**


| Action | Constructor Called? |
| :-- | :-- |
| `obj = MyClass()` | ✅ Yes |
| `obj = MyClass(arg1, arg2)` | ✅ Yes |
| `obj.__init__()` | ✅ Yes (but avoid this) |
| `obj.method()` | ❌ No |
| `class_attribute = MyClass` | ❌ No |

```python
class Example:
    def __init__(self):
        print("Constructor called!")
    
    def method(self):
        print("Method called!")

# Constructor called
e = Example()  # Output: "Constructor called!"

# Constructor NOT called
e.method()     # Output: "Method called!"

# Accessing class (not instance) - no constructor
Example        # No output
```

**Multiple objects, multiple invocations:**

Each object creation invokes the constructor separately:

```python
class User:
    def __init__(self, username):
        self.username = username
        self.id = hash(username)  # Unique ID per object

# Constructor called 3 times
users = []
for i in range(3):
    user = User(f"user{i}")
    users.append(user)
    print(f"Created: {user.username} (ID: {user.id})")
```


***

## Instance Attributes

### Initializing Attributes

**Instance attributes** are variables that belong to a specific object. The constructor is the primary place to initialize them.

**How to initialize:**

- Use `self.attribute_name = value` inside `__init__()`
- Each object gets its own copy of these attributes
- Attributes are accessible after object creation

```python
class Student:
    def __init__(self, name, student_id, grade):
        # Initialize instance attributes
        self.name = name
        self.student_id = student_id
        self.grade = grade
        self.subjects = []
        self.attendance = 0

# Creating students with different attributes
student1 = Student("Alice", 101, 10)
student2 = Student("Bob", 102, 11)

# Each has independent attributes
print(student1.name)    # Output: Alice
print(student2.name)    # Output: Bob
print(student1.grade)   # Output: 10
print(student2.grade)   # Output: 11
```

**Attribute initialization patterns:**


| Pattern | Example | Use Case |
| :-- | :-- | :-- |
| **Direct assignment** | `self.name = name` | Required parameters |
| **Default value** | `self.count = 0` | Optional attributes |
| **Computed value** | `self.total = price * qty` | Calculated attributes |
| **Empty container** | `self.items = []` | Lists/dicts to populate later |
| **None placeholder** | `self.data = None` | Attributes set later |

```python
class Product:
    def __init__(self, name, price, quantity=0):
        # Direct assignment
        self.name = name
        self.price = price
        
        # Default value
        self.quantity = quantity
        
        # Computed value
        self.total_value = price * quantity
        
        # Empty container
        self.tags = []
        
        # None placeholder
        self.discount = None
```


### Dynamic Attribute Creation

Python allows **dynamic attribute creation** - you can add attributes outside `__init__()`, though this is less common.

```python
class Person:
    def __init__(self, name):
        self.name = name

# Create object
person = Person("Alice")

# Dynamic attribute creation (after initialization)
person.age = 30          # Add 'age' attribute
person.city = "Hyderabad"  # Add 'city' attribute
person.hobbies = ["reading", "coding"]  # Add list attribute

print(person.name)   # Output: Alice
print(person.age)    # Output: 30
print(person.city)   # Output: Hyderabad
```

**Why prefer initialization in `__init__()`?**


| Aspect | In `__init__()` | Dynamic (outside) |
| :-- | :-- | :-- |
| ** clarity** | ✅ All attributes visible | ❌ Scattered throughout code |
| **Safety** | ✅ Always initialized | ❌ May be missing |
| **Documentation** | ✅ Self-documenting | ❌ Hard to find |
| **Debugging** | ✅ Easy to trace | ❌ Hard to track |

```python
# BAD: Dynamic attributes scattered
class BadExample:
    def __init__(self, name):
        self.name = name
    
    def set_age(self, age):
        self.age = age  # Dynamic!
    
    def set_city(self, city):
        self.city = city  # Dynamic!

# GOOD: All attributes in __init__
class GoodExample:
    def __init__(self, name, age=None, city=None):
        self.name = name
        self.age = age
        self.city = city
```

**Checking for attributes:**

```python
class Example:
    def __init__(self, name):
        self.name = name

obj = Example("test")

# Check if attribute exists
print(hasattr(obj, 'name'))    # Output: True
print(hasattr(obj, 'age'))     # Output: False

# Get attribute safely
age = getattr(obj, 'age', 0)   # Returns 0 if 'age' doesn't exist
print(age)  # Output: 0
```


***

## Constructor Parameters

### Positional Arguments

**Positional arguments** are passed in order, matching the parameter order in `__init__()`.

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

# Positional arguments (order matters)
rect1 = Rectangle(10, 20)  # width=10, height=20
rect2 = Rectangle(5, 15)   # width=5, height=15

print(rect1.width)  # Output: 10
print(rect1.height) # Output: 20
```

**Common mistakes with positional arguments:**

```python
class Person:
    def __init__(self, name, age, email):
        self.name = name
        self.age = age
        self.email = email

# WRONG: Wrong order
person = Person(30, "Alice", "alice@example.com")  
# name=30 (wrong!), age="Alice" (wrong!), email="alice@example.com"

# RIGHT: Correct order
person = Person("Alice", 30, "alice@example.com")
```


### Keyword Arguments

**Keyword arguments** specify parameter names explicitly, making code clearer and allowing flexible ordering.

```python
class Employee:
    def __init__(self, name, employee_id, department, salary):
        self.name = name
        self.employee_id = employee_id
        self.department = department
        self.salary = salary

# Keyword arguments (explicit and clear)
emp1 = Employee(
    name="Alice",
    employee_id=1001,
    department="Engineering",
    salary=75000
)

# Mixed positional and keyword
emp2 = Employee("Bob", 1002, department="Marketing", salary=65000)

# Different order (still works!)
emp3 = Employee(
    salary=80000,
    name="Charlie",
    employee_id=1003,
    department="Sales"
)
```

**Advantages of keyword arguments:**


| Advantage | Example |
| :-- | :-- |
| **Clarity** | `Employee(name="Alice", ...)` vs `Employee("Alice", ...)` |
| **Order flexibility** | Can pass parameters in any order |
| **Self-documenting** | Parameter names visible in code |
| **Avoids errors** | Less likely to mix up order |

```python
class Configuration:
    def __init__(self, host, port, timeout, debug):
        self.host = host
        self.port = port
        self.timeout = timeout
        self.debug = debug

# Clear with keyword arguments
config = Configuration(
    host="localhost",
    port=8080,
    timeout=30,
    debug=True
)
```


### Default Arguments

**Default arguments** provide fallback values when parameters aren't specified. Parameters with defaults must come after required parameters.

```python
class User:
    def __init__(self, username, email, role="user", active=True):
        self.username = username
        self.email = email
        self.role = role          # Default: "user"
        self.active = active      # Default: True

# Using defaults
user1 = User("alice", "alice@example.com")
# role="user", active=True (defaults)

# Overriding defaults
user2 = User("bob", "bob@example.com", role="admin", active=False)
# role="admin", active=False (overridden)

print(user1.role)   # Output: user
print(user2.role)   # Output: admin
```

**Default value rules:**

```python
# CORRECT: Defaults after required parameters
class Correct:
    def __init__(self, required, optional="default"):
        self.required = required
        self.optional = optional

# WRONG: Defaults before required parameters (SyntaxError)
class Incorrect:
    def __init__(self, optional="default", required):
        # SyntaxError: non-default argument follows default argument
        self.optional = optional
        self.required = required
```

**Common default values:**


| Type | Default | Use Case |
| :-- | :-- | :-- |
| `None` | `None` | Optional attributes |
| Boolean | `True` / `False` | Flags and switches |
| Number | `0` | Counters, amounts |
| String | `""` | Empty text |
| List | `[]` | Collections |
| Dict | `{}` | Mappings |

```python
class ShoppingCart:
    def __init__(self, customer_id, items=None, discount=0, currency="USD"):
        self.customer_id = customer_id
        self.items = items if items is not None else []  # Avoid [] default!
        self.discount = discount
        self.currency = currency
```

**⚠️ Important: Avoid mutable defaults!**

```python
# WRONG: Mutable default (shared across instances!)
class BadExample:
    def __init__(self, name, items=[]):  # Dangerous!
        self.name = name
        self.items = items

bad1 = BadExample("item1")
bad2 = BadExample("item2")
bad1.items.append("apple")

print(bad2.items)  # Output: ['apple'] - Shared!

# RIGHT: Use None and create inside __init__
class GoodExample:
    def __init__(self, name, items=None):
        self.name = name
        self.items = items if items is not None else []

good1 = GoodExample("item1")
good2 = GoodExample("item2")
good1.items.append("apple")

print(good2.items)  # Output: [] - Independent!
```


### Variable-Length Arguments

**Variable-length arguments** allow constructors to accept flexible numbers of parameters.

#### `*args` (Positional)

Accepts any number of positional arguments as a tuple:

```python
class TaggedObject:
    def __init__(self, name, *tags):
        self.name = name
        self.tags = tags

# Any number of tags
obj1 = TaggedObject("file1")
obj2 = TaggedObject("file2", "python", "code")
obj3 = TaggedObject("file3", "python", "code", "tutorial", "beginner")

print(obj1.tags)  # Output: ()
print(obj2.tags)  # Output: ('python', 'code')
print(obj3.tags)  # Output: ('python', 'code', 'tutorial', 'beginner')
```


#### `**kwargs` (Keyword)

Accepts any number of keyword arguments as a dictionary:

```python
class DynamicConfig:
    def __init__(self, name, **options):
        self.name = name
        self.options = options

# Any number of options
config1 = DynamicConfig("app1")
config2 = DynamicConfig("app2", port=8080, debug=True)
config3 = DynamicConfig("app3", port=3000, debug=False, timeout=30, host="localhost")

print(config1.options)  # Output: {}
print(config2.options)  # Output: {'port': 8080, 'debug': True}
print(config3.options)  # Output: {'port': 3000, 'debug': False, 'timeout': 30, 'host': 'localhost'}
```


#### Combined: `*args` and `**kwargs`

```python
class FlexibleClass:
    def __init__(self, required, *args, **kwargs):
        self.required = required
        self.args = args
        self.kwargs = kwargs

obj = FlexibleClass(
    "value",
    "extra1", "extra2",
    key1="a", key2="b"
)

print(obj.required)   # Output: value
print(obj.args)       # Output: ('extra1', 'extra2')
print(obj.kwargs)     # Output: {'key1': 'a', 'key2': 'b'}
```


#### Combined with defaults

```python
class MixedParams:
    def __init__(self, required, default="default", *args, **kwargs):
        self.required = required
        self.default = default
        self.args = args
        self.kwargs = kwargs

obj = MixedParams(
    "req",
    "mydefault",
    "arg1", "arg2",
    kw1="x", kw2="y"
)
```

**Best practices for variable-length arguments:**

```python
# GOOD: Named parameters are clearer
class GoodStyle:
    def __init__(self, name, tags=None, **options):
        self.name = name
        self.tags = tags if tags is not None else []
        self.options = options

# Usage
obj = GoodStyle("file", tags=["python", "code"], port=8080)

# VS BAD: Too many *args (hard to understand)
class BadStyle:
    def __init__(self, *args):
        self.name = args[0]
        self.tags = args[1] if len(args) > 1 else []
        self.port = args[2] if len(args) > 2 else None
```


***

## Multiple Constructors

### Constructor Overloading Alternatives

Python **does not support** traditional constructor overloading (multiple `__init__()` methods with different parameters). If you define multiple `__init__()` methods, only the last one works.

```python
# WRONG: Only last __init__ works
class Person:
    def __init__(self, name):
        self.name = name
    
    def __init__(self, name, age):  # Replaces the first one!
        self.name = name
        self.age = age

# Both calls use the second __init__
p1 = Person("Alice")        # Error! Missing 'age'
p2 = Person("Bob", 30)      # Works
```

**Python alternatives for multiple constructors:**

1. Default parameters
2. `*args` and `**kwargs`
3. Class methods as alternative constructors
4. Type checking with unified signature

### Default Parameters

Use **default parameters** to create flexible constructors:

```python
class Person:
    def __init__(self, name, age=None, email=None):
        self.name = name
        self.age = age
        self.email = email

# Multiple "constructor" styles
person1 = Person("Alice")              # Only name
person2 = Person("Bob", 30)            # Name + age
person3 = Person("Charlie", 25, "c@example.com")  # All parameters
```


### Class Methods as Alternative Constructors

**Class methods** (`@classmethod`) are the best way to create alternative constructors. They return new instances and can have different signatures.

```python
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day
    
    @classmethod
    def from_string(cls, date_string):
        """Create Date from 'YYYY-MM-DD' string"""
        year, month, day = map(int, date_string.split('-'))
        return cls(year, month, day)
    
    @classmethod
    def from_timestamp(cls, timestamp):
        """Create Date from Unix timestamp"""
        from datetime import datetime
        dt = datetime.fromtimestamp(timestamp)
        return cls(dt.year, dt.month, dt.day)
    
    @classmethod
    def today(cls):
        """Create Date from current date"""
        from datetime import date
        today = date.today()
        return cls(today.year, today.month, today.day)

# Multiple construction styles
date1 = Date(2024, 1, 15)                 # Direct constructor
date2 = Date.from_string("2024-01-15")    # From string
date3 = Date.from_timestamp(1705276800)   # From timestamp
date4 = Date.today()                      # Current date

print(date1.year)  # Output: 2024
print(date2.year)  # Output: 2024
```

**Why use `@classmethod`?**


| Reason | Explanation |
| :-- | :-- |
| **`cls` parameter** | Receives the class, not instance |
| **Returns instance** | Calls `cls()` to create new object |
| **Inheritance support** | Works correctly with subclasses |
| **Clear intent** | Named methods show alternative construction |

```python
class MyBase:
    def __init__(self, value):
        self.value = value
    
    @classmethod
    def create_double(cls, value):
        return cls(value * 2)

class MySubclass(MyBase):
    def custom_method(self):
        return f"Custom: {self.value}"

# Inheritance works correctly
obj1 = MyBase.create_double(5)   # Returns MyBase instance
obj2 = MySubclass.create_double(5)  # Returns MySubclass instance

print(type(obj1))  # Output: <class 'MyBase'>
print(type(obj2))  # Output: <class 'MySubclass'>
print(obj2.custom_method())  # Output: Custom: 10
```

**Common alternative constructor patterns:**

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    # From Cartesian coordinates
    @classmethod
    def from_cartesian(cls, x, y):
        return cls(x, y)
    
    # From polar coordinates
    @classmethod
    def from_polar(cls, radius, angle):
        import math
        x = radius * math.cos(angle)
        y = radius * math.sin(angle)
        return cls(x, y)
    
    # Origin point
    @classmethod
    def origin(cls):
        return cls(0, 0)
    
    # From string "x,y"
    @classmethod
    def from_string(cls, string):
        x, y = map(float, string.split(','))
        return cls(x, y)

# Multiple construction styles
p1 = Point(3, 4)
p2 = Point.from_cartesian(3, 4)
p3 = Point.from_polar(5, 0.927)  # radius=5, angle≈53°
p4 = Point.origin()
p5 = Point.from_string("3,4")
```


***

## Common Patterns

### Configuration Objects

Configuration objects store settings with defaults:

```python
class DatabaseConfig:
    def __init__(self, host="localhost", port=5432, database="mydb", 
                 user="admin", password=None, pool_size=5):
        self.host = host
        self.port = port
        self.database = database
        self.user = user
        self.password = password
        self.pool_size = pool_size
    
    @classmethod
    def from_dict(cls, config_dict):
        """Create from dictionary"""
        return cls(**config_dict)
    
    @classmethod
    def production(cls, database):
        """Production configuration"""
        return cls(
            host="prod-db.example.com",
            port=5432,
            database=database,
            user="prod_user",
            password="secret",
            pool_size=20
        )
    
    def to_dict(self):
        """Convert to dictionary"""
        return {
            'host': self.host,
            'port': self.port,
            'database': self.database,
            'user': self.user,
            'password': self.password,
            'pool_size': self.pool_size
        }

# Usage
config1 = DatabaseConfig()  # Defaults
config2 = DatabaseConfig(host="remote.db.com", port=3306)  # Custom
config3 = DatabaseConfig.from_dict({'host': 'api.db.com', 'database': 'api'})
config4 = DatabaseConfig.production('main_db')

print(config1.host)   # Output: localhost
print(config4.host)   # Output: prod-db.example.com
```


### Data Models

Data models represent structured data:

```python
class Product:
    def __init__(self, id, name, price, category, quantity=0, active=True):
        self.id = id
        self.name = name
        self.price = price
        self.category = category
        self.quantity = quantity
        self.active = active
        self.created_at = None
        self.updated_at = None
    
    def __repr__(self):
        return f"Product(id={self.id}, name='{self.name}', price={self.price})"
    
    @property
    def total_value(self):
        """Computed attribute"""
        return self.price * self.quantity
    
    def activate(self):
        self.active = True
        self.updated_at = "2024-01-15"
    
    def deactivate(self):
        self.active = False
        self.updated_at = "2024-01-15"

# Usage
product1 = Product(1, "Laptop", 999.99, "Electronics", quantity=10)
product2 = Product(2, "Book", 19.99, "Education", active=False)

print(product1)  # Output: Product(id=1, name='Laptop', price=999.99)
print(product1.total_value)  # Output: 9999.9
product1.activate()
```


### User Objects

User objects model application users:

```python
from datetime import datetime
import uuid

class User:
    def __init__(self, username, email, password_hash, 
                 first_name=None, last_name=None, is_admin=False):
        self.id = str(uuid.uuid4())
        self.username = username
        self.email = email
        self.password_hash = password_hash
        self.first_name = first_name
        self.last_name = last_name
        self.is_admin = is_admin
        self.is_active = True
        self.created_at = datetime.now()
        self.updated_at = datetime.now()
        self.profile_picture = None
        self.bio = None
    
    @property
    def full_name(self):
        """Computed full name"""
        if self.first_name and self.last_name:
            return f"{self.first_name} {self.last_name}"
        return self.username
    
    @classmethod
    def from_registration(cls, username, email, password, first_name=None, last_name=None):
        """Create from registration form"""
        password_hash = self.hash_password(password)  # Simplified
        return cls(username, email, password_hash, first_name, last_name)
    
    @staticmethod
    def hash_password(password):
        """Hash password (simplified)"""
        return f"hashed_{password}"
    
    def update_profile(self, first_name=None, last_name=None, bio=None):
        """Update user profile"""
        if first_name:
            self.first_name = first_name
        if last_name:
            self.last_name = last_name
        if bio:
            self.bio = bio
        self.updated_at = datetime.now()
    
    def __repr__(self):
        return f"User(id={self.id}, username='{self.username}', email='{self.email}')"

# Usage
user1 = User("alice", "alice@example.com", "hash123", "Alice", "Smith")
user2 = User("bob", "bob@example.com", "hash456", is_admin=True)

print(user1.full_name)  # Output: Alice Smith
print(user2.full_name)  # Output: bob
user1.update_profile(bio="Software developer")
```


***

## Common Mistakes

### 1. Forcing `self` as First Parameter

```python
# WRONG
class Person:
    def __init__(name, age):  # Missing 'self'!
        self.name = name  # Error: 'self' not defined
        self.age = age

# RIGHT
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
```


### 2. Calling `__init__()` Directly

```python
# WRONG - Don't call __init__ directly
class Car:
    def __init__(self, model):
        self.model = model

car = Car("Toyota")
car.__init__("Honda")  # Avoid this!

# RIGHT - Create new object
car = Car("Toyota")
car = Car("Honda")  # Or update attributes
car.model = "Honda"
```


### 3. Returning Values from `__init__()`

```python
# WRONG - __init__ shouldn return values
class Bad:
    def __init__(self, value):
        self.value = value
        return self.value  # Error!

# RIGHT - __init__ returns None (implicitly)
class Good:
    def __init__(self, value):
        self.value = value
        # No return statement
```


### 4. Using Mutable Default Arguments

```python
# WRONG - Shared list across instances
class Bad:
    def __init__(self, name, items=[]):
        self.name = name
        self.items = items

b1 = Bad("item1")
b2 = Bad("item2")
b1.items.append("apple")
print(b2.items)  # Output: ['apple'] - Shared!

# RIGHT - Use None default
class Good:
    def __init__(self, name, items=None):
        self.name = name
        self.items = items if items is not None else []

g1 = Good("item1")
g2 = Good("item2")
g1.items.append("apple")
print(g2.items)  # Output: [] - Independent!
```


### 5. Missing Required Parameters

```python
# WRONG - Calling with wrong number of arguments
class Person:
    def __init__(self, name, age, email):
        self.name = name
        self.age = age
        self.email = email

p = Person("Alice")  # Error! Missing 'age' and 'email'

# RIGHT - Provide all required parameters
p = Person("Alice", 30, "alice@example.com")
```


### 6. Attribute Name Confusion

```python
# WRONG - Using wrong attribute name
class Product:
    def __init__(self, name, price):
        self.product_name = name  # Different name!
        self.cost = price         # Different name!

p = Product("Laptop", 999)
print(p.name)  # Error! AttributeError

# RIGHT - Match parameter and attribute names
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price
```


### 7. Not Initializing All Attributes

```python
# WRONG - Inconsistent initialization
class User:
    def __init__(self, username):
        self.username = username
        # Missing: self.email, self.age

u = User("alice")
print(u.email)  # Error! AttributeError

# RIGHT - Initialize all attributes
class User:
    def __init__(self, username, email=None, age=None):
        self.username = username
        self.email = email
        self.age = age
```


***

## Best Practices

### 1. Initialize All Attributes in `__init__()`

```python
# GOOD - All attributes initialized
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        self.email = None
        self.address = None
```


### 2. Use Default Parameters for Optional Attributes

```python
# GOOD - Clear defaults
class Product:
    def __init__(self, name, price, quantity=0, active=True):
        self.name = name
        self.price = price
        self.quantity = quantity
        self.active = active
```


### 3. Validate Inputs in Constructor

```python
# GOOD - Input validation
class BankAccount:
    def __init__(self, owner, initial_balance=0):
        if initial_balance < 0:
            raise ValueError("Initial balance cannot be negative")
        if not owner:
            raise ValueError("Owner name cannot be empty")
        
        self.owner = owner
        self.balance = initial_balance
```


### 4. Use `@classmethod` for Alternative Constructors

```python
# GOOD - Clear alternative constructors
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day
    
    @classmethod
    def from_string(cls, date_string):
        year, month, day = map(int, date_string.split('-'))
        return cls(year, month, day)
```


### 5. Avoid Mutable Default Arguments

```python
# GOOD - Use None for mutable defaults
class ShoppingCart:
    def __init__(self, customer_id, items=None):
        self.customer_id = customer_id
        self.items = items if items is not None else []
```


### 6. Keep Constructors Simple

```python
# GOOD - Simple constructor
class User:
    def __init__(self, username, email):
        self.username = username
        self.email = email

# BAD - Complex logic in constructor
class User:
    def __init__(self, username, email):
        self.username = username
        self.email = email
        self.db = Database.connect()  # Network call!
        self.cache = Cache()
        self.validate_user()
        self.send_welcome_email()
        self.log_creation()
```


### 7. Document Constructor Parameters

```python
# GOOD - Clear documentation
class APIClient:
    def __init__(self, base_url, timeout=30, retry_count=3):
        """
        Initialize API client.
        
        Args:
            base_url (str): Base URL of the API
            timeout (int): Request timeout in seconds (default: 30)
            retry_count (int): Number of retry attempts (default: 3)
        """
        self.base_url = base_url
        self.timeout = timeout
        self.retry_count = retry_count
```


### 8. Use Type Hints

```python
# GOOD - Type hints
from typing import Optional, List

class Person:
    def __init__(
        self, 
        name: str, 
        age: int, 
        email: Optional[str] = None,
        hobbies: Optional[List[str]] = None
    ):
        self.name = name
        self.age = age
        self.email = email
        self.hobbies = hobbies if hobbies is not None else []
```


***

## Exercises

### Exercise 1: Basic Class

Create a `Book` class with:

- Attributes: `title`, `author`, `pages`, `isbn`
- Constructor that requires `title` and `author`
- `pages` and `isbn` should be optional (default to `None`)

```python
# Your code here
class Book:
    def __init__(self, title, author, pages=None, isbn=None):
        self.title = title
        self.author = author
        self.pages = pages
        self.isbn = isbn

# Test
book = Book("1984", "George Orwell", pages=328, isbn="9780451524935")
print(book.title)  # Output: 1984
print(book.pages)  # Output: 328
```


### Exercise 2: Validation

Create a `Temperature` class that:

- Requires `value` and `unit` ('C' or 'F')
- Validates that unit is 'C' or 'F'
- Raises `ValueError` for invalid unit

```python
class Temperature:
    def __init__(self, value, unit):
        if unit not in ['C', 'F']:
            raise ValueError("Unit must be 'C' or 'F'")
        self.value = value
        self.unit = unit

# Test
t1 = Temperature(25, 'C')  # Works
t2 = Temperature(98, 'F')  # Works
# t3 = Temperature(25, 'K')  # Raises ValueError
```


### Exercise 3: Alternative Constructor

Create a `Point` class with:

- Constructor: `x`, `y`
- Alternative constructor: `from_polar(radius, angle)` using `@classmethod`

```python
import math

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    @classmethod
    def from_polar(cls, radius, angle):
        x = radius * math.cos(angle)
        y = radius * math.sin(angle)
        return cls(x, y)

# Test
p1 = Point(3, 4)
p2 = Point.from_polar(5, 0.927)  # radius=5, angle≈53°
print(p1.x, p1.y)  # Output: 3 4
print(p2.x, p2.y)  # Output: ~3.0 ~4.0
```


### Exercise 4: Computed Attribute

Create a `Rectangle` class with:

- Attributes: `width`, `height`
- Computed attribute: `area` (using `@property`)

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    @property
    def area(self):
        return self.width * self.height

# Test
rect = Rectangle(10, 20)
print(rect.area)  # Output: 200
```


### Exercise 5: Configuration Object

Create a `ServerConfig` class with:

- Required: `host`
- Optional: `port` (default 8080), `timeout` (default 30), `debug` (default False)
- Method: `to_dict()` returning dictionary

```python
class ServerConfig:
    def __init__(self, host, port=8080, timeout=30, debug=False):
        self.host = host
        self.port = port
        self.timeout = timeout
        self.debug = debug
    
    def to_dict(self):
        return {
            'host': self.host,
            'port': self.port,
            'timeout': self.timeout,
            'debug': self.debug
        }

# Test
config = ServerConfig("localhost", port=3000, debug=True)
print(config.to_dict())
# Output: {'host': 'localhost', 'port': 3000, 'timeout': 30, 'debug': True}
```


***

## Interview Questions

### Question 1: Explain the difference between `__init__()` and `__new__()`

**Answer:**

- `__new__()` is the actual constructor that creates and returns the new instance
- `__init__()` is the initializer that sets up the instance after it's created
- `__new__()` returns the instance; `__init__()` returns `None`
- `__init__()` is called automatically after `__new__()`
- You typically use `__init__()`; `__new__()` is for advanced cases (singletons, metaclasses)

```python
class Example:
    def __new__(cls, *args, **kwargs):
        print("__new__ called")
        instance = super().__new__(cls)
        return instance
    
    def __init__(self, value):
        print("__init__ called")
        self.value = value

obj = Example(10)
# Output:
# __new__ called
# __init__ called
```


### Question 2: Can you return a value from `__init__()`?

**Answer:** No. `__init__()` must return `None` (implicitly). If you try to return a value, Python raises an error. The object creation (`MyClass()`) returns the instance, not `__init__()`.

```python
class Bad:
    def __init__(self, value):
        self.value = value
        return self.value  # TypeError!

# obj = Bad(10)  # Raises TypeError: __init__() should return None
```


### Question 3: How do you implement constructor overloading in Python?

**Answer:** Python doesn't support traditional constructor overloading. Use:

1. Default parameters
2. `*args` and `**kwargs`
3. `@classmethod` alternative constructors
```python
# Using default parameters
class Person:
    def __init__(self, name, age=None, email=None):
        self.name = name
        self.age = age
        self.email = email

# Using @classmethod
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day
    
    @classmethod
    def from_string(cls, date_string):
        year, month, day = map(int, date_string.split('-'))
        return cls(year, month, day)
```


### Question 4: Why is `self` the first parameter in `__init__()`?

**Answer:**

- `self` refers to the instance being created
- It's required to access and set instance attributes
- Python automatically passes the instance as the first argument
- It's explicit (unlike JavaScript's implicit `this`) for clarity

```python
class Person:
    def __init__(self, name):
        self.name = name  # 'self' is the new Person object

person = Person("Alice")  # Python passes the new object as 'self'
```


### Question 5: What's the problem with `def __init__(self, items=[]):`?

**Answer:** Using a mutable default argument (`[]`) causes all instances to share the same list. Use `None` instead and create the list inside `__init__()`.

```python
# BAD
class Bad:
    def __init__(self, name, items=[]):
        self.name = name
        self.items = items

# GOOD
class Good:
    def __init__(self, name, items=None):
        self.name = name
        self.items = items if items is not None else []
```


### Question 6: When would you use `@classmethod` as an alternative constructor?

**Answer:** Use `@classmethod` when:

- You need multiple ways to create instances
- Input format is different (string, dict, timestamp)
- You want clear, named construction methods
- You need inheritance support

```python
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day
    
    @classmethod
    def from_string(cls, date_string):
        """Create from 'YYYY-MM-DD' string"""
        year, month, day = map(int, date_string.split('-'))
        return cls(year, month, day)
    
    @classmethod
    def today(cls):
        """Create from current date"""
        from datetime import date
        today = date.today()
        return cls(today.year, today.month, today.day)
```


### Question 7: How do you validate input in a constructor?

**Answer:** Add validation logic at the start of `__init__()`:

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        if not owner:
            raise ValueError("Owner cannot be empty")
        if balance < 0:
            raise ValueError("Balance cannot be negative")
        self.owner = owner
        self.balance = balance
```


***

## Summary

**Python constructors** are implemented using the `__init__()` method and are fundamental to object-oriented programming. Here are the key takeaways:


| Concept | Key Point |
| :-- | :-- |
| **Purpose** | Initialize object state when creating instances |
| **Name** | Always `__init__()` (double underscores) |
| **First parameter** | Always `self` (the instance being created) |
| **Invocation** | Automatic when calling `MyClass()` |
| **Return value** | Implicitly `None` (don't return values) |
| **Overloading** | Not supported; use default params or `@classmethod` |
| **Best practice** | Initialize all attributes, validate inputs, keep simple |

**Critical patterns:**

- Use **default parameters** for optional attributes
- Use **`@classmethod`** for alternative constructors
- Use **`None`** for mutable defaults (not `[]` or `{}`)
- **Validate inputs** early in constructor
- Keep constructors **simple** (no complex logic)

**Common mistakes to avoid:**

- Forgetting `self` as first parameter
- Calling `__init__()` directly
- Returning values from `__init__()`
- Using mutable default arguments
- Not initializing all attributes

Constructors ensure objects are **properly initialized** and **ready for use**, making your code more robust, readable, and maintainable.

