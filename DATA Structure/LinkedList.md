# VITMEE Computer Science – Data Structures
# Chapter 4: Linked Lists
## Lesson 1 – Introduction to Linked Lists

---

## 1. What is a Linked List?

A **Linked List** is a linear data structure in which elements are stored in separate memory locations and connected using pointers.

Unlike arrays, linked-list elements do not need to be stored in contiguous memory locations.

### Example

`10 → 20 → 30 → 40 → 50 → NULL`

Each element is called a **Node**.

### Important Characteristics

1. Elements are stored in nodes.
2. Nodes are connected using pointers.
3. Nodes need not occupy contiguous memory locations.
4. Linked lists can grow or shrink dynamically.
5. Sequential access is used to reach elements.
6. Direct or random access is not supported.

---

## 2. What is a Node?

A node is the basic unit of a linked list.

A node in a basic singly linked list contains two parts:

1. **Data:** Stores the actual value.
2. **Next:** Stores the address of the next node.

### Node Structure

| Data | Next |
|---|---|
| 25 | Address of next node |

A pointer is a variable that stores the memory address of another variable or object.

---

## 3. What is NULL?

NULL represents the absence of a valid next node.

Example:

`10 → 20 → 30 → NULL`

- Node 10 points to node 20.
- Node 20 points to node 30.
- Node 30 points to NULL.

**Important:** The next pointer of the last node in a normal singly linked list contains NULL.

---

## 4. What is HEAD?

HEAD is a pointer that stores the address of the first node of a linked list.

Example:

`HEAD → 10 → 20 → 30 → NULL`

### Important Facts

1. HEAD identifies the first node.
2. If the linked list is empty, HEAD = NULL.
3. HEAD is used to access and traverse the linked list.
4. Losing the only reference to the first node can make the remaining list inaccessible.

---

## 5. Linked List Representation in C

### Defining a Node

```c
struct Node
{
    int data;
    struct Node *next;
};
```

Explanation:

- `struct Node` – Defines a structure called Node.
- `int data` – Stores the actual integer value.
- `struct Node *next` – Stores the address of another Node.

The `*` symbol indicates a pointer.

### Creating a Node

```c
struct Node *newNode;

newNode = malloc(sizeof(struct Node));
```

Explanation:

- `newNode` is a pointer.
- `malloc()` dynamically allocates memory.
- `sizeof(struct Node)` calculates the memory required for one node.

### Assigning Values

```c
newNode->data = 10;
newNode->next = NULL;
```

The `->` operator is used to access structure members through a pointer.

**Exam Point:** Linked lists commonly use dynamic memory allocation to create nodes as needed.

---

## 6. Types of Linked Lists

There are four important types of linked lists.

### A. Singly Linked List

Each node contains:
- Data
- Pointer to the next node

Example:

`10 → 20 → 30 → NULL`

Characteristics:
1. Traversal is possible only in the forward direction.
2. Each node contains one next pointer.
3. The last node points to NULL.

### B. Doubly Linked List

Each node contains three parts:
1. Previous pointer
2. Data
3. Next pointer

Example:

`NULL ← 10 ⇄ 20 ⇄ 30 → NULL`

Characteristics:
1. Supports forward traversal.
2. Supports backward traversal.
3. Requires extra memory for the previous pointer.

### C. Circular Singly Linked List

In a normal singly linked list, the last node points to NULL.

In a circular singly linked list, the last node points back to the first node.

Example:

`10 → 20 → 30 → back to 10`

Characteristics:
1. The last node points to the first node.
2. There is no NULL at the end of a non-empty list.
3. Traversal can continue in a circular manner.

### D. Circular Doubly Linked List

Each node contains:
- Previous pointer
- Data
- Next pointer

Characteristics:
1. Supports forward traversal.
2. Supports backward traversal.
3. The last node connects to the first node.
4. The first node connects backward to the last node.

---

## 7. Comparison of Linked List Types

| Type | Pointers per node | Traversal |
|---|---|---|
| Singly Linked List | 1 (next) | Forward |
| Doubly Linked List | 2 (previous, next) | Both directions |
| Circular Singly Linked List | 1 (next) | Forward, circular |
| Circular Doubly Linked List | 2 (previous, next) | Both directions, circular |

---

## 8. Array vs Linked List

| Arrays | Linked Lists |
|---|---|
| Elements stored in contiguous memory | Nodes need not be contiguous |
| Usually fixed size in traditional arrays | Dynamic size |
| Supports direct/random access | Supports sequential access |
| Access by index: O(1) | Access by position: O(n) |
| Insertion in middle: O(n) | Insertion after a known node: O(1) |
| Deletion in middle: O(n) | Deletion after locating the node: O(1) |
| No pointers needed to connect elements | Pointers connect nodes |
| Less pointer overhead | Additional memory required for pointers |

**Important clarification:** Linked-list insertion or deletion is O(1) when the required node or position is already known. Finding that position may take O(n).

---

## 9. Advantages of Linked Lists

1. Dynamic size – Nodes can be added or removed during execution.
2. Efficient insertion – No need to shift all subsequent elements.
3. Efficient deletion – No need to shift elements.
4. Memory is allocated as required.
5. Useful for implementing stacks, queues and other data structures.

## 10. Disadvantages of Linked Lists

1. No direct/random access.
2. Extra memory is required for pointers.
3. Traversal is generally slower than array indexing.
4. Implementation is more complicated.
5. Backward traversal is not directly possible in a singly linked list.

---

## 11. Important VITMEE Exam Facts

| Question | Answer |
|---|---|
| Basic unit of linked list | Node |
| First node accessed through | HEAD |
| Last node's next pointer in normal singly linked list | NULL |
| Empty linked list | HEAD = NULL |
| Two main parts of a singly linked-list node | Data and next pointer |
| Common memory allocation method | Dynamic allocation |
| Singly linked-list traversal | Forward |
| Doubly linked-list traversal | Forward and backward |
| Circular linked-list last node points to | First node |
| Random access supported? | No |
| Contiguous memory required? | No |
| Pointer stores | Memory address |

---

## 12. Important C Programming Syntax

### Structure Definition

```c
struct Node
{
    int data;
    struct Node *next;
};
```

### Memory Allocation

```c
struct Node *newNode;
newNode = malloc(sizeof(struct Node));
```

### Assigning Data and Next Pointer

```c
newNode->data = 10;
newNode->next = NULL;
```

Remember:
- `malloc()` – Dynamically allocates memory.
- `sizeof()` – Calculates the size of a data type or structure.
- `*` – Indicates a pointer in a declaration.
- `->` – Accesses structure members through a pointer.
- `NULL` – Represents the absence of a valid pointer target.

---

## 13. Quick Revision – Must Remember

1. A linked list is a linear data structure.
2. A linked list consists of nodes.
3. Each basic singly linked-list node contains data and a next pointer.
4. HEAD stores the address of the first node.
5. The last node of a normal singly linked list points to NULL.
6. An empty linked list has HEAD = NULL.
7. Doubly linked lists support forward and backward traversal.
8. Circular linked lists connect the last node back to the first node.
9. Linked lists do not require contiguous memory.
10. Linked lists do not support direct/random access.

---

**End of Lesson 1 – Introduction to Linked Lists**

**Next Lesson:** Singly Linked Lists – Creation, Traversal, Working of Pointers and C Algorithms.

*Preparation target: Understand the concepts, memorize the important facts and practise MCQs before moving to the next lesson.*