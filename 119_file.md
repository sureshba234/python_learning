<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# \# ROLE

You are an Async Networking Expert and Python Concurrency Specialist.

# TASK

Create a COMPLETE Markdown guide on Python Networking (Part 4: Async Networking).

# OUTPUT RULES

Generate ONLY Markdown.

Start with:

# Python Networking — Part 4: Async Networking

Include TOC.

Explain concepts from beginner to advanced level.

# TOPICS

## Why Async Networking

- Limitations of blocking I/O
- Scalability


## Asyncio Networking

- Event Loop
- Coroutines
- Tasks


## Streams API

- StreamReader
- StreamWriter


## Async TCP Servers

## Async TCP Clients

## Async UDP

## Concurrent Connections

## Connection Pools

## Async HTTP

- aiohttp


## Async WebSockets

## Performance Optimization

## Real-World Examples

## Exercises

## Interview Questions

End with summary.

```markdown
# Python Networking — Part 4: Async Networking

## Table of Contents

1. [Why Async Networking](#why-async-networking)
2. [Asyncio Networking](#asyncio-networking)
3. [Streams API](#streams-api)
4. [Async TCP Servers](#async-tcp-servers)
5. [Async TCP Clients](#async-tcp-clients)
6. [Async UDP](#async-udp)
7. [Concurrent Connections](#concurrent-connections)
8. [Connection Pools](#connection-pools)
9. [Async HTTP](#async-http)
10. [Async WebSockets](#async-websockets)
11. [Performance Optimization](#performance-optimization)
12. [Real-World Examples](#real-world-examples)
13. [Exercises](#exercises)
14. [Interview Questions](#interview-questions)
15. [Summary](#summary)

---

## Why Async Networking

### Limitations of Blocking I/O

Traditional (blocking) I/O waits for each operation to complete before moving forward:

```python
import socket

# Blocking example - ONE thread per connection
sock = socket.socket()
sock.connect(('example.com', 80))
sock.sendall(b'GET / HTTP/1.0\r\n\r\n')
data = sock.recv(4096)  # BLOCKS here until data arrives
```

**Problems with blocking I/O:**


| Issue | Impact |
| :-- | :-- |
| Thread-per-connection model | 10K connections = 10K threads = massive memory overhead |
| CPU wasted waiting | Threads block on I/O, not doing useful work |
| Context switching overhead | OS spends CPU switching between thousands of threads [web:3] |
| GIL contention | Python's Global Interpreter Lock limits multithreading effectiveness |

### Scalability with Async I/O

Async networking solves these problems through **non-blocking I/O**:

```python
import asyncio

# Async example - ONE thread handles thousands of connections
async def fetch():
    reader, writer = await asyncio.open_connection('example.com', 80)
    writer.write(b'GET / HTTP/1.0\r\n\r\n')
    await writer.drain()
    data = await reader.read(4096)  # Non-blocking - yields to event loop
    writer.close()
    await writer.wait_closed()
```

**Benefits:**

- **Single-threaded concurrency**: One thread handles thousands of connections
- **No blocking**: I/O operations yield to the event loop
- **Memory efficient**: ~KB per connection vs ~MB per thread
- **Better CPU utilization**: No context switching overhead [web:3]

---

## Asyncio Networking

Python's `asyncio` library provides the foundation for async networking.

### Event Loop

The **event loop** is the core scheduler that manages async operations:

```python
import asyncio

# The event loop runs and dispatches tasks
async def main():
    print("Hello")
    
asyncio.run(main())  # Creates and runs the event loop
```

**How it works:**

1. Tasks register callbacks for when I/O completes
2. Event loop waits for I/O readiness (using `select`/`epoll`/`kqueue`)
3. When I/O is ready, loop executes corresponding callbacks
4. Tasks resume execution
```python
import asyncio
from asyncio import SelectorEventLoop

# Explicit event loop configuration for Linux
import selectors
selector = selectors.EpollSelector()  # O(1) scalability for thousands of connections[^1_1]
loop = SelectorEventLoop(selector)
asyncio.set_event_loop(loop)
```


### Coroutines

Coroutines are functions defined with `async def` that can be paused and resumed:

```python
import asyncio

# Define a coroutine
async def fetch_data(url):
    print(f"Fetching {url}")
    # Simulate network delay (non-blocking)
    await asyncio.sleep(1)
    return f"Data from {url}"

# Call a coroutine
result = await fetch_data("http://example.com")  # Must use 'await'
```

**Key characteristics:**


| Aspect | Description |
| :-- | :-- |
| Definition | `async def` creates a coroutine function |
| Invocation | Calling returns a coroutine object (not executed) |
| Execution | Must use `await` or wrap in `asyncio.run()` |
| Non-blocking | `await` yields control to event loop |

### Tasks

Tasks wrap coroutines for concurrent execution:

```python
import asyncio

async def worker(id):
    await asyncio.sleep(1)
    return f"Worker {id} done"

async def main():
    # Create multiple tasks concurrently
    task1 = asyncio.create_task(worker(1))
    task2 = asyncio.create_task(worker(2))
    task3 = asyncio.create_task(worker(3))
    
    # Wait for all to complete
    results = await asyncio.gather(task1, task2, task3)
    print(results)

asyncio.run(main())
```

**Task utilities:**

```python
# Run concurrently and get results
results = await asyncio.gather(
    fetch("url1"),
    fetch("url2"),
    fetch("url3")
)

# Run with timeout
try:
    result = await asyncio.wait_for(fetch("url"), timeout=5.0)
except asyncio.TimeoutError:
    print("Timeout!")

# Run in background
task = asyncio.create_task(background_worker())
await asyncio.sleep(10)
task.cancel()
```


---

## Streams API

The Streams API provides high-level abstractions for network connections [web:1][web:4].

### StreamReader

`StreamReader` reads data from an asynchronous stream:

```python
import asyncio

# Methods of StreamReader
reader = asyncio.StreamReader(limit=65536)  # 64KB buffer limit[^1_2]

async def example():
    # Read up to n bytes
    data = await reader.read(100)
    
    # Read one line (ends with \n)
    line = await reader.readline()
    
    # Read exactly n bytes (raises exception if EOF)
    data = await reader.readexactly(50)
    
    # Read until separator
    data = await reader.readuntil(separator=b'\r\n')
    
    # Check if EOF
    if reader.at_eof():
        print("End of stream")
```

**Key methods:**


| Method | Description |
| :-- | :-- |
| `read(n)` | Read up to n bytes (n=-1 reads all) |
| `readline()` | Read one line ending with `\n` |
| `readexactly(n)` | Read exactly n bytes |
| `readuntil(sep)` | Read until separator found |
| `at_eof()` | Return True if buffer empty and EOF received |

### StreamWriter

`StreamWriter` writes data to an asynchronous stream:

```python
import asyncio

async def example(reader, writer):
    # Write data immediately (buffered)
    writer.write(b'Hello World')
    
    # Flow control - wait until buffer drained
    await writer.drain()  # Essential after write![^1_2]
    
    # Write multiple lines
    writer.writelines([b'Line 1\n', b'Line 2\n'])
    await writer.drain()
    
    # Upgrade to TLS
    # writer = await writer.start_tls(sslcontext)
    
    # Close connection
    writer.close()
    await writer.wait_closed()  # Wait for flush to complete[^1_2]
    
    # Check connection state
    if writer.is_closing():
        print("Stream closing")
```

**Key methods:**


| Method | Description |
| :-- | :-- |
| `write(data)` | Write data to buffer (non-blocking) |
| `writelines(iterable)` | Write list of bytes |
| `drain()` | Wait until buffer drained (flow control) |
| `close()` | Close stream and socket |
| `wait_closed()` | Wait for connection to close |
| `start_tls(sslcontext)` | Upgrade to TLS connection |

**Important pattern:** Always use `write()` + `drain()` together:

```python
writer.write(data)
await writer.drain()  # Never forget this!
```


---

## Async TCP Servers

Creating an async TCP server using `asyncio.start_server()`:

```python
import asyncio

async def handle_client(reader, writer):
    """Handle a single client connection"""
    addr = writer.get_extra_info('peername')
    print(f"Connected: {addr}")
    
    while True:
        # Read data (up to 100 bytes)
        data = await reader.read(100)
        if not data:
            break
            
        message = data.decode()
        print(f"Received from {addr}: {message}")
        
        # Echo back
        writer.write(data)
        await writer.drain()
    
    # Close connection
    writer.close()
    await writer.wait_closed()
    print(f"Disconnected: {addr}")

async def main():
    # Start server
    server = await asyncio.start_server(
        handle_client,
        host='127.0.0.1',
        port=8888,
        limit=65536  # StreamReader buffer limit[^1_2]
    )
    
    addrs = ', '.join(str(sock.getsockname()) for sock in server.sockets)
    print(f'Serving on {addrs}')
    
    # Run forever
    async with server:
        await server.serve_forever()

if __name__ == '__main__':
    asyncio.run(main())
```

**Server with concurrency limiting (backpressure):**

```python
import asyncio

# Limit concurrent connections
CONNECTION_LIMIT = asyncio.Semaphore(100)  # Max 100 concurrent handlers[^1_1]

async def handle_client(reader, writer):
    async with CONNECTION_LIMIT:
        addr = writer.get_extra_info('peername')
        try:
            data = await reader.read(1000)
            writer.write(data)
            await writer.drain()
        finally:
            writer.close()
            await writer.wait_closed()

async def main():
    server = await asyncio.start_server(handle_client, '0.0.0.0', 8000)
    async with server:
        await server.serve_forever()
```

**Key server parameters:**


| Parameter | Default | Description |
| :-- | :-- | :-- |
| `host` | None | Local address to bind |
| `port` | None | Port to bind |
| `limit` | 64KB | StreamReader buffer size [web:4] |
| `backlog` | 100 | Max queued connections |
| `ssl` | None | SSL context for TLS |
| `reuse_address` | None | Allow address reuse |


---

## Async TCP Clients

Creating async TCP clients using `asyncio.open_connection()`:

```python
import asyncio

async def tcp_echo_client(message):
    """Simple TCP client"""
    reader, writer = await asyncio.open_connection(
        '127.0.0.1', 8888
    )
    
    # Send message
    print(f'Send: {message!r}')
    writer.write(message.encode())
    await writer.drain()
    
    # Receive response
    data = await reader.read(100)
    print(f'Received: {data.decode()!r}')
    
    # Close connection
    writer.close()
    await writer.wait_closed()

asyncio.run(tcp_echo_client('Hello World!'))
```

**Client with reconnection and backoff:**

```python
import asyncio

async def connect_with_backoff(host, port, attempt=0):
    """Connect with exponential backoff for transient failures """[^1_1]
    try:
        reader, writer = await asyncio.open_connection(host, port)
        return reader, writer
    except ConnectionRefusedError:
        if attempt > 5:
            raise
        await asyncio.sleep(2 ** attempt)  # Exponential backoff
        return await connect_with_backoff(host, port, attempt + 1)

async def client_with_retry(host, port):
    reader, writer = await connect_with_backoff(host, port)
    try:
        writer.write(b'Hello')
        await writer.drain()
        data = await reader.read(100)
        print(f'Received: {data}')
    finally:
        writer.close()
        await writer.wait_closed())
```

**Client with timeout:**

```python
import asyncio

async def fetch_with_timeout(host, port, timeout=5.0):
    reader, writer = await asyncio.open_connection(host, port)
    
    try:
        writer.write(b'GET / HTTP/1.0\r\n\r\n')
        await writer.drain()
        
        # Read with timeout
        data = await asyncio.wait_for(reader.read(4096), timeout=timeout)
        return data
    except asyncio.TimeoutError:
        print("Request timed out")
        raise
    finally:
        writer.close()
        await writer.wait_closed()
```


---

## Async UDP

UDP is connectionless - each datagram is independent.

### Async UDP Server

```python
import asyncio

class UDPEchoProtocol:
    def connection_made(self, transport):
        self.transport = transport
        print("UDP server started")
    
    def datagram_received(self, data, addr):
        """Handle received datagram"""
        print(f"Received {len(data)} bytes from {addr}")
        # Echo back to sender
        self.transport.sendto(data, addr)
    
    def error_received(self, exc):
        print(f"Error: {exc}")

async def udp_echo_server():
    loop = asyncio.get_running_loop()
    transport, protocol = await loop.create_datagram_endpoint(
        UDPEchoProtocol,
        local_addr=('0.0.0.0', 5000)
    )
    print("Server listening on :5000, press Ctrl+C to stop")
    try:
        await asyncio.sleep(float('inf'))
    finally:
        transport.close()

asyncio.run(udp_echo_server())
```


### Async UDP Client

```python
import asyncio

class UDPClientProtocol:
    def __init__(self):
        self.transport = None
        self.message_sent = False
    
    def connection_made(self, transport):
        self.transport = transport
    
    def datagram_received(self, data, addr):
        print(f"Received: {data} from {addr}")
    
    def error_received(self, exc):
        print(f"Error: {exc}")

async def udp_client():
    loop = asyncio.get_running_loop()
    transport, protocol = await loop.create_datagram_endpoint(
        UDPClientProtocol,
        remote_addr=('127.0.0.1', 5000)
    )
    
    # Send datagram
    transport.sendto(b'Hello UDP!')
    
    # Wait for response
    await asyncio.sleep(1)
    transport.close()

asyncio.run(udp_client())
```

**Using high-level asyncudp library:**

```python
import asyncio
import asyncudp  # pip install asyncudp[^1_3]

async def udp_server():
    sock = await asyncudp.create_socket(local_addr=('0.0.0.0', 9999))
    while True:
        data, addr = await sock.recvfrom()
        print(f"Received from {addr}: {data}")
        sock.sendto(data, addr)

async def udp_client():
    sock = await asyncudp.create_socket(remote_addr=('127.0.0.1', 9999))
    sock.sendto(b'Hello!')
    print(await sock.recvfrom())
    sock.close()

asyncio.run(udp_server())
```


---

## Concurrent Connections

Handling thousands of concurrent connections efficiently:

```python
import asyncio

async def handle_connection(conn_id):
    """Simulate handling a connection"""
    await asyncio.sleep(0.1)  # Simulate I/O
    return f"Connection {conn_id} handled"

async def process_many_connections():
    # Create 1000 concurrent tasks
    tasks = [
        asyncio.create_task(handle_connection(i))
        for i in range(1000)
    ]
    
    # Wait for all to complete
    results = await asyncio.gather(*tasks)
    return results

asyncio.run(process_many_connections())
```

**With connection limiting (semaphore):**

```python
import asyncio

# Limit max concurrent connections
MAX_CONCURRENT = 100
concurrency_limit = asyncio.Semaphore(MAX_CONCURRENT)  # Backpressure[^1_1]

async def bounded_handler(conn_id):
    async with concurrency_limit:
        return await handle_connection(conn_id)

async def process_with_limit():
    tasks = [
        asyncio.create_task(bounded_handler(i))
        for i in range(1000)
    ]
    results = await asyncio.gather(*tasks)
    return results
```

**Event loop health monitoring:**

```python
import asyncio
import logging

logger = logging.getLogger(__name__)

async def monitor_loop_health():
    """Track event loop lag - lag > 100ms indicates blocking """[^1_1]
    while True:
        start = asyncio.get_event_loop().time()
        await asyncio.sleep(1.0)
        lag = asyncio.get_event_loop().time() - start - 1.0
        if lag > 0.1:
            logger.warning(f"Event loop blocked: {lag:.3f}s")

# Start monitoring
asyncio.create_task(monitor_loop_health())
```


---

## Connection Pools

Connection pools maintain persistent connections for efficiency.

### Basic Pool with Semaphore

```python
import asyncio
import aiohttp

class ConnectionPoolManager:
    def __init__(self, max_connections=10):
        self.semaphore = asyncio.Semaphore(max_connections)  # Limit connections[^1_4]
        self.session = None
    
    async def __aenter__(self):
        self.session = aiohttp.ClientSession()
        return self
    
    async def __aexit__(self, exc_type, exc, tb):
        await self.session.close()
    
    async def fetch(self, url):
        async with self.semaphore:
            async with self.session.get(url) as response:
                return await response.text()

# Usage
async def main():
    pool = ConnectionPoolManager(max_connections=10)
    async with pool:
        results = await asyncio.gather(
            pool.fetch('http://example.com/1'),
            pool.fetch('http://example.com/2'),
            pool.fetch('http://example.com/3')
        )
```


### Using aiohttp's Built-in Pool

```python
import aiohttp
import asyncio

async def fetch_multiple():
    # aiohttp ClientSession has built-in connection pooling
    connector = aiohttp.TCPConnector(limit=100)  # Max 100 concurrent connections
    
    async with aiohttp.ClientSession(connector=connector) as session:
        urls = ['http://example.com/{}'.format(i) for i in range(50)]
        
        tasks = [session.get(url) for url in urls]
        responses = await asyncio.gather(*tasks)
        
        for resp in responses:
            data = await resp.text()
            print(f"Got {len(data)} bytes")
```


### AsyncConnectionPool Library

```python
from aiosocketpool import AsyncConnectionPool, AsyncTcpConnector

pool = AsyncConnectionPool(
    factory=AsyncTcpConnector,
    reap_connections=True,      # Background task destroys old connections[^1_5]
    max_lifetime=10,            # Connections idle at most 10 seconds
    max_size=10,                # Maintain at most 10 idle connections
)

async def hello_world():
    conn = await pool.acquire()
    try:
        # Use connection
        await conn.send(b'Hello')
    finally:
        pool.release(conn)

# Run 25 concurrent tasks
tasks = [asyncio.create_task(hello_world()) for _ in range(25)]
await asyncio.gather(*tasks)
```

**Pool sizing trade-offs:**


| Pool Size | Concurrent Connections | Latency p99 | Memory Footprint [web:9] |
| :-- | :-- | :-- | :-- |
| 10 | 1,000 | 45ms | 120MB |
| 50 | 5,000 | 12ms | 340MB |
| 100 | 10,000 | 8ms | 680MB |


---

## Async HTTP

### Using aiohttp (Recommended)

`aiohttp` is the most popular async HTTP client/server for Python [web:5].

**Installation:**

```bash
pip install aiohttp
# Optional speedups:
pip install aiohttp[speedups]  # Includes aiodns, Brotli
pip install aiodns  # Fast DNS resolving[^1_6]
```

**Client Example:**

```python
import aiohttp
import asyncio

async def fetch_html(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            print(f"Status: {response.status}")
            print(f"Content-type: {response.headers['content-type']}")
            
            html = await response.text()
            return html

asyncio.run(fetch_html('http://python.org'))
```

**Client with multiple requests:**

```python
import aiohttp
import asyncio

async def fetch_all(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [session.get(url) for url in urls]
        responses = await asyncio.gather(*tasks)
        
        async with responses:
            data = await responses.text()
            print(f"Got {len(data)} bytes")

urls = ['http://example.com/{}'.format(i) for i in range(10)]
asyncio.run(fetch_all(urls))
```

**Client with POST:**

```python
import aiohttp
import asyncio

async def post_data():
    async with aiohttp.ClientSession() as session:
        data = {'key': 'value', 'name': 'test'}
        async with session.post('http://example.com/api', data=data) as resp:
            result = await resp.json()
            print(result)

asyncio.run(post_data())
```

**Server Example:**

```python
from aiohttp import web

async def handle(request):
    name = request.match_info.get('name', "Anonymous")
    text = "Hello, " + name
    return web.Response(text=text)

app = web.Application()
app.add_routes([
    web.get('/', handle),
    web.get('/{name}', handle)
])

if __name__ == '__main__':
    web.run_app(app)
```


### Raw Async HTTP (without aiohttp)

```python
import asyncio

async def print_http_headers(url):
    """Simple HTTP client using raw asyncio streams"""
    import urllib.parse
    url = urllib.parse.urlsplit(url)
    
    if url.scheme == 'https':
        reader, writer = await asyncio.open_connection(
            url.hostname, 443, ssl=True
        )
    else:
        reader, writer = await asyncio.open_connection(
            url.hostname, 80
        )
    
    query = (
        f"HEAD {url.path or '/'} HTTP/1.0\r\n"
        f"Host: {url.hostname}\r\n"
        f"\r\n"
    )
    
    writer.write(query.encode('latin-1'))
    await writer.drain()
    
    while True:
        line = await reader.readline()
        if not line:
            break
        
        line = line.decode('latin1').rstrip()
        if line:
            print(f'HTTP header> {line}')
    
    writer.close()
    await writer.wait_closed()

asyncio.run(print_http_headers('http://example.com/path'))
```


---

## Async WebSockets

WebSockets provide persistent, bidirectional connections.

### Using aiohttp WebSockets

**Server:**

```python
import asyncio
from aiohttp import web

async def websocket_handler(request):
    ws = web.WebSocketResponse()
    await ws.prepare(request)
    
    while True:
        msg = await ws.receive()
        
        if msg.type == web.WSMsgType.TEXT:
            print(f"Received: {msg.data}")
            await ws.send_str(f"Echo: {msg.data}")
        
        elif msg.type == web.WSMsgType.ERROR:
            print(f"WebSocket error: {ws.exception}")
            break
    
    return ws

app = web.Application()
app.add_routes([web.get('/ws', websocket_handler)])

if __name__ == '__main__':
    web.run_app(app)
```

**Client:**

```python
import asyncio
import aiohttp

async def websocket_client():
    HOST = '0.0.0.0'
    PORT = 8080
    URL = f'http://{HOST}:{PORT}/ws'
    
    session = aiohttp.ClientSession()
    async with session.ws_connect(URL) as ws:
        # Send message
        await ws.send_str('Hello WebSocket!')
        
        # Receive message
        msg = await ws.receive()
        print(f"Received: {msg.data}")
    
    await session.close()

asyncio.run(websocket_client())
```


### Using async-websockets Library

```python
import asyncio
import websockets

async def websocket_server():
    async def handler(ws, path):
        await ws.send("Hello from server!")
        data = await ws.recv()
        print(f"Received: {data}")
        await ws.send(f"Echo: {data}")
    
    server = await websockets.serve(handler, "localhost", 8765)
    print("WebSocket server started")
    await asyncio.sleep(float('inf'))

async def websocket_client():
    async with websockets.connect('ws://localhost:8765') as ws:
        response = await ws.recv()
        print(f"Received: {response}")
        
        await ws.send("Hello from client!")
        response = await ws.recv()
        print(f"Received: {response}")

# Run server and client
asyncio.run(websocket_server())
```


---

## Performance Optimization

### Event Loop Optimization

**Use uvloop for 2-4x throughput improvement:**

```python
import uvloop
import asyncio

# Set uvloop as the event loop policy (2-4x faster)[^1_7][^1_1]
asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())

async def main():
    # Your async code here
    pass

asyncio.run(main())
```

**One event loop per core:**

```python
import asyncio
import uvloop
import os

def run_per_core():
    for i in range(os.cpu_count()):
        loop = uvloop.new_loop()
        asyncio.set_event_loop(loop)
        # Run worker task per loop
        loop.run_until_complete(worker(i))
```


### Memory and Buffer Optimization

**Set explicit buffer limits:**

```python
import asyncio

# Prevent unbounded memory allocation[^1_8][^1_1]
reader = asyncio.StreamReader(limit=8192)  # 8KB buffer
writer = asyncio.StreamWriter(transport, protocol, reader, loop)
```

**Zero-copy buffer operations:**

```python
import asyncio

async def zero_copy_handler(reader, writer):
    # Use bytearray with memoryview to avoid copying
    buffer = bytearray(65536)
    
    while True:
        data = await reader.read(1024)
        if not data:
            break
        
        # memoryview slicing avoids copy
        view = memoryview(buffer)[0:len(data)]
        view[:] = data
        
        writer.write(data)
        await writer.drain()
```


### Backpressure and Concurrency Limiting

**Use semaphores for flow control:**

```python
import asyncio

# Limit concurrent requests to 100
concurrency_limit = asyncio.Semaphore(100)  # Backpressure[^1_8][^1_1]

async def bounded_handler(request):
    async with concurrency_limit:
        return await process_request(request)
```

**Exponential backoff:**

```python
import asyncio

async def connect_with_backoff(host, port, attempt=0):
    """Prevent thundering herd on downstream recovery """[^1_1]
    try:
        reader, writer = await asyncio.open_connection(host, port)
        return reader, writer
    except ConnectionRefusedError:
        if attempt > 5:
            raise
        await asyncio.sleep(2 ** attempt)  # Exponential: 1s, 2s, 4s, 8s...
        return await connect_with_backoff(host, port, attempt + 1)
```


### Garbage Collection Tuning

```python
import gc

# Disable automatic GC for sub-millisecond latency[^1_1]
gc.set_threshold(0, 0, 0)

# Trigger manual GC between batches
def process_batch(items):
    # Process items
    for item in items:
        process(item)
    
    # Manual GC after batch
    gc.collect()
```


### Performance Targets

With proper optimization:

- **uvloop**: 2-4x throughput over default loop [web:9]
- **10K concurrent connections**: p99 latency ~8ms [web:9]
- **100K QPS**: achievable with uvloop + httpx + backpressure [web:16][web:19]

---

## Real-World Examples

### Example 1: Async Web Scraper

```python
import aiohttp
import asyncio

async def fetch_page(session, url):
    async with session.get(url) as resp:
        return await resp.text()

async def scrape_all(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_page(session, url) for url in urls]
        pages = await asyncio.gather(*tasks)
        return pages

urls = [
    'https://example.com/1',
    'https://example.com/2',
    'https://example.com/3',
]

htmls = asyncio.run(scrape_all(urls))
for html in htmls:
    print(f"Got {len(html)} bytes")
```


### Example 2: Chat Server

```python
import asyncio
from aiohttp import web

clients = set()

async def websocket_handler(request):
    ws = web.WebSocketResponse()
    await ws.prepare(request)
    
    clients.add(ws)
    print(f"Client connected. Total: {len(clients)}")
    
    try:
        while True:
            msg = await ws.receive()
            if msg.type == web.WSMsgType.TEXT:
                # Broadcast to all clients
                for client in clients:
                    await client.send_str(msg.data)
    finally:
        clients.remove(ws)
        print(f"Client disconnected. Total: {len(clients)}")

app = web.Application()
app.add_routes([web.get('/chat', websocket_handler)])
```


### Example 3: API Gateway

```python
import aiohttp
import asyncio
from aiohttp import web

UPSTREAM_URL = 'http://api.upstream.com'

async def proxy_request(request):
    async with aiohttp.ClientSession() as session:
        upstream_url = f"{UPSTREAM_URL}/{request.path}"
        
        async with session.request(
            request.method,
            upstream_url,
            data=request.body,
            headers=request.headers
        ) as resp:
            return web.Response(
                status=resp.status,
                body=await resp.read(),
                headers=resp.headers
            )

app = web.Application()
app.add_routes([web.get('/{path:.*}', proxy_request)])
```


### Example 4: UDP Monitoring System

```python
import asyncio

class MonitoringProtocol:
    def datagram_received(self, data, addr):
        # Parse metric from datagram
        metric = data.decode()
        print(f"{addr}: {metric}")
        # Could store in database, send to metrics system, etc.

async def monitoring_server():
    loop = asyncio.get_running_loop()
    transport, protocol = await loop.create_datagram_endpoint(
        MonitoringProtocol,
        local_addr=('0.0.0.0', 9999)
    )
    print("Monitoring server running on :9999")
    await asyncio.sleep(float('inf'))

asyncio.run(monitoring_server())
```


---

## Exercises

### Exercise 1: Basic TCP Echo Server

Create an async TCP echo server that:

1. Accepts connections on port 8888
2. Reads incoming data
3. Echoes it back to the client
4. Handles client disconnection gracefully

### Exercise 2: Concurrent File Downloader

Create an async downloader that:

1. Takes a list of URLs
2. Downloads all files concurrently
3. Saves each to a file with the URL's basename
4. Uses aiohttp with connection limiting (max 5 concurrent downloads)

### Exercise 3: WebSocket Chat Client

Create a WebSocket client that:

1. Connects to a WebSocket server
2. Sends user messages
3. Receives and displays messages from other users
4. Handles connection errors with retry logic

### Exercise 4: Connection Pool Manager

Implement a connection pool that:

1. Maintains max 10 persistent connections
2. Reclaims idle connections after 30 seconds
3. Uses exponential backoff on connection failures
4. Tracks pool statistics (active, idle, waiting)

### Exercise 5: Async Rate Limiter

Create a rate limiter that:

1. Limits requests to 100 per second
2. Uses a semaphore for backpressure
3. Queues requests that exceed the limit
4. Returns appropriate HTTP 429 responses

---

## Interview Questions

### Beginner Level

1. **What is the difference between blocking and non-blocking I/O?**
    - Blocking I/O waits for operation to complete; non-blocking yields to event loop
2. **Explain the purpose of `asyncio.run()`**
    - Creates event loop, runs coroutine, closes loop
3. **What does `await writer.drain()` do and when should you use it?**
    - Flow control; waits until write buffer drained. Use after `writer.write()` [web:4]
4. **How do you create multiple concurrent tasks?**
    - `asyncio.create_task(coroutine)` and `await asyncio.gather(*tasks)`

### Intermediate Level

5. **Explain the event loop's role in async networking**
    - Schedules tasks, waits for I/O readiness using selectors (epoll/select/kqueue)
6. **What is backpressure and how do you implement it in asyncio?**
    - Limiting concurrent requests to prevent overload. Use `asyncio.Semaphore` [web:9][web:13]
7. **How would you handle connection failures with retry logic?**
    - Exponential backoff: `await asyncio.sleep(2 ** attempt)` [web:9]
8. **What are the trade-offs of different pool sizes?**
    - Undersized: contention queues; Oversized: exhausts file descriptors/memory [web:9]

### Advanced Level

9. **Design a high-performance concurrent web server using Asyncio. How would you optimize for maximum throughput?**
    - Use uvloop (2-4x faster), one loop per core, semaphores for backpressure, zero-copy buffers [web:9][web:16]
10. **Explain the difference between `asyncio.create_task()` and `asyncio.gather()`**

- `create_task()`: schedules single task; `gather()`: waits for multiple tasks concurrently [web:6]

11. **How do you monitor event loop health and what indicates blocking?**

- Track loop lag; lag > 100ms indicates synchronous code blocking [web:9]

12. **Implement a producer-consumer pattern using Asyncio's Queue class**

- Use `asyncio.Queue()` with `put()`/`get()`, handle `CancelledError` gracefully [web:6]

13. **What are uvloop's performance advantages and when should you use it?**

- Cython + libuv implementation, 2-4x throughput for network I/O [web:9][web:16]

14. **How would you handle graceful shutdown with pending tasks?**

- Use `asyncio.shield()` for critical cleanup, preserve unprocessed work in queue [web:9]

15. **Design a system handling 100K QPS with asyncio**

- uvloop + httpx/httptools + backpressure (semaphores) + zero-copy IO + one loop per core [web:16][web:19]

---

## Summary

Async networking in Python transforms how you handle I/O-bound operations:


| Aspect | Blocking I/O | Async I/O |
| :-- | :-- | :-- |
| Threads | 1 per connection | 1 thread, thousands of connections |
| Memory | MB per thread | KB per connection |
| CPU | Context switching overhead | No switching overhead |
| Scalability | Limited (~1000s) | Massive (10K-100K+) |

**Core concepts:**

- **Event loop**: Schedules tasks, waits for I/O readiness
- **Coroutines**: `async def` functions that yield with `await`
- **Tasks**: `asyncio.create_task()` for concurrent execution
- **Streams**: `StreamReader`/`StreamWriter` for high-level network I/O

**Key libraries:**

- `asyncio`: Built-in async framework
- `aiohttp`: Async HTTP client/server [web:5]
- `uvloop`: 2-4x faster event loop [web:9]

**Performance optimization:**

- Use `uvloop` for throughput [web:9]
- Implement backpressure with `Semaphore` [web:9][web:13]
- Set explicit buffer limits to prevent memory issues [web:9]
- Monitor event loop lag (>100ms = blocking) [web:9]

Async networking is essential for modern Python applications handling high concurrency: APIs, web servers, real-time systems, and data pipelines at scale.

```
<span style="display:none">[^1_10][^1_11][^1_12][^1_13][^1_14][^1_15][^1_16][^1_17][^1_18][^1_19][^1_20][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://engineersofai.com/docs/python/python-production-engineering/module%201%20%E2%80%94%20python%20performance%20engineering/async-performance-patterns
[^1_2]: https://docs.python.org/3/library/asyncio-stream.html
[^1_3]: https://asyncudp.readthedocs.io
[^1_4]: https://labex.io/tutorials/python-how-to-manage-concurrent-network-connections-421306
[^1_5]: https://github.com/polyatail/aiosocketpool
[^1_6]: https://docs.aiohttp.org
[^1_7]: https://medium.com/@hadiyolworld007/python-at-100k-qps-asyncio-uvloop-zero-copy-io-33eaf31545b8
[^1_8]: https://www.geektak.com/blog/optimize-asyncio-for-high-throughput-python-services
[^1_9]: https://runebook.dev/en/docs/python/library/asyncio-stream/streamreader
[^1_10]: https://github.com/ftobia/aiohttp-websockets-example/blob/master/client.py
[^1_11]: https://www.scribd.com/document/906240848/Python-Developer-Questions-2
[^1_12]: https://www.linkedin.com/posts/sunfiresensei_python-asyncio-backenddevelopment-activity-7457755218026549248-TCww
[^1_13]: https://superfastpython.com/asyncio-streams/
[^1_14]: https://github.com/ftobia/aiohttp-websockets-example
[^1_15]: https://documentation.help/Python-3.5.1/asyncio-stream.html
[^1_16]: https://oneuptime.com/blog/post/2026-03-20-build-udp-echo-server-python/view
[^1_17]: https://python-oracledb.readthedocs.io/en/v2.1.2/user_guide/asyncio.html
[^1_18]: https://github.com/jsbronder/asyncio-dgram/blob/master/example.py
[^1_19]: https://medium.com/@2nick2patel2/async-python-at-100k-qps-f289957d8a0c
[^1_20]: https://docs.python.org/3/library/asyncio-protocol.html```

