<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Thread Synchronization

## Table of Contents

- [Introduction](#introduction)
- [Race Conditions](#race-conditions)
- [Thread Safety](#thread-safety)
- [Lock](#lock)
- [RLock](#rlock)
- [Semaphore](#semaphore)
- [BoundedSemaphore](#boundedsemaphore)
- [Event](#event)
- [Condition](#condition)
- [Barrier](#barrier)
- [Timer](#timer)
- [Deadlocks](#deadlocks)
- [Starvation](#starvation)
- [Livelocks](#livelocks)
- [Lock Ordering](#lock-ordering)
- [Thread-safe Programming Patterns](#thread-safe-programming-patterns)
- [Debugging Synchronization Problems](#debugging-synchronization-problems)
- [Interview Questions](#interview-questions)
- [Exercises](#exercises)
- [Summary](#summary)


## Introduction

Thread synchronization is the set of techniques used to control how multiple threads access shared data and shared resources. In Python, synchronization matters whenever threads can run at the same time and modify the same state, even if the code looks simple.

A good mental model is a busy kitchen: if two cooks try to use the same knife, stove, and ingredients without coordination, they can block each other or make a mess. Synchronization tools such as `Lock`, `RLock`, `Semaphore`, `Event`, and `Condition` help threads cooperate safely.

### Visual model

```mermaid
flowchart LR
    A[Thread 1] -->|shared state| S[(Shared Data)]
    B[Thread 2] -->|shared state| S
    C[Thread 3] -->|shared state| S
    L[Lock / Semaphore / Event] --> S
```

The diagram shows that several threads may target the same shared resource, while synchronization objects regulate access and coordination.

## Race Conditions

A race condition happens when the final result depends on the unpredictable timing of two or more threads. It usually appears when threads read, change, and write shared data without proper protection.

Race conditions occur because thread scheduling is nondeterministic. One thread may read a value, get paused, and then another thread changes that value before the first thread writes its own update back.

### Demo: lost update

```python
import threading

counter = 0

def add_one():
    global counter
    for _ in range(100000):
        counter += 1

threads = [threading.Thread(target=add_one) for _ in range(2)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(counter)
```

This code looks safe at a glance, but `counter += 1` is not one atomic action. It is a sequence of read, modify, and write steps, so two threads can interfere with each other and produce a smaller result than expected.

### Why it occurs

- Shared mutable state is accessed by more than one thread.
- At least one thread writes to that state.
- The access is not protected by a lock or other synchronization primitive.


### Typical symptoms

- Wrong totals.
- Missing or duplicated items.
- Intermittent failures that disappear during debugging.
- Bugs that appear only under load.


## Thread Safety

Thread safety means code behaves correctly when called from multiple threads at the same time. A thread-safe function may use locks internally, avoid shared state, or rely on immutable data.

Thread safety is not the same as atomicity. A thread-safe API can involve multiple steps, but it still guarantees correctness because it controls access to the shared resource.

### Thread-safe vs unsafe

- Unsafe: mutating shared lists, dicts, counters, or caches without coordination.
- Safer: using immutable values, local variables, message passing, or locks.


### Visual model

```mermaid
flowchart TD
    A[Shared mutable state?] --> B{Yes}
    B --> C[Use locks / queues / immutability]
    A --> D{No}
    D --> E[Usually thread-safe by design]
```


## Lock

A `Lock` is the most basic synchronization primitive. It allows only one thread to enter a critical section at a time.

### acquire()

`acquire()` tries to take the lock. If the lock is already held, the calling thread blocks until the lock becomes available, unless you use a timeout.

```python
lock.acquire()
try:
    # critical section
    pass
finally:
    lock.release()
```


### release()

`release()` frees the lock so another waiting thread can enter. Releasing a lock that is not held raises an error, so it should only be done by the thread that acquired it.

### Context manager usage

The recommended style is `with lock:` because it releases the lock even if an exception occurs.

```python
import threading

lock = threading.Lock()

with lock:
    # critical section
    pass
```


### Example: safe counter

```python
import threading

counter = 0
lock = threading.Lock()

def add_one():
    global counter
    for _ in range(100000):
        with lock:
            counter += 1

threads = [threading.Thread(target=add_one) for _ in range(2)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(counter)
```

The lock ensures only one thread updates `counter` at a time, removing the race condition.

## RLock

An `RLock` is a reentrant lock. The same thread can acquire it multiple times without deadlocking itself.

### Recursive locking

This matters when a function holding a lock calls another function that also needs the same lock. With a normal `Lock`, the second acquire would block forever. With an `RLock`, the owning thread can enter again and must release it the same number of times.

### Reentrant behavior

```python
import threading

lock = threading.RLock()

def outer():
    with lock:
        inner()

def inner():
    with lock:
        print("safe reentry")
```


### When to use it

Use `RLock` when nested calls may need the same lock, especially in object-oriented code where public methods call private helpers.

## Semaphore

A semaphore controls access to a resource pool. Instead of allowing only one thread in, it allows up to a fixed number of concurrent holders.

### Counting semaphore

A counting semaphore starts with a counter. Each `acquire()` decreases the count, and each `release()` increases it. If the count is zero, new threads block until another thread releases one permit.

### Limiting resources

Semaphores are useful for limiting database connections, file handles, API calls, or worker slots.

```python
import threading

pool = threading.Semaphore(3)

def use_resource():
    with pool:
        print("using one of three slots")
```


### Visual model

```mermaid
flowchart LR
    A[Thread 1] --> P1[Permit]
    B[Thread 2] --> P2[Permit]
    C[Thread 3] --> P3[Permit]
    D[Thread 4] -->|waits| S[Semaphore count = 0]
```


## BoundedSemaphore

`BoundedSemaphore` works like a semaphore, but it also checks that the internal count never goes above its initial value.

This is useful for catching bugs where code releases too many times. With a regular semaphore, extra releases can silently increase the count and hide a logic error.

```python
import threading

sem = threading.BoundedSemaphore(2)
```


## Event

An `Event` is a simple signal shared between threads. One thread sets the event, and other threads waiting on it can continue.

### Signaling between threads

`wait()` blocks until the event is set. `set()` marks it as ready, and `clear()` resets it.

```python
import threading
import time

event = threading.Event()

def worker():
    print("worker waiting")
    event.wait()
    print("worker started")

threading.Thread(target=worker).start()
time.sleep(1)
event.set()
```


### Common uses

- Start a group of threads at the same time.
- Tell workers to stop.
- Notify that initialization has finished.


## Condition

A `Condition` lets threads wait for a specific state change while holding a lock. It is stronger than an `Event` because it coordinates access to shared state, not just a one-bit signal.

### wait()

`wait()` releases the lock and blocks until another thread calls `notify()` or `notify_all()`. When it wakes up, it reacquires the lock before returning.

### notify()

`notify()` wakes one waiting thread. Use it when one item or one state transition should unblock one waiter.

### notify_all()

`notify_all()` wakes every waiting thread. Use it when all waiters should recheck the condition.

### Example: producer-consumer

```python
import threading

buffer = []
condition = threading.Condition()

def producer():
    with condition:
        buffer.append("item")
        condition.notify()

def consumer():
    with condition:
        while not buffer:
            condition.wait()
        item = buffer.pop()
        print(item)
```

Always check the predicate in a loop, not with a single `if`, because threads can wake up for reasons other than the exact state you were waiting for.

## Barrier

A `Barrier` blocks a group of threads until all of them reach the same point. Once the required number arrives, they all continue together.

This is useful for phased work such as simulation steps, parallel setup, or multi-stage algorithms.

```python
import threading

barrier = threading.Barrier(3)

def task():
    print("before barrier")
    barrier.wait()
    print("after barrier")
```

A barrier is like a checkpoint in a relay race: nobody crosses until the whole team is ready.

## Timer

A `Timer` runs a function after a delay in a separate thread.

```python
import threading

def hello():
    print("hello later")

t = threading.Timer(2.0, hello)
t.start()
```

Timers are useful for delayed actions, retries, or timeouts. They are not a replacement for a robust scheduling system when you need precise timing or large-scale job control.

## Deadlocks

A deadlock happens when two or more threads wait forever because each one holds a resource the other needs. No thread can make progress.

### Causes

- A thread acquires one lock and waits for another lock held by a different thread.
- Lock acquisition order differs across threads.
- A thread forgets to release a lock.
- Long critical sections increase the chance of circular waiting.


### Example

```python
import threading
import time

lock_a = threading.Lock()
lock_b = threading.Lock()

def t1():
    with lock_a:
        time.sleep(0.1)
        with lock_b:
            pass

def t2():
    with lock_b:
        time.sleep(0.1)
        with lock_a:
            pass
```

Here, `t1` can hold `lock_a` while waiting for `lock_b`, and `t2` can hold `lock_b` while waiting for `lock_a`.

### Prevention

- Use a consistent lock ordering.
- Keep critical sections small.
- Prefer higher-level constructs such as queues.
- Use timeouts where appropriate.
- Avoid holding one lock while calling unknown code.


## Starvation

Starvation happens when a thread keeps waiting because other threads repeatedly get the resource first. Unlike deadlock, the system is still moving, but one thread is unfairly denied progress.

This can happen with unfair scheduling, greedy locks, or poorly designed priority systems.

### Example scenario

A low-priority thread may repeatedly lose access to a shared resource because higher-priority threads keep arriving and taking it.

### Prevention

- Use fairer scheduling when available.
- Keep critical sections short.
- Reduce contention.
- Avoid priority bias in custom synchronization logic.


## Livelocks

A livelock happens when threads are not blocked, but they keep reacting to each other and still make no progress. The system is busy, but the useful work never finishes.

A simple analogy is two people stepping aside at the same time, then stepping back again, forever. They are active, but still stuck.

### Prevention

- Add random backoff.
- Reduce symmetrical behavior.
- Simplify coordination logic.


## Lock Ordering

Lock ordering means always acquiring multiple locks in the same global order. It is one of the most effective ways to avoid deadlocks.

### Rule of thumb

If every thread acquires `lock_a` before `lock_b`, then circular waiting cannot occur for that pair.

```python
with lock_a:
    with lock_b:
        pass
```

For large systems, document the order clearly and keep it consistent across the codebase.

## Thread-safe Programming Patterns

### 1. Prefer immutability

Immutable objects cannot be changed after creation, so they are naturally safer to share between threads.

### 2. Minimize shared state

The less shared mutable state you have, the fewer synchronization bugs you can create.

### 3. Use queues for communication

A queue is often better than a shared list because it provides a built-in handoff pattern between producer and consumer threads.

### 4. Protect all related state together

If two fields must change together, guard them with the same lock.

### 5. Keep critical sections short

Hold locks only for the smallest amount of time needed to preserve correctness.

### 6. Use timeouts

A timeout can prevent a thread from waiting forever and makes failures easier to detect.

### 7. Encapsulate synchronization

Wrap locking inside a class or module so callers cannot accidentally misuse shared state.

### Example: thread-safe bank account

```python
import threading

class BankAccount:
    def __init__(self, balance=0):
        self.balance = balance
        self._lock = threading.Lock()

    def deposit(self, amount):
        with self._lock:
            self.balance += amount

    def withdraw(self, amount):
        with self._lock:
            if self.balance >= amount:
                self.balance -= amount
                return True
            return False
```


## Debugging Synchronization Problems

Synchronization bugs are hard because they are often timing-sensitive and inconsistent. Start by making the problem reproducible, then reduce the code to the smallest failing example.

### Techniques

- Add logging around acquire and release points.
- Use timeouts to avoid permanent hangs during debugging.
- Inspect thread states with `threading.enumerate()`.
- Look for inconsistent lock ordering.
- Reduce the number of threads and inputs.
- Test under heavy load and repeated runs.


### Common clues

- A program hangs at shutdown.
- CPU usage is high but no progress is made.
- The bug disappears when prints are added.
- Errors vanish with a debugger because timing changes.


### Practical checklist

1. Identify all shared mutable state.
2. List every lock and the order in which it is acquired.
3. Check whether a condition predicate is always tested in a loop.
4. Confirm every acquire has a matching release.
5. Search for code paths that bypass cleanup.

## Interview Questions

1. What is the difference between a race condition and a deadlock?
2. Why is `with lock:` safer than calling `acquire()` and `release()` manually?
3. When would you choose `RLock` over `Lock`?
4. How does a `Semaphore` differ from a `Lock`?
5. Why should `Condition.wait()` be used in a loop?
6. How does lock ordering prevent deadlocks?
7. What is the difference between starvation and livelock?
8. When would you use `Event` instead of `Condition`?
9. What makes an API thread-safe?
10. How would you debug a program that occasionally hangs under load?

## Exercises

1. Write a thread-safe counter using `Lock`.
2. Implement a bounded resource pool with `Semaphore`.
3. Build a producer-consumer queue using `Condition`.
4. Create a start signal for five threads using `Event`.
5. Demonstrate a deadlock with two locks, then fix it using lock ordering.
6. Replace a nested `Lock` with `RLock` and explain why it works.
7. Add timeouts to a synchronization example and handle failure cleanly.
8. Write a small benchmark comparing unsafe and locked increments.

## Summary

Thread synchronization is about controlling access to shared state so threads can cooperate safely. `Lock` protects critical sections, `RLock` supports reentry, `Semaphore` limits concurrency, `Event` signals state changes, `Condition` coordinates waiting on predicates, `Barrier` synchronizes phases, and `Timer` schedules delayed work.

The most important habits are to reduce shared mutable state, keep lock ordering consistent, test condition checks in loops, and keep critical sections short. If you understand race conditions, deadlocks, starvation, and livelocks, you can design threaded Python code that is both correct and maintainable.

