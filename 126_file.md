<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Testing — Part 2: pytest

## Table of Contents

1. [Introduction to pytest](#introduction-to-pytest)
2. [Test Discovery](#test-discovery)
3. [Writing Tests](#writing-tests)
4. [Assertions](#assertions)
5. [Fixtures](#fixtures)
6. [Fixture Dependency Injection](#fixture-dependency-injection)
7. [Parameterization](#parameterization)
8. [Marks](#marks)
9. [Temporary Files](#temporary-files)
10. [Capturing Output](#capturing-output)
11. [Configuration](#configuration)
12. [Plugins](#plugins)
13. [Large Test Suites](#large-test-suites)
14. [Best Practices](#best-practices)
15. [Exercises](#exercises)
16. [Interview Questions](#interview-questions)
17. [Summary](#summary)

***

## Introduction to pytest

### Why pytest?

pytest is a mature, full-featured Python testing tool that helps you write smaller, faster tests. It has evolved into the most popular testing framework in the Python ecosystem.

**Key reasons to choose pytest:**

- **Simpler syntax**: No need for `unittest.TestCase` classes or `assertMethod()` calls
- **Automatic test discovery**: Finds tests without explicit configuration
- **Rich fixture system**: Powerful dependency injection for test setup/teardown
- **Parameterization**: Run the same test with multiple inputs easily
- **Extensible plugin architecture**: Hundreds of plugins available
- **Detailed test output**: Clear failure messages with assertion rewriting


### Advantages over unittest

| Feature | unittest | pytest |
| :-- | :-- | :-- |
| **Syntax** | Requires `TestCase` classes, `assertEqual()` methods | Plain Python functions, `assert` statements |
| **Test Discovery** | Manual specification often needed | Automatic by default |
| **Setup/Teardown** | `setUp()`, `tearDown()` methods | Fixtures with `@pytest.fixture` |
| **Parameterization** | Complex `subTest()` or manual loops | Simple `@pytest.mark.parametrize` |
| **Assertion Messages** | Basic error messages | Rewritten assertions with diff output |
| **Flexibility** | Strict class-based structure | Functions, classes, methods all work |
| **Backward Compatibility** | N/A | Can run unittest tests |

**Example comparison:**

```python
# unittest style
import unittest

class TestAddition(unittest.TestCase):
    def setUp(self):
        self.value = 5
    
    def test_add(self):
        self.assertEqual(self.value + 3, 8)

# pytest style
def test_add():
    value = 5
    assert value + 3 == 8
```

The pytest version is cleaner, more readable, and requires less boilerplate .

***

## Test Discovery

pytest automatically discovers tests using these conventions:

### Discovery Rules

- **Files**: `test_*.py` or `*_test.py`
- **Classes**: `Test*` (must not have `__init__`)
- **Functions**: `test_*`
- **Methods**: `test_*` inside `Test*` classes

```bash
# Run tests in current directory
pytest

# Run specific test file
pytest test_module.py

# Run specific test function
pytest test_module.py::test_function

# Run tests in directory
pytest tests/

# verbose output
pytest -v

# show short test summary
pytest -q
```


### Example Test Structure

```python
# test_calculator.py
def test_add():
    assert add(2, 3) == 5

def test_subtract():
    assert subtract(10, 4) == 6

class TestCalculator:
    def test_multiply(self):
        assert multiply(3, 7) == 21
    
    def test_divide(self):
        assert divide(20, 4) == 5
```

pytest will discover all four tests automatically .

***

## Writing Tests

### Basic Test Structure

Tests are simple Python functions or methods:

```python
def test_simple():
    assert True

def test_with_parameters(value):
    assert value > 0
```


### Test Functions

```python
# test_string.py
def test_upper():
    assert "hello".upper() == "HELLO"

def test_is_upper():
    assert "HELLO".isupper() == True
    assert "Hello".isupper() == False

def test_split():
    s = "hello world"
    assert s.split() == ["hello", "world"]
    
    # Test with wrong separator
    with pytest.raises(TypeError):
        s.split(2)
```


### Test Classes

```python
# test_user.py
class TestUser:
    def test_user_creation(self):
        user = User(name="Alice")
        assert user.name == "Alice"
    
    def test_user_email(self):
        user = User(name="Bob", email="bob@example.com")
        assert user.email == "bob@example.com"
    
    def test_user_invalid_email(self):
        with pytest.raises(ValueError):
            User(name="Charlie", email="invalid")
```


### Test Methods with Setup

```python
# test_database.py
class TestDatabase:
    def setup_method(self, method):
        """Setup before each test method"""
        self.db = Database()
        self.db.connect()
    
    def teardown_method(self, method):
        """Cleanup after each test method"""
        self.db.disconnect()
    
    def test_insert(self):
        self.db.insert("users", {"name": "Alice"})
        assert self.db.count("users") == 1
    
    def test_delete(self):
        self.db.insert("users", {"name": "Bob"})
        self.db.delete("users", {"name": "Bob"})
        assert self.db.count("users") == 0
```


***

## Assertions

### Assertion Rewriting

pytest rewrites assertion statements to provide detailed failure messages:

```python
def test_list_equality():
    expected = [1, 2, 3, 4, 5]
    actual = [1, 2, 3, 5, 5]
    assert expected == actual
```

**Output when failing:**

```
E       assert [1, 2, 3, 4, 5] == [1, 2, 3, 5, 5]
E         At index 3 diff: 4 != 5
E         Left contains one more item: 5
E         Full diff:
E           [
E               1,
E               2,
E               3,
E         -     4,
E               5,
E         +     5,
E           ]
```

The assertion rewrite shows exactly where the difference occurs .

### Custom Messages

Add custom messages to assertions:

```python
def test_age_validation():
    age = -5
    assert age >= 0, f"Age must be non-negative, got {age}"

def test_password_length():
    password = "abc"
    assert len(password) >= 8, (
        f"Password too short: {len(password)} chars, "
        f"minimum is 8"
    )
```


### Assertion Helpers

```python
import pytest

def test_close_values():
    a = 0.333333333
    b = 1/3
    assert abs(a - b) < 0.0001

def test_nearby():
    assert pytest.approx(0.333333333) == 1/3

def test_approx_with_error():
    assert 1/3 == pytest.approx(0.3333, rel=1e-4)
```

`pytest.approx()` is ideal for floating-point comparisons .

### Asserting Exceptions

```python
def test_division_by_zero():
    with pytest.raises(ZeroDivisionError):
        1 / 0

def test_exception_with_message():
    with pytest.raises(ValueError, match="invalid value"):
        int("not_a_number")

def test_exception_details():
    with pytest.raises(ValueError) as exc_info:
        int("invalid")
    
    assert exc_info.type is ValueError
    assert "invalid" in str(exc_info.value)
```


***

## Fixtures

Fixtures are the heart of pytest, providing a flexible way to share setup and teardown code.

### Basic Fixture

```python
import pytest

@pytest.fixture
def sample_data():
    return [1, 2, 3, 4, 5]

def test_data_length(sample_data):
    assert len(sample_data) == 5

def test_data_sum(sample_data):
    assert sum(sample_data) == 15
```


### Fixture Scope

Fixtures have different scopes that control how often they're executed:

#### Function Scope (default)

```python
@pytest.fixture
def function_fixture():
    print("Setup once per test")
    return "value"

def test_one(function_fixture):
    assert function_fixture == "value"

def test_two(function_fixture):
    assert function_fixture == "value"
# Output: "Setup once per test" appears twice
```


#### Class Scope

```python
@pytest.fixture(scope="class")
def class_fixture():
    print("Setup once per class")
    return {"class_data": True}

class TestClassFixtures:
    def test_one(self, class_fixture):
        assert class_fixture["class_data"] is True
    
    def test_two(self, class_fixture):
        assert class_fixture["class_data"] is True
# Output: "Setup once per class" appears once
```


#### Module Scope

```python
@pytest.fixture(scope="module")
def module_fixture():
    print("Setup once per module")
    return [1, 2, 3]

def test_one(module_fixture):
    assert len(module_fixture) == 3

def test_two(module_fixture):
    assert sum(module_fixture) == 6
# Output: "Setup once per module" appears once
```


#### Session Scope

```python
@pytest.fixture(scope="session")
def session_fixture():
    print("Setup once per test session")
    return {"session": "data"}

def test_one(session_fixture):
    assert session_fixture["session"] == "data"

# In another test file:
def test_two(session_fixture):
    assert session_fixture["session"] == "data"
# Output: "Setup once per session" appears once across all files
```


### Fixture with Setup and Teardown

```python
@pytest.fixture
def database_connection():
    # Setup
    db = Database()
    db.connect()
    db.create_tables()
    
    yield db  # Provide fixture value
    
    # Teardown
    db.drop_tables()
    db.disconnect()

def test_insert(database_connection):
    database_connection.insert("users", {"name": "Alice"})
    assert database_connection.count("users") == 1

def test_query(database_connection):
    database_connection.insert("users", {"name": "Bob"})
    users = database_connection.query("users")
    assert len(users) == 1
```

Using `yield` instead of `return` allows cleanup code after the test .

### Autouse Fixtures

```python
@pytest.fixture(autouse=True)
def logging_fixture():
    """Automatically used in all tests"""
    log_handler = setup_logging()
    yield log_handler
    cleanup_logging(log_handler)

def test_one():
    # logging_fixture is automatically available
    assert True

def test_two():
    # No need to explicitly request it
    assert True
```


### Fixture with Parameters

```python
@pytest.fixture(params=["debug", "release"])
def build_mode(request):
    mode = request.param
    return configure_build(mode)

def test_build(build_mode):
    assert build_mode is not None
```


***

## Fixture Dependency Injection

Fixtures can depend on other fixtures:

```python
@pytest.fixture
def config():
    return {
        "database": "postgres",
        "host": "localhost",
        "port": 5432
    }

@pytest.fixture
def database(config):
    db = Database(config["database"])
    db.connect(config["host"], config["port"])
    yield db
    db.disconnect()

@pytest.fixture
def test_data(database):
    database.insert("users", {"name": "Alice"})
    database.insert("users", {"name": "Bob"})
    return database.query("users")

def test_user_count(test_data):
    assert len(test_data) == 2

def test_user_names(test_data):
    names = [user["name"] for user in test_data]
    assert "Alice" in names
    assert "Bob" in names
```

pytest automatically resolves the dependency chain: `test_user_count` → `test_data` → `database` → `config` .

### Factory Fixtures

```python
@pytest.fixture
def user_factory():
    def create_user(name, email=None):
        user = User(name=name)
        if email:
            user.email = email
        return user
    return create_user

def test_simple_user(user_factory):
    user = user_factory("Alice")
    assert user.name == "Alice"
    assert user.email is None

def test_user_with_email(user_factory):
    user = user_factory("Bob", "bob@example.com")
    assert user.name == "Bob"
    assert user.email == "bob@example.com"
```


***

## Parameterization

### Basic parametrize

```python
import pytest

@pytest.mark.parametrize("input,expected", [
    (2, 4),
    (3, 9),
    (4, 16),
    (5, 25),
])
def test_square(input, expected):
    assert input ** 2 == expected
```

This runs the test 4 times with different inputs .

### Multiple Parameters

```python
@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (5, 7, 12),
    (10, 20, 30),
    (-1, 1, 0),
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```


### Parametrize with Names

```python
@pytest.mark.parametrize(
    "test_input,test_expected",
    [
        ("2+2", 4),
        ("2+3", 5),
        ("2*2", 4),
        ("2**3", 8),
    ],
    ids=["add_1", "add_2", "multiply", "power"]
)
def test_expression(test_input, test_expected):
    assert eval(test_input) == test_expected
```

Test output shows IDs: `test_expression[add_1]`, `test_expression[multiply]`, etc.

### Nested Parametrize

```python
@pytest.mark.parametrize("x", [1, 2, 3])
@pytest.mark.parametrize("y", [4, 5])
def test_nested(x, y):
    assert x + y > 0
```

Creates 6 test cases: (1,4), (1,5), (2,4), (2,5), (3,4), (3,5).

### Parametrize with outside data

```python
testdata = [
    ("valid_email@example.com", True),
    ("invalid@", False),
    ("no_dot@mail", False),
]

@pytest.mark.parametrize("email,is_valid", testdata)
def test_email_validation(email, is_valid):
    assert validate_email(email) == is_valid
```


***

## Marks

Marks annotate tests for special behavior.

### skip

```python
import pytest

@pytest.mark.skip
def test_always_skipped():
    assert False  # Won't run

@pytest.mark.skip(reason="Not implemented yet")
def test_skipped_with_reason():
    assert True
```


### skipif

```python
@pytest.mark.skipif(True, reason="Condition is true")
def test_skipif_true():
    assert False

@pytest.mark.skipif(False, reason="Condition is false")
def test_skipif_false():
    assert True  # Will run

@pytest.mark.skipif(sys.platform == "win32", reason="Not on Windows")
def test_platform_specific():
    assert True
```


### xfail

```python
@pytest.mark.xfail
def test_known_failure():
    assert False  # Expected to fail

@pytest.mark.xfail(reason="Bug #1234 not fixed")
def test_xfail_with_reason():
    result = broken_function()
    assert result == expected

def test_xfail_condition(x):
    pytest.xfail("Expected failure")
    assert True
```


### Custom Markers

Define custom markers in `pytest.ini`:

```ini
# pytest.ini
[pytest]
markers =
    slow: marks tests as slow
    integration: marks integration tests
    api: marks API tests
```

Use markers:

```python
import pytest

@pytest.mark.slow
def test_slow_operation():
    time.sleep(5)
    assert True

@pytest.mark.integration
@pytest.mark.api
def test_api_integration():
    response = api.call()
    assert response.status == 200
```

Run specific markers:

```bash
# Run only slow tests
pytest -m slow

# Run only integration tests
pytest -m integration

# Exclude slow tests
pytest -m "not slow"

# Run both api and integration
pytest -m "api and integration"
```


***

## Temporary Files

pytest provides `tmp_path` fixture for temporary files:

```python
import pytest

def test_write_file(tmp_path):
    p = tmp_path / "output.txt"
    p.write_text("Hello")
    
    assert p.exists()
    assert p.read_text() == "Hello"

def test_read_file(tmp_path):
    p = tmp_path / "input.txt"
    p.write_text("Test data")
    
    content = p.read_text()
    assert content == "Test data"

def test_directory(tmp_path):
    dir = tmp_path / "subdir"
    dir.mkdir()
    
    file = dir / "file.txt"
    file.write_text("In subdir")
    
    assert file.exists()
```

`tmp_path` is a `pathlib.Path` object, unique per test, automatically cleaned up .

### Using tempfile Module

```python
import tempfile

def test_tempfile():
    with tempfile.NamedTemporaryFile(mode='w+', delete=False) as f:
        f.write("Temp data")
        temp_name = f.name
    
    # Read and verify
    with open(temp_name, 'r') as f:
        assert f.read() == "Temp data"
    
    # Cleanup
    import os
    os.remove(temp_name)
```


***

## Capturing Output

### Capturing stdout/stderr

```python
import pytest

def test_stdout():
    print("This goes to capture")
    assert True

def test_capture(capfd):
    capfd.write_out("Output 1")
    capfd.write_err("Error 1")
    
    out, err = capfd.readouterr()
    assert "Output 1" in out
    assert "Error 1" in err

def test_print_capture(capsys):
    print("Captured output")
    import sys
    sys.stderr.write("Captured error\n")
    
    out, err = capsys.readouterr()
    assert "Captured output" in out
    assert "Captured error" in err
```


### Disable Capture

```python
def test_with_print():
    print("Always visible")
    assert True

# Run with: pytest -s (disable capture)
```


### Asserting Output

```python
def test_function_output():
    result = function_with_print()
    assert result == "expected"

def test_captured_output(capfd):
    captured = run_function_that_prints()
    out, err = capfd.readouterr()
    
    assert "Expected output" in out
    assert "No errors" not in err
```


### Temporary File Capture

```python
def test_file_output(tmp_path, capfd):
    output_file = tmp_path / "result.txt"
    write_to_file(output_file)
    
    out, err = capfd.readouterr()
    assert output_file.read_text() == "Expected content"
```


***

## Configuration

### pytest.ini

```ini
# pytest.ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = -v --tb=short
markers =
    slow: marks tests as slow
    integration: marks integration tests
filterwarnings =
    ignore::DeprecationWarning
    error::RuntimeWarning
```


### pyproject.toml

```toml
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests", "integration"]
python_files = ["test_*.py", "*_test.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "-v",
    "--tb=short",
    "--strict-markers"
]
markers = [
    "slow: marks tests as slow",
    "integration: marks integration tests",
    "api: marks API tests"
]
filterwarnings = [
    "ignore::DeprecationWarning",
    "error::RuntimeWarning"
]
cache_dir = ".pytest_cache"
```


### Common Options

```bash
# Verbosity
pytest -v              # verbose
pytest -vv             # more verbose
pytest -q              # quiet

# Traceback
pytest --tb=short      # short traceback
pytest --tb=long       # long traceback
pytest --tb=no         # no traceback

# Test selection
pytest tests/          # specific directory
pytest test_one.py     # specific file
pytest test_one.py::test_func  # specific test
pytest -k "add"        # keyword match
pytest -m slow         # marker match

# Output
pytest -s              # disable capture, show prints
pytest --color=yes     # enable colors
pytest --html=report.html  # HTML report

# Coverage
pytest --cov=module    # run with coverage
pytest --cov-report=html

# Parallel
pytest -n auto         # parallel execution
```


***

## Plugins

### Plugin Architecture

pytest's plugin system is highly extensible:

```python
# Custom plugin
def pytest_addoption(parser):
    parser.addoption("--myoption", action="store", default="value")

def pytest_configure(config):
    config.myoption = config.getoption("--myoption")

def pytest_collection_modifyitems(config, items):
    # Modify test collection
    pass
```


### Common Plugins

| Plugin | Purpose | Installation |
| :-- | :-- | :-- |
| `pytest-cov` | Coverage reporting | `pip install pytest-cov` |
| `pytest-xdist` | Parallel test execution | `pip install pytest-xdist` |
| `pytest-django` | Django testing | `pip install pytest-django` |
| `pytest-flask` | Flask testing | `pip install pytest-flask` |
| `pytest-asyncio` | Async test support | `pip install pytest-asyncio` |
| `pytest-mock` | Mocking support | `pip install pytest-mock` |
| `pytest-randomly` | Random test order | `pip install pytest-randomly` |
| `pytest-timeout` | Test timeouts | `pip install pytest-timeout` |

### pytest-cov Example

```bash
# Install
pip install pytest-cov

# Run with coverage
pytest --cov=module --cov-report=html

# View report
coverage report
coverage html
```

```python
# test_module.py
def test_with_coverage():
    result = module.function()
    assert result is not None
```


### pytest-asyncio Example

```python
import pytest
import asyncio

@pytest.mark.asyncio
async def test_async_function():
    result = await async_function()
    assert result is not None

@pytest.mark.asyncio
async def test_async_with_fixture(aiohttp_client):
    app = create_app()
    client = await aiohttp_client(app)
    
    resp = await client.get('/api')
    assert resp.status == 200
```


### pytest-mock Example

```python
def test_with_mock(mocker):
    mock_func = mocker.patch('module.function')
    mock_func.return_value = "mocked"
    
    result = module.function()
    assert result == "mocked"
    mock_func.assert_called_once()
```


***

## Large Test Suites

### Organizing Tests

```
tests/
    __init__.py
    unit/
        test_models.py
        test_services.py
        test_utils.py
    integration/
        test_api.py
        test_database.py
    conftest.py
    fixtures/
        __init__.py
        user_fixtures.py
        data_fixtures.py
```


### conftest.py

Shared fixtures and configuration:

```python
# tests/conftest.py
import pytest

@pytest.fixture(scope="session")
def db_config():
    return {
        "host": "localhost",
        "port": 5432,
        "database": "test_db"
    }

@pytest.fixture
def db_client(db_config):
    client = DatabaseClient(db_config)
    client.connect()
    yield client
    client.disconnect()

@pytest.fixture
def sample_user(db_client):
    user = {"name": "Alice", "email": "alice@example.com"}
    db_client.insert("users", user)
    return user
```


### Parallel Execution

```bash
# Install pytest-xdist
pip install pytest-xdist

# Run tests in parallel
pytest -n auto          # Use all CPUs
pytest -n 4             # Use 4 workers
pytest -n logical       # Logical CPUs
pytest -n physical      # Physical CPUs
```


### Test skipping for large suites

```python
@pytest.mark.skipif(
    not os.environ.get("RUN_SLOW_TESTS"),
    reason="Slow tests disabled by default"
)
def test_slow_operation():
    time.sleep(10)
    assert True

# Enable with: RUN_SLOW_TESTS=1 pytest
```


### Test grouping

```python
# tests/unit/test_core.py
class TestUserOperations:
    def test_create_user(self):
        pass
    
    def test_update_user(self):
        pass
    
    def test_delete_user(self):
        pass

class TestDatabaseOperations:
    def test_connect(self):
        pass
    
    def test_query(self):
        pass
```

Run specific groups:

```bash
pytest -k "TestUserOperations"
pytest tests/unit/test_core.py::TestUserOperations
```


***

## Best Practices

### 1. One assertion per test

```python
# Good
def test_user_name():
    user = User("Alice")
    assert user.name == "Alice"

def test_user_email():
    user = User("Bob", "bob@example.com")
    assert user.email == "bob@example.com"

# Bad
def test_user():
    user = User("Alice", "alice@example.com")
    assert user.name == "Alice"
    assert user.email == "alice@example.com"
    assert user.id is not None
```


### 2. Clear test names

```python
# Good
def test_user_creation_with_valid_email():
    pass

def test_user_creation_rejects_invalid_email():
    pass

# Bad
def test1():
    pass

def test_user():
    pass
```


### 3. Use fixtures for setup

```python
# Good
@pytest.fixture
def authenticated_client():
    client = get_client()
    client.login("user", "password")
    return client

def test_authenticated_request(authenticated_client):
    response = authenticated_client.get("/api")
    assert response.status == 200

# Bad
def test_authenticated_request():
    client = get_client()
    client.login("user", "password")
    response = client.get("/api")
    assert response.status == 200
```


### 4. Test edge cases

```python
@pytest.mark.parametrize("input", [
    0,              # Edge: zero
    -1,             # Edge: negative
    10**6,          # Edge: large
    "",             # Edge: empty string
    [],             # Edge: empty list
    None,           # Edge: None
])
def test_edge_cases(input):
    result = process(input)
    assert result is not None
```


### 5. Avoid test dependencies

```python
# Bad - tests depend on each other
def test_create_user():
    user = create_user("Alice")
    assert user.id is not None
    global USER_ID
    USER_ID = user.id

def test_get_user():
    user = get_user(USER_ID)
    assert user.name == "Alice"

# Good - each test is independent
def test_create_and_get_user():
    user = create_user("Alice")
    assert user.id is not None
    retrieved = get_user(user.id)
    assert retrieved.name == "Alice"
```


### 6. Use meaningful assertions

```python
# Good
assert len(items) == 0
assert user.is_active is True
assert result in expected_values

# Less clear
assert items
assert user
assert result
```


### 7. Mock external dependencies

```python
def test_api_call(mocker):
    mock_response = mocker.Mock()
    mock_response.status = 200
    mock_response.json = lambda: {"data": "value"}
    
    mocker.patch("requests.get", return_value=mock_response)
    
    result = api.call()
    assert result["data"] == "value"
```


### 8. Keep tests fast

```python
# Good - fast test
def test_validation():
    assert validate("email") is True

# Bad - slow test
def test_slow_integration():
    time.sleep(30)
    result = external_api.call()
    assert result is not None
```

Mark slow tests:

```python
@pytest.mark.slow
def test_slow_integration():
    time.sleep(30)
    assert True
```


***

## Exercises

### Exercise 1: Basic Tests

Write tests for a simple calculator:

```python
# calculator.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError
    return a / b
```

**Your task:** Create `test_calculator.py` with tests for all functions, including edge cases.

### Exercise 2: Fixtures

Create fixtures for a User class:

```python
# user.py
class User:
    def __init__(self, name, email=None):
        self.name = name
        self.email = email
```

**Your task:**

1. Create a fixture that returns a User with name "Alice"
2. Create a fixture that returns a User with email
3. Write tests using these fixtures

### Exercise 3: Parameterization

```python
# validator.py
def is_positive(n):
    return n > 0

def is_even(n):
    return n % 2 == 0
```

**Your task:** Use `@pytest.mark.parametrize` to test both functions with multiple inputs (positive, negative, zero, even, odd).

### Exercise 4: Async Tests

```python
# async_api.py
import asyncio

async def fetch_data(url):
    await asyncio.sleep(0.1)
    return {"url": url, "status": 200}
```

**Your task:** Write async tests using `pytest-asyncio`.

### Exercise 5: Integration Tests

Create an integration test suite that:

1. Uses fixtures for database setup
2. Tests CRUD operations
3. Uses parameterization for multiple test cases
4. Marks tests as integration

***

## Interview Questions

### Q1: What are pytest fixtures and how do they work?

**Answer:** Fixtures are functions decorated with `@pytest.fixture` that provide setup/teardown code and data to tests. They work through dependency injection - tests request fixtures as parameters, and pytest automatically resolves and executes them. Fixtures support multiple scopes (function, class, module, session) and can depend on other fixtures.

### Q2: How does pytest's assertion rewriting work?

**Answer:** pytest rewrites `assert` statements at import time to capture the values being compared. When an assertion fails, it shows detailed diff output showing exactly where values differ, making failures easier to understand than standard Python assertion errors.

### Q3: Compare pytest and unittest. When would you choose each?

**Answer:**

- **pytest**: Better for new projects, simpler syntax, powerful fixtures, easier parameterization, better failure messages
- **unittest**: Required for legacy code, part of standard library, strict class-based structure, better for teams familiar with Java-style testing

Choose pytest for most modern Python projects. Choose unittest for legacy code or when standard library-only is required.

### Q4: How do you run tests in parallel with pytest?

**Answer:** Use `pytest-xdist` plugin with `-n` option:

```bash
pytest -n auto    # Use all CPUs
pytest -n 4       # Use 4 workers
```


### Q5: What is the difference between `@pytest.mark.skip` and `@pytest.mark.xfail`?

**Answer:**

- **skip**: Test is not run at all, marked as skipped
- **xfail**: Test is run but expected to fail; if it passes, it's marked as XPASS (unexpected pass)


### Q6: How do you handle database testing in pytest?

**Answer:** Use fixtures with setup/teardown:

```python
@pytest.fixture
def db_client():
    client = Database()
    client.connect()
    client.create_tables()
    yield client
    client.drop_tables()
    client.disconnect()
```

Use `tmp_path` for temporary test databases, and mark database tests as integration.

### Q7: What are custom markers and how do you use them?

**Answer:** Custom markers annotate tests for categorization. Define in `pytest.ini`:

```ini
markers =
    slow: marks tests as slow
```

Use: `@pytest.mark.slow`

Run: `pytest -m slow`

### Q8: How do you test async code with pytest?

**Answer:** Use `pytest-asyncio` plugin:

```python
@pytest.mark.asyncio
async def test_async():
    result = await async_function()
    assert result is not None
```


### Q9: What is `conftest.py` and when should you use it?

**Answer:** `conftest.py` is a special pytest file for shared fixtures, configuration, and hooks. Use it to:

- Define fixtures shared across test modules
- Configure pytest options
- Add custom plugins

Place in test root directory or specific test directories.

### Q10: How do you measure test coverage with pytest?

**Answer:** Use `pytest-cov`:

```bash
pip install pytest-cov
pytest --cov=module --cov-report=html
```


***

## Summary

pytest is the most popular Python testing framework, offering:

- **Simple syntax**: Plain functions with `assert` statements instead of unittest's class-based approach
- **Automatic discovery**: Finds tests without configuration
- **Powerful fixtures**: Flexible setup/teardown with dependency injection
- **Parameterization**: Run tests with multiple inputs easily
- **Rich marking system**: Skip, xfail, and custom markers
- **Extensible plugins**: Hundreds of plugins for coverage, async, Django, etc.
- **Better failure messages**: Assertion rewriting with detailed diffs

Key concepts to master:

1. **Fixtures** - The heart of pytest for setup/teardown
2. **Parameterization** - Efficient testing with multiple inputs
3. **Marks** - Test categorization and control
4. **Configuration** - pytest.ini and pyproject.toml
5. **Plugins** - Extend pytest functionality

pytest can run unittest tests, making it a great choice for both new and legacy projects. Start with simple function tests, then gradually adopt fixtures, parameterization, and custom markers as your test suite grows.

