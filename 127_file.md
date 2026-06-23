<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Testing — Part 3: Mocking and Test Doubles

## Table of Contents

1. [Why Mocking Exists](#why-mocking-exists)
2. [Test Doubles](#test-doubles)
    - [Dummy](#dummy)
    - [Stub](#stub)
    - [Fake](#fake)
    - [Spy](#spy)
    - [Mock](#mock)
3. [unittest.mock](#unittestmock)
    - [Mock](#mock-1)
    - [MagicMock](#magicmock)
    - [AsyncMock](#asyncmock)
4. [Patching](#patching)
    - [patch](#patch)
    - [patch.object](#patchobject)
    - [patch.dict](#patchdict)
    - [patch.multiple](#patchmultiple)
5. [Side Effects](#side-effects)
6. [Return Values](#return-values)
7. [Call Verification](#call-verification)
8. [Mocking External APIs](#mocking-external-apis)
9. [Mocking Databases](#mocking-databases)
10. [Mocking File Systems](#mocking-file-systems)
11. [Mocking Time](#mocking-time)
12. [Dependency Injection](#dependency-injection)
13. [Anti-Patterns](#anti-patterns)
14. [Best Practices](#best-practices)
15. [Exercises](#exercises)
16. [Interview Questions](#interview-questions)
17. [Summary](#summary)

***

## Why Mocking Exists

Mocking exists to **isolate tests** from external dependencies that are:

- **Unpredictable**: External APIs may return different data or fail randomly
- **Slow**: Database queries, network calls, or file system operations slow down tests
- **Costly**: Some APIs charge per request (e.g., payment gateways, email services)
- **Non-deterministic**: Time-based logic or random number generation
- **Unavailable**: Services might be down during testing
- **Hard to setup**: Complex infrastructure like databases or message queues

Mocking allows you to test **one unit of code** without worrying about its dependencies, making tests **faster, more reliable, and easier to maintain** .

```python
# Without mocking - slow and unreliable
def test_process_payment():
    response = payment_api.charge(100)  # Real API call!
    assert response.success

# With mocking - fast and deterministic
def test_process_payment():
    mock_api = Mock()
    mock_api.charge.return_value = SuccessResponse()
    result = process_payment(mock_api, 100)
    assert result.success
```


***

## Test Doubles

Test doubles are objects that replace real components during testing. There are **five main types**:

### Dummy

**Purpose**: Placeholder object passed around but never actually used.

**Characteristics**:

- No implementation logic
- Never accessed during test
- Used to satisfy method signatures

```python
class DummyUser:
    """Dummy object - never actually used"""
    pass

def test_create_order():
    dummy_user = DummyUser()
    order = create_order(dummy_user, 100)
    assert order.total == 100
    # dummy_user is never accessed
```


### Stub

**Purpose**: Provides predefined responses to calls during testing.

**Characteristics**:

- Returns fixed or simple computed values
- Does not record calls
- Answers questions like "what would this return?"

```python
class StubDatabase:
    """Stub that returns predefined data"""
    
    def get_user(self, user_id):
        return {"id": user_id, "name": "Stub User"}
    
    def save(self, data):
        return True

def test_get_user_name():
    stub_db = StubDatabase()
    user = stub_db.get_user(123)
    assert user["name"] == "Stub User"
```


### Fake

**Purpose**: Lightweight real implementation with actual logic.

**Characteristics**:

- Has working implementation
- Not suitable for production (maybe slow or limited)
- Example: In-memory database instead of real SQL database

```python
class FakeEmailSender:
    """Fake implementation - stores emails in memory"""
    
    def __init__(self):
        self.sent_emails = []
    
    def send(self, to, subject, body):
        self.sent_emails.append({
            "to": to,
            "subject": subject,
            "body": body
        })
        return True

def test_send_email():
    fake_sender = FakeEmailSender()
    fake_sender.send("user@example.com", "Hello", "Body")
    
    assert len(fake_sender.sent_emails) == 1
    assert fake_sender.sent_emails[0]["to"] == "user@example.com"
```


### Spy

**Purpose**: Records how it was called for later verification.

**Characteristics**:

- Wraps real implementation
- Records call arguments and count
- Used to verify "was this called correctly?"

```python
class SpyLogger:
    """Spy that records all calls"""
    
    def __init__(self, real_logger):
        self.real_logger = real_logger
        self.calls = []
    
    def log(self, message, level="INFO"):
        self.calls.append({"message": message, "level": level})
        return self.real_logger.log(message, level)

def test_logging():
    real_logger = FileLogger()
    spy_logger = SpyLogger(real_logger)
    
    process_data(spy_logger)
    
    assert len(spy_logger.calls) == 3
    assert spy_logger.calls[0]["level"] == "INFO"
```


### Mock

**Purpose**: Pre-programmed with expectations about how it should be called.

**Characteristics**:

- Has expectations set before test
- Fails if expectations not met
- Verifies behavior, not just state
- Most sophisticated test double

```python
from unittest.mock import Mock

def test_api_call():
    mock_api = Mock()
    mock_api.charge.expected_calls = 1
    
    process_payment(mock_api, 100)
    
    mock_api.charge.assert_called_once()
    mock_api.charge.assert_called_with(100)
```

| Test Double | Returns Data? | Records Calls? | Has Expectations? | Real Implementation? |
| :-- | :-- | :-- | :-- | :-- |
| Dummy | ❌ | ❌ | ❌ | ❌ |
| Stub | ✅ | ❌ | ❌ | ❌ |
| Fake | ✅ | ❌ | ❌ | ✅ |
| Spy | ✅ | ✅ | ❌ | ✅ |
| Mock | ✅ | ✅ | ✅ | ❌ |


***

## unittest.mock

Python's standard library provides `unittest.mock` with powerful mocking capabilities.

### Mock

Basic mock object that records all calls and arguments.

```python
from unittest.mock import Mock

# Create a mock
mock = Mock()

# Configure return value
mock.return_value = 42
mock.calculate(5, 10)  # Returns 42

# Configure method return values
mock.api.get_user.return_value = {"id": 1, "name": "John"}
mock.api.get_user(1)  # Returns {"id": 1, "name": "John"}

# Verify calls
mock.calculate(5, 10)
mock.assert_called_once()

mock.api.get_user.assert_called_with(1)
```


### MagicMock

`MagicMock` extends `Mock` to support magic methods (`__str__`, `__iter__`, etc.).

```python
from unittest.mock import MagicMock

mock = MagicMock()

# Support magic methods
mock.__str__.return_value = "Magic Mock String"
str(mock)  # "Magic Mock String"

mock.__iter__.return_value = iter([1, 2, 3])
list(mock)  # [1, 2, 3]

mock.__getitem__.return_value = 100
mock[0]  # 100

# Attribute access works automatically
mock.any_attribute.return_value = "works"
mock.any_attribute()  # "works"
```


### AsyncMock

`AsyncMock` is for mocking async functions (Python 3.8+).

```python
from unittest.mock import AsyncMock
import asyncio

async def test_async_function():
    mock = AsyncMock()
    mock.return_value = "async result"
    
    result = await mock()
    assert result == "async result"
    
    # Configure async method
    mock.async_method.return_value = 42
    result = await mock.async_method()
    assert result == 42

# Run the test
asyncio.run(test_async_function())
```

```python
from unittest.mock import AsyncMock

async def fetch_data(url):
    """Real async function"""
    import aiohttp
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.text()

async def test_fetch_data():
    mock_session = AsyncMock()
    mock_response = AsyncMock()
    mock_response.text.return_value = "mocked data"
    mock_session.get.return_value.__aenter__.return_value = mock_response
    
    # Usage with patched session
    data = await fetch_data(mock_session, "https://example.com")
    assert data == "mocked data"
```


***

## Patching

Patching temporarily replaces objects in modules during tests.

### patch

`patch` replaces an object in a module namespace.

```python
from unittest.mock import patch
import requests

@patch('requests.get')
def test_fetch_with_patch(mock_get):
    mock_get.return_value.status_code = 200
    mock_get.return_value.json.return_value = {"data": "test"}
    
    result = fetch_data("https://example.com")
    
    mock_get.assert_called_with("https://example.com")
    assert result == {"data": "test"}

# Using patch as context manager
def test_fetch_with_context():
    with patch('requests.get') as mock_get:
        mock_get.return_value.status_code = 200
        mock_get.return_value.json.return_value = {"data": "test"}
        
        result = fetch_data("https://example.com")
        
        assert result == {"data": "test"}
```


### patch.object

Replaces an attribute on a class or instance.

```python
from unittest.mock import patch

class Database:
    def get_user(self, id):
        return {"id": id, "name": "Real User"}

class UserService:
    def __init__(self, db):
        self.db = db
    
    def get_username(self, id):
        user = self.db.get_user(id)
        return user["name"]

@patch.object(Database, 'get_user')
def test_get_username(mock_get_user):
    mock_get_user.return_value = {"id": 1, "name": "Mocked User"}
    
    service = UserService(Database())
    username = service.get_username(1)
    
    assert username == "Mocked User"
    mock_get_user.assert_called_with(1)

# Patch on instance
def test_instance_patch():
    db = Database()
    
    with patch.object(db, 'get_user') as mock_get:
        mock_get.return_value = {"id": 1, "name": "Instance Mock"}
        
        service = UserService(db)
        assert service.get_username(1) == "Instance Mock"
```


### patch.dict

Temporarily modifies dictionary values (like environment variables).

```python
from unittest.mock import patch
import os

@patch.dict('os.environ', {'API_KEY': 'test_key', 'DEBUG': 'true'})
def test_with_env_vars():
    assert os.environ['API_KEY'] == 'test_key'
    assert os.environ['DEBUG'] == 'true'
    
    result = process_with_env()
    assert result == "processed"

# Using as context manager
def test_env_context():
    with patch.dict(os.environ, {'API_URL': 'http://test.com'}):
        assert os.environ['API_URL'] == 'http://test.com'
        
        result = make_api_call()
        
    # Original value restored
    assert 'API_URL' not in os.environ or os.environ['API_URL'] != 'http://test.com'
```


### patch.multiple

Patch multiple objects in a single decorator.

```python
from unittest.mock import patch, MagicMock

@patch.multiple(
    'module.requests',
    get=MagicMock(),
    post=MagicMock()
)
def test_multiple_patches(mock_get, mock_post):
    mock_get.return_value.json.return_value = {"get": "data"}
    mock_post.return_value.json.return_value = {"post": "data"}
    
    get_result = fetch_get("https://example.com")
    post_result = fetch_post("https://example.com", {"data": 1})
    
    assert get_result == {"get": "data"}
    assert post_result == {"post": "data"}
    mock_get.assert_called()
    mock_post.assert_called()

# With return values
@patch.multiple(
    'module.Database',
    get_user=patch.return_value({"id": 1, "name": "User"}),
    save=patch.return_value(True)
)
def test_db_operations(mock_get_user, mock_save):
    user = Database.get_user(1)
    Database.save(user)
    
    assert user["name"] == "User"
    mock_get_user.assert_called_with(1)
    mock_save.assert_called()
```


***

## Side Effects

`side_effect` defines what happens when a mock is called (more complex than `return_value`).

```python
from unittest.mock import Mock

# Side effect as function
def mock_function(x):
    return x * 2

mock = Mock(side_effect=mock_function)
assert mock(5) == 10

# Side effect with exceptions
mock = Mock(side_effect=Exception("API failed"))
try:
    mock()
except Exception as e:
    assert str(e) == "API failed"

# Side effect as iterable (returns different values each call)
mock = Mock(side_effect=[1, 2, 3])
assert mock() == 1
assert mock() == 2
assert mock() == 3

# Side effect with class method
class Calculator:
    def add(self, a, b):
        return a + b

mock = Mock(side_effect=Calculator().add)
assert mock(5, 3) == 8
```

```python
from unittest.mock import Mock

# Conditional side effect
def conditional_side_effect(url):
    if url == "https://success.com":
        return {"status": "success"}
    elif url == "https://error.com":
        raise Exception("Server error")
    else:
        return {"status": "unknown"}

mock_request = Mock(side_effect=conditional_side_effect)

# Test success case
result = mock_request("https://success.com")
assert result == {"status": "success"}

# Test error case
try:
    mock_request("https://error.com")
except Exception as e:
    assert str(e) == "Server error"
```

```python
from unittest.mock import Mock

# Side effect that tracks calls
call_count = 0

def counting_side_effect():
    call_count += 1
    return f"Called {call_count} times"

mock = Mock(side_effect=counting_side_effect)

assert mock() == "Called 1 times"
assert mock() == "Called 2 times"
assert mock() == "Called 3 times"
assert call_count == 3
```


***

## Return Values

`return_value` sets what a mock returns when called.

```python
from unittest.mock import Mock

# Simple return value
mock = Mock()
mock.return_value = 42
assert mock() == 42

# Return dictionary
mock = Mock()
mock.return_value = {"key": "value", "nested": {"a": 1}}
result = mock()
assert result["key"] == "value"

# Configure method return values
mock = Mock()
mock.method1.return_value = "result1"
mock.method2.return_value = "result2"

assert mock.method1() == "result1"
assert mock.method2() == "result2"

# Nested attributes
mock = Mock()
mock.api.user.get.return_value = {"id": 1, "name": "John"}
result = mock.api.user.get(1)
assert result["name"] == "John"
```

```python
from unittest.mock import Mock

# Return value with different types
mock = Mock()

mock.return_value = "string"
assert mock() == "string"

mock.return_value = [1, 2, 3]
assert mock() == [1, 2, 3]

mock.return_value = None
assert mock() is None

mock.return_value = True
assert mock() is True
```


***

## Call Verification

Verify how mocks were called to ensure correct behavior.

```python
from unittest.mock import Mock

mock = Mock()

# Basic calls
mock(1, 2, key="value")

# Assert called
mock.assert_called()

# Assert called once
mock.assert_called_once()

# Assert with specific arguments
mock.assert_called_with(1, 2, key="value")

# Assert called with any arguments (order matters)
mock.assert_any_call(1, 2, key="value")

# Assert call count
assert mock.call_count == 1

# Get all calls
mock.reset_mock()
mock(1)
mock(2)
mock(3)

assert mock.call_count == 3
mock.assert_has_calls([mock(1), mock(2), mock(3)])
```

```python
from unittest.mock import Mock, call

mock = Mock()

mock(1)
mock(2, 3)
mock(4, key="value")

# Verify call order
mock.assert_calls([call(1), call(2, 3), call(4, key="value")])

# Get call arguments
mock.reset_mock()
result = mock(10, 20, name="test")

# call_args gives last call
assert mock.call_args == call(10, 20, name="test")

# call_args_list gives all calls
mock.reset_mock()
mock(1)
mock(2, 3)
mock(4, key="value")

assert mock.call_args_list == [call(1), call(2, 3), call(4, key="value")]
```

```python
from unittest.mock import Mock

# Verify method calls
mock = Mock()
mock.api.get_user(1)
mock.api.get_user(2)
mock.api.save_user({"id": 1})

# Verify specific method
mock.api.get_user.assert_called_once_with(1)  # False - called twice
mock.api.get_user.assert_called_with(2)  # True - last call
mock.api.get_user.assert_call_count(2)

mock.api.save_user.assert_called_once()
mock.api.save_user.assert_called_with({"id": 1})
```


***

## Mocking External APIs

Mock HTTP requests, payment gateways, email services, etc.

```python
from unittest.mock import Mock, patch
import requests

@patch('requests.get')
def test_fetch_user(mock_get):
    # Configure mock response
    mock_response = Mock()
    mock_response.status_code = 200
    mock_response.json.return_value = {"id": 1, "name": "John"}
    mock_get.return_value = mock_response
    
    user = fetch_user(1)
    
    assert user["name"] == "John"
    mock_get.assert_called_with("https://api.example.com/users/1")

# Testing error handling
@patch('requests.get')
def test_fetch_user_error(mock_get):
    mock_get.side_effect = requests.Timeout("Request timed out")
    
    with pytest.raises(requests.Timeout):
        fetch_user(1)
```

```python
from unittest.mock import Mock, patch
import boto3

@patch('boto3.client')
def test_send_sns_message(mock_boto):
    mock_client = Mock()
    mock_client.send_message.return_value = {"MessageId": "abc-123"}
    mock_boto.return_value = mock_client
    
    message_id = send_sns("topic", "Hello")
    
    assert message_id == "abc-123"
    mock_client.send_message.assert_called_once()
```

```python
from unittest.mock import Mock, patch
import stripe

@patch('stripe.PaymentIntent.create')
def test_process_payment(mock_stripe):
    mock_stripe.return_value = Mock(
        id="pi_123",
        status="succeeded"
    )
    
    result = process_payment(100, "card_123")
    
    assert result.status == "succeeded"
    assert result.amount == 100
    mock_stripe.assert_called_once()
```


***

## Mocking Databases

Mock database operations to test without real database.

```python
from unittest.mock import Mock, patch

@patch('module.Database')
def test_save_user(mock_database):
    mock_db_instance = Mock()
    mock_db_instance.save.return_value = True
    mock_database.return_value = mock_db_instance
    
    result = save_user({"name": "John"})
    
    assert result is True
    mock_db_instance.save.assert_called_once_with({"name": "John"})

# Mocking SQLAlchemy
from unittest.mock import Mock, patch
from sqlalchemy.orm import Session

@patch('module.Session')
def test_query_users(mock_session_class):
    mock_session = Mock()
    mock_session.query.return_value.filter.return_value.all.return_value = [
        {"id": 1, "name": "User1"},
        {"id": 2, "name": "User2"}
    ]
    mock_session_class.return_value = mock_session
    
    users = get_all_users()
    
    assert len(users) == 2
    assert users[0]["name"] == "User1"
```

```python
from unittest.mock import Mock
import sqlite3

def test_database_with_fake():
    class FakeConnection:
        def __init__(self):
            self.data = [
                {"id": 1, "name": "Alice"},
                {"id": 2, "name": "Bob"}
            ]
        
        def execute(self, query):
            self.last_query = query
            return self
        
        def fetchall(self):
            return self.data
        
        def close(self):
            pass
    
    fake_conn = FakeConnection()
    users = query_users(fake_conn)
    
    assert len(users) == 2
    assert "Alice" in users[0]["name"]
```


***

## Mocking File Systems

Mock file operations without touching real disk.

```python
from unittest.mock import Mock, patch
import os

@patch('os.open')
@patch('os.close')
@patch('os.read')
def test_read_file(mock_read, mock_close, mock_open):
    mock_open.return_value = 100
    mock_read.return_value = b"file content"
    
    content = read_file("test.txt")
    
    assert content == "file content"
    mock_open.assert_called_with("test.txt")
    mock_read.assert_called_with(100)
    mock_close.assert_called_with(100)

# Using patch for open()
@patch('module.open')
def test_file_operations(mock_open):
    mock_file = Mock()
    mock_file.read.return_value = "file data"
    mock_file.__enter__.return_value = mock_file
    mock_open.return_value = mock_file
    
    data = read_data("file.txt")
    
    assert data == "file data"
    mock_open.assert_called_with("file.txt")
```

```python
from unittest.mock import Mock, patch
from pathlib import Path

@patch('pathlib.Path.read_text')
@patch('pathlib.Path.write_text')
def test_path_operations(mock_write, mock_read):
    mock_read.return_value = "existing content"
    
    content = Path("file.txt").read_text()
    assert content == "existing content"
    
    Path("file.txt").write_text("new content")
    mock_write.assert_called_with("new content")
```


***

## Mocking Time

Mock time-dependent logic for deterministic tests.

```python
from unittest.mock import Mock, patch
import time

@patch('time.time')
def test_time_based_logic(mock_time):
    mock_time.return_value = 1000.0
    
    result = get_timestamp()
    assert result == 1000.0

# Mocking datetime
from unittest.mock import Mock
from datetime import datetime

def test_datetime_mocking():
    mock_datetime = Mock()
    mock_datetime.now.return_value = datetime(2024, 1, 1, 12, 0, 0)
    
    result = get_current_time(mock_datetime)
    assert result.year == 2024
    assert result.month == 1
```

```python
from unittest.mock import patch
from freezegun import freeze_time

@freeze_time("2024-01-01 12:00:00")
def test_with_freezegun():
    from datetime import datetime
    assert datetime.now() == datetime(2024, 1, 1, 12, 0, 0)
    
    result = process_timestamp()
    assert result == "2024-01-01"

# freezegun with time progression
def test_time_progression():
    with freeze_time("2024-01-01"):
        from datetime import datetime
        assert datetime.now().year == 2024
        
        # Advance time
        freeze_time.move_to("2024-06-01")
        assert datetime.now().month == 6
```


***

## Dependency Injection

Pass dependencies explicitly instead of importing them.

```python
# Bad: Direct import
class UserService:
    def __init__(self):
        self.db = Database()  # Hard to mock
    
    def get_user(self, id):
        return self.db.get_user(id)

# Good: Dependency injection
class UserService:
    def __init__(self, db=None):
        self.db = db or Database()  # Easy to mock
    
    def get_user(self, id):
        return self.db.get_user(id)

# Test with mock
def test_get_user():
    mock_db = Mock()
    mock_db.get_user.return_value = {"id": 1, "name": "Test"}
    
    service = UserService(mock_db)
    user = service.get_user(1)
    
    assert user["name"] == "Test"
    mock_db.get_user.assert_called_with(1)
```

```python
# Function-level dependency injection
def process_payment(api, amount):
    """api is injected dependency"""
    response = api.charge(amount)
    return response.success

def test_process_payment():
    mock_api = Mock()
    mock_api.charge.return_value = Mock(success=True)
    
    result = process_payment(mock_api, 100)
    assert result is True
    mock_api.charge.assert_called_with(100)
```

```python
# Abstract base class for dependencies
from abc import ABC, abstractmethod

class DatabaseInterface(ABC):
    @abstractmethod
    def get_user(self, id):
        pass

class RealDatabase(DatabaseInterface):
    def get_user(self, id):
        # Real database implementation
        pass

class MockDatabase(DatabaseInterface):
    def get_user(self, id):
        return {"id": id, "name": "Mock"}

class UserService:
    def __init__(self, db: DatabaseInterface):
        self.db = db
    
    def get_user_name(self, id):
        return self.db.get_user(id)["name"]

def test_with_interface():
    mock_db = MockDatabase()
    service = UserService(mock_db)
    
    assert service.get_user_name(1) == "Mock"
```


***

## Anti-Patterns

Common mistakes when mocking.

### Over-Mocking

```python
# BAD: Mocking too much
@patch('module.Database')
@patch('module.Logger')
@patch('module.Config')
@patch('module.Utils')
def test_complex_function(mock_db, mock_log, mock_config, mock_utils):
    # Test is disconnected from reality
    pass

# GOOD: Mock only external dependencies
@patch('module.Database')
def test_complex_function(mock_db):
    # Real Logger, Config, Utils are used
    pass
```


### Mocking Implementation Details

```python
# BAD: Mocking internal helpers
@patch('module._internal_helper')
def test_public_api(mock_helper):
    # Tests internal implementation
    pass

# GOOD: Mock only external dependencies
@patch('module.external_api')
def test_public_api(mock_api):
    # Tests public behavior
    pass
```


### Asserting Too Much

```python
# BAD: Over-verification
mock_api.assert_called_once()
mock_api.assert_called_with(100)
mock_api.call_count == 1
assert mock_api.call_args == call(100)

# GOOD: Assert only what matters
mock_api.assert_called_once()
mock_api.assert_called_with(100)
```


### Mocking Built-ins Incorrectly

```python
# BAD: Wrong patch path
@patch('open')  # Wrong! patches built-in open, not module.open
def test_file(mock_open):
    pass

# GOOD: Correct patch path
@patch('module.open')  # Correct! patches open in module namespace
def test_file(mock_open):
    pass
```


### Circular Mocking

```python
# BAD: Mocking creates circular dependency
mock = Mock()
mock.method.return_value = mock  # Circular!

# GOOD: Return concrete values
mock = Mock()
mock.method.return_value = {"result": "value"}
```


***

## Best Practices

### 1. Mock Only External Dependencies

```python
# GOOD: Mock external APIs, databases, file systems
@patch('requests.get')
@patch('module.Database')
def test_service(mock_get, mock_db):
    pass

# DON'T: Mock standard library or internal code
@patch('os.path.join')  # Usually unnecessary
def test_internal(mock_join):
    pass
```


### 2. Keep Tests Readable

```python
# GOOD: Clear mock setup
def test_clear_mock():
    mock_api = Mock()
    mock_api.get_user.return_value = {"id": 1, "name": "John"}
    mock_api.save_user.return_value = True
    
    result = process_user(mock_api, 1)
    
    assert result is True

# BAD: Overly complex setup
def test_complex_mock():
    m = Mock()
    m.a.b.c.return_value = Mock(x=Mock(y=Mock(z=1)))
    # What does this do?
```


### 3. Use Specific Assertions

```python
# GOOD: Specific assertions
mock.assert_called_once_with(100, timeout=30)

# BAD: Generic assertions
mock.assert_called()
```


### 4. ResetMocks When Needed

```python
def test_multiple_scenarios():
    mock = Mock()
    
    # First scenario
    mock.return_value = 1
    assert mock() == 1
    
    # Reset for second scenario
    mock.reset_mock()
    mock.return_value = 2
    assert mock() == 2
    
    # No call history from first scenario
    mock.assert_called_once()
```


### 5. Test Error Cases

```python
@patch('requests.get')
def test_error_handling(mock_get):
    mock_get.side_effect = requests.Timeout()
    
    with pytest.raises(requests.Timeout):
        fetch_data("https://example.com")
```


### 6. Use context Managers for Local Scope

```python
def test_local_patch():
    with patch('module.Database') as mock_db:
        # Patch only within this block
        mock_db.return_value.get_user.return_value = {"id": 1}
        result = get_user(1)
        assert result["id"] == 1
    
    # Patch removed here
```


***

## Exercises

### Exercise 1: Mock HTTP Requests

Create a test for this function:

```python
import requests

def get_user_data(user_id):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    return response.json()
```

**Requirements:**

- Mock `requests.get`
- Return user data with name "John Doe"
- Verify the correct URL was called


### Exercise 2: Mock Database Operations

```python
class OrderService:
    def __init__(self, db):
        self.db = db
    
    def create_order(self, user_id, items):
        user = self.db.get_user(user_id)
        if not user:
            raise ValueError("User not found")
        
        order = {"user_id": user_id, "items": items}
        self.db.save_order(order)
        return order
```

**Requirements:**

- Create a mock database
- Test successful order creation
- Test user not found error case


### Exercise 3: Mock Async Functions

```python
import asyncio

async def fetch_weather(city):
    async with aiohttp.ClientSession() as session:
        async with session.get(f"https://api.weather.com/{city}") as resp:
            return await resp.json()
```

**Requirements:**

- Use `AsyncMock`
- Return temperature data
- Test the async function


### Exercise 4: Mock Time-Dependent Code

```python
from datetime import datetime

def get_age(birth_date):
    return datetime.now().year - birth_date.year
```

**Requirements:**

- Mock `datetime.now()`
- Test with birth year 1990
- Verify age calculation


### Exercise 5: Side Effects

```python
def retry_request(api, url, max_retries=3):
    for i in range(max_retries):
        try:
            return api.get(url)
        except Exception:
            if i == max_retries - 1:
                raise
    return None
```

**Requirements:**

- Mock API with side effect that fails twice then succeeds
- Verify retry logic works
- Test failure case (all retries fail)

***

## Interview Questions

### Question 1: What is the difference between Stub and Mock?

**Answer:**

- **Stub**: Provides predefined responses, does not verify behavior
- **Mock**: Has expectations set before test, fails if expectations not met, verifies behavior

```python
# Stub
class StubDB:
    def get_user(self, id):
        return {"id": id, "name": "Stub"}

# Mock
from unittest.mock import Mock
mock_db = Mock()
mock_db.get_user.return_value = {"id": 1, "name": "Mock"}
mock_db.get_user.assert_called_with(1)  # Verification
```


### Question 2: When should you NOT mock?

**Answer:**

- When testing integration between components
- When mocking standard library functions (usually unnecessary)
- When mocking implementation details
- When the mock is more complex than the real thing
- When you want to test actual behavior (use integration tests)


### Question 3: Explain `side_effect` vs `return_value`

**Answer:**

- `return_value`: Simple, returns same value every call
- `side_effect`: Complex, can return different values, raise exceptions, or execute logic

```python
# return_value
mock.return_value = 42
mock()  # 42
mock()  # 42 (same)

# side_effect
mock.side_effect = [1, 2, 3]
mock()  # 1
mock()  # 2
mock()  # 3 (different)
```


### Question 4: How do you patch a method on a class?

**Answer:**

```python
from unittest.mock import patch

class Database:
    def get_user(self, id):
        return {"id": id}

@patch.object(Database, 'get_user')
def test_get_user(mock_get_user):
    mock_get_user.return_value = {"id": 1, "name": "Test"}
    db = Database()
    user = db.get_user(1)
    assert user["name"] == "Test"
```


### Question 5: What is Dependency Injection and why is it good for testing?

**Answer:**
Dependency Injection is passing dependencies explicitly instead of creating them internally.

**Benefits:**

- Easy to mock dependencies
- Tests are isolated
- Code is more flexible
- Better separation of concerns

```python
# Without DI
class Service:
    def __init__(self):
        self.db = Database()  # Hard to mock

# With DI
class Service:
    def __init__(self, db):
        self.db = db  # Easy to mock

def test():
    mock_db = Mock()
    service = Service(mock_db)
```


### Question 6: How do you mock an async function?

**Answer:**

```python
from unittest.mock import AsyncMock
import asyncio

async def test_async():
    mock = AsyncMock()
    mock.return_value = "result"
    
    result = await mock()
    assert result == "result"

asyncio.run(test_async())
```


### Question 7: What are Test Doubles and list the types?

**Answer:**
Test doubles are objects that replace real components during testing.

**Types:**

1. **Dummy**: Placeholder, never used
2. **Stub**: Returns predefined responses
3. **Fake**: Lightweight real implementation
4. **Spy**: Records calls for verification
5. **Mock**: Has expectations, verifies behavior

### Question 8: How do you verify call arguments with mocks?

**Answer:**

```python
from unittest.mock import Mock

mock = Mock()
mock(1, 2, key="value")

mock.assert_called_with(1, 2, key="value")
mock.assert_called_once()
mock.assert_call_count(1)
```


### Question 9: What is the problem with over-mocking?

**Answer:**

- Tests become disconnected from reality
- Tests are fragile (break when implementation changes)
- Tests don't catch integration issues
- Code coverage is misleading
- Tests are harder to read and maintain


### Question 10: How do you mock environment variables?

**Answer:**

```python
from unittest.mock import patch
import os

@patch.dict('os.environ', {'API_KEY': 'test_key'})
def test_env():
    assert os.environ['API_KEY'] == 'test_key'

# Or as context manager
def test_env_context():
    with patch.dict(os.environ, {'API_KEY': 'test_key'}):
        assert os.environ['API_KEY'] == 'test_key'
```


***

## Summary

**Mocking and Test Doubles** are essential for creating **isolated, fast, and reliable tests**. Here's what you've learned:

### Key Concepts

| Concept | Purpose |
| :-- | :-- |
| **Test Doubles** | Replace real dependencies with controlled alternatives |
| **Dummy** | Placeholder, never accessed |
| **Stub** | Returns predefined responses |
| **Fake** | Lightweight real implementation |
| **Spy** | Records calls for verification |
| **Mock** | Has expectations, verifies behavior |

### unittest.mock Essentials

- **Mock**: Basic mock object
- **MagicMock**: Supports magic methods
- **AsyncMock**: For async functions
- **patch**: Decorator/context manager for patching
- **side_effect**: Complex behavior (exceptions, multiple values)
- **return_value**: Simple return value


### Best Practices

1. ✅ Mock only **external dependencies** (APIs, databases, file systems)
2. ✅ Keep mocks **simple and readable**
3. ✅ Use **specific assertions**
4. ✅ Test **error cases**
5. ✅ Use **dependency injection** for easier mocking
6. ❌ Don't mock **implementation details**
7. ❌ Don't **over-mock**
8. ❌ Don't mock **too much**

### When to Mock

- External APIs (HTTP, payment, email)
- Databases
- File systems
- Time-dependent code
- Slow operations
- Unpredictable services

Mocking is a **powerful tool** but use it **wisely**. Balance mocked unit tests with integration tests that use real dependencies to ensure your code works in production .

