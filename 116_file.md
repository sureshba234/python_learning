<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Networking — Part 1: Fundamentals

```markdown
# Python Networking — Part 1: Fundamentals

> A comprehensive guide from beginner to advanced concepts, with practical Python examples for every topic.

---

## Table of Contents

1. [Introduction to Networking](#introduction-to-networking)
   - [What is Networking?](#what-is-networking)
   - [Why Networking Matters](#why-networking-matters)
   - [Client-Server Architecture](#client-server-architecture)
   - [Peer-to-Peer Architecture](#peer-to-peer-architecture)

2. [Network Models](#network-models)
   - [OSI Model](#osi-model)
     - [All 7 Layers](#all-7-layers)
     - [Functions of each layer](#functions-of-each-layer)
   - [TCP/IP Model](#tcpip-model)
     - [Layers](#layers)
     - [Relationship with OSI](#relationship-with-osi)

3. [Core Concepts](#core-concepts)
   - [IP Address](#ip-address)
   - [IPv4](#ipv4)
   - [IPv6](#ipv6)
   - [MAC Address](#mac-address)
   - [Port Numbers](#port-numbers)
   - [Protocols](#protocols)
   - [DNS](#dns)
   - [Routing](#routing)
   - [NAT](#nat)

4. [Transport Layer](#transport-layer)
   - [TCP](#tcp)
     - [Handshake](#handshake)
     - [Reliability](#reliability)
     - [Flow Control](#flow-control)
   - [UDP](#udp)
     - [Characteristics](#characteristics)
     - [Advantages](#advantages)
     - [Limitations](#limitations)

5. [Python Networking Overview](#python-networking-overview)
   - [Networking modules](#networking-modules)
   - [Common use cases](#common-use-cases)

6. [Practical Examples](#practical-examples)

7. [Exercises](#exercises)

8. [Interview Questions](#interview-questions)

9. [Summary](#summary)

---

## Introduction to Networking

### What is Networking?

**Networking** is the practice of connecting two or more computing devices together to share resources and exchange data. These connections can be physical (cables, fiber optics) or wireless (Wi-Fi, cellular).

```

ASCII Diagram: Basic Network
┌─────────┐     ┌─────────┐     ┌─────────┐
│  PC 1   │──── │ Switch  │──── │  PC 2   │
└─────────┘     └─────────┘     └─────────┘
│
│
┌─────────┐
│ Router  │
└─────────┘
│
┌─────────┐
│ Internet│
└─────────┘

```

In Python networking, we interact with these connections through sockets, protocols, and libraries to build applications that communicate across networks.

### Why Networking Matters

Networking is essential because:

| Aspect | Impact |
|--------|--------|
| **Resource Sharing** | Devices share files, printers, storage [web:1] |
| **Communication** | Email, messaging, video calls depend on networks [web:1] |
| **Cloud Computing** | All cloud services require network connectivity [web:2] |
| **Web Applications** | Every website request is a network operation [web:1] |
| **Distributed Systems** | Modern apps run across multiple servers [web:2] |

For Python developers, networking enables:
- Building web servers and APIs
- Creating client applications
- Implementing microservices
- Developing real-time applications
- Automating network operations

### Client-Server Architecture

**Client-Server** is the most common network architecture where:
- **Client**: Requests resources or services (browser, mobile app)
- **Server**: Provides resources or services (web server, database)

```

ASCII Diagram: Client-Server
┌──────────────┐         HTTP Request         ┌──────────────┐
│              │ ───────────────────────────> │              │
│   CLIENT     │                              │   SERVER     │
│  (Browser)   │ <──────────────────────────  │  (Web Server)│
│              │         HTTP Response        │              │
└──────────────┘                              └──────────────┘

```

**Key Characteristics:**
- Centralized management on server side
- Clients depend on server availability
- Easy to scale server resources
- Common in web applications, email, databases

**Python Example - Simple HTTP Client:**

```python
import requests

# Client making a request to server
response = requests.get('https://api.github.com')
print(f"Status: {response.status_code}")
print(f"Data: {response.json()}")
```

**Python Example - Simple HTTP Server:**

```python
from http.server import HTTPServer, BaseHTTPRequestHandler

class SimpleHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()
        self.wfile.write(b'Hello from Python Server!')

server = HTTPServer(('localhost', 8000), SimpleHandler)
print('Server running on http://localhost:8000')
server.serve_forever()
```


### Peer-to-Peer Architecture

**Peer-to-Peer (P2P)** is a decentralized architecture where:

- All nodes (peers) are equal
- Each peer can act as both client and server
- No central server required
- Resources distributed across all peers

```
ASCII Diagram: Peer-to-Peer
     ┌─────────┐
     │  Peer 1 │
     └────┬────┘
          │
    ┌─────┼─────┐
    │     │     │
┌─────────┐ ┌─────────┐ ┌─────────┐
│  Peer 2 │ │  Peer 3 │ │  Peer 4 │
└─────────┘ └─────────┘ └─────────┘
    │     │     │
    └─────┼─────┘
          │
     ┌────┴────┐
     │  Peer 5 │
     └─────────┘
```

**Key Characteristics:**

- Distributed and resilient
- No single point of failure
- Bandwidth shared among peers
- Used in: blockchain, file sharing (BitTorrent), VoIP

**Python Example - Simple P2P Chat:**

```python
import socket
import threading

class P2PNode:
    def __init__(self, port):
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.socket.bind(('localhost', port))
        self.socket.listen(5)
        self.peers = []
    
    def connect_to_peer(self, host, port):
        peer_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        peer_socket.connect((host, port))
        self.peers.append(peer_socket)
    
    def receive_messages(self):
        while True:
            client, addr = self.socket.accept()
            self.peers.append(client)
            threading.Thread(target=self.handle_client, args=(client,)).start()
    
    def handle_client(self, client):
        while True:
            message = client.recv(1024)
            if message:
                print(f"Received: {message.decode()}")

# Usage
node = P2PNode(9999)
threading.Thread(target=node.receive_messages).start()
node.connect_to_peer('localhost', 9998)
```


---

## Network Models

Network models are standardized frameworks that describe how data travels through a network. They provide a layered approach to network design.

### OSI Model

The **Open Systems Interconnection (OSI)** model is a 7-layer framework created by ISO in 1984. It defines how applications communicate over a network.

```
ASCII Diagram: OSI Model (Top to Bottom)
┌─────────────────────────────────┐
│  7. Application Layer           │ ← User interface, APIs
├─────────────────────────────────┤
│  6. Presentation Layer          │ ← Data formatting, encryption
├─────────────────────────────────┤
│  5. Session Layer               │ ← Connection management
├─────────────────────────────────┤
│  4. Transport Layer             │ ← TCP, UDP, reliability
├─────────────────────────────────┤
│  3. Network Layer               │ ← IP, routing, packets
├─────────────────────────────────┤
│  2. Data Link Layer             │ ← MAC, frames, switches
├─────────────────────────────────┤
│  1. Physical Layer              │ ← Cables, bits, hardware
└─────────────────────────────────┘
```


#### All 7 Layers

| Layer \# | Name | Protocol Examples | Data Unit |
| :-- | :-- | :-- | :-- |
| 7 | Application | HTTP, FTP, SMTP, DNS | Data |
| 6 | Presentation | SSL, TLS, JPEG, MPEG | Data |
| 5 | Session | SIP, RPC, NetBIOS | Data |
| 4 | Transport | TCP, UDP | Segments |
| 3 | Network | IP, ICMP, ARP | Packets |
| 2 | Data Link | Ethernet, WiFi, PPP | Frames |
| 1 | Physical | Cable, Fiber, WiFi bits | Bits |

#### Functions of each layer

**Layer 7: Application Layer**

- Provides network services to applications
- User interface and API interactions
- Identifies communication partners
- **Python**: `requests`, `http.client`, `urllib`

```python
# Application layer example - HTTP request
import requests
response = requests.get('https://api.example.com/data')
# This operates at Layer 7
```

**Layer 6: Presentation Layer**

- Data formatting and translation
- Encryption and decryption (SSL/TLS)
- Compression
- Character encoding

```python
# Presentation layer example - SSL/TLS
import ssl
context = ssl.create_default_context()
# Handles encryption at Layer 6
```

**Layer 5: Session Layer**

- Establishes, manages, and terminates sessions
- Synchronization points
- Dialogue control (simplex, half-duplex, full-duplex)

```python
# Session layer example - WebSocket session
import websockets
async with websockets.connect('ws://example.com') as ws:
    # Session maintained here
    await ws.send("Hello")
```

**Layer 4: Transport Layer**

- End-to-end communication
- Segmentation and reassembly
- Error correction
- Flow control
- **Protocols**: TCP, UDP

```python
# Transport layer example - TCP socket
import socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
# SOCK_STREAM = TCP at Layer 4
```

**Layer 3: Network Layer**

- Logical addressing (IP addresses)
- Routing between networks
- Packet forwarding
- Path determination

```python
# Network layer example - IP addressing
import socket
ip_address = socket.gethostbyname('example.com')
# IP address operates at Layer 3
```

**Layer 2: Data Link Layer**

- Physical addressing (MAC addresses)
- Frame creation and delivery
- Error detection (not correction)
- Access to physical medium
- **Devices**: Switches, bridges

```python
# Data Link layer example - MAC address
import subprocess
result = subprocess.run(['ipconfig', '/all'], capture_output=True)
# MAC address visible here, Layer 2
```

**Layer 1: Physical Layer**

- Physical transmission of bits
- Cable specifications
- Voltage levels
- Connector types
- **Devices**: Hubs, repeaters, cables

```python
# Physical layer - Python doesn't directly access
# This is hardware-level (cables, signals)
# Network cards and cables operate here
```


### TCP/IP Model

The **TCP/IP model** is the practical implementation used in real networks. It has 4 layers and is based on the Internet protocol suite.

#### Layers

| TCP/IP Layer | Corresponding OSI Layers | Protocols |
| :-- | :-- | :-- |
| **Application** | 7, 6, 5 | HTTP, FTP, SMTP, DNS, TCP |
| **Transport** | 4 | TCP, UDP |
| **Internet** | 3 | IP, ICMP, ARP |
| **Network Interface** | 2, 1 | Ethernet, WiFi, PPP |

```
ASCII Diagram: TCP/IP Model
┌─────────────────────────────────┐
│  Application Layer              │ ← HTTP, FTP, SMTP (OSI 7,6,5)
├─────────────────────────────────┤
│  Transport Layer                │ ← TCP, UDP (OSI 4)
├─────────────────────────────────┤
│  Internet Layer                 │ ← IP, ICMP (OSI 3)
├─────────────────────────────────┤
│  Network Interface Layer        │ ← Ethernet, WiFi (OSI 2,1)
└─────────────────────────────────┘
```


#### Relationship with OSI

| Aspect | OSI Model | TCP/IP Model |
| :-- | :-- | :-- |
| **Layers** | 7 layers | 4 layers |
| **Approach** | Theoretical framework | Practical implementation |
| **Usage** | Educational, reference | Real-world networks |
| **Development** | Created before protocols | Protocols created first |
| **Session/Presentation** | Separate layers (5, 6) | Combined into Application |
| **Physical/Data Link** | Separate layers (1, 2) | Combined into Network Interface |

**Key Differences:**

1. **OSI is theoretical**: Designed as a standard before protocols existed
2. **TCP/IP is practical**: Developed from actual Internet protocols
3. **Layer consolidation**: TCP/IP merges OSI layers 5-6 into Application, and 1-2 into Network Interface
4. **Industry adoption**: TCP/IP is what's actually used; OSI is for understanding
```python
# Python operates primarily at TCP/IP Application & Transport layers
import requests      # Application layer (HTTP)
import socket        # Transport layer (TCP/UDP)
import urllib.request  # Application layer
```


---

## Core Concepts

### IP Address

An **IP (Internet Protocol) Address** is a unique numerical identifier assigned to each device on a network. It enables devices to locate and communicate with each other.

**Key Properties:**

- Unique within its network scope
- Logical address (can change)
- Two main versions: IPv4 and IPv6
- Format: Number-based (IPv4) or Hexadecimal (IPv6)

```python
# Getting IP address in Python
import socket

# Get local IP
local_ip = socket.gethostbyname(socket.gethostname())
print(f"Local IP: {local_ip}")

# Get IP from hostname
ip = socket.gethostbyname('google.com')
print(f"Google IP: {ip}")
```


### IPv4

**IPv4 (Internet Protocol version 4)** is the most widely used IP version.

**Characteristics:**

- **32-bit address** (4 bytes)
- **Format**: Four decimal numbers separated by dots
- **Range**: 0.0.0.0 to 255.255.255.255
- **Total addresses**: ~4.3 billion (2³²)
- **Example**: `192.168.1.1`

```
ASCII Diagram: IPv4 Address Structure
┌──────┬──────┬──────┬──────┐
│ 192  │ 168  │  1   │  1   │
├──────┼──────┼──────┼──────┤
│ 8 bit│ 8 bit│ 8 bit│ 8 bit│  = 32 bits total
└──────┴──────┴──────┴──────┘
  Byte 1  Byte 2  Byte 3  Byte 4
```

**IPv4 Address Types:**


| Type | Range | Purpose |
| :-- | :-- | :-- |
| **Public** | Any (except reserved) | Internet-facing devices |
| **Private** | See below | Internal networks |
| **Loopback** | 127.0.0.0/8 | Local machine (localhost) |
| **Multicast** | 224.0.0.0/4 | Group communication |
| **Reserved** | 240.0.0.0/4 | Future use |

**Private IPv4 Ranges:**

- `10.0.0.0` – `10.255.255.255` (10.0.0.0/8)
- `172.16.0.0` – `172.31.255.255` (172.16.0.0/12)
- `192.168.0.0` – `192.168.255.255` (192.168.0.0/16)

```python
# IPv4 validation in Python
import ipaddress

def is_valid_ipv4(ip_string):
    try:
        ip = ipaddress.IPv4Address(ip_string)
        return True
    except ipaddress.AddressValueError:
        return False

# Check address type
ip = ipaddress.IPv4Address('192.168.1.1')
print(f"Is private: {ip.is_private}")  # True
print(f"Is loopback: {ip.is_loopback}")  # False

# Get network information
network = ipaddress.IPv4Network('192.168.1.0/24')
print(f"Network: {network}")
print(f"First IP: {network}")
print(f"Last IP: {network[-1]}")
print(f"Total IPs: {network.num_addresses}")
```

**IPv4 Header Structure:**

```
┌─────────────────────────────────────────────────────────────┐
│  Version (4) │ Header Length │ TTL │ Protocol │ Checksum   │
├─────────────────────────────────────────────────────────────┤
│          Source IP Address (32 bits)                        │
├─────────────────────────────────────────────────────────────┤
│          Destination IP Address (32 bits)                   │
├─────────────────────────────────────────────────────────────┤
│          Options (if any) + Data                            │
└─────────────────────────────────────────────────────────────┘
```


### IPv6

**IPv6 (Internet Protocol version 6)** is the successor to IPv4, designed to solve address exhaustion.

**Characteristics:**

- **128-bit address** (16 bytes)
- **Format**: Eight groups of four hexadecimal digits, separated by colon
- **Range**: 0:0:0:0:0:0:0:0 to ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff
- **Total addresses**: ~3.4 × 10³⁸ (2¹²⁸)
- **Example**: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`

```
ASCII Diagram: IPv6 Address Structure
┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│ 2001 │ 0db8 │ 85a3 │ 0000 │ 0000 │ 8a2e │ 0370 │ 7334 │
├──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤
│ 16 bit│16 bit│16 bit│16 bit│16 bit│16 bit│16 bit│16 bit│ = 128 bits
└──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
```

**IPv6 Address Simplification:**

1. Remove leading zeros: `0db8` → `db8`
2. Replace consecutive zeros with `::`: `0000:0000` → `::`

**Examples:**

- Full: `2001:0db8:0000:0000:0000:0000:1428:57ab`
- Simplified: `2001:db8::1428:57ab`

**IPv6 Address Types:**


| Type | Prefix | Purpose |
| :-- | :-- | :-- |
| **Global Unicast** | 2000::/3 | Public Internet |
| **Unique Local** | fc00::/7 | Private networks |
| **Loopback** | ::1 | Local machine |
| **Unspecified** | :: | No address |
| **Multicast** | ff00::/8 | Group communication |

```python
# IPv6 in Python
import ipaddress

# Validate IPv6
def is_valid_ipv6(ip_string):
    try:
        ip = ipaddress.IPv6Address(ip_string)
        return True
    except ipaddress.AddressValueError:
        return False

# IPv6 operations
ip = ipaddress.IPv6Address('2001:db8::1428:57ab')
print(f"Compressed: {ip.compressed}")  # 2001:db8::1428:57ab
print(f"Is private: {ip.is_private}")

# IPv6 network
network = ipaddress.IPv6Network('2001:db8::/32')
print(f"Network: {network}")
print(f"First IP: {network}")

# Compare IPv4 and IPv6
ipv4 = ipaddress.IPv4Address('192.168.1.1')
ipv6 = ipaddress.IPv6Address('2001:db8::1')
print(f"IPv4 bits: {ipv4.bit_length()}")  # 32
print(f"IPv6 bits: {ipv6.bit_length()}")  # 128
```

**Why IPv6 Matters:**

- IPv4 addresses exhausted (since 2011)
- No need for NAT (every device can have public IP)
- Simplified header format
- Built-in security (IPsec)
- Better support for mobile devices


### MAC Address

A **MAC (Media Access Control) Address** is a unique identifier assigned to network hardware by the manufacturer.

**Characteristics:**

- **48-bit address** (6 bytes)
- **Format**: Six pairs of hexadecimal digits, separated by hyphen or colon
- **Example**: `00:1A:2B:3C:4D:5E` or `00-1A-2B-3C-4D-5E`
- **Physical address** (typically doesn't change)
- **Unique globally** (should be, due to manufacturer assignment)

```
ASCII Diagram: MAC Address Structure
┌──────┬──────┬──────┬──────┬──────┬──────┐
│ 00   │ 1A   │ 2B   │ 3C   │ 4D   │ 5E   │
├──────┼──────┼──────┼──────┼──────┼──────┤
│Manufacturer ID (24 bits) │  Device ID (24 bits) │
└──────────────────────────┴──────────────────────┘
        OUI (Organizationally Unique ID)
```

**MAC Address Parts:**

- **OUI (First 3 bytes)**: Manufacturer identifier
- **Device ID (Last 3 bytes)**: Unique device number

```python
# Getting MAC address in Python
import uuid
import socket

# Method 1: Using uuid (simplest)
mac_num = uuid.uuid1().int >> 24
mac_address = ':'.join([f'{mac_num:012x}'][:-2])
print(f"MAC: {mac_address}")

# Method 2: Using socket (more accurate)
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.connect(("8.8.8.8", 80))
# Note: socket doesn't directly give MAC, need other methods

# Method 3: Using netifaces (Linux) or ifaddr (cross-platform)
# pip install netifaces
try:
    import netifaces
    mac = netifaces.ifaddrs('eth0').addr
    print(f"eth0 MAC: {mac}")
except ImportError:
    print("netifaces not installed")

# Method 4: Using subprocess (universal)
import subprocess
result = subprocess.run(
    ['ipconfig', '/all'] if socket.platform == 'win32' else ['ifconfig'],
    capture_output=True, text=True
)
# Parse MAC from output
```

**MAC vs IP Address Comparison:**


| Aspect | MAC Address | IP Address |
| :-- | :-- | :-- |
| **Length** | 48 bits (6 bytes) | 32 bits (IPv4) or 128 bits (IPv6) |
| **Type** | Physical address | Logical address |
| **Changeability** | Fixed (usually) | Can change |
| **Scope** | Local network only | Global (with routing) |
| **Layer** | Data Link (Layer 2) | Network (Layer 3) |
| **Purpose** | Device identification | Network location |
| **Format** | Hexadecimal | Decimal (IPv4) / Hex (IPv6) |

### Port Numbers

**Port numbers** are 16-bit identifiers that distinguish different services or applications on a single device.

**Characteristics:**

- **Range**: 0 to 65535 (2¹⁶)
- **Purpose**: Multiplexing multiple services on one IP
- **Format**: IP address + Port = Socket address

```
ASCII Diagram: Socket Address
┌──────────────────┐  ┌────────┐
│  IP Address      │  │ Port   │
│  192.168.1.1     │  │  80    │
└──────────────────┘  └────────┘
       │                    │
       └──── Socket ────────┘
   (192.168.1.1:80)
```

**Port Number Categories:**


| Range | Name | Purpose |
| :-- | :-- | :-- |
| 0–1023 | **Well-Known** | System services (HTTP, FTP, SMTP) |
| 1024–49151 | **Registered** | User applications |
| 49152–65535 | **Dynamic/Private** | Temporary/ephemeral ports |

**Common Port Numbers:**


| Port | Protocol | Service |
| :-- | :-- | :-- |
| 20 | TCP | FTP (data) |
| 21 | TCP | FTP (control) |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 8000 | TCP | Alternative HTTP |
| 8080 | TCP | HTTP Proxy |

```python
# Port operations in Python
import socket

# Check if port is open
def is_port_open(host, port):
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(1)
    result = sock.connect_ex((host, port))
    sock.close()
    return result == 0

# Test common ports
ports_to_check = 
for port in ports_to_check:
    status = is_port_open('google.com', port)
    print(f"Port {port}: {'Open' if status else 'Closed'}")

# Create socket with specific port
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('localhost', 8000))  # Bind to port 8000
server.listen(5)
print(f"Server listening on port 8000")

# Get port from service name
import service
try:
    port = socket.getservbyname('http')  # Returns 80
    print(f"HTTP port: {port}")
except:
    print("Service not found")
```


### Protocols

A **protocol** is a standardized set of rules that defines how data is transmitted, formatted, and interpreted across a network.

**Key Elements of Protocols:**

- **Syntax**: Data format and structure
- **Semantics**: Meaning of each data section
- **Timing**: When and how fast to send

**Protocol Layers (TCP/IP):**

```
ASCII Diagram: Protocol Stack
┌─────────────────────────────────┐
│  Application: HTTP, FTP, SMTP   │
├─────────────────────────────────┤
│  Transport: TCP, UDP            │
├─────────────────────────────────┤
│  Internet: IP, ICMP             │
├─────────────────────────────────┤
│  Network Interface: Ethernet    │
└─────────────────────────────────┘
```

**Major Protocol Categories:**


| Category | Protocols | Purpose |
| :-- | :-- | :-- |
| **Application** | HTTP, HTTPS, FTP, SMTP, DNS, SSH | User-facing services |
| **Transport** | TCP, UDP | Data delivery |
| **Network** | IP, ICMP, ARP | Routing and addressing |
| **Security** | TLS, SSL, IPsec | Encryption and authentication |

**Python Protocol Examples:**

```python
# HTTP Protocol
import requests
response = requests.get('https://api.example.com')
# Uses HTTP protocol (Application layer)

# FTP Protocol
import ftplib
ftp = ftplib.FTP('ftp.example.com')
ftp.login('user', 'password')
ftp.get('file.txt')
# Uses FTP protocol

# SMTP Protocol (Email)
import smtplib
server = smtplib.SMTP('smtp.example.com', 587)
server.sendmail('from@example.com', 'to@example.com', 'Message')
# Uses SMTP protocol

# DNS Protocol
import dns.resolver
answers = dns.resolver.resolve('example.com', 'A')
# Uses DNS protocol

# SSH Protocol
import paramiko
ssh = paramiko.SSHClient()
ssh.connect('host.com', username='user', password='pass')
# Uses SSH protocol
```


### DNS

**DNS (Domain Name System)** is the phonebook of the Internet. It translates human-readable domain names into IP addresses.

**Why DNS Exists:**

- Humans remember names better than numbers
- `google.com` vs `142.250.184.100`
- Allows IP changes without affecting users
- Supports multiple IPs for scalability

```
ASCII Diagram: DNS Resolution Process
┌──────────┐     1. Query      ┌──────────┐
│   User   │ ────────────────> │  Browser │
│  Wants   │                   └──────────┘
│ google.com│
└──────────┘       2. Check cache
                      │
                      ├─ Cached? → Return IP
                      │
                      └─ Not cached?
                          │
                          ▼
                     ┌──────────┐
                     │ DNS      │
                     │ Resolver │
                     └──────────┘
                          │
                          ▼
                     ┌──────────┐
                     │ Root     │
                     │ Server   │ (.com)
                     └──────────┘
                          │
                          ▼
                     ┌──────────┐
                     │ TLD      │
                     │ Server   │ (google.com)
                     └──────────┘
                          │
                          ▼
                     ┌──────────┐
                     │ Author.  │
                     │ Server   │ (142.250.184.100)
                     └──────────┘
                          │
                          ▼
                     ┌──────────┐
                     │ Return   │
                     │ IP to    │
                     │ User     │
                     └──────────┘
```

**DNS Record Types:**


| Type | Purpose | Example |
| :-- | :-- | :-- |
| **A** | IPv4 address | google.com → 142.250.184.100 |
| **AAAA** | IPv6 address | google.com → 2607:f8b0:4004:800::200e |
| **CNAME** | Alias | mail.google.com → google.com |
| **MX** | Mail server | google.com → mx.google.com |
| **NS** | Name server | google.com → ns1.google.com |
| **TXT** | Text info | SPF, verification |

```python
# DNS in Python
import dns.resolver

# Resolve domain to IP
resolver = dns.resolver.Resolver()
answers = resolver.resolve('google.com', 'A')
for rdata in answers:
    print(f"IP: {rdata.ipv4address}")

# Resolve to IPv6
answers = resolver.resolve('google.com', 'AAAA')
for rdata in answers:
    print(f"IPv6: {rdata.ipv6address}")

# Get mail servers
answers = resolver.resolve('google.com', 'MX')
for rdata in answers:
    print(f"Mail Server: {rdata.exchange}")

# Using socket module (simpler)
import socket
ip = socket.gethostbyname('google.com')
print(f"IP: {ip}")

# Get all address info
info = socket.getaddrinfo('google.com', 80)
for addr in info:
    print(f"Family: {addr}, Type: {addr}, IP: {addr}")
```

**DNS Hierarchy:**

```
┌─────────────────────────────────────────┐
│              Root (.)                   │
├─────────────────────────────────────────┤
│        TLD Servers (.com, .org)         │
├─────────────────────────────────────────┤
│     Authoritative Servers (google.com)  │
├─────────────────────────────────────────┤
│            Local Resolver               │
└─────────────────────────────────────────┘
```


### Routing

**Routing** is the process of selecting the best path for data packets to travel from source to destination across networks.

**Key Concepts:**

- **Router**: Device that forwards packets between networks
- **Route**: Path taken by packets
- **Routing Table**: Map of network paths
- **Default Gateway**: Router for unknown destinations

```
ASCII Diagram: Routing Process
┌──────────┐     Network A     ┌──────────┐     Network B     ┌──────────┐
│  Source  │ ────────────────> │  Router  │ ────────────────> │ Destination│
│  PC      │    (192.168.1.0)  │          │    (10.0.0.0)     │  Server  │
└──────────┘                   └──────────┘                   └──────────┘
       │                            │                            │
       │ Packet:                    │ Packet:                    │
       │ Src: 192.168.1.10          │ Src: 192.168.1.10          │
       │ Dst: 10.0.0.50             │ Dst: 10.0.0.50             │
       └────────────────────────────┴────────────────────────────┘
```

**Routing Table Example:**

```
┌─────────────────┬─────────────────┬─────────────────┐
│    Destination  │     Gateway     │     Interface   │
├─────────────────┼─────────────────┼─────────────────┤
│    0.0.0.0/0    │   192.168.1.1   │   192.168.1.10  │  ← Default
│    192.168.1.0/24│  192.168.1.10  │   192.168.1.10  │  ← Local
│    10.0.0.0/8    │   192.168.1.1   │   192.168.1.10  │  ← Remote
└─────────────────┴─────────────────┴─────────────────┘
```

**Routing Types:**


| Type | Description | Example |
| :-- | :-- | :-- |
| **Static** | Manually configured | Hardcoded routes |
| **Dynamic** | Automatically learned | RIP, OSPF, BGP |
| **Direct** | Same network | No router needed |
| **Indirect** | Different network | Via router |

```python
# Routing in Python
import socket

# Get routing information (Linux)
import subprocess
result = subprocess.run(['netstat', '-rn'], capture_output=True, text=True)
print("Routing Table:")
print(result.stdout)

# Get default gateway
import platform
if platform.system() == 'Windows':
    result = subprocess.run(['ipconfig'], capture_output=True, text=True)
else:
    result = subprocess.run(['ip', 'route', 'show'], capture_output=True, text=True)

# Check if host is reachable (traces route conceptually)
import os
result = os.system('ping -c 1 google.com')
print(f"Ping result: {result}")

# Using scapy for advanced routing (pip install scapy)
try:
    from scapy.all import IP, ICMP, sr
    packet = IP(dst='google.com')/ICMP()
    response = sr(packet, timeout=2)
    for sent, received in response:
        print(f"Route via: {received[IP].src}")
except ImportError:
    print("scapy not installed")
```

**Routing Algorithms:**

1. **Distance Vector** (RIP): Best path based on hop count
2. **Link State** (OSPF): Best path based on bandwidth/delay
3. **Path Vector** (BGP): Best path based on policies

### NAT

**NAT (Network Address Translation)** allows multiple devices on a private network to share a single public IP address.

**Why NAT Exists:**

- IPv4 address shortage
- Security (hides internal network)
- Cost savings (one public IP for many devices)
- Flexibility in internal IP assignment

```
ASCII Diagram: NAT Process
┌─────────────────────────────────────────────────────────────┐
│                    Private Network                          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│  │  PC 1   │  │  PC 2   │  │  PC 3   │                     │
│  │192.168.1│  │192.168.1│  │192.168.1│                     │
│  │    .10  │  │    .11  │  │    .12  │                     │
│  └────┬────┘  └────┬────┘  └────┬────┘                     │
│       │            │            │                           │
│       └────────────┴────────────┘                           │
│                      │                                       │
│                      ▼                                       │
│              ┌──────────────┐                                │
│              │     NAT      │                                │
│              │   Router     │                                │
│              │              │                                │
│              │ Private:     │                                │
│              │192.168.1.1   │                                │
│              │              │                                │
│              │ Public:      │                                │
│              │ 203.0.113.5  │                                │
│              └──────┬───────┘                                │
│                     │                                        │
└─────────────────────┼────────────────────────────────────────┘
                      │
                      ▼
              ┌──────────────┐
              │    Internet  │
              │  (Public)    │
              └──────────────┘

NAT Translation Table:
┌──────────────┬──────┬──────────────┬──────┐
│ Private IP   │ Port │ Public IP    │ Port │
├──────────────┼──────┼──────────────┼──────┤
│ 192.168.1.10 │ 5000 │ 203.0.113.5  │ 6000 │
│ 192.168.1.11 │ 5000 │ 203.0.113.5  │ 6001 │
│ 192.168.1.12 │ 5000 │ 203.0.113.5  │ 6002 │
└──────────────┴──────┴──────────────┴──────┘
```

**NAT Types:**


| Type | Description | Use Case |
| :-- | :-- | :-- |
| **Static NAT** | One-to-one mapping | Servers needing public access |
| **Dynamic NAT** | Pool of public IPs | Temporary mappings |
| **PAT (NAT Overload)** | Many-to-one with ports | Most common (home routers) |

**NAT Process:**

1. **Outgoing**: Private IP → Public IP (source address changed)
2. **Incoming**: Public IP → Private IP (destination address changed)
3. **Translation Table**: Maps private↔public connections
```python
# NAT detection in Python
import socket

# Check if we're behind NAT
def is_behind_nat():
    # Get local IP
    local_ip = socket.gethostbyname(socket.gethostname())
    
    # Check if private IP
    import ipaddress
    ip = ipaddress.IPv4Address(local_ip)
    
    return ip.is_private

if is_behind_nat():
    print("You are behind NAT (private IP)")
else:
    print("You have a public IP")

# Get external IP (behind NAT)
import requests
try:
    external_ip = requests.get('https://api.ipify.org?format=text').text
    print(f"External IP: {external_ip}")
except:
    print("Could not get external IP")

# Port forwarding simulation (advanced)
from socketserver import TCPServer, StreamRequestHandler

class NATHandler(StreamRequestHandler):
    def handle(self):
        # Simulate NAT translation
        print(f"Connection from: {self.client_address}")
        self.wfile.write(b"Response through NAT")

# Server behind NAT would use port forwarding
server = TCPServer(('0.0.0.0', 8080), NATHandler)
print("Server on port 8080 (would be forwarded via NAT)")
```

**NAT Limitations:**

- Breaks some protocols (need NAT traversal)
- Adds latency
- Complicates peer-to-peer connections
- Not needed with IPv6 (every device gets public IP)

**NAT Traversal Techniques:**

- **STUN**: discovers public IP/port
- **TURN**: relays data through server
- **ICE**: combines STUN + TURN

---

## Transport Layer

The Transport Layer (Layer 4) provides end-to-end communication between applications. It handles data segmentation, reliability, and flow control.

### TCP

**TCP (Transmission Control Protocol)** is a connection-oriented, reliable protocol for data transmission.

```
ASCII Diagram: TCP Header
┌─────────────────────────────────────────────────────────────┐
│  Source Port (16) │ Destination Port (16)                  │
├─────────────────────────────────────────────────────────────┤
│          Sequence Number (32 bits)                          │
├─────────────────────────────────────────────────────────────┤
│          Acknowledgment Number (32 bits)                    │
├─────────────────────────────────────────────────────────────┤
│ Data│   │U│A│P│R│S│F│ │          Window (16)                │
│Off│Res│R│C│S│T│Y│N│ │                                         │
├─────────────────────────────────────────────────────────────┤
│          Checksum (16) │  Urgent Pointer (16)               │
├─────────────────────────────────────────────────────────────┤
│          Options (variable) │  Data                          │
└─────────────────────────────────────────────────────────────┘
```


#### Handshake

**TCP 3-Way Handshake** establishes a connection before data transfer:

```
ASCII Diagram: TCP 3-Way Handshake
Client                          Server
  │                               │
  │     1. SYN (seq=x)            │
  │ ───────────────────────────>  │
  │                               │
  │     2. SYN-ACK (seq=y, ack=x+1)│
  │ <───────────────────────────  │
  │                               │
  │     3. ACK (seq=x+1, ack=y+1) │
  │ ───────────────────────────>  │
  │                               │
  │    CONNECTION ESTABLISHED     │
  │ <───────────────────────────  │
  │         Data Transfer         │
  │                               │
```

**Step-by-Step:**

1. **SYN**: Client sends synchronization packet with sequence number `x`
2. **SYN-ACK**: Server acknowledges and sends its sequence number `y`
3. **ACK**: Client acknowledges server's SYN
```python
# TCP Handshake in Python (using socket)
import socket

# Client side
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
# This automatically performs 3-way handshake
client.connect(('google.com', 80))
print("Connection established (handshake complete)")

# Server side
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('localhost', 8000))
server.listen(1)
print("Server listening (waiting for SYN)")

client_conn, addr = server.accept()
print(f"Connection accepted from {addr} (handshake complete)")

# Close connection (4-way termination)
client_conn.close()
server.close()
```

**TCP Connection Termination (4-way):**

1. FIN from one side
2. ACK from other side
3. FIN from other side
4. ACK from original side

#### Reliability

**TCP Reliability Features:**


| Feature | Purpose |
| :-- | :-- |
| **Sequence Numbers** | Track packet order |
| **Acknowledgments** | Confirm receipt |
| **Checksums** | Detect data corruption |
| **Retransmission** | Resend lost packets |
| **Timeouts** | Detect missing ACKs |

```
ASCII Diagram: TCP Reliability Mechanism
Sender                          Receiver
  │                               │
  │  Packet 1 (seq=1)             │
  │ ───────────────────────────>  │
  │                               │
  │  ACK 2 (ack received)         │
  │ <───────────────────────────  │
  │                               │
  │  Packet 2 (seq=2)             │
  │ ───────────────────────────>  │
  │                               │
  │  [NO ACK - Lost]              │
  │                               │
  │  [Timeout]                    │
  │                               │
  │  Packet 2 (seq=2) [RETRY]     │
  │ ───────────────────────────>  │
  │                               │
  │  ACK 3 (ack received)         │
  │ <───────────────────────────  │
  │                               │
```

```python
# TCP Reliability demonstration
import socket

# Create reliable TCP connection
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.settimeout(5)  # Timeout for reliability

try:
    sock.connect(('google.com', 80))
    
    # Send data
    request = b"GET / HTTP/1.1\r\nHost: google.com\r\n\r\n"
    sock.sendall(request)
    
    # Receive response (reliable - guaranteed order)
    response = sock.recv(4096)
    print(f"Received {len(response)} bytes reliably")
    print(response[:100])
    
finally:
    sock.close()
```


#### Flow Control

**TCP Flow Control** prevents sender from overwhelming receiver:


| Mechanism | Description |
| :-- | :-- |
| **Sliding Window** | Dynamic buffer size adjustment |
| **Window Size** | Field in TCP header indicates available buffer |
| **Backpressure** | Receiver tells sender to slow down |

```
ASCII Diagram: TCP Sliding Window
Sender Buffer                    Receiver Buffer
┌─────────────────┐              ┌─────────────────┐
│  │              │                 │
│    ▲    │       │              │   Processed     │
│    │    ▼       │              │        │
│  Sent │  Wait   │              │                 │
│       │         │              │   Window: 5     │
└───────┴─────────┘              └─────────────────┘
        │
        ▼
  Window Size = 5
  (Receiver can accept 5 more)
```

```python
# TCP Flow Control in Python
import socket

# Set socket options for flow control
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Set receive buffer size
sock.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, 65536)

# Set send buffer size
sock.setsockopt(socket.SOL_SOCKET, socket.SO_SNDBUF, 65536)

# Set timeout (flow control aspect)
sock.settimeout(10)

sock.connect(('google.com', 80))
sock.sendall(b"GET / HTTP/1.1\r\nHost: google.com\r\n\r\n")

# Receive with flow control (chunked)
while True:
    data = sock.recv(1024)  # Receives up to 1024 bytes
    if not data:
        break
    print(f"Received chunk: {len(data)} bytes")

sock.close()
```

**TCP vs UDP Summary:**


| Aspect | TCP | UDP |
| :-- | :-- | :-- |
| **Connection** | Connection-oriented | Connectionless |
| **Reliability** | Reliable | Unreliable |
| **Ordering** | Ordered | Unordered |
| **Speed** | Slower | Faster |
| **Header Size** | 20-60 bytes | 8 bytes |
| **Use Cases** | Web, email, files | Video, gaming, DNS |

### UDP

**UDP (User Datagram Protocol)** is a connectionless, unreliable protocol for fast data transmission.

#### Characteristics

**UDP Characteristics:**


| Feature | Description |
| :-- | :-- |
| **Connectionless** | No handshake required |
| **Unreliable** | No ACK, no retransmission |
| **Unordered** | No sequence numbers |
| **Fast** | Minimal overhead |
| **Broadcast** | Supports broadcasting |
| **Header** | Only 8 bytes |

```
ASCII Diagram: UDP Header
┌─────────────────────────────────────────┐
│  Source Port (16) │ Destination Port (16)│
├─────────────────────────────────────────┤
│  Length (16)      │ Checksum (16)       │
└─────────────────────────────────────────┘
        8 bytes total (very small!)
```

```python
# UDP Characteristic demonstration
import socket

# Create UDP socket (no connection needed)
udp_sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# No handshake - just send
message = b"Hello UDP!"
udp_sock.sendto(message, ('google.com', 53))  # DNS port
print("Message sent (no handshake)")

# Receive (may not arrive, no ACK)
try:
    data, addr = udp_sock.recvfrom(1024)
    print(f"Received: {data}")
except:
    print("No response (UDP is unreliable)")

udp_sock.close()
```


#### Advantages

**UDP Advantages:**


| Advantage | Why It Matters |
| :-- | :-- |
| **Lower Latency** | No handshake = faster start |
| **No Overhead** | 8-byte header vs 20+ byte TCP |
| **Broadcast Support** | Send to multiple recipients |
| **Simplicity** | Easy to implement |
| **Real-time** | Perfect for streaming |

```python
# UDP Advantages - Real-time example
import socket
import time

# UDP for video streaming (simulated)
udp_sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Send frames without waiting for ACK
for frame in range(10):
    frame_data = f"Video Frame {frame}".encode()
    udp_sock.sendto(frame_data, ('localhost', 9999))
    print(f"Sent frame {frame} (no wait for ACK)")
    time.sleep(0.1)  # 10 FPS

udp_sock.close()
print("All frames sent quickly - no latency from ACKs")
```


#### Limitations

**UDP Limitations:**


| Limitation | Impact |
| :-- | :-- |
| **Unreliable** | Packets may be lost |
| **No Ordering** | Packets may arrive out of order |
| **No Flow Control** | Can overwhelm receiver |
| **No Congestion Control** | Can saturate network |
| **No ACK** | Sender doesn't know if received |

```python
# UDP Limitations - Demonstration
import socket

# Create UDP socket
udp_sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Send multiple packets (may arrive out of order)
packets = [b"Packet 1", b"Packet 2", b"Packet 3", b"Packet 4", b"Packet 5"]

for i, packet in enumerate(packets):
    udp_sock.sendto(packet, ('localhost', 9999))
    print(f"Sent: {packet}")

# Receive (order not guaranteed)
print("\nReceiving (order may differ):")
for i in range(5):
    try:
        data, addr = udp_sock.recvfrom(1024)
        print(f"Received: {data} (order: unknown)")
    except:
        print(f"Lost packet {i+1} (UDP unreliable)")

udp_sock.close()
```

**When to Use UDP:**


| Use Case | Why UDP |
| :-- | :-- |
| **Video Streaming** | Speed > reliability (lost frames acceptable) |
| **Online Gaming** | Low latency critical |
| **DNS Queries** | Simple, fast, usually succeeds |
| **VoIP** | Real-time audio |
| **Broadcast/Multicast** | One-to-many communication |

```python
# UDP for DNS (real example)
import socket

# DNS uses UDP port 53
dns_sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
dns_sock.settimeout(2)

# Send DNS query (simplified)
query = b"\x00\x01\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x06google\x03com\x00\x00\x01\x00\x01"
dns_sock.sendto(query, ('8.8.8.8', 53))

try:
    response, addr = dns_sock.recvfrom(512)
    print(f"DNS response received: {len(response)} bytes")
except:
    print("DNS query failed (UDP unreliable)")

dns_sock.close()
```


---

## Python Networking Overview

Python provides powerful built-in modules and third-party libraries for networking tasks.

### Networking modules

**Core Python Networking Modules:**


| Module | Purpose | Layer |
| :-- | :-- | :-- |
| **`socket`** | Low-level network interface | Transport |
| **`urllib`** | URL handling | Application |
| **`requests`** | HTTP library (third-party) | Application |
| **`http.server`** | HTTP server | Application |
| **`ftplib`** | FTP client | Application |
| **`smtplib`** | SMTP email | Application |
| **`ssl`** | SSL/TLS encryption | Presentation |
| **`dns`** | DNS operations (third-party) | Application |
| **`ipaddress`** | IP address manipulation | Network |

```python
# Import all major networking modules
import socket          # Low-level sockets
import urllib.request  # URL handling
import requests        # HTTP (pip install requests)
import http.server     # HTTP server
import ftplib          # FTP
import smtplib         # Email
import ssl             # Encryption
import ipaddress       # IP addresses
import dns.resolver    # DNS (pip install dnslib)
```

**Module Comparison:**


| Task | Module | Example |
| :-- | :-- | :-- |
| **HTTP Client** | `requests` | `requests.get('url')` |
| **HTTP Server** | `http.server` | `HTTPServer().serve_forever()` |
| **TCP Socket** | `socket` | `socket.SOCK_STREAM` |
| **UDP Socket** | `socket` | `socket.SOCK_DGRAM` |
| **FTP** | `ftplib` | `FTP().get('file')` |
| **Email** | `smtplib` | `SMTP().sendmail()` |
| **DNS** | `dns.resolver` | `resolve('domain', 'A')` |
| **IP Handling** | `ipaddress` | `IPv4Address('192.168.1.1')` |

### Common use cases

**Python Networking Use Cases:**

1. **Web Scraping**
```python
import requests
response = requests.get('https://example.com')
print(response.text)
```

2. **API Development**
```python
from flask import Flask
app = Flask(__name__)

@app.route('/api/data')
def get_data():
    return {'data': 'example'}

app.run(host='0.0.0.0', port=5000)
```

3. **Network Automation**
```python
import socket
def ping(host):
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(1)
    result = sock.connect_ex((host, 80))
    sock.close()
    return result == 0
```

4. **File Transfer**
```python
import ftplib
ftp = ftplib.FTP('ftp.example.com')
ftp.login('user', 'pass')
ftp.get('file.txt')
ftp.close()
```

5. **Real-time Communication**
```python
import websockets
async with websockets.connect('ws://example.com') as ws:
    await ws.send('Hello')
    response = await ws.recv()
```

6. **Security/Encryption**
```python
import ssl
context = ssl.create_default_context()
sock = socket.socket()
sock = context.wrap_socket(sock, server_hostname='example.com')
sock.connect(('example.com', 443))
```


---

## Practical Examples

### Example 1: TCP Client-Server

```python
# TCP Server
import socket

def tcp_server():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind(('localhost', 8000))
    server.listen(5)
    print("Server listening on port 8000")
    
    while True:
        client, addr = server.accept()
        print(f"Connected: {addr}")
        
        data = client.recv(1024)
        print(f"Received: {data.decode()}")
        
        client.send(b"Hello from server!")
        client.close()

# TCP Client
def tcp_client():
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect(('localhost', 8000))
    
    client.send(b"Hello from client!")
    response = client.recv(1024)
    print(f"Response: {response.decode()}")
    
    client.close()

# Run: First server, then client
```


### Example 2: UDP Echo Server

```python
# UDP Server
import socket

def udp_server():
    server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    server.bind(('localhost', 9999))
    print("UDP server on port 9999")
    
    while True:
        data, addr = server.recvfrom(1024)
        print(f"Received from {addr}: {data.decode()}")
        
        # Echo back
        server.sendto(data, addr)

# UDP Client
def udp_client():
    client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    
    message = "Hello UDP!"
    client.sendto(message.encode(), ('localhost', 9999))
    
    data, _ = client.recvfrom(1024)
    print(f"Echo: {data.decode()}")
    
    client.close()
```


### Example 3: HTTP Client with requests

```python
import requests

# Simple GET request
response = requests.get('https://api.github.com')
print(f"Status: {response.status_code}")
print(f"Data: {response.json()}")

# POST request
data = {'key': 'value'}
response = requests.post('https://api.example.com/post', json=data)
print(f"POST Status: {response.status_code}")

# With headers
headers = {'Authorization': 'token xyz'}
response = requests.get('https://api.example.com', headers=headers)

# Timeout handling
try:
    response = requests.get('https://slow-site.com', timeout=5)
except requests.Timeout:
    print("Request timed out")
```


### Example 4: Web Server with http.server

```python
from http.server import HTTPServer, BaseHTTPRequestHandler

class SimpleHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()
        self.wfile.write(b'<h1>Hello from Python!</h1>')
    
    def do_POST(self):
        self.send_response(201)
        self.end_headers()
        self.wfile.write(b'Created')

server = HTTPServer(('localhost', 8000), SimpleHandler)
print('Server running on http://localhost:8000')
server.serve_forever()
```


### Example 5: DNS Resolver

```python
import dns.resolver

# Resolve domain to IP
resolver = dns.resolver.Resolver()
answers = resolver.resolve('google.com', 'A')

for rdata in answers:
    print(f"IP: {rdata.ipv4address}")

# Resolve to IPv6
answers = resolver.resolve('google.com', 'AAAA')
for rdata in answers:
    print(f"IPv6: {rdata.ipv6address}")

# Get MX records (mail servers)
answers = resolver.resolve('google.com', 'MX')
for rdata in answers:
    print(f"Mail Server: {rdata.exchange}")
```


### Example 6: Port Scanner

```python
import socket

def port_scan(host, ports):
    results = []
    for port in ports:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((host, port))
        sock.close()
        
        status = 'Open' if result == 0 else 'Closed'
        results.append({'port': port, 'status': status})
        print(f"Port {port}: {status}")
    
    return results

# Scan common ports
ports_to_scan = 
port_scan('google.com', ports_to_scan)
```


---

## Exercises

### Beginner Exercises

1. **IP Address Checker**
```python
# Task: Get your local IP address and print it
import socket
# Your code here
```

2. **Simple TCP Client**
```python
# Task: Connect to localhost:8000 and send "Hello"
import socket
# Your code here
```

3. **Port Checker**
```python
# Task: Check if port 80 is open on google.com
import socket
# Your code here
```


### Intermediate Exercises

4. **HTTP Request Handler**
```python
# Task: Create a server that returns JSON data
from http.server import HTTPServer, BaseHTTPRequestHandler
# Your code here
```

5. **UDP File Transfer**
```python
# Task: Send a file using UDP (client and server)
import socket
# Your code here
```

6. **DNS Lookup Tool**
```python
# Task: Create a tool that resolves multiple domains
import dns.resolver
domains = ['google.com', 'github.com', 'python.org']
# Your code here
```


### Advanced Exercises

7. **Multi-threaded Server**
```python
# Task: Create a TCP server that handles multiple clients
import socket
import threading
# Your code here
```

8. **SSL/TLS Client**
```python
# Task: Create an HTTPS client using ssl module
import socket
import ssl
# Your code here
```

9. **Network Packet Sniffer**
```python
# Task: Capture and analyze network packets (requires scapy)
from scapy.all import sniff
# Your code here
```


---

## Interview Questions

### Basic Questions

1. **What is the difference between IPv4 and IPv6?**
    - IPv4: 32-bit, ~4.3 billion addresses
    - IPv6: 128-bit, ~3.4×10³⁸ addresses
2. **Explain the TCP 3-way handshake.**
    - SYN → SYN-ACK → ACK
3. **What is the difference between TCP and UDP?**
    - TCP: Reliable, ordered, connection-oriented
    - UDP: Unreliable, unordered, connectionless
4. **What is DNS and why is it important?**
    - Translates domain names to IP addresses
5. **What are port numbers and what range do they cover?**
    - 0-65535, distinguish services on a device

### Intermediate Questions

6. **Explain the OSI model layers.**
    - 7: Application, 6: Presentation, 5: Session, 4: Transport, 3: Network, 2: Data Link, 1: Physical
7. **What is NAT and why is it used?**
    - Network Address Translation, allows multiple devices to share one public IP
8. **How does TCP ensure reliability?**
    - Sequence numbers, acknowledgments, checksums, retransmission
9. **What is the difference between public and private IP addresses?**
    - Public: Internet-facing, Private: Internal network only
10. **Explain flow control in TCP.**
    - Sliding window mechanism prevents sender overwhelming receiver

### Advanced Questions

11. **How would you implement a multi-threaded TCP server in Python?**
    - Use `socket` + `threading` modules
12. **What is the difference between `socket.SOCK_STREAM` and `socket.SOCK_DGRAM`?**
    - STREAM = TCP, DGRAM = UDP
13. **How does routing work and what is a routing table?**
    - Selects best path; routing table maps network paths
14. **Explain TCP congestion control.**
    - Algorithms like slow start, congestion avoidance, fast retransmit
15. **What are the challenges with UDP for real-time applications and how are they solved?**
    - Lost packets, ordering; solved with application-level reliability (RTP, RTCP)

### Coding Questions

16. **Write a Python function to check if a port is open on a host.**
```python
def is_port_open(host, port):
    # Your implementation
```

17. **Create a simple HTTP server that returns "Hello World".**
```python
# Your implementation using http.server
```

18. **Write a port scanner that scans multiple ports on a host.**
```python
def port_scan(host, ports):
    # Your implementation
```

19. **Implement a UDP echo server and client.**
```python
# Your implementation
```

20. **Create a DNS resolver that returns all IP addresses for a domain.**
```python
import dns.resolver
def resolve_all_ips(domain):
    # Your implementation
```


---

## Summary

### Key Takeaways

| Topic | Essential Point |
| :-- | :-- |
| **Networking** | Connecting devices to share resources |
| **OSI Model** | 7-layer theoretical framework |
| **TCP/IP Model** | 4-layer practical implementation |
| **IPv4** | 32-bit addresses, exhausting |
| **IPv6** | 128-bit addresses, future standard |
| **TCP** | Reliable, ordered, connection-oriented |
| **UDP** | Fast, unordered, connectionless |
| **DNS** | Domain name to IP translation |
| **NAT** | Multiple devices share one public IP |

