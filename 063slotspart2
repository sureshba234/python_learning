<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python __slots__ — Part 2: Advanced Usage

## Table of Contents

1. [Inheritance and __slots__](#inheritance-and-__slots__)
    - [Single Inheritance](#single-inheritance)
    - [Multiple Inheritance](#multiple-inheritance)
    - [Slot Inheritance Rules](#slot-inheritance-rules)
2. [Combining __slots__ with __dict__](#combining-__slots__-with-__dict__)
    - [Restoring Dynamic Attributes](#restoring-dynamic-attributes)
    - [Hybrid Classes](#hybrid-classes)
3. [Weak References](#weak-references)
    - [__weakref__](#__weakref__)
    - [Weak Reference Support](#weak-reference-support)
4. [Properties and Slots](#properties-and-slots)
    - [Interaction](#interaction)
    - [Examples](#examples)
5. [Descriptors and Slots](#descriptors-and-slots)
    - [Slot Descriptors](#slot-descriptors)
    - [Behavior](#behavior)
6. [Dataclasses and Slots](#dataclasses-and-slots)
    - [slots=True](#slots=true)
    - [Memory Optimization](#memory-optimization)
7. [Mixins and Slots](#mixins-and-slots)
8. [Multiple Inheritance Edge Cases](#multiple-inheritance-edge-cases)
9. [Real-World Use Cases](#real-world-use-cases)
    - [Large Object Collections](#large-object-collections)
    - [Data Models](#data-models)
    - [Scientific Computing](#scientific-computing)
10. [Common Pitfalls](#common-pitfalls)
11. [Best Practices](#best-practices)
12. [Exercises](#exercises)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)

***

## Inheritance and __slots__

### Single Inheritance

When a class with `__slots__` is inherited, the behavior depends on whether the child class also defines `__slots__`:

```python
# Parent with __slots__
class Point:
    __slots__ = ('x', 'y')
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

# Child WITHOUT __slots__ - gets __dict__ back
class Point3D_NoSlots(Point):
    def __init__(self, x, y, z):
        super().__init__(x, y)
        self.z = z  # Works because __dict__ is created

p3 = Point3D_NoSlots(1, 2, 3)
print(p3.z)  # 3
print(hasattr(p3, '__dict__'))  # True

# Child WITH __slots__ - preserves memory efficiency
class Point3D(Point):
    __slots__ = ('z',)
    
    def __init__(self, x, y, z):
        super().__init__(x, y)
        self.z = z

p3_fixed = Point3D(1, 2, 3)
print(p3_fixed.z)  # 3
print(hasattr(p3_fixed, '__dict__'))  # False
```

**Key insight**: If a child class doesn't define `__slots__`, Python automatically adds a `__dict__` to the child, destroying the memory optimization .

### Multiple Inheritance

Multiple inheritance with `__slots__` is tricky. **At most one parent can have `__slots__` without `__dict__`**:

```python
# This WORKS: Only one parent with __slots__
class Base:
    __slots__ = ('a',)
    
class Mixin:
    def mixin_method(self):
        return "mixin"

class Child(Base, Mixin):
    __slots__ = ('b',)
    
obj = Child()
obj.a = 1
obj.b = 2
print(obj.mixin_method())  # "mixin"

# This FAILS: Two parents with __slots__ (no __dict__)
class Base1:
    __slots__ = ('x',)

class Base2:
    __slots__ = ('y',)

try:
    class BadChild(Base1, Base2):
        __slots__ = ('z',)
except TypeError as e:
    print(f"Error: {e}")  # "TypeError: Cannot create a consistent method resolution"

# WORKAROUND: Add __dict__ to one parent
class Base1Fixed:
    __slots__ = ('x',)
    __dict__ = None  # Still no __dict__

class Base2WithDict:
    __slots__ = ('y',)
    
class GoodChild(Base1Fixed, Base2WithDict):
    __slots__ = ('z',)
    # This still fails - need different approach
```

**Correct multiple inheritance pattern**:

```python
# One parent MUST have __dict__ (or no __slots__)
class SlotsBase:
    __slots__ = ('a',)

class DictMixin:
    pass  # No __slots__ - will provide __dict__

class Combined(SlotsBase, DictMixin):
    __slots__ = ('b',)
    # This works because DictMixin doesn't claim __slots__

obj = Combined()
obj.a = 1
obj.b = 2
obj.dynamic = 3  # Works due to __dict__ from DictMixin
```


### Slot Inheritance Rules

| Scenario | Child Gets `__dict__`? | Memory Efficient? |
| :-- | :-- | :-- |
| Parent has `__slots__`, child has no `__slots__` | ✅ Yes | ❌ No |
| Parent has `__slots__`, child has `__slots__` | ❌ No | ✅ Yes |
| Parent has no `__slots__`, child has `__slots__` | ❌ No (but parent has it) | ⚠️ Partial |
| Multiple parents with `__slots__` | Error (unless one has `__dict__`) | ❌ N/A |

**Rule**: To maintain memory efficiency through inheritance, **every class in the inheritance chain must define `__slots__`** .

***

## Combining __slots__ with __dict__

### Restoring Dynamic Attributes

You can explicitly add `__dict__` to a slotted class to restore dynamic attribute support:

```python
class SlottedWithDict:
    __slots__ = ('x', 'y', '__dict__')
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

obj = SlottedWithDict(1, 2)
obj.x = 10  # Slot attribute
obj.dynamic = 99  # Works! Stored in __dict__

print(obj.x)  # 10
print(obj.dynamic)  # 99
print(hasattr(obj, '__dict__'))  # True

# Memory comparison
import sys
print(f"Slots only: {sys.getsizeof(SlottedWithDict(1, 2))} bytes")
# Still more efficient than pure __dict__ classes because slots still optimize fixed attributes
```

**Trade-off**: You lose some memory efficiency but gain flexibility for dynamic attributes.

### Hybrid Classes

Create classes that use slots for known attributes and `__dict__` for extras:

```python
class HybridConfig:
    """Config class with fixed slots + dynamic overrides"""
    __slots__ = ('name', 'version', '__dict__')
    
    def __init__(self, name, version, **kwargs):
        self.name = name
        self.version = version
        # Dynamic kwargs go into __dict__
        for key, value in kwargs.items():
            setattr(self, key, value)

cfg = HybridConfig('myapp', '1.0', debug=True, log_level='info')
print(cfg.name)  # 'myapp' (slot)
print(cfg.debug)  # True (dynamic)
print(cfg.log_level)  # 'info' (dynamic)

# Access all attributes
for attr in ['name', 'version', 'debug', 'log_level']:
    print(f"{attr}: {getattr(cfg, attr)}")
```

**Use case**: Configuration objects, data models where you know core fields but need extensibility.

***

## Weak References

### __weakref__

By default, classes with `__slots__` **don't support weak references**. To enable them, add `__weakref__` to slots:

```python
# WITHOUT weak reference support
class NoWeakRef:
    __slots__ = ('x',)

obj = NoWeakRef()
obj.x = 1

import weakref
try:
    ref = weakref.ref(obj)
    print("Weak reference created")
except TypeError as e:
    print(f"Error: {e}")  # "TypeError: cannot create weak reference to 'NoWeakRef' object"

# WITH weak reference support
class WithWeakRef:
    __slots__ = ('x', '__weakref__')

obj2 = WithWeakRef()
obj2.x = 1

ref2 = weakref.ref(obj2)
print(f"Weak reference works: {ref2()}")  # <WithWeakRef object at 0x...>
print(f"x via ref: {ref2().x}")  # 1
```


### Weak Reference Support

```python
import weakref

class CacheEntry:
    __slots__ = ('key', 'value', '__weakref__')
    
    def __init__(self, key, value):
        self.key = key
        self.value = value

# Create cache entry
entry = CacheEntry('user_123', {'name': 'Alice'})

# Create weak reference
weak_entry = weakref.ref(entry)

# Verify it works
print(f"Entry exists: {weak_entry() is not None}")  # True
print(f"Key: {weak_entry().key}")  # 'user_123'

# Delete original
del entry

# Weak reference now returns None
print(f"Entry exists after del: {weak_entry() is not None}")  # False

# Use with callback
def on_deleted(ref):
    print("Cache entry was deleted!")

weak_entry_callback = weakref.ref(CacheEntry('temp', 123), on_deleted)
del weak_entry_callback.__class__  # Trigger deletion
# Output: "Cache entry was deleted!"
```

**Critical**: Always include `__weakref__` in `__slots__` if you need weak reference support (common in caches, observer patterns, or parent-child relationships) .

***

## Properties and Slots

### Interaction

Properties work **normally** with `__slots__` because they're stored in the class (not instance):

```python
class Circle:
    __slots__ = ('_radius',)
    
    def __init__(self, radius):
        self._radius = radius
    
    @property
    def radius(self):
        """Get radius"""
        return self._radius
    
    @radius.setter
    def radius(self, value):
        """Set radius with validation"""
        if value <= 0:
            raise ValueError("Radius must be positive")
        self._radius = value
    
    @property
    def area(self):
        """Calculate area (no setter - read-only)"""
        return 3.14159 * self._radius ** 2

circle = Circle(5)
print(circle.radius)  # 5
print(circle.area)  # 78.53975

circle.radius = 10
print(circle.radius)  # 10
print(circle.area)  # 314.159

# circle.area = 100  # AttributeError: can't set attribute
```

Properties don't consume slot space - they're class attributes.

### Examples

```python
class Employee:
    __slots__ = ('_name', '_salary', '__weakref__')
    
    def __init__(self, name, salary):
        self._name = name
        self._salary = salary
    
    @property
    def name(self):
        return self._name
    
    @property
    def salary(self):
        return self._salary
    
    @salary.setter
    def salary(self, value):
        if value < 0:
            raise ValueError("Salary cannot be negative")
        self._salary = value
    
    @property
    def annual_salary(self):
        """Read-only computed property"""
        return self._salary * 12
    
    def __repr__(self):
        return f"Employee({self._name}, ${self._salary})"

emp = Employee("John", 5000)
print(emp.name)  # "John"
print(emp.annual_salary)  # 60000

emp.salary = 5500
print(emp.salary)  # 5500
print(emp.annual_salary)  # 66000
```

**Key point**: Properties are **free** with `__slots__` - they don't negate memory benefits .

***

## Descriptors and Slots

### Slot Descriptors

Descriptors work with `__slots__` because they're also class-level:

```python
class Validated:
    """Descriptor for validated attributes"""
    def __init__(self, initial=None):
        self.initial = initial
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self._storage, self.initial)
    
    def __set__(self, obj, value):
        if not isinstance(value, int):
            raise TypeError("Must be int")
        if value < 0:
            raise ValueError("Must be positive")
        setattr(obj, self._storage, value)
    
    def __set_name__(self, owner, name):
        self._storage = f'_{name}'

class Product:
    __slots__ = ('quantity', 'price', '__weakref__')
    # Descriptors defined as class attributes
    quantity = Validated(0)
    price = Validated(0)
    
    def __init__(self, name, quantity, price):
        self._name = name  # Regular slot
        Product.quantity.__set__(self, quantity)
        Product.price.__set__(self, price)
    
    @property
    def name(self):
        return self._name
    
    @property
    def total(self):
        return self.quantity * self.price

prod = Product("Laptop", 10, 999)
print(prod.quantity)  # 10
print(prod.price)  # 999
print(prod.total)  # 9990

# prod.quantity = -5  # ValueError: Must be positive
# prod.price = "invalid"  # TypeError: Must be int
```


### Behavior

```python
class Temperature:
    __slots__ = ('_celsius',)
    
    def __init__(self, celsius):
        self._celsius = celsius
    
    # Descriptor for validation
    class Celsius:
        def __get__(self, obj, objtype=None):
            return obj._celsius if obj else self
        
        def __set__(self, obj, value):
            if value < -273.15:
                raise ValueError("Below absolute zero")
            obj._celsius = value
    
    celsius = Celsius()

temp = Temperature(25)
print(temp.celsius)  # 25

temp.celsius = 100
print(temp.celsius)  # 100

# temp.celsius = -300  # ValueError
```

**Key insight**: Descriptors are **class-level** objects, so they don't conflict with instance-level `__slots__` .

***

## Dataclasses and Slots

### slots=True

Python 3.10+ added `slots=True` to dataclasses:

```python
from dataclasses import dataclass

# Without slots (has __dict__)
@dataclass
class PersonNoSlots:
    name: str
    age: int

p1 = PersonNoSlots("Alice", 30)
print(hasattr(p1, '__dict__'))  # True

# With slots (no __dict__)
@dataclass(slots=True)
class PersonSlots:
    name: str
    age: int

p2 = PersonSlots("Bob", 25)
print(hasattr(p2, '__dict__'))  # False
print(p2.name)  # "Bob"
print(p2.age)  # 25
```


### Memory Optimization

```python
import sys
from dataclasses import dataclass

@dataclass
class PointDict:
    x: float
    y: float
    z: float

@dataclass(slots=True)
class PointSlots:
    x: float
    y: float
    z: float

dict_point = PointDict(1.0, 2.0, 3.0)
slots_point = PointSlots(1.0, 2.0, 3.0)

print(f"Point with __dict__: {sys.getsizeof(dict_point)} bytes")
print(f"Point with __slots__: {sys.getsizeof(slots_point)} bytes")

# For large collections
points_dict = [PointDict(i, i+1, i+2) for i in range(10000)]
points_slots = [PointSlots(i, i+1, i+2) for i in range(10000)]

print(f"10k Points with __dict__: {sys.getsizeof(points_dict)} bytes")
print(f"10k Points with __slots__: {sys.getsizeof(points_slots)} bytes")
```

**Real savings**: Dataclasses with `slots=True` can save **~50% memory** per instance compared to regular dataclasses .

```python
from dataclasses import dataclass

@dataclass(slots=True)
class Vector3D:
    x: float
    y: float
    z: float
    
    def __add__(self, other):
        return Vector3D(
            self.x + other.x,
            self.y + other.y,
            self.z + other.z
        )
    
    def __repr__(self):
        return f"Vector3D({self.x}, {self.y}, {self.z})"

v1 = Vector3D(1.0, 2.0, 3.0)
v2 = Vector3D(4.0, 5.0, 6.0)
v3 = v1 + v2
print(v3)  # Vector3D(5.0, 7.0, 9.0)
```


***

## Mixins and Slots

Mixins typically **should not define `__slots__`** unless they're designed for specific inheritance patterns:

```python
# GOOD: Mixin without __slots__ (provides __dict__ compatibility)
class LoggingMixin:
    def log(self, message):
        print(f"[LOG] {message}")
    
    def debug(self, message):
        self.log(f"DEBUG: {message}")

class SlottedClass(LoggingMixin):
    __slots__ = ('x',)
    
    def __init__(self, x):
        self.x = x

obj = SlottedClass(5)
obj.log("Hello")  # Works!
obj.x = 10
```

```python
# RISKY: Mixin with __slots__ (requires careful inheritance)
class SlotsMixin:
    __slots__ = ('mixin_attr',)
    
    def __init__(self):
        self.mixin_attr = "default"

# Must ensure base class also has __slots__
class Base:
    __slots__ = ('base_attr',)

class Combined(Base, SlotsMixin):
    __slots__ = ('combined_attr',)
    
    def __init__(self):
        super().__init__()
        SlotsMixin.__init__(self)
        self.combined_attr = "value"

obj = Combined()
print(obj.mixin_attr)  # "default"
print(obj.base_attr)  # AttributeError! (SlotsMixin.__init__ didn't set it)
```

**Best practice**: Mixins without `__slots__` are safer and more reusable .

***

## Multiple Inheritance Edge Cases

### Edge Case 1: Two slotted parents

```python
class A:
    __slots__ = ('a',)

class B:
    __slots__ = ('b',)

# ERROR: Cannot create consistent method resolution
try:
    class C(A, B):
        __slots__ = ('c',)
except TypeError as e:
    print(f"Error: {e}")
```


### Edge Case 2: One slotted, one dict

```python
class A:
    __slots__ = ('a',)

class B:
    pass  # No __slots__ - has __dict__

class C(A, B):
    __slots__ = ('c',)

obj = C()
obj.a = 1
obj.c = 2
obj.dynamic = 3  # Works via __dict__ from B
print(obj.dynamic)  # 3
```


### Edge Case 3: Diamond inheritance

```python
class Base:
    __slots__ = ('base',)

class Left(Base):
    __slots__ = ('left',)

class Right(Base):
    __slots__ = ('right',)

class Diamond(Left, Right):
    __slots__ = ('diamond',)

obj = Diamond()
obj.base = 'base'
obj.left = 'left'
obj.right = 'right'
obj.diamond = 'diamond'

print(obj.base)  # 'base'
print(obj.left)  # 'left'
```

**Rule**: In diamond inheritance, only one path to `Base` is used (MRO), so it works if all classes define `__slots__` .

***

## Real-World Use Cases

### Large Object Collections

```python
from dataclasses import dataclass
import sys

@dataclass(slots=True)
class Transaction:
    id: int
    amount: float
    timestamp: int
    user_id: int
    status: str

# Create 1 million transactions
transactions = [
    Transaction(i, i * 1.5, 1699999999 + i, i % 1000, "completed")
    for i in range(1000000)
]

print(f"1M transactions with slots: ~{sys.getsizeof(transactions) / 1e6:.1f} MB")
# Without slots: ~2x more memory
```


### Data Models

```python
from dataclasses import dataclass

@dataclass(slots=True)
class Node:
    """Graph node with weak reference support"""
    __slots__ = ('id', 'value', 'neighbors', '__weakref__')
    
    id: int
    value: float
    neighbors: list
    
    def __post_init__(self):
        self.neighbors = []
    
    def add_neighbor(self, node):
        self.neighbors.append(node)

# Create graph
nodes = [Node(i, i * 1.5, []) for i in range(10000)]
for i in range(len(nodes) - 1):
    nodes[i].add_neighbor(nodes[i + 1])

print(f"10k nodes with slots: memory efficient")
```


### Scientific Computing

```python
from dataclasses import dataclass
import numpy as np

@dataclass(slots=True)
class Particle:
    """Particle for physics simulation"""
    __slots__ = ('position', 'velocity', 'mass', '__weakref__')
    
    position: np.ndarray
    velocity: np.ndarray
    mass: float
    
    def kinetic_energy(self):
        return 0.5 * self.mass * np.sum(self.velocity ** 2)
    
    def apply_force(self, force, dt=0.01):
        acceleration = force / self.mass
        self.velocity += acceleration * dt

# Create particle system
particles = [
    Particle(
        position=np.array([i, i+1, i+2]),
        velocity=np.array([0.1, 0.2, 0.3]),
        mass=1.0
    )
    for i in range(100000)
]

total_ke = sum(p.kinetic_energy() for p in particles)
print(f"Total kinetic energy: {total_ke}")
```

**Benefit**: In scientific computing with millions of objects, `__slots__` can save **hundreds of MBs** of memory .

***

## Common Pitfalls

### Pitfall 1: forgetting __weakref__

```python
class Cache:
    __slots__ = ('key', 'value')  # Missing __weakref__

cache = Cache()
import weakref
# weakref.ref(cache)  # TypeError!
```

**Fix**: Add `__weakref__` to `__slots__`.

### Pitfall 2: Inheritance without __slots__

```python
class Parent:
    __slots__ = ('x',)

class Child(Parent):
    pass  # No __slots__ - gets __dict__!

obj = Child()
obj.x = 1
obj.y = 2  # Works but destroys memory optimization
print(hasattr(obj, '__dict__'))  # True
```

**Fix**: Every class in inheritance chain must define `__slots__`.

### Pitfall 3: Multiple slotted parents

```python
class A:
    __slots__ = ('a',)

class B:
    __slots__ = ('b',)

# class C(A, B):  # TypeError!
#     __slots__ = ('c',)
```

**Fix**: Ensure only one parent has `__slots__` without `__dict__`.

### Pitfall 4: Trying to add dynamic attributes

```python
class Slotted:
    __slots__ = ('x',)

obj = Slotted()
obj.x = 1
obj.y = 2  # AttributeError!
```

**Fix**: Add `__dict__` to `__slots__` if you need dynamic attributes.

### Pitfall 5: Dataclass without slots=True

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

obj = Point(1.0, 2.0)
print(hasattr(obj, '__dict__'))  # True - not memory optimized!
```

**Fix**: Use `@dataclass(slots=True)` for memory efficiency.

***

## Best Practices

| Practice | Recommendation |
| :-- | :-- |
| **When to use** | Large collections (>10k objects), memory-constrained environments |
| **Inheritance** | Every class in chain must define `__slots__` |
| **Weak references** | Add `__weakref__` if needed for caches/observers |
| **Dynamic attributes** | Add `__dict__` to `__slots__` if flexibility needed |
| **Dataclasses** | Use `@dataclass(slots=True)` for modern Python |
| **Mixins** | Avoid `__slots__` in mixins unless specialized |
| **Multiple inheritance** | Only one slotted parent without `__dict__` |
| **Properties** | Safe to use - no memory cost |
| **Descriptors** | Safe - class-level, don't conflict |

**Rule of thumb**: Use `__slots__` when:

- You create **thousands/millions** of instances
- Memory is a **critical constraint**
- You know **all attributes** upfront
- You don't need **dynamic attribute addition**

***

## Exercises

### Exercise 1: Basic Slots Inheritance

Create a `Rectangle` class with `__slots__` and a `Square` subclass that preserves memory efficiency.

```python
# Your code here
class Rectangle:
    __slots__ = ('width', 'height')
    
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height

class Square(Rectangle):
    __slots__ = ()
    
    def __init__(self, side):
        super().__init__(side, side)

sq = Square(5)
print(sq.area())  # 25
print(hasattr(sq, '__dict__'))  # False
```


### Exercise 2: Weak Reference Support

Create a `Node` class that supports weak references for a graph structure.

```python
import weakref

class Node:
    __slots__ = ('id', 'value', 'neighbors', '__weakref__')
    
    def __init__(self, id, value):
        self.id = id
        self.value = value
        self.neighbors = []
    
    def add_neighbor(self, node):
        self.neighbors.append(node)

n1 = Node(1, "A")
n2 = Node(2, "B")
n1.add_neighbor(n2)

ref = weakref.ref(n2)
print(ref().value)  # "B"
```


### Exercise 3: Hybrid Class

Create a `Config` class with fixed slots plus dynamic overrides.

```python
class Config:
    __slots__ = ('name', 'version', '__dict__')
    
    def __init__(self, name, version, **kwargs):
        self.name = name
        self.version = version
        for key, value in kwargs.items():
            setattr(self, key, value)

cfg = Config('app', '1.0', debug=True)
print(cfg.name)  # 'app'
print(cfg.debug)  # True
```


### Exercise 4: Dataclass with Slots

Convert a regular dataclass to use `slots=True`.

```python
from dataclasses import dataclass

@dataclass(slots=True)
class Point:
    x: float
    y: float
    z: float

p = Point(1.0, 2.0, 3.0)
print(hasattr(p, '__dict__'))  # False
```


***

## Interview Questions

### Question 1: What is `__slots__` and when should you use it?

**Answer**: `__slots__` is a class attribute that explicitly declares instance attributes to save memory by preventing the automatic creation of `__dict__`. Use it when creating large numbers of instances (thousands+) in memory-constrained environments where you know all attributes upfront.

### Question 2: What happens if a child class doesn't define `__slots__` when parent has it?

**Answer**: Python automatically adds a `__dict__` to the child class, destroying the memory optimization. The child can have dynamic attributes but uses more memory per instance.

### Question 3: How do you enable weak reference support in a slotted class?

**Answer**: Add `'__weakref__'` to the `__slots__` tuple: `__slots__ = ('attr1', 'attr2', '__weakref__')`.

### Question 4: Why does multiple inheritance with two slotted parents fail?

**Answer**: Python can't create a consistent method resolution order when both parents claim `__slots__` without `__dict__`. At most one parent can have `__slots__` without `__dict__`.

### Question 5: Do properties work with `__slots__`? Do they consume slot memory?

**Answer**: Yes, properties work normally. They don't consume slot memory because properties are class-level attributes, not instance attributes.

### Question 6: How do you add dynamic attributes to a slotted class?

**Answer**: Add `'__dict__'` to `__slots__`: `__slots__ = ('fixed_attr', '__dict__')`. This restores `__dict__` while keeping fixed attributes in slots.

### Question 7: What's the difference between `@dataclass` and `@dataclass(slots=True)`?

**Answer**: Regular `@dataclass` creates instances with `__dict__`. `@dataclass(slots=True)` creates instances with `__slots__`, saving ~50% memory per instance.

### Question 8: When should you NOT use `__slots__`?

**Answer**: When you need dynamic attributes, create few instances, don't have memory constraints, or use mixins/complex inheritance that requires `__dict__`.

***

## Summary

`__slots__` is a powerful memory optimization tool for Python classes, but advanced usage requires careful handling:

- **Inheritance**: Every class in the chain must define `__slots__` to preserve memory efficiency
- **Multiple inheritance**: Only one parent can have `__slots__` without `__dict__`
- **Weak references**: Add `__weakref__` to `__slots__` for cache/observer patterns
- **Dynamic attributes**: Add `__dict__` to `__slots__` for hybrid classes
- **Properties/descriptors**: Safe to use - class-level, no memory cost
- **Dataclasses**: Use `@dataclass(slots=True)` for modern memory optimization
- **Real-world**: Essential for large collections, scientific computing, and data models

**Key trade-off**: Memory efficiency vs. flexibility. Use `__slots__` when you create many instances and know all attributes upfront. Avoid it when you need dynamic attribute addition or complex inheritance patterns .

