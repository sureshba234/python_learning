<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Regular Expressions Part 4

## Advanced Techniques, Performance, Debugging, and Mastery


***

## Table of Contents

1. [Unicode and International Text](#1-unicode-and-international-text)
2. [Regex Performance](#2-regex-performance)
3. [Catastrophic Backtracking](#3-catastrophic-backtracking)
4. [Regex Debugging](#4-regex-debugging)
5. [Advanced Regex Techniques](#5-advanced-regex-techniques)
6. [Regex Design Patterns](#6-regex-design-patterns)
7. [Common Pitfalls](#7-common-pitfalls)
8. [Best Practices](#8-best-practices)
9. [Interview Questions](#9-interview-questions)
10. [Practice Exercises](#10-practice-exercises)
11. [Ultimate Regex Cheat Sheet](#11-ultimate-regex-cheat-sheet)
12. [Final Mastery Roadmap](#12-final-mastery-roadmap)

***

## 1. Unicode and International Text

Python's `re` module fully supports Unicode, enabling robust matching of international text, emojis, and multilingual content.

### Unicode Support

- By default, Python 3 regex patterns and strings are Unicode.
- Use `\uXXXX` for Unicode code points.
- Character classes like `\w`, `\d`, `\s` match Unicode characters by default.

```python
import re

# Match any Unicode letter
pattern = r"\w+"
text = "Hello Привет नमस्ते"
print(re.findall(pattern, text))
# Output: ['Hello', 'Привет', 'नमस्ते']
```


### UTF-8 Considerations

- Python handles UTF-8 internally; no special flags needed.
- Ensure files are opened with `encoding='utf-8'`.

```python
with open("international.txt", "r", encoding="utf-8") as f:
    text = f.read()
```


### Multilingual Matching

Use Unicode property escapes (`\p{...}`) with the `regex` library (not standard `re`):

```python
import regex

# Match any Chinese character
pattern = r"\p{Han}+"
text = "你好世界"
print(regex.findall(pattern, text))
```


### Emoji Matching

Emojis are valid Unicode characters; match using ranges or specific code points.

```python
# Match common emojis
emoji_pattern = r"[🎉🎊🎈🥳😂🤣]"
text = "Celebration 🎉😂 end"
print(re.findall(emoji_pattern, text))
```


***

## 2. Regex Performance

Optimizing regex is crucial for production systems handling large datasets.

### Optimization Techniques

- Use **non-capturing groups** `(?:...)` instead of `(...)` when extraction isn't needed.
- Prefer **character classes** over alternations for single characters.
- Use **anchors** (`^`, `$`) to limit search space.
- Avoid **unnecessary backtracking** with greedy quantifiers.

```python
# Slower
re.findall(r"(a|b|c)+", text)

# Faster
re.findall(r"[abc]+", text)
```


### Benchmarking

Use `timeit` for performance comparison:

```python
import timeit
import re

pattern = r"\d{3}-\d{4}"
text = "123-4567 987-6543"

def match():
    return re.findall(pattern, text)

print(timeit.timeit(match, number=10000))
```


### Large Files and Datasets

- Process files line-by-line.
- Use `re.compile()` for repeated usage.
- Consider `mmap` for very large files.

```python
import re

pattern = re.compile(r"\bAI\b")

with open("large.txt", "r", encoding="utf-8") as f:
    for line in f:
        for match in pattern.finditer(line):
            print(match.group())
```


### Memory Considerations

- Avoid storing all matches if only counting is needed.
- Use `finditer()` for lazy iteration.

```python
count = sum(1 for _ in pattern.finditer(text))
```


***

## 3. Catastrophic Backtracking

### Causes

Catastrophic backtracking occurs when nested quantifiers cause exponential matching attempts.

```python
# Dangerous pattern
pattern = r"(a+)+b"
text = "aaaaaaaaaaaaaaaaX"
```


### Detection

- Use `reDebug` or `regex` module's timeout.
- Observe matching time; >1s on small input is suspicious.


### Prevention

- Use **atomic groups** `(?>...)` (via `regex` library).
- Replace nested quantifiers with **character classes**.
- Use **non-greedy** quantifiers (`?*`, `*?`).

```python
# Safe version
safe_pattern = r"[a]+b"
```


***

## 4. Regex Debugging

### Debugging Strategies

- Test with small examples.
- Use verbose mode for clarity.
- Break patterns into subpatterns.


### Verbose Mode

Use `re.VERBOSE` to add comments and whitespace:

```python
pattern = re.compile(r"""
    \d{4}      # Year
    -          # Separator
    \d{2}      # Month
    -          # Separator
    \d{2}      # Day
""", re.VERBOSE)
```


### Testing Techniques

- Use [regex101.com](https://regex101.com) for visualization.
- Write unit tests for edge cases.

```python
import unittest

class TestRegex(unittest.TestCase):
    def test_date(self):
        self.assertTrue(pattern.match("2024-06-22"))
```


***

## 5. Advanced Regex Techniques

### Conditional Groups

Python doesn't support true conditional regex, but `regex` library offers `(?(condition)yes|no)`.

### Recursive-style Concepts

Match nested structures like parentheses:

```python
import regex

pattern = regex.compile(r"\((?:[^()]|(?R0))*\)")
```


### Complex Parsing \& Nested Structures

Use multiple passes or combine with parsing libraries.

### Advanced Substitutions

```python
text = "Price: $100, $200"
result = re.sub(r"\$(\d+)", lambda m: f"₹{int(m.group(1))*80}", text)
```


***

## 6. Regex Design Patterns

### Reusable Patterns

Define patterns as constants:

```python
EMAIL_PATTERN = re.compile(r"[a-zA-Z0-9._+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}")
```


### Maintainability

- Use verbose mode.
- Document pattern intent.
- Avoid overly complex one-liners.


### Team Standards

- Create a regex style guide.
- Use shared pattern libraries.

***

## 7. Common Pitfalls

| Pitfall | Example | Fix |
| :-- | :-- | :-- |
| Overmatching | `\w+` on "hello-world" | Use `[^\s]+` |
| Undermatching | `\d+` on "123abc" | Use `\d+\b` |
| Greedy Errors | `.*` in "a*b" | Use `.*?` |
| Escaping Mistakes | `\.com` vs `\\.com` | Double escape in raw strings |
| Anchor Mistakes | Missing `^` in validation | Add `^` and `$` |
| Unicode Surprises | `\w` matching emojis | Use `[A-Za-z]` for ASCII |


***

## 8. Best Practices

- Precompile patterns.
- Use `finditer()` for large data.
- Test thoroughly with edge cases.
- Document patterns clearly.
- Follow performance guidelines.

***

## 9. Interview Questions

### Beginner (1–12)

1. **What does `re.match()` do?**
Matches from the start of the string.
2. **Difference between `match()` and `search()`?**
`match()` only at start; `search()` anywhere.
3. **What is `re.findall()`?**
Returns all non-overlapping matches as a list.
4. **Explain `\d` in regex.**
Matches any digit (`0-9`).
5. **What does `*` mean?**
Zero or more of preceding element.
6. **What is a capture group?**
`(...)` extracts part of match.
7. **How to ignore case?**
Use `re.IGNORECASE`.
8. **What does `^` mean?**
Matches start of string.
9. **What does `$` mean?**
Matches end of string.
10. **Explain `?` quantifier.**
Zero or one (optional).
11. **What is `re.sub()`?**
Replaces matches with a string.
12. **How to compile a pattern?**
`re.compile(pattern)`.

### Intermediate (13–24)

13. **Difference between `+` and `*`?**
`+` = one or more; `*` = zero or more.
14. **What is a non-capturing group?**
`(?:...)` groups without capturing.
15. **Explain lookahead.**
`(?!...)` or `(?!...)` checks following text.
16. **What is greedy matching?**
Matches as much as possible.
17. **How to make quantifier non-greedy?**
Add `?`: `.*?`.
18. **What does `\b` match?**
Word boundary.
19. **Explain character class.**
`[abc]` matches a, b, or c.
20. **What is `re.VERBOSE`?**
Allows comments and whitespace in pattern.
21. **How to match whitespace?**
Use `\s`.
22. **What is backreference?**
`\1` refers to first capture group.
23. **Explain negative lookahead.**
`(?!pattern)` ensures pattern doesn't follow.
24. **How to escape special chars?**
Use `\` before them.

### Advanced (25–36)

25. **What is catastrophic backtracking?**
Exponential matching due to nested quantifiers.
26. **How to prevent backtracking?**
Use atomic groups or non-greedy quantifiers.
27. **Explain atomic group.**
`(?>...)` prevents backtracking inside.
28. **What is recursive regex?**
Matches nested structures (via `regex` library).
29. **How to match Unicode letters?**
Use `\w` (Unicode-enabled) or `\p{L}`.
30. **What is `re.finditer()`?**
Returns iterator of match objects.
31. **Explain conditional regex.**
`(?(condition)yes|no)` (via `regex`).
32. **How to optimize regex?**
Compile, use anchors, avoid nested quantifiers.
33. **What is verbose mode useful for?**
readability and documentation.
34. **How to match emoji?**
Use Unicode ranges or specific code points.
35. **Explain lookbehind.**
`(?<=pattern)` checks preceding text.
36. **What is the `regex` library?**
Enhanced regex with Unicode, recursion, conditionals.

### Scenario-based (37–50)

37. **Validate email?**
`r"[a-zA-Z0-9._+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"`
38. **Extract URLs?**
`r"https?://[^\s]+"`
39. **Match Indian phone?**
`r"\+91\s?[6-9]\d{9}"`
40. **Parse CSV line?**
`r'"[^"]*"|[^,]+'`
41. **Find all numbers?**
`r"\d+"`
42. **Validate date (YYYY-MM-DD)?**
`r"\d{4}-\d{2}-\d{2}"`
43. **Remove HTML tags?**
`r"<[^>]+>"`
44. **Split on whitespace?**
`r"\s+"`
45. **Match palindrome (short)?**
Not feasible with regex alone.
46. **Extract JSON key?**
`r'"([^"]+)":'`
47. **Find double words?**
`r"(\w+)\s\1"`
48. **Mask password?**
`re.sub(r"\w", "*", pwd)`
49. **Validate IP?**
`r"\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"`
50. **Count occurrences?**
`sum(1 for _ in pattern.finditer(text))`

***

## 10. Practice Exercises

### Easy (1–10)

1. Match digits: `r"\d+"`
2. Match word: `r"\w+"`
3. Match space: `r"\s"`
4. Match start: `r"^Hello"`
5. Match end: `r"end$"`
6. Optional char: `r"colou?r"`
7. Any of a/b: `r"[ab]"`
8. Non-digit: `r"\D"`
9. Non-word: `r"\W"`
10. Replace space: `re.sub(r"\s", "_", text)`

### Medium (11–20)

11. Email: `r"[a-zA-Z0-9._+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"`
12. URL: `r"https?://[^\s]+"`
13. Phone: `r"\d{3}-\d{3}-\d{4}"`
14. Date: `r"\d{4}-\d{2}-\d{2}"`
15. IP: `r"\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"`
16. Hex: `r"#?[0-9a-fA-F]{6}"`
17. Bold HTML: `r"<b>([^<]+)</b>"`
18. Split comma: `re.split(r",", text)`
19. Find all numbers: `r"\d+"`
20. Remove tags: `re.sub(r"<[^>]+>", "", text)`

### Hard (21–30)

21. Validate email fully
22. Match nested parens (regex lib)
23. Extract JSON values
24. Parse CSV with quotes
25. Match Unicode letters
26. Find double words
27. Mask email
28. Extract keywords
29. Validate PTN
30. Match emoji range

### Expert (31–40)

31. Recursive nested structure
32. Conditional regex
33. Atomic group prevention
34. Unicode property escape
35. Performance benchmark
36. Large file streaming
37. Custom substitution lambda
38. Multi-pattern validator
39. Obfuscated pattern decoder
40. Regex-based DSL parser

***

## 11. Ultimate Regex Cheat Sheet

### Metacharacters

| Char | Meaning |
| :-- | :-- |
| `.` | Any char (except `\n`) |
| `\d` | Digit |
| `\D` | Non-digit |
| `\w` | Word char |
| `\W` | Non-word |
| `\s` | Whitespace |
| `\S` | Non-whitespace |

### Quantifiers

| Quantifier | Meaning |
| :-- | :-- |
| `*` | 0 or more |
| `+` | 1 or more |
| `?` | 0 or 1 |
| `{n}` | Exactly n |
| `{n,}` | At least n |
| `{n,m}` | Between n and m |
| `*?` | Non-greedy `*` |

### Anchors

| Anchor | Meaning |
| :-- | :-- |
| `^` | Start of string |
| `$` | End of string |
| `\b` | Word boundary |
| `\B` | Non-word bound |

### Groups

| Group | Meaning |
| :-- | :-- |
| `(...)` | Capturing group |
| `(?:...)` | Non-capturing |
| `(?P<name>...)` | Named group |
| `\1` | Backreference |

### Lookarounds

| Lookaround | Meaning |
| :-- | :-- |
| `(?=...)` | Positive lookahead |
| `(?!...)` | Negative lookahead |
| `(?<=...)` | Positive lookbehind |
| `(?<!...)` | Negative lookbehind |

### Flags

| Flag | Meaning |
| :-- | :-- |
| `re.IGNORECASE` | Case-insensitive |
| `re.MULTILINE` | `^`/`$` per line |
| `re.DOTALL` | `.` matches `\n` |
| `re.VERBOSE` | Whitespace/comments |

### Functions

| Function | Meaning |
| :-- | :-- |
| `re.match()` | Match at start |
| `re.search()` | Search anywhere |
| `re.findall()` | All matches as list |
| `re.finditer()` | Iterator of matches |
| `re.sub()` | Replace matches |
| `re.split()` | Split by pattern |
| `re.compile()` | Precompile pattern |

### Validation Patterns

| Type | Pattern |
| :-- | :-- |
| Email | `[a-zA-Z0-9._+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}` |
| URL | `https?://[^\s]+` |
| Phone (US) | `\d{3}-\d{3}-\d{4}` |
| Date | `\d{4}-\d{2}-\d{2}` |
| IP | `\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}` |


***

## 12. Final Mastery Roadmap

### 30-Day Learning Plan

| Week | Focus |
| :-- | :-- |
| 1 | Basics + Unicode |
| 2 | Performance + Optimization |
| 3 | Debugging + Pitfalls |
| 4 | Advanced + Interviews |

### Interview Preparation Plan

- Week 1: Beginner + Intermediate Qs
- Week 2: Advanced Qs + Scenarios
- Week 3: Live coding + Benchmarking
- Week 4: Mock interviews + Review


### Project Ideas

1. Log parser
2. Data validator
3. Text sanitizer
4. Config parser
5. Regex-based DSL

### Advanced Resources

- [Python `re` docs](https://docs.python.org/3/library/re.html)
- [regex library](https://pypi.org/project/regex/)
- [regex101.com](https://regex101.com)
- "Mastering Regular Expressions" (Friedl)


### Expert Tips

- Precompile patterns.
- Use `finditer()` for large data.
- Avoid nested quantifiers.
- Test with edge cases.
- Document intensely.

***

🎉 **You've now mastered advanced Python regex!**

