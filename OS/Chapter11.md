# Chapter 11 – Blocking, Buffering, File Descriptors, Directory Structures and I/O Devices

## VITMEE – Operating Systems

---

# 1. Blocking and Non-blocking I/O

## 1.1 What is I/O?

I/O stands for **Input/Output**.

It refers to communication between a computer and external devices or data sources.

Examples:

- Input: Keyboard, mouse, scanner.
- Output: Monitor, printer, speakers.
- Storage: Hard disk, SSD, USB drive.

## 1.2 Blocking I/O

Blocking I/O is an operation in which a process waits until the requested I/O operation completes.

### Working

1. Program requests data.
2. OS starts the I/O operation.
3. Process waits until data becomes available.
4. Once the operation completes, the process continues execution.

### Example

A program requests data from a file and waits until the data is available.

### Important Points

- The process waits for the I/O operation.
- The process cannot continue past the blocking call until it completes.
- Simple to implement.
- Can reduce CPU utilization if the process waits without other useful work.

**Remember:** Blocking does not stop the entire computer. Other ready processes can execute.

## 1.3 Non-blocking I/O

Non-blocking I/O allows a process to continue execution without waiting for an I/O operation to complete.

### Working

1. Program requests data.
2. OS checks whether data is available.
3. If data is unavailable, the operation returns immediately.
4. Program performs other work.
5. It tries again later or uses an appropriate notification mechanism.

### Important Points

- The I/O call returns without waiting for completion.
- Program can perform other tasks.
- Program must handle situations when data is unavailable.
- Useful for applications managing multiple simultaneous connections.

## 1.4 Blocking vs Non-blocking I/O

| Blocking I/O | Non-blocking I/O |
|---|---|
| Process waits | Process does not wait at the call |
| Call returns after completion | Call returns immediately if it cannot proceed |
| Simpler programming model | Requires additional handling |
| Can leave a process waiting | Allows other work to continue |
| Common in simple file-reading operations | Useful in network servers |

## 1.5 Synchronous vs Asynchronous I/O

### Synchronous I/O

The application waits for the I/O operation to complete before proceeding with the next dependent operation.

### Asynchronous I/O

The application initiates an I/O operation and receives notification or completion information later without waiting at the original call.

| Synchronous I/O | Asynchronous I/O |
|---|---|
| Completion is coordinated with the requesting operation | Completion is reported later |
| Often involves waiting | Can continue doing other work |
| Program proceeds after completion | Program handles a completion notification or event |

**Important distinction:**

- Blocking/Non-blocking describes whether a call waits.
- Synchronous/Asynchronous describes how completion is coordinated.

They are related but not interchangeable.

---

# 2. Buffering

## 2.1 What is a Buffer?

A **buffer** is a temporary memory area used to hold data while it is being transferred between two devices or between a device and a program.

### Why is buffering needed?

Different devices operate at different speeds.

For example:

- CPU: Very fast.
- RAM: Fast.
- Hard disk: Comparatively slower.
- Keyboard: Very slow compared with CPU.

A buffer temporarily stores data so that two components can operate at their own speeds.

## 2.2 Types of Buffering

### A. Single Buffering

Only one buffer is used between the producer and consumer.

Example:

A program writes data into one buffer, and the device reads it.

**Limitation:** The buffer must become available before more data can be placed into it.

### B. Double Buffering

Two buffers are used.

While one buffer is being processed, the other can receive new data.

Example:

- Buffer A is being processed.
- Buffer B receives new data.
- When A is finished, the roles can switch.

**Main advantage:** Reduces waiting and improves data-transfer efficiency.

### C. Circular Buffering

Multiple buffer positions are arranged in a circular structure.

After reaching the last position, the system returns to the first available position.

Example:

`[A] → [B] → [C] → [D] → [A]`

**Common uses:** Streaming and continuous data-transfer systems.

## 2.3 Buffering Types – Comparison

| Type | Number of buffers | Main idea |
|---|---|---|
| Single Buffering | 1 | One temporary storage area |
| Double Buffering | 2 | One processes while another receives data |
| Circular Buffering | Multiple positions | Reuses buffer positions circularly |

## 2.4 Buffering vs Caching vs Spooling

### Buffering

Temporarily stores data during data transfer.

Example: Temporary data storage during file transfer.

### Caching

Stores frequently or recently used data so it can be accessed faster in the future.

Example: Keeping frequently accessed file data in memory.

### Spooling

Stores jobs in a queue, usually on secondary storage, so a device can process them one at a time.

Example: Printer queue.

| Buffering | Caching | Spooling |
|---|---|---|
| Handles data transfer | Improves access speed | Queues jobs |
| Temporary storage | Keeps reusable copies | Stores pending jobs |
| Handles speed differences | Reduces repeated access time | Allows shared device use |

**Important exam point:** Printer spooling allows multiple users to submit print jobs even though the printer generally handles one job at a time.

---

# 3. File Descriptors

## 3.1 What is a File Descriptor?

A **File Descriptor (FD)** is a small non-negative integer used by an operating system to identify an opened file or I/O resource within a process.

In simple words, it is a number that a program uses to refer to an opened file.

### Example

Suppose a program opens a file called `student.txt`.

The OS may return the number `3`.

The program uses file descriptor `3` to read from or write to that file.

## 3.2 How Does a File Descriptor Work?

1. Program calls `open("student.txt")`.
2. OS opens the file.
3. OS returns a file descriptor, for example `3`.
4. Program uses `read(3, ...)` to read data.
5. Program uses `close(3)` when finished.

## 3.3 Common File-Related System Calls

| System Call | Purpose |
|---|---|
| `open()` | Opens a file |
| `read()` | Reads data |
| `write()` | Writes data |
| `close()` | Closes a file |
| `lseek()` | Changes the file offset |

## 3.4 Standard File Descriptors

In UNIX/Linux, three standard file descriptors are automatically available to a process.

| FD Number | Name | Default Purpose |
|---|---|---|
| 0 | stdin | Standard Input |
| 1 | stdout | Standard Output |
| 2 | stderr | Standard Error |

### 0 – Standard Input (stdin)

Normally receives input from the keyboard.

### 1 – Standard Output (stdout)

Normally displays regular output on the terminal.

### 2 – Standard Error (stderr)

Normally displays error messages on the terminal.

**Memorize:**

- 0 = Input
- 1 = Output
- 2 = Error

## 3.5 File Descriptor Examples

### Example 1

```bash
ls
```

Displays files and directories in the current directory.

Normally, output goes to standard output (FD 1).

### Example 2

```bash
ls > output.txt
```

Redirects output to `output.txt` instead of the terminal.

### Example 3

```bash
ls nonexistent 2> error.txt
```

Redirects error output to `error.txt`.

**Important:** File descriptors can refer to resources other than ordinary files, such as pipes, sockets and devices.

## 3.6 File Descriptor Table

Each process maintains a file descriptor table.

It maps file descriptor numbers to the corresponding open file descriptions.

An open file description contains:

- Current file offset.
- File status flags.
- Access mode.

Multiple file descriptors can sometimes refer to the same open file description.

### File Descriptor vs Open File Description vs Inode

| Concept | Meaning |
|---|---|
| File Descriptor | Integer handle used by a process |
| Open File Description | Kernel-maintained information about an opened resource |
| Inode | Filesystem structure containing file metadata and references to file data |

---

# 4. File Organization

A file is a named collection of related information stored on secondary storage.

Examples:

- `student.txt`
- `marks.csv`
- `photo.jpg`
- `program.exe`

Two important concepts:

1. File organization – How records/data are arranged within a file.
2. Directory structure – How files and directories are arranged in a filesystem.

## 4.1 Types of File Organization

### A. Sequential File Organization

Records are stored one after another in a sequence.

Example:

| Record Position | Student ID | Name |
|---|---|---|
| 1 | 101 | Arun |
| 2 | 102 | Bala |
| 3 | 103 | Kumar |
| 4 | 104 | Ravi |

To find a particular record, the system may need to examine records sequentially.

**Advantages:**

- Simple to implement.
- Efficient when processing records in order.
- Suitable for batch processing.

**Disadvantages:**

- Searching for a particular record may be slow.
- Inserting or deleting records can be inconvenient.

### B. Direct (Random) File Organization

Records can be accessed directly using a record number, address or calculated location.

Example:

If a file contains 1,000 records and record 500 is required, the system can calculate its location and access it without reading all previous records.

**Advantages:**

- Fast access to specific records.
- Useful for random record retrieval.

**Disadvantages:**

- Requires an appropriate addressing or indexing mechanism.
- More complex than simple sequential organization.

### C. Indexed File Organization

An additional index is maintained to help locate records quickly.

Example:

| Student ID | Record Location |
|---|---|
| 101 | 100 |
| 102 | 200 |
| 103 | 300 |
| 104 | 400 |

To find student 103:

1. Search the index.
2. Find the corresponding record location.
3. Access that record.

**Advantages:**

- Faster searching.
- Supports efficient record retrieval.
- Can support sequential and direct access.

**Disadvantages:**

- Requires additional storage for the index.
- Index must be maintained when records change.

## 4.2 File Organization Comparison

| Sequential | Direct | Indexed |
|---|---|---|
| Records accessed in sequence | Records accessed directly | Uses an index |
| Simple | Requires addressing | Requires index maintenance |
| Good for sequential processing | Good for random access | Good for searching |

---

# 5. File Allocation Methods

Operating systems need to decide how the blocks of a file are stored on secondary storage.

Three important methods:

1. Contiguous Allocation
2. Linked Allocation
3. Indexed Allocation

## 5.1 Contiguous Allocation

All file blocks are stored next to each other.

Example:

`[10] [11] [12] [13] [14]`

**Advantages:**

- Fast sequential access.
- Fast direct access.
- Simple implementation.

**Disadvantages:**

- External fragmentation.
- File growth can be difficult.

## 5.2 Linked Allocation

File blocks can be located anywhere on the disk. Each block contains a pointer to the next block.

Example:

`[5] → [12] → [20] → [8]`

**Advantages:**

- No external fragmentation of file blocks.
- Files can grow easily.

**Disadvantages:**

- Direct access is inefficient.
- Pointer storage creates overhead.

## 5.3 Indexed Allocation

An index block stores the addresses of all the file's data blocks.

Example:

Index block:

`[5, 12, 20, 8]`

These are the addresses of the file's data blocks.

**Advantages:**

- Supports direct access.
- Avoids external fragmentation.

**Disadvantages:**

- Requires extra space for index blocks.
- Large files may require additional indexing mechanisms.

## 5.4 File Allocation Comparison

| Contiguous | Linked | Indexed |
|---|---|---|
| Consecutive blocks | Blocks linked by pointers | Index stores block addresses |
| External fragmentation possible | No external fragmentation | No external fragmentation |
| Direct access efficient | Direct access inefficient | Direct access efficient |
| File growth can be difficult | Easy file growth | Index must accommodate growth |

---

# 6. Directory Structures

## 6.1 What is a Directory?

A directory is a structure used by the operating system to organize and manage files and other directories.

In simple words, a directory is like a folder that contains files and possibly other folders.

## 6.2 Types of Directory Structures

There are five important types.

### A. Single-Level Directory

All files are stored in one directory.

Example:

```text
Root
 ├── file1.txt
 ├── file2.txt
 ├── file3.txt
 └── file4.txt
```

**Advantages:**

- Simple to implement.
- Easy to understand.

**Disadvantages:**

- File-name conflicts.
- Difficult to organize many files.
- Not suitable for multiple users.

### B. Two-Level Directory

Each user has a separate directory under a master directory.

Example:

```text
Master Directory
 ├── User1
 │    ├── file1.txt
 │    └── file2.txt
 │
 └── User2
      ├── file1.txt
      └── file3.txt
```

Both User1 and User2 can have a file called `file1.txt` because they are in different directories.

**Advantages:**

- Better organization.
- Different users can have files with identical names.
- Improved user separation.

**Disadvantages:**

- Limited flexibility for sharing files between users.
- Limited hierarchy within each user's directory in the basic model.

### C. Tree-Structured Directory

Directories can contain files and subdirectories, creating a hierarchical tree.

Example:

```text
Root
 ├── Home
 │    ├── Student
 │    │    ├── notes.txt
 │    │    └── photo.jpg
 │    │
 │    └── Teacher
 │         └── report.pdf
 │
 └── System
      ├── config.txt
      └── settings.ini
```

**Advantages:**

- Easy file organization.
- Supports hierarchical directories.
- Easy navigation using paths.

**Disadvantages:**

- Sharing files across different directory branches is not directly supported by the basic tree model.

### D. Acyclic Graph Directory

Allows sharing of files or directories through links while preventing cycles.

Example:

Two users can access the same shared directory through different paths.

**Advantages:**

- Supports file and directory sharing.
- Avoids unnecessary duplication.
- No cycles are permitted.

**Disadvantages:**

- Requires careful link management.
- Deletion becomes more complicated because shared resources may still be referenced elsewhere.

### E. General Graph Directory

Allows links between directories and may contain cycles.

Example:

Directory A points to B, B points to C, and C points back to A.

This creates a cycle.

**Advantages:**

- Flexible directory sharing.
- Supports complex relationships.

**Disadvantages:**

- Cycles can cause infinite traversal.
- Requires cycle detection or other management techniques.
- Garbage collection may be needed to identify unreachable structures.

## 6.3 Directory Structure Comparison

| Type | Main Feature |
|---|---|
| Single-Level | One directory for all files |
| Two-Level | Separate directory for each user |
| Tree | Hierarchical arrangement |
| Acyclic Graph | Sharing without cycles |
| General Graph | Sharing with possible cycles |

**Remember the order:**

Single-level → Two-level → Tree → Acyclic Graph → General Graph.

## 6.4 Absolute Path and Relative Path

### Absolute Path

Specifies the complete path from the root directory.

Example:

```text
/home/student/notes.txt
```

### Relative Path

Specifies a path starting from the current working directory.

Example:

```text
documents/notes.txt
```

### Important Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory in Unix/Linux |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | User's home directory in common Unix/Linux shells |

Example:

```bash
cd ..
```

Moves to the parent directory.

---

# 7. I/O Devices

## 7.1 What are I/O Devices?

I/O devices are hardware components that allow a computer to receive information, produce output or exchange data with external systems.

Examples:

- Keyboard
- Mouse
- Monitor
- Printer
- Hard disk
- SSD
- USB drive

## 7.2 Classification of I/O Devices

### A. Input Devices

Used to provide data to the computer.

Examples:

- Keyboard
- Mouse
- Scanner
- Microphone
- Webcam

### B. Output Devices

Used to display or produce processed information.

Examples:

- Monitor
- Printer
- Speakers
- Projector

### C. Storage Devices

Used to store data.

Examples:

- HDD
- SSD
- USB flash drive
- Memory card

## 7.3 Block Devices

Block devices transfer data in fixed-size blocks.

Examples:

- Hard disk
- SSD
- USB storage device

**Characteristics:**

- Data is transferred in blocks.
- Usually supports random access.
- Suitable for storing files and large amounts of data.

## 7.4 Character Devices

Character devices transfer data as a stream of characters or bytes.

Examples:

- Keyboard
- Serial port
- Terminal

**Characteristics:**

- Data is transferred sequentially as a stream.
- Usually does not support ordinary random-access block operations.

## 7.5 Block vs Character Devices

| Block Device | Character Device |
|---|---|
| Transfers data in blocks | Transfers data as a stream |
| Usually supports random access | Usually sequential |
| HDD, SSD | Keyboard, serial port |
| Used for storage | Used for character-oriented I/O |

**Important exam point:** Keyboard is a character device, whereas HDD is a block device.

---

# 8. Device Controller and Device Driver

## 8.1 Device Controller

A device controller is a hardware component that manages communication between the computer system and an I/O device.

Example: A disk controller manages communication between the computer and a disk.

### Responsibilities

- Controlling device operations.
- Managing data transfers.
- Reporting device status.
- Communicating with the CPU and memory.

## 8.2 Device Driver

A device driver is software that allows the operating system to communicate with and control a particular hardware device.

Example:

When you connect a printer, the OS uses a printer driver to communicate with it.

## 8.3 Device Controller vs Device Driver

| Device Controller | Device Driver |
|---|---|
| Hardware component | Software component |
| Controls device operations | Communicates with device controller |
| Part of hardware interface | Part of OS software |
| Example: Disk controller | Example: Disk driver |

**Remember:**

- Controller = Hardware
- Driver = Software

---

# 9. I/O Techniques

There are three important techniques for performing I/O operations.

## 9.1 Programmed I/O (Polling)

In programmed I/O, the CPU repeatedly checks the device status to determine whether the device is ready.

This repeated checking is called **polling**.

### Working

1. CPU sends an I/O request.
2. CPU checks whether the device is ready.
3. If it is not ready, CPU checks again.
4. Once ready, data transfer takes place.

**Disadvantage:** CPU time is wasted repeatedly checking device status.

## 9.2 Interrupt-Driven I/O

Instead of continuously checking the device, the CPU performs other work.

When the device is ready or needs attention, it generates an interrupt.

The CPU then executes an Interrupt Service Routine (ISR).

### Working

1. CPU sends an I/O request.
2. CPU continues executing other instructions.
3. Device generates an interrupt when it needs attention.
4. CPU handles the interrupt.
5. System resumes normal execution.

**Main advantage:** CPU does not need to continuously poll the device.

## 9.3 Direct Memory Access (DMA)

DMA stands for **Direct Memory Access**.

DMA allows an I/O device to transfer data directly to or from main memory with minimal CPU involvement.

### Working

1. CPU configures the DMA controller with transfer details.
2. DMA controller manages data transfer.
3. Data moves between the device and memory.
4. DMA controller interrupts the CPU when the transfer completes.

**Main advantage:** Reduces CPU involvement in bulk data transfers.

## 9.4 Comparison of I/O Techniques

| Programmed I/O | Interrupt-Driven I/O | DMA |
|---|---|---|
| CPU repeatedly checks device | Device generates interrupt | DMA controller manages transfer |
| Uses polling | Uses interrupts | Uses DMA |
| CPU involvement is high | CPU involvement is reduced | Minimal CPU involvement in data movement |
| Less efficient for waiting | Better than continuous polling | Efficient for large data transfers |

**Must Memorize:**

- Polling → CPU repeatedly checks.
- Interrupt → Device notifies CPU.
- DMA → Data transfers directly between device and memory.

---

# 10. Important Additional I/O Concepts

## 10.1 Interrupt

An interrupt is a signal that causes the CPU to temporarily suspend its current execution and handle an event.

Examples:

- Keyboard input.
- Disk operation completion.
- Timer interrupt.
- Network activity.

After handling the interrupt, the CPU can resume the interrupted execution.

## 10.2 Interrupt Service Routine (ISR)

An ISR is a special routine executed by the CPU to handle a particular interrupt.

Example:

When a keyboard interrupt occurs, the appropriate interrupt-handling routine processes the event.

## 10.3 I/O Scheduling

When multiple I/O requests are waiting for a storage device, the OS may decide the order in which they are serviced.

Important disk scheduling algorithms:

| Algorithm | Main Idea |
|---|---|
| FCFS | Handles requests in arrival order |
| SSTF | Selects the request closest to the current head position |
| SCAN | Disk head moves in one direction servicing requests, then reverses |
| C-SCAN | Services requests in one direction and returns to the beginning |
| LOOK | Similar to SCAN, but reverses at the last pending request |
| C-LOOK | Similar to C-SCAN, but jumps between the extreme pending requests |

---

# 11. Important Comparisons for VITMEE

## 11.1 Blocking vs Non-blocking I/O

- Blocking: Process waits for the operation.
- Non-blocking: Call returns without waiting for completion.

## 11.2 Buffering vs Caching vs Spooling

- Buffering: Temporary storage during data transfer.
- Caching: Stores reusable data for faster access.
- Spooling: Queues jobs for a device.

## 11.3 File Descriptor Numbers

- 0 = stdin
- 1 = stdout
- 2 = stderr

## 11.4 File Allocation Methods

- Contiguous: Consecutive blocks.
- Linked: Blocks connected by pointers.
- Indexed: Index block stores addresses.

## 11.5 Directory Structures

- Single-level: One directory.
- Two-level: Separate directories for users.
- Tree: Hierarchical structure.
- Acyclic graph: Sharing without cycles.
- General graph: Sharing with possible cycles.

## 11.6 Block vs Character Devices

- Block: Transfers data in fixed-size blocks.
- Character: Transfers data as a stream.

## 11.7 Device Controller vs Device Driver

- Controller: Hardware.
- Driver: Software.

## 11.8 I/O Techniques

- Polling: CPU repeatedly checks.
- Interrupt-driven: Device notifies CPU.
- DMA: Direct device-memory data transfer.

---

# 12. Quick Revision – One-Line Facts

1. Blocking I/O makes the calling process or thread wait for completion.
2. Non-blocking I/O returns without waiting when the operation cannot proceed immediately.
3. A buffer is temporary memory used during data transfer.
4. Single buffering uses one buffer.
5. Double buffering uses two buffers.
6. Circular buffering uses multiple reusable buffer positions.
7. Caching improves access speed.
8. Spooling queues jobs for a device.
9. A file descriptor is a non-negative integer identifying an opened resource.
10. Standard input has FD 0.
11. Standard output has FD 1.
12. Standard error has FD 2.
13. `open()` opens a file.
14. `read()` reads data.
15. `write()` writes data.
16. `close()` closes a file descriptor.
17. `lseek()` changes the file offset.
18. Sequential organization accesses records in sequence.
19. Direct organization allows direct record access.
20. Indexed organization uses an index.
21. Contiguous allocation stores consecutive blocks.
22. Linked allocation connects blocks using pointers.
23. Indexed allocation uses an index block.
24. Single-level directory stores all files in one directory.
25. Two-level directory provides separate directories for users.
26. Tree directory supports hierarchical organization.
27. Acyclic graph directory allows sharing without cycles.
28. General graph directory can contain cycles.
29. An absolute path starts from the root directory.
30. A relative path starts from the current working directory.
31. A block device transfers data in blocks.
32. A character device transfers data as a stream.
33. Device controller is hardware.
34. Device driver is software.
35. Polling repeatedly checks device status.
36. Interrupt-driven I/O uses device-generated interrupts.
37. DMA stands for Direct Memory Access.
38. DMA reduces CPU involvement in bulk data transfer.
39. ISR stands for Interrupt Service Routine.
40. SSTF stands for Shortest Seek Time First.

---

# 13. Important Topics to Prioritize for VITMEE

Revise these especially carefully:

1. Blocking vs Non-blocking I/O.
2. Synchronous vs Asynchronous I/O.
3. Single, Double and Circular Buffering.
4. Buffering vs Caching vs Spooling.
5. File Descriptors (0, 1, 2).
6. File-related system calls.
7. Sequential, Direct and Indexed File Organization.
8. Contiguous, Linked and Indexed Allocation.
9. Five Directory Structures.
10. Absolute Path vs Relative Path.
11. Block Devices vs Character Devices.
12. Device Controller vs Device Driver.
13. Programmed I/O vs Interrupt-Driven I/O vs DMA.
14. Interrupts and ISR.
15. Disk Scheduling Algorithms.

---

**End of Chapter 11 – Operating Systems**

**VITMEE Preparation: Complete Revision Notes**