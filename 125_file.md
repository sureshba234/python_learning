<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Testing — Part 1: Fundamentals and unittest

## Table of Contents

1. [Introduction to Testing](#introduction-to-testing)
    - [What is Software Testing?](#what-is-software-testing)
    - [Why Testing Matters](#why-testing-matters)
    - [Cost of Bugs](#cost-of-bugs)
    - [Testing Pyramid](#testing-pyramid)
    - [Testing Lifecycle](#testing-lifecycle)
2. [Types of Testing](#types-of-testing)
    - [Unit Testing](#unit-testing)
    - [Integration Testing](#integration-testing)
    - [Functional Testing](#functional-testing)
    - [System Testing](#system-testing)
    - [Acceptance Testing](#acceptance-testing)
    - [Regression Testing](#regression-testing)
    - [Smoke Testing](#smoke-testing)
    - [End-to-End Testing](#end-to-end-testing)
3. [Test Design Principles](#test-design-principles)
    - [Arrange-Act-Assert](#arrange-act-assert)
    - [Given-When-Then](#given-when-then)
    - [Test Independence](#test-independence)
    - [Deterministic Tests](#deterministic-tests)
4. [unittest Framework](#unittest-framework)
    - [Overview](#overview)
    - [TestCase](#testcase)
    - [Assertions](#assertions)
    - [Test Discovery](#test-discovery)
    - [Running Tests](#running-tests)
5. [Assertions](#assertions-1)
    - [assertEqual](#asequal)
    - [assertTrue](#atrue)
    - [assertFalse](#afalse)
    - [assertRaises](#araises)
    - [assertIn](#ain)
    - [assertIs](#ais)
6. [Fixtures](#fixtures)
    - [setUp](#setup)
    - [tearDown](#teardown)
    - [setUpClass](#setupclass)
    - [tearDownClass](#teardownclass)
7. [Skipping Tests](#skipping-tests)
8. [Expected Failures](#expected-failures)
9. [Organizing Test Suites](#organizing-test-suites)
10. [Best Practices](#best-practices)
11. [Common Mistakes](#common-mistakes)
12. [Exercises](#exercises)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)

***

## Introduction to Testing

### What is Software Testing?

Software testing is the process of evaluating a program or system to determine whether it satisfies specified requirements and to detect discrepancies between expected and actual results .

```
┌─────────────────────┐
│   Source Code       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Test Code         │  ← Your tests
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Test Runner       │  ← Executes tests
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Results (PASS/❌)  │
└─────────────────────┘
```


### Why Testing Matters

Testing ensures:

- **Reliability**: Software behaves correctly under expected conditions
- **Maintainability**: Changes don't break existing functionality
- **Documentation**: Tests serve as executable specifications
- **Confidence**: Developers can modify code safely
- **Early Detection**: Bugs found before deployment


### Cost of Bugs

The cost of a bug increases exponentially depending on when it's discovered:


| Stage | Relative Cost |
| :-- | :-- |
| Design/Planning | 1× |
| Implementation | 5× |
| Testing | 10× |
| Deployment | 50× |
| Post-deployment (user impact) | 100–1000× |

A bug found after release can cost 100x more than one caught during development due to:

- Emergency patches
- Customer support overhead
- Reputation damage
- Data loss or security breaches


### Testing Pyramid

The Testing Pyramid illustrates the ideal distribution of test types:

```
           ┌─────────────┐
           │  Acceptance │  ← Few tests (10%)
           │    Tests    │     High value, slow
          └──────────────┘
         ┌─────────────────┐
         │  Integration    │  ← Medium tests (20%)
         │     Tests       │     Medium value/speed
        └──────────────────┘
       ┌─────────────────────┐
       │    Unit Tests       │  ← Many tests (70%)
       │   (Most abundant)   │     Low cost, fast
      └──────────────────────┘
```

**Key principles:**

- **Unit tests**: Fast, isolated, frequent (70% of tests)
- **Integration tests**: Verify component interactions (20%)
- **End-to-end tests**: Full system validation (10%)


### Testing Lifecycle

```
┌──────────────┐
│  Requirement │
│   Analysis   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Test Planning│ ──────► Write test cases
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Test Design  │ ──────► Select test data
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Implementation│ ► Code tests
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Execution  │ ──────► Run tests
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Reporting  │ ──────► Log results
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Maintenance│ ──────► Update tests
└──────────────┘
```


***

## Types of Testing

### Unit Testing

**Definition**: Testing individual components (functions, methods, classes) in isolation.

**Scope**: One function or class method

**Characteristics**:

- Fast execution (< 100ms)
- Isolated (no external dependencies)
- Tests one thing at a time
- Easy to debug

**Example**:

```python
def add(a, b):
    return a + b

# Unit test
assert add(2, 3) == 5
assert add(-1, 1) == 0
assert add(0, 0) == 0
```


### Integration Testing

**Definition**: Testing how multiple components work together.

**Scope**: Multiple modules, services, or systems

**Characteristics**:

- Tests component interactions
- May use external resources (DB, APIs)
- Slower than unit tests
- Catches interface bugs

**Example**:

```python
# Database integration test
def test_user_save_and_load():
    db = Database()
    user = User(name="Alice", email="alice@example.com")
    
    db.save(user)
    loaded = db.get_user(user.id)
    
    assert loaded.name == "Alice"
    assert loaded.email == "alice@example.com"
```


### Functional Testing

**Definition**: Testing against functional requirements (what the system should do).

**Scope**: Specific business functions

**Characteristics**:

- Based on requirements specification
- User-focused perspective
- Black-box testing (no code knowledge)
- Validates business logic

**Example**:

```python
# Test login functionality
def test_login_success():
    response = app.login(username="user", password="correct")
    assert response.status_code == 200
    assert "Welcome" in response.text
```


### System Testing

**Definition**: Testing the complete, integrated system against specifications.

**Scope**: Entire application

**Characteristics**:

- End-to-end perspective
- Validates all system components
- Includes performance, security, usability
- Conducted after integration testing

**Example**:

```python
# Full system test
def test_checkout_flow():
    # Browse products
    app.browse_category("Electronics")
    
    # Add to cart
    app.add_to_cart("Laptop", quantity=1)
    
    # Checkout
    app.apply_coupon("SAVE10")
    app.pay(method="credit_card")
    
    # Verify order
    order = app.get_last_order()
    assert order.total == 999.90  # After coupon
    assert order.status == "confirmed"
```


### Acceptance Testing

**Definition**: Testing to determine if the system meets business requirements and is ready for delivery.

**Types**:

- **User Acceptance Testing (UAT)**: End users validate
- **Business Acceptance Testing**: Business stakeholders approve
- **Contract Acceptance Testing**: Verifies contract compliance

**Characteristics**:

- Final validation before release
- User-centric criteria
- Often manual or semi-automated

**Example**:

```python
# Acceptance criterion: "User can place order"
def test_user_can_place_order():
    user = login_as("customer")
    user.add_product("Laptop")
    user.apply_shipping("Hyderabad")
    user.pay()
    
    order = user.get_order_history()[0]
    assert order.is_placed
    assert order.delivery_location == "Hyderabad"
```


### Regression Testing

**Definition**: Re-running tests to ensure new changes don't break existing functionality.

**Purpose**: Catch unintended side effects of code changes

**Strategy**:

- Run full test suite after each change
- Automate regression tests
- Prioritize critical functionality tests

**Example**:

```python
# Regression test suite
REGRESSION_TESTS = [
    test_login_success,
    test_logout,
    test_add_to_cart,
    test_checkout,
    test_payment_processing,
]

def run_regression():
    failed = []
    for test in REGRESSION_TESTS:
        try:
            test()
        except Exception as e:
            failed.append((test.__name__, e))
    return failed
```


### Smoke Testing

**Definition**: Quick, superficial testing to verify basic functionality.

**Purpose**: "Does it turn on?" — quick sanity check

**Characteristics**:

- Fast execution (minutes)
- Covers critical paths only
- First test after deployment
- Pass/fail only (no detailed results)

**Example**:

```python
# Smoke test for web app
def smoke_test_app():
    assert app.ping() == 200
    assert app.login("test", "test")  # Basic login works
    assert app.get_homepage()  # Homepage loads
    print("✓ Smoke test passed")
```


### End-to-End Testing

**Definition**: Testing the complete application flow from user perspective.

**Scope**: Full user journey across all systems

**Characteristics**:

- Mimics real user behavior
- Tests all integrated components
- Slowest test type
- High maintenance cost

**Example**:

```python
# E2E test: Complete purchase journey
def test_end_to_end_purchase():
    # 1. User visits site
    browser.visit("https://shop.example.com")
    
    # 2. Search for product
    browser.search("wireless headphones")
    
    # 3. Select product
    browser.click_product("Sony WH-1000XM4")
    
    # 4. Add to cart
    browser.add_to_cart()
    
    # 5. Checkout
    browser.go_to_checkout()
    browser.enter_shipping_info(name="Alice", address="Hyderabad")
    browser.enter_payment_info(card="1234...")
    browser.confirm_order()
    
    # 6. Verify confirmation
    assert browser.order_confirmed()
    assert "Thank you" in browser.page_text()
```


***

## Test Design Principles

### Arrange-Act-Assert

A pattern for organizing test code into three phases:

```
┌─────────────────────┐
│   ARRANGE           │  ← Set up test data
│   (Preparation)     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   ACT               │  ← Execute the code
│   (Action)          │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   ASSERT            │  ← Verify results
│   (Verification)    │
└─────────────────────┘
```

**Example**:

```python
def test_calculate_discount():
    # ARRANGE
    cart = Cart()
    cart.add_item("Laptop", price=1000, quantity=1)
    cart.add_item("Mouse", price=50, quantity=2)
    discount_rate = 0.10
    
    # ACT
    total = cart.calculate_total(discount_rate)
    
    # ASSERT
    expected = (1000 + 100) * 0.90  # 990 * 0.90 = 891
    assert total == expected
```


### Given-When-Then

A BDD (Behavior-Driven Development) pattern for expressively describing test scenarios:

```
GIVEN  ← Initial context/state
WHEN   ← Action/event
THEN   ← Expected outcome
```

**Example**:

```python
def test_withdrawal_success():
    # GIVEN: User has sufficient balance
    account = Account(balance=1000)
    
    # WHEN: User withdraws 200
    account.withdraw(200)
    
    # THEN: Balance should be 800
    assert account.balance == 800


def test_withdrawal_insufficient_balance():
    # GIVEN: User has low balance
    account = Account(balance=50)
    
    # WHEN: User tries to withdraw 200
    with pytest.raises(ValueError):
        account.withdraw(200)
    
    # THEN: Balance should remain unchanged
    assert account.balance == 50
```


### Test Independence

**Rule**: Each test must run independently, without relying on other tests.

**Why**:

- Tests can run in any order
- Parallel execution possible
- Failure isolation (one failure doesn't cascade)
- Clearer debugging

**Bad (dependent) test**:

```python
# ❌ WRONG: Tests depend on each other
class TestUser:
    def test_create_user(self):
        self.user = User.create("Alice")  # Stored in instance
    
    def test_user_name(self):
        # Depends on test_create_user having run first!
        assert self.user.name == "Alice"
```

**Good (independent) test**:

```python
# ✓ CORRECT: Each test is independent
class TestUser:
    def test_create_user(self):
        user = User.create("Alice")
        assert user.name == "Alice"
    
    def test_user_name(self):
        user = User.create("Bob")  # Fresh instance
        assert user.name == "Bob"
```


### Deterministic Tests

**Rule**: Tests must produce the same result every time they run (given the same inputs).

**Non-deterministic test problems**:

- Time-dependent code
- Random values
- External state (network, database)
- Global state mutations

**Bad (non-deterministic)**:

```python
# ❌ WRONG: Depends on current time
def test_generated_timestamp():
    timestamp = generate_timestamp()
    assert timestamp == datetime.now()  # Will fail if run even 1 second later!


# ❌ WRONG: Uses random
def test_random_generation():
    value = random.randint(1, 100)
    assert 1 <= value <= 100  # Always passes, but not useful
```

**Good (deterministic)**:

```python
# ✓ CORRECT: Fixed input, fixed expected output
def test_generated_timestamp():
    fixed_time = datetime(2026, 1, 1, 12, 0, 0)
    timestamp = generate_timestamp(fixed_time)
    assert timestamp == fixed_time


# ✓ CORRECT: Seed random for reproducibility
def test_random_generation():
    random.seed(42)  # Fixed seed
    value = random.randint(1, 100)
    assert value == 42  # Deterministic
```


***

## unittest Framework

### Overview

`unittest` is Python's built-in testing framework (inspired by Java's JUnit).

**Key features**:

- Built into Python standard library
- Class-based test structure
- Test fixtures (`setUp`, `tearDown`)
- Test discovery
- Rich assertion methods
- Test runners with verbosity options

**Basic structure**:

```python
import unittest

class TestMyFunction(unittest.TestCase):
    def test_example(self):
        self.assertEqual(1 + 1, 2)

if __name__ == "__main__":
    unittest.main()
```


### TestCase

`unittest.TestCase` is the base class for all test cases.

**Requirements**:

- Class name should start with `Test` (for discovery)
- Test methods must start with `test_`
- Must inherit from `unittest.TestCase`

**Example**:

```python
import unittest

class TestCalculator(unittest.TestCase):
    """Test cases for Calculator class"""
    
    def test_add(self):
        calc = Calculator()
        self.assertEqual(calc.add(2, 3), 5)
    
    def test_subtract(self):
        calc = Calculator()
        self.assertEqual(calc.subtract(5, 3), 2)
    
    def test_multiply(self):
        calc = Calculator()
        self.assertEqual(calc.multiply(4, 3), 12)
    
    def test_divide(self):
        calc = Calculator()
        self.assertEqual(calc.divide(10, 2), 5)
    
    def test_divide_by_zero(self):
        calc = Calculator()
        with self.assertRaises(ZeroDivisionError):
            calc.divide(10, 0)
```


### Assertions

`unittest` provides many assertion methods (see [Assertions](#assertions-1) section below).

**Basic assertion**:

```python
self.assertEqual(expected, actual)
```

**With custom message**:

```python
self.assertEqual(
    actual, 
    expected, 
    msg=f"Expected {expected} but got {actual}"
)
```


### Test Discovery

`unittest` can automatically discover tests:

**Discovery rules**:

- Test files: `test_*.py` or `*_test.py`
- Test classes: `Test*` (start with "Test")
- Test methods: `test_*` (start with "test_")

**Discovery command**:

```bash
# Discover from current directory
python -m unittest discover

# Discover from specific directory
python -m unittest discover -s tests

# With verbosity
python -m unittest discover -v

# Filter by pattern
python -m unittest discover -p "test_*.py"
```

**Directory structure**:

```
project/
├── calculator.py
├── tests/
│   ├── __init__.py
│   ├── test_calculator.py
│   └── test_utils.py
```


### Running Tests

**Method 1: `unittest.main()`**

```python
import unittest

class TestExample(unittest.TestCase):
    def test_pass(self):
        self.assertEqual(1, 1)
    
    def test_fail(self):
        self.assertEqual(1, 2)

if __name__ == "__main__":
    unittest.main()
```

**Method 2: Command line**

```bash
# Run specific test file
python -m unittest test_calculator.py

# Run with verbosity
python -m unittest -v test_calculator.py

# Run specific test method
python -m unittest test_calculator.py.TestCalculator.test_add

# Run with test result output
python -m unittest -v test_calculator.py
```

**Verbosity levels**:

```bash
# Level 0 (default): Minimal output
python -m unittest test_file.py

# Level 1: Short output
python -m unittest -v test_file.py

# Level 2: Detailed output
python -m unittest -vv test_file.py
```

**Sample output**:

```
test_add (__main__.TestCalculator) ... ok
test_divide (__main__.TestCalculator) ... ok
test_divide_by_zero (__main__.TestCalculator) ... ok
test_multiply (__main__.TestCalculator) ... ok
test_subtract (__main__.TestCalculator) ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.001s

OK
```


***

## Assertions (1)

`unittest` provides comprehensive assertion methods for various validation scenarios.

### assertEqual

**Purpose**: Verify two values are equal.

```python
self.assertEqual(expected, actual, msg=None)
```

**Examples**:

```python
def test_addition(self):
    self.assertEqual(5, 2 + 3)
    
def test_string_concatenation(self):
    self.assertEqual("HelloWorld", "Hello" + "World")
    
def test_list_equality(self):
    self.assertEqual([1, 2, 3], [1, 2, 3])
    
def test_with_message(self):
    result = calculate_sum(2, 2)
    self.assertEqual(5, result, msg="Sum should be 5")
```

**Note**: Order matters for `expected, actual`:

```python
# Good: expected first
self.assertEqual(expected_value, actual_value)

# The assertion message will show:
# AssertionError: X != Y (where X is expected, Y is actual)
```


### assertTrue

**Purpose**: Verify a condition is true.

```python
self.assertTrue(condition, msg=None)
```

**Examples**:

```python
def test_user_is_active(self):
    user = User.get(1)
    self.assertTrue(user.is_active)
    
def test_list_not_empty(self):
    items = get_items()
    self.assertTrue(len(items) > 0)
    
def test_string_contains(self):
    text = "Hello World"
    self.assertTrue("World" in text)
    
def test_boolean_flag(self):
    self.assertTrue(True)
    self.assertTrue(1)
    self.assertTrue("non-empty")
```

**Alternative**: Use `assertEqual` for specific comparisons:

```python
# Instead of:
self.assertTrue(result == expected)

# Prefer:
self.assertEqual(result, expected)  # Better error message
```


### assertFalse

**Purpose**: Verify a condition is false.

```python
self.assertFalse(condition, msg=None)
```

**Examples**:

```python
def test_user_is_not_deleted(self):
    user = User.get(1)
    self.assertFalse(user.is_deleted)
    
def test_list_is_empty(self):
    items = get_filtered_items()
    self.assertFalse(len(items) > 0)
    
def test_string_not_contains(self):
    text = "Hello"
    self.assertFalse("World" in text)
    
def test_boolean_flag(self):
    self.assertFalse(False)
    self.assertFalse(0)
    self.assertFalse("")
    self.assertFalse(None)
```


### assertRaises

**Purpose**: Verify that an exception is raised.

```python
# Option 1: Using with statement (Python 2.7+)
with self.assertRaises(ExceptionType):
    code_that_raises()

# Option 2: Function call
self.assertRaises(ExceptionType, function, arg1, arg2)

# Option 3: With message
with self.assertRaises(ExceptionType, msg="Custom message"):
    code_that_raises()
```

**Examples**:

```python
def test_divide_by_zero(self):
    with self.assertRaises(ZeroDivisionError):
        10 / 0
    
def test_invalid_input(self):
    with self.assertRaises(ValueError):
        int("not_a_number")
    
def test_function_raises(self):
    self.assertRaises(KeyError, dict()["missing_key"])
    
def test_custom_exception(self):
    with self.assertRaises(ValueError) as cm:
        validate_age(-1)
    
    # Access the exception
    self.assertEqual(cm.exception.args[0], "Age must be positive")
```


### assertIn

**Purpose**: Verify an item is in a collection.

```python
self.assertIn(member, container, msg=None)
```

**Examples**:

```python
def test_element_in_list(self):
    self.assertIn(3, [1, 2, 3, 4, 5])
    
def test_substring_in_string(self):
    self.assertIn("World", "Hello World")
    
def test_key_in_dict(self):
    user = {"name": "Alice", "age": 30}
    self.assertIn("name", user)
    
def test_item_not_in (using assertNotIn):
    self.assertNotIn(10, [1, 2, 3])
```

**Common use cases**:

```python
# HTTP status codes
self.assertIn(response.status_code, [200, 201, 204])

# Error messages
self.assertIn("invalid", error_message.lower())

# Database results
self.assertIn(user_id, [r.id for r in results])
```


### assertIs

**Purpose**: Verify object identity (same object, not just equal).

**Related methods**:

```python
# assertIsInstance: Check type
self.assertIsInstance(obj, ClassType)

# assertIsNotInstance: Check not type
self.assertNotIsInstance(obj, ClassType)

# assertSame: Check same object (identity)
self.assertIs(obj1, obj2)  # obj1 is obj2

# assertNotSame: Check different objects
self.assertIsNot(obj1, obj2)  # obj1 is not obj2
```

**Examples**:

```python
def test_is_instance(self):
    user = User()
    self.assertIsInstance(user, User)
    self.assertIsInstance(user, object)  # All classes inherit object
    
def test_not_instance(self):
    self.assertNotIsInstance(42, str)
    self.assertNotIsInstance("hello", int)
    
def test_same_object(self):
    obj = Object()
    ref = obj
    self.assertIs(obj, ref)  # Same object
    
def test_different_objects(self):
    obj1 = Object()
    obj2 = Object()
    self.assertIsNot(obj1, obj2)  # Different objects
    
def test_cache_behavior(self):
    # Verify caching returns same object
    cached1 = Cache.get("key")
    cached2 = Cache.get("key")
    self.assertIs(cached1, cached2)  # Should be same instance
```

**Complete assertion reference table**:


| Method | Purpose | Example |
| :-- | :-- | :-- |
| `assertEqual` | Equality | `self.assertEqual(1 + 1, 2)` |
| `assertNotEqual` | Not equal | `self.assertNotEqual(1, 2)` |
| `assertTrue` | Is true | `self.assertTrue(flag)` |
| `assertFalse` | Is false | `self.assertFalse(flag)` |
| `assertRaises` | Exception raised | `with self.assertRaises(ValueError): ...` |
| `assertIn` | In collection | `self.assertIn(1, [1, 2, 3])` |
| `assertNotIn` | Not in collection | `self.assertNotIn(4, [1, 2, 3])` |
| `assertIsInstance` | Is type | `self.assertIsInstance(obj, Class)` |
| `assertNotIsInstance` | Not type | `self.assertNotIsInstance(obj, Class)` |
| `assertIs` | Same object | `self.assertIs(a, b)` |
| `assertIsNot` | Different objects | `self.assertIsNot(a, b)` |
| `assertGreater` | Greater than | `self.assertGreater(5, 3)` |
| `assertLess` | Less than | `self.assertLess(3, 5)` |
| `assertAlmostEqual` | Almost equal | `self.assertAlmostEqual(1.1 + 2.2, 3.3)` |
| `assertNotAlmostEqual` | Not almost equal | `self.assertNotAlmostEqual(1.0, 1.0001)` |


***

## Fixtures

Fixtures manage test setup and cleanup, ensuring tests have proper prerequisites.

### setUp

**Purpose**: Run before **each** test method.

```python
def setUp(self):
    # Setup code for each test
```

**Example**:

```python
import unittest

class TestDatabase(unittest.TestCase):
    def setUp(self):
        # Create fresh database for each test
        self.db = Database()
        self.db.connect()
        self.db.create_table("users")
    
    def test_add_user(self):
        self.db.add_user("Alice")
        self.assertEqual(self.db.count_users(), 1)
    
    def test_get_user(self):
        self.db.add_user("Bob")
        user = self.db.get_user("Bob")
        self.assertEqual(user.name, "Bob")
    
    def test_delete_user(self):
        self.db.add_user("Charlie")
        self.db.delete_user("Charlie")
        self.assertEqual(self.db.count_users(), 0)
```

**Execution flow**:

```
test_add_user:
  → setUp (create DB)
  → test_add_user
  → setUp (create fresh DB)
  → test_get_user
  → setUp (create fresh DB)
  → test_delete_user
```


### tearDown

**Purpose**: Run after **each** test method.

```python
def tearDown(self):
    # Cleanup code for each test
```

**Example**:

```python
import unittest

class TestFileOperations(unittest.TestCase):
    def setUp(self):
        self.temp_file = tempfile.NamedTemporaryFile(delete=False)
    
    def tearDown(self):
        # Clean up temp file after each test
        self.temp_file.close()
        os.remove(self.temp_file.name)
    
    def test_write_file(self):
        self.temp_file.write(b"Hello")
        self.temp_file.flush()
        
        with open(self.temp_file.name, "rb") as f:
            self.assertEqual(f.read(), b"Hello")
    
    def test_read_file(self):
        self.temp_file.write(b"World")
        self.temp_file.flush()
        
        with open(self.temp_file.name, "rb") as f:
            self.assertEqual(f.read(), b"World")
```

**Complete fixture lifecycle**:

```python
class TestExample(unittest.TestCase):
    def setUp(self):
        print("setUp: Before test")
        self.data = []
    
    def tearDown(self):
        print("tearDown: After test")
        del self.data
    
    def test_one(self):
        print("test_one: Running")
        self.data.append(1)
    
    def test_two(self):
        print("test_two: Running")
        self.data.append(2)
```

**Output**:

```
setUp: Before test
test_one: Running
tearDown: After test
setUp: Before test
test_two: Running
tearDown: After test
```


### setUpClass

**Purpose**: Run **once** before all test methods in the class.

```python
@classmethod
def setUpClass(cls):
    # Setup code for entire test class
```

**Use cases**:

- One-time expensive setup (database connection, server startup)
- Shared resources across all tests
- Class-level initialization

**Example**:

```python
import unittest

class TestWebService(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        # Start web server once for all tests
        cls.server = WebServer()
        cls.server.start()
        cls.base_url = cls.server.url
    
    def test_get_homepage(self):
        response = requests.get(f"{self.base_url}/")
        self.assertEqual(response.status_code, 200)
    
    def test_get_api(self):
        response = requests.get(f"{self.base_url}/api")
        self.assertEqual(response.status_code, 200)
    
    def test_post_data(self):
        response = requests.post(f"{self.base_url}/api", json={"key": "value"})
        self.assertEqual(response.status_code, 201)
```

**Execution flow**:

```
setUpClass (start server once)
  → setUp
  → test_get_homepage
  → tearDown
  → setUp
  → test_get_api
  → tearDown
  → setUp
  → test_post_data
  → tearDown
tearDownClass (stop server)
```


### tearDownClass

**Purpose**: Run **once** after all test methods in the class.

```python
@classmethod
def tearDownClass(cls):
    # Cleanup code for entire test class
```

**Example**:

```python
import unittest

class TestWebService(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.server = WebServer()
        cls.server.start()
    
    @classmethod
    def tearDownClass(cls):
        # Stop server once after all tests
        cls.server.stop()
    
    def test_endpoint_1(self):
        # ... tests using server
    
    def test_endpoint_2(self):
        # ... tests using server
```

**Fixture combination pattern**:

```python
class TestComplexScenario(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        # 1. Start infrastructure (once)
        cls.database = Database()
        cls.database.connect()
        cls.cache = Cache()
        cls.cache.start()
    
    def setUp(self):
        # 2. Fresh test data (per test)
        self.db = cls.database
        self.db.create_table("test_users")
        self.cache.clear()
    
    def tearDown(self):
        # 3. Clean test data (per test)
        self.db.drop_table("test_users")
    
    @classmethod
    def tearDownClass(cls):
        # 4. Stop infrastructure (once)
        cls.database.disconnect()
        cls.cache.stop()
```


***

## Skipping Tests

Skip tests when they're not applicable in certain conditions.

### Basic skip

```python
@unittest.skip(reason)
def test_method(self):
    ...
```

**Example**:

```python
import unittest

class TestPlatformFeature(unittest.TestCase):
    @unittest.skip("Skipping Windows-only feature")
    def test_windows_feature(self):
        self.run_windows_specific_code()
```


### Skip if condition

```python
@unittest.skipIf(condition, reason)
def test_method(self):
    ...
```

**Example**:

```python
import unittest
import sys

class TestVersionFeature(unittest.TestCase):
    @unittest.skipIf(sys.version_info < (3, 8), "Requires Python 3.8+")
    def test_new_syntax(self):
        # Python 3.8+ only feature
        self.assertEqual(positional_only:=1, 1)
```


### Skip unless condition

```python
@unittest.skipUnless(condition, reason)
def test_method(self):
    ...
```

**Example**:

```python
import unittest
import os

class TestEnvironmentFeature(unittest.TestCase):
    @unittest.skipUnless(os.getenv("DEBUG"), "Requires DEBUG environment")
    def test_debug_mode(self):
        self.assertTrue(is_debug_enabled())
    
    @unittest.skipUnless(sys.platform == "linux", "Linux-only")
    def test_linux_feature(self):
        self.run_linux_specific_code()
```


### Skip dynamically

```python
def test_method(self):
    if not condition:
        self.skipTest(reason)
    ...
```

**Example**:

```python
import unittest
import requests

class TestAPIFeature(unittest.TestCase):
    def test_api_endpoint(self):
        # Skip if API is unavailable
        try:
            response = requests.get("https://api.example.com/health")
        except requests.ConnectionError:
            self.skipTest("API server unavailable")
        
        self.assertEqual(response.status_code, 200)
```


### Skip decorator summary

| Decorator | When to skip |
| :-- | :-- |
| `@skip(reason)` | Always skip |
| `@skipIf(condition, reason)` | Skip if condition is `True` |
| `@skipUnless(condition, reason)` | Skip if condition is `False` |
| `self.skipTest(reason)` | Skip dynamically during test |


***

## Expected Failures

Mark tests that are known to fail (for legacy code or pending fixes).

### expectFailure

```python
@unittest.expectedFailure
def test_method(self):
    ...
```

**Behavior**:

- Test **fails** → Report as **expected failure** (OK)
- Test **passes** → Report as **unexpected success** (WARNING)

**Example**:

```python
import unittest

class TestLegacyCode(unittest.TestCase):
    @unittest.expectedFailure
    def test_broken_feature(self):
        # This test is known to fail
        result = broken_function()
        self.assertEqual(result, "expected")  # Will fail
    
    @unittest.expectedFailure
    def test_fixed_feature(self):
        # This test was fixed, now passes
        result = fixed_function()
        self.assertEqual(result, "expected")  # Unexpected success!
```

**Output**:

```
test_broken_feature (__main__.TestLegacyCode) ... expected failure ignored
test_fixed_feature (__main__.TestLegacyCode) ... unexpected success

----------------------------------------------------------------------
Ran 2 tests in 0.001s

OK (expected failures=1, unexpected successes=1)
```


### Use cases for expected failures

1. **Legacy code**: Known bugs you plan to fix
2. **InProgress features**: Tests for features not yet complete
3. **Environment issues**: Tests failing due to external factors
4. **Regression tracking**: Mark broken tests until fixed

**Best practice**:

```python
@unittest.expectedFailure
def test_known_bug(self):
    """
    TODO: Fix this bug (issue #123)
    Known issue: calculate_discount returns wrong value for bulk orders
    """
    result = calculate_discount(order_type="bulk", quantity=100)
    self.assertEqual(result, 0.20)
```


***

## Organizing Test Suites

Group and organize tests for better structure and execution control.

### Test classes

```python
import unittest

class TestUserOperations(unittest.TestCase):
    """Tests for user creation, update, deletion"""
    
    def test_create_user(self):
        ...
    
    def test_update_user(self):
        ...
    
    def test_delete_user(self):
        ...

class TestAuthentication(unittest.TestCase):
    """Tests for login, logout, session management"""
    
    def test_login(self):
        ...
    
    def test_logout(self):
        ...
```


### Test suites

```python
import unittest

# Create a test suite
suite = unittest.TestSuite()

# Add individual tests
suite.addTest(TestUserOperations("test_create_user"))
suite.addTest(TestUserOperations("test_update_user"))
suite.addTest(TestAuthentication("test_login"))

# Add entire test classes
suite.addTest(unittest.TestLoader().loadTestsFromTestCase(TestUserOperations))
suite.addTest(unittest.TestLoader().loadTestsFromTestCase(TestAuthentication))

# Run the suite
runner = unittest.TextTestRunner()
runner.run(suite)
```


### Suite with grouping

```python
import unittest

def get_test_suite():
    # Create suite
    suite = unittest.TestSuite()
    
    # Group 1: User tests
    user_suite = unittest.TestSuite()
    user_suite.addTest(unittest.TestLoader().loadTestsFromTestCase(TestUserOperations))
    suite.addTest(user_suite)
    
    # Group 2: Authentication tests
    auth_suite = unittest.TestSuite()
    auth_suite.addTest(unittest.TestLoader().loadTestsFromTestCase(TestAuthentication))
    suite.addTest(auth_suite)
    
    # Group 3: Payment tests
    payment_suite = unittest.TestSuite()
    payment_suite.addTest(unittest.TestLoader().loadTestsFromTestCase(TestPayment)))
    suite.addTest(payment_suite)
    
    return suite

if __name__ == "__main__":
    runner = unittest.TextTestRunner(verbosity=2)
    runner.run(get_test_suite())
```


### Test loader

```python
import unittest

loader = unittest.TestLoader()

# Load tests from class
suite = loader.loadTestsFromTestCase(TestMyClass)

# Load tests from module
suite = loader.loadTestsFromModule(my_module)

# Load tests from name
suite = loader.loadTestsFromName("test_module.TestClass.test_method")

# Get all tests in directory
suite = loader.discover(start_dir="tests")
```


### Custom test runner

```python
import unittest

class CustomTestRunner(unittest.TextTestRunner):
    def __init__(self, *args, **kwargs):
        kwargs["verbosity"] = 2
        kwargs["description"] = True
        super().__init__(*args, **kwargs)
    
    def run(self, test):
        print(f"Running: {test}")
        result = super().run(test)
        print(f"Completed: {test}")
        return result

# Usage
if __name__ == "__main__":
    suite = unittest.TestLoader().discover("tests")
    runner = CustomTestRunner()
    runner.run(suite)
```


***

## Best Practices

### 1. Test naming conventions

```python
# ✓ Good: Clear, descriptive names
def test_add_returns_sum_of_positive_numbers(self):
def test_login_fails_with_invalid_password(self):
def test_get_user_returns_none_for_missing_id(self):

# ✗ Bad: Ambiguous names
def test_add(self):
def test_login(self):
def test_get(self):
```


### 2. One assertion per test (when possible)

```python
# ✓ Good: Focused tests
def test_add_positive_numbers(self):
    self.assertEqual(5, add(2, 3))

def test_add_negative_numbers(self):
    self.assertEqual(-5, add(-2, -3))

def test_add_mixed_numbers(self):
    self.assertEqual(1, add(-2, 3))

# ✗ Bad: Multiple concerns in one test
def test_add(self):
    self.assertEqual(5, add(2, 3))
    self.assertEqual(-5, add(-2, -3))
    self.assertEqual(1, add(-2, 3))
    self.assertEqual(0, add(0, 0))
```


### 3. Test edge cases

```python
def test_divide(self):
    self.assertEqual(2, divide(4, 2))
    self.assertEqual(3, divide(9, 3))

def test_divide_edge_cases(self):
    # Zero numerator
    self.assertEqual(0, divide(0, 5))
    
    # Zero denominator
    with self.assertRaises(ZeroDivisionError):
        divide(5, 0)
    
    # Negative numbers
    self.assertEqual(-2, divide(-4, 2))
    self.assertEqual(-2, divide(4, -2))
    self.assertEqual(2, divide(-4, -2))
    
    # Floating point
    self.assertAlmostEqual(2.5, divide(5, 2))
```


### 4. Use fixtures appropriately

```python
# ✓ Good: Use setUp for shared Setup
class TestDatabase:
    def setUp(self):
        self.db = Database()
        self.db.connect()
    
    def test_add(self):
        self.db.add("item")
    
    def test_get(self):
        self.db.add("item")
        self.assertEqual(self.db.get(), "item")

# ✗ Bad: Repeated Setup in each test
def test_add(self):
    db = Database()
    db.connect()
    db.add("item")

def test_get(self):
    db = Database()
     db.connect()
    db.add("item")
    self.assertEqual(db.get(), "item")
```


### 5. Mock external dependencies

```python
import unittest
from unittest.mock import patch, MagicMock

class TestAPIService(unittest.TestCase):
    @patch("requests.get")  # Mock the API call
    def test_fetch_data(self, mock_get):
        # Setup mock response
        mock_get.return_value = MagicMock(status_code=200, json=lambda: {"data": "value"})
        
        # Call service
        result = APIService.fetch_data()
        
        # Assert
        self.assertEqual(result, {"data": "value"})
        mock_get.assert_called_once_with("https://api.example.com/data")
```


### 6. Keep tests fast

```python
# ✓ Good: Fast tests (< 100ms)
def test_simple_calculation(self):
    self.assertEqual(4, add(2, 2))

# ✗ Bad: Slow tests
def test_slow_operation(self):
    time.sleep(5)  # Don't do this!
    self.assertEqual(True, True)
```


### 7. Document complex tests

```python
def test_complex_discount_calculation(self):
    """
    Test bulk discount with coupon stacking:
    - Base price: $1000
    - Bulk discount (10+ items): 10%
    - Coupon "SAVE50": $50 off
    - Final price should be: $1000 * 0.90 - $50 = $850
    """
    cart = Cart()
    for i in range(10):
        cart.add_item("Laptop", price=100)
    
    result = cart.calculate_total(coupon="SAVE50")
    self.assertEqual(result, 850)
```


### 8. Use meaningful error messages

```python
# ✓ Good
self.assertEqual(
    actual_total,
    expected_total,
    msg=f"Total should be {expected_total} but got {actual_total}"
)

# ✗ Bad
self.assertEqual(actual_total, expected_total)
```


***

## Common Mistakes

### 1. Testing implementation, not behavior

```python
# ✗ Bad: Tests internal state
def test_counter(self):
    counter = Counter()
    counter.increment()
    self.assertEqual(counter._internal_count, 1)  # Tests implementation

# ✓ Good: Tests behavior
def test_counter(self):
    counter = Counter()
    counter.increment()
    self.assertEqual(counter.get_count(), 1)  # Tests behavior
```


### 2. Non-deterministic tests

```python
# ✗ Bad: Time-dependent
def test_timestamp(self):
    timestamp = generate_timestamp()
    self.assertEqual(timestamp, datetime.now())  # Fails if run 1 second later!

# ✓ Good: Fixed input
def test_timestamp(self):
    fixed_time = datetime(2026, 1, 1)
    timestamp = generate_timestamp(fixed_time)
    self.assertEqual(timestamp, fixed_time)
```


### 3. Test dependencies

```python
# ✗ Bad: Tests depend on each other
class TestUser:
    def test_create(self):
        self.user = User.create("Alice")
    
    def test_name(self):
        self.assertEqual(self.user.name, "Alice")  # Depends on test_create!

# ✓ Good: Independent tests
class TestUser:
    def test_create(self):
        user = User.create("Alice")
        self.assertEqual(user.name, "Alice")
    
    def test_name(self):
        user = User.create("Bob")
        self.assertEqual(user.name, "Bob")
```


### 4. Too many assertions

```python
# ✗ Bad: One test, many assertions
def test_user(self):
    user = User("Alice", 30, "alice@example.com")
    self.assertEqual(user.name, "Alice")
    self.assertEqual(user.age, 30)
    self.assertEqual(user.email, "alice@example.com")
    self.assertTrue(user.is_active)
    self.assertFalse(user.is_deleted)

# ✓ Good: One assertion per test
def test_user_name(self):
    user = User("Alice", 30, "alice@example.com")
    self.assertEqual(user.name, "Alice")

def test_user_age(self):
    user = User("Alice", 30, "alice@example.com")
    self.assertEqual(user.age, 30)

def test_user_email(self):
    user = User("Alice", 30, "alice@example.com")
    self.assertEqual(user.email, "alice@example.com")
```


### 5. Ignoring test failures

```python
# ✗ Bad: Silently ignoring
def test_important(self):
    try:
        self.assertEqual(calculate(), 42)
    except:
        pass  # Don't do this!

# ✓ Good: Let failures surface
def test_important(self):
    self.assertEqual(calculate(), 42)
```


### 6. Testing private methods directly

```python
# ✗ Bad: Testing private method
def _calculate(self, x, y):
    return x + y

def test_calculate(self):
    self.assertEqual(self._calculate(2, 3), 5)  # Don't test private methods

# ✓ Good: Test public API
def test_public_calculate(self):
    self.calculate(2, 3)  # Use public method
    self.assertEqual(self.result, 5)
```


### 7. Over-mocking

```python
# ✗ Bad: Mocking everything
@patch("module.ClassA")
@patch("module.ClassB")
@patch("module.ClassC")
def test_something(self, mock_a, mock_b, mock_c):
    # Nothing is real, tests don't validate anything
    ...

# ✓ Good: Mock only external dependencies
@patch("requests.get")  # Mock only API call
def test_something(self, mock_get):
    # Rest is real code
    ...
```


### 8. Not testing edge cases

```python
# ✗ Bad: Only testing normal cases
def test_add(self):
    self.assertEqual(5, add(2, 3))

# ✓ Good: Including edge cases
def test_add(self):
    self.assertEqual(5, add(2, 3))  # Normal
    self.assertEqual(0, add(0, 0))  # Zero
    self.assertEqual(-5, add(-2, -3))  # Negative
    self.assertEqual(0, add(-2, 2))  # Cancel out
```


***

## Exercises

### Exercise 1: Basic Unit Tests

Write unittests for this function:

```python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)
```

**Requirements**:

- Test normal cases (2, 3, 5)
- Test edge cases (0, 1)
- Test exception for negative input

<details>
<summary>Solution</summary>

```python
import unittest

def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

class TestFactorial(unittest.TestCase):
    def test_factorial_2(self):
        self.assertEqual(2, factorial(2))
    
    def test_factorial_3(self):
        self.assertEqual(6, factorial(3))
    
    def test_factorial_5(self):
        self.assertEqual(120, factorial(5))
    
    def test_factorial_zero(self):
        self.assertEqual(1, factorial(0))
    
    def test_factorial_one(self):
        self.assertEqual(1, factorial(1))
    
    def test_factorial_negative(self):
        with self.assertRaises(ValueError):
            factorial(-1)

if __name__ == "__main__":
    unittest.main()
```

</details>

### Exercise 2: Class Tests

Write unittests for this class:

```python
class BankAccount:
    def __init__(self, balance=0):
        self.balance = balance
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self.balance += amount
    
    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        if amount > self.balance:
            raise ValueError("Insufficient balance")
        self.balance -= amount
    
    def get_balance(self):
        return self.balance
```

**Requirements**:

- Test deposit (normal, edge cases)
- Test withdraw (normal, insufficient balance)
- Test exception cases

<details>
<summary>Solution</summary>

```python
import unittest

class BankAccount:
    def __init__(self, balance=0):
        self.balance = balance
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self.balance += amount
    
    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        if amount > self.balance:
            raise ValueError("Insufficient balance")
        self.balance -= amount
    
    def get_balance(self):
        return self.balance

class TestBankAccount(unittest.TestCase):
    def test_initial_balance(self):
        account = BankAccount()
        self.assertEqual(0, account.get_balance())
    
    def test_initial_balance_custom(self):
        account = BankAccount(100)
        self.assertEqual(100, account.get_balance())
    
    def test_deposit(self):
        account = BankAccount(100)
        account.deposit(50)
        self.assertEqual(150, account.get_balance())
    
    def test_deposit_multiple(self):
        account = BankAccount(0)
        account.deposit(100)
        account.deposit(50)
        account.deposit(25)
        self.assertEqual(175, account.get_balance())
    
    def test_withdraw(self):
        account = BankAccount(100)
        account.withdraw(30)
        self.assertEqual(70, account.get_balance())
    
    def test_withdraw_full(self):
        account = BankAccount(100)
        account.withdraw(100)
        self.assertEqual(0, account.get_balance())
    
    def test_withdraw_insufficient_balance(self):
        account = BankAccount(50)
        with self.assertRaises(ValueError):
            account.withdraw(100)
    
    def test_deposit_zero(self):
        account = BankAccount(100)
        with self.assertRaises(ValueError):
            account.deposit(0)
    
    def test_deposit_negative(self):
        account = BankAccount(100)
        with self.assertRaises(ValueError):
            account.deposit(-10)
    
    def test_withdraw_zero(self):
        account = BankAccount(100)
        with self.assertRaises(ValueError):
            account.withdraw(0)
    
    def test_withdraw_negative(self):
        account = BankAccount(100)
        with self.assertRaises(ValueError):
            account.withdraw(-10)

if __name__ == "__main__":
    unittest.main()
```

</details>

### Exercise 3: Fixtures

Rewrite these tests to use `setUp` and `tearDown`:

```python
def test_add_user():
    db = Database()
    db.connect()
    db.create_table("users")
    db.add_user("Alice")
    assert db.count_users() == 1
    db.disconnect()

def test_get_user():
    db = Database()
    db.connect()
    db.create_table("users")
    db.add_user("Bob")
    user = db.get_user("Bob")
    assert user.name == "Bob"
    db.disconnect()
```

<details>
<summary>Solution</summary>

```python
import unittest

class TestDatabase(unittest.TestCase):
    def setUp(self):
        self.db = Database()
        self.db.connect()
        self.db.create_table("users")
    
    def tearDown(self):
        self.db.disconnect()
    
    def test_add_user(self):
        self.db.add_user("Alice")
        self.assertEqual(self.db.count_users(), 1)
    
    def test_get_user(self):
        self.db.add_user("Bob")
        user = self.db.get_user("Bob")
        self.assertEqual(user.name, "Bob")

if __name__ == "__main__":
    unittest.main()
```

</details>

### Exercise 4: Mocking

Write a test that mocks an API call:

```python
import requests

def get_user_data(user_id):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    return response.json()
```

<details>
<summary>Solution</summary>

```python
import unittest
from unittest.mock import patch, MagicMock
import requests

def get_user_data(user_id):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    return response.json()

class TestGetUserData(unittest.TestCase):
    @patch("requests.get")
    def test_get_user_data(self, mock_get):
        # Setup mock
        mock_response = MagicMock()
        mock_response.json.return_value = {"id": 1, "name": "Alice", "email": "alice@example.com"}
        mock_get.return_value = mock_response
        
        # Call function
        result = get_user_data(1)
        
        # Assert
        self.assertEqual(result["name"], "Alice")
        self.assertEqual(result["email"], "alice@example.com")
        mock_get.assert_called_once_with("https://api.example.com/users/1")

if __name__ == "__main__":
    unittest.main()
```

</details>

***

## Interview Questions

### Beginner Questions

1. **What is software testing and why is it important?**
    - Expected: Definition, reliability, maintainability, early bug detection
2. **Explain the Testing Pyramid**
    - Expected: Unit (70%), Integration (20%), E2E (10%), trade-offs
3. **What's the difference between unit and integration testing?**
    - Expected: Isolation vs. interactions, speed, scope
4. **What are fixtures in unittest?**
    - Expected: `setUp`, `tearDown`, `setUpClass`, `tearDownClass`
5. **How do you run unittest tests?**
    - Expected: `unittest.main()`, `python -m unittest`, discovery

### Intermediate Questions

6. **What are deterministic tests and why do they matter?**
    - Expected: Same result every time, no time/random/external dependencies
7. **Explain Arrange-Act-Assert pattern**
    - Expected: Setup, action, verification phases
8. **How do you skip tests in unittest?**
    - Expected: `@skip`, `@skipIf`, `@skipUnless`, `self.skipTest()`
9. **What is `assertRaises` and how do you use it?**
    - Expected: Verify exceptions, `with self.assertRaises()` syntax
10. **How do you mock external dependencies?**
    - Expected: `unittest.mock.patch`, `MagicMock`, when to mock

### Advanced Questions

11. **What are expected failures and when would you use them?**
    - Expected: `@expectedFailure`, known bugs, pending fixes
12. **How do you organize large test suites?**
    - Expected: `TestSuite`, `TestLoader`, grouping, custom runners
13. **What's the difference between `setUp` and `setUpClass`?**
    - Expected: Per-test vs. once-per-class, execution frequency
14. **How do you handle non-deterministic tests?**
    - Expected: Seed random, fix time, mock external state
15. **Explain test independence and how to achieve it**
    - Expected: No dependencies, fresh state per test, no shared state

### Code Review Questions

16. **Find bugs in this test:**
```python
def test_add(self):
    self.assertEqual(5, add(2, 3))
    self.assertEqual(0, add(0, 0))
    self.assertEqual(-5, add(-2, -3))
```

- Expected: Multiple assertions, should be separate tests

17. **What's wrong with this test?**
```python
def test_timestamp(self):
    timestamp = generate_timestamp()
    self.assertEqual(timestamp, datetime.now())
```

- Expected: Non-deterministic, will fail if run even 1 second later

18. **Improve this test:**
```python
def test_user(self):
    user = User("Alice", 30)
    self.assertEqual(user.name, "Alice")
    self.assertEqual(user.age, 30)
```

- Expected: Separate tests for name and age, add edge cases


### Scenario Questions

19. **You have a slow test suite (30 minutes). How do you optimize it?**
    - Expected: Parallel execution, mock slow dependencies, split suites, remove unnecessary tests
20. **A test passes locally but fails in CI. What do you check?**
    - Expected: Environment differences, random seeds, time zones, external services, test order
21. **How do you test code that uses a database?**
    - Expected: Mock DB, use test DB, fixtures, rollback transactions, isolation
22. **When would you use `@expectedFailure`?**
    - Expected: Known bugs, in-progress features, tracking broken tests
23. **How do you ensure test coverage without over-testing?**
    - Expected: Cover edge cases, test behavior not implementation, avoid testing trivial code

***

## Summary

This guide covered **Python Testing Fundamentals and the unittest framework**:

### Key Concepts Learned

| Topic | Takeaway |
| :-- | :-- |
| **Testing Basics** | Testing ensures reliability, catch bugs early, reduces cost |
| **Testing Pyramid** | 70% unit, 20% integration, 10% E2E tests |
| **Test Design** | Arrange-Act-Assert, Given-When-Then, independence, determinism |
| **unittest** | Built-in framework, class-based, rich assertions |
| **Assertions** | `assertEqual`, `assertTrue`, `assertRaises`, `assertIn`, etc. |
| **Fixtures** | `setUp/tearDown` (per-test), `setUpClass/tearDownClass` (per-class) |
| **Skipping** | `@skip`, `@skipIf`, `@skipUnless`, `self.skipTest()` |
| **Expected Failures** | `@expectedFailure` for known bugs |
| **Best Practices** | One assertion per test, edge cases, meaningful names, mock external deps |
| **Common Mistakes** | Non-deterministic tests, test dependencies, over-mocking |

### Next Steps

- **Part 2**: `pytest` framework (more powerful, modern alternative)
- **Part 3**: Mocking and dependency injection
- **Part 4**: Test coverage and CI integration


### Quick Reference

```python
import unittest

class TestExample(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        pass  # Once before all tests
    
    def setUp(self):
        pass  # Before each test
    
    def test_example(self):
        self.assertEqual(1 + 1, 2)
        self.assertTrue(True)
        with self.assertRaises(ValueError):
            int("invalid")
    
    def tearDown(self):
        pass  # After each test
    
    @classmethod
    def tearDownClass(cls):
        pass  # Once after all tests

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

**Run tests**: `python -m unittest -v test_file.py`

***

*Guide complete. Ready for Part 2: pytest Framework!*

