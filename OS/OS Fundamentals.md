# Chapter 1 – OS Fundamentals and Process Management
## VITMEE Computer Science Preparation

---

## 1. What is an Operating System?

An **Operating System (OS)** is system software that acts as an interface between the user and computer hardware.

It helps users operate computers and manages hardware and software resources.

### Examples of Operating Systems
- Windows
- Linux
- macOS
- Android

### Basic Architecture of an Operating System

The basic architecture consists of:

1. **User:** Person using the computer.
2. **Application Programs:** Chrome, MS Word, games, etc.
3. **Operating System:** Manages resources and provides services.
4. **Hardware:** CPU, RAM, hard disk, keyboard, monitor, etc.

### Main Functions of an Operating System

| Function | Explanation |
|---|---|
| Process Management | Creates, schedules and terminates processes. |
| Memory Management | Allocates and deallocates memory. |
| File Management | Organizes files and directories. |
| Device Management | Controls I/O devices. |
| CPU Scheduling | Decides which process gets CPU time. |
| Security and Protection | Protects resources from unauthorized access. |
| Resource Allocation | Distributes system resources. |
| Error Detection | Detects and handles system errors. |

**Important:** Process management, memory management, file management and device management are four major OS responsibilities.

---

## 2. What is a Process?

A **Program** is a set of instructions stored on a storage device.

A **Process** is a program that is currently executing.

### Example

Consider Google Chrome:

- Chrome stored on the hard disk = Program.
- Chrome running after opening it = Process.

### Program vs Process

| Program | Process |
|---|---|
| Passive entity | Active entity |
| Stored on disk | Executing in memory |
| Contains instructions | Executes instructions |
| Static | Dynamic |
| Does not need CPU time by itself | Needs CPU time for execution |

**Important:** One program can have multiple processes running at the same time.

### Resources Required by a Process

1. **CPU Time:** To execute instructions.
2. **Memory:** To store code and data.
3. **Files:** To read and write information.
4. **I/O Devices:** To interact with hardware.
5. **Process Information:** To track its execution.

---

## 3. Process Management

Process management is an operating system function responsible for managing processes throughout their lifetime.

### Activities of Process Management

1. Process creation.
2. Process scheduling.
3. Process execution.
4. Process suspension and resumption.
5. Process synchronization.
6. Process termination.
7. Resource allocation and deallocation.

### A. Process Creation

A process may create another process.

- **Parent Process:** The process that creates another process.
- **Child Process:** The process created by the parent.

Example: A browser process may create additional processes to manage tabs or other browser activities.

#### Important Terminology

- Parent process – Creator of another process.
- Child process – Process created by another process.
- Process tree – Hierarchical representation of processes.

**Important System Call:** `fork()` is commonly used in UNIX/Linux to create a new process.

### B. Process Scheduling

When multiple processes are waiting to execute, the OS decides which process should execute first.

This decision-making mechanism is called **CPU Scheduling**.

Different CPU scheduling algorithms are used to make this decision.

Examples:
- FCFS
- SJF
- Round Robin
- Priority Scheduling

These algorithms are studied in the CPU Scheduling chapter.

### C. Process Termination

A process terminates when:
- Its execution finishes.
- It is stopped by the operating system or another authorized process.
- It encounters an unrecoverable error.

After termination, the OS releases resources allocated to that process.

---

## 4. Types of Operating Systems

### 4.1 Batch Operating System

A Batch OS collects similar jobs and executes them in batches without direct user interaction during execution.

**Example:** Processing electricity bills and payroll records.

**Main Point:** Jobs are processed in batches.

### 4.2 Multiprogramming Operating System

Multiple programs are kept in main memory simultaneously.

When one program waits for an I/O operation, the CPU can execute another program.

**Main Objective:** Improve CPU utilization.

### 4.3 Multitasking Operating System

Allows a user to run multiple applications seemingly at the same time.

**Example:** Listening to music while browsing the internet.

**Main Objective:** Provide interactive execution of multiple tasks.

### 4.4 Multiprocessing Operating System

Uses two or more CPUs or processing cores to execute processes.

**Main Objective:** Increase processing capability and performance.

### 4.5 Time-Sharing Operating System

CPU time is divided into small time intervals called **Time Slices** or **Time Quanta**.

Each process gets an opportunity to use the CPU.

**Example:** Multiple users interacting with a shared computer system.

**Main Objective:** Provide quick response and fair CPU access.

### 4.6 Real-Time Operating System (RTOS)

An OS designed to respond to events within specified time constraints.

#### Types of Real-Time Operating Systems

**1. Hard Real-Time OS**
- Missing a deadline is considered a system failure.
- Has strict timing requirements.
- Example: Aircraft control systems.

**2. Soft Real-Time OS**
- Missing a deadline is undesirable but may be acceptable occasionally.
- Example: Multimedia streaming systems.

### Comparison of Operating System Types

| OS Type | Main Concept |
|---|---|
| Batch OS | Executes jobs in batches |
| Multiprogramming OS | Multiple programs in memory |
| Multitasking OS | Multiple tasks appear to run simultaneously |
| Multiprocessing OS | Multiple CPUs/cores |
| Time-Sharing OS | CPU time divided into time slices |
| Real-Time OS | Responds within time constraints |

**Important Exam Points:**

- Multiprogramming improves CPU utilization.
- Multiprocessing uses multiple processing units.
- Time-sharing uses time slices.
- Hard real-time systems have strict deadlines.
- Soft real-time systems can tolerate occasional deadline misses.

---

## 5. Kernel

The **Kernel** is the core component of an operating system.

It directly manages hardware resources and provides essential services to programs.

### Responsibilities of Kernel

1. Process management.
2. Memory management.
3. Device management.
4. Interrupt handling.
5. System call handling.

Think of the kernel as the central manager of the operating system.

### User Mode vs Kernel Mode

Modern operating systems use different execution modes to provide protection.

| User Mode | Kernel Mode |
|---|---|
| Restricted privileges | Full privileged access |
| Used by applications | Used by OS kernel |
| Cannot directly execute privileged instructions | Can execute privileged instructions |
| Restricted access to hardware | Direct access to system resources |

**Important:**
- Applications normally run in User Mode.
- OS kernel runs in Kernel Mode.
- Applications request OS services through system calls.

---

## 6. System Calls

A **System Call** is a mechanism through which a user program requests a service from the operating system kernel.

### Categories of System Calls

| Category | Purpose |
|---|---|
| Process Control | Create or terminate processes |
| File Management | Create, open, read and write files |
| Device Management | Access I/O devices |
| Information Maintenance | Obtain system information |
| Communication | Exchange information between processes |

### Important UNIX/Linux System Calls

| System Call | Purpose |
|---|---|
| `fork()` | Creates a child process |
| `exec()` | Replaces the current process image with a new program |
| `wait()` | Waits for a child process |
| `exit()` | Terminates a process |
| `open()` | Opens a file |
| `read()` | Reads data |
| `write()` | Writes data |
| `close()` | Closes a file descriptor |

### Important Difference: fork() vs exec()

| fork() | exec() |
|---|---|
| Creates a new child process | Replaces the current process image with a new program |
| Parent process continues to exist | Does not create a new process by itself |

**Remember:**
- `fork()` = Creates a child process.
- `exec()` = Replaces the executing program image.

---

## 7. Important Differences for VITMEE

| Concept 1 | Concept 2 |
|---|---|
| Program – Passive | Process – Active |
| Multiprogramming – Multiple programs in memory | Multiprocessing – Multiple CPUs/cores |
| Multitasking – Multiple tasks | Time-sharing – CPU time divided into slices |
| Hard Real-Time – Strict deadlines | Soft Real-Time – Flexible deadlines |
| User Mode – Restricted privileges | Kernel Mode – Privileged execution |
| Parent Process – Creates another process | Child Process – Created by another process |

---

## 8. Important One-Mark Questions

1. **What is an Operating System?**

   System software that acts as an interface between users and computer hardware.

2. **What is a process?**

   A program in execution.

3. **What is a program?**

   A set of instructions stored on a storage device.

4. **What is the kernel?**

   The core component of an operating system.

5. **Which OS function manages process creation and termination?**

   Process Management.

6. **Which OS type improves CPU utilization by keeping multiple programs in memory?**

   Multiprogramming OS.

7. **Which OS uses time slices?**

   Time-Sharing OS.

8. **Which OS uses multiple CPUs or processing cores?**

   Multiprocessing OS.

9. **What is a parent process?**

   A process that creates another process.

10. **What is a child process?**

    A process created by another process.

11. **Which system call creates a child process in UNIX/Linux?**

    `fork()`.

12. **Which system call replaces the current process image?**

    `exec()`.

13. **Which mode has restricted privileges?**

    User Mode.

14. **Which mode has privileged access?**

    Kernel Mode.

15. **What is an RTOS?**

    An operating system designed to meet specified timing constraints.

16. **What is a time quantum?**

    The time interval allocated to a process in time-sharing or time-sliced scheduling.

---

## 9. Last-Minute Revision

| Term | Remember |
|---|---|
| Operating System | Interface between user and hardware |
| Process | Program in execution |
| Program | Set of instructions |
| Process Management | Creates, schedules and terminates processes |
| Parent Process | Creator |
| Child Process | Created process |
| Process Tree | Hierarchical process representation |
| Batch OS | Batch execution |
| Multiprogramming | Multiple programs in memory |
| Multitasking | Multiple tasks |
| Multiprocessing | Multiple CPUs/cores |
| Time-Sharing | Time slices |
| RTOS | Timing constraints |
| Hard Real-Time | Strict deadlines |
| Soft Real-Time | Occasional deadline misses acceptable |
| Kernel | Core of OS |
| User Mode | Restricted privileges |
| Kernel Mode | Privileged execution |
| System Call | Requests OS service |
| fork() | Creates child process |
| exec() | Replaces process image |
| wait() | Waits for child process |
| exit() | Terminates process |

---

## 10. Important Exam Preparation Tips

Prioritize these areas for revision:

1. Program vs Process.
2. Functions of Operating Systems.
3. Types of Operating Systems and their differences.
4. Multiprogramming vs Multiprocessing.
5. Multitasking vs Time-Sharing.
6. Hard Real-Time vs Soft Real-Time.
7. Kernel and its functions.
8. User Mode vs Kernel Mode.
9. System Calls and their purposes.
10. `fork()` vs `exec()`.

**End of Chapter 1 – OS Fundamentals and Process Management.**