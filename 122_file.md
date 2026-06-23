<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# \# ROLE

You are a Database Architect and SQL Performance Specialist.

# TASK

Create a COMPLETE Markdown guide on Python Databases (Part 3: Advanced SQL and Database Design).

# OUTPUT RULES

Generate ONLY Markdown.

Start with:

# Python Databases — Part 3: Advanced SQL and Database Design

Include TOC.

Cover intermediate to advanced topics.

# TOPICS

## Database Design

- ER Models
- Entity Relationships
- Normalization
- Denormalization


## Constraints

- Primary Keys
- Foreign Keys
- Unique Constraints
- Check Constraints


## Indexes

- Why Indexes Matter
- B-Tree Indexes
- Composite Indexes
- Covering Indexes


## Query Optimization

## Execution Plans

## Transactions

- ACID Properties


## Isolation Levels

## Locking

## Deadlocks

## Triggers

## Stored Procedures

## Window Functions

## Common Table Expressions (CTEs)

## Recursive Queries

## Database Design Patterns

## Practical Case Studies

## Exercises

## Interview Questions

End with summary.

```markdown
# Python Databases — Part 3: Advanced SQL and Database Design

## Table of Contents

1. [Database Design](#database-design)
   - [ER Models](#er-models)
   - [Entity Relationships](#entity-relationships)
   - [Normalization](#normalization)
   - [Denormalization](#denormalization)
2. [Constraints](#constraints)
   - [Primary Keys](#primary-keys)
   - [Foreign Keys](#foreign-keys)
   - [Unique Constraints](#unique-constraints)
   - [Check Constraints](#check-constraints)
3. [Indexes](#indexes)
   - [Why Indexes Matter](#why-indexes-matter)
   - [B-Tree Indexes](#b-tree-indexes)
   - [Composite Indexes](#composite-indexes)
   - [Covering Indexes](#covering-indexes)
4. [Query Optimization](#query-optimization)
5. [Execution Plans](#execution-plans)
6. [Transactions](#transactions)
   - [ACID Properties](#acid-properties)
7. [Isolation Levels](#isolation-levels)
8. [Locking](#locking)
9. [Deadlocks](#deadlocks)
10. [Triggers](#triggers)
11. [Stored Procedures](#stored-procedures)
12. [Window Functions](#window-functions)
13. [Common Table Expressions (CTEs)](#common-table-expressions-ctes)
14. [Recursive Queries](#recursive-queries)
15. [Database Design Patterns](#database-design-patterns)
16. [Practical Case Studies](#practical-case-studies)
17. [Exercises](#exercises)
18. [Interview Questions](#interview-questions)
19. [Summary](#summary)

---

## Database Design

### ER Models

The **Entity-Relationship (ER) Model** is a top-down approach to database design that models data as entities, attributes, and relationships [web:12]. It focuses on logical representation while ignoring low-level implementation details.

**Key components:**
- **Entities**: Real-world objects (e.g., `Customer`, `Product`)
- **Attributes**: Properties of entities (e.g., `name`, `price`)
- **Relationships**: Associations between entities (e.g., `Customer` *purchases* `Product`)

ER modeling follows a "step-wise refinement" process with client input to produce a conceptual model that later becomes the relational schema [web:12].

### Entity Relationships

Every entity in an ER diagram maps to a table with a primary key (usually `SERIAL` or `BIGSERIAL`) and attributes as columns [web:15].

| Relationship Type | Implementation Strategy |
|-----------------|------------------------|
| **One-to-Many** | Add a foreign key column to the "many" side table referencing the PK of the "one" side [web:15] |
| **Many-to-Many** | Create a new table with two foreign keys (one to each entity) and a composite primary key [web:15] |
| **One-to-One** | Add a foreign key with a `UNIQUE` constraint to one table (typically the optional/dependent side) [web:15] |

### Normalization

**Normalization** is the process of structuring a relational database to reduce redundancy and improve data integrity [web:4].

| Normal Form | Objective |
|------------|-----------|
| **1NF** | Eliminate duplicate columns; create separate tables for groups of related data; assign unique keys [web:4] |
| **2NF** | Remove subsets of data that apply to multiple rows; place them in separate tables [web:4] |
| **3NF** | Remove columns that are not dependent upon the primary key [web:4] |

Normalization steps:
1. Identify data elements
2. Subdivide into smallest useful components
3. Identify tables and assign columns
4. Identify primary and foreign keys
5. Review for normalization
6. Identify indexes [web:1]

### Denormalization

**Denormalization** intentionally adds redundancy back into a database to improve read performance by reducing joins [web:36][web:39].

**When to use denormalization:**
1. **Read-Heavy Workloads**: Reporting, analytics where queries dominate [web:33]
2. **Performance Optimization**: Reduce joins for complex queries [web:33]
3. **Frequent Reporting Queries**: Most queries require joining multiple tables [web:36]
4. **Pre-aggregated Data**: Summarized data for dashboards [web:36]

**Trade-offs:**
- ✅ Faster reads, fewer joins
- ❌ Increased redundancy, potential data integrity issues [web:36][web:39]

---

## Constraints

### Primary Keys

A **PRIMARY KEY** uniquely identifies each record in a table. It must be unique and non-NULL.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50)
);
```

- Only **one** PRIMARY KEY per table
- Automatically creates an index
- Cannot contain NULL values [web:32][web:38]


### Foreign Keys

A **FOREIGN KEY** establishes a relationship between two tables, referencing the primary key of another table.

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

**Benefits:**

- Prevents orphaned records
- Ensures referential integrity [web:1]
- Can define `ON DELETE CASCADE` for automatic cleanup


### Unique Constraints

The **UNIQUE** constraint ensures all values in a column (or group) are distinct. Unlike PRIMARY KEY:

- Multiple UNIQUE constraints per table allowed
- Can contain NULL values (NULL is not considered equal to another NULL) [web:35][web:38]

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE,
    phone_number VARCHAR(15) UNIQUE
);

-- Composite unique constraint
CREATE TABLE user_accounts (
    user_id INT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100),
    UNIQUE (username, email)
);
```


### Check Constraints

The **CHECK** constraint validates data against a condition before insertion/update [web:31][web:34].

```sql
CREATE TABLE Persons (
    ID int PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    City varchar(255),
    CONSTRAINT chk_PersonAge CHECK (Age >= 18 AND City = 'Sandnes')
);

-- Table-level CHECK with multiple conditions
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    list_price DECIMAL,
    discount DECIMAL,
    CHECK (list_price >= discount AND discount >= 0 AND list_price >= 0)
);

-- Add CHECK constraint via ALTER TABLE
ALTER TABLE books
ADD CONSTRAINT chk_price_range
CHECK (price >= 5 AND price <= 100);
```

**Common use cases:**

- Age validation (`Age >= 18`)
- Price ranges (`price >= 5 AND price <= 100`)
- Status validation (`status IN ('active', 'pending', 'cancelled')`) [web:31][web:37][web:40]

---

## indexes

### Why Indexes Matter

An **index** provides a way for the database to locate information quickly without scanning the entire table [web:1].

**Create indexes when:**

- Column is a foreign key
- Column is used frequently in search conditions or JOINs
- Column contains many distinct values
- Column is updated infrequently [web:1]


### B-Tree Indexes

**B-Tree (Balanced Tree)** indexes are the default for most relational databases (PostgreSQL, MySQL, Oracle, SQL Server) [web:14].

**How they work:**

- Data organized in a balanced tree structure
- Handle both point queries (exact matches) and range scans efficiently [web:17][web:20]
- Leaf nodes contain either data pointers (secondary indexes) or actual data (clustered indexes) [web:20]

```sql
-- Creating a B-Tree index (default in most databases)
CREATE INDEX idx_employee_name ON employees(first_name);
```


### Composite Indexes

**Composite indexes** (multi-column indexes) index multiple columns together [web:14].

**Essential for:**

- Queries filtering/sorting on multiple fields
- Following the "equality, sort, range" rule for column order [web:17]

```sql
-- Composite index on multiple columns
CREATE INDEX idx_employee_dept_status 
ON employees(department_id, status);
```

**Leftmost prefix rule:** The index can be used for queries that filter on the first column, first two columns, etc., but not just the second column alone [web:20].

### Covering Indexes

A **covering index** contains all columns a query needs, eliminating the "table lookup" step entirely [web:17].

```sql
-- Postgres: INCLUDE keyword for covering index
CREATE INDEX idx_employee_covering 
ON employees(department_id) 
INCLUDE (first_name, last_name, salary);
```

**Benefits:**

- Database never accesses actual table data [web:17]
- Significantly faster for read-heavy queries
- Reduces I/O operations

---

## Query Optimization

Query optimization involves improving SQL query performance through:

**Key strategies:**

1. **Use appropriate indexes** - Match indexes to query patterns
2. **Avoid SELECT *** - Only retrieve needed columns
3. **Minimize JOINs** - Use WHERE clauses when possible
4. **Use EXISTS instead of IN** - For subqueries with large datasets
5. **Avoid functions in WHERE clauses** - They prevent index usage
6. **Batch operations** - Multiple small transactions vs. one optimized transaction [web:3]

**Common anti-patterns:**

- Full table scans due to missing indexes
- N+1 query problem (repeated queries)
- Unnecessary DISTINCT usage
- Correlated subqueries instead of JOINs [web:17]

---

## Execution Plans

An **execution plan** shows *what actually happened* when your query ran, while an **EXPLAIN plan** shows *what might happen* [web:25].

```sql
-- Estimated execution plan (doesn't execute query)
EXPLAIN SELECT * FROM orders WHERE customer_id = 12345;

-- Actual execution plan (executes the query)
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 12345;
```

**What EXPLAIN shows:**

- How tables are scanned
- JOIN methods used
- Estimated number of rows
- Query cost [web:22]

**Reading execution plans:**

- Look for "Seq Scan" (full table scan) → indicates missing index
- Look for "Index Scan" or "Index Only Scan" → index being used
- High cost operations need optimization [web:22][web:28]

---

## Transactions

A **transaction** is a single logical unit of work in a database that follows ACID properties [web:9].

```sql
BEGIN TRANSACTION;

-- Deduct from sender's account
UPDATE Account SET Balance = Balance - 200 WHERE AccountID = 1;

-- Add to receiver's account
UPDATE Account SET Balance = Balance + 200 WHERE AccountID = 2;

COMMIT;
```

**Transaction lifecycle:**

- **BEGIN** - Starts the transaction
- **COMMIT** - Saves all changes permanently
- **ROLLBACK** - Discards all changes, restores previous state [web:3]


### ACID Properties

**ACID** defines four critical guarantees for reliable database transactions [web:3][web:9]:


| Property | Description | Example |
| :-- | :-- | :-- |
| **Atomicity** | All or nothing - if any operation fails, entire transaction fails | Payment failure → inventory not reduced, no order created [web:3] |
| **Consistency** | Transaction moves database from one valid state to another | CHECK constraints, foreign keys prevent invalid data [web:3] |
| **Isolation** | Concurrent transactions don't interfere with each other | Each transaction executes as if only one is running [web:3][web:9] |
| **Durability** | Committed changes are permanent even after system crash | Write-ahead logging ensures recovery [web:3] |

**Atomicity example:**

```sql
BEGIN TRANSACTION;

UPDATE Products SET StockQuantity = StockQuantity - 1 WHERE ProductID = 101;
INSERT INTO Orders (CustomerID, ProductID, Amount) VALUES (500, 101, 49.99);
INSERT INTO Payments (OrderID, Amount, Status) VALUES (LAST_INSERT_ID(), 49.99, 'completed');

IF @@ERROR <> 0
  ROLLBACK TRANSACTION;
ELSE
  COMMIT TRANSACTION;
```

If payment fails, atomicity ensures inventory isn't reduced and no order is created [web:3].

---

## Isolation Levels

SQL defines four isolation levels, each balancing consistency against performance [web:3]:


| Isolation Level | Dirty Reads | Non-Repeatable Reads | Phantom Reads | Performance |
| :-- | :-- | :-- | :-- | :-- |
| **READ UNCOMMITTED** | Possible | Possible | Possible | Fastest |
| **READ COMMITTED** | Prevented | Possible | Possible | Fast |
| **REPEATABLE READ** | Prevented | Prevented | Possible | Moderate |
| **SERIALIZABLE** | Prevented | Prevented | Prevented | Slowest |

```sql
-- For financial transactions requiring complete isolation
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

BEGIN TRANSACTION;
SELECT Balance FROM Accounts WHERE AccountID = 100;
UPDATE Accounts SET Balance = Balance - 500 WHERE AccountID = 100 AND Balance >= 500;
COMMIT;
```

**Recommendation:** Use `READ COMMITTED` (default) for most applications. Use higher isolation levels only when necessary, as they increase locking and reduce concurrency [web:3].

---

## Locking

**Locking** prevents concurrent transactions from interfering with each other.

**Types of locks:**

- **Shared locks (S)** - For reading; multiple transactions can hold shared locks
- **Exclusive locks (X)** - For writing; only one transaction can hold an exclusive lock

**Lock granularity:**

- Table-level locks
- Row-level locks (more concurrent)
- Page-level locks

**Best practices:**

- Keep transactions short → long transactions hold locks longer, reducing concurrency [web:3]
- Don't include user interaction inside transactions [web:3]
- Choose appropriate isolation level [web:3]

---

## Deadlocks

A **deadlock** occurs when two or more processes wait for each other to finish due to locking, leading to infinite waiting where neither can progress [web:9].

**Example scenario:**

```
Transaction A: Locks Row 1 → Wants Row 2
Transaction B: Locks Row 2 → Wants Row 1
Result: Both wait indefinitely (deadlock)
```

**Prevention strategies:**

1. **Keep transactions short** - Reduce lock duration [web:3]
2. **Access objects in consistent order** - Prevent circular wait conditions
3. **Use appropriate isolation levels** - Lower levels reduce locking
4. **Implement retry logic** - Handle deadlocks gracefully [web:3]

**Detection:** Database automatically detects deadlocks and rolls back one transaction to resolve the issue.

---

## Triggers

A **trigger** is a special type of stored procedure that automatically invokes when a specific event occurs in the database [web:16][web:19].

**Use cases:**

- Enforce business rules
- Maintain data integrity
- Automatically audit changes
- Cascade updates/deletes

```sql
-- Create trigger (PostgreSQL syntax)
CREATE TRIGGER trigger_update_inventory
 AFTER INSERT ON orders
 FOR EACH ROW
 EXECUTE FUNCTION update_inventory();

-- Trigger function
CREATE FUNCTION update_inventory() RETURNS TRIGGER AS $$
BEGIN
    UPDATE products 
    SET stock_quantity = stock_quantity - NEW.quantity
    WHERE product_id = NEW.product_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

**Trigger events:** `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`
**Timing:** `BEFORE`, `AFTER`, `INSTEAD OF` [web:16]

---

## Stored Procedures

**Stored procedures** are precompiled SQL code that can be executed on demand, streamlining repetitive tasks and complex operations [web:19].

**Benefits:**

- Encapsulate complex business logic into reusable code [web:13]
- Execute with a single command
- Improve performance (precompiled)
- Reduce network traffic

```sql
-- Create stored procedure (MySQL syntax)
CREATE PROCEDURE TransferMoney(
    IN sender_id INT,
    IN receiver_id INT,
    IN amount DECIMAL(10,2)
)
BEGIN
    DECLARE sender_balance DECIMAL(10,2);
    
    START TRANSACTION;
    
    -- Get sender's balance
    SELECT Balance INTO sender_balance 
    FROM Accounts WHERE AccountID = sender_id;
    
    -- Check sufficient balance
    IF sender_balance >= amount THEN
        UPDATE Accounts SET Balance = Balance - amount 
        WHERE AccountID = sender_id;
        
        UPDATE Accounts SET Balance = Balance + amount 
        WHERE AccountID = receiver_id;
        
        COMMIT;
    ELSE
        ROLLBACK;
        SIGNAL SQLSTATE '45000' 
        SET MESSAGE_TEXT = 'Insufficient balance';
    END IF;
END;

-- Execute procedure
CALL TransferMoney(1, 2, 200.00);
```

**Error handling with try-catch:**

```sql
BEGIN TRY
  BEGIN TRANSACTION;
  UPDATE Inventory SET Quantity = Quantity - @OrderQty WHERE ProductID = @ProductID;
  INSERT INTO Orders (CustomerID, TotalAmount) VALUES (@CustomerID, @Amount);
  COMMIT TRANSACTION;
END TRY
BEGIN CATCH
  IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
  INSERT INTO ErrorLog (ErrorMessage, ErrorTime) VALUES (ERROR_MESSAGE(), GETDATE());
  THROW;
END CATCH;
```

[web:3]

---

## Window Functions

**Window functions** perform calculations across a set of rows related to the current row *without collapsing them into one value* like `GROUP BY` does [web:2][web:5].

**Uses OVER() clause:**

```sql
-- Ranking customers by spending
SELECT 
    customer_id, 
    SUM(amount) AS total_spent, 
    RANK() OVER (ORDER BY SUM(amount) DESC) AS rank
FROM orders
GROUP BY customer_id;

-- Running total
SELECT 
    order_date, 
    SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

**Common window functions:**


| Function | Purpose |
| :-- | :-- |
| `ROW_NUMBER()` | Assign unique row number |
| `RANK()` / `DENSE_RANK()` | Calculate ranking |
| `LAG()` / `LEAD()` | Access previous/next row |
| `SUM() OVER()` | Running totals |
| `AVG() OVER()` | Moving averages |

**Embedded in CTEs for clarity:**

```sql
WITH sales_summary AS (
    SELECT customer_id, SUM(amount) AS total_sales 
    FROM orders 
    GROUP BY customer_id
)
SELECT 
    customer_id, 
    total_sales, 
    RANK() OVER (ORDER BY total_sales DESC) AS rank
FROM sales_summary;
```

[web:5]

---

## Common Table Expressions (CTEs)

A **CTE** (Common Table Expression) creates a temporary, reusable table within your query, making SQL easier to read, debug, and manage [web:5][web:8].

**Syntax:**

```sql
WITH top_customers AS (
    SELECT customer_id, SUM(amount) AS total_spent 
    FROM orders 
    GROUP BY customer_id 
    HAVING SUM(amount) > 1000
)
SELECT c.customer_id, c.total_spent, cu.city
FROM top_customers c
JOIN customers cu ON c.customer_id = cu.id;
```

**Why use CTEs:**

- ✅ **Readability** - Easier to follow and maintain [web:5]
- ✅ **Reusability** - Reference same dataset multiple times [web:5]
- ✅ **Debugging** - Isolate sections for testing [web:5]
- ✅ **Performance** - Some databases optimize CTEs well [web:5]

**When to use:**

- Queries getting too long or nested
- Need intermediate results to simplify logic
- Analyzing rankings, percentiles, or trends [web:5]

---

## Recursive Queries

A **Recursive CTE** repeatedly calls itself to solve hierarchical/tree-like problems [web:21][web:27].

**Use cases:**

- ✅ Generating sequences (numbers, dates)
- ✅ Employee-manager hierarchies
- ✅ Folder structures
- ✅ Dependency chains [web:27]

**Syntax (SQL Server):**

```sql
WITH cteReports (EmpID, FirstName, LastName, MgrID, EmpLevel)
AS (
    -- Anchor Member: base query
    SELECT EmployeeID, FirstName, LastName, ManagerID, 1
    FROM Employees
    WHERE ManagerID IS NULL
    
    UNION ALL
    
    -- Recursive Member: references CTE itself
    SELECT e.EmployeeID, e.FirstName, e.LastName, e.ManagerID, r.EmpLevel + 1
    FROM Employees e
    INNER JOIN cteReports r ON e.ManagerID = r.EmpID
)
SELECT 
    FirstName + ' ' + LastName AS FullName,
    EmpLevel,
    (SELECT FirstName + ' ' + LastName FROM Employees WHERE EmployeeID = cteReports.MgrID) AS Manager
FROM cteReports
ORDER BY EmpLevel, MgrID;
```

[web:24]

**PostgreSQL syntax:**

```sql
WITH RECURSIVE employee_tree AS (
    SELECT employee_id, name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    
    UNION ALL
    
    SELECT e.employee_id, e.name, e.manager_id, et.level + 1
    FROM employees e
    INNER JOIN employee_tree et ON e.manager_id = et.employee_id
)
SELECT * FROM employee_tree;
```

**Components:**

- **Anchor Member**: Base query starting recursion [web:21]
- **Recursive Member**: References CTE itself [web:21]
- **UNION ALL**: Combines results until no more rows [web:30]

---

## Database Design Patterns

**Common patterns for Python applications:**


| Pattern | Description | Use Case |
| :-- | :-- | :-- |
| **Single Table Inheritance** | Store all user types in one table with type discriminator column | Simple user types with few differences [web:26] |
| **Class Table Inheritance** | Base table + separate tables for each type referencing base | Complex hierarchies with distinct attributes [web:26] |
| **Concrete Table Inheritance** | Completely separate tables for each type | Types with no shared attributes [web:26] |
| **CQRS** | Separate command (write) and query (read) operations | High-performance read/write systems [web:26] |
| **Repository Pattern** | Abstract repository interfaces + Unit of Work | Clean architecture, testability [web:26] |

**Advanced patterns:**

- **Table Inheritance** - Model complex object hierarchies [web:23]
- **Association Patterns** - Go beyond simple foreign keys [web:23]
- **Star Schema** - Optimized for analytics/reporting [web:29]
- **Event Sourcing** - Store events instead of state changes [web:29]

---

## Practical Case Studies

### Case Study 1: E-commerce Order System

**Problem:**Transfer inventory, create order, and process payment atomically.

```sql
BEGIN TRANSACTION;

-- Reduce inventory
UPDATE Products SET StockQuantity = StockQuantity - 1 WHERE ProductID = 101;

-- Create order record
INSERT INTO Orders (CustomerID, ProductID, Amount) VALUES (500, 101, 49.99);

-- Process payment
INSERT INTO Payments (OrderID, Amount, Status) VALUES (LAST_INSERT_ID(), 49.99, 'completed');

-- Check for errors
IF @@ERROR <> 0
  ROLLBACK TRANSACTION;
ELSE
  COMMIT TRANSACTION;
```

**ACID guarantees applied:**

- **Atomicity**: All three operations succeed or fail together [web:3]
- **Consistency**: CHECK constraints prevent invalid payment amounts [web:3]
- **Isolation**: SERIALIZABLE prevents double-ordering [web:3]
- **Durability**: Transaction log ensures permanent commit [web:3]


### Case Study 2: Employee Hierarchy Query

**Problem:** Retrieve entire organization chart with manager names.

```sql
WITH RECURSIVE employee_hierarchy AS (
    -- Anchor: top-level managers
    SELECT employee_id, name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: subordinates
    SELECT e.employee_id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT eh.name, eh.level, m.name AS manager_name
FROM employee_hierarchy eh
LEFT JOIN employees m ON eh.manager_id = m.employee_id
ORDER BY eh.level, eh.name;
```

[web:24][web:27]

### Case Study 3: Sales Analytics with Window Functions

**Problem:** Calculate running totals and rank customers.

```sql
WITH sales_summary AS (
    SELECT customer_id, SUM(amount) AS total_sales 
    FROM orders 
    GROUP BY customer_id
)
SELECT 
    customer_id,
    total_sales,
    RANK() OVER (ORDER BY total_sales DESC) AS customer_rank,
    SUM(total_sales) OVER (ORDER BY total_sales DESC) AS running_total
FROM sales_summary;
```

[web:5]

---

## Exercises

### Exercise 1: Normalize This Database

**Given:** A single `orders` table with columns: `order_id, customer_name, customer_email, product_name, product_price, quantity, order_date`

**Task:**

1. Identify normalization violations
2. Create normalized tables (1NF → 3NF)
3. Add appropriate constraints

### Exercise 2: Index Strategy

**Given:** Query pattern:

```sql
SELECT first_name, last_name, salary 
FROM employees 
WHERE department_id = 5 AND status = 'active' 
ORDER BY salary DESC;
```

**Task:** Design the optimal index strategy (composite? covering?).

### Exercise 3: Transaction with Error Handling

**Task:** Write a stored procedure for booking conference seats that:

- Checks seat availability
- Reserves seats atomically
- Handles insufficient seats with rollback
- Includes try-catch error handling


### Exercise 4: Recursive Query

**Given:** `projects` table with `project_id, name, parent_project_id`

**Task:** Write a recursive CTE to retrieve all subprojects for a given project.

### Exercise 5: Window Functions

**Task:** For an `sales` table (`sale_id, customer_id, amount, sale_date`):

1. Calculate running total per customer
2. Rank sales within each customer's history
3. Show previous sale amount using `LAG()`

---

## Interview Questions

### Q1: Explain ACID properties with real examples

**Expected answer:** Define Atomicity (all-or-nothing), Consistency (valid states), Isolation (no interference), Durability (permanent commits). Provide examples like bank transfers or e-commerce orders [web:3][web:9].

### Q2: When would you use denormalization vs normalization?

**Expected answer:**

- **Normalization**: Write-heavy, data integrity critical, reduce redundancy [web:4]
- **Denormalization**: Read-heavy, reporting/analytics, reduce joins [web:33][web:36]


### Q3: Difference between PRIMARY KEY and UNIQUE constraint?

**Expected answer:**


| Aspect | PRIMARY KEY | UNIQUE |
| :-- | :-- | :-- |
| Count per table | 1 only | Multiple allowed |
| NULL values | Not allowed | Allowed |
| Index created | Yes (clustered) | Yes (non-clustered) |
| Purpose | Main identifier | Additional uniqueness |

[web:32][web:38]

### Q4: How do B-Tree indexes work and when to use composite indexes?

**Expected answer:** B-Tree uses balanced tree structure for efficient point queries and range scans [web:14]. Composite indexes for multi-column filtering/sorting; follow "equality, sort, range" ordering rule [web:17].

### Q5: What is a deadlock and how do you prevent it?

**Expected answer:** Deadlock = circular wait due to locking [web:9]. Prevention: keep transactions short, consistent object access order, appropriate isolation levels, retry logic [web:3].

### Q6: Explain window functions vs GROUP BY

**Expected answer:** Window functions calculate across related rows *without collapsing* results; GROUP BY aggregates into single values. Use `OVER()` clause for window functions [web:2][web:5].

### Q7: When to use CTEs and what are recursive CTEs?

**Expected answer:** CTEs for readability, reusability, debugging [web:5]. Recursive CTEs for hierarchies (employee-manager), sequences, tree structures using anchor + recursive members with UNION ALL [web:21][web:27].

### Q8: Isolation levels and when to use SERIALIZABLE?

**Expected answer:** Four levels: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE [web:3]. SERIALIZABLE for financial transactions preventing race conditions/double-booking [web:3].

### Q9: What are covering indexes and when to use them?

**Expected answer:** Covering indexes contain all query columns, eliminating table lookup [web:17]. Use for read-heavy queries with known column sets; trade write performance for read speed [web:17].

### Q10: Write a trigger for audit logging

**Expected answer:** Create trigger on `INSERT/UPDATE/DELETE` that logs changes to audit table with timestamp, user, old/new values [web:16][web:19].

---

## Summary

This guide covers **advanced SQL and database design** essential for professional Python developers:

**Database Design:** ER models, entity relationships, normalization (1NF→3NF), and denormalization trade-offs [web:4][web:12].

**Constraints:** Primary keys, foreign keys, unique constraints, and check constraints enforce data integrity [web:31][web:32][web:38].

**Indexes:** B-Tree (default), composite (multi-column), and covering indexes (all columns in index) optimize query performance [web:14][web:17][web:20].

**Query Optimization:** Use EXPLAIN/execution plans to identify full table scans and optimize JOIN strategies [web:22][web:25].

**Transactions:** ACID properties (Atomicity, Consistency, Isolation, Durability) guarantee reliable dataoperations [web:3][web:9].

**Isolation Levels:** Four levels balancing consistency vs performance; SERIALIZABLE for financial transactions [web:3].

**Concurrency:** Locking prevents interference; deadlocks require short transactions and retry logic [web:3][web:9].

**Advanced SQL:** Triggers (auto-invoked), stored procedures (precompiled), window functions (OVER clause), CTEs (temporary tables), and recursive queries (hierarchies) enable complex operations [web:2][web:5][web:16][web:19][web:27].

**Design Patterns:** Single/class/concrete table inheritance, CQRS, repository patterns suit different Python application needs [web:26].

Master these concepts to build **reliable, scalable, and performant** database applications in Python.

```
<span style="display:none">[^1_1][^1_10][^1_11][^1_12][^1_13][^1_14][^1_15][^1_16][^1_17][^1_18][^1_19][^1_2][^1_20][^1_21][^1_22][^1_23][^1_24][^1_25][^1_26][^1_27][^1_28][^1_29][^1_3][^1_30][^1_31][^1_32][^1_33][^1_34][^1_35][^1_36][^1_37][^1_38][^1_39][^1_4][^1_40][^1_5][^1_6][^1_7][^1_8][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://www.scribd.com/document/803099974/Chapter-3-Part1
[^1_2]: https://pyspark.in/learn/sql-analytics/
[^1_3]: https://reintech.io/blog/sql-transactions-acid-properties-tutorial
[^1_4]: https://en.ittrip.xyz/python/python-sqlite-design
[^1_5]: https://medium.com/@ferdiedogawaexp/advanced-sql-ctes-and-window-functions-5f3d27f8cf18
[^1_6]: https://medium.com/@saikumaresh/sql-transactions-a-comprehensive-guide-to-concurrency-acid-properties-and-isolation-levels-ae4fac392637
[^1_7]: https://www.linkedin.com/posts/free-code-camp_if-you-want-to-broaden-your-skills-as-a-developer-activity-7382868091921367040-KC5U
[^1_8]: https://codezup.com/advanced-sql-querying-window-functions-ctes/
[^1_9]: https://www.todaysoftmag.com/article/3544/road-to-deadlocks-article
[^1_10]: https://fr.scribd.com/document/994479085/Batch2-29-SQL-Advanced-Design
[^1_11]: https://dev.to/kaushikcoderpy/database-indexing-b-trees-and-query-optimization-2026-248h
[^1_12]: https://www2.seas.gwu.edu/~bhagiweb/cs2541/lectures/ER.pdf
[^1_13]: https://python.plainenglish.io/part-6-advanced-sql-triggers-views-and-stored-procedures-for-seamless-automation-3cd59ae28f77?gi=cc794b5b44d8
[^1_14]: https://sesamedisk.com/database-indexing-b-tree-hash-composite-strategies/
[^1_15]: https://algomaster.io/learn/sql-interview/entity-relationship-modeling
[^1_16]: https://www.youtube.com/watch?v=odw0z0q3WKA
[^1_17]: https://theaugmenteddev.com/blog/database-indexing-query-optimization
[^1_18]: https://www.cs.uct.ac.za/mit_notes/database/htmls/chp06.html
[^1_19]: https://medium.com/@tdiascontato/mastering-sql-procedures-and-triggers-a-guide-with-examples-081f9e6e735f
[^1_20]: https://viblo.asia/p/b-tree-indexes-database-indexing-complete-guide-oW4oeeokLml
[^1_21]: https://www.datacamp.com/tutorial/cte-sql
[^1_22]: https://dev-pages.info/sql-query-explain-plan-and-optimization/
[^1_23]: https://medium.com/@artemkhrenov/database-design-patterns-the-complete-developers-guide-to-modern-data-architecture-8b4f06e646ce
[^1_24]: https://www.geeksforgeeks.org/sql/cte-in-sql/
[^1_25]: https://medium.com/@nasir.sotudeh/query-optimization-explain-vs-execution-plan-7867ade84e6a
[^1_26]: https://rudresh.in/blog/database-design-patterns-python-applications/
[^1_27]: https://medium.com/@rajesh_data_ai/recursive-cte-in-sql-with-real-world-examples-be60931d83e9
[^1_28]: https://www.sqlpractice.in/blog/sql-execution-plans-understanding-and-optimizing-query-performance
[^1_29]: https://www.red-gate.com/blog/database-design-patterns/
[^1_30]: https://www.youtube.com/watch?v=Rp22963HaxQ
[^1_31]: https://www.tutorialspoint.com/sqlite/sqlite_check.htm
[^1_32]: https://medium.com/@master7bond007/sql-primary-key-foreign-key-and-unique-constraints-a1224bcba74d
[^1_33]: https://staskoltsov.medium.com/database-normalization-vs-denormalization-a-guide-for-senior-python-developers-d2a8abd4ae6f
[^1_34]: https://www.sqlitetutorial.net/sqlite-check-constraint/
[^1_35]: https://www.w3schools.com/sql/sql_unique.asp
[^1_36]: https://dev.to/luca1iu/database-design-principles-normalization-and-denormalization-1njf
[^1_37]: https://www.w3schools.com/sql/sql_check.asp
[^1_38]: https://www.cybrosys.com/blog/understanding-primary-key-and-unique-constraints-in-sql
[^1_39]: https://www.youtube.com/watch?v=NPGEDDr5MUo
[^1_40]: https://www.sql-easy.com/learn/how-to-use-the-sql-check-constraint/```

