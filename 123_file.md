<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Databases — Part 5: NoSQL and Async Databases

## Table of Contents

- [NoSQL Fundamentals](#nosql-fundamentals)
- [Key-Value Databases](#key-value-databases)
- [Document Databases](#document-databases)
- [Graph Databases](#graph-databases)
- [Column-Family Databases](#column-family-databases)
- [MongoDB](#mongodb)
    - [Architecture](#architecture)
    - [CRUD Operations](#crud-operations)
    - [Aggregation Pipeline](#aggregation-pipeline)
- [Redis](#redis)
    - [Data Structures](#data-structures)
    - [Caching](#caching)
    - [Pub/Sub](#pubsub)
- [Async Databases](#async-databases)
    - [Why Async DB Access](#why-async-db-access)
- [Async SQLite](#async-sqlite)
- [Async PostgreSQL](#async-postgresql)
- [Connection Pools](#connection-pools)
- [Transactions](#transactions)
- [Performance Considerations](#performance-considerations)
- [Real-World Use Cases](#real-world-use-cases)
- [Exercises](#exercises)
- [Interview Questions](#interview-questions)
- [Summary](#summary)

***

## NoSQL Fundamentals

NoSQL (Not Only SQL) databases are designed for flexibility, scalability, and high performance in modern applications. Unlike relational databases, they don't enforce rigid table structures or require predefined schemas .

Key characteristics:

- **Schema-less**: Flexible data modeling without predefined schemas
- **Scalability**: Built for horizontal scaling across distributed systems
- **Performance**: Optimized for specific data access patterns
- **Data Models**: Various models including key-value, document, graph, and column-family

NoSQL databases excel in scenarios like real-time analytics, content management, IoT data, and applications requiring rapid iteration .

***

## Key-Value Databases

Key-value databases store data as simple pairs of unique keys and values. They're the simplest NoSQL type, offering exceptional speed for basic read/write operations.

**Popular implementations:**

- Redis
- DynamoDB
- Bachelor

**Best for:**

- Caching layers
- Session storage
- User preferences
- Simple lookups with known keys

**Python example:**

```python
import redis

# Connect to Redis
r = redis.Redis(host='localhost', port=6379, db=0)

# Set a key-value pair
r.set('user:123', '{"name": "Charanteja", "city": "Hyderabad"}')

# Get the value
value = r.get('user:123')
print(value.decode())  # Output: {"name": "Charanteja", "city": "Hyderabad"}

# Delete a key
r.delete('user:123')
```


***

## Document Databases

Document databases store data in semi-structured documents (typically JSON, BSON, or XML). Each document can have different fields, providing schema flexibility.

**Popular implementations:**

- MongoDB
- Couchbase
- Firebase Firestore
- Amazon DocumentDB

**Best for:**

- Content management systems
- User profiles with varying attributes
- Product catalogs
- Applications requiring frequent schema changes

**Key features:**

- Nested data structures
- Indexing on any field
- Query capabilities on document content
- Aggregation pipelines

***

## Graph Databases

Graph databases optimize for storing and querying relationships between data points. They use nodes (entities), edges (relationships), and properties (attributes).

**Popular implementations:**

- Neo4j
- Amazon Neptune
- ArangoDB
- JanusGraph

**Best for:**

- Social networks
- Recommendation engines
- Fraud detection
- Network topology
- Knowledge graphs

**Python example with Neo4j:**

```python
from neo4j import GraphDatabase

driver = GraphDatabase.driver("localhost", auth=("user", "password"))

def create_friendship(name1, name2):
    with driver.session() as session:
        session.write_transaction(
            lambda tx: tx.run(
                """
                MERGE (a:Person {name: $name1})
                MERGE (b:Person {name: $name2})
                CREATE (a)-[f:FRIENDS_WITH]->(b)
                RETURN f
            """,
                name1=name1, name2=name2
            )
        )

create_friendship("Charanteja", "Rahul")
```


***

## Column-Family Databases

Column-family databases (also called column-oriented or wide-column stores) organize data by columns rather than rows, enabling efficient aggregation and analytics.

**Popular implementations:**

- Apache Cassandra
- Apache HBase
- ScyllaDB
- Amazon DynamoDB (hybrid)

**Best for:**

- Time-series data
- Big data analytics
- High-write throughput applications
- Distributed systems requiring fault tolerance

**Key features:**

- Efficient column-wise aggregation
- Horizontal scaling
- High write performance
- Flexible column structure per row

***

## MongoDB

MongoDB is the most popular document database, storing data in BSON (Binary JSON) format with exceptional flexibility and performance.

### Architecture

MongoDB uses a sharded architecture for scalability:

- **Documents**: BSON format documents (similar to JSON)
- **Collections**: Groups of documents (like tables in SQL)
- **Databases**: Logical container for collections
- **Shards**: Horizontal partitions for scaling
- **Replica Sets**: Master-slave replication for fault tolerance
- **Mongod**: Database server process
- **Mongos**: Query router for sharded clusters

```python
from pymongo import MongoClient

# Connect to MongoDB
client = MongoClient("mongodb://localhost:27017/")
db = client["mydatabase"]
collection = db["users"]
```


### CRUD Operations

**Create:**

```python
# Insert one document
user = {"name": "Charanteja", "city": "Hyderabad", "age": 25}
result = collection.insert_one(user)
print(f"Inserted ID: {result.inserted_id}")

# Insert multiple documents
users = [
    {"name": "Rahul", "city": "Bangalore", "age": 30},
    {"name": "Priya", "city": "Hyderabad", "age": 28}
]
collection.insert_many(users)
```

**Read:**

```python
# Find one document
user = collection.find_one({"city": "Hyderabad"})
print(user)

# Find multiple documents
hyderabad_users = collection.find({"city": "Hyderabad"})
for user in hyderabad_users:
    print(user["name"])

# Query with filters
adults = collection.find({"age": {"$gte": 25}})
named_rahul = collection.find({"name": "Rahul", "age": {"$lt": 35}})
```

**Update:**

```python
# Update one document
collection.update_one(
    {"name": "Charanteja"},
    {"$set": {"age": 26}}
)

# Update multiple documents
collection.update_many(
    {"city": "Hyderabad"},
    {"$set": {"status": "active"}}
)

# Increment a field
collection.update_one(
    {"name": "Charanteja"},
    {"$inc": {"login_count": 1}}
)
```

**Delete:**

```python
# Delete one document
collection.delete_one({"name": "Priya"})

# Delete multiple documents
collection.delete_many({"city": "Bangalore"})

# Delete all documents in collection
collection.delete_many({})
```


### Aggregation Pipeline

MongoDB's aggregation pipeline processes documents through multiple stages for complex data analysis.

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["sales"]
orders = db["orders"]

# Basic aggregation: total sales by city
pipeline = [
    {
        "$group": {
            "_id": "$city",
            "total_sales": {"$sum": "$amount"},
            "order_count": {"$sum": 1},
            "avg_amount": {"$avg": "$amount"}
        }
    },
    {"$sort": {"total_sales": -1}},
    {"$limit": 10}
]

results = orders.aggregate(pipeline)
for result in results:
    print(f"{result['_id']}: ₹{result['total_sales']}, {result['order_count']} orders")

# Complex pipeline with filtering and projection
pipeline = [
    {"$match": {"status": "completed"}},
    {"$group": {
        "_id": "$product_category",
        "total": {"$sum": "$amount"},
        "count": {"$sum": 1}
    }},
    {"$avg": {"$divide": ["$total", "$count"]}},
    {"$project": {
        "category": "_id",
        "total_sales": "$total",
        "avg_sale": {"$divide": ["$total", "$count"]}
    }},
    {"$sort": {"total_sales": -1}}
]

category_stats = orders.aggregate(pipeline)
```

**Common aggregation stages:**

- `$match`: Filter documents
- `$group`: Group by field
- `$project`: Select/transform fields
- `$sort`: Sort results
- `$limit`: Limit output
- `$sum`, `$avg`, `$min`, `$max`: Accumulators

***

## Redis

Redis is an open-source, in-memory key-value store renowned for speed and versatility.

### Data Structures

Redis supports multiple data structures beyond simple key-value:

```python
import redis

r = redis.Redis(host='localhost', port=6379, db=0)

# Strings
r.set('counter', '0')
r.incr('counter')  # 1
r.incrby('counter', 5)  # 6

# Lists (stacks/queues)
r.lpush('tasks', 'task1', 'task2', 'task3')
task = r.lpop('tasks')  # 'task3' (LIFO)
r.rpop('tasks')  # 'task1' (FIFO)

# Sets (unique elements)
r.sadd('users', 'charanteja', 'rahul', 'priya')
r.sadd('users', 'charanteja')  # Duplicate ignored
users = r.smembers('users')

# Hashes (field-value pairs)
r.hset('user:123', mapping={
    'name': 'Charanteja',
    'city': 'Hyderabad',
    'age': 25
})
name = r.hget('user:123', 'name')
all_fields = r.hgetall('user:123')

# Sorted Sets (ranked members)
r.zadd('scores', {'charanteja': 95, 'rahul': 87, 'priya': 92})
top_player = r.zrevrange('scores', 0, 0)  # ['charanteja']

# Strings with expiration
r.set('session:abc', 'user_data', ex=3600)  # Expires in 1 hour
```


### Caching

Redis is ideal for caching due to its in-memory speed and expiration features:

```python
import redis
import json
from functools import wraps

r = redis.Redis()

def cache_result(key_prefix, ttl=300):
    """Cache decorator for function results"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            # Create cache key
            key = f"{key_prefix}:{args}:{kwargs}"
            
            # Try to get from cache
            cached = r.get(key)
            if cached:
                return json.loads(cached)
            
            # Execute function and cache result
            result = func(*args, **kwargs)
            r.setex(key, ttl, json.dumps(result))
            return result
        return wrapper
    return decorator

@cache_result('user_profile', ttl=600)
def get_user_profile(user_id):
    # Simulate database query
    return {"id": user_id, "name": "Charanteja", "city": "Hyderabad"}

# Usage
profile = get_user_profile(123)  # Cached after first call
```

**Cache patterns:**

- **Cache-aside**: Check cache first, load from DB if missing
- **Write-through**: Update cache and DB simultaneously
- **Write-behind**: Update cache first, write to DB asynchronously


### Pub/Sub

Redis Pub/Sub enables real-time messaging between clients:

```python
import redis
import threading

r = redis.Redis()

# Subscriber
def subscriber():
    pubsub = r.pubsub()
    pubsub.subscribe('chat-channel')
    
    for message in pubsub.listen():
        if message['type'] == 'message':
            print(f"Received: {message['data'].decode()}")

# Start subscriber in background thread
thread = threading.Thread(target=subscriber)
thread.start()

# Publisher
def publisher():
    r.publish('chat-channel', 'Hello from Charanteja!')
    r.publish('chat-channel', 'Welcome to Redis Pub/Sub')

publisher()
```

**Pub/Sub use cases:**

- Real-time chat applications
- Live notifications
- Event streaming
- Microservices communication

***

## Async Databases

### Why Async DB Access

Async database access is crucial for high-performance Python applications:


| Benefit | Description |
| :-- | :-- |
| **Non-blocking** | DB calls don't block the entire thread |
| **Concurrency** | Handle thousands of simultaneous connections |
| **Performance** | Better throughput for I/O-bound operations |
| **Resource efficiency** | Lower memory usage vs. thread-per-connection |

Traditional synchronous DB access blocks the thread during I/O operations. Async access uses `await` to pause execution while waiting, allowing the event loop to handle other tasks .

```python
# Synchronous (blocks)
result = db.query("SELECT * FROM users")  # Thread blocked here
process(result)

# Async (non-blocking)
result = await db.query("SELECT * FROM users")  # Event loop runs other tasks
process(result)
```


***

## Async SQLite

SQLite with async support via `aiosqlite`:

```python
import aiosqlite
import asyncio

async def main():
    # Connect to database
    db = await aiosqlite.connect("database.sqlite")
    
    # Create table
    await db.execute(
        "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, city TEXT)"
    )
    
    # Insert data
    await db.execute(
        "INSERT INTO users (name, city) VALUES (?, ?)",
        ("Charanteja", "Hyderabad")
    )
    
    # Query data
    async with db.execute("SELECT * FROM users") as cursor:
        rows = await cursor.fetchall()
        for row in rows:
            print(row)
    
    # Commit and close
    await db.commit()
    await db.close()

asyncio.run(main())
```

**Features:**

- Lightweight, file-based database
- No server required
- Perfect for embedded apps, testing, small projects
- Async support via `aiosqlite` package

***

## Async PostgreSQL

Async PostgreSQL using `asyncpg`:

```python
import asyncpg
import asyncio

async def main():
    # Create connection pool
    pool = await asyncpg.create_pool(
        host='localhost',
        port=5432,
        database='mydb',
        user='postgres',
        password='password'
    )
    
    async with pool.acquire() as conn:
        # Create table
        await conn.execute(
            '''CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                name VARCHAR(100),
                city VARCHAR(100),
                age INTEGER
            )'''
        )
        
        # Insert data
        await conn.execute(
            "INSERT INTO users (name, city, age) VALUES ($1, $2, $3)",
            "Charanteja", "Hyderabad", 25
        )
        
        # Query data
        rows = await conn.fetch(
            "SELECT * FROM users WHERE city = $1", "Hyderabad"
        )
        
        for row in rows:
            print(f"ID: {row['id']}, Name: {row['name']}, Age: {row['age']}")
        
        # Update data
        await conn.execute(
            "UPDATE users SET age = $1 WHERE name = $2",
            26, "Charanteja"
        )
    
    # Close pool
    await pool.close()

asyncio.run(main())
```

**Alternative: SQLAlchemy async**

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from sqlalchemy import select

engine = create_async_engine(
    "postgresql+asyncpg://postgres:password@localhost/mydb",
    echo=True
)

async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_users():
    async with async_session() as session:
        result = await session.execute(select(User))
        return result.all()
```


***

## Connection Pools

Connection pools manage multiple database connections efficiently:

```python
import asyncpg
import asyncio

async def with_pool():
    # Create pool with configuration
    pool = await asyncpg.create_pool(
        host='localhost',
        database='mydb',
        user='postgres',
        password='password',
        min_size=5,    # Minimum connections
        max_size=20,   # Maximum connections
        timeout=30,    # Connection timeout
        command_timeout=60
    )
    
    # Acquire connection from pool
    async with pool.acquire() as conn:
        rows = await conn.fetch("SELECT * FROM users")
        return rows
    
    # Pool automatically releases connection

async def concurrent_queries(pool):
    """Execute multiple queries concurrently"""
    queries = [
        pool.fetch("SELECT * FROM users"),
        pool.fetch("SELECT * FROM products"),
        pool.fetch("SELECT * FROM orders")
    ]
    
    results = await asyncio.gather(*queries)
    return results

asyncio.run(with_pool())
```

**Pool benefits:**

- Reuse connections instead of creating new ones
- Limit maximum concurrent connections
- Handle connection failures gracefully
- Reduce connection overhead

***

## Transactions

Async transactions ensure data consistency:

```python
import asyncpg
import asyncio

async def transfer_money(pool, from_user, to_user, amount):
    async with pool.acquire() as conn:
        # Start transaction
        async with conn.transaction():
            # Deduct from source
            await conn.execute(
                "UPDATE accounts SET balance = balance - $1 WHERE user_id = $2",
                amount, from_user
            )
            
            # Add to destination
            await conn.execute(
                "UPDATE accounts SET balance = balance + $1 WHERE user_id = $2",
                amount, to_user
            )
            
            # Record transaction
            await conn.execute(
                "INSERT INTO transactions (from_user, to_user, amount) VALUES ($1, $2, $3)",
                from_user, to_user, amount
            )
    
    # Transaction commits automatically if no exception
    # Rolls back if exception occurs

async def rollback_example(pool):
    async with pool.acquire() as conn:
        async with conn.transaction():
            try:
                await conn.execute(
                    "INSERT INTO users (name) VALUES ($1)", "Charanteja"
                )
                
                # Simulate error
                raise ValueError("Something went wrong")
                
            except Exception:
                # Transaction automatically rolls back
                print("Transaction rolled back")

asyncio.run(transfer_money(None, 1, 2, 1000))
```

**Transaction properties (ACID):**

- **Atomicity**: All operations succeed or all fail
- **Consistency**: Database remains valid
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed data persists

***

## Performance Considerations

### NoSQL Performance Tips

| Database | Optimization |
| :-- | :-- |
| **MongoDB** | Index frequently queried fields, use projection to limit returned fields |
| **Redis** | Use appropriate data structures, set expiration, batch operations |
| **Cassandra** | Design for query patterns, use partition keys effectively |
| **Neo4j** | Index node properties, limit traversal depth |

### Async Performance Tips

```python
import asyncio
import asyncpg

async def batch_insert(pool, users):
    """Batch insert for better performance"""
    async with pool.acquire() as conn:
        async with conn.transaction():
            await conn.execute(
                "INSERT INTO users (name, city) VALUES ($1, $2)",
                *[val for user in users for val in user]
            )

async def concurrent_reads(pool, user_ids):
    """Concurrent reads instead of sequential"""
    queries = [
        pool.fetch("SELECT * FROM users WHERE id = $1", id)
        for id in user_ids
    ]
    return await asyncio.gather(*queries)

async def use_connection_pooling():
    """Leverage connection pooling"""
    pool = await asyncpg.create_pool(
        host='localhost',
        database='mydb',
        min_size=10,
        max_size=50
    )
    
    # Multiple concurrent operations
    tasks = [
        pool.fetch("SELECT * FROM users"),
        pool.fetch("SELECT * FROM products"),
        pool.fetch("SELECT * FROM orders")
    ]
    results = await asyncio.gather(*tasks)
```

**Key optimizations:**

- Use connection pooling
- Batch operations instead of individual calls
- Concurrent queries with `asyncio.gather()`
- Index critical fields
- Limit returned data with projection
- Use appropriate data structures

***

## Real-World Use Cases

### 1. E-Commerce Platform

**MongoDB for product catalog:**

```python
# Flexible product schema with varying attributes
products = db.products
products.insert_one({
    "name": "Smartphone",
    "category": "electronics",
    "price": 15000,
    "attributes": {
        "brand": "Samsung",
        "storage": "128GB",
        "ram": "6GB"
    },
    "reviews": [
        {"user": "Charanteja", "rating": 5, "comment": "Excellent!"}
    ]
})
```

**Redis for caching:**

```python
# Cache product details
r.setex(f"product:123", 300, json.dumps(product_data))
```


### 2. Social Network

**Neo4j for relationships:**

```python
# Friend recommendations
recommendations = session.run(
    """
    MATCH (p:Person {name: 'Charanteja'})-[:FRIENDS_WITH]->(friend)
    MATCH (friend)-[:FRIENDS_WITH]->(potential_friend)
    WHERE NOT (p)-[:FRIENDS_WITH]->(potential_friend)
    RETURN potential_friend.name, count(*) as friend_count
    ORDER BY friend_count DESC
    LIMIT 10
    """
)
```


### 3. Real-Time Analytics

**Cassandra for time-series data:**

```python
# Store sensor data with high write throughput
session.execute(
    """INSERT INTO sensor_data (device_id, timestamp, temperature, humidity)
       VALUES (%s, %s, %s, %s)""",
    (device_id, timestamp, temperature, humidity)
)
```


### 4. Chat Application

**Redis Pub/Sub for real-time messaging:**

```python
# Send message to chat room
r.publish(f'chat:{room_id}', json.dumps({
    "user": "Charanteja",
    "message": "Hello!",
    "timestamp": datetime.now().isoformat()
}))
```


### 5. API with Async PostgreSQL

```python
from fastapi import FastAPI
import asyncpg

app = FastAPI()
pool = None

@app.on_event("startup")
async def startup():
    pool = await asyncpg.create_pool(
        host='localhost', database='api_db', user='postgres'
    )

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    async with pool.acquire() as conn:
        row = await conn.fetchrow(
            "SELECT * FROM users WHERE id = $1", user_id
        )
        return row
```


***

## Exercises

### Exercise 1: MongoDB User Management

Create a Python class that manages users in MongoDB with:

- Add user with validation
- Find users by city
- Update user age
- Delete users inactive for 30 days

```python
from pymongo import MongoClient
from datetime import datetime

class UserManager:
    def __init__(self):
        self.client = MongoClient("mongodb://localhost:27017/")
        self.users = self.client["app"]["users"]
    
    def add_user(self, name, city, age):
        # Implement validation and insertion
        pass
    
    def find_by_city(self, city):
        # Implement query
        pass
    
    def update_age(self, user_id, new_age):
        # Implement update
        pass
    
    def delete_inactive(self):
        # Implement deletion of inactive users
        pass
```


### Exercise 2: Redis Caching Layer

Implement a caching decorator that:

- Caches function results with TTL
- Supports cache key generation from arguments
- Handles cache eviction

```python
import redis
import functools
import json

class Cache:
    def __init__(self, ttl=300):
        self.r = redis.Redis()
        self.ttl = ttl
    
    def cached(self, key_prefix):
        # Implement caching decorator
        pass
```


### Exercise 3: Async PostgreSQL API

Create an async API endpoint that:

- Uses connection pooling
- Implements transactions for data integrity
- Handles concurrent requests

```python
import asyncpg
import asyncio

class AsyncDB:
    def __init__(self):
        self.pool = None
    
    async def connect(self):
        # Create connection pool
        pass
    
    async def transfer(self, from_id, to_id, amount):
        # Implement transaction with rollback
        pass
```


### Exercise 4: Graph Database Recommendations

Build a recommendation system using Neo4j that:

- Finds users with similar interests
- Recommends products based on friend purchases
- Calculates relationship strength


### Exercise 5: Performance Optimization

Optimize a slow MongoDB aggregation:

- Add appropriate indexes
- Use projection to limit fields
- Implement pagination
- Compare query performance before/after

***

## Interview Questions

### Basic Questions

1. **What is NoSQL and when would you use it over SQL?**
    - NoSQL is for flexible schemas, horizontal scaling, and high performance
    - Use when: rapid iteration, large-scale data, varying data structures, real-time needs
2. **Explain the differences between key-value, document, graph, and column-family databases**
    - Key-value: Simple lookups, caching
    - Document: Flexible schemas, content management
    - Graph: Relationships, recommendations
    - Column-family: Analytics, time-series, high writes
3. **What is MongoDB's aggregation pipeline?**
    - Multi-stage processing for complex queries
    - Stages: `$match`, `$group`, `$project`, `$sort`

### Intermediate Questions

4. **How does Redis caching work and what are common cache patterns?**
    - Cache-aside, write-through, write-behind
    - TTL for expiration, appropriate data structures
5. **Explain MongoDB indexing and when to use it**
    - Index frequently queried fields
    - Single field, compound, multikey, text indexes
    - Trade-off: faster reads vs. slower writes + storage
6. **What are async database advantages and how do they work?**
    - Non-blocking I/O, higher concurrency
    - Event loop uses `await` instead of blocking threads

### Advanced Questions

7. **Design a real-time chat system using Redis Pub/Sub**
    - Channels per room, message persistence, delivery guarantees
8. **How would you implement transaction rollback in async PostgreSQL?**
    - Use `conn.transaction()` context manager
    - Automatic rollback on exception
9. **Optimize MongoDB aggregation for 10M documents**
    - Indexes, projection, pagination, sparse indexes
10. **Compare connection pooling strategies for async vs synchronous databases**
    - Async: single thread, many concurrent connections
    - Sync: thread-per-connection, limited pool size

### Scenario Questions

11. **You need to build a social network recommendation engine. Which database and why?**
    - Neo4j (graph) for relationship traversal
12. **Design an IoT data storage system handling 1M events/second**
    - Cassandra (column-family) for write throughput
13. **Create a caching layer for an API with 10K RPM**
    - Redis with cache-aside pattern, TTL, appropriate data structures

***

## Summary

This guide covered essential NoSQL and async database concepts for Python developers:

**NoSQL databases** provide flexibility and scalability for modern applications:

- **Key-value** (Redis): Fast lookups, caching, session storage
- **Document** (MongoDB): Flexible schemas, content management, product catalogs
- **Graph** (Neo4j): Relationships, recommendations, fraud detection
- **Column-family** (Cassandra): Time-series, analytics, high write throughput

**MongoDB** excels with BSON documents, powerful aggregation pipelines, and horizontal scaling through sharding.

**Redis** offers in-memory speed with multiple data structures, perfect for caching, pub/sub messaging, and real-time features.

**Async databases** (asyncpg, aiosqlite) enable non-blocking I/O, handling thousands of concurrent connections with better resource efficiency than synchronous approaches.

**Key best practices:**

- Use connection pooling for efficiency
- Implement transactions for data consistency
- Index frequently queried fields
- Batch operations for performance
- Choose database based on access patterns

Master these tools to build scalable, high-performance Python applications for real-world scenarios like e-commerce, social networks, IoT, and real-time analytics .

