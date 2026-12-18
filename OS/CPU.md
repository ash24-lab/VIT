# Chapter 4 – CPU Scheduling and Scheduling Algorithms
## VITMEE Computer Science Preparation

---

## 1. What is CPU Scheduling?

CPU Scheduling is the process of selecting a process from the Ready Queue and allocating the CPU to it for execution.

### Why is CPU Scheduling necessary?

- Improve CPU utilization.
- Increase system throughput.
- Reduce waiting time.
- Reduce turnaround time.
- Improve response time.
- Provide fairness to processes.

## 2. Important CPU Scheduling Terminology

### 2.1 Arrival Time (AT)
The time at which a process enters the Ready Queue.

### 2.2 Burst Time (BT)
The total CPU time required by a process to complete its execution.

### 2.3 Completion Time (CT)
The time at which a process finishes execution.

### 2.4 Turnaround Time (TAT)
Total time taken by a process from arrival to completion.

**Formula:**

`TAT = CT - AT`

### 2.5 Waiting Time (WT)
Total time a process spends waiting in the Ready Queue.

**Formula:**

`WT = TAT - BT`

Or:

`WT = CT - AT - BT`

### 2.6 Response Time (RT)
Time between a process arriving and receiving the CPU for the first time.

**Formula:**

`RT = First CPU Start Time - AT`

### Important Formulas

| Parameter | Formula |
|---|---|
| Turnaround Time | TAT = CT - AT |
| Waiting Time | WT = TAT - BT |
| Response Time | RT = First Start Time - AT |
| Average Waiting Time | AWT = Sum of WT / Number of Processes |
| Average Turnaround Time | ATAT = Sum of TAT / Number of Processes |
| Average Response Time | ART = Sum of RT / Number of Processes |

---

## 3. Gantt Chart

A Gantt Chart is a visual representation of the order in which processes execute on the CPU.

Example:

```text
|    P1    |   P2   | P3 |
0          5        8    10
```

- P1 executes from 0 to 5.
- P2 executes from 5 to 8.
- P3 executes from 8 to 10.

Gantt charts help calculate:
- Completion Time.
- Turnaround Time.
- Waiting Time.
- Response Time.

If no process is available, the CPU remains idle. Represent this using an Idle interval in the Gantt chart.

---

## 4. Types of CPU Scheduling

There are two major types.

### 4.1 Non-Preemptive Scheduling

Once a process gets the CPU, it continues executing until it finishes or voluntarily enters a waiting state.

The OS does not forcibly take the CPU away.

Examples:
- FCFS.
- Non-preemptive SJF.
- Non-preemptive Priority Scheduling.

Characteristics:
- Simpler implementation.
- Generally less context-switching overhead.
- A process cannot be forcibly interrupted by the scheduler.

### 4.2 Preemptive Scheduling

The OS can interrupt a running process and allocate the CPU to another process.

Examples:
- SRTF.
- Round Robin.
- Preemptive Priority Scheduling.

Characteristics:
- Better responsiveness in interactive systems.
- More complex implementation.
- May involve more context switching.

### Preemptive vs Non-Preemptive

| Non-Preemptive | Preemptive |
|---|---|
| CPU cannot be forcibly taken away | CPU can be taken away |
| Process runs until completion or blocking | Process may be interrupted |
| Simpler implementation | More complex implementation |
| Generally less context switching | May have more context switching |

**Important:** SJF and Priority Scheduling can be either preemptive or non-preemptive.

---

# 5. CPU Scheduling Algorithms

## 5.1 FCFS – First Come First Serve

**Type:** Non-Preemptive.

FCFS executes processes in the order they arrive.

It follows the FIFO (First In First Out) principle.

### Example

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |

Execution order:

P1 → P2 → P3

### Gantt Chart

```text
|    P1    |   P2   | P3 |
0          5        8    9
```

### Results

| Process | AT | BT | CT | TAT | WT |
|---|---:|---:|---:|---:|---:|
| P1 | 0 | 5 | 5 | 5 | 0 |
| P2 | 1 | 3 | 8 | 7 | 4 |
| P3 | 2 | 1 | 9 | 7 | 6 |

Average Waiting Time:

`AWT = (0 + 4 + 6) / 3`

`AWT = 3.33`

Average Turnaround Time:

`ATAT = (5 + 7 + 7) / 3`

`ATAT = 6.33`

### Advantages

- Simple to understand and implement.
- Easy to maintain.
- No starvation due to scheduling order, assuming processes eventually finish.

### Disadvantages

- Can produce high average waiting time.
- Short processes may wait behind long processes.
- Suffers from the Convoy Effect.

### Convoy Effect

A long process holds the CPU, forcing several short processes to wait behind it.

### Important Exam Points

- FCFS uses FIFO.
- FCFS is non-preemptive.
- FCFS can cause the Convoy Effect.
- FCFS does not consider burst time or priority.

---

## 5.2 SJF – Shortest Job First

**Type:** Non-Preemptive.

SJF selects the process with the shortest CPU Burst Time.

### Example

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |

At time 0, only P1 has arrived, so P1 executes first.

At time 5, P2 and P3 are waiting.

P3 has the shortest burst time, so it executes next.

Execution order:

P1 → P3 → P2

### Gantt Chart

```text
|    P1    | P3 |   P2   |
0          5    6        9
```

### Results

| Process | AT | BT | CT | TAT | WT |
|---|---:|---:|---:|---:|---:|
| P1 | 0 | 5 | 5 | 5 | 0 |
| P2 | 1 | 3 | 9 | 8 | 5 |
| P3 | 2 | 1 | 6 | 4 | 3 |

Average Waiting Time:

`AWT = (0 + 5 + 3) / 3`

`AWT = 2.67`

### Advantages

- Minimizes average waiting time when all processes are available together and burst times are known.
- Short processes complete quickly.
- Useful for batch processing.

### Disadvantages

- Requires knowledge or estimation of CPU Burst Time.
- Long processes may suffer starvation.
- Exact future burst time is difficult to know.

### Starvation

Starvation occurs when a process waits indefinitely because other processes keep getting selected before it.

### Important Exam Points

- SJF is non-preemptive.
- Selects the shortest CPU burst.
- Gives minimum average waiting time under the usual SJF assumptions.
- Long processes may suffer starvation.

---

## 5.3 SRTF – Shortest Remaining Time First

**Type:** Preemptive.

SRTF is the preemptive version of SJF.

It selects the process with the shortest remaining CPU execution time.

### SJF vs SRTF

- SJF checks the original burst time.
- SRTF checks the remaining burst time.
- SRTF can interrupt the currently running process.

### Example

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |

### Execution Steps

**Time 0:**

P1 arrives and starts executing.

P1 remaining time = 5.

**Time 1:**

P2 arrives.

- P1 remaining = 4.
- P2 remaining = 3.

P2 has the shortest remaining time, so P1 is interrupted.

**Time 2:**

P3 arrives.

- P2 remaining = 2.
- P3 remaining = 1.

P3 executes.

**Time 3:**

P3 completes. P2 has 2 units remaining, while P1 has 4.

P2 executes.

**Time 5:**

P2 completes. P1 executes its remaining 4 units.

### Gantt Chart

```text
| P1 | P2 | P3 |   P2   |    P1    |
0    1    2    3        5          9
```

### Results

| Process | CT | TAT | WT |
|---|---:|---:|---:|
| P1 | 9 | 9 | 4 |
| P2 | 5 | 4 | 1 |
| P3 | 3 | 1 | 0 |

Average Waiting Time:

`AWT = (4 + 1 + 0) / 3`

`AWT = 1.67`

### Advantages

- Short processes get faster service.
- Can provide low average waiting time.
- Better response for short jobs.

### Disadvantages

- More context switching may occur.
- Long processes may experience starvation.
- Requires estimating remaining CPU burst time.

### Important Exam Points

- SRTF is preemptive.
- SRTF is the preemptive version of SJF.
- It selects the shortest remaining execution time.

---

## 5.4 Priority Scheduling

Priority Scheduling selects the process with the highest priority.

### Example

Assume a smaller priority number means higher priority.

| Process | Burst Time | Priority |
|---|---:|---:|
| P1 | 5 | 2 |
| P2 | 3 | 1 |
| P3 | 1 | 3 |

Priority order:

P2 → P1 → P3

### Gantt Chart

```text
|   P2   |    P1    | P3 |
0        3          8    9
```

### Types

**1. Non-Preemptive Priority Scheduling**

Once a process starts, it continues until completion or blocking, even if a higher-priority process arrives.

**2. Preemptive Priority Scheduling**

If a higher-priority process arrives, the currently running process can be interrupted.

### Starvation

Low-priority processes may wait indefinitely if higher-priority processes keep arriving.

### Aging

Aging gradually increases the priority of waiting processes to prevent starvation.

### Priority Inversion

A high-priority process is indirectly delayed by a lower-priority process holding a resource it needs.

Priority inheritance is one technique used to address priority inversion.

### Important Exam Points

- Priority scheduling can be preemptive or non-preemptive.
- Higher-priority processes are selected first.
- Starvation can occur.
- Aging helps prevent starvation.
- Always check whether smaller or larger priority numbers represent higher priority.

---

## 5.5 Round Robin (RR)

**Type:** Preemptive.

Round Robin is commonly used in time-sharing systems.

Each process gets a fixed amount of CPU time called a **Time Quantum**.

If a process does not finish within its time quantum, it is interrupted and moved to the end of the Ready Queue.

### Time Quantum

Time Quantum is the maximum amount of CPU time allocated to a process in one turn.

### Example

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |

Time Quantum = 2.

### Execution Steps

1. P1 gets 2 units. Remaining = 3.
2. P2 gets 2 units. Remaining = 1.
3. P3 gets 1 unit and completes.
4. P1 gets 2 more units. Remaining = 1.
5. P2 gets 1 unit and completes.
6. P1 gets 1 unit and completes.

### Gantt Chart

```text
| P1 | P2 | P3 | P1 | P2 | P1 |
0    2    4    5    7    8    9
```

### Results

| Process | CT | TAT | WT |
|---|---:|---:|---:|
| P1 | 9 | 9 | 4 |
| P2 | 8 | 7 | 4 |
| P3 | 5 | 3 | 2 |

Average Waiting Time:

`AWT = (4 + 4 + 2) / 3`

`AWT = 3.33`

### Advantages

- Fair allocation of CPU time.
- Good response time for interactive systems.
- No process can monopolize the CPU indefinitely.
- Starvation is generally avoided when processes continue receiving turns.

### Disadvantages

- Too many context switches if time quantum is very small.
- A very large time quantum makes it behave like FCFS.
- Performance depends on time quantum.

### Effect of Time Quantum

| Time Quantum | Effect |
|---|---|
| Very small | More context switches and overhead |
| Very large | Behaves like FCFS |
| Appropriate | Better balance between response and overhead |

### Important Exam Points

- Round Robin uses a fixed time quantum.
- Round Robin is preemptive.
- Commonly used in time-sharing systems.
- Very small quantum increases context-switching overhead.
- Very large quantum makes it behave like FCFS.

---

## 5.6 Multilevel Queue Scheduling

The Ready Queue is divided into multiple separate queues based on process type or priority.

Example:

1. System processes.
2. Interactive processes.
3. Batch processes.

Each queue can have its own scheduling algorithm.

Example:

- System Queue → Priority Scheduling.
- Interactive Queue → Round Robin.
- Batch Queue → FCFS.

The CPU can select among queues using fixed-priority scheduling or time slicing among queues.

### Characteristics

- Processes are permanently assigned to a queue in the basic model.
- Different queues can use different scheduling algorithms.
- Higher-priority queues may execute before lower-priority queues.

### Disadvantage

Lower-priority queues may suffer starvation if higher-priority queues continuously have processes.

---

## 5.7 Multilevel Feedback Queue Scheduling (MLFQ)

Similar to Multilevel Queue Scheduling, but processes can move between queues.

### Example

Suppose there are three queues:

- Q1: Highest priority.
- Q2: Medium priority.
- Q3: Lowest priority.

A newly arriving process enters Q1.

If it uses its entire time quantum, it may move to Q2.

If it again uses its entire time quantum, it may move to Q3.

Processes that wait too long may be promoted to a higher-priority queue using aging.

### Multilevel Queue vs Multilevel Feedback Queue

| Multilevel Queue | Multilevel Feedback Queue |
|---|---|
| Fixed queue assignment | Processes can move between queues |
| Less flexible | More flexible |
| Process normally stays in its queue | Process can change priority levels |
| Simpler | More complex |

---

## 5.8 HRRN – Highest Response Ratio Next

HRRN is a non-preemptive scheduling algorithm.

It selects the process with the highest response ratio.

### Formula

`Response Ratio = (Waiting Time + Burst Time) / Burst Time`

### Example

| Process | Waiting Time | Burst Time |
|---|---:|---:|
| P1 | 4 | 2 |
| P2 | 2 | 4 |

For P1:

`RR = (4 + 2) / 2 = 3`

For P2:

`RR = (2 + 4) / 4 = 1.5`

P1 has the higher response ratio, so P1 gets selected.

### Important Points

- HRRN is non-preemptive.
- Selects the highest response ratio.
- Helps reduce starvation compared with SJF.
- Response ratio increases as a process waits longer.

---

# 6. CPU Scheduling Performance Criteria

These criteria help determine whether a scheduling algorithm is good or bad.

| Criterion | Meaning | Desired Result |
|---|---|---|
| CPU Utilization | Percentage of time CPU is busy | Maximum |
| Throughput | Number of processes completed per unit time | Maximum |
| Turnaround Time | Total time from arrival to completion | Minimum |
| Waiting Time | Time spent waiting in Ready Queue | Minimum |
| Response Time | Time until first CPU allocation | Minimum |
| Fairness | Fair CPU allocation among processes | High |

### 6.1 CPU Utilization

Measures how much time the CPU spends doing useful work.

`CPU Utilization = (CPU Busy Time / Total Time) × 100`

Example:

CPU busy time = 80 seconds.

Total time = 100 seconds.

`CPU Utilization = (80 / 100) × 100 = 80%`

### 6.2 Throughput

Number of processes completed per unit of time.

`Throughput = Number of Completed Processes / Total Time`

Example:

10 processes finish in 5 seconds.

`Throughput = 10 / 5 = 2 processes per second`

### 6.3 Average Waiting Time

`AWT = Sum of Waiting Times / Number of Processes`

### 6.4 Average Turnaround Time

`ATAT = Sum of Turnaround Times / Number of Processes`

### 6.5 Average Response Time

`ART = Sum of Response Times / Number of Processes`

---

# 7. Dispatcher

The Dispatcher is the OS component that gives control of the CPU to the process selected by the Short-Term Scheduler.

### Responsibilities

1. Switching context.
2. Switching to user mode.
3. Jumping to the correct instruction in the selected process.

**Remember:**

- Scheduler selects the process.
- Dispatcher hands over CPU control to that process.

---

# 8. Context Switching

Context Switching occurs when the CPU switches from one process to another.

### Steps

1. P1 is executing.
2. An interrupt occurs.
3. The OS saves P1's execution state.
4. The OS restores P2's saved state.
5. P2 starts or resumes execution.

### Information Saved

- Program Counter.
- CPU Registers.
- Process State.
- Other execution-related information.

### Important Points

- Context switching is overhead.
- During switching, the CPU does not perform useful work for the processes being switched.
- Necessary for multitasking and preemptive scheduling.
- PCB stores the information needed to save and restore process context.

---

# 9. Types of Schedulers

The operating system uses three major types of schedulers.

## 9.1 Long-Term Scheduler

Also called the Job Scheduler.

Responsibilities:

- Selects jobs from secondary storage.
- Loads selected jobs into main memory.
- Controls the degree of multiprogramming.

## 9.2 Short-Term Scheduler

Also called the CPU Scheduler.

Responsibilities:

- Selects a process from the Ready Queue.
- Allocates the CPU to that process.
- Runs frequently.

## 9.3 Medium-Term Scheduler

Responsibilities:

- Temporarily removes processes from main memory.
- Can bring them back later.
- Helps control memory usage and degree of multiprogramming.

### Scheduler Comparison

| Scheduler | Other Name | Responsibility |
|---|---|---|
| Long-Term | Job Scheduler | Selects jobs for memory |
| Short-Term | CPU Scheduler | Selects process for CPU |
| Medium-Term | Swapper | Suspends and resumes processes |

**Exam Shortcut:**

- Long-Term → Job Selection.
- Short-Term → CPU Selection.
- Medium-Term → Swapping.

---

# 10. Important Scheduling Problems and Concepts

## 10.1 Starvation

A process waits indefinitely because other processes keep getting selected.

Commonly associated with:

- Priority Scheduling.
- SJF.
- SRTF.

**Solution:** Aging.

## 10.2 Aging

Gradually increases the priority of waiting processes to prevent starvation.

## 10.3 Convoy Effect

A long process makes several short processes wait behind it.

Commonly associated with FCFS.

## 10.4 Priority Inversion

A high-priority process waits for a resource held by a lower-priority process.

Priority inheritance is one technique used to address this problem.

## 10.5 CPU-Bound Process

A process that spends most of its time performing CPU computations.

Example: Complex mathematical calculations.

Characteristics:

- Typically has longer CPU bursts.
- Spends more time using the CPU.

## 10.6 I/O-Bound Process

A process that spends most of its time performing input/output operations.

Example: Reading data from a disk.

Characteristics:

- Typically has shorter CPU bursts.
- Frequently waits for I/O operations.

### CPU-Bound vs I/O-Bound

| CPU-Bound | I/O-Bound |
|---|---|
| More CPU computation | More I/O operations |
| Longer CPU bursts | Shorter CPU bursts |
| Uses CPU frequently | Frequently waits for I/O |

---

# 11. Complete Scheduling Algorithms Comparison

| Algorithm | Preemptive? | Selection Basis |
|---|---|---|
| FCFS | No | Arrival Order |
| SJF | No | Shortest Burst Time |
| SRTF | Yes | Shortest Remaining Time |
| Priority | Both | Highest Priority |
| Round Robin | Yes | Time Quantum |
| Multilevel Queue | Depends on queue policy | Queue Assignment/Priority |
| Multilevel Feedback Queue | Depends on queue policy | Queue and Feedback |
| HRRN | No | Highest Response Ratio |

---

# 12. Important VITMEE Exam Questions – Quick Revision

| Question | Answer |
|---|---|
| Simplest scheduling algorithm? | FCFS |
| Which algorithm follows FIFO? | FCFS |
| Which algorithm causes Convoy Effect? | FCFS |
| Which algorithm minimizes average waiting time under usual SJF assumptions? | SJF |
| Preemptive version of SJF? | SRTF |
| Which algorithm uses time quantum? | Round Robin |
| Which algorithm is commonly used in time-sharing systems? | Round Robin |
| Which algorithm can cause starvation due to low priority? | Priority Scheduling |
| Solution for starvation? | Aging |
| Which algorithm allows movement between queues? | Multilevel Feedback Queue |
| Which algorithm uses response ratio? | HRRN |
| Which component selects the next process? | Short-Term Scheduler |
| Which component transfers CPU control? | Dispatcher |
| Which scheduler is also called Job Scheduler? | Long-Term Scheduler |
| Which scheduler is also called CPU Scheduler? | Short-Term Scheduler |
| Which scheduler handles swapping? | Medium-Term Scheduler |
| What is the preemptive scheduling version of SJF? | SRTF |
| What is the effect of a very large RR time quantum? | Behaves like FCFS |

---

# 13. Numerical Problem-Solving Strategy

Follow these steps for CPU scheduling numerical problems.

1. Read the process table.
2. Identify Arrival Time, Burst Time, Priority and Time Quantum if provided.
3. Identify the scheduling algorithm.
4. Draw the Gantt Chart.
5. Calculate Completion Time.
6. Calculate Turnaround Time using `TAT = CT - AT`.
7. Calculate Waiting Time using `WT = TAT - BT`.
8. Calculate averages by dividing the total by the number of processes.

### Important Rules

- Always check Arrival Time before selecting a process.
- In SJF, select the shortest available burst time.
- In SRTF, select the shortest remaining time.
- In Priority Scheduling, check the priority convention.
- In Round Robin, carefully maintain the Ready Queue order.
- If no process is available, show CPU Idle time.
- Do not confuse Waiting Time with Turnaround Time.

---

# 14. Final Important Points to Memorize

1. CPU Scheduling selects a process from the Ready Queue.
2. FCFS follows FIFO.
3. FCFS is non-preemptive.
4. FCFS suffers from Convoy Effect.
5. SJF selects the shortest CPU burst.
6. SJF is non-preemptive.
7. SRTF is the preemptive version of SJF.
8. Priority Scheduling selects the highest-priority process.
9. Priority Scheduling can be preemptive or non-preemptive.
10. Aging prevents starvation.
11. Round Robin uses a fixed time quantum.
12. Round Robin is preemptive.
13. A very large RR quantum makes it behave like FCFS.
14. A very small RR quantum increases context-switching overhead.
15. Multilevel Queue uses separate queues.
16. Multilevel Feedback Queue allows processes to move between queues.
17. HRRN uses the response-ratio formula.
18. Dispatcher transfers CPU control.
19. Context Switching saves and restores process execution information.
20. Long-Term Scheduler controls job admission.
21. Short-Term Scheduler selects the next process for CPU.
22. Medium-Term Scheduler handles suspension and resumption.

---

## 15. Important Formulas – Last-Minute Revision

```text
Turnaround Time:
TAT = CT - AT

Waiting Time:
WT = TAT - BT

Waiting Time (Alternative):
WT = CT - AT - BT

Response Time:
RT = First CPU Start Time - AT

Average Waiting Time:
AWT = Sum of WT / Number of Processes

Average Turnaround Time:
ATAT = Sum of TAT / Number of Processes

Average Response Time:
ART = Sum of RT / Number of Processes

CPU Utilization:
(Busy Time / Total Time) × 100

Throughput:
Completed Processes / Total Time

HRRN Response Ratio:
(WT + BT) / BT
```

---

**End of Chapter 4 – CPU Scheduling and Scheduling Algorithms**

**VITMEE Preparation:** Give special attention to FCFS, SJF, SRTF, Priority Scheduling and Round Robin numerical problems, Gantt charts, waiting time and turnaround time calculations.