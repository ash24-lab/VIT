# VITMEE – DATA STRUCTURES
# Chapter 9: TREE TRAVERSAL

## 1. Introduction to Tree Traversal

A **tree** is a non-linear data structure consisting of nodes connected through edges.

**Tree Traversal** is the process of visiting every node in a tree exactly once in a particular order.

There are four important tree traversal techniques:

1. Preorder Traversal
2. Inorder Traversal
3. Postorder Traversal
4. Level-order Traversal

The first three are Depth First Search (DFS) techniques. Level-order is a Breadth First Search (BFS) technique.

### Example Binary Tree

```text
          A
         / \
        B   C
       / \ / \
      D  E F  G
```

- A = Root node
- B and C = Children of A
- D and E = Children of B
- F and G = Children of C
- D, E, F, G = Leaf nodes

---

# 2. Preorder Traversal

### Definition

Preorder traversal visits the root node first, followed by the left subtree and then the right subtree.

### Rule

**Root → Left → Right**

Also represented as:

**NLR (Node, Left, Right)**

### Example

```text
          A
         / \
        B   C
       / \ / \
      D  E F  G
```

Step-by-step:

1. Visit A (Root).
2. Visit B (Left subtree).
3. Visit D (Left child of B).
4. Visit E (Right child of B).
5. Visit C (Right subtree).
6. Visit F (Left child of C).
7. Visit G (Right child of C).

### Output

```text
A B D E C F G
```

### Algorithm

```text
PREORDER(root)

1. If root is NULL:
       return

2. Visit root

3. PREORDER(root.left)

4. PREORDER(root.right)
```

### C Program

```c
void preorder(struct Node *root)
{
    if(root != NULL)
    {
        printf("%c ", root->data);

        preorder(root->left);

        preorder(root->right);
    }
}
```

### Applications

- Creating a copy of a tree.
- Serializing a tree (using suitable null markers).
- Generating prefix expressions from expression trees.

**Important:** In preorder, the root is visited FIRST.

---

# 3. Inorder Traversal

### Definition

Inorder traversal visits the left subtree first, then the root node, and finally the right subtree.

### Rule

**Left → Root → Right**

Also represented as:

**LNR (Left, Node, Right)**

### Example

```text
          A
         / \
        B   C
       / \ / \
      D  E F  G
```

Step-by-step:

1. Visit D.
2. Visit B.
3. Visit E.
4. Visit A.
5. Visit F.
6. Visit C.
7. Visit G.

### Output

```text
D B E A F C G
```

### Algorithm

```text
INORDER(root)

1. If root is NULL:
       return

2. INORDER(root.left)

3. Visit root

4. INORDER(root.right)
```

### C Program

```c
void inorder(struct Node *root)
{
    if(root != NULL)
    {
        inorder(root->left);

        printf("%c ", root->data);

        inorder(root->right);
    }
}
```

### Important Application

Inorder traversal of a Binary Search Tree (BST) produces elements in ascending sorted order, assuming the usual BST ordering convention.

Example BST:

```text
          50
         /  \
        30   70
       / \   / \
      20 40 60 80
```

Inorder output:

```text
20 30 40 50 60 70 80
```

**Important:** In inorder, the root is visited in the MIDDLE.

---

# 4. Postorder Traversal

### Definition

Postorder traversal visits the left subtree first, then the right subtree, and finally the root node.

### Rule

**Left → Right → Root**

Also represented as:

**LRN (Left, Right, Node)**

### Example

```text
          A
         / \
        B   C
       / \ / \
      D  E F  G
```

Step-by-step:

1. Visit D.
2. Visit E.
3. Visit B.
4. Visit F.
5. Visit G.
6. Visit C.
7. Visit A.

### Output

```text
D E B F G C A
```

### Algorithm

```text
POSTORDER(root)

1. If root is NULL:
       return

2. POSTORDER(root.left)

3. POSTORDER(root.right)

4. Visit root
```

### C Program

```c
void postorder(struct Node *root)
{
    if(root != NULL)
    {
        postorder(root->left);

        postorder(root->right);

        printf("%c ", root->data);
    }
}
```

### Applications

- Deleting a tree (children are processed before their parent).
- Evaluating postfix expressions using an expression tree.
- Calculating values of expression trees.

**Important:** In postorder, the root is visited LAST.

---

# 5. Level-order Traversal

### Definition

Level-order traversal visits nodes level by level, starting from the root node.

It visits nodes from left to right at each level under the usual convention.

Unlike DFS, it does not explore one complete subtree before moving to the next.

### Rule

**Level by Level (Left to Right)**

Level-order traversal is a form of Breadth First Search (BFS).

### Example

```text
          A             Level 1
         / \
        B   C           Level 2
       / \ / \
      D  E F  G          Level 3
```

Visiting order:

- Level 1: A
- Level 2: B, C
- Level 3: D, E, F, G

### Output

```text
A B C D E F G
```

## Data Structure Used

Level-order traversal uses a **Queue**.

Queue follows FIFO:

**First In, First Out**

### Step-by-step Queue Operation

Initially, insert A into the queue.

| Step | Operation | Queue |
|---|---|---|
| 1 | Remove A; insert B, C | B, C |
| 2 | Remove B; insert D, E | C, D, E |
| 3 | Remove C; insert F, G | D, E, F, G |
| 4 | Remove D | E, F, G |
| 5 | Remove E | F, G |
| 6 | Remove F | G |
| 7 | Remove G | Empty |

### Algorithm

```text
LEVELORDER(root)

1. If root is NULL:
       return

2. Create an empty queue.

3. Insert root into queue.

4. While queue is not empty:

       node = REMOVE(queue)

       Visit node

       If node.left is not NULL:
           INSERT(node.left)

       If node.right is not NULL:
           INSERT(node.right)
```

### C Program

Assume enqueue(), dequeue(), and isEmpty() are correctly implemented.

```c
void levelorder(struct Node *root)
{
    if(root == NULL)
        return;

    enqueue(root);

    while(!isEmpty())
    {
        struct Node *temp = dequeue();

        printf("%c ", temp->data);

        if(temp->left != NULL)
            enqueue(temp->left);

        if(temp->right != NULL)
            enqueue(temp->right);
    }
}
```

### Applications

- Printing a tree level by level.
- Finding nodes at a particular level.
- Finding the minimum depth of a binary tree.
- Finding shortest paths in an unweighted tree using BFS.

**Important:** Level-order = Queue = FIFO = BFS.

---

# 6. Comparison of All Four Traversal Techniques

| Traversal | Visiting Order | Root Position |
|---|---|---|
| Preorder | Root → Left → Right | First |
| Inorder | Left → Root → Right | Middle |
| Postorder | Left → Right → Root | Last |
| Level-order | Level by level | First level |

### Outputs for the Example Tree

```text
          A
         / \
        B   C
       / \ / \
      D  E F  G
```

| Traversal | Output |
|---|---|
| Preorder | A B D E C F G |
| Inorder | D B E A F C G |
| Postorder | D E B F G C A |
| Level-order | A B C D E F G |

### Easy Memory Trick

- Preorder = Root FIRST.
- Inorder = Root in the MIDDLE.
- Postorder = Root LAST.
- Level-order = Visit level by level.

---

# 7. DFS vs BFS

## Depth First Search (DFS)

DFS explores one branch as deeply as possible before returning to explore another branch.

Three types of DFS tree traversal:

1. Preorder
2. Inorder
3. Postorder

DFS is commonly implemented using:

- Recursion (call stack).
- Explicit Stack (iterative implementation).

## Breadth First Search (BFS)

BFS visits nodes level by level.

Level-order traversal is BFS for trees.

BFS uses a Queue.

### Comparison

| DFS | BFS |
|---|---|
| Depth-first exploration | Level-by-level exploration |
| Uses Stack or Recursion | Uses Queue |
| Preorder, Inorder, Postorder | Level-order |
| Explores deep branches first | Explores nearest level first |

**Important MCQ:** Which data structure is used in BFS?

Answer: Queue.

---

# 8. Iterative Tree Traversal

Iterative traversal performs tree traversal without using recursion.

It commonly uses an explicit data structure.

| Traversal | Iterative Data Structure |
|---|---|
| Preorder | Stack |
| Inorder | Stack |
| Postorder | Stack |
| Level-order | Queue |

### Basic Concepts

**Iterative Preorder:**
- Push root into stack.
- Pop and visit a node.
- Push its right child first.
- Push its left child second.
- Repeat until the stack is empty.

Right child is pushed first so that the left child is processed first.

**Iterative Inorder:**
- Push left children onto the stack.
- Pop and visit a node.
- Move to its right subtree.
- Repeat until traversal is complete.

**Iterative Postorder:**
- Can be implemented using two stacks.
- Can also be implemented using one stack with additional tracking.

**Iterative Level-order:**
- Uses a queue.
- Remove and visit nodes.
- Insert their left and right children.

---

# 9. Time and Space Complexity

Let:

- n = Total number of nodes.
- h = Height of the tree.
- w = Maximum number of nodes at any level.

Every traversal visits each node exactly once.

Therefore:

**Time Complexity = O(n)**

### Complexity Table

| Traversal | Time Complexity | Auxiliary Space |
|---|---|---|
| Preorder (Recursive) | O(n) | O(h) |
| Inorder (Recursive) | O(n) | O(h) |
| Postorder (Recursive) | O(n) | O(h) |
| Level-order | O(n) | O(w) |

### Important Points

- DFS recursion uses a call stack.
- The stack space depends on tree height.
- A skewed tree can require O(n) recursive stack space.
- A balanced tree typically requires O(log n) recursive stack space.
- Level-order queue space depends on the maximum width of the tree.

---

# 10. Reconstructing a Binary Tree from Traversals

This is an important examination concept.

Sometimes, a question provides two traversal sequences and asks you to reconstruct the original binary tree.

### Important Rules

| Given Traversals | Can Uniquely Reconstruct a General Binary Tree? |
|---|---|
| Preorder + Inorder | Yes, if node values are distinct |
| Postorder + Inorder | Yes, if node values are distinct |
| Preorder + Postorder | Not always |
| Level-order alone | Not always |

## Example: Preorder + Inorder

Given:

Preorder:
```text
A B D E C F G
```

Inorder:
```text
D B E A F C G
```

### Step 1: Identify Root

The first element of preorder is the root.

Therefore:

```text
Root = A
```

### Step 2: Divide Inorder

Find A in the inorder sequence.

```text
D B E | A | F C G
```

- Left of A = Left subtree.
- Right of A = Right subtree.

### Step 3: Repeat Recursively

Apply the same process to the left and right subtrees.

The reconstructed tree is:

```text
          A
         / \
        B   C
       / \ / \
      D  E F  G
```

---

# 11. Important VITMEE Exam Facts

| Question | Answer |
|---|---|
| Which traversal visits root first? | Preorder |
| Which traversal visits root last? | Postorder |
| Which traversal visits root between left and right? | Inorder |
| Which traversal uses Queue? | Level-order |
| Which traversals are DFS? | Preorder, Inorder, Postorder |
| Which traversal is BFS? | Level-order |
| Which traversal produces sorted output for a BST? | Inorder |
| Which traversal is useful for deleting a tree? | Postorder |
| Which traversal is useful for copying a tree? | Preorder |
| Time complexity of all traversals? | O(n) |
| Which data structure is used for iterative DFS? | Stack |
| Which data structure is used for BFS? | Queue |
| Preorder abbreviation? | NLR |
| Inorder abbreviation? | LNR |
| Postorder abbreviation? | LRN |

---

# 12. Common Mistakes to Avoid

1. Do not confuse preorder and postorder.
2. Inorder means Left → Root → Right.
3. Do not select Stack for basic level-order traversal questions.
4. Preorder always visits root before its subtrees.
5. Postorder always visits root after both subtrees.
6. Level-order processes all nodes at one level before moving to the next.
7. Inorder produces sorted output only for a BST, not every binary tree.
8. Preorder + Postorder cannot always uniquely reconstruct a general binary tree.

---

# 13. Quick Revision Sheet

Memorize these four rules:

### PREORDER
**NLR**

Root → Left → Right

Example output:
```text
A B D E C F G
```

### INORDER
**LNR**

Left → Root → Right

Example output:
```text
D B E A F C G
```

### POSTORDER
**LRN**

Left → Right → Root

Example output:
```text
D E B F G C A
```

### LEVEL-ORDER
**BFS**

Level by level using Queue.

Example output:
```text
A B C D E F G
```

---

# 14. VITMEE Practice Questions

Important concepts to practise:

1. Identify traversal output from a given binary tree.
2. Identify the traversal method from its visiting order.
3. Find the data structure used in each traversal.
4. Calculate traversal time and space complexity.
5. Reconstruct a tree using preorder and inorder.
6. Reconstruct a tree using postorder and inorder.
7. Identify the sorted sequence obtained from a BST.
8. Differentiate DFS and BFS.

### Final Exam Memory Table

| Concept | Remember |
|---|---|
| Preorder | NLR |
| Inorder | LNR |
| Postorder | LRN |
| Level-order | BFS |
| DFS implementation | Stack / Recursion |
| BFS implementation | Queue |
| All traversal time complexities | O(n) |
| BST sorted traversal | Inorder |
| Tree deletion | Postorder |
| Tree copying | Preorder |

**END OF CHAPTER 9 – TREE TRAVERSAL**

These notes cover the concepts, algorithms, examples, C implementations, applications, complexity, and important examination facts studied in this lesson.