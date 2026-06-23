<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Databases — Part 1: Database Fundamentals and SQL

## Table of Contents

1. [Introduction](#introduction)
    - [What is a Database?](#what-is-a-database)
    - [Why Databases Exist](#why-databases-exist)
    - [File Systems vs Databases](#file-systems-vs-databases)
    - [DBMS Overview](#dbms-overview)
2. [Database Types](#database-types)
    - [Relational Databases](#relational-databases)
    - [NoSQL Databases](#nosql-databases)
    - [Graph Databases](#graph-databases)
    - [Key-Value Stores](#key-value-stores)
    - [Document Databases](#document-databases)
    - [Time-Series Databases](#time-series-databases)
3. [Relational Model](#relational-model)
    - [Tables](#tables)
    - [Rows](#rows)
    - [Columns](#columns)
    - [Keys](#keys)
    - [Constraints](#constraints)
4. [SQL Fundamentals](#sql-fundamentals)
    - [SELECT](#select)
    - [INSERT](#insert)
    - [UPDATE](#update)
    - [DELETE](#delete)
5. [Filtering](#filtering)
    - [WHERE](#where)
    - [ORDER BY](#order-by)
    - [LIMIT](#limit)
    - [DISTINCT](#distinct)
6. [Joins](#joins)
    - [INNER JOIN](#inner-join)
    - [LEFT JOIN](#left-join)
    - [RIGHT JOIN](#right-join)
    - [FULL JOIN](#full-join)
    - [SELF JOIN](#self-join)
7. [Aggregation](#aggregation)
    - [COUNT](#count)
    - [SUM](#sum)
    - [AVG](#avg)
    - [MIN](#min)
    - [MAX](#max)
    - [GROUP BY](#group-by)
    - [HAVING](#having)
8. [Subqueries](#subqueries)
9. [Views](#views)
10. [Practical Examples](#practical-examples)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Introduction

### What is a Database?

A **database** is an organized collection of structured data, typically stored electronically in a computer system. It allows efficient storage, retrieval, management, and manipulation of data.

```
┌─────────────────────────────┐
│     DATABASE                │
│  ┌──────┐ ┌──────┐ ┌──────┐ │
│  │Data 1│ │Data 2│ │Data 3│ │
│  └──────┘ └──────┘ └──────┘ │
└─────────────────────────────┘
```


### Why Databases Exist

Databases exist to solve critical problems:


| Problem | Solution |
| :-- | :-- |
| Data redundancy | Centralized storage eliminates duplicates |
| Data inconsistency | Single source of truth ensures consistency |
| Poor data security | Access controls and encryption protect data |
| Difficult concurrent access | Transaction management handles multiple users |
| Complex queries | Query languages enable sophisticated data retrieval |

### File Systems vs Databases

| Aspect | File System | Database |
| :-- | :-- | :-- |
| **Data Structure** | Unstructured/semi-structured | Highly structured |
| **Query Capability** | Limited (search files) | Powerful (SQL queries) |
| **Concurrency** | Poor (file locking issues) | Excellent (transaction management) |
| **Data Integrity** | Manual enforcement | Automatic (constraints, keys) |
| **Scalability** | Limited | Highly scalable |
| **Security** | Basic (file permissions) | Advanced (user roles, encryption) |
| **Backup/Recovery** | Manual | Automated with transaction logs |

**Example: File System Problem**

```python
# File system approach - problematic
users_data = "users.txt"
orders_data = "orders.txt"

# Reading user data
with open(users_data, 'r') as f:
    users = f.readlines()

# Reading order data
with open(orders_data, 'r') as f:
    orders = f.readlines()

# Problem: No relationship enforcement, manual joins needed
```

**Example: Database Approach**

```python
# Database approach - clean and efficient
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Automatic relationship enforcement via foreign keys
cursor.execute("""
    SELECT u.name, o.order_date, o.total
    FROM users u
    INNER JOIN orders o ON u.id = o.user_id
    WHERE o.total > 100
""")
```


### DBMS Overview

A **Database Management System (DBMS)** is software that interacts with end users, applications, and the database itself to capture and analyze data.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   User       │     │   Application│     │   DBMS       │
│   Interface  │────▶│   (Python)   │────▶│  (SQLite/    │
│              │     │              │     │   PostgreSQL)│
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                   │
                                                   ▼
┌─────────────────────────────────────────────────────────┐
│                    DATABASE                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │  Tables  │  │  Indexes │  │  Views   │              │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
```

**Common DBMS Types:**

- **SQLite**: Lightweight, file-based, perfect for Python applications
- **PostgreSQL**: Advanced, open-source, excellent for complex queries
- **MySQL**: Popular, web-focused, great for web applications
- **Oracle**: Enterprise-grade, highly scalable
- **MongoDB**: NoSQL document database

***

## Database Types

### Relational Databases

**Relational databases** store data in tables with rows and columns, following the relational model. They use SQL for querying.

**Characteristics:**

- Structured data in tables
- Enforced relationships via foreign keys
- ACID compliance (Atomicity, Consistency, Isolation, Durability)
- Schema-defined structure

**Popular Relational Databases:**

- SQLite (Python's default)
- PostgreSQL
- MySQL
- Oracle Database
- Microsoft SQL Server

**Example Schema:**

```sql
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10, 2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

**Python Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Create tables
cursor.execute('''
    CREATE TABLE IF NOT EXISTS customers (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name VARCHAR(100) NOT NULL,
        email VARCHAR(100) UNIQUE
    )
''')

cursor.execute('''
    CREATE TABLE IF NOT EXISTS orders (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        customer_id INTEGER NOT NULL,
        total DECIMAL(10, 2),
        FOREIGN KEY (customer_id) REFERENCES customers(id)
    )
''')

# Insert data
cursor.execute("INSERT INTO customers (name, email) VALUES (?, ?)", 
               ('John Doe', 'john@example.com'))
cursor.execute("INSERT INTO orders (customer_id, total) VALUES (?, ?)", 
               (1, 99.99))

conn.commit()
conn.close()
```


### NoSQL Databases

**NoSQL databases** (Not Only SQL) store data in non-tabular formats, offering flexibility for unstructured or semi-structured data.

**Characteristics:**

- Schema-less or flexible schema
- Horizontal scalability
- No enforced relationships
- Various data models (document, key-value, graph, column-family)

**Use Cases:**

- Big Data applications
- Real-time web applications
- Content management systems
- IoT data storage

**Example (MongoDB-style document):**

```json
{
  "user_id": "12345",
  "name": "Alice Smith",
  "preferences": {
    "theme": "dark",
    "notifications": true
  },
  "orders": [
    {"order_id": "ord1", "total": 50.00},
    {"order_id": "ord2", "total": 75.00}
  ]
}
```

**Python Example (with pymongo):**

```python
from pymongo import MongoClient

client = MongoClient('mongodb://localhost:27017/')
db = client['mydatabase']
collection = db['users']

# Insert document
user = {
    "name": "Alice",
    "email": "alice@example.com",
    "preferences": {"theme": "dark"}
}
collection.insert_one(user)

# Query document
result = collection.find_one({"name": "Alice"})
print(result)
```


### Graph Databases

**Graph databases** store data as nodes (entities) and edges (relationships), optimized for complex relationship queries.

**Characteristics:**

- Native relationship storage
- Excellent for complex relationships
- Traversal-based queries
- Perfect for social networks, recommendation engines

**Popular Graph Databases:**

- Neo4j
- Amazon Neptune
- ArangoDB

**Example (Social Network):**

```
┌─────────┐       ┌─────────┐       ┌─────────┐
│  Alice  │──follows──│  Bob    │──follows──│  Charlie│
└─────────┘       └─────────┘       └─────────┘
     │                   │
     └────likes──────────┘
```

**Neo4j Query Example:**

```python
from neo4j import GraphDatabase

driver = GraphDatabase.driver("bolt://localhost:7687")

# Find friends of friends
with driver.session() as session:
    result = session.run("""
        MATCH (alice:Person {name: 'Alice'})-[:FRIEND]->(bob:Person)
        -[:FRIEND]->(friend_of_bob:Person)
        WHERE friend_of_bob.name != 'Alice'
        RETURN friend_of_bob.name
    """)
    for record in result:
        print(record["friend_of_bob.name"])
```


### Key-Value Stores

**Key-value stores** are the simplest NoSQL databases, storing data as unique keys mapped to values.

**Characteristics:**

- Extremely fast reads/writes
- Simple data model
- No complex queries
- Perfect for caching, session storage

**Popular Key-Value Stores:**

- Redis
- DynamoDB
- Riak

**Example:**

```
Key: "user:12345" → Value: {"name": "John", "email": "john@example.com"}
Key: "session:abc123" → Value: "user_id=12345&login_time=2024-01-01"
Key: "cache:page:home" → Value: "<html>Home Page Content...</html>"
```

**Python Example (Redis):**

```python
import redis

r = redis.Redis(host='localhost', port=6379, db=0)

# Set key-value
r.set('user:12345', '{"name": "John", "email": "john@example.com"}')

# Get value
user_data = r.get('user:12345')
print(user_data)

# Delete key
r.delete('user:12345')
```


### Document Databases

**Document databases** store data as documents (typically JSON, BSON, or XML), with flexible schemas.

**Characteristics:**

- Document-based storage (JSON/BSON)
- Flexible/nested schemas
- Indexing on document fields
- Good for content management, catalogs

**Popular Document Databases:**

- MongoDB
- CouchDB
- Firebase Firestore

**Example Document:**

```json
{
  "_id": "product123",
  "name": "Wireless Headphones",
  "category": "Electronics",
  "price": 79.99,
  "attributes": {
    "color": "Black",
    "battery_life": "20 hours",
    "wireless": true
  },
  "reviews": [
    {"user": "Alice", "rating": 5, "comment": "Great sound!"},
    {"user": "Bob", "rating": 4, "comment": "Good but pricey"}
  ]
}
```

**Python Example:**

```python
from pymongo import MongoClient

client = MongoClient('localhost')
db = client['products']
collection = db['products']

# Insert document
product = {
    "name": "Laptop",
    "price": 999.99,
    "specs": {
        "cpu": "Intel i7",
        "ram": "16GB",
        "storage": "512GB SSD"
    }
}
collection.insert_one(product)

# Query with nested field
result = collection.find_one({"specs.cpu": "Intel i7"})
print(result)
```


### Time-Series Databases

**Time-series databases** optimize storage and queries for data indexed by time, perfect for monitoring, IoT, and financial data.

**Characteristics:**

- Time-ordered data storage
- Efficient time-range queries
- Automatic data aggregation
- Built-in time functions

**Popular Time-Series Databases:**

- InfluxDB
- TimescaleDB
- MongoDB (with time-series collections)

**Example Data:**

```
timestamp: 2024-01-01 10:00:00, sensor_id: "temp1", value: 23.5
timestamp: 2024-01-01 10:01:00, sensor_id: "temp1", value: 23.7
timestamp: 2024-01-01 10:02:00, sensor_id: "temp1", value: 23.6
```

**Python Example (InfluxDB):**

```python
from influxdb import InfluxDBClient

client = InfluxDBClient(host='localhost', port=8086)
client.create_database('sensor_data')
db = client.db('sensor_data')

# Write time-series data
data = [
    {
        "measurement": "temperature",
        "tags": {"sensor_id": "temp1"},
        "fields": {"value": 23.5},
        "time": "2024-01-01T10:00:00Z"
    }
]
db.write_points(data)

# Query time-range
result = db.query('SELECT * FROM temperature WHERE time > now() - 1h')
print(result)
```


***

## Relational Model

### Tables

A **table** is a collection of related data entities, organized in rows and columns.

**Table Structure:**

```
┌─────────────────────────────────────────┐
│          TABLE: customers               │
├────────┬────────────────┬──────────────┤
│ id     │ name           │ email        │
├────────┼────────────────┼──────────────┤
│ 1      │ John Doe       │ john@mail.com│
│ 2      │ Jane Smith     │ jane@mail.com│
│ 3      │ Bob Johnson    │ bob@mail.com │
└────────┴────────────────┴──────────────┘
```

**Create Table Example:**

```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    hire_date DATE NOT NULL,
    salary DECIMAL(10, 2),
    department_id INTEGER
);
```

**Python Table Creation:**

```python
import sqlite3

conn = sqlite3.connect('company.db')
cursor = conn.cursor()

cursor.execute('''
    CREATE TABLE IF NOT EXISTS employees (
        employee_id INTEGER PRIMARY KEY AUTOINCREMENT,
        first_name VARCHAR(50) NOT NULL,
        last_name VARCHAR(50) NOT NULL,
        email VARCHAR(100) UNIQUE,
        hire_date DATE NOT NULL,
        salary DECIMAL(10, 2),
        department_id INTEGER
    )
''')

conn.commit()
conn.close()
```


### Rows

A **row** (also called record or tuple) represents a single entity in a table.

**Row Example:**

```
Row 1: (1, 'John Doe', 'john@mail.com', '2023-01-15', 50000.00, 10)
```

**Insert Row Example:**

```sql
INSERT INTO employees 
(first_name, last_name, email, hire_date, salary, department_id)
VALUES 
('John', 'Doe', 'john@mail.com', '2023-01-15', 50000.00, 10);
```

**Python Row Insertion:**

```python
cursor.execute('''
    INSERT INTO employees 
    (first_name, last_name, email, hire_date, salary, department_id)
    VALUES (?, ?, ?, ?, ?, ?)
''', ('John', 'Doe', 'john@mail.com', '2023-01-15', 50000.00, 10))

# Insert multiple rows
employees_data = [
    ('Jane', 'Smith', 'jane@mail.com', '2023-02-20', 55000.00, 10),
    ('Bob', 'Johnson', 'bob@mail.com', '2023-03-10', 48000.00, 20)
]

cursor.executemany('''
    INSERT INTO employees 
    (first_name, last_name, email, hire_date, salary, department_id)
    VALUES (?, ?, ?, ?, ?, ?)
''', employees_data)
```


### Columns

A **column** (also called field or attribute) defines a specific property of the entities in a table.

**Column Properties:**


| Property | Description | Example |
| :-- | :-- | :-- |
| Name | Column identifier | `email` |
| Data Type | Type of data stored | `VARCHAR(100)` |
| Constraints | Rules for data | `NOT NULL`, `UNIQUE` |
| Default | Default value | `DEFAULT CURRENT_TIMESTAMP` |

**Column Examples:**

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,          -- Column: id, type: INTEGER
    name VARCHAR(100) NOT NULL,      -- Column: name, type: VARCHAR(100)
    price DECIMAL(10, 2),            -- Column: price, type: DECIMAL
    quantity INTEGER DEFAULT 0,      -- Column: quantity, default: 0
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP  -- Column: created_at
);
```

**Common Data Types:**


| Type | Description | Example |
| :-- | :-- | :-- |
| `INTEGER` | Whole numbers | `42`, `-100` |
| `VARCHAR(n)` | Variable text (max n chars) | `'Hello'` |
| `TEXT` | Unlimited text | `'Long paragraph...'` |
| `DECIMAL(p,s)` | Exact decimal (precision, scale) | `99.99` |
| `FLOAT` | Approximate decimal | `3.14159` |
| `DATE` | Date (YYYY-MM-DD) | `'2024-01-15'` |
| `TIMESTAMP` | Date and time | `'2024-01-15 10:30:00'` |
| `BOOLEAN` | True/False | `TRUE`, `FALSE` |

### Keys

**Keys** define relationships and ensure data integrity.


| Key Type | Purpose | Example |
| :-- | :-- | :-- |
| **Primary Key** | uniquely identifies each row | `id INTEGER PRIMARY KEY` |
| **Foreign Key** | references primary key in another table | `customer_id FOREIGN KEY REFERENCES customers(id)` |
| **Unique Key** | ensures no duplicate values | `email UNIQUE` |
| **Composite Key** | primary key with multiple columns | `(order_id, product_id) PRIMARY KEY` |

**Primary Key Example:**

```sql
CREATE TABLE users (
    user_id INTEGER PRIMARY KEY,  -- Each user has unique ID
    username VARCHAR(50) NOT NULL
);
```

**Foreign Key Example:**

```sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
    -- Ensures order references existing user
);
```

**Python Keys Example:**

```python
cursor.execute('''
    CREATE TABLE IF NOT EXISTS users (
        user_id INTEGER PRIMARY KEY AUTOINCREMENT,
        username VARCHAR(50) NOT NULL UNIQUE
    )
''')

cursor.execute('''
    CREATE TABLE IF NOT EXISTS orders (
        order_id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (user_id) REFERENCES users(user_id)
    )
''')
```


### Constraints

**Constraints** enforce rules on data to maintain integrity.


| Constraint | Purpose | Example |
| :-- | :-- | :-- |
| `PRIMARY KEY` | Unique identifier | `id INTEGER PRIMARY KEY` |
| `NOT NULL` | Value required | `name VARCHAR(50) NOT NULL` |
| `UNIQUE` | No duplicates | `email VARCHAR(100) UNIQUE` |
| `DEFAULT` | Default value | `status VARCHAR(20) DEFAULT 'active'` |
| `CHECK` | Custom validation | `age INTEGER CHECK(age >= 0)` |
| `FOREIGN KEY` | Reference another table | `dept_id FOREIGN KEY REFERENCES departments(id)` |

**Constraint Examples:**

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,           -- Name required
    price DECIMAL(10, 2) CHECK(price > 0), -- Price must be positive
    quantity INTEGER DEFAULT 0,           -- Default quantity: 0
    sku VARCHAR(50) UNIQUE,               -- No duplicate SKUs
    category_id INTEGER,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

**Python Constraints Example:**

```python
cursor.execute('''
    CREATE TABLE IF NOT EXISTS products (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name VARCHAR(100) NOT NULL,
        price DECIMAL(10, 2) CHECK(price > 0),
        quantity INTEGER DEFAULT 0,
        sku VARCHAR(50) UNIQUE
    )
''')

# Try to insert invalid data (will fail)
try:
    cursor.execute('''
        INSERT INTO products (name, price, quantity) 
        VALUES ('Invalid', -10.00, 5)
    ''')
except sqlite3.IntegrityError as e:
    print(f"Constraint violated: {e}")  # price must be positive
```


***

## SQL Fundamentals

### SELECT

**SELECT** retrieves data from a database.

**Basic Syntax:**

```sql
SELECT column1, column2, ...
FROM table_name;
```

**Examples:**

```sql
-- Select all columns
SELECT * FROM customers;

-- Select specific columns
SELECT name, email FROM customers;

-- Select with alias
SELECT name AS customer_name, email AS contact_email FROM customers;
```

**Python SELECT Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Select all customers
cursor.execute("SELECT * FROM customers")
all_customers = cursor.fetchall()
for customer in all_customers:
    print(customer)

# Select specific columns
cursor.execute("SELECT name, email FROM customers WHERE id = 1")
customer = cursor.fetchone()
print(f"Name: {customer[0]}, Email: {customer[1]}")

# Select with parameter
cursor.execute("SELECT * FROM customers WHERE id = ?", (1,))
customer = cursor.fetchone()
print(customer)

conn.close()
```


### INSERT

**INSERT** adds new rows to a table.

**Basic Syntax:**

```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

**Examples:**

```sql
-- Insert single row
INSERT INTO customers (name, email) 
VALUES ('John Doe', 'john@example.com');

-- Insert multiple rows
INSERT INTO customers (name, email) 
VALUES 
('Jane Smith', 'jane@example.com'),
('Bob Johnson', 'bob@example.com');

-- Insert with all columns (including auto-increment)
INSERT INTO customers 
VALUES (1, 'John Doe', 'john@example.com');
```

**Python INSERT Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Insert single row (with parameterized query - secure!)
cursor.execute('''
    INSERT INTO customers (name, email) 
    VALUES (?, ?)
''', ('John Doe', 'john@example.com'))

# Insert multiple rows
customers_data = [
    ('Jane Smith', 'jane@example.com'),
    ('Bob Johnson', 'bob@example.com'),
    ('Alice Brown', 'alice@example.com')
]

cursor.executemany('''
    INSERT INTO customers (name, email) 
    VALUES (?, ?)
''', customers_data)

# Get inserted row ID
cursor.execute('''
    INSERT INTO customers (name, email) 
    VALUES (?, ?)
''', ('New Customer', 'new@example.com'))
new_id = cursor.lastrowid
print(f"Inserted customer ID: {new_id}")

conn.commit()
conn.close()
```


### UPDATE

**UPDATE** modifies existing rows.

**Basic Syntax:**

```sql
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;
```

**⚠️ Important:** Always use `WHERE` clause! Without it, ALL rows will be updated.

**Examples:**

```sql
-- Update single column
UPDATE customers 
SET email = 'newemail@example.com'
WHERE id = 1;

-- Update multiple columns
UPDATE customers 
SET name = 'John Updated', email = 'updated@example.com'
WHERE id = 1;

-- Update with condition
UPDATE customers 
SET status = 'inactive'
WHERE last_purchase_date < '2023-01-01';

-- Update all rows (WARNING: dangerous!)
UPDATE customers SET status = 'active';  -- Updates EVERY customer!
```

**Python UPDATE Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Update single row (parameterized)
cursor.execute('''
    UPDATE customers 
    SET email = ?
    WHERE id = ?
''', ('newemail@example.com', 1))

# Update multiple columns
cursor.execute('''
    UPDATE customers 
    SET name = ?, email = ?
    WHERE id = ?
''', ('John Updated', 'updated@example.com', 1))

# Update with condition
cursor.execute('''
    UPDATE customers 
    SET status = 'inactive'
    WHERE last_purchase_date < ?
''', ('2023-01-01',))

# Check how many rows were updated
rows_updated = cursor.rowcount
print(f"Rows updated: {rows_updated}")

conn.commit()
conn.close()
```


### DELETE

**DELETE** removes rows from a table.

**Basic Syntax:**

```sql
DELETE FROM table_name
WHERE condition;
```

**⚠️ Important:** Always use `WHERE` clause! Without it, ALL rows will be deleted.

**Examples:**

```sql
-- Delete single row
DELETE FROM customers 
WHERE id = 1;

-- Delete with condition
DELETE FROM customers 
WHERE status = 'inactive' AND last_purchase_date < '2022-01-01';

-- Delete all rows (WARNING: dangerous!)
DELETE FROM customers;  -- Deletes EVERY customer!

-- Delete with LIMIT (MySQL/PostgreSQL)
DELETE FROM customers 
WHERE status = 'inactive' 
LIMIT 10;
```

**Python DELETE Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Delete single row (parameterized)
cursor.execute('''
    DELETE FROM customers 
    WHERE id = ?
''', (1,))

# Delete with condition
cursor.execute('''
    DELETE FROM customers 
    WHERE status = 'inactive' AND last_purchase_date < ?
''', ('2022-01-01',))

# Check how many rows were deleted
rows_deleted = cursor.rowcount
print(f"Rows deleted: {rows_deleted}")

# Verify deletion
cursor.execute("SELECT COUNT(*) FROM customers")
count = cursor.fetchone()[0]
print(f"Remaining customers: {count}")

conn.commit()
conn.close()
```


***

## Filtering

### WHERE

**WHERE** filters rows based on conditions.

**Basic Syntax:**

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

**Comparison Operators:**


| Operator | Description | Example |
| :-- | :-- | :-- |
| `=` | Equal | `WHERE age = 25` |
| `!=` or `<>` | Not equal | `WHERE status != 'inactive'` |
| `>` | Greater than | `WHERE price > 50` |
| `<` | Less than | `WHERE quantity < 10` |
| `>=` | Greater or equal | `WHERE score >= 90` |
| `<=` | Less or equal | `WHERE age <= 65` |

**Logical Operators:**


| Operator | Description | Example |
| :-- | :-- | :-- |
| `AND` | Both conditions true | `WHERE age > 20 AND status = 'active'` |
| `OR` | At least one true | `WHERE status = 'active' OR status = 'pending'` |
| `NOT` | Negates condition | `WHERE NOT status = 'inactive'` |

**Other Operators:**


| Operator | Description | Example |
| :-- | :-- | :-- |
| `IN` | In list | `WHERE id IN (1, 2, 3)` |
| `NOT IN` | Not in list | `WHERE status NOT IN ('inactive', 'deleted')` |
| `BETWEEN` | Range | `WHERE age BETWEEN 20 AND 30` |
| `NOT BETWEEN` | Not in range | `WHERE price NOT BETWEEN 50 AND 100` |
| `LIKE` | Pattern match | `WHERE name LIKE 'J%'` |
| `NOT LIKE` | Not pattern | `WHERE email NOT LIKE '%test%'` |
| `IS NULL` | Is null | `WHERE email IS NULL` |
| `IS NOT NULL` | Is not null | `WHERE email IS NOT NULL` |

**Examples:**

```sql
-- Simple condition
SELECT * FROM customers WHERE age > 25;

-- Multiple conditions (AND)
SELECT * FROM customers 
WHERE age > 25 AND status = 'active';

-- Multiple conditions (OR)
SELECT * FROM customers 
WHERE status = 'active' OR status = 'pending';

-- Using IN
SELECT * FROM customers 
WHERE id IN (1, 2, 3, 5);

-- Using BETWEEN
SELECT * FROM products 
WHERE price BETWEEN 50 AND 100;

-- Pattern matching (LIKE)
SELECT * FROM customers 
WHERE name LIKE 'J%';  -- Starts with J

SELECT * FROM customers 
WHERE email LIKE '%@gmail.com';  -- Ends with @gmail.com

-- Handle NULL values
SELECT * FROM customers 
WHERE email IS NULL;

SELECT * FROM customers 
WHERE email IS NOT NULL;
```

**Python WHERE Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Simple WHERE
cursor.execute("SELECT * FROM customers WHERE age > 25")
results = cursor.fetchall()

# AND condition
cursor.execute('''
    SELECT * FROM customers 
    WHERE age > 25 AND status = 'active'
''')
results = cursor.fetchall()

# OR condition
cursor.execute('''
    SELECT * FROM customers 
    WHERE status = 'active' OR status = 'pending'
''')
results = cursor.fetchall()

# Using IN with parameter
cursor.execute('''
    SELECT * FROM customers 
    WHERE id IN (?, ?, ?, ?)
''', (1, 2, 3, 5))
results = cursor.fetchall()

# Using LIKE with parameter
cursor.execute('''
    SELECT * FROM customers 
    WHERE name LIKE ?
''', ('J%',))
results = cursor.fetchall()

# IS NULL
cursor.execute('''
    SELECT * FROM customers 
    WHERE email IS NULL
''')
results = cursor.fetchall()

conn.close()
```


### ORDER BY

**ORDER BY** sorts results.

**Basic Syntax:**

```sql
SELECT column1, column2
FROM table_name
ORDER BY column1 ASC|DESC, column2 ASC|DESC;
```

**Examples:**

```sql
-- Sort ascending (default)
SELECT * FROM customers ORDER BY name;

-- Sort descending
SELECT * FROM customers ORDER BY age DESC;

-- Sort multiple columns
SELECT * FROM customers 
ORDER BY status ASC, age DESC;

-- Sort by expression
SELECT name, (price * quantity) AS total_value
FROM products
ORDER BY total_value DESC;

-- Sort with NULL handling
SELECT * FROM customers 
ORDER BY email IS NULL, email ASC;
```

**Python ORDER BY Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Sort ascending
cursor.execute("SELECT * FROM customers ORDER BY name ASC")
sorted_customers = cursor.fetchall()

# Sort descending
cursor.execute("SELECT * FROM products ORDER BY price DESC")
sorted_products = cursor.fetchall()

# Sort multiple columns
cursor.execute('''
    SELECT * FROM orders 
    ORDER BY status ASC, order_date DESC
''')
sorted_orders = cursor.fetchall()

# Sort with limit
cursor.execute('''
    SELECT * FROM customers 
    ORDER BY age DESC 
    LIMIT 5
''')
top_5_oldest = cursor.fetchall()

conn.close()
```


### LIMIT

**LIMIT** restricts the number of rows returned.

**Basic Syntax:**

```sql
SELECT column1, column2
FROM table_name
LIMIT number;
```

**Examples:**

```sql
-- Get first 10 rows
SELECT * FROM customers LIMIT 10;

-- Get top 5 highest priced products
SELECT * FROM products ORDER BY price DESC LIMIT 5;

-- LIMIT with OFFSET (pagination)
SELECT * FROM customers LIMIT 10 OFFSET 0;  -- First page (rows 1-10)
SELECT * FROM customers LIMIT 10 OFFSET 10;  -- Second page (rows 11-20)
SELECT * FROM customers LIMIT 10 OFFSET 20;  -- Third page (rows 21-30)

-- LIMIT with ORDER BY
SELECT * FROM orders 
ORDER BY order_date DESC 
LIMIT 10;
```

**Python LIMIT Example (Pagination):**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

def get_customers_page(page_number, page_size=10):
    """Get customers for a specific page"""
    offset = (page_number - 1) * page_size
    cursor.execute('''
        SELECT * FROM customers 
        ORDER BY id ASC 
        LIMIT ? OFFSET ?
    ''', (page_size, offset))
    return cursor.fetchall()

# Get page 1
page1 = get_customers_page(1, 10)
print(f"Page 1: {len(page1)} customers")

# Get page 2
page2 = get_customers_page(2, 10)
print(f"Page 2: {len(page2)} customers")

# Get top 3 customers
cursor.execute('''
    SELECT * FROM customers 
    ORDER BY age DESC 
    LIMIT 3
''')
top_3 = cursor.fetchall()

conn.close()
```


### DISTINCT

**DISTINCT** returns unique values.

**Basic Syntax:**

```sql
SELECT DISTINCT column1, column2
FROM table_name;
```

**Examples:**

```sql
-- Get unique status values
SELECT DISTINCT status FROM customers;

-- Get unique combinations
SELECT DISTINCT country, city FROM customers;

-- Count distinct values
SELECT COUNT(DISTINCT status) FROM customers;

-- DISTINCT with ORDER BY
SELECT DISTINCT country FROM customers ORDER BY country;
```

**Python DISTINCT Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Get unique statuses
cursor.execute("SELECT DISTINCT status FROM customers")
unique_statuses = cursor.fetchall()
print(f"Unique statuses: {unique_statuses}")

# Get unique country-city combinations
cursor.execute("SELECT DISTINCT country, city FROM customers")
unique_locations = cursor.fetchall()
print(f"Unique locations: {unique_locations}")

# Count distinct statuses
cursor.execute("SELECT COUNT(DISTINCT status) FROM customers")
distinct_count = cursor.fetchone()[0]
print(f"Number of unique statuses: {distinct_count}")

conn.close()
```


***

## Joins

Joins combine rows from multiple tables based on related columns.

```
┌──────────────┐         ┌──────────────┐
│   TABLE A    │         │   TABLE B    │
│              │         │              │
│  id │ name   │         │  id │ value  │
│  1  │ Alice  │◄──┬───►│  1  │ 100    │
│  2  │ Bob    │───┼───►│  2  │ 200    │
│  3  │ Carol  │───┘     │  3  │ 300    │
│  4  │ Dave   │         │  4  │ 400    │
└──────────────┘         └──────────────┘
```


### INNER JOIN

**INNER JOIN** returns rows where there's a match in BOTH tables.

**Syntax:**

```sql
SELECT columns
FROM table1
INNER JOIN table2 ON table1.column = table2.column;
```

**Visual:**

```
INNER JOIN: Only matching rows
┌─────────┬─────────┐
│   A     │    B    │
├─────────┼─────────┤
│  ✓ Match│  ✓ Match│  ← Included
│  No Match│  No Match│  ← Excluded
└─────────┴─────────┘
```

**Example:**

```sql
-- Get orders with customer names
SELECT 
    c.name AS customer_name,
    o.order_id,
    o.total,
    o.order_date
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;

-- Result: Only customers who have orders
```

**Python INNER JOIN Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# INNER JOIN customers and orders
cursor.execute('''
    SELECT 
        c.name AS customer_name,
        c.email,
        o.order_id,
        o.total,
        o.order_date
    FROM customers c
    INNER JOIN orders o ON c.id = o.customer_id
    ORDER BY o.order_date DESC
''')

orders_with_customers = cursor.fetchall()
for order in orders_with_customers:
    print(f"{order[0]} ({order[1]}): ${order[3]} on {order[4]}")

conn.close()
```


### LEFT JOIN

**LEFT JOIN** returns ALL rows from LEFT table, plus matched rows from RIGHT table (NULL if no match).

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2 ON table1.column = table2.column;
```

**Visual:**

```
LEFT JOIN: All left rows + matched right rows
┌─────────┬─────────┐
│   A     │    B    │
├─────────┼─────────┤
│  ✓ Match│  ✓ Match│  ← Included (with B data)
│  No Match│  (NULL) │  ← Included (B is NULL)
└─────────┴─────────┘
```

**Example:**

```sql
-- Get ALL customers, including those without orders
SELECT 
    c.name AS customer_name,
    c.email,
    o.order_id,
    o.total
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;

-- Result: All customers, order columns NULL for customers without orders
```

**Python LEFT JOIN Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# LEFT JOIN - all customers, even without orders
cursor.execute('''
    SELECT 
        c.name AS customer_name,
        c.email,
        o.order_id,
        o.total
    FROM customers c
    LEFT JOIN orders o ON c.id = o.customer_id
    ORDER BY c.name
''')

all_customers_orders = cursor.fetchall()
for row in all_customers_orders:
    if row[2] is None:
        print(f"{row[0]} ({row[1]}): No orders")
    else:
        print(f"{row[0]} ({row[1]}): Order #{row[2]} - ${row[3]}")

conn.close()
```


### RIGHT JOIN

**RIGHT JOIN** returns ALL rows from RIGHT table, plus matched rows from LEFT table (NULL if no match).

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2 ON table1.column = table2.column;
```

**Visual:**

```
RIGHT JOIN: All right rows + matched left rows
┌─────────┬─────────┐
│   A     │    B    │
├─────────┼─────────┤
│  ✓ Match│  ✓ Match│  ← Included (with A data)
│  (NULL) │  No Match│  ← Included (A is NULL)
└─────────┴─────────┘
```

**Example:**

```sql
-- Get ALL orders, including those without valid customers
SELECT 
    c.name AS customer_name,
    o.order_id,
    o.total
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;

-- Note: SQLite doesn't support RIGHT JOIN directly
-- Use LEFT JOIN with reversed table order:
SELECT 
    c.name AS customer_name,
    o.order_id,
    o.total
FROM orders o
LEFT JOIN customers c ON c.id = o.customer_id;
```

**Python RIGHT JOIN Example (using LEFT JOIN workaround):**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# RIGHT JOIN workaround using LEFT JOIN
cursor.execute('''
    SELECT 
        c.name AS customer_name,
        o.order_id,
        o.total
    FROM orders o
    LEFT JOIN customers c ON c.id = o.customer_id
''')

all_orders_customers = cursor.fetchall()
for row in all_orders_customers:
    if row[0] is None:
        print(f"Order #{row[1]}: Invalid customer - ${row[2]}")
    else:
        print(f"Order #{row[1]}: {row[0]} - ${row[2]}")

conn.close()
```


### FULL JOIN

**FULL JOIN** returns ALL rows from BOTH tables (matched or not).

**Syntax:**

```sql
SELECT columns
FROM table1
FULL JOIN table2 ON table1.column = table2.column;
```

**Visual:**

```
FULL JOIN: All rows from both tables
┌─────────┬─────────┐
│   A     │    B    │
├─────────┼─────────┤
│  ✓ Match│  ✓ Match│  ← Included (both data)
│  No Match│  (NULL) │  ← Included (A only)
│  (NULL) │  No Match│  ← Included (B only)
└─────────┴─────────┘
```

**Example:**

```sql
-- Get ALL customers AND ALL orders
SELECT 
    c.name AS customer_name,
    o.order_id,
    o.total
FROM customers c
FULL JOIN orders o ON c.id = o.customer_id;

-- Note: SQLite doesn't support FULL JOIN directly
-- Use UNION of LEFT and RIGHT JOIN:
SELECT 
    c.name,
    o.order_id,
    o.total
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
UNION
SELECT 
    c.name,
    o.order_id,
    o.total
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;
```

**Python FULL JOIN Example (workaround):**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# FULL JOIN workaround using UNION
cursor.execute('''
    SELECT 
        c.name AS customer_name,
        o.order_id,
        o.total
    FROM customers c
    LEFT JOIN orders o ON c.id = o.customer_id
    UNION
    SELECT 
        c.name AS customer_name,
        o.order_id,
        o.total
    FROM orders o
    LEFT JOIN customers c ON c.id = o.customer_id
''')

full_join_results = cursor.fetchall()
for row in full_join_results:
    customer = row[0] if row[0] else '(No customer)'
    order = f'Order #{row[1]}: ${row[2]}' if row[1] else '(No order)'
    print(f"{customer} - {order}")

conn.close()
```


### SELF JOIN

**SELF JOIN** joins a table with itself, useful for hierarchical data or comparisons.

**Syntax:**

```sql
SELECT columns
FROM table1 t1
JOIN table1 t2 ON t1.column = t2.column;
```

**Examples:**

```sql
-- Find employees with same manager
SELECT 
    e1.name AS employee1,
    e2.name AS employee2,
    e1.manager_id
FROM employees e1
INNER JOIN employees e2 ON e1.manager_id = e2.employee_id
WHERE e1.employee_id != e2.employee_id;

-- Find customers in same city
SELECT 
    c1.name AS customer1,
    c2.name AS customer2,
    c1.city
FROM customers c1
INNER JOIN customers c2 ON c1.city = c2.city
WHERE c1.id != c2.id;

-- Employee hierarchy (manager-employee relationship)
SELECT 
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

**Python SELF JOIN Example:**

```python
import sqlite3

conn = sqlite3.connect('company.db')
cursor = conn.cursor()

# Create employees table with manager relationship
cursor.execute('''
    CREATE TABLE IF NOT EXISTS employees (
        employee_id INTEGER PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        manager_id INTEGER,
        FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
    )
''')

# Insert data
employees_data = [
    (1, 'John CEO', None),
    (2, 'Jane Manager', 1),
    (3, 'Bob Employee', 2),
    (4, 'Alice Employee', 2),
    (5, 'Charlie Employee', 1)
]

cursor.executemany('''
    INSERT OR REPLACE INTO employees (employee_id, name, manager_id)
    VALUES (?, ?, ?)
''', employees_data)

# SELF JOIN - find employee-manager relationships
cursor.execute('''
    SELECT 
        e.name AS employee,
        m.name AS manager
    FROM employees e
    LEFT JOIN employees m ON e.manager_id = m.employee_id
    ORDER BY e.name
''')

employee_managers = cursor.fetchall()
for emp, mgr in employee_managers:
    manager_name = mgr if mgr else '(No manager - CEO)'
    print(f"{emp} → {manager_name}")

conn.commit()
conn.close()
```


***

## Aggregation

Aggregation functions perform calculations on multiple rows and return a single value.

### COUNT

**COUNT** returns the number of rows.

**Syntax:**

```sql
COUNT(column) -- Count non-null values
COUNT(*) -- Count all rows
COUNT(DISTINCT column) -- Count unique values
```

**Examples:**

```sql
-- Count total customers
SELECT COUNT(*) FROM customers;

-- Count customers with email
SELECT COUNT(email) FROM customers;

-- Count unique countries
SELECT COUNT(DISTINCT country) FROM customers;

-- Count orders per customer
SELECT 
    customer_id,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id;

-- Count active customers
SELECT COUNT(*) FROM customers WHERE status = 'active';
```

**Python COUNT Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Total customers
cursor.execute("SELECT COUNT(*) FROM customers")
total_customers = cursor.fetchone()[0]
print(f"Total customers: {total_customers}")

# Unique countries
cursor.execute("SELECT COUNT(DISTINCT country) FROM customers")
unique_countries = cursor.fetchone()[0]
print(f"Unique countries: {unique_countries}")

# Orders per customer
cursor.execute('''
    SELECT 
        customer_id,
        COUNT(*) AS order_count
    FROM orders
    GROUP BY customer_id
''')
orders_per_customer = cursor.fetchall()
for customer_id, count in orders_per_customer:
    print(f"Customer {customer_id}: {count} orders")

conn.close()
```


### SUM

**SUM** returns the total of a numeric column.

**Syntax:**

```sql
SUM(column)
SUM(DISTINCT column)
```

**Examples:**

```sql
-- Total revenue
SELECT SUM(total) FROM orders;

-- Total revenue per customer
SELECT 
    customer_id,
    SUM(total) AS total_revenue
FROM orders
GROUP BY customer_id;

-- Sum with condition
SELECT SUM(total) FROM orders WHERE status = 'completed';

-- Sum distinct values
SELECT SUM(DISTINCT price) FROM products;
```

**Python SUM Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Total revenue
cursor.execute("SELECT SUM(total) FROM orders")
total_revenue = cursor.fetchone()[0]
print(f"Total revenue: ${total_revenue:.2f}")

# Revenue per customer
cursor.execute('''
    SELECT 
        c.name,
        SUM(o.total) AS total_revenue
    FROM customers c
    INNER JOIN orders o ON c.id = o.customer_id
    GROUP BY c.id
    ORDER BY total_revenue DESC
''')
revenue_per_customer = cursor.fetchall()
for name, revenue in revenue_per_customer:
    print(f"{name}: ${revenue:.2f}")

conn.close()
```


### AVG

**AVG** returns the average of a numeric column.

**Syntax:**

```sql
AVG(column)
AVG(DISTINCT column)
```

**Examples:**

```sql
-- Average order value
SELECT AVG(total) FROM orders;

-- Average salary per department
SELECT 
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;

-- Average with condition
SELECT AVG(total) FROM orders WHERE status = 'completed';

-- Average distinct prices
SELECT AVG(DISTINCT price) FROM products;
```

**Python AVG Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Average order value
cursor.execute("SELECT AVG(total) FROM orders")
avg_order_value = cursor.fetchone()[0]
print(f"Average order value: ${avg_order_value:.2f}")

# Average salary per department
cursor.execute('''
    SELECT 
        department_id,
        AVG(salary) AS average_salary,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
''')
avg_salaries = cursor.fetchall()
for dept_id, avg_sal, count in avg_salaries:
    print(f"Department {dept_id}: ${avg_sal:.2f} avg ({count} employees)")

conn.close()
```


### MIN

**MIN** returns the minimum value.

**Syntax:**

```sql
MIN(column)
```

**Examples:**

```sql
-- Lowest price
SELECT MIN(price) FROM products;

-- Earliest order date
SELECT MIN(order_date) FROM orders;

-- Minimum salary per department
SELECT 
    department_id,
    MIN(salary) AS min_salary
FROM employees
GROUP BY department_id;

-- Get row with minimum value
SELECT * FROM products 
WHERE price = (SELECT MIN(price) FROM products);
```

**Python MIN Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Lowest price
cursor.execute("SELECT MIN(price) FROM products")
min_price = cursor.fetchone()[0]
print(f"Lowest price: ${min_price:.2f}")

# Get product with lowest price
cursor.execute('''
    SELECT * FROM products 
    WHERE price = (SELECT MIN(price) FROM products)
''')
cheapest_product = cursor.fetchone()
print(f"Cheapest: {cheapest_product[1]} - ${cheapest_product[2]}")

# Minimum salary per department
cursor.execute('''
    SELECT 
        department_id,
        MIN(salary) AS min_salary,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
''')
min_salaries = cursor.fetchall()
for dept_id, min_sal, count in min_salaries:
    print(f"Department {dept_id}: ${min_sal:.2f} min ({count} employees)")

conn.close()
```


### MAX

**MAX** returns the maximum value.

**Syntax:**

```sql
MAX(column)
```

**Examples:**

```sql
-- Highest price
SELECT MAX(price) FROM products;

-- Latest order date
SELECT MAX(order_date) FROM orders;

-- Maximum salary per department
SELECT 
    department_id,
    MAX(salary) AS max_salary
FROM employees
GROUP BY department_id;

-- Get row with maximum value
SELECT * FROM products 
WHERE price = (SELECT MAX(price) FROM products);
```

**Python MAX Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Highest price
cursor.execute("SELECT MAX(price) FROM products")
max_price = cursor.fetchone()[0]
print(f"Highest price: ${max_price:.2f}")

# Get product with highest price
cursor.execute('''
    SELECT * FROM products 
    WHERE price = (SELECT MAX(price) FROM products)
''')
most_expensive = cursor.fetchone()
print(f"Most expensive: {most_expensive[1]} - ${most_expensive[2]}")

# Maximum salary per department
cursor.execute('''
    SELECT 
        department_id,
        MAX(salary) AS max_salary
    FROM employees
    GROUP BY department_id
''')
max_salaries = cursor.fetchall()
for dept_id, max_sal in max_salaries:
    print(f"Department {dept_id}: ${max_sal:.2f} max")

conn.close()
```


### GROUP BY

**GROUP BY** groups rows with same values, used with aggregation functions.

**Syntax:**

```sql
SELECT column1, AGG(column2)
FROM table
GROUP BY column1;
```

**Examples:**

```sql
-- Order count per customer
SELECT 
    customer_id,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id;

-- Total revenue per category
SELECT 
    category_id,
    SUM(total) AS total_revenue
FROM orders
GROUP BY category_id;

-- Average salary per department
SELECT 
    department_id,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id;

-- Multiple GROUP BY columns
SELECT 
    department_id,
    job_title,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id, job_title;

-- GROUP BY with ORDER BY
SELECT 
    country,
    COUNT(*) AS customer_count
FROM customers
GROUP BY country
ORDER BY customer_count DESC;
```

**Python GROUP BY Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Order count per customer
cursor.execute('''
    SELECT 
        c.name,
        COUNT(o.order_id) AS order_count,
        SUM(o.total) AS total_revenue
    FROM customers c
    LEFT JOIN orders o ON c.id = o.customer_id
    GROUP BY c.id
    ORDER BY order_count DESC
''')
customer_stats = cursor.fetchall()
for name, count, revenue in customer_stats:
    print(f"{name}: {count} orders, ${revenue:.2f} revenue")

# Products per category
cursor.execute('''
    SELECT 
        category,
        COUNT(*) AS product_count,
        AVG(price) AS avg_price,
        SUM(quantity) AS total_inventory
    FROM products
    GROUP BY category
    ORDER BY product_count DESC
''')
category_stats = cursor.fetchall()
for category, count, avg_price, inventory in category_stats:
    print(f"{category}: {count} products, ${avg_price:.2f} avg, {inventory} units")

conn.close()
```


### HAVING

**HAVING** filters grouped results (used with GROUP BY).

**Syntax:**

```sql
SELECT column1, AGG(column2)
FROM table
GROUP BY column1
HAVING condition;
```

**Difference from WHERE:**

- `WHERE` filters rows BEFORE grouping
- `HAVING` filters groups AFTER grouping

**Examples:**

```sql
-- Customers with more than 5 orders
SELECT 
    customer_id,
    COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;

-- Categories with average price > $100
SELECT 
    category,
    AVG(price) AS avg_price
FROM products
GROUP BY category
HAVING AVG(price) > 100;

-- Departments with more than 10 employees and avg salary > $50000
SELECT 
    department_id,
    COUNT(*) AS employee_count,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 10 AND AVG(salary) > 50000;

-- HAVING with ORDER BY
SELECT 
    country,
    COUNT(*) AS customer_count
FROM customers
GROUP BY country
HAVING COUNT(*) > 10
ORDER BY customer_count DESC;
```

**Python HAVING Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Customers with more than 3 orders
cursor.execute('''
    SELECT 
        c.name,
        COUNT(o.order_id) AS order_count,
        SUM(o.total) AS total_revenue
    FROM customers c
    INNER JOIN orders o ON c.id = o.customer_id
    GROUP BY c.id
    HAVING COUNT(o.order_id) > 3
    ORDER BY order_count DESC
''')
vip_customers = cursor.fetchall()
for name, count, revenue in vip_customers:
    print(f"{name}: {count} orders, ${revenue:.2f} revenue")

# Categories with average price > $50
cursor.execute('''
    SELECT 
        category,
        AVG(price) AS avg_price,
        COUNT(*) AS product_count
    FROM products
    GROUP BY category
    HAVING AVG(price) > 50
    ORDER BY avg_price DESC
''')
high_price_categories = cursor.fetchall()
for category, avg_price, count in high_price_categories:
    print(f"{category}: ${avg_price:.2f} avg, {count} products")

conn.close()
```


***

## Subqueries

**Subqueries** (nested queries) are queries inside other queries.

**Types:**

1. **Scalar subquery**: Returns single value
2. **Row subquery**: Returns single row
3. **Table subquery**: Returns multiple rows/columns

**Examples:**

```sql
-- Scalar subquery in SELECT
SELECT 
    name,
    price,
    (SELECT AVG(price) FROM products) AS avg_price,
    price - (SELECT AVG(price) FROM products) AS diff_from_avg
FROM products;

-- Scalar subquery in WHERE
SELECT * FROM products
WHERE price > (SELECT AVG(price) FROM products);

-- Table subquery in WHERE (IN)
SELECT * FROM customers
WHERE id IN (SELECT customer_id FROM orders WHERE total > 100);

-- Table subquery in WHERE (EXISTS)
SELECT * FROM customers
WHERE EXISTS (SELECT 1 FROM orders WHERE customer_id = customers.id);

-- Subquery in FROM
SELECT 
    customer_id,
    total_orders
FROM (
    SELECT 
        customer_id,
        COUNT(*) AS total_orders
    FROM orders
    GROUP BY customer_id
) AS customer_orders
WHERE total_orders > 5;

-- Correlated subquery
SELECT 
    c.name,
    (SELECT COUNT(*) FROM orders WHERE customer_id = c.id) AS order_count
FROM customers c;
```

**Python Subquery Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Scalar subquery - products above average price
cursor.execute('''
    SELECT 
        name,
        price,
        (SELECT AVG(price) FROM products) AS avg_price
    FROM products
    WHERE price > (SELECT AVG(price) FROM products)
    ORDER BY price DESC
''')
above_avg_products = cursor.fetchall()
for name, price, avg in above_avg_products:
    print(f"{name}: ${price:.2f} (avg: ${avg:.2f})")

# Table subquery - customers with orders > $100
cursor.execute('''
    SELECT * FROM customers
    WHERE id IN (
        SELECT customer_id FROM orders WHERE total > 100
    )
''')
high_value_customers = cursor.fetchall()
for customer in high_value_customers:
    print(f"Customer: {customer[1]}, Email: {customer[2]}")

# Correlated subquery - order count per customer
cursor.execute('''
    SELECT 
        c.name,
        (SELECT COUNT(*) FROM orders WHERE customer_id = c.id) AS order_count
    FROM customers c
    ORDER BY order_count DESC
''')
customer_order_counts = cursor.fetchall()
for name, count in customer_order_counts:
    print(f"{name}: {count} orders")

conn.close()
```


***

## Views

**Views** are virtual tables based on query results.

**Benefits:**

- Simplify complex queries
- Hide sensitive data
- Reuse query logic
- Improve security

**Examples:**

```sql
-- Create view
CREATE VIEW customer_orders AS
SELECT 
    c.id AS customer_id,
    c.name AS customer_name,
    c.email,
    o.order_id,
    o.order_date,
    o.total
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;

-- Use view
SELECT * FROM customer_orders WHERE customer_name = 'John Doe';

-- View with aggregation
CREATE VIEW customer_stats AS
SELECT 
    c.id AS customer_id,
    c.name,
    COUNT(o.order_id) AS order_count,
    SUM(o.total) AS total_revenue,
    AVG(o.total) AS avg_order_value
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id;

-- Update view
CREATE OR REPLACE VIEW customer_stats AS
SELECT 
    c.id AS customer_id,
    c.name,
    COUNT(o.order_id) AS order_count,
    SUM(o.total) AS total_revenue
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id;

-- Delete view
DROP VIEW customer_orders;

-- View with WHERE (filtered view)
CREATE VIEW high_value_customers AS
SELECT 
    c.id,
    c.name,
    c.email,
    SUM(o.total) AS total_revenue
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id
GROUP BY c.id
HAVING SUM(o.total) > 1000;
```

**Python Views Example:**

```python
import sqlite3

conn = sqlite3.connect('store.db')
cursor = conn.cursor()

# Create view
cursor.execute('''
    CREATE VIEW IF NOT EXISTS customer_orders AS
    SELECT 
        c.id AS customer_id,
        c.name AS customer_name,
        c.email,
        o.order_id,
        o.order_date,
        o.total
    FROM customers c
    INNER JOIN orders o ON c.id = o.customer_id
''')

# Use view
cursor.execute('''
    SELECT * FROM customer_orders 
    WHERE customer_name = 'John Doe'
''')
john_orders = cursor.fetchall()
for order in john_orders:
    print(f"Order #{order[3]}: ${order[5]} on {order[4]}")

# Create aggregated view
cursor.execute('''
    CREATE VIEW IF NOT EXISTS customer_stats AS
    SELECT 
        c.id AS customer_id,
        c.name,
        COUNT(o.order_id) AS order_count,
        SUM(o.total) AS total_revenue,
        AVG(o.total) AS avg_order_value
    FROM customers c
    LEFT JOIN orders o ON c.id = o.customer_id
    GROUP BY c.id
''')

# Query view
cursor.execute('''
    SELECT name, order_count, total_revenue 
    FROM customer_stats 
    ORDER BY total_revenue DESC 
    LIMIT 5
''')
top_customers = cursor.fetchall()
for name, count, revenue in top_customers:
    print(f"{name}: {count} orders, ${revenue:.2f}")

conn.commit()
conn.close()
```


***

## Practical Examples

### Example 1: E-Commerce Database

```python
import sqlite3
from datetime import datetime

class ECommerceDatabase:
    def __init__(self, db_name='ecommerce.db'):
        self.conn = sqlite3.connect(db_name)
        self.cursor = self.conn.cursor()
        self.create_tables()
    
    def create_tables(self):
        # Customers table
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS customers (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name VARCHAR(100) NOT NULL,
                email VARCHAR(100) UNIQUE NOT NULL,
                phone VARCHAR(20),
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        
        # Products table
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS products (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name VARCHAR(100) NOT NULL,
                description TEXT,
                price DECIMAL(10, 2) NOT NULL,
                quantity INTEGER DEFAULT 0,
                category VARCHAR(50),
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        
        # Orders table
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS orders (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                customer_id INTEGER NOT NULL,
                order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                status VARCHAR(20) DEFAULT 'pending',
                total DECIMAL(10, 2),
                FOREIGN KEY (customer_id) REFERENCES customers(id)
            )
        ''')
        
        # Order items table
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS order_items (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                order_id INTEGER NOT NULL,
                product_id INTEGER NOT NULL,
                quantity INTEGER NOT NULL,
                price DECIMAL(10, 2) NOT NULL,
                FOREIGN KEY (order_id) REFERENCES orders(id),
                FOREIGN KEY (product_id) REFERENCES products(id)
            )
        ''')
        
        self.conn.commit()
    
    def add_customer(self, name, email, phone=None):
        self.cursor.execute('''
            INSERT INTO customers (name, email, phone)
            VALUES (?, ?, ?)
        ''', (name, email, phone))
        self.conn.commit()
        return self.cursor.lastrowid
    
    def add_product(self, name, description, price, quantity, category):
        self.cursor.execute('''
            INSERT INTO products (name, description, price, quantity, category)
            VALUES (?, ?, ?, ?, ?)
        ''', (name, description, price, quantity, category))
        self.conn.commit()
        return self.cursor.lastrowid
    
    def create_order(self, customer_id, items):
        # Create order
        self.cursor.execute('''
            INSERT INTO orders (customer_id) VALUES (?)
        ''', (customer_id,))
        order_id = self.cursor.lastrowid
        
        total = 0
        for product_id, quantity in items:
            # Get product price
            self.cursor.execute('''
                SELECT price FROM products WHERE id = ?
            ''', (product_id,))
            price = self.cursor.fetchone()[0]
            
            # Add order item
            self.cursor.execute('''
                INSERT INTO order_items (order_id, product_id, quantity, price)
                VALUES (?, ?, ?, ?)
            ''', (order_id, product_id, quantity, price))
            
            total += price * quantity
        
        # Update order total
        self.cursor.execute('''
            UPDATE orders SET total = ? WHERE id = ?
        ''', (total, order_id))
        
        self.conn.commit()
        return order_id
    
    def get_customer_orders(self,```

