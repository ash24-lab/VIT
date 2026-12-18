# Chapter 9 – Segmentation
## VITMEE Computer Science – Operating Systems

---

## 9.1 What is Segmentation?

**Segmentation** is a memory management technique in which a program is divided into variable-sized logical units called **segments**.

Each segment represents a meaningful part of a program.

Examples of segments:

1. Code segment – Contains program instructions.
2. Data segment – Contains global and static variables.
3. Stack segment – Stores function calls and local variables.
4. Heap segment – Stores dynamically allocated memory.

### Important Points

- Segments are variable-sized.
- Each segment represents a logical unit.
- Different segments can have different sizes.
- Segmentation provides logical organization of programs.

---

## 9.2 How Segmentation Works

Consider a program divided into four segments:

| Segment Number | Segment Name | Size |
|---|---|---:|
| 0 | Code | 400 bytes |
| 1 | Data | 200 bytes |
| 2 | Stack | 300 bytes |
| 3 | Heap | 500 bytes |

Each segment is stored in physical memory.

Unlike paging, segmentation does not divide a program into equal-sized blocks.

**Important:** Segments are variable-sized memory units.

---

## 9.3 Logical Address in Segmentation

In segmentation, a logical address consists of two parts:

1. Segment Number (s)
2. Offset (d)

### Logical Address Formula

`Logical Address = (s, d)`

Where:

- `s` = Segment number.
- `d` = Offset or displacement within the segment.

### Example

Logical address: `(2, 150)`

This means:

- Segment number = 2.
- Offset = 150 bytes.

The requested location is at position 150 inside segment 2.

**Remember:**
- Segment number identifies the segment.
- Offset identifies the position within that segment.

---

## 9.4 Segment Table

The operating system uses a data structure called the **Segment Table** to translate logical addresses into physical addresses.

Each segment table entry generally contains two important values:

### 1. Base

The starting physical address of the segment.

### 2. Limit

The size or length of the segment.

### Example Segment Table

| Segment | Base | Limit |
|---|---:|---:|
| 0 | 1000 | 400 |
| 1 | 2500 | 200 |
| 2 | 4000 | 300 |
| 3 | 6000 | 500 |

For segment 0:

- Base = 1000.
- Limit = 400.
- Physical address range = 1000 to 1399.

For segment 1:

- Base = 2500.
- Limit = 200.
- Physical address range = 2500 to 2699.

**Important:**
- Base = Starting physical address.
- Limit = Length of the segment.
- Segment table = Stores segment information.

---

## 9.5 Address Translation in Segmentation

Address translation converts a logical address into a physical address.

The CPU generates a logical address `(s, d)`.

The operating system uses the segment table to calculate the physical address.

### Important Formulas

**Physical Address:**

`Physical Address = Base + Offset`

**Address Validity Condition:**

`Offset < Limit`

If the condition is false, the address is invalid.

### Example 1: Valid Address

Given:

- Segment number = 1.
- Offset = 100.
- Base = 2500.
- Limit = 200.

Step 1: Check the offset.

`100 < 200`

The address is valid.

Step 2: Calculate physical address.

`PA = Base + Offset`

`PA = 2500 + 100`

**Answer = 2600**

### Example 2: Invalid Address

Given:

- Segment number = 2.
- Offset = 350.
- Base = 4000.
- Limit = 300.

Check:

`350 < 300`

This condition is false.

Therefore, the address is invalid.

Reason: Segment 2 contains only 300 bytes, and the requested offset is outside its boundaries.

### Example 3: VITMEE Numerical

Given:

| Segment | Base | Limit |
|---|---:|---:|
| 0 | 500 | 100 |
| 1 | 1200 | 400 |
| 2 | 2500 | 300 |

Find the physical address for logical address `(1, 250)`.

Solution:

Base = 1200

Limit = 400

Offset = 250

Check:

`250 < 400`

The address is valid.

Calculate:

`PA = Base + Offset`

`PA = 1200 + 250`

**Answer = 1450**

### Exam Shortcut

Always follow these two steps:

1. Check whether `Offset < Limit`.
2. If valid, calculate `Physical Address = Base + Offset`.

---

## 9.6 Hardware Support for Segmentation

The hardware maintains information about the segment table using two important registers.

### 1. Segment Table Base Register (STBR)

Stores the starting physical address of the segment table.

### 2. Segment Table Length Register (STLR)

Stores the number of segments in the segment table.

### Example

If:

`STLR = 4`

Valid segment numbers are:

`0, 1, 2, 3`

If a program requests segment number 5, it is invalid.

### Address Validation

Two checks are required:

1. Segment number must be within the segment table.
2. Offset must be smaller than the segment's limit.

---

## 9.7 Protection in Segmentation

Segmentation provides memory protection at the logical segment level.

Different segments can have different access permissions.

### Types of Permissions

| Permission | Meaning |
|---|---|
| Read | Allows reading data |
| Write | Allows modifying data |
| Execute | Allows executing instructions |

### Example

| Segment | Permission |
|---|---|
| Code | Read + Execute |
| Data | Read + Write |
| Stack | Read + Write |

This prevents unauthorized memory access.

**Important:** Segmentation supports protection at the segment level.

---

## 9.8 Sharing in Segmentation

Segmentation allows sharing of segments between processes.

### Example

Suppose two processes use the same library code.

Instead of maintaining separate copies of the code in physical memory, the OS can allow both processes to refer to the same code segment.

### Benefits

1. Saves memory.
2. Reduces duplication.
3. Allows shared program code.

**Important:** Shared code is commonly made read-only to prevent one process from modifying code used by another.

---

## 9.9 Fragmentation in Segmentation

Fragmentation means memory gets wasted or becomes difficult to use because of the way memory is allocated.

There are two major types.

### 1. Internal Fragmentation

Internal fragmentation occurs when allocated memory is larger than the memory actually required, leaving unused space inside an allocated block.

Example:

- Required memory = 90 KB.
- Allocated memory = 100 KB.

Unused memory:

`100 - 90 = 10 KB`

Internal fragmentation = **10 KB**.

### 2. External Fragmentation

External fragmentation occurs when free memory is divided into small scattered blocks.

Example:

Available free memory:

- 10 KB
- 20 KB
- 15 KB

Total free memory:

`10 + 20 + 15 = 45 KB`

A process requires 30 KB of contiguous memory.

Although total free memory is 45 KB, the process cannot fit into any individual free block.

This is external fragmentation.

### Which Fragmentation Occurs in Segmentation?

| Fragmentation | Segmentation |
|---|---|
| Internal fragmentation | Generally absent |
| External fragmentation | Possible |

**Reason:** Segmentation uses variable-sized memory allocation, which can leave scattered free spaces.

### Compaction

Compaction is a technique used to reduce external fragmentation.

In compaction, the OS moves allocated segments so that scattered free spaces combine into one large contiguous free block.

**Important:**
- Segmentation → External fragmentation.
- Compaction → Reduces external fragmentation.
- Paging → Eliminates external fragmentation in ordinary fixed-size page-frame allocation.

---

## 9.10 Advantages of Segmentation

1. **Logical Division:** Divides programs into meaningful logical units.
2. **Protection:** Different segments can have different permissions.
3. **Sharing:** Segments can be shared between processes.
4. **Independent Growth:** Segments such as stack and heap can grow independently, subject to available memory and implementation limits.
5. **Modularity:** Programs can be organized into separate logical sections.

---

## 9.11 Disadvantages of Segmentation

1. External fragmentation can occur.
2. Memory allocation is more complicated.
3. Segment tables require additional memory.
4. Compaction may be required.
5. Variable-sized allocation makes memory management more difficult.

---

## 9.12 Segmentation vs Paging

This is an important VITMEE comparison.

Both are memory management techniques, but they work differently.

| Feature | Paging | Segmentation |
|---|---|---|
| Division | Fixed-sized pages | Variable-sized segments |
| Basis | Physical memory management | Logical program structure |
| Programmer's view | Usually invisible | Reflects logical program units |
| Address | Page number + offset | Segment number + offset |
| Table | Page table | Segment table |
| Fragmentation | Internal | External |
| Compaction | Not normally needed | May be needed |
| Protection | Page-level | Segment-level |

### Important Differences

**Paging:**
- Divides memory into fixed-sized blocks.
- Uses pages and frames.
- Uses a page table.
- Can cause internal fragmentation.
- Does not suffer from external fragmentation in ordinary paging.

**Segmentation:**
- Divides programs into variable-sized logical units.
- Uses segments.
- Uses a segment table.
- Can cause external fragmentation.
- Supports logical organization and segment-level protection.

### Memory Trick

- Paging = Equal-sized blocks.
- Segmentation = Meaningful, variable-sized blocks.

---

## 9.13 Segmentation with Paging

Also called **Paged Segmentation**.

It combines segmentation and paging.

### Why Combine Both?

Segmentation provides logical division but can suffer from external fragmentation.

Paging avoids external fragmentation through fixed-sized page-frame allocation.

### Working

1. A program is divided into segments.
2. Each segment is divided into fixed-sized pages.
3. Pages are stored in physical memory frames.
4. A segment table identifies the page table for each segment.

### Benefits

- Provides logical organization.
- Uses fixed-sized pages for physical allocation.
- Avoids external fragmentation associated with variable-sized segment allocation.

**Important:** Paged segmentation combines the logical organization of segmentation with the physical memory allocation benefits of paging.

---

# 9.14 Important VITMEE Exam Questions and Answers

| Question | Answer |
|---|---|
| Segmentation divides a program into what? | Variable-sized segments |
| What does a segment represent? | A logical unit |
| What are the two parts of a logical address? | Segment number and offset |
| Which data structure is used? | Segment table |
| What does Base contain? | Starting physical address |
| What does Limit contain? | Segment length |
| Physical address formula? | Base + Offset |
| When is an offset valid? | Offset < Limit |
| Which fragmentation occurs? | External fragmentation |
| Which technique reduces external fragmentation? | Compaction |
| What is STBR? | Segment Table Base Register |
| What is STLR? | Segment Table Length Register |
| Can segments be shared? | Yes |
| Can different segments have different permissions? | Yes |
| Are segments fixed-sized? | No |
| Are pages fixed-sized? | Yes |

---

# 9.15 Quick Revision – Important Formulas

### Logical Address

`Logical Address = (Segment Number, Offset)`

### Physical Address

`Physical Address = Base + Offset`

### Address Validity

`Offset < Limit`

### Segment Number Validity

`Segment Number < STLR`

Remember these formulas for numerical questions.

---

# 9.16 VITMEE Practice MCQs

### 1. Segmentation divides a program into:

A. Fixed-sized blocks  
B. Variable-sized logical units  
C. Equal-sized frames  
D. Only physical memory blocks

**Answer: B – Variable-sized logical units**

### 2. A logical address in segmentation consists of:

A. Page number and offset  
B. Frame number and offset  
C. Segment number and offset  
D. Base and limit

**Answer: C – Segment number and offset**

### 3. Which data structure is used in segmentation?

A. Page table  
B. Segment table  
C. Stack table  
D. File table

**Answer: B – Segment table**

### 4. The base address of a segment is 3000 and its offset is 150. What is the physical address?

A. 2850  
B. 3000  
C. 3150  
D. 4500

**Answer: C – 3150**

### 5. A segment has a limit of 200 bytes. Which offset is invalid?

A. 50  
B. 100  
C. 199  
D. 200

**Answer: D – 200**

### 6. Which type of fragmentation is commonly associated with segmentation?

A. Internal fragmentation  
B. External fragmentation  
C. No fragmentation  
D. Only page fragmentation

**Answer: B – External fragmentation**

### 7. Which technique reduces external fragmentation?

A. Compaction  
B. Paging table  
C. Context switching  
D. CPU scheduling

**Answer: A – Compaction**

### 8. What does STBR store?

A. Size of a segment  
B. Starting address of segment table  
C. Offset of a process  
D. Number of processes

**Answer: B – Starting address of segment table**

### 9. Which is an advantage of segmentation?

A. It never causes fragmentation  
B. It supports logical program organization  
C. All segments have equal sizes  
D. It does not require a segment table

**Answer: B – Logical program organization**

### 10. Which statement is correct?

A. Paging uses variable-sized blocks  
B. Segmentation uses fixed-sized blocks  
C. Paging uses fixed-sized blocks and segmentation uses variable-sized blocks  
D. Both always use variable-sized blocks

**Answer: C**

---

# 9.17 Final Revision Checklist

Before moving to the next chapter, make sure you understand:

- [ ] Definition and purpose of segmentation.
- [ ] Code, data, stack and heap segments.
- [ ] Logical address (segment number, offset).
- [ ] Segment table, base and limit.
- [ ] Physical address calculation.
- [ ] Valid and invalid offsets.
- [ ] STBR and STLR.
- [ ] Protection and sharing.
- [ ] Internal vs external fragmentation.
- [ ] Compaction.
- [ ] Advantages and disadvantages.
- [ ] Paging vs segmentation.
- [ ] Segmentation with paging.

---

## Most Important Topics for VITMEE

Give extra attention to these topics during revision:

1. **Address Translation:** Base + Offset.
2. **Segment Table:** Base and Limit.
3. **Address Validity:** Offset < Limit.
4. **Fragmentation:** External fragmentation.
5. **Compaction:** Reducing external fragmentation.
6. **Paging vs Segmentation:** Important differences.
7. **STBR and STLR:** Hardware support.

**End of Chapter 9 – Segmentation**