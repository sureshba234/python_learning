<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# \# ROLE

You are a Python Regex Expert, Technical Author, and Programming Instructor.

# TASK

Create a COMPLETE Markdown guide:

# Python Regular Expressions Part 1

## Foundations, Syntax, and Core Matching

# OUTPUT RULES

- Generate ONLY Markdown.
- Include TOC.
- Beginner → Advanced explanations.
- Include examples for every topic.
- Include tables and diagrams where useful.


# TOPICS

## 1. Introduction to Regular Expressions

- What is Regex
- History
- Why Regex Exists
- Regex vs String Methods
- Advantages
- Disadvantages
- Real-world Applications


## 2. Python re Module

- Importing re
- Regex Engine Basics
- Pattern Matching Process
- Match Objects Overview

Functions:

- re.match()
- re.search()
- re.fullmatch()

Examples and comparisons.

## 3. Regex Literals

- Literal Characters
- Exact Matching
- Escaping Characters


## 4. Metacharacters

Cover in depth:

.
^
\$
*
+
?
{}
[]
()
|
\

For each:

- Meaning
- Syntax
- Examples
- Common mistakes


## 5. Character Classes

- Sets
- Ranges
- Negated Sets
- \d
- \D
- \w
- \W
- \s
- \S

Unicode behavior.

## 6. Quantifiers

-     * 
-     + 
- ?
- {n}
- {n,}
- {n,m}

Greedy Matching

Lazy Matching

Examples

## 7. Anchors

- ^
- \$
- \A
- \Z
- \b
- \B

Practical Examples

## 8. End of Part Summary

- Key Takeaways
- Quick Revision Notes
- Cheat Sheet
- Exercises with Solutions

```markdown
# Python Regular Expressions Part 1: Foundations, Syntax, and Core Matching

## Table of Contents

1. [Introduction to Regular Expressions](#1-introduction-to-regular-expressions)
   - [What is Regex](#what-is-regex)
   - [History](#history)
   - [Why Regex Exists](#why-regex-exists)
   - [Regex vs String Methods](#regex-vs-string-methods)
   - [Advantages](#advantages)
   - [Disadvantages](#disadvantages)
   - [Real-world Applications](#real-world-applications)

2. [Python re Module](#2-python-re-module)
   - [Importing re](#importing-re)
   - [Regex Engine Basics](#regex-engine-basics)
   - [Pattern Matching Process](#pattern-matching-process)
   - [Match Objects Overview](#match-objects-overview)
   - [Core Functions](#core-functions)

3. [Regex Literals](#3-regex-literals)
   - [Literal Characters](#literal-characters)
   - [Exact Matching](#exact-matching)
   - [Escaping Characters](#escaping-characters)

4. [Metacharacters](#4-metacharacters)
   - [Dot (.)](#dot-)
   - [Caret (^)](#caret-)
   - [Dollar ($)](#dollar-)
   - [Star (*)](#star-)
   - [Plus (+)](#plus-)
   - [Question Mark (?)](#question-mark-)
   - [Braces ({})](#braces-)
   - [Brackets ([])](#brackets-)
   - [Parentheses (())](#parentheses-)
   - [Pipe (|)](#pipe-)
   - [Backslash (\)](#backslash-)

5. [Character Classes](#5-character-classes)
   - [Sets](#sets)
   - [Ranges](#ranges)
   - [Negated Sets](#negated-sets)
   - [\d, \D](#d-d)
   - [\w, \W](#w-w)
   - [\s, \S](#s-s)
   - [Unicode Behavior](#unicode-behavior)

6. [Quantifiers](#6-quantifiers)
   - [Basic Quantifiers](#basic-quantifiers)
   - [Quantifier Syntax](#quantifier-syntax)
   - [Greedy Matching](#greedy-matching)
   - [Lazy Matching](#lazy-matching)

7. [Anchors](#7-anchors)
   - [^ and $](#^-and-)
   - [\A and \Z](#a-and-z)
   - [\b and \B](#b-and-b)

8. [End of Part Summary](#8-end-of-part-summary)
   - [Key Takeaways](#key-takeaways)
   - [Quick Revision Notes](#quick-revision-notes)
   - [Cheat Sheet](#cheat-sheet)
   - [Exercises with Solutions](#exercises-with-solutions)

---

## 1. Introduction to Regular Expressions

### What is Regex

**Regular Expressions** (regex or regexp) are powerful patterns used to match, search, and manipulate text. A regex pattern describes a set of strings using a concise syntax, allowing you to find complex text patterns that would be difficult or impossible with standard string operations.

```python
import re

# Simple regex pattern to match "hello"
pattern = r"hello"
text = "hello world"

if re.search(pattern, text):
    print("Found 'hello' in the text!")  # Found 'hello' in the text!
```


### History

| Year | Event |
| :-- | :-- |
| 1950s | Stephen Kleene introduces "regular events" in mathematical logic |
| 1968 | Regex implemented in Unix text editors (ed, grep) |
| 1970s | Perl languages adopt and extend regex syntax |
| 1980s | Henry Spencer develops regex for BSD Unix |
| 1990s | Regex becomes standard in most programming languages |
| 2000s | Unicode support added to regex engines |

Regex originated from mathematical theory in the 1950s and became practical with Unix tools in the 1960s-70s.

### Why Regex Exists

Regex exists to solve three fundamental problems:

1. **Complex Pattern Matching**: Finding text patterns beyond simple equality
2. **Text Validation**: Ensuring input matches expected formats (emails, phone numbers)
3. **Text Transformation**: Extracting and replacing complex patterns efficiently

Without regex, you'd need multiple nested conditionals and loops to match patterns like "all words starting with 'a' and ending with 'e'".

### Regex vs String Methods

| Operation | String Method | Regex |
| :-- | :-- | :-- |
| Exact match | `text == "hello"` | `r"hello"` |
| Contains | `text.contains("hello")` | `r"hello"` |
| Start with | `text.startswith("hello")` | `r"^hello"` |
| End with | `text.endswith("hello")` | `r"hello$" ` |
| Find digit | Manual loop | `r"\d"` |
| Find email | Impossible | `r"\w+@\w+\.\w+"` |
| Case-insensitive | `text.lower()` | `re.IGNORECASE` |

```python
# String method approach (limited)
text = "Hello World"
if text.startswith("Hello"):
    print("Starts with Hello")

# Regex approach (powerful)
import re
if re.search(r"^Hello", text):
    print("Starts with Hello")
    
# Find all digits (string methods can't do this easily)
digits = re.findall(r"\d", "Price: $123.45")  # ['1', '2', '3', '4', '5']
```


### Advantages

- ✅ **Concise**: Complex patterns in single lines
- ✅ **Powerful**: Match patterns impossible with string methods
- ✅ **Universal**: Same syntax across programming languages
- ✅ **Efficient**: Optimized regex engines for fast matching
- ✅ **Flexible**: Support for groups, alternation, and quantifiers
- ✅ **Readable**: Well-written regex is self-documenting


### Disadvantages

- ❌ **Complexity**: Can become unreadable ("regex soup")
- ❌ **Performance**: Poorly written regex can be slow
- ❌ **Debugging**: Hard to debug complex patterns
- ❌ **Learning Curve**: Requires time to master
- ❌ **Overuse**: Not needed for simple string operations

```python
# Good regex (clear and concise)
email_pattern = r"\b[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b"

# Bad regex (unreadable "regex soup")
bad_pattern = r"^(?:[a-z0-9!#$%&'*+-/=?^_{|}~])@((?:[a-z0-9])(?:[a-z0-9-]{0,61}[a-z0-9])?\.)([a-z]{2,6})$"
```


### Real-world Applications

| Application | Regex Pattern Example | Use Case |
| :-- | :-- | :-- |
| **Email Validation** | `r"\w+@\w+\.\w+"` | Validate user input |
| **Phone Numbers** | `r"\d{3}-\d{3}-\d{4}"` | Format phone numbers |
| **URL Extraction** | `r"https?://\S+"` | Find links in text |
| **Password Validation** | `r"^.{8,}$"` | Min 8 characters |
| **Data Cleaning** | `r"\s+"` | Remove extra spaces |
| **Log Parsing** | `r"\d{4}-\d{2}-\d{2}"` | Extract dates from logs |
| **Code Analysis** | `r"def\s+\w+"` | Find function definitions |
| **Financial Data** | `r"\$[\d,]+(\.\d{2})?"` | Match dollar amounts |

```python
# Extract all URLs from text
text = "Visit https://example.com or http://test.org for info"
urls = re.findall(r"https?://\S+", text)
print(urls)  # ['https://example.com', 'http://test.org']

# Validate phone number format
phone = "123-456-7890"
if re.match(r"\d{3}-\d{3}-\d{4}", phone):
    print("Valid phone format!")  # Valid phone format!
```


---

## 2. Python re Module

### Importing re

The `re` module is Python's built-in regular expression engine:

```python
import re

# Now you can use all re functions
pattern = r"hello"
text = "hello world"
match = re.search(pattern, text)
```


### Regex Engine Basics

Python's regex engine follows these rules:

1. **Left-to-right matching**: Scans text from start to end
2. **First match wins**: Returns the first successful match
3. **Greedy by default**: Matches as much as possible
4. **Case-sensitive**: Except with `re.IGNORECASE` flag
```python
import re

text = "abc123def456"

# Engine scans left-to-right
match = re.search(r"\d+", text)
print(match.group())  # 123 (first number sequence)
```


### Pattern Matching Process

```
┌─────────────────────────────────────────────────┐
│         Regex Matching Process                   │
├─────────────────────────────────────────────────┤
│ 1. Pattern is compiled into internal format     │
│ 2. Engine scans text from left to right         │
│ 3. At each position, tries to match pattern     │
│ 4. If match fails, moves to next position       │
│ 5. Returns first successful match or None       │
└─────────────────────────────────────────────────┘
```

```python
import re

pattern = r"\d+"
text = "abc123def"

# Step-by-step matching:
# Position 0 ('a'): fails
# Position 1 ('b'): fails
# Position 2 ('c'): fails
# Position 3 ('1'): matches "123" ✓
match = re.search(pattern, text)
print(match.group())  # 123
```


### Match Objects Overview

When a regex matches, it returns a **Match object** containing details:


| Method/Attribute | Description |
| :-- | :-- |
| `.group()` | Returns the matched text |
| `.group(0)` | Same as `.group()` |
| `.group(1)` | Returns first captured group |
| `.start()` | Start position of match |
| `.end()` | End position of match |
| `.span()` | Returns `(start, end)` tuple |
| `.string` | Original string searched |

```python
import re

pattern = r"(\w+)@(\w+\.\w+)"
text = "Contact: user@example.com"

match = re.search(pattern, text)

if match:
    print(match.group())      # user@example.com (full match)
    print(match.group(1))     # user (first group)
    print(match.group(2))     # example.com (second group)
    print(match.start())      # 9 (start position)
    print(match.end())        # 24 (end position)
    print(match.span())       # (9, 24)
    print(match.string)       # Contact: user@example.com
```


### Core Functions

#### re.match()

**Matches pattern at the START of string only.**

```python
import re

pattern = r"hello"
text1 = "hello world"
text2 = "say hello"

print(re.match(pattern, text1))  # Match object (matches at start)
print(re.match(pattern, text2))  # None (doesn't match at start)
```

**Key point**: `re.match()` only checks if pattern matches at position 0.

```python
# Equivalent to using ^ anchor
re.match(r"hello", text)  # Same as re.search(r"^hello", text)
```


#### re.search()

**Searches for pattern ANYWHERE in string.**

```python
import re

pattern = r"hello"
text1 = "hello world"
text2 = "say hello today"

print(re.search(pattern, text1))  # Match object
print(re.search(pattern, text2))  # Match object (found in middle)
```

**Key point**: `re.search()` is the most commonly used function.

```python
text = "The price is $123.45"
match = re.search(r"\$[\d.]+", text)
if match:
    print(match.group())  # $123.45
```


#### re.fullmatch()

**Matches pattern against ENTIRE string.**

```python
import re

pattern = r"hello"
text1 = "hello"
text2 = "hello world"
text3 = "say hello"

print(re.fullmatch(pattern, text1))  # Match object (entire string matches)
print(re.fullmatch(pattern, text2))  # None (string is longer)
print(re.fullmatch(pattern, text3))  # None (string doesn't match)
```

**Key point**: `re.fullmatch()` requires the entire string to match the pattern.

```python
# Validate exact format
phone = "123-456-7890"
if re.fullmatch(r"\d{3}-\d{3}-\d{4}", phone):
    print("Valid phone!")  # Valid phone!
```


#### Function Comparison Table

| Function | Matches Start | Matches Anywhere | Matches Entire String |
| :-- | :-- | :-- | :-- |
| `re.match()` | ✅ Yes | ❌ No | ❌ No |
| `re.search()` | ❌ No | ✅ Yes | ❌ No |
| `re.fullmatch()` | ❌ No | ❌ No | ✅ Yes |

```python
import re

text = "hello world"
pattern = r"world"

print(re.match(pattern, text))    # None (not at start)
print(re.search(pattern, text))   # Match object (found anywhere)
print(re.fullmatch(pattern, text)) # None (not entire string)
```


#### Practical Examples

```python
import re

# Example 1: Find email
text = "Contact us at support@example.com"
match = re.search(r"\w+@\w+\.\w+", text)
if match:
    print(match.group())  # support@example.com

# Example 2: Validate username (letters only, 3-10 chars)
username = "JOHN"
if re.fullmatch(r"[A-Za-z]{3,10}", username):
    print("Valid username!")  # Valid username!

# Example 3: Check if line starts with number
line = "123 items"
if re.match(r"\d", line):
    print("Starts with number")  # Starts with number
```


---

## 3. Regex Literals

### Literal Characters

**Literal characters** match themselves exactly. They are the simplest regex elements.

```python
import re

# Match literal "hello"
pattern = r"hello"
text1 = "hello world"
text2 = "say hello"

print(re.search(pattern, text1))  # Match object
print(re.search(pattern, text2))  # Match object

# Case-sensitive by default
print(re.search(r"Hello", text1))  # None (capital H different)
```

**Common literal characters**:

- Letters: `a`, `B`, `z`
- Numbers: `0`, `1`, `9`
- Most symbols: `#`, `$`, `%`, `&`


### Exact Matching

Literal characters perform **exact matching** - they match only themselves.

```python
import re

pattern = r"cat"
texts = ["cat", "category", "cat", "dog", "catch"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
cat: cat
category: cat
cat: cat
dog: No match
catch: cat
```

**Note**: Even with exact matching, regex finds the pattern anywhere in the string (unless anchored).

### Escaping Characters

Some characters are **metacharacters** (have special meaning). To match them literally, use **backslash (`\`)**:


| Metacharacter | Escaped Version | Matches |
| :-- | :-- | :-- |
| `.` | `\.` | dot |
| `*` | `\*` | asterisk |
| `+` | `\+` | plus sign |
| `?` | `\?` | question mark |
| `^` | `\^` | caret |
| `$` | `\$` | dollar sign |
| `(` | `\(` | parenthesis |
| `)` | `\)` | parenthesis |
| `[` | `\[` | bracket |
| `]` | `\]` | bracket |
| `\` | `\\` | backslash |

```python
import re

# Match literal dot (not "any character")
pattern = r"\."
text1 = "example.com"
text2 = "exampleXcom"

print(re.search(pattern, text1))  # Match object (found dot)
print(re.search(pattern, text2))  # None (no dot)

# Match literal asterisk
pattern = r"\*"
text = "5 * 3 = 15"
print(re.search(pattern, text))  # Match object

# Match backslash itself
pattern = r"\\path"
text = "C:\\Users\\name"
print(re.search(pattern, text))  # Match object
```

**Important**: In Python strings, use **raw strings** (`r""`) to avoid double escaping:

```python
# Without raw string (need double backslash)
pattern = "\\."  # Python sees: \.
re.search(pattern, "example.com")

# With raw string (single backslash)
pattern = r"\."  # Python sees: \.
re.search(pattern, "example.com")
```

**Common mistake**: Forgetting to escape metacharacters:

```python
import re

# WRONG: Matches "any character" followed by "com"
pattern = ".com"
text = "example.com"
match = re.search(pattern, text)
print(match.group())  # ler.com (matches "ler" + "com")

# CORRECT: Matches literal dot + "com"
pattern = r"\.com"
match = re.search(pattern, text)
print(match.group())  # .com
```


---

## 4. Metacharacters

Metacharacters are special characters with reserved meaning in regex. They control how patterns match.

### Dot (.)

**Meaning**: Matches **any single character** except newline (`\n`).

**Syntax**: `.`

```python
import re

pattern = r"c.t"
texts = ["cat", "cut", "cot", "c t", "ct", "cart"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
cat: cat
cut: cut
cot: cot
c t: c t
ct: No match (needs 3 chars)
cart: No match (4 chars between c and t)
```

**Common mistakes**:

1. Thinking `.` matches newline (it doesn't by default)
2. Using `.` when you want literal dot (use `\.`)
```python
# . doesn't match newline
pattern = r"c.t"
text = "c\nt"
print(re.search(pattern, text))  # None

# Match newline with DOTALL flag
print(re.search(pattern, text, re.DOTALL))  # Match object
```


### Caret (^)

**Meaning**: Matches **start of string** (or start of line in multiline mode).

**Syntax**: `^`

```python
import re

pattern = r"^hello"
texts = ["hello world", "say hello", "hello", "Hello world"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
hello world: hello
say hello: No match (hello not at start)
hello: hello
Hello world: No match (case-sensitive)
```

**Common mistakes**:

1. Placing `^` inside pattern (not at start)
2. Forgetting case-sensitivity
```python
# WRONG: ^ inside character class (means "negate")
pattern = r"[^a]"  # Matches any char except 'a'
print(re.search(pattern, "b"))  # Match object

# CORRECT: ^ for start of string
pattern = r"^a"
print(re.search(pattern, "abc"))  # Match object
```


### Dollar (\$)

**Meaning**: Matches **end of string** (or end of line in multiline mode).

**Syntax**: `$`

```python
import re

pattern = r"world$"
texts = ["hello world", "world", "world!", "say world", "worldishere"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
hello world: world
world: world
world!: No match (! after world)
say world: world
worldishere: No match (world not at end)
```

**Common mistakes**:

1. Using `$` when you want literal dollar (use `\$`)
2. Placing `$` incorrectly
```python
# Match literal dollar sign
pattern = r"\$100"
text = "Price: $100"
print(re.search(pattern, text))  # Match object

# $ at end matches end of string
pattern = r"100$"
text = "Price: $100"
print(re.search(pattern, text))  # Match object
```


### Star (*)

**Meaning**: Matches **zero or more** of the preceding element.

**Syntax**: `*`

```python
import re

pattern = r"ab*c"
texts = ["ac", "abc", "abbc", "abbbc", "axc"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
ac: ac (zero 'b's)
abc: abc (one 'b')
abbc: abbc (two 'b's)
abbbc: abbbc (three 'b's)
axc: No match ('x' not 'b')
```

**Key point**: `*` includes **zero occurrences** (unlike `+`).

```python
# * matches zero or more
pattern = r"a*"
text = "bbb"
print(re.search(pattern, text))  # Match object (matches zero 'a's at position 0)
print(re.search(pattern, text).group())  # '' (empty string)
```

**Common mistakes**:

1. Confusing `*` (zero or more) with `+` (one or more)
2. Applying `*` to wrong element
```python
# WRONG: * applies to 'b', not 'ab'
pattern = r"ab*"
text = "a"
print(re.search(pattern, text).group())  # 'a' (zero 'b's)

# CORRECT: Group 'ab' then apply *
pattern = r"(ab)*"
text = "abab"
print(re.search(pattern, text).group())  # 'abab'
```


### Plus (+)

**Meaning**: Matches **one or more** of the preceding element.

**Syntax**: `+`

```python
import re

pattern = r"ab+c"
texts = ["ac", "abc", "abbc", "abbbc", "axc"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
ac: No match (zero 'b's)
abc: abc (one 'b')
abbc: abbc (two 'b's)
abbbc: abbbc (three 'b's)
axc: No match ('x' not 'b')
```

**Key difference**: `+` requires **at least one** occurrence (unlike `*`).

```python
# + requires at least one
pattern = r"a+"
text1 = "bbb"
text2 = "aaab"

print(re.search(pattern, text1))  # None (no 'a')
print(re.search(pattern, text2).group())  # 'aaa'
```

**Common mistakes**:

1. Confusing `+` with `*`
2. Applying `+` to entire pattern instead of single element
```python
# One or more digits
pattern = r"\d+"
text = "Price: $123.45"
print(re.search(pattern, text).group())  # '123'
```


### Question Mark (?)

**Meaning**: Matches **zero or one** of the preceding element (makes it optional).

**Syntax**: `?`

```python
import re

pattern = r"colou?r"
texts = ["color", "colour", "colourr", "colr"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
color: color ('u' optional, zero occurrences)
colour: colour ('u' present, one occurrence)
colourr: No match (two 'u's)
colr: No match (missing 'o')
```

**Key point**: `?` makes the preceding element **optional**.

```python
# Optional hyphen
pattern = r"100(-)?dollars"
texts = ["100 dollars", "100-dollars"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
100 dollars: 100 dollars
100-dollars: 100-dollars
```

**Common mistakes**:

1. Using `?` for "zero or more" (that's `*`)
2. Placing `?` incorrectly
```python
# ? makes element optional
pattern = r"sheets?"
texts = ["sheet", "sheets"]

print(re.search(pattern, "sheet").group())  # 'sheet'
print(re.search(pattern, "sheets").group())  # 'sheets'
```


### Braces ({})

**Meaning**: Matches **exact count** or **range** of the preceding element.

**Syntax**: `{n}`, `{n,}`, `{n,m}`


| Syntax | Meaning | Example |
| :-- | :-- | :-- |
| `{n}` | Exactly n times | `a{3}` = "aaa" |
| `{n,}` | At least n times | `a{2,}` = "aa", "aaa", ... |
| `{n,m}` | Between n and m times | `a{2,4}` = "aa", "aaa", "aaaa" |

```python
import re

# Exactly 3 digits
pattern = r"\d{3}"
texts = ["12", "123", "1234", "12345"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
12: No match (only 2 digits)
123: 123 (exactly 3)
1234: 123 (finds first 3)
12345: 123 (finds first 3)
```

```python
# At least 2 characters
pattern = r"a{2,}"
texts = ["a", "aa", "aaa", "aaaa"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: No match
aa: aa
aaa: aaa
aaaa: aaaa
```

```python
# Between 2 and 4 characters
pattern = r"a{2,4}"
texts = ["a", "aa", "aaa", "aaaa", "aaaaa"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: No match
aa: aa
aaa: aaa
aaaa: aaaa
aaaaa: aaaa (matches first 4)
```

**Common mistakes**:

1. Using braces without preceding element
2. Confusing `{n,m}` with `{n,}`
```python
# Password: 8-12 characters
pattern = r".{8,12}"
password = "mypassword"
print(re.fullmatch(pattern, password))  # Match object

# Too short
password = "short"
print(re.fullmatch(pattern, password))  # None
```


### Brackets ([])

**Meaning**: Matches **any one character** from a set.

**Syntax**: `[abc]`, `[a-z]`, `[^abc]`

```python
import re

# Match any vowel
pattern = r"[aeiou]"
texts = ["cat", "dog", "bird", "apple"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
cat: a
dog: o
bird: i
apple: a
```

```python
# Match digit or letter
pattern = r"[0-9a-zA-Z]"
texts = ["%", "3", "a", "@", "B"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
%: No match
3: 3
a: a
@: No match
B: B
```

**Common mistakes**:

1. Using `|` inside brackets (use commas implicitly)
2. Escaping unnecessarily inside brackets
```python
# WRONG: | inside brackets doesn't mean "or"
pattern = r"[a|b]"  # Matches 'a', '|', or 'b'
print(re.search(pattern, "a"))  # Match

# CORRECT: Just list characters
pattern = r"[ab]"  # Matches 'a' or 'b'
print(re.search(pattern, "a"))  # Match
```


### Parentheses (())

**Meaning**: **Groups** elements and **captures** matched text.

**Syntax**: `(abc)`, `(a|b)`, `(?:abc)`

```python
import re

# Group and capture
pattern = r"(\w+)@(\w+\.\w+)"
text = "Contact: user@example.com"

match = re.search(pattern, text)
if match:
    print(match.group(0))  # user@example.com (full match)
    print(match.group(1))  # user (first capture)
    print(match.group(2))  # example.com (second capture)
```

**Use cases**:

1. **Capturing**: Extract parts of match
2. **Grouping**: Apply quantifiers to multiple elements
3. **Alternation**: Match one of several options
```python
# Group for quantifier
pattern = r"(ab)+c"
texts = ["ac", "abc", "ababc", "abababc"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
ac: No match
abc: abc (one 'ab')
ababc: ababc (two 'ab')
abababc: abababc (three 'ab')
```

```python
# Non-capturing group (no capture)
pattern = r"(?:ab)+c"
match = re.search(pattern, "ababc")
print(match.group())  # ababc
print(match.groups())  # () (no captures)
```

**Common mistakes**:

1. Forgetting to use captured groups
2. Overusing captures when not needed
```python
# Extract phone number parts
pattern = r"(\d{3})-(\d{3})-(\d{4})"
text = "Call: 123-456-7890"

match = re.search(pattern, text)
if match:
    area, first, last = match.groups()
    print(f"Area: {area}, First: {first}, Last: {last}")
    # Area: 123, First: 456, Last: 7890
```


### Pipe (|)

**Meaning**: Matches **either** the pattern before **or** after (alternation).

**Syntax**: `a|b`

```python
import re

# Match "cat" or "dog"
pattern = r"cat|dog"
texts = ["cat", "dog", "bird", "cat and dog", "accordion"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
cat: cat
dog: dog
bird: No match
cat and dog: cat (first match)
accordion: No match ('cat' not present)
```

```python
# Match multiple options
pattern = r"red|green|blue"
color = "The sky is blue"
match = re.search(pattern, color)
print(match.group())  # blue
```

**Common mistakes**:

1. Placing `|` incorrectly
2. Not grouping when needed
```python
# WRONG: | applies to entire pattern incorrectly
pattern = r"http|https://example.com"
# Matches "http" OR "https://example.com"
print(re.search(pattern, "https://example.com").group())  # https

# CORRECT: Group the alternative
pattern = r"(https?://)example.com"
print(re.search(pattern, "https://example.com").group())  # https://example.com
```


### Backslash (\)

**Meaning**: **Escapes** metacharacters or introduces **special sequences**.

**Syntax**: `\.` , `\d`, `\w`, `\s`

```python
import re

# Escape metacharacter (match literal dot)
pattern = r"\."
text = "example.com"
print(re.search(pattern, text).group())  # .
```

```python
# Special sequences
pattern = r"\d+\.\d{2}"  # Match numbers like 123.45
text = "Price: $123.45"
print(re.search(pattern, text).group())  # 123.45
```

**Special sequences introduced by `\`**:


| Sequence | Meaning | Example |
| :-- | :-- | :-- |
| `\d` | Digit | `\d{3}` = "123" |
| `\D` | Non-digit | `\D+` = "abc" |
| `\w` | Word char | `\w+` = "hello" |
| `\W` | Non-word char | `\W+` = "   " |
| `\s` | Whitespace | `\s+` = "  " |
| `\S` | Non-whitespace | `\S+` = "abc" |
| `\n` | Newline |  |
| `\t` | Tab |  |
| `\\` | Backslash |  |

```python
# Match backslash itself
pattern = r"\\n"
text = "line1\\nline2"
print(re.search(pattern, text).group())  # \n
```

**Common mistakes**:

1. Forgetting raw strings in Python
2. Double escaping
```python
# WRONG: Python escapes first, then regex
pattern = "\\d"  # Python sees: \d (correct actually)
# But safer to use raw string

# CORRECT: Use raw string
pattern = r"\d"  # Regex sees: \d
print(re.search(pattern, "123").group())  # 1
```


---

## 5. Character Classes

Character classes match specific types of characters using predefined sets.

### Sets

**Set**: Match any one character from a defined group.

```python
import re

# Match any vowel
pattern = r"[aeiou]"
text = "hello"
match = re.search(pattern, text)
print(match.group())  # e (first vowel found)
```

```python
# Match consonant or digit
pattern = r"[0-9bcdfg]"
texts = ["a", "3", "x", "b"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: No match
3: 3
x: No match
b: b
```


### Ranges

**Range**: Match any character between two characters.

```python
import re

# Match lowercase letter
pattern = r"[a-z]"
texts = ["a", "m", "z", "A", "5"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: a
m: m
z: z
A: No match
5: No match
```

```python
# Match digit
pattern = r"[0-9]"
text = "Price: $123"
print(re.search(pattern, text).group())  # 1
```

**Common ranges**:

- `[a-z]`: Lowercase letters
- `[A-Z]`: Uppercase letters
- `[0-9]`: Digits
- `[a-zA-Z]`: All letters
- `[a-zA-Z0-9]`: Letters and digits


### Negated Sets

**Negated set**: Match any character **NOT** in the set (using `^` inside brackets).

```python
import re

# Match anything except vowel
pattern = r"[^aeiou]"
texts = ["a", "b", "1", " "]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: No match
b: b
1: 1
 :   (space)
```

```python
# Match non-digit sequence
pattern = r"[0-9]+"
text = "abc123def"
print(re.search(pattern, text).group())  # 123

pattern = r"[^0-9]+"
print(re.search(pattern, text).group())  # abc
```

**Note**: `[^...]` is different from `^...` (start of string).

### \d, \D

**`\d`**: Matches any **digit** (0-9).

**`\D`**: Matches any **non-digit** character.

```python
import re

# Match digit
pattern = r"\d"
text = "abc123def"
print(re.search(pattern, text).group())  # 1
```

```python
# Match all digits
pattern = r"\d+"
text = "Order: #12345"
print(re.search(pattern, text).group())  # 12345
```

```python
# Match non-digit
pattern = r"\D+"
text = "abc123def"
print(re.search(pattern, text).group())  # abc
```

```python
# Extract only letters
pattern = r"\D+"
text = "User123Name456"
matches = re.findall(pattern, text)
print(matches)  # ['User', 'Name']
```


### \w, \W

**`\w`**: Matches any **word character** (letters, digits, underscore).

**`\W`**: Matches any **non-word character**.

```python
import re

# Match word character
pattern = r"\w"
text = "a_Z9@"
texts = ["a", "_", "9", "@"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: a
_: _
9: 9
@: No match
```

```python
# Match word (sequence of word chars)
pattern = r"\w+"
text = "hello_world 123 @symbol"
matches = re.findall(pattern, text)
print(matches)  # ['hello_world', '123']
```

```python
# Match non-word characters
pattern = r"\W+"
text = "hello_world 123 @symbol"
matches = re.findall(pattern, text)
print(matches)  # [' ', ' ', ' @']
```

**Note**: `\w` = `[a-zA-Z0-9_]` (in ASCII mode)

### \s, \S

**`\s`**: Matches any **whitespace** character (space, tab, newline).

**`\S`**: Matches any **non-whitespace** character.

```python
import re

# Match whitespace
pattern = r"\s"
texts = [" ", "\t", "\n", "a"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{repr(text)}: {match.group() if match else 'No match'}")
```

**Output**:

```
' ': ' '
'\t': '\t'
'\n': '\n'
'a': No match
```

```python
# Match multiple spaces
pattern = r"\s+"
text = "hello   world\t\ttest"
matches = re.findall(pattern, text)
print(matches)  # ['   ', '\t\t']
```

```python
# Remove all whitespace
pattern = r"\s+"
text = "hello   world"
cleaned = re.sub(pattern, "", text)
print(cleaned)  # helloworld
```

```python
# Match non-whitespace
pattern = r"\S+"
text = "  hello   world  "
matches = re.findall(pattern, text)
print(matches)  # ['hello', 'world']
```


### Unicode Behavior

Python 3 regex uses **Unicode** by default, which affects character classes:

```python
import re

# \w matches Unicode word characters
pattern = r"\w+"
text = "hello 世界引進 émoji"
matches = re.findall(pattern, text)
print(matches)  # ['hello', '世界引進', 'émoji']
```

```python
# \d matches Unicode digits
pattern = r"\d+"
text = "123 ٣٤٥ (Arabic digits)"
matches = re.findall(pattern, text)
print(matches)  # ['123', '٣٤٥']
```

**Control Unicode behavior with flags**:

```python
import re

# ASCII-only mode
pattern = r"\w+"
text = "hello 世界"

# Unicode (default)
matches_unicode = re.findall(pattern, text)
print(matches_unicode)  # ['hello', '世界']

# ASCII-only
matches_ascii = re.findall(pattern, text, re.ASCII)
print(matches_ascii)  # ['hello']
```

**Flags affecting Unicode**:

- `re.ASCII` or `re.A`: Make `\w`, `\d`, `\s` match ASCII only
- `re.UNICODE` or `re.U`: Explicit Unicode (default in Python 3)

```python
# Compare ASCII vs Unicode
pattern = r"\w"

# ASCII
print(re.search(pattern, "a", re.ASCII))  # Match
print(re.search(pattern, "世", re.ASCII))  # None

# Unicode (default)
print(re.search(pattern, "世"))  # Match
```


---

## 6. Quantifiers

Quantifiers specify **how many times** to match an element.

### Basic Quantifiers

| Quantifier | Meaning | Example |
| :-- | :-- | :-- |
| `*` | Zero or more | `a*` = "", "a", "aa", ... |
| `+` | One or more | `a+` = "a", "aa", ... |
| `?` | Zero or one | `a?` = "", "a" |

```python
import re

# Zero or more (includes empty)
pattern = r"a*"
text = "bbb"
match = re.search(pattern, text)
print(match.group())  # '' (empty string at position 0)
```

```python
# One or more (requires at least one)
pattern = r"a+"
text = "bbb"
print(re.search(pattern, text))  # None

text = "aaab"
print(re.search(pattern, text).group())  # 'aaa'
```

```python
# Zero or one (optional)
pattern = r"a?"
text = "bbb"
match = re.search(pattern, text)
print(match.group())  # '' (empty)

text = "aab"
print(re.search(pattern, text).group())  # 'a'
```


### Quantifier Syntax

**Exact and range quantifiers** using `{}`:


| Syntax | Meaning | Example |
| :-- | :-- | :-- |
| `{n}` | Exactly n | `a{3}` = "aaa" |
| `{n,}` | At least n | `a{2,}` = "aa", "aaa", ... |
| `{n,m}` | Between n and m | `a{2,4}` = "aa", "aaa", "aaaa" |

```python
import re

# Exactly 5 digits
pattern = r"\d{5}"
texts = ["1234", "12345", "123456"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
1234: No match
12345: 12345
123456: 12345 (first 5)
```

```python
# At least 3 characters
pattern = r"a{3,}"
texts = ["a", "aa", "aaa", "aaaa"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: No match
aa: No match
aaa: aaa
aaaa: aaaa
```

```python
# Between 2 and 4 characters
pattern = r"a{2,4}"
texts = ["a", "aa", "aaa", "aaaa", "aaaaa"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
a: No match
aa: aa
aaa: aaa
aaaa: aaaa
aaaaa: aaaa (matches first 4)
```


### Greedy Matching

**Default behavior**: Quantifiers match **as much as possible**.

```python
import re

# Greedy: matches maximum
pattern = r"a+"
text = "aaaaa"
print(re.search(pattern, text).group())  # 'aaaaa' (all 5)
```

```python
# Greedy with multiple patterns
pattern = r"a+b"
text = "aaab"
print(re.search(pattern, text).group())  # 'aaab' (all 'a's + 'b')
```

```python
# Greedy can cause issues
pattern = r"<.*>"
text = "<div>content</div>"
```

print(re.search(pattern, text).group())  \# '<div>content</div>' (entire string!)

```
```

**Why greedy causes issues**: `.*` matches everything including `</div>`.

### Lazy Matching

**Lazy (non-greedy)**: Match **as little as possible** using `?` after quantifier.


| Lazy Quantifier | Meaning |
| :-- | :-- |
| `*?` | Zero or more (lazy) |
| `+?` | One or more (lazy) |
| `??` | Zero or one (lazy) |
| `{n,m}?` | Range (lazy) |

```python
import re

# Lazy: matches minimum
pattern = r"a+?"
text = "aaaaa"
print(re.search(pattern, text).group())  # 'a' (just one)
```

```python
# Lazy with multiple patterns
pattern = r"a+?b"
text = "aaab"
print(re.search(pattern, text).group())  # 'ab' (minimum 'a's + 'b')
```

```python
# Lazy for HTML tags
pattern = r"<.*?>"
text = "<div>content</div>"
matches = re.findall(pattern, text)
```

print(matches)  \# ['<div>', '</div>'] (separate tags!)

```
```

**Compare greedy vs lazy**:

```python
import re

text = "<div>content</div>"

# Greedy
pattern_greedy = r"<.*>"
```

print(re.search(pattern_greedy, text).group())  \# '<div>content</div>'

```

# Lazy
pattern_lazy = r"<.*?>"
print(re.search(pattern_lazy, text).group())  # '<div>'
```

**When to use lazy**:

- When you want **first occurrence** to stop matching
- When matching **HTML/XML tags**
- When avoiding **over-matching**

```python
# Extract text between quotes (lazy)
pattern = r"'.*?' "
text = "'hello' and 'world'"
matches = re.findall(pattern, text)
print(matches)  # ["'hello'", "'world'"]
```


---

## 7. Anchors

Anchors match **positions** rather than characters.

### ^ and \$

| Anchor | Meaning | Example |
| :-- | :-- | :-- |
| `^` | Start of string | `^hello` matches "hello..." |
| `$` | End of string | `world$` matches "...world" |

```python
import re

# Start of string
pattern = r"^hello"
texts = ["hello world", "say hello", "hello"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
hello world: hello
say hello: No match
hello: hello
```

```python
# End of string
pattern = r"world$"
texts = ["hello world", "world", "world!", "say world"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
hello world: world
world: world
world!: No match
say world: world
```

```python
# Both start and end (exact match)
pattern = r"^hello$"
texts = ["hello", "hello world", "hello!", "Hello"]

for text in texts:
    match = re.fullmatch(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
hello: hello
hello world: No match
hello!: No match
Hello: No match
```

**Note**: `^` and `$` with `re.MULTILINE` match line starts/ends:

```python
import re

text = "hello\nworld\nhello"

# Default: ^ matches only start of string
pattern = r"^hello"
print(re.findall(pattern, text))  # ['hello']

# Multiline: ^ matches start of each line
pattern = r"^hello"
print(re.findall(pattern, text, re.MULTILINE))  # ['hello', 'hello']
```


### \A and \Z

| Anchor | Meaning | Example |
| :-- | :-- | :-- |
| `\A` | Absolute start of string | `\Ahello` |
| `\Z` | Absolute end of string | `world\Z` |

```python
import re

# \A always matches start (even in multiline)
pattern = r"\Ahello"
text = "hello\nworld"
print(re.search(pattern, text).group())  # 'hello'
```

```python
# \Z always matches end (even in multiline)
pattern = r"world\Z"
text = "hello\nworld"
print(re.search(pattern, text).group())  # 'world'
```

**Difference from `^` and `$`**:

- `\A` / `\Z`: Always absolute start/end
- `^` / `$`: Can match line boundaries in multiline mode

```python
import re

text = "hello\nworld"

# ^ matches start (default)
print(re.findall(r"^hello", text))  # ['hello']

# ^ matches all lines (multiline)
print(re.findall(r"^hello", text, re.MULTILINE))  # ['hello']

# \A always matches start
print(re.findall(r"\Ahello", text))  # ['hello']
```


### \b and \B

| Anchor | Meaning | Example |
| :-- | :-- | :-- |
| `\b` | Word boundary | `\bword\b` matches "word" |
| `\B` | Non-word boundary | `\Bword\B` matches "word" in "newword" |

```python
import re

# Word boundary
pattern = r"\bword\b"
texts = ["word", "new word", "word!", "newword", "words"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
word: word
new word: word
word!: word
newword: No match (no boundary)
words: No match (no boundary at end)
```

```python
# Find words starting with 'a'
pattern = r"\ba\w+"
text = "a apple and an banana"
matches = re.findall(pattern, text)
print(matches)  # ['apple', 'an']
```

```python
# Non-word boundary
pattern = r"\Bould\B"
texts = ["bold", "old", "should", "toult"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
bold: ould (boundaries at both ends)
old: No match (boundary at start)
should: ould (boundaries at both ends)
toult: No match (no match)
```

**Word boundary definition**: `\b` matches where `\w` and `\W` meet:

```python
import re

# Boundaries between word and non-word
text = "hello, world!"

# Find all word boundaries
pattern = r"\b"
matches = re.findall(pattern, text)
print(len(matches))  # 6 boundaries
```

**Practical examples**:

```python
import re

# Extract standalone numbers (not part of larger number)
pattern = r"\b\d+\b"
texts = ["123", "abc123def", "12-34", "1234"]

for text in texts:
    match = re.search(pattern, text)
    print(f"{text}: {match.group() if match else 'No match'}")
```

**Output**:

```
123: 123
abc123def: 123
12-34: 12 (then 34)
1234: 1234
```

```python
# Replace "cat" but not "cat" in "category"
pattern = r"\bcat\b"
text = "cat and category"
cleaned = re.sub(pattern, "dog", text)
print(cleaned)  # 'dog and category'
```


---

## 8. End of Part Summary

### Key Takeaways

1. **Regex fundamentals**: Patterns match text using special syntax
2. **Core functions**: `match()` (start), `search()` (anywhere), `fullmatch()` (entire string)
3. **Metacharacters**: `. ^ $ * + ? { } [ ] ( ) | \` have special meaning
4. **Character classes**: `\d \w \s` and their negations `\D \W \S`
5. **Quantifiers**: `*` (0+), `+` (1+), `?` (0-1), `{n,m}` (range)
6. **Greedy vs lazy**: Default is greedy; use `?` for lazy
7. **Anchors**: `^ $` (start/end), `\A \Z` (absolute), `\b \B` (word boundaries)

### Quick Revision Notes

| Topic | Key Points |
| :-- | :-- |
| **Functions** | `match()`=start, `search()`=any, `fullmatch()`=entire |
| **Dot (.)** | Any char except newline |
| **Caret (^)** | Start of string |
| **Dollar (\$)** | End of string |
| **Star (*)** | Zero or more |
| **Plus (+)** | One or more |
| **Question (?)** | Zero or one (optional) |
| **Braces ({})** | Exact/range count: `{n}`, `{n,}`, `{n,m}` |
| **Brackets ([])** | Set: `[abc]`, range `[a-z]`, negated `[^abc]` |
| **Parentheses (())** | Group and capture |
| **Pipe ( | )** |
| **Backslash (\)** | Escape or special: `\d`, `\w`, `\s` |
| **Word boundary (\b)** | Between `\w` and `\W` |

### Cheat Sheet

```python
import re

# === CORE FUNCTIONS ===
re.match(pattern, text)    # Match at start only
re.search(pattern, text)   # Search anywhere
re.fullmatch(pattern, text) # Match entire string
re.findall(pattern, text)  # Return all matches as list
re.sub(pattern, repl, text) # Replace matches

# === LITERAL CHARACTERS ===
r"abc"       # Match "abc" exactly
r"\."        # Match literal dot
r"\*"        # Match literal asterisk

# === METACHARACTERS ===
r"."         # Any char (except newline)
r"^abc"      # Start with "abc"
r"abc$"      # End with "abc"
r"a*"        # Zero or more 'a'
r"a+"        # One or more 'a'
r"a?"        # Zero or one 'a'
r"a{3}"      # Exactly 3 'a'
r"a{2,}"     # At least 2 'a'
r"a{2,4}"    # 2-4 'a'
r"[abc]"     # 'a' or 'b' or 'c'
r"[a-z]"     # Any lowercase letter
r"[^abc]"    # Not 'a', 'b', or 'c'
r"(abc)"     # Group and capture
r"a|b"       # 'a' or 'b'

# === CHARACTER CLASSES ===
r"\d"        # Digit (0-9)
r"\D"        # Non-digit
r"\w"        # Word char (a-z, A-Z, 0-9, _)
r"\W"        # Non-word char
r"\s"        # Whitespace
r"\S"        # Non-whitespace

# === ANCHORS ===
r"^"         # Start of string
r"$"         # End of string
r"\A"        # Absolute start
r"\Z"        # Absolute end
r"\b"        # Word boundary
r"\B"        # Non-word boundary

# === LAZY QUANTIFIERS ===
r"a*?"       # Zero or more (lazy)
r"a+?"       # One or more (lazy)
r"a??"       # Zero or one (lazy)

# === FLAGS ===
re.IGNORECASE    # Case-insensitive
re.MULTILINE     # ^ and $ match line boundaries
re.DOTALL        # . matches newline
re.ASCII         # ASCII-only character classes
```


### Exercises with Solutions

#### Exercise 1: Validate Email (Basic)

**Task**: Write regex to match basic email format: `word@word.word`

```python
import re

pattern = r"\w+@\w+\.\w+"
emails = ["user@example.com", "invalid@", "test@domain", "@missing.com"]

for email in emails:
    match = re.search(pattern, email)
    print(f"{email}: {match.group() if match else 'Invalid'}")
```

**Output**:

```
user@example.com: user@example.com
invalid@: Invalid
test@domain: Invalid
@missing.com: Invalid
```


#### Exercise 2: Extract Phone Numbers

**Task**: Find all phone numbers in format `123-456-7890`

```python
import re

pattern = r"\d{3}-\d{3}-\d{4}"
text = "Call 123-456-7890 or 987-654-3210"

phones = re.findall(pattern, text)
print(phones)  # ['123-456-7890', '987-654-3210']
```


#### Exercise 3: Validate Password

**Task**: Password must be 8-12 characters, contain letter and digit

```python
import re

# Length check
length_pattern = r".{8,12}"
# Must have letter and digit
has_letter = re.search(r"[a-zA-Z]", "Pass123")
has_digit = re.search(r"\d", "Pass123")

password = "Pass123"
if re.fullmatch(length_pattern, password) and has_letter and has_digit:
    print("Valid password!")  # Valid password!
else:
    print("Invalid password")
```


#### Exercise 4: Remove Extra Spaces

**Task**: Replace multiple spaces with single space

```python
import re

pattern = r"\s+"
text = "hello    world\t\ttest"
cleaned = re.sub(pattern, " ", text)
print(cleaned)  # 'hello world test'
```


#### Exercise 5: Extract HTML Tags

**Task**: Find all HTML tags (lazy matching)

```python
import re

pattern = r"<.*?>"
text = "<div><p>content</p></div>"
tags = re.findall(pattern, text)
```

print(tags)  \# ['<div>', '<p>', '</p>', '</div>']

```
```


#### Exercise 6: Word Boundary Match

**Task**: Replace "is" but not "is" in "this"

```python
import re

pattern = r"\bis\b"
text = "this is a test"
cleaned = re.sub(pattern, "was", text)
print(cleaned)  # 'this was a test'
```


#### Exercise 7: Find URLs

**Task**: Extract all URLs from text

```python
import re

pattern = r"https?://\S+"
text = "Visit https://example.com or http://test.org for info"
urls = re.findall(pattern, text)
print(urls)  # ['https://example.com', 'http://test.org']
```


#### Exercise 8: Validate Username

**Task**: Username: 3-10 letters only, no spaces

```python
import re

pattern = r"[A-Za-z]{3,10}"
usernames = ["john", "JOHN123", "a", "validUser", "invalid user"]

for username in usernames:
    if re.fullmatch(pattern, username):
        print(f"{username}: Valid")
    else:
        print(f"{username}: Invalid")
```

**Output**:

```
john: Valid
JOHN123: Invalid (contains digits)
a: Invalid (too short)
validUser: Valid
invalid user: Invalid (contains space)
```


---

## Congratulations! 🎉

You've completed **Python Regular Expressions Part 1**. You now understand:

- ✅ Regex fundamentals and the `re` module
- ✅ All 11 metacharacters in depth
- ✅ Character classes and special sequences
- ✅ Quantifiers (greedy and lazy)
- ✅ Anchors for position matching

**Next steps**: Part 2 will cover groups, lookahead/lookbehind, and advanced patterns.

**Practice tip**: Use [regex101.com](https://regex101.com) to test your patterns visually!

```
```

