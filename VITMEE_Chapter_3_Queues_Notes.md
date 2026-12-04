# Chapter 3 -- Queues

## VITMEE Computer Science -- Study Notes

## 1. Introduction

A **Queue** is a linear data structure that follows the **FIFO (First
In, First Out)** principle.

-   The first element inserted is the first element removed.
-   The last element inserted is generally the last element removed.
-   Real-life example: people waiting in a line at a ticket counter.

### Queue ends

-   **FRONT:** The end from which elements are removed.
-   **REAR:** The end at which elements are inserted.

**Remember:** Insertion takes place at REAR; deletion takes place at
FRONT.

## 2. Basic Queue Operations

  Operation              Meaning
  ---------------------- ----------------------------------------------
  `Enqueue(x)`           Insert element `x` at REAR
  `Dequeue()`            Remove and return the FRONT element
  `Peek()` / `Front()`   Return the FRONT element without removing it
  `isEmpty()`            Check whether the queue is empty
  `isFull()`             Check whether a fixed-capacity queue is full

### Overflow and underflow

-   **Overflow:** Attempting to insert into a full fixed-capacity queue.
-   **Underflow:** Attempting to remove an element from an empty queue.

## 3. Queue Using an Array -- Linear Queue

A queue can be implemented using an array and two integer variables,
`front` and `rear`.

For an array of capacity `MAX`:

``` c
int Q[MAX];
int front = -1;
int rear = -1;
```

Initially, both pointers are `-1`, indicating an empty queue.

### Enqueue algorithm (linear queue)

``` text
ENQUEUE(ITEM)

1. If REAR == MAX - 1
       Print "Queue Overflow"
2. Else
       If FRONT == -1
           FRONT = 0
       REAR = REAR + 1
       Q[REAR] = ITEM
3. Stop
```

### Dequeue algorithm (linear queue)

``` text
DEQUEUE()

1. If FRONT == -1 OR FRONT > REAR
       Print "Queue Underflow"
2. Else
       ITEM = Q[FRONT]
       If FRONT == REAR
           FRONT = -1
           REAR = -1
       Else
           FRONT = FRONT + 1
3. Return ITEM
```

### Example

For an array of size 5, perform:

1.  `ENQUEUE(10)`
2.  `ENQUEUE(20)`
3.  `ENQUEUE(30)`
4.  `DEQUEUE()`

The removed value is `10`. The remaining logical queue is `20, 30`. The
pointers are `front = 1`, `rear = 2`.

### Limitation: False overflow

In a simple linear array queue, after deletions, empty positions may
remain at the beginning of the array. If `rear` has reached `MAX - 1`, a
new insertion is not possible using the basic algorithm, even when
earlier positions are vacant.

This situation is called **false overflow** or wasted space. A circular
queue addresses this limitation by reusing vacant positions.

## 4. Circular Queue

A **Circular Queue** is a queue in which the last array position is
logically connected to the first position. It reuses vacant positions by
wrapping the `rear` or `front` index around to the beginning.

For an array of capacity `SIZE`, valid indexes are `0` to `SIZE - 1`.

### Important formulas

**Next rear position:**

``` text
(REAR + 1) % SIZE
```

**Next front position after deletion:**

``` text
(FRONT + 1) % SIZE
```

**Empty condition** (in the common implementation used here):

``` text
FRONT == -1
```

**Full condition** (one array position is reserved to distinguish full
from empty):

``` text
(REAR + 1) % SIZE == FRONT
```

### Circular queue enqueue algorithm

``` text
ENQUEUE(ITEM)

1. If (REAR + 1) % SIZE == FRONT
       Print "Queue Overflow"
2. Else
       If FRONT == -1
           FRONT = 0
           REAR = 0
       Else
           REAR = (REAR + 1) % SIZE
       Q[REAR] = ITEM
3. Stop
```

### Circular queue dequeue algorithm

``` text
DEQUEUE()

1. If FRONT == -1
       Print "Queue Underflow"
2. Else
       ITEM = Q[FRONT]
       If FRONT == REAR
           FRONT = -1
           REAR = -1
       Else
           FRONT = (FRONT + 1) % SIZE
3. Return ITEM
```

### Worked example

Let `SIZE = 5`. Insert `10, 20, 30, 40, 50`.

-   `FRONT = 0`, `REAR = 4`.
-   The queue is full because `(4 + 1) % 5 == 0`, which equals `FRONT`.

Now perform `DEQUEUE()`. The value `10` is removed and `FRONT` becomes
`1`.

Next perform `ENQUEUE(60)`:

``` text
REAR = (4 + 1) % 5
     = 0
```

The value `60` is stored at index `0`. The logical queue order is now
`20, 30, 40, 50, 60`.

**Important:** Circular queues still follow FIFO. Only the way array
positions are reused changes.

## 5. Priority Queue

A **Priority Queue** is a queue in which removal is based on priority
rather than only on arrival order.

Each element has an associated priority. The element with the highest
priority is removed first.

Two common conventions are:

-   **Min-priority queue:** The smallest priority value is treated as
    the highest priority.
-   **Max-priority queue:** The largest priority value is treated as the
    highest priority.

Always check the question's convention: a smaller number does not
universally mean higher priority.

### Example

Suppose smaller numbers mean higher priority:

  Element     Priority
  --------- ----------
  A                  3
  B                  1
  C                  2

Removal order: `B → C → A`.

If two elements have equal priority, a stable priority queue preserves
their arrival order. This depends on the implementation.

### Implementations and typical time complexities

  Operation                          Unsorted array   Binary heap
  -------------------------------- ---------------- -------------
  Insert                                       O(1)      O(log n)
  Find highest/lowest priority                 O(n)          O(1)
  Remove highest/lowest priority               O(n)      O(log n)

A **binary heap** is a common efficient implementation of a priority
queue.

### Applications

-   CPU and job scheduling
-   Emergency triage systems
-   Dijkstra's shortest path algorithm
-   Network scheduling
-   Event-driven simulation

## 6. Double-Ended Queue (Deque)

A **Deque** (double-ended queue) allows insertion and deletion at both
ends.

### Four basic operations

  Operation          Meaning
  ------------------ -------------------
  `InsertFront(x)`   Insert at FRONT
  `InsertRear(x)`    Insert at REAR
  `DeleteFront()`    Remove from FRONT
  `DeleteRear()`     Remove from REAR

### Types of deque

**Input-restricted deque** - Insertion is allowed at only one end. -
Deletion is allowed at both ends.

**Output-restricted deque** - Insertion is allowed at both ends. -
Deletion is allowed at only one end.

Memory aid: - Input restriction means insertion is restricted. - Output
restriction means deletion is restricted.

## 7. Queue Using a Linked List

A linked-list queue is made of nodes. Each node stores data and a
pointer to the next node.

A queue implementation maintains two pointers:

-   `FRONT` points to the first node.
-   `REAR` points to the last node.

Example:

``` text
FRONT                         REAR
  |                             |
  v                             v
[10 | next] -> [20 | next] -> [30 | NULL]
```

### Enqueue using a linked list

1.  Create a new node containing the item.
2.  Set its `next` pointer to `NULL`.
3.  If the queue is empty, set both `FRONT` and `REAR` to the new node.
4.  Otherwise, link the current `REAR` node to the new node.
5.  Move `REAR` to the new node.

### Dequeue using a linked list

1.  If `FRONT == NULL`, report underflow.
2.  Save the data from the FRONT node.
3.  Move `FRONT` to `FRONT->next`.
4.  Delete/free the old FRONT node.
5.  If `FRONT` becomes `NULL`, also set `REAR = NULL`.
6.  Return the saved data.

### Complexity

When both FRONT and REAR pointers are maintained:

  Operation     Time complexity
  ----------- -----------------
  Enqueue                  O(1)
  Dequeue                  O(1)
  Peek                     O(1)
  isEmpty                  O(1)
  Traversal                O(n)

A linked-list queue can grow as memory is available; it is not limited
by a fixed array capacity. Nodes need not occupy contiguous memory, and
each node requires pointer storage.

## 8. Queue Applications

1.  **Breadth First Search (BFS):** A queue helps visit graph vertices
    level by level.
2.  **CPU scheduling:** Ready processes may wait in scheduling queues.
3.  **Printer scheduling:** Print jobs may be processed in arrival
    order.
4.  **Network systems:** Queues hold packets waiting to be processed or
    transmitted.
5.  **Operating systems:** Queues are used in process and resource
    management.
6.  **Customer service systems:** Requests can be handled in arrival
    order.

## 9. Time Complexity Summary

  Operation                                     Typical time complexity
  ------------------------------------------- -------------------------
  Enqueue -- array queue                                           O(1)
  Dequeue -- array queue                                           O(1)
  Peek / Front                                                     O(1)
  isEmpty                                                          O(1)
  isFull -- fixed array                                            O(1)
  Traversal                                                        O(n)
  Enqueue -- linked list with REAR pointer                         O(1)
  Dequeue -- linked list with FRONT pointer                        O(1)

These are typical complexities for the implementations described.
Priority queue complexity depends on its implementation.

## 10. Comparison of Queue Types

  ----------------------------------------------------------------------------
  Feature        Linear queue   Circular queue Priority queue   Deque
  -------------- -------------- -------------- ---------------- --------------
  Removal rule   FIFO           FIFO           Priority         Depends on
                                                                operations

  Insertion      REAR           REAR, with     Based on         Both ends
                                wrap-around    implementation   

  Deletion       FRONT          FRONT, with    By priority      Both ends
                                wrap-around                     

  Main feature   Simple queue   Reuses vacant  Priority-based   Double-ended
                                array          removal          operations
                                positions                       
  ----------------------------------------------------------------------------

## 11. High-Value Exam Facts

  -----------------------------------------------------------------------
  Question                            Answer
  ----------------------------------- -----------------------------------
  Queue follows which principle?      FIFO

  Insertion operation?                Enqueue

  Deletion operation?                 Dequeue

  Insertion end?                      REAR

  Deletion end?                       FRONT

  Initial pointers in the array       FRONT = -1, REAR = -1
  implementation?                     

  Overflow means?                     Insertion into a full queue

  Underflow means?                    Deletion from an empty queue

  Which queue addresses false         Circular queue
  overflow?                           

  Circular queue full condition?      `(REAR + 1) % SIZE == FRONT`

  Circular queue empty condition in   `FRONT == -1`
  this implementation?                

  Which queue removes according to    Priority queue
  priority?                           

  Common efficient priority queue     Binary heap
  implementation?                     

  Deque stands for?                   Double-Ended Queue

  Input-restricted deque?             Insertion at one end; deletion at
                                      both

  Output-restricted deque?            Insertion at both ends; deletion at
                                      one

  Which traversal uses a queue?       Breadth First Search (BFS)

  Linked-list queue pointers?         FRONT and REAR
  -----------------------------------------------------------------------

## 12. Quick Self-Test

1.  Which principle does a queue follow?
2.  At which end does enqueue take place?
3.  What is queue underflow?
4.  What problem does a circular queue solve?
5.  Write the full condition of a circular queue.
6.  Which queue removes elements based on priority?
7.  What is the difference between input-restricted and
    output-restricted deque?
8.  Which data structure is commonly used to implement an efficient
    priority queue?
9.  Which graph traversal algorithm uses a queue?
10. What is the time complexity of enqueue in a linked-list queue when a
    REAR pointer is maintained?

### Answers

1.  FIFO.
2.  REAR.
3.  Attempting to delete from an empty queue.
4.  False overflow / inability to reuse vacant positions in a simple
    linear array queue.
5.  `(REAR + 1) % SIZE == FRONT` (for the implementation described).
6.  Priority queue.
7.  Input-restricted limits insertion to one end; output-restricted
    limits deletion to one end.
8.  Binary heap.
9.  BFS.
10. O(1).

------------------------------------------------------------------------

## 13. Final Revision Checklist

-   [ ] Queue definition and FIFO principle
-   [ ] FRONT and REAR
-   [ ] Enqueue, Dequeue, Peek
-   [ ] Overflow and Underflow
-   [ ] Array implementation of linear queue
-   [ ] False overflow
-   [ ] Circular queue formulas and algorithms
-   [ ] Priority queue and min/max priority
-   [ ] Deque and its two restricted types
-   [ ] Linked-list implementation
-   [ ] Queue applications
-   [ ] Time complexity and comparisons

**VITMEE preparation tip:** Give special attention to circular queue
formulas, pointer movement, priority queue behavior, deque restrictions,
and BFS. Practise tracing a sequence of enqueue and dequeue operations
by writing the FRONT and REAR values after every operation.
