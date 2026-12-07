# Chapter 8 – Binary Search Trees (BST)
## VITMEE Computer Science – Complete Study Notes

---

## 1. Introduction to Binary Search Trees

### What is a Binary Tree?

A **Binary Tree** is a tree data structure in which each node can have at most two children:

- Left child
- Right child

### What is a Binary Search Tree (BST)?

A **Binary Search Tree (BST)** is a special type of binary tree in which values are arranged according to a specific ordering rule.

**BST Property:**

1. All values in the left subtree are smaller than the node.
2. All values in the right subtree are greater than the node.
3. Both left and right subtrees must also satisfy the BST property.

### Example of a BST

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

For root node 50:

- Left subtree: 30, 20, 40 (smaller than 50).
- Right subtree: 70, 60, 80 (greater than 50).

Therefore, it is a valid BST.

### Important Tree Terminology

| Term | Meaning |
|---|---|
| Root | Topmost node of a tree |
| Parent | Node that has children |
| Child | Node directly connected below another node |
| Leaf node | Node with no children |
| Subtree | A smaller tree inside a larger tree |
| Left child | Child on the left side |
| Right child | Child on the right side |
| Height | Number of edges in the longest path from root to a leaf |

---

## 2. Properties of BST

1. Every node has at most two children.
2. All values in the left subtree are smaller than the node.
3. All values in the right subtree are greater than the node.
4. Both subtrees must independently satisfy the BST property.
5. The minimum element is found at the leftmost node.
6. The maximum element is found at the rightmost node.
7. Inorder traversal produces elements in ascending order.
8. Searching, insertion and deletion depend on the height of the tree.

**Important:** A binary tree is not necessarily a BST, but every BST is a binary tree.

### Binary Tree vs Binary Search Tree

| Binary Tree | Binary Search Tree |
|---|---|
| Each node has at most two children | Each node has at most two children |
| No specific value-ordering rule | Follows BST ordering rules |
| Searching may require O(n) | Searching can take O(log n) when balanced |
| Inorder need not be sorted | Inorder produces sorted values |

---

## 3. Searching in a BST

Searching means finding whether a particular value exists in the tree.

### Example

Search for 60 in the following BST:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

### Step-by-Step Process

1. Start at root 50.
2. 60 is greater than 50, so move right.
3. Visit 70.
4. 60 is smaller than 70, so move left.
5. Visit 60.
6. The value matches. Searching is successful.

Search path:

```text
50 → 70 → 60
```

### Searching Algorithm

```text
SEARCH(root, key)

1. If root is NULL:
       Return NOT FOUND

2. If key == root.data:
       Return FOUND

3. If key < root.data:
       Search in left subtree

4. Otherwise:
       Search in right subtree
```

**Important points:**

- If the key is smaller than the current node, search left.
- If the key is greater than the current node, search right.
- If the current node is NULL, the element is not present.
- Searching depends on the height of the BST.

---

## 4. Insertion in a BST

Insertion means adding a new node while maintaining the BST property.

**Rule:** A new value is inserted at an appropriate empty leaf position.

### Example

Insert the following values in order:

`50, 30, 70, 20, 40, 60, 80`

#### Step 1: Insert 50

The tree is empty, so 50 becomes the root.

```text
50
```

#### Step 2: Insert 30

30 is smaller than 50, so insert on the left.

```text
    50
   /
  30
```

#### Step 3: Insert 70

70 is greater than 50, so insert on the right.

```text
    50
   /  \
  30   70
```

#### Step 4: Insert 20

20 < 50 → Left.

20 < 30 → Left.

```text
       50
      /  \
    30    70
   /
  20
```

#### Step 5: Insert 40

40 < 50 → Left.

40 > 30 → Right.

```text
       50
      /  \
    30    70
   / \
  20  40
```

Continue the same process for 60 and 80.

Final BST:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

### Insertion Algorithm

```text
INSERT(root, key)

1. If root is NULL:
       Create a new node
       Return that node

2. If key < root.data:
       Insert into left subtree

3. If key > root.data:
       Insert into right subtree

4. Return root
```

**Important:** Insertion follows the same comparison process as searching. A new node is created when an empty position is found.

### Inserting Sorted Values

Suppose we insert:

`10, 20, 30, 40, 50`

The resulting BST is:

```text
10
  \
   20
     \
      30
        \
         40
           \
            50
```

This is called a **right-skewed BST**.

A skewed BST resembles a linked list and has poor searching performance.

---

## 5. Deletion in a BST

Deletion means removing a node while maintaining the BST property.

There are THREE cases of BST deletion.

### Case 1: Deleting a Leaf Node

A leaf node has no children.

Example: Delete 20.

Before:

```text
          50
        /    \
      30      70
     /  \
    20  40
```

After:

```text
          50
        /    \
      30      70
        \
        40
```

**Rule:** If the node has no children, delete it directly.

### Case 2: Deleting a Node with One Child

Example:

```text
          50
        /    \
      30      70
        \
        40
```

Delete 30.

Node 30 has only one child: 40.

Connect 40 directly to 50.

Before:

```text
       50
      /
     30
       \
        40
```

After:

```text
       50
      /
     40
```

**Rule:** Replace the deleted node with its only child.

This applies whether the node has only a left child or only a right child.

### Case 3: Deleting a Node with Two Children

This is the most complicated case.

Consider:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

Suppose we want to delete 50.

Since 50 has two children, we need a suitable replacement.

There are two possible choices:

1. Inorder Successor.
2. Inorder Predecessor.

#### A. Inorder Successor

The inorder successor is the next greater element in inorder traversal.

**Definition:** The smallest value greater than the given node.

To find the inorder successor:

1. Go to the right subtree.
2. Find the smallest (leftmost) value.

For node 50:

Right subtree:

```text
       70
      /  \
     60  80
```

The smallest value is 60.

Therefore:

`Inorder Successor of 50 = 60`

Replace 50 with 60 and delete the original 60.

Result:

```text
             60
           /    \
         30      70
        /  \       \
       20  40      80
```

#### B. Inorder Predecessor

The inorder predecessor is the previous smaller element in inorder traversal.

**Definition:** The largest value smaller than the given node.

To find the inorder predecessor:

1. Go to the left subtree.
2. Find the largest (rightmost) value.

For node 50:

Left subtree:

```text
       30
      /  \
     20  40
```

The largest value is 40.

Therefore:

`Inorder Predecessor of 50 = 40`

Replace 50 with 40 and delete the original 40.

Result:

```text
             40
           /    \
         30      70
        /       /  \
       20      60  80
```

Both replacement methods are correct.

### Summary of BST Deletion

| Deletion case | Method |
|---|---|
| Node with no children | Delete directly |
| Node with one child | Replace with its child |
| Node with two children | Replace using inorder successor or predecessor |

**Very Important Exam Facts:**

- Inorder successor = Minimum element in right subtree.
- Inorder predecessor = Maximum element in left subtree.

---

## 6. Finding Minimum and Maximum in BST

Consider:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

### Minimum Element

The minimum element is the leftmost node.

Path:

`50 → 30 → 20`

Therefore:

`Minimum = 20`

### Maximum Element

The maximum element is the rightmost node.

Path:

`50 → 70 → 80`

Therefore:

`Maximum = 80`

### Minimum Algorithm

```text
MINIMUM(root):

    While root.left is not NULL:
        root = root.left

    Return root
```

### Maximum Algorithm

```text
MAXIMUM(root):

    While root.right is not NULL:
        root = root.right

    Return root
```

---

## 7. Balanced BST and Skewed BST

### A. Balanced BST

A balanced BST has approximately equal heights on the left and right sides, keeping its overall height small.

Example:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

Searching, insertion and deletion take approximately:

`O(log n)`

### B. Skewed BST

A skewed BST has nodes mostly on one side.

Example:

```text
10
  \
   20
     \
      30
        \
         40
           \
            50
```

Searching may require visiting every node.

Time complexity:

`O(n)`

**Important:** An ordinary BST does not automatically remain balanced.

Examples of self-balancing BSTs include:

- AVL Tree
- Red-Black Tree

---

## 8. Time Complexity of BST

The performance of BST operations depends on the height of the tree.

### Height of a Tree

Height is the number of edges in the longest path from the root to a leaf.

Example:

```text
       50
      /  \
     30  70
    /
   20
```

Longest path:

`50 → 30 → 20`

Height = 2 edges.

### BST Complexity Table

| Operation | Average Case | Worst Case |
|---|---|---|
| Searching | O(log n) | O(n) |
| Insertion | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |
| Finding minimum | O(log n) | O(n) |
| Finding maximum | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

**Note:** Average-case O(log n) assumes reasonably distributed insertion orders. An ordinary BST can become skewed.

### Why does worst-case complexity become O(n)?

Suppose values are inserted in ascending order:

`1, 2, 3, 4, 5, ..., 1000`

The resulting tree becomes right-skewed.

To search for 1000, we may need to visit all 1000 nodes.

Therefore, worst-case complexity is:

`O(n)`

In a balanced BST, the height is approximately logarithmic.

Therefore, searching, insertion and deletion are approximately:

`O(log n)`

---

## 9. BST Traversal

Three important depth-first traversal methods are:

1. Preorder
2. Inorder
3. Postorder

Consider:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

### A. Preorder Traversal

Order:

`Root → Left → Right`

Output:

`50, 30, 20, 40, 70, 60, 80`

### B. Inorder Traversal

Order:

`Left → Root → Right`

Output:

`20, 30, 40, 50, 60, 70, 80`

**Important:** Inorder traversal of a BST produces sorted values in ascending order.

### C. Postorder Traversal

Order:

`Left → Right → Root`

Output:

`20, 40, 30, 60, 80, 70, 50`

### Traversal Comparison

| Traversal | Order |
|---|---|
| Preorder | Root, Left, Right |
| Inorder | Left, Root, Right |
| Postorder | Left, Right, Root |

---

## 10. Important BST Exam Facts

| Question | Answer |
|---|---|
| BST full form | Binary Search Tree |
| BST is a type of | Binary Tree |
| Maximum children per node | 2 |
| Left subtree contains | Smaller values |
| Right subtree contains | Greater values |
| Minimum element | Leftmost node |
| Maximum element | Rightmost node |
| Inorder successor | Minimum in right subtree |
| Inorder predecessor | Maximum in left subtree |
| Traversal producing sorted order | Inorder |
| Easiest deletion case | Leaf node |
| Most complicated deletion case | Node with two children |
| Balanced BST searching | O(log n) |
| Skewed BST searching | O(n) |
| Traversal complexity | O(n) |

### Duplicate Values

The examples in these notes assume distinct keys.

If duplicate values are allowed, the BST implementation must specify a consistent rule, such as storing a count or placing equal values on a designated side.

---

## 11. Important VITMEE Points to Memorize

1. Every BST is a binary tree, but every binary tree is not a BST.
2. Left subtree values are smaller than the node.
3. Right subtree values are greater than the node.
4. Inorder traversal of BST produces ascending order.
5. Minimum value is the leftmost node.
6. Maximum value is the rightmost node.
7. Inorder successor is the minimum in the right subtree.
8. Inorder predecessor is the maximum in the left subtree.
9. BST deletion has three cases.
10. Deleting a node with two children requires a suitable replacement.
11. An ordinary BST can become skewed.
12. Balanced BST operations take approximately O(log n).
13. Worst-case searching, insertion and deletion take O(n).
14. Traversal takes O(n).

---

## 12. Quick Revision – One-Page Summary

| Topic | Remember |
|---|---|
| BST rule | Left < Root < Right |
| Search | Compare and move left/right |
| Insertion | Insert at an appropriate empty leaf position |
| Deletion – Case 1 | Remove leaf directly |
| Deletion – Case 2 | Replace with only child |
| Deletion – Case 3 | Use successor or predecessor |
| Successor | Smallest in right subtree |
| Predecessor | Largest in left subtree |
| Minimum | Leftmost node |
| Maximum | Rightmost node |
| Inorder | Sorted ascending order |
| Balanced BST | O(log n) operations |
| Skewed BST | O(n) operations |
| Traversal | O(n) |

---

**End of Chapter 8 – Binary Search Trees (BST)**

**VITMEE Preparation:** Give special attention to BST construction, deletion cases, inorder successor/predecessor, traversal outputs and time complexity. These are important areas for examination practice.