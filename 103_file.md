<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Multiprocessing Internals and Performance

## Table of Contents

1. [Internal Architecture](#internal-architecture)
2. [Serialization Internals](#serialization-internals)
3. [Memory Considerations](#memory-considerations)
4. [OS-Level Concepts](#os-level-concepts)
5. [Performance Profiling](#performance-profiling)
6. [Scaling Limits](#scaling-limits)
7. [Multiprocessing vs](#multiprocessing-vs)
8. [Production Deployment](#production-deployment)
9. [High-Performance Patterns](#high-performance-patterns)
10. [Best Practices](#best-practices)
11. [Anti-patterns](#anti-patterns)
12. [Interview Questions](#interview-questions)
13. [Exercises](#exercises)
14. [Multiprocessing Cheat Sheet](#multiprocessing-cheat-sheet)

***

## Internal Architecture

### multiprocessing package structure

The Python `multiprocessing` package provides a framework for concurrent execution using processes, bypassing the GIL (Global Interpreter Lock) that limits threading performance in CPU-bound tasks.

**Core components:**

```python
import multiprocessing
from multiprocessing import Process, Pool, Queue, Pipe, shared_memory, Barrier, Event, Lock, RLock, Condition, Semaphore
```

**Key modules:**


| Module | Purpose |
| :-- | :-- |
| `multiprocessing.process` | Base `Process` class implementation |
| `multiprocessing.pool` | `Pool` worker process management |
| `multiprocessing.queue` | `Queue`, `Pipe` for inter-process communication |
| `multiprocessing.shared_memory` | Cross-process shared memory (Python 3.8+) |
| `multiprocessing.synchronize` | Locks, events, barriers for synchronization |
| `multiprocessing.context` | Spawn methods (`fork`, `spawn`, `forkserver`) |

**Context methods:**

```python
import multiprocessing as mp

# Get available spawn methods
print(mp.get_all_start_methods())  # ['fork', 'spawn', 'forkserver'] on Linux

# Set default method (must be before creating processes)
mp.set_start_method('spawn')  # More portable, safer
ctx = mp.get_context('spawn')
```

**Three start methods:**


| Method | Platform | Behavior | Safety |
| :-- | :-- | :-- | :-- |
| `fork` | Linux/Unix | `os.fork()` - child inherits parent memory | ⚠️ Unsafe with threads |
| `spawn` | All | Fresh interpreter - only inherits needed resources | ✅ Safe, portable |
| `forkserver` | Linux/Unix | Dedicated server process handles forks | ✅ Safe for complex apps |

### process bootstrap

**Bootstrap sequence (spawn method):**

1. **Parent invokes `Process.start()`**

```python
p = Process(target=worker, args=(1,))
p.start()  # Triggers bootstrap
```

2. **`Process.start()` calls `_Popen.spawn()`**
    - Creates new process via `subprocess`
    - Passes serialization of target function and arguments
    - Sets up file descriptors for IPC
3. **Child process executes `multiprocessing.spawn.py`**

```python
# In child process
def _main(fd, parent_sentinel):
    os.close(parent_sentinel)
    reduction.close_fd(fd)  # Receive serialized data
    from multiprocessing import process
    process._main(fd)  # Execute target
```

4. **Child imports `multiprocessing.process` and calls `_main()`**
    - Receives serialized `target`, `args`, `kwargs`
    - Calls `target(*args, **kwargs)`
    - Returns result or catches exception
5. **Parent receives exit status via pipe**
    - Sets `p.exitcode`
    - Marks process as terminated

**Key bootstrap code (simplified):**

```python
# Parent side (multiprocessing/process.py)
def start(self):
    assert self._pid is None, "Can't start already started process"
    self._popen = _Popen.spawn(self)  # Spawn child
    self._pid = self._popen.pid
    self._closed = False

# Child side (multiprocessing/spawn.py)
def spawn(main_fn, fd):
    with open(fd, 'rb') as f:
        setup_method, args = pickle.load(f)  # Unserialize target
    setup_method(*args)  # Call target
```


### worker startup

**Pool worker initialization:**

```python
from multiprocessing import Pool

def worker(x):
    return x * 2

pool = Pool(processes=4)  # Creates 4 worker processes
results = pool.map(worker, range(10))
```

**Pool worker bootstrap sequence:**

1. **Master process creates `Pool`**
    - Instantiates `Pool(processes=n)`
    - Creates `_worker` function as target
2. **Master spawns `n` worker processes**

```python
# Pool.__init__ (simplified)
for i in range(processes):
    p = Process(target=Pool._worker, args=(inqueue, outqueue, worker))
    p.start()
    self._workers.append(p)
```

3. **Each worker executes `Pool._worker()`**

```python
def _worker(inqueue, outqueue, processor):
    while True:
        try:
            job = inqueue.get()  # Wait for task
            result = processor(job)  # Execute task
            outqueue.put(result)  # Send result
        except EOFError:
            break  # Pool closed
```

4. **Workers block on `inqueue.get()`**
    - Idle until task arrives
    - Use `Queue` with pipe for IPC
5. **Master submits tasks via `inqueue.put()`**
    - `Pool.map()` batches items
    - `Pool.apply_async()` submits single task

**Worker lifecycle:**

```
Idle → Receive Task → Execute → Send Result → Idle → (repeat)
                              ↓
                         Exception → Send Error → Idle
```

**Custom worker pool:**

```python
from multiprocessing import Process, Queue

def worker_task(q, idx):
    while True:
        item = q.get()
        if item is None:  # Shutdown signal
            break
        result = item * 2
        print(f"Worker {idx}: {result}")

q = Queue()
workers = [Process(target=worker_task, args=(q, i)) for i in range(4)]
for w in workers:
    w.start()

# Submit tasks
for i in range(10):
    q.put(i)

# Shutdown
for w in workers:
    q.put(None)
for w in workers:
    w.join()
```


***

## Serialization Internals

### Pickle workflow

**Why serialization is needed:**

Processes have separate memory spaces. To pass data between parent and child (or between workers), Python must serialize objects using `pickle`.

**Pickle in multiprocessing:**

```python
import multiprocessing
import pickle

def worker(obj):
    print(f"Received: {obj}")
    return obj * 2

# Parent serializes 'obj' before sending to child
obj = [1, 2, 3]
p = multiprocessing.Process(target=worker, args=(obj,))
p.start()
p.join()
```

**Underlying workflow:**

1. **Parent calls `Process.start()` or `Queue.put()`**
2. **`pickle.dumps()` serializes arguments**

```python
serialized = pickle.dumps((target, args, kwargs))
```

3. **Serialized data written to pipe/queue**
    - Uses `multiprocessing.reduction` for custom serializers
4. **Child reads from pipe**
5. **`pickle.loads()` deserializes**

```python
target, args, kwargs = pickle.loads(serialized)
```

6. **Child calls `target(*args, **kwargs)`**

**Pickle protocol versions:**


| Protocol | Python Version | Features |
| :-- | :-- | :-- |
| 0 | All | Original, human-readable |
| 1 | 2.x | Binary, backward compatible |
| 2 | 2.3+ | New opcodes, large objects |
| 3 | 3.0+ | Python 3 only, bytes |
| 4 | 3.4+ | Large frames, better performance |
| 5 | 3.8+ | Out-of-band data, pickle buffers |

**Set pickle protocol:**

```python
import multiprocessing.reduction

# Use protocol 5 (default in Python 3.8+)
multiprocessing.reduction.DEFAULT_PROTOCOL = 5
```

**Custom serialization with `__reduce__`:**

```python
class CustomObject:
    def __init__(self, data):
        self.data = data
    
    def __reduce__(self):
        # Return (constructor, args) for pickling
        return (CustomObject, (self.data,))

obj = CustomObject([1, 2, 3])
p = multiprocessing.Process(target=print, args=(obj,))
p.start()  # Works because __reduce__ defined
```

**Non-picklable objects fail:**

```python
import multiprocessing

def worker(f):
    f.read()

# Lambda, open file, thread lock are NOT picklable
f = open('file.txt')
p = multiprocessing.Process(target=worker, args=(f,))
p.start()  #raises pickle.PicklingError
```

**Use `copyreg` for custom types:**

```python
import copyreg
import multiprocessing

class NonPicklable:
    def __init__(self, value):
        self.value = value

def reduce_nonpicklable(obj):
    return (reconstruct, (obj.value,))

def reconstruct(value):
    return NonPicklable(value)

copyreg.pickle(NonPicklable, reduce_nonpicklable)

obj = NonPicklable(42)
p = multiprocessing.Process(target=print, args=(obj,))
p.start()  # Now works
```


### Transfer overhead

**Serialization costs dominate for small tasks:**

```python
import multiprocessing
import time
import pickle

def cpu_work(x):
    return sum(i * i for i in range(x))

data = [1000, 2000, 3000, 4000]

# Measure serialization time
start = time.perf_counter()
serialized = pickle.dumps(data)
serialize_time = time.perf_counter() - start

print(f"Serialize {len(data)} ints: {serialize_time*1000:.2f}ms")
print(f"Serialized size: {len(serialized)} bytes")
```

**Typical overhead:**


| Data Size | Serialize Time | Deserialize Time | Total Overhead |
| :-- | :-- | :-- | :-- |
| 100 ints | 0.05ms | 0.03ms | 0.08ms |
| 10K ints | 5ms | 3ms | 8ms |
| 1MB array | 50ms | 30ms | 80ms |
| 10MB array | 500ms | 300ms | 800ms |

**When serialization kills performance:**

```python
import multiprocessing as mp
import time

mp.set_start_method('spawn')

def worker(x):
    return x ** 2

# BAD: Small tasks, high serialize overhead
data = list(range(100))  # Small list

start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(worker, data)
total = time.perf_counter() - start

print(f"Pool map: {total*1000:.2f}ms")  # Often slower than sequential!

# GOOD: Large tasks, low serialize overhead
data = list(range(100000))  # Large list

start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(worker, data)
total = time.perf_counter() - start

print(f"Pool map (large): {total*1000:.2f}ms")  # Much faster
```

**Mitigation strategies:**


| Strategy | When to Use | Benefit |
| :-- | :-- | :-- |
| **Batch items** | Many small tasks | Reduce serialize calls |
| **Use shared memory** | Large arrays | Skip serialization |
| **Use `Queue` over `map()`** | Streaming data | Lower latency |
| **Pre-serialize in worker** | Repeated calls | Cache serialized form |
| **Avoid large args** | Small tasks | Minimize overhead |

**Batching example:**

```python
import multiprocessing as mp

def worker(batch):
    return [x * 2 for x in batch]

# BAD: 1000 separate serialize calls
small_items = list(range(1000))
with mp.Pool(4) as pool:
    results = pool.map(worker, small_items)

# GOOD: 10 batched serialize calls
batch_size = 100
batches = [small_items[i:i+batch_size] for i in range(0, 1000, batch_size)]
with mp.Pool(4) as pool:
    results = pool.map(worker, batches)
# Flatten results
results = [r for batch in results for r in batch]
```

**Shared memory alternative:**

```python
from multiprocessing import shared_memory
import numpy as np

# Create shared memory for large array
data = np.random.rand(1000000)  # 8MB array
shm = shared_memory.SharedMemory(name="data_array")
shm.buf[:data.nbytes] = data.tobytes()

def worker(shm_name):
    existing = shared_memory.SharedMemory(name=shm_name)
    arr = np.frombuffer(existing.buf, dtype=data.dtype)
    return arr * 2

# No serialization of data!
with mp.Pool(4) as pool:
    results = pool.map(worker, ["data_array"] * 4)

shm.close()
shm.unlink()
```


***

## Memory Considerations

### Copy-on-write

**What is copy-on-write (CoW)?**

When a process calls `fork()`, the OS doesn't immediately duplicate memory. Instead, parent and child share pages until one writes to them. Only then does the OS copy the modified page.

**CoW in `fork` start method:**

```python
import multiprocessing as mp
import os

mp.set_start_method('fork')  # Use CoW

data = [i for i in range(1000000)]  # 4MB list

def worker():
    print(f"Child PID: {os.getpid()}")
    # Child inherits 'data' without copying (CoW)
    print(f"First item: {data[0]}")

p = mp.Process(target=worker)
p.start()
p.join()
```

**CoW benefits:**


| Scenario | Memory Usage (fork) | Memory Usage (spawn) |
| :-- | :-- | :-- |
| Child reads only | Parent size | 2× Parent size |
| Child modifies 10% | 1.1× Parent size | 2× Parent size |
| Child modifies 50% | 1.5× Parent size | 2× Parent size |

**CoW limitations:**

1. **Only works with `fork`** (not `spawn` or `forkserver`)
2. **Breaks with threads** (thread state not CoW-safe)
3. **Modified pages still duplicated** (no true sharing)

**When CoW helps:**

```python
import multiprocessing as mp
import numpy as np

mp.set_start_method('fork')

# Large read-only dataset
large_array = np.random.rand(10000000)  # 80MB

def worker(idx):
    # No memory duplication! CoW shares pages
    return large_array[idx] * 2

with mp.Pool(4) as pool:
    results = pool.map(worker, range(10))
```

**When CoW hurts:**

```python
import multiprocessing as mp
import numpy as np

mp.set_start_method('fork')

large_array = np.random.rand(10000000)  # 80MB

def worker(idx):
    # MODIFIES array - triggers CoW page copies
    large_array[idx] = 0  # Copies entire page (~4KB)
    return large_array[idx]

with mp.Pool(4) as pool:
    results = pool.map(worker, range(1000000))
# Memory usage: 80MB + (pages modified × 4KB)
```


### Memory duplication

**Why `spawn` duplicates memory:**

```python
import multiprocessing as mp
import os

mp.set_start_method('spawn')  # No CoW

data = [i for i in range(1000000)]  # 4MB

def worker():
    print(f"Child PID: {os.getpid()}")
    # Child has FULL COPY of 'data' (no CoW)
    print(f"Data size: {len(data)}")

p = mp.Process(target=worker, args=(data,))  # Serialized + copied
p.start()
p.join()
```

**Memory duplication costs:**


| Start Method | Parent Memory | Child Memory | Total (1 child) |
| :-- | :-- | :-- | :-- |
| `fork` | 100MB | 100MB (shared) | 100MB (no CoW writes) |
| `spawn` | 100MB | 100MB (copy) | 200MB |
| `spawn` + arg | 100MB | 100MB + arg | 200MB + arg |

**Pool memory usage:**

```python
import multiprocessing as mp
import numpy as np

mp.set_start_method('spawn')

# 4 workers, each gets COPY of large_array
large_array = np.random.rand(50000000)  # 400MB

with mp.Pool(4) as pool:
    # Each worker: 400MB (copy) + task overhead
    # Total memory: 400MB (parent) + 4×400MB (workers) = 2GB
    results = pool.map(lambda x: x * 2, large_array[:100])
```

**Avoiding duplication:**

1. **Use `fork` for read-only data** (Linux only)
2. **Use shared memory** (Python 3.8+)
3. **Load data in worker** (not parent)
4. **Use files/databases** (memory-mapped)

**Load data in worker:**

```python
import multiprocessing as mp
import numpy as np

mp.set_start_method('spawn')

def worker(idx):
    # Load data INSIDE worker (no duplication from parent)
    data = np.load(f"data_{idx}.npy")
    return data.sum()

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**Shared memory optimization:**

```python
from multiprocessing import shared_memory
import numpy as np

# Create shared memory block
data = np.random.rand(10000000)  # 80MB
shm = shared_memory.SharedMemory(name="shared_data")
shm.buf[:data.nbytes] = data.tobytes()

def worker(shm_name):
    # Attach to existing shared memory (no copy!)
    existing = shared_memory.SharedMemory(name=shm_name)
    arr = np.frombuffer(existing.buf, dtype=data.dtype)
    return arr.sum()

# All workers share SAME 80MB (not 4×80MB)
with mp.Pool(4) as pool:
    results = pool.map(worker, ["shared_data"] * 4)

shm.close()
shm.unlink()
```


### Shared memory optimization

**`shared_memory` module (Python 3.8+):**

```python
from multiprocessing import shared_memory
import numpy as np

# Create shared memory
size = 1000000
shm = shared_memory.SharedMemory(name="my_array", create=True, size=size * 8)

# Bind to numpy array
arr = np.frombuffer(shm.buf, dtype=np.float64)
arr[:] = np.random.rand(size)

def worker(shm_name):
    # Attach to existing shared memory
    existing = shared_memory.SharedMemory(name=shm_name)
    arr = np.frombuffer(existing.buf, dtype=np.float64)
    return arr.sum()

# Workers share memory (no serialization, no duplication)
from multiprocessing import Pool
with Pool(4) as pool:
    results = pool.map(worker, ["my_array"] * 4)

shm.close()
shm.unlink()  # Free memory
```

**Shared memory vs CoW:**


| Feature | CoW (`fork`) | `shared_memory` |
| :-- | :-- | :-- |
| Platform | Linux/Unix only | All platforms |
| Start method | `fork` only | Any (`spawn`, `fork`) |
| Threads | Unsafe | Safe |
| Write semantics | Duplicates pages | True sharing |
| Max size | System memory | System memory |
| Setup | Automatic | Manual |

**Thread-safe shared memory:**

```python
from multiprocessing import shared_memory, Lock
import numpy as np

shm = shared_memory.SharedMemory(name="threaded_array", create=True, size=1000000 * 8)
arr = np.frombuffer(shm.buf, dtype=np.float64)
lock = Lock()

def threaded_worker(idx):
    with lock:  # Serialize writes
        arr[idx] = idx * 2

# Safe with threads + spawn
from multiprocessing import Process
procs = [Process(target=threaded_worker, args=(i,)) for i in range(10)]
for p in procs:
    p.start()
for p in procs:
    p.join()

shm.close()
shm.unlink()
```

**Memory-mapped files (alternative):**

```python
import numpy as np

# Create memory-mapped file (no RAM duplication)
arr = np.memmap('large_array.npy', dtype=np.float64, mode='w+', shape=(10000000,))
arr[:] = np.random.rand(10000000)

def worker(idx):
    # Load from file (OS handles paging)
    arr = np.memmap('large_array.npy', dtype=np.float64, mode='r', shape=(10000000,))
    return arr[idx]

from multiprocessing import Pool
with Pool(4) as pool:
    results = pool.map(worker, range(100))
```


***

## OS-Level Concepts

### Scheduling

**Process scheduling in Linux:**

The OS kernel decides which process runs on which CPU core using the **Completely Fair Scheduler (CFS)**.

**Key scheduling concepts:**


| Concept | Description | Impact on multiprocessing |
| :-- | :-- | :-- |
| **Time slice** | 100ms default (Linux) | Processes rotate every 100ms |
| **Priority** | Nice value (-20 to 19) | Higher priority = more CPU time |
| **CPU affinity** | Process → CPU binding | Reduces context switching |
| **Preemption** | Interrupt running process | Enables fair scheduling |

**Python process scheduling:**

```python
import multiprocessing as mp
import os
import time

def worker(idx):
    print(f"Worker {idx} PID: {os.getpid()}, CPU: {os.cpu_count()}")
    time.sleep(0.1)  # Yield CPU

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**OS scheduler behavior:**

1. **All 4 workers created** → OS queues them
2. **Scheduler picks worker 1** → Runs for 100ms
3. **Preempts worker 1, picks worker 2** → Runs for 100ms
4. **Rotates through all workers** → Each gets fair share

**Scheduling latency:**

```python
import multiprocessing as mp
import time
import os

def worker(idx):
    start = time.perf_counter()
    while time.perf_counter() - start < 1.0:
        pass  # CPU-bound
    print(f"Worker {idx} finished in {time.perf_counter() - start:.3f}s")

start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
total = time.perf_counter() - start

print(f"Total time: {total:.3f}s (expected ~1s with good scheduling)")
```

**Ideal vs real scheduling:**


| CPUs | Ideal time | Real time | Overhead |
| :-- | :-- | :-- | :-- |
| 1 | 4s | 4.2s | 5% |
| 2 | 2s | 2.3s | 15% |
| 4 | 1s | 1.2s | 20% |
| 8 | 0.5s | 0.8s | 60% |

### Context switching

**What is context switching?**

When OS switches from one process to another, it must:

1. Save current process state (registers, stack pointer)
2. Load next process state
3. Update CPU caches (TLB, instruction cache)

**Context switch cost:**


| Operation | Time | Impact |
| :-- | :-- | :-- |
| Save registers | 100ns | Minimal |
| Load registers | 100ns | Minimal |
| TLB flush | 1µs | Moderate |
| Cache miss | 100ns–1µs | High |
| **Total** | **1–10µs** | Significant at scale |

**When context switching hurts:**

```python
import multiprocessing as mp
import time

def tiny_worker():
    return 1  # < 1µs work

# BAD: Many tiny tasks → heavy context switching
start = time.perf_counter()
with mp.Pool(8) as pool:
    results = pool.map(tiny_worker, range(100000))
total = time.perf_counter() - start

print(f"Tiny tasks: {total*1000:.2f}ms")  # Often slower than sequential!

# GOOD: Batched tasks → fewer context switches
batched = [list(range(100)) for _ in range(1000)]
def batch_worker(batch):
    return sum(batch)

start = time.perf_counter()
with mp.Pool(8) as pool:
    results = pool.map(batch_worker, batched)
total = time.perf_counter() - start

print(f"Batched: {total*1000:.2f}ms")  # Faster
```

**Reducing context switches:**


| Strategy | How | Benefit |
| :-- | :-- | :-- |
| **Batch tasks** | Combine small tasks | 10–100× fewer switches |
| **Use fewer workers** | Match CPU cores | Avoid oversubscription |
| **CPU affinity** | Bind processes to cores | Reduce cache misses |
| **Longer tasks** | ≥ 10ms work per task | Negligible switch overhead |

**Oversubscription penalty:**

```python
import multiprocessing as mp
import time

def cpu_work():
    return sum(i * i for i in range(1000000))

cores = mp.cpu_count()

# GOOD: Workers = cores
start = time.perf_counter()
with mp.Pool(cores) as pool:
    results = pool.map(cpu_work, range(cores))
good_time = time.perf_counter() - start

# BAD: Workers = 2× cores (oversubscribed)
start = time.perf_counter()
with mp.Pool(cores * 2) as pool:
    results = pool.map(cpu_work, range(cores * 2))
bad_time = time.perf_counter() - start

print(f"Optimal (={cores}): {good_time:.3f}s")
print(f"Oversubscribed (={cores*2}): {bad_time:.3f}s")
print(f"Penalty: {(bad_time/good_time - 1)*100:.1f}%")
```


### CPU affinity

**What is CPU affinity?**

Binding a process to specific CPU cores to reduce cache misses and context switching.

**Python CPU affinity (Linux):**

```python
import multiprocessing as mp
import os

def worker(idx):
    pid = os.getpid()
    # Get current affinity
    cores = os.sched_getaffinity(pid)
    print(f"Worker {idx} PID {pid} affinity: {cores}")

mp.set_start_method('spawn')
with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**Set CPU affinity:**

```python
import os

def set_affinity(pid, cores):
    os.sched_setaffinity(pid, cores)

# Bind worker to CPU 0
p = multiprocessing.Process(target=worker)
p.start()
set_affinity(p.pid, {0})  # Only CPU 0
p.join()
```

**Affinity benefits:**


| Scenario | Without affinity | With affinity | Improvement |
| :-- | :-- | :-- | :-- |
| 4 cores, 4 workers | Random mapping | 1 worker per core | 10–30% |
| Hot data in cache | Cache misses | Cache retained | 20–50% |
| Long-running tasks | Context switches | Stable mapping | 15–40% |

**Python wrapper for affinity:**

```python
import multiprocessing as mp
import os

def worker_with_affinity(idx, core):
    os.sched_setaffinity(os.getpid(), {core})
    cores = os.sched_getaffinity(os.getpid())
    print(f"Worker {idx} bound to CPU {cores}")

cores = range(mp.cpu_count())
with mp.Pool(mp.cpu_count()) as pool:
    results = pool.starmap(worker_with_affinity, 
                          [(i, c) for i, c in enumerate(cores)])
```

**Platform differences:**


| Platform | Affinity support | API |
| :-- | :-- | :-- |
| Linux | ✅ Full | `os.sched_getaffinity()`, `os.sched_setaffinity()` |
| macOS | ⚠️ Limited | `os.process_input_quota()` (partial) |
| Windows | ✅ Full | `psutil.Process().affinity` |

**Windows affinity (using `psutil`):**

```python
import psutil
import multiprocessing as mp

def worker(idx):
    process = psutil.Process()
    process.affinity = {0}  # Bind to CPU 0
    print(f"Worker {idx} affinity: {process.affinity}")

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```


***

## Performance Profiling

### Measuring speedup

**Speedup formula:**

$$
\text{Speedup} = \frac{T_{\text{sequential}}}{T_{\text{parallel}}}
$$

Where:

- $T_{\text{sequential}}$ = Time with 1 process
- $T_{\text{parallel}}$ = Time with $N$ processes

**Ideal vs real speedup:**


| Processes | Ideal Speedup | Real Speedup (CPU-bound) | Real Speedup (I/O-bound) |
| :-- | :-- | :-- | :-- |
| 2 | 2× | 1.7–1.9× | 1.9–2× |
| 4 | 4× | 3.0–3.7× | 3.8–4× |
| 8 | 8× | 5.5–7.0× | 7.5–8× |
| 16 | 16× | 8–12× | 15–16× |

**Benchmark script:**

```python
import multiprocessing as mp
import time

def cpu_work(n):
    return sum(i * i for i in range(n))

data = [10000000] * 10  # 10 tasks, 10M iterations each

# Sequential
start = time.perf_counter()
sequential_results = [cpu_work(n) for n in data]
sequential_time = time.perf_counter() - start

# Parallel
start = time.perf_counter()
with mp.Pool(4) as pool:
    parallel_results = pool.map(cpu_work, data)
parallel_time = time.perf_counter() - start

speedup = sequential_time / parallel_time

print(f"Sequential: {sequential_time:.3f}s")
print(f"Parallel (4 workers): {parallel_time:.3f}s")
print(f"Speedup: {speedup:.2f}x")
print(f"Efficiency: {speedup/4*100:.1f}%")
```

**Efficiency calculation:**

$$
\text{Efficiency} = \frac{\text{Speedup}}{N} \times 100\%
$$

Where $N$ = number of processes.

### Benchmarking

**`timeit` for multiprocessing:**

```python
import multiprocessing as mp
import timeit

def cpu_work(n):
    return sum(i * i for i in range(n))

# Sequential timing
seq_time = timeit.timeit(lambda: [cpu_work(1000000) for _ in range(10)], number=1)

# Parallel timing
def parallel_work():
    with mp.Pool(4) as pool:
        return pool.map(cpu_work, [1000000] * 10)

par_time = timeit.timeit(parallel_work, number=1)

print(f"Sequential: {seq_time:.3f}s")
print(f"Parallel: {par_time:.3f}s")
print(f"Speedup: {seq_time/par_time:.2f}x")
```

**Comprehensive benchmark:**

```python
import multiprocessing as mp
import time
import numpy as np

def benchmark(work_fn, data, n_workers=[1, 2, 4, 8]):
    results = {}
    
    # Sequential
    start = time.perf_counter()
    sequential = [work_fn(x) for x in data]
    seq_time = time.perf_counter() - start
    results[1] = seq_time
    
    # Parallel
    for n in n_workers[1:]:
        start = time.perf_counter()
        with mp.Pool(n) as pool:
            parallel = pool.map(work_fn, data)
        par_time = time.perf_counter() - start
        results[n] = par_time
    
    return results, seq_time

def matrix_multiply(size):
    A = np.random.rand(size, size)
    B = np.random.rand(size, size)
    return A @ B

data = [500] * 10  # 10 matrices, 500×500

results, seq_time = benchmark(matrix_multiply, data)

print("Benchmark Results:")
print(f"N | Time (s) | Speedup | Efficiency")
for n, t in results.items():
    speedup = seq_time / t
    eff = speedup / n * 100
    print(f"{n} | {t:.3f} | {speedup:.2f}x | {eff:.1f}%")
```

**Benchmarking pitfalls:**


| Pitfall | Effect | Fix |
| :-- | :-- | :-- |
| **Cold start** | First run slower | Warm up pool first |
| **Serialization** | Skews small tasks | Batch or use shared memory |
| **Oversubscription** | Slower than sequential | Match workers to cores |
| **Garbage collection** | Adds noise | Run multiple iterations |
| **I/O contention** | Limits speedup | Use async I/O or separate threads |

### Profiling tools

**`cProfile` for multiprocessing:**

```python
import multiprocessing as mp
import cProfile
import pstats

def cpu_work(n):
    return sum(i * i for i in range(n))

def profile_parallel():
    profiler = cProfile.Profile()
    profiler.enable()
    
    with mp.Pool(4) as pool:
        results = pool.map(cpu_work, [1000000] * 10)
    
    profiler.disable()
    
    stats = pstats.Stats(profiler)
    stats.sort_stats('cumulative')
    stats.print_stats()

profile_parallel()
```

**Limitation:** `cProfile` profiles the parent process, not workers.

**Profile workers separately:**

```python
import multiprocessing as mp
import cProfile
import pstats
import os

def cpu_work(n):
    return sum(i * i for i in range(n))

def worker_with_profile(n):
    profiler = cProfile.Profile()
    profiler.enable()
    
    result = cpu_work(n)
    
    profiler.disable()
    
    # Save profile to file
    filename = f"profile_worker_{os.getpid()}.pkl"
    profiler.dump_stats(filename)
    
    return result

with mp.Pool(4) as pool:
    results = pool.map(worker_with_profile, [1000000] * 10)

# Analyze worker profiles
for i in range(4):
    stats = pstats.Stats(f"profile_worker_{i+1}.pkl")
    stats.sort_stats('cumulative')
    print(f"\n=== Worker {i+1} ===")
    stats.print_stats()
```

**`py-spy` for live profiling:**

```bash
# Install
pip install py-spy

# Profile running multiprocessing process
py-spy dump --pid <parent_pid>
py-spy record -o profile.svg --pid <parent_pid>
```

**`multiprocessing`-specific profiler:**

```python
import multiprocessing as mp
import time

class ProfilingPool(mp.Pool):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.times = {}
    
    def map(self, func, iterable, chunksize=None):
        start = time.perf_counter()
        results = super().map(func, iterable, chunksize)
        total = time.perf_counter() - start
        self.times['total'] = total
        return results

def cpu_work(n):
    return sum(i * i for i in range(n))

pool = ProfilingPool(4)
results = pool.map(cpu_work, [1000000] * 10)

print(f"Total time: {pool.times['total']:.3f}s")
```

**Alternative: `line_profiler`:**

```bash
pip install line_profiler
```

```python
from line_profiler import LineProfiler
import multiprocessing as mp

def cpu_work(n):
    total = 0
    for i in range(n):
        total += i * i
    return total

def profile_worker():
    lp = LineProfiler()
    lp.add_function(cpu_work)
    lp.run('cpu_work(1000000)')
    lp.print_stats()

profile_worker()
```


***

## Scaling Limits

### Amdahl's Law

**Amdahl's Law formula:**

$$
\text{Speedup} = \frac{1}{(1 - P) + \frac{P}{N}}
$$

Where:

- $P$ = Parallelizable fraction (0–1)
- $N$ = Number of processors

**Example calculations:**


| Parallelizable ($P$) | 2 cores | 4 cores | 8 cores | 16 cores |
| :-- | :-- | :-- | :-- | :-- |
| 50% | 1.33× | 1.57× | 1.78× | 1.94× |
| 75% | 1.60× | 2.22× | 2.86× | 3.43× |
| 90% | 1.82× | 2.73× | 3.76× | 4.76× |
| 95% | 1.90× | 3.08× | 4.88× | 6.90× |
| 99% | 1.98× | 3.57× | 6.25× | 10.0× |
| 100% | 2× | 4× | 8× | 16× |

**Practical implication:**

Even 1% serial code limits 16-core speedup to 10×:

$$
\text{Speedup} = \frac{1}{0.01 + \frac{0.99}{16}} = \frac{1}{0.01 + 0.062} = \frac{1}{0.072} \approx 13.9\times
$$

**Amdahl's Law in Python:**

```python
def amdahl_speedup(parallel_frac, n_cores):
    """Calculate speedup using Amdahl's Law"""
    serial_frac = 1 - parallel_frac
    return 1 / (serial_frac + parallel_frac / n_cores)

# Plot speedup curves
import matplotlib.pyplot as plt

cores = [1, 2, 4, 8, 16, 32]
parallels = [0.5, 0.75, 0.9, 0.95, 0.99, 1.0]

plt.figure(figsize=(10, 6))
for p in parallels:
    speedups = [amdahl_speedup(p, n) for n in cores]
    plt.plot(cores, speedups, label=f'P={p:.2f}')

plt.xlabel('Number of Cores')
plt.ylabel('Speedup')
plt.title('Amdahl\'s Law: Speedup vs Parallelizable Fraction')
plt.legend()
plt.grid(True)
plt.show()
```

**Identifying serial portions:**

```python
import multiprocessing as mp
import time

def mixed_work(n):
    # Serial part (10%)
    start = time.perf_counter()
    total = 0
    for i in range(n // 10):
        total += i
    serial_time = time.perf_counter() - start
    
    # Parallel part (90%)
    start = time.perf_counter()
    result = sum(i * i for i in range(n))
    parallel_time = time.perf_counter() - start
    
    return serial_time, parallel_time

data = [10000000] * 10

# Measure serial vs parallel
serial_times = []
parallel_times = []
for s, p in [mixed_work(n) for n in data]:
    serial_times.append(s)
    parallel_times.append(p)

print(f"Serial fraction: {sum(serial_times)/sum(serial_times+parallel_times)*100:.1f}%")
print(f"Parallel fraction: {sum(parallel_times)/sum(serial_times+parallel_times)*100:.1f}%")
```


### Bottlenecks

**Common multiprocessing bottlenecks:**


| Bottleneck | Cause | Detection | Fix |
| :-- | :-- | :-- | :-- |
| **Serialization** | Pickle overhead | High parent time, low worker time | Batch, shared memory |
| **Lock contention** | `Lock`/`Queue` blocking | Workers waiting on locks | Reduce locks, use more queues |
| **I/O blocking** | Disk/network_WAIT | Workers idle, high I/O wait | Async I/O, separate threads |
| **Oversubscription** | Workers > cores | Context switching, CPU @ 100% | Match workers to cores |
| **GIL in workers** | Threaded libs in workers | Workers not CPU-bound | Use C extensions, Cython |
| **Memory fragmentation** | Large allocations | High memory, slow alloc | Pre-allocate, shared memory |
| **Task imbalance** | Uneven task sizes | Some workers idle | Static scheduling, chunking |

**Detecting serialization bottleneck:**

```python
import multiprocessing as mp
import time

def serial_bottleneck():
    parent_start = time.perf_counter()
    
    with mp.Pool(4) as pool:
        # Small tasks = high serialize overhead
        results = pool.map(lambda x: x * 2, range(1000))
    
    parent_end = time.perf_counter()
    print(f"Parent time: {parent_end - parent_start:.3f}s (serialize dominates)")

serial_bottleneck()
```

**Detecting lock contention:**

```python
import multiprocessing as mp
import time
from multiprocessing import Lock

def lock_bottleneck():
    lock = Lock()
    counter = 0
    
    def worker():
        for _ in range(10000):
            lock.acquire()  # Contention point
            counter += 1
            lock.release()
    
    start = time.perf_counter()
    with mp.Pool(4) as pool:
        pool.map(worker, range(4))
    print(f"Lock contention time: {time.perf_counter() - start:.3f}s")

lock_bottleneck()
```

**Fix: Reduce lock contention:**

```python
import multiprocessing as mp
import time

def no_lock_worker():
    # Each worker has local counter (no lock!)
    local_count = 0
    for _ in range(10000):
        local_count += 1
    return local_count

start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(no_lock_worker, range(4))
total = sum(results)
print(f"No lock time: {time.perf_counter() - start:.3f}s")
print(f"Total: {total}")  # 40000
```

**Task imbalance bottleneck:**

```python
import multiprocessing as mp
import time

def uneven_work(n):
    time.sleep(n / 1000)  # Simulate variable work
    return n

# BAD: Highly uneven tasks
data = [10, 10, 10, 900]  # One task takes 900ms

start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(uneven_work, data)
print(f"Uneven time: {time.perf_counter() - start:.3f}s")  # ~900ms (slowest dominates)

# GOOD: Balanced tasks
data = [230, 230, 230, 230]

start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(uneven_work, data)
print(f"Balanced time: {time.perf_counter() - start:.3f}s")  # ~230ms
```

**Fix: Chunking for balance:**

```python
import multiprocessing as mp

def chunked_map(work_fn, data, n_workers):
    """Balance tasks by chunking"""
    chunk_size = len(data) // n_workers
    chunks = [data[i:i+chunk_size] for i in range(0, len(data), chunk_size)]
    
    with mp.Pool(n_workers) as pool:
        results = pool.map(lambda c: [work_fn(x) for x in c], chunks)
    
    return [r for chunk in results for r in chunk]
```


***

## Multiprocessing vs

### Threading

| Aspect | `multiprocessing` | `threading` |
| :-- | :-- | :-- |
| **GIL** | Bypasses GIL | Held by all threads |
| **CPU-bound** | ✅ Fast (true parallelism) | ❌ Slow (GIL contention) |
| **I/O-bound** | ⚠️ OK (overhead) | ✅ Fast (lightweight) |
| **Memory** | 2× per process (spawn) | Shared (1×) |
| **Safety** | ✅ Safe (isolated memory) | ⚠️ Unsafe (race conditions) |
| **Startup** | Slow (100ms+) | Fast (1ms) |
| **IPC** | Queues, pipes, shared memory | Shared memory (with locks) |
| **Platform** | All | All |

**When to use `multiprocessing`:**

```python
# CPU-bound: Use multiprocessing
import multiprocessing as mp

def cpu_work(n):
    return sum(i * i for i in range(n))

with mp.Pool(4) as pool:
    results = pool.map(cpu_work, [10000000] * 4)
```

**When to use `threading`:**

```python
# I/O-bound: Use threading
import threading
import time

def io_work(url):
    time.sleep(1)  # Simulate network
    return f"Done {url}"

threads = []
for url in ['a', 'b', 'c', 'd']:
    t = threading.Thread(target=io_work, args=(url,))
    t.start()
    threads.append(t)

for t in threads:
    t.join()
```

**GIL demonstration:**

```python
import multiprocessing as mp
import threading
import time

def cpu_work():
    return sum(i * i for i in range(10000000))

# Threading: GIL blocks parallelism
start = time.perf_counter()
threads = [threading.Thread(target=cpu_work) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
thread_time = time.perf_counter() - start

# Multiprocessing: True parallelism
start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(cpu_work, range(4))
proc_time = time.perf_counter() - start

print(f"Threading: {thread_time:.3f}s (GIL blocks)")
print(f"Multiprocessing: {proc_time:.3f}s (parallel)")
print(f"Speedup: {thread_time/proc_time:.2f}x")
```


### Asyncio

| Aspect | `multiprocessing` | `asyncio` |
| :-- | :-- | :-- |
| **Model** | Processes | Async functions |
| **CPU-bound** | ✅ Fast | ❌ Slow (single core) |
| **I/O-bound** | ⚠️ OK | ✅ Fast (cooperative) |
| **Memory** | High (processes) | Low (coroutines) |
| **Concurrency** | Parallel | Concurrent (single thread) |
| **API** | `Process`, `Pool` | `async def`, `await` |
| **Blocking** | Yes (processes) | No (async) |

**When to use `asyncio`:**

```python
# I/O-bound async: Use asyncio
import asyncio
import time

async def io_work(url):
    await asyncio.sleep(1)  # Non-blocking
    return f"Done {url}"

async def main():
    tasks = [io_work(url) for url in ['a', 'b', 'c', 'd']]
    results = await asyncio.gather(*tasks)
    return results

start = time.perf_counter()
results = asyncio.run(main())
print(f"Asyncio: {time.perf_counter() - start:.3f}s")
```

**Hybrid: multiprocessing + asyncio:**

```python
import multiprocessing as mp
import asyncio

def cpu_work(n):
    return sum(i * i for i in range(n))

async def io_then_cpu(url, n):
    await asyncio.sleep(0.1)  # I/O
    # CPU in separate process
    with mp.Pool(1) as pool:
        result = pool.map(cpu_work, [n])
    return result[0]

async def main():
    tasks = [io_then_cpu(url, 10000000) for url in ['a', 'b']]
    return await asyncio.gather(*tasks)

results = asyncio.run(main())
```


### Concurrent Futures

| Aspect | `multiprocessing` | `concurrent.futures` |
| :-- | :-- | :-- |
| **API** | Low-level (`Process`, `Pool`) | High-level (`ProcessPoolExecutor`) |
| **Processes** | `multiprocessing.Pool` | `ProcessPoolExecutor` |
| **Threads** | `threading` | `ThreadPoolExecutor` |
| **Unified** | No | Yes (same API) |
| **Async** | Manual | `as_completed()`, `wait()` |

**`concurrent.futures` wrapper:**

```python
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
import time

def cpu_work(n):
    return sum(i * i for i in range(n))

# ProcessPoolExecutor (multiprocessing)
start = time.perf_counter()
with ProcessPoolExecutor(4) as executor:
    results = executor.map(cpu_work, [10000000] * 4)
proc_time = time.perf_counter() - start

# ThreadPoolExecutor (threading)
start = time.perf_counter()
with ThreadPoolExecutor(4) as executor:
    results = executor.map(cpu_work, [10000000] * 4)
thread_time = time.perf_counter() - start

print(f"ProcessPool: {proc_time:.3f}s")
print(f"ThreadPool: {thread_time:.3f}s (GIL blocks)")
```

**Advanced `futures` features:**

```python
from concurrent.futures import ProcessPoolExecutor, as_completed, wait, FIRST_COMPLETED

def work(n):
    return n * 2

with ProcessPoolExecutor(4) as executor:
    # Submit individually
    futures = [executor.submit(work, i) for i in range(10)]
    
    # Process as completed
    for future in as_completed(futures):
        print(f"Result: {future.result()}")
    
    # Wait for all
    wait(futures)
```

**`multiprocessing` vs `futures`:**


| Feature | `multiprocessing.Pool` | `ProcessPoolExecutor` |
| :-- | :-- | :-- |
| `map()` | ✅ Yes | ✅ Yes |
| `map_async()` | ✅ Yes | ❌ No (use `submit`) |
| `apply_async()` | ✅ Yes | ✅ Yes (`submit`) |
| `iterable` chunking | ✅ `chunksize` | ✅ Auto-chunk |
| `as_completed()` | ❌ Manual | ✅ Built-in |
| Error handling | `Exception` in result | `future.exception()` |

### Joblib

| Aspect | `multiprocessing` | `joblib` |
| :-- | :-- | :-- |
| **API** | Manual (`Pool`, `Process`) | Simple (`parallel`) |
| **Persistence** | No | ✅ Yes (`Memory`) |
| **NumPy** | Manual shared memory | ✅ Auto (`memmapping`) |
| **Caching** | Manual | ✅ Built-in |
| **Progress** | Manual | ✅ `Parallel(nclose=...)` |

**Joblib simple API:**

```python
from joblib import Parallel, delayed
import time

def cpu_work(n):
    return sum(i * i for i in range(n))

# Simple parallel
start = time.perf_counter()
results = Parallel(n_jobs=4)(delayed(cpu_work)(10000000) for _ in range(4))
joblib_time = time.perf_counter() - start

print(f"Joblib: {joblib_time:.3f}s")
```

**Joblib caching:**

```python
from joblib import Memory
import time

memory = Memory(location='./joblib_cache', verbose=0)

@memory.cache
def costly_work(n):
    time.sleep(1)  # Simulate slow work
    return sum(i * i for i in range(n))

# First call: 1s
start = time.perf_counter()
result1 = costly_work(10000000)
print(f"First: {time.perf_counter() - start:.3f}s")

# Second call: cached (0s)
start = time.perf_counter()
result2 = costly_work(10000000)
print(f"Cached: {time.perf_counter() - start:.3f}s")
```

**Joblib NumPy memmapping:**

```python
from joblib import Parallel, delayed
import numpy as np

# Large array auto-mapped to disk (no memory duplication)
large_array = np.random.rand(100000000)  # 800MB

def process_chunk(chunk):
    return chunk.sum()

results = Parallel(n_jobs=4, backend='loky')(
    delayed(process_chunk)(large_array[i:i+10000000]) 
    for i in range(0, 100000000, 10000000)
)
```

**When to use Joblib:**

- Machine learning pipelines (scikit-learn)
- NumPy array processing
- Caching expensive computations
- Simple parallel loops


### Dask

| Aspect | `multiprocessing` | `Dask` |
| :-- | :-- | :-- |
| **API** | Manual | Task graphs |
| **Scaling** | Single machine | Distributed (cluster) |
| **Lazy** | No | ✅ Yes (`.compute()`) |
| **NumPy/Pandas** | Manual | ✅ Native support |
| **Fault tolerance** | Manual | ✅ Automatic |

**Dask simple API:**

```python
import dask.array as da
import time

# Dask array (lazy, parallel)
arr = da.random.rand(100000000, chunks=10000000)  # 800MB, 10 chunks

start = time.perf_counter()
result = arr.sum().compute()  # Parallel execution
dask_time = time.perf_counter() - start

print(f"Dask: {dask_time:.3f}s")
```

**Dask distributed:**

```python
from dask.distributed import Client
import dask.array as da

# Connect to cluster
client = Client('scheduler-address:8786')

arr = da.random.rand(1000000000, chunks=100000000)
result = arr.sum().compute()  # Runs on cluster
```

**Dask vs multiprocessing:**

```python
import multiprocessing as mp
import dask.array as da
import numpy as np
import time

def cpu_work(arr):
    return arr.sum()

# NumPy array
arr = np.random.rand(100000000)

# Multiprocessing
start = time.perf_counter()
with mp.Pool(4) as pool:
    results = pool.map(cpu_work, [arr] * 4)
mp_time = time.perf_counter() - start

# Dask (lazy, parallel)
dask_arr = da.from_numpy(arr, chunks=10000000)
start = time.perf_counter()
result = dask_arr.sum().compute()
dask_time = time.perf_counter() - start

print(f"Multiprocessing: {mp_time:.3f}s")
print(f"Dask: {dask_time:.3f}s")
```

**When to use Dask:**

- Large NumPy/Pandas arrays
- Distributed computing
- Complex task graphs
- Machine learning at scale


### Ray

| Aspect | `multiprocessing` | `Ray` |
| :-- | :-- | :-- |
| **API** | Manual | `@ray.remote` |
| **Scaling** | Single machine | Distributed |
| **Async** | Manual | ✅ Native |
| **ML** | Manual | ✅ Native (RL, ML) |
| **Fault tolerance** | Manual | ✅ Automatic |

**Ray simple API:**

```python
import ray
import time

ray.init()

@ray.remote
def cpu_work(n):
    return sum(i * i for i in range(n))

start = time.perf_counter()
results = ray.get([cpu_work.remote(10000000) for _ in range(4)])
ray_time = time.perf_counter() - start

print(f"Ray: {ray_time:.3f}s")
```

**Ray distributed:**

```python
import ray

ray.init(address='auto')  # Connect to cluster

@ray.remote
def train_model(model_id):
    # Train on separate node
    return model_id

results = ray.get([train_model.remote(i) for i in range(100)])
```

**Ray async:**

```python
import ray
import asyncio

ray.init()

@ray.remote
async def async_work(n):
    await asyncio.sleep(0.1)
    return n * 2

async def main():
    results = await ray.get([async_work.remote(i) for i in range(10)])
    return results

results = asyncio.run(main())
```

**When to use Ray:**

- Distributed ML training
- Reinforcement learning
- Async workloads
- Complex task dependencies

***

## Production Deployment

### Logging

**Multiprocessing logging problem:**

```python
import multiprocessing as mp
import logging

logging.basicConfig(level=logging.INFO)

def worker(idx):
    logging.info(f"Worker {idx} started")  #⚠️ Race condition!

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**Solution: `QueueListener`**

```python
import multiprocessing as mp
import logging
from multiprocessing import Queue
from logging.handlers import QueueHandler, QueueListener

def setup_logging():
    queue = Queue(-1)
    queue_handler = QueueHandler(queue)
    
    root = logging.getLogger()
    root.addHandler(queue_handler)
    root.setLevel(logging.INFO)
    
    listener = QueueListener(queue, logging.StreamHandler())
    listener.start()
    
    return listener

listener = setup_logging()

def worker(idx):
    logging.info(f"Worker {idx} started")  # ✅ Safe

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))

listener.stop()
```

**File logging per process:**

```python
import multiprocessing as mp
import logging
import os

def worker(idx):
    # Separate log file per worker
    logger = logging.getLogger(f'worker_{idx}')
    logger.setLevel(logging.INFO)
    
    handler = logging.FileHandler(f'worker_{idx}.log')
    logger.addHandler(handler)
    
    logger.info(f"Worker {idx} PID {os.getpid()} started")

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**Structured logging:**

```python
import multiprocessing as mp
import logging
import json
from datetime import datetime

def log_structured(event, **kwargs):
    entry = {
        'timestamp': datetime.utcnow().isoformat(),
        'event': event,
        'pid': os.getpid(),
        **kwargs
    }
    logging.info(json.dumps(entry))

def worker(idx):
    log_structured('worker_start', worker_id=idx)
    # Process...
    log_structured('worker_end', worker_id=idx, result=idx*2)

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```


### Monitoring

**Process health monitoring:**

```python
import multiprocessing as mp
import time
import os

def worker(idx):
    time.sleep(1)
    return idx * 2

with mp.Pool(4) as pool:
    # Monitor workers
    for i, proc in enumerate(pool._workers):
        print(f"Worker {i}: PID={proc.pid}, alive={proc.is_alive()}, exitcode={proc.exitcode}")
    
    results = pool.map(worker, range(4))
    
    # Final status
    for i, proc in enumerate(pool._workers):
        print(f"Worker {i}: alive={proc.is_alive()}, exitcode={proc.exitcode}")
```

**Resource monitoring (using `psutil`):**

```python
import multiprocessing as mp
import psutil
import time

def worker(idx):
    time.sleep(1)
    return idx * 2

with mp.Pool(4) as pool:
    # Monitor CPU/memory
    for i, proc in enumerate(pool._workers):
        p = psutil.Process(proc.pid)
        print(f"Worker {i}: CPU={p.cpu_percent()}, Memory={p.memory_info().rss / 1024 / 1024:.1f}MB")
    
    results = pool.map(worker, range(4))
```

**Custom monitor class:**

```python
import multiprocessing as mp
import psutil
import time
from threading import Thread

class PoolMonitor:
    def __init__(self, pool, interval=1.0):
        self.pool = pool
        self.interval = interval
        self.running = False
        self.stats = []
    
    def start(self):
        self.running = True
        self.thread = Thread(target=self._monitor)
        self.thread.start()
    
    def stop(self):
        self.running = False
        self.thread.join()
    
    def _monitor(self):
        while self.running:
            stats = {}
            for i, proc in enumerate(self.pool._workers):
                if proc.is_alive():
                    p = psutil.Process(proc.pid)
                    stats[i] = {
                        'pid': proc.pid,
                        'cpu': p.cpu_percent(),
                        'memory_mb': p.memory_info().rss / 1024 / 1024
                    }
            self.stats.append(stats)
            time.sleep(self.interval)

def worker(idx):
    time.sleep(5)
    return idx * 2

pool = mp.Pool(4)
monitor = PoolMonitor(pool)
monitor.start()

results = pool.map(worker, range(4))

monitor.stop()
print(f"Monitor collected {len(monitor.stats)} samples")
```


### Debugging

**Common debugging issues:**


| Issue | Symptom | Debug |
| :-- | :-- | :-- |
| **Pickling error** | `pickle.PicklingError` | Check object is picklable |
| **Deadlock** | Workers hang forever | Add timeouts, use `trace` |
| **Race condition** | Incorrect results | Use `Lock`, `Queue` |
| **Memory leak** | Growing RAM | Profile with `tracemalloc` |
| **Signal handling** | Unexpected exit | Use `signal.signal()` |

**Debug with `trace`:**

```python
import multiprocessing as mp
import trace

# Enable tracing
traceer = trace.Trace(count=False, trace=True)
traceer.run('pool.map(worker, range(4))')
```

**Debug with `faulthandler`:**

```python
import multiprocessing as mp
import faulthandler
import signal

faulthandler.register(signal.SIGUSR1)  # Dump stack on SIGUSR1

def worker(idx):
    import time
    time.sleep(10)  # Hang for debugging
    return idx * 2

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**Print from workers:**

```python
import multiprocessing as mp
import os

def worker(idx):
    print(f"[Worker {idx} PID {os.getpid()}] Starting")  # ✅ Visible
    return idx * 2

with mp.Pool(4) as pool:
    results = pool.map(worker, range(4))
```

**Debug hangs:**

```python
import multiprocessing as mp
import time

def worker(idx):
    time.sleep(10)
    return idx * 2

with mp.Pool(4) as pool:
    # Add timeout
    try:
        results = pool.map(worker, range(4), timeout=5)  # 5s timeout
    except mp.TimeoutError:
        print("Timeout! Worker hung")
        pool.terminate()  # Kill workers
```


### Error recovery

**Error in worker:**

```python
import multiprocessing as mp

def worker(idx):
    if idx == 2:
        raise ValueError(f"Worker {idx} failed!")
    return idx * 2

with mp.Pool(4) as pool:
    try:
        results = pool.map(worker, range(4))
    except Exception as e:
        print(f"Error: {e}")
        # Pool automatically terminates
```

**Graceful error handling:**

```python
import multiprocessing as mp
from concurrent.futures import ProcessPoolExecutor, as_completed

def worker(idx):
    if idx == 2:
        raise ValueError(f"Worker {idx} failed!")
    return idx * 2

with ProcessPoolExecutor(4) as executor:
    futures = [executor.submit(worker, i) for i in range(4)]
    
    results = []
    errors = []
    
    for future in as_completed(futures):
        try:
            results.append(future.result())
        except Exception as e:
            errors.append((future, e))

print(f"Results: {results}")
print(f"Errors: {len(errors)}")
```

**Retry failed tasks:**

```python
import multiprocessing as mp
import time

def worker(idx):
    if idx == 2 and idx < 3:  # Fail first attempt
        raise ValueError("Transient failure")
    return idx * 2

def retry_map(pool, func, iterable, max_retries=3):
    items = list(iterable)
    results = [None] * len(items)
    failures = set(range(len(items)))
    
    for attempt in range(max_retries):
        if not failures:
            break
        
        remaining = [items[i] for i in failures]
        indices = list(failures)
        
        try:
            partial = pool.map(func, remaining)
            for i, result in zip(indices, partial):
                results[i] = result
                failures.remove(i)
        except Exception as e:
            print(f"Attempt {attempt+1} failed: {e}")
    
    if failures:
        raise RuntimeError(f"Failed after {max_retries} retries: {failures}")
    
    return results

with mp.Pool(4) as pool:
    results = retry_map(pool, worker, range(4), max_retries=3)```

