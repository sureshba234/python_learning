<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Databases — Part 2: SQLite and Database Programming

## Table of Contents

1. [Introduction to sqlite3](#introduction-to-sqlite3)
2. [Database Connections](#database-connections)
3. [Creating Databases](#creating-databases)
4. [Creating Tables](#creating-tables)
5. [CRUD Operations](#crud-operations)
    - [Create](#create)
    - [Read](#read)
    - [Update](#update)
    - [Delete](#delete)
6. [Parameterized Queries](#parameterized-queries)
7. [Transactions](#transactions)
    - [Commit](#commit)
    - [Rollback](#rollback)
    - [Savepoints](#savepoints)
8. [Cursors](#cursors)
9. [Row Factories](#row-factories)
10. [Context Managers](#context-managers)
11. [Error Handling](#error-handling)
12. [Batch Operations](#batch-operations)
13. [Importing Data](#importing-data)
14. [Exporting Data](#exporting-data)
15. [Mini Projects](#mini-projects)
    - [Student Management System](#student-management-system)
    - [Inventory Management System](#inventory-management-system)
16. [Exercises](#exercises)
17. [Interview Questions](#interview-questions)
18. [Summary](#summary)

***

## Introduction to sqlite3

SQLite is a lightweight, serverless, self-contained SQL database engine that's built into Python via the `sqlite3` module. Unlike MySQL or PostgreSQL, SQLite stores the entire database in a **single file** on disk, making it ideal for:

- Small to medium applications
- Mobile applications
- Local development and testing
- Embedded systems
- Prototyping

The `sqlite3` module is part of Python's standard library (no installation needed) and implements the [DB-API 2.0](https://docs.python.org/3/library/dbapi.html) specification .

```python
import sqlite3

print(sqlite3.version)      # Python sqlite3 module version
print(sqlite3.sqlite_version)  # SQLite library version
```

**Key characteristics:**


| Feature | Description |
| :-- | :-- |
| Serverless | No separate server process |
| Zero-config | No installation or configuration needed |
| Transactional | ACID-compliant transactions |
| Portable | Single file, easy to copy/move |
| Cross-platform | Works on Windows, Linux, macOS, Android |


***

## Database Connections

Creating a connection to an SQLite database is straightforward using `sqlite3.connect()`.

```python
import sqlite3

# Connect to a database file (creates if doesn't exist)
conn = sqlite3.connect('mydatabase.db')

# Connect to an in-memory database (temporary, faster)
conn_mem = sqlite3.connect(':memory:')

# Connect with timeout (seconds to wait for locked database)
conn_timeout = sqlite3.connect('locked.db', timeout=30)
```

**Connection parameters:**


| Parameter | Description | Default |
| :-- | :-- | :-- |
| `database` | Path to database file or `:memory:` | Required |
| `timeout` | Seconds to wait for locked database | 5.0 |
| `detect_types` | Type detection converters | 0 |
| `isolation_level` | Transaction isolation level | 'DEFERRED' |

```python
# Check connection status
print(conn)  # sqlite3.Connection object
print(conn.is_open)  # True if connection is open (SQLite 3.23+)
```

Always close connections when done:

```python
conn.close()
```


***

## Creating Databases

In SQLite, **you don't explicitly create databases**. Calling `sqlite3.connect()` with a filename automatically creates the database file if it doesn't exist.

```python
import sqlite3
import os

# Create database by connecting
db_path = 'employees.db'
conn = sqlite3.connect(db_path)

# Verify database was created
if os.path.exists(db_path):
    print(f"Database created: {db_path}")
    print(f"Size: {os.path.getsize(db_path)} bytes")

conn.close()
```

**In-memory database** (temporary, persists only during program execution):

```python
conn = sqlite3.connect(':memory:')
# Database exists only while connection is open
conn.close()  # Database is destroyed
```

**Custom directory for database:**

```python
import os

db_dir = 'data'
os.makedirs(db_dir, exist_ok=True)
db_path = os.path.join(db_dir, 'app.db')
conn = sqlite3.connect(db_path)
```


***

## Creating Tables

Use `CREATE TABLE` statements via the cursor's `execute()` method.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Create a students table
cursor.execute('''
    CREATE TABLE IF NOT EXISTS students (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        age INTEGER,
        email TEXT UNIQUE,
        grade REAL,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
''')

conn.commit()
conn.close()
```

**SQLite data types:**


| SQLite Type | Python Equivalent | Description |
| :-- | :-- | :-- |
| `NULL` | `None` | Null value |
| `INTEGER` | `int` | Signed integer (up to 64-bit) |
| `REAL` | `float` | Floating-point number |
| `TEXT` | `str` | Text string |
| `BLOB` | `bytes` | Binary data |

**Table constraints:**

```python
cursor.execute('''
    CREATE TABLE products (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL CHECK(length(name) > 0),
        price REAL NOT NULL CHECK(price >= 0),
        quantity INTEGER DEFAULT 0 CHECK(quantity >= 0),
        category TEXT,
        UNIQUE(name, category),
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
''')
```

**Create table with foreign key:**

```python
cursor.execute('''
    CREATE TABLE orders (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        student_id INTEGER NOT NULL,
        product TEXT NOT NULL,
        quantity INTEGER DEFAULT 1,
        order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            FOREIGN KEY (student_id) 
            REFERENCES students(id) 
            ON DELETE CASCADE 
            ON UPDATE SET NULL
    )
''')

# Enable foreign key support (required in SQLite)
cursor.execute('PRAGMA foreign_keys = ON')
```

**View existing tables:**

```python
cursor.execute("SELECT name FROM sqlite_master WHERE type='table'")
tables = cursor.fetchall()
print("Tables:", [t[0] for t in tables])
```


***

## CRUD Operations

CRUD stands for **Create, Read, Update, Delete** — the four basic operations for database manipulation.

### Create

Insert new records using `INSERT INTO`.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Insert a single student
cursor.execute('''
    INSERT INTO students (name, age, email, grade)
    VALUES ('Alice Johnson', 16, 'alice@example.com', 88.5)
''')

conn.commit()
print(f"Inserted ID: {cursor.lastrowid}")
```

**Insert multiple rows:**

```python
students_data = [
    ('Bob Smith', 17, 'bob@example.com', 92.0),
    ('Carol White', 15, 'carol@example.com', 85.5),
    ('David Brown', 16, 'david@example.com', 79.0),
]

cursor.executemany('''
    INSERT INTO students (name, age, email, grade)
    VALUES (?, ?, ?, ?)
''', students_data)

conn.commit()
print(f"Inserted {len(students_data)} rows")
```

**Insert with AUTOINCREMENT:**

```python
# id is automatically generated
cursor.execute('''
    INSERT INTO students (name, age, email)
    VALUES ('Eve Davis', 18, 'eve@example.com')
''')

new_id = cursor.lastrowid
print(f"New student ID: {new_id}")
```


### Read

Query data using `SELECT`.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Read all students
cursor.execute('SELECT id, name, age, email, grade FROM students')
rows = cursor.fetchall()

for row in rows:
    print(f"ID: {row[0]}, Name: {row[1]}, Age: {row[2]}, Grade: {row[4]}")
```

**Read with WHERE clause:**

```python
# Filter by age
cursor.execute('''
    SELECT name, grade FROM students WHERE age > 16
''')

older_students = cursor.fetchall()
for name, grade in older_students:
    print(f"{name}: {grade}")
```

**Read with ORDER BY:**

```python
cursor.execute('''
    SELECT name, grade FROM students ORDER BY grade DESC LIMIT 5
''')

top_students = cursor.fetchall()
print("Top 5 students:")
for name, grade in top_students:
    print(f"  {name}: {grade}")
```

**Read with one() and fetchone():**

```python
# Get single record
cursor.execute('SELECT name, grade FROM students WHERE email = ?', 
               ('alice@example.com',))
student = cursor.fetchone()
if student:
    print(f"Found: {student[0]}, Grade: {student[1]}")
```

**Count rows:**

```python
cursor.execute('SELECT COUNT(*) FROM students')
total = cursor.fetchone()[0]
print(f"Total students: {total}")
```


### Update

Modify existing records using `UPDATE`.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Update a single student's grade
cursor.execute('''
    UPDATE students 
    SET grade = 90.0, updated_at = CURRENT_TIMESTAMP
    WHERE email = 'alice@example.com'
''')

conn.commit()
print(f"Rows updated: {cursor.rowcount}")
```

**Update multiple rows:**

```python
# Increase all grades by 5 points
cursor.execute('''
    UPDATE students 
    SET grade = grade + 5.0, updated_at = CURRENT_TIMESTAMP
''')

conn.commit()
print(f"Updated {cursor.rowcount} students")
```

**Update with multiple conditions:**

```python
cursor.execute('''
    UPDATE students 
    SET grade = 85.0 
    WHERE age = 16 AND grade < 80
''')

conn.commit()
```


### Delete

Remove records using `DELETE`.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Delete a single student
cursor.execute('''
    DELETE FROM students WHERE email = 'david@example.com'
''')

conn.commit()
print(f"Rows deleted: {cursor.rowcount}")
```

**Delete with conditions:**

```python
# Delete students with grade below 50
cursor.execute('''
    DELETE FROM students WHERE grade < 50
''')

conn.commit()
print(f"Deleted {cursor.rowcount} students")
```

**Delete all records (keep table structure):**

```python
cursor.execute('DELETE FROM students')
conn.commit()
print(f"All students deleted: {cursor.rowcount}")
```

**Drop table (delete table entirely):**

```python
cursor.execute('DROP TABLE IF EXISTS students')
conn.commit()
```


***

## Parameterized Queries

Parameterized queries prevent **SQL injection** by separating SQL code from data.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Using ? placeholders (SQLite style)
name = 'Alice Johnson'
cursor.execute('''
    SELECT id, grade FROM students WHERE name = ?
''', (name,))

result = cursor.fetchone()
print(f"ID: {result[0]}, Grade: {result[1]}")
```

**Multiple parameters:**

```python
age = 16
min_grade = 80.0

cursor.execute('''
    SELECT name, email FROM students 
    WHERE age = ? AND grade >= ?
''', (age, min_grade))

for name, email in cursor.fetchall():
    print(f"{name} ({email})")
```

**Named parameters:**

```python
cursor.execute('''
    INSERT INTO students (name, age, email, grade)
    VALUES (:name, :age, :email, :grade)
''', {
    'name': 'Frank Miller',
    'age': 17,
    'email': 'frank@example.com',
    'grade': 87.5
})

conn.commit()
```

**SQL Injection prevention:**

```python
# ❌ VULNERABLE - Never do this!
unsafe_query = f"SELECT * FROM students WHERE name = '{user_input}'"
cursor.execute(unsafe_query)

# ✅ SAFE - Use parameterized queries
safe_query = "SELECT * FROM students WHERE name = ?"
cursor.execute(safe_query, (user_input,))
```

**Update with parameters:**

```python
new_grade = 95.0
email = 'alice@example.com'

cursor.execute('''
    UPDATE students SET grade = ? WHERE email = ?
''', (new_grade, email))

conn.commit()
```


***

## Transactions

SQLite supports **ACID** transactions (Atomicity, Consistency, Isolation, Durability).

```python
import sqlite3

conn = sqlite3.connect('bank.db')
cursor = conn.cursor()

# Start implicit transaction
cursor.execute('BEGIN')

# Multiple operations
cursor.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
cursor.execute("UPDATE accounts SET balance = balance + 100 WHERE id = 2")

# Commit or rollback based on logic
conn.commit()  # or conn.rollback()
```


### Commit

Save all changes to the database permanently.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

cursor.execute('''
    INSERT INTO students (name, age, email, grade)
    VALUES ('Grace Lee', 16, 'grace@example.com', 91.0)
''')

# Save changes permanently
conn.commit()
print("Record committed successfully")

conn.close()
```

**Automatic commit:**

```python
# Enable autocommit mode (SQLite 3.33+)
conn = sqlite3.connect('school.db', isolation_level=None)

cursor = conn.cursor()
cursor.execute('''
    INSERT INTO students (name, age) VALUES ('Test', 15)
''')
# Automatically committed, no need for conn.commit()

conn.close()
```


### Rollback

Undo all changes in the current transaction.

```python
import sqlite3

conn = sqlite3.connect('bank.db')
cursor = conn.cursor()

try:
    cursor.execute('BEGIN')
    
    # Transfer money
    cursor.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
    cursor.execute("UPDATE accounts SET balance = balance + 100 WHERE id = 2")
    
    # Simulate error
    raise Exception("Transfer failed!")
    
except Exception as e:
    print(f"Error: {e}")
    conn.rollback()  # Undo all changes
    print("Transaction rolled back")

conn.commit()
conn.close()
```

**Rollback with error handling:**

```python
def safe_insert(conn, name, age):
    cursor = conn.cursor()
    try:
        cursor.execute('''
            INSERT INTO students (name, age) VALUES (?, ?)
        ''', (name, age))
        conn.commit()
        return True
    except Exception as e:
        conn.rollback()
        print(f"Insert failed: {e}")
        return False
```


### Savepoints

Create nested transactions within a main transaction.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Start main transaction
cursor.execute('BEGIN')

# Insert first student
cursor.execute('''
    INSERT INTO students (name, age) VALUES ('Alice', 16)
''')

# Create savepoint
cursor.execute('SAVEPOINT sp1')

# Insert second student
cursor.execute('''
    INSERT INTO students (name, age) VALUES ('Bob', 17)
''')

# Rollback to savepoint (undo Bob, keep Alice)
cursor.execute('ROLLBACK TO SAVEPOINT sp1')

# Release savepoint
cursor.execute('RELEASE SAVEPOINT sp1')

conn.commit()
conn.close()
```

**Savepoint with error handling:**

```python
conn = sqlite3.connect('bank.db')
cursor = conn.cursor()

cursor.execute('BEGIN')
cursor.execute('SAVEPOINT transfer_sp')

try:
    cursor.execute("UPDATE accounts SET balance = balance - 50 WHERE id = 1")
    cursor.execute("UPDATE accounts SET balance = balance + 50 WHERE id = 2")
    
    # Simulate validation failure
    if False:  # Replace with actual validation
        cursor.execute('ROLLBACK TO SAVEPOINT transfer_sp')
        raise ValueError("Validation failed")
    
    cursor.execute('RELEASE SAVEPOINT transfer_sp')
    conn.commit()
    
except Exception as e:
    cursor.execute('ROLLBACK TO SAVEPOINT transfer_sp')
    conn.rollback()
    print(f"Transaction failed: {e}")

conn.close()
```


***

## Cursors

Cursors execute SQL statements and retrieve results.

```python
import sqlite3

conn = sqlite3.connect('school.db')

# Create cursor
cursor = conn.cursor()

# Execute query
cursor.execute('SELECT name, grade FROM students')

# Iterate over results
for row in cursor:
    print(f"{row[0]}: {row[1]}")

conn.close()
```

**Cursor methods:**


| Method | Description |
| :-- | :-- |
| `execute()` | Execute single query |
| `executemany()` | Execute query multiple times |
| `fetchone()` | Get next row |
| `fetchmany(size)` | Get next N rows |
| `fetchall()` | Get all remaining rows |
| `lastrowid` | ID of last inserted row |
| `rowcount` | Number of rows affected |

```python
cursor = conn.cursor()

# execute()
cursor.execute('SELECT * FROM students WHERE age > 15')

# fetchone()
first = cursor.fetchone()
print(f"First: {first}")

# fetchmany()
next_two = cursor.fetchmany(2)
print(f"Next two: {next_two}")

# fetchall()
remaining = cursor.fetchall()
print(f"Remaining: {remaining}")
```

**Cursor as iterator:**

```python
cursor.execute('SELECT name FROM students')

for row in cursor:
    print(row[0])
```

**Named column access:**

```python
cursor.execute('SELECT id, name, grade FROM students WHERE id = 1')
row = cursor.fetchone()

print(f"ID: {row[0]}")
print(f"Name: {row[1]}")
print(f"Grade: {row[2]}")
```


***

## Row Factories

Row factories convert result rows into custom Python objects.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Default: rows are tuples
cursor.execute('SELECT name, grade FROM students LIMIT 1')
row = cursor.fetchone()
print(type(row))  # tuple
print(row[0], row[1])
```

**Row factory: `sqlite3.Row`** (dictionary-like access):

```python
conn.row_factory = sqlite3.Row

cursor.execute('SELECT name, grade FROM students LIMIT 1')
row = cursor.fetchone()

print(type(row))  # sqlite3.Row
print(row[0])     # Index access
print(row['name'])  # Column name access
print(row.keys())   # Column names
```

**Custom row factory:**

```python
class Student:
    def __init__(self, id, name, age, grade):
        self.id = id
        self.name = name
        self.age = age
        self.grade = grade
    
    def __repr__(self):
        return f"Student({self.id}, '{self.name}', {self.grade})"

def student_factory(cursor, row):
    return Student(row[0], row[1], row[2], row[3])

conn.row_factory = student_factory

cursor.execute('SELECT id, name, age, grade FROM students LIMIT 2')
for student in cursor:
    print(student)
    print(f"  Name: {student.name}, Grade: {student.grade}")
```

**Row factory with dict:**

```python
def dict_factory(cursor, row):
    return {col[0]: row[idx] for idx, col in enumerate(cursor.description)}

conn.row_factory = dict_factory

cursor.execute('SELECT name, grade FROM students LIMIT 2')
for row in cursor:
    print(row)  # {'name': 'Alice', 'grade': 88.5}
    print(f"Name: {row['name']}")
```


***

## Context Managers

Use context managers for automatic connection/cursor cleanup.

```python
import sqlite3

class Database:
    def __init__(self, db_path):
        self.db_path = db_path
    
    def __enter__(self):
        self.conn = sqlite3.connect(self.db_path)
        return self.conn
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            self.conn.rollback()
        else:
            self.conn.commit()
        self.conn.close()

# Usage
with Database('school.db') as conn:
    cursor = conn.cursor()
    cursor.execute('''
        INSERT INTO students (name, age) VALUES ('Test', 15)
    ''')
    # Auto-commits on success, rolls back on error
```

**Simple context manager with `contextlib`:**

```python
from contextlib import contextmanager
import sqlite3

@contextmanager
def get_connection(db_path):
    conn = sqlite3.connect(db_path)
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
    finally:
        conn.close()

# Usage
with get_connection('school.db') as conn:
    cursor = conn.cursor()
    cursor.execute('''
        INSERT INTO students (name, age, grade) 
        VALUES ('Hannah', 16, 89.0)
    ''')
```

**Context manager for cursor:**

```python
@contextmanager
def get_cursor(conn):
    cursor = conn.cursor()
    try:
        yield cursor
    finally:
        cursor.close()

with get_connection('school.db') as conn:
    with get_cursor(conn) as cursor:
        cursor.execute('SELECT COUNT(*) FROM students')
        count = cursor.fetchone()[0]
        print(f"Total students: {count}")
```


***

## Error Handling

SQLite raises various exceptions for different error conditions.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

try:
    # Try to insert invalid data
    cursor.execute('''
        INSERT INTO students (name, age) VALUES ('', -5)
    ''')
    conn.commit()
    
except sqlite3.Error as e:
    print(f"Database error: {e}")
    conn.rollback()
    
except sqlite3.IntegrityError as e:
    print(f"Integrity error: {e}")
    conn.rollback()
    
except sqlite3.OperationalError as e:
    print(f"Operational error: {e}")
    conn.rollback()
    
finally:
    conn.close()
```

**SQLite exception types:**


| Exception | Description |
| :-- | :-- |
| `sqlite3.Error` | Base exception for all SQLite errors |
| `sqlite3.IntegrityError` | Constraint violation (UNIQUE, FOREIGN KEY, etc.) |
| `sqlite3.OperationalError` | Runtime errors (database locked, not found) |
| `sqlite3.DatabaseError` | Database-related errors |
| `sqlite3.ProgrammingError` | Programming errors (invalid SQL) |
| `sqlite3.InterruptError` | Interrupted operation |
| `sqlite3.BadStatementError` | Bad SQL statement |

**Complete error handling example:**

```python
def insert_student(conn, name, age, email):
    cursor = conn.cursor()
    
    try:
        cursor.execute('''
            INSERT INTO students (name, age, email)
            VALUES (?, ?, ?)
        ''', (name, age, email))
        conn.commit()
        return cursor.lastrowid
        
    except sqlite3.IntegrityError as e:
        print(f"Integrity error (email may exist): {e}")
        conn.rollback()
        return None
        
    except sqlite3.OperationalError as e:
        print(f"Operational error: {e}")
        conn.rollback()
        return None
        
    except sqlite3.ProgrammingError as e:
        print(f"Programming error (bad SQL): {e}")
        conn.rollback()
        return None
        
    except sqlite3.Error as e:
        print(f"Unknown database error: {e}")
        conn.rollback()
        return None

# Usage
conn = sqlite3.connect('school.db')
student_id = insert_student(conn, 'Ivy Chen', 17, 'ivy@example.com')
if student_id:
    print(f"Inserted student ID: {student_id}")
conn.close()
```

**Check for table existence before operations:**

```python
def safe_delete_table(conn, table_name):
    cursor = conn.cursor()
    
    try:
        # Check if table exists
        cursor.execute('''
            SELECT name FROM sqlite_master 
            WHERE type='table' AND name=?
        ''', (table_name,))
        
        if cursor.fetchone():
            cursor.execute(f'DROP TABLE {table_name}')
            conn.commit()
            print(f"Table '{table_name}' dropped")
        else:
            print(f"Table '{table_name}' does not exist")
            
    except sqlite3.Error as e:
        print(f"Error: {e}")
        conn.rollback()

conn = sqlite3.connect('school.db')
safe_delete_table(conn, 'old_students')
conn.close()
```


***

## Batch Operations

Process large datasets efficiently using `executemany()`.

```python
import sqlite3

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Batch insert with executemany()
students_batch = [
    ('Jack Wilson', 16, 'jack@example.com', 86.0),
    ('Karen Davis', 17, 'karen@example.com', 93.5),
    ('Leo Martinez', 15, 'leo@example.com', 81.0),
    ('Mia Anderson', 18, 'mia@example.com', 95.0),
    ('Noah Taylor', 16, 'noah@example.com', 78.5),
]

cursor.executemany('''
    INSERT INTO students (name, age, email, grade)
    VALUES (?, ?, ?, ?)
''', students_batch)

conn.commit()
print(f"Inserted {len(students_batch)} students")
```

**Batch update:**

```python
updates = [
    (90.0, 'jack@example.com'),
    (95.0, 'karen@example.com'),
    (85.0, 'leo@example.com'),
]

cursor.executemany('''
    UPDATE students SET grade = ? WHERE email = ?
''', updates)

conn.commit()
print(f"Updated {cursor.rowcount} students")
```

**Batch delete:**

```python
emails_to_delete = [
    ('jack@example.com',),
    ('leo@example.com',),
]

cursor.executemany('''
    DELETE FROM students WHERE email = ?
''', emails_to_delete)

conn.commit()
print(f"Deleted {cursor.rowcount} students")
```

**Efficient large batch with chunks:**

```python
def batch_insert_large(conn, table, columns, data, chunk_size=1000):
    cursor = conn.cursor()
    placeholders = ', '.join(['?' for _ in columns])
    columns_str = ', '.join(columns)
    sql = f'INSERT INTO {table} ({columns_str}) VALUES ({placeholders})'
    
    total inserted = 0
    for i in range(0, len(data), chunk_size):
        chunk = data[i:i + chunk_size]
        cursor.executemany(sql, chunk)
        conn.commit()
        total_inserted += len(chunk)
        print(f"Inserted {total_inserted}/{len(data)} rows")
    
    return total_inserted

# Usage with 10,000 rows
large_data = [('Student' + str(i), 15, f's{i}@example.com', 80.0) 
              for i in range(10000)]

conn = sqlite3.connect('large.db')
count = batch_insert_large(conn, 'students', ['name', 'age', 'email', 'grade'], 
                           large_data, chunk_size=1000)
print(f"Total inserted: {count}")
conn.close()
```


***

## Importing Data

Import data from CSV, JSON, or other sources.

### Import from CSV

```python
import sqlite3
import csv

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Import CSV file
csv_file = 'students.csv'

with open(csv_file, 'r', encoding='utf-8') as f:
    reader = csv.reader(f)
    headers = next(reader)  # Skip header row
    
    # Create table dynamically
    columns = ', '.join([h.lower() for h in headers])
    placeholders = ', '.join(['?' for _ in headers])
    
    cursor.execute(f'DROP TABLE IF EXISTS imported_students')
    cursor.execute(f'''
        CREATE TABLE imported_students ({columns})
    ''')
    
    # Insert data
    sql = f'INSERT INTO imported_students ({columns}) VALUES ({placeholders})'
    cursor.executemany(sql, reader)

conn.commit()
print(f"Imported {cursor.rowcount} rows from CSV")
conn.close()
```

**CSV with specific table:**

```python
def import_csv_to_table(csv_path, table_name, conn):
    cursor = conn.cursor()
    
    with open(csv_path, 'r', encoding='utf-8') as f:
        reader = csv.reader(f)
        headers = next(reader)
        
        columns = [h.lower() for h in headers]
        placeholders = ', '.join(['?' for _ in columns])
        columns_str = ', '.join(columns)
        sql = f'INSERT INTO {table_name} ({columns_str}) VALUES ({placeholders})'
        
        cursor.executemany(sql, reader)
    
    conn.commit()
    return cursor.rowcount

# Usage
conn = sqlite3.connect('school.db')
count = import_csv_to_table('students.csv', 'students', conn)
print(f"Imported {count} students")
conn.close()
```


### Import from JSON

```python
import sqlite3
import json

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Import JSON file
json_file = 'students.json'

with open(json_file, 'r', encoding='utf-8') as f:
    students = json.load(f)

# Insert JSON data
for student in students:
    cursor.execute('''
        INSERT INTO students (name, age, email, grade)
        VALUES (?, ?, ?, ?)
    ''', (
        student['name'],
        student['age'],
        student['email'],
        student['grade']
    ))

conn.commit()
print(f"Imported {len(students)} students from JSON")
conn.close()
```

**JSON with executemany:**

```python
with open('students.json', 'r') as f:
    students = json.load(f)

data = [
    (s['name'], s['age'], s['email'], s['grade']) 
    for s in students
]

cursor.executemany('''
    INSERT INTO students (name, age, email, grade)
    VALUES (?, ?, ?, ?)
''', data)

conn.commit()
```


***

## Exporting Data

Export data to CSV, JSON, or other formats.

### Export to CSV

```python
import sqlite3
import csv

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Query data
cursor.execute('SELECT id, name, age, email, grade FROM students')
rows = cursor.fetchall()

# Get column names
column_names = [description[0] for description in cursor.description]

# Export to CSV
csv_file = 'students_export.csv'

with open(csv_file, 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(column_names)  # Header
    writer.writerows(rows)         # Data

print(f"Exported {len(rows)} rows to {csv_file}")
conn.close()
```

**Export with csv.DictWriter:**

```python
cursor.execute('SELECT id, name, age, grade FROM students')
rows = cursor.fetchall()
columns = [description[0] for description in cursor.description]

with open('students_dict.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.DictWriter(f, fieldnames=columns)
    
    # Write header
    writer.writeheader()
    
    # Write rows as dicts
    for row in rows:
        writer.writerow({columns[i]: row[i] for i in range(len(columns))})
```


### Export to JSON

```python
import sqlite3
import json

conn = sqlite3.connect('school.db')
cursor = conn.cursor()

# Query data
cursor.execute('SELECT id, name, age, email, grade FROM students')
rows = cursor.fetchall()
columns = [description[0] for description in cursor.description]

# Convert to list of dicts
students = [
    {columns[i]: row[i] for i in range(len(columns))}
    for row in rows
]

# Export to JSON
json_file = 'students_export.json'

with open(json_file, 'w', encoding='utf-8') as f:
    json.dump(students, f, indent=2, ensure_ascii=False)

print(f"Exported {len(students)} students to {json_file}")
conn.close()
```

**Export with specific columns:**

```python
cursor.execute('SELECT name, grade FROM students ORDER BY grade DESC LIMIT 10')
rows = cursor.fetchall()

top_students = [
    {'name': row[0], 'grade': row[1]}
    for row in rows
]

with open('top_students.json', 'w') as f:
    json.dump(top_students, f, indent=2)
```


***

## Mini Projects

### Student Management System

A complete student management system with CRUD operations.

```python
import sqlite3
from datetime import datetime

class StudentManagementSystem:
    def __init__(self, db_path='students.db'):
        self.conn = sqlite3.connect(db_path)
        self.conn.row_factory = sqlite3.Row
        self._create_tables()
    
    def _create_tables(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS students (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                age INTEGER CHECK(age > 0),
                email TEXT UNIQUE,
                grade REAL CHECK(grade >= 0 AND grade <= 100),
                enrollment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                is_active INTEGER DEFAULT 1
            )
        ''')
        self.conn.commit()
    
    def add_student(self, name, age, email, grade):
        cursor = self.conn.cursor()
        try:
            cursor.execute('''
                INSERT INTO students (name, age, email, grade)
                VALUES (?, ?, ?, ?)
            ''', (name, age, email, grade))
            self.conn.commit()
            return cursor.lastrowid
        except sqlite3.IntegrityError as e:
            print(f"Error: {e}")
            return None
    
    def get_student(self, student_id):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, age, email, grade, enrollment_date
            FROM students WHERE id = ?
        ''', (student_id,))
        return cursor.fetchone()
    
    def get_all_students(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, age, email, grade, enrollment_date
            FROM students WHERE is_active = 1 ORDER BY grade DESC
        ''')
        return cursor.fetchall()
    
    def update_student(self, student_id, name=None, age=None, email=None, grade=None):
        cursor = self.conn.cursor()
        
        updates = []
        params = []
        
        if name:
            updates.append('name = ?')
            params.append(name)
        if age:
            updates.append('age = ?')
            params.append(age)
        if email:
            updates.append('email = ?')
            params.append(email)
        if grade:
            updates.append('grade = ?')
            params.append(grade)
        
        if not updates:
            return False
        
        params.append(student_id)
        sql = f'UPDATE students SET {", ".join(updates)} WHERE id = ?'
        
        cursor.execute(sql, params)
        self.conn.commit()
        return cursor.rowcount > 0
    
    def delete_student(self, student_id):
        cursor = self.conn.cursor()
        cursor.execute('''
            DELETE FROM students WHERE id = ?
        ''', (student_id,))
        self.conn.commit()
        return cursor.rowcount > 0
    
    def get_top_students(self, limit=5):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, grade FROM students 
            WHERE is_active = 1 ORDER BY grade DESC LIMIT ?
        ''', (limit,))
        return cursor.fetchall()
    
    def get_students_by_age(self, age):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, email, grade FROM students 
            WHERE age = ? AND is_active = 1
        ''', (age,))
        return cursor.fetchall()
    
    def get_statistics(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT 
                COUNT(*) as total,
                AVG(grade) as avg_grade,
                MAX(grade) as max_grade,
                MIN(grade) as min_grade
            FROM students WHERE is_active = 1
        ''')
        return cursor.fetchone()
    
    def close(self):
        self.conn.close()

# Usage example
if __name__ == '__main__':
    sms = StudentManagementSystem()
    
    # Add students
    sms.add_student('Alice Johnson', 16, 'alice@example.com', 88.5)
    sms.add_student('Bob Smith', 17, 'bob@example.com', 92.0)
    sms.add_student('Carol White', 15, 'carol@example.com', 85.5)
    
    # Get all students
    print("All students:")
    for student in sms.get_all_students():
        print(f"  {student['name']}: {student['grade']}")
    
    # Get top students
    print("\nTop 2 students:")
    for student in sms.get_top_students(2):
        print(f"  {student['name']}: {student['grade']}")
    
    # Update student
    sms.update_student(1, grade=90.0)
    
    # Get statistics
    stats = sms.get_statistics()
    print(f"\nStatistics: Avg={stats['avg_grade']:.2f}, Max={stats['max_grade']}, Min={stats['min_grade']}")
    
    # Delete student
    sms.delete_student(3)
    
    sms.close()
```


### Inventory Management System

Complete inventory system with products, stock tracking, and transactions.

```python
import sqlite3
from datetime import datetime

class InventoryManagementSystem:
    def __init__(self, db_path='inventory.db'):
        self.conn = sqlite3.connect(db_path)
        self.conn.row_factory = sqlite3.Row
        self.conn.execute('PRAGMA foreign_keys = ON')
        self._create_tables()
    
    def _create_tables(self):
        cursor = self.conn.cursor()
        
        # Products table
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS products (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL UNIQUE,
                category TEXT,
                price REAL NOT NULL CHECK(price >= 0),
                quantity INTEGER DEFAULT 0 CHECK(quantity >= 0),
                min_quantity INTEGER DEFAULT 0,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        
        # Transactions table (stock in/out)
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS transactions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                product_id INTEGER NOT NULL,
                type TEXT NOT NULL CHECK(type IN ('IN', 'OUT')),
                quantity INTEGER NOT NULL CHECK(quantity > 0),
                price REAL,
                notes TEXT,
                transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                FOREIGN KEY (product_id) REFERENCES products(id)
            )
        ''')
        
        self.conn.commit()
    
    def add_product(self, name, category, price, quantity=0, min_quantity=0):
        cursor = self.conn.cursor()
        try:
            cursor.execute('''
                INSERT INTO products (name, category, price, quantity, min_quantity)
                VALUES (?, ?, ?, ?, ?)
            ''', (name, category, price, quantity, min_quantity))
            self.conn.commit()
            
            # Log initial stock as transaction
            if quantity > 0:
                cursor.execute('''
                    INSERT INTO transactions (product_id, type, quantity, price)
                    VALUES (?, 'IN', ?, ?)
                ''', (cursor.lastrowid, quantity, price))
                self.conn.commit()
            
            return cursor.lastrowid
        except sqlite3.IntegrityError as e:
            print(f"Error: Product '{name}' already exists")
            return None
    
    def get_product(self, product_id):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, category, price, quantity, min_quantity, created_at
            FROM products WHERE id = ?
        ''', (product_id,))
        return cursor.fetchone()
    
    def get_all_products(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, category, price, quantity, min_quantity
            FROM products ORDER BY category, name
        ''')
        return cursor.fetchall()
    
    def update_product(self, product_id, name=None, category=None, price=None, quantity=None, min_quantity=None):
        cursor = self.conn.cursor()
        
        updates = []
        params = []
        
        if name:
            updates.append('name = ?')
            params.append(name)
        if category:
            updates.append('category = ?')
            params.append(category)
        if price:
            updates.append('price = ?')
            params.append(price)
        if quantity:
            updates.append('quantity = ?')
            params.append(quantity)
        if min_quantity:
            updates.append('min_quantity = ?')
            params.append(min_quantity)
        
        if not updates:
            return False
        
        params.append(product_id)
        sql = f'UPDATE products SET {", ".join(updates)}, updated_at = CURRENT_TIMESTAMP WHERE id = ?'
        
        cursor.execute(sql, params)
        self.conn.commit()
        return cursor.rowcount > 0
    
    def stock_in(self, product_id, quantity, price=None, notes=None):
        if quantity <= 0:
            raise ValueError("Quantity must be positive")
        
        cursor = self.conn.cursor()
        
        # Get current product
        product = self.get_product(product_id)
        if not product:
            raise ValueError("Product not found")
        
        new_quantity = product['quantity'] + quantity
        
        # Update product
        cursor.execute('''
            UPDATE products SET quantity = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?
        ''', (new_quantity, product_id))
        
        # Log transaction
        cursor.execute('''
            INSERT INTO transactions (product_id, type, quantity, price, notes)
            VALUES (?, 'IN', ?, ?, ?)
        ''', (product_id, quantity, price, notes))
        
        self.conn.commit()
        return new_quantity
    
    def stock_out(self, product_id, quantity, price=None, notes=None):
        if quantity <= 0:
            raise ValueError("Quantity must be positive")
        
        cursor = self.conn.cursor()
        
        # Get current product
        product = self.get_product(product_id)
        if not product:
            raise ValueError("Product not found")
        
        if product['quantity'] < quantity:
            raise ValueError(f"Insufficient stock: {product['quantity']} < {quantity}")
        
        new_quantity = product['quantity'] - quantity
        
        # Update product
        cursor.execute('''
            UPDATE products SET quantity = ?, updated_at = CURRENT_TIMESTAMP WHERE id = ?
        ''', (new_quantity, product_id))
        
        # Log transaction
        cursor.execute('''
            INSERT INTO transactions (product_id, type, quantity, price, notes)
            VALUES (?, 'OUT', ?, ?, ?)
        ''', (product_id, quantity, price, notes))
        
        self.conn.commit()
        return new_quantity
    
    def get_low_stock_products(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT id, name, quantity, min_quantity
            FROM products WHERE quantity <= min_quantity ORDER BY quantity
        ''')
        return cursor.fetchall()
    
    def get_transactions(self, product_id=None, limit=100):
        cursor = self.conn.cursor()
        
        if product_id:
            cursor.execute('''
                SELECT t.id, t.type, t.quantity, t.price, t.notes, t.transaction_date, p.name
                FROM transactions t
                JOIN products p ON t.product_id = p.id
                WHERE t.product_id = ?
                ORDER BY t.transaction_date DESC LIMIT ?
            ''', (product_id, limit))
        else:
            cursor.execute('''
                SELECT t.id, t.type, t.quantity, t.price, t.notes, t.transaction_date, p.name
                FROM transactions t
                JOIN products p ON t.product_id = p.id
                ORDER BY t.transaction_date DESC LIMIT ?
            ''', (limit,))
        
        return cursor.fetchall()
    
    def get_inventory_summary(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            SELECT 
                COUNT(*) as total_products,
                SUM(quantity) as total_items,
                SUM(quantity * price) as total_value,
                AVG(price) as avg_price
            FROM products
        ''')
        return cursor.fetchone()
    
    def close(self):
        self.conn.close()

# Usage example
if __name__ == '__main__':
    ims = InventoryManagementSystem()
    
    # Add products
    ims.add_product('Laptop', 'Electronics', 999.99, 10)
    ims.add_product('Mouse', 'Electronics', 29.99, 50)
    ims.add_product('Notebook', 'Office', 5.99, 100)
    
    # Get all products
    print("All products:")
    for p in ims.get_all_products():
        print(f"  {p['name']}: {p['quantity']} units @ ${p['price']}")
    
    # Stock operations
    ims.stock_in('Mouse', 20, 29.99, 'New shipment')
    ims.stock_out('Laptop', 3, 999.99, 'Sold to customer')
    
    # Low stock alert
    print("\nLow stock products:")
    for p in ims.get_low_stock_products():
        print(f"  {p['name']}: {p['quantity']} (min: {p['min_quantity']})")
    
    # Transactions
    print("\nRecent transactions:")
    for t in ims.get_transactions(limit=5):
        print(f"  {t['name']}: {t['type']} {t['quantity']} units")
    
    # Summary
    summary = ims.get_inventory_summary()
    print(f"\nInventory Summary:")
    print(f"  Total products: {summary['total_products']}")
    print(f"  Total items: {summary['total_items']}")
    print(f"  Total value: ${summary['total_value']:.2f}")
    
    ims.close()
```


***

## Exercises

1. **Basic CRUD**: Create a database for a bookstore. Add tables for `books`, `authors`, and `customers`. Implement CRUD operations for each table.
2. **Parameterized Queries**: Write a function that searches books by title using parameterized queries. Test with titles containing special characters.
3. **Transactions**: Create a banking system that transfers money between accounts. Ensure the transfer is atomic (both succeed or both fail).
4. **Foreign Keys**: Build a library system with `members`, `books`, and `borrowings` tables. Implement foreign key constraints and test CASCADE behavior.
5. **Row Factory**: Create a custom row factory that returns book objects with methods like `is_available()` and `get_author_name()`.
6. **Batch Operations**: Import 10,000 products from a CSV file efficiently using `executemany()` and chunking.
7. **Error Handling**: Create a robust database wrapper that handles all SQLite exceptions and provides meaningful error messages.
8. **Export/Import**: Build a system that exports all data to JSON and can import it back to recreate the database.
9. **Savepoints**: Implement a complex order system with savepoints for nested transactions (order creation → payment → inventory update).
10. **Context Manager**: Create a `Database` class that works as a context manager with automatic commit/rollback.

***

## Interview Questions

1. **What are the advantages and disadvantages of SQLite compared to other databases like MySQL or PostgreSQL?**
2. **Explain ACID properties and how SQLite implements them.**
3. **What is the difference between `cursor.fetchone()`, `cursor.fetchmany()`, and `cursor.fetchall()`?**
4. **Why are parameterized queries important? Show an example of SQL injection and how to prevent it.**
5. **What is the purpose of `cursor.lastrowid` and `cursor.rowcount`?**
6. **Explain the difference between `COMMIT` and `ROLLBACK`. When would you use each?**
7. **What are savepoints in SQLite? Provide a practical use case.**
8. **How do you enable foreign key support in SQLite?**
9. **What is a row factory? Show how to create a custom row factory that returns dictionary objects.**
10. **How would you handle large batch inserts (100,000+ rows) efficiently in SQLite?**
11. **What is the difference between `DELETE FROM table` and `DROP TABLE`?**
12. **How do you check if a table exists before creating or querying it?**
13. **What are the common SQLite exception types and when does each occur?**
14. **Explain how to import data from CSV and export to JSON in SQLite.**
15. **What is the purpose of `PRAGMA foreign_keys = ON` and why is it needed?**

***

## Summary

SQLite is a powerful, lightweight database solution built into Python's standard library. This guide covered:

- **Core concepts**: Connections, cursors, transactions, and error handling
- **CRUD operations**: Insert, select, update, delete with parameterized queries
- **Advanced features**: Savepoints, row factories, context managers, batch operations
- **Data management**: Import from CSV/JSON, export to CSV/JSON
- **Real-world applications**: Student and inventory management systems

Key takeaways:


| Topic | Best Practice |
| :-- | :-- |
| **SQL Injection** | Always use parameterized queries (`?` or `:name`) |
| **Transactions** | Use `BEGIN` → operations → `COMMIT`/`ROLLBACK` |
| **Large inserts** | Use `executemany()` with chunking for 1000+ rows |
| **Error handling** | Catch specific exceptions (`IntegrityError`, `OperationalError`) |
| **Cleanup** | Use context managers for automatic commit/rollback/close |
| **Foreign keys** | Enable with `PRAGMA foreign_keys = ON` |

SQLite is ideal for small-to-medium applications, mobile apps, prototyping, and embedded systems. For larger-scale or multi-user scenarios, consider PostgreSQL or MySQL.

