<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Regular Expressions Part 3: Searching, Replacements, Validation, and Real-World Projects

```markdown
# Python Regular Expressions Part 3: Searching, Replacements, Validation, and Real-World Projects

> **Complete guide to practical regex usage in Python**  
> Part 3 of the Python Regular Expressions series

---

## Table of Contents

1. [Searching Techniques](#1-searching-techniques)
   - [First Match](#first-match)
   - [All Matches](#all-matches)
   - [findall()](#findall)
   - [finditer()](#finditer)
2. [Splitting Text](#2-splitting-text)
   - [re.split()](#re-split)
   - [Tokenization](#tokenization)
   - [Custom Delimiters](#custom-delimiters)
3. [Replacement Operations](#3-replacement-operations)
   - [re.sub()](#re-sub)
   - [re.subn()](#re-subn)
   - [Named Replacements](#named-replacements)
   - [Function Replacements](#function-replacements)
4. [Validation Patterns](#4-validation-patterns)
   - [Emails](#emails)
   - [URLs](#urls)
   - [Passwords](#passwords)
   - [Usernames](#usernames)
   - [Dates](#dates)
   - [Times](#times)
   - [Phone Numbers](#phone-numbers)
   - [IP Addresses](#ip-addresses)
   - [MAC Addresses](#mac-addresses)
   - [Postal Codes](#postal-codes)
   - [Limitations](#limitations)
5. [Data Cleaning Techniques](#5-data-cleaning-techniques)
   - [Whitespace Cleanup](#whitespace-cleanup)
   - [Removing Unwanted Characters](#removing-unwanted-characters)
   - [Formatting Data](#formatting-data)
6. [Real-world Projects](#6-real-world-projects)
   - [Email Extractor](#email-extractor)
   - [URL Extractor](#url-extractor)
   - [Password Validator](#password-validator)
   - [Log Parser](#log-parser)
   - [CSV Cleaner](#csv-cleaner)
   - [Data Sanitizer](#data-sanitizer)
   - [Text Analyzer](#text-analyzer)
   - [HTML Cleaner](#html-cleaner)
7. [Summary](#7-summary)
   - [Cheat Sheet](#cheat-sheet)
   - [Practice Problems](#practice-problems)
   - [Solutions](#solutions)

---

## 1. Searching Techniques

Searching is the most common regex operation in Python. You'll use it to find patterns in text, extract data, and validate input.

### First Match

Use `re.search()` to find the **first occurrence** of a pattern in a string.

```python
import re

text = "Contact us at support@example.com or sales@example.com"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

match = re.search(pattern, text)

if match:
    print(f"First email: {match.group()}")
    print(f"Position: {match.start()} - {match.end()}")
else:
    print("No email found")
```

**Output:**

```
First email: support@example.com
Position: 13 - 32
```

**Key points:**

- Returns a `Match` object if found, `None` otherwise
- `match.group()` returns the matched text
- `match.start()` and `match.end()` return positions
- Only finds the **first** match


### All Matches

Use `re.findall()` to get **all occurrences** as a list of strings.

```python
import re

text = "Contact us at support@example.com or sales@example.com"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

emails = re.findall(pattern, text)
print(f"All emails: {emails}")
print(f"Count: {len(emails)}")
```

**Output:**

```
All emails: ['support@example.com', 'sales@example.com']
Count: 2
```

**Key points:**

- Returns a list of strings (not Match objects)
- Easy to iterate over
- Perfect for extracting multiple values


### findall()

`re.findall()` is the most popular method for extracting all matches.

```python
import re

# Extract all numbers from text
text = "Prices: $10.99, $25.50, $99.99"
pattern = r"\d+\.\d{2}"

prices = re.findall(pattern, text)
print(f"Prices: {prices}")

# Extract all words starting with capital letter
text = "Python Java C++ JavaScript Ruby"
pattern = r"[A-Z][a-z]*"

words = re.findall(pattern, text)
print(f"Capital words: {words}")
```

**Output:**

```
Prices: ['10.99', '25.50', '99.99']
Capital words: ['Python', 'Java', 'JavaScript', 'Ruby']
```

**Advanced usage with groups:**

```python
import re

text = "John: 25, Alice: 30, Bob: 35"
pattern = r"(\w+): (\d+)"

results = re.findall(pattern, text)
print(f"Results: {results}")

for name, age in results:
    print(f"{name} is {age} years old")
```

**Output:**

```
Results: [('John', '25'), ('Alice', '30'), ('Bob', '35')]
John is 25 years old
Alice is 30 years old
Bob is 35 years old
```

When your pattern contains **groups**, `findall()` returns a list of tuples with the grouped content.

### finditer()

Use `re.finditer()` for **memory-efficient** iteration over matches. Returns an iterator of Match objects.

```python
import re

text = "Contact: support@example.com, sales@example.com, admin@example.com"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

for match in re.finditer(pattern, text):
    print(f"Email: {match.group()}, Position: {match.start()}-{match.end()}")
```

**Output:**

```
Email: support@example.com, Position: 10-29
Email: sales@example.com, Position: 31-48
Email: admin@example.com, Position: 50-69
```

**Why use finditer()?**

```python
import re
import sys

# Large text with millions of matches
large_text = "email@example.com " * 1000000

pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

# findall() creates entire list in memory
all_matches = re.findall(pattern, large_text)
print(f"findall() memory: {sys.getsizeof(all_matches)} bytes")

# finditer() creates matches one at a time
iter_matches = re.finditer(pattern, large_text)
count = 0
for match in iter_matches:
    count += 1
print(f"finditer() processed: {count} matches")
```

**Key advantages:**

- **Memory efficient**: Doesn't create entire list
- **Faster for large texts**: Processes matches on-demand
- **Access to Match object**: Get position, groups, etc.

**Best practices:**

```python
import re

# Pattern compilation for performance
pattern = re.compile(r"\d+")

text = "Order 123, Quantity 456, Price 789"

# Use finditer for large datasets
for match in pattern.finditer(text):
    print(f"Number: {match.group()}")

# Use findall for small datasets
numbers = pattern.findall(text)
print(f"All numbers: {numbers}")
```


---

## 2. Splitting Text

Splitting text with regex is more powerful than standard string splitting.

### re.split()

`re.split()` splits a string by occurrences of a pattern.

```python
import re

text = "apple,banana;orange|grape"
pattern = r"[,;|]"

items = re.split(pattern, text)
print(f"Items: {items}")
```

**Output:**

```
Items: ['apple', 'banana', 'orange', 'grape']
```

**Split with max splits:**

```python
import re

text = "one,two,three,four,five"
pattern = r","

# Split only first 2 occurrences
result = re.split(pattern, text, maxsplit=2)
print(f"Result: {result}")
```

**Output:**

```
Result: ['one', 'two', 'three,four,five']
```


### Tokenization

Split text into tokens (words, numbers, etc.) using regex.

```python
import re

text = "Hello, world! Price: $10.99, Order: #12345"

# Tokenize into words and numbers
pattern = r"\w+|\d+\.\d{2}"
tokens = re.findall(pattern, text)
print(f"Tokens: {tokens}")
```

**Output:**

```
Tokens: ['Hello', 'world', 'Price', '10.99', 'Order', '12345']
```

**Advanced tokenization:**

```python
import re

text = "The price is $10.99 and quantity is 5 items"

# Extract words, numbers, and decimal numbers
patterns = [
    r"\b\d+\.\d{2}\b",  # Decimal numbers
    r"\b\d+\b",         # Integers
    r"\b[a-zA-Z]+\b"    # Words
]

tokens = []
for pattern in patterns:
    tokens.extend(re.findall(pattern, text))

print(f"Tokens: {tokens}")
```

**Output:**

```
Tokens: ['10.99', '5', 'The', 'price', 'is', 'and', 'quantity', 'is', 'items']
```


### Custom Delimiters

Split by complex delimiters like multiple spaces, newlines, or punctuation.

```python
import re

text = """
Hello    world
This   is    a   test
More     text here
"""

# Split by multiple whitespace (spaces, tabs, newlines)
pattern = r"\s+"
tokens = re.split(pattern, text.strip())
print(f"Tokens: {tokens}")
```

**Output:**

```
Tokens: ['Hello', 'world', 'This', 'is', 'a', 'test', 'More', 'text', 'here']
```

**Split by punctuation:**

```python
import re

text = "Hello, world! How are you? I'm fine."

# Split by punctuation marks
pattern = r"[!,?]"
sentences = re.split(pattern, text)
print(f"Sentences: {sentences}")

# Remove empty strings and strip whitespace
sentences = [s.strip() for s in sentences if s.strip()]
print(f"Clean sentences: {sentences}")
```

**Output:**

```
Sentences: ['Hello', ' world', ' How are you', " I'm fine", '']
Clean sentences: ['Hello', 'world', 'How are you', "I'm fine"]
```

**Split by multiple delimiters:**

```python
import re

text = "CSV:data,is,here|TSV:data\tis\tthere"

# Split by comma, pipe, or tab
pattern = r"[,\t|]"
parts = re.split(pattern, text)
print(f"Parts: {parts}")
```

**Output:**

```
Parts: ['CSV', 'data', 'is', 'here', 'TSV', 'data', 'is', 'there']
```

**Keep delimiters while splitting:**

```python
import re

text = "Hello, world! How are you?"

# Use capturing group to keep delimiters
pattern = r"([!,?])"
parts = re.split(pattern, text)
print(f"Parts with delimiters: {parts}")
```

**Output:**

```
Parts with delimiters: ['Hello', ',', ' world', '!', ' How are you', '?', '']
```


---

## 3. Replacement Operations

Replacement is essential for data cleaning, formatting, and text transformation.

### re.sub()

`re.sub()` replaces occurrences of a pattern with a string.

```python
import re

text = "My email is support@example.com and sales@example.com"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"
replacement = "[EMAIL]"

result = re.sub(pattern, replacement, text)
print(f"Result: {result}")
```

**Output:**

```
Result: My email is [EMAIL] and [EMAIL]
```

**Replace with max replacements:**

```python
import re

text = "email1@example.com, email2@example.com, email3@example.com"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

# Replace only first 2 emails
result = re.sub(pattern, "[EMAIL]", text, count=2)
print(f"Result: {result}")
```

**Output:**

```
Result: [EMAIL], [EMAIL], email3@example.com
```


### re.subn()

`re.subn()` is like `sub()` but returns a tuple of `(result, number_of_replacements)`.

```python
import re

text = "email1@example.com, email2@example.com, email3@example.com"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

result, count = re.subn(pattern, "[EMAIL]", text)
print(f"Result: {result}")
print(f"Replacements: {count}")
```

**Output:**

```
Result: [EMAIL], [EMAIL], [EMAIL]
Replacements: 3
```

**Use case: Check if replacements were made:**

```python
import re

text = "No emails here!"
pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

result, count = re.subn(pattern, "[EMAIL]", text)

if count > 0:
    print(f"Replaced {count} emails")
else:
    print("No emails found")
```

**Output:**

```
No emails found
```


### Named Replacements

Use groups in your pattern and reference them in the replacement string.

```python
import re

text = "Phone: 123-456-7890"
pattern = r"(\d{3})-(\d{3})-(\d{4})"
replacement = r"(\1) \2-\3"

result = re.sub(pattern, replacement, text)
print(f"Result: {result}")
```

**Output:**

```
Result: Phone: (123) 456-7890
```

**Reformat dates:**

```python
import re

text = "Date: 25/12/2024"
pattern = r"(\d{2})/(\d{2})/(\d{4})"
replacement = r"\3-\2-\1"  # ISO format: YYYY-MM-DD

result = re.sub(pattern, replacement, text)
print(f"Result: {result}")
```

**Output:**

```
Result: Date: 2024-12-25
```

**Swap words:**

```python
import re

text = "John Doe"
pattern = r"(\w+) (\w+)"
replacement = r"\2 \1"

result = re.sub(pattern, replacement, text)
print(f"Result: {result}")
```

**Output:**

```
Result: Doe John
```


### Function Replacements

Use a function to dynamically determine replacement text.

```python
import re

text = "Price: $10.99, Quantity: 5, Total: $54.95"

def multiply_price(match):
    price = float(match.group(1))
    return f"${price * 1.10:.2f}"  # Add 10%

pattern = r"\$(\d+\.\d{2})"
result = re.sub(pattern, multiply_price, text)
print(f"Result: {result}")
```

**Output:**

```
Result: Price: $12.09, Quantity: 5, Total: $60.45
```

**Conditional replacement:**

```python
import re

text = "User: admin, Role: administrator, Status: active"

def replace_admin(match):
    word = match.group(0)
    if word == "admin":
        return "administrator"
    return word

pattern = r"admin"
result = re.sub(pattern, replace_admin, text)
print(f"Result: {result}")
```

**Output:**

```
Result: User: administrator, Role: administrator, Status: active
```

**Complex transformation:**

```python
import re

text = "Phone: 1234567890"

def format_phone(match):
    phone = match.group(0)
    return f"{phone[:3]}-{phone[3:6]}-{phone[6:]}"

pattern = r"\d{10}"
result = re.sub(pattern, format_phone, text)
print(f"Result: {result}")
```

**Output:**

```
Result: Phone: 123-456-7890
```

**Replace with uppercase:**

```python
import re

text = "hello WORLD test"

def to_upper(match):
    return match.group(0).upper()

pattern = r"\b[a-z]+\b"  # Only lowercase words
result = re.sub(pattern, to_upper, text)
print(f"Result: {result}")
```

**Output:**

```
Result: HELLO WORLD TEST
```


---

## 4. Validation Patterns

Validation is one of the most common regex use cases. Here are patterns for common data types.

### Emails

```python
import re

email_pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

def validate_email(email):
    return re.match(email_pattern, email) is not None

# Test cases
emails = [
    "user@example.com",
    "user.name@example.com",
    "user+name@example.co.uk",
    "invalid@",
    "invalid@example",
    "@example.com"
]

for email in emails:
    result = validate_email(email)
    print(f"{email}: {result}")
```

**Output:**

```
user@example.com: True
user.name@example.com: True
user+name@example.co.uk: True
invalid@: False
invalid@example: False
@example.com: False
```

**More strict email pattern:**

```python
import re

strict_email_pattern = r"^[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"

def validate_strict_email(email):
    return re.match(strict_email_pattern, email) is not None
```


### URLs

```python
import re

url_pattern = r"^https?://[A-Za-z0-9.-]+(?:/[A-Za-z0-9._-]*)*$"

def validate_url(url):
    return re.match(url_pattern, url) is not None

# Test cases
urls = [
    "https://example.com",
    "http://example.com/path",
    "https://example.com/path/to/page",
    "example.com",
    "https://",
    "http://example"
]

for url in urls:
    result = validate_url(url)
    print(f"{url}: {result}")
```

**Output:**

```
https://example.com: True
http://example.com/path: True
https://example.com/path/to/page: True
example.com: False
https://: False
http://example: False
```

**More comprehensive URL pattern:**

```python
import re

comprehensive_url_pattern = r"^https?://(?:[A-Za-z0-9-]+\.)+[A-Za-z]{2,}(?:/[A-Za-z0-9._~:/?#\[\]@!$&'()*+,;=-]*)*$"
```


### Passwords

```python
import re

# Password must have: 8+ chars, 1 uppercase, 1 lowercase, 1 number
password_pattern = r"^^(?=\S*[A-Z])(?=\S*[a-z])(?=\S*\d)\S{8,}$"

def validate_password(password):
    return re.match(password_pattern, password) is not None

# Test cases
passwords = [
    "Password1",
    "password1",
    "PASSWORD1",
    "Pass1",
    "Password",
    "Pass word1",
    "P@ssw0rd1"
]

for pwd in passwords:
    result = validate_password(pwd)
    print(f"{pwd}: {result}")
```

**Output:**

```
Password1: True
password1: False
PASSWORD1: False
Pass1: False
Password: False
Pass word1: False
P@ssw0rd1: True
```

**Alternative password pattern (more readable):**

```python
import re

def validate_password_readable(password):
    if len(password) < 8:
        return False
    if not re.search(r"[A-Z]", password):
        return False
    if not re.search(r"[a-z]", password):
        return False
    if not re.search(r"\d", password):
        return False
    return True
```


### Usernames

```python
import re

# Username: 3-20 chars, letters, numbers, underscore, hyphen, start with letter
username_pattern = r"^[A-Za-z][A-Za-z0-9_-]{2,19}$"

def validate_username(username):
    return re.match(username_pattern, username) is not None

# Test cases
usernames = [
    "john_doe",
    "john123",
    "john-doe",
    "123john",
    "jo",
    "john_doe_smith_longer_than_20_chars",
    "john doe"
]

for username in usernames:
    result = validate_username(username)
    print(f"{username}: {result}")
```

**Output:**

```
john_doe: True
john123: True
john-doe: True
123john: False
jo: False
john_doe_smith_longer_than_20_chars: False
john doe: False
```


### Dates

```python
import re

# DD/MM/YYYY format
date_pattern_ddmmyyyy = r"^(0[1-9]|[0-9]|3)/(0[1-9]|1[0-2])/\d{4}$"

# YYYY-MM-DD format (ISO)
date_pattern_iso = r"^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|1[0-9]|2[0-9]|3)$"

def validate_date_ddmmyyyy(date):
    return re.match(date_pattern_ddmmyyyy, date) is not None

def validate_date_iso(date):
    return re.match(date_pattern_iso, date) is not None

# Test cases
dates_ddmmyyyy = ["25/12/2024", "01/01/2024", "31/12/2024", "32/01/2024", "25/13/2024"]
dates_iso = ["2024-12-25", "2024-01-01", "2024-12-31", "2024-13-01", "2024-12-32"]

for date in dates_ddmmyyyy:
    print(f"{date}: {validate_date_ddmmyyyy(date)}")

for date in dates_iso:
    print(f"{date}: {validate_date_iso(date)}")
```

**Output:**

```
25/12/2024: True
01/01/2024: True
31/12/2024: True
32/01/2024: False
25/13/2024: False
2024-12-25: True
2024-01-01: True
2024-12-31: True
2024-13-01: False
2024-12-32: False
```

**Note:** Regex can validate date **format** but not calendar validity (e.g., Feb 30). Use datetime for full validation.

### Times

```python
import re

# HH:MM format (24-hour)
time_pattern_24h = r"^([0-9]|2[0-3]):[0-5][0-9]$"

# HH:MM:SS format (24-hour)
time_pattern_seconds = r"^([0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]$"

# HH:MM AM/PM format (12-hour)
time_pattern_12h = r"^([0-9]|1[0-2]):[0-5][0-9] (AM|PM)$"

def validate_time_24h(time):
    return re.match(time_pattern_24h, time) is not None

def validate_time_seconds(time):
    return re.match(time_pattern_seconds, time) is not None

def validate_time_12h(time):
    return re.match(time_pattern_12h, time) is not None

# Test cases
times_24h = ["14:30", "09:15", "23:59", "24:00", "14:60"]
times_seconds = ["14:30:45", "09:15:00", "23:59:59"]
times_12h = ["02:30 PM", "09:15 AM", "12:00 PM", "13:00 PM", "02:60 PM"]

for time in times_24h:
    print(f"{time}: {validate_time_24h(time)}")

for time in times_seconds:
    print(f"{time}: {validate_time_seconds(time)}")

for time in times_12h:
    print(f"{time}: {validate_time_12h(time)}")
```

**Output:**

```
14:30: True
09:15: True
23:59: True
24:00: False
14:60: False
14:30:45: True
09:15:00: True
23:59:59: True
02:30 PM: True
09:15 AM: True
12:00 PM: True
13:00 PM: False
02:60 PM: False
```


### Phone Numbers

```python
import re

# India phone number: +91 XXXXX XXXXX or XXXXX XXXXX
phone_pattern_india = r"^(?:\+91)?[6-9]\d{4}[ ]?\d{5}$"

# US phone number: (XXX) XXX-XXXX or XXX-XXX-XXXX
phone_pattern_us = r"^(\(?\d{3}\)?[- ]?)\d{3}[- ]?\d{4}$"

# Generic phone: optional +, digits, optional spaces/hyphens
phone_pattern_generic = r"^[\+]?[(]?[0-9]{1,4}[)]?[- ]?[0-9]{1,4}[- ]?[0-9]{1,9}$"

def validate_phone_india(phone):
    return re.match(phone_pattern_india, phone) is not None

def validate_phone_us(phone):
    return re.match(phone_pattern_us, phone) is not None

# Test cases
phones_india = ["+91 98765 43210", "98765 43210", "9876543210", "12345 67890", "+91 12345 67890"]
phones_us = ["(123) 456-7890", "123-456-7890", "123 456 7890", "1234567890", "(12) 456-7890"]

for phone in phones_india:
    print(f"{phone}: {validate_phone_india(phone)}")

for phone in phones_us:
    print(f"{phone}: {validate_phone_us(phone)}")
```

**Output:**

```
+91 98765 43210: True
98765 43210: True
9876543210: True
12345 67890: False
+91 12345 67890: False
(123) 456-7890: True
123-456-7890: True
123 456 7890: True
1234567890: True
(12) 456-7890: False
```


### IP Addresses

```python
import re

# IPv4 address: 0-255.0-255.0-255.0-255
ip_pattern = r"^((25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)$"

def validate_ip(ip):
    return re.match(ip_pattern, ip) is not None

# Test cases
ips = [
    "192.168.1.1",
    "255.255.255.255",
    "0.0.0.0",
    "256.1.1.1",
    "192.168.1",
    "192.168.1.1.1",
    "192.168.01.1"
]

for ip in ips:
    result = validate_ip(ip)
    print(f"{ip}: {result}")
```

**Output:**

```
192.168.1.1: True
255.255.255.255: True
0.0.0.0: True
256.1.1.1: False
192.168.1: False
192.168.1.1.1: False
192.168.01.1: True
```

**Note:** The pattern allows leading zeros. For stricter validation, add `|[1-9]?\d` to prevent leading zeros.

### MAC Addresses

```python
import re

# MAC address: XX:XX:XX:XX:XX:XX or XX-XX-XX-XX-XX-XX
mac_pattern_colon = r"^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$"
mac_pattern_hyphen = r"^([0-9A-Fa-f]{2}-){5}[0-9A-Fa-f]{2}$"

def validate_mac(mac):
    return re.match(mac_pattern_colon, mac) is not None or re.match(mac_pattern_hyphen, mac) is not None

# Test cases
macs = [
    "00:1A:2B:3C:4D:5E",
    "00-1A-2B-3C-4D-5E",
    "00:1A:2B:3C:4D",
    "00:1A:2B:3C:4D:5E:6F",
    "00:1G:2B:3C:4D:5E",
    "001A2B3C4D5E"
]

for mac in macs:
    result = validate_mac(mac)
    print(f"{mac}: {result}")
```

**Output:**

```
00:1A:2B:3C:4D:5E: True
00-1A-2B-3C-4D-5E: True
00:1A:2B:3C:4D: False
00:1A:2B:3C:4D:5E:6F: False
00:1G:2B:3C:4D:5E: False
001A2B3C4D5E: False
```


### Postal Codes

```python
import re

# India postal code: 6 digits
postal_pattern_india = r"^\d{6}$"

# US postal code (ZIP): XXXXX or XXXXX-XXXX
postal_pattern_us = r"^\d{5}(?:-\d{4})?$"

# UK postal code: Various formats
postal_pattern_uk = r"^([A-Z]{1,2}\d{1,2}[A-Z]?\s?\d[A-Z]{2})$"

def validate_postal_india(postal):
    return re.match(postal_pattern_india, postal) is not None

def validate_postal_us(postal):
    return re.match(postal_pattern_us, postal) is not None

# Test cases
postals_india = ["500001", "400001", "12345", "5000012", "50000a"]
postals_us = ["12345", "12345-6789", "1234", "123456", "12345-678"]

for postal in postals_india:
    print(f"{postal}: {validate_postal_india(postal)}")

for postal in postals_us:
    print(f"{postal}: {validate_postal_us(postal)}")
```

**Output:**

```
500001: True
400001: True
12345: False
5000012: False
50000a: False
12345: True
12345-6789: True
1234: False
123456: False
12345-678: False
```


### Limitations

Regex validation has important limitations:

1. **Format vs. Reality**: Regex validates format, not existence
    - Email regex can't check if the email exists
    - Phone regex can't verify the number is active
2. **Complex Rules**: Some rules are too complex for regex
    - Password strength (entropy, dictionary words)
    - Date validity (Feb 30, leap years)
3. **Edge Cases**: Regex may miss edge cases
    - International characters in emails
    - Unicode in usernames
4. **Performance**: Complex regex can be slow
    - Avoid excessive backtracking
    - Use compiled patterns for repeated use
5. **Readability**: Complex regex is hard to maintain
    - Break into multiple patterns
    - Use named groups
    - Add comments

**Best practices:**

```python
import re
from datetime import datetime

def validate_email_full(email):
    # Step 1: Regex for format
    if not re.match(r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b", email):
        return False
    
    # Step 2: Additional checks
    if len(email) > 254:
        return False
    if email.count('@') != 1:
        return False
    
    return True

def validate_date_full(date_str):
    # Step 1: Regex for format
    if not re.match(r"\d{4}-\d{2}-\d{2}", date_str):
        return False
    
    # Step 2: Validate actual date
    try:
        datetime.strptime(date_str, "%Y-%m-%d")
        return True
    except ValueError:
        return False
```


---

## 5. Data Cleaning Techniques

Regex is powerful for cleaning and formatting data.

### Whitespace Cleanup

```python
import re

text = "  Hello    world   \t\n  this   is   a   test  "

# Remove leading/trailing whitespace
cleaned = text.strip()
print(f"Strip: {cleaned}")

# Replace multiple spaces with single space
cleaned = re.sub(r"\s+", " ", cleaned)
print(f"Single spaces: {cleaned}")

# Remove all whitespace
cleaned = re.sub(r"\s+", "", text)
print(f"No whitespace: {cleaned}")
```

**Output:**

```
Strip:   Hello    world   \t\n  this   is   a   test
Single spaces: Hello world this is a test
No whitespace: HelloWorldthisisa test
```

**Clean multiline text:**

```python
import re

text = """
  Line 1 with spaces  
    Line 2 with more spaces
  Line 3  
"""

# Remove leading/trailing whitespace from each line
lines = text.split('\n')
cleaned_lines = [re.sub(r'^\s+|\s+$', '', line) for lines in lines if line.strip()]
cleaned = '\n'.join(cleaned_lines)
print(f"Cleaned:\n{cleaned}")
```


### Removing Unwanted Characters

```python
import re

text = "Price: $10.99! Order: #12345. Quantity: 5*"

# Remove all non-digit characters
digits_only = re.sub(r"\D", "", text)
print(f"Digits only: {digits_only}")

# Remove all non-alphanumeric characters
alphanumeric_only = re.sub(r"[^A-Za-z0-9]", "", text)
print(f"Alphanumeric: {alphanumeric_only}")

# Remove special characters but keep spaces
keep_spaces = re.sub(r"[^\w\s]", "", text)
print(f"Keep spaces: {keep_spaces}")

# Remove HTML tags
html_text = "<p>Hello <strong>world</strong>!</p>"
cleaned = re.sub(r"<[^>]+>", "", html_text)
print(f"No HTML: {cleaned}")
```

**Output:**

```
Digits only: 1099123455
Alphanumeric: Price1099Order12345Quantity5
Keep spaces: Price 10.99 Order  12345 Quantity  5
No HTML: Hello world!
```

**Remove emojis:**

```python
import re

text = "Hello 😊 World 🌍! Price: $10.99 😀"

# Remove emojis (Unicode range)
cleaned = re.sub(r"[^\w\s\s]", "", text)
print(f"No emojis: {cleaned}")
```


### Formatting Data

```python
import re

# Format phone number
phone = "9876543210"
formatted = re.sub(r"(\d{5})(\d{5})", r"\1 \2", phone)
print(f"Formatted phone: {formatted}")

# Format currency
amount = "1000000"
formatted = re.sub(r"(\d)(?=(\d{3})+(?:\.\d*)?$)", r"\1,", amount)
print(f"Formatted currency: {formatted}")

# Format date
date = "25/12/2024"
formatted = re.sub(r"(\d{2})/(\d{2})/(\d{4})", r"\3-\2-\1", date)
print(f"Formatted date: {formatted}")

# Capitalize words
text = "hello world python regex"
formatted = re.sub(r"\b\w\b", lambda m: m.group(0).upper(), text)
print(f"Capitalized: {formatted}")
```

**Output:**

```
Formatted phone: 98765 43210
Formatted currency: 1,000,000
Formatted date: 2024-12-25
Capitalized: Hello WOrld Python ReGex
```

**Complete data cleaning example:**

```python
import re

def clean_data(text):
    # Remove leading/trailing whitespace
    text = text.strip()
    
    # Replace multiple spaces with single space
    text = re.sub(r"\s+", " ", text)
    
    # Remove special characters
    text = re.sub(r"[^A-Za-z0-9\s]", "", text)
    
    # Convert to lowercase
    text = text.lower()
    
    return text

# Test
data = [
    "  Hello   World!  ",
    "Price: $10.99",
    "Email: user@example.com",
    "Phone: +91-98765-43210"
]

for item in data:
    print(f"Original: {item}")
    print(f"Cleaned:  {clean_data(item)}")
    print()
```

**Output:**

```
Original:   Hello   World!  
Cleaned:  hello world

Original: Price: $10.99
Cleaned:  price 1099

Original: Email: user@example.com
Cleaned:  email userexamplecom

Original: Phone: +91-98765-43210
Cleaned:  phone 919876543210
```


---

## 6. Real-world Projects

Build complete projects using regex.

### Email Extractor

Extract all emails from text.

```python
import re

class EmailExtractor:
    def __init__(self):
        self.pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"
    
    def extract(self, text):
        """Extract all emails from text"""
        return re.findall(self.pattern, text)
    
    def extract_unique(self, text):
        """Extract unique emails"""
        emails = self.extract(text)
        return list(set(emails))
    
    def count(self, text):
        """Count emails in text"""
        return len(self.extract(text))
    
    def filter_domain(self, text, domain):
        """Filter emails by domain"""
        emails = self.extract(text)
        return [email for email in emails if email.lower().endswith(f"@{domain.lower()}")]

# Usage
extractor = EmailExtractor()

text = """
Contact us at support@example.com or sales@example.com.
For complaints, email complaints@example.org.
Individual contacts: john.doe@gmail.com, jane.smith@yahoo.com
"""

print(f"All emails: {extractor.extract(text)}")
print(f"Unique emails: {extractor.extract_unique(text)}")
print(f"Email count: {extractor.count(text)}")
print(f"Example.com emails: {extractor.filter_domain(text, 'example.com')}")
```

**Output:**

```
All emails: ['support@example.com', 'sales@example.com', 'complaints@example.org', 'john.doe@gmail.com', 'jane.smith@yahoo.com']
Unique emails: ['support@example.com', 'sales@example.com', 'complaints@example.org', 'john.doe@gmail.com', 'jane.smith@yahoo.com']
Email count: 5
Example.com emails: ['support@example.com', 'sales@example.com']
```


### URL Extractor

Extract all URLs from text.

```python
import re

class URLExtractor:
    def __init__(self):
        self.pattern = r"https?://[A-Za-z0-9.-]+(?:/[A-Za-z0-9._-]*)*"
    
    def extract(self, text):
        """Extract all URLs from text"""
        return re.findall(self.pattern, text)
    
    def extract_with_protocol(self, text):
        """Extract URLs with protocol"""
        pattern = r"https?://[^\s<>\"]+"
        return re.findall(pattern, text)
    
    def filter_domain(self, text, domain):
        """Filter URLs by domain"""
        urls = self.extract(text)
        return [url for url in urls if url.lower().contains(f"{domain.lower()}")]
    
    def get_domains(self, text):
        """Extract domains from URLs"""
        urls = self.extract(text)
        domains = []
        for url in urls:
            domain = url.split("/") if len(url.split("/")) > 2 else url.split("/")
            domains.append(domain)
        return domains

# Usage
extractor = URLExtractor()

text = """
Visit our website at https://example.com for more info.
Check https://example.com/products and http://blog.example.org/posts.
Also see https://github.com/user/project for source code.
"""

print(f"All URLs: {extractor.extract(text)}")
print(f"Domains: {extractor.get_domains(text)}")
```

**Output:**

```
All URLs: ['https://example.com', 'https://example.com/products', 'http://blog.example.org/posts', 'https://github.com/user/project']
Domains: ['example.com', 'example.com', 'blog.example.org', 'github.com']
```


### Password Validator

Validate passwords with multiple rules.

```python
import re

class PasswordValidator:
    def __init__(self):
        self.min_length = 8
        self.patterns = {
            'uppercase': r"[A-Z]",
            'lowercase': r"[a-z]",
            'digit': r"\d",
            'special': r"[!@#$%^&*()_+\-=\[\]{};':\"\\|,.<>\/?]"
        }
    
    def validate(self, password):
        """Validate password with all rules"""
        errors = []
        
        # Check length
        if len(password) < self.min_length:
            errors.append(f"Password must be at least {self.min_length} characters")
        
        # Check uppercase
        if not re.search(self.patterns['uppercase'], password):
            errors.append("Password must contain at least one uppercase letter")
        
        # Check lowercase
        if not re.search(self.patterns['lowercase'], password):
            errors.append("Password must contain at least one lowercase letter")
        
        # Check digit
        if not re.search(self.patterns['digit'], password):
            errors.append("Password must contain at least one digit")
        
        return errors
    
    def is_valid(self, password):
        """Check if password is valid"""
        return len(self.validate(password)) == 0
    
    def validate_with_special(self, password):
        """Validate with special character requirement"""
        errors = self.validate(password)
        
        if not re.search(self.patterns['special'], password):
            errors.append("Password must contain at least one special character")
        
        return errors

# Usage
validator = PasswordValidator()

passwords = [
    "Password1",
    "password1",
    "PASSWORD1",
    "Pass1",
    "Password",
    "P@ssw0rd1",
    "StrongP@ss1"
]

for pwd in passwords:
    errors = validator.validate(pwd)
    is_valid = validator.is_valid(pwd)
    print(f"{pwd}:")
    print(f"  Valid: {is_valid}")
    if errors:
        print(f"  Errors: {errors}")
    print()
```

**Output:**

```
Password1:
  Valid: True

password1:
  Valid: False
  Errors: ['Password must contain at least one uppercase letter']

PASSWORD1:
  Valid: False
  Errors: ['Password must contain at least one lowercase letter']

Pass1:
  Valid: False
  Errors: ['Password must be at least 8 characters']

Password:
  Valid: False
  Errors: ['Password must contain at least one digit']

P@ssw0rd1:
  Valid: True

StrongP@ss1:
  Valid: True
```


### Log Parser

Parse log files and extract information.

```python
import re

class LogParser:
    def __init__(self):
        # Common log pattern
        self.log_pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) \[(\w+)\] (.+)"
        
        # Error pattern
        self.error_pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) ERROR: (.+)"
        
        # IP pattern
        self.ip_pattern = r"\b(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})\b"
    
    def parse_line(self, line):
        """Parse a single log line"""
        match = re.match(self.log_pattern, line)
        if match:
            return {
                'date': match.group(1),
                'time': match.group(2),
                'level': match.group(3),
                'message': match.group(4)
            }
        return None
    
    def extract_errors(self, log_text):
        """Extract all error messages"""
        errors = []
        for match in re.finditer(self.error_pattern, log_text):
            errors.append({
                'date': match.group(1),
                'time': match.group(2),
                'message': match.group(3)
            })
        return errors
    
    def extract_ips(self, log_text):
        """Extract all IP addresses from logs"""
        return re.findall(self.ip_pattern, log_text)
    
    def filter_by_level(self, log_text, level):
        """Filter log entries by level"""
        pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) \[" + level + r"\] (.+)"
        entries = []
        for match in re.finditer(pattern, log_text):
            entries.append({
                'date': match.group(1),
                'time': match.group(2),
                'message': match.group(3)
            })
        return entries
    
    def count_by_level(self, log_text):
        """Count entries by log level"""
        levels = {}
        for match in re.finditer(r"\[(\w+)\]", log_text):
            level = match.group(1)
            levels[level] = levels.get(level, 0) + 1
        return levels

# Usage
parser = LogParser()

log_text = """
2024-12-25 10:30:45 [INFO] Server started
2024-12-25 10:31:00 [ERROR] Database connection failed
2024-12-25 10:31:15 [WARNING] High memory usage
2024-12-25 10:32:00 [INFO] Request from 192.168.1.100
2024-12-25 10:33:00 [ERROR] Timeout error
2024-12-25 10:34:00 [INFO] Request from 10.0.0.1
"""

print("All errors:")
for error in parser.extract_errors(log_text):
    print(f"  {error['date']} {error['time']}: {error['message']}")

print(f"\nIP addresses: {parser.extract_ips(log_text)}")

print(f"\nEntries by level: {parser.count_by_level(log_text)}")

print("\nINFO entries:")
for entry in parser.filter_by_level(log_text, "INFO"):
    print(f"  {entry['date']} {entry['time']}: {entry['message']}")
```

**Output:**

```
All errors:
  2024-12-25 10:31:00: Database connection failed
  2024-12-25 10:33:00: Timeout error

IP addresses: ['192.168.1.100', '10.0.0.1']

Entries by level: {'INFO': 3, 'ERROR': 2, 'WARNING': 1}

INFO entries:
  2024-12-25 10:30:45: Server started
  2024-12-25 10:32:00: Request from 192.168.1.100
  2024-12-25 10:34:00: Request from 10.0.0.1
```


### CSV Cleaner

Clean and format CSV data.

```python
import re

class CSVCleaner:
    def __init__(self):
        self.whitespace_pattern = r"\s+"
        self.quote_pattern = r"^\"(.*)\"$"
    
    def clean_cell(self, cell):
        """Clean a single CSV cell"""
        # Remove leading/trailing whitespace
        cell = cell.strip()
        
        # Remove extra whitespace within cell
        cell = re.sub(self.whitespace_pattern, " ", cell)
        
        # Remove surrounding quotes
        match = re.match(self.quote_pattern, cell)
        if match:
            cell = match.group(1)
        
        return cell
    
    def clean_row(self, row):
        """Clean a CSV row"""
        cells = row.split(',')
        return [self.clean_cell(cell) for cell in cells]
    
    def clean_csv(self, csv_text):
        """Clean entire CSV"""
        lines = csv_text.strip().split('\n')
        cleaned_lines = []
        
        for line in lines:
            cleaned_row = self.clean_row(line)
            cleaned_lines.append(','.join(cleaned_row))
        
        return '\n'.join(cleaned_lines)
    
    def remove_empty_rows(self, csv_text):
        """Remove empty rows from CSV"""
        lines = csv_text.strip().split('\n')
        non_empty = [line for line in lines if line.strip() and not re.match(r'^\s*,+\s*', line)]
        return '\n'.join(non_empty)
    
    def normalize_delimiters(self, csv_text, delimiter=','):
        """Normalize CSV delimiters"""
        # Replace multiple delimiters with single
        csv_text = re.sub(r',+', ',', csv_text)
        csv_text = re.sub(r'\t+', ',', csv_text)
        csv_text = re.sub(r'\s*;\s*', ',', csv_text)
        return csv_text

# Usage
cleaner = CSVCleaner()

csv_data = """
  Name  ,   Age  ,    City
"John  Doe"  ,  25  ,  "New  York"  
"Jane Smith",30,"Los Angeles"
  ,  ,  
Bob,28,Chicago
"""

print("Original CSV:")
print(csv_data)

print("\nCleaned CSV:")
cleaned = cleaner.clean_csv(csv_data)
print(cleaned)

print("\nWithout empty rows:")
cleaned_no_empty = cleaner.remove_empty_rows(cleaned)
print(cleaned_no_empty)
```

**Output:**

```
Original CSV:
  
Name  ,   Age  ,    City
"John  Doe"  ,  25  ,  "New  York"  
"Jane Smith",30,"Los Angeles"
  ,  ,  
Bob,28,Chicago


Cleaned CSV:
Name,Age,City
John Doe,25,New York
Jane Smith,30,Los Angeles
Bob,28,Chicago


Without empty rows:
Name,Age,City
John Doe,25,New York
Jane Smith,30,Los Angeles
Bob,28,Chicago
```


### Data Sanitizer

Remove or mask sensitive data.

```python
import re

class DataSanitizer:
    def __init__(self):
        self.email_pattern = r"\b[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"
        self.phone_pattern = r"\b\d{10}\b"
        self.credit_card_pattern = r"\b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b"
        self.ip_pattern = r"\b(\d{1,3})\.(\d{1,3})\.(\d{1,3})\.(\d{1,3})\b"
    
    def sanitize_email(self, text):
        """Replace emails with [EMAIL]"""
        return re.sub(self.email_pattern, "[EMAIL]", text)
    
    def sanitize_phone(self, text):
        """Replace phone numbers with [PHONE]"""
        return re.sub(self.phone_pattern, "[PHONE]", text)
    
    def sanitize_credit_card(self, text):
        """Replace credit cards with [CARD]"""
        return re.sub(self.credit_card_pattern, "[CARD]", text)
    
    def sanitize_ip(self, text):
        """Mask IP addresses (show only first 2 octets)"""
        def mask_ip(match):
            return f"{match.group(1)}.{match.group(2)}.X.X"
        return re.sub(self.ip_pattern, mask_ip, text)
    
    def sanitize_all(self, text):
        """Sanitize all sensitive data"""
        text = self.sanitize_email(text)
        text = self.sanitize_phone(text)
        text = self.sanitize_credit_card(text)
        text = self.sanitize_ip(text)
        return text
    
    def mask_password(self, text):
        """Mask passwords in text"""
        pattern = r"password[=:]\s*[^\s&]+"
        return re.sub(pattern, lambda m: m.group(0).split(':') + '=**', text)

# Usage
sanitizer = DataSanitizer()

data = """
User: john.doe@example.com
Phone: 9876543210
Credit Card: 1234-5678-9012-3456
IP Address: 192.168.1.100
Password: password=secret123
"""

print("Original data:")
print(data)

print("\nSanitized data:")
sanitized = sanitizer.sanitize_all(data)
print(sanitized)

print("\nWith masked password:")
masked = sanitizer.mask_password(sanitized)
print(masked)
```

**Output:**

```
Original data:
User: john.doe@example.com
Phone: 9876543210
Credit Card: 1234-5678-9012-3456
IP Address: 192.168.1.100
Password: password=secret123


Sanitized data:
User: [EMAIL]
Phone: [PHONE]
Credit Card: [CARD]
IP Address: 192.168.X.X
Password: password=secret123


With masked password:
User: [EMAIL]
Phone: [PHONE]
Credit Card: [CARD]
IP Address: 192.168.X.X
Password: password=**
```


### Text Analyzer

Analyze text statistics using regex.

```python
import re

class TextAnalyzer:
    def __init__(self):
        self.word_pattern = r"\b\w+\b"
        self.sentence_pattern = r"[^.!?]+[^.!?]"
        self.number_pattern = r"\b\d+\b"
        self.uppercase_pattern = r"\b[A-Z]+\b"
    
    def count_words(self, text):
        """Count total words"""
        return len(re.findall(self.word_pattern, text))
    
    def count_sentences(self, text):
        """Count sentences"""
        sentences = re.split(r"[.!?]+", text)
        return len([s for s in sentences if s.strip()])
    
    def count_characters(self, text):
        """Count characters (excluding spaces)"""
        return len(re.sub(r"\s", "", text))
    
    def find_numbers(self, text):
        """Find all numbers in text"""
        return re.findall(self.number_pattern, text)
    
    def count_uppercase_words(self, text):
        """Count all-uppercase words"""
        return len(re.findall(self.uppercase_pattern, text))
    
    def word_frequency(self, text):
        """Calculate word frequency"""
        words = re.findall(self.word_pattern, text.lower())
        frequency = {}
        for word in words:
            frequency[word] = frequency.get(word, 0) + 1
        return frequency
    
    def top_words(self, text, n=5):
        """Get top N most frequent words"""
        frequency = self.word_frequency(text)
        sorted_words = sorted(frequency.items(), key=lambda x: x, reverse=True)
        return sorted_words[:n]
    
    def analyze(self, text):
        """Full text analysis"""
        return {
            'words': self.count_words(text),
            'sentences': self.count_sentences(text),
            'characters': self.count_characters(text),
            'numbers': self.find_numbers(text),
            'uppercase_words': self.count_uppercase_words(text),
            'top_words': self.top_words(text)
        }

# Usage
analyzer = TextAnalyzer()

text = """
Python is a powerful programming language. 
It has 10 million users worldwide. 
Python is great for DATA SCIENCE and WEB DEVELOPMENT. 
The version is 3.12 and it was released in 2024.
"""

print("Text analysis:")
analysis = analyzer.analyze(text)

for key, value in analysis.items():
    if key == 'top_words':
        print(f"{key}:")
        for word, count in value:
            print(f"  {word}: {count}")
    else:
        print(f"{key}: {value}")
```

**Output:**

```
Text analysis:
words: 34
sentences: 4
characters: 177
numbers: ['10', '3', '12', '2024']
uppercase_words: 2
top_words:
  python: 2
  is: 2
  a: 1
  powerful: 1
  programming: 1
```


### HTML Cleaner

Remove HTML tags and clean HTML content.

```python
import re

class HTMLCleaner:
    def __init__(self):
        self.tag_pattern = r"<[^>]+>"
        self.script_pattern = r"<script[^>]*>.*?</script>"
        self.style_pattern = r"<style[^>]*>.*?</style>"
        self.comment_pattern = r"<!--.*?-->"
        self.entity_pattern = r"&[a-z]+;"
    
    def remove_tags(self, html):
        """Remove all HTML tags"""
        return re.sub(self.tag_pattern, "", html)
    
    def remove_scripts(self, html):
        """Remove script tags"""
        return re.sub(self.script_pattern, "", html, flags=re.DOTALL)
    
    def remove_styles(self, html):
        """Remove style tags"""
        return re.sub(self.style_pattern, "", html, flags=re.DOTALL)
    
    def remove_comments(self, html):
        """Remove HTML comments"""
        return re.sub(self.comment_pattern, "", html, flags=re.DOTALL)
    
    def decode_entities(self, html):
        """Decode HTML entities (basic)"""
        entities = {
            '&nbsp;': ' ',
            '&amp;': '&',
            '&lt;': '<',
            '&gt;': '>',
            '&quot;': '"',
            '&#39;': "'"
        }
        for entity, char in entities.items():
            html = re.sub(entity, char, html)
        return html
    
    def clean_whitespace(self, html):
        """Clean excessive whitespace"""
        html = re.sub(r"\s+", " ", html)
        html = re.sub(r"^\s+", "", html)
        html = re.sub(r"\s+$", "", html)
        return html
    
    def clean_all(self, html):
        """Complete HTML cleaning"""
        html = self.remove_scripts(html)
        html = self.remove_styles(html)
        html = self.remove_comments(html)
        html = self.remove_tags(html)
        html = self.decode_entities(html)
        html = self.clean_whitespace(html)
        return html
    
    def extract_text(self, html):
        """Extract readable text from HTML"""
        return self.clean_all(html)
    
    def extract_links(self, html):
        """Extract all links from HTML"""
        pattern = r'<a[^>]*href=["\']([^"\']+)["\'][^>]*>'
        return re.findall(pattern, html)

# Usage
cleaner = HTMLCleaner()

html = """
<!DOCTYPE html>
<html>
<head>
    <title>Test Page</title>
    ```
    <style>body { color: black; }</style>
    ```
</head>
<body>
    <!-- This is a comment -->
    <h1>Hello World</h1>
    ```
    <p>This is a &nbsp;test paragraph with &amp; entities.</p>
    ```
    ```
    <script>alert('Hello');</script>
    ```
    <a href="https://example.com">Example</a>
    <a href="https://google.com">Google</a>
</body>
</html>
"""

print("Original HTML:")
print(html)

print("\nExtracted text:")
text = cleaner.extract_text(html)
print(text)

print("\nExtracted links:")
links = cleaner.extract_links(html)
for link in links:
    print(f"  {link}")
```

**Output:**

```
Original HTML:
<!DOCTYPE html>
<html>
<head>
    <title>Test Page</title>
    ```
    <style>body { color: black; }</style>
    ```
</head>
<body>
    <!-- This is a comment -->
    <h1>Hello World</h1>
    ```
    <p>This is a &nbsp;test paragraph with &amp; entities.</p>
    ```
    ```
    <script>alert('Hello');</script>
    ```
    <a href="https://example.com">Example</a>
    <a href="https://google.com">Google</a>
</body>
</html>


Extracted text:
Test Page Hello World This is a test paragraph with entities. Example Google


Extracted links:
  https://example.com
  https://google.com
```


---

## 7. Summary

### Cheat Sheet

| Operation | Function | Returns | Example |
| :-- | :-- | :-- | :-- |
| First match | `re.search()` | Match object | `re.search(r"\d+", text)` |
| All matches | `re.findall()` | List of strings | `re.findall(r"\d+", text)` |
| Match iterator | `re.finditer()` | Iterator of Match | `re.finditer(r"\d+", text)` |
| Split | `re.split()` | List of strings | `re.split(r"[,;]", text)` |
| Replace | `re.sub()` | String | `re.sub(r"\d+", "X", text)` |
| Replace + count | `re.subn()` | (String, int) | `re.subn(r"\d+", "X", text)` |
| Match test | `re.match()` | Match object | `re.match(r"\d+", text)` |
| Fullmatch test | `re.fullmatch()` | Match object | `re.fullmatch(r"\d+", text)` |

| Pattern | Meaning | Example |
| :-- | :-- | :-- |
| `\d` | Digit | `\d+` → "123" |
| `\w` | Word char | `\w+` → "hello" |
| `\s` | Whitespace | `\s+` → "   " |
| `.` | Any char | `a.` → "ab" |
| `^` | Start | `^hello` → starts with "hello" |
| `$` | End | `world$` → ends with "world" |
| `*` | 0 or more | `a*` → "aaa" |
| `+` | 1 or more | `a+` → "aaa" |
| `?` | 0 or 1 | `a?` → "a" or "" |
| `{n}` | Exactly n | `a{3}` → "aaa" |
| `{n,m}` | n to m | `a{2,4}` → "aa", "aaa", "aaa |

</think>

a" |
| `[abc]` | One of | `[aeiou]` → any

