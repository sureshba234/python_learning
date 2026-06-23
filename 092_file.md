<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Threading Fundamentals

## Table of Contents

1. [Introduction to Concurrency](#introduction-to-concurrency)
2. [Python Threading Overview](#python-threading-overview)
3. [Creating Threads](#creating-threads)
4. [Thread Lifecycle](#thread-lifecycle)
5. [Thread Methods](#thread-methods)
6. [Thread Naming](#thread-naming)
7. [Thread Status Monitoring](#thread-status-monitoring)
8. [Practical Examples](#practical-examples)
9. [Common Mistakes](#common-mistakes)
10. [Best Practices](#best-practices)
11. [Interview Questions](#interview-questions)
12. [Exercises](#exercises)
13. [Summary](#summary)

***

## Introduction to Concurrency

### Concurrency vs Parallelism

**Concurrency** is about dealing with multiple tasks at the same time by breaking them into smaller chunks and interleaving their execution. **Parallelism** is about doing multiple tasks simultaneously at the same instant.

```
Concurrency:     A1 A2 B1 B2 A3 B3
Parallelism:     A1 A2 A3
                 B1 B2 B3
                 (same time)
```

- **Concurrency**: One CPU, multiple tasks interleaved
- **Parallelism**: Multiple CPUs, tasks executed simultaneously

```python
import threading
import time

# Concurrent execution (single CPU)
def concurrent_example():
    def task(name, delay):
        for i in range(3):
            print(f"{name}: {i}")
            time.sleep(delay)
    
    t1 = threading.Thread(target=task, args=("Task1", 0.5))
    t2 = threading.Thread(target=task, args=("Task2", 0.3))
    
    t1.start()
    t2.start()
    t1.join()
    t2.join()

concurrent_example()
```


### Processes vs Threads

| Aspect | Process | Thread |
| :-- | :-- | :-- |
| Memory | Separate memory space | Shared memory space |
| Creation | Heavy, slow | Light, fast |
| Communication | IPC (queues, pipes) | Direct variable access |
| Failure | One process fails, others continue | One thread fails, whole process crashes |
| Overhead | High | Low |

```ascii
┌─────────────────┐
│   Process 1     │
│  ┌─────────┐    │
│  │ Thread 1│    │
│  ├─────────┤    │
│  │ Thread 2│    │
│  └─────────┘    │
└─────────────────┘

┌─────────────────┐
│   Process 2     │
│  ┌─────────┐    │
│  │ Thread 1│    │
│  └─────────┘    │
└─────────────────┘
(Separate memory)
```

```python
import multiprocessing
import threading
import os

def process_info():
    print(f"Process ID: {os.getpid()}")
    print(f"Thread ID: {threading.get_ident()}")

# Process creates separate memory
p = multiprocessing.Process(target=process_info)
p.start()
p.join()

# Thread shares memory
t = threading.Thread(target=process_info)
t.start()
t.join()
```


### Why Threads Exist

Threads exist to:

1. **Improve responsiveness** - UI remains responsive while background work happens
2. **Maximize CPU utilization** - Keep CPU busy during I/O waits
3. **Simplify modeling** - Natural representation of concurrent real-world entities
4. **Reduce overhead** - Cheaper than creating multiple processes
```python
import threading
import time
import urllib.request

# Without threads - blocking
def blocking_download():
    print("Starting download...")
    urllib.request.urlrequest("https://example.com")
    print("Download complete")
    # UI is blocked during this entire time

# With threads - non-blocking
def non_blocking_download():
    print("Starting download...")
    thread = threading.Thread(target=urllib.request.urlrequest, 
                            args=("https://example.com",))
    thread.start()
    print("Download started, UI remains responsive!")
    thread.join()
```


### Real-world Use Cases

1. **Web servers** - Handle multiple client requests simultaneously
2. **GUI applications** - Keep UI responsive while doing background work
3. **Data processing** - Process multiple files concurrently
4. **Network clients** - Make multiple API calls in parallel
5. **Database connections** - Handle multiple queries simultaneously
```python
import threading
import time
import random

# Web server simulation
class WebServer:
    def __init__(self):
        self.request_count = 0
    
    def handle_request(self, client_id):
        time.sleep(random.uniform(0.1, 0.5))
        self.request_count += 1
        print(f"Client {client_id}: Request {self.request_count} handled")

server = WebServer()

# Simulate multiple clients
for i in range(5):
    thread = threading.Thread(target=server.handle_request, args=(i,))
    thread.start()
```


***

## Python Threading Overview

### threading module

Python's `threading` module provides high-level threading APIs built on top of the low-level `_thread` module.

```python
import threading

# Key components
print(f"Main thread: {threading.main_thread()}")
print(f"Current thread: {threading.current_thread()}")
print(f"All threads: {threading.enumerate()}")
print(f"Thread count: {threading.active_count()}")
```


### Thread lifecycle

```ascii
New Thread → start() → Running → (wait/join/block) → Waiting/Blocked 
           → Running → finish → Terminated
```

```python
import threading
import time

def lifecycle_example():
    def worker():
        print("Thread running")
        time.sleep(1)
        print("Thread finished")
    
    thread = threading.Thread(target=worker)
    print(f"State after creation: {thread.is_alive()}")  # False (New)
    
    thread.start()
    print(f"State after start: {thread.is_alive()}")     # True (Running)
    
    time.sleep(0.5)
    print(f"State mid-execution: {thread.is_alive()}")   # True (Running)
    
    thread.join()
    print(f"State after join: {thread.is_alive()}")      # False (Terminated)

lifecycle_example()
```


### Main thread

The main thread is the thread that executes your main program. It's created automatically when Python starts.

```python
import threading
import time

def main_thread_example():
    main = threading.main_thread()
    current = threading.current_thread()
    
    print(f"Main thread name: {main.name}")
    print(f"Current thread name: {current.name}")
    print(f"Are they same? {main == current}")
    
    def worker():
        print(f"Worker is main thread? {threading.current_thread() == main}")
    
    thread = threading.Thread(target=worker)
    thread.start()
    thread.join()

main_thread_example()
```


### Worker threads

Worker threads are threads created to perform background tasks.

```python
import threading
import time
import queue

def worker_thread_example():
    task_queue = queue.Queue()
    
    def worker():
        while True:
            try:
                task = task_queue.get(timeout=1)
                print(f"Processing: {task}")
                time.sleep(0.5)
                task_queue.task_done()
            except queue.Empty:
                break
    
    # Create worker threads
    workers = []
    for i in range(3):
        t = threading.Thread(target=worker, name=f"Worker-{i}")
        t.start()
        workers.append(t)
    
    # Add tasks
    for task in range(10):
        task_queue.put(task)
    
    # Wait for completion
    for w in workers:
        w.join()

worker_thread_example()
```


### Daemon vs Non-daemon threads

**Daemon threads** are background threads that don't prevent the program from exiting. **Non-daemon threads** (default) keep the program running until they complete.

```ascii
Program Exit:
Non-daemon: Wait for all threads → Exit
Daemon:     Exit immediately if only daemon threads remain
```

```python
import threading
import time

def daemon_example():
    def daemon_worker():
        print("Daemon started")
        while True:
            time.sleep(1)
            print("Daemon still running...")
    
    def non_daemon_worker():
        print("Non-daemon started")
        time.sleep(3)
        print("Non-daemon finished")
    
    # Daemon thread
    daemon = threading.Thread(target=daemon_worker, daemon=True)
    daemon.start()
    
    # Non-daemon thread
    non_daemon = threading.Thread(target=non_daemon_worker)
    non_daemon.start()
    
    print("Main thread finishing...")
    # Program will wait for non_daemon but not daemon

daemon_example()
```

```python
import threading
import time

def daemon_vs_non_daemon():
    print(f"Default daemon status: {threading.Thread().daemon}")
    
    t1 = threading.Thread()
    print(f"t1 is daemon: {t1.daemon}")
    
    t2 = threading.Thread(daemon=True)
    print(f"t2 is daemon: {t2.daemon}")
    
    t3 = threading.Thread()
    t3.daemon = True
    print(f"t3 is daemon after setting: {t3.daemon}")

daemon_vs_non_daemon()
```


***

## Creating Threads

### Thread class (using threading.Thread)

The most common way to create threads is by passing a target function to `threading.Thread`.

```python
import threading
import time

def create_with_target():
    def worker(name, count):
        for i in range(count):
            print(f"{name}: {i}")
            time.sleep(0.1)
    
    # Create thread with target function
    thread = threading.Thread(
        target=worker,
        args=("Worker", 5),
        name="MyWorker"
    )
    
    thread.start()
    thread.join()
    print("Thread completed")

create_with_target()
```


### target function

The `target` parameter specifies the function to execute in the new thread.

```python
import threading
import time

def target_example():
    def simple_target():
        print("Simple target executed")
    
    def target_with_args(name, value):
        print(f"{name} received value: {value}")
    
    def target_with_return():
        return "result"
    
    # Thread with no args
    t1 = threading.Thread(target=simple_target)
    t1.start()
    t1.join()
    
    # Thread with args
    t2 = threading.Thread(target=target_with_args, args=("Param1", 42))
    t2.start()
    t2.join()
    
    # Note: target return values are not directly accessible
    t3 = threading.Thread(target=target_with_return)
    t3.start()
    t3.join()

target_example()
```


### args and kwargs

Pass arguments using `args` (tuple) and `kwargs` (dictionary).

```python
import threading

def args_kwargs_example():
    def worker(name, age, city="Unknown"):
        print(f"Name: {name}, Age: {age}, City: {city}")
    
    # Using args (tuple)
    t1 = threading.Thread(
        target=worker,
        args=("Alice", 30)
    )
    t1.start()
    t1.join()
    
    # Using kwargs (dict)
    t2 = threading.Thread(
        target=worker,
        kwargs={"name": "Bob", "age": 25, "city": "NYC"}
    )
    t2.start()
    t2.join()
    
    # Using both
    t3 = threading.Thread(
        target=worker,
        args=("Charlie", 35),
        kwargs={"city": "London"}
    )
    t3.start()
    t3.join()

args_kwargs_example()
```


### subclassing Thread

For more complex scenarios, subclass `threading.Thread` and override the `run()` method.

```python
import threading
import time

def subclass_thread():
    class WorkerThread(threading.Thread):
        def __init__(self, name, count):
            super().__init__()
            self.name = name
            self.count = count
        
        def run(self):
            """This method runs in the new thread"""
            for i in range(self.count):
                print(f"{self.name}: {i}")
                time.sleep(0.1)
    
    # Create and start subclassed thread
    t1 = WorkerThread("Thread-A", 5)
    t2 = WorkerThread("Thread-B", 3)
    
    t1.start()
    t2.start()
    t1.join()
    t2.join()

subclass_thread()
```

```python
import threading

class AdvancedThread(threading.Thread):
    def __init__(self, name, data):
        super().__init__(name=name)
        self.data = data
        self.result = None
    
    def run(self):
        # Process data in thread
        self.result = self.process(self.data)
    
    def process(self, data):
        return f"Processed: {data}"

thread = AdvancedThread("MyThread", "test_data")
thread.start()
thread.join()
print(f"Result: {thread.result}")
```


***

## Thread Lifecycle

### New

Thread is created but not yet started.

```python
import threading

def new_state():
    thread = threading.Thread(target=lambda: print("Hello"))
    print(f"is_alive(): {thread.is_alive()}")  # False
    print(f"State: New (not started)")

new_state()
```


### Running

Thread is actively executing after `start()` is called.

```python
import threading
import time

def running_state():
    def worker():
        print("Thread is running")
        time.sleep(1)
    
    thread = threading.Thread(target=worker)
    thread.start()
    print(f"is_alive(): {thread.is_alive()}")  # True
    print("Thread is in Running state")
    thread.join()

running_state()
```


### Waiting

Thread is waiting for another thread to complete (via `join()`) or waiting for a condition.

```python
import threading
import time

def waiting_state():
    def worker():
        time.sleep(2)
        print("Worker finished")
    
    thread = threading.Thread(target=worker)
    thread.start()
    
    print("Main thread waiting for worker...")
    thread.join()  # Main thread is now Waiting
    print("Worker completed, main thread resumes")

waiting_state()
```


### Blocked

Thread is blocked on I/O or waiting for a lock.

```python
import threading
import time
import queue

def blocked_state():
    q = queue.Queue()
    
    def worker():
        print("Worker trying to get from empty queue...")
        item = q.get()  # Blocked waiting for item
        print(f"Got: {item}")
    
    thread = threading.Thread(target=worker)
    thread.start()
    
    time.sleep(1)
    print("Putting item in queue...")
    q.put("data")  # Unblocks worker
    
    thread.join()

blocked_state()
```

```python
import threading
import time

def blocked_on_lock():
    lock = threading.Lock()
    
    def worker1():
        print("Worker1 acquiring lock...")
        lock.acquire()
        print("Worker1 has lock")
        time.sleep(2)
        lock.release()
        print("Worker1 released lock")
    
    def worker2():
        time.sleep(1)
        print("Worker2 trying to acquire lock...")
        lock.acquire()  # Blocked - waiting for lock
        print("Worker2 has lock")
        lock.release()
    
    t1 = threading.Thread(target=worker1)
    t2 = threading.Thread(target=worker2)
    
    t1.start()
    t2.start()
    t1.join()
    t2.join()

blocked_on_lock()
```


### Terminated

Thread has completed execution.

```python
import threading
import time

def terminated_state():
    def worker():
        time.sleep(0.5)
    
    thread = threading.Thread(target=worker)
    thread.start()
    thread.join()
    
    print(f"is_alive(): {thread.is_alive()}")  # False
    print("Thread is Terminated")

terminated_state()
```

```ascii
Thread Lifecycle Diagram:

    ┌───────┐
    │  New  │
    └───┬───┘
        │ start()
        ▼
    ┌────────┐
    │ Running│──────┐
    └───┬────┘      │
        │           │ finish
        │ wait/join │
        │ block     │
        ▼           ▼
    ┌────────┐  ┌──────────┐
    │Waiting │  │ Blocked  │
    └───┬────┘  └───┬──────┘
        │           │
        └─────┬─────┘
              │
              ▼
        ┌──────────┐
        │Terminated│
        └──────────┘
```


***

## Thread Methods

### start()

Starts the thread's activity by calling the target function.

```python
import threading
import time

def start_method():
    def worker():
        print("Thread started!")
        time.sleep(0.5)
        print("Thread done!")
    
    thread = threading.Thread(target=worker)
    
    # Cannot call run() directly - must use start()
    thread.start()  # Creates new thread
    thread.join()

start_method()
```

**Important**: Calling `run()` directly doesn't create a new thread.

```python
import threading

def start_vs_run():
    def worker():
        print(f"Thread ID: {threading.get_ident()}")
    
    thread = threading.Thread(target=worker)
    
    print("Main thread ID:", threading.get_ident())
    print("Calling run() directly:")
    thread.run()  # Runs in main thread!
    
    print("Calling start():")
    thread.start()
    thread.join()  # Runs in new thread

start_vs_run()
```


### run()

Contains the code that executes in the thread. Usually overridden in subclassed threads.

```python
import threading
import time

def run_method():
    class CustomThread(threading.Thread):
        def run(self):
            """Override run() for custom behavior"""
            print("Custom run() started")
            time.sleep(1)
            print("Custom run() finished")
    
    thread = CustomThread()
    thread.start()
    thread.join()

run_method()
```


### join()

Blocks the calling thread until the target thread completes.

```python
import threading
import time

def join_method():
    def worker(delay, name):
        print(f"{name} starting")
        time.sleep(delay)
        print(f"{name} finished")
    
    t1 = threading.Thread(target=worker, args=(2, "T1"))
    t2 = threading.Thread(target=worker, args=(1, "T2"))
    
    t1.start()
    t2.start()
    
    print("Main thread waiting for T1...")
    t1.join()  # Blocks until t1 completes
    print("T1 completed")
    
    print("Main thread waiting for T2...")
    t2.join()  # Blocks until t2 completes
    print("T2 completed")

join_method()
```

```python
import threading
import time

def join_with_timeout():
    def worker():
        time.sleep(5)
        print("Worker finished")
    
    thread = threading.Thread(target=worker)
    thread.start()
    
    print("Waiting with 1-second timeout...")
    thread.join(timeout=1)
    
    if thread.is_alive():
        print("Thread still alive after timeout")
    else:
        print("Thread completed within timeout")

join_with_timeout()
```


### is_alive()

Returns `True` if the thread is currently executing (started and not terminated).

```python
import threading
import time

def is_alive_method():
    def worker():
        time.sleep(2)
    
    thread = threading.Thread(target=worker)
    
    print(f"Before start: {thread.is_alive()}")  # False
    thread.start()
    print(f"After start: {thread.is_alive()}")   # True
    
    time.sleep(1)
    print(f"Mid-execution: {thread.is_alive()}") # True
    
    thread.join()
    print(f"After join: {thread.is_alive()}")    # False

is_alive_method()
```


### name

The thread's name (default: "Thread-N").

```python
import threading

def name_attribute():
    t1 = threading.Thread()
    print(f"Default name: {t1.name}")
    
    t2 = threading.Thread(name="MyThread")
    print(f"Custom name: {t2.name}")
    
    t3 = threading.Thread()
    t3.name = "AnotherThread"
    print(f"Set name: {t3.name}")

name_attribute()
```


### ident

The thread's identifier (a non-zero integer), set when the thread starts.

```python
import threading
import time

def ident_attribute():
    def worker():
        print(f"Worker ident: {threading.get_ident()}")
    
    thread = threading.Thread(target=worker)
    
    print(f"ident before start: {thread.ident}")  # None
    thread.start()
    print(f"ident after start: {thread.ident}")   # Non-zero integer
    
    thread.join()

ident_attribute()
```


### native_id

The native thread ID as seen by the OS (platform-specific).

```python
import threading

def native_id_attribute():
    thread = threading.Thread(target=lambda: None)
    thread.start()
    
    print(f"native_id: {thread.native_id}")
    print(f"ident: {thread.ident}")
    
    thread.join()

native_id_attribute()
```

```python
import threading

def compare_ids():
    print(f"Main thread ident: {threading.get_ident()}")
    print(f"Main thread native_id: {threading.native_id}")
    
    def worker():
        print(f"Worker ident: {threading.get_ident()}")
        print(f"Worker native_id: {threading.native_id}")
    
    thread = threading.Thread(target=worker)
    thread.start()
    thread.join()

compare_ids()
```


***

## Thread Naming

Thread names help with debugging and monitoring. Always use meaningful names.

```python
import threading
import time

def thread_naming():
    # Default naming
    t1 = threading.Thread(target=lambda: None)
    t2 = threading.Thread(target=lambda: None)
    print(f"t1 name: {t1.name}")  # Thread-1
    print(f"t2 name: {t2.name}")  # Thread-2
    
    # Custom naming
    t3 = threading.Thread(target=lambda: None, name="DatabaseWorker")
    t4 = threading.Thread(target=lambda: None, name="NetworkClient")
    print(f"t3 name: {t3.name}")  # DatabaseWorker
    print(f"t4 name: {t4.name}")  # NetworkClient
    
    # Naming in loop
    workers = []
    for i in range(5):
        t = threading.Thread(
            target=lambda: None,
            name=f"PoolWorker-{i}"
        )
        t.start()
        workers.append(t)
    
    for w in workers:
        w.join()

thread_naming()
```

```python
import threading

class NamedThreadFactory:
    def __init__(self, prefix):
        self.prefix = prefix
        self.counter = 0
    
    def create(self, target):
        self.counter += 1
        name = f"{self.prefix}-{self.counter}"
        return threading.Thread(target=target, name=name)

factory = NamedThreadFactory("Worker")
t1 = factory.create(lambda: None)
t2 = factory.create(lambda: None)
print(f"t1: {t1.name}")  # Worker-1
print(f"t2: {t2.name}")  # Worker-2
```


***

## Thread Status Monitoring

Monitor thread status for debugging and logging.

```python
import threading
import time

def monitor_threads():
    def worker(name):
        print(f"{name} starting")
        time.sleep(2)
        print(f"{name} finished")
    
    threads = []
    for i in range(3):
        t = threading.Thread(target=worker, args=(f"Task-{i}",), name=f"Task-{i}")
        t.start()
        threads.append(t)
    
    # Monitor all threads
    while any(t.is_alive() for t in threads):
        for t in threads:
            status = "alive" if t.is_alive() else "done"
            print(f"{t.name}: {status}")
        time.sleep(0.5)
    
    print("All threads completed")

monitor_threads()
```

```python
import threading
import time

def detailed_monitoring():
    threads = []
    
    def worker(delay):
        time.sleep(delay)
    
    for i in range(5):
        t = threading.Thread(
            target=worker,
            args=(i * 0.5,),
            name=f"Thread-{i}"
        )
        t.start()
        threads.append(t)
    
    # Print thread details
    print("\nThread Details:")
    for t in threads:
        print(f"Name: {t.name}")
        print(f"  is_alive: {t.is_alive()}")
        print(f"  ident: {t.ident}")
        print(f"  native_id: {t.native_id}")
        print(f"  daemon: {t.daemon}")
    
    for t in threads:
        t.join()

detailed_monitoring()
```

```python
import threading
import time

def thread_state_tracker():
    class StateTracker:
        def __init__(self):
            self.states = {}
        
        def track(self, thread):
            self.states[thread.name] = "created"
        
        def update(self, thread):
            if thread.is_alive():
                self.states[thread.name] = "running"
            else:
                self.states[thread.name] = "terminated"
    
    tracker = StateTracker()
    
    def worker(name):
        time.sleep(1)
    
    threads = []
    for i in range(3):
        t = threading.Thread(target=worker, args=(f"T{i}",), name=f"T{i}")
        tracker.track(t)
        t.start()
        threads.append(t)
    
    while any(t.is_alive() for t in threads):
        for t in threads:
            tracker.update(t)
        time.sleep(0.3)
    
    for t in threads:
        tracker.update(t)
    
    print("Final states:", tracker.states)

thread_state_tracker()
```


***

## Practical Examples

### 1. Concurrent File Downloading

```python
import threading
import urllib.request
import time

def download_files():
    urls = [
        "https://www.python.org",
        "https://www.github.com",
        "https://www.stackoverflow.com"
    ]
    
    def download(url):
        print(f"Downloading {url}")
        start = time.time()
        urllib.request.urlrequest(url)
        duration = time.time() - start
        print(f"Downloaded {url} in {duration:.2f}s")
    
    threads = []
    for url in urls:
        t = threading.Thread(target=download, args=(url,))
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()
    
    print("All downloads complete")

download_files()
```


### 2. Parallel Data Processing

```python
import threading
import time
import random

def process_data():
    data = [random.randint(1, 100) for _ in range(100)]
    results = []
    lock = threading.Lock()
    
    def process_chunk(chunk):
        processed = [x * 2 for x in chunk]
        with lock:
            results.extend(processed)
    
    chunks = [data[i:i+25] for i in range(0, 100, 25)]
    
    threads = []
    for chunk in chunks:
        t = threading.Thread(target=process_chunk, args=(chunk,))
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()
    
    print(f"Processed {len(results)} items")

process_data()
```


### 3. Thread Pool Simulation

```python
import threading
import queue
import time

def thread_pool():
    task_queue = queue.Queue()
    results = []
    lock = threading.Lock()
    
    def worker():
        while True:
            try:
                task = task_queue.get(timeout=1)
                result = task * 2
                with lock:
                    results.append(result)
                task_queue.task_done()
            except queue.Empty:
                break
    
    num_workers = 4
    workers = []
    for i in range(num_workers):
        t = threading.Thread(target=worker, name=f"Worker-{i}")
        t.start()
        workers.append(t)
    
    for task in range(20):
        task_queue.put(task)
    
    task_queue.join()
    
    for w in workers:
        w.join()
    
    print(f"Results: {results}")

thread_pool()
```


### 4. Concurrent Web API Calls

```python
import threading
import time
import requests

def concurrent_api_calls():
    endpoints = [
        "https://api.example.com/users",
        "https://api.example.com/posts",
        "https://api.example.com/comments"
    ]
    
    responses = {}
    lock = threading.Lock()
    
    def call_api(endpoint):
        start = time.time()
        try:
            response = requests.get(endpoint, timeout=5)
            duration = time.time() - start
            with lock:
                responses[endpoint] = {
                    "status": response.status_code,
                    "duration": duration
                }
            print(f"{endpoint}: {response.status_code} ({duration:.2f}s)")
        except Exception as e:
            with lock:
                responses[endpoint] = {"error": str(e)}
            print(f"{endpoint}: Error - {e}")
    
    threads = []
    for endpoint in endpoints:
        t = threading.Thread(target=call_api, args=(endpoint,))
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()
    
    print(f"Total responses: {len(responses)}")

# concurrent_api_calls()  # Uncomment to run
```


### 5. GUI-like Background Task

```python
import threading
import time

def background_task():
    progress = 0
    
    def long_task():
        for i in range(10):
            time.sleep(0.5)
            progress = i + 1
            print(f"Progress: {progress}/10")
        print("Task completed!")
    
    print("Starting background task...")
    thread = threading.Thread(target=long_task, daemon=True)
    thread.start()
    
    print("UI remains responsive!")
    time.sleep(1)
    print("User can interact with UI while task runs...")
    
    thread.join()

background_task()
```


***

## Common Mistakes

### 1. Forgot to call start()

```python
import threading

def forgot_start():
    def worker():
        print("This won't print")
    
    thread = threading.Thread(target=worker)
    thread.run()  # WRONG: runs in main thread
    # Should be: thread.start()

forgot_start()
```


### 2. Race Conditions

```python
import threading

def race_condition():
    counter = 0
    
    def increment():
        for _ in range(100000):
            counter += 1  # Race condition!
    
    threads = []
    for _ in range(5):
        t = threading.Thread(target=increment)
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()
    
    print(f"Counter: {counter}")  # Not necessarily 500000!

race_condition()
```

**Fix with Lock:**

```python
import threading

def fix_race_condition():
    counter = 0
    lock = threading.Lock()
    
    def increment():
        for _ in range(100000):
            with lock:
                counter += 1
    
    threads = []
    for _ in range(5):
        t = threading.Thread(target=increment)
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()
    
    print(f"Counter: {counter}")  # Now correctly 500000

fix_race_condition()
```


### 3. Deadlocks

```python
import threading

def deadlock():
    lock1 = threading.Lock()
    lock2 = threading.Lock()
    
    def worker1():
        with lock1:
            print("Worker1 has lock1")
            with lock2:  # Will block forever!
                print("Worker1 has lock2")
    
    def worker2():
        with lock2:
            print("Worker2 has lock2")
            with lock1:  # Will block forever!
                print("Worker2 has lock1")
    
    t1 = threading.Thread(target=worker1)
    t2 = threading.Thread(target=worker2)
    
    t1.start()
    t2.start()
    t1.join()
    t2.join()  # Deadlock!

# deadlock()  # Uncomment causes deadlock
```


### 4. Sharing mutable state without synchronization

```python
import threading

def mutable_state():
    data = []
    
    def add_items():
        for i in range(100):
            data.append(i)
    
    threads = []
    for _ in range(10):
        t = threading.Thread(target=add_items)
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()
    
    print(f"Data length: {len(data)}")  # May be incorrect!

mutable_state()
```


### 5. Ignoring thread exceptions

```python
import threading

def ignore_exceptions():
    def failing_worker():
        raise ValueError("Thread error!")
    
    thread = threading.Thread(target=failing_worker)
    thread.start()
    thread.join()
    
    print("Thread completed (error ignored)")

ignore_exceptions()
```

**Handle exceptions:**

```python
import threading

def handle_exceptions():
    exceptions = []
    
    def safe_worker():
        try:
            raise ValueError("Thread error!")
        except Exception as e:
            exceptions.append(e)
    
    thread = threading.Thread(target=safe_worker)
    thread.start()
    thread.join()
    
    if exceptions:
        print(f"Caught {len(exceptions)} exceptions: {exceptions[0]}")

handle_exceptions()
```


***

## Best Practices

### 1. Use Locks for Shared State

```python
import threading

class SafeCounter:
    def __init__(self):
        self.value = 0
        self.lock = threading.Lock()
    
    def increment(self):
        with self.lock:
            self.value += 1
    
    def get(self):
        with self.lock:
            return self.value

counter = SafeCounter()
threads = []

for _ in range(10):
    t = threading.Thread(target=lambda: [counter.increment() for _ in range(1000)])
    t.start()
    threads.append(t)

for t in threads:
    t.join()

print(f"Counter: {counter.get()}")  # Correctly 10000
```


### 2. Use Thread-safe Queues

```python
import threading
import queue

def thread_safe_queue():
    q = queue.Queue()
    results = []
    
    def worker():
        while True:
            try:
                item = q.get(timeout=1)
                results.append(item * 2)
                q.task_done()
            except queue.Empty:
                break
    
    threads = []
    for i in range(5):
        t = threading.Thread(target=worker)
        t.start()
        threads.append(t)
    
    for i in range(100):
        q.put(i)
    
    q.join()
    for t in threads:
        t.join()
    
    print(f"Results: {len(results)} items")

thread_safe_queue()
```


### 3. Use Daemon Threads for Background Tasks

```python
import threading
import time

def daemon_background():
    def background_monitor():
        while True:
            time.sleep(5)
            print("Monitoring...")
    
    monitor = threading.Thread(target=background_monitor, daemon=True)
    monitor.start()
    
    print("Main task running...")
    time.sleep(15)
    print("Main task done - monitor thread will be auto-terminated")

daemon_background()
```


### 4. Limit Thread Count

```python
import threading
from threading import Semaphore

def limit_threads():
    max_threads = 5
    semaphore = Semaphore(max_threads)
    
    def limited_worker(task_id):
        with semaphore:
            print(f"Task {task_id} starting")
            threading.Event().wait(0.5)
            print(f"Task {task_id} done")
    
    threads = []
    for i in range(20):
        t = threading.Thread(target=limited_worker, args=(i,))
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()

limit_threads()
```


### 5. Use contextlib for Lock Management

```python
import threading

def context_lock():
    lock = threading.Lock()
    counter = 0
    
    def increment():
        for _ in range(1000):
            with lock:  # Automatically releases on exit
                counter += 1
    
    threads = [threading.Thread(target=increment) for _ in range(10)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    
    print(f"Counter: {counter}")

context_lock()
```


### 6. Avoid Long-held Locks

```python
import threading
import time

def short_locks():
    lock = threading.Lock()
    
    def efficient_worker():
        # Do work without lock
        data = [i * 2 for i in range(1000)]
        
        # Only lock for critical section
        with lock:
            shared = data[:10]  # Copy what's needed
    
    threads = [threading.Thread(target=efficient_worker) for _ in range(5)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()

short_locks()
```


### 7. Use Thread-local Storage

```python
import threading

def thread_local():
    thread_data = threading.local()
    
    def worker(name):
        thread_data.name = name
        thread_data.value = name.upper()
        print(f"{thread_data.name}: {thread_data.value}")
    
    threads = []
    for name in ["Alice", "Bob", "Charlie"]:
        t = threading.Thread(target=worker, args=(name,))
        t.start()
        threads.append(t)
    
    for t in threads:
        t.join()

thread_local()
```


***

## Interview Questions

### Basic Level

1. **What is the difference between concurrency and parallelism?**
    - Concurrency: Multiple tasks making progress by interleaving execution
    - Parallelism: Multiple tasks executing simultaneously
2. **What is a race condition and how do you prevent it?**
    - Race condition: Multiple threads accessing shared data causing unpredictable results
    - Prevention: Use locks, semaphores, or thread-safe data structures
3. **What is the purpose of `thread.join()`?**
    - Blocks the calling thread until the target thread completes
4. **What happens if you call `run()` instead of `start()`?**
    - `run()` executes in the current thread, `start()` creates a new thread

### Intermediate Level

5. **What is a deadlock and how can you prevent it?**
    - Deadlock: Threads waiting for each forever
    - Prevention: Use timeout, lock ordering, or avoid nested locks
6. **Explain the difference between daemon and non-daemon threads**
    - Daemon: Background threads, don't prevent program exit
    - Non-daemon: Program waits for them to complete before exiting
7. **How does Python's GIL affect threading?**
    - GIL (Global Interpreter Lock) allows only one thread to execute Python bytecode at once
    - Threads are useful for I/O but not for CPU-bound parallelism
8. **What is `threading.local()` and when would you use it?**
    - Thread-local storage for data unique to each thread
    - Use when threads need independent state

### Advanced Level

9. **How would you implement a thread pool in Python?**
    - Use `queue.Queue` for tasks and worker threads that pull from queue
10. **What are the challenges of debugging threaded code?**
    - Non-deterministic behavior, race conditions, deadlocks
    - Use logging with thread names, deterministic testing
11. **When should you use threading vs multiprocessing?**
    - Threading: I/O-bound tasks, shared memory needed
    - Multiprocessing: CPU-bound tasks, need true parallelism
12. **How does `threading.Event()` work and what's it used for?**
    - Simple synchronization mechanism for threads to signal each other
    - Used for one-time signaling between threads

***

## Exercises

### Exercise 1: Basic Thread Creation

Create 3 threads that each print a different message.

```python
import threading

# Your code here
def print_message(msg):
    print(msg)

threads = []
for i in range(3):
    t = threading.Thread(target=print_message, args=(f"Message {i}",))
    t.start()
    threads.append(t)

for t in threads:
    t.join()
```


### Exercise 2: Thread Counter

Create a thread-safe counter that 10 threads increment 1000 times each.

```python
import threading

class ThreadSafeCounter:
    def __init__(self):
        self.value = 0
        self.lock = threading.Lock()
    
    def increment(self):
        with self.lock:
            self.value += 1
    
    def get(self):
        with self.lock:
            return self.value

counter = ThreadSafeCounter()
threads = []

for _ in range(10):
    t = threading.Thread(target=lambda: [counter.increment() for _ in range(1000)])
    t.start()
    threads.append(t)

for t in threads:
    t.join()

print(f"Counter: {counter.get()}")  # Should be 10000
```


### Exercise 3: Producer-Consumer

Implement a producer that adds items to a queue and 3 consumers that process them.

```python
import threading
import queue
import time

def producer_consumer():
    q = queue.Queue()
    
    def producer():
        for i in range(20):
            q.put(i)
            print(f"Produced: {i}")
        q.put(None)  # Signal end
    
    def consumer():
        while True:
            item = q.get()
            if item is None:
                break
            print(f"Consumed: {item}")
            q.task_done()
    
    p = threading.Thread(target=producer)
    consumers = [threading.Thread(target=consumer) for _ in range(3)]
    
    p.start()
    for c in consumers:
        c.start()
    
    p.join()
    for c in consumers:
        c.join()

producer_consumer()
```


### Exercise 4: Thread Pool

Create a simple thread pool with 4 workers processing 20 tasks.

```python
import threading
import queue

def thread_pool():
    task_queue = queue.Queue()
    results = []
    
    def worker():
        while True:
            try:
                task = task_queue.get(timeout=1)
                results.append(task * 2)
                task_queue.task_done()
            except queue.Empty:
                break
    
    num_workers = 4
    workers = [threading.Thread(target=worker) for _ in range(num_workers)]
    for w in workers:
        w.start()
    
    for task in range(20):
        task_queue.put(task)
    
    task_queue.join()
    for w in workers:
        w.join()
    
    print(f"Results: {results}")

thread_pool()
```


### Exercise 5: Monitor Thread Status

Create 5 threads and monitor their status until all complete.

```python
import threading
import time

def monitor_status():
    threads = []
    
    def worker():
        time.sleep(1)
    
    for i in range(5):
        t = threading.Thread(target=worker, name=f"Thread-{i}")
        t.start()
        threads.append(t)
    
    while any(t.is_alive() for t in threads):
        for t in threads:
            status = "alive" if t.is_alive() else "done"
            print(f"{t.name}: {status}")
        time.sleep(0.2)
    
    print("All threads completed")

monitor_status()
```


***

## Summary

Python threading provides a powerful way to achieve concurrency in your applications. Here are the key takeaways:

- **Threads enable concurrent execution** - Multiple tasks can make progress by interleaving execution, improving responsiveness and utilizing CPU during I/O waits
- **The `threading` module** is the primary interface for creating and managing threads in Python
- **Thread lifecycle** progresses through New → Running → Waiting/Blocked → Terminated states
- **Critical methods** include `start()` (creates new thread), `join()` (blocks until completion), `is_alive()` (check status)
- **Race conditions** occur when multiple threads access shared data - prevent with `Lock`, `Semaphore`, or thread-safe queues
- **Daemon threads** are background threads that don't prevent program exit, while non-daemon threads (default) must complete
- **Python's GIL** limits true parallelism for CPU-bound tasks but threads remain valuable for I/O-bound work
- **Best practices** include using thread-safe data structures, limiting thread count, avoiding long-held locks, and using thread-local storage for independent state
- **Common pitfalls** include forgetting `start()`, race conditions, deadlocks, and ignoring thread exceptions

Mastering threading requires understanding synchronization primitives, recognizing when to use threads vs processes, and following best practices to avoid subtle bugs. Practice with the exercises to build confidence in concurrent programming.

