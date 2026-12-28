<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python __slots__ — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What is `__slots__`?](#what-is-slots)
    - [Why `__slots__` Exists](#why-slots-exists)
    - [Historical Background](#historical-background)
    - [Memory Problems in Regular Classes](#memory-problems-in-regular-classes)
2. [How Python Stores Attributes](#how-python-stores-attributes)
    - [Instance dictionaries](#instance-dictionaries)
    - [`__dict__`](#dict)
    - [Attribute storage](#attribute-storage)
    - [Dynamic attributes](#dynamic-attributes)
3. [Understanding `__slots__`](#understanding-slots)
    - [Syntax](#syntax)
    - [Behavior](#behavior)
    - [Restrictions](#restrictions)
4. [Creating Slotted Classes](#creating-slotted-classes)
    - [Basic examples](#basic-examples)
    - [Single slot](#single-slot)
    - [Multiple slots](#multiple-slots)
5. [Effects of `__slots__`](#effects-of-slots)
    - [No instance `__dict__`](#no-instance-dict)
    - [Fixed attributes](#fixed-attributes)
    - [Memory savings](#memory-savings)
6. [Attribute Assignment](#attribute-assignment)
    - [Allowed assignments](#allowed-assignments)
    - [Invalid assignments](#invalid-assignments)
7. [Comparing Regular Classes and Slotted Classes](#comparing-regular-classes-and-slotted-classes)
    - [Memory usage](#memory-usage)
    - [Flexibility](#flexibility)
    - [Performance](#performance)
8. [Practical Examples](#practical-examples)
9. [Common Mistakes](#common-mistakes)
10. [Best Practices](#best-practices)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Introduction

### What is `__slots__`?

`__slots__` is a special class attribute in Python that allows you to **explicitly declare the attributes** that a class instance will have, preventing the automatic creation of an instance dictionary (`__dict__`). This leads to significant **memory savings** and slightly **faster attribute access** .

```python
class SlottedClass:
    __slots__ = ['name', 'age']
    
    def __init__(self, name, age):
        self.name = name
        self.age = age
```


### Why `__slots__` Exists

Python classes normally create a `__dict__` for each instance to store attributes dynamically. This dynamic behavior is flexible but **memory-intensive** when you have many instances with the same attributes. `__slots__` exists to:

- **Reduce memory overhead** by eliminating per-instance `__dict__`
- **Prevent accidental attribute creation** (fixed attribute set)
- **Improve attribute access speed** slightly


### Historical Background

`__slots__` was introduced in **Python 2.2** (2001) as part of the new class model. It was created to address memory concerns in applications that create thousands or millions of instances with identical attribute structures, such as:

- Database ORM objects
- Game entities
- Data structures in scientific computing


### Memory Problems in Regular Classes

In a regular Python class, each instance has a `__dict__` that consumes memory:

```python
class RegularClass:
    def __init__(self, name, age):
        self.name = name
        self.age = age

# Create 100,000 instances
instances = [RegularClass(f"person{i}", i) for i in range(100000)]
```

**Memory calculation for regular class:**

- Each `__dict__` consumes ~240 bytes (minimum)
- Each attribute string/object has its own memory
- Total per instance: ~240 bytes + attribute memory

For 100,000 instances: **~24 MB** just for `__dict__` overhead!

***

## How Python Stores Attributes

### Instance dictionaries

By default, Python creates an **instance dictionary** (`__dict__`) for every object to store its attributes:

```python
class Person:
    def __init__(self, name):
        self.name = name

p = Person("Alice")
print(p.__dict__)  # {'name': 'Alice'}
```

The `__dict__` is a hash table that maps attribute names to values.

### `__dict__`

`__dict__` is a **dictionary object** attached to each instance:

```python
class Example:
    pass

e = Example()
e.anything = 123  # Dynamic attribute creation
print(e.__dict__)  # {'anything': 123}
```

**Memory cost of `__dict__`:**

- Empty dict: ~240 bytes
- With attributes: grows dynamically
- Per-instance overhead is significant for large numbers of instances


### Attribute storage

Python stores attributes in the following order:

1. **Class attributes** (in class `__dict__`)
2. **Instance attributes** (in instance `__dict__`)
3. **`__slots__` attributes** (in fixed memory locations, if defined)
```python
class Example:
    class_attr = "class"  # Stored in class __dict__
    
    def __init__(self):
        self.instance_attr = "instance"  # Stored in instance __dict__
```


### Dynamic attributes

Regular Python classes allow **dynamic attribute creation**:

```python
class Dynamic:
    pass

d = Dynamic()
d.new_attr = "created dynamically"  # No error!
d.another_attr = 456
print(d.__dict__)  # {'new_attr': 'created dynamically', 'another_attr': 456}
```

This flexibility is convenient but:

- Consumes more memory
- Can lead to bugs (accidental attribute creation)
- Makes code harder to reason about

***

## Understanding `__slots__`

### Syntax

`__slots__` can be defined as:

1. **A list of strings** (most common):
```python
class MyClass:
    __slots__ = ['attr1', 'attr2', 'attr3']
```

2. **A tuple of strings**:
```python
class MyClass:
    __slots__ = ('attr1', 'attr2')
```

3. **A single string** (for one attribute):
```python
class MyClass:
    __slots__ = 'attr1'  # Equivalent to ['attr1']
```


### Behavior

When `__slots__` is defined:

1. **No instance `__dict__`** is created (unless `__dict__` is explicitly in `__slots__`)
2. **Only declared attributes** can be assigned
3. **Attributes are stored** in fixed memory locations (like C struct fields)
4. **Attribute access is slightly faster** (no dictionary lookup)
```python
class Slotted:
    __slots__ = ['name', 'age']
    
    def __init__(self, name, age):
        self.name = name
        self.age = age

s = Slotted("Alice", 30)
print(s.name)  # "Alice"
print(s.__dict__)  # AttributeError!
```


### Restrictions

`__slots__` has several important restrictions:


| Restriction | Description |
| :-- | :-- |
| **No dynamic attributes** | Cannot assign undeclared attributes |
| **Inheritance complexity** | Slotted classes inherit slots from parent |
| **No `__weakref__` by default** | Must add `'__weakref__'` to `__slots__` if needed |
| **No `__dict__` by default** | Must add `'__dict__'` to `__slots__` if needed |
| **Single inheritance only for slots** | Multiple inheritance with slots can be problematic |

```python
class Slotted:
    __slots__ = ['name']
    
    def __init__(self):
        self.name = "Alice"
        self.age = 30  # AttributeError!
```


***

## Creating Slotted Classes

### Basic examples

Here's a complete slotted class:

```python
class Point:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __repr__(self):
        return f"Point({self.x}, {self.y})"

p = Point(3, 4)
print(p)  # Point(3, 4)
print(p.x)  # 3
```


### Single slot

For a class with only one attribute:

```python
class SingleSlot:
    __slots__ = 'value'
    
    def __init__(self, value):
        self.value = value

s = SingleSlot(100)
print(s.value)  # 100
```

Note: `'value'` (string) is equivalent to `['value']` (list with one element).

### Multiple slots

For classes with multiple attributes:

```python
class Person:
    __slots__ = ['name', 'age', 'email']
    
    def __init__(self, name, age, email):
        self.name = name
        self.age = age
        self.email = email
    
    def __repr__(self):
        return f"Person(name={self.name}, age={self.age}, email={self.email})"

p = Person("Bob", 25, "bob@example.com")
print(p)  # Person(name=Bob, age=25, email=bob@example.com)
```

**ASCII diagram of slot storage:**

```
Person instance (without __dict__):
┌─────────────────────────────────┐
│ __slots__ = ['name', 'age', 'email']
├─────────────────────────────────┤
│ name: "Bob"      (fixed offset) │
│ age: 25          (fixed offset) │
│ email: "bob@..." (fixed offset) │
└─────────────────────────────────┘

Regular Person instance (with __dict__):
┌─────────────────────────────────┐
│ __dict__ = {                    │
│   "name": "Bob",                │
│   "age": 25,                    │
│   "email": "bob@..."            │
│ }                               │
└─────────────────────────────────┘
```


***

## Effects of `__slots__`

### No instance `__dict__`

When `__slots__` is defined, instances **do not have a `__dict__`**:

```python
class Slotted:
    __slots__ = ['name']

s = Slotted()
s.name = "Alice"

try:
    print(s.__dict__)
except AttributeError as e:
    print(f"Error: {e}")  # Error: 'Slotted' object has no attribute '__dict__'
```

**Exception**: If you explicitly add `'__dict__'` to `__slots__`:

```python
class SlottedWithDict:
    __slots__ = ['name', '__dict__']  # Allows dynamic attributes

swd = SlottedWithDict()
swd.name = "Alice"
swd.dynamic = "Works!"  # No error!
print(swd.__dict__)  # {'dynamic': 'Works!'}
```


### Fixed attributes

Slotted classes only allow **declared attributes**:

```python
class Fixed:
    __slots__ = ['name', 'age']

f = Fixed()
f.name = "Alice"  # OK
f.age = 30        # OK
f.email = "test"  # AttributeError!
```

Error message:

```
AttributeError: 'Fixed' object has no attribute 'email'
```

This prevents accidental attribute creation and makes code more predictable.

### Memory savings

The primary benefit of `__slots__` is **memory reduction**:

```python
import sys

class Regular:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Slotted:
    __slots__ = ['name', 'age']
    
    def __init__(self, name, age):
        self.name = name
        self.age = age

# Measure single instance size
r = Regular("Alice", 30)
s = Slotted("Alice", 30)

print(f"Regular instance: {sys.getsizeof(r)} bytes")
print(f"Slotted instance: {sys.getsizeof(s)} bytes")
```

**Typical results:**

- Regular instance: ~400 bytes (includes 240-byte `__dict__`)
- Slotted instance: ~160 bytes (no `__dict__`)
- **Savings: ~60% per instance**

**For 1 million instances:**

- Regular: ~400 MB
- Slotted: ~160 MB
- **Savings: 240 MB**

***

## Attribute Assignment

### Allowed assignments

You can only assign **declared slot attributes**:

```python
class Employee:
    __slots__ = ['name', 'id', 'salary']
    
    def __init__(self, name, id, salary):
        self.name = name   # OK
        self.id = id       # OK
        self.salary = salary  # OK

e = Employee("John", 123, 50000)
e.name = "Jane"  # OK - 'name' is in __slots__
e.salary = 55000  # OK - 'salary' is in __slots__
```


### Invalid assignments

Assigning **undeclared attributes** raises `AttributeError`:

```python
class Employee:
    __slots__ = ['name', 'id']

e = Employee()
e.name = "John"  # OK
e.id = 123       # OK
e.email = "test"  # AttributeError!
```

**Error:**

```
AttributeError: 'Employee' object has no attribute 'email'
```

**Why this happens:**

- Python checks if attribute name is in `__slots__`
- If not found, raises `AttributeError` immediately
- No `__dict__` to store the new attribute

***

## Comparing Regular Classes and Slotted Classes

### Memory usage

| Aspect | Regular Class | Slotted Class |
| :-- | :-- | :-- |
| **Per-instance `__dict__`** | Yes (~240 bytes) | No |
| **Total per instance** | ~400 bytes | ~160 bytes |
| **Memory savings** | Baseline | ~60% reduction |
| **1M instances** | ~400 MB | ~160 MB |

```python
import sys

class Regular:
    def __init__(self, a, b, c):
        self.a = a
        self.b = b
        self.c = c

class Slotted:
    __slots__ = ['a', 'b', 'c']
    
    def __init__(self, a, b, c):
        self.a = a
        self.b = b
        self.c = c

r = Regular(1, 2, 3)
s = Slotted(1, 2, 3)

print(f"Regular: {sys.getsizeof(r)} bytes")
print(f"Slotted: {sys.getsizeof(s)} bytes")
print(f"Savings: {sys.getsizeof(r) - sys.getsizeof(s)} bytes")
```


### Flexibility

| Feature | Regular Class | Slotted Class |
| :-- | :-- | :-- |
| **Dynamic attributes** | ✅ Yes | ❌ No |
| **`__dict__` access** | ✅ Yes | ❌ No (unless added) |
| **`__weakref__` support** | ✅ Yes | ❌ No (unless added) |
| **Attribute inspection** | `dir(obj) + obj.__dict__` | `dir(obj)` only |
| **Serialization** | Easy (dict-based) | Requires custom code |

**Regular class (flexible):**

```python
class Flexible:
    pass

f = Flexible()
f.anything = "works"  # No error
f.__dict__['new'] = "also works"
```

**Slotted class (restricted):**

```python
class Restricted:
    __slots__ = ['name']

r = Restricted()
r.name = "Alice"  # OK
r.anything = "fails"  # AttributeError!
```


### Performance

| Operation | Regular Class | Slotted Class |
| :-- | :-- | :-- |
| **Attribute access** | Hash lookup (~50 ns) | Fixed offset (~30 ns) |
| **Attribute assignment** | Hash lookup + store | Fixed offset + store |
| **Memory allocation** | Larger (with `__dict__`) | Smaller |
| **Garbage collection** | Standard | Slightly faster |

**Attribute access speed:**

```python
import timeit

class Regular:
    def __init__(self):
        self.x = 1
        self.y = 2
        self.z = 3

class Slotted:
    __slots__ = ['x', 'y', 'z']
    
    def __init__(self):
        self.x = 1
        self.y = 2
        self.z = 3

r = Regular()
s = Slotted()

regular_time = timeit.timeit(lambda: r.x + r.y + r.z, number=1000000)
slotted_time = timeit.timeit(lambda: s.x + s.y + s.z, number=1000000)

print(f"Regular: {regular_time:.3f}s")
print(f"Slotted: {slotted_time:.3f}s")
print(f"Speedup: {(regular_time/slotted_time-1)*100:.1f}%")
```

**Typical results:** 10-20% faster attribute access for slotted classes .

***

## Practical Examples

### Example 1: Game Entities

Game development often creates thousands of similar objects:

```python
class GameObject:
    __slots__ = ['x', 'y', 'vx', 'vy', 'active']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.vx = 0
        self.vy = 0
        self.active = True
    
    def update(self, dt):
        if self.active:
            self.x += self.vx * dt
            self.y += self.vy * dt

# Create 10,000 game objects
objects = [GameObject(i, i) for i in range(10000)]

# Update all objects
for obj in objects:
    obj.update(0.016)  # 60 FPS
```

**Memory benefit:** 10,000 objects save ~2.4 MB compared to regular classes.

### Example 2: Database ORM

ORM objects often have fixed attribute sets:

```python
class User:
    __slots__ = ['id', 'name', 'email', 'created_at']
    
    def __init__(self, id, name, email, created_at):
        self.id = id
        self.name = name
        self.email = email
        self.created_at = created_at
    
    def __repr__(self):
        return f"User(id={self.id}, name={self.name})"

# Load 100,000 users from database
users = [
    User(i, f"User{i}", f"user{i}@example.com", "2024-01-01")
    for i in range(100000)
]
```

**Memory benefit:** 100,000 users save ~24 MB.

### Example 3: Data Structures

Fixed data structures benefit from slots:

```python
class Vector3:
    __slots__ = ['x', 'y', 'z']
    
    def __init__(self, x=0, y=0, z=0):
        self.x = x
        self.y = y
        self.z = z
    
    def __add__(self, other):
        return Vector3(
            self.x + other.x,
            self.y + other.y,
            self.z + other.z
        )
    
    def __repr__(self):
        return f"Vector3({self.x}, {self.y}, {self.z})"

# Create millions of vectors
vectors = [Vector3(i, i*2, i*3) for i in range(1000000)]
```


### Example 4: Slotted Class with Methods

```python
class Rectangle:
    __slots__ = ['width', 'height']
    
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height
    
    def perimeter(self):
        return 2 * (self.width + self.height)
    
    def __repr__(self):
        return f"Rectangle({self.width}, {self.height})"

r = Rectangle(10, 5)
print(r.area())  # 50
print(r.perimeter())  # 30
```


***

## Common Mistakes

### Mistake 1: Forgot to add `__dict__` for dynamic attributes

```python
class Broken:
    __slots__ = ['name']

b = Broken()
b.name = "Alice"  # OK
b.age = 30  # AttributeError!
```

**Fix** (if you need dynamic attributes):

```python
class Fixed:
    __slots__ = ['name', '__dict__']  # Add '__dict__'

f = Fixed()
f.name = "Alice"  # OK
f.age = 30  # OK now!
```


### Mistake 2: Forgot to add `__weakref__` for weak references

```python
import weakref

class NoWeakref:
    __slots__ = ['name']

n = NoWeakref()
n.name = "Alice"

try:
    ref = weakref.ref(n)  # TypeError!
except TypeError as e:
    print(f"Error: {e}")
```

**Fix**:

```python
class WithWeakref:
    __slots__ = ['name', '__weakref__']  # Add '__weakref__'

w = WithWeakref()
w.name = "Alice"
ref = weakref.ref(w)  # Works!
```


### Mistake 3: Inheritance with slots

```python
class Parent:
    __slots__ = ['name']

class Child(Parent):
    __slots__ = ['age']  # Only 'age' is slotted, 'name' is not!

c = Child()
c.age = 30  # OK
c.name = "Alice"  # AttributeError!
```

**Fix** (inherit parent slots):

```python
class Parent:
    __slots__ = ['name']

class Child(Parent):
    __slots__ = ['name', 'age']  # Include parent slots

c = Child()
c.name = "Alice"  # OK
c.age = 30  # OK
```


### Mistake 4: Using slots with multiple inheritance

```python
class A:
    __slots__ = ['a']

class B:
    __slots__ = ['b']

class C(A, B):  # TypeError!
    __slots__ = ['c']
```

**Error:** `TypeError: lubricating multiple inheritance with slots is not supported`

**Fix:** Avoid multiple inheritance with slots, or use `__dict__`:

```python
class A:
    __slots__ = ['a', '__dict__']

class B:
    __slots__ = ['b', '__dict__']

class C(A, B):  # Now works
    __slots__ = ['c', '__dict__']
```


### Mistake 5: Trying to access `__dict__` in slotted class

```python
class Slotted:
    __slots__ = ['name']

s = Slotted()
s.name = "Alice"

print(s.__dict__)  # AttributeError!
```


***

## Best Practices

### Best Practice 1: Use `__slots__` for memory-intensive classes

Use `__slots__` when:

- Creating **thousands/millions** of instances
- Instances have **fixed attribute sets**
- Memory is a **critical concern**

```python
# Good use case
class Particle:
    __slots__ = ['x', 'y', 'z', 'mass', 'velocity']
    
    def __init__(self, x, y, z, mass, velocity):
        self.x = x
        self.y = y
        self.z = z
        self.mass = mass
        self.velocity = velocity
```


### Best Practice 2: Add `__dict__` and `__weakref__` when needed

```python
class FlexibleSlotted:
    __slots__ = ['name', 'age', '__dict__', '__weakref__']
    
    def __init__(self, name, age):
        self.name = name
        self.age = age
```

This gives you:

- Memory savings for declared attributes
- Dynamic attribute support via `__dict__`
- Weak reference support via `__weakref__`


### Best Practice 3: Document slot attributes

```python
class Point:
    """
    A 2D point with fixed attributes.
    
    Slots:
        x: X-coordinate (float)
        y: Y-coordinate (float)
    """
    __slots__ = ['x', 'y']
    
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y
```


### Best Practice 4: Don't use `__slots__` for small-scale applications

For applications with:

- Few instances (< 1000)
- Dynamic attribute requirements
- Prototyping/MVP stages

**Regular classes are fine** - the memory savings won't matter.

### Best Practice 5: Test memory usage

```python
import sys
import tracemalloc

class Regular:
    def __init__(self, a, b):
        self.a = a
        self.b = b

class Slotted:
    __slots__ = ['a', 'b']
    
    def __init__(self, a, b):
        self.a = a
        self.b = b

# Test with 100,000 instances
n = 100000

regular_instances = [Regular(1, 2) for _ in range(n)]
slotted_instances = [Slotted(1, 2) for _ in range(n)]

regular_size = sys.getsizeof(regular_instances[0]) * n
slotted_size = sys.getsizeof(slotted_instances[0]) * n

print(f"Regular: {regular_size / 1024 / 1024:.2f} MB")
print(f"Slotted: {slotted_size / 1024 / 1024:.2f} MB")
print(f"Savings: {(regular_size - slotted_size) / 1024 / 1024:.2f} MB")
```


***

## Exercises

### Exercise 1: Basic Slotted Class

Create a slotted class `Circle` with slots `radius` and `color`. Add a method `area()` that returns the circle's area.

```python
# Your code here
class Circle:
    pass

# Test
c = Circle(5, "red")
print(c.area())  # Should print ~78.54
```


### Exercise 2: Memory Comparison

Create both a regular and slotted version of a `Point` class. Create 100,000 instances of each and compare memory usage using `sys.getsizeof()`.

```python
import sys

# Your code here

# Calculate and print memory difference
```


### Exercise 3: Attribute Validation

Create a slotted class `Account` with slots `balance` and `owner`. Add validation so that `balance` cannot be negative.

```python
class Account:
    # Your code here
    pass

# Test
a = Account()
a.owner = "Alice"
a.balance = 100  # OK
a.balance = -50  # Should raise ValueError
```


### Exercise 4: Inheritance with Slots

Create a parent class `Person` with slot `name` and a child class `Employee` that adds slot `employee_id`. Ensure both slots work correctly.

```python
# Your code here

# Test
e = Employee()
e.name = "Alice"
e.employee_id = 12345
```


### Exercise 5: Slotted Class with Methods

Create a slotted class `Matrix2x2` with slots `a`, `b`, `c`, `d` (representing a 2×2 matrix). Add methods:

- `determinant()` - returns the determinant
- `transpose()` - returns a new transposed matrix

```python
class Matrix2x2:
    # Your code here
    pass

# Test
m = Matrix2x2(1, 2, 3, 4)
print(m.determinant())  # Should print -2
```


***

## Interview Questions

### Question 1: What is `__slots__` and why would you use it?

**Expected answer:**
`__slots__` is a special class attribute that declares the attributes a class instance will have, preventing the automatic creation of an instance `__dict__`. You would use it to:

- Reduce memory overhead (eliminate per-instance `__dict__`)
- Prevent accidental attribute creation (fixed attribute set)
- Slightly improve attribute access speed


### Question 2: What happens when you define `__slots__` in a class?

**Expected answer:**
When `__slots__` is defined:

1. No instance `__dict__` is created (unless `'__dict__'` is in `__slots__`)
2. Only declared attributes can be assigned
3. Attributes are stored in fixed memory locations
4. `__weakref__` is not supported by default (must add `'__weakref__'`)

### Question 3: How do you enable dynamic attributes in a slotted class?

**Expected answer:**
Add `'__dict__'` to the `__slots__` list:

```python
class SlottedWithDict:
    __slots__ = ['name', '__dict__']
```

This allows both slot attributes and dynamic attributes.

### Question 4: How do you enable weak references in a slotted class?

**Expected answer:**
Add `'__weakref__'` to the `__slots__` list:

```python
class SlottedWithWeakref:
    __slots__ = ['name', '__weakref__']
```

Without this, `weakref.ref()` will raise a `TypeError`.

### Question 5: What is the memory savings of using `__slots__`?

**Expected answer:**

- Each instance `__dict__` consumes ~240 bytes minimum
- Slotted instances are ~160 bytes (no `__dict__`)
- **Savings: ~60% per instance** (~80 bytes)
- For 1 million instances: ~80 MB saved


### Question 6: What happens with inheritance when using `__slots__`?

**Expected answer:**
Child classes must explicitly include parent slots in their `__slots__`:

```python
class Parent:
    __slots__ = ['name']

class Child(Parent):
    __slots__ = ['name', 'age']  # Must include 'name'
```

If you don't include parent slots, only child slots will be slotted.

### Question 7: Can you use `__slots__` with multiple inheritance?

**Expected answer:**
Generally **no**. Multiple inheritance with `__slots__` causes a `TypeError`. To work around this:

- Avoid multiple inheritance with slots
- Add `'__dict__'` to all parent classes' `__slots__`


### Question 8: What are the performance implications of `__slots__`?

**Expected answer:**

- **Attribute access:** ~10-20% faster (no dictionary lookup)
- **Memory allocation:** Faster (smaller objects)
- **Garbage collection:** Slightly faster
- **Overall:** Benefits are noticeable with many instances, minimal for small-scale


### Question 9: When should you NOT use `__slots__`?

**Expected answer:**

- Few instances (< 1000)
- Need dynamic attributes
- Prototyping/MVP stages
- Multiple inheritance scenarios
- When serialization flexibility is critical


### Question 10: How do you inspect attributes of a slotted class?

**Expected answer:**
Since slotted classes don't have `__dict__`:

- Use `dir(obj)` to see all attributes
- Access attributes directly
- Cannot use `obj.__dict__` (raises `AttributeError`)

```python
class Slotted:
    __slots__ = ['name', 'age']

s = Slotted()
s.name = "Alice"
s.age = 30

print(dir(s))  # ['__slots__', 'name', 'age']
# print(s.__dict__)  # AttributeError!
```


***

## Summary

`__slots__` is a powerful Python feature for **memory optimization** in classes with many instances and fixed attribute sets. Here's what you've learned:

### Key Points

| Concept | Summary |
| :-- | :-- |
| **What** | Declares fixed attributes, eliminates instance `__dict__` |
| **Why** | 60% memory savings, prevents accidental attributes, faster access |
| **Syntax** | `__slots__ = ['attr1', 'attr2']` (list/tuple/string) |
| **Effect** | No `__dict__`, fixed attributes, memory-efficient storage |
| **When** | Thousands/millions of instances, fixed attributes, memory critical |
| **When not** | Few instances, dynamic attributes, prototyping |

### Memory Impact

- **Regular class:** ~400 bytes per instance (with 240-byte `__dict__`)
- **Slotted class:** ~160 bytes per instance (no `__dict__`)
- **Savings:** ~60% (~80 bytes per instance)
- **1M instances:** 240 MB saved


### Important Additions

```python
class CompleteSlotted:
    __slots__ = ['name', 'age', '__dict__', '__weakref__']
```

- `__dict__`: Enables dynamic attributes
- `__weakref__`: Enables weak references


### Best Practices

1. ✅ Use for memory-intensive applications
2. ✅ Add `__dict__` and `__weakref__` when needed
3. ✅ Document slot attributes
4. ❌ Don't use for small-scale applications
5. ❌ Avoid multiple inheritance with slots

`__slots__` transforms Python classes from flexible dictionaries to efficient structs, making it invaluable for high-performance applications while maintaining Python's readability .

