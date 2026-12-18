# Chapter 3 – Processes and Threads
## VITMEE Computer Science – Operating Systems

---

# 1. Process

A **process is a program in execution**.

A program is a set of instructions stored on a storage device, whereas a process is an active program being executed.

### Example
- Google Chrome stored on SSD = Program.
- Google Chrome running on the computer = Process.

### Characteristics of a Process

A process contains:

1. Process ID (PID) – Unique identification number.
2. Program code – Instructions to execute.
3. Data – Variables and program data.
4. Stack – Stores function calls and local variables.
5. Heap – Stores dynamically allocated memory.
6. CPU Registers – Store current execution information.
7. Open Files – Files accessed by the process.

### Process ID (PID)

- PID stands for Process Identifier.
- It is a unique number assigned to a process by the operating system.
- Used by the OS to identify and manage processes.

Linux commands:

```bash
ps
```

Displays information about running processes.

```bash
top
```

Displays running processes and resource usage in real time.

---

# 2. Process Memory Layout

A process memory is commonly divided into four major sections.

### 2.1 Text Section

- Contains executable program instructions.
- Usually contains machine code.
- Generally does not change during normal execution.

### 2.2 Data Section

- Stores global and static variables.
- Contains initialized global and static variables.
- Uninitialized or zero-initialized global/static variables are commonly stored in the BSS section.

Example:

```c
int total = 100;
```

Here, `total` is a global variable stored in the data section.

### 2.3 Heap Section

- Used for dynamic memory allocation.
- Memory is allocated during program execution.
- Typically grows towards higher memory addresses in a conventional memory layout.

Example in C:

```c
int *p = malloc(sizeof(int));
```

Here, memory is dynamically allocated on the heap.

### 2.4 Stack Section

- Stores function calls.
- Stores local variables and function parameters.
- Maintains return addresses.

Example:

```c
void calculate()
{
    int x = 10;
}
```

Here, `x` is a local variable and normally stored on the stack.

### Process Memory Layout – Quick Revision

| Section | Stores |
|---|---|
| Text | Program instructions |
| Data | Global and static variables |
| Heap | Dynamically allocated memory |
| Stack | Function calls and local variables |

**Important Exam Points:**
- `malloc()` → Heap.
- Local variables → Usually Stack.
- Global variables → Data section or BSS.
- Program instructions → Text section.

---

# 3. Thread

A **thread is the smallest unit of CPU execution or scheduling within a process** in the conventional OS model.

A process can contain one or more threads.

A thread is also called a **Lightweight Process (LWP)** in some operating-system terminology.

### Example

A web browser may perform multiple activities:

- Load webpages.
- Download files.
- Play videos.
- Respond to user clicks.

These activities can be handled by different threads.

Instead of creating a separate process for every activity, an application can use multiple threads within a process.

---

# 4. Components of a Thread

Each thread maintains its own execution-related information.

### Every Thread Has Its Own:

1. Thread ID (TID).
2. Program Counter (PC).
3. CPU Registers.
4. Stack.
5. Thread State.

### Threads of the Same Process Share:

1. Code Section.
2. Data Section.
3. Heap.
4. Open Files.
5. Other Process Resources.

### Important Exam Point

**Private to each thread:**
- Stack.
- Program Counter.
- CPU Registers.
- Thread ID.

**Shared among threads of the same process:**
- Code.
- Data.
- Heap.
- Open files and process resources.

---

# 5. Difference Between Process and Thread

| Process | Thread |
|---|---|
| Program in execution | Unit of execution within a process |
| Heavyweight entity | Lightweight entity |
| Has its own address space | Shares process address space |
| Has separate process resources | Shares many process resources |
| Process creation is relatively expensive | Thread creation is relatively cheaper |
| Communication generally requires IPC | Communication is easier through shared memory |
| Context switching is generally more expensive | Switching within the same process is generally cheaper |
| Processes provide stronger isolation | Threads have less isolation |

### Example

Opening Google Chrome and Microsoft Word generally creates separate processes.

Inside Chrome, multiple threads may handle different activities.

### Important Concept

If one thread modifies shared data, other threads in the same process may see that modification.

However, if one independent process modifies its ordinary private memory, another process does not automatically see that change.

This is because separate processes normally have separate virtual address spaces.

---

# 6. Types of Threads

There are two major types of threads:

1. User-Level Threads (ULT).
2. Kernel-Level Threads (KLT).

## 6.1 User-Level Threads (ULT)

User-level threads are managed by a thread library in user space without requiring the kernel to manage each individual thread.

In a many-to-one implementation, the OS may see the process as a single schedulable entity.

### Advantages

- Fast thread creation.
- Fast thread switching.
- Thread management does not require kernel intervention for every operation.
- Can be implemented using a user-space library.

### Disadvantages

- In a many-to-one model, one blocking system call can block the entire process.
- In a many-to-one model, multiple threads cannot execute in parallel on multiple CPU cores.

## 6.2 Kernel-Level Threads (KLT)

Kernel-level threads are managed directly by the operating system kernel.

The kernel knows about individual threads and can schedule them independently.

### Advantages

- If one thread blocks, other threads can continue executing.
- Threads can run in parallel on multiple CPU cores.
- Kernel schedules individual threads.

### Disadvantages

- Thread creation and management generally require kernel involvement.
- Thread operations can be more expensive than user-level thread operations.

### ULT vs KLT

| User-Level Threads | Kernel-Level Threads |
|---|---|
| Managed by user-space library | Managed by OS kernel |
| Kernel may not know individual threads | Kernel knows individual threads |
| Generally faster management | Generally higher management overhead |
| Blocking can affect entire process in many-to-one model | One blocked thread need not block others |
| Many-to-one cannot provide parallel execution of its threads on multiple cores | Supports parallel execution on multiple cores |

**Important Exam Points:**
- ULT → Managed in user space.
- KLT → Managed by kernel.
- ULT switching can avoid kernel-mode transitions.
- KLT scheduling is performed by the kernel.

---

# 7. Multithreading

**Multithreading is the ability of a process to execute multiple threads concurrently.**

It allows one application to perform multiple activities using multiple threads.

### Example: Web Browser

- Thread 1: Handles user interface.
- Thread 2: Loads webpage content.
- Thread 3: Downloads files.
- Thread 4: Plays media.

These activities can be performed concurrently.

## Single-Threading vs Multithreading

| Single-Threading | Multithreading |
|---|---|
| One thread | Multiple threads |
| One execution flow | Multiple execution flows |
| Less concurrency | More concurrency |
| Simpler management | More complex management |

### Single-Threaded Process

- Contains one thread of execution.
- If that thread performs a blocking operation, the application may become unresponsive.

### Multithreaded Process

- Contains multiple threads.
- If one thread waits for an operation, other threads may continue working.

---

# 8. Benefits of Multithreading

There are four major benefits.

## 8.1 Responsiveness

An application can remain responsive even when one thread is performing a lengthy operation.

Example: A browser can respond to user clicks while another thread loads webpage content.

## 8.2 Resource Sharing

Threads belonging to the same process share resources such as memory and open files.

Communication between threads is often easier.

## 8.3 Economy

Creating and managing threads generally requires fewer resources than creating and managing separate processes.

Thread switching within the same process can also be cheaper than switching between processes.

## 8.4 Scalability

Multithreading can take advantage of multiple CPU cores.

Different threads can execute in parallel on different cores.

### Four Benefits – Important for MCQs

1. Responsiveness.
2. Resource Sharing.
3. Economy.
4. Scalability.

---

# 9. Multithreading Models

Multithreading models describe the relationship between user-level threads and kernel-level threads.

There are three major models:

1. Many-to-One.
2. One-to-One.
3. Many-to-Many.

## 9.1 Many-to-One Model

Many user-level threads are mapped to one kernel-level thread.

### Advantages

- Efficient thread management.
- Fast thread creation and switching.
- Does not require kernel support for each user thread.

### Disadvantages

- If one thread performs a blocking system call, the entire process can be blocked.
- Multiple threads cannot run in parallel on multiple CPU cores.

**Important:** Many-to-One = No parallel execution of its user threads on multiple cores.

## 9.2 One-to-One Model

Each user-level thread is mapped to one kernel-level thread.

### Advantages

- If one thread blocks, other threads can continue.
- Supports parallel execution on multiple CPU cores.
- Kernel schedules individual threads.

### Disadvantages

- Creating many user threads can create many kernel threads.
- Higher system overhead.

## 9.3 Many-to-Many Model

Many user-level threads are mapped to multiple kernel-level threads.

### Advantages

- Supports concurrency and parallelism.
- Can handle blocking more effectively than many-to-one.
- Does not require one kernel thread for every user thread.

### Disadvantages

- More complicated to implement and manage.

### Comparison of Multithreading Models

| Feature | Many-to-One | One-to-One | Many-to-Many |
|---|---|---|---|
| User Threads | Many | Many | Many |
| Kernel Threads | One | One per user thread | Multiple |
| Parallelism | No | Yes | Yes |
| Blocking Issue | Entire process can block | Other threads can continue | Other threads can continue |
| Overhead | Low | Higher | Moderate/Variable |

### Important Exam Facts

- Many-to-One: Many user threads map to one kernel thread.
- One-to-One: Every user thread maps to a kernel thread.
- Many-to-Many: Many user threads map to multiple kernel threads.
- One-to-One and Many-to-Many support parallel execution on multiple cores.

---

# 10. Two-Level Model

The two-level model is a variation of the many-to-many model.

It allows:

- Some user-level threads to be bound to specific kernel-level threads.
- Other user-level threads to be multiplexed over kernel-level threads.

**Important Exam Point:**

Two-Level Model = Many-to-Many model with the additional option of binding a user thread to a kernel thread.

---

# 11. Thread Libraries

A thread library provides functions for creating and managing threads.

There are three commonly discussed thread libraries.

## 11.1 POSIX Pthreads

- Based on the POSIX standard.
- Commonly used in UNIX/Linux systems.
- Provides functions for thread creation, synchronization and management.

Example:

```c
pthread_create();
```

Creates a new thread.

## 11.2 Windows Thread Library

- Provided by Microsoft Windows.
- Supports thread creation and management.
- Provides Windows-specific thread functions.

Example:

```c
CreateThread();
```

Creates a new thread.

## 11.3 Java Thread Library

Java provides built-in support for multithreading.

Threads can be created using:

1. Extending the `Thread` class.
2. Implementing the `Runnable` interface.

Example:

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Hello");
    }
}
```

### Thread Library Comparison

| Library | Common Environment |
|---|---|
| POSIX Pthreads | UNIX/Linux |
| Windows Thread Library | Windows |
| Java Thread Library | Java Applications |

**Important:** Remember `pthread_create()` and `CreateThread()`.

---

# 12. Thread-Related Issues

## 12.1 fork() and exec() System Calls

### fork()

- Creates a new child process.
- In a multithreaded process, the child after a typical UNIX `fork()` contains only the calling thread.

### exec()

- Replaces the current process image with a new program.
- On successful execution, the old process image and its threads are replaced.

### Important Difference

| fork() | exec() |
|---|---|
| Creates a new process | Replaces current process image |
| Parent process continues | Old program image is replaced |
| Creates a child process | Loads a new program |

## 12.2 Signal Handling

A signal is a notification sent to a process to indicate that an event has occurred.

Examples:

- SIGINT – Interrupt signal.
- SIGTERM – Termination request.
- SIGKILL – Forceful termination signal.

### Types of Signals

**1. Synchronous Signals**

Generated as a consequence of an operation performed by a particular thread.

**2. Asynchronous Signals**

Generated independently of the execution of a particular thread.

**Important:** Signals are used to notify processes or threads about events.

## 12.3 Thread Cancellation

Thread cancellation means terminating a thread before it completes its execution.

There are two types.

### A. Asynchronous Cancellation

- Target thread is terminated immediately or as soon as the implementation permits.
- It may terminate while holding resources or locks.
- Can cause resource inconsistencies.

### B. Deferred Cancellation

- Target thread checks for cancellation at defined cancellation points.
- Terminates cooperatively.
- Generally safer because it allows controlled cleanup.

### Comparison

| Asynchronous Cancellation | Deferred Cancellation |
|---|---|
| Immediate-style cancellation | Cancellation at defined points |
| Can leave resources inconsistent | Allows controlled cleanup |
| More risky | Generally safer |

## 12.4 Thread Pools

A thread pool is a collection of pre-created worker threads that are reused to execute tasks.

Instead of creating a new thread for every task, the application assigns tasks to available threads.

### Advantages

- Reduces thread creation overhead.
- Improves resource management.
- Controls the number of concurrently active worker threads.
- Improves performance for applications with many small tasks.

Example:

A web server can maintain a thread pool to handle incoming requests.

## 12.5 Thread-Specific Data (TLS)

TLS stands for **Thread-Local Storage** in this context.

It allows each thread to maintain its own private data, even when threads share the same process.

Example:

If three threads need to store separate temporary values, TLS allows each thread to maintain its own value.

**Important:** TLS can also mean Transport Layer Security in networking, but here it means Thread-Local Storage.

---

# 13. Concurrency vs Parallelism

These two terms are frequently confused.

## 13.1 Concurrency

Concurrency means multiple tasks make progress during overlapping periods of time.

They may take turns using a single CPU core.

Example:

A single-core CPU switches between Thread A and Thread B rapidly.

## 13.2 Parallelism

Parallelism means multiple tasks execute at the same time using multiple processing cores.

Example:

A dual-core CPU executes Thread A on Core 1 and Thread B on Core 2 simultaneously.

### Comparison

| Concurrency | Parallelism |
|---|---|
| Tasks make progress during overlapping periods | Tasks execute simultaneously |
| Can occur on a single CPU core | Requires multiple processing units |
| May use context switching | Uses multiple cores/processors |
| Focuses on managing multiple tasks | Focuses on simultaneous execution |

**Important Exam Point:**

Concurrency does not necessarily mean simultaneous execution.

Parallelism means actual simultaneous execution.

---

# 14. Thread Control Block (TCB)

The operating system maintains information about individual threads.

This information is maintained in a structure commonly called the **Thread Control Block (TCB)**.

### Contents of TCB

1. Thread ID.
2. Thread State.
3. Program Counter.
4. CPU Registers.
5. Stack Information.
6. Scheduling Information.

### PCB vs TCB

| Process Control Block (PCB) | Thread Control Block (TCB) |
|---|---|
| Stores process information | Stores thread information |
| Contains Process ID | Contains Thread ID |
| Contains process state | Contains thread state |
| Contains process resource information | Contains thread execution information |
| Represents a process | Represents a thread |

**Important:** A process may contain multiple threads, so the OS maintains information for the process and its individual threads.

---

# 15. Important VITMEE One-Mark Questions

| Question | Answer |
|---|---|
| What is a process? | Program in execution |
| What is a thread? | Smallest unit of CPU execution/scheduling |
| Another name for thread? | Lightweight Process |
| What identifies a process? | PID |
| What identifies a thread? | TID |
| Which section contains instructions? | Text |
| Where are local variables generally stored? | Stack |
| Where is dynamic memory allocated? | Heap |
| Which section stores global variables? | Data/BSS |
| Which resources are shared by threads? | Code, data, heap and process resources |
| Which memory is private to each thread? | Stack |
| Which threads are managed in user space? | User-Level Threads |
| Which threads are managed by the kernel? | Kernel-Level Threads |
| Which model has many user threads and one kernel thread? | Many-to-One |
| Which model maps each user thread to a kernel thread? | One-to-One |
| Which model maps many user threads to multiple kernel threads? | Many-to-Many |
| What are the four benefits of multithreading? | Responsiveness, resource sharing, economy, scalability |
| What is a thread pool? | Collection of reusable worker threads |
| What is TCB? | Thread Control Block |
| Which library uses pthread_create()? | POSIX Pthreads |
| Which function creates a Windows thread? | CreateThread() |
| Which system call creates a child process? | fork() |
| Which system call replaces the process image? | exec() |
| What is TLS? | Thread-Local Storage |

---

# 16. Most Important Comparisons for VITMEE

| Comparison | Key Difference |
|---|---|
| Process vs Thread | Separate address space vs shared process address space |
| ULT vs KLT | User-space management vs kernel management |
| Single-thread vs Multithread | One execution flow vs multiple execution flows |
| Many-to-One vs One-to-One | One kernel thread vs one kernel thread per user thread |
| Concurrency vs Parallelism | Overlapping progress vs simultaneous execution |
| PCB vs TCB | Process information vs thread information |
| Asynchronous vs Deferred Cancellation | Immediate-style vs cancellation-point-based |
| Stack vs Heap | Function calls/local variables vs dynamic allocation |

---

# 17. Final Exam Revision – Must Remember

1. A process is a program in execution.
2. A thread is the smallest unit of CPU execution/scheduling within a process.
3. A thread is also called a lightweight process.
4. PID identifies a process.
5. TID identifies a thread.
6. Text section contains program instructions.
7. Data section contains global and static variables.
8. Heap is used for dynamic memory allocation.
9. Stack stores function calls and local variables.
10. Threads share code, data, heap and process resources.
11. Each thread has its own stack, registers and program counter.
12. ULT is managed by a user-space library.
13. KLT is managed by the operating system kernel.
14. Multithreading improves responsiveness, resource sharing, economy and scalability.
15. Many-to-One maps many user threads to one kernel thread.
16. One-to-One maps every user thread to a kernel thread.
17. Many-to-Many maps many user threads to multiple kernel threads.
18. Two-Level Model is a variation of Many-to-Many.
19. POSIX Pthreads uses `pthread_create()`.
20. Windows Thread Library uses `CreateThread()`.
21. `fork()` creates a child process.
22. `exec()` replaces the current process image.
23. Asynchronous cancellation is more risky than deferred cancellation.
24. A thread pool reuses pre-created threads.
25. TLS means Thread-Local Storage.
26. Concurrency does not necessarily require multiple CPU cores.
27. Parallelism requires multiple processing units.
28. TCB stores thread-related information.
29. PCB stores process-related information.

---

## End of Chapter 3 – Processes and Threads

**VITMEE Preparation Checklist:**

- [ ] Process and Process Memory Layout
- [ ] Process vs Thread
- [ ] Thread Components and Shared Resources
- [ ] User-Level and Kernel-Level Threads
- [ ] Multithreading and Its Benefits
- [ ] Multithreading Models
- [ ] Two-Level Model
- [ ] Thread Libraries
- [ ] Thread-Related Issues
- [ ] Concurrency vs Parallelism
- [ ] Thread Control Block (TCB)

**Recommended Revision Priority:**

1. Multithreading Models
2. Process vs Thread
3. User-Level vs Kernel-Level Threads
4. Shared vs Private Thread Resources
5. Benefits of Multithreading
6. Concurrency vs Parallelism
7. Thread-Related Issues
8. Process Memory Layout

*These notes cover the Chapter 3 lesson for VITMEE Operating Systems preparation.*