<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Attribute Lookup — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What is an Attribute?](#what-is-an-attribute)
    - [What is Attribute Lookup?](#what-is-attribute-lookup)
    - [Why Attribute Lookup Matters](#why-attribute-lookup-matters)
2. [Types of Attributes](#types-of-attributes)
    - [Instance Attributes](#instance-attributes)
    - [Class Attributes](#class-attributes)
    - [Dynamic Attributes](#dynamic-attributes)
3. [Attribute Access](#attribute-access)
    - [Dot notation](#dot-notation)
    - [getattr()](#getattr)
    - [hasattr()](#hasattr)
    - [setattr()](#setattr)
    - [delattr()](#delattr)
4. [Instance Attribute Lookup](#instance-attribute-lookup)
    - [Lookup process](#lookup-process)
    - [Instance dictionary](#instance-dictionary)
    - [Class fallback](#class-fallback)
5. [Class Attribute Lookup](#class-attribute-lookup)
    - [Class namespace](#class-namespace)
    - [Inheritance lookup](#inheritance-lookup)
6. [Shadowing](#shadowing)
    - [Instance shadows class attributes](#instance-shadows-class-attributes)
    - [Examples](#examples)
7. [__dict__](#__dict__)
    - [Instance dictionaries](#instance-dictionaries)
    - [Class dictionaries](#class-dictionaries)
8. [Visualizing Lookup](#visualizing-lookup)
    - [Step-by-step diagrams](#step-by-step-diagrams)
    - [Lookup traces](#lookup-traces)
9. [Common Mistakes](#common-mistakes)
10. [Best Practices](#best-practices)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Introduction

### What is an Attribute?

An **attribute** is a value associated with an object in Python. Attributes can be:

- **Instance attributes**: Values specific to each object instance
- **Class attributes**: Values shared across all instances of a class
- **Methods**: Functions associated with a class

```python
class Person:
    species = "Human"  # Class attribute
    
    def __init__(self, name, age):
        self.name = name  # Instance attribute
        self.age = age    # Instance attribute
    
    def greet(self):  # Method (also an attribute)
        return f"Hello, I'm {self.name}"

person = Person("Alice", 30)
print(person.name)   # "Alice" - instance attribute
print(person.species) # "Human" - class attribute
print(person.greet)   # Method attribute
```


### What is Attribute Lookup?

**Attribute lookup** is the process Python uses to find and retrieve the value of an attribute when you access it using the dot notation (`.`) or other access methods.

When you write `object.attribute`, Python doesn't just return the value immediately—it performs a **lookup process** that searches through:

1. The instance's dictionary
2. The class's dictionary
3. Parent classes (via inheritance)
4. Special lookup methods (like `__getattr__`)
```python
class Example:
    class_attr = "class value"
    
    def __init__(self):
        self.instance_attr = "instance value"

obj = Example()

# This triggers attribute lookup
result = obj.instance_attr  # Python looks up "instance_attr"
```


### Why Attribute Lookup Matters

Understanding attribute lookup is crucial because:

1. **Performance**: Knowing the lookup order helps optimize code
2. **Debugging**: Understanding why you get unexpected values
3. **Advanced patterns**: Enables powerful techniques like decorators, proxies, and metaclasses
4. **Avoiding bugs**: Prevents common mistakes with shadowing and inheritance
```python
# Unexpected behavior without understanding lookup
class Config:
    debug = False
    
    def __init__(self):
        self.debug = True  # Shadowing!

c = Config()
print(c.debug)  # True - instance shadows class
print(Config.debug)  # False - class attribute unchanged
```


***

## Types of Attributes

### Instance Attributes

**Instance attributes** are values tied to a specific object instance. Each instance has its own copy.

```python
class Car:
    def __init__(self, make, model):
        self.make = make  # Instance attribute
        self.model = model  # Instance attribute

car1 = Car("Toyota", "Camry")
car2 = Car("Honda", "Civic")

print(car1.make)  # "Toyota" - car1's instance attribute
print(car2.make)  # "Honda" - car2's instance attribute (different!)

# Modify car1, car2 unaffected
car1.make = "Tesla"
print(car1.make)  # "Tesla"
print(car2.make)  # "Honda"
```

**Key characteristics:**

- Created when assigned to `self` in `__init__` or later
- Stored in the instance's `__dict__`
- Each instance has its own copy
- Most common type of attribute


### Class Attributes

**Class attributes** are values shared across all instances of a class. They're defined at the class level.

```python
class Employee:
    company = "TechCorp"  # Class attribute - shared by all
    employee_count = 0    # Class attribute - tracks all employees
    
    def __init__(self, name):
        self.name = name
        Employee.employee_count += 1  # Modify class attribute

emp1 = Employee("Alice")
emp2 = Employee("Bob")

print(emp1.company)  # "TechCorp"
print(emp2.company)  # "TechCorp" (same value!)
print(Employee.company)  # "TechCorp" (access via class)

print(Employee.employee_count)  # 2 (shared counter)
```

**Key characteristics:**

- Defined at class level (outside `__init__`)
- Shared across all instances
- Accessible via `instance.attribute` or `Class.attribute`
- Useful for constants, counters, and shared configuration


### Dynamic Attributes

**Dynamic attributes** are attributes created at runtime, not defined in the class definition.

```python
class Dynamic:
    pass

obj = Dynamic()

# Create attributes dynamically
obj.name = "Alice"
obj.age = 30
obj.email = "alice@example.com"

print(obj.name)  # "Alice"
print(obj.age)   # 30

# Add method dynamically
def greet(self):
    return f"Hello, I'm {self.name}"

obj.greet = greet
print(obj.greet())  # "Hello, I'm Alice"
```

**Using `setattr()` for dynamic creation:**

```python
class Product:
    def __init__(self, name):
        self.name = name

product = Product("Laptop")

# Dynamically add attributes
setattr(product, "price", 999)
setattr(product, "brand", "Dell")
setattr(product, "warranty", 2)

print(product.price)   # 999
print(product.brand)   # "Dell"
```

**Dynamic attributes with `__dict__`:**

```python
class Flexible:
    def __init__(self):
        self.existing = "value"

obj = Flexible()

# Add via __dict__
obj.__dict__["new_attr"] = "dynamic value"
obj.__dict__["another"] = 123

print(obj.new_attr)  # "dynamic value"
print(obj.another)   # 123
```


***

## Attribute Access

### Dot notation

The most common way to access attributes in Python is using **dot notation** (`.`).

```python
class Person:
    def __init__(self, name):
        self.name = name
    
    def greet(self):
        return f"Hello, {self.name}"

person = Person("Alice")

# Access instance attribute
print(person.name)  # "Alice"

# Access method
print(person.greet())  # "Hello, Alice"

# Access class attribute
print(Person.name)  # AttributeError! (name is instance-only)
```

**Dot notation with nested objects:**

```python
class Address:
    def __init__(self, city, state):
        self.city = city
        self.state = state

class Person:
    def __init__(self, name, address):
        self.name = name
        self.address = address

person = Person("Alice", Address("Hyderabad", "Telangana"))

# Nested attribute access
print(person.address.city)  # "Hyderabad"
print(person.address.state)  # "Telangana"
```


### getattr()

`getattr(object, name, default)` retrieves an attribute by name as a string.

```python
class Product:
    def __init__(self):
        self.name = "Laptop"
        self.price = 999

product = Product()

# Basic usage
print(getattr(product, "name"))  # "Laptop"
print(getattr(product, "price"))  # 999

# With default (prevents AttributeError)
print(getattr(product, "brand", "Unknown"))  # "Unknown"
print(getattr(product, "weight", 1.5))  # 1.5

# Without default (raises AttributeError)
try:
    print(getattr(product, "brand"))  # AttributeError!
except AttributeError as e:
    print(f"Error: {e}")
```

**Dynamic attribute access:**

```python
class Config:
    def __init__(self):
        self.debug = True
        self.host = "localhost"
        self.port = 8080

config = Config()

# Access attributes dynamically
attributes = ["debug", "host", "port", "version"]

for attr in attributes:
    value = getattr(config, attr, "N/A")
    print(f"{attr}: {value}")

# Output:
# debug: True
# host: localhost
# port: 8080
# version: N/A
```


### hasattr()

`hasattr(object, name)` checks if an object has a specific attribute. Returns `True` or `False`.

```python
class User:
    def __init__(self, username):
        self.username = username

user = User("alice123")

# Check for existing attributes
print(hasattr(user, "username"))  # True
print(hasattr(user, "email"))     # False

# Check for class attributes
print(hasattr(User, "username"))  # False (username is instance-only)
```

**Safe attribute access pattern:**

```python
class Data:
    def __init__(self):
        self.value = 100

data = Data()

# Safe pattern: check before access
if hasattr(data, "value"):
    print(f"Value: {data.value}")
else:
    print("Value not found")

# Better pattern: use getattr with default
value = getattr(data, "value", None)
if value is not None:
    print(f"Value: {value}")
```

**Using hasattr for conditional logic:**

```python
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        return "Some sound"

class Dog(Animal):
    def speak(self):
        return "Woof!"
    
    def fetch(self):
        return "Fetching..."

class Cat(Animal):
    def speak(self):
        return "Meow!"

def make_animal_speak(animal):
    print(animal.speak())

def try_fetch(animal):
    if hasattr(animal, "fetch"):
        print(animal.fetch())
    else:
        print("Can't fetch")

dog = Dog("Buddy")
cat = Cat("Kitty")

make_animal_speak(dog)  # "Woof!"
make_animal_speak(cat)  # "Meow!"

try_fetch(dog)  # "Fetching..."
try_fetch(cat)  # "Can't fetch"
```


### setattr()

`setattr(object, name, value)` sets an attribute dynamically.

```python
class Person:
    def __init__(self, name):
        self.name = name

person = Person("Alice")

# Set existing attribute
setattr(person, "name", "Bob")
print(person.name)  # "Bob"

# Set new attribute dynamically
setattr(person, "age", 30)
setattr(person, "city", "Hyderabad")

print(person.age)    # 30
print(person.city)   # "Hyderabad"
```

**Dynamic attribute creation:**

```python
class Config:
    pass

config = Config()

# Set multiple attributes dynamically
settings = {
    "debug": True,
    "host": "localhost",
    "port": 8080,
    "timeout": 30
}

for key, value in settings.items():
    setattr(config, key, value)

print(config.debug)   # True
print(config.host)    # "localhost"
print(config.port)    # 8080
```

**Using setattr with user input:**

```python
class Product:
    def __init__(self, name):
        self.name = name

product = Product("Laptop")

# User provides attribute name and value
user_data = {
    "attribute": "price",
    "value": 999
}

# Safely set attribute
setattr(product, user_data["attribute"], user_data["value"])
print(product.price)  # 999
```


### delattr()

`delattr(object, name)` deletes an attribute.

```python
class Person:
    def __init__(self):
        self.name = "Alice"
        self.age = 30
        self.city = "Hyderabad"

person = Person()

print(person.name)  # "Alice"
print(person.age)   # 30
print(person.city)  # "Hyderabad"

# Delete attribute
delattr(person, "age")

print(person.name)  # "Alice"
# print(person.age)  # AttributeError!
print(person.city)  # "Hyderabad"
```

**Safe deletion with hasattr:**

```python
class Data:
    def __init__(self):
        self.value = 100
        self.temp = 50

data = Data()

# Safe deletion pattern
if hasattr(data, "temp"):
    delattr(data, "temp")
    print("Deleted temp")
else:
    print("temp doesn't exist")

# Try deleting non-existent attribute (raises AttributeError)
try:
    delattr(data, "nonexistent")
except AttributeError as e:
    print(f"Error: {e}")
```

**Deleting via `__dict__`:**

```python
class Example:
    def __init__(self):
        self.a = 1
        self.b = 2
        self.c = 3

obj = Example()

print(obj.__dict__)  # {'a': 1, 'b': 2, 'c': 3}

# Delete via __dict__
del obj.__dict__["b"]

print(obj.__dict__)  # {'a': 1, 'c': 3}
print(obj.a)  # 1
# print(obj.b)  # AttributeError!
```


***

## Instance Attribute Lookup

### Lookup process

When you access `instance.attribute`, Python follows this lookup order:

1. **Check instance's `__dict__`** - Look for attribute in instance dictionary
2. **Check class's `__dict__`** - If not found, look in class dictionary
3. **Check parent classes** - Traverse inheritance chain (MRO)
4. **Call `__getattr__`** - If defined, called as fallback
5. **Raise `AttributeError`** - If everything fails
```python
class Example:
    class_attr = "class value"
    
    def __init__(self):
        self.instance_attr = "instance value"
    
    def __getattr__(self, name):
        return f"Dynamic: {name}"

obj = Example()

# Lookup order demonstration
print(obj.instance_attr)  # "instance value" - found in instance __dict__
print(obj.class_attr)     # "class value" - found in class __dict__
print(obj.missing_attr)   # "Dynamic: missing_attr" - __getattr__ fallback
```

**Visual lookup flow:**

```
obj.attribute
    ↓
[1] Check obj.__dict__
    ↓ Found? Return value
    ↓ Not found?
[2] Check type(obj).__dict__
    ↓ Found? Return value
    ↓ Not found?
[3] Check parent classes (MRO)
    ↓ Found? Return value
    ↓ Not found?
[4] Call obj.__getattr__(name)
    ↓ Defined? Return value
    ↓ Not defined?
[5] Raise AttributeError
```


### Instance dictionary

Each instance has a `__dict__` dictionary storing its instance attributes.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

person = Person("Alice", 30)

# Access instance dictionary
print(person.__dict__)  # {'name': 'Alice', 'age': 30}

# Modify via __dict__
person.__dict__["city"] = "Hyderabad"
print(person.city)  # "Hyderabad"

# Check what's in instance dict
print("name" in person.__dict__)  # True
print("class_attr" in person.__dict__)  # False
```

**Instance dictionary vs class attribute:**

```python
class Example:
    class_attr = "class value"
    
    def __init__(self):
        self.instance_attr = "instance value"

obj = Example()

print(obj.__dict__)  # {'instance_attr': 'instance value'}
# class_attr is NOT in __dict__!

print(obj.class_attr)  # "class value" - found in class, not instance
```


### Class fallback

When an attribute is not found in the instance, Python falls back to the class.

```python
class Car:
    wheels = 4  # Class attribute
    
    def __init__(self, model):
        self.model = model  # Instance attribute

car = Car("Toyota")

# Instance attribute - found in __dict__
print(car.model)  # "Toyota"

# Class attribute - not in __dict__, found in class
print(car.wheels)  # 4

# Verify location
print("model" in car.__dict__)  # True (instance)
print("wheels" in car.__dict__)  # False (class)
```

**Class fallback with methods:**

```python
class Dog:
    species = "Canine"  # Class attribute
    
    def __init__(self, name):
        self.name = name
    
    def speak(self):  # Method (class attribute)
        return "Woof!"

dog = Dog("Buddy")

# Method lookup - found in class
print(dog.speak())  # "Woof!"
print("speak" in dog.__dict__)  # False (method is in class)

# Class attribute lookup
print(dog.species)  # "Canine"
```


***

## Class Attribute Lookup

### Class namespace

The **class namespace** is the dictionary where class attributes are stored (`class.__dict__`).

```python
class Example:
    class_var = "class value"
    
    def __init__(self):
        self.instance_var = "instance value"
    
    def method(self):
        return "method"

# Access class namespace
print(Example.__dict__)
# Output includes: 'class_var', '__init__', 'method', etc.

print(Example.class_var)  # "class value" - from class namespace
```

**Class namespace structure:**

```python
class Config:
    debug = True
    host = "localhost"
    port = 8080
    
    def validate(self):
        return self.debug

# Class namespace contains all class-level definitions
print("debug" in Config.__dict__)  # True
print("validate" in Config.__dict__)  # True

# Instance namespace is different
cfg = Config()
print("debug" in cfg.__dict__)  # False (not an instance attribute)
print("validate" in cfg.__dict__)  # False (method is in class)
```


### Inheritance lookup

When an attribute is not found in the class, Python traverses the **inheritance chain** using the Method Resolution Order (MRO).

```python
class Parent:
    parent_attr = "parent value"
    
    def parent_method(self):
        return "parent method"

class Child(Parent):
    child_attr = "child value"
    
    def child_method(self):
        return "child method"

child = Child()

# Instance attribute
child.instance_attr = "instance value"
print(child.instance_attr)  # "instance value"

# Child class attribute
print(child.child_attr)  # "child value"

# Parent class attribute (inheritance)
print(child.parent_attr)  # "parent value"

# Parent method (inheritance)
print(child.parent_method())  # "parent method"
```

**MRO (Method Resolution Order):**

```python
class A:
    attr = "A"

class B(A):
    attr = "B"

class C(B):
    attr = "C"

obj = C()

# Check MRO
print(C.__mro__)
# Output: (C, B, A, object)

# Attribute lookup follows MRO
print(obj.attr)  # "C" - found in C first
```

**Inheritance with method overriding:**

```python
class Animal:
    def speak(self):
        return "Some sound"
    
    def info(self):
        return "I am an animal"

class Dog(Animal):
    def speak(self):  # Override parent method
        return "Woof!"

class Bulldog(Dog):
    def speak(self):  # Override child method
        return "Grrr!"

dog = Dog()
bulldog = Bulldog()

print(dog.speak())  # "Woof!" - Dog's override
print(bulldog.speak())  # "Grrr!" - Bulldog's override
print(bulldog.info())  # "I am an animal" - from Animal (no override)
```


***

## Shadowing

### Instance shadows class attributes

When an instance has an attribute with the same name as a class attribute, the **instance attribute shadows** (overrides) the class attribute.

```python
class Config:
    debug = False  # Class attribute
    
    def __init__(self):
        self.debug = True  # Instance attribute shadows class

config = Config()

print(config.debug)  # True - instance shadows class
print(Config.debug)  # False - class attribute unchanged

# Instance attribute is in __dict__
print("debug" in config.__dict__)  # True
```

**Shadowing demonstration:**

```python
class Counter:
    count = 0  # Class attribute
    
    def __init__(self, name):
        self.name = name
        self.count = 0  # Shadows class attribute!

c1 = Counter("C1")
c2 = Counter("C2")

print(c1.count)  # 0 - instance attribute
print(c2.count)  # 0 - instance attribute
print(Counter.count)  # 0 - class attribute (unchanged)

# Each instance has its own count
c1.count = 5
c2.count = 10

print(c1.count)  # 5
print(c2.count)  # 10
print(Counter.count)  # 0
```


### Examples

**Example 1: Intentional shadowing**

```python
class User:
    role = "guest"  # Default class attribute
    
    def __init__(self, username):
        self.username = username
        self.role = "user"  # Override default for all instances

user = User("alice")

print(user.role)  # "user" - instance shadows class
print(User.role)  # "guest" - class unchanged
```

**Example 2: Unintentional shadowing (bug)**

```python
class Database:
    connection_timeout = 30  # Class attribute - shared config
    
    def __init__(self, name):
        self.name = name
        # Bug: accidentally shadows class attribute
        self.connection_timeout = 60

db1 = Database("DB1")
db2 = Database("DB2")

print(db1.connection_timeout)  # 60 - instance value
print(db2.connection_timeout)  # 60 - instance value
print(Database.connection_timeout)  # 30 - original class value

# Problem: Can't change timeout globally anymore!
Database.connection_timeout = 45
print(db1.connection_timeout)  # Still 60! (instance shadows)
```

**Example 3: Fixing shadowing**

```python
class Database:
    connection_timeout = 30
    
    def __init__(self, name, timeout=None):
        self.name = name
        # Fix: Only set instance attribute if provided
        if timeout is not None:
            self.connection_timeout = timeout
        # Otherwise, use class attribute (no shadowing)

db1 = Database("DB1")
db2 = Database("DB2", timeout=60)

print(db1.connection_timeout)  # 30 - from class (no shadow)
print(db2.connection_timeout)  # 60 - instance value

# Now global change works
Database.connection_timeout = 45
print(db1.connection_timeout)  # 45 - now reflects class change!
```

**Example 4: Removing shadow**

```python
class Example:
    value = "class value"
    
    def __init__(self):
        self.value = "instance value"  # Shadows class

obj = Example()
print(obj.value)  # "instance value"

# Remove instance attribute to access class attribute
del obj.value
print(obj.value)  # "class value" - now accesses class
print("value" in obj.__dict__)  # False
```


***

## __dict__

### Instance dictionaries

Every instance has a `__dict__` attribute that stores its instance attributes.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

person = Person("Alice", 30)

# Access instance dictionary
print(person.__dict__)  # {'name': 'Alice', 'age': 30}

# Iterate over instance attributes
for key, value in person.__dict__.items():
    print(f"{key}: {value}")

# Check if attribute exists in instance
print("name" in person.__dict__)  # True
print("species" in person.__dict__)  # False
```

**Modifying instance via `__dict__`:**

```python
class Product:
    def __init__(self, name):
        self.name = name

product = Product("Laptop")

# Add attribute via __dict__
product.__dict__["price"] = 999
product.__dict__["brand"] = "Dell"

print(product.price)  # 999
print(product.brand)  # "Dell"

# Update existing attribute
product.__dict__["name"] = "Smartphone"
print(product.name)  # "Smartphone"

# Delete attribute
del product.__dict__["brand"]
# print(product.brand)  # AttributeError!
```

**Instance dictionary with `vars()`:**

```python
class Data:
    def __init__(self):
        self.a = 1
        self.b = 2
        self.c = 3

data = Data()

# vars() returns __dict__
print(vars(data))  # {'a': 1, 'b': 2, 'c': 3}
print(data.__dict__)  # Same as vars(data)
```


### Class dictionaries

Classes also have a `__dict__` that stores class attributes and methods.

```python
class Example:
    class_var = "class value"
    
    def __init__(self):
        self.instance_var = "instance value"
    
    def method(self):
        return "method"

# Access class dictionary
print(Example.__dict__)
# Contains: 'class_var', '__init__', 'method', etc.

print(Example.__dict__["class_var"])  # "class value"
print(type(Example.__dict__["method"]))  # function
```

**Class vs instance dictionary:**

```python
class Config:
    debug = True
    host = "localhost"
    
    def validate(self):
        return self.debug

config = Config()

print("Class dictionary:")
for key in Config.__dict__:
    if not key.startswith("_"):
        print(f"  {key}: {Config.__dict__[key]}")

print("\nInstance dictionary:")
for key, value in config.__dict__.items():
    print(f"  {key}: {value}")

# Class dict has: debug, host, validate
# Instance dict has: (nothing initially)
```

**Inheritance and `__dict__`:**

```python
class Parent:
    parent_attr = "parent"
    
    def parent_method(self):
        return "parent"

class Child(Parent):
    child_attr = "child"
    
    def child_method(self):
        return "child"

# Each class has its own __dict__
print("Parent.__dict__ keys:", [k for k in Parent.__dict__ if not k.startswith("_")])
print("Child.__dict__ keys:", [k for k in Child.__dict__ if not k.startswith("_")])

child = Child()
print("\nchild.__dict__:", child.__dict__)  # Empty (no instance attributes)

# child_attr is in Child.__dict__
print("child_attr in Child.__dict__:", "child_attr" in Child.__dict__)

# parent_attr is in Parent.__dict__ (not Child)
print("parent_attr in Child.__dict__:", "parent_attr" in Child.__dict__)
print("parent_attr in Parent.__dict__:", "parent_attr" in Parent.__dict__)
```


***

## Visualizing Lookup

### Step-by-step diagrams

**Diagram 1: Basic instance attribute lookup**

```
obj.name
    ↓
┌─────────────────────┐
│ 1. Check obj.__dict__ │
└─────────────────────┘
    ↓ Found?
┌─────────────────────┐
│  Return value        │
└─────────────────────┘
    ↓ Not found?
┌───────────────────────────┐
│ 2. Check type(obj).__dict__ │
└───────────────────────────┘
    ↓ Found?
┌─────────────────────┐
│  Return value        │
└─────────────────────┘
    ↓ Not found?
┌─────────────────────┐
│ 3. Check parent MRO  │
└─────────────────────┘
    ↓ Found?
┌─────────────────────┐
│  Return value        │
└─────────────────────┘
    ↓ Not found?
┌─────────────────────┐
│ 4. Call __getattr__  │
└─────────────────────┘
    ↓ Defined?
┌─────────────────────┐
│  Return value        │
└─────────────────────┘
    ↓ Not defined?
┌─────────────────────┐
│ 5. Raise AttributeError │
└─────────────────────┘
```

**Diagram 2: Shadowing visualization**

```
Class: Container
┌─────────────────────┐
│ __dict__:           │
│   value = "class"   │
└─────────────────────┘
         ↑
         │ inheritance
         │
Instance: obj
┌─────────────────────┐
│ __dict__:           │
│   value = "instance"│  ← SHADOWS class value!
└─────────────────────┘

obj.value → "instance" (from instance __dict__)
Container.value → "class" (from class __dict__)
```

**Diagram 3: Inheritance lookup**

```
Class Hierarchy:
┌──────────────┐
│     A        │
│ __dict__:    │
│   attr = "A" │
└──────────────┘
         ↑
┌──────────────┐
│     B        │
│ __dict__:    │
│   attr = "B" │
└──────────────┘
         ↑
┌──────────────┐
│     C        │
│ __dict__:    │
│   attr = "C" │
└──────────────┘
         ↑
┌──────────────┐
│    obj       │
│ __dict__:    │
│   (empty)    │
└──────────────┘

obj.attr lookup:
  1. Check obj.__dict__ → Not found
  2. Check C.__dict__ → Found! Return "C"
```


### Lookup traces

**Trace 1: Instance attribute**

```python
class Trace:
    def __init__(self):
        self.instance_attr = "instance"

obj = Trace()

# Lookup trace for obj.instance_attr
print("1. Check obj.__dict__")
print(f"   'instance_attr' in obj.__dict__: {'instance_attr' in obj.__dict__}")
print(f"   obj.__dict__: {obj.__dict__}")
print("2. Found! Return 'instance'")
print(f"   obj.instance_attr = {obj.instance_attr}")
```

Output:

```
1. Check obj.__dict__
   'instance_attr' in obj.__dict__: True
   obj.__dict__: {'instance_attr': 'instance'}
2. Found! Return 'instance'
   obj.instance_attr = instance
```

**Trace 2: Class attribute (fallback)**

```python
class Trace:
    class_attr = "class"
    
    def __init__(self):
        self.instance_attr = "instance"

obj = Trace()

# Lookup trace for obj.class_attr
print("1. Check obj.__dict__")
print(f"   'class_attr' in obj.__dict__: {'class_attr' in obj.__dict__}")
print("2. Not found! Check Trace.__dict__")
print(f"   'class_attr' in Trace.__dict__: {'class_attr' in Trace.__dict__}")
print(f"   Trace.__dict__['class_attr']: {Trace.__dict__['class_attr']}")
print("3. Found! Return 'class'")
print(f"   obj.class_attr = {obj.class_attr}")
```

Output:

```
1. Check obj.__dict__
   'class_attr' in obj.__dict__: False
2. Not found! Check Trace.__dict__
   'class_attr' in Trace.__dict__: True
   Trace.__dict__['class_attr']: class
3. Found! Return 'class'
   obj.class_attr = class
```

**Trace 3: Inheritance lookup**

```python
class Parent:
    attr = "parent"

class Child(Parent):
    attr = "child"

obj = Child()

# Lookup trace for obj.attr
print("MRO:", Child.__mro__)
print("1. Check obj.__dict__")
print(f"   'attr' in obj.__dict__: {'attr' in obj.__dict__}")
print("2. Not found! Check Child.__dict__")
print(f"   'attr' in Child.__dict__: {'attr' in Child.__dict__}")
print(f"   Child.__dict__['attr']: {Child.__dict__['attr']}")
print("3. Found! Return 'child'")
print(f"   obj.attr = {obj.attr}")
```

Output:

```
MRO: (Child, Parent, object)
1. Check obj.__dict__
   'attr' in obj.__dict__: False
2. Not found! Check Child.__dict__
   'attr' in Child.__dict__: True
   Child.__dict__['attr']: child
3. Found! Return 'child'
   obj.attr = child
```


***

## Common Mistakes

### Mistake 1: Confusing instance and class attributes

```python
# ❌ WRONG
class User:
    def __init__(self, name):
        self.name = name

users = []
for i in range(3):
    user = User(f"User{i}")
    users.append(user)

# Mistake: Assuming all users share name
print(users[0].name)  # "User0"
print(users[1].name)  # "User1" - different! (instance attributes)

# ✅ CORRECT - Understand they're separate
for user in users:
    print(f"{user.name} has its own instance")
```


### Mistake 2: Unintentional shadowing

```python
# ❌ WRONG - Unintentional shadowing
class Config:
    timeout = 30
    
    def __init__(self):
        self.timeout = 30  # Shadows class!

c1 = Config()
c2 = Config()

Config.timeout = 60  # Try to change globally
print(c1.timeout)  # 30 - instance shadows, global change ignored!
print(c2.timeout)  # 30

# ✅ CORRECT - No shadowing
class Config:
    timeout = 30
    
    def __init__(self):
        # Don't set instance attribute unless needed
        pass

c1 = Config()
c2 = Config()

Config.timeout = 60  # Now works!
print(c1.timeout)  # 60
print(c2.timeout)  # 60
```


### Mistake 3: Using `hasattr()` incorrectly

```python
# ❌ WRONG - hasattr() can return True for inherited attributes
class Parent:
    parent_attr = "parent"

class Child(Parent):
    pass

child = Child()

# hasattr() returns True (found via inheritance)
print(hasattr(child, "parent_attr"))  # True

# But it's NOT in instance __dict__
print("parent_attr" in child.__dict__)  # False

# ✅ CORRECT - Check instance specifically
if "parent_attr" in child.__dict__:
    print("In instance")
else:
    print("Not in instance (might be class/inherited)")
```


### Mistake 4: Modifying class attributes via instances

```python
# ❌ WRONG - Modifying class attribute via instance creates shadow
class Counter:
    count = 0

c1 = Counter()
c2 = Counter()

c1.count = 5  # Creates INSTANCE attribute! (shadows class)
Counter.count = 10  # Changes class

print(c1.count)  # 5 - instance shadow
print(c2.count)  # 10 - class attribute
print(Counter.count)  # 10

# ✅ CORRECT - Modify class attribute via class
class Counter:
    count = 0

c1 = Counter()
c2 = Counter()

Counter.count = 5  # Modify class, no shadow
print(c1.count)  # 5
print(c2.count)  # 5
print(Counter.count)  # 5
```


### Mistake 5: Deleting non-existent attributes

```python
# ❌ WRONG - No error handling
class Data:
    def __init__(self):
        self.value = 100

data = Data()

delattr(data, "nonexistent")  # AttributeError!

# ✅ CORRECT - Check first or handle exception
if hasattr(data, "nonexistent"):
    delattr(data, "nonexistent")

# Or use try/except
try:
    delattr(data, "nonexistent")
except AttributeError:
    print("Attribute doesn't exist")
```


***

## Best Practices

### Practice 1: Use class attributes for constants

```python
# ✅ GOOD - Class attributes for constants
class Math:
    PI = 3.14159
    E = 2.71828
    MAX_VALUE = 1000

print(Math.PI)  # 3.14159
print(Math.E)   # 2.71828

# ✅ GOOD - Configuration
class AppConfig:
    DEBUG = False
    DATABASE_URL = "localhost"
    TIMEOUT = 30

config = AppConfig()
print(config.DEBUG)  # False (from class)
```


### Practice 2: Initialize instance attributes in `__init__`

```python
# ✅ GOOD - Clear initialization
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email
        self.active = True
        self.created_at = None

user = User("Alice", "alice@example.com")
print(user.__dict__)  # All attributes defined
```


### Practice 3: Use `getattr()` for safe access

```python
# ✅ GOOD - Safe attribute access
class Product:
    def __init__(self, name):
        self.name = name

product = Product("Laptop")

# Instead of risking AttributeError
# price = product.price  # ❌ AttributeError!

# Use getattr with default
price = getattr(product, "price", 0)
print(price)  # 0
```


### Practice 4: Check `__dict__` for instance-specific attributes

```python
# ✅ GOOD - Check instance explicitly
class Data:
    class_attr = "class"
    
    def __init__(self):
        self.instance_attr = "instance"

data = Data()

# Check if attribute is in instance (not class/inherited)
if "instance_attr" in data.__dict__:
    print("Is instance attribute")

if "class_attr" in data.__dict__:
    print("Is instance attribute")  # Won't print
else:
    print("Is class or inherited attribute")
```


### Practice 5: Avoid shadowing unless intentional

```python
# ✅ GOOD - Clear when shadowing is intentional
class Config:
    debug = False  # Default
    
    def __init__(self, debug=None):
        # Only shadow if explicitly provided
        if debug is not None:
            self.debug = debug

config1 = Config()  # debug = False (from class)
config2 = Config(debug=True)  # debug = True (instance shadow)

print(config1.debug)  # False
print(config2.debug)  # True
```


### Practice 6: Use `hasattr()` for duck typing

```python
# ✅ GOOD - Duck typing with hasattr
def process(obj):
    if hasattr(obj, "read"):
        print(f"Reading from {obj}")
        return obj.read()
    elif hasattr(obj, "to_dict"):
        print(f"Converting {obj} to dict")
        return obj.to_dict()
    else:
        print(f"Processing {obj} as string")
        return str(obj)

class File:
    def read(self):
        return "file content"

class Model:
    def to_dict(self):
        return {"name": "Model"}

print(process(File()))  # "Reading from..."
print(process(Model()))  # "Converting..."
print(process("text"))   # "Processing..."
```


***

## Exercises

### Exercise 1: Basic attribute access

Create a class `Book` with:

- Instance attributes: `title`, `author`, `pages`
- Class attribute: `library_name = "Central Library"`

Create two book instances and access all attributes.

```python
class Book:
    library_name = "Central Library"
    
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages

book1 = Book("Python Basics", "Alice", 300)
book2 = Book("Advanced OOP", "Bob", 500)

# Access attributes
print(book1.title)  # "Python Basics"
print(book1.author)  # "Alice"
print(book1.pages)  # 300
print(book1.library_name)  # "Central Library"
```


### Exercise 2: Shadowing demonstration

Create a class that demonstrates intentional shadowing. Show that instance attribute shadows class attribute.

```python
class Setting:
    default_value = 10
    
    def __init__(self, name, value=None):
        self.name = name
        if value is not None:
            self.default_value = value

s1 = Setting("A")
s2 = Setting("B", 50)

print(s1.default_value)  # 10 (from class)
print(s2.default_value)  # 50 (instance shadow)
print(Setting.default_value)  # 10 (class unchanged)
```


### Exercise 3: Dynamic attributes

Use `setattr()` to add 3 dynamic attributes to an object. Then use `getattr()` to retrieve them.

```python
class Person:
    def __init__(self, name):
        self.name = name

person = Person("Alice")

# Add dynamic attributes
setattr(person, "age", 30)
setattr(person, "city", "Hyderabad")
setattr(person, "occupation", "Engineer")

# Retrieve dynamic attributes
print(getattr(person, "age"))  # 30
print(getattr(person, "city"))  # "Hyderabad"
print(getattr(person, "occupation"))  # "Engineer"
```


### Exercise 4: Inheritance lookup

Create a parent class with an attribute and a child class that overrides it. Demonstrate lookup order.

```python
class Parent:
    value = "parent"
    
    def method(self):
        return "parent method"

class Child(Parent):
    value = "child"
    
    def method(self):
        return "child method"

child = Child()

print(child.value)  # "child" (Child's override)
print(child.method())  # "child method" (Child's override)

# Check MRO
print(Child.__mro__)  # (Child, Parent, object)
```


### Exercise 5: Safe attribute operations

Write functions that safely use `hasattr()`, `getattr()`, and `delattr()`.

```python
def safe_get(obj, attr, default=None):
    return getattr(obj, attr, default)

def safe_delete(obj, attr):
    if hasattr(obj, attr):
        delattr(obj, attr)
        return True
    return False

class Data:
    def __init__(self):
        self.a = 1
        self.b = 2

data = Data()

print(safe_get(data, "a"))  # 1
print(safe_get(data, "c", 0))  # 0 (default)
print(safe_delete(data, "b"))  # True
print(safe_delete(data, "c"))  # False
```


***

## Interview Questions

### Question 1: Explain the attribute lookup order in Python

**Answer:**
Python follows this attribute lookup order:

1. **Instance `__dict__`**: Check `obj.__dict__` for the attribute
2. **Class `__dict__`**: Check `type(obj).__dict__` if not found in instance
3. **Inheritance chain**: Traverse parent classes using MRO (Method Resolution Order)
4. **`__getattr__`**: Call `obj.__getattr__(name)` if defined (fallback)
5. **`AttributeError`**: Raise if attribute not found anywhere
```python
class Example:
    def __init__(self):
        self.instance = "instance"
    
    def __getattr__(self, name):
        return f"dynamic: {name}"

obj = Example()

print(obj.instance)  # "instance" - from instance __dict__
print(obj.class_attr)  # AttributeError if not defined
print(obj.missing)  # "dynamic: missing" - from __getattr__
```


### Question 2: What is attribute shadowing? Give an example.

**Answer:**
**Attribute shadowing** occurs when an instance attribute has the same name as a class attribute. The instance attribute "shadows" (overrides) the class attribute for that instance.

```python
class Config:
    debug = False  # Class attribute

config = Config()
config.debug = True  # Instance attribute shadows class

print(config.debug)  # True - instance shadows
print(Config.debug)  # False - class unchanged

# Instance attribute is in __dict__
print("debug" in config.__dict__)  # True
```


### Question 3: How do `getattr()`, `setattr()`, and `delattr()` work?

**Answer:**

- **`getattr(obj, name, default)`**: Get attribute by name (string). Returns `default` if not found.
- **`setattr(obj, name, value)`**: Set attribute by name (string).
- **`delattr(obj, name)`**: Delete attribute by name (string).

```python
class Person:
    def __init__(self):
        self.name = "Alice"

p = Person()

# getattr
print(getattr(p, "name"))  # "Alice"
print(getattr(p, "age", 0))  # 0 (default)

# setattr
setattr(p, "age", 30)
print(p.age)  # 30

# delattr
delattr(p, "name")
# print(p.name)  # AttributeError!
```


### Question 4: What is the difference between instance and class attributes?

**Answer:**


| Aspect | Instance Attribute | Class Attribute |
| :-- | :-- | :-- |
| **Definition** | In `__init__` as `self.attr` | At class level |
| **Storage** | In `obj.__dict__` | In `Class.__dict__` |
| **Scope** | per instance | Shared across all instances |
| **Modification** | `obj.attr = value` | `Class.attr = value` |
| **Access** | `obj.attr` | `obj.attr` or `Class.attr` |

```python
class Counter:
    count = 0  # Class attribute
    
    def __init__(self):
        self.instance_count = 0  # Instance attribute

c1 = Counter()
c2 = Counter()

c1.instance_count = 5
c2.instance_count = 10

print(c1.instance_count)  # 5 (instance-specific)
print(c2.instance_count)  # 10 (instance-specific)

Counter.count = 100
print(c1.count)  # 100 (shared)
print(c2.count)  # 100 (shared)
```


### Question 5: How does inheritance affect attribute lookup?

**Answer:**
Inheritance extends attribute lookup through the **Method Resolution Order (MRO)**. If an attribute is not found in the instance or class, Python traverses parent classes in MRO order.

```python
class A:
    attr = "A"

class B(A):
    attr = "B"

class C(B):
    pass

obj = C()

print(obj.attr)  # "B" - found in B (first in MRO after C)
print(C.__mro__)  # (C, B, A, object)

# Lookup order:
# 1. C.__dict__ - not found
# 2. B.__dict__ - found! Return "B"
```


### Question 6: When would you use `__dict__` directly?

**Answer:**
Use `__dict__` directly when:

1. **Inspecting all attributes**: `obj.__dict__.items()`
2. **Dynamic attribute manipulation**: `obj.__dict__["new"] = value`
3. **Checking instance-specific attributes**: `"attr" in obj.__dict__`
4. **Serialization**: Convert object to dict for JSON
```python
class Data:
    def __init__(self):
        self.a = 1
        self.b = 2

obj = Data()

# Inspect all attributes
print(obj.__dict__)  # {'a': 1, 'b': 2}

# Dynamic manipulation
obj.__dict__["c"] = 3
print(obj.c)  # 3

# Check instance-specific
print("a" in obj.__dict__)  # True (instance)
print("class_attr" in obj.__dict__)  # False (class)

# Serialization
import json
print(json.dumps(obj.__dict__))  # '{"a": 1, "b": 2, "c": 3}'
```


***

## Summary

**Python Attribute Lookup Fundamentals:**

- **Attribute**: A value associated with an object (instance, class, or method)
- **Attribute Lookup**: The process Python uses to find attributes when accessing them
- **Lookup Order**: Instance `__dict__` → Class `__dict__` → Parent MRO → `__getattr__` → `AttributeError`

**Key Concepts:**


| Concept | Description |
| :-- | :-- |
| **Instance Attributes** | per-instance values stored in `obj.__dict__` |
| **Class Attributes** | Shared values stored in `Class.__dict__` |
| **Shadowing** | Instance attribute overrides class attribute |
| **MRO** | Method Resolution Order for inheritance lookup |
| **`__dict__`** | Dictionary storing attributes for instances and classes |

**Attribute Access Methods:**

- **Dot notation** (`obj.attr`): Most common, triggers lookup
- **`getattr()`**: Safe access with default value
- **`hasattr()`**: Check if attribute exists
- **`setattr()`**: Set attribute dynamically
- **`delattr()`**: Delete attribute dynamically

**Best Practices:**

1. Initialize instance attributes in `__init__`
2. Use class attributes for constants
3. Use `getattr()` for safe access
4. Avoid unintentional shadowing
5. Check `__dict__` for instance-specific attributes

Understanding attribute lookup is essential for debugging, performance optimization, and advanced Python patterns like decorators, proxies, and metaclasses.

***

*Part 1 covered fundamentals. Part 2 will explore advanced topics: `__getattr__`, `__getattribute__`, property descriptors, and descriptor protocol.*

