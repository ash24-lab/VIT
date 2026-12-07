# VITMEE Computer Science -- Data Structures

# Chapter 6: Searching Techniques

## 1. Introduction to Searching

**Searching** is the process of finding a particular element (called the
**key** or **target**) in a collection of data.

A searching algorithm determines: - Whether the target exists. - The
position or index of the target, if it exists.

### Main searching techniques

  -----------------------------------------------------------------------
  Technique                           Basic idea
  ----------------------------------- -----------------------------------
  Linear Search                       Checks elements one by one

  Binary Search                       Repeatedly divides the search range
                                      into halves

  Jump Search                         Jumps ahead in fixed-size blocks

  Interpolation Search                Estimates the likely position of
                                      the target

  Exponential Search                  Doubles the search range, then
                                      applies Binary Search
  -----------------------------------------------------------------------

**Important:** Binary, Jump, Interpolation, and Exponential Search
require sorted data. Linear Search works on sorted and unsorted data.

------------------------------------------------------------------------

## 2. Linear Search (Sequential Search)

### Definition

Linear Search checks elements one by one, starting from the first
element, until the target is found or the array ends. It is also called
**Sequential Search**.

Example:

``` text
Array:  [15, 25, 35, 45, 55]
Target: 45
```

Comparisons: 1. 15 vs 45 → not equal. 2. 25 vs 45 → not equal. 3. 35 vs
45 → not equal. 4. 45 vs 45 → found.

The target is at index `3`, after `4` comparisons.

### Algorithm

``` text
1. Read array A and search key K.
2. Set i = 0.
3. While i < n:
      If A[i] == K:
          Return i.
      Otherwise:
          i = i + 1.
4. Return -1 (not found).
```

### C program

``` c
#include <stdio.h>

int main()
{
    int A[5] = {10, 20, 30, 40, 50};
    int key = 40;
    int i, found = 0;

    for (i = 0; i < 5; i++)
    {
        if (A[i] == key)
        {
            printf("Found at index %d", i);
            found = 1;
            break;
        }
    }

    if (found == 0)
        printf("Not Found");

    return 0;
}
```

Output:

``` text
Found at index 3
```

### Time and space complexity

  -----------------------------------------------------------------------
  Case                              Comparisons           Time complexity
  ------------------- ------------------------- -------------------------
  Best                                        1                      O(1)

  Average successful                (n + 1) / 2                      O(n)
  search (equally                               
  likely positions)                             

  Worst                                       n                      O(n)

  Unsuccessful search                         n                      O(n)
  -----------------------------------------------------------------------

Auxiliary space: **O(1)** for the iterative implementation.

### Advantages

-   Simple to understand and implement.
-   Works on sorted and unsorted data.
-   Does not require preprocessing or sorting.
-   Uses constant auxiliary space.
-   Can be used with arrays and linked lists.

### Disadvantages

-   Can be slow for large datasets.
-   May need to examine every element.
-   Usually less efficient than Binary Search for large, sorted arrays.

### Important facts

-   Another name: Sequential Search.
-   Standard implementation that stops at the first match returns the
    first occurrence.
-   Worst-case comparisons: `n`.
-   Average successful comparisons, assuming each of `n` positions is
    equally likely: `(n + 1) / 2`.

------------------------------------------------------------------------

## 3. Binary Search

### Definition

Binary Search repeatedly divides a **sorted** array's search range into
two halves until the target is found or the range becomes empty.

**Requirement:** The data must be sorted.

### Important variables

-   `LOW`: Starting index of the current search range.
-   `HIGH`: Ending index of the current search range.
-   `MID`: Middle index of the current search range.
-   `KEY`: Target value.

### Middle-position formula

``` text
MID = floor((LOW + HIGH) / 2)
```

In code, the safer expression is:

``` c
mid = low + (high - low) / 2;
```

### How it works

Example:

``` text
Array:  [10, 20, 30, 40, 50, 60, 70, 80]
Target: 60
```

Initial values:

``` text
LOW = 0
HIGH = 7
MID = floor((0 + 7) / 2) = 3
A[3] = 40
```

Since `40 < 60`, discard the left portion and search the right portion.

``` text
LOW = 4
HIGH = 7
MID = floor((4 + 7) / 2) = 5
A[5] = 60
```

The target is found at index `5`, after `2` comparisons.

### Decision rules

  Condition         Action
  ----------------- ------------------------------------
  `A[MID] == KEY`   Target found
  `A[MID] < KEY`    Search right half: `LOW = MID + 1`
  `A[MID] > KEY`    Search left half: `HIGH = MID - 1`

### Algorithm

``` text
1. Set LOW = 0.
2. Set HIGH = n - 1.
3. While LOW <= HIGH:
      MID = floor((LOW + HIGH) / 2)

      If A[MID] == KEY:
          Return MID.

      Else if KEY > A[MID]:
          LOW = MID + 1.

      Else:
          HIGH = MID - 1.
4. Return -1.
```

**Important:** Use `LOW <= HIGH` so that a search range containing one
element is also checked.

### C program (iterative)

``` c
#include <stdio.h>

int main()
{
    int A[8] = {10, 20, 30, 40, 50, 60, 70, 80};
    int key = 60;
    int low = 0, high = 7, mid;
    int found = 0;

    while (low <= high)
    {
        mid = low + (high - low) / 2;

        if (A[mid] == key)
        {
            printf("Found at index %d", mid);
            found = 1;
            break;
        }
        else if (A[mid] < key)
        {
            low = mid + 1;
        }
        else
        {
            high = mid - 1;
        }
    }

    if (found == 0)
        printf("Not Found");

    return 0;
}
```

Output:

``` text
Found at index 5
```

### Time and space complexity

  Case      Time complexity   Explanation
  --------- ----------------- ----------------------------------------
  Best      O(1)              Target is at the first middle position
  Average   O(log n)          Search range is repeatedly halved
  Worst     O(log n)          Maximum number of halvings

Auxiliary space for iterative Binary Search: **O(1)**.

For a standard worst-case comparison bound:

``` text
floor(log2(n)) + 1
```

Examples: - 8 elements → at most 4 comparisons. - 16 elements → at most
5 comparisons. - 32 elements → at most 6 comparisons. - 64 elements → at
most 7 comparisons. - 256 elements → at most 9 comparisons.

### Advantages

-   Fast for large, sorted arrays.
-   Requires O(log n) time.
-   Performs relatively few comparisons.

### Disadvantages

-   Requires sorted data.
-   Keeping data sorted can be costly when insertions and deletions are
    frequent.
-   Ordinary array-based Binary Search relies on efficient random
    access; it is not efficient on a linked list.

------------------------------------------------------------------------

## 4. Jump Search

### Definition

Jump Search checks elements by jumping ahead in fixed-size blocks. When
it reaches a block that may contain the target, it performs Linear
Search within that block.

**Requirement:** The array must be sorted.

### Jump-size formula

For an array containing `n` elements, the commonly used optimal jump
size is:

``` text
Jump size = floor(sqrt(n))
```

The block size is usually described as `sqrt(n)`.

### Example

``` text
Array: [5, 10, 15, 20, 25, 30, 35, 40,
        45, 50, 55, 60, 65, 70, 75, 80]

Target = 55
n = 16
Jump size = sqrt(16) = 4
```

Check the end of successive blocks:

    Index checked   Value Decision
  --------------- ------- -----------------------------------------------
                3      20 20 \< 55; jump ahead
                7      40 40 \< 55; jump ahead
               11      60 60 \> 55; target may be in the previous block

Now perform Linear Search in the block from index `8` through index
`11`:

-   Index 8 → 45
-   Index 9 → 50
-   Index 10 → 55 → found.

The target is at index `10`.

### Why is the jump size sqrt(n)?

Let the jump size be `m`.

Approximate work in the worst case: - Number of jumps: `n / m`. - Linear
Search within the final block: at most `m` comparisons.

Therefore:

``` text
T(m) = n/m + m
```

This is minimized when:

``` text
m = sqrt(n)
```

Thus, the worst-case time complexity is **O(sqrt(n))**.

### Algorithm

``` text
1. Calculate step = sqrt(n).
2. Set previous = 0.
3. While A[min(step, n) - 1] < KEY:
      previous = step.
      step = step + sqrt(n).
      If previous >= n:
          Return -1.
4. Perform Linear Search from previous
   up to min(step, n).
5. If KEY is found, return its index.
6. Otherwise, return -1.
```

### C program

``` c
#include <stdio.h>
#include <math.h>

int main()
{
    int A[10] = {5, 10, 15, 20, 25,
                 30, 35, 40, 45, 50};
    int n = 10;
    int key = 35;

    int block = (int)sqrt(n);
    int step = block;
    int prev = 0;

    while (A[(step < n ? step : n) - 1] < key)
    {
        prev = step;
        step += block;

        if (prev >= n)
        {
            printf("Not Found");
            return 0;
        }
    }

    while (prev < (step < n ? step : n) &&
           A[prev] < key)
    {
        prev++;
    }

    if (prev < n && A[prev] == key)
        printf("Found at index %d", prev);
    else
        printf("Not Found");

    return 0;
}
```

Output:

``` text
Found at index 6
```

### Time and space complexity

  Case      Time complexity
  --------- -----------------
  Best      O(1)
  Average   O(sqrt(n))
  Worst     O(sqrt(n))

Auxiliary space: **O(1)**.

### Advantages

-   Simple block-based searching method.
-   Faster than Linear Search for suitable large sorted arrays.
-   Uses constant auxiliary space.

### Disadvantages

-   Requires sorted data.
-   Generally slower than Binary Search on arrays.
-   Requires Linear Search within the identified block.

------------------------------------------------------------------------

## 5. Interpolation Search

### Definition

Interpolation Search estimates the probable position of the target using
the values at the ends of the current search range.

Unlike Binary Search, which checks the middle position, Interpolation
Search estimates where the target is likely to be located.

**Requirement:** Sorted data. It is particularly effective when values
are approximately uniformly distributed.

### Analogy

When searching for a word in a dictionary: - A word beginning with A is
likely near the beginning. - A word beginning with Z is likely near the
end.

Interpolation Search uses a similar estimation idea.

### Position formula

``` text
POS = LOW +
      ((KEY - A[LOW]) * (HIGH - LOW))
      / (A[HIGH] - A[LOW])
```

Where:

  Symbol      Meaning
  ----------- ----------------------------------
  `POS`       Estimated position
  `LOW`       Starting index
  `HIGH`      Ending index
  `KEY`       Target value
  `A[LOW]`    First value in the current range
  `A[HIGH]`   Last value in the current range

### Solved example 1

``` text
Array: [10, 20, 30, 40, 50, 60, 70, 80, 90]
Target = 70

LOW = 0
HIGH = 8
A[LOW] = 10
A[HIGH] = 90
```

Substitute:

``` text
POS = 0 + ((70 - 10) * (8 - 0)) / (90 - 10)

    = (60 * 8) / 80

    = 480 / 80

    = 6
```

Check:

``` text
A[6] = 70
```

Target found at index `6`.

### Solved example 2

Find `30` in the same array:

``` text
POS = 0 + ((30 - 10) * 8) / (90 - 10)

    = (20 * 8) / 80

    = 2
```

`A[2] = 30`, so the target is found at index `2`.

### Algorithm

``` text
1. Set LOW = 0.
2. Set HIGH = n - 1.
3. While LOW <= HIGH and
   KEY >= A[LOW] and KEY <= A[HIGH]:

      If A[LOW] == A[HIGH]:
          If A[LOW] == KEY:
              Return LOW.
          Otherwise:
              Return -1.

      Calculate POS using the interpolation formula.

      If A[POS] == KEY:
          Return POS.

      Else if A[POS] < KEY:
          LOW = POS + 1.

      Else:
          HIGH = POS - 1.

4. Return -1.
```

The equality check for the endpoint values prevents division by zero.

### C program

``` c
#include <stdio.h>

int main()
{
    int A[9] = {10, 20, 30, 40, 50,
                60, 70, 80, 90};

    int key = 70;
    int low = 0, high = 8, pos;

    while (low <= high &&
           key >= A[low] && key <= A[high])
    {
        if (A[low] == A[high])
        {
            if (A[low] == key)
                printf("Found at index %d", low);
            else
                printf("Not Found");

            return 0;
        }

        pos = low + ((key - A[low]) *
              (high - low)) / (A[high] - A[low]);

        if (A[pos] == key)
        {
            printf("Found at index %d", pos);
            return 0;
        }
        else if (A[pos] < key)
        {
            low = pos + 1;
        }
        else
        {
            high = pos - 1;
        }
    }

    printf("Not Found");
    return 0;
}
```

Output:

``` text
Found at index 6
```

### Time and space complexity

  Case                                           Time complexity
  ---------------------------------------------- -----------------
  Best                                           O(1)
  Average (approximately uniform distribution)   O(log log n)
  Worst                                          O(n)

Auxiliary space: **O(1)**.

### Why can the worst case be O(n)?

When data is not uniformly distributed, the estimated position may be
poor. The algorithm may make little progress and can degrade to O(n).

### Advantages

-   Efficient for approximately uniformly distributed sorted data.
-   Can outperform Binary Search on suitable datasets.
-   Uses constant auxiliary space.

### Disadvantages

-   Requires sorted data.
-   Performance depends on data distribution.
-   More complicated than Binary Search.
-   Can degrade to O(n) in the worst case.

------------------------------------------------------------------------

## 6. Exponential Search

### Definition

Exponential Search repeatedly doubles the search index to identify a
range that may contain the target. It then performs Binary Search within
that range.

**Requirement:** Sorted data.

It is useful for very large sorted arrays and situations where the array
size is unknown or effectively unbounded.

### Index sequence

``` text
1, 2, 4, 8, 16, 32, 64, ...
```

Each index is twice the previous index.

### Example

``` text
Array: [2, 4, 6, 8, 10, 12, 14, 16,
        18, 20, 22, 24, 26, 28, 30, 32]

Target = 20
```

Check successive indices:

    Index               Value Decision
  ------- ------------------- ----------
        1                   4 Continue
        2                   6 Continue
        4                  10 Continue
        8                  18 Continue
       16   Outside the array Stop

The target lies in the valid range from index `8` to index `15`.

Now apply Binary Search to that range:

``` text
LOW = 8
HIGH = 15
MID = floor((8 + 15) / 2) = 11
A[11] = 24
```

Since 24 is greater than 20, search the left portion:

``` text
LOW = 8
HIGH = 10
MID = floor((8 + 10) / 2) = 9
A[9] = 20
```

Target found at index `9`.

### Algorithm

``` text
1. If A[0] == KEY:
      Return 0.

2. Set i = 1.

3. While i < n and A[i] <= KEY:
      i = i * 2.

4. Apply Binary Search in the range:
      LOW = i / 2
      HIGH = min(i, n - 1).

5. Return the Binary Search result.
```

### C program

``` c
#include <stdio.h>

int binarySearch(int A[], int low, int high, int key)
{
    while (low <= high)
    {
        int mid = low + (high - low) / 2;

        if (A[mid] == key)
            return mid;
        else if (A[mid] < key)
            low = mid + 1;
        else
            high = mid - 1;
    }

    return -1;
}

int exponentialSearch(int A[], int n, int key)
{
    if (n <= 0)
        return -1;

    if (A[0] == key)
        return 0;

    int i = 1;

    while (i < n && A[i] <= key)
        i = i * 2;

    int low = i / 2;
    int high = (i < n) ? i : n - 1;

    return binarySearch(A, low, high, key);
}

int main()
{
    int A[10] = {2, 4, 6, 8, 10,
                 12, 14, 16, 18, 20};

    int key = 18;

    int result = exponentialSearch(A, 10, key);

    if (result != -1)
        printf("Found at index %d", result);
    else
        printf("Not Found");

    return 0;
}
```

Output:

``` text
Found at index 8
```

### Time and space complexity

  Case                 Complexity
  -------------------- ------------------------------------------
  Best                 O(1)
  Position-sensitive   O(log i), where i is the target position
  Worst                O(log n)

Auxiliary space for the iterative implementation: **O(1)**.

### Why is the worst case O(log n)?

The range is doubled repeatedly:

``` text
1, 2, 4, 8, 16, 32, ...
```

The number of doublings is O(log n). Binary Search in the identified
range also takes O(log n) in the worst case.

The overall worst-case complexity remains **O(log n)**.

### Advantages

-   Efficient for very large sorted arrays.
-   Useful when the size of the array is unknown.
-   Particularly useful when the target is near the beginning.
-   Uses Binary Search after identifying a suitable range.

### Disadvantages

-   Requires sorted data.
-   More complicated than ordinary Binary Search.
-   Not generally faster than Binary Search for a normal, fully known
    sorted array.

------------------------------------------------------------------------

## 7. Comparison of All Searching Techniques

### Time complexity comparison

  Searching technique      Best case     Average case   Worst case
  ---------------------- ----------- ---------------- ------------
  Linear Search                 O(1)             O(n)         O(n)
  Binary Search                 O(1)         O(log n)     O(log n)
  Jump Search                   O(1)       O(sqrt(n))   O(sqrt(n))
  Interpolation Search          O(1)   O(log log n)\*         O(n)
  Exponential Search            O(1)       O(log i)\*     O(log n)

`*` Interpolation Search's average complexity assumes approximately
uniform distribution. Exponential Search's position-sensitive complexity
uses `i` as the target position.

All five iterative implementations discussed here use **O(1) auxiliary
space**.

### Feature comparison

  --------------------------------------------------------------------------------
  Feature      Linear       Binary      Jump         Interpolation   Exponential
  ------------ ------------ ----------- ------------ --------------- -------------
  Requires     No           Yes         Yes          Yes             Yes
  sorted data                                                        

  Main idea    Sequential   Halving     Block        Position        Index
               checking                 jumping      estimation      doubling

  Uses another No           No          Linear       Repeated        Binary Search
  search                                Search in    estimation      
  method                                block                        

  Worst-case   O(n)         O(log n)    O(sqrt(n))   O(n)            O(log n)
  time                                                               

  Auxiliary    O(1)         O(1)        O(1)         O(1)            O(1)
  space                     iterative                                iterative
  --------------------------------------------------------------------------------

### Which technique should be selected?

  -----------------------------------------------------------------------
  Situation                           Suitable technique
  ----------------------------------- -----------------------------------
  Unsorted data                       Linear Search

  Sorted array, general-purpose       Binary Search
  efficient search                    

  Sorted array, fixed-size block      Jump Search
  searching                           

  Sorted, approximately uniformly     Interpolation Search
  distributed values                  

  Very large sorted array with        Exponential Search
  unknown size                        
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Important VITMEE Formulas and Facts

  --------------------------------------------------------------------------------------------------
  Topic                               Formula or fact
  ----------------------------------- --------------------------------------------------------------
  Linear Search average successful    `(n + 1) / 2`
  comparisons                         

  Linear Search worst-case            `n`
  comparisons                         

  Binary Search middle                `floor((LOW + HIGH) / 2)`

  Binary Search worst-case            `floor(log2(n)) + 1`
  comparisons                         

  Jump Search block size              `sqrt(n)`

  Jump Search worst-case complexity   `O(sqrt(n))`

  Interpolation Search position       `LOW + ((KEY - A[LOW]) * (HIGH - LOW)) / (A[HIGH] - A[LOW])`

  Interpolation Search average        `O(log log n)` under uniform distribution
  complexity                          

  Interpolation Search worst-case     `O(n)`
  complexity                          

  Exponential Search index sequence   `1, 2, 4, 8, 16, ...`

  Exponential Search worst-case       `O(log n)`
  complexity                          
  --------------------------------------------------------------------------------------------------

### Important numerical questions

**1.** A sorted array has 256 elements. What is the maximum number of
comparisons in standard Binary Search?

``` text
floor(log2(256)) + 1
= 8 + 1
= 9
```

**Answer: 9 comparisons.**

**2.** An array has 100 elements. What is the optimal Jump Search block
size?

``` text
sqrt(100) = 10
```

**Answer: 10.**

**3.** What is the average-case complexity of Interpolation Search for
uniformly distributed sorted data?

**Answer: O(log log n).**

**4.** Which indices are examined during the range-expansion phase of
Exponential Search?

**Answer: 1, 2, 4, 8, 16, 32, ...**

**5.** Which searching algorithm has O(sqrt(n)) worst-case complexity?

**Answer: Jump Search.**

------------------------------------------------------------------------

## 9. Common Exam Mistakes

1.  Binary Search does not work correctly on unsorted data.
2.  Jump Search uses blocks of approximately `sqrt(n)` elements.
3.  Interpolation Search does not always have O(log log n) complexity;
    that is its average-case result under suitable distribution
    assumptions.
4.  Exponential Search has O(log n), not O(n), worst-case complexity.
5.  Binary Search uses a middle-position formula; Interpolation Search
    uses a position-estimation formula.
6.  Exponential Search performs Binary Search after identifying a
    suitable range.
7.  Number of comparisons and the index of an element are different.
8.  In C, array indexing begins at zero.

------------------------------------------------------------------------

## 10. Quick Revision -- One-Minute Notes

-   **Linear Search:** Checks one by one; works on sorted and unsorted
    data; worst case O(n).
-   **Binary Search:** Divides the range into halves; requires sorted
    data; worst case O(log n).
-   **Jump Search:** Jumps by approximately sqrt(n); then uses Linear
    Search; worst case O(sqrt(n)).
-   **Interpolation Search:** Estimates the target's position;
    particularly good for uniformly distributed sorted data; average
    O(log log n), worst O(n).
-   **Exponential Search:** Doubles the index; identifies a range; then
    uses Binary Search; worst case O(log n).

## 11. Self-Assessment Checklist

Before considering Searching Techniques complete, make sure you can:

-   [ ] Explain Linear Search and Binary Search.
-   [ ] Calculate LOW, HIGH and MID in Binary Search.
-   [ ] Write the Binary Search algorithm.
-   [ ] Explain why Jump Search uses sqrt(n) as its block size.
-   [ ] Solve Jump Search numerical problems.
-   [ ] Remember the Interpolation Search formula.
-   [ ] Calculate the estimated position in Interpolation Search.
-   [ ] Explain why Interpolation Search can have O(n) worst-case
    complexity.
-   [ ] Explain how Exponential Search doubles its search range.
-   [ ] Compare all five searching algorithms using their time
    complexities.

**End of Chapter 6 -- Searching Techniques**

**VITMEE preparation tip:** Give special attention to algorithm
execution, complexity comparison, address/index calculations, and C code
output questions. Practice tracing each algorithm manually rather than
memorizing only its definition.
