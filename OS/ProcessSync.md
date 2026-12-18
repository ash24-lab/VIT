# Chapter 5 – Process Synchronization
## VITMEE Computer Science – Operating Systems

---

## 5.1 Introduction to Process Synchronization

**Process Synchronization** is a mechanism used by an operating system to coordinate multiple processes or threads that share resources, ensuring correct and consistent execution.

### Why is synchronization needed?

Multiple processes may:
- Access shared memory.
- Modify shared variables.
- Read or write shared files.
- Access shared devices.
- Update common data structures.

Without synchronization, incorrect results may occur.

### Example: Shared Variable

```c
int count = 5;
```

Two processes want to increment the variable:

```c
count = count + 1;
```

Expected result:

```text
5 + 1 + 1 = 7
```

However, both processes may read the old value before either writes the updated value.

| Step | Process | Operation | Count |
|---|---|---|---|
| 1 | P1 | Reads count | 5 |
| 2 | P2 | Reads count | 5 |
| 3 | P1 | Calculates 5 + 1 | 6 |
| 4 | P2 | Calculates 5 + 1 | 6 |
| 5 | P1 | Writes 6 | 6 |
| 6 | P2 | Writes 6 | 6 |

Final result = 6 instead of 7.

This is called a **Race Condition**.

---

## 5.2 Concurrent Processes

A concurrent process is a process that executes during an overlapping period with another process.

Multiple processes may execute:
- Simultaneously on different CPU cores.
- Interleaved on a single CPU through context switching.

### Types of Processes

**1. Independent Processes**

A process that does not share data or affect the execution of other processes.

Example: A calculator application and an unrelated music player.

**2. Cooperating Processes**

Processes that can affect or be affected by other processes. They may share data or communicate with one another.

Example: Producer and Consumer processes.

### Independent vs Cooperating Processes

| Independent Process | Cooperating Process |
|---|---|
| Does not share data with other processes | May share data |
| Does not directly affect other processes | Can affect other processes |
| Synchronization may not be required for shared data | Synchronization may be required |

**Important:** Process synchronization is especially important for cooperating processes.

---

## 5.3 Race Condition

A **Race Condition** occurs when multiple processes or threads access shared data concurrently, and the final result depends on the order or timing of their execution.

In simple words, two or more processes compete to access and modify shared data, potentially producing unpredictable results.

### Example

```c
int balance = 1000;
```

Two processes:
- P1 withdraws ₹500.
- P2 deposits ₹300.

Expected final balance:

```text
1000 - 500 + 300 = 800
```

If both processes read the old balance before either writes its result, one update may overwrite the other.

This is called a **Lost Update**.

### Prevention of Race Conditions

Synchronization mechanisms include:
- Mutex Locks.
- Semaphores.
- Monitors.
- Atomic Hardware Instructions.

---

## 5.4 Critical Section Problem

### What is a Critical Section?

A **Critical Section** is the part of a program where shared resources or shared data are accessed or modified.

Example:

```c
// Entry Section

count = count + 1;

// Exit Section
```

### Structure of a Process

A process that uses a critical section generally has four sections:

1. **Entry Section:** Requests permission to enter the critical section.
2. **Critical Section:** Accesses or modifies shared resources.
3. **Exit Section:** Releases access to the shared resource.
4. **Remainder Section:** Executes the remaining program instructions.

### Three Requirements of a Critical Section Solution

A correct solution must satisfy three conditions.

#### 1. Mutual Exclusion

Only one process can execute inside its critical section for a particular shared resource at a time.

If P1 is inside its critical section, P2 must wait before entering its own critical section that accesses the same resource.

**Remember:** Only one process at a time.

#### 2. Progress

If no process is inside the critical section and some processes want to enter, the selection of the next process must not be postponed indefinitely.

**Remember:** No unnecessary delay in deciding who enters next.

#### 3. Bounded Waiting

There must be a limit on how many times other processes can enter their critical sections after a process has requested entry, before that request is granted.

**Remember:** Prevents indefinite waiting and starvation.

### Comparison

| Requirement | Meaning |
|---|---|
| Mutual Exclusion | Only one process at a time |
| Progress | No unnecessary delay |
| Bounded Waiting | No indefinite waiting |

**VITMEE Important:** Memorize all three conditions.

---

## 5.5 Peterson's Solution

Peterson's Solution is a software-based solution to the critical section problem.

It is designed for **two processes only**.

The two processes are:
- P0
- P1

### Shared Variables

Peterson's solution uses two shared variables:

**1. flag[2]**

An array that indicates whether a process wants to enter its critical section.

- `flag[0] = true`: P0 wants to enter.
- `flag[1] = true`: P1 wants to enter.

**2. turn**

Indicates which process should get priority when both processes want to enter simultaneously.

### Peterson's Algorithm

**For Process P0:**

```c
flag[0] = true;
turn = 1;

while (flag[1] && turn == 1)
    ;

// Critical Section

flag[0] = false;

// Remainder Section
```

**For Process P1:**

```c
flag[1] = true;
turn = 0;

while (flag[0] && turn == 0)
    ;

// Critical Section

flag[1] = false;

// Remainder Section
```

### Working

Suppose P0 and P1 both want to enter their critical sections.

1. Both set their respective flags to `true`.
2. Both update the `turn` variable.
3. The last process to update `turn` gives priority to the other process.
4. One process enters the critical section.
5. The other process waits.
6. When the first process finishes, it sets its flag to `false`.
7. The waiting process can now enter.

### Important Exam Points

- Designed for two processes.
- Uses two shared variables: `flag[]` and `turn`.
- Software-based synchronization solution.
- Satisfies Mutual Exclusion, Progress and Bounded Waiting under the classical sequential-consistency assumptions.
- Uses Busy Waiting.

**Limitation:** Modern processors require appropriate memory-ordering guarantees for the classical algorithm to work correctly.

---

## 5.6 Hardware Synchronization

Operating systems use special hardware instructions to achieve synchronization.

These instructions perform operations atomically.

### What is an Atomic Operation?

An atomic operation is an operation that happens completely or not at all from the perspective of other processes.

Other processes cannot observe it halfway through.

### 1. Test-and-Set

Test-and-Set is an atomic hardware instruction used to implement locks.

Conceptually:

```c
boolean TestAndSet(boolean *lock)
{
    boolean old = *lock;
    *lock = true;
    return old;
}
```

It:
1. Returns the previous value of the lock.
2. Sets the lock to `true`.

Example:

```c
while (TestAndSet(&lock))
    ;

// Critical Section

lock = false;
```

**Working:**
- If the lock is `false`, the process acquires it.
- If the lock is `true`, the process keeps waiting.
- After finishing, it releases the lock.

### 2. Compare-and-Swap (CAS)

Compare-and-Swap is another atomic hardware instruction.

It compares the current value with an expected value.

If both match, it replaces the current value with a new value.

Conceptually:

```c
int CompareAndSwap(int *value,
                   int expected,
                   int new_value)
{
    int old = *value;

    if (old == expected)
        *value = new_value;

    return old;
}
```

### Test-and-Set vs Compare-and-Swap

| Test-and-Set | Compare-and-Swap |
|---|---|
| Tests and sets a value | Compares and conditionally swaps a value |
| Commonly used for locks | Used for locks and lock-free algorithms |
| Returns the old value | Returns the old value |

**Important:** Both are atomic hardware instructions.

---

## 5.7 Busy Waiting

**Busy Waiting** occurs when a process continuously checks a condition while waiting for access to a resource.

Example:

```c
while (lock == true)
{
    // Keep checking
}
```

The process repeatedly checks the lock instead of sleeping.

### Disadvantage

It wastes CPU time.

### Spinlock

A lock that uses busy waiting is often called a **Spinlock**.

---

## 5.8 Mutex Locks

A **Mutex (Mutual Exclusion) Lock** is a synchronization mechanism that allows only one process or thread to access a protected critical section at a time.

It works like a key to a room.

- If the key is available, a process acquires it.
- If another process holds the key, the new process waits.
- After completing its work, the process releases the key.

### Two Important Operations

1. `acquire()` – Acquires the lock.
2. `release()` – Releases the lock.

Example:

```c
acquire(lock);

// Critical Section

release(lock);
```

### Important Points

- Mutex locks provide mutual exclusion.
- They protect shared resources.
- Only one thread/process can hold a particular mutex at a time.
- Locks can involve busy waiting or blocking, depending on implementation.

### Mutex vs Peterson's Solution

| Mutex | Peterson's Solution |
|---|---|
| Synchronization mechanism | Software algorithm |
| Can support more than two processes | Classical version supports two processes |
| Uses lock operations | Uses flag and turn |
| Can use hardware support | Uses shared variables |

---

## 5.9 Semaphores

A **Semaphore** is a synchronization tool used to control access to shared resources by multiple processes.

It is an integer variable accessed through atomic operations.

The two fundamental operations are:

1. `wait()` – Also called P operation.
2. `signal()` – Also called V operation.

### 1. wait()

The wait operation requests a resource.

Conceptually, in a traditional counting semaphore:

```c
wait(S)
{
    while (S <= 0)
        ;

    S--;
}
```

### 2. signal()

The signal operation releases a resource.

```c
signal(S)
{
    S++;
}
```

These operations must be atomic. Real semaphore implementations may block waiting processes instead of continuously checking.

### Types of Semaphores

#### A. Binary Semaphore

A binary semaphore can have only two values:

- 0
- 1

It is used to control access to a single resource or protected critical section.

Example:

```c
semaphore mutex = 1;

wait(mutex);

// Critical Section

signal(mutex);
```

Meaning:
- 1 = Resource available.
- 0 = Resource unavailable.

#### B. Counting Semaphore

A counting semaphore can hold a non-negative integer count representing the number of available instances of a resource.

Example:

```c
semaphore S = 5;
```

This can control access to five identical resources.

| Semaphore Value | Meaning |
|---|---|
| 5 | Five resources available |
| 4 | Four resources available |
| 3 | Three resources available |
| 1 | One resource available |
| 0 | No resources available |

### Binary vs Counting Semaphore

| Binary Semaphore | Counting Semaphore |
|---|---|
| Uses 0 and 1 | Uses a count of resources |
| Controls a single resource or access condition | Controls multiple resource instances |
| Has two possible values | Has multiple non-negative values |

### Semaphore vs Mutex

| Semaphore | Mutex |
|---|---|
| Integer-based synchronization mechanism | Locking mechanism |
| Can be binary or counting | Typically locked/unlocked |
| Can manage multiple resource instances | Typically protects a critical section |
| Signal may be performed by another thread in common implementations | Normally the owner releases the mutex |
| Used for signaling and resource counting | Primarily used for mutual exclusion |

**Important:** A binary semaphore and a mutex may look similar, but they are not identical.

---

## 5.10 Classical Synchronization Problems

There are three famous synchronization problems.

### 1. Producer-Consumer Problem

Also called the **Bounded Buffer Problem**.

Two types of processes:

- Producer: Produces data and puts it into a shared buffer.
- Consumer: Takes data from the buffer and consumes it.

Example:
- Producer = Baker making bread.
- Consumer = Customer taking bread.
- Buffer = Storage shelf.

#### Problems

1. Producer must not add data when the buffer is full.
2. Consumer must not remove data when the buffer is empty.
3. Producer and consumer must not modify the buffer simultaneously.

#### Semaphore Solution

Suppose the buffer size is N.

We use three semaphores:

```c
semaphore mutex = 1;
semaphore empty = N;
semaphore full = 0;
```

| Semaphore | Initial Value | Purpose |
|---|---:|---|
| mutex | 1 | Protects the buffer |
| empty | N | Counts empty slots |
| full | 0 | Counts filled slots |

**Producer:**

```c
while (true)
{
    produce_item();

    wait(empty);
    wait(mutex);

    add_item_to_buffer();

    signal(mutex);
    signal(full);
}
```

**Consumer:**

```c
while (true)
{
    wait(full);
    wait(mutex);

    remove_item_from_buffer();

    signal(mutex);
    signal(empty);

    consume_item();
}
```

**Important Initial Values:**
- `mutex = 1`
- `empty = N`
- `full = 0`

### 2. Readers-Writers Problem

This problem involves a shared data resource, such as a database.

Two types of processes:

- Reader: Reads the shared data.
- Writer: Modifies the shared data.

#### Rules

1. Multiple readers can read simultaneously.
2. Only one writer can write at a time.
3. A writer must have exclusive access.
4. Readers cannot read while a writer is modifying the data.

#### Important Terms

- Reader: Reads shared data.
- Writer: Modifies shared data.
- Reader Preference: Readers are given priority.
- Writer Preference: Writers are given priority.
- Starvation: A process waits indefinitely because others repeatedly get access first.

**Exam Point:** In the classical reader-preference solution, writers can suffer starvation if readers keep arriving.

### 3. Dining Philosophers Problem

Imagine five philosophers sitting around a circular table.

Each philosopher alternates between:
- Thinking.
- Eating.

There is one fork between every pair of philosophers.

Each philosopher needs two forks to eat.

#### Problem

Suppose all five philosophers pick up their left forks simultaneously.

Now each philosopher waits for the right fork.

Nobody can proceed!

This situation is called **Deadlock**.

#### Possible Solutions

- Allow at most four philosophers to try to pick up forks simultaneously.
- Use a waiter to control fork allocation.
- Use an ordering rule for acquiring forks.
- Use a monitor to coordinate access.

**Important:** Dining Philosophers Problem demonstrates deadlock and resource-sharing problems.

### Comparison of Classical Problems

| Problem | Main Concept |
|---|---|
| Producer-Consumer | Shared bounded buffer |
| Readers-Writers | Shared data reading and writing |
| Dining Philosophers | Resource allocation and deadlock |

---

## 5.11 Monitors

A **Monitor** is a high-level synchronization construct that controls access to shared resources.

It combines:
- Shared data.
- Procedures that operate on shared data.
- Synchronization mechanisms.

### Important Properties

1. Only one process or thread can execute inside a monitor at a time.
2. Shared variables are accessed through monitor procedures.
3. Condition variables can be used to make processes wait.
4. A monitor provides automatic mutual exclusion.

### Condition Variables

Condition variables are used inside monitors to coordinate processes.

Two commonly used operations:

- `wait()` – Suspends the calling process until a condition is signaled.
- `signal()` – Wakes up a process waiting on that condition, if one exists.

### Semaphore vs Monitor

| Semaphore | Monitor |
|---|---|
| Lower-level synchronization mechanism | Higher-level synchronization construct |
| Uses wait() and signal() operations | Uses procedures and condition variables |
| Programmer manages synchronization explicitly | Mutual exclusion is built into the monitor |
| Can be easier to misuse | Generally safer and easier to organize |

**Exam Point:** Monitors provide automatic mutual exclusion.

---

## 5.12 Starvation and Deadlock

### 1. Starvation

Starvation occurs when a process waits indefinitely because it repeatedly fails to obtain the resources or CPU time it needs.

Example:

A low-priority process keeps waiting because higher-priority processes continuously get CPU time.

**Solution:** Aging can gradually increase the priority of waiting processes.

### 2. Deadlock

Deadlock occurs when a group of processes are permanently blocked because each process is waiting for a resource held by another process in the group.

Example:

- P1 holds Resource A and waits for Resource B.
- P2 holds Resource B and waits for Resource A.

Neither can proceed.

### Deadlock vs Starvation

| Deadlock | Starvation |
|---|---|
| Processes are stuck waiting for one another | A process waits indefinitely for resources |
| Involves circular waiting in the classic deadlock situation | Can happen due to unfair resource allocation |
| Processes involved cannot make progress | Other processes may continue executing |

---

## 5.13 Important Synchronization Terminology

| Term | Meaning |
|---|---|
| Race Condition | Result depends on execution timing/order |
| Critical Section | Code accessing shared resources |
| Mutual Exclusion | Only one process enters at a time |
| Atomic Operation | Indivisible operation |
| Busy Waiting | Continuously checking a condition |
| Spinlock | Lock that uses busy waiting |
| Mutex | Mutual exclusion lock |
| Semaphore | Integer-based synchronization mechanism |
| Binary Semaphore | Semaphore with values 0 and 1 |
| Counting Semaphore | Semaphore counting resource instances |
| Starvation | Indefinite waiting |
| Monitor | High-level synchronization construct |
| Peterson's Solution | Two-process software synchronization algorithm |
| Test-and-Set | Atomic hardware instruction |
| Compare-and-Swap | Atomic compare-and-update instruction |

---

## 5.14 Important Differences – Quick Revision

| Concept 1 | Concept 2 |
|---|---|
| Program: Passive | Process: Active |
| Race Condition: Incorrect concurrent result | Critical Section: Shared-resource code |
| Mutex: Locking mechanism | Semaphore: Synchronization and resource counting |
| Binary Semaphore: 0 or 1 | Counting Semaphore: Non-negative count |
| Busy Waiting: Repeated checking | Blocking: Sleeping/waiting |
| Peterson: Software algorithm | Test-and-Set: Hardware instruction |
| Semaphore: Lower-level primitive | Monitor: Higher-level construct |
| Deadlock: Mutual waiting | Starvation: Indefinite resource denial |

---

## 5.15 VITMEE Important Facts – Must Memorize

1. Process synchronization coordinates cooperating processes.
2. Race condition occurs when the outcome depends on execution order.
3. Critical section has four parts: Entry, Critical, Exit and Remainder.
4. Critical section requirements are Mutual Exclusion, Progress and Bounded Waiting.
5. Peterson's solution supports two processes.
6. Peterson's solution uses `flag[]` and `turn`.
7. Test-and-Set and Compare-and-Swap are atomic hardware instructions.
8. Busy waiting wastes CPU cycles.
9. Mutex operations are `acquire()` and `release()`.
10. Semaphore operations are `wait()` and `signal()`.
11. Binary semaphore has two possible values: 0 and 1.
12. Counting semaphore manages multiple resource instances.
13. Producer-Consumer is also called the Bounded Buffer Problem.
14. Multiple readers can read simultaneously.
15. Writers need exclusive access.
16. Dining Philosophers illustrates synchronization and deadlock.
17. A monitor provides automatic mutual exclusion.
18. Aging can help prevent starvation.

---

## 5.16 Important Exam Topics – Priority Revision

Focus particularly on these topics:

| Priority | Topic |
|---|---|
| Very High | Semaphore and its types |
| Very High | Critical Section and its three requirements |
| Very High | Peterson's Solution |
| Very High | Producer-Consumer Problem |
| Very High | Readers-Writers Problem |
| High | Dining Philosophers Problem |
| High | Mutex vs Semaphore |
| High | Deadlock vs Starvation |
| High | Test-and-Set and Compare-and-Swap |
| High | Monitors |
| Medium | Concurrent Processes |
| Medium | Busy Waiting and Spinlocks |

---

## 5.17 Important Practice Questions

1. Define process synchronization.
2. What is a race condition? Explain with an example.
3. What is a critical section?
4. Explain the three requirements of a critical section solution.
5. Explain Peterson's Solution with an algorithm.
6. What are Test-and-Set and Compare-and-Swap?
7. Define busy waiting and spinlock.
8. Explain mutex locks.
9. What is a semaphore? Explain its types.
10. Differentiate between binary and counting semaphores.
11. Differentiate between mutex and semaphore.
12. Explain the Producer-Consumer Problem using semaphores.
13. Explain the Readers-Writers Problem.
14. Explain the Dining Philosophers Problem.
15. What is a monitor? Explain condition variables.
16. Differentiate between deadlock and starvation.

---

## End of Chapter 5 – Process Synchronization

**Revision advice:** Pay special attention to semaphores, Peterson's solution, critical section requirements and the three classical synchronization problems. Understand their working rather than memorizing only definitions.

Next Chapter: **Chapter 6 – Deadlocks**

Topics:
- Deadlock characterization.
- Necessary conditions for deadlock.
- Resource Allocation Graph.
- Deadlock prevention.
- Deadlock avoidance.
- Banker's Algorithm.
- Deadlock detection.
- Deadlock recovery.
