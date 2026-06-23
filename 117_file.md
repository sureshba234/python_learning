<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Networking — Part 2: Socket Programming

## Table of Contents

1. [Socket Fundamentals](#socket-fundamentals)
    - [What is a Socket?](#what-is-a-socket)
    - [Socket Lifecycle](#socket-lifecycle)
2. [Python socket Module](#python-socket-module)
    - [Creating sockets](#creating-sockets)
    - [Binding](#binding)
    - [Listening](#listening)
    - [Accepting connections](#accepting-connections)
3. [TCP Sockets](#tcp-sockets)
    - [TCP Client](#tcp-client)
    - [TCP Server](#tcp-server)
    - [Multi-client Server](#multi-client-server)
4. [UDP Sockets](#udp-sockets)
    - [UDP Client](#udp-client)
    - [UDP Server](#udp-server)
5. [Blocking vs Non-blocking Sockets](#blocking-vs-non-blocking-sockets)
6. [Timeouts](#timeouts)
7. [Socket Options](#socket-options)
    - [SO_REUSEADDR](#so-reuseaddr)
    - [SO_KEEPALIVE](#so-keepalive)
8. [Data Transmission](#data-transmission)
    - [send()](#send)
    - [recv()](#recv)
    - [sendall()](#sendall)
9. [Error Handling](#error-handling)
10. [Practical Projects](#practical-projects)
    - [Chat Application](#chat-application)
    - [Echo Server](#echo-server)
    - [File Transfer System](#file-transfer-system)
11. [Exercises](#exercises)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)

***

## Socket Fundamentals

### What is a Socket?

A **socket** is an endpoint for communication between two machines in a network. It's a software construct that allows data to be sent and received across network protocols like TCP (Transmission Control Protocol) or UDP (User Datagram Protocol).

Think of a socket as a "door" in your computer that network data can pass through. Each socket is identified by:

- An IP address (which computer)
- A port number (which application/service on that computer)
- The protocol being used (TCP or UDP)

In Python, sockets are created using the `socket` module, which provides a low-level network interface based on the BSD sockets API .

### Socket Lifecycle

The socket lifecycle follows a predictable pattern:

1. **Creation**: Socket is created with `socket()`
2. **Binding** (servers): Socket is bound to an address/port with `bind()`
3. **Listening** (TCP servers): Socket starts listening for connections with `listen()`
4. **Accepting** (TCP servers): Socket accepts incoming connections with `accept()`
5. **Connecting** (clients): Client socket connects to server with `connect()`
6. **Data Transmission**: Data is sent/received using `send()`, `recv()`, `sendall()`
7. **Closure**: Socket is closed with `close()`
```python
# Visual representation of TCP socket lifecycle
# SERVER SIDE:
# socket() → bind() → listen() → accept() → [send()/recv()] → close()

# CLIENT SIDE:
# socket() → connect() → [send()/recv()] → close()
```


***

## Python socket Module

The `socket` module is Python's standard library for network communication, providing access to the BSD socket interface .

### Creating sockets

```python
import socket

# Create a TCP socket (stream socket)
tcp_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Create a UDP socket (datagram socket)
udp_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Common socket families and types:
# AF_INET: IPv4
# AF_INET6: IPv6
# AF_UNIX: Unix domain sockets
# SOCK_STREAM: TCP (stream-based)
# SOCK_DGRAM: UDP (datagram-based)
# SOCK_RAW: Raw sockets
```


### Binding

Binding attaches a socket to a specific IP address and port number:

```python
import socket

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind to all interfaces on port 5000
server_socket.bind(('0.0.0.0', 5000))

# Bind to specific IP
server_socket.bind(('192.168.1.100', 5000))

# Bind to localhost only
server_socket.bind(('localhost', 5000))

# Note: Only one socket can bind to a specific port at a time
# (unless SO_REUSEADDR is set)
```


### Listening

Listening is only for TCP sockets. It tells the socket to accept incoming connection requests:

```python
import socket

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(('0.0.0.0', 5000))

# Start listening with a backlog (max queued connections)
server_socket.listen(5)  # Up to 5 connections can queue

# The backlog parameter varies by OS:
# - Linux: maximum is often 128
# - Windows: typically smaller
```


### Accepting connections

`accept()` blocks until a client connects, then returns a new socket for that connection:

```python
import socket

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(('0.0.0.0', 5000))
server_socket.listen(5)

print("Server listening on port 5000...")

# Block until client connects
client_socket, client_address = server_socket.accept()

print(f"Connected by {client_address}")

# client_socket is now a new socket dedicated to this client
# server_socket continues listening for more connections
```


***

## TCP Sockets

TCP (Transmission Control Protocol) is connection-oriented, reliable, and ensures data arrives in order.

### TCP Client

```python
import socket

def tcp_client():
    # Create socket
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    # Connect to server
    server_address = ('localhost', 5000)
    client_socket.connect(server_address)
    
    try:
        # Send data
        message = "Hello, Server!"
        client_socket.sendall(message.encode('utf-8'))
        print(f"Sent: {message}")
        
        # Receive response
        data = client_socket.recv(1024)
        print(f"Received: {data.decode('utf-8')}")
        
    finally:
        # Close socket
        client_socket.close()

# Run the client
tcp_client()
```


### TCP Server

```python
import socket

def tcp_server():
    # Create socket
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    # Bind to address
    server_socket.bind(('0.0.0.0', 5000))
    
    # Start listening
    server_socket.listen(5)
    print("Server started, waiting for connections...")
    
    try:
        while True:
            # Accept client connection (blocks)
            client_socket, client_address = server_socket.accept()
            print(f"Connected by {client_address}")
            
            try:
                while True:
                    # Receive data from client
                    data = client_socket.recv(1024)
                    
                    if not data:
                        # Client disconnected
                        break
                    
                    message = data.decode('utf-8')
                    print(f"Received from {client_address}: {message}")
                    
                    # Send response
                    response = f"Echo: {message}"
                    client_socket.sendall(response.encode('utf-8'))
                    
            except Exception as e:
                print(f"Error with {client_address}: {e}")
            
            finally:
                client_socket.close()
                print(f"Disconnected {client_address}")
    
    finally:
        server_socket.close()

# Run the server
tcp_server()
```


### Multi-client Server

Handling multiple clients simultaneously requires threading or async approaches:

#### Threading Approach

```python
import socket
import threading

def handle_client(client_socket, client_address):
    """Handle a single client connection"""
    print(f"New connection from {client_address}")
    
    try:
        while True:
            data = client_socket.recv(1024)
            
            if not data:
                break
            
            message = data.decode('utf-8')
            print(f"{client_address}: {message}")
            
            # Echo response
            response = f"Server received: {message}"
            client_socket.sendall(response.encode('utf-8'))
    
    except Exception as e:
        print(f"Error with {client_address}: {e}")
    
    finally:
        client_socket.close()
        print(f"Closed connection from {client_address}")

def multi_client_server():
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind(('0.0.0.0', 5000))
    server_socket.listen(5)
    
    print("Multi-client server started...")
    
    try:
        while True:
            client_socket, client_address = server_socket.accept()
            
            # Create a new thread for each client
            thread = threading.Thread(
                target=handle_client,
                args=(client_socket, client_address)
            )
            thread.daemon = True  # Thread exits when main thread exits
            thread.start()
    
    finally:
        server_socket.close()

# Run multi-client server
multi_client_server()
```


#### Async Approach with `select`

```python
import socket
import select

def async_multi_client_server():
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind(('0.0.0.0', 5000))
    server_socket.listen(5)
    server_socket.setblocking(False)
    
    print("Async multi-client server started...")
    
    # List of sockets to monitor
    sockets = [server_socket]
    
    try:
        while True:
            # Wait for activity on any socket
            readable, _, _ = select.select(sockets, [], [])
            
            for sock in readable:
                if sock is server_socket:
                    # New connection
                    client_socket, client_address = server_socket.accept()
                    client_socket.setblocking(False)
                    sockets.append(client_socket)
                    print(f"New connection: {client_address}")
                
                else:
                    # Data from client
                    try:
                        data = sock.recv(1024)
                        
                        if not data:
                            # Client disconnected
                            sockets.remove(sock)
                            sock.close()
                            print("Client disconnected")
                            continue
                        
                        message = data.decode('utf-8')
                        print(f"Received: {message}")
                        
                        # Send response
                        response = f"Echo: {message}"
                        sock.sendall(response.encode('utf-8'))
                    
                    except Exception:
                        sockets.remove(sock)
                        sock.close()
    
    finally:
        for sock in sockets:
            sock.close()

# async_multi_client_server()
```


***

## UDP Sockets

UDP (User Datagram Protocol) is connectionless, faster, but unreliable (no guarantee of delivery or order).

### UDP Client

```python
import socket

def udp_client():
    # Create UDP socket
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    
    server_address = ('localhost', 5001)
    
    try:
        # Send data (UDP is connectionless, no connect needed)
        message = "Hello, UDP Server!"
        client_socket.sendto(message.encode('utf-8'), server_address)
        print(f"Sent: {message}")
        
        # Receive response
        data, addr = client_socket.recvfrom(1024)
        print(f"Received from {addr}: {data.decode('utf-8')}")
    
    finally:
        client_socket.close()

# udp_client()
```


### UDP Server

```python
import socket

def udp_server():
    # Create UDP socket
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    server_socket.bind(('0.0.0.0', 5001))
    
    print("UDP server started on port 5001...")
    
    try:
        while True:
            # Receive data (blocks until data arrives)
            data, client_address = server_socket.recvfrom(1024)
            
            message = data.decode('utf-8')
            print(f"Received from {client_address}: {message}")
            
            # Send response (need to specify destination)
            response = f"UDP Echo: {message}"
            server_socket.sendto(response.encode('utf-8'), client_address)
    
    finally:
        server_socket.close()

# udp_server()
```


### Key Differences: TCP vs UDP

| Feature | TCP | UDP |
| :-- | :-- | :-- |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable (guaranteed delivery) | Unreliable |
| Order | Ordered | No order guarantee |
| Speed | Slower | Faster |
| Use Case | Web, email, file transfer | Video streaming, gaming, DNS |
| Socket Type | `SOCK_STREAM` | `SOCK_DGRAM` |
| Methods | `connect()`, `accept()` | `sendto()`, `recvfrom()` |


***

## Blocking vs Non-blocking Sockets

### Blocking Sockets (Default)

By default, sockets are **blocking** - operations wait until complete:

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('localhost', 5000))
server.listen(5)

# This blocks until a client connects
client, addr = server.accept()  # Blocks here!

# This blocks until data is received
data = client.recv(1024)  # Blocks here!
```


### Non-blocking Sockets

Set socket to non-blocking mode - operations return immediately:

```python
import socket
import errno

# Create socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Set to non-blocking
client.setblocking(False)

# Or use settimeout for semi-blocking
client.settimeout(1.0)  # 1 second timeout

try:
    client.connect(('localhost', 5000))
except OSError as e:
    if e.errno == errno.EINPROGRESS:
        print("Connection in progress (non-blocking)")
    else:
        raise

# Non-blocking recv
try:
    data = client.recv(1024)
    print(f"Received: {data}")
except OSError as e:
    if e.errno == errno.EAGAIN or e.errno == errno.EWOULDBLOCK:
        print("No data available yet")
    else:
        raise
```


### Using `setblocking()` and `settimeout()`

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Set to blocking
sock.setblocking(True)

# Set to non-blocking
sock.setblocking(False)

# Set timeout (semi-blocking)
sock.settimeout(5.0)  # 5 seconds timeout

# Get current timeout
timeout = sock.gettimeout()
print(f"Current timeout: {timeout}")
```


***

## Timeouts

Timeouts prevent sockets from blocking indefinitely:

```python
import socket

def socket_with_timeout():
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    # Set timeout in seconds
    client.settimeout(3.0)  # 3 second timeout
    
    try:
        client.connect(('localhost', 5000))
        
        # This will timeout if no data within 3 seconds
        data = client.recv(1024)
        print(f"Received: {data}")
    
    except socket.timeout:
        print("Connection timed out!")
    
    except socket.error as e:
        print(f"Socket error: {e}")
    
    finally:
        client.close()

# socket_with_timeout()
```


### Timeout with Try-Except

```python
import socket

def robust_socket_with_timeout():
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(2.0)
    
    try:
        sock.connect(('localhost', 5000))
        
        while True:
            try:
                data = sock.recv(1024)
                if not data:
                    break
                print(f"Received: {data}")
            except socket.timeout:
                print("No data, continuing...")
                continue
    
    except socket.timeout:
        print("Connection timeout")
    
    except Exception as e:
        print(f"Error: {e}")
    
    finally:
        sock.close()
```


***

## Socket Options

Socket options control socket behavior using `setsockopt()` and `getsockopt()`:

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Set socket option
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

# Get socket option
value = sock.getsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR)
print(f"SO_REUSEADDR: {value}")
```


### SO_REUSEADDR

Allows a socket to bind to an address/port that's in `TIME_WAIT` state:

```python
import socket

def server_with_reuseaddr():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    # Enable SO_REUSEADDR
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    
    server.bind(('localhost', 5000))
    server.listen(5)
    
    print("Server with SO_REUSEADDR started")
    
    try:
        client, addr = server.accept()
        print(f"Connected: {addr}")
    finally:
        server.close()

# server_with_reuseaddr()
```

**When to use SO_REUSEADDR:**

- Quickly restarting a server after crash
- Developing/testing (frequent restarts)
- Avoiding "Address already in use" errors


### SO_KEEPALIVE

Enables TCP keepalive to detect dead connections:

```python
import socket

def server_with_keepalive():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(('localhost', 5000))
    server.listen(5)
    
    try:
        client, addr = server.accept()
        
        # Enable keepalive on client socket
        client.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)
        
        # On Linux, can configure keepalive parameters
        # TCP_KEEPIDLE: time before starting keepalive (seconds)
        # TCP_KEEPINTVL: interval between keepalive probes (seconds)
        # TCP_KEEPCNT: number of probes before declaring dead
        
        try:
            data = client.recv(1024)
            print(f"Received: {data}")
        finally:
            client.close()
    
    finally:
        server.close()

# server_with_keepalive()
```


***

## Data Transmission

### send()

Sends data, returns number of bytes sent:

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('localhost', 5000))

message = "Hello"
bytes_sent = sock.send(message.encode('utf-8'))
print(f"Sent {bytes_sent} bytes")
```

**Note:** `send()` may not send all data if buffer is full.

### recv()

Receives data, returns bytes object:

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('localhost', 5000))

# Receive up to 1024 bytes
data = sock.recv(1024)
print(f"Received: {data}")
print(f"Length: {len(data)} bytes")

# Empty data means connection closed
if not data:
    print("Connection closed by server")
```


### sendall()

Sends all data (guaranteed to send everything):

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('localhost', 5000))

message = "This is a longer message that should all be sent"
sock.sendall(message.encode('utf-8'))
print("All data sent")
```

**Comparison:**


| Method | Behavior | Returns |
| :-- | :-- | :-- |
| `send()` | May send partial data | Bytes sent |
| `sendall()` | Sends all data | None (or raises exception) |
| `recv()` | Receives up to buffer size | Received bytes |

### Complete Data Transmission Example

```python
import socket

def data_transmission_demo():
    # Server
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(('localhost', 5000))
    server.listen(5)
    
    print("Server waiting...")
    client, addr = server.accept()
    
    try:
        # Receive with recv()
        data = client.recv(1024)
        print(f"Server received: {data.decode()}")
        
        # Send with sendall()
        response = "Response from server"
        client.sendall(response.encode('utf-8'))
        
    finally:
        client.close()
        server.close()

# data_transmission_demo()
```


***

## Error Handling

Proper error handling is critical for robust network code:

```python
import socket
import errno

def robust_socket_example():
    try:
        # Create socket
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        
        # Set timeout
        sock.settimeout(5.0)
        
        # Connect
        try:
            sock.connect(('localhost', 5000))
        except socket.timeout:
            print("Connection timed out")
            return
        except socket.gaierror as e:
            print(f"Address error: {e}")
            return
        except ConnectionRefusedError:
            print("Connection refused - server not running")
            return
        
        # Send data
        try:
            sock.sendall("Hello".encode('utf-8'))
        except socket.error as e:
            print(f"Send error: {e}")
            return
        
        # Receive data
        try:
            data = sock.recv(1024)
            if data:
                print(f"Received: {data.decode()}")
            else:
                print("Connection closed by server")
        except socket.timeout:
            print("Receive timed out")
        except socket.error as e:
            print(f"Receive error: {e}")
    
    except socket.error as e:
        print(f"Socket creation error: {e}")
    
    finally:
        sock.close()
        print("Socket closed")

# robust_socket_example()
```


### Common Socket Errors

```python
import socket

error_examples = {
    "ConnectionRefusedError": "Server not running on specified port",
    "socket.timeout": "Operation timed out (set with settimeout())",
    "socket.gaierror": "Address resolution failed (bad hostname)",
    "OSError/EINPROGRESS": "Non-blocking connection in progress",
    "OSError/EAGAIN/EWOULDBLOCK": "No data available (non-blocking)",
    "BrokenPipeError": "Connection was closed unexpectedly",
}

print("Common Socket Errors:")
for error, description in error_examples.items():
    print(f"  {error}: {description}")
```


***

## Practical Projects

### Chat Application

A simple multi-client chat server with threading:

```python
import socket
import threading
import sys

class ChatServer:
    def __init__(self, host='0.0.0.0', port=5000):
        self.server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        self.server_socket.bind((host, port))
        self.server_socket.listen(5)
        self.clients = []
        print(f"Chat server started on {host}:{port}")
    
    def handle_client(self, client_socket, address):
        """Handle a single client"""
        self.clients.append(client_socket)
        print(f"{address} joined the chat")
        
        try:
            while True:
                data = client_socket.recv(1024)
                
                if not data:
                    break
                
                message = data.decode('utf-8')
                print(f"{address}: {message}")
                
                # Broadcast to all clients
                self.broadcast(message, address)
        
        except Exception as e:
            print(f"Error with {address}: {e}")
        
        finally:
            self.remove_client(client_socket, address)
    
    def broadcast(self, message, sender_address):
        """Send message to all clients"""
        for client in self.clients:
            try:
                full_message = f"{sender_address}: {message}"
                client.sendall(full_message.encode('utf-8'))
            except Exception:
                pass
    
    def remove_client(self, client_socket, address):
        """Remove client from list"""
        if client_socket in self.clients:
            self.clients.remove(client_socket)
            client_socket.close()
            print(f"{address} left the chat")
    
    def start(self):
        """Start accepting connections"""
        try:
            while True:
                client_socket, address = self.server_socket.accept()
                thread = threading.Thread(
                    target=self.handle_client,
                    args=(client_socket, address)
                )
                thread.daemon = True
                thread.start()
        finally:
            self.server_socket.close()

class ChatClient:
    def __init__(self, host='localhost', port=5000):
        self.client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.client_socket.settimeout(1.0)
        self.client_socket.connect((host, port))
        print(f"Connected to chat server at {host}:{port}")
    
    def run(self):
        """Run the chat client"""
        def receive_messages():
            while True:
                try:
                    data = self.client_socket.recv(1024)
                    if data:
                        print(data.decode('utf-8'))
                    else:
                        break
                except socket.timeout:
                    continue
                except Exception:
                    break
        
        # Start receiver thread
        receiver = threading.Thread(target=receive_messages)
        receiver.daemon = True
        receiver.start()
        
        # Send messages
        while True:
            try:
                message = input()
                if message.lower() == 'quit':
                    break
                self.client_socket.sendall(message.encode('utf-8'))
            except Exception:
                break
        
        self.client_socket.close()
        print("Disconnected from chat")

# Usage:
# Run server: ChatServer().start()
# Run clients: ChatClient().run()
```


### Echo Server

Simple server that echoes back any received data:

```python
import socket
import threading

class EchoServer:
    def __init__(self, host='0.0.0.0', port=5000):
        self.server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        self.server_socket.bind((host, port))
        self.server_socket.listen(5)
        print(f\Echo server running on {host}:{port}\)
    
    def handle_client(self, client_socket, address):
        """Echo back any data received"""
        try:
            while True:
                data = client_socket.recv(1024)
                
                if not data:
                    break
                
                # Echo back the same data
                client_socket.sendall(data)
        
        except Exception as e:
            print(f"Error with {address}: {e}")
        
        finally:
            client_socket.close()
            print(f"{address} disconnected")
    
    def start(self):
        try:
            while True:
                client_socket, address = self.server_socket.accept()
                thread = threading.Thread(
                    target=self.handle_client,
                    args=(client_socket, address)
                )
                thread.daemon = True
                thread.start()
        finally:
            self.server_socket.close()

class EchoClient:
    def __init__(self, host='localhost', port=5000):
        self.client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.client_socket.connect((host, port))
    
    def send_message(self, message):
        self.client_socket.sendall(message.encode('utf-8'))
        data = self.client_socket.recv(1024)
        return data.decode('utf-8')
    
    def close(self):
        self.client_socket.close()

# echo_server = EchoServer()
# echo_server.start()
```


### File Transfer System

Transfer files over TCP with progress indication:

```python
import socket
import os

FILE_TRANSFER_PORT = 5002

def transfer_file_server():
    """Server that receives and saves files"""
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(('0.0.0.0', FILE_TRANSFER_PORT))
    server.listen(5)
    
    print("File transfer server started...")
    
    try:
        while True:
            client, addr = server.accept()
            print(f"Connected by {addr}")
            
            try:
                # Receive filename
                filename = client.recv(1024).decode('utf-8')
                print(f"Receiving file: {filename}")
                
                # Receive file size
                file_size = int(client.recv(1024).decode('utf-8'))
                
                # Receive and save file
                received = 0
                with open(filename, 'wb') as f:
                    while received < file_size:
                        data = client.recv(1024)
                        if not data:
                            break
                        f.write(data)
                        received += len(data)
                        progress = (received / file_size) * 100
                        print(f"Progress: {progress:.1f}%")
                
                print(f"File saved: {filename} ({received} bytes)")
                
                # Send confirmation
                client.sendall("File received successfully".encode('utf-8'))
            
            except Exception as e:
                print(f"Error: {e}")
            
            finally:
                client.close()
    
    finally:
        server.close()

def transfer_file_client(filename, server_host='localhost'):
    """Client that sends files to server"""
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.settimeout(10.0)
    client.connect((server_host, FILE_TRANSFER_PORT))
    
    try:
        # Get file info
        file_size = os.path.getsize(filename)
        file_name = os.path.basename(filename)
        
        # Send filename
        client.sendall(file_name.encode('utf-8'))
        
        # Send file size
        client.sendall(str(file_size).encode('utf-8'))
        
        # Send file content
        with open(filename, 'rb') as f:
            sent = 0
            while sent < file_size:
                data = f.read(1024)
                if not data:
                    break
                client.sendall(data)
                sent += len(data)
                progress = (sent / file_size) * 100
                print(f"Progress: {progress:.1f}%")
        
        # Wait for confirmation
        response = client.recv(1024).decode('utf-8')
        print(f"Server response: {response}")
    
    except Exception as e:
        print(f"Error: {e}")
    
    finally:
        client.close()

# Usage:
# Server: transfer_file_server()
# Client: transfer_file_client('myfile.txt')
```


***

## Exercises

1. **Basic Echo Server**: Create a TCP echo server that echoes back any message it receives. Test it with a client.
2. **Multi-Protocol Server**: Create a server that supports both TCP and UDP on the same port number.
3. **Chat Room with Commands**: Enhance the chat application to support commands like `/quit`, `/list`, `/nick`.
4. **HTTP Client**: Build a simple HTTP client that can fetch web pages using raw sockets (without `requests` library).
5. **File Downloader**: Create a client-server system that downloads files from a server with checksum verification.
6. **Non-blocking Server**: Implement a server using `select()` that handles 100+ concurrent clients.
7. **Secure Socket**: Implement SSL/TLS encryption using `socket` and `ssl` modules.
8. **Ping Application**: Create a simple ping tool using raw sockets and ICMP packets.
9. **Port Scanner**: Build a TCP port scanner that checks which ports are open on a target host.
10. **DNS Resolver**: Create a DNS client that sends DNS queries over UDP and parses responses.

***

## Interview Questions

### Beginner Level

1. **What is a socket and what are its main components?**
    - Answer: A socket is an endpoint for network communication, consisting of an IP address, port number, and protocol (TCP/UDP).
2. **Difference between TCP and UDP?**
    - Answer: TCP is connection-oriented, reliable, ordered. UDP is connectionless, faster, unreliable.
3. **What does `bind()` do?**
    - Answer: Attaches a socket to a specific IP address and port number.
4. **When would you use `sendall()` instead of `send()`?**
    - Answer: When you need to guarantee all data is sent (not partial).

### Intermediate Level

5. **How do you handle multiple clients in a TCP server?**
    - Answer: Use threading, `select()`, or async frameworks like `asyncio`.
6. **What is `SO_REUSEADDR` and when would you use it?**
    - Answer: Allows binding to a port in TIME_WAIT state; useful for quick server restarts.
7. **Explain blocking vs non-blocking sockets.**
    - Answer: Blocking waits for operations to complete; non-blocking returns immediately.
8. **How do you set a timeout on a socket?**
    - Answer: Use `sock.settimeout(seconds)`.

### Advanced Level

9. **How would you implement a server that handles 10,000 concurrent connections?**
    - Answer: Use `asyncio`, epoll/kqueue (Linux/macOS), or event-driven architecture.
10. **What happens during the TCP three-way handshake?**
    - Answer: SYN → SYN-ACK → ACK (client sends SYN, server responds SYN-ACK, client sends ACK).
11. **How do you detect a dead connection?**
    - Answer: Use `SO_KEEPALIVE`, timeout on recv(), or application-level heartbeats.
12. **Explain the difference between `recv(1024)` and `recvall()`.**
    - Answer: `recv()` returns up to specified bytes; `recvall()` (from `socket.util`) reads until connection closed.

***

## Summary

Socket programming in Python provides low-level network communication capabilities through the `socket` module. Key takeaways:

- **TCP** (stream sockets) is reliable and connection-oriented, using `SOCK_STREAM`, `connect()`, `accept()`, `send()`, and `recv()`
- **UDP** (datagram sockets) is faster but unreliable, using `SOCK_DGRAM`, `sendto()`, and `recvfrom()`
- **Socket lifecycle**: create → bind → listen → accept → [send/recv] → close
- **Blocking sockets** wait for operations; **non-blocking sockets** return immediately
- **Timeouts** prevent indefinite blocking with `settimeout()`
- **Socket options** like `SO_REUSEADDR` and `SO_KEEPALIVE` control socket behavior
- **Error handling** is critical for robust network code
- **Multi-client servers** require threading, `select()`, or async approaches

Mastering socket programming enables building chat applications, file transfer systems, custom protocols, and understanding how networked applications work at their core.

