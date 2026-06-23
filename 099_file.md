<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Multiprocessing IPC

## Table of Contents

- [Why IPC Is Needed](#why-ipc-is-needed)
- [Pipe](#pipe)
- [Queue](#queue)
- [SimpleQueue](#simplequeue)
- [JoinableQueue](#joinablequeue)
- [Manager Queues](#manager-queues)
- [Connection Objects](#connection-objects)
- [Serialization](#serialization)
- [Sending Complex Objects](#sending-complex-objects)
- [Message Passing Patterns](#message-passing-patterns)
- [IPC Performance](#ipc-performance)
- [Common Mistakes](#common-mistakes)
- [Best Practices](#best-practices)
- [Interview Questions](#interview-questions)
- [Exercises](#exercises)


## Why IPC Is Needed

In multiprocessing, each process has its own memory space, so one process cannot directly read or mutate another process’s variables. Python’s multiprocessing package therefore uses message passing, typically through `Pipe()` or `Queue()`, to exchange data between processes.[^1_1][^1_2]

### Process isolation

Process isolation improves safety and robustness because a crash in one process usually does not bring down the others. It also reduces accidental interference, since processes do not share the same memory by default.[^1_2]

### Memory separation

Because each process has separate memory, you cannot pass objects by reference the way you do between threads. Data must be copied or serialized, which is why IPC in multiprocessing is tied closely to pickling and byte transfer.[^1_3][^1_2]

## Pipe

A `Pipe()` creates a pair of connection objects connected by an OS-level pipe. By default it is duplex, meaning both ends can send and receive messages.[^1_1][^1_2]

### `Pipe()`

`multiprocessing.Pipe()` returns `(conn1, conn2)`, where each `Connection` object represents one end of the communication channel.[^1_2][^1_1]

```python
from multiprocessing import Pipe, Process

def worker(conn):
    conn.send("hello from child")
    msg = conn.recv()
    print("child got:", msg)
    conn.close()

if __name__ == "__main__":
    parent_conn, child_conn = Pipe()
    p = Process(target=worker, args=(child_conn,))
    p.start()

    print("parent got:", parent_conn.recv())
    parent_conn.send("hello from parent")

    p.join()
    parent_conn.close()
```


### Duplex communication

With the default `duplex=True`, both ends can both send and receive. If `duplex=False`, the pipe is one-way: one end can only receive and the other can only send.[^1_1]

### `send()`

`send()` transmits a Python object through the connection. Internally, the object must be serialized before being written to the pipe.[^1_3][^1_2]

### `recv()`

`recv()` blocks until a message is available, then returns the deserialized Python object.[^1_1]

### `poll()`

`poll()` checks whether a message is waiting before calling `recv()`. It is useful to avoid blocking indefinitely or to implement timeouts.[^1_2]

```python
if parent_conn.poll(1.0):
    print(parent_conn.recv())
else:
    print("no message within 1 second")
```


### Advantages

- Simple and low-level.
- Fast for point-to-point communication.
- Good when exactly two processes need to talk.[^1_4]


### Limitations

- Best suited for two endpoints, not many producers and consumers.
- Requires careful coordination of send/recv order.
- Less convenient than `Queue` for general message passing.[^1_4][^1_1]


## Queue

`multiprocessing.Queue()` is a process-safe FIFO queue designed for sharing data between processes.[^1_5][^1_1]

### `Queue()`

A queue is usually the easiest IPC mechanism for producer-consumer style programs. Internally, it uses a pipe plus locks/semaphores, and a feeder thread transfers buffered objects into the pipe.[^1_1]

```python
from multiprocessing import Queue, Process

def producer(q):
    q.put("task-1")
    q.put("task-2")

def consumer(q):
    while True:
        item = q.get()
        print("got:", item)
        if item == "STOP":
            break

if __name__ == "__main__":
    q = Queue()
    p1 = Process(target=producer, args=(q,))
    p2 = Process(target=consumer, args=(q,))
    p1.start()
    p2.start()
    p1.join()
    q.put("STOP")
    p2.join()
```


### `put()`

`put()` adds an item to the queue. The object is serialized and buffered before being sent to the underlying pipe.[^1_3][^1_1]

### `get()`

`get()` removes and returns the next item in FIFO order. It blocks by default until an item is available.[^1_1]

### `empty()`

`empty()` returns whether the queue appears empty, but it is not fully reliable in concurrent programs because another process may add or remove items immediately after the check.[^1_2]

### `full()`

`full()` checks whether the queue has reached its configured maximum size, but like `empty()`, it should not be treated as a strict guarantee under concurrency.[^1_2]

### `qsize()`

`qsize()` returns an approximate item count, but it may be unsupported or unreliable on some platforms.[^1_2]

### Examples

```python
from multiprocessing import Process, Queue

def worker(q, n):
    q.put(n * n)

if __name__ == "__main__":
    q = Queue()
    procs = [Process(target=worker, args=(q, i)) for i in range(5)]
    for p in procs:
        p.start()
    results = [q.get() for _ in procs]
    for p in procs:
        p.join()
    print(results)
```


## SimpleQueue

`SimpleQueue` is a lighter queue variant with a smaller API surface than `Queue`. It is useful when you only need basic FIFO message passing and do not need advanced task-tracking features.[^1_2]

Use it when:

- You want simpler semantics.
- You do not need `task_done()` / `join()` style coordination.
- You want a lighter-weight queue for straightforward producer-consumer messaging.[^1_2]


## JoinableQueue

`JoinableQueue` extends queue behavior with task tracking. A consumer calls `task_done()` after processing each item, and the producer or coordinator can call `join()` to wait until all queued tasks have been completed.[^1_2]

```python
from multiprocessing import JoinableQueue, Process

def worker(q):
    while True:
        item = q.get()
        if item is None:
            q.task_done()
            break
        print("processing", item)
        q.task_done()

if __name__ == "__main__":
    q = JoinableQueue()
    p = Process(target=worker, args=(q,))
    p.start()

    for i in range(3):
        q.put(i)
    q.put(None)

    q.join()
    p.join()
```

Key idea: `join()` waits until every `put()` has a matching `task_done()`.

## Manager Queues

A `Manager()` creates a server process that hosts shared objects accessible through proxies. Manager-backed queues are useful when you need a queue-like object that can be shared in more dynamic or remote-friendly ways than a plain queue.[^1_2]

Use manager queues when:

- You need easier sharing of state across processes.
- You need proxy-based access to shared objects.
- Convenience matters more than raw speed.

Tradeoff: manager proxies are typically slower than direct `Queue` objects because calls go through an extra server process.

## Connection Objects

`Pipe()` returns `Connection` objects, and these objects provide the low-level send/receive interface for IPC. They are the core abstraction underneath pipe-based message passing.[^1_1][^1_2]

Common methods:

- `send(obj)`: serialize and transmit an object.
- `recv()`: receive and deserialize an object.
- `poll([timeout])`: check for available data.
- `close()`: close the connection.

Connection objects are ideal when you want explicit control over one-to-one communication and readiness checks.

## Serialization

IPC in multiprocessing depends on serialization because the receiving process cannot access the sender’s live Python objects directly. Python commonly uses Pickle for this object transfer.[^1_3][^1_2]

### Pickle

Pickle converts Python objects into a byte stream and reconstructs them on the receiving side. This works well for many built-in types and user-defined classes that are picklable.[^1_3]

### Object transfer

When you call `send()` or `put()`, the object is serialized, moved through the communication channel, then deserialized in the target process.[^1_3][^1_2]

### Performance costs

Serialization has overhead:

- Large objects take longer to pickle and unpickle.
- Deeply nested structures increase transfer cost.
- Repeatedly sending the same big object is inefficient.[^1_3]


## Sending Complex Objects

Complex Python objects can usually be sent if they are picklable. The key requirement is that the object’s class and contained data can be serialized correctly.[^1_3][^1_2]

### Classes

Custom classes can be sent if they are defined at module scope and their attributes are picklable.

```python
from multiprocessing import Process, Queue

class Job:
    def __init__(self, name, priority):
        self.name = name
        self.priority = priority

def worker(q):
    job = q.get()
    print(job.name, job.priority)

if __name__ == "__main__":
    q = Queue()
    q.put(Job("build", 5))
    p = Process(target=worker, args=(q,))
    p.start()
    p.join()
```


### Dataclasses

Dataclasses are often convenient because they are simple, structured, and usually picklable when they contain picklable fields.

```python
from dataclasses import dataclass

@dataclass
class Task:
    id: int
    title: str
```


### Nested structures

Lists, dictionaries, tuples, and combinations of them are commonly transferred without issue as long as all nested objects are picklable.[^1_3][^1_2]

Example payload:

```python
payload = {
    "user": {"id": 1, "name": "Asha"},
    "items": [1, 2, 3],
    "meta": ("fast", True)
}
```


## Message Passing Patterns

IPC is easiest to understand through common communication patterns.

### Producer Consumer

One or more producers generate work items and place them on a queue. One or more consumers pull items off the queue and process them.

Use this for:

- Job dispatch.
- Background workers.
- Decoupled pipelines.


### Pipeline

Work is split into stages. Output from one process becomes input to the next stage. This works well when tasks naturally progress through ordered transformations.

### Fan-out

One source process distributes work to many worker processes. This improves throughput when the workload can be parallelized.

### Fan-in

Many workers send results to one collector process. This is useful for aggregation, logging, or result reduction.

## IPC Performance

Performance depends heavily on message size, serialization cost, synchronization overhead, and queue contention. Pipes can be faster than queues in many cases, while queues are often more ergonomic.[^1_4]

### Bottlenecks

- Pickling large objects.
- Too many tiny messages.
- Excessive blocking on queue contention.
- A single bottleneck consumer.
- Manager proxies adding extra hops.


### Optimization

- Send small messages or task descriptors instead of large data blobs.
- Batch multiple records into one message.
- Use `Pipe()` for simple two-process exchanges when speed matters.
- Reuse workers instead of constantly spawning new ones.
- Keep shared state minimal and pass only what is necessary.
- Prefer immutable payloads where practical.


## Common Mistakes

- Calling `Queue.empty()` or `full()` as if they were perfectly reliable.
- Forgetting to close pipes and queues.
- Using non-picklable objects such as lambdas, open file handles, or local functions.
- Putting large objects on the queue repeatedly.
- Starting processes without the `if __name__ == "__main__":` guard.
- Expecting direct memory sharing between processes.
- Forgetting `task_done()` when using `JoinableQueue`.
- Blocking forever on `recv()` or `get()` without a timeout or `poll()`.


## Best Practices

- Use `Queue` for general producer-consumer workflows.
- Use `Pipe` for direct two-process communication.
- Keep payloads small and serializable.
- Define classes at module scope.
- Use the main-guard on every multiprocessing script.
- Prefer explicit shutdown signals such as sentinel values.
- Close resources explicitly when finished.
- Measure before optimizing, because the best IPC mechanism depends on workload shape.


## Interview Questions

1. Why can’t multiprocessing processes share variables directly?
2. What is the difference between `Pipe()` and `Queue()`?
3. Why is `Queue.empty()` unreliable?
4. What does `JoinableQueue.task_done()` do?
5. What kinds of objects can be sent through multiprocessing IPC?
6. Why is Pickle central to IPC in Python multiprocessing?
7. When would you choose `SimpleQueue` over `Queue`?
8. What is the difference between a manager queue and a regular queue?
9. Why is `Pipe()` often faster than `Queue()`?
10. What problems arise when transferring large objects?

## Exercises

1. Build a producer-consumer system with `Queue` and a sentinel value.
2. Create a two-way chat between two processes using `Pipe`.
3. Implement a three-stage pipeline: generate, transform, aggregate.
4. Use `JoinableQueue` to wait until all tasks finish.
5. Send a dataclass instance through a queue and reconstruct it in another process.
6. Benchmark `Pipe()` versus `Queue()` for small messages.
7. Create fan-out workers that split a list of tasks across multiple processes.
8. Build fan-in aggregation where multiple workers report into one collector.

## Practical Rule Set

- Use `Pipe` when you have exactly two endpoints and want direct, low-overhead communication.[^1_4][^1_1]
- Use `Queue` when multiple processes need to exchange work items safely and conveniently.[^1_5][^1_1]
- Use `JoinableQueue` when you need task completion tracking.
- Use manager queues when proxy-based shared access matters more than speed.
- Treat serialization as part of your design, not an implementation detail.[^1_3]


## Mental Model

Think of multiprocessing IPC as a postal system:

- `Pipe` is a direct tube between two offices.
- `Queue` is a shared mailbox with a sorter.
- Pickle is the packing material that turns objects into shippable parcels.
- `JoinableQueue` adds delivery tracking.
- Manager queues are centralized counters with clerks handling requests.

If you design around those ideas, most multiprocessing communication patterns become straightforward.
<span style="display:none">[^1_10][^1_6][^1_7][^1_8][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://www.cs.auckland.ac.nz/references/python/3.2.3-docs/library/multiprocessing.html

[^1_2]: https://docs.python.org/3/library/multiprocessing.html

[^1_3]: https://medium.com/@jwnx/multiprocessing-serialization-in-python-with-pickle-9844f6fa1812

[^1_4]: https://www.i-programmer.info/programming/195-python/16459-programmers-python-async-sharing-data.html?start=2

[^1_5]: https://realpython.com/ref/stdlib/multiprocessing/

[^1_6]: https://www.scribd.com/document/1002907587/Experiment-2-IPC

[^1_7]: https://codefinity.com/courses/v2/3ab6312a-e52b-4c3d-acf6-0b7f845f3d5e/6dde99c9-5223-4ed6-9f16-1fb6374ec22c/21d39671-855f-482f-abfd-c7d9ebc06fa1

[^1_8]: https://stackoverflow.com/questions/26025878/what-is-being-pickled-when-i-call-multiprocessing-process

[^1_9]: https://www.krython.com/tutorial/python/ipc-inter-process-communication

[^1_10]: https://www.reddit.com/r/learnpython/comments/hzg4sg/will_multiprocessing_pickle_its_arguments_on_each/

