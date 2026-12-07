# VITMEE Data Structures -- Revision Notes

## Completed Chapters: Arrays and Stacks

> These notes cover the completed Arrays lessons and completed Stack
> lessons. **Stack implementation using a linked list is not included**,
> because that lesson has not yet been confirmed complete.

------------------------------------------------------------------------

# 1. ARRAYS

## 1.1 Definition and characteristics

An **array** is a collection of elements of the same data type stored in
**contiguous memory locations**.

Key points: - Elements are accessed using an index. - In C, array
indexing starts at `0`. - If an array has `n` elements, valid indices
are `0` to `n-1`. - Direct access by index takes constant time.

Example:

``` c
int a[5] = {10, 20, 30, 40, 50};
// a[0] = 10; a[4] = 50
```

## 1.2 Types of arrays

-   **One-dimensional (1D):** A linear list of elements.
-   **Two-dimensional (2D):** Elements arranged in rows and columns.
-   **Multidimensional:** Arrays with three or more dimensions.

Example:

``` c
int x[4];       // 1D
int m[3][4];    // 2D: 3 rows, 4 columns
int t[2][3][4]; // 3D
```

## 1.3 Array address calculations

Let: - `BA` = base address (address of the first element) - `w` = size
of each element in bytes - `LB` = lower bound of the index - `i` =
required index

### 1D array

\[ LOC(A\[i\]) = BA + (i-LB)`\times `{=tex}w \]

For a C array, the lower bound is normally `0`:

\[ LOC(A\[i\]) = BA + i`\times `{=tex}w \]

### 2D array: row-major order

C stores 2D arrays in **row-major order** (row by row).

For an array with `N` columns:

\[ LOC(A\[i\]\[j\]) = BA +
w`\big`{=tex}((i-LR)`\times `{=tex}N+(j-LC)`\big`{=tex}) \]

`LR` and `LC` are the lower bounds of the row and column indices.

For a C array `A[M][N]` with zero-based indexing:

\[ LOC(A\[i\]\[j\]) = BA + w(iN+j) \]

### 2D array: column-major order

Column-major order stores elements column by column:

\[ LOC(A\[i\]\[j\]) = BA +
w`\big`{=tex}((j-LC)`\times `{=tex}M+(i-LR)`\big`{=tex}) \]

C uses row-major order, not column-major order.

### 3D array: row-major order

For `A[L][M][N]` with zero-based indices:

\[ LOC(A\[i\]\[j\]\[k\]) = BA + w(iMN+jN+k) \]

**Exam reminder:** Identify the storage order, dimensions, lower bounds,
and element size before substituting values.

## 1.4 Basic array operations

  Operation   Meaning
  ----------- ------------------------------
  Traversal   Visit each element
  Insertion   Add an element at a position
  Deletion    Remove an element
  Searching   Find an element
  Updating    Change an element's value
  Reversal    Reverse the order
  Merging     Combine arrays

### Insertion

To insert at position `pos`, shift elements to the right, starting from
the last element, then place the new value.

``` c
for (i = n - 1; i >= pos; i--)
    a[i + 1] = a[i];

a[pos] = value;
n++;
```

Time complexity: **O(n)** in the general case.

### Deletion

To delete the element at `pos`, shift later elements one position to the
left.

``` c
for (i = pos; i < n - 1; i++)
    a[i] = a[i + 1];

n--;
```

Time complexity: **O(n)** in the general case.

### Searching

-   **Linear search:** Check elements one by one. Works on unsorted
    arrays. Worst-case time: `O(n)`.
-   **Binary search:** Repeatedly divide the search interval into
    halves. Requires a sorted array. Time: `O(log n)`.

### Finding maximum, minimum, and sum

Traverse the array once, updating the maximum, minimum, or running sum.

Time complexity: **O(n)**.

### Second-largest element

Maintain the largest and second-largest values while traversing the
array once.

Time complexity: **O(n)**.

### Reversal using two pointers

Use one pointer at the beginning and another at the end. Swap their
elements, then move both pointers inward until they meet or cross.

-   Time: **O(n)**
-   Extra space: **O(1)**
-   Number of swaps: approximately `n/2`

### Array rotation

Rotation moves elements around while preserving their relative circular
order.

For rotation by `k` positions, first reduce large values of `k`:

\[ k\_{`\text{effective}`{=tex}} = k `\bmod `{=tex}n \]

-   Repeated one-position shifting can take `O(nk)`.
-   Reversal-based rotation takes `O(n)` time and `O(1)` extra space.

### Merging arrays

Merging two already sorted arrays can be done using two pointers.

-   Time complexity: **O(m+n)** for arrays of sizes `m` and `n`.

### Removing duplicates

A simple nested-loop approach compares elements and removes repeated
values.

-   Nested-loop time complexity: **O(n²)**.

### Prefix sums

A prefix-sum array stores cumulative sums.

For an array `a`:

\[ P\[i\] = a\[0\]+a\[1\]+`\cdots`{=tex}+a\[i\] \]

A range sum from index `l` to `r` can be calculated as:

\[ sum(l,r)=P\[r\]-(l\>0 ? P\[l-1\] : 0) \]

After prefix-sum preprocessing, each range-sum query takes **O(1)**
time.

## 1.5 Sparse matrices

A **sparse matrix** contains mostly zero elements.

Instead of storing every element, a 3-tuple representation stores only
non-zero entries. Each entry contains:

`(row, column, value)`

The first row commonly records: - Number of rows - Number of columns -
Number of non-zero elements

This saves storage when the number of non-zero elements is much smaller
than the total number of elements.

## 1.6 Special matrices

-   **Diagonal matrix:** All non-diagonal elements are zero.
-   **Identity matrix:** A diagonal matrix with every diagonal element
    equal to `1`.
-   **Upper triangular matrix:** All elements below the main diagonal
    are zero.
-   **Lower triangular matrix:** All elements above the main diagonal
    are zero.
-   **Symmetric matrix:** `A[i][j] = A[j][i]` for all valid `i, j`;
    equivalently, `A = Aᵀ`.

## 1.7 Array time-complexity summary

  Operation                                      Time complexity
  -------------------------------------------- -----------------
  Access by index                                           O(1)
  Update by index                                           O(1)
  Traversal                                                 O(n)
  Linear search                                             O(n)
  Binary search (sorted array)                          O(log n)
  Insertion at beginning/middle                             O(n)
  Deletion at beginning/middle                              O(n)
  Reversal                                                  O(n)
  Reversal extra space                                      O(1)
  Sorted-array merge                                      O(m+n)
  Prefix-sum range query after preprocessing                O(1)

------------------------------------------------------------------------

# 2. STACKS

## 2.1 Definition

A **stack** is a linear data structure that follows **LIFO**:

**Last In, First Out** -- the last element inserted is the first one
removed.

Insertion and deletion take place at one end called **TOP**.

Example: A stack of plates. The last plate placed on top is the first
plate removed.

## 2.2 Basic stack operations

  Operation            Meaning
  -------------------- ------------------------------------------
  `PUSH(x)`            Insert `x` at TOP
  `POP()`              Remove and return the top element
  `PEEK()` / `TOP()`   Read the top element without removing it
  `isEmpty()`          Check whether the stack is empty
  `isFull()`           Check whether an array stack is full

## 2.3 Stack implementation using an array

For an array-based stack: - Initially, `top = -1`. - Empty condition:
`top == -1`. - Full condition: `top == MAX - 1`.

### PUSH algorithm

1.  Check whether the stack is full.
2.  If full, report **overflow**.
3.  Otherwise increment `top`.
4.  Store the new value at `stack[top]`.

### POP algorithm

1.  Check whether the stack is empty.
2.  If empty, report **underflow**.
3.  Otherwise read `stack[top]`.
4.  Decrement `top`.

### PEEK

If the stack is not empty, return `stack[top]` without changing `top`.

## 2.4 Overflow and underflow

-   **Stack overflow:** Attempting to push into a full array-based
    stack.
-   **Stack underflow:** Attempting to pop from an empty stack.

In a linked-list stack, overflow can occur if memory allocation for a
new node fails.

## 2.5 Stack operation complexities

  Operation              Time complexity
  -------------------- -----------------
  PUSH                              O(1)
  POP                               O(1)
  PEEK                              O(1)
  isEmpty                           O(1)
  Search / traversal                O(n)

## 2.6 Applications of stacks

### Function calls and call stack

When a function is called, information about that call is stored in a
**stack frame**. It can include: - Parameters - Local variables - Return
address - Saved execution state

When the function finishes, its stack frame is removed.

### Recursion

A recursive function calls itself. Each call gets its own stack frame.

Example: factorial

\[ n! = n `\times `{=tex}(n-1)! `\quad `{=tex}(n\>0) \]

\[ 0! = 1 \]

The calls are stored on the call stack until the base case is reached,
then they return in reverse order.

### Parentheses matching

A stack can check whether brackets are balanced.

Basic method: 1. Push every opening bracket `(`, `{`, `[`. 2. For each
closing bracket, check the stack. 3. If the stack is empty or the
bracket types do not match, the expression is invalid. 4. Otherwise pop
the matching opening bracket. 5. At the end, the expression is balanced
only if the stack is empty.

Time complexity: **O(n)**.

### Undo and redo

An application can use stacks to store previous actions. Undo removes
the most recent action; redo can use another stack to track reversed
actions.

### Browser history and backtracking

Stacks can help maintain previously visited pages or earlier states so
that the system can return to a previous state.

### Depth-first search (DFS)

DFS explores a path deeply before backtracking. It can be implemented
using an explicit stack or recursion.

**Remember:** BFS uses a queue; DFS uses a stack (or recursion).

### Expression processing

Stacks are used in: - Infix, prefix, and postfix expression conversion -
Expression evaluation - Compiler parsing

## 2.7 Expression notation

For operands `A`, `B` and operator `+`:

  Notation   Example
  ---------- ---------
  Infix      `A + B`
  Prefix     `+ A B`
  Postfix    `A B +`

-   **Infix:** Operator is between operands.
-   **Prefix:** Operator comes before operands.
-   **Postfix:** Operator comes after operands.

## 2.8 Operator precedence and associativity

Typical precedence from highest to lowest:

1.  Parentheses
2.  Exponentiation `^`
3.  Multiplication, division, modulus: `*`, `/`, `%`
4.  Addition and subtraction: `+`, `-`

Associativity: - Exponentiation `^` is generally right-associative. -
`*`, `/`, `%`, `+`, `-` are generally left-associative.

Example:

\[ A^B^C = A^{(B^C)} \]

Therefore:

`A^B^C` → postfix `ABC^^`

## 2.9 Infix to postfix conversion

Use an operator stack.

Rules: 1. If the token is an operand, add it to the output. 2. If it is
`(`, push it. 3. If it is `)`, pop operators to the output until `(` is
found; discard the parentheses. 4. If it is an operator, pop
higher-precedence operators from the stack first. For equal precedence,
use associativity. 5. At the end, pop all remaining operators.

Examples:

  Infix           Postfix
  --------------- -----------
  `A+B-C`         `AB+C-`
  `A+B*C-D`       `ABC*+D-`
  `(A+B)*(C-D)`   `AB+CD-*`
  `A^B^C`         `ABC^^`

## 2.10 Infix to prefix conversion

A common method: 1. Reverse the infix expression. 2. Swap opening and
closing parentheses. 3. Convert the result to postfix, carefully
handling associativity. 4. Reverse the postfix result to obtain prefix.

Example:

`(A+B)*(C-D)` → prefix `* + A B - C D`

## 2.11 Postfix evaluation

Scan the expression from **left to right**.

1.  If the token is an operand, push it.
2.  If the token is an operator:
    -   Pop the right operand first.
    -   Pop the left operand second.
    -   Apply the operator: `left operator right`.
    -   Push the result.
3.  The final stack value is the answer.

Examples:

`8 2 / 3 +`

-   `8 / 2 = 4`
-   `4 + 3 = 7`

Answer: **7**

`5 2 3 * + 4 -`

-   `2 * 3 = 6`
-   `5 + 6 = 11`
-   `11 - 4 = 7`

Answer: **7**

**Important:** For subtraction and division, operand order matters. If
you pop `right` first and `left` second, calculate `left - right` or
`left / right`.

## 2.12 Prefix evaluation

Scan the expression from **right to left**.

1.  If the token is an operand, push it.
2.  If it is an operator:
    -   Pop the first operand.
    -   Pop the second operand.
    -   Apply the operator in the correct order.
    -   Push the result.
3.  The final stack value is the answer.

Example:

`- + 8 4 3`

-   `8 + 4 = 12`
-   `12 - 3 = 9`

Answer: **9**

## 2.13 Stack dry-run example

Operations:

``` text
PUSH(5)
PUSH(10)
PUSH(15)
POP()
PUSH(20)
```

Stack state, TOP first:

  Operation   Stack
  ----------- -------------
  PUSH(5)     5
  PUSH(10)    10 → 5
  PUSH(15)    15 → 10 → 5
  POP()       10 → 5
  PUSH(20)    20 → 10 → 5

Final TOP = **20**.

------------------------------------------------------------------------

# 3. QUICK EXAM REVISION

## Must-remember facts

1.  C arrays use zero-based indexing.
2.  C stores 2D arrays in row-major order.
3.  Binary search requires sorted data.
4.  Array insertion/deletion at the beginning or middle requires
    shifting.
5.  Reversal using two pointers takes `O(n)` time and `O(1)` extra
    space.
6.  Reduce rotation count using `k % n`.
7.  A sparse matrix has mostly zero elements.
8.  A symmetric matrix satisfies `A[i][j] = A[j][i]`.
9.  Stack follows LIFO.
10. Array stack starts with `top = -1`.
11. Array stack is empty when `top == -1`.
12. Array stack is full when `top == MAX - 1`.
13. Overflow means pushing into a full stack; underflow means popping
    from an empty stack.
14. PUSH, POP, and PEEK take `O(1)` time.
15. DFS uses a stack; BFS uses a queue.
16. Postfix evaluation scans left to right.
17. Prefix evaluation scans right to left.
18. In postfix evaluation, pop the right operand first and then the left
    operand.
19. Exponentiation is right-associative.
20. Balanced parentheses can be checked using a stack.

## Complexity quick sheet

  Task                                                             Complexity
  --------------------------------------------- -----------------------------
  Array indexed access/update                                            O(1)
  Array traversal/linear search                                          O(n)
  Binary search                                                      O(log n)
  Array insertion/deletion (general position)                            O(n)
  Two-pointer reversal                            O(n) time, O(1) extra space
  Sorted array merge                                                   O(m+n)
  Prefix-sum range query after preprocessing                             O(1)
  Stack PUSH / POP / PEEK                                                O(1)
  Stack search / traversal                                               O(n)
  Parentheses matching                                                   O(n)

------------------------------------------------------------------------

**End of completed-chapter notes: Arrays and Stacks (completed lessons
only).**
