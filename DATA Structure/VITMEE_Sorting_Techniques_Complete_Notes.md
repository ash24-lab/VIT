# VITMEE Computer Science -- Sorting Techniques

## Complete Notes and Revision Guide

These notes cover the nine sorting algorithms discussed: Bubble,
Selection, Insertion, Merge, Quick, Heap, Counting, Radix and Bucket
Sort.

------------------------------------------------------------------------

## 1. Basic Concepts

### What is sorting?

Sorting is the process of arranging data in a particular order, usually
ascending or descending.

### Comparison-based sorting

These algorithms determine order by comparing elements.

-   Bubble Sort
-   Selection Sort
-   Insertion Sort
-   Merge Sort
-   Quick Sort
-   Heap Sort

### Non-comparison-based sorting

These algorithms use properties such as key values, frequencies, digits
or value ranges rather than comparing pairs of elements.

-   Counting Sort
-   Radix Sort
-   Bucket Sort

### Stability

A **stable** sorting algorithm preserves the original relative order of
elements that have equal sorting keys.

Example: if two records have key 5 and appear as `(5,A), (5,B)` before
sorting, a stable sort keeps A before B.

### In-place sorting

An in-place algorithm uses very little extra working memory, commonly
O(1), excluding recursion stack where applicable.

### Adaptive sorting

An adaptive algorithm can perform faster when the input is already
sorted or nearly sorted.

------------------------------------------------------------------------

# 2. Bubble Sort

## Definition

Bubble Sort repeatedly compares adjacent elements and swaps them when
they are in the wrong order. After each complete pass in ascending
order, the largest element in the unsorted portion reaches its correct
position at the end.

## Working example

Sort: `5, 1, 4, 2, 8`

-   Pass 1: compare adjacent pairs. Result: `1, 4, 2, 5, 8`
-   Pass 2: Result: `1, 2, 4, 5, 8`
-   Pass 3: no swaps are needed; the optimized algorithm stops.

## Pseudocode

``` text
BUBBLE_SORT(A, n)
    for i = 0 to n-2
        swapped = false
        for j = 0 to n-2-i
            if A[j] > A[j+1]
                swap A[j], A[j+1]
                swapped = true
        if swapped == false
            break
```

The `swapped` flag gives the optimized implementation its O(n) best
case.

## Complexity and properties

  Property          Result
  ----------------- ------------------------------------------
  Best time         O(n), with swap-flag optimization
  Average time      O(n²)
  Worst time        O(n²)
  Auxiliary space   O(1)
  Stable            Yes, when equal elements are not swapped
  In-place          Yes
  Adaptive          Yes, with early-exit optimization

## Important facts

-   Compares adjacent elements.
-   The largest unsorted element moves to the end after each pass.
-   Maximum passes: n−1.
-   Standard worst-case comparisons: n(n−1)/2.

------------------------------------------------------------------------

# 3. Selection Sort

## Definition

Selection Sort repeatedly selects the smallest element from the unsorted
portion and swaps it with the first element of that portion.

The array is treated as two portions: - Sorted portion at the
beginning. - Unsorted portion after it.

## Working example

Sort: `64, 25, 12, 22, 11`

-   Pass 1: minimum is 11; swap with 64 → `11, 25, 12, 22, 64`
-   Pass 2: minimum of remaining elements is 12 → `11, 12, 25, 22, 64`
-   Pass 3: minimum is 22 → `11, 12, 22, 25, 64`
-   Pass 4: minimum is 25; no effective exchange is needed.

## Pseudocode

``` text
SELECTION_SORT(A, n)
    for i = 0 to n-2
        min = i
        for j = i+1 to n-1
            if A[j] < A[min]
                min = j
        swap A[i], A[min]
```

## Complexity and properties

  Property          Result
  ----------------- ---------------
  Best time         O(n²)
  Average time      O(n²)
  Worst time        O(n²)
  Auxiliary space   O(1)
  Stable            No, generally
  In-place          Yes
  Adaptive          No
  Maximum swaps     At most n−1

Number of comparisons: \[ (n-1)+(n-2)+`\cdots`{=tex}+1 =
`\frac{n(n-1)}{2}`{=tex} \]

For 5 elements: 5×4/2 = 10 comparisons.

## Why is ordinary Selection Sort unstable?

Suppose equal-key records are `(4,A), (4,B), (3,C)`. Selecting 3 and
swapping it with the first element can produce `(3,C), (4,B), (4,A)`.
The relative order of A and B changes.

## Important facts

-   Selects the minimum element from the unsorted portion.
-   Makes at most one exchange per pass.
-   Performs O(n²) comparisons even when the input is already sorted.
-   It is in-place but generally unstable and not adaptive.

------------------------------------------------------------------------

# 4. Insertion Sort

## Definition

Insertion Sort builds a sorted portion one element at a time. It takes
the next element (the **key**) and inserts it into its correct position
in the already-sorted portion by shifting larger elements to the right.

It is similar to arranging playing cards in your hand.

## Working example

Sort: `5, 3, 8, 4, 2`

-   Initially, `5` is considered sorted.
-   Insert 3 → `3, 5, 8, 4, 2`
-   Insert 8 → `3, 5, 8, 4, 2`
-   Insert 4 → `3, 4, 5, 8, 2`
-   Insert 2 → `2, 3, 4, 5, 8`

## Pseudocode

``` text
INSERTION_SORT(A, n)
    for i = 1 to n-1
        key = A[i]
        j = i-1
        while j >= 0 AND A[j] > key
            A[j+1] = A[j]
            j = j-1
        A[j+1] = key
```

-   `key`: element being inserted.
-   `j`: scans left through the sorted portion.
-   Larger elements shift one position right.
-   The key is placed at `A[j+1]`.

The algorithm starts at index 1 because the first element alone is
already sorted.

## Complexity and properties

  Property          Result
  ----------------- ---------------------------------
  Best time         O(n)
  Average time      O(n²)
  Worst time        O(n²)
  Auxiliary space   O(1)
  Stable            Yes, with strict `>` comparison
  In-place          Yes
  Adaptive          Yes

Worst-case shifts are n(n−1)/2. A reverse-sorted array causes many
shifts.

## Why is it stable?

The standard condition is `A[j] > key`, not `A[j] >= key`. Equal
elements are not shifted past one another.

## Binary Insertion Sort

Binary Insertion Sort uses binary search to find the insertion position,
reducing the number of position-search comparisons to O(n log n)
overall. However, elements still have to be shifted. Its overall
worst-case time remains O(n²).

------------------------------------------------------------------------

# 5. Merge Sort

## Definition

Merge Sort is a **Divide and Conquer** algorithm. It repeatedly divides
an array into halves until subarrays contain one element, then merges
the subarrays in sorted order.

## Working example

Sort: `38, 27, 43, 3`

1.  Divide into `[38, 27]` and `[43, 3]`.
2.  Divide further into `[38]`, `[27]`, `[43]`, `[3]`.
3.  Merge sorted pairs: `[27, 38]` and `[3, 43]`.
4.  Final merge: `[3, 27, 38, 43]`.

## Pseudocode

``` text
MERGE_SORT(A, left, right)
    if left < right
        mid = floor((left + right) / 2)
        MERGE_SORT(A, left, mid)
        MERGE_SORT(A, mid+1, right)
        MERGE(A, left, mid, right)
```

The `MERGE` operation combines two already-sorted portions into one
sorted portion.

## Complexity and properties

  Property          Result
  ----------------- ------------------------------------------
  Best time         O(n log n)
  Average time      O(n log n)
  Worst time        O(n log n)
  Auxiliary space   O(n), standard array implementation
  Stable            Yes, with stable merging
  In-place          No, in the standard array implementation
  Technique         Divide and Conquer

## Important facts

-   Divides the array into halves.
-   Merging takes O(n) work per level.
-   There are O(log n) levels.
-   Therefore total time is O(n log n).
-   It guarantees O(n log n) worst-case time.

------------------------------------------------------------------------

# 6. Quick Sort

## Definition

Quick Sort is a comparison-based Divide and Conquer algorithm. It
chooses a **pivot**, partitions the array so smaller elements go to one
side and larger elements to the other, then recursively sorts the two
partitions.

## Working example

Sort: `6, 3, 8, 5, 2, 7, 4`

Choose 4 as the pivot (for illustration): - Smaller elements: 3, 2 -
Pivot: 4 - Larger elements: 6, 8, 5, 7

One possible partition arrangement is `3, 2, 4, 6, 8, 5, 7`. Recursively
sorting the left and right portions gives:

`2, 3, 4, 5, 6, 7, 8`

The exact intermediate arrangement depends on the partition scheme.

## Pseudocode

``` text
QUICKSORT(A, low, high)
    if low < high
        p = PARTITION(A, low, high)
        QUICKSORT(A, low, p-1)
        QUICKSORT(A, p+1, high)
```

The partition function rearranges elements around the pivot and returns
the pivot's final index.

## Pivot choices

A pivot may be: - First element - Last element - Middle element -
Randomly selected element

One common method is Lomuto partitioning, which often chooses the last
element as pivot.

## Complexity and properties

  Property                  Result
  ------------------------- -------------------------------------------
  Best time                 O(n log n)
  Average time              O(n log n)
  Worst time                O(n²)
  Average auxiliary space   O(log n), recursion stack
  Worst auxiliary space     O(n), recursion stack
  Stable                    No, generally
  In-place                  Common in-place partition implementations
  Technique                 Divide and Conquer

## Why can Quick Sort take O(n²)?

If partitions are repeatedly very unbalanced, such as sizes 0 and n−1,
the total work becomes proportional to n+(n−1)+...+1 = O(n²).

Balanced partitions give O(n log n) time.

## Important facts

-   Pivot and partitioning identify Quick Sort.
-   It is often fast in practice.
-   Its worst-case time is O(n²).
-   It is generally unstable.
-   Recursion stack space is O(log n) on average and O(n) in the worst
    case.

------------------------------------------------------------------------

# 7. Heap Sort

## Definition

Heap Sort is a comparison-based sorting algorithm that uses a **heap**,
usually a Max Heap for ascending order.

## What is a heap?

A heap is a complete binary tree satisfying a heap-order property.

### Max Heap

Every parent is greater than or equal to its children. The largest
element is at the root.

### Min Heap

Every parent is less than or equal to its children. The smallest element
is at the root.

A complete binary tree has every level filled except possibly the last,
and the last level is filled from left to right.

## Array representation of a heap

For a zero-indexed array, the node at index `i` has:

  Node          Index
  ------------- ----------------
  Parent        floor((i−1)/2)
  Left child    2i+1
  Right child   2i+2

## How Heap Sort works

For ascending order:

1.  Build a Max Heap.
2.  Swap the root (maximum) with the last element in the heap.
3.  Reduce the heap size by one.
4.  Restore the Max Heap using heapify.
5.  Repeat until the heap has one element.

## Example

Input: `4, 10, 3, 5, 1`

One Max Heap representation is: `10, 5, 3, 4, 1`

Repeatedly move the root to the end and heapify the remaining heap.

Final result: `1, 3, 4, 5, 10`

## Heapify

Heapify restores the heap property: - Compare a parent with its
children. - For a Max Heap, identify the largest. - Swap if a child is
larger than the parent. - Continue down the tree as needed.

## Pseudocode

``` text
HEAPSORT(A, n)
    BUILD_MAX_HEAP(A)
    for i = n-1 down to 1
        swap A[0], A[i]
        reduce heap size by 1
        MAX_HEAPIFY(A, 0)
```

## Complexity and properties

  Property            Result
  ------------------- -----------------------------------------
  Best time           O(n log n)
  Average time        O(n log n)
  Worst time          O(n log n)
  Auxiliary space     O(1), standard iterative implementation
  Stable              No
  In-place            Yes
  Heap construction   O(n)

Total sorting time is O(n log n): building the heap takes O(n), and
repeated extraction/heapify takes O(n log n).

## Important facts

-   Max Heap is used for ascending Heap Sort.
-   Min Heap has the minimum element at the root.
-   Bottom-up heap construction is O(n), not O(n log n).
-   Heap Sort guarantees O(n log n) worst-case time.
-   Standard Heap Sort is in-place but unstable.

------------------------------------------------------------------------

# 8. Counting Sort

## Definition

Counting Sort is a non-comparison-based sorting algorithm that counts
how many times each key value occurs.

It is especially useful when the range of integer values is small.

## Example

Input: `4, 2, 2, 8, 3, 3, 1`

Frequency table:

    Value   Frequency
  ------- -----------
        1           1
        2           2
        3           2
        4           1
        5           0
        6           0
        7           0
        8           1

Reconstruct the output using the frequencies:

`1, 2, 2, 3, 3, 4, 8`

## Basic frequency-counting pseudocode

``` text
COUNTING_SORT(A, n)
    find minimum and maximum values
    create count array and initialize to 0

    for each element x in A
        count[x] = count[x] + 1

    reconstruct output using each value
    repeated according to its frequency
```

For negative values, implementations can offset keys by the minimum
value.

## Stable Counting Sort

A stable implementation uses: 1. Frequency counts. 2. Cumulative counts.
3. An output array. 4. Reverse traversal of the input when placing
elements.

The basic frequency-reconstruction version does not necessarily preserve
the order of equal-key records. The cumulative-counting version can be
stable.

## Complexity

Let: - `n` = number of elements. - `k` = number of positions in the
counting range.

  Property           Result
  ------------------ ------------------------------------
  Best time          O(n+k)
  Average time       O(n+k)
  Worst time         O(n+k)
  Auxiliary space    O(n+k), stable implementation
  Stable             Yes, with stable implementation
  In-place           No, standard stable implementation
  Comparison-based   No

The basic frequency-only version can use O(k) auxiliary space, excluding
the input.

## Advantages

-   Efficient when the value range is small.
-   Avoids pairwise comparisons.
-   Can be stable.

## Disadvantages

-   Uses extra memory.
-   Inefficient if the key range is huge compared with the number of
    elements.
-   Normally designed for discrete integer keys.

------------------------------------------------------------------------

# 9. Radix Sort

## Definition

Radix Sort is a non-comparison-based algorithm that sorts values one
digit or character position at a time.

The common LSD version processes digits from the **Least Significant
Digit** (rightmost) to the **Most Significant Digit** (leftmost).

## LSD and MSD

For the number 472: - Hundreds digit 4: Most Significant Digit (MSD). -
Tens digit 7. - Units digit 2: Least Significant Digit (LSD).

## Working example

Input: `170, 45, 75, 90, 802, 24, 2, 66`

### Pass 1: Units digit

Stable sorting by units digit gives: `170, 90, 802, 2, 24, 45, 75, 66`

### Pass 2: Tens digit

Stable sorting by tens digit gives: `802, 2, 24, 45, 66, 170, 75, 90`

### Pass 3: Hundreds digit

Stable sorting by hundreds digit gives:
`2, 24, 45, 66, 75, 90, 170, 802`

Missing leading digits are treated as zero.

## Pseudocode

``` text
RADIX_SORT(A, n)
    find the maximum number of digits d
    for each digit position from units to highest position
        apply stable sorting by the current digit
```

Stable Counting Sort is commonly used for each digit pass.

## Complexity

Let: - `n` = number of elements. - `d` = maximum number of digits. - `b`
= radix/base (10 for decimal digits).

\[ O(d(n+b)) \]

For a fixed base, this is often written as O(dn).

  Property           Result
  ------------------ -------------------------------------
  Best time          O(d(n+b))
  Average time       O(d(n+b))
  Worst time         O(d(n+b))
  Auxiliary space    O(n+b), standard implementation
  Stable             Yes, with stable digit-wise sorting
  In-place           No, standard implementation
  Comparison-based   No

## Important facts

-   Processes digits one by one.
-   LSD means rightmost digit.
-   MSD means leftmost digit.
-   LSD Radix Sort requires stable sorting at every digit pass.
-   Counting Sort is commonly used internally.

------------------------------------------------------------------------

# 10. Bucket Sort

## Definition

Bucket Sort distributes elements into several groups called buckets,
sorts each bucket individually, and concatenates the buckets.

It is particularly effective when values are distributed relatively
uniformly over a known range.

## Example

Input: `0.42, 0.32, 0.23, 0.52, 0.25, 0.47, 0.51`

Assume values are between 0 and 1. Distribute them into ranges:

-   Bucket 0: 0.0--0.19 → empty
-   Bucket 1: 0.2--0.39 → 0.32, 0.23, 0.25
-   Bucket 2: 0.4--0.59 → 0.42, 0.52, 0.47, 0.51
-   Bucket 3: 0.6--0.79 → empty
-   Bucket 4: 0.8--0.99 → empty

Sort each bucket:

-   Bucket 1 → 0.23, 0.25, 0.32
-   Bucket 2 → 0.42, 0.47, 0.51, 0.52

Concatenate:

`0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52`

## Pseudocode

``` text
BUCKET_SORT(A, n)
    create empty buckets
    distribute elements into appropriate buckets
    sort each bucket individually
    concatenate all buckets
```

Insertion Sort is one possible algorithm for sorting individual buckets.

## Complexity

Let: - `n` = number of elements. - `k` = number of buckets.

  Case      Time complexity
  --------- ---------------------------------------------------------
  Best      O(n+k), under suitable distribution
  Average   O(n+k), under suitable uniform-distribution assumptions
  Worst     O(n²), with simple Insertion Sort inside buckets

Auxiliary space: O(n+k) for a standard implementation using separate
buckets.

## Properties

-   Comparison-based: No, as a distribution technique.
-   Stable: Depends on bucket handling and the internal sorting
    algorithm.
-   In-place: No, standard implementation.
-   Useful for suitably distributed numerical data.

------------------------------------------------------------------------

# 11. Complete Sorting Time Complexity Comparison

  Algorithm           Best case   Average case   Worst case
  ---------------- ------------ -------------- ------------
  Bubble Sort\*            O(n)          O(n²)        O(n²)
  Selection Sort          O(n²)          O(n²)        O(n²)
  Insertion Sort           O(n)          O(n²)        O(n²)
  Merge Sort         O(n log n)     O(n log n)   O(n log n)
  Quick Sort         O(n log n)     O(n log n)        O(n²)
  Heap Sort          O(n log n)     O(n log n)   O(n log n)
  Counting Sort          O(n+k)         O(n+k)       O(n+k)
  Radix Sort          O(d(n+b))      O(d(n+b))    O(d(n+b))
  Bucket Sort\*          O(n+k)         O(n+k)        O(n²)

\*Bubble Sort assumes the optimized swap-flag implementation. Bucket
Sort's best and average cases depend on suitable distribution and
implementation assumptions.

### Variables

-   `n`: number of elements.
-   `k`: value-range size for Counting Sort or number of buckets for
    Bucket Sort.
-   `d`: maximum number of digits.
-   `b`: radix/base.

------------------------------------------------------------------------

# 12. Complete Auxiliary Space Comparison

  Algorithm                                  Auxiliary space
  ---------------- -----------------------------------------
  Bubble Sort                                           O(1)
  Selection Sort                                        O(1)
  Insertion Sort                                        O(1)
  Merge Sort             O(n), standard array implementation
  Quick Sort                    O(log n) average; O(n) worst
  Heap Sort          O(1), standard iterative implementation
  Counting Sort                       O(n+k), stable version
  Radix Sort                 O(n+b), standard implementation
  Bucket Sort                O(n+k), standard implementation

Auxiliary space excludes the original input array. Quick Sort's space
includes its recursion stack.

------------------------------------------------------------------------

# 13. Stability Comparison

  Algorithm        Stable?
  ---------------- ----------------------------------------------
  Bubble Sort      Yes
  Selection Sort   No, generally
  Insertion Sort   Yes
  Merge Sort       Yes, with stable merging
  Quick Sort       No, generally
  Heap Sort        No
  Counting Sort    Yes, with cumulative-counting implementation
  Radix Sort       Yes, with stable digit-wise sorting
  Bucket Sort      Depends on implementation

### Stable algorithms to remember

-   Bubble Sort
-   Insertion Sort
-   Merge Sort
-   Counting Sort (stable implementation)
-   Radix Sort (stable implementation)

------------------------------------------------------------------------

# 14. In-Place Sorting Comparison

  Algorithm        In-place?
  ---------------- ------------------------------------
  Bubble Sort      Yes
  Selection Sort   Yes
  Insertion Sort   Yes
  Merge Sort       No, standard array implementation
  Quick Sort       Yes, commonly
  Heap Sort        Yes
  Counting Sort    No, standard stable implementation
  Radix Sort       No, standard implementation
  Bucket Sort      No, standard implementation

**Remember:** Stable and in-place are different properties. An algorithm
can be in-place but unstable, or stable but not in-place.

------------------------------------------------------------------------

# 15. Algorithm Identification -- Important Exam Clues

  Question clue                       Algorithm
  ----------------------------------- ----------------
  Compares adjacent elements          Bubble Sort
  Selects the minimum element         Selection Sort
  Inserts a key into sorted portion   Insertion Sort
  Divides into halves and merges      Merge Sort
  Uses pivot and partitioning         Quick Sort
  Uses Max Heap or Min Heap           Heap Sort
  Counts frequency of values          Counting Sort
  Sorts digit by digit                Radix Sort
  Distributes values into buckets     Bucket Sort

------------------------------------------------------------------------

# 16. Which Sorting Algorithm Should Be Used?

  -----------------------------------------------------------------------
  Situation                           Suitable algorithm
  ----------------------------------- -----------------------------------
  Small or nearly sorted input        Insertion Sort

  Guaranteed O(n log n) worst case    Heap Sort
  and O(1) auxiliary space            

  Fast practical general-purpose      Quick Sort
  in-memory sorting                   

  Stable sorting with O(n log n)      Merge Sort
  worst-case time                     

  Small range of integer values       Counting Sort

  Numbers with a limited number of    Radix Sort
  digits                              

  Relatively uniformly distributed    Bucket Sort
  values                              
  -----------------------------------------------------------------------

No single sorting algorithm is best in every situation.

------------------------------------------------------------------------

# 17. Important Formulas for VITMEE

## Formula 1: Comparisons in standard Bubble Sort and Selection Sort

\[ `\frac{n(n-1)}{2}`{=tex} \]

Example: For 10 elements:

\[ `\frac{10(9)}{2}`{=tex}=45 \]

## Formula 2: Maximum passes

-   Bubble Sort: n−1 maximum passes.
-   Selection Sort: n−1 passes.
-   Insertion Sort: n−1 insertions.

## Formula 3: Divide and Conquer complexity

Merge Sort and balanced Quick Sort commonly have:

\[ O(n`\log `{=tex}n) \]

Heap Sort also has O(n log n) best, average and worst-case time.

## Formula 4: Heap index positions

For a zero-indexed heap:

\[ Left=2i+1 \]

\[ Right=2i+2 \]

\[
Parent=`\left`{=tex}`\lfloor`{=tex}`\frac{i-1}{2}`{=tex}`\right`{=tex}`\rfloor`{=tex}
\]

## Formula 5: Counting Sort

\[ O(n+k) \]

## Formula 6: Radix Sort

\[ O(d(n+b)) \]

------------------------------------------------------------------------

# 18. Common VITMEE Tricky Facts

1.  Selection Sort performs O(n²) comparisons even if the array is
    already sorted.
2.  Optimized Bubble Sort has O(n) best-case time.
3.  Insertion Sort is efficient for nearly sorted data.
4.  Quick Sort has O(n²) worst-case time.
5.  Merge Sort has O(n log n) worst-case time.
6.  Bottom-up heap construction takes O(n).
7.  Heap Sort has O(n log n) worst-case time.
8.  Counting Sort is a non-comparison sorting algorithm.
9.  Radix Sort processes digits.
10. LSD Radix Sort requires stable digit-wise sorting.
11. Bucket Sort performs well under suitable uniform-distribution
    assumptions.
12. Standard Selection Sort is unstable.
13. Standard Heap Sort is unstable.
14. Merge Sort is stable when implemented with stable merging.
15. Quick Sort recursion stack can take O(n) space in the worst case.
16. Binary Insertion Sort still has O(n²) worst-case overall time
    because shifting remains expensive.

------------------------------------------------------------------------

# 19. Final One-Minute Revision

  Algorithm   Remember this key phrase
  ----------- --------------------------
  Bubble      Adjacent swapping
  Selection   Select minimum
  Insertion   Insert key
  Merge       Divide and merge
  Quick       Pivot and partition
  Heap        Max Heap / Min Heap
  Counting    Frequency count
  Radix       Digit by digit
  Bucket      Distribute into buckets

## Most important complexity facts

-   O(n): Best case of optimized Bubble and Insertion Sort.
-   O(n²): Selection Sort in all cases; average/worst Bubble and
    Insertion; worst Quick and simple Bucket Sort.
-   O(n log n): Merge and Heap Sort in all cases; best/average Quick
    Sort.
-   O(n+k): Counting Sort.
-   O(d(n+b)): Radix Sort.

## Final exam checklist

-   [ ] Identify all nine sorting algorithms from their working
    principles.
-   [ ] Memorize best, average and worst time complexities.
-   [ ] Memorize auxiliary space complexities.
-   [ ] Understand stable versus unstable sorting.
-   [ ] Understand in-place versus non-in-place sorting.
-   [ ] Practise tracing passes in Bubble, Selection and Insertion Sort.
-   [ ] Practise partitioning in Quick Sort.
-   [ ] Practise heap construction and heapify.
-   [ ] Understand Counting, Radix and Bucket Sort examples.
-   [ ] Remember the important formulas.

**End of Chapter 5 -- Sorting Techniques.**
