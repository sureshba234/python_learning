<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python MRO — Part 2: C3 Linearization and super()

## Table of Contents

1. [Why MRO Algorithms Exist](#why-mro-algorithms-exist)
2. [C3 Linearization](#c3-linearization)
3. [Computing MRO](#computing-mro)
4. [Diamond Inheritance](#diamond-inheritance)
5. [super()](#super)
6. [super() in Multiple Inheritance](#super-in-multiple-inheritance)
7. [Constructor Chains](#constructor-chains)
8. [Practical Case Studies](#practical-case-studies)
9. [Best Practices](#best-practices)
10. [Common Pitfalls](#common-pitfalls)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Why MRO Algorithms Exist

### Ambiguity Problems

When a class inherits from multiple parents, the same method name can appear in several places. Without a clear resolution rule, Python wouldn't know which method to call:

```python
class A:
    def method(self):
        return "A"

class B:
    def method(self):
        return "B"

class C(A, B):
    pass

c = C()
print(c.method())  # Which one? A or B?
```

Without MRO, this would be ambiguous. The algorithm provides a **deterministic** order.

### Consistency Requirements

MRO must satisfy:


| Requirement | Description |
| :-- | :-- |
| **Locality** | A class's own methods come before parent methods |
| **Monotonicity** | If class A comes before B in one class's MRO, A must come before B in all related MROs |
| **Determinism** | Same class hierarchy always produces same MRO |
| **Extension safety** | Adding new classes shouldnbreak existing MROs |

These requirements prevent subtle bugs in complex inheritance hierarchies.

***

## C3 Linearization

### History

C3 linearization was introduced by:

- **Baruch Alon** (2000) in the paper "A New Method for Resolving Ambiguity in Multiple Inheritance"
- Adopted by **Python 2.3** as the new MRO algorithm
- Replaced the previous "depth-first, left-to-right" algorithm


### Motivation

The old depth-first algorithm failed with **diamond inheritance**:

```python
class A:
    def method(self):
        return "A"

class B(A):
    pass

class C(A):
    pass

class D(B, C):
    pass
```

Depth-first would visit `A` twice (through B and C), causing method duplication and ambiguity. C3 solves this by ensuring each class appears **exactly once** in the MRO.

### Rules

C3 linearization follows these rules:

1. **Class precedes parents**: A class appears before all its base classes
2. **Left-to-right order**: For `class C(A, B)`, A appears before B in MRO
3. **Merge consistency**: The merge operation must find a class that doesn't appear in any "bad" positions
4. **Single occurrence**: Each class appears exactly once

### Monotonicity

Monotonicity ensures that if `A` comes before `B` in class `C`'s MRO, then `A` must also come before `B` in any class that inherits from `C`.

```python
class A: pass
class B: pass
class C(A, B): pass  # A before B in C's MRO

class D(C): pass  # A must still come before B in D's MRO
```

This prevents "order reversal" bugs when extending hierarchies.

***

## Computing MRO

### Step-by-Step Example

Let's compute MRO for this diamond:

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
```

**Step 1: Get MRO for each class**

- `MRO(A) = [A, object]`
- `MRO(B) = [B, A, object]`
- `MRO(C) = [C, A, object]`
- `MRO(D)` needs computation

**Step 2: Apply C3 to D(B, C)**

We need to merge:

- List 1: `[B, A, object]` (B's MRO)
- List 2: `[C, A, object]` (C's MRO)
- List 3: `[B, C]` (D's direct bases)

**Step 3: Merge process**

```
Merge([[B, A, object], [C, A, object], [B, C]])

Candidate: B (first in List 1)
Is B in any "tail" (rest of other lists)?
  - List 2 tail: [A, object] → B not present ✓
  - List 3 tail: [C] → B not present ✓
B is valid! Add B to result.

Result: [B]
Remaining: [[A, object], [C, A, object], [C]]

Candidate: A (first in List 1)
Is A in any tail?
  - List 2 tail: [A, object] → A IS present ✗
A is invalid! Skip.

Candidate: C (first in List 2)
Is C in any tail?
  - List 1 tail: [object] → C not present ✓
  - List 3 tail: [] → C not present ✓
C is valid! Add C to result.

Result: [B, C]
Remaining: [[A, object], [A, object], []]

Candidate: A (first in List 1)
Is A in any tail?
  - List 2 tail: [object] → A not present ✓
A is valid! Add A to result.

Result: [B, C, A]
Remaining: [[object], [object]]

Candidate: object
Valid! Add to result.

Final MRO(D) = [D, B, C, A, object]
```


### Manual Calculation Formula

For `class C(A, B)`:

```
MRO(C) = [C] + C3_merge(MRO(A), MRO(B), [A, B])
```

Where `C3_merge` repeatedly:

1. Takes the first element from the first list
2. Checks if it appears in any other list's tail
3. If not, adds it to result; otherwise, skips to next candidate
4. Fails if no valid candidate exists (ambiguous hierarchy)

***

## Diamond Inheritance

### Problem Analysis

Diamond inheritance occurs when a class inherits from two classes that both inherit from the same base:

```
    A
   / \
  B   C
   \ /
    D
```

**Without C3**, depth-first would produce:

- `MRO(D) = [D, B, A, C, A]` ← A appears twice!

This causes:

- Method `A.method()` called twice
- Confusion about which "A" state to use
- Unpredictable behavior


### Resolution through C3

C3 produces:

- `MRO(D) = [D, B, C, A, object]` ← Each class exactly once

The key insight: C ensures `A` is visited **after** both B and C, so `A`'s methods are called once in a consistent order.

```python
class A:
    def method(self):
        print("A")
        return "A"

class B(A):
    def method(self):
        print("B")
        return super().method()

class C(A):
    def method(self):
        print("C")
        return super().method()

class D(B, C):
    def method(self):
        print("D")
        return super().method()

d = D()
print(d.method())
# Output:
# D
# B
# C
# A
# A
```

With `super()`, the diamond is traversed correctly: D → B → C → A.

***

## super()

### What super() Does

`super()` is **not** "call the parent method." It's:

> "Call the **next method** in the MRO after the current class."

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B" + super().method()

b = B()
print(b.method())  # "BA"
```

Key behavior:

- `super()` looks up the MRO of the **instance's actual class**
- It finds the next class after the current one
- Calls that class's method


### Cooperative Inheritance

Cooperative inheritance means all classes in a hierarchy **agree** to use `super()` so methods chain together:

```python
class Base:
    def process(self):
        print("Base")
        return "base"

class Mixer(Base):
    def process(self):
        print("Mixer")
        return super().process() + "-mixer"

class Transformer(Mixer):
    def process(self):
        print("Transformer")
        return super().process() + "-transform"

t = Transformer()
print(t.process())
# Output:
# Transformer
# Mixer
# Base
# base-mixer-transform
```

Each class adds to the result instead of replacing the parent.

### Dynamic Dispatch

`super()` uses **dynamic dispatch**: it resolves based on the instance's actual type, not the class where `super()` is written.

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B" + super().method()

class C(B):
    pass

class D(C):
    def method(self):
        return "D" + super().method()

d = D()
print(d.method())  # "DBA"

# Even though super() in B says "call after B",
# when called from D's instance, it finds C's next (which is A)
```

Wait, let me correct: MRO(D) = [D, C, B, A, object]

So `super()` in B, when called from D instance, finds A (next after B in D's MRO).

```python
d = D()
print(d.method())  
# D calls super() → finds C (no method) → finds B
# B calls super() → finds A
# Output: "DBA"
```


***

## super() in Multiple Inheritance

### Correct Usage

Always use `super()` in multiple inheritance to enable cooperative chaining:

```python
class Base:
    def __init__(self):
        print("Base init")

class A(Base):
    def __init__(self):
        print("A init")
        super().__init__()

class B(Base):
    def __init__(self):
        print("B init")
        super().__init__()

class C(A, B):
    def __init__(self):
        print("C init")
        super().__init__()

c = C()
# Output:
# C init
# A init
# B init
# Base init
```

MRO(C) = [C, A, B, Base, object]

Each `__init__` calls `super()`, following the MRO chain.

### Common Errors

**Error 1: Using `ParentClass.__init__(self)`**

```python
class A(Base):
    def __init__(self):
        super().__init__()  # ✓ Correct

class B(Base):
    def __init__(self):
        Base.__init__(self)  # ✗ Wrong! Breaks chain
```

This calls `Base` directly, skipping intermediate classes.

**Error 2: Not using super() in all classes**

```python
class A(Base):
    def __init__(self):
        super().__init__()  # ✓

class B(Base):
    def __init__(self):
        print("B")  # ✗ No super() - chain breaks
```

**Error 3: Calling same parent twice**

```python
class Bad:
    def method(self):
        super().method()
        super().method()  # ✗ Calls twice!
```


***

## Constructor Chains

### __init__ Cooperation

In multiple inheritance, `__init__` must cooperate:

```python
class Base:
    def __init__(self):
        self.value = 0
        print("Base")

class A(Base):
    def __init__(self, a_val):
        self.a = a_val
        super().__init__()
        print("A")

class B(Base):
    def __init__(self, b_val):
        self.b = b_val
        super().__init__()
        print("B")

class C(A, B):
    def __init__(self, a_val, b_val):
        self.c = a_val + b_val
        super().__init__(a_val, b_val)  # Pass args to chain
        print("C")
```

**Problem**: How do args flow through the chain?

**Solution**: Use `*args, **kwargs`:

```python
class Base:
    def __init__(self, **kwargs):
        self.value = kwargs.get('value', 0)
        print("Base")

class A(Base):
    def __init__(self, a_val, **kwargs):
        self.a = a_val
        super().__init__(**kwargs)
        print("A")

class B(Base):
    def __init__(self, b_val, **kwargs):
        self.b = b_val
        super().__init__(**kwargs)
        print("B")

class C(A, B):
    def __init__(self, a_val, b_val, value=10):
        super().__init__(a_val=a_val, b_val=b_val, value=value)
        print("C")
```


### Method Chaining

```python
class Logger:
    def process(self, data):
        print(f"Logging: {data}")
        return super().process(data)

class Validator:
    def process(self, data):
        if not data:
            raise ValueError("Empty")
        return super().process(data)

class Transformer:
    def process(self, data):
        return data.upper()

class Pipeline(Logger, Validator, Transformer):
    def process(self, data):
        print("Pipeline start")
        return super().process(data)

p = Pipeline()
print(p.process("hello"))
# Output:
# Pipeline start
# Logging: hello
# hello.upper() = "HELLO"
```

MRO(Pipeline) = [Pipeline, Logger, Validator, Transformer, object]

***

## Practical Case Studies

### Case Study 1: Plugin System

```python
class PluginBase:
    def execute(self, data):
        return data

class LoggingPlugin(PluginBase):
    def execute(self, data):
        print(f"Logging: {data}")
        return super().execute(data)

class ValidationPlugin(PluginBase):
    def execute(self, data):
        if not isinstance(data, str):
            raise TypeError("String required")
        return super().execute(data)

class TransformationPlugin(PluginBase):
    def execute(self, data):
        return data.strip().upper()

class MyPlugin(LoggingPlugin, ValidationPlugin, TransformationPlugin):
    def execute(self, data):
        print("MyPlugin executing")
        return super().execute(data)

plugin = MyPlugin()
print(plugin.execute("  hello  "))
# MyPlugin executing
# Logging: hello
#  hello  .strip().upper() = "HELLO"
```

MRO = [MyPlugin, LoggingPlugin, ValidationPlugin, TransformationPlugin, PluginBase, object]

### Case Study 2: Mixin Classes

```python
class TimestampMixin:
    def __init__(self, *args, **kwargs):
        self.timestamp = time.time()
        super().__init__(*args, **kwargs)

class JSONSerializableMixin:
    def to_json(self):
        import json
        return json.dumps(self.__dict__)

class DatabaseModel(TimestampMixin, JSONSerializableMixin):
    def __init__(self, id):
        self.id = id
        super().__init__()
    
    def save(self):
        print(f"Saving {self.id} at {self.timestamp}")

model = DatabaseModel(123)
print(model.to_json())
# {"id": 123, "timestamp": 1699999999.0}
```

Mixins should always use `super()` for cooperative inheritance.

### Case Study 3: Abstract Base Classes

```python
from abc import ABC, abstractmethod

class Component(ABC):
    @abstractmethod
    def render(self):
        pass

class Styling(Component):
    def render(self):
        print("Applying styles")
        return super().render()

class Stripping(Component):
    def render(self):
        print("Stripping whitespace")
        return super().render()

class TextComponent(Styling, Stripping, Component):
    def render(self):
        print("Rendering text")
        return super().render()

tc = TextComponent()
tc.render()
# Rendering text
# Applying styles
# Stripping whitespace
```


***

## Best Practices

| Practice | Reason |
| :-- | :-- |
| **Always use `super()`** | Enables cooperative inheritance |
| **Use `*args, **kwargs` in `__init__`** | Allows args to flow through chain |
| **Keep inheritance hierarchies shallow** | Deep hierarchies are hard to debug |
| **Document MRO expectations** | Use `ClassName.__mro__` in docstrings |
| **Prefer mixins over deep inheritance** | Mixins are simpler and more predictable |
| **Avoid calling parent directly** | `Parent.method(self)` breaks the chain |
| **Test MRO with `__mro__`** | Verify expected order: `print(Class.__mro__)` |

```python
# Check MRO at runtime
class MyClass(Base1, Base2):
    pass

print(MyClass.__mro__)
# (MyClass, Base1, Base2, Base, object)
```


***

## Common Pitfalls

### Pitfall 1: Ignoring MRO

```python
class A:
    def method(self):
        return "A"

class B:
    def method(self):
        return "B"

class C(A, B):
    pass

c = C()
print(c.method())  # "A" - but why? Check __mro__!
```

Always check `Class.__mro__` to understand resolution order.

### Pitfall 2: Non-Cooperative Parents

```python
class OldStyle:
    def method(self):
        return "old"  # No super() - breaks chain

class NewStyle(OldStyle):
    def method(self):
        return "new" + super().method()  # Won't call OldStyle!

n = NewStyle()
print(n.method())  # "new" - OldStyle.method() skipped
```

All classes in a hierarchy must use `super()`.

### Pitfall 3: Ambiguous Hierarchies

```python
class A: pass
class B(A): pass
class C(A): pass

# This works:
class D(B, C): pass  # MRO: [D, B, C, A, object]

# This is ambiguous (Python raises error):
# class E(C, B): pass  # Can't satisfy both orderings
```

Python will raise `TypeError` if C3 fails.

### Pitfall 4: super() Without Arguments in Old Python

```python
# Python 2 syntax (deprecated):
super(CurrentClass, self).method()

# Python 3 syntax (correct):
super().method()
```

Always use zero-argument `super()` in Python 3.

### Pitfall 5: Overriding Without super()

```python
class Base:
    def process(self, data):
        return data.lower()

class Derived(Base):
    def process(self, data):
        return data.upper()  # ✗ Doesn't call Base.process()

d = Derived()
print(d.process("Hello"))  # "HELLO" - Base logic lost
```

Use `super()` unless you explicitly want to replace parent behavior.

***

## Exercises

### Exercise 1: Compute MRO Manually

Given:

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B): pass
class E(C): pass
class F(D, E): pass
```

Compute `MRO(F)` step-by-step.

**Answer:**

```
MRO(A) = [A, object]
MRO(B) = [B, A, object]
MRO(C) = [C, A, object]
MRO(D) = [D, B, A, object]
MRO(E) = [E, C, A, object]

Merge for F(D, E):
[[D, B, A, object], [E, C, A, object], [D, E]]

Result: [F, D, E, B, C, A, object]
```


### Exercise 2: Fix the Broken Chain

```python
class Base:
    def __init__(self):
        self.value = 0

class A(Base):
    def __init__(self):
        self.a = 1

class B(Base):
    def __init__(self):
        self.b = 2

class C(A, B):
    def __init__(self):
        self.c = 3

c = C()
print(c.value)  # Error! value not set
```

**Fix:**

```python
class Base:
    def __init__(self, **kwargs):
        self.value = kwargs.get('value', 0)

class A(Base):
    def __init__(self, **kwargs):
        self.a = 1
        super().__init__(**kwargs)

class B(Base):
    def __init__(self, **kwargs):
        self.b = 2
        super().__init__(**kwargs)

class C(A, B):
    def __init__(self):
        self.c = 3
        super().__init__()

c = C()
print(c.value)  # 0
```


### Exercise 3: Diamond with super()

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B" + super().method()

class C(A):
    def method(self):
        return "C" + super().method()

class D(B, C):
    def method(self):
        return "D" + super().method()

d = D()
print(d.method())
```

**Answer:** `"DBCA"`

### Exercise 4: Predict Output

```python
class X:
    def process(self):
        print("X")

class Y(X):
    def process(self):
        print("Y")
        super().process()

class Z(X):
    def process(self):
        print("Z")

class W(Y, Z):
    def process(self):
        print("W")
        super().process()

w = W()
w.process()
```

**Answer:**

```
W
Y
Z
X
```

MRO(W) = [W, Y, Z, X, object]

***

## Interview Questions

### Question 1: What is MRO and why does Python need it?

**Answer:** MRO (Method Resolution Order) is the order Python uses to search for methods in inheritance hierarchies. Python needs it to resolve ambiguity when multiple classes define the same method name, especially in multiple inheritance. C3 linearization ensures deterministic, monotonic, and non-duplicating method resolution.

### Question 2: Explain C3 linearization with an example.

**Answer:** C3 linearization merges MROs of base classes while preserving order constraints. For `class D(B, C)` where both B and C inherit from A:

```
MRO(D) = [D] + C3_merge(MRO(B), MRO(C), [B, C])
       = [D, B, C, A, object]
```

The merge ensures A appears once, after both B and C.

### Question 3: What does `super()` actually do?

**Answer:** `super()` doesn't call the parent class. It calls the **next method** in the instance's MRO after the current class. This enables cooperative inheritance where all classes in a hierarchy chain together.

### Question 4: What happens if C3 linearization fails?

**Answer:** Python raises `TypeError: cannot create weak reference to 'X' object` or `TypeError: inconsistent hierarchy`. This means the class hierarchy is ambiguous and cannot produce a valid MRO.

### Question 5: How do you check a class's MRO?

**Answer:** Use `Class.__mro__` or `Class.mro()`:

```python
class MyClass(Base1, Base2):
    pass

print(MyClass.__mro__)
print(MyClass.mro())
```


### Question 6: What is cooperative inheritance?

**Answer:** Cooperative inheritance is when all classes in a hierarchy use `super()` to chain method calls, allowing each class to contribute to the behavior instead of replacing parent behavior.

### Question 7: Write a mixin class that uses super() correctly.

```python
class LoggingMixin:
    def method(self, *args, **kwargs):
        print(f"Calling method with {args}, {kwargs}")
        return super().method(*args, **kwargs)
```


### Question 8: Why is `ParentClass.method(self)` bad in multiple inheritance?

**Answer:** It bypasses the MRO chain, calling the parent directly instead of the next class in order. This breaks cooperative inheritance and can cause methods to be skipped or called multiple times.

### Question 9: What is monotonicity in MRO?

**Answer:** Monotonicity means if class A comes before B in one class's MRO, A must also come before B in all classes that inherit from it. This prevents order-reversal bugs when extending hierarchies.

### Question 10: Debug this code:

```python
class A:
    def method(self):
        return "A"

class B(A):
    def method(self):
        return "B"

class C(A):
    def method(self):
        return "C" + super().method()

class D(B, C):
    pass

d = D()
print(d.method())  # What's output?
```

**Answer:** `"BCA"` - MRO(D) = [D, B, C, A, object], so B.method() is called (no super), then C.method() calls super() which finds A.

***

## Summary

**Python MRO Part 2 Key Takeaways:**


| Concept | Summary |
| :-- | :-- |
| **C3 Linearization** | Algorithm that produces deterministic, monotonic MRO with single class occurrence |
| **Merge Process** | Repeatedly selects valid candidates from base class MROs while respecting order constraints |
| **Diamond Inheritance** | C3 solves the "A visited twice" problem by ordering: D → B → C → A |
| **super()** | Calls next method in MRO (not parent), enabling cooperative inheritance |
| **Cooperative Inheritance** | All classes use `super()` to chain methods instead of replacing parents |
| **Best Practice** | Always use `super()`, use `*args/**kwargs`, check `__mro__` for debugging |

**Critical Formula:**

```
MRO(C) = [C] + C3_merge(MRO(A₁), MRO(A₂), ..., [A₁, A₂, ...])
```

**Remember:** `super()` is dynamic—it resolves based on the instance's actual class MRO, not the class where it's written. This enables powerful patterns like mixins, plugins, and pipelines.

Master C3 and `super()` to write robust multiple inheritance code!

