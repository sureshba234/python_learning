<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python classmethod and staticmethod — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [Why Methods Have Different Types](#why-methods-have-different-types)
    - [Instance Methods](#instance-methods-Overview)
    - [Class Methods](#class-methods-overview)
    - [Static Methods](#static-methods-overview)
    - [Comparison Overview](#comparison-overview)
2. [Instance Methods](#instance-methods)
    - [self parameter](#self-parameter)
    - [Accessing instance attributes](#accessing-instance-attributes)
    - [Accessing class attributes](#accessing-class-attributes)
    - [Examples](#instance-method-examples)
3. [@classmethod](#classmethod)
    - [What is a class method?](#what-is-a-class-method)
    - [cls parameter](#cls-parameter)
    - [Accessing class state](#accessing-class-state)
    - [Modifying class state](#modifying-class-state)
    - [Examples](#classmethod-examples)
4. [@staticmethod](#staticmethod)
    - [What is a static method?](#what-is-a-static-method)
    - [No self](#no-self)
    - [No cls](#no-cls)
    - [Utility methods](#utility-methods)
    - [Examples](#staticmethod-examples)
5. [Comparison](#comparison)
    - [Instance Method vs Class Method](#instance-method-vs-class-method)
    - [Instance Method vs Static Method](#instance-method-vs-static-method)
    - [Class Method vs Static Method](#class-method-vs-static-method)
6. [Real-World Examples](#real-world-examples)
    - [Employee Class](#employee-class)
    - [Configuration Class](#configuration-class)
    - [Utility Class](#utility-class)
    - [Factory Pattern](#factory-pattern)
7. [Common Mistakes](#common-mistakes)
8. [Best Practices](#best-practices)
9. [Exercises](#exercises)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)

***

## Introduction

### Why Methods Have Different Types

Python classes support three distinct method types because different operations have different needs:


| Scenario | Method Type Needed |
| :-- | :-- |
| Operation needs specific object data | Instance Method |
| Operation needs class-wide data | Class Method |
| Operation needs neither object nor class data | Static Method |

Having different method types makes code:

- **More readable** - method type signals intent
- **More maintainable** - clear separation of concerns
- **More flexible** - supports different usage patterns
- **More Pythonic** - follows language conventions


### Instance Methods

**Instance methods** are the most common method type. They operate on a specific instance of a class.

```python
class Person:
    def __init__(self, name):
        self.name = name
    
    def greet(self):  # Instance method
        return f"Hello, I'm {self.name}"
```

**Key characteristics:**

- First parameter is `self` (the instance)
- Can access and modify instance attributes
- Can access class attributes
- Called on instances: `person.greet()`


### Class Methods

**Class methods** operate on the class itself rather than a specific instance. They use the `@classmethod` decorator.

```python
class Person:
    population = 0
    
    def __init__(self, name):
        self.name = name
        Person.population += 1
    
    @classmethod
    def get_population(cls):  # Class method
        return cls.population
```

**Key characteristics:**

- First parameter is `cls` (the class)
- Decorated with `@classmethod`
- Can access and modify class attributes
- Cannot access instance attributes
- Called on class or instance: `Person.get_population()` or `person.get_population()`


### Static Methods

**Static methods** are utility functions that belong to the class but don't need access to instance or class data. They use the `@staticmethod` decorator.

```python
class Person:
    def __init__(self, name):
        self.name = name
    
    @staticmethod
    def is_adult(age):  # Static method
        return age >= 18
```

**Key characteristics:**

- No `self` or `cls` parameter
- Decorated with `@staticmethod`
- Cannot access instance or class attributes
- Pure utility functions
- Called on class or instance: `Person.is_adult(20)` or `person.is_adult(20)`


### Comparison Overview

| Aspect | Instance Method | Class Method | Static Method |
| :-- | :-- | :-- | :-- |
| **Decorator** | None | `@classmethod` | `@staticmethod` |
| **First Parameter** | `self` | `cls` | None |
| **Access Instance** | ✓ Yes | ✗ No | ✗ No |
| **Access Class** | ✓ Yes | ✓ Yes | ✗ No |
| **Called On** | Instance | Class/Instance | Class/Instance |
| **Primary Use** | Object operations | Class operations | Utility functions |
| **Inheritance** | Instance-specific | Inherits to subclass | Inherits to subclass |


***

## Instance Methods

### self parameter

The `self` parameter represents **the specific instance** of the class that's calling the method.

```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand  # Instance attribute
        self.model = model  # Instance attribute
    
    def drive(self):  # Instance method
        # self refers to the specific car object
        return f"Driving {self.brand} {self.model}"
```

**Why `self` is explicit:**

- Python doesn't automatically bind methods to instances
- `self` makes it clear which data belongs to the instance
- Allows multiple instances to coexist with separate data

```python
car1 = Car("Toyota", "Camry")
car2 = Car("Tesla", "Model 3")

print(car1.drive())  # "Driving Toyota Camry"
print(car2.drive())  # "Driving Tesla Model 3"
```

Each instance has its own `brand` and `model` stored via `self`.

### Accessing instance attributes

Instance methods can read and modify **instance attributes** (data specific to each object).

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary
        self.projects = []  # Instance attribute
    
    def add_project(self, project_name):  # Instance method
        # Modifying instance attribute
        self.projects.append(project_name)
        return f"Added {project_name} to {self.name}'s projects"
    
    def get_salary_with_bonus(self, bonus_percent):  # Instance method
        # Reading and计算 with instance attribute
        bonus = self.salary * (bonus_percent / 100)
        return self.salary + bonus
    
    def get_project_count(self):  # Instance method
        # Reading instance attribute
        return len(self.projects)
```

```python
emp = Employee("Alice", 50000)

print(emp.add_project("Web App"))  # "Added Web App to Alice's projects"
print(emp.add_project("Mobile App"))  # "Added Mobile App to Alice's projects"

print(emp.get_project_count())  # 2
print(emp.get_salary_with_bonus(10))  # 55000.0
```


### Accessing class attributes

Instance methods can also access **class attributes** (data shared across all instances).

```python
class BankAccount:
    # Class attribute (shared by all instances)
    interest_rate = 0.05
    account_count = 0
    
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance
        BankAccount.account_count += 1  # Modify class attribute
    
    def apply_interest(self):  # Instance method
        # Access class attribute
        interest = self.balance * BankAccount.interest_rate
        self.balance += interest
        return f"Applied {BankAccount.interest_rate*100}% interest"
    
    def get_total_accounts(self):  # Instance method
        # Access class attribute
        return BankAccount.account_count
    
    def update_interest_rate(self, new_rate):  # Instance method
        # Modify class attribute (affects all instances)
        BankAccount.interest_rate = new_rate
        return f"Interest rate updated to {new_rate*100}%"
```

```python
account1 = BankAccount("John", 1000)
account2 = BankAccount("Jane", 2000)

print(account1.get_total_accounts())  # 2

print(account1.apply_interest())  # "Applied 5.0% interest"
print(account1.balance)  # 1050.0

# Change class attribute via instance method
account1.update_interest_rate(0.08)

print(account2.apply_interest())  # Applies 8% now
print(account2.balance)  # 2160.0 (was 2000 + 160)
```


### Instance Method Examples

#### Example 1: Student Class

```python
class Student:
    school_name = "Springfield High"  # Class attribute
    
    def __init__(self, name, grade):
        self.name = name
        self.grade = grade
        self.subjects = []
        self.scores = {}
    
    def add_subject(self, subject):  # Instance method
        self.subjects.append(subject)
        return f"Added {subject} to {self.name}'s subjects"
    
    def set_score(self, subject, score):  # Instance method
        self.scores[subject] = score
        return f"Set {subject} score to {score}"
    
    def get_average_score(self):  # Instance method
        if not self.scores:
            return 0
        return sum(self.scores.values()) / len(self.scores)
    
    def get_school_info(self):  # Instance method accessing class attribute
        return f"{self.name} is at {self.school_name}, Grade {self.grade}"
    
    def is_passing(self):  # Instance method
        average = self.get_average_score()
        return average >= 50

# Usage
student = Student("Alice", 10)
print(student.add_subject("Math"))  # "Added Math to Alice's subjects"
print(student.add_subject("Science"))  # "Added Science to Alice's subjects"

print(student.set_score("Math", 85))  # "Set Math score to 85"
print(student.set_score("Science", 90))  # "Set Science score to 90"

print(student.get_average_score())  # 87.5
print(student.get_school_info())  # "Alice is at Springfield High, Grade 10"
print(student.is_passing())  # True
```


#### Example 2: Rectangle Class

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):  # Instance method
        return self.width * self.height
    
    def perimeter(self):  # Instance method
        return 2 * (self.width + self.height)
    
    def is_square(self):  # Instance method
        return self.width == self.height
    
    def scale(self, factor):  # Instance method modifying state
        self.width *= factor
        self.height *= factor
        return f"Scaled by {factor}x"
    
    def __str__(self):  # Instance method (special)
        return f"Rectangle({self.width}x{self.height})"

# Usage
rect = Rectangle(4, 5)
print(rect.area())  # 20
print(rect.perimeter())  # 36
print(rect.is_square())  # False

print(rect.scale(2))  # "Scaled by 2x"
print(rect)  # Rectangle(8x10)
print(rect.area())  # 80
```


***

## @classmethod

### What is a class method?

A **class method** is a method that receives the class as its first parameter (`cls`) instead of an instance (`self`). It's decorated with `@classmethod`.

```python
class MyClass:
    @classmethod
    def my_class_method(cls):
        # cls refers to the class itself (MyClass)
        return f"Called on {cls.__name__}"
```

**Key differences from instance methods:**


| Instance Method | Class Method |
| :-- | :-- |
| `def method(self):` | `@classmethod`<br>`def method(cls):` |
| `self` = instance | `cls` = class |
| Called: `obj.method()` | Called: `Class.method()` or `obj.method()` |
| Needs instance | Works without instance |

### cls parameter

The `cls` parameter is the **class itself**, not an instance. You can use it to:

1. Access class attributes
2. Create new instances
3. Reference the class name
4. Call other class methods
```python
class Person:
    species = "Human"  # Class attribute
    
    def __init__(self, name):
        self.name = name
    
    @classmethod
    def get_species(cls):  # cls is Person class
        return cls.species  # Access class attribute
    
    @classmethod
    def create_anonymous(cls):  # cls is Person class
        # Create new instance using cls
        return cls("Anonymous")
    
    @classmethod
    def class_info(cls):
        return f"Class: {cls.__name__}, Species: {cls.species}"
```

```python
# Access via class
print(Person.get_species())  # "Human"
print(Person.class_info())  # "Class: Person, Species: Human"

# Create instance via class method
person = Person.create_anonymous()
print(person.name)  # "Anonymous"

# Also works when called from instance
p = Person("Alice")
print(p.get_species())  # "Human" (but cls is still Person)
```


### Accessing class state

Class methods can read class attributes (state shared across all instances).

```python
class Counter:
    count = 0  # Class attribute (class state)
    
    def __init__(self, name):
        self.name = name
    
    @classmethod
    def get_count(cls):  # Reading class state
        return cls.count
    
    @classmethod
    def get_class_name(cls):
        return cls.__name__
    
    @classmethod
    def reset_all(cls):
        cls.count = 0
        return "All counters reset"

# Usage
c1 = Counter("Counter1")
c2 = Counter("Counter2")

print(Counter.get_count())  # 0
print(Counter.get_class_name())  # "Counter"
print(Counter.reset_all())  # "All counters reset"
```


### Modifying class state

Class methods can modify class attributes, affecting **all instances**.

```python
class Employee:
    employee_count = 0
    minimum_salary = 30000
    
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary
        Employee.employee_count += 1
    
    @classmethod
    def get_employee_count(cls):
        return cls.employee_count
    
    @classmethod
    def set_minimum_salary(cls, new_salary):
        cls.minimum_salary = new_salary
        return f"Minimum salary set to {new_salary}"
    
    @classmethod
    def is_salary_valid(cls, salary):
        return salary >= cls.minimum_salary
    
    def get_salary_status(self):
        # Can also access class attribute from instance
        return f"Salary valid: {self.is_salary_valid(self.salary)}"

# Usage
emp1 = Employee("Alice", 35000)
emp2 = Employee("Bob", 28000)

print(Employee.get_employee_count())  # 2
print(Employee.is_salary_valid(40000))  # True
print(Employee.is_salary_valid(25000))  # False

print(Employee.set_minimum_salary(32000))  # "Minimum salary set to 32000"

# Now affects all instances
print(emp1.get_salary_status())  # "Salary valid: True" (35000 >= 32000)
print(emp2.get_salary_status())  # "Salary valid: False" (28000 < 32000)
```


### ClassMethod Examples

#### Example 1: Date Class with Factory Methods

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
    
    def __str__(self):
        return f"{self.year}-{self.month}-{self.day}"

# Usage
date1 = Date(2024, 6, 15)
print(date1)  # 2024-6-15

date2 = Date.from_string("2024-12-31")
print(date2)  # 2024-12-31

date3 = Date.today()
print(date3)  # Current date

# Timestamp example (example timestamp: Jan 1, 2024)
date4 = Date.from_timestamp(1704067200)
print(date4)  # 2024-1-1
```


#### Example 2: Inheritance with Class Methods

```python
class Animal:
    species_count = 0
    category = "Animal"
    
    def __init__(self, name):
        self.name = name
        Animal.species_count += 1
    
    @classmethod
    def get_species_count(cls):
        return cls.species_count
    
    @classmethod
    def create(cls, name):
        """Factory method - uses cls to create correct type"""
        return cls(name)
    
    @classmethod
    def get_category(cls):
        return cls.category

class Dog(Animal):
    category = "Dog"
    
    def bark(self):
        return f"{self.name} says Woof!"

class Cat(Animal):
    category = "Cat"
    
    def meow(self):
        return f"{self.name} says Meow!"

# Usage
dog = Dog.create("Buddy")  # Uses Dog.create(), cls is Dog
cat = Cat.create("Whiskers")  # Uses Cat.create(), cls is Cat

print(dog.bark())  # "Buddy says Woof!"
print(cat.meow())  # "Whiskers says Meow!"

print(dog.get_category())  # "Dog" (not "Animal")
print(cat.get_category())  # "Cat" (not "Animal")

print(Dog.get_species_count())  # 2 (shared count)
```

**Key insight:** When `Dog.create()` is called, `cls` is `Dog`, not `Animal`. This enables proper inheritance.

#### Example 3: Configuration Manager

```python
class Config:
    _config = {
        "debug": False,
        "max_connections": 100,
        "timeout": 30
    }
    
    @classmethod
    def get(cls, key):
        """Get configuration value"""
        return cls._config.get(key)
    
    @classmethod
    def set(cls, key, value):
        """Set configuration value"""
        cls._config[key] = value
        return f"Set {key} = {value}"
    
    @classmethod
    def get_all(cls):
        """Get entire configuration"""
        return cls._config.copy()
    
    @classmethod
    def reset(cls):
        """Reset to default configuration"""
        cls._config = {
            "debug": False,
            "max_connections": 100,
            "timeout": 30
        }
        return "Configuration reset"
    
    @classmethod
    def is_debug_enabled(cls):
        return cls._config.get("debug", False)

# Usage
print(Config.get("debug"))  # False
print(Config.get("max_connections"))  # 100

print(Config.set("debug", True))  # "Set debug = True"
print(Config.is_debug_enabled())  # True

print(Config.set("timeout", 60))  # "Set timeout = 60"
print(Config.get_all())  # {'debug': True, 'max_connections': 100, 'timeout': 60}

print(Config.reset())  # "Configuration reset"
print(Config.get_all())  # Reset to defaults
```


***

## @staticmethod

### What is a static method?

A **static method** is a method that doesn't receive `self` or `cls`. It's a regular function that belongs to the class namespace. Decorated with `@staticmethod`.

```python
class MyClass:
    @staticmethod
    def my_static_method(x, y):
        # No self, no cls
        return x + y
```

**Key characteristics:**

- No implicit first parameter
- Cannot access instance or class attributes
- Pure utility function
- Called on class or instance


### No self

Static methods **don't have access to instance data** because they don't receive `self`.

```python
class Calculator:
    def __init__(self, value):
        self.value = value
    
    def add(self, x):  # Instance method - has self
        self.value += x
        return self.value
    
    @staticmethod
    def static_add(x, y):  # Static method - NO self
        # Cannot access self.value
        return x + y

# Usage
calc = Calculator(10)

print(calc.add(5))  # 15 (modifies instance)
print(calc.static_add(5, 3))  # 8 (no instance access)

# This would fail:
# @staticmethod
# def bad_method(cls):
#     return self.value  # ERROR: self not defined
```


### No cls

Static methods **don't have access to class data** because they don't receive `cls`.

```python
class MathUtils:
    version = "1.0"  # Class attribute
    
    @staticmethod
    def add(a, b):  # Static method - NO cls
        # Cannot access MathUtils.version
        return a + b
    
    @classmethod
    def get_version(cls):  # Class method - has cls
        return cls.version

# Usage
print(MathUtils.add(2, 3))  # 5
print(MathUtils.get_version())  # "1.0"

# This would fail in static method:
# @staticmethod
# def bad_version():
#     return version  # ERROR: version not defined
#     return cls.version  # ERROR: cls not defined
```


### Utility methods

Static methods are ideal for **utility functions** that:

- Don't need instance data
- Don't need class data
- Related to the class conceptually
- Can be called without creating an instance

```python
class StringUtils:
    @staticmethod
    def is_palindrome(s):
        return s == s[::-1]
    
    @staticmethod
    def count_words(s):
        return len(s.split())
    
    @staticmethod
    def to_snake_case(s):
        return s.lower().replace(" ", "_")

class Validators:
    @staticmethod
    def is_valid_email(email):
        return "@" in email and "." in email
    
    @staticmethod
    def is_valid_age(age):
        return 0 <= age <= 150
    
    @staticmethod
    def is_non_empty_string(s):
        return isinstance(s, str) and len(s) > 0

# Usage
print(StringUtils.is_palindrome("radar"))  # True
print(StringUtils.count_words("Hello world"))  # 2
print(StringUtils.to_snake_case("Hello World"))  # "hello_world"

print(Validators.is_valid_email("test@example.com"))  # True
print(Validators.is_valid_age(25))  # True
print(Validators.is_non_empty_string("Hello"))  # True
```


### StaticMethod Examples

#### Example 1: Data Validation Class

```python
class DataValidator:
    @staticmethod
    def is_positive(number):
        return number > 0
    
    @staticmethod
    def is_negative(number):
        return number < 0
    
    @staticmethod
    def is_within_range(number, min_val, max_val):
        return min_val <= number <= max_val
    
    @staticmethod
    def is_valid_percentage(percentage):
        return 0 <= percentage <= 100
    
    @staticmethod
    def sanitize_string(s):
        if not isinstance(s, str):
            return ""
        return s.strip().lower()
    
    @staticmethod
    def validate_user_data(data):
        errors = []
        
        if not DataValidator.is_non_empty_string(data.get("name", "")):
            errors.append("Name is required")
        
        age = data.get("age")
        if age is None or not DataValidator.is_within_range(age, 0, 150):
            errors.append("Age must be 0-150")
        
        email = data.get("email", "")
        if not DataValidator.is_valid_email(email):
            errors.append("Invalid email")
        
        return errors
    
    @staticmethod
    def is_non_empty_string(s):
        return isinstance(s, str) and len(s.strip()) > 0
    
    @staticmethod
    def is_valid_email(email):
        return isinstance(email, str) and "@" in email and "." in email

# Usage
print(DataValidator.is_positive(5))  # True
print(DataValidator.is_positive(-3))  # False

print(DataValidator.is_within_range(50, 0, 100))  # True
print(DataValidator.is_valid_percentage(75.5))  # True

print(DataValidator.sanitize_string("  Hello World  "))  # "hello world"

user_data = {
    "name": "Alice",
    "age": 25,
    "email": "alice@example.com"
}
print(DataValidator.validate_user_data(user_data))  # []

user_data_invalid = {
    "name": "",
    "age": 200,
    "email": "invalid"
}
print(DataValidator.validate_user_data(user_data_invalid))  # ['Name is required', 'Age must be 0-150', 'Invalid email']
```


#### Example 2: Math Utilities

```python
class MathUtils:
    @staticmethod
    def factorial(n):
        if n < 0:
            raise ValueError("Factorial not defined for negative numbers")
        if n == 0 or n == 1:
            return 1
        result = 1
        for i in range(2, n + 1):
            result *= i
        return result
    
    @staticmethod
    def is_prime(n):
        if n < 2:
            return False
        if n == 2:
            return True
        if n % 2 == 0:
            return False
        for i in range(3, int(n**0.5) + 1, 2):
            if n % i == 0:
                return False
        return True
    
    @staticmethod
    def gcd(a, b):
        while b:
            a, b = b, a % b
        return a
    
    @staticmethod
    def lcm(a, b):
        return abs(a * b) // MathUtils.gcd(a, b)
    
    @staticmethod
    def power(base, exponent):
        return base ** exponent
    
    @staticmethod
    def square(n):
        return n * n
    
    @staticmethod
    def cube(n):
        return n * n * n

# Usage
print(MathUtils.factorial(5))  # 120
print(MathUtils.factorial(0))  # 1

print(MathUtils.is_prime(17))  # True
print(MathUtils.is_prime(18))  # False

print(MathUtils.gcd(48, 18))  # 6
print(MathUtils.lcm(4, 6))  # 12

print(MathUtils.power(2, 3))  # 8
print(MathUtils.square(5))  # 25
print(MathUtils.cube(3))  # 27
```


#### Example 3: String Processing Class

```python
class StringProcessor:
    @staticmethod
    def reverse(s):
        return s[::-1]
    
    @staticmethod
    def capitalize_words(s):
        return s.title()
    
    @staticmethod
    def remove_duplicates(s):
        result = ""
        for char in s:
            if char not in result:
                result += char
        return result
    
    @staticmethod
    def count_characters(s):
        return len(s)
    
    @staticmethod
    def count_words(s):
        return len(s.split())
    
    @staticmethod
    def is_alphabetic(s):
        return s.isalpha()
    
    @staticmethod
    def is_digit(s):
        return s.isdigit()
    
    @staticmethod
    def to_camel_case(s):
        words = s.lower().split()
        if not words:
            return ""
        return words[0] + "".join(word.capitalize() for word in words[1:])
    
    @staticmethod
    def truncate(s, max_length, suffix="..."):
        if len(s) <= max_length:
            return s
        return s[:max_length - len(suffix)] + suffix

# Usage
print(StringProcessor.reverse("hello"))  # "olleh"
print(StringProcessor.capitalize_words("hello world"))  # "Hello World"

print(StringProcessor.remove_duplicates("hello"))  # "helo"
print(StringProcessor.count_characters("hello"))  # 5
print(StringProcessor.count_words("hello world"))  # 2

print(StringProcessor.is_alphabetic("hello"))  # True
print(StringProcessor.is_digit("123"))  # True

print(StringProcessor.to_camel_case("hello world"))  # "helloWorld"
print(StringProcessor.truncate("Hello World", 8))  # "Hello ..."
```


***

## Comparison

### Instance Method vs Class Method

| Aspect | Instance Method | Class Method |
| :-- | :-- | :-- |
| **Decorator** | None | `@classmethod` |
| **First Parameter** | `self` (instance) | `cls` (class) |
| **Access Instance Attributes** | ✓ Yes | ✗ No |
| **Access Class Attributes** | ✓ Yes | ✓ Yes |
| **Can Create Instances** | Yes (via self) | Yes (via cls) |
| **Called On** | Instance only | Class or Instance |
| **Typical Use** | Object operations | Factory methods, class operations |
| **Inheritance Behavior** | Works on specific instance | `cls` is the calling subclass |

```python
class Example:
    class_attr = "class"
    
    def __init__(self, instance_attr):
        self.instance_attr = instance_attr
    
    def instance_method(self):  # Instance method
        return f"Instance: {self.instance_attr}, Class: {self.class_attr}"
    
    @classmethod
    def class_method(cls):  # Class method
        return f"Class: {cls.class_attr}, Name: {cls.__name__}"

# Usage
obj = Example("instance")

print(obj.instance_method())  # "Instance: instance, Class: class"
print(Example.class_method())  # "Class: class, Name: Example"
print(obj.class_method())  # "Class: class, Name: Example"
```


### Instance Method vs Static Method

| Aspect | Instance Method | Static Method |
| :-- | :-- | :-- |
| **Decorator** | None | `@staticmethod` |
| **First Parameter** | `self` (instance) | None |
| **Access Instance Attributes** | ✓ Yes | ✗ No |
| **Access Class Attributes** | ✓ Yes | ✗ No |
| **Can Create Instances** | Yes | No |
| **Called On** | Instance only | Class or Instance |
| **Typical Use** | Object operations | Utility functions |
| **Dependencies** | Depends on instance | Independent |

```python
class Example:
    def __init__(self, value):
        self.value = value
    
    def instance_method(self):  # Instance method
        return f"Value: {self.value}"
    
    @staticmethod
    def static_method(x, y):  # Static method
        return x + y

# Usage
obj = Example(10)

print(obj.instance_method())  # "Value: 10"
print(Example.static_method(5, 3))  # 8
print(obj.static_method(5, 3))  # 8

# Static method cannot access instance:
# @staticmethod
# def bad():
#     return self.value  # ERROR: no self
```


### Class Method vs Static Method

| Aspect | Class Method | Static Method |
| :-- | :-- | :-- |
| **Decorator** | `@classmethod` | `@staticmethod` |
| **First Parameter** | `cls` (class) | None |
| **Access Class Attributes** | ✓ Yes | ✗ No |
| **Access Instance Attributes** | ✗ No | ✗ No |
| **Can Create Instances** | Yes (via cls) | No |
| **Called On** | Class or Instance | Class or Instance |
| **Typical Use** | Factory methods, class state | Utility functions |
| **Inheritance** | `cls` is subclass | No special behavior |
| **Flexibility** | More (can use cls) | Less (no parameters) |

```python
class Example:
    count = 0
    
    def __init__(self, name):
        self.name = name
        Example.count += 1
    
    @classmethod
    def class_method(cls):  # Class method
        return f"Count: {cls.count}, Name: {cls.__name__}"
    
    @staticmethod
    def static_method(x, y):  # Static method
        return x * y

# Usage
print(Example.class_method())  # "Count: 0, Name: Example"

obj = Example("Test")
print(Example.class_method())  # "Count: 1, Name: Example"

print(Example.static_method(3, 4))  # 12

# Class method can create instances:
@classmethod
def create(cls, name):
    return cls(name)

# Static method cannot:
# @staticmethod
# def create_bad(name):
#     return Example(name)  # Hardcoded, doesn't respect inheritance
```

**Summary Table: All Three Methods**


| Feature | Instance | Class | Static |
| :-- | :-- | :-- | :-- |
| **Decorator** | None | `@classmethod` | `@staticmethod` |
| **Parameter** | `self` | `cls` | None |
| **Instance Access** | ✓ | ✗ | ✗ |
| **Class Access** | ✓ | ✓ | ✗ |
| **Call on Class** | ✗ | ✓ | ✓ |
| **Call on Instance** | ✓ | ✓ | ✓ |
| **Create Instances** | ✓ | ✓ | ✗ |
| **Best For** | Object data | Class data/factories | Utilities |


***

## Real-World Examples

### Employee Class

```python
class Employee:
    # Class attributes
    total_employees = 0
    minimum_salary = 40000
    company_name = "TechCorp"
    
    def __init__(self, name, salary, department):
        self.name = name
        self.salary = salary
        self.department = department
        self.projects = []
        Employee.total_employees += 1
    
    # Instance Method
    def add_project(self, project_name):
        """Add project to employee's list"""
        self.projects.append(project_name)
        return f"Added {project_name} to {self.name}'s projects"
    
    # Instance Method
    def get_project_count(self):
        """Get number of projects"""
        return len(self.projects)
    
    # Instance Method
    def update_salary(self, new_salary):
        """Update employee salary"""
        self.salary = new_salary
        return f"Salary updated to {new_salary}"
    
    # Instance Method accessing class attribute
    def is_salary_valid(self):
        """Check if salary meets minimum"""
        return self.salary >= Employee.minimum_salary
    
    # Class Method
    @classmethod
    def get_total_employees(cls):
        """Get total employee count"""
        return cls.total_employees
    
    # Class Method
    @classmethod
    def get_minimum_salary(cls):
        """Get current minimum salary"""
        return cls.minimum_salary
    
    # Class Method modifying class state
    @classmethod
    def set_minimum_salary(cls, new_salary):
        """Update minimum salary for all employees"""
        cls.minimum_salary = new_salary
        return f"Minimum salary set to {new_salary}"
    
    # Class Method as factory
    @classmethod
    def create_from_dict(cls, data):
        """Create employee from dictionary"""
        return cls(data["name"], data["salary"], data["department"])
    
    # Static Method
    @staticmethod
    def is_valid_salary(salary):
        """Validate salary is positive number"""
        return isinstance(salary, (int, float)) and salary > 0
    
    # Static Method
    @staticmethod
    def calculate_bonus(salary, bonus_percent):
        """Calculate bonus amount"""
        return salary * (bonus_percent / 100)
    
    # Static Method
    @staticmethod
    def format_employee_id(name, department):
        """Generate formatted employee ID"""
        return f"{department.upper()}-{name.upper().[:5]}"

# Usage
print(Employee.get_total_employees())  # 0

emp1 = Employee("Alice", 50000, "Engineering")
emp2 = Employee("Bob", 45000, "Marketing")

print(Employee.get_total_employees())  # 2

print(emp1.add_project("Web App"))  # "Added Web App to Alice's projects"
print(emp1.get_project_count())  # 1

print(emp1.is_salary_valid())  # True (50000 >= 40000)

print(Employee.set_minimum_salary(48000))  # "Minimum salary set to 48000"
print(emp2.is_salary_valid())  # False (45000 < 48000)

emp3 = Employee.create_from_dict({
    "name": "Charlie",
    "salary": 55000,
    "department": "Sales"
})
print(emp3.name)  # "Charlie"

print(Employee.is_valid_salary(50000))  # True
print(Employee.is_valid_salary(-1000))  # False

print(Employee.calculate_bonus(50000, 10))  # 5000.0
print(Employee.format_employee_id("Alice", "Engineering"))  # "ENGINEERING-ALIC"
```


### Configuration Class

```python
class Configuration:
    # Class attributes (configuration state)
    _config = {
        "debug": False,
        "database_url": "localhost:5432",
        "api_key": None,
        "max_connections": 100,
        "timeout": 30,
        "log_level": "INFO"
    }
    
    # Instance Method (rare for config - usually use class/static)
    def __init__(self, override=None):
        if override:
            for key, value in override.items():
                self._config[key] = value
    
    # Class Method - Get configuration
    @classmethod
    def get(cls, key):
        """Get a configuration value"""
        return cls._config.get(key)
    
    # Class Method - Set configuration
    @classmethod
    def set(cls, key, value):
        """Set a configuration value"""
        cls._config[key] = value
        return f"Set {key} = {value}"
    
    # Class Method - Get all configuration
    @classmethod
    def get_all(cls):
        """Get entire configuration dictionary"""
        return cls._config.copy()
    
    # Class Method - Reset to defaults
    @classmethod
    def reset(cls):
        """Reset configuration to defaults"""
        cls._config = {
            "debug": False,
            "database_url": "localhost:5432",
            "api_key": None,
            "max_connections": 100,
            "timeout": 30,
            "log_level": "INFO"
        }
        return "Configuration reset to defaults"
    
    # Class Method - Check debug mode
    @classmethod
    def is_debug_enabled(cls):
        """Check if debug mode is enabled"""
        return cls._config.get("debug", False)
    
    # Class Method - Load from file (factory)
    @classmethod
    def load_from_file(cls, filepath):
        """Load configuration from JSON file"""
        import json
        with open(filepath, 'r') as f:
            config_data = json.load(f)
            cls._config.update(config_data)
        return f"Loaded configuration from {filepath}"
    
    # Class Method - Load from environment
    @classmethod
    def load_from_env(cls):
        """Load configuration from environment variables"""
        import os
        if os.getenv("DEBUG"):
            cls._config["debug"] = os.getenv("DEBUG") == "True"
        if os.getenv("API_KEY"):
            cls._config["api_key"] = os.getenv("API_KEY")
        return "Loaded configuration from environment"
    
    # Static Method - Validate configuration key
    @staticmethod
    def is_valid_key(key):
        """Check if key is valid configuration key"""
        valid_keys = ["debug", "database_url", "api_key", 
                      "max_connections", "timeout", "log_level"]
        return key in valid_keys
    
    # Static Method - Validate configuration value
    @staticmethod
    def is_valid_value(key, value):
        """Validate configuration value based on key"""
        if key == "debug":
            return isinstance(value, bool)
        elif key == "max_connections":
            return isinstance(value, int) and value > 0
        elif key == "timeout":
            return isinstance(value, int) and value > 0
        elif key == "log_level":
            return value in ["DEBUG", "INFO", "WARNING", "ERROR"]
        elif key in ["database_url", "api_key"]:
            return isinstance(value, str)
        return True
    
    # Static Method - Format configuration for display
    @staticmethod
    def format_for_display(config):
        """Format configuration dictionary for display"""
        lines = []
        for key, value in config.items():
            lines.append(f"{key}: {value}")
        return "\n".join(lines)

# Usage
print(Configuration.get("debug"))  # False
print(Configuration.get("database_url"))  # "localhost:5432"

print(Configuration.set("debug", True))  # "Set debug = True"
print(Configuration.is_debug_enabled())  # True

print(Configuration.set("max_connections", 200))  # "Set max_connections = 200"
print(Configuration.get_all())  # Full config dict

print(Configuration.is_valid_key("debug"))  # True
print(Configuration.is_valid_key("invalid"))  # False

print(Configuration.is_valid_value("max_connections", 100))  # True
print(Configuration.is_valid_value("max_connections", -5))  # False

print(Configuration.format_for_display(Configuration.get_all()))
# Displays formatted configuration

print(Configuration.reset())  # "Configuration reset to defaults"
print(Configuration.get("debug"))  # False (reset)
```


### Utility Class

```python
class FileUtils:
    """Utility class for file operations"""
    
    # Static Method - Check if file exists
    @staticmethod
    def exists(filepath):
        """Check if file exists"""
        import os
        return os.path.exists(filepath)
    
    # Static Method - Get file size
    @staticmethod
    def get_size(filepath):
        """Get file size in bytes"""
        import os
        if not FileUtils.exists(filepath):
            raise FileNotFoundError(f"File not found: {filepath}")
        return os.path.getsize(filepath)
    
    # Static Method - Read file content
    @staticmethod
    def read(filepath, encoding="utf-8"):
        """Read file content as string"""
        if not FileUtils.exists(filepath):
            raise FileNotFoundError(f"File not found: {filepath}")
        with open(filepath, 'r', encoding=encoding) as f:
            return f.read()
    
    # Static Method - Write file content
    @staticmethod
    def write(filepath, content, encoding="utf-8"):
        """Write content to file"""
        with open(filepath, 'w', encoding=encoding) as f:
            f.write(content)
        return f"Written to {filepath}"
    
    # Static Method - Read file lines
    @staticmethod
    def read_lines(filepath, encoding="utf-8"):
        """Read file as list of lines"""
        if not FileUtils.exists(filepath):
            raise FileNotFoundError(f"File not found: {filepath}")
        with open(filepath, 'r', encoding=encoding) as f:
            return f.readlines()
    
    # Static Method - Check file extension
    @staticmethod
    def has_extension(filepath, extension):
        """Check if file has specific extension"""
        import os
        return os.path.splitext(filepath)[1].lower() == extension.lower()
    
    # Static Method - Get file extension
    @staticmethod
    def get_extension(filepath):
        """Get file extension"""
        import os
        return os.path.splitext(filepath)[1]
    
    # Static Method - Create directory
    @staticmethod
    def create_directory(dirpath):
        """Create directory if it doesn't exist"""
        import os
        os.makedirs(dirpath, exist_ok=True)
        return f"Created directory: {dirpath}"
    
    # Static Method - List directory contents
    @staticmethod
    def list_directory(dirpath):
        """List contents of directory"""
        import os
        if not os.path.exists(dirpath):
            raise FileNotFoundError(f"Directory not found: {dirpath}")
        return os.listdir(dirpath)

class JsonUtils:
    """Utility class for JSON operations"""
    
    # Static Method - Parse JSON string
    @staticmethod
    def parse(json_string):
        """Parse JSON string to Python object"""
        import json
        return json.loads(json_string)
    
    # Static Method - Convert to JSON string
    @staticmethod
    def to_json(obj, indent=None):
        """Convert Python object to JSON string"""
        import json
        if indent:
            return json.dumps(obj, indent=indent)
        return json.dumps(obj)
    
    # Static Method - Validate JSON string
    @staticmethod
    def is_valid(json_string):
        """Check if string is valid JSON"""
        import json
        try:
            json.loads(json_string)
            return True
        except json.JSONDecodeError:
            return False
    
    # Static Method - Deep copy JSON object
    @staticmethod
    def deep_copy(obj):
        """Create deep copy of JSON object"""
        import json
        return json.loads(json.dumps(obj))

class CollectionUtils:
    """Utility class for collection operations"""
    
    # Static Method - Check if list is empty
    @staticmethod
    def is_empty(collection):
        """Check if collection is empty"""
        return len(collection) == 0
    
    # Static Method - Get first element
    @staticmethod
    def first(collection):
        """Get first element of collection"""
        if CollectionUtils.is_empty(collection):
            return None
        return collection[0]
    
    # Static Method - Get last element
    @staticmethod
    def last(collection):
        """Get last element of collection"""
        if CollectionUtils.is_empty(collection):
            return None
        return collection[-1]
    
    # Static Method - Flatten nested list
    @staticmethod
    def flatten(nested_list):
        """Flatten nested list to single level"""
        result = []
        for item in nested_list:
            if isinstance(item, list):
                result.extend(CollectionUtils.flatten(item))
            else:
                result.append(item)
        return result
    
    # Static Method - Remove duplicates
    @staticmethod
    def unique(collection):
        """Remove duplicates from collection"""
        return list(set(collection))
    
    # Static Method - Chunk list
    @staticmethod
    def chunk(list_, size):
        """Split list into chunks of size"""
        return [list_[i:i + size] for i in range(0, len(list_), size)]
    
    # Static Method - Filter nulls
    @staticmethod
    def filter_nulls(collection):
        """Remove None values from collection"""
        return [item for item in collection if item is not None]

# FileUtils Usage
print(FileUtils.has_extension("document.txt", ".txt"))  # True
print(FileUtils.get_extension("image.png"))  # ".png"

print(CollectionUtils.is_empty([]))  # True
print(CollectionUtils.is_empty([1, 2, 3]))  # False

print(CollectionUtils.first([1, 2, 3]))  # 1
print(CollectionUtils.last([1, 2, 3]))  # 3

print(CollectionUtils.flatten([[1, 2], [3, [4, 5]]]))  # [1, 2, 3, 4, 5]
print(CollectionUtils.unique([1, 2, 2, 3, 3, 4]))  # [1, 2, 3, 4]
print(CollectionUtils.chunk([1, 2, 3, 4, 5], 2))  # [[1, 2], [3, 4], [5]]
print(CollectionUtils.filter_nulls([1, None, 2, None, 3]))  # [1, 2, 3]

print(JsonUtils.is_valid('{"name": "Alice"}'))  # True
print(JsonUtils.is_valid('invalid json'))  # False

data = {"name": "Alice", "age": 25}
print(JsonUtils.to_json(data, indent=2))  # Formatted JSON
```


### Factory Pattern

```python
class Shape:
    """Base class for shapes"""
    
    def __init__(self, color):
        self.color = color
    
    def area(self):
        """Calculate area - to be implemented by subclasses"""
        raise NotImplementedError
    
    def perimeter(self):
        """Calculate perimeter - to be implemented by subclasses"""
        raise NotImplementedError
    
    def describe(self):
        """Describe the shape"""
        return f"{self.__class__.__name__} with color {self.color}"

class Circle(Shape):
    """Circle shape"""
    
    def __init__(self, color, radius):
        super().__init__(color)
        self.radius = radius
    
    def area(self):
        return 3.14159 * self.radius ** 2
    
    def perimeter(self):
        return 2 * 3.14159 * self.radius

class Rectangle(Shape):
    """Rectangle shape"""
    
    def __init__(self, color, width, height):
        super().__init__(color)
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height
    
    def perimeter(self):
        return 2 * (self.width + self.height)

class Square(Shape):
    """Square shape"""
    
    def __init__(self, color, side):
        super().__init__(color)
        self.side = side
    
    def area(self):
        return self.side ** 2
    
    def perimeter(self):
        return 4 * self.side
    
    # Special method for Square
    def is_equal_sided(self):
        return True

class ShapeFactory:
    """Factory class for creating shapes"""
    
    # Class Method - Factory pattern
    @classmethod
    def create_shape(cls, shape_type, **kwargs):
        """
        Create a shape based on type.
        Uses class method to support inheritance.
        """
        shape_types = {
            "circle": Circle,
            "rectangle": Rectangle,
            "square": Square
        }
        
        if shape_type not in shape_types:
            raise ValueError(f"Unknown shape type: {shape_type}")
        
        shape_class = shape_types[shape_type]
        return shape_class(**kwargs)
    
    # Class Method - Create from dictionary
    @classmethod
    def create_from_dict(cls, shape_data):
        """Create shape from dictionary configuration"""
        shape_type = shape_data["type"]
        kwargs = shape_data.copy()
        del kwargs["type"]
        return cls.create_shape(shape_type, **kwargs)
    
    # Static Method - Validate shape type
    @staticmethod
    def is_valid_shape_type(shape_type):
        """Check if shape type is valid"""
        valid_types = ["circle", "rectangle", "square"]
        return shape_type in valid_types
    
    # Static Method - Get available shape types
    @staticmethod
    def get_available_types():
        """Get list of available shape types"""
        return ["circle", "rectangle", "square"]

# Extended factory with inheritance support
class AdvancedShapeFactory(ShapeFactory):
    """Advanced factory that supports custom shapes"""
    
    # Class Method - Override to add custom shapes
    @classmethod
    def create_shape(cls, shape_type, **kwargs):
        """Extended factory with custom shape support"""
        
        # Custom shapes for advanced factory
        custom_shapes = {
            "triangle": lambda **kw: Triangle(kw["color"], kw["side1"], kw["side2"], kw["side3"])
        }
        
        if shape_type in custom_shapes:
            return custom_shapes[shape_type](**kwargs)
        
        # Use parent implementation for standard shapes
        return super().create_shape(shape_type, **kwargs)

class Triangle(Shape):
    """Triangle shape"""
    
    def __init__(self, color, side1, side2, side3):
        super().__init__(color)
        self.side1 = side1
        self.side2 = side2
        self.side3 = side3
    
    def area(self):
        # Heron's formula
        a = self.side1
        b = self.side2
        c = self.side3
        s = (a + b + c) / 2
        return (s * (s - a) * (s - b) * (s - c)) ** 0.5
    
    def perimeter(self):
        return self.side1 + self.side2 + self.side3

# Usage
print(ShapeFactory.get_available_types())  # ["circle", "rectangle", "square"]
print(ShapeFactory.is_valid_shape_type("circle"))  # True
print(ShapeFactory.is_valid_shape_type("pentagon"))  # False

# Create shapes using factory
circle = ShapeFactory.create_shape("circle", color="red", radius=5)
print(circle.describe())  # "Circle with color red"
print(f"Area: {circle.area()}")  # Area: 78.53975
print(f"Perimeter: {circle.perimeter()}")  # Perimeter: 31.4159

rectangle = ShapeFactory.create_shape("rectangle", color="blue", width=4, height=6)
print(rectangle.describe())  # "Rectangle with color blue"
print(f"Area: {rectangle.area()}")  # Area: 24
print(f"Perimeter: {rectangle.perimeter()}")  # Perimeter: 20

square = ShapeFactory.create_shape("square", color="green", side=7)
print(square.describe())  # "Square with color green"
print(f"Area: {square.area()}")  # Area: 49
print(f"Is equal sided: {square.is_equal_sided()}")  # True

# Create from dictionary
shape_data = {
    "type": "circle",
    "color": "yellow",
    "radius": 3
}
circle2 = ShapeFactory.create_from_dict(shape_data)
print(circle2.describe())  # "Circle with color yellow"

# Use advanced factory with custom shape
advanced_factory = AdvancedShapeFactory()
triangle = AdvancedShapeFactory.create_shape(
    "triangle", 
    color="purple", 
    side1=3, 
    side2=4, 
    side3=5
)
print(triangle.describe())  # "Triangle with color purple"
print(f"Area: {triangle.area()}")  # Area: 6.0
print(f"Perimeter: {triangle.perimeter()}")  # Perimeter: 12

# Key benefit: cls is the calling class
class CustomShapeFactory(ShapeFactory):
    @classmethod
    def create_shape(cls, shape_type, **kwargs):
        print(f"Creating shape using {cls.__name__}")  # Shows actual class
        return super().create_shape(shape_type, **kwargs)

CustomShapeFactory.create_shape("circle", color="orange", radius=2)
# Prints: "Creating shape using CustomShapeFactory"
```


***

## Common Mistakes

### Mistake 1: Using `self` in Class Method

```python
# ❌ WRONG
class Person:
    name = "Default"
    
    @classmethod
    def get_name(cls):
        return self.name  # ERROR: self not defined

# ✅ CORRECT
class Person:
    name = "Default"
    
    @classmethod
    def get_name(cls):
        return cls.name  # Use cls, not self
```


### Mistake 2: Using `cls` in Static Method

```python
# ❌ WRONG
class Math:
    @staticmethod
    def add(x, y):
        return cls.version  # ERROR: cls not defined

# ✅ CORRECT
class Math:
    version = "1.0"
    
    @staticmethod
    def add(x, y):
        return x + y  # No cls needed
    
    @classmethod
    def get_version(cls):
        return cls.version  # Use classmethod if you need cls
```


### Mistake 3: Missing Decorator

```python
# ❌ WRONG - Treated as instance method
class Person:
    def create(name):  # Missing @classmethod
        return Person(name)

Person.create("Alice")  # ERROR: missing 1 required argument

# ✅ CORRECT
class Person:
    @classmethod
    def create(cls, name):  # Has @classmethod and cls
        return cls(name)

Person.create("Alice")  # Works!
```


### Mistake 4: Trying to Access Instance Attributes in Class/Static Method

```python
# ❌ WRONG
class Employee:
    def __init__(self, name):
        self.name = name
    
    @classmethod
    def get_name(cls):
        return self.name  # ERROR: no self

    @staticmethod
    def get_name_static():
        return self.name  # ERROR: no self

# ✅ CORRECT - Use instance method
class Employee:
    def __init__(self, name):
        self.name = name
    
    def get_name(self):  # Instance method
        return self.name

emp = Employee("Alice")
print(emp.get_name())  # "Alice"
```


### Mistake 5: Overusing Class Methods

```python
# ❌ OVERUSED - Should be instance method
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model
    
    @classmethod
    def get_brand(cls):  # Wrong - should be instance method
        return cls.brand  # Doesn't work, brand is instance attr

# ✅ CORRECT
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model
    
    def get_brand(self):  # Instance method for instance data
        return self.brand

car = Car("Toyota", "Camry")
print(car.get_brand())  # "Toyota"
```


### Mistake 6: Overusing Static Methods

```python
# ❌ OVERUSED - Static method when class method needed
class Database:
    connection_string = "localhost:5432"
    
    @staticmethod
    def get_connection():  # Wrong - can't access class attr
        # Can't use connection_string
        return "connection"

# ✅ CORRECT
class Database:
    connection_string = "localhost:5432"
    
    @classmethod
    def get_connection(cls):  # Class method can access class attr
        return cls.connection_string
```


### Mistake 7: Confusing When to Use Each Type

```python
# ❌ WRONG - Using wrong method type
class Calculator:
    def __init__(self, value):
        self.value = value
    
    # Should be instance method (uses self.value)
    @staticmethod
    def add(self, x):
        self.value += x  # ERROR: self not defined
    
    # Should be static method (no instance/class access needed)
    def add_static(x, y):
        return x + y  # No @staticmethod decorator

# ✅ CORRECT
class Calculator:
    def __init__(self, value):
        self.value = value
    
    def add(self, x):  # Instance method
        self.value += x
        return self.value
    
    @staticmethod
    def add_static(x, y):  # Static method
        return x + y
```


### Mistake 8: Forgetting That Static Methods Can Be Called on Instances

```python
# Not really wrong, but confusing
class Utils:
    @staticmethod
    def helper(x):
        return x * 2

obj = Utils()

# Both work:
print(Utils.helper(5))  # 10
print(obj.helper(5))    # 10

# But first is clearer (static methods are class-level)
```


***

## Best Practices

### Practice 1: Use Instance Methods for Object Operations

```python
# ✅ GOOD
class User:
    def __init__(self, username, email):
        self.username = username
        self.email = email
        self.is_active = True
    
    def activate(self):  # Instance method - modifies instance
        self.is_active = True
    
    def deactivate(self):  # Instance method - modifies instance
        self.is_active = False
    
    def get_info(self):  # Instance method - returns instance data
        return f"{self.username} ({self.email})"
```


### Practice 2: Use Class Methods for Factory Methods

```python
# ✅ GOOD
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day
    
    @classmethod
    def from_string(cls, date_str):  # Factory method
        year, month, day = map(int, date_str.split("-"))
        return cls(year, month, day)
    
    @classmethod
    def from_timestamp(cls, timestamp):  # Factory method
        from datetime import datetime
        dt = datetime.fromtimestamp(timestamp)
        return cls(dt.year, dt.month, dt.day)
```


### Practice 3: Use Class Methods for Class-Level Operations

```python
# ✅ GOOD
class Employee:
    total_employees = 0
    
    def __init__(self, name):
        self.name = name
        Employee.total_employees += 1
    
    @classmethod
    def get_total(cls):  # Class-level operation
        return cls.total_employees
    
    @classmethod
    def reset_count(cls):  # Modify class state
        cls.total_employees = 0
```


### Practice 4: Use Static Methods for Utility Functions

```python
# ✅ GOOD
class StringUtils:
    @staticmethod
    def is_palindrome(s):
        return s == s[::-1]
    
    @staticmethod
    def count_words(s):
        return len(s.split())

class Validators:
    @staticmethod
    def is_valid_email(email):
        return "@" in email and "." in email
```


### Practice 5: Use `cls` Instead of Class Name in Class Methods

```python
# ❌ BAD - Hardcoded class name
class Person:
    @classmethod
    def create(cls, name):
        return Person(name)  # Hardcoded

# ✅ GOOD - Uses cls (supports inheritance)
class Person:
    @classmethod
    def create(cls, name):
        return cls(name)  # Polymorphic

class Employee(Person):
    pass

emp = Employee.create("Alice")  # Returns Employee, not Person
```


### Practice 6: Keep Static Methods Pure

```python
# ✅ GOOD - Pure function
class MathUtils:
    @staticmethod
    def add(x, y):
        return x + y

# ❌ BAD - Modifies external state
class BadUtils:
    counter = 0
    
    @staticmethod
    def count():
        BadUtils.counter += 1  # Should use classmethod
        return BadUtils.counter
```


### Practice 7: Document Method Types Clearly

```python
# ✅ GOOD - Clear documentation
class DataProcessor:
    def __init__(self, data):
        self.data = data
    
    def process(self):
        """Instance method: Process instance data"""
        pass
    
    @classmethod
    def from_file(cls, filepath):
        """Class method: Create instance from file"""
        pass
    
    @staticmethod
    def validate(data):
        """Static method: Validate data (no instance needed)"""
        pass
```


### Practice 8: Prefer Class Methods When Inheritance Matters

```python
# ✅ GOOD - Supports inheritance
class Animal:
    @classmethod
    def create(cls, name):
        return cls(name)

class Dog(Animal):
    def bark(self):
        return "Woof!"

dog = Dog.create("Buddy")  # Returns Dog instance
print(dog.bark())  # "Woof!"
```


### Practice 9: Use Static Methods for Related Utilities

```python
# ✅ GOOD - Group related utilities
class Order:
    def __init__(self, items):
        self.items = items
    
    def total(self):
        return sum(self.items)
    
    @staticmethod
    def calculate_tax(amount, rate):
        """Tax calculation utility"""
        return amount * rate
    
    @staticmethod
    def apply_discount(amount, discount_percent):
        """Discount calculation utility"""
        return amount * (1 - discount_percent / 100)
```


### Practice 10: Choose Method Type Based on Dependencies

```python
def choose_method_type():
    """Decision guide"""
    
    # Needs instance data? → Instance method
    if needs_self:
        return "def method(self):"
    
    # Needs class data? → Class method
    elif needs_cls:
        return "@classmethod\ndef method(cls):"
    
    # No dependencies? → Static method
    else:
        return "@staticmethod\ndef method(x, y):"
```


***

## Exercises

### Exercise 1: Basic Instance Method

Create a `Book` class with:

- `__init__` that takes `title`, `author`, and `pages`
- Instance method `get_info()` that returns formatted string
- Instance method `is_long()` that returns `True` if pages > 300

```python
class Book:
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages
    
    def get_info(self):
        return f"{self.title} by {self.author}, {self.pages} pages"
    
    def is_long(self):
        return self.pages > 300

# Test
book = Book("1984", "George Orwell", 328)
print(book.get_info())  # "1984 by George Orwell, 328 pages"
print(book.is_long())   # True
```


### Exercise 2: Class Method as Factory

Create a `Point` class with:

- `__init__` that takes `x` and `y`
- Class method `from_string(cls, point_str)` that parses "x,y" format
- Class method `origin(cls)` that returns Point(0, 0)

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    @classmethod
    def from_string(cls, point_str):
        x, y = map(int, point_str.split(","))
        return cls(x, y)
    
    @classmethod
    def origin(cls):
        return cls(0, 0)
    
    def __str__(self):
        return f"({self.x}, {self.y})"

# Test
p1 = Point.from_string("3,4")
print(p1)  # (3, 4)

p2 = Point.origin()
print(p2)  # (0, 0)
```


### Exercise 3: Static Method for Validation

Create a `Username` class with:

- `__init__` that takes `username`
- Static method `is_valid(username)` that checks:
    - Length between 3 and 20
    - Only alphanumeric and underscore
- Static method `sanitize(username)` that removes invalid characters

```python
class Username:
    def __init__(self, username):
        self.username = username
    
    @staticmethod
    def is_valid(username):
        if len(username) < 3 or len(username) > 20:
            return False
        return username.isalnum() or "_" in username and username.replace("_", "").isalnum()
    
    @staticmethod
    def sanitize(username):
        return "".join(c for c in username if c.isalnum() or c == "_")

# Test
print(Username.is_valid("alice"))      # True
print(Username.is_valid("ab"))         # False (too short)
print(Username.is_valid("alice123"))   # True
print(Username.sanitize("alice@123"))  # "alice123"
```


### Exercise 4: Class Method for Class State

Create a `Counter` class with:

- Class attribute `count` starting at 0
- `__init__` that increments count
- Class method `get_count

