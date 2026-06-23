<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Asyncio I/O Operations

A complete guide to asynchronous I/O operations in Python using asyncio, covering network I/O, file handling, database access, HTTP requests, WebSockets, and performance optimization.

***

## Network I/O

Asyncio provides high-level APIs for asynchronous network communication. Network I/O is the primary use case for asyncio since it's I/O-bound and benefits from non-blocking operations [page:streams].[^1_1]

### Key Characteristics

| Aspect | Description |
| :-- | :-- |
| Type | I/O-bound operations |
| Blocking | Non-blocking by default |
| Concurrency | High (thousands of connections) |
| Best For | Network servers, clients, APIs |


***

## TCP Connections

### `open_connection()`

Opens a TCP connection to a given host and port, returning a pair of streams (reader, writer) [page:streams].[^1_1]

```python
import asyncio

async def tcp_echo_client(message):
    reader, writer = await asyncio.open_connection(
        '127.0.0.1', 8888
    )
    
    print(f'Send: {message!r}')
    writer.write(message.encode())
    await writer.drain()
    
    data = await reader.read(100)
    print(f'Received: {data.decode()!r}')
    
    print('Close the connection')
    writer.close()
    await writer.wait_closed()

asyncio.run(tcp_echo_client('Hello World!'))
```

**Parameters:**

- `host`: Target hostname or IP
- `port`: Target port number
- `ssl`: SSL context or `True` for default SSL
- `limit`: Buffer size limit (default: 64 KiB) [page:streams]

***

## TCP Servers

### `start_server()`

Starts a TCP socket server that calls a callback when a new client connects [page:streams].[^1_2]

```python
import asyncio

async def handle_echo(reader, writer):
    data = await reader.read(100)
    message = data.decode()
    addr = writer.get_extra_info('peername')
    
    print(f"Received {message!r} from {addr!r}")
    print(f"Send: {message!r}")
    
    writer.write(data)
    await writer.drain()
    
    print("Close the connection")
    writer.close()
    await writer.wait_closed()

async def main():
    server = await asyncio.start_server(
        handle_echo, '127.0.0.1', 8888
    )
    
    addrs = ', '.join(str(sock.getsockname()) for sock in server.sockets)
    print(f'Serving on {addrs}')
    
    async with server:
        await server.serve_forever()

asyncio.run(main())
```

**Parameters:**

- `client_connected_cb`: Callback receiving `(reader, writer)` pair
- `host`: Server bind address
- `port`: Server bind port
- `backlog`: Maximum queued connections (default: 100) [page:streams]

***

## Streams API

High-level async/await primitives for network connections without callbacks [page:streams].

### StreamReader

Represents a reader providing APIs to read data from an IO stream [page:streams].


| Method | Description |
| :-- | :-- |
| `read(n=-1)` | Read up to n bytes (all if n=-1) |
| `readline()` | Read one line ending with `\n` |
| `readexactly(n)` | Read exactly n bytes (raises `IncompleteReadError` if EOF) |
| `readuntil(separator)` | Read until separator found |
| `at_eof()` | Return True if buffer empty and EOF received |

```python
async for line in reader:
    process(line)
```


### StreamWriter

Represents a writer providing APIs to write data to an IO stream [page:streams].


| Method | Description |
| :-- | :-- |
| `write(data)` | Write data immediately or queue in buffer |
| `writelines(data)` | Write list of bytes |
| `drain()` | Wait until appropriate to resume writing (flow control) |
| `close()` | Close stream and underlying socket |
| `wait_closed()` | Wait until stream is closed |
| `start_tls(sslcontext)` | Upgrade connection to TLS |

```python
writer.write(data)
await writer.drain()  # Flow control
```


***

## UDP

UDP (User Datagram Protocol) is message-based and doesn't maintain connections. Asyncio supports UDP via low-level socket APIs.[^1_3][^1_4]

```python
import asyncio
import socket

async def udp_client():
    loop = asyncio.get_running_loop()
    
    # Create UDP socket
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.setblocking(False)
    
    # Register for data
    reader, _ = await asyncio.open_connection(sock=sock)
    
    # Send message
    loop.call_soon(sock.sendto, b'Hello!', ('127.0.0.1', 9999))
    
    # Receive response
    data = await reader.read(1024)
    print(f"Received: {data}")
    
    sock.close()

async def udp_server():
    loop = asyncio.get_running_loop()
    
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.setblocking(False)
    sock.bind(('127.0.0.1', 9999))
    
    reader, writer = await asyncio.open_connection(sock=sock)
    
    while True:
        data, addr = await reader.readfrom()
        print(f"Received from {addr}: {data}")
        writer.sendto(b"Echo: " + data, addr)

asyncio.run(udp_client())
```

**Note:** For production UDP, consider third-party libraries like `asyncudp`.[^1_3]

***

## DNS Resolution

Asyncio supports DNS resolution through third-party libraries like `aiodns`.[^1_5][^1_6]

```python
import asyncio
import aiodns

async def query_dns():
    resolver = aiodns.DNSResolver()
    res = await resolver.query('example.com', 'A')
    
    for ip in res:
        print(f"IP address: {ip.host}")

asyncio.run(query_dns())
```

**Alternative:** Built-in `asyncio.getaddrinfo()` for basic resolution:

```python
import asyncio

async def resolve():
    addrinfo = await asyncio.getaddrinfo('example.com', 80)
    for info in addrinfo:
        print(f"Address: {info[^1_4]}")

asyncio.run(resolve())
```


***

## Subprocesses

Asyncio provides high-level APIs for creating and managing subprocesses asynchronously.[^1_7][^1_8][^1_9]

### `create_subprocess_exec()`

Creates a subprocess without using a shell (more secure).[^1_10][^1_11]

```python
import asyncio
import subprocess

async def run_command():
    proc = await asyncio.create_subprocess_exec(
        'python3', '-c', 'print("Hello from Python")',
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    
    stdout, stderr = await proc.communicate()
    print(f"Output: {stdout.decode()}")
    print(f"Exit code: {proc.returncode}")

asyncio.run(run_command())
```


### `create_subprocess_shell()`

Creates a subprocess using a shell (supports shell operators).[^1_8]

```python
import asyncio

async def run_shell_command():
    proc = await asyncio.create_subprocess_shell(
        'echo "Hello" && ls -la',
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    
    stdout, _ = await proc.communicate()
    print(stdout.decode())

asyncio.run(run_shell_command())
```

**Process Methods:**

- `communicate()`: Wait for process complete, return (stdout, stderr)
- `wait()`: Wait for process to complete
- `kill()`: Kill the process
- `pid`: Process ID

***

## Async File Handling

Python's standard file I/O is blocking. Use `aiofiles` for async file operations.[^1_12][^1_13]

```python
import asyncio
import aiofiles

async def read_file():
    async with aiofiles.open('filename.txt', mode='r') as f:
        contents = await f.read()
        print(contents)

async def write_file():
    async with aiofiles.open('output.txt', mode='w') as f:
        await f.write('Hello, async world!')

async def read_lines():
    async with aiofiles.open('large.txt', mode='r') as f:
        async for line in f:
            process(line)

asyncio.run(read_file())
asyncio.run(write_file())
```

**Alternative:** `AIOFile` library for more advanced operations.[^1_14]

**Note:** Async file I/O is only beneficial for network filesystems or large files. For local disk, the OS cache often makes async unnecessary.[^1_13]

***

## Async Database Access

Use async database drivers for non-blocking database operations.[^1_15][^1_16]

### MySQL (aiomysql)

```python
import asyncio
import aiomysql

async def query_mysql():
    pool = aiomysql.create_pool(
        host='127.0.0.1',
        port=3306,
        user='root',
        password='',
        db='mysql'
    )
    
    async with pool.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("SELECT 42;")
            (r,) = await cur.fetchone()
            print(r)  # 42
    
    pool.close()
    await pool.wait_closed()

asyncio.run(query_mysql())
```


### PostgreSQL (asyncpg)

```python
import asyncio
import asyncpg

async def query_postgres():
    conn = await asyncpg.connect(
        host='127.0.0.1',
        user='postgres',
        password='secret',
        database='mydb'
    )
    
    rows = await conn.execute("SELECT * FROM users LIMIT 10")
    print(rows)
    
    await conn.close()

asyncio.run(query_postgres())
```


### SQLite (aiosqlite)

```python
import asyncio
import aiosqlite

async def query_sqlite():
    db = await aiosqlite.connect('database.sqlite')
    
    async with db.execute("SELECT * FROM users") as cursor:
        rows = await cursor.fetchall()
        print(rows)
    
    await db.close()

asyncio.run(query_sqlite())
```

**Connection Pooling:** Use pools for production to reuse connections.[^1_17]

***

## HTTP Requests

### aiohttp Examples

`aiohttp` is the most popular async HTTP client/server framework.[^1_18][^1_19][^1_20]

#### Basic GET Request

```python
import asyncio
import aiohttp

async def fetch_basic():
    async with aiohttp.ClientSession() as session:
        async with session.get('http://python.org') as response:
            print("Status:", response.status)
            print("Content-type:", response.headers['content-type'])
            html = await response.text()
            print("Body:", html[:15], "...")

asyncio.run(fetch_basic())
```


#### Fetch Multiple URLs Simultaneously

```python
import asyncio
import aiohttp

async def fetch_data(session, url):
    print(f"Starting task: {url}")
    async with session.get(url) as response:
        data = await response.json()
        print(f"Completed task: {url}")
        return data

async def main():
    urls = [
        'https://api.github.com/',
        'https://api.spacexdata.com/v4/launches/latest',
        'https://jsonplaceholder.typicode.com/todos/1'
    ]
    
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_data(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
        
        for result in results:
            print(result)

asyncio.run(main())
```


#### POST Request

```python
import asyncio
import aiohttp

async def post_request():
    async with aiohttp.ClientSession() as session:
        data = {'key': 'value', 'name': 'John'}
        async with session.post(
            'https://api.example.com/submit',
            json=data
        ) as response:
            result = await response.json()
            print(result)

asyncio.run(post_request())
```

**Alternative:** `httpx` with async support.[^1_21]

***

## WebSockets

WebSockets provide persistent two-way communication. Use the `websockets` library.[^1_22][^1_23][^1_24]

### WebSocket Client

```python
import asyncio
import websockets

async def websocket_client():
    async with websockets.connect('ws://localhost:8765') as websocket:
        await websocket.send("Hello world!")
        message = await websocket.recv()
        print(f"Received: {message}")

asyncio.run(websocket_client())
```


### WebSocket Server

```python
import asyncio
import websockets

async def handle_websocket(websocket, path):
    print(f"New client connected: {websocket.remote_address}")
    
    async for message in websocket:
        print(f"Received message: {message}")
        response = f"Server received: {message}"
        await websocket.send(response)

async def main():
    server = await websockets.serve(
        handle_websocket,
        'localhost',
        8765
    )
    print("WebSocket server started on ws://localhost:8765")
    await server.wait_closed()

asyncio.run(main())
```

**Production Features:**

- Reconnection handling
- Error handling
- Authentication
- Message broadcasting[^1_25]

***

## Streaming Data

Process large data streams without loading everything into memory.

### Streaming HTTP Response

```python
import asyncio
import aiohttp

async def stream_http():
    async with aiohttp.ClientSession() as session:
        async with session.get('https://example.com/large-file') as response:
            async for chunk in response.iter_any():
                process(chunk)  # Process chunk by chunk

asyncio.run(stream_http())
```


### Async Generator for Streaming

```python
import asyncio

async def stream_generator():
    for i in range(10):
        await asyncio.sleep(0.1)  # Simulate delay
        yield i

async def consume_stream():
    async for item in stream_generator():
        print(f"Received: {item}")

asyncio.run(consume_stream())
```


### Reading Large Files Streamingly

```python
import asyncio
import aiofiles

async def stream_file():
    async with aiofiles.open('large.txt', mode='r') as f:
        async for line in f:
            process(line)  # Process line by line

asyncio.run(stream_file())
```


***

## Real-Time Applications

Asyncio is perfect for real-time applications requiring high concurrency.

### Chat Server Example

```python
import asyncio
import websockets

clients = set()

async def chat_handler(websocket, path):
    clients.add(websocket)
    print(f"Client connected. Total: {len(clients)}")
    
    try:
        async for message in websocket:
            # Broadcast to all clients
            for client in clients:
                await client.send(f"[Chat] {message}")
    finally:
        clients.remove(websocket)
        print(f"Client disconnected. Total: {len(clients)}")

async def main():
    server = await websockets.serve(chat_handler, 'localhost', 8001)
    await server.wait_closed()

asyncio.run(main())
```


### Real-Time Data Feed

```python
import asyncio
import aiohttp

async def data_feed():
    async with aiohttp.ClientSession() as session:
        while True:
            async with session.get('https://api.example.com/feed') as resp:
                data = await resp.json()
                process_realtime(data)
            await asyncio.sleep(1)  # Poll every second

asyncio.run(data_feed())
```


***

## Performance Considerations

### Key Performance Factors[^1_26][^1_17][^1_21]

| Factor | Impact | Recommendation |
| :-- | :-- | :-- |
| Blocking operations | Severe | Use async libraries only |
| Task overhead | Moderate | Limit concurrent tasks |
| Memory usage | Moderate | Use streaming for large data |
| Connection pooling | High | Reuse connections |
| CPU-bound work | Severe | Offload to threads/processes |

### Optimization Techniques

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

# 1. Use asyncio.gather() wisely
async def parallel_requests():
    tasks = [fetch(url) for url in urls]
    results = await asyncio.gather(*tasks)  # Concurrent

# 2. Offload CPU-bound work
asyncdef cpu_bound_task():
    with ThreadPoolExecutor() as executor:
        result = await asyncio.get_running_loop().run_in_executor(
            executor, heavy_computation
        )

# 3. Connection pooling
async def with_pool():
    async with aiohttp.ClientSession() as session:
        # Reuse session for multiple requests
        for url in urls:
            await session.get(url)

# 4. Limit concurrent tasks
async def limited_concurrency(urls, limit=10):
    semaphore = asyncio.Semaphore(limit)
    
    async def fetch_limited(url):
        with semaphore:
            return await fetch(url)
    
    tasks = [fetch_limited(url) for url in urls]
    return await asyncio.gather(*tasks)
```


### What NOT to Use Asyncio For[^1_21]

- **CPU-bound tasks** (use `ProcessPoolExecutor`)
- **Disk-intensive workloads** (local disk is often cached)
- **Simple scripts** (overhead may not justify benefits)

***

## Best Practices

### Core Best Practices[^1_26][^1_21]

1. **Use async/await syntax** - More readable than callbacks
2. **Minimize blocking operations**

```python
# BAD - blocks event loop
time.sleep(1)

# GOOD - async sleep
await asyncio.sleep(1)
```

3. **Always use `await` with coroutines**

```python
# BAD
fetch(url)  # Returns coroutine, not executed

# GOOD
await fetch(url)
```

4. **Use `async with` and `async for`** for async resources
5. **Handle exceptions properly**

```python
try:
    await fetch(url)
except aiohttp.ClientError:
    print("Network error")
```

6. **Close resources properly**

```python
async with aiofiles.open('file.txt') as f:
    data = await f.read()
# Automatically closed
```

7. **Avoid long-running loops without yield points**

```python
# Add yield point
for i in range(10000):
    process(i)
    await asyncio.sleep(0)  # Yield to event loop
```

8. **Use `asyncio.create_task()`** for scheduled concurrency
9. **Profile and benchmark** using `cprofile` or `line_profiler`
10. **Enable debug mode** for debugging: `asyncio.set_debug(True)`

***

## Interview Questions

### Basic Questions

1. **What is asyncio and when should you use it?**
    - Asyncio is Python's library for asynchronous programming using async/await
    - Use for I/O-bound, high-latency, high fan-out tasks (network servers, APIs)
2. **Explain the difference between `async def` and regular `def`**
    - `async def` defines a coroutine that must be awaited
    - Regular `def` returns immediate values
3. **What is the event loop?**
    - The core of asyncio that schedules and runs coroutines
    - Managed by `asyncio.run()` or `get_event_loop()`
4. **Difference between `asyncio.sleep()` and `time.sleep()`**
    - `asyncio.sleep()` is non-blocking, yields control to event loop
    - `time.sleep()` blocks the entire event loop

### Intermediate Questions

5. **What is the difference between `await` and `asyncio.create_task()`?**
    - `await` waits for coroutine to complete
    - `create_task()` schedules coroutine concurrently without waiting
6. **Explain `asyncio.gather()` vs `asyncio.wait()`**
    - `gather()`: Returns results in order, raises on first exception
    - `wait()`: Returns Task objects, more flexible exception handling
7. **What is `drain()` in StreamWriter and when to use it?**
    - Flow control method that waits when write buffer is full
    - Use after `write()` when sending large data: `writer.write(data); await writer.drain()`
8. **How do you handle exceptions in multiple concurrent tasks?**
    - Use `try/except` around each task
    - Use `gather(return_exceptions=True)` to catch all exceptions

### Advanced Questions

9. **What happens if you block the event loop? How to avoid it?**
    - Entire asyncio application stops processing
    - Avoid: Use async libraries, offload CPU work to threads/processes
10. **Explain connection pooling and why it's important**
    - Reuses existing connections instead of creating new ones
    - Reduces latency and resource usage for high-frequency requests
11. **How would you implement a rate limiter with asyncio?**
    - Use `asyncio.Semaphore` for concurrent limit
    - Use token bucket algorithm with `asyncio.sleep()`
12. **What is the difference between TCP and UDP in asyncio?**
    - TCP: Stream-based, connection-oriented (`open_connection()`, `start_server()`)
    - UDP: Message-based, no connection (`sendto()`, `recvfrom()` via sockets)

***

## Exercises

### Exercise 1: TCP Echo Client/Server

**Task:** Create a TCP echo server and client using asyncio streams.

```python
# Your implementation here
# Server should echo back any message received
# Client should send a message and print the response
```

**Hints:**

- Use `asyncio.start_server()` for server
- Use `asyncio.open_connection()` for client
- Remember to call `await writer.drain()` after `write()`

***

### Exercise 2: Async HTTP Fetcher

**Task:** Fetch data from 5 URLs simultaneously using aiohttp and measure total time.

```python
import asyncio
import aiohttp
import time

urls = [
    'https://api.github.com',
    'https://jsonplaceholder.typicode.com/todos/1',
    'https://api.spacexdata.com/v4/launches/latest',
    'https://httpbin.org/get',
    'https://example.com'
]

# Implement concurrent fetching
# Compare with sequential fetching
```

**Expected Output:**

- Concurrent should be ~5x faster than sequential

***

### Exercise 3: WebSocket Chat

**Task:** Build a simple WebSocket chat server that broadcasts messages to all connected clients.

```python
import asyncio
import websockets

# Track connected clients
# Broadcast incoming messages to all clients
# Handle client disconnect gracefully
```


***

### Exercise 4: Async File Processor

**Task:** Process 10 large files concurrently using aiofiles, extracting line counts.

```python
import asyncio
import aiofiles
import os

files = ['file1.txt', 'file2.txt', ..., 'file10.txt']

# Implement async line counting
# Use asyncio.gather() for concurrency
```


***

### Exercise 5: Database Query Pool

**Task:** Create an async database pool that executes 100 queries concurrently with a limit of 10 concurrent connections.

```python
import asyncio
import aiomysql

# Create connection pool
# Implement semaphore-limited concurrent queries
# Handle connection errors gracefully
```


***

### Exercise 6: Rate Limiter

**Task:** Implement a rate limiter that allows max 5 requests per second using asyncio.

```python
import asyncio
import aiohttp
import time

class RateLimiter:
    def __init__(self, rate: int):
        self.rate = rate
        self.semaphore = asyncio.Semaphore(rate)
        self.last_reset = time.time()
    
    async def acquire(self):
        # Implement rate limiting logic
        pass

# Test with 20 requests
```


***

### Exercise 7: Streaming API Client

**Task:** Create a client that streams data from an API endpoint chunk by chunk.

```python
import asyncio
import aiohttp

async def stream_api(endpoint: str):
    # Implement streaming with iter_any()
    # Process each chunk
    pass
```


***

## Summary

Asyncio I/O operations enable high-concurrency, non-blocking network and file operations in Python. Key takeaways:

- **Network I/O**: Use `open_connection()`, `start_server()`, and Streams API (StreamReader/StreamWriter) for TCP [page:streams]
- **Subprocesses**: `create_subprocess_exec()` (secure) and `create_subprocess_shell()` (flexible) for async process management[^1_8][^1_10]
- **File Handling**: Use `aiofiles` for async file operations since standard file I/O is blocking[^1_12]
- **Database**: Use async drivers (aiomysql, asyncpg, aiosqlite) with connection pooling[^1_15]
- **HTTP**: `aiohttp` is the go-to library for async HTTP clients/servers[^1_19][^1_18]
- **WebSockets**: `websockets` library for persistent two-way communication[^1_23]
- **Performance**: Avoid blocking operations, use connection pooling, offload CPU work, and limit concurrent tasks[^1_26][^1_21]
- **Best Practices**: Use async/await, proper resource cleanup, exception handling, and profiling[^1_26]

Asyncio is ideal for I/O-bound, high-latency applications like network servers, APIs, and real-time systems, but not for CPU-bound or local disk-intensive workloads.[^1_21]
<span style="display:none">[^1_27][^1_28][^1_29][^1_30][^1_31][^1_32][^1_33][^1_34][^1_35][^1_36][^1_37][^1_38][^1_39][^1_40]</span>

<div align="center">⁂</div>

[^1_1]: https://docs.micropython.org/en/latest/library/asyncio.html

[^1_2]: https://lucas-six.github.io/python-cookbook/cookbook/core/asyncio/tcp_server.html

[^1_3]: https://asyncudp.readthedocs.io

[^1_4]: https://wiki.python.org/moin/UdpCommunication

[^1_5]: https://www.geeksforgeeks.org/python/sending-dns-request-responses-with-python/

[^1_6]: https://pypi.org/project/aiodns/1.0.0/

[^1_7]: https://documentation.help/Python-3.4/asyncio-subprocess.html

[^1_8]: https://github.com/python/cpython/blob/main/Lib/asyncio/subprocess.py

[^1_9]: https://docs.python.org/3/library/asyncio-subprocess.html

[^1_10]: https://medium.com/@kalmlake/async-io-in-python-subprocesses-af2171d1ff31

[^1_11]: https://livebook.manning.com/wiki/categories/python/communicate

[^1_12]: https://pypi.org/project/aiofiles/

[^1_13]: https://discuss.python.org/t/asyncio-for-files/31077

[^1_14]: https://stackoverflow.com/questions/62501080/async-file-read-with-aiofile

[^1_15]: https://pypi.org/project/aiomysql/

[^1_16]: https://github.com/aio-libs/aiomysql

[^1_17]: https://bytesectorx.blogspot.com/2025/06/mastering-asyncio-advanced-patterns-and.html

[^1_18]: https://github.com/aio-libs/aiohttp

[^1_19]: https://www.geeksforgeeks.org/python/asynchronous-http-requests-with-python/

[^1_20]: https://docs.aiohttp.org/en/stable/client_reference.html

[^1_21]: https://www.dataannotation.tech/developers/python-async-await-best-practices

[^1_22]: https://gist.github.com/shedme/0b711891b860aac58995a923117cbde6

[^1_23]: https://pypi.org/project/websockets/

[^1_24]: https://websockets.readthedocs.io/en/stable/reference/asyncio/client.html

[^1_25]: https://websocket.org/guides/languages/python/

[^1_26]: https://blog.poespas.me/posts/2024/04/27-optimizing-python-asyncio-for-high-performance/

[^1_27]: https://gist.github.com/betodealmeida/9f0bdcc061d40b0ba7d5fd324ca75147

[^1_28]: https://medium.com/@pgjones/an-asyncio-socket-tutorial-5e6f3308b8b0

[^1_29]: https://blog.csdn.net/weixin_39916379/article/details/110762908

[^1_30]: https://stackoverflow.com/questions/48506460/python-simple-socket-client-server-using-asyncio

[^1_31]: https://oneuptime.com/blog/post/2026-03-20-python-asyncio-ipv4-socket-programming/view

[^1_32]: https://almaity.com/python/docs/part8/chapter4/article3.html

[^1_33]: https://blog.csdn.net/caimouse/article/details/78001931

[^1_34]: https://gist.github.com/gh640/50953484edfa846fda9a95374df57900

[^1_35]: https://til.simonwillison.net/python/subprocess-time-limit

[^1_36]: https://gist.github.com/dbehnke/9627160

[^1_37]: https://gist.github.com/bashkirtsevich/1659c18ac6d05d688426e5f150c9f6fc

[^1_38]: https://github.com/gera2ld/async_dns

[^1_39]: https://pythontic.com/modules/socket/udp-client-server-example

[^1_40]: https://www.reddit.com/r/Python/comments/2ypp6b/check_out_my_library_aiomysql_asyncio_driver_for/

