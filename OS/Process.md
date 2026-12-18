# Chapter 2 – Process States and Process Control Block (PCB)

## 1. Process States

A **process** is a program in execution.

A process does not execute continuously from beginning to end. During its lifetime, it moves through different conditions called **Process States**.

### 1.1 Five Basic Process States

The five basic process states are:

1. New
2. Ready
3. Running
4. Waiting (Blocked)
5. Terminated

### 1. New State

- A process is in the New state when it is being created by the operating system.
- The OS begins creating and preparing the process.

**Example:** Clicking on the Chrome icon and starting its process.

**Remember:** New = Process is being created.

### 2. Ready State

- A process is in the Ready state when it is prepared to execute but is waiting for CPU allocation.
- It has everything required to execute except the CPU.

**Example:** Chrome is ready to execute but another process is currently using the CPU.

**Remember:** Ready = Waiting for CPU.

### 3. Running State

- A process is in the Running state when the CPU is executing its instructions.
- On a single CPU core, only one process can be running at a time.

**Example:** The CPU is currently executing instructions belonging to Chrome.

**Remember:** Running = Currently using CPU.

### 4. Waiting (Blocked) State

- A process enters the Waiting state when it cannot continue until a particular event occurs.
- Usually happens when the process requests an I/O operation.
- It remains blocked until the required event completes.

**Example:** A process requests data from a hard disk and waits until the data arrives.

Other name: Blocked State.

**Remember:** Waiting = Waiting for an event or I/O completion.

### 5. Terminated State

- A process enters the Terminated state when its execution is completed or it is stopped by the operating system.
- The OS releases the resources allocated to the process.

**Example:** Closing an application and ending its process.

**Remember:** Terminated = Execution finished.

---

## 2. Difference Between Ready and Waiting States

This is an important distinction for examinations.

| Ready State | Waiting State |
|---|---|
| Waiting for CPU | Waiting for an event |
| Can execute when CPU is allocated | Cannot execute until the event completes |
| Prepared for execution | Blocked until a required condition is satisfied |
| Also called Runnable | Also called Blocked |

**Easy way to remember:**

- Ready → Waiting for CPU.
- Waiting → Waiting for I/O or another event.

---

## 3. Process State Transition Diagram

A process changes its state based on different events during execution.

### 3.1 Important State Transitions

| Transition | Meaning |
|---|---|
| New → Ready | Process admitted |
| Ready → Running | CPU scheduler dispatches it |
| Running → Ready | Process is preempted |
| Running → Waiting | Process requests I/O or waits for an event |
| Waiting → Ready | I/O or event completes |
| Running → Terminated | Process finishes execution |

### 3.2 Important Transition Terminology

**1. Admit**

- A newly created process is admitted into the Ready queue.
- Transition: New → Ready.

**2. Dispatch**

- The CPU scheduler selects a process from the Ready queue and allocates the CPU.
- Transition: Ready → Running.

**3. Preemption**

- The OS takes the CPU away from a running process.
- The process returns to the Ready queue.
- Transition: Running → Ready.

**4. I/O Request**

- A running process requests an I/O operation.
- Transition: Running → Waiting.

**5. I/O Completion**

- The required I/O operation finishes.
- The process becomes ready for CPU execution.
- Transition: Waiting → Ready.

**6. Exit**

- The process completes its execution.
- Transition: Running → Terminated.

**Important:** A process normally moves from Waiting to Ready, not directly to Running.

---

## 4. Types of Schedulers

A **scheduler** is an OS component that selects processes for execution or determines which processes should be admitted into memory.

There are three major types of schedulers:

1. Long-Term Scheduler.
2. Short-Term Scheduler.
3. Medium-Term Scheduler.

### 4.1 Long-Term Scheduler (Job Scheduler)

- Selects processes from the job pool.
- Admits selected processes into main memory.
- Controls the degree of multiprogramming.
- Executes scheduling decisions less frequently.

**Main responsibility:** Decides which jobs are allowed to enter the system for execution.

### 4.2 Short-Term Scheduler (CPU Scheduler)

- Selects a process from the Ready queue.
- Allocates the CPU to the selected process.
- Makes frequent scheduling decisions.
- Must be very fast.

**Main responsibility:** Decides which process gets the CPU next.

### 4.3 Medium-Term Scheduler (Swapper)

- Temporarily removes processes from main memory.
- Brings suspended processes back into memory.
- Performs swapping.
- Helps manage memory load.

**Main responsibility:** Controls swapping.

#### Swapping

Swapping is the process of moving processes between main memory (RAM) and secondary storage.

- **Swap Out:** Moving a process from RAM to secondary storage.
- **Swap In:** Bringing a process back into RAM.

### 4.4 Comparison of Three Schedulers

| Feature | Long-Term | Short-Term | Medium-Term |
|---|---|---|---|
| Also called | Job Scheduler | CPU Scheduler | Swapper |
| Main function | Admits jobs | Selects CPU process | Swaps processes |
| Speed | Relatively slow | Very fast | Intermediate |
| Frequency | Less frequent | Very frequent | Occasional |
| Controls | Degree of multiprogramming | CPU allocation | Memory load |

### Important Exam Points

- Short-Term Scheduler executes most frequently.
- Short-Term Scheduler must be very fast.
- Long-Term Scheduler controls the degree of multiprogramming.
- Medium-Term Scheduler is associated with swapping.

---

## 5. Degree of Multiprogramming

The **degree of multiprogramming** refers to the number of processes present in main memory at a particular time.

**Example:**

If five processes are present in main memory, the degree of multiprogramming is 5.

Important points:

- More processes in memory can improve CPU utilization.
- Too many processes can cause memory pressure and excessive overhead.
- The Long-Term Scheduler helps control the degree of multiprogramming.

---

## 6. Process Control Block (PCB)

PCB stands for **Process Control Block**.

A PCB is a data structure maintained by the operating system that stores all important information about a particular process.

It acts like an identity card or record for a process.

**Every process has its own PCB.**

### 6.1 Why is PCB Needed?

The operating system needs to know:

- Which process is running?
- What is its current state?
- Where should execution continue?
- How much CPU time has it used?
- What memory is allocated to it?
- Which files and devices is it using?

The PCB stores this information.

Without a PCB, the OS would have difficulty managing processes and switching between them.

### 6.2 Contents of PCB

A PCB generally contains eight important categories of information.

#### 1. Process ID (PID)

- Every process is assigned a unique identification number called Process ID.
- The OS uses PID to identify individual processes.

Example:

| Process | PID |
|---|---:|
| Chrome | 101 |
| Notepad | 102 |
| Calculator | 103 |

#### 2. Process State

Stores the current state of the process.

Possible values:

- New
- Ready
- Running
- Waiting
- Terminated

#### 3. Program Counter

- Stores the address of the next instruction to be executed by the process.
- Helps the CPU know where execution should continue.

**Remember: Program Counter = Address of the next instruction.**

#### 4. CPU Registers

- Registers are small, high-speed storage locations inside the CPU.
- The PCB stores the values of CPU registers associated with the process when necessary.
- These values are needed when switching between processes.

#### 5. CPU Scheduling Information

Contains scheduling-related information such as:

- Process priority.
- Scheduling queue pointers.
- Scheduling parameters.

#### 6. Memory Management Information

Contains information about memory allocated to the process.

Examples:

- Page tables.
- Segment tables.
- Memory limits.
- Base and limit registers (in applicable memory schemes).

#### 7. Accounting Information

Contains information about resource usage.

Examples:

- CPU time used.
- Process execution time.
- User or process identification.
- Time limits.

#### 8. I/O Status Information

Contains information about I/O resources used by the process.

Examples:

- Open files.
- Allocated I/O devices.
- Pending I/O operations.

### 6.3 Complete PCB Revision Table

| PCB Component | Information Stored |
|---|---|
| Process ID | Unique process identification |
| Process State | Current state |
| Program Counter | Address of next instruction |
| CPU Registers | Register values |
| CPU Scheduling Information | Priority and scheduling data |
| Memory Management Information | Memory allocation details |
| Accounting Information | CPU usage and other statistics |
| I/O Status Information | Open files and I/O devices |

**Exam Tip:** Memorize all eight PCB components and their purposes.

---

## 7. Context Switching

### 7.1 What is Context Switching?

Context switching is the process of saving the state of the currently executing process and restoring the state of another process so that the CPU can switch execution between them.

### 7.2 How Context Switching Works

Example: Two processes P1 and P2.

1. P1 is currently running.
2. The OS saves P1's current execution information in its PCB.
3. P1 is moved to an appropriate state, such as Ready.
4. The OS selects P2.
5. The saved execution information of P2 is restored from its PCB.
6. The CPU starts or resumes P2.

This entire process is called Context Switching.

### 7.3 Why is Context Switching Needed?

- To switch between processes.
- To support multitasking.
- To handle interrupts.
- To support preemptive CPU scheduling.
- To allow multiple processes to share CPU resources.

### 7.4 Is Context Switching Overhead?

Yes.

Context switching is considered overhead because the CPU spends time saving and restoring process information rather than executing useful instructions for the application.

**Important:** Context switching is necessary, but excessive context switching can reduce system performance.

### 7.5 Context Switching vs Mode Switching

| Context Switching | Mode Switching |
|---|---|
| Switches execution context between processes or threads | Switches between user mode and kernel mode |
| Requires saving/restoring execution context when changing tasks | Changes the CPU privilege mode |
| Generally has more overhead | May have less overhead |

A system call can cause a mode switch without necessarily causing a process context switch.

---

## 8. Process Suspension

Some operating systems use additional suspended states beyond the basic five-state model.

A process is suspended when it is temporarily stopped and may be moved out of main memory.

### 8.1 Ready Suspended State

- The process is ready to execute.
- It has been swapped out of main memory.
- It must be brought back into memory before CPU scheduling.

**Remember:** Ready Suspended = Ready + Swapped Out.

### 8.2 Blocked Suspended State

- The process is waiting for an event.
- It has also been swapped out of main memory.
- It must wait for the required event and be brought back into memory before execution.

**Remember:** Blocked Suspended = Waiting + Swapped Out.

### 8.3 Difference Between Ready Suspended and Blocked Suspended

| Ready Suspended | Blocked Suspended |
|---|---|
| Ready to execute | Waiting for an event |
| Swapped out of memory | Swapped out of memory |
| Needs to be swapped in before CPU scheduling | Needs event completion and swapping in before execution |

These states are extensions of the basic five-state model, not replacements for it.

---

## 9. Process Termination

A process can terminate for several reasons:

1. **Normal Completion:** Program finishes successfully.
2. **Error:** Program encounters an error.
3. **Fatal Error:** An unrecoverable error occurs.
4. **Killed by Another Process:** An authorized process or OS terminates it.
5. **Resource or Time Limit Exceeded:** Process exceeds an allowed limit.

### 9.1 What Happens After Termination?

- The OS releases the process's resources.
- The process is removed from scheduling queues.
- Its process-related information is eventually cleaned up.

### 9.2 Zombie Process

A zombie process is a process that has terminated, but whose exit status has not yet been collected by its parent process.

Important points:

- Its execution is finished.
- A small process-table entry remains.
- It is not actively executing.

### 9.3 Orphan Process

An orphan process is a process whose parent terminates before the child process.

In UNIX-like systems, it is generally adopted by a system process.

### 9.4 Zombie vs Orphan Process

| Zombie Process | Orphan Process |
|---|---|
| Child has terminated | Child is still running |
| Parent has not collected its exit status | Parent has terminated |
| Small process-table entry remains | Child continues execution |

**Important:** Zombie and orphan processes are different concepts.

---

# 10. Important VITMEE Exam Points

| Question | Answer |
|---|---|
| Which state waits for CPU? | Ready |
| Which state waits for I/O? | Waiting |
| Which scheduler selects the CPU process? | Short-Term Scheduler |
| Which scheduler controls multiprogramming degree? | Long-Term Scheduler |
| Which scheduler performs swapping? | Medium-Term Scheduler |
| What does PCB stand for? | Process Control Block |
| Where is process information stored? | PCB |
| What stores the next instruction address? | Program Counter |
| What saves and restores process execution information? | Context Switching |
| What is swapping? | Moving processes between RAM and secondary storage |
| What is a zombie process? | Terminated process whose exit status has not been collected |
| What is an orphan process? | Process whose parent has terminated |

## 11. Important Differences – Quick Revision

| Concepts | Difference |
|---|---|
| Ready vs Waiting | Waiting for CPU vs Waiting for an event |
| Long-Term vs Short-Term Scheduler | Admits jobs vs Selects CPU process |
| Short-Term vs Medium-Term Scheduler | CPU allocation vs Swapping |
| Program Counter vs CPU Registers | Next instruction address vs Register values |
| Context Switching vs Mode Switching | Changes execution context vs Changes privilege mode |
| Ready Suspended vs Blocked Suspended | Ready but swapped out vs Waiting and swapped out |
| Zombie vs Orphan | Terminated child vs Running child whose parent terminated |

## 12. Last-Minute Revision – Must Remember

1. Five basic process states: New, Ready, Running, Waiting and Terminated.
2. Ready means waiting for CPU.
3. Waiting means waiting for I/O or another event.
4. New → Ready is called Admit.
5. Ready → Running is called Dispatch.
6. Running → Ready is called Preemption.
7. Running → Waiting is caused by an I/O request or event wait.
8. Waiting → Ready occurs after I/O or event completion.
9. Long-Term Scheduler controls the degree of multiprogramming.
10. Short-Term Scheduler is also called CPU Scheduler.
11. Medium-Term Scheduler performs swapping.
12. PCB stores all important information about a process.
13. Program Counter stores the address of the next instruction.
14. Context Switching saves one process context and restores another.
15. Context switching creates overhead.
16. Ready Suspended = Ready + Swapped Out.
17. Blocked Suspended = Waiting + Swapped Out.
18. Zombie = Terminated child whose exit status is not collected.
19. Orphan = Child whose parent has terminated.

---

## 13. Important Terminology

| Term | Meaning |
|---|---|
| Process | Program in execution |
| PCB | Process Control Block |
| PID | Process Identification |
| Program Counter | Address of next instruction |
| Dispatch | Assigning CPU to a process |
| Preemption | Taking CPU away from a running process |
| Swapping | Moving processes between RAM and secondary storage |
| Context Switching | Saving and restoring process execution context |
| Zombie | Terminated process awaiting collection of exit status |
| Orphan | Process whose parent has terminated |
| Degree of Multiprogramming | Number of processes in main memory |

**End of Chapter 2 – Process States and Process Control Block (PCB)**

**VITMEE Preparation: Operating Systems**