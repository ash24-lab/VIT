# VITMEE Computer Science -- Chapter 10: Graphs

## 1. Introduction to Graphs

A **graph** is a non-linear data structure consisting of a collection of
vertices (nodes) and edges (connections between vertices).

A graph is mathematically represented as:

\[ G=(V,E) \]

Where: - **G** = Graph - **V** = Set of vertices - **E** = Set of edges

Example:

\[ V={A,B,C,D} \]

\[ E={(A,B),(A,C),(B,D),(C,D)} \]

This graph has 4 vertices and 4 edges.

A graph is called a **non-linear data structure** because its elements
are not arranged sequentially like an array.

------------------------------------------------------------------------

## 2. Graph Terminology

### 2.1 Vertex (Node)

A vertex is an individual point or element in a graph.

### 2.2 Edge

An edge is a connection between two vertices. An edge connecting A and B
can be represented as `(A,B)`.

### 2.3 Adjacent Vertices

Two vertices are adjacent if there is a direct edge connecting them.

### 2.4 Incident Edge

An edge is incident on a vertex if that edge is connected to the vertex.

### 2.5 Degree of a Vertex

In an undirected graph, the **degree** of a vertex is the number of
edges connected to that vertex.

**Handshaking Lemma:**

\[ `\sum `{=tex}Degree(v)=2E \]

Where `E` is the total number of edges.

Every undirected edge contributes 2 to the sum of degrees because it
connects two endpoints.

Example: If a graph has 5 edges, the sum of the degrees of all vertices
is:

\[ 2`\times5`{=tex}=10 \]

### 2.6 In-Degree and Out-Degree

These terms are used in directed graphs.

-   **In-degree:** Number of edges entering a vertex.
-   **Out-degree:** Number of edges leaving a vertex.

For a directed graph:

\[ `\sum `{=tex}InDegree(v)=E \]

\[ `\sum `{=tex}OutDegree(v)=E \]

### 2.7 Path

A path is a sequence of vertices connected by edges.

Example: `A → B → C → D`.

### 2.8 Path Length

The number of edges in a path is called its length.

The path `A → B → C → D` has length 3.

### 2.9 Cycle

A cycle is a path that starts and ends at the same vertex.

Example: `A → B → C → A`.

### 2.10 Connected Graph

An undirected graph is connected if there is a path between every pair
of vertices.

### 2.11 Disconnected Graph

A graph is disconnected if at least one pair of vertices has no path
connecting them.

### 2.12 Isolated Vertex

A vertex with degree zero is called an isolated vertex. It has no
connecting edges.

### 2.13 Pendant Vertex

A vertex with degree one is called a pendant vertex or leaf vertex.

### 2.14 Loop (Self-loop)

An edge that connects a vertex to itself is called a self-loop. It can
be represented as `(A,A)`.

### 2.15 Parallel Edges

Two or more edges connecting the same pair of vertices are called
parallel edges. Graphs that allow parallel edges are called multigraphs.

### 2.16 Subgraph

A subgraph is a graph formed using a subset of the vertices and edges of
another graph.

### 2.17 Complete Graph

A complete graph is a simple undirected graph in which every vertex is
connected to every other vertex.

It is represented by (K_n).

Number of edges in a complete undirected graph:

\[ E=`\frac{n(n-1)}{2}`{=tex} \]

Example: For (K_4):

\[ E=`\frac{4(4-1)}{2}`{=tex}=6 \]

### 2.18 Simple Graph

A simple graph has: - No self-loops. - No parallel edges.

### 2.19 Regular Graph

A graph in which every vertex has the same degree is called a regular
graph.

Example: If every vertex has degree 2, it is a 2-regular graph.

### 2.20 Weighted Graph

A weighted graph is a graph in which edges have values called weights.
Weights may represent distance, cost, time, or network capacity.

### 2.21 Unweighted Graph

An unweighted graph does not assign numerical weights to its edges. Only
the connections between vertices matter.

------------------------------------------------------------------------

## 3. Types of Graphs

### 3.1 Undirected Graph

An undirected graph has edges without directions. If A is connected to
B, then B is also connected to A.

Representation: `A — B`.

Example: A two-way road network.

### 3.2 Directed Graph (Digraph)

A directed graph has edges with directions.

An edge from A to B is represented as:

\[ A`\rightarrow `{=tex}B \]

This does not necessarily mean B can reach A directly.

Example: A one-way relationship such as one account following another on
a social network.

### 3.3 Weighted Graph

Each edge has a numerical weight, such as distance between cities.

### 3.4 Unweighted Graph

Edges have no associated weights.

### 3.5 Complete Graph

Every vertex is connected to every other vertex.

### 3.6 Connected Graph

There is a path between every pair of vertices.

### 3.7 Disconnected Graph

At least one pair of vertices has no path connecting them.

### 3.8 Cyclic Graph

A graph containing at least one cycle.

### 3.9 Acyclic Graph

A graph containing no cycles.

### 3.10 Directed Acyclic Graph (DAG)

A directed graph with no directed cycles is called a **DAG**.

Applications include: - Task scheduling. - Course prerequisite
relationships. - Dependency management.

### 3.11 Bipartite Graph

A graph whose vertices can be divided into two disjoint sets such that
every edge connects a vertex from one set to a vertex from the other
set.

There are no edges connecting vertices within the same set.

**Important fact:** A graph is bipartite if and only if it contains no
odd-length cycle.

### 3.12 Tree

A tree is a connected, undirected graph without cycles.

Important properties: - A tree with `V` vertices has exactly `V − 1`
edges. - There is exactly one simple path between every pair of
vertices. - A tree has no cycles.

Trees are studied in detail in the Trees chapter.

------------------------------------------------------------------------

## 4. Graph Representation in Memory

A computer needs a way to store graphs in memory. Two major graph
representation techniques are:

1.  Adjacency Matrix
2.  Adjacency List

Consider an undirected graph with:

\[ V={A,B,C,D,E} \]

\[ E={AB,AC,BD,CD,DE} \]

It has 5 vertices and 5 edges.

### 4.1 Adjacency Matrix

An **adjacency matrix** is a two-dimensional array used to represent
connections between vertices in a graph.

It uses a matrix containing 0s and 1s:

-   `1` means an edge exists between two vertices.
-   `0` means no edge exists between two vertices.

For 5 vertices, create a 5 × 5 matrix.

            A   B   C   D   E
  ------- --- --- --- --- ---
  **A**     0   1   1   0   0
  **B**     1   0   0   1   0
  **C**     1   0   0   1   0
  **D**     0   1   1   0   1
  **E**     0   0   0   1   0

Examples: - A is connected to B → matrix\[A\]\[B\] = 1. - A is connected
to C → matrix\[A\]\[C\] = 1. - A is not connected to D →
matrix\[A\]\[D\] = 0.

#### Important properties of an adjacency matrix

1.  The matrix is square.
2.  Number of rows = number of columns = number of vertices.
3.  For an undirected graph, the matrix is symmetric.
4.  For a simple graph, diagonal elements are zero.
5.  An edge is represented by 1; no edge is represented by 0.

**Symmetric matrix:** Values above and below the main diagonal are
identical.

For an undirected graph:

\[ M\[i\]\[j\]=M\[j\]\[i\] \]

#### Adjacency matrix for directed graphs

For directed graphs, the matrix may not be symmetric.

If there is an edge A → B but no edge B → A:

-   Matrix\[A\]\[B\] = 1
-   Matrix\[B\]\[A\] = 0

An adjacency matrix of a directed graph is therefore not necessarily
symmetric.

#### Adjacency matrix for weighted graphs

For weighted graphs, store edge weights instead of only 0 and 1.

Example:

-   A to B has weight 5.
-   A to C has weight 10.
-   B to C has weight 15.

For this weighted undirected graph:

\[
```{=tex}
\begin{bmatrix}
0&5&10\\
5&0&15\\
10&15&0
\end{bmatrix}
```
\]

For a weighted undirected graph, the matrix is symmetric. For a weighted
directed graph, it need not be symmetric.

**Note:** Some implementations use 0 or another special value to
represent the absence of an edge. The representation must distinguish an
absent edge from a legitimate zero-weight edge.

### 4.2 Adjacency List

An **adjacency list** represents a graph by maintaining a list of
neighboring vertices for each vertex.

For the same graph:

-   A → B, C
-   B → A, D
-   C → A, D
-   D → B, C, E
-   E → D

  Vertex   Adjacent vertices
  -------- -------------------
  A        B, C
  B        A, D
  C        A, D
  D        B, C, E
  E        D

#### Important properties of adjacency lists

1.  Stores only existing edges.
2.  Uses less memory for sparse graphs.
3.  Each vertex has a list of its neighboring vertices.
4.  In an undirected graph, every edge appears in the adjacency lists of
    both endpoints.
5.  In a directed graph, each vertex's list typically contains its
    outgoing neighbors.

------------------------------------------------------------------------

## 5. Adjacency Matrix vs Adjacency List

  -----------------------------------------------------------------------
  Adjacency Matrix                    Adjacency List
  ----------------------------------- -----------------------------------
  Uses a 2D array                     Uses lists/collections

  Requires (O(V\^2)) space            Requires (O(V+E)) space

  Checks whether an edge exists in    Checks an edge in (O(degree(v)))
  (O(1))                              

  Suitable for dense graphs           Suitable for sparse graphs

  Iterating through neighbors takes   Iterating through neighbors takes
  (O(V))                              (O(degree(v)))

  Simple to implement                 More flexible for sparse graphs
  -----------------------------------------------------------------------

Where: - `V` = Number of vertices. - `E` = Number of edges. -
`degree(v)` = Number of neighbors of vertex v in an undirected graph.

### Sparse Graph

A sparse graph has relatively few edges compared with the maximum
possible number of edges.

Example: A graph with 1,000 vertices and only 1,200 edges.

Adjacency lists are generally more memory-efficient for sparse graphs.

### Dense Graph

A dense graph has many edges, relatively close to the maximum possible
number.

A complete graph is an example. Adjacency matrices are often suitable
for dense graphs.

------------------------------------------------------------------------

## 6. Graph Memory Requirements

### 6.1 Adjacency Matrix

For a graph containing `V` vertices:

\[ Space=O(V\^2) \]

Why? The matrix contains V rows and V columns.

Example: A graph with 100 vertices has:

\[ 100`\times100`{=tex}=10,000 \]

matrix entries.

Even if there are very few edges, the entire matrix is allocated.

### 6.2 Adjacency List

For a graph containing `V` vertices and `E` edges:

\[ Space=O(V+E) \]

Why? - V entries are needed for the vertex/list structure. - E edges are
stored in the adjacency lists. - For an undirected graph, each edge
normally appears twice in the neighbor lists, once for each endpoint.

### Memory comparison example

Suppose: - Vertices = 1,000 - Edges = 1,500 - Graph is undirected.

Adjacency matrix:

\[ 1000`\times1000`{=tex}=1,000,000 \]

Adjacency list: - 1,000 vertex/list entries. - 3,000 neighbor entries
(2E).

The adjacency list stores far fewer entries in this example.

------------------------------------------------------------------------

## 7. Important Graph Formulas

  Graph type                                                Number of edges
  -------------------------------------------- ----------------------------
  Complete undirected graph                      (`\frac{V(V-1)}{2}`{=tex})
  Complete directed graph without self-loops                       (V(V-1))
  Tree                                                                (V-1)
  Simple path with V vertices                                         (V-1)
  Simple cycle with V vertices                                        \(V\)
  Empty graph                                                             0

For a simple undirected graph, the maximum number of edges is:

\[ E\_{`\max`{=tex}}=`\frac{V(V-1)}{2}`{=tex} \]

For a simple directed graph without self-loops:

\[ E\_{`\max`{=tex}}=V(V-1) \]

These formulas assume there are no parallel edges or self-loops.

------------------------------------------------------------------------

## 8. Additional Graph Terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Order of graph                      Number of vertices

  Size of graph                       Number of edges

  Walk                                Sequence of vertices connected by
                                      edges; repetitions allowed

  Trail                               Walk with no repeated edges

  Path                                Walk with no repeated vertices

  Cycle                               Closed path

  Length                              Number of edges traversed

  Distance                            Length of a shortest path between
                                      two vertices

  Eccentricity                        Maximum distance from a vertex to
                                      any other reachable vertex

  Diameter                            Maximum eccentricity among vertices
                                      in a connected graph

  Radius                              Minimum eccentricity among vertices
                                      in a connected graph

  Component                           A maximal connected subgraph of an
                                      undirected graph
  -----------------------------------------------------------------------

### Important distinctions

-   A **walk** can repeat vertices and edges.
-   A **trail** cannot repeat edges.
-   A **simple path** cannot repeat vertices.
-   A **cycle** starts and ends at the same vertex.

------------------------------------------------------------------------

## 9. Important Exam Comparisons

### 9.1 Directed vs Undirected Graph

  Directed Graph                    Undirected Graph
  --------------------------------- -----------------------------
  Edges have arrows                 Edges have no arrows
  A → B differs from B → A          A --- B is bidirectional
  Uses in-degree and out-degree     Uses degree
  Matrix need not be symmetric      Matrix is symmetric
  Example: Following relationship   Example: Two-way friendship

### 9.2 Graph vs Tree

  -----------------------------------------------------------------------
  Graph                               Tree
  ----------------------------------- -----------------------------------
  May contain cycles                  Cannot contain cycles

  May be disconnected                 Always connected (standard tree)

  Can have different numbers of edges Has exactly V − 1 edges

  May have multiple paths between     Exactly one simple path between any
  vertices                            two vertices

  May have no root                    Usually has a root in rooted-tree
                                      representation
  -----------------------------------------------------------------------

### 9.3 Sparse vs Dense Graph

  -----------------------------------------------------------------------
  Sparse Graph                        Dense Graph
  ----------------------------------- -----------------------------------
  Relatively few edges                Relatively many edges

  Adjacency list is generally         Adjacency matrix is often suitable
  efficient                           

  List representation uses O(V+E)     Matrix representation uses O(V²)
  space                               space
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 10. VITMEE Quick Revision Sheet

### Essential formulas

1.  Graph representation:

\[ G=(V,E) \]

2.  Undirected graph (Handshaking Lemma):

\[ `\sum `{=tex}Degree(v)=2E \]

3.  Directed graph:

\[ `\sum `{=tex}InDegree(v)=E \]

\[ `\sum `{=tex}OutDegree(v)=E \]

4.  Complete undirected graph:

\[ E=`\frac{V(V-1)}{2}`{=tex} \]

5.  Complete directed graph without loops:

\[ E=V(V-1) \]

6.  Tree:

\[ E=V-1 \]

7.  Adjacency matrix space:

\[ O(V\^2) \]

8.  Adjacency list space:

\[ O(V+E) \]

### Essential facts to memorize

-   A graph is a non-linear data structure.
-   A vertex represents a node.
-   An edge represents a connection.
-   A DAG is a Directed Acyclic Graph.
-   A simple graph has no loops or parallel edges.
-   A complete graph connects every pair of distinct vertices.
-   A bipartite graph has no odd-length cycles.
-   An isolated vertex has degree zero.
-   A pendant vertex has degree one.
-   An undirected adjacency matrix is symmetric.
-   A directed adjacency matrix need not be symmetric.
-   Adjacency lists are usually preferable for sparse graphs.
-   A tree is connected and acyclic.
-   A tree with V vertices has V − 1 edges.

------------------------------------------------------------------------

## 11. Practice MCQs -- Chapter 10

These are VITMEE-style practice questions based on the topics covered in
this chapter.

### Q1. A graph is represented by G = (V, E). What does E represent?

A. Set of vertices\
B. Set of edges\
C. Set of paths\
D. Set of cycles

**Answer: B -- Set of edges**

### Q2. An undirected graph has 8 edges. What is the sum of the degrees of all vertices?

A. 8\
B. 12\
C. 16\
D. 24

**Answer: C -- 16**

Explanation:

\[ 2E=2`\times8`{=tex}=16 \]

### Q3. What is the maximum number of edges in a simple undirected graph with 6 vertices?

A. 12\
B. 15\
C. 30\
D. 36

**Answer: B -- 15**

Explanation:

\[ E=`\frac{6(6-1)}{2}`{=tex}=15 \]

### Q4. In a directed graph, the number of incoming edges to a vertex is called:

A. Out-degree\
B. In-degree\
C. Total degree\
D. Path length

**Answer: B -- In-degree**

### Q5. Which representation requires O(V²) memory?

A. Adjacency list\
B. Linked list\
C. Adjacency matrix\
D. Binary tree

**Answer: C -- Adjacency matrix**

### Q6. Which representation is generally more memory-efficient for a sparse graph?

A. Adjacency matrix\
B. Adjacency list\
C. Two-dimensional matrix\
D. Complete matrix

**Answer: B -- Adjacency list**

### Q7. Which statement about an undirected graph's adjacency matrix is correct?

A. Always asymmetric\
B. Always symmetric\
C. Always contains only 1s\
D. Must be rectangular

**Answer: B -- Always symmetric**

### Q8. A graph with no cycles is called:

A. Cyclic graph\
B. Complete graph\
C. Acyclic graph\
D. Regular graph

**Answer: C -- Acyclic graph**

### Q9. A directed graph without any directed cycle is called:

A. DAG\
B. Bipartite graph\
C. Multigraph\
D. Complete graph

**Answer: A -- DAG**

### Q10. A tree contains 12 vertices. How many edges does it have?

A. 10\
B. 11\
C. 12\
D. 13

**Answer: B -- 11**

Explanation:

\[ E=V-1=12-1=11 \]

### Q11. Which of the following is true for a bipartite graph?

A. It must be complete\
B. It contains no odd-length cycle\
C. Every vertex has degree 2\
D. It must be directed

**Answer: B -- It contains no odd-length cycle**

### Q12. What is the number of elements in an adjacency matrix for a graph with 20 vertices?

A. 20\
B. 40\
C. 200\
D. 400

**Answer: D -- 400**

Explanation:

\[ 20`\times20`{=tex}=400 \]

------------------------------------------------------------------------

## 12. Chapter 10 -- Final Checklist

Before moving to Graph Traversal, make sure you can:

-   [ ] Define a graph and explain G = (V, E).
-   [ ] Explain vertices, edges, adjacency and incidence.
-   [ ] Calculate degree, in-degree and out-degree.
-   [ ] Apply the Handshaking Lemma.
-   [ ] Identify paths, cycles and connected graphs.
-   [ ] Distinguish isolated and pendant vertices.
-   [ ] Explain simple, complete and regular graphs.
-   [ ] Distinguish directed and undirected graphs.
-   [ ] Explain weighted and unweighted graphs.
-   [ ] Identify cyclic graphs, acyclic graphs and DAGs.
-   [ ] Explain bipartite graphs.
-   [ ] Construct an adjacency matrix.
-   [ ] Construct an adjacency list.
-   [ ] Compare adjacency matrix and adjacency list.
-   [ ] Calculate graph memory requirements.
-   [ ] Solve graph formula-based numerical questions.

------------------------------------------------------------------------

## Next Chapter: Chapter 11 -- Graph Traversal

The next chapter covers:

1.  Breadth First Search (BFS).
2.  Depth First Search (DFS).
3.  Queue and stack applications in graph traversal.
4.  BFS and DFS algorithms.
5.  Traversal examples and exam-level problems.
6.  Time and space complexity.

**Study advice:** Give special attention to adjacency matrix versus
adjacency list, graph formulas, degree calculations, and graph
terminology. These are important areas for objective examinations.
