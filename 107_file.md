<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Asyncio Concurrency Patterns

A comprehensive guide to building efficient, scalable concurrent applications in Python using `asyncio`.

***

## Running Multiple Coroutines

To run multiple coroutines concurrently, you need to schedule them as tasks on the event loop. The three primary functions are `asyncio.gather()`, `asyncio.wait()`, and `asyncio.as_completed()`.

```python
import asyncio

async def task(name, delay):
    await asyncio.sleep(delay)
    return f"{name} completed"

async def main():
    # Create tasks explicitly
    tasks = [
        asyncio.create_task(task("A", 1)),
        asyncio.create_task(task("B", 2)),
        asyncio.create_task(task("C", 0.5))
    ]
    
    # Run all tasks and collect results
    results = await asyncio.gather(*tasks)
    print(results)

asyncio.run(main())
```


***

## gather()

`asyncio.gather()` runs multiple coroutines concurrently and returns their results as a list.

### Key Features

| Aspect | Description |
| :-- | :-- |
| **Return type** | List of results in the same order as input coroutines |
| **Ordering** | Results maintain input order, not completion order |
| **Exception handling** | By default, raises first exception encountered and cancels remaining tasks |

### `return_exceptions` Parameter

```python
async def good():
    return "success"

async def bad():
    raise ValueError("error")

async def main():
    # Default: raises exception
    try:
        await asyncio.gather(good(), bad())
    except ValueError as e:
        print(f"Exception raised: {e}")
    
    # With return_exceptions=True
    results = await asyncio.gather(good(), bad(), return_exceptions=True)
    print(results)  # ['success', ValueError('error')]
```

When `return_exceptions=True`, exceptions are returned as part of the results list instead of being raised, allowing you to handle them individually .

***

## wait()

`asyncio.wait()` suspends until at least one or all of the given coroutines complete, returning two sets: `done` and `pending`.

### Completion Modes

```python
async def task(name, delay):
    await asyncio.sleep(delay)
    return f"{name} done"

async def main():
    tasks = [
        asyncio.create_task(task("A", 1)),
        asyncio.create_task(task("B", 2)),
        asyncio.create_task(task("C", 0.5))
    ]
    
    # FIRST_COMPLETED: wait until at least one completes
    done, pending = await asyncio.wait(
        tasks, 
        timeout=None,
        return_when=asyncio.FIRST_COMPLETED
    )
    print(f"First completed: {len(done)} task(s)")
    
    # ALL_COMPLETED: wait until all complete
    done, pending = await asyncio.wait(
        tasks,
        return_when=asyncio.ALL_COMPLETED
    )
    print(f"All completed: {len(done)} task(s)")
```

| Mode | Behavior | Use Case |
| :-- | :-- | :-- |
| `FIRST_COMPLETED` | Returns when any task completes | Timeout handling, early success |
| `FIRST_EXCEPTION` | Returns when any task raises exception | Error-focused workflows |
| `ALL_COMPLETED` | Returns when all tasks complete | Batch processing |


***

## as_completed()

`asyncio.as_completed()` returns an iterator that yields coroutines as they complete, enabling processing in completion order.

```python
async def task(name, delay):
    await asyncio.sleep(delay)
    return f"{name} completed at {delay}s"

async def main():
    tasks = [
        asyncio.create_task(task("A", 1)),
        asyncio.create_task(task("B", 2)),
        asyncio.create_task(task("C", 0.5))
    ]
    
    # Process in completion order
    for completed in asyncio.as_completed(tasks):
        result = await completed
        print(result)  # C, then A, then B

asyncio.run(main())
```

**Key difference from `gather()`**: `as_completed()` processes results as they arrive (completion order), while `gather()` waits for all and returns in input order .

**With timeout**:

```python
async def main():
    tasks = [asyncio.create_task(task("A", 2))]
    
    for completed in asyncio.as_completed(tasks, timeout=1):
        try:
            result = await completed
            print(result)
        except asyncio.TimeoutError:
            print("Timeout exceeded")
```


***

## Task Groups

### `asyncio.TaskGroup` (Python 3.11+)

Task groups provide structured concurrency with automatic task management and exception handling.

```python
async def fetch_data(url):
    await asyncio.sleep(1)
    return f"data from {url}"

async def main():
    async with asyncio.TaskGroup() as tg:
        tg.create_task(fetch_data("api1.example.com"))
        tg.create_task(fetch_data("api2.example.com"))
        tg.create_task(fetch_data("api3.example.com"))
    
    # All tasks completed, results accessible via tg.tasks
    for task in tg.tasks:
        print(task.result())

asyncio.run(main())
```

**Benefits**:

- Automatic cancellation of pending tasks on exception
- Context management ensures all tasks complete before exiting
- Clean exception aggregation


### Structured Concurrency

Structured concurrency organizes concurrent code into nested scopes where:

- All tasks in a scope complete before the scope exits
- Exceptions propagate cleanly up the hierarchy
- Cancellation propagates downward

```python
async def worker(name):
    try:
        await asyncio.sleep(1)
        return f"{name} done"
    except asyncio.CancelledError:
        print(f"{name} cancelled")
        raise

async def main():
    async with asyncio.TaskGroup() as group:
        group.create_task(worker("W1"))
        group.create_task(worker("W2"))
        
        # If one fails, all are cancelled
        if False:  # Simulate error
            raise ValueError("Error in group")

asyncio.run(main())
```


***

## Parallel Task Execution

Execute multiple independent operations simultaneously for maximum throughput.

```python
import asyncio
import time

async def fetch(url):
    await asyncio.sleep(1)  # Simulate network
    return f"Response from {url}"

async def parallel_fetch(urls):
    start = time.time()
    tasks = [asyncio.create_task(fetch(url)) for url in urls]
    results = await asyncio.gather(*tasks)
    elapsed = time.time() - start
    return results, elapsed

# Sequential would take 5 seconds, parallel takes ~1 second
urls = ["api1.com", "api2.com", "api3.com", "api4.com", "api5.com"]
results, elapsed = await parallel_fetch(urls)
print(f"Completed in {elapsed:.2f}s")
```


***

## Fan-Out Patterns

Fan-out creates many tasks from a single source to process items concurrently.

```python
async def process_item(item):
    await asyncio.sleep(0.1)
    return f"Processed {item}"

async def fan_out(items, max_workers=10):
    """Process items with limited concurrency"""
    tasks = []
    for item in items:
        tasks.append(asyncio.create_task(process_item(item)))
    
    return await asyncio.gather(*tasks)

# Or with rate limiting using semaphore
async def fan_out_limited(items, max_workers=3):
    semaphore = asyncio.Semaphore(max_workers)
    
    async def limited_process(item):
        async with semaphore:
            return await process_item(item)
    
    tasks = [limited_process(item) for item in items]
    return await asyncio.gather(*tasks)
```

**Use cases**: Batch processing, parallel API calls, concurrent file operations.

***

## Fan-In Patterns

Fan-in collects results from multiple concurrent tasks into a single output.

```python
async def fetch_user(user_id):
    await asyncio.sleep(0.5)
    return {"id": user_id, "name": f"User {user_id}"}

async def fan_in(user_ids):
    """Collect multiple user fetches into a single list"""
    tasks = [asyncio.create_task(fetch_user(id)) for id in user_ids]
    users = await asyncio.gather(*tasks)
    
    # Aggregate results
    return {
        "count": len(users),
        "users": users,
        "total_ids": sum(u["id"] for u in users)
    }

result = await fan_in([1, 2, 3, 4, 5])
print(f"Retrieved {result['count']} users")
```

**Common patterns**:

- Aggregating results into a single list/dict
- Computing statistics (sum, average, min/max)
- Merging streams of data

***

## Pipelines

Pipelines chain async operations where output of one becomes input of the next.

```python
async def fetch(url):
    await asyncio.sleep(0.3)
    return f"raw data from {url}"

async def parse(data):
    await asyncio.sleep(0.2)
    return f"parsed: {data}"

async def transform(data):
    await asyncio.sleep(0.2)
    return f"transformed: {data}"

async def save(data):
    await asyncio.sleep(0.1)
    return f"saved: {data}"

async def pipeline(url):
    """Sequential pipeline"""
    raw = await fetch(url)
    parsed = await parse(raw)
    transformed = await transform(parsed)
    result = await save(transformed)
    return result

# Parallel pipeline stages
async def parallel_pipeline(urls):
    """Process multiple items through pipeline concurrently"""
    tasks = [pipeline(url) for url in urls]
    return await asyncio.gather(*tasks)
```

**Async generator pipeline**:

```python
async def producer():
    for i in range(5):
        await asyncio.sleep(0.1)
        yield i

async def processor(item):
    await asyncio.sleep(0.1)
    return item * 2

async def pipeline_generator():
    async for item in producer():
        result = await processor(item)
        yield result

async def main():
    async for result in pipeline_generator():
        print(result)
```


***

## Producer Consumer

Classic pattern where producers generate items and consumers process them.

```python
async def producer(queue, n_items):
    for i in range(n_items):
        await asyncio.sleep(0.1)
        item = f"item-{i}"
        await queue.put(item)
        print(f"Produced: {item}")
    await queue.put(None)  # Signal completion

async def consumer(queue, consumer_id):
    while True:
        item = await queue.get()
        if item is None:
            queue.task_done()
            break
        await asyncio.sleep(0.2)
        print(f"Consumer {consumer_id} processed: {item}")
        queue.task_done()

async def producer_consumer():
    queue = asyncio.Queue()
    
    producer_task = asyncio.create_task(producer(queue, 10))
    consumer_tasks = [
        asyncio.create_task(consumer(queue, i))
        for i in range(3)
    ]
    
    await producer_task
    await asyncio.gather(*consumer_tasks)

asyncio.run(producer_consumer())
```


***

## Worker Pools

Fixed pool of workers processing items from a queue.

```python
async def worker(pool_id, queue):
    while True:
        item = await queue.get()
        if item is None:
            queue.task_done()
            break
        
        await asyncio.sleep(0.1)
        print(f"Worker {pool_id} processed: {item}")
        queue.task_done()

async def worker_pool(items, num_workers=3):
    queue = asyncio.Queue()
    
    # Start workers
    workers = [
        asyncio.create_task(worker(i, queue))
        for i in range(num_workers)
    ]
    
    # Enqueue items
    for item in items:
        await queue.put(item)
    
    # Signal completion
    await queue.put(None)
    
    # Wait for all workers
    await asyncio.gather(*workers)

await worker_pool(["A", "B", "C", "D", "E"], num_workers=2)
```

**With semaphore for concurrency limiting**:

```python
async def process_with_limit(items, max_concurrent=3):
    semaphore = asyncio.Semaphore(max_concurrent)
    
    async def limited_process(item):
        async with semaphore:
            await asyncio.sleep(0.1)
            return f"processed: {item}"
    
    tasks = [limited_process(item) for item in items]
    return await asyncio.gather(*tasks)
```


***

## Queues

### `asyncio.Queue`

FIFO queue for producer-consumer patterns.

```python
queue = asyncio.Queue(maxsize=10)

await queue.put(item)      # Add item
item = await queue.get()   # Remove and return item
queue.task_done()          # Mark task as done (for join())

queue.qsize()              # Current size
queue.empty()              # Is empty?
queue.full()               # Is full?
```


### `PriorityQueue`

Items processed by priority (lower number = higher priority).

```python
queue = asyncio.PriorityQueue()

await queue.put((1, "low priority"))
await queue.put((3, "high priority"))
await queue.put((2, "medium priority"))

item = await queue.get()  # Returns (1, "low priority") first
```


### `LifoQueue`

Last-In-First-Out (stack) queue.

```python
queue = asyncio.LifoQueue()

await queue.put("A")
await queue.put("B")
await queue.put("C")

print(await queue.get())  # "C" (last added)
print(await queue.get())  # "B"
print(await queue.get())  # "A"
```

| Queue Type | Order | Use Case |
| :-- | :-- | :-- |
| `Queue` | FIFO | Standard producer-consumer |
| `PriorityQueue` | By priority | Task scheduling |
| `LifoQueue` | LIFO | Stack-based processing |


***

## Batch Processing

Process items in batches for efficiency.

```python
async def process_batch(batch):
    """Process a batch of items"""
    tasks = [asyncio.create_task(process_item(item)) for item in batch]
    return await asyncio.gather(*tasks)

async def batch_processor(items, batch_size=5):
    """Process items in batches"""
    all_results = []
    
    for i in range(0, len(items), batch_size):
        batch = items[i:i + batch_size]
        results = await process_batch(batch)
        all_results.extend(results)
        print(f"Processed batch {i//batch_size + 1}")
    
    return all_results

items = list(range(20))
results = await batch_processor(items, batch_size=5)
```

**With concurrency limit**:

```python
async def batch_limited(items, batch_size=5, max_concurrent=3):
    semaphore = asyncio.Semaphore(max_concurrent)
    
    async def limited_batch(batch):
        async with semaphore:
            return await process_batch(batch)
    
    batches = [items[i:i + batch_size] for i in range(0, len(items), batch_size)]
    tasks = [limited_batch(batch) for batch in batches]
    return await asyncio.gather(*tasks)
```


***

## Rate Limiting

Control how frequently operations execute.

### Token Bucket

```python
class TokenBucket:
    def __init__(self, rate):
        self.rate = rate  # tokens per second
        self.tokens = 1
        self.last_update = asyncio.get_event_loop().time()
    
    async def acquire(self):
        now = asyncio.get_event_loop().time()
        elapsed = now - self.last_update
        self.tokens = min(1, self.tokens + elapsed * self.rate)
        self.last_update = now
        
        if self.tokens < 1:
            wait_time = (1 - self.tokens) / self.rate
            await asyncio.sleep(wait_time)
            self.tokens = 0
        else:
            self.tokens -= 1

async def rate_limited_requests(urls, rate=5):
    bucket = TokenBucket(rate)
    
    async def limited_fetch(url):
        await bucket.acquire()
        return await fetch(url)
    
    tasks = [limited_fetch(url) for url in urls]
    return await asyncio.gather(*tasks)
```


### Semaphore-based

```python
async def rate_limited_with_semaphore(urls, max_requests_per_second=10):
    semaphore = asyncio.Semaphore(max_requests_per_second)
    last_time = asyncio.get_event_loop().time()
    
    async def limited_fetch(url):
        async with semaphore:
            now = asyncio.get_event_loop().time()
            elapsed = now - last_time
            if elapsed < 1:
                await asyncio.sleep(1 - elapsed)
            last_time = asyncio.get_event_loop().time()
            return await fetch(url)
    
    tasks = [limited_fetch(url) for url in urls]
    return await asyncio.gather(*tasks)
```


***

## Real World Examples

### Example 1: Parallel API Calls

```python
async def fetch_user(user_id):
    async with aiohttp.ClientSession() as session:
        async with session.get(f"https://api.example.com/users/{user_id}") as resp:
            return await resp.json()

async def fetch_all_users(user_ids):
    tasks = [asyncio.create_task(fetch_user(id)) for id in user_ids]
    return await asyncio.gather(*tasks, return_exceptions=True)

# Usage
users = await fetch_all_users([1, 2, 3, 4, 5])
```


### Example 2: Web Scraper with Rate Limiting

```python
async def scrape_page(url, semaphore):
    async with semaphore:
        async with aiohttp.ClientSession() as session:
            async with session.get(url) as resp:
                html = await resp.text()
                return extract_data(html)

async def scrape_site(base_url, pages=100):
    semaphore = asyncio.Semaphore(10)  # Max 10 concurrent requests
    urls = [f"{base_url}/page/{i}" for i in range(pages)]
    
    tasks = [asyncio.create_task(scrape_page(url, semaphore)) for url in urls]
    return await asyncio.gather(*tasks)
```


### Example 3: Database Connection Pool

```python
class DatabasePool:
    def __init__(self, max_connections=5):
        self.semaphore = asyncio.Semaphore(max_connections)
        self.connections = []
    
    async def query(self, sql):
        async with self.semaphore:
            # Use connection from pool
            await asyncio.sleep(0.01)  # Simulate query
            return {"result": "data"}

async def concurrent_queries(pool, queries):
    tasks = [pool.query(q) for q in queries]
    return await asyncio.gather(*tasks)
```


***

## Best Practices

### 1. Always Use `asyncio.create_task()` Explicitly

```python
# ❌ Bad: implicit task creation
await asyncio.gather(coroutine1(), coroutine2())

# ✅ Good: explicit task creation
tasks = [asyncio.create_task(coroutine1()), asyncio.create_task(coroutine2())]
await asyncio.gather(*tasks)
```


### 2. Handle Exceptions Properly

```python
# ✅ Use return_exceptions for graceful handling
results = await asyncio.gather(*tasks, return_exceptions=True)
for result in results:
    if isinstance(result, Exception):
        print(f"Error: {result}")
    else:
        print(f"Success: {result}")
```


### 3. Cancel Tasks Appropriately

```python
task = asyncio.create_task(long_operation())
try:
    result = await asyncio.wait_for(task, timeout=5)
except asyncio.TimeoutError:
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        pass
```


### 4. Avoid Blocking the Event Loop

```python
# ❌ Bad: blocking call
time.sleep(1)

# ✅ Good: async sleep
await asyncio.sleep(1)

# ❌ Bad: blocking I/O
with open("file.txt") as f:
    data = f.read()

# ✅ Good: async I/O
data = await aiofiles.open("file.txt").read()
```


### 5. Use Task Groups for Structured Concurrency (Python 3.11+)

```python
async with asyncio.TaskGroup() as tg:
    tg.create_task(task1())
    tg.create_task(task2())
    # Automatic cancellation and exception handling
```


### 6. Set Timeout on Operations

```python
result = await asyncio.wait_for(coroutine(), timeout=10)
```


### 7. Limit Concurrency with Semaphores

```python
semaphore = asyncio.Semaphore(5)
async with semaphore:
    await heavy_operation()
```


***

## Interview Questions

### Basic Level

1. **What is the difference between `asyncio.gather()` and `asyncio.wait()`?**
    - `gather()` returns results as a list in input order; `wait()` returns sets of done/pending tasks
    - `gather()` is simpler for most use cases; `wait()` offers more control (timeout, completion modes)
2. **How do you handle exceptions in `asyncio.gather()`?**
    - Use `return_exceptions=True` to return exceptions in results instead of raising
    - Or wrap in try-except to handle the first exception
3. **What is the purpose of `asyncio.Semaphore`?**
    - Limits the number of concurrent operations
    - Prevents resource exhaustion (e.g., too many DB connections)

### Intermediate Level

4. **Explain fan-out and fan-in patterns with examples.**
    - Fan-out: one source creates many tasks (e.g., processing a list of items)
    - Fan-in: many tasks collect results into one output (e.g., aggregating API responses)
5. **How does `asyncio.as_completed()` differ from `asyncio.gather()`?**
    - `as_completed()` yields tasks as they complete (completion order)
    - `gather()` waits for all and returns in input order
6. **What is structured concurrency and why is it important?**
    - Organizes concurrent code into nested scopes with automatic lifecycle management
    - Ensures cleanup, clean exception propagation, and prevents orphaned tasks

### Advanced Level

7. **How would you implement a rate limiter for async HTTP requests?**
    - Token bucket algorithm or semaphore with timing
    - Example: `TokenBucket` class limiting requests per second
8. **Explain how `asyncio.Queue` works in producer-consumer patterns.**
    - FIFO queue with `put()` and `get()`
    - `task_done()` marks completion, `join()` waits for all tasks
9. **What are the trade-offs between `TaskGroup` and manual task management?**
    - `TaskGroup`: automatic cancellation, exception aggregation, cleaner code
    - Manual: more control, works in older Python versions
10. **How do you handle cancellation in async tasks?**
    - Catch `asyncio.CancelledError`
    - Clean up resources in exception handler
    - Use `try/finally` for guaranteed cleanup

***

## Exercises

### Exercise 1: Basic Gather

**Task**: Create three async functions that sleep for 1, 2, and 3 seconds respectively. Use `asyncio.gather()` to run them and print results in completion order.

```python
# Your code here
```


### Exercise 2: Rate-Limited API Calls

**Task**: Implement a function that makes 50 API calls with a rate limit of 10 calls per second using a semaphore.

```python
async def rate_limited_api_calls(num_calls=50, rate_limit=10):
    # Implement here
```


### Exercise 3: Producer-Consumer with Queue

**Task**: Create a producer that generates 20 numbers and 3 consumers that process them. Print which consumer processed each number.

```python
# Implement producer_consumer() function
```


### Exercise 4: Pipeline with Error Handling

**Task**: Build a 3-stage pipeline (fetch → parse → save) where the parse stage might fail. Handle errors gracefully and continue processing remaining items.

```python
async def resilient_pipeline(items):
    # Implement with error handling
```


### Exercise 5: Worker Pool with Priority

**Task**: Implement a worker pool using `PriorityQueue` where tasks have priorities (1=highest). Ensure high-priority tasks are processed first.

```python
async def priority_worker_pool(tasks):
    # tasks = [(priority, data), ...]
```


### Exercise 6: Batch Processing with Concurrency Limit

**Task**: Process 100 items in batches of 10, with a maximum of 5 concurrent batches.

```python
async def batch_with_limit(items, batch_size=10, max_batches=5):
    # Implement
```


### Exercise 7: Fan-Out/Fan-In Combination

**Task**: Create a function that fan-outs to fetch 20 user profiles, then fan-in to aggregate them into a single dictionary with statistics.

```python
async def fetch_and_aggregate_users(user_ids):
    # Fetch users (fan-out)
    # Aggregate with stats (fan-in)
```


### Exercise 8: Timeout Handling

**Task**: Implement a function that runs multiple tasks but cancels all if any takes longer than 2 seconds.

```python
async def timeout_all(tasks, timeout=2):
    # Implement with timeout and cancellation
```


### Exercise 9: Custom Token Bucket

**Task**: Implement the `TokenBucket` class from scratch and use it to limit 30 requests to 5 per second.

```python
class TokenBucket:
    def __init__(self, rate):
        # Implement
    
    async def acquire(self):
        # Implement

async def limited_requests():
    # Use TokenBucket
```


### Exercise 10: Real-World Web Scraper

**Task**: Build a web scraper that:

- Fetches 50 pages from a site
- Uses semaphore for concurrency limit (10)
- Handles timeouts (5 seconds per request)
- Aggregates results with error tracking

```python
async def web_scraper(base_url, pages=50):
    # Implement full scraper
```


***

## Summary

**Asyncio concurrency patterns** enable efficient, scalable Python applications by running multiple operations simultaneously without blocking. Key takeaways:


| Pattern | Purpose | Primary Tool |
| :-- | :-- | :-- |
| **Parallel execution** | Run independent tasks concurrently | `asyncio.gather()` |
| **Controlled completion** | Process results as they arrive | `asyncio.as_completed()` |
| **Concurrency limiting** | Prevent resource exhaustion | `asyncio.Semaphore` |
| **Producer-consumer** | Decouple generation and processing | `asyncio.Queue` |
| **Structured concurrency** | Clean task lifecycle management | `asyncio.TaskGroup` |
| **Rate limiting** | Control operation frequency | Token bucket / semaphore |

**Best practices**: Use explicit task creation, handle exceptions with `return_exceptions`, set timeouts, avoid blocking calls, and prefer `TaskGroup` for Python 3.11+. Master these patterns to build robust async applications for APIs, web scrapers, data processing, and real-time systems .

