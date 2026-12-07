# VITMEE Computer Science -- Data Structures

# Chapter 7: Trees -- Complete Study Notes

> These notes consolidate the tree concepts covered in our lessons:
> terminology, types of trees, binary-tree properties, numerical
> formulas, memory representations, and applications. They are written
> for VITMEE revision.

------------------------------------------------------------------------

## 1. Introduction to Trees

A **tree** is a non-linear, hierarchical data structure made up of nodes
connected by edges.

Unlike an array or linked list, data in a tree is arranged in
parent--child relationships.

### Basic terminology

-   **Node:** An element that stores data.
-   **Edge:** A connection between two nodes.
-   **Root:** The topmost node. It has no parent.
-   **Parent:** A node that has one or more child nodes.
-   **Child:** A node directly connected below another node.
-   **Siblings:** Nodes that share the same parent.
-   **Leaf node / External node:** A node with no children.
-   **Internal node:** A node with at least one child.
-   **Degree of a node:** The number of children that node has.
-   **Degree of a tree:** The maximum degree of any node in the tree.
-   **Path:** A sequence of connected nodes.
-   **Path length:** The number of edges in a path.
-   **Ancestor:** A node on the path from the root to a given node.
-   **Descendant:** A node below a given node.
-   **Subtree:** A node together with all its descendants.
-   **Level:** In these notes, the root is at level 0; each child is one
    level below its parent.
-   **Depth of a node:** The number of edges from the root to that node.
-   **Height of a node:** The number of edges on the longest downward
    path from that node to a leaf.
-   **Height of a tree:** The height of its root; equivalently, the
    maximum depth of any node.

**Convention used for numerical formulas:** Root is at level 0 and
height is measured in edges. Therefore, a tree containing only its root
has height 0.

### Important general properties

For a non-empty tree with `N` nodes:

-   Number of edges = `N - 1`.
-   There is exactly one root.
-   Every node other than the root has exactly one parent.
-   There is a unique simple path from the root to any node.

### Applications of trees

-   File and folder directory structures.
-   Organization charts.
-   Database indexing.
-   Searching and sorting structures.
-   Expression processing.
-   Data compression.
-   Decision-making and machine learning.

------------------------------------------------------------------------

## 2. General Trees and Binary Trees

### 2.1 General tree

A **general tree** allows a node to have any number of children. There
is no fixed maximum number of children per node.

Examples of uses:

-   File directory structures.
-   Organization hierarchies.
-   XML document structures.

### 2.2 Binary tree

A **binary tree** is a tree in which each node can have **at most two
children**.

The children are distinguished as:

-   Left child.
-   Right child.

A node in a binary tree can have: - Zero children. - One child. - Two
children.

**Exam point:** A binary tree does not require every node to have
exactly two children. It allows a maximum of two.

------------------------------------------------------------------------

## 3. Types of Binary Trees

### 3.1 Full binary tree

A **full binary tree** is a binary tree in which every node has either:

-   Exactly zero children, or
-   Exactly two children.

A node cannot have only one child.

Other names: - Strict binary tree. - Proper binary tree.

Let: - `I` = number of internal nodes. - `L` = number of leaf nodes. -
`N` = total number of nodes.

Important formulas:

``` text
L = I + 1
N = 2I + 1
N = I + L
```

Example: If a full binary tree has 7 internal nodes:

``` text
L = 7 + 1 = 8
N = 7 + 8 = 15
```

### 3.2 Complete binary tree

A **complete binary tree** satisfies both conditions:

1.  Every level except possibly the last is completely filled.
2.  The last level is filled from left to right, without gaps before an
    occupied position.

Important points:

-   The last level may be only partially filled.
-   A node may have only one child on the last level.
-   Complete binary trees are well suited to array representation.
-   Binary heaps are complete binary trees.

### 3.3 Perfect binary tree

A **perfect binary tree** satisfies both conditions:

1.  Every internal node has exactly two children.
2.  All leaf nodes are at the same level.

For height `h`, where height is measured in edges:

``` text
Total nodes:          N = 2^(h+1) - 1
Leaf nodes:           L = 2^h
Internal nodes:       I = 2^h - 1
```

Example: A perfect binary tree of height 3:

``` text
N = 2^(3+1) - 1
  = 16 - 1
  = 15 nodes

L = 2^3 = 8 leaves
I = 2^3 - 1 = 7 internal nodes
```

### 3.4 Balanced binary tree

A balanced binary tree keeps the heights of its left and right subtrees
sufficiently close, according to the balancing rule being used.

For an **AVL tree**, the balance factor at every node must be one of:

``` text
-1, 0, +1
```

Balance factor:

``` text
BF = height(left subtree) - height(right subtree)
```

Balanced search trees help keep searching, insertion and deletion
efficient, typically `O(log n)`.

Examples: - AVL tree. - Red-Black tree.

**Important distinction:** "Balanced" can have different formal
definitions in different tree structures. The balance-factor condition
above is specifically the AVL condition.

### 3.5 Degenerate binary tree

A **degenerate binary tree** is a binary tree in which every internal
node has exactly one child.

It resembles a linked list.

Properties:

-   Each non-leaf node has only one child.
-   Its height can be `N - 1` for `N` nodes.
-   Operations in a search tree with this shape can take `O(N)` time.

### 3.6 Skewed binary tree

A **skewed binary tree** is a special degenerate tree in which all nodes
extend in one direction.

Types:

-   **Left-skewed:** Every internal node has only a left child.
-   **Right-skewed:** Every internal node has only a right child.

Every skewed binary tree is degenerate. A degenerate tree need not be
entirely left-skewed or entirely right-skewed; the single-child
direction may change.

### 3.7 Comparison of binary-tree types

  -----------------------------------------------------------------------
  Type                                Main condition
  ----------------------------------- -----------------------------------
  Binary tree                         Each node has at most two children

  Full binary tree                    Every node has 0 or 2 children

  Complete binary tree                All levels except possibly the last
                                      are full; last is filled left to
                                      right

  Perfect binary tree                 Every internal node has 2 children;
                                      all leaves are at the same level

  Balanced binary tree                Subtree heights satisfy a balancing
                                      condition

  Degenerate binary tree              Every internal node has exactly 1
                                      child

  Skewed binary tree                  All children extend in the same
                                      direction
  -----------------------------------------------------------------------

### 3.8 Relationships between tree types

-   Every perfect binary tree is full.
-   Every perfect binary tree is complete.
-   A full binary tree is not necessarily complete.
-   A complete binary tree is not necessarily full.
-   A non-trivial degenerate binary tree is not full because its
    internal nodes have one child.

------------------------------------------------------------------------

## 4. Binary Tree Properties and Numerical Formulas

Use the convention: - Root is at level 0. - Height is measured in
edges. - `h` = height. - `N` = total number of nodes.

### 4.1 Maximum number of nodes at a level

At level `l`:

``` text
Maximum nodes = 2^l
```

Examples:

    Level   Maximum nodes
  ------- ---------------
        0               1
        1               2
        2               4
        3               8
        4              16
        5              32

Example: Maximum nodes at level 5 = `2^5 = 32`.

### 4.2 Maximum number of nodes for a given height

For height `h`:

``` text
Nmax = 2^(h+1) - 1
```

This occurs when every level is full.

Example: Height 4:

``` text
Nmax = 2^(4+1) - 1
     = 32 - 1
     = 31
```

### 4.3 Minimum number of nodes for a given height

For height `h`:

``` text
Nmin = h + 1
```

This occurs in a chain-like (degenerate) binary tree.

Example: Height 5:

``` text
Nmin = 5 + 1 = 6
```

### 4.4 Maximum number of leaf nodes

For a binary tree of height `h`:

``` text
Maximum leaves = 2^h
```

This maximum occurs when the last level is completely filled.

Example: Height 4 gives a maximum of `2^4 = 16` leaves.

### 4.5 Minimum possible height for N nodes

The minimum height occurs when the tree is as full as possible.

``` text
hmin = ceil(log2(N + 1)) - 1
```

Here, `ceil(x)` means rounding up to the next integer.

Example: For 20 nodes:

``` text
hmin = ceil(log2(21)) - 1
```

Since `16 < 21 < 32`, `ceil(log2(21)) = 5`.

``` text
hmin = 5 - 1 = 4
```

### 4.6 Maximum possible height for N nodes

The maximum height occurs in a completely skewed tree:

``` text
hmax = N - 1
```

Example: For 10 nodes:

``` text
hmax = 10 - 1 = 9
```

### 4.7 Relationship between leaf nodes and two-child nodes

Let: - `N0` = number of nodes with zero children. - `N1` = number of
nodes with one child. - `N2` = number of nodes with two children.

Total nodes:

``` text
N = N0 + N1 + N2
```

For every non-empty binary tree:

``` text
N0 = N2 + 1
```

In words:

**Number of leaf nodes = Number of nodes with two children + 1.**

Example: If `N2 = 8` and `N1 = 3`:

``` text
N0 = 8 + 1 = 9
N  = 9 + 3 + 8 = 20
```

### 4.8 Quick formula sheet

  Property                                  Formula
  ----------------------------------------- -----------------------
  Maximum nodes at level `l`                `2^l`
  Maximum nodes at height `h`               `2^(h+1) - 1`
  Minimum nodes at height `h`               `h + 1`
  Maximum leaves at height `h`              `2^h`
  Perfect-tree total nodes                  `2^(h+1) - 1`
  Perfect-tree leaves                       `2^h`
  Perfect-tree internal nodes               `2^h - 1`
  Minimum height for `N` nodes              `ceil(log2(N+1)) - 1`
  Maximum height for `N` nodes              `N - 1`
  Leaf nodes in any non-empty binary tree   `N0 = N2 + 1`
  Total nodes by child count                `N = N0 + N1 + N2`
  Edges in a non-empty tree                 `N - 1`

------------------------------------------------------------------------

## 5. Binary Tree Representation in Memory

Two major methods are used to represent binary trees:

1.  Array representation.
2.  Linked representation.

### 5.1 Array representation

In array representation, tree nodes are stored in array positions.

Consider this tree:

``` text
        A
       / \
      B   C
     / \
    D   E
```

Its 0-based array representation is:

  Array index    0   1   2   3   4
  -------------- --- --- --- --- ---
  Stored value   A   B   C   D   E

Unused child positions can be represented by `NULL` or an appropriate
empty marker.

#### Formulas for 0-based indexing

If a node is at index `i`:

``` text
Left child index  = 2i + 1
Right child index = 2i + 2
Parent index      = floor((i - 1) / 2)
```

Example: Parent at index 1:

``` text
Left child  = 2(1) + 1 = 3
Right child = 2(1) + 2 = 4
```

#### Formulas for 1-based indexing

Some textbooks start the array at index 1.

``` text
Left child index  = 2i
Right child index = 2i + 1
Parent index      = floor(i / 2)
```

**Exam warning:** Check whether indexing starts at 0 or 1 before
applying the formulas.

#### Advantages of array representation

-   Simple to implement.
-   Direct access using indices.
-   No child pointers are needed.
-   Efficient for complete binary trees.
-   Commonly used for binary heaps.

#### Disadvantages

-   Can waste memory for sparse or skewed trees.
-   A fixed-size array may have capacity limitations.
-   Insertion and deletion can be inconvenient for irregular tree
    structures.

### 5.2 Linked representation

In linked representation, each binary-tree node contains:

1.  Data.
2.  Pointer to the left child.
3.  Pointer to the right child.

Conceptual structure:

``` text
+----------+------+-----------+
| Left ptr | Data | Right ptr |
+----------+------+-----------+
```

A pointer stores the address of a child node. If a child does not exist,
its pointer is `NULL`.

#### C structure example

``` c
struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};
```

Meaning:

-   `data` stores the node's value.
-   `left` stores the address of its left child.
-   `right` stores the address of its right child.

#### Advantages

-   Dynamic memory allocation.
-   Nodes can be created when needed.
-   No need to reserve unused array positions.
-   Suitable for irregular tree structures.
-   Insertion and deletion can be convenient.

#### Disadvantages

-   Extra memory is required for pointers.
-   Direct index-based access is unavailable.
-   Pointer handling makes implementation more complicated.

### 5.3 Array vs linked representation

  Array representation              Linked representation
  --------------------------------- -----------------------------------------
  Uses an array                     Uses nodes and pointers
  Index-based                       Pointer-based
  Efficient for complete trees      Suitable for irregular trees
  May waste space in sparse trees   Allocates nodes as needed
  No child pointers stored          Two child pointers per binary-tree node

**Remember:** Binary heaps are commonly implemented using arrays.
General binary trees are commonly implemented using linked
representation.

------------------------------------------------------------------------

## 6. General Tree Representation

A general tree allows any number of children. Common representations
include:

### 6.1 Parent array representation

Each node stores the index of its parent.

Example, assuming nodes are stored in the order `A, B, C, D, E`:

``` text
        A
      / | \
     B  C  D
    /
   E
```

  Node     Index   Parent index
  ------ ------- --------------
  A            0             -1
  B            1              0
  C            2              0
  D            3              0
  E            4              1

`-1` indicates that A is the root and has no parent.

Useful when finding the parent of a node.

### 6.2 Children list representation

Each node stores a list of its children.

For the example above:

``` text
A -> B, C, D
B -> E
C -> None
D -> None
E -> None
```

Useful when nodes can have varying numbers of children.

### 6.3 Left-child right-sibling representation

This method represents a general tree using two pointers per node:

1.  **Left-child pointer:** Points to the first child.
2.  **Right-sibling pointer:** Points to the next sibling.

Example:

``` text
        A
      / | \
     B  C  D
```

Pointer relationships:

``` text
A's left-child pointer -> B
B's right-sibling pointer -> C
C's right-sibling pointer -> D
D's right-sibling pointer -> NULL
```

This representation can represent a general tree using only two pointers
per node.

------------------------------------------------------------------------

## 7. Applications of Trees in Computer Science

Know the tree type and its main application.

### 7.1 Binary Search Tree (BST)

A Binary Search Tree organizes values according to this rule:

-   Values smaller than a node are placed in its left subtree.
-   Values greater than a node are placed in its right subtree.

Applications: - Searching records. - Maintaining ordered data. -
Implementing dictionaries and sets.

### 7.2 Binary heap

A binary heap is a **complete binary tree** that follows a heap-order
property.

Two types:

**Max heap** - Every parent is greater than or equal to its children. -
The maximum value is at the root.

**Min heap** - Every parent is less than or equal to its children. - The
minimum value is at the root.

Applications: - Priority queues. - Heap sort. - Scheduling algorithms.

### 7.3 B-trees and B+ trees

B-trees and B+ trees are balanced multiway search trees. A node can
contain multiple keys and have multiple children.

Applications: - Database indexing. - File systems. - Efficient storage
and retrieval of large datasets.

### 7.4 Expression trees

Expression trees represent mathematical or logical expressions.

Example:

``` text
        *
       / \
      +   C
     / \
    A   B
```

This represents:

``` text
(A + B) * C
```

Applications: - Compilers. - Expression evaluation. - Mathematical
expression processing.

### 7.5 Huffman trees

Huffman trees are used in lossless data compression.

The basic idea: - More frequent characters receive shorter codes. - Less
frequent characters receive longer codes.

Applications: - File compression. - Data encoding. - Huffman-based
compression formats.

### 7.6 Decision trees

Decision trees represent decisions based on conditions.

Example: A decision system may check income, credit history and
eligibility.

Applications: - Machine learning. - Classification. - Decision-making
systems.

### 7.7 Trie (prefix tree)

A Trie stores strings character by character. Words sharing a prefix can
share the corresponding initial path.

Example words:

``` text
CAT
CAR
CAN
```

They share the prefix `CA`.

Applications: - Autocomplete. - Dictionary searching. - Spell
checking. - Prefix matching.

### 7.8 Application revision table

  Tree                 Main application
  -------------------- -------------------------------------
  Binary Search Tree   Searching and ordered data
  Binary heap          Priority queues
  B-tree / B+ tree     Database indexing
  Expression tree      Expression evaluation
  Huffman tree         Data compression
  Decision tree        Machine learning and classification
  Trie                 Prefix searching and autocomplete

------------------------------------------------------------------------

## 8. Important Exam Points and Common Traps

1.  A binary tree allows at most two children, not exactly two.
2.  A full binary tree has either zero or two children per node.
3.  A complete binary tree fills the last level from left to right.
4.  A perfect binary tree has all leaves at the same level and two
    children at every internal node.
5.  A skewed tree has all children in one direction.
6.  A perfect binary tree is both full and complete.
7.  A tree with `N` nodes has `N - 1` edges.
8.  A binary tree of height `h` has at most `2^(h+1) - 1` nodes.
9.  An array representation is especially efficient for complete binary
    trees.
10. Linked representation uses left and right child pointers.
11. Binary heaps are complete binary trees.
12. Huffman trees are used in data compression.
13. B-trees and B+ trees are used in database indexing.
14. Tries are used in prefix searching.
15. Every non-empty binary tree satisfies `N0 = N2 + 1`.
16. In 0-based array representation, left and right child indices are
    `2i+1` and `2i+2`.
17. In 1-based array representation, left and right child indices are
    `2i` and `2i+1`.
18. In left-child right-sibling representation, the right pointer points
    to the next sibling.

------------------------------------------------------------------------

## 9. Topics Mentioned but Not Yet Studied in Detail

The following topics appeared in the original syllabus or were mentioned
as upcoming topics. They were **not taught in detail in these tree
lessons**, so they should be studied separately:

-   Binary Search Tree operations: searching, insertion and deletion.
-   Tree traversal techniques: preorder, inorder, postorder and
    level-order.

The earlier lessons introduced BSTs as an application, but did not cover
their operations or traversal algorithms.

------------------------------------------------------------------------

## 10. Last-Minute Revision Sheet

### Tree types

``` text
General tree       -> Any number of children
Binary tree        -> At most 2 children
Full binary tree   -> 0 or 2 children
Complete tree      -> Last level filled left to right
Perfect tree       -> All leaves same level; internal nodes have 2 children
Balanced tree      -> Subtree heights satisfy a balance condition
Degenerate tree    -> One child per internal node
Skewed tree        -> All children extend in one direction
```

### Most important formulas

``` text
Maximum nodes at level l       = 2^l
Maximum nodes at height h      = 2^(h+1) - 1
Minimum nodes at height h      = h + 1
Maximum leaves at height h     = 2^h
Minimum height for N nodes     = ceil(log2(N+1)) - 1
Maximum height for N nodes     = N - 1
Full binary tree leaves        = I + 1
Full binary tree total nodes   = 2I + 1
Any binary tree                = N0 = N2 + 1
Total binary-tree nodes        = N0 + N1 + N2
Edges in a non-empty tree      = N - 1
```

### Memory representation

``` text
0-based array:
Left child  = 2i + 1
Right child = 2i + 2
Parent      = floor((i-1)/2)

1-based array:
Left child  = 2i
Right child = 2i + 1
Parent      = floor(i/2)

Linked binary-tree node:
Data + Left pointer + Right pointer
```

### Applications

``` text
BST              -> Searching and ordered data
Binary heap      -> Priority queue
B-tree / B+ tree -> Database indexing
Expression tree  -> Expression evaluation
Huffman tree     -> Compression
Decision tree    -> Classification
Trie             -> Prefix search
```

------------------------------------------------------------------------

**Study advice:** First memorize the differences between full, complete
and perfect binary trees. Then practise the numerical formulas and
array-index calculations. Finally, revise the memory representations and
application-to-tree matching questions. These are the key areas covered
in this chapter's notes.
