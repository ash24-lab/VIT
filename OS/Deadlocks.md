# Chapter 6 – Deadlocks
## VITMEE Computer Science – Operating Systems

---

## 1. What is a Deadlock?

A **Deadlock** is a situation in which a group of processes becomes permanently blocked because each process is waiting for a resource held by another process in the group.

### Example

Consider two processes and two resources:

- P1 holds R1 and requests R2.
- P2 holds R2 and requests R1.

Both processes wait for each other, and neither can proceed.

This situation is called a deadlock.

### Important Terminology

| Term | Meaning |
|---|---|
| Process | A program in execution |
| Resource | Something required by a process |
| Resource allocation | Giving a resource to a process |
| Resource request | Asking for a resource |
| Deadlock | Processes permanently waiting for one another |

Examples of resources:
- Printers
- Memory
- Files
- I/O devices
- Locks and semaphores

---

## 2. Four Necessary Conditions for Deadlock (Coffman Conditions)

A deadlock can occur only when all four conditions hold simultaneously.

These are called the **Coffman Conditions**.

### 2.1 Mutual Exclusion

At least one resource must be non-shareable.

Only one process can use that resource at a time.

Example: A printer is allocated to P1. P2 cannot use the same printer simultaneously if it is exclusively allocated.

### 2.2 Hold and Wait

A process holds at least one resource while waiting for additional resources.

Example:
- P1 holds a printer.
- P1 requests a scanner.
- P1 waits without releasing the printer.

### 2.3 No Preemption

A resource cannot be forcibly taken away from a process.

The process must release the resource voluntarily after completing its work.

Example: The OS cannot simply take an exclusively allocated printer away from a process in the middle of printing.

### 2.4 Circular Wait

A circular chain of processes exists, where each process waits for a resource held by the next process.

Example:

- P1 waits for a resource held by P2.
- P2 waits for a resource held by P3.
- P3 waits for a resource held by P1.

This forms a circle.

### Quick Revision

| Condition | Meaning |
|---|---|
| Mutual Exclusion | One process at a time |
| Hold and Wait | Holding one resource, waiting for another |
| No Preemption | Cannot forcibly take resources |
| Circular Wait | Processes waiting in a circle |

**Important Exam Points:**

1. All four conditions must hold simultaneously for a deadlock to occur.
2. If even one condition is eliminated, deadlock can be prevented.
3. These four conditions are known as Coffman's conditions.
4. Circular wait is a necessary condition for deadlock.

---

## 3. Resource Allocation Graph (RAG)

A **Resource Allocation Graph** is a directed graph used to represent the relationship between processes and resources.

It helps determine whether a deadlock exists or may occur.

### 3.1 Symbols Used in RAG

| Symbol | Represents |
|---|---|
| Circle | Process |
| Rectangle | Resource |
| Dots inside rectangle | Resource instances |

Examples:
- P1, P2, P3 = Processes
- R1, R2, R3 = Resources

### 3.2 Types of Edges

**1. Request Edge**

A directed arrow from a process to a resource.

`P1 → R1`

Meaning: P1 is requesting R1.

**2. Assignment Edge**

A directed arrow from a resource to a process.

`R1 → P1`

Meaning: R1 has been allocated to P1.

### 3.3 Deadlock Using RAG

Suppose:

- R1 is allocated to P1.
- P1 requests R2.
- R2 is allocated to P2.
- P2 requests R1.

This creates a cycle:

`P1 → R2 → P2 → R1 → P1`

There is a circular wait.

### 3.4 Important RAG Exam Rules

| Resource Instances | Cycle in RAG |
|---|---|
| One instance per resource type | Cycle indicates deadlock |
| Multiple instances per resource type | Cycle indicates possibility of deadlock, not necessarily deadlock |

**Remember:**
- Single instance: Cycle = Deadlock.
- Multiple instances: Cycle does not necessarily mean deadlock.

---

## 4. Methods of Handling Deadlocks

There are four major approaches to handling deadlocks:

1. Deadlock Prevention
2. Deadlock Avoidance
3. Deadlock Detection and Recovery
4. Ostrich Approach

---

## 5. Deadlock Prevention

Deadlock prevention means designing the system so that at least one of the four necessary conditions can never occur.

### 5.1 Eliminating Mutual Exclusion

Make resources shareable wherever possible.

Example: Printer spooling allows multiple processes to submit printing jobs to a queue.

Limitation: Some resources cannot be shared.

### 5.2 Eliminating Hold and Wait

Require a process to request all the resources it needs before execution begins.

Alternatively, require it to release all currently held resources before requesting new ones.

Example: A process requiring a printer and scanner must request both before starting execution.

Disadvantage:
- Resources may remain unused for long periods.
- Resource utilization may decrease.

### 5.3 Eliminating No Preemption

Allow the OS to take resources away from a process under suitable conditions.

Example: If a process holding resources requests another unavailable resource, the OS may require it to release its currently held resources.

Limitation: This works only for resources whose state can safely be saved and restored.

### 5.4 Eliminating Circular Wait

Assign a fixed ordering to all resource types.

Processes must request resources only in increasing order.

Example:

`R1 < R2 < R3`

Allowed:
- R1 followed by R2.
- R1 followed by R3.
- R2 followed by R3.

Not allowed:
- R3 followed by R1.

This prevents circular waiting.

### Disadvantages of Deadlock Prevention

- Reduced resource utilization.
- Reduced system performance.
- Processes may wait unnecessarily.
- Resources may remain unused.

**Important Exam Question:**

Which condition is prevented by assigning a fixed ordering to resources?

**Answer: Circular Wait.**

---

## 6. Deadlock Avoidance

Deadlock avoidance means checking every resource request before granting it.

The OS grants a request only if the system remains in a **Safe State**.

### 6.1 Safe State

A system is in a safe state if there exists at least one sequence in which all processes can complete their execution without causing a deadlock.

This sequence is called a **Safe Sequence**.

### 6.2 Example of Safe State

Suppose there are three processes:

- P1
- P2
- P3

Total available resources = 10 units.

| Process | Allocated | Maximum |
|---|---:|---:|
| P1 | 2 | 4 |
| P2 | 3 | 5 |
| P3 | 2 | 3 |

Available resources:

`Available = 10 - (2 + 3 + 2)`

`Available = 3`

Calculate Need:

`Need = Maximum - Allocation`

| Process | Maximum | Allocated | Need |
|---|---:|---:|---:|
| P1 | 4 | 2 | 2 |
| P2 | 5 | 3 | 2 |
| P3 | 3 | 2 | 1 |

Initially, 3 units are available.

1. P1 needs 2 units, so it can finish.
2. P1 releases its 4 allocated units.
3. Available becomes 5.
4. P2 needs 2 units, so it can finish.
5. P2 releases its 5 allocated units.
6. Available becomes 10.
7. P3 can finish.

Safe Sequence:

`P1 → P2 → P3`

Therefore, the system is in a safe state.

### 6.3 Unsafe State

An unsafe state is a state in which the system cannot guarantee that all processes will finish without deadlock.

Important differences:

| State | Meaning |
|---|---|
| Safe State | A safe sequence exists |
| Unsafe State | No safe sequence exists |
| Deadlock State | Processes are actually deadlocked |

**Important:** An unsafe state does not necessarily mean that a deadlock has already occurred.

---

## 7. Banker's Algorithm

**Banker's Algorithm** is a deadlock avoidance algorithm.

It was developed by **Edsger W. Dijkstra**.

It is called Banker's Algorithm because it works similarly to a banker who checks whether lending money will leave enough resources to satisfy future customers safely.

In an operating system:

- Customers = Processes
- Money = Resources
- Lending = Resource allocation

The OS grants resources only if the resulting system remains safe.

### 7.1 Important Data Structures

| Name | Meaning |
|---|---|
| Available | Number of available resource instances |
| Max | Maximum resources required by each process |
| Allocation | Resources currently allocated |
| Need | Resources still required |
| Request | Additional resources requested |

### 7.2 Important Formula

`Need = Max - Allocation`

### 7.3 Banker's Algorithm – Numerical Example

Suppose there are three resource types:

- A
- B
- C

There are five processes:

P0, P1, P2, P3 and P4.

#### Step 1: Allocation Matrix

Resources currently allocated:

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 0 | 1 | 0 |
| P1 | 2 | 0 | 0 |
| P2 | 3 | 0 | 2 |
| P3 | 2 | 1 | 1 |
| P4 | 0 | 0 | 2 |

#### Step 2: Maximum Matrix

Maximum resources required:

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 7 | 5 | 3 |
| P1 | 3 | 2 | 2 |
| P2 | 9 | 0 | 2 |
| P3 | 2 | 2 | 2 |
| P4 | 4 | 3 | 3 |

#### Step 3: Available Resources

`Available = [3, 3, 2]`

#### Step 4: Calculate Need Matrix

Formula:

`Need = Max - Allocation`

For P0:

`Need = [7-0, 5-1, 3-0]`

`Need = [7, 4, 3]`

For P1:

`Need = [3-2, 2-0, 2-0]`

`Need = [1, 2, 2]`

Final Need Matrix:

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 7 | 4 | 3 |
| P1 | 1 | 2 | 2 |
| P2 | 6 | 0 | 0 |
| P3 | 0 | 1 | 1 |
| P4 | 4 | 3 | 1 |

#### Step 5: Find Safe Sequence

Initially:

`Work = [3, 3, 2]`

Work represents the currently available resources during the safety check.

A process can finish if:

`Need ≤ Work`

The comparison must hold for every resource type.

**Check P1:**

Need = [1, 2, 2]

Work = [3, 3, 2]

P1 can finish.

After P1 finishes, it releases its allocated resources:

`Work = [3, 3, 2] + [2, 0, 0]`

`Work = [5, 3, 2]`

**Check P3:**

Need = [0, 1, 1]

Work = [5, 3, 2]

P3 can finish.

After releasing its allocation:

`Work = [5, 3, 2] + [2, 1, 1]`

`Work = [7, 4, 3]`

**Check P4:**

Need = [4, 3, 1]

Work = [7, 4, 3]

P4 can finish.

After releasing its allocation:

`Work = [7, 4, 3] + [0, 0, 2]`

`Work = [7, 4, 5]`

**Check P0:**

Need = [7, 4, 3]

Work = [7, 4, 5]

P0 can finish.

After releasing its allocation:

`Work = [7, 4, 5] + [0, 1, 0]`

`Work = [7, 5, 5]`

**Check P2:**

Need = [6, 0, 0]

Work = [7, 5, 5]

P2 can finish.

All processes have completed.

**Final Safe Sequence:**

`P1 → P3 → P4 → P0 → P2`

Therefore, the system is in a safe state.

### 7.4 Important Banker's Algorithm Exam Points

1. It is a deadlock avoidance algorithm.
2. It requires knowledge of maximum resource requirements in advance.
3. It checks whether granting a request leaves the system safe.
4. It uses Available, Max, Allocation, Need and Work.
5. Need = Max − Allocation.
6. If a safe sequence exists, the state is safe.
7. If no safe sequence exists, the request must not be granted in that state.

### 7.5 Resource Request Algorithm

Suppose process Pi requests resources.

The OS checks three conditions.

**Condition 1:**

`Request_i ≤ Need_i`

If false, the process has exceeded its declared maximum requirement.

**Condition 2:**

`Request_i ≤ Available`

If false, the process must wait.

**Condition 3:**

Temporarily allocate the requested resources and run the safety algorithm.

- If safe: Grant the request.
- If unsafe: Restore the previous allocation state and make the process wait.

---

## 8. Deadlock Detection

Deadlock detection means allowing deadlocks to occur and checking whether the system has entered a deadlocked state.

Unlike prevention and avoidance, the OS does not necessarily stop every potentially dangerous resource allocation.

### 8.1 Detection Methods

1. Single instance of each resource type: Use Wait-For Graph.
2. Multiple instances of resource types: Use a detection algorithm based on Available, Allocation and Request information.

### 8.2 Wait-For Graph

A Wait-For Graph is derived from a Resource Allocation Graph.

It contains only processes.

If P1 is waiting for a resource held by P2, draw:

`P1 → P2`

Example:

`P1 → P2 → P3 → P1`

This forms a cycle.

For a system with a single instance of each resource type, a cycle in the Wait-For Graph indicates deadlock.

### 8.3 Deadlock Detection vs Avoidance

| Detection | Avoidance |
|---|---|
| Allows deadlocks to occur | Prevents unsafe allocations |
| Checks for existing deadlocks | Checks safety before allocation |
| Uses detection algorithms | Uses Banker's Algorithm or RAG-based methods |
| Recovery may be required | Unsafe requests are delayed |

### 8.4 Detection Algorithm for Multiple Resource Instances

The algorithm uses three important data structures:

- Available: Currently available resources.
- Allocation: Resources allocated to each process.
- Request: Additional resources currently requested by each process.

**Steps:**

1. Initialize Work = Available.
2. Find a process whose Finish value is false and whose Request is less than or equal to Work.
3. Assume that process completes.
4. Add its allocated resources to Work.
5. Mark Finish as true.
6. Repeat until no more processes can be selected.
7. Processes remaining with Finish = false are deadlocked under the standard algorithm assumptions.

**Important Difference:**

- Banker's Algorithm uses Max and Need matrices for avoidance.
- Deadlock detection uses the current Request matrix rather than maximum future Need.

---

## 9. Deadlock Recovery

After detecting a deadlock, the OS needs to recover from it.

Two major recovery methods are used.

### 9.1 Process Termination

The OS terminates processes to break the deadlock.

Two approaches:

- Abort all deadlocked processes.
- Abort one process at a time until the deadlock disappears.

Disadvantage: Terminated processes may lose their work.

### 9.2 Resource Preemption

The OS takes resources from some processes and allocates them to others.

This can break the deadlock.

Important considerations:

- Which process should lose its resources?
- How much work will be lost?
- Can the process safely restart?
- Is the same process repeatedly selected as the victim?

### 9.3 Starvation

Starvation occurs when a process waits indefinitely because it repeatedly fails to obtain the resources it needs.

Example:

If the OS always selects P1 as the victim during deadlock recovery, P1 may repeatedly lose its resources and never finish.

This is called starvation.

---

## 10. Ostrich Approach

The **Ostrich Approach** means ignoring the deadlock problem, assuming that deadlocks occur rarely and that the cost of handling them is greater than the cost of ignoring them.

Some general-purpose operating systems use this approach for certain classes of resource deadlocks.

**Exam Point:** The Ostrich Approach does not prevent, avoid or detect deadlocks. It simply ignores the problem.

---

## 11. Deadlock vs Starvation vs Livelock

These three terms are often confused.

| Concept | Meaning |
|---|---|
| Deadlock | Processes are permanently waiting for one another |
| Starvation | A process waits indefinitely because it is repeatedly denied resources |
| Livelock | Processes keep changing states or retrying but make no progress |

### Livelock Example

Two people repeatedly step aside in the same direction to avoid each other, but neither manages to pass.

Both are active, but no progress is made.

---

## 12. Complete Comparison of Deadlock Handling Methods

| Method | Main Idea |
|---|---|
| Prevention | Break at least one necessary condition |
| Avoidance | Grant resources only if the state remains safe |
| Detection | Find deadlocks after they occur |
| Recovery | Remove deadlocks after detection |
| Ostrich Approach | Ignore deadlocks |

### 12.1 Prevention vs Avoidance

| Deadlock Prevention | Deadlock Avoidance |
|---|---|
| Stops a necessary condition from occurring | Checks resource allocation decisions |
| Restricts how resources are requested | Checks system safety |
| Does not require safe-sequence calculation | Requires safety checking |
| Example: Resource ordering | Example: Banker's Algorithm |

---

## 13. Important Formulas for VITMEE

### Formula 1: Need Matrix

`Need = Max - Allocation`

### Formula 2: Available Resources

`Available = Total - Allocated`

Apply this separately to each resource type.

### Formula 3: Work After Process Completion

`Work = Work + Allocation_i`

### Formula 4: Resource Request Conditions

`Request_i ≤ Need_i`

`Request_i ≤ Available`

### Formula 5: Safe State Condition

A system is safe if at least one safe sequence exists in which every process can finish.

---

## 14. Important VITMEE One-Mark Questions

| Question | Answer |
|---|---|
| How many necessary conditions for deadlock? | Four |
| Name of the four conditions? | Coffman Conditions |
| Who developed Banker's Algorithm? | Edsger W. Dijkstra |
| Which algorithm is used for deadlock avoidance? | Banker's Algorithm |
| What is a safe sequence? | An order in which all processes can finish |
| What is a safe state? | A state with at least one safe sequence |
| Which graph represents process-resource relationships? | Resource Allocation Graph |
| Which graph is used for single-instance deadlock detection? | Wait-For Graph |
| What prevents circular wait? | Resource ordering |
| What is the Ostrich Approach? | Ignoring deadlocks |
| What are the two recovery methods? | Process termination and resource preemption |
| Formula for Need? | Max − Allocation |
| Which condition means a resource cannot be forcibly taken? | No Preemption |
| Which condition means a process holds one resource while requesting another? | Hold and Wait |
| Which condition means only one process can use a resource at a time? | Mutual Exclusion |

---

## 15. Important MCQ Revision Points

1. All four Coffman conditions must hold simultaneously for deadlock.
2. Resource ordering prevents circular wait.
3. Banker's Algorithm is used for deadlock avoidance.
4. Need = Max − Allocation.
5. A safe state always has at least one safe sequence.
6. An unsafe state does not necessarily mean deadlock has occurred.
7. A cycle in a single-instance RAG indicates deadlock.
8. A cycle in a multiple-instance RAG does not necessarily indicate deadlock.
9. Wait-For Graph contains only processes.
10. Deadlock recovery uses process termination or resource preemption.
11. Starvation is not one of the four Coffman conditions.
12. Livelock means processes remain active but make no progress.
13. The Ostrich Approach ignores deadlocks.
14. Banker's Algorithm requires maximum resource requirements in advance.
15. Deadlock detection uses Available, Allocation and Request.

---

## 16. Chapter 6 – Final Revision Checklist

- [ ] Definition and examples of deadlock.
- [ ] Four Coffman conditions.
- [ ] Resource Allocation Graph.
- [ ] Request edge and assignment edge.
- [ ] Deadlock prevention and its four methods.
- [ ] Safe state, unsafe state and safe sequence.
- [ ] Banker's Algorithm and numerical problems.
- [ ] Resource Request Algorithm.
- [ ] Deadlock detection and Wait-For Graph.
- [ ] Detection algorithm for multiple resource instances.
- [ ] Deadlock recovery methods.
- [ ] Starvation, livelock and Ostrich Approach.
- [ ] Differences between prevention, avoidance and detection.
- [ ] Important formulas and MCQ facts.

---

## 17. Most Important Topics to Practise

For VITMEE objective examinations, give special attention to:

| Priority | Topic |
|---|---|
| Very High | Four Coffman Conditions |
| Very High | Banker's Algorithm numericals |
| Very High | Safe State and Safe Sequence |
| Very High | Deadlock Prevention vs Avoidance |
| High | Resource Allocation Graph |
| High | Wait-For Graph |
| High | Deadlock Detection |
| High | Deadlock Recovery |
| Medium | Starvation and Livelock |
| Medium | Ostrich Approach |

**Final Advice:** Do not just memorize the definitions. Practise Banker's Algorithm problems until you can independently calculate the Need Matrix and find a safe sequence. Also learn the four Coffman conditions and the differences between deadlock handling methods thoroughly.

**End of Chapter 6 – Deadlocks**