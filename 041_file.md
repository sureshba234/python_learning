<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Metaclasses — Part 2: Custom Metaclasses

## Table of Contents

1. [Creating a Metaclass](#creating-a-metaclass)
2. [\_\_new\_\_()](#__new)
3. [\_\_init\_\_()](#__init)
4. [\_\_call\_\_()](#__call)
5. [Metaclass Hooks](#metaclass-hooks)
6. [Validation Metaclasses](#validation-metaclasses)
7. [Singleton Metaclass](#singleton-metaclass)
8. [Registry Pattern](#registry-pattern)
9. [Plugin Architectures](#plugin-architectures)
10. [Common Pitfalls](#common-pitfalls)
11. [Best Practices](#best-practices)
12. [Exercises](#exercises)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)

## Creating a Metaclass

A custom metaclass is created by subclassing `type`, because `type` is the built-in metaclass responsible for creating classes. A class then opts into that metaclass with `metaclass=...` in the class definition. This gives you a hook into class creation before any instances exist.[^1_1][^1_2]

### Basic structure

```python
class MyMeta(type):
    pass

class MyClass(metaclass=MyMeta):
    pass
```

In this example, `MyClass` is created by `MyMeta`, while `MyMeta` itself is a class created by `type`. That means metaclasses sit one level above ordinary classes in the object model.[^1_2]

### A minimal custom metaclass

```python
class DebugMeta(type):
    def __new__(mcls, name, bases, namespace):
        namespace["kind"] = f"class:{name}"
        return super().__new__(mcls, name, bases, namespace)

class Product(metaclass=DebugMeta):
    pass

print(Product.kind)  # class:Product
```

This metaclass injects a new class attribute during class creation. The attribute becomes available on the class immediately after definition.[^1_3][^1_2]

## \_\_new\_\_()

`__new__()` is the class-creation step. In a metaclass, it receives the metaclass itself, the class name, base classes, and the namespace dictionary, and it must return the newly created class object. It runs before `__init__()`.[^1_2][^1_3]

### Purpose

Use `__new__()` when you want to transform or validate the class body before the class object exists. Common tasks include renaming attributes, adding methods, rejecting invalid definitions, or rewriting the namespace. It is the best place to control what kind of class gets created.[^1_4][^1_3]

### Lifecycle

The usual flow is:

1. Python collects the class body into a namespace.
2. `metaclass.__new__()` builds the class object.
3. `metaclass.__init__()` initializes the created class.
4. The resulting class is bound to the class name.[^1_2]

### Example: inject a method

```python
class AutoReprMeta(type):
    def __new__(mcls, name, bases, namespace):
        def describe(self):
            return f"{name}(id={id(self)})"
        namespace["describe"] = describe
        return super().__new__(mcls, name, bases, namespace)

class Order(metaclass=AutoReprMeta):
    pass

o = Order()
print(o.describe())
```

Here `__new__()` adds a method to every class using the metaclass. The method is available on instances even though it was never written inside the class body.[^1_3][^1_2]

### Example: enforce a naming rule

```python
class UpperCaseAttributes(type):
    def __new__(mcls, name, bases, namespace):
        bad = [k for k in namespace if not k.startswith("__") and not k.isupper()]
        if bad:
            raise TypeError(f"{name}: attributes must be uppercase: {bad}")
        return super().__new__(mcls, name, bases, namespace)

class Config(metaclass=UpperCaseAttributes):
    HOST = "localhost"
    PORT = 5432
```

This version validates the namespace before the class is created. If a lowercase public attribute appears, class creation fails immediately.[^1_5][^1_3]

## \_\_init\_\_()

`__init__()` is the initialization step for the already-created class object. It is called after `__new__()` returns a class, and it is typically used to finalize metadata or perform side effects that depend on the class existing.[^1_2]

### Purpose

Use `__init__()` when the class object already exists and you want to attach post-creation behavior. Common uses include registration, logging, caching metadata, or confirming that the created class meets framework rules. It is usually simpler than `__new__()` when you do not need to alter the namespace before creation.[^1_1][^1_2]

### Lifecycle

`__new__()` creates the class, then `__init__()` receives that class and finalizes it. If you think in object terms, `__new__()` is “build,” and `__init__()` is “configure.” The distinction matters because skipping `super()` in either method can break normal class construction.[^1_5][^1_3]

### Example: registration on creation

```python
class RegistryMeta(type):
    registry = []

    def __init__(cls, name, bases, namespace):
        super().__init__(name, bases, namespace)
        if name != "BaseModel":
            RegistryMeta.registry.append(cls)

class BaseModel(metaclass=RegistryMeta):
    pass

class User(BaseModel):
    pass

class Product(BaseModel):
    pass

print([c.__name__ for c in RegistryMeta.registry])
```

This metaclass uses `__init__()` to register each concrete subclass after it has been created. That makes class discovery automatic and centralized.[^1_6][^1_2]

## \_\_call__()

`__call__()` is the interception point when the class object is called to create an instance. At the metaclass level, it controls instance creation for all classes using that metaclass. This is where you can enforce singleton behavior, return cached instances, or block instantiation under certain conditions.[^1_1][^1_2]

### Object creation interception

Normally, calling a class triggers the metaclass’s `__call__()`, which then coordinates instance creation. Overriding it lets you wrap or replace the default object construction pipeline. This is useful when you need to control how many instances exist or when you need to inject pre/post creation logic.[^1_1][^1_2]

### Example: cache instances

```python
class CacheInstancesMeta(type):
    def __call__(cls, *args, **kwargs):
        key = (cls, args, tuple(sorted(kwargs.items())))
        if not hasattr(cls, "_cache"):
            cls._cache = {}
        if key not in cls._cache:
            cls._cache[key] = super().__call__(*args, **kwargs)
        return cls._cache[key]

class Point(metaclass=CacheInstancesMeta):
    def __init__(self, x, y):
        self.x = x
        self.y = y

a = Point(1, 2)
b = Point(1, 2)
print(a is b)
```

This is not a full singleton; it is a per-argument instance cache. The same constructor arguments return the same object, while different arguments create different objects.[^1_5][^1_1]

## Metaclass Hooks

Metaclass hooks let you automate class customization by editing the namespace during creation. They are ideal when every class in a family should follow the same rules without repeating boilerplate. Common hooks include modifying attributes, injecting methods, and registering subclasses.[^1_3][^1_5]

### Modifying attributes

You can rewrite values before the class exists. For example, you can normalize all field names, wrap strings in descriptors, or convert constants into structured metadata. This is especially useful in frameworks that want a consistent class shape.[^1_7][^1_8]

```python
class NormalizeMeta(type):
    def __new__(mcls, name, bases, namespace):
        attrs = {}
        for key, value in namespace.items():
            if not key.startswith("__") and isinstance(value, str):
                attrs[key] = value.strip()
            else:
                attrs[key] = value
        return super().__new__(mcls, name, bases, attrs)
```


### Injecting methods

You can add methods automatically so users do not need to repeat them in every class. This is useful for logging, serialization, `__repr__` generation, or validation helpers. It also keeps application code smaller and more uniform.[^1_7][^1_3]

### Automatic registration

A metaclass can add every subclass to a registry as soon as it is defined. That lets you discover implementations without manual import lists or hard-coded mappings. This is a common foundation for plugins, parsers, serializers, and strategy objects.[^1_6][^1_2]

## Validation Metaclasses

Validation metaclasses enforce rules at class creation time instead of runtime. That means invalid classes fail fast, before an object is ever instantiated. This is useful for framework constraints, API contracts, and configuration schemas.[^1_3][^1_5]

### Enforcing rules

A metaclass can require the presence of certain attributes or methods. It can also reject classes that violate naming conventions, inheritance expectations, or supported base types. This kind of validation is often cleaner than spreading checks across multiple runtime methods.[^1_4][^1_3]

```python
class RequireSerializeMeta(type):
    def __new__(mcls, name, bases, namespace):
        if name != "Serializable" and "serialize" not in namespace:
            raise TypeError(f"{name} must define serialize()")
        return super().__new__(mcls, name, bases, namespace)

class Serializable(metaclass=RequireSerializeMeta):
    pass

class Report(Serializable):
    def serialize(self):
        return {"title": "Monthly"}
```


### Attribute validation

You can validate attributes stored in the class namespace before the class is created. For example, you might ensure sizes are positive, identifiers are strings, or configuration values are within limits. This makes invalid declarations fail immediately and predictably.[^1_5][^1_3]

### Method validation

You can inspect functions in the namespace and require particular signatures, decorators, or names. For example, a framework can require that all handler methods start with `handle_`, or that abstract methods are implemented in subclasses. This helps enforce a convention across a large codebase.[^1_8][^1_7]

## Singleton Metaclass

A singleton metaclass ensures a class has only one instance. The metaclass overrides `__call__()` and stores the created object so future calls return the same one. This is a common example of metaclass-powered instance control.[^1_1][^1_5]

### Theory

The idea is simple: class construction is intercepted, and the first instance is cached. Subsequent calls reuse that cached object rather than creating a new one. This makes the class behave like a global shared object with controlled initialization.[^1_3][^1_1]

### Implementation

```python
class SingletonMeta(type):
    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Settings(metaclass=SingletonMeta):
    def __init__(self):
        self.debug = False

s1 = Settings()
s2 = Settings()
print(s1 is s2)
```

This implementation is straightforward and widely used in examples and frameworks. It is also a reminder that metaclasses can affect object creation globally for a class, so they should be used carefully.[^1_5][^1_1]

## Registry Pattern

The registry pattern stores a mapping of names to classes so they can be discovered automatically. A metaclass can fill that registry during class creation, eliminating manual registration code. This is especially useful in extensible systems where new implementations should be picked up automatically.[^1_6][^1_2]

### Automatic class registration

```python
class PluginRegistryMeta(type):
    registry = {}

    def __init__(cls, name, bases, namespace):
        super().__init__(name, bases, namespace)
        if getattr(cls, "plugin_name", None):
            PluginRegistryMeta.registry[cls.plugin_name] = cls

class BasePlugin(metaclass=PluginRegistryMeta):
    plugin_name = None

class CsvPlugin(BasePlugin):
    plugin_name = "csv"

class JsonPlugin(BasePlugin):
    plugin_name = "json"

print(PluginRegistryMeta.registry["csv"].__name__)
```

The registry is populated as classes are defined, so later code can look up implementations by name. This is cleaner than maintaining separate import-time lists or switch statements.[^1_6][^1_2]

## Plugin Architectures

Plugin architectures often need automatic discovery, validation, and controlled instantiation. Metaclasses support all three by acting during class creation and instance creation. That is why they appear in framework internals, plugin loaders, and extensible application cores.[^1_7][^1_2][^1_5]

### Example design

```python
class PluginMeta(type):
    plugins = {}

    def __init__(cls, name, bases, namespace):
        super().__init__(name, bases, namespace)
        if not namespace.get("abstract", False):
            key = getattr(cls, "name", None)
            if key:
                PluginMeta.plugins[key] = cls

class PluginBase(metaclass=PluginMeta):
    abstract = True

class ExportCSV(PluginBase):
    abstract = False
    name = "csv"

    def run(self, data):
        return "csv output"

class ExportJSON(PluginBase):
    abstract = False
    name = "json"

    def run(self, data):
        return "json output"
```

This pattern gives you a plugin catalog with minimal boilerplate. It also makes it easy to add new plugins by simply defining a new class.[^1_2][^1_6]

## Common Pitfalls

Metaclasses are powerful, but they can make code harder to understand if overused. A class decorator or a normal base class is often simpler when you only need a one-time change. Overcomplicated metaclass logic can also create debugging pain and surprising inheritance behavior.[^1_9][^1_5]

- Multiple metaclasses can conflict in inheritance hierarchies.
- Forgetting `super()` in `__new__()` or `__init__()` can break class creation.
- Mixing instance logic into metaclass logic makes code harder to reason about.
- Using a metaclass for a simple singleton can be overkill.
- Hidden side effects during class definition can surprise readers.[^1_9][^1_5]


## Best Practices

Use metaclasses only when you need class-level behavior that must apply automatically to many subclasses. Keep the logic small, readable, and well documented so future readers can understand what happens during class creation. If a decorator or factory function solves the same problem more simply, prefer that instead.[^1_9][^1_5]

- Prefer `__new__()` for namespace rewriting and validation.
- Prefer `__init__()` for post-creation registration and bookkeeping.
- Prefer `__call__()` only when you truly need to control instantiation.
- Keep metaclass behavior focused on one responsibility.
- Write tests that cover class creation failures as well as success cases.
- Document the contract that classes must follow.[^1_9][^1_5]


## Exercises

1. Create a metaclass that automatically adds a `created_by` attribute to every class.
2. Write a validation metaclass that requires every concrete class to define `run()`.
3. Implement a singleton metaclass and verify that two constructor calls return the same object.
4. Build a registry metaclass that maps lowercase class names to classes.
5. Extend the registry example so abstract base classes are excluded automatically.

These exercises help you practice `__new__()`, `__init__()`, and `__call__()` in realistic class designs. They also reinforce how metaclasses support validation, registration, and object control.[^1_1][^1_3][^1_5]

## Interview Questions

1. What is a metaclass in Python?
2. How is `type` related to class creation?
3. What is the difference between `__new__()` and `__init__()` in a metaclass?
4. When would you override `__call__()` in a metaclass?
5. How can a metaclass enforce that subclasses implement a method?
6. What is the registry pattern, and how can a metaclass help implement it?
7. Why can metaclass conflicts happen in multiple inheritance?
8. When is a class decorator a better choice than a metaclass?
9. How does a singleton metaclass work?
10. What is the biggest risk of using metaclasses in application code?[^1_9][^1_5]

## Summary

Custom metaclasses let you control class creation, class initialization, and object instantiation from one place. They are especially useful for validation, automatic registration, singleton enforcement, and plugin architectures, but they should be used sparingly because they add complexity. In practice, the best metaclass is the one that solves a real framework-level problem with the least surprise to readers.[^1_3][^1_9][^1_5][^1_1]
<span style="display:none">[^1_10]</span>

<div align="center">⁂</div>

[^1_1]: https://www.datacamp.com/de/tutorial/python-metaclasses

[^1_2]: https://gist.github.com/saghul/771884

[^1_3]: https://www.geeksforgeeks.org/python/python-metaclass-__new__-method/

[^1_4]: https://dev.to/askyt/metaprogramming-with-metaclasses-in-python-29ed

[^1_5]: https://www.guvi.in/blog/what-is-metaclasses-in-python/

[^1_6]: https://github.com/libcommon/registry-py

[^1_7]: https://medium.com/@oz3dprinter/metaclasses-pythons-class-factories-for-framework-architects-e7ecb23acb62

[^1_8]: https://www.geeksforgeeks.org/python/python-metaclasses/

[^1_9]: https://www.machinet.net/tutorial-eng/advanced-python-programming-exploring-metaclass

[^1_10]: https://codezup.com/unlocking-the-power-of-meta-class-python-deep-dive/

