<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Instance Attributes and Class Attributes — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What are Attributes?](#what-are-attributes)
    - [Why Attributes Exist](#why-attributes-exist)
    - [State in Objects](#state-in-objects)
2. [Instance Attributes](#instance-attributes)
    - [Definition](#definition)
    - [Creating Instance Attributes](#creating-instance-attributes)
        - [Inside `__init__()`](#inside-__init__)
        - [Outside `__init__()`](#outside-__init__)
    - [Accessing Instance Attributes](#accessing-instance-attributes)
    - [Modifying Instance Attributes](#modifying-instance-attributes)
    - [Deleting Instance Attributes](#deleting-instance-attributes)
    - [Instance Attribute Storage](#instance-attribute-storage)
        - [Instance namespace](#instance-namespace)
        - [`__dict__`](#dict)
3. [Class Attributes](#class-attributes)
    - [Definition](#definition-class-attributes)
    - [Creating Class Attributes](#creating-class-attributes)
    - [Accessing Class Attributes](#accessing-class-attributes)
    - [Modifying Class Attributes](#modifying-class-attributes)
    - [Shared State](#shared-state)
4. [Instance vs Class Attributes](#instance-vs-class-attributes)
    - [Similarities](#similarities)
    - [Differences](#differences)
    - [Comparison Table](#comparison-table)
5. [Attribute Resolution Basics](#attribute-resolution-basics)
    - [Instance First](#instance-first)
    - [Class Fallback](#class-fallback)
6. [Practical Examples](#practical-examples)
    - [Employee Class](#employee-class)
    - [Student Class](#student-class)
    - [Configuration Class](#configuration-class)
7. [Common Mistakes](#common-mistakes)
8. [Best Practices](#best-practices)
9. [Exercises](#exercises)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)

***

## Introduction

### What are Attributes?

In Python, **attributes** are named values associated with an object or class. They represent data that belongs to that object or class. Attributes can be:

- **Instance attributes**: Data specific to each object instance
- **Class attributes**: Data shared across all instances of a class

```python
class Person:
    species = "Human"  # Class attribute
    
    def __init__(self, name):
        self.name = name  # Instance attribute

p = Person("Alice")
print(p.name)        # "Alice" - instance attribute
print(p.species)     # "Human" - class attribute
```


### Why Attributes Exist

Attributes exist to:

1. **Store state**: Hold data that represents the object's condition
2. **Encapsulate data**: Keep related data and methods together
3. **Enable customization**: Allow each object to have unique data
4. **Share common data**: Class attributes allow sharing data across instances

### State in Objects

**State** refers to the data stored in an object at a given time. Instance attributes maintain each object's unique state, while class attributes maintain shared state.

```python
class Counter:
    total_count = 0  # Shared state (class attribute)
    
    def __init__(self, name):
        self.name = name        # Unique state
        self.count = 0          # Unique state
    
    def increment(self):
        self.count += 1         # Modify unique state
        Counter.total_count += 1  # Modify shared state
```


***

## Instance Attributes

### Definition

**Instance attributes** are attributes that belong to a specific instance (object) of a class. Each object has its own separate copy of instance attributes.

Key characteristics:

- Created per instance
- Unique to each object
- Stored in the instance's `__dict__`
- Can be different for each object


### Creating Instance Attributes

#### Inside `__init__()`

The most common and recommended way to create instance attributes is inside the `__init__()` method using `self.attribute_name`.

```python
class Car:
    def __init__(self, make, model, year):
        self.make = make      # Instance attribute
        self.model = model    # Instance attribute
        self.year = year      # Instance attribute
        self.speed = 0        # Instance attribute with default value

# Create instances
car1 = Car("Toyota", "Camry", 2023)
car2 = Car("Honda", "Civic", 2022)

print(car1.make)  # "Toyota"
print(car2.make)  # "Honda" - different value
```


#### Outside `__init__()`

Instance attributes can also be created outside `__init__()` by assigning to `self` on an existing instance. This is less common but valid.

```python
class Person:
    def __init__(self, name):
        self.name = name

person = Person("Alice")

# Create instance attribute outside __init__()
person.age = 30
person.city = "Hyderabad"

print(person.age)    # 30
print(person.city)   # "Hyderabad"
```

**Warning**: Creating attributes outside `__init__()` can lead to inconsistent objects if some instances don't have certain attributes.

```python
class BadExample:
    def __init__(self, name):
        self.name = name

obj1 = BadExample("Alice")
obj2 = BadExample("Bob")

# Only obj1 has age attribute
obj1.age = 25

print(obj1.age)   # 25
print(obj2.age)   # AttributeError!
```


### Accessing Instance Attributes

Access instance attributes using the dot notation: `object.attribute_name`.

```python
class Book:
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages

book = Book("Python Guide", "John Doe", 350)

# Access instance attributes
print(book.title)    # "Python Guide"
print(book.author)   # "John Doe"
print(book.pages)    # 350
```

**Accessing non-existent attributes** raises an `AttributeError`:

```python
print(book.price)  # AttributeError: 'Book' object has no attribute 'price'
```

Use `getattr()` for safe access with a default value:

```python
price = getattr(book, 'price', 0)  # Returns 0 if 'price' doesn't exist
print(price)  # 0
```


### Modifying Instance Attributes

Modify instance attributes by reassigning them:

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

emp = Employee("Alice", 50000)

print(emp.salary)  # 50000

# Modify instance attribute
emp.salary = 55000
emp.name = "Alice Smith"

print(emp.salary)  # 55000
print(emp.name)    # "Alice Smith"
```

You can also modify attributes through methods:

```python
class BankAccount:
    def __init__(self, balance):
        self.balance = balance
    
    def deposit(self, amount):
        self.balance += amount  # Modify instance attribute
    
    def withdraw(self, amount):
        if amount <= self.balance:
            self.balance -= amount  # Modify instance attribute
            return True
        return False

account = BankAccount(1000)
account.deposit(500)
print(account.balance)  # 1500

account.withdraw(300)
print(account.balance)  # 1200
```


### Deleting Instance Attributes

Delete instance attributes using the `del` statement:

```python
class Product:
    def __init__(self, name, price, quantity):
        self.name = name
        self.price = price
        self.quantity = quantity

product = Product("Laptop", 1200, 5)

print(product.quantity)  # 5

# Delete instance attribute
del product.quantity

# Attempting to access deleted attribute raises AttributeError
try:
    print(product.quantity)
except AttributeError as e:
    print(e)  # 'Product' object has no attribute 'quantity'
```

Safe deletion using `delattr()`:

```python
delattr(product, 'price')  # Deletes 'price' attribute
```

Check if attribute exists before deleting:

```python
if hasattr(product, 'name'):
    del product.name
```


### Instance Attribute Storage

#### Instance namespace

Each instance has its own namespace where instance attributes are stored. This namespace is separate from the class namespace.

```python
class Example:
    def __init__(self, value):
        self.value = value

obj1 = Example(10)
obj2 = Example(20)

# Each instance has its own namespace
print(obj1.value)  # 10
print(obj2.value)  # 20
```


#### `__dict__`

Instance attributes are stored in the instance's `__dict__` attribute, which is a dictionary mapping attribute names to values.

```python
class Student:
    def __init__(self, name, age, grade):
        self.name = name
        self.age = age
        self.grade = grade

student = Student("Alice", 20, "A")

# View instance attributes as dictionary
print(student.__dict__)
# Output: {'name': 'Alice', 'age': 20, 'grade': 'A'}

# Modify attributes through __dict__
student.__dict__['age'] = 21
print(student.age)  # 21

# Add new attribute through __dict__
student.__dict__['city'] = "Hyderabad"
print(student.city)  # "Hyderabad"
```

Access `__dict__` directly:

```python
class Counter:
    def __init__(self):
        self.count = 0

c = Counter()
print(c.__dict__)  # {'count': 0}

c.__dict__['count'] = 10
print(c.count)  # 10
```

**Note**: `__dict__` is writable, but modifying it directly is less common than using dot notation.

***

## Class Attributes

### Definition

**Class attributes** are attributes defined at the class level (not inside methods). They are shared by all instances of the class.

Key characteristics:

- Defined at class level
- Shared across all instances
- Stored in the class's `__dict__`
- Same value for all instances (unless overridden)

```python
class Dog:
    species = "Canine"  # Class attribute
    
    def __init__(self, name):
        self.name = name  # Instance attribute

dog1 = Dog("Buddy")
dog2 = Dog("Max")

print(dog1.species)  # "Canine"
print(dog2.species)  # "Canine" - same value
print(Dog.species)   # "Canine" - accessed via class
```


### Creating Class Attributes

Define class attributes directly in the class body, outside any methods:

```python
class Circle:
    # Class attributes
    pi = 3.14159
    default_radius = 1
    
    def __init__(self, radius):
        self.radius = radius  # Instance attribute

# Access class attribute via class
print(Circle.pi)          # 3.14159
print(Circle.default_radius)  # 1

# Access via instance
c = Circle(5)
print(c.pi)  # 3.14159
```

Common use cases for class attributes:

```python
class Employee:
    # Class attributes
    company = "Tech Corp"      # Shared company name
    employees_count = 0        # Counter for all employees
    base_salary = 30000        # Default salary

    def __init__(self, name):
        self.name = name
        Employee.employees_count += 1  # Modify class attribute

emp1 = Employee("Alice")
emp2 = Employee("Bob")

print(Employee.employees_count)  # 2 - shared counter
print(Employee.company)          # "Tech Corp"
```


### Accessing Class Attributes

Class attributes can be accessed in two ways:

1. **Via the class**: `ClassName.attribute_name`
2. **Via an instance**: `instance.attribute_name`
```python
class Car:
    wheels = 4  # Class attribute
    brand = "Generic"  # Class attribute
    
    def __init__(self, model):
        self.model = model  # Instance attribute

# Access via class
print(Car.wheels)     # 4
print(Car.brand)      # "Generic"

# Access via instance
car = Car("Toyota")
print(car.wheels)     # 4
print(car.brand)      # "Generic"
print(car.model)      # "Toyota" - instance attribute
```

**Important**: When accessing via instance, Python first checks the instance namespace, then falls back to the class namespace.

### Modifying Class Attributes

Modify class attributes using the class name:

```python
class Organization:
    name = "Default Org"
    location = "Unknown"

print(Organization.name)  # "Default Org"

# Modify class attribute via class
Organization.name = "Tech Solutions"
Organization.location = "Hyderabad"

print(Organization.name)  # "Tech Solutions"
```

Access via instance reflects the change:

```python
org1 = Organization()
org2 = Organization()

print(org1.name)  # "Tech Solutions" - reflects class change
print(org2.name)  # "Tech Solutions"
```

** Critical distinction**: Assigning to `instance.attribute` creates/modifyes an *instance attribute*, not a class attribute!

```python
class Example:
    value = 10  # Class attribute

obj = Example()

print(obj.value)      # 10 - from class attribute

# This creates an INSTANCE attribute, not modifying class attribute
obj.value = 20

print(obj.value)      # 20 - from instance attribute
print(Example.value)  # 10 - class attribute unchanged

# All other instances still see class attribute
obj2 = Example()
print(obj2.value)     # 10 - from class attribute
```

To modify the class attribute (not create instance attribute):

```python
# Correct way to modify class attribute
Example.value = 30

print(obj.value)      # 30 - now instance attribute overridden
print(Example.value)  # 30 - class attribute modified
print(obj2.value)     # 30 - now sees modified class attribute
```


### Shared State

Class attributes provide **shared state** across all instances. This is useful for counters, constants, and configuration.

```python
class User:
    # Shared state - tracks all users
    total_users = 0
    users_list = []
    
    def __init__(self, username):
        self.username = username
        User.total_users += 1          # Modify shared counter
        User.users_list.append(username)  # Modify shared list

user1 = User("alice")
user2 = User("bob")
user3 = User("charlie")

print(User.total_users)     # 3 - shared across all instances
print(User.users_list)      # ['alice', 'bob', 'charlie']
print(user1.users_list)     # ['alice', 'bob', 'charlie'] - same list
```

**Warning**: Mutable class attributes (like lists, dicts) can lead to unexpected behavior:

```python
class BadExample:
    items = []  # Mutable class attribute - SHARED!
    
    def add_item(self, item):
        self.items.append(item)

obj1 = BadExample()
obj2 = BadExample()

obj1.add_item("Apple")
obj2.add_item("Banana")

print(obj1.items)  # ['Apple', 'Banana'] - both items!
print(obj2.items)  # ['Apple', 'Banana'] - both items!
print(BadExample.items)  # ['Apple', 'Banana'] - shared list
```

**Fix**: Use instance attributes for mutable data:

```python
class GoodExample:
    def __init__(self):
        self.items = []  # Instance attribute - NOT shared
    
    def add_item(self, item):
        self.items.append(item)

obj1 = GoodExample()
obj2 = GoodExample()

obj1.add_item("Apple")
obj2.add_item("Banana")

print(obj1.items)  # ['Apple'] - separate!
print(obj2.items)  # ['Banana'] - separate!
```


***

## Instance vs Class Attributes

### Similarities

| Aspect | Both Share |
| :-- | :-- |
| **Access syntax** | Both use dot notation: `object.attribute` |
| **Naming** | Both follow Python naming conventions |
| **Type** | Both can hold any Python object (int, str, list, etc.) |
| **Modification** | Both can be modified (with caveats for class attributes) |
| **Deletion** | Both can be deleted with `del` |

### Differences

| Aspect | Instance Attributes | Class Attributes |
| :-- | :-- | :-- |
| **Definition location** | Inside methods (usually `__init__`) using `self` | At class level, outside methods |
| **Ownership** | Belong to specific instance | Belong to class |
| **Sharing** | Not shared - unique per instance | Shared across all instances |
| **Storage** | In instance's `__dict__` | In class's `__dict__` |
| **Creation time** | When instance is created (or later) | When class is defined |
| **Default values** | Each instance gets its own copy | Single copy shared by all |
| **Use case** | Object-specific data | Constants, counters, shared config |

### Comparison Table

| Feature | Instance Attribute | Class Attribute |
| :-- | :-- | :-- |
| **Created with** | `self.attr = value` | `attr = value` (class level) |
| **Per instance?** | Yes | No |
| **Same value for all?** | No | Yes (unless overridden) |
| **Access via class** | No (raises AttributeError) | Yes |
| **Access via instance** | Yes | Yes (with fallback) |
| **Memory** | Stored per instance | Stored once in class |
| **Best for** | Unique data | Shared data, constants |

```python
class Example:
    class_attr = "class"  # Class attribute
    
    def __init__(self, value):
        self.instance_attr = value  # Instance attribute

e1 = Example("value1")
e2 = Example("value2")

# Instance attributes are different
print(e1.instance_attr)  # "value1"
print(e2.instance_attr)  # "value2"

# Class attribute is same
print(e1.class_attr)     # "class"
print(e2.class_attr)     # "class"
print(Example.class_attr) # "class"

# Cannot access instance attribute via class
try:
    print(Example.instance_attr)
except AttributeError as e:
    print(e)  # 'Example' object has no attribute 'instance_attr'
```


***

## Attribute Resolution Basics

Python uses a specific order to resolve attribute access, known as the **attribute resolution order**.

### Instance First

When accessing `object.attribute`, Python first checks the instance's `__dict__`.

```python
class Example:
    value = "class_value"  # Class attribute
    
    def __init__(self):
        self.value = "instance_value"  # Instance attribute

obj = Example()

# Instance attribute found first
print(obj.value)  # "instance_value"
```


### Class Fallback

If the attribute is not found in the instance, Python falls back to the class's `__dict__`.

```python
class Example:
    value = "class_value"  # Class attribute
    another = "class_another"

obj = Example()

# No instance attribute 'value', so class attribute is used
print(obj.value)  # "class_value"

# Another class attribute
print(obj.another)  # "class_another"
```

**Complete resolution order**:

```python
class Parent:
    attr = "parent"

class Child(Parent):
    attr = "child"
    
    def __init__(self):
        self.attr = "instance"

obj = Child()

print(obj.attr)  # "instance" - instance first
```

If no instance attribute:

```python
class Parent:
    attr = "parent"

class Child(Parent):
    attr = "child"

obj = Child()

print(obj.attr)  # "child" - class attribute (Child's)
```

**Resolution order summary**:

1. Instance's `__dict__`
2. Class's `__dict__`
3. Parent classes' `__dict__` (inheritance)
4. Raises `AttributeError` if not found
```python
class A:
    value = "A"

class B(A):
    value = "B"

class C(B):
    def __init__(self):
        self.value = "C_instance"

obj = C()

print(obj.value)  # "C_instance" - instance first
```

Without instance attribute:

```python
class A:
    value = "A"

class B(A):
    value = "B"

class C(B):
    pass

obj = C()

print(obj.value)  # "B" - class attribute from B (first parent with it)
```


***

## Practical Examples

### Employee Class

```python
class Employee:
    # Class attributes (shared)
    company = "Tech Corp"
    total_employees = 0
    base_salary = 30000
    
    def __init__(self, name, position, salary=None):
        # Instance attributes (unique)
        self.name = name
        self.position = position
        self.salary = salary if salary is not None else self.base_salary
        self.employee_id = Employee.total_employees + 1
        Employee.total_employees += 1
    
    def get_info(self):
        return f"{self.name} ({self.position}) - ${self.salary}"
    
    def promote(self, amount):
        self.salary += amount
        return f"{self.name} promoted! New salary: ${self.salary}"

# Create employees
emp1 = Employee("Alice", "Developer", 45000)
emp2 = Employee("Bob", "Designer", 40000)
emp3 = Employee("Charlie", "Manager")  # Uses base_salary

# Instance attributes are unique
print(emp1.name)      # "Alice"
print(emp2.name)      # "Bob"
print(emp3.name)      # "Charlie"
print(emp1.employee_id)  # 1
print(emp2.employee_id)  # 2
print(emp3.employee_id)  # 3

# Class attributes are shared
print(Employee.company)        # "Tech Corp"
print(emp1.company)            # "Tech Corp"
print(Employee.total_employees)  # 3
print(emp1.total_employees)    # 3

# Modify instance attribute
print(emp1.get_info())  # "Alice (Developer) - $45000"
print(emp1.promote(5000))  # "Alice promoted! New salary: $50000"
print(emp1.get_info())  # "Alice (Developer) - $50000"

# Modify class attribute
Employee.base_salary = 35000
print(emp3.salary)  # 30000 (already set, not affected)
```


### Student Class

```python
class Student:
    # Class attributes
    school = "Hyderabad High School"
    total_students = 0
    grades = ["A", "B", "C", "D", "F"]
    
    def __init__(self, name, roll_number, grade=None):
        # Instance attributes
        self.name = name
        self.roll_number = roll_number
        self.grade = grade
        self.assignments_completed = 0
        self.attendance = 0
        Student.total_students += 1
    
    def complete_assignment(self):
        self.assignments_completed += 1
        return f"{self.name} completed {self.assignments_completed} assignments"
    
    def mark_attendance(self, present=True):
        if present:
            self.attendance += 1
        return f"{self.name} attendance: {self.attendance} days"
    
    def set_grade(self, grade):
        if grade in Student.grades:
            self.grade = grade
            return f"{self.name} grade set to {grade}"
        return f"Invalid grade: {grade}"

# Create students
s1 = Student("Alice", 101)
s2 = Student("Bob", 102)
s3 = Student("Charlie", 103, "A")

# Instance attributes
print(s1.name)           # "Alice"
print(s1.roll_number)    # 101
print(s1.assignments_completed)  # 0
print(s2.assignments_completed)  # 0 - separate!

# Class attributes
print(Student.school)        # "Hyderabad High School"
print(s1.school)             # "Hyderabad High School"
print(Student.total_students)  # 3
print(Student.grades)        # ["A", "B", "C", "D", "F"]

# Modify instance attributes
print(s1.complete_assignment())  # "Alice completed 1 assignments"
print(s1.complete_assignment())  # "Alice completed 2 assignments"
print(s2.complete_assignment())  # "Bob completed 1 assignments" - separate

print(s1.mark_attendance())  # "Alice attendance: 1 days"
print(s2.mark_attendance())  # "Bob attendance: 1 days"

# Set grade using class attribute
print(s1.set_grade("B"))  # "Alice grade set to B"
print(s1.set_grade("X"))  # "Invalid grade: X"

print(s1.grade)  # "B"
print(s3.grade)  # "A" - different grade
```


### Configuration Class

```python
class Configuration:
    # Class attributes - shared configuration
    app_name = "MyApp"
    version = "1.0.0"
    debug_mode = False
    max_connections = 100
    allowed_hosts = ["localhost", "127.0.0.1"]
    
    # Instance attributes - per-instance configuration overrides
    def __init__(self, instance_name):
        self.instance_name = instance_name
        self.debug_mode = Configuration.debug_mode  # Copy class default
        self.max_connections = Configuration.max_connections  # Copy class default
        self.custom_settings = {}  # Instance-specific (mutable!)
    
    def set_setting(self, key, value):
        self.custom_settings[key] = value
        return f"Set {key} = {value}"
    
    def get_setting(self, key):
        return self.custom_settings.get(key)
    
    def enable_debug(self):
        self.debug_mode = True
        return f"{self.instance_name}: Debug mode enabled"
    
    @classmethod
    def update_global_debug(cls, value):
        cls.debug_mode = value
        return f"Global debug_mode set to {value}"

# Create configuration instances
config1 = Configuration("Production")
config2 = Configuration("Development")

# Class attributes (global configuration)
print(Configuration.app_name)     # "MyApp"
print(Configuration.version)      # "1.0.0"
print(Configuration.debug_mode)   # False

# Instance attributes (overrides)
print(config1.instance_name)      # "Production"
print(config2.instance_name)      # "Development"

# Initially copies class defaults
print(config1.debug_mode)         # False
print(config2.debug_mode)         # False

# Modify instance attribute
print(config2.enable_debug())     # "Development: Debug mode enabled"
print(config2.debug_mode)         # True - instance override
print(config1.debug_mode)         # False - still False!

# Instance-specific settings
print(config1.set_setting("timeout", 30))  # "Set timeout = 30"
print(config1.set_setting("cache", True))  # "Set cache = True"

print(config1.get_setting("timeout"))  # 30
print(config2.get_setting("timeout"))  # None - separate settings!

# Modify class attribute (affects all future instances)
Configuration.update_global_debug(True)
print(Configuration.debug_mode)   # True

# New instance gets updated default
config3 = Configuration("Testing")
print(config3.debug_mode)         # True - new default
print(config1.debug_mode)         # True - still False (has instance override)
```


***

## Common Mistakes

### 1. Mistaking Instance Attribute for Class Attribute

```python
class Bad:
    def __init__(self, value):
        self.value = value  # This is INSTANCE attribute

class Good:
    value = 10  # This is CLASS attribute
```


### 2. Using Mutable Class Attributes

```python
# WRONG -共享 mutable class attribute
class User:
    permissions = []  # SHARED across all instances!
    
    def add_permission(self, perm):
        self.permissions.append(perm)

u1 = User()
u2 = User()

u1.add_permission("read")
u2.add_permission("write")

print(u1.permissions)  # ['read', 'write'] - WRONG!
print(u2.permissions)  # ['read', 'write'] - WRONG!

# CORRECT - use instance attribute
class User:
    def __init__(self):
        self.permissions = []  # NOT shared
    
    def add_permission(self, perm):
        self.permissions.append(perm)

u1 = User()
u2 = User()

u1.add_permission("read")
u2.add_permission("write")

print(u1.permissions)  # ['read'] - correct!
print(u2.permissions)  # ['write'] - correct!
```


### 3. Accidentally Creating Instance Attribute

```python
class Counter:
    total = 0  # Class attribute

c1 = Counter()
c2 = Counter()

c1.total = 10  # WRONG - creates INSTANCE attribute!
# Does NOT modify class attribute

print(c1.total)    # 10 - instance attribute
print(c2.total)    # 0 - class attribute
print(Counter.total)  # 0 - class attribute unchanged

# CORRECT - modify class attribute properly
Counter.total = 20

print(c1.total)    # 20 - now instance attribute still exists
print(c2.total)    # 20 - class attribute
print(Counter.total)  # 20
```


### 4. Accessing Instance Attribute via Class

```python
class Example:
    def __init__(self):
        self.value = 10  # Instance attribute

obj = Example()

print(obj.value)      # 10 - works
print(Example.value)  # AttributeError! - instance attributes don't exist on class
```


### 5. Assuming Class Attribute Changes Don't Affect Existing Instances

```python
class Product:
    price = 100  # Class attribute

p1 = Product()
p2 = Product()

print(p1.price)  # 100
print(p2.price)  # 100

Product.price = 150  # Modify class attribute

print(p1.price)  # 150 - affects existing instances!
print(p2.price)  # 150 - affects existing instances!
```

**Exception**: If instance has its own attribute with same name:

```python
class Product:
    price = 100

p1 = Product()
p1.price = 120  # Instance attribute created

Product.price = 150  # Class attribute changed

print(p1.price)  # 120 - instance attribute wins!
print(p2.price)  # 150 - class attribute
```


***

## Best Practices

### 1. Define Instance Attributes in `__init__()`

```python
# GOOD
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

# BAD - inconsistent attributes
class Person:
    def __init__(self, name):
        self.name = name
    
    def set_age(self, age):
        self.age = age  # Created outside __init__
```


### 2. Use Class Attributes for Constants

```python
class Math:
    PI = 3.14159
    E = 2.71828
    MAX_VALUE = 1000000

class Color:
    RED = (255, 0, 0)
    GREEN = (0, 255, 0)
    BLUE = (0, 0, 255)
```


### 3. Use Class Attributes for Counters

```python
class Order:
    total_orders = 0
    
    def __init__(self, customer):
        self.customer = customer
        Order.total_orders += 1
```


### 4. Avoid Mutable Class Attributes

```python
# BAD
class Team:
    members = []  # Mutable - SHARED!
    
    def add_member(self, member):
        self.members.append(member)

# GOOD
class Team:
    def __init__(self):
        self.members = []  # Instance attribute - NOT shared
    
    def add_member(self, member):
        self.members.append(member)
```


### 5. Use `@classmethod` for Class Attribute Modifications

```python
class Database:
    connection_count = 0
    
    @classmethod
    def increment_connection(cls):
        cls.connection_count += 1
    
    @classmethod
    def get_connection_count(cls):
        return cls.connection_count

Database.increment_connection()
print(Database.get_connection_count())  # 1
```


### 6. Document Attributes Clearly

```python
class Employee:
    """Employee class with instance and class attributes."""
    
    company = "Tech Corp"  # Class attribute: company name (shared)
    total_employees = 0    # Class attribute: counter (shared)
    
    def __init__(self, name, salary):
        self.name = name   # Instance attribute: employee name (unique)
        self.salary = salary  # Instance attribute: salary (unique)
```


### 7. Use `getattr()` for Safe Access

```python
class Product:
    def __init__(self, name):
        self.name = name

p = Product("Laptop")

# Safe access with default
price = getattr(p, 'price', 0)  # Returns 0 if 'price' doesn't exist
```


### 8. Check Attribute Existence Before Access

```python
class Config:
    def __init__(self):
        self.debug = True

cfg = Config()

if hasattr(cfg, 'debug'):
    print(cfg.debug)  # Safe to access

if 'debug' in cfg.__dict__:
    print("debug is instance attribute")
```


***

## Exercises

### Exercise 1: Basic Instance Attributes

Create a `Book` class with instance attributes `title`, `author`, and `pages`. Create two books and print their attributes.

```python
class Book:
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages

book1 = Book("Python Guide", "John Doe", 350)
book2 = Book("Data Science", "Jane Smith", 500)

print(book1.title)   # "Python Guide"
print(book2.author)  # "Jane Smith"
```


### Exercise 2: Class Attribute Counter

Create a `Vehicle` class with a class attribute `total_vehicles` that counts all vehicles created.

```python
class Vehicle:
    total_vehicles = 0
    
    def __init__(self, type):
        self.type = type
        Vehicle.total_vehicles += 1

v1 = Vehicle("Car")
v2 = Vehicle("Bike")
v3 = Vehicle("Truck")

print(Vehicle.total_vehicles)  # 3
```


### Exercise 3: Modify Instance Attributes

Create a `BankAccount` class with `balance` instance attribute. Add `deposit()` and `withdraw()` methods.

```python
class BankAccount:
    def __init__(self, balance):
        self.balance = balance
    
    def deposit(self, amount):
        self.balance += amount
    
    def withdraw(self, amount):
        if amount <= self.balance:
            self.balance -= amount
            return True
        return False

account = BankAccount(1000)
account.deposit(500)
print(account.balance)  # 1500

account.withdraw(300)
print(account.balance)  # 1200
```


### Exercise 4: Class vs Instance Attribute

Create a `Player` class with class attribute `game_name` and instance attribute `score`. Show the difference.

```python
class Player:
    game_name = "Super Game"  # Class attribute
    
    def __init__(self, name):
        self.name = name      # Instance attribute
        self.score = 0        # Instance attribute

p1 = Player("Alice")
p2 = Player("Bob")

print(Player.game_name)  # "Super Game"
print(p1.game_name)      # "Super Game"
print(p1.name)           # "Alice"
print(p2.name)           # "Bob"
```


### Exercise 5: Delete Attributes

Create a `Product` class, create an instance, add an attribute, then delete it.

```python
class Product:
    def __init__(self, name):
        self.name = name

product = Product("Laptop")
product.price = 1200

print(product.price)  # 1200
del product.price

try:
    print(product.price)
except AttributeError:
    print("Attribute deleted successfully")
```


***

## Interview Questions

### Question 1: Explain the difference between instance and class attributes

**Answer**: Instance attributes belong to specific object instances and are unique to each object. They are created using `self.attribute = value` inside methods (typically `__init__()`). Class attributes belong to the class itself and are shared across all instances. They are defined at the class level outside methods. Instance attributes are stored in the instance's `__dict__`, while class attributes are stored in the class's `__dict__`.

### Question 2: What happens when you assign a value to `instance.attribute` if a class attribute with the same name exists?

**Answer**: It creates a new **instance attribute** that overrides the class attribute for that specific instance. The class attribute remains unchanged and is still accessible via other instances and the class itself.

```python
class Example:
    value = 10  # Class attribute

obj = Example()
obj.value = 20  # Creates instance attribute

print(obj.value)      # 20 (instance attribute)
print(Example.value)  # 10 (class attribute unchanged)
```


### Question 3: How do you access an attribute that might not exist without raising an error?

**Answer**: Use `getattr(object, attribute_name, default_value)`:

```python
value = getattr(obj, 'attribute', default_value)
```

Or check with `hasattr()` first:

```python
if hasattr(obj, 'attribute'):
    value = obj.attribute
```


### Question 4: What is `__dict__` and how is it used with attributes?

**Answer**: `__dict__` is a dictionary that stores an object's attributes. For instances, it contains instance attributes. For classes, it contains class attributes and methods.

```python
class Example:
    class_attr = 10
    
    def __init__(self):
        self.instance_attr = 20

obj = Example()

print(obj.__dict__)  # {'instance_attr': 20}
print(Example.__dict__)  # Contains 'class_attr', methods, etc.
```


### Question 5: Why should you avoid mutable class attributes?

**Answer**: Mutable class attributes (lists, dicts, sets) are shared across all instances. Modifying them through one instance affects all instances, leading to unexpected behavior.

```python
# BAD
class Team:
    members = []  # Shared!
    
    def add(self, member):
        self.members.append(member)

# GOOD
class Team:
    def __init__(self):
        self.members = []  # Instance-specific
```


### Question 6: What is the attribute resolution order in Python?

**Answer**: Python resolves attributes in this order:

1. Instance's `__dict__`
2. Class's `__dict__`
3. Parent classes' `__dict__` (following inheritance)
4. Raises `AttributeError` if not found

### Question 7: How do you create a class attribute that tracks the number of instances?

**Answer**: Use a class attribute incremented in `__init__()`:

```python
class Counter:
    count = 0
    
    def __init__(self):
        Counter.count += 1
```


### Question 8: Can you modify a class attribute through an instance? What's the correct way?

**Answer**: Assigning `instance.attr = value` creates an instance attribute, not modifying the class attribute. To modify the class attribute, use `ClassName.attr = value`:

```python
class Example:
    value = 10

obj = Example()

# Wrong - creates instance attribute
obj.value = 20

# Correct - modifies class attribute
Example.value = 30
```


***

## Summary

**Instance Attributes**:

- Belong to specific object instances
- Unique to each object
- Created with `self.attribute = value` in `__init__()`
- Stored in instance's `__dict__`
- Best for object-specific data

**Class Attributes**:

- Belong to the class itself
- Shared across all instances
- Defined at class level: `attribute = value`
- Stored in class's `__dict__`
- Best for constants, counters, shared configuration

**Key Differences**:

- Instance attributes = unique per object
- Class attributes = shared across all objects
- Access via instance checks instance first, then class
- Modifying class attribute requires using class name

**Best Practices**:

- Define instance attributes in `__init__()`
- Use class attributes for constants and counters
- Avoid mutable class attributes
- Use `@classmethod` for class attribute modifications
- Document attributes clearly

Understanding instance and class attributes is fundamental to mastering Python's object-oriented programming and managing object state effectively.

