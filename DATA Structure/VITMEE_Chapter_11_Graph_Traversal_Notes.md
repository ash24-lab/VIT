# VITMEE Computer Science -- Data Structures

# Chapter 11: Graph Traversal

## Breadth First Search (BFS), Depth First Search (DFS) and Applications

These notes cover the complete Chapter 11 lesson: graph traversal
fundamentals, BFS, DFS, algorithms, pseudocode, examples, applications,
disconnected graphs, comparisons, and time and space complexity.

------------------------------------------------------------------------

## 1. What Is Graph Traversal?

A **graph** is a non-linear data structure consisting of vertices
(nodes) and edges (connections between vertices).

**Graph traversal** is the process of visiting or exploring the vertices
of a graph in a systematic order.

The two major graph traversal techniques are:

1.  **Breadth First Search (BFS)**
2.  **Depth First Search (DFS)**

### BFS and DFS at a glance

  -----------------------------------------------------------------------
  BFS                                 DFS
  ----------------------------------- -----------------------------------
  Visits nearby vertices first, level Explores one branch as deeply as
  by level                            possible before backtracking

  Uses a queue                        Uses a stack

  Follows FIFO                        Follows LIFO
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 2. Breadth First Search (BFS)

## 2.1 Definition

**Breadth First Search (BFS)** is a graph traversal algorithm that
explores vertices level by level, visiting the nearest unvisited
neighboring vertices first.

In simple words, BFS visits all the immediate neighbors of a vertex
before moving to the next level.

For example, imagine exploring a network from one starting point:

1.  Visit all vertices directly connected to the starting vertex.
2.  Then visit vertices connected to those vertices.
3.  Continue until all reachable vertices have been explored.

## 2.2 Data Structure Used in BFS

**BFS uses a Queue.**

\[ `\boxed{BFS \rightarrow Queue}`{=tex} \]

A queue follows **FIFO (First In, First Out)**. The element inserted
first is removed first.

For example, if a queue contains `A, B, C`, then A is removed first.

This behavior helps BFS explore vertices level by level.

## 2.3 BFS Example -- Step by Step

Consider this undirected graph:

``` text
             A
           /   \
          B     C
         / \     \
        D   E     F
```

Connections:

-   A is connected to B and C.
-   B is connected to D and E.
-   C is connected to F.

Start BFS from vertex A. Assume neighbors are considered in alphabetical
order.

### Step 1: Start at A

-   Visit A.
-   Mark A as visited.
-   Insert A into the queue.

Queue: `A`

Visited: `A`

### Step 2: Remove A

-   Remove A from the queue.
-   Its unvisited neighbors are B and C.
-   Mark B and C as visited and insert them.

Queue: `B, C`

Visited: `A, B, C`

### Step 3: Remove B

-   Remove B.
-   Its unvisited neighbors are D and E.
-   Mark D and E as visited and insert them.

Queue: `C, D, E`

Visited: `A, B, C, D, E`

### Step 4: Remove C

-   Remove C.
-   Its unvisited neighbor is F.
-   Mark F as visited and insert it.

Queue: `D, E, F`

Visited: `A, B, C, D, E, F`

### Step 5: Remove D

D has no unvisited neighbors.

Queue: `E, F`

### Step 6: Remove E

E has no unvisited neighbors.

Queue: `F`

### Step 7: Remove F

F has no unvisited neighbors.

Queue becomes empty. BFS is complete.

**Final BFS traversal:**

\[
`\boxed{A \rightarrow B \rightarrow C \rightarrow D \rightarrow E \rightarrow F}`{=tex}
\]

Levels:

-   Level 0: A
-   Level 1: B, C
-   Level 2: D, E, F

**Important:** If a vertex has multiple neighbors, the order in which
they are visited depends on the order in which its neighbors are stored
or considered.

## 2.4 BFS Algorithm

``` text
BFS(G, start)

1. Create an empty queue Q.
2. Mark all vertices as unvisited.
3. Mark start as visited.
4. Insert start into Q.

5. While Q is not empty:
      a. Remove a vertex u from Q.
      b. Visit u.

      c. For every neighbor v of u:
            If v is unvisited:
                Mark v as visited.
                Insert v into Q.

6. Stop.
```

**Important implementation point:** Mark a vertex as visited when it is
inserted into the queue, not when it is later removed. This prevents the
same vertex from being inserted multiple times through different
neighbors.

## 2.5 BFS Pseudocode in C Style

``` c
BFS(Graph G, int start)
{
    Create empty queue Q;

    visited[start] = 1;
    enqueue(Q, start);

    while (!isEmpty(Q))
    {
        u = dequeue(Q);
        print(u);

        for each vertex v adjacent to u
        {
            if (visited[v] == 0)
            {
                visited[v] = 1;
                enqueue(Q, v);
            }
        }
    }
}
```

This is conceptual pseudocode. The queue functions and graph
representation depend on the implementation.

## 2.6 BFS Applications

### 1. Shortest Path in an Unweighted Graph

BFS finds a shortest path (minimum number of edges) from a starting
vertex to other reachable vertices in an unweighted graph.

Example: Finding the minimum number of connections between two people in
a social network.

### 2. Social Networking

BFS can find people directly connected to you, then friends of friends,
and so on.

### 3. Web Crawling

BFS can explore web pages level by level through links.

### 4. Network Broadcasting

BFS can model sending information through a network in successive
levels.

### 5. Finding Connected Components

BFS can identify connected components in an undirected graph by starting
a new BFS from each unvisited vertex.

### 6. Level-Order Traversal of Trees

BFS is used to visit tree nodes level by level.

## 2.7 BFS Time and Space Complexity

Let:

-   \(V\) = number of vertices.
-   \(E\) = number of edges.

  Graph representation     BFS time complexity
  ---------------------- ---------------------
  Adjacency list                      (O(V+E))
  Adjacency matrix                   (O(V\^2))

### Why is BFS (O(V+E)) with an adjacency list?

-   Every vertex is visited at most once.
-   Every edge is examined at most a constant number of times (twice in
    an undirected graph).

Therefore:

\[ `\boxed{O(V+E)}`{=tex} \]

### Why is BFS (O(V\^2)) with an adjacency matrix?

For each vertex, BFS may scan an entire row of (V) matrix entries to
find its neighbors. Across (V) vertices:

\[ V `\times `{=tex}V = V\^2 \]

Therefore:

\[ `\boxed{O(V^2)}`{=tex} \]

### BFS Auxiliary Space

\[ `\boxed{O(V)}`{=tex} \]

This includes the visited information and the queue. The graph's own
storage is additional.

**Exam point:** BFS uses a queue and finds shortest paths in unweighted
graphs.

------------------------------------------------------------------------

# 3. Depth First Search (DFS)

## 3.1 Definition

**Depth First Search (DFS)** is a graph traversal algorithm that
explores a path as deeply as possible before backtracking to explore
other paths.

In simple words:

1.  Choose one path.
2.  Continue exploring along it while an unvisited neighbor exists.
3.  When no unvisited neighbor is available, return to a previous
    vertex.
4.  Explore another unvisited path.
5.  Continue until all reachable vertices are visited.

This is similar to exploring a maze and returning to a junction when a
path ends.

## 3.2 Data Structure Used in DFS

**DFS uses a Stack.**

\[ `\boxed{DFS \rightarrow Stack}`{=tex} \]

A stack follows **LIFO (Last In, First Out)**. The most recently
inserted element is removed first.

DFS can be implemented using:

1.  An explicit stack.
2.  Recursion, which uses the program's call stack.

## 3.3 DFS Example -- Step by Step

Use the same graph:

``` text
             A
           /   \
          B     C
         / \     \
        D   E     F
```

Start DFS from A. Assume neighbors are considered in alphabetical order.

### Step 1: Start at A

Visit A.

### Step 2: Go to B

A's first unvisited neighbor is B. Visit B.

### Step 3: Go to D

B's first unvisited neighbor is D. Visit D.

D has no unvisited neighbors, so backtrack to B.

### Step 4: Go to E

B's next unvisited neighbor is E. Visit E.

E has no unvisited neighbors. Backtrack to B, then A.

### Step 5: Go to C

A's next unvisited neighbor is C. Visit C.

### Step 6: Go to F

C's unvisited neighbor is F. Visit F.

F has no unvisited neighbors. DFS is complete.

**Final DFS traversal:**

\[
`\boxed{A \rightarrow B \rightarrow D \rightarrow E \rightarrow C \rightarrow F}`{=tex}
\]

This order assumes alphabetical neighbor selection. Different neighbor
orders can produce different valid DFS traversals.

## 3.4 Understanding Backtracking

Backtracking is a central idea in DFS.

Suppose DFS follows:

\[ A `\rightarrow `{=tex}B `\rightarrow `{=tex}D \]

If D has no unvisited neighbors, DFS returns to B and checks whether B
has another unvisited neighbor. If E is available, DFS visits E.

Returning to a previous vertex to explore another option is called
**backtracking**.

## 3.5 Recursive DFS Algorithm

``` text
DFS(G, u)

1. Mark vertex u as visited.
2. Visit u.

3. For every neighbor v of u:
      If v is unvisited:
          DFS(G, v).

4. Stop when all reachable vertices are visited.
```

DFS calls itself. This is called **recursion**.

## 3.6 DFS Pseudocode in C Style

``` c
DFS(Graph G, int u)
{
    visited[u] = 1;
    print(u);

    for each vertex v adjacent to u
    {
        if (visited[v] == 0)
        {
            DFS(G, v);
        }
    }
}
```

This is the recursive DFS algorithm.

## 3.7 Iterative DFS Using a Stack

DFS can also be implemented without recursion by using an explicit
stack.

``` text
DFS(G, start)

1. Create an empty stack S.
2. Push start onto S.

3. While S is not empty:
      u = Pop(S)

      If u is unvisited:
          Mark u as visited.
          Visit u.

          Push all unvisited neighbors of u
          onto S.

4. Stop.
```

**Important:** If you want the same alphabetical traversal as the
recursive version, push neighbors in reverse alphabetical order onto the
stack, because the stack processes the last pushed neighbor first.

## 3.8 DFS Applications

### 1. Cycle Detection

DFS can detect cycles in directed and undirected graphs using
appropriate visited-state or parent tracking techniques.

### 2. Topological Sorting

DFS can be used to perform topological sorting on a Directed Acyclic
Graph (DAG).

### 3. Finding Connected Components

DFS can identify connected components in an undirected graph.

### 4. Path Finding

DFS can find a path between two vertices if one exists, although it does
not guarantee the shortest path.

### 5. Maze Solving

DFS can explore paths in a maze and backtrack when it reaches a dead
end.

### 6. Strongly Connected Components

DFS is used in algorithms such as Kosaraju's algorithm to find strongly
connected components in directed graphs.

### 7. Detecting Reachability

DFS determines which vertices can be reached from a starting vertex.

## 3.9 DFS Time and Space Complexity

Let:

-   \(V\) = number of vertices.
-   \(E\) = number of edges.

  Graph representation     DFS time complexity
  ---------------------- ---------------------
  Adjacency list                      (O(V+E))
  Adjacency matrix                   (O(V\^2))

### Why is DFS (O(V+E)) with an adjacency list?

-   Each vertex is visited once.
-   Each edge is examined a bounded number of times.

Therefore:

\[ `\boxed{O(V+E)}`{=tex} \]

### Why is DFS (O(V\^2)) with an adjacency matrix?

For each vertex, DFS may scan all (V) possible neighbors. Across (V)
vertices:

\[ V `\times `{=tex}V = V\^2 \]

Therefore:

\[ `\boxed{O(V^2)}`{=tex} \]

### DFS Auxiliary Space

\[ `\boxed{O(V)}`{=tex} \]

This includes the visited array and the recursion stack or explicit
stack. The graph's own storage is additional.

**Exam point:** DFS uses a stack and explores deeply before
backtracking.

------------------------------------------------------------------------

# 4. BFS vs DFS -- Important Comparison

  Feature                                BFS                                DFS
  -------------------------------------- ---------------------------------- ------------------------
  Full form                              Breadth First Search               Depth First Search
  Traversal                              Level by level                     Depth-wise
  Data structure                         Queue                              Stack
  Principle                              FIFO                               LIFO
  Approach                               Explores nearest neighbors first   Explores deeply first
  Backtracking                           Not its main approach              Yes
  Shortest path in an unweighted graph   Yes                                Not guaranteed
  Implementation                         Usually iterative                  Recursive or iterative
  Time using adjacency list              (O(V+E))                           (O(V+E))
  Time using adjacency matrix            (O(V\^2))                          (O(V\^2))
  Auxiliary space                        (O(V))                             (O(V))

### Easy Way to Remember

-   **BFS → Queue → FIFO → Level by level.**
-   **DFS → Stack → LIFO → Depth and backtracking.**

------------------------------------------------------------------------

# 5. Traversal of a Disconnected Graph

Consider a graph with two disconnected components:

``` text
Component 1:        Component 2:

A ---- B ---- C     D ---- E
```

Suppose BFS starts from A.

It visits:

``` text
A → B → C
```

D and E cannot be reached from A. Therefore, a normal BFS starting at A
does not visit the entire graph.

The same applies to DFS.

## How to Traverse the Entire Disconnected Graph

Use an outer loop:

``` text
For every vertex u in the graph:

    If u is unvisited:
        Start BFS or DFS from u.
```

This ensures that every connected component is visited.

**Exam point:** BFS or DFS starting from one vertex visits only the
vertices reachable from that starting vertex.

------------------------------------------------------------------------

# 6. Applications of BFS and DFS -- Comparison

  -----------------------------------------------------------------------
  Application             BFS                     DFS
  ----------------------- ----------------------- -----------------------
  Shortest path in        Yes                     No guarantee
  unweighted graphs                               

  Level-order tree        Yes                     No
  traversal                                       

  Cycle detection         Yes, with suitable      Yes
                          methods                 

  Connected components    Yes                     Yes

  Topological sorting     Possible with other     Commonly used
                          methods                 

  Maze solving            Yes                     Yes

  Strongly connected      Used in some algorithms Used in Kosaraju's
  components                                      algorithm

  Reachability            Yes                     Yes
  -----------------------------------------------------------------------

## 6.1 BFS Tree

The edges used when BFS first discovers vertices form a **BFS traversal
tree**. If the graph is disconnected, repeated BFS runs form a traversal
forest.

## 6.2 DFS Tree

The edges used when DFS first discovers vertices form a **DFS traversal
tree**. If the graph is disconnected, repeated DFS runs form a traversal
forest.

## 6.3 Spanning Tree

A spanning tree of a connected undirected graph is a subgraph that:

-   Contains all the original vertices.
-   Is connected.
-   Has no cycles.
-   Contains exactly (V-1) edges.

BFS and DFS can both produce spanning trees.

## 6.4 Shortest Path: BFS vs DFS

BFS finds the shortest path in terms of number of edges in an unweighted
graph.

Example:

Two routes from A to E:

-   Route 1: A → B → D → E (3 edges).
-   Route 2: A → C → E (2 edges).

BFS finds Route 2 as a shortest route.

DFS might find Route 1 first, depending on the neighbor order.

**Remember:** DFS finds a path if one exists, but it does not
necessarily find the shortest path.

------------------------------------------------------------------------

# 7. Time and Space Complexity -- Revision

## 7.1 Time Complexity

  Algorithm     Adjacency list   Adjacency matrix
  ----------- ---------------- ------------------
  BFS                 (O(V+E))          (O(V\^2))
  DFS                 (O(V+E))          (O(V\^2))

Where:

-   \(V\) = number of vertices.
-   \(E\) = number of edges.

### Adjacency List: (O(V+E))

For BFS and DFS:

-   Every vertex is visited once.
-   Every edge is examined a bounded number of times.

Therefore:

\[ O(V+E) \]

### Adjacency Matrix: (O(V\^2))

For each vertex, the algorithm checks a row of (V) entries to find
neighbors. There are (V) vertices:

\[ V `\times `{=tex}V = V\^2 \]

Therefore:

\[ O(V\^2) \]

## 7.2 Auxiliary Space Complexity

For both BFS and DFS:

\[ `\boxed{O(V)}`{=tex} \]

This includes the visited array and queue or stack. The graph's own
representation is additional storage.

### Time vs Space Complexity

-   **Time complexity:** How much work an algorithm performs.
-   **Space complexity:** How much memory an algorithm requires.

------------------------------------------------------------------------

# 8. Common VITMEE Exam Points

1.  BFS uses a queue, not a stack.
2.  DFS uses a stack, not a queue.
3.  Recursive DFS uses the system call stack.
4.  BFS explores vertices level by level.
5.  DFS explores deeply before backtracking.
6.  BFS guarantees shortest paths in unweighted graphs, not arbitrary
    weighted graphs.
7.  DFS does not guarantee the shortest path.
8.  Both BFS and DFS can be implemented using adjacency matrices or
    adjacency lists.
9.  Both have (O(V+E)) time complexity with adjacency lists.
10. Both have (O(V\^2)) time complexity with adjacency matrices.
11. Both can find connected components.
12. Both can produce spanning trees for connected undirected graphs.
13. Traversal order depends on the order in which neighbors are
    considered.
14. A traversal starting from one vertex might not cover a disconnected
    graph.
15. DFS can be used for topological sorting in a DAG.

------------------------------------------------------------------------

# 9. VITMEE-Style Practice Questions

These are practice questions based on the chapter concepts, not claimed
to be actual previous-year VITMEE questions.

### Q1. Which data structure is primarily used in BFS?

-   A. Stack
-   B. Queue
-   C. Tree
-   D. Array only

### Q2. Which data structure is primarily used in DFS?

-   A. Queue
-   B. Linked list only
-   C. Stack
-   D. Priority queue

### Q3. Which algorithm explores vertices level by level?

-   A. DFS
-   B. BFS
-   C. Binary search
-   D. Quick sort

### Q4. Which algorithm explores deeply before backtracking?

-   A. BFS
-   B. DFS
-   C. Linear search
-   D. Heap sort

### Q5. Which algorithm finds the shortest path in an unweighted graph?

-   A. DFS
-   B. BFS
-   C. Both always
-   D. Neither

### Q6. What is the time complexity of BFS using an adjacency list?

-   A. (O(V\^2))
-   B. (O(V+E))
-   C. (O(`\log `{=tex}V))
-   D. (O(E\^2))

### Q7. What is the time complexity of DFS using an adjacency matrix?

-   A. (O(V+E))
-   B. (O(`\log `{=tex}V))
-   C. (O(V\^2))
-   D. (O(V))

### Q8. Which traversal technique is commonly used for topological sorting?

-   A. BFS only
-   B. DFS
-   C. Binary search
-   D. Linear search

### Q9. In recursive DFS, which data structure manages function calls?

-   A. Queue
-   B. Call stack
-   C. Priority queue
-   D. Hash table

### Q10. If BFS starts from one vertex in a disconnected graph, what happens?

-   A. All vertices are always visited
-   B. Only reachable vertices are visited
-   C. Only leaf vertices are visited
-   D. The graph becomes connected

### Q11. Which of the following can be used to find connected components?

-   A. Only BFS
-   B. Only DFS
-   C. Both BFS and DFS
-   D. Neither

### Q12. What is the auxiliary space complexity of BFS in the worst case?

-   A. (O(1))
-   B. (O(`\log `{=tex}V))
-   C. (O(V))
-   D. (O(V\^2))

## Answer Key with Explanations

  -----------------------------------------------------------------------
  Question                Answer                  Explanation
  ----------------------- ----------------------- -----------------------
  1                       B                       BFS uses a queue,
                                                  following FIFO order.

  2                       C                       DFS uses a stack,
                                                  explicitly or through
                                                  recursion.

  3                       B                       BFS visits nearest
                                                  neighbors before the
                                                  next level.

  4                       B                       DFS follows a path
                                                  deeply and then
                                                  backtracks.

  5                       B                       BFS discovers vertices
                                                  in increasing order of
                                                  distance in edges from
                                                  the start.

  6                       B                       Each vertex and
                                                  adjacency-list edge is
                                                  examined a bounded
                                                  number of times.

  7                       C                       DFS checks up to (V)
                                                  matrix entries for each
                                                  of (V) vertices.

  8                       B                       A common topological
                                                  sorting algorithm uses
                                                  DFS finishing order on
                                                  a DAG.

  9                       B                       Recursive calls are
                                                  managed by the
                                                  program's call stack.

  10                      B                       A traversal from one
                                                  start vertex visits
                                                  only reachable
                                                  vertices.

  11                      C                       Repeated BFS or DFS
                                                  from unvisited vertices
                                                  identifies connected
                                                  components.

  12                      C                       The visited array and
                                                  queue can each require
                                                  (O(V)) space.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 10. Final Revision Sheet

## Essential Definitions

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Graph traversal                     Systematic visiting of graph
                                      vertices

  BFS                                 Breadth First Search

  DFS                                 Depth First Search

  FIFO                                First In, First Out

  LIFO                                Last In, First Out

  Backtracking                        Returning to a previous vertex to
                                      explore another path

  BFS tree                            Tree formed by BFS discovery edges

  DFS tree                            Tree formed by DFS discovery edges

  Spanning tree                       Connected, acyclic subgraph
                                      containing all vertices
  -----------------------------------------------------------------------

## Essential Formulas

  Item                           Complexity
  ---------------------------- ------------
  BFS using adjacency list         (O(V+E))
  DFS using adjacency list         (O(V+E))
  BFS using adjacency matrix      (O(V\^2))
  DFS using adjacency matrix      (O(V\^2))
  BFS auxiliary space                (O(V))
  DFS auxiliary space                (O(V))

## Essential Memory Tricks

-   **BFS → Queue → FIFO → Level by level.**
-   **DFS → Stack → LIFO → Depth first → Backtracking.**
-   **Unweighted shortest path → BFS.**
-   **Topological sorting → DFS is a common method.**
-   **Disconnected graph → Start a new traversal from each unvisited
    vertex.**

------------------------------------------------------------------------

# 11. Chapter Completion Checklist

-   [ ] Graph traversal fundamentals.
-   [ ] Breadth First Search (BFS).
-   [ ] Queue implementation of BFS.
-   [ ] BFS algorithm and pseudocode.
-   [ ] BFS step-by-step traversal.
-   [ ] BFS applications.
-   [ ] Depth First Search (DFS).
-   [ ] Stack and recursive implementation of DFS.
-   [ ] DFS algorithm and pseudocode.
-   [ ] DFS step-by-step traversal and backtracking.
-   [ ] DFS applications.
-   [ ] BFS vs DFS comparison.
-   [ ] Disconnected graph traversal.
-   [ ] Time and space complexity.
-   [ ] VITMEE-style practice questions.

**Study advice:** Pay particular attention to traversal-order questions.
In examinations, you may be given a graph and asked to determine its BFS
or DFS sequence. Practise tracing the queue and stack manually rather
than simply memorizing definitions.

------------------------------------------------------------------------

## Next Topic

Continue with the next topic in the Data Structures syllabus after Graph
Traversal.
