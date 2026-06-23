<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python MRO — Part 1: Fundamentals

## Table of Contents

1. [Introduction](#introduction)
    - [What is MRO?](#what-is-mro)
    - [Why MRO Exists](#why-mro-exists)
    - [The Diamond Problem](#the-diamond-problem)
    - [Multiple Inheritance Challenges](#multiple-inheritance-challenges)
2. [Inheritance Review](#inheritance-review)
    - [Single Inheritance](#single-inheritance)
    - [Multiple Inheritance](#multiple-inheritance)
    - [Hierarchical Inheritance](#hierarchical-inheritance)
3. [Method Lookup](#method-lookup)
    - [Attribute Lookup](#attribute-lookup)
    - [Method Lookup](#method-lookup)
    - [Class Lookup](#class-lookup)
4. [Understanding MRO](#understanding-mro)
    - [Definition](#definition)
    - [Goals](#goals)
    - [Deterministic Lookup](#deterministic-lookup)
5. [MRO in Single Inheritance](#mro-in-single-inheritance)
    - [Lookup Process](#lookup-process)
    - [Examples](#examples)
6. [MRO in Multiple Inheritance](#mro-in-multiple-inheritance)
    - [Lookup Process](#lookup-process)
    - [Examples](#examples)
7. [Viewing MRO](#viewing-mro)
    - [`__mro__`](#__mro__)
    - [`mro()`](#mro)
8. [Practical Examples](#practical-examples)
9. [Common Mistakes](#common-mistakes)
10. [Best Practices](#best-practices)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Introduction

### What is MRO?

**Method Resolution Order (MRO)** is the order in which Python searches for methods in a class hierarchy when dealing with inheritance. When you call a method on an object, Python needs to determine which class's implementation to use — especially critical when multiple inheritance creates multiple possible paths to the same method.

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B"

obj = B()
print(obj.method())  # Output: "B" — Python finds B's method first
```

The MRO defines this search path explicitly .

### Why MRO Exists

MRO exists to solve a fundamental problem: **when multiple classes define the same method, which one should Python use?**

Without a deterministic order:

- Method calls would be unpredictable
- Code behavior would vary between runs
- Multiple inheritance would be unusable

Python's MRO ensures:

1. **Predictability** — Same code always produces same results
2. **Determinism** — Clear, documented lookup order
3. **Safety** — Prevents ambiguous method resolution

### The Diamond Problem

The **Diamond Problem** is the classic multiple inheritance challenge that MRO solves:

```
        A
       / \
      B   C
       \ /
        D
```

When class `D` inherits from both `B` and `C`, and both `B` and `C` inherit from `A`, what happens if all three classes (`A`, `B`, `C`) define the same method?

```python
class A:
    def method(self):
        return "A's method"

class B(A):
    def method(self):
        return "B's method"

class C(A):
    def method(self):
        return "C's method"

class D(B, C):
    pass

obj = D()
print(obj.method())  # Which method? A, B, or C?
```

**Without MRO**, this would be ambiguous. **With Python's MRO**, the answer is deterministic: `"B's method"` .

### Multiple Inheritance Challenges

Multiple inheritance introduces several challenges that MRO addresses:


| Challenge | Description | MRO Solution |
| :-- | :-- | :-- |
| **Ambiguity** | Multiple paths to same method | Deterministic order |
| **Duplicate classes** | Same class appears multiple times in hierarchy | Visit each class once |
| **Override conflicts** | Which parent's override wins? | Left-to-right priority |
| **Direction** | Top-down vs bottom-up search | Depth-first, left-to-right then C3 |

Python 2 used a simpler **depth-first, left-to-right** MRO that could still cause problems. Python 3 uses the **C3 linearization algorithm** which guarantees a consistent, sensible order .

***

## Inheritance Review

### Single Inheritance

The simplest form: one class inherits from one parent.

```python
class Parent:
    def greet(self):
        return "Hello from Parent"

class Child(Parent):
    def greet(self):
        return "Hello from Child"

obj = Child()
print(obj.greet())  # "Hello from Child"
```

**MRO**: Simple — just `Child → Parent`

### Multiple Inheritance

A class inherits from **multiple** parent classes.

```python
class Mother:
    def trait(self):
        return "Mother's trait"

class Father:
    def trait(self):
        return "Father's trait"

class Child(Mother, Father):
    pass

obj = Child()
print(obj.trait())  # "Mother's trait" — Mother is first
```

**MRO**: Complex — `Child → Mother → Father → base classes`

### Hierarchical Inheritance

Multiple classes inherit from a single parent.

```python
class Animal:
    def speak(self):
        return "Animal sound"

class Dog(Animal):
    def speak(self):
        return "Bark"

class Cat(Animal):
    def speak(self):
        return "Meow"
```

Each child has its own simple MRO: `Dog → Animal` and `Cat → Animal`

***

## Method Lookup

### Attribute Lookup

Python looks for **attributes** (variables) in a specific order:

1. Object's `__dict__` (instance attributes)
2. Class's `__dict__`
3. Parent classes' `__dict__` (following MRO)
4. `__getattr__()` if defined
```python
class A:
    attr = "class attr"

obj = A()
obj.attr = "instance attr"

print(obj.attr)  # "instance attr" — instance wins
```


### Method Lookup

**Methods** are attributes that are functions. Lookup follows the same path but with special handling for:

- **Bound methods**: `obj.method()` binds `obj` as first argument (`self`)
- **Unbound methods**: `Class.method(obj)` requires explicit instance
- **Static methods**: No `self` binding
- **Class methods**: Class passed as first argument (`cls`)

```python
class A:
    def method(self):
        return f"Called with {self}"

obj = A()
print(obj.method())  # Bound method — self is obj
```


### Class Lookup

When accessing attributes through a **class** (not instance):

```python
class A:
    attr = "class attr"
    
    def method(self):
        return "method"

print(A.attr)        # "class attr" — direct class access
print(A.method)      # Unbound method object
```

Class lookup skips instance `__dict__` entirely.

***

## Understanding MRO

### Definition

**MRO is the ordered list of classes Python searches when looking for a method or attribute.**

For a class `C`, the MRO is a list: `[C, parent1, parent2, ..., base_class]`

```python
class A:
    pass

class B(A):
    pass

class C(B):
    pass

print(C.__mro__)  # (<class 'C'>, <class 'B'>, <class 'A'>, <class 'object'>)
```


### Goals

Python's MRO achieves three critical goals:

1. **Local Priority Ordering** — A class is searched before its parents
2. **Monotonicity** — If class A comes before B in one MRO, it stays that way in combined MRO
3. **No Repetition** — Each class appears exactly once

### Deterministic Lookup

MRO is **deterministic**: the same class hierarchy always produces the same order.

```python
class A: pass
class B: pass
class C(A, B): pass
class D(B, A): pass

print(C.__mro__)  # C → A → B → object
print(D.__mro__)  # D → B → A → object
```

Notice: swapping `A, B` to `B, A` reverses their order in MRO .

***

## MRO in Single Inheritance

### Lookup Process

Single inheritance MRO is straightforward:

```
obj.method() → 
  1. Check obj's __dict__
  2. Check class.__dict__
  3. Check parent.__dict__
  4. Continue up chain until found or raise AttributeError
```

ASCII diagram:

```
obj.method()
    ↓
[instance __dict__] — not found?
    ↓
[Class __dict__] — not found?
    ↓
[Parent __dict__] — not found?
    ↓
[Grandparent __dict__] — ...
```


### Examples

**Example 1: Basic single inheritance**

```python
class Parent:
    def method(self):
        return "Parent"

class Child(Parent):
    pass

obj = Child()
print(obj.method())  # "Parent" — found in Parent
```

**Example 2: Override in child**

```python
class Parent:
    def method(self):
        return "Parent"

class Child(Parent):
    def method(self):
        return "Child"

obj = Child()
print(obj.method())  # "Child" — Child's override wins
```

**Example 3: Three-level inheritance**

```python
class A:
    def method(self):
        return "A"

class B(A):
    pass

class C(B):
    def method(self):
        return "C"

obj = C()
print(obj.method())  # "C"

print(C.__mro__)  # (C, B, A, object)
```


***

## MRO in Multiple Inheritance

### Lookup Process

Multiple inheritance uses **C3 linearization** — more complex than single inheritance.

The lookup process:

1. Start with the class itself
2. Visit parents in **left-to-right** order
3. For each parent, recursively visit its parents
4. Ensure no class is visited twice
5. Result: linear list of classes

ASCII diagram for `class D(B, C)`:

```
D.__mro__ = [D] + merge(
    B.__mro__ without D,
    C.__mro__ without D,
    [B, C]
)

Borrowing from diamond:
        A
       / \
      B   C
       \ /
        D

D.__mro__ = [D, B, C, A, object]
```

Notice: `A` appears only once despite being inherited twice .

### Examples

**Example 1: Simple multiple inheritance**

```python
class A:
    def method(self):
        return "A"

class B:
    def method(self):
        return "B"

class C(A, B):
    pass

obj = C()
print(obj.method())  # "A" — A is first parent

print(C.__mro__)  # (C, A, B, object)
```

**Example 2: The diamond problem**

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B"

class C(A):
    def method(self):
        return "C"

class D(B, C):
    pass

obj = D()
print(obj.method())  # "B" — B is before C in MRO

print(D.__mro__)  # (D, B, C, A, object)
```

Key observation: `A` appears once, not twice!

**Example 3: Three parents**

```python
class A:
    def method(self):
        return "A"

class B:
    def method(self):
        return "B"

class C:
    def method(self):
        return "C"

class D(A, B, C):
    pass

obj = D()
print(obj.method())  # "A" — leftmost parent wins

print(D.__mro__)  # (D, A, B, C, object)
```

**Example 4: Complex hierarchy**

```python
class A:
    pass

class B(A):
    pass

class C(A):
    pass

class D(B):
    pass

class E(C):
    pass

class F(D, E):
    pass

print(F.__mro__)
# (F, D, B, E, C, A, object)
```

Notice: `B` comes before `E` because `D` (left parent) is before `E` (right parent).

***

## Viewing MRO

### `__mro__`

The `__mro__` attribute is a **tuple** containing the MRO:

```python
class A:
    pass

class B(A):
    pass

print(B.__mro__)
# (<class 'B'>, <class 'A'>, <class 'object'>)

# Access specific class in MRO
print(B.__mro__[1])  # <class 'A'>
print(B.__mro__[0] is B)  # True
```

`__mro__` is:

- Read-only (you can't modify it)
- Automatically computed by Python
- Available on all classes (not instances)


### `mro()`

The `mro()` method returns the MRO as a **list**:

```python
class A:
    pass

class B(A):
    pass

print(B.mro())
# [<class 'B'>, <class 'A'>, <class 'object'>]

print(type(B.mro()))  # <class 'list'>
print(type(B.__mro__))  # <class 'tuple'>
```

Key differences:


| Attribute | `__mro__` | `mro()` |
| :-- | :-- | :-- |
| Type | `tuple` | `list` |
| Read-only | Yes | No (but shouldn't modify) |
| Access | `Class.__mro__` | `Class.mro()` |
| Use case | Inspection | Programmatic use |

**Practical usage:**

```python
def print_mro(cls):
    """Print class MRO nicely formatted"""
    print(f"MRO for {cls.__name__}:")
    for i, c in enumerate(cls.__mro__):
        print(f"  {i}: {c.__name__}")

class A: pass
class B(A): pass
class C(B): pass

print_mro(C)
# MRO for C:
#   0: C
#   1: B
#   2: A
#   3: object
```


***

## Practical Examples

### Example 1: Debugging method resolution

```python
class Logger:
    def log(self, message):
        return f"Logger: {message}"

class Database:
    def log(self, message):
        return f"Database: {message}"
    
    def query(self):
        return "Query result"

class App(Logger, Database):
    def run(self):
        self.log("Starting")  # Which log?
        return self.query()

app = App()
print(app.log("Test"))  # "Logger: Test" — Logger is first
print(app.run())        # Uses Logger.log, then Database.query

print(App.__mro__)  # (App, Logger, Database, object)
```


### Example 2: Using `super()` with multiple inheritance

```python
class A:
    def method(self):
        print("A")
        super().method()

class B:
    def method(self):
        print("B")

class C(A, B):
    def method(self):
        print("C")
        super().method()

obj = C()
obj.method()
# Output:
# C
# A
# B

print(C.__mro__)  # (C, A, B, object)
```

`super()` follows MRO — it calls the **next class** in the MRO, not the parent!

### Example 3: Mixin classes

```python
class TimestampMixin:
    def with_timestamp(self):
        return f"[{self.get_time()}] {self.get_value()}"

class ValueMixin:
    def get_value(self):
        return "value"

class TimeMixin:
    def get_time(self):
        return "12:00"

class Combined(TimestampMixin, ValueMixin, TimeMixin):
    pass

obj = Combined()
print(obj.with_timestamp())  # "[12:00] value"

print(Combined.__mro__)
# (Combined, TimestampMixin, ValueMixin, TimeMixin, object)
```

Mixins work well with multiple inheritance when each provides distinct functionality.

### Example 4: Explicit method resolution

```python
class A:
    def method(self):
        return "A"

class B:
    def method(self):
        return "B"

class C(A, B):
    def method(self):
        return "C"
    
    def call_a(self):
        return A.method(self)  # Explicitly call A's method
    
    def call_b(self):
        return B.method(self)  # Explicitly call B's method

obj = C()
print(obj.method())    # "C" — C's override
print(obj.call_a())    # "A" — explicit
print(obj.call_b())    # "B" — explicit
```

When MRO doesn't give you the method you want, call it explicitly.

***

## Common Mistakes

### Mistake 1: Assuming parent order doesn't matter

```python
# WRONG: "Both orders should work the same"
class A:
    def method(self):
        return "A"

class B:
    def method(self):
        return "B"

class C1(A, B):  # A first
    pass

class C2(B, A):  # B first
    pass

print(C1().method())  # "A"
print(C2().method())  # "B" — DIFFERENT!
```

**Fix**: Always consider parent order when using multiple inheritance.

### Mistake 2: Confusing `super()` with "parent"

```python
# WRONG: "super() calls the parent class"
class A:
    def method(self):
        print("A")

class B(A):
    def method(self):
        print("B")
        super().method()  # Calls A — correct here

class C(B):
    def method(self):
        print("C")
        super().method()  # Calls B, NOT A

obj = C()
obj.method()
# C
# B
# NOT A!
```

**Fix**: `super()` calls the **next class in MRO**, not necessarily the direct parent.

### Mistake 3: Not checking MRO before debugging

```python
# WRONG: "Why is this method being called?"
class A:
    def process(self):
        return "A"

class B(A):
    pass

class C(A):
    def process(self):
        return "C"

class D(B, C):
    pass

obj = D()
print(obj.process())  # "C" — but why?

# BETTER: Check MRO first
print(D.__mro__)  # (D, B, C, A, object)
# C comes before A, so C.process() wins
```

**Fix**: Always print `__mro__` when debugging multiple inheritance.

### Mistake 4: Modifying `__mro__`

```python
# WRONG: Trying to change MRO
class A: pass
class B(A): pass

B.__mro__ = (B, A)  # ERROR! AttributeError: can't set attribute
```

**Fix**: `__mro__` is read-only. Python computes it automatically.

### Mistake 5: Ignoring `object` in MRO

```python
# WRONG: "Why does object appear?"
class A: pass

print(A.__mro__)  # (A, object)

# object is the ultimate base class in Python 3
# Every class implicitly inherits from object
```

**Fix**: Remember `object` is always at the end of MRO.

***

## Best Practices

### Practice 1: Use multiple inheritance sparingly

Multiple inheritance is powerful but complex. Prefer:

- Single inheritance with composition
- Mixins for adding isolated functionality
- Abstract base classes for interfaces

```python
# BETTER: Composition over multiple inheritance
class Database:
    def query(self):
        return "data"

class Logger:
    def log(self, msg):
        print(msg)

class App:
    def __init__(self):
        self.db = Database()
        self.logger = Logger()
    
    def run(self):
        self.logger.log("Running")
        return self.db.query()
```


### Practice 2: Use mixins for orthogonal features

Mixins are classes that add one specific capability:

```python
# GOOD: Clear mixin pattern
class JSONSerializable:
    def to_json(self):
        import json
        return json.dumps(self.__dict__)

class Logging:
    def log_action(self, action):
        print(f"Log: {action}")

class User(JSONSerializable, Logging):
    def __init__(self, name):
        self.name = name
    
    def login(self):
        self.log_action("login")
        return self.to_json()
```


### Practice 3: Document MRO when using complex inheritance

```python
class ComplexBase:
    """
    MRO: ComplexBase → MixinA → MixinB → Base → object
    
    Method resolution order is critical for this class.
    See __mro__ for complete order.
    """
    pass
```


### Practice 4: Use `super()` correctly

```python
# GOOD: super() in cooperative multiple inheritance
class A:
    def method(self):
        print("A")
        super().method()

class B:
    def method(self):
        print("B")

class C(A, B):
    def method(self):
        print("C")
        super().method()  # Follows MRO: C → A → B

# All classes must use super() for it to work correctly
```


### Practice 5: Check MRO during development

```python
def debug_mro(cls):
    """Helper to inspect MRO"""
    print(f"\n{cls.__name__} MRO:")
    for i, c in enumerate(cls.__mro__):
        marker = "← self" if i == 0 else ""
        print(f"  {i}: {c.__name__}{marker}")

# Use when building complex hierarchies
debug_mro(YourComplexClass)
```


***

## Exercises

### Exercise 1: Basic MRO

What is the MRO for this class?

```python
class A:
    pass

class B(A):
    pass

class C(B):
    pass

# Write down C.__mro__ before checking
```

**Answer**: `(C, B, A, object)`

### Exercise 2: Multiple inheritance order

```python
class X:
    def method(self):
        return "X"

class Y:
    def method(self):
        return "Y"

class Z(X, Y):
    pass

obj = Z()
print(obj.method())  # What outputs?

# What is Z.__mro__?
```

**Answer**: `"X"` and `(Z, X, Y, object)`

### Exercise 3: Diamond problem

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B"

class C(A):
    def method(self):
        return "C"

class D(B, C):
    pass

obj = D()
print(obj.method())  # What outputs?
print(D.__mro__)     # What is the MRO?
```

**Answer**: `"B"` and `(D, B, C, A, object)`

### Exercise 4: super() chain

```python
class A:
    def method(self):
        print("A")
        super().method()

class B:
    def method(self):
        print("B")

class C(A, B):
    def method(self):
        print("C")
        super().method()

obj = C()
obj.method()  # What outputs?
```

**Answer**:

```
C
A
B
```


### Exercise 5: Create your own hierarchy

Create a class hierarchy with:

- At least 4 classes
- At least one multiple inheritance
- Print the MRO
- Call a method and explain which class's implementation is used

***

## Interview Questions

### Question 1: Explain MRO

**Q**: What is Method Resolution Order in Python, and why is it important?

**A**: MRO is the order Python uses to search for methods in a class hierarchy. It's crucial for:

- Determining which method implementation is called
- Resolving ambiguity in multiple inheritance
- Ensuring predictable, deterministic behavior

Python 3 uses C3 linearization for MRO, which guarantees each class appears once and maintains parent priority.

### Question 2: Diamond problem

**Q**: What is the diamond problem, and how does Python solve it?

**A**: The diamond problem occurs when a class inherits from two classes that both inherit from the same base class:

```
    A
   / \
  B   C
   \ /
    D
```

Without MRO, calling `D.method()` would be ambiguous if A, B, and C all define `method()`.

Python solves it with C3 linearization, producing MRO: `[D, B, C, A, object]`. Class A appears only once, and B's method is called (leftmost parent wins).

### Question 3: super() behavior

**Q**: What does `super()` do, and how does it relate to MRO?

**A**: `super()` returns a proxy object that calls the **next class in MRO**, not the parent class. It follows the MRO list to find the next implementation.

```python
class A:
    def method(self):
        print("A")
        super().method()

class B:
    def method(self):
        print("B")

class C(A, B):
    def method(self):
        print("C")
        super().method()

# C.__mro__ = [C, A, B, object]
# super() in C calls A.method()
# super() in A calls B.method()
```


### Question 4: Multiple inheritance order

**Q**: How does parent class order affect MRO?

**A**: Parent order is critical — leftmost parents are searched first.

```python
class A: pass
class B: pass

class C1(A, B): pass  # MRO: C1, A, B, object
class C2(B, A): pass  # MRO: C2, B, A, object
```

Swapping `A, B` reverses their position in MRO, changing which method is called.

### Question 5: Viewing MRO

**Q**: How do you inspect a class's MRO?

**A**: Two ways:

1. `Class.__mro__` — returns a tuple
2. `Class.mro()` — returns a list
```python
class A: pass
class B(A): pass

print(B.__mro__)  # (B, A, object)
print(B.mro())    # [B, A, object]
```


### Question 6: C3 linearization

**Q**: What algorithm does Python 3 use for MRO?

**A**: Python 3 uses **C3 linearization**, which:

- Happy path: merges parent MROs while preserving order
- Guarantees: each class appears once
- Maintains: local priority (class before parents)
- Ensures: monotonicity (order consistency)

Python 2 used simpler depth-first, left-to-right which could duplicate classes.

### Question 7: Practical MRO

**Q**: Given this hierarchy, what method is called?

```python
class A:
    def process(self):
        return "A"

class B(A):
    def process(self):
        return "B"

class C(A):
    def process(self):
        return "C"

class D(B, C):
    pass

d = D()
print(d.process())
```

**A**: `"B"` — MRO is `[D, B, C, A, object]`, so B's `process()` is found first.

***

## Summary

**Method Resolution Order (MRO)** is Python's deterministic algorithm for finding methods in inheritance hierarchies. Key takeaways:


| Concept | Summary |
| :-- | :-- |
| **What** | Ordered list of classes Python searches for methods |
| **Why** | Solves ambiguity in multiple inheritance |
| **Algorithm** | C3 linearization (Python 3) |
| **Order** | Class → left parents → right parents → base classes |
| **View** | `Class.__mro__` (tuple) or `Class.mro()` (list) |
| **super()** | Calls next class in MRO, not parent |

**Critical rules**:

1. Leftmost parent has priority
2. Each class appears exactly once in MRO
3. A class is searched before its parents
4. `super()` follows MRO, not parent relationship

**When to use multiple inheritance**: Sparingly — prefer mixins for orthogonal features, composition for complex behavior.

**Debugging tip**: Always print `__mro__` when inheritance behavior is unexpected.

MRO is fundamental to understanding Python's inheritance — master it before tackling advanced patterns like mixins, ABCs, or cooperative multiple inheritance.

***

*Part 1 covers fundamentals. Part 2 will explore C3 linearization algorithm, advanced patterns, and real-world cases.*

