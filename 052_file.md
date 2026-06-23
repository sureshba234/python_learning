<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Attribute Lookup — Part 2: Lookup Algorithm and Descriptors

## Table of Contents

1. [Complete Lookup Algorithm](#complete-lookup-algorithm)
2. [Method Resolution Order (MRO)](#method-resolution-order-mro)
3. [Data Descriptors](#data-descriptors)
4. [Non-Data Descriptors](#non-data-descriptors)
5. [Descriptor Precedence](#descriptor-precedence)
6. [Functions as Descriptors](#functions-as-descriptors)
7. [Properties](#properties)
8. [Slots and Lookup](#slots-and-lookup)
9. [Detailed Walkthroughs](#detailed-walkthroughs)
10. [Common Pitfalls](#common-pitfalls)
11. [Best Practices](#best-practices)
12. [Exercises](#exercises)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)

***

## Complete Lookup Algorithm

Python's attribute lookup follows a precise, multi-step algorithm that determines how attributes are resolved when accessed via `object.attribute`.

### Internal Lookup Steps

When you access `obj.attr`, Python executes these steps:

1. **Check for data descriptors** in the class and its parent classes
2. **Check the instance dictionary** (`obj.__dict__`)
3. **Check for non-data descriptors** in the class and its parent classes
4. **Check the class dictionary** (`obj.__class__.__dict__`)
5. **Repeat for parent classes** following MRO

### Resolution Order

The complete resolution order is:

```
Data Descriptor → Instance Dict → Non-Data Descriptor → Class Dict → Parent Classes
```

This order is critical and non-negotiable in Python's attribute lookup.

### Code Example: Basic Lookup

```python
class MyClass:
    class_attr = "class value"
    
    def method(self):
        return "method called"

obj = MyClass()

# Instance dict is empty
print(obj.__dict__)  # {}

# Lookup finds class_attr in class dictionary
print(obj.class_attr)  # "class value"

# Lookup finds method in class dictionary (non-data descriptor)
print(obj.method())  # "method called"
```


### Visualizing the Lookup Process

```python
class LookupVisualizer:
    def __init__(self):
        self.instance_attr = "instance value"
    
    class_attr = "class value"
    
    def data_descriptor_method(self):
        return "data descriptor"

obj = LookupVisualizer()

# Step 1: Check instance dict - finds 'instance_attr'
print("instance_attr:", obj.instance_attr)  # "instance value"

# Step 2: Check class dict - finds 'class_attr'
print("class_attr:", obj.class_attr)  # "class value"

# Step 3: Check for methods (non-data descriptors)
print("data_descriptor_method:", obj.data_descriptor_method())  # "data descriptor"
```


***

## Method Resolution Order (MRO)

MRO determines the order in which Python searches parent classes for attributes, especially critical in inheritance hierarchies.

### Why MRO Matters

MRO is essential for:

- **Inheritance resolution**: Determines which parent class's attribute is used
- **Diamond problem**: Resolves conflicts in multiple inheritance
- **Descriptor lookup**: Ensures consistent descriptor precedence across class hierarchies


### Interaction with Lookup

MRO is used during steps 4 and 5 of the lookup algorithm when searching class dictionaries and parent classes.

```python
class A:
    value = "A"
    
    def method(self):
        return "A.method"

class B:
    value = "B"
    
    def method(self):
        return "B.method"

class C(A, B):
    pass

obj = C()

# MRO determines which parent's attribute is found
print(C.__mro__)  
# [C, A, B, object]

print(obj.value)  # "A" - A comes before B in MRO
print(obj.method())  # "A.method"
```


### Diamond Problem Example

```python
class Base:
    value = "Base"

class Left(Base):
    value = "Left"

class Right(Base):
    value = "Right"

class Diamond(Left, Right):
    pass

print(Diamond.__mro__)
# [Diamond, Left, Right, Base, object]

obj = Diamond()
print(obj.value)  # "Left" - Left comes before Right in MRO
```


### Computing MRO with C3 Algorithm

Python uses the C3 linearization algorithm to compute MRO:

```python
class Parent1:
    pass

class Parent2:
    pass

class Child(Parent1, Parent2):
    pass

# MRO is computed automatically
print(Child.__mro__)
# [Child, Parent1, Parent2, object]

# You can also use obj.__class__.__mro__
obj = Child()
print(obj.__class__.__mro__)
```


***

## Data Descriptors

Data descriptors are the highest priority in Python's attribute lookup.

### Definition

A **data descriptor** is a class attribute that has both `__get__` and `__set__` (or `__delete__`) methods.

```python
class DataDescriptor:
    def __get__(self, obj, objtype=None):
        print(f"Getting {obj}")
        return "data descriptor value"
    
    def __set__(self, obj, value):
        print(f"Setting {obj} to {value}")

class MyClass:
    descriptor = DataDescriptor()

obj = MyClass()

# Data descriptor has highest priority
print(obj.descriptor)  # Triggers __get__
obj.descriptor = "new value"  # Triggers __set__, NOT stored in __dict__
```


### Priority Rules

- **Highest priority** in attribute lookup
- Overrides instance dictionary attributes
- Cannot be overridden by instance attributes

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        return "data descriptor"
    
    def __set__(self, obj, value):
        print(f"Setting to {value}")

class MyClass:
    attr = DataDesc()

obj = MyClass()
obj.__dict__['attr'] = "instance value"

# Data descriptor still wins
print(obj.attr)  # "data descriptor" - NOT "instance value"
```


***

## Non-Data Descriptors

Non-data descriptors have lower priority than data descriptors but higher than class dictionaries.

### Definition

A **non-data descriptor** is a class attribute that has only `__get__` (without `__set__` or `__delete__`).

```python
class NonDataDescriptor:
    def __get__(self, obj, objtype=None):
        print(f"Getting from {obj}")
        return "non-data descriptor value"

class MyClass:
    descriptor = NonDataDescriptor()

obj = MyClass()
print(obj.descriptor)  # Triggers __get__
```


### Priority Rules

- **Lower priority** than data descriptors
- **Higher priority** than class dictionary attributes
- **Lower priority** than instance dictionary

```python
class NonDataDesc:
    def __get__(self, obj, objtype=None):
        return "non-data descriptor"

class MyClass:
    attr = NonDataDesc()

obj = MyClass()
obj.__dict__['attr'] = "instance value"

# Instance dict wins over non-data descriptor
print(obj.attr)  # "instance value"
```


***

## Descriptor Precedence

The complete precedence order is critical for understanding attribute lookup.

### Full Precedence Hierarchy

```
1. Data Descriptor
2. Instance Dictionary (__dict__)
3. Non-Data Descriptor
4. Class Dictionary
5. Parent Classes (following MRO)
```


### Data Descriptor

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        return "data descriptor"
    
    def __set__(self, obj, value):
        print(f"Setting: {value}")

class MyClass:
    attr = DataDesc()

obj = MyClass()
obj.__dict__['attr'] = "instance value"

# Data descriptor wins
print(obj.attr)  # "data descriptor"
```


### Instance Dictionary

```python
class NonDataDesc:
    def __get__(self, obj, objtype=None):
        return "non-data descriptor"

class MyClass:
    attr = NonDataDesc()

obj = MyClass()
obj.__dict__['attr'] = "instance value"

# Instance dict wins over non-data descriptor
print(obj.attr)  # "instance value"
```


### Non-Data Descriptor

```python
class MyClass:
    attr = "class value"  # Non-data descriptor would win over this

obj = MyClass()

# Class dictionary value
print(obj.attr)  # "class value"
```


### Class Dictionary

```python
class Parent:
    attr = "parent value"

class Child(Parent):
    attr = "child value"

obj = Child()

# Child's class dictionary wins (MRO)
print(obj.attr)  # "child value"
```


### Parent Classes

```python
class Parent:
    attr = "parent value"

class Child(Parent):
    pass

obj = Child()

# Parent class attribute found via MRO
print(obj.attr)  # "parent value"
```


***

## Functions as Descriptors

Functions in Python are non-data descriptors that implement method binding.

### Method Binding

When you access a function via an instance, Python's descriptor mechanism creates a **bound method**.

```python
class MyClass:
    def method(self):
        return f"method called on {self}"

obj = MyClass()

# Function is a non-data descriptor
print(MyClass.method)  # <function MyClass.method>

# Accessing via instance creates bound method
print(obj.method)  # <bound method MyClass.method of ...>

# Method binding happens automatically
print(obj.method())  # "method called on <MyClass object>"
```


### Bound Methods

Bound methods wrap the original function and automatically pass the instance as the first argument.

```python
class Calculator:
    def add(self, x, y):
        return x + y
    
    @staticmethod
    def static_add(x, y):
        return x + y
    
    @classmethod
    def class_add(cls, x, y):
        return x + y

calc = Calculator()

# Bound method - 'self' is automatically passed
print(calc.add(2, 3))  # 5

# Static method - no automatic binding
print(calc.static_add(2, 3))  # 5

# Class method - 'cls' is automatically passed
print(calc.class_add(2, 3))  # 5

# Check the type
print(type(calc.add))  # <class 'method'>
print(type(calc.static_add))  # <class 'function'>
print(type(calc.class_add))  # <class 'method'>
```


### How Function Descriptors Work

```python
class FunctionDescriptorDemo:
    def __get__(self, obj, objtype=None):
        # This is what happens internally for functions
        if obj is None:
            return self  # Return function when accessed from class
        else:
            # Create bound method
            return lambda *args: self(obj, *args)

def manual_method(self):
    return f"called on {self}"

class MyClass:
    method = manual_method

obj = MyClass()
print(obj.method())  # "called on <MyClass object>"
```


***

## Properties

The `property` descriptor is a built-in data descriptor for managing attribute access.

### property Descriptor

```python
class MyClass:
    def __init__(self):
        self._value = 0
    
    @property
    def value(self):
        """Getter"""
        print("Getting value")
        return self._value
    
    @value.setter
    def value(self, val):
        """Setter"""
        print(f"Setting value to {val}")
        self._value = val

obj = MyClass()

# Property getter is called
print(obj.value)  # "Getting value" then 0

# Property setter is called
obj.value = 10  # "Setting value to 10"

# Property getter again
print(obj.value)  # "Getting value" then 10
```


### Lookup Behavior

Properties are **data descriptors**, so they have the highest priority:

```python
class MyClass:
    @property
    def attr(self):
        return "property value"

obj = MyClass()
obj.__dict__['attr'] = "instance value"

# Property (data descriptor) wins
print(obj.attr)  # "property value" - NOT "instance value"
```


### Property with Delete

```python
class MyClass:
    def __init__(self):
        self._value = "initial"
    
    @property
    def value(self):
        return self._value
    
    @value.setter
    def value(self, val):
        self._value = val
    
    @value.delator
    def value(self):
        del self._value
        print("Deleted value")

obj = MyClass()
print(obj.value)  # "initial"

obj.value = "new"
print(obj.value)  # "new"

del obj.value  # "Deleted value"
```


***

## Slots and Lookup

`__slots__` changes how instance attributes are stored and affects attribute lookup.

### Slot Descriptors

When you define `__slots__`, Python creates descriptors for each slot attribute:

```python
class Point:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Point(1, 2)

# No __dict__ exists
print(hasattr(p, '__dict__'))  # False

# Slot descriptors are created
print(p.x)  # 1
print(p.y)  # 2

# Slot descriptors are data descriptors
print(type(Point.__dict__['x']))  # <class 'member_descriptor'>
```


### Resolution Behavior

Slot descriptors are **data descriptors**, so they have highest priority:

```python
class WithSlots:
    __slots__ = ['attr']
    
    def __init__(self):
        self.attr = "slot value"

obj = WithSlots()

# Slot descriptor (data descriptor) wins
print(obj.attr)  # "slot value"

# Cannot add arbitrary attributes
try:
    obj.new_attr = "new"
except AttributeError as e:
    print(f"Error: {e}")  # AttributeError: 'WithSlots' object has no attribute 'new_attr'
```


### Slots with Inheritance

```python
class Base:
    __slots__ = ['base_attr']

class Child(Base):
    __slots__ = ['child_attr']

obj = Child()
obj.base_attr = "base"
obj.child_attr = "child"

print(obj.base_attr)  # "base"
print(obj.child_attr)  # "child"

# Check MRO for slot descriptors
print(Child.__mro__)
# [Child, Base, object]
```


### Slots vs __dict__

```python
class WithDict:
    def __init__(self):
        self.attr = "value"

class WithSlots:
    __slots__ = ['attr']
    
    def __init__(self):
        self.attr = "value"

obj1 = WithDict()
obj2 = WithSlots()

print(obj1.__dict__)  # {'attr': 'value'}
print(hasattr(obj2, '__dict__'))  # False

# Memory efficiency
import sys
print(f"With __dict__: {sys.getsizeof(obj1)} bytes")
print(f"With __slots__: {sys.getsizeof(obj2)} bytes")
```


***

## Detailed Walkthroughs

### Step-by-Step Example 1: Complete Lookup

```python
class DataDesc:
    def __get__(self, obj, objtype=None):
        return "data descriptor"
    
    def __set__(self, obj, value):
        print(f"Setting: {value}")

class NonDataDesc:
    def __get__(self, obj, objtype=None):
        return "non-data descriptor"

class Parent:
    parent_attr = "parent class"
    
    def parent_method(self):
        return "parent method"

class Child(Parent):
    child_attr = "child class"
    data_desc = DataDesc()
    non_data_desc = NonDataDesc()
    
    def __init__(self):
        self.instance_attr = "instance"

obj = Child()

# Step 1: Check for data descriptors
print(obj.data_desc)  # "data descriptor" (data descriptor wins)

# Step 2: Check instance dict
print(obj.instance_attr)  # "instance" (instance dict wins)

# Step 3: Check for non-data descriptors
print(obj.non_data_desc)  # "non-data descriptor" (non-data descriptor wins)

# Step 4: Check class dict
print(obj.child_attr)  # "child class" (class dict wins)

# Step 5: Check parent classes (MRO)
print(obj.parent_attr)  # "parent class" (parent via MRO)
print(obj.parent_method())  # "parent method" (bound method)
```


### Step-by-Step Example 2: Descriptor Precedence

```python
class DataDescriptor:
    def __get__(self, obj, objtype=None):
        return "data descriptor value"
    
    def __set__(self, obj, value):
        print(f"Data descriptor set: {value}")

class NonDataDescriptor:
    def __get__(self, obj, objtype=None):
        return "non-data descriptor value"

class MyClass:
    data_attr = DataDescriptor()
    non_data_attr = NonDataDescriptor()
    class_attr = "class value"
    
    def __init__(self):
        self.instance_attr = "instance value"

obj = MyClass()

# Override in instance dict
obj.__dict__['data_attr'] = "instance data"
obj.__dict__['non_data_attr'] = "instance non-data"
obj.__dict__['class_attr'] = "instance class"

print("=== Precedence Test ===")
print(f"data_attr: {obj.data_attr}")  # "data descriptor value" (data descriptor!)
print(f"non_data_attr: {obj.non_data_attr}")  # "instance non-data" (instance dict!)
print(f"class_attr: {obj.class_attr}")  # "instance class" (instance dict!)
```


### Step-by-Step Example 3: MRO with Descriptors

```python
class A:
    @property
    def attr(self):
        return "A property"

class B:
    attr = "B class attr"

class C(A, B):
    pass

obj = C()

print(C.__mro__)
# [C, A, B, object]

# A's property (data descriptor) wins over B's class attr
print(obj.attr)  # "A property"
```


***

## Common Pitfalls

### Pitfall 1: Assuming Instance Dict Always Wins

```python
# WRONG: Thinking instance dict beats everything
class MyClass:
    @property
    def attr(self):
        return "property"

obj = MyClass()
obj.__dict__['attr'] = "instance"

# Property (data descriptor) wins
print(obj.attr)  # "property" NOT "instance"
```


### Pitfall 2: Confusing Data and Non-Data Descriptors

```python
# WRONG: Assuming all descriptors have same priority
class OnlyGet:
    def __get__(self, obj, objtype=None):
        return "only get"

class GetSet:
    def __get__(self, obj, objtype=None):
        return "get and set"
    
    def __set__(self, obj, value):
        pass

class MyClass:
    only_get = OnlyGet()
    get_set = GetSet()

obj = MyClass()
obj.__dict__['only_get'] = "instance"
obj.__dict__['get_set'] = "instance"

print(obj.only_get)  # "instance" (non-data, instance wins)
print(obj.get_set)  # "get and set" (data, descriptor wins)
```


### Pitfall 3: Not Understanding Method Binding

```python
# WRONG: Calling method without instance
class MyClass:
    def method(self):
        return f"called on {self}"

# Direct access returns function, not bound method
print(MyClass.method)  # <function MyClass.method>

# Must call with instance
try:
    MyClass.method()  # TypeError: missing 'self'
except TypeError as e:
    print(f"Error: {e}")

# Correct
obj = MyClass()
print(obj.method())  # "called on <MyClass object>"
```


### Pitfall 4: Slots and Arbitrary Attributes

```python
# WRONG: Trying to add attributes to slotted class
class Slottted:
    __slots__ = ['attr']

obj = Slottted()
obj.attr = "valid"

try:
    obj.new_attr = "invalid"  # AttributeError
except AttributeError as e:
    print(f"Error: {e}")
```


### Pitfall 5: Overriding Properties Incorrectly

```python
# WRONG: Trying to override property with instance attribute
class MyClass:
    @property
    def value(self):
        return self._value

obj = MyClass()
obj._value = 10
obj.value = 20  # AttributeError: no setter

# Need to define setter
class MyClassFixed:
    @property
    def value(self):
        return self._value
    
    @value.setter
    def value(self, val):
        self._value = val

obj2 = MyClassFixed()
obj2.value = 20  # Works!
print(obj2.value)  # 20
```


***

## Best Practices

### Best Practice 1: Use Properties for Validation

```python
class Person:
    def __init__(self, name, age):
        self._name = name
        self._age = age
    
    @property
    def name(self):
        return self._name
    
    @name.setter
    def name(self, value):
        if not value:
            raise ValueError("Name cannot be empty")
        self._name = value
    
    @property
    def age(self):
        return self._age
    
    @age.setter
    def age(self, value):
        if value < 0 or value > 150:
            raise ValueError("Age must be between 0 and 150")
        self._age = value

person = Person("Alice", 30)
person.age = 31  # Valid
# person.age = 200  # Invalid: raises ValueError
```


### Best Practice 2: Use __slots__ for Memory Efficiency

```python
# Good: Use __slots__ for large numbers of instances
class Point:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

# Create many points
points = [Point(i, i) for i in range(10000)]
# Significant memory savings compared to __dict__
```


### Best Practice 3: Understand Descriptor Priority

```python
# Good: Be explicit about descriptor types
class ReadOnly:
    """Non-data descriptor for read-only attributes"""
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self._name, None)

class Validated:
    """Data descriptor with validation"""
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self._name, None)
    
    def __set__(self, obj, value):
        # Validate before setting
        if value < 0:
            raise ValueError("Must be non-negative")
        obj.__dict__[self._name] = value
```


### Best Practice 4: Use Descriptors for Repeated Logic

```python
# Good: Descriptor for type validation
class Typed:
    def __init__(self, name, expected_type):
        self.name = name
        self.expected_type = expected_type
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name, None)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.expected_type):
            raise TypeError(f"Expected {self.expected_type}")
        obj.__dict__[self.name] = value

class MyClass:
    name = Typed('name', str)
    age = Typed('age', int)

obj = MyClass()
obj.name = "Alice"  # Valid
obj.age = 30  # Valid
# obj.age = "thirty"  # Invalid: TypeError
```


### Best Practice 5: Document Descriptor Behavior

```python
# Good: Document custom descriptors
class Cached:
    """
    Data descriptor that caches computed values.
    
    Priority: Data descriptor (highest)
    Behavior: Computes value on first access, caches thereafter
    """
    def __init__(self, func):
        self.func = func
        self.cache_name = f'_cache_{func.__name__}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        cache = obj.__dict__.get(self.cache_name)
        if cache is None:
            cache = self.func(obj)
            obj.__dict__[self.cache_name] = cache
        return cache
    
    def __set__(self, obj, value):
        obj.__dict__[self.cache_name] = value
```


***

## Exercises

### Exercise 1: Basic Lookup

Create a class with:

- An instance attribute
- A class attribute
- A method

Access all three from an instance and explain which lookup step finds each.

```python
# Your solution here
class Exercise1:
    class_attr = "class"
    
    def method(self):
        return "method"
    
    def __init__(self):
        self.instance_attr = "instance"

obj = Exercise1()
# Access and explain each
```


### Exercise 2: Data Descriptor

Create a data descriptor that tracks how many times an attribute is accessed.

```python
# Your solution here
class AccessTracker:
    pass

class MyClass:
    tracked = AccessTracker()
```


### Exercise 3: Non-Data Descriptor

Create a non-data descriptor that returns the reverse of a string attribute.

```python
# Your solution here
class ReverseString:
    pass

class MyClass:
    reverser = ReverseString()
```


### Exercise 4: MRO with Descriptors

Create a class hierarchy where:

- Parent A has a property
- Parent B has a class attribute with the same name
- Child inherits from both

Demonstrate which one wins.

```python
# Your solution here
class ParentA:
    pass

class ParentB:
    pass

class Child(ParentA, ParentB):
    pass
```


### Exercise 5: Slots Performance

Compare memory usage between a class with `__dict__` and one with `__slots__` when creating 10,000 instances.

```python
# Your solution here
import sys

class WithDict:
    def __init__(self, x, y, z):
        self.x = x
        self.y = y
        self.z = z

class WithSlots:
    __slots__ = ['x', 'y', 'z']
    
    def __init__(self, x, y, z):
        self.x = x
        self.y = y
        self.z = z
```


### Exercise 6: Custom Property

Implement your own version of `property` without using the built-in one.

```python
# Your solution here
class MyProperty:
    pass
```


***

## Interview Questions

### Question 1: Descriptor Priority

**Q:** What is the order of attribute lookup in Python? Explain why a data descriptor overrides an instance attribute.

**A:** The order is: Data Descriptor → Instance Dict → Non-Data Descriptor → Class Dict → Parent Classes. Data descriptors have both `__get__` and `__set__`, giving them highest priority to ensure controlled attribute access.

### Question 2: MRO Explanation

**Q:** What is Method Resolution Order (MRO)? How does Python compute it?

**A:** MRO determines the order Python searches parent classes for attributes. Python uses the C3 linearization algorithm to compute MRO, ensuring a consistent order that respects inheritance relationships and solves the diamond problem.

### Question 3: Property Implementation

**Q:** How does `@property` work internally? Is it a data or non-data descriptor?

**A:** `@property` is a built-in data descriptor with `__get__`, `__set__`, and `__delete__`. It has highest priority in attribute lookup, overriding instance attributes.

### Question 4: Method Binding

**Q:** Why does `obj.method()` automatically pass `obj` as the first argument?

**A:** Functions are non-data descriptors. When accessed via an instance, Python's descriptor mechanism creates a bound method that wraps the function and automatically passes the instance as the first argument.

### Question 5: Slots Trade-offs

**Q:** What are the advantages and disadvantages of using `__slots__`?

**A:**

- **Advantages:** Memory efficiency (no `__dict__`), faster attribute access, prevents arbitrary attribute addition
- **Disadvantages:** Can't add dynamic attributes, more complex inheritance, some libraries expect `__dict__`


### Question 6: Descriptor Creation

**Q:** Create a descriptor that enforces type checking on attribute assignment.

**A:**

```python
class Typed:
    def __init__(self, expected_type):
        self.expected_type = expected_type
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.expected_type):
            raise TypeError(f"Expected {self.expected_type}")
        obj.__dict__[self.name] = value
```


### Question 7: Diamond Problem

**Q:** How does Python's MRO solve the diamond problem in multiple inheritance?

**A:** Python uses C3 linearization to create a consistent linear order of classes, ensuring each class appears only once and respecting the declared inheritance order. This prevents ambiguity in attribute resolution.

### Question 8: Data vs Non-Data

**Q:** What's the difference between data and non-data descriptors? Give an example of each.

**A:**

- **Data descriptor:** Has `__get__` and `__set__`/`__delete__` (e.g., `property`)
- **Non-data descriptor:** Has only `__get__` (e.g., functions/methods)

Data descriptors have higher priority than instance attributes; non-data descriptors have lower priority.

***

## Summary

Python's attribute lookup algorithm is a precisely defined multi-step process that determines how attributes are resolved:

### Key Takeaways

1. **Lookup Order**: Data Descriptor → Instance Dict → Non-Data Descriptor → Class Dict → Parent Classes (via MRO)
2. **Descriptor Types**:
    - **Data descriptors** (`__get__` + `__set__`): Highest priority, override instance attributes
    - **Non-data descriptors** (`__get__` only): Lower priority, overridden by instance attributes
3. **MRO Importance**: Determines parent class search order, critical for multiple inheritance and descriptor resolution
4. **Functions as Descriptors**: Functions are non-data descriptors that create bound methods when accessed via instances
5. **Properties**: Built-in data descriptors for controlled attribute access with getters, setters, and deleters
6. **Slots**: Create data descriptors for specific attributes, improving memory efficiency but preventing dynamic attributes

### Critical Rules

- Data descriptors always beat instance attributes
- Instance attributes beat non-data descriptors
- MRO ensures consistent parent class resolution
- Understanding precedence prevents common pitfalls

Mastering attribute lookup and descriptors is essential for advanced Python programming, framework development, and understanding Python's object model internals.

