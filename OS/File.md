# Chapter 10 – File Organization and File Systems
## VITMEE Computer Science – Operating Systems

---

# 1. What is a File?

A **file** is a named collection of related information stored on a secondary storage device.

Examples:
- `notes.txt` – Text file
- `photo.jpg` – Image file
- `song.mp3` – Audio file
- `program.exe` – Executable file
- `report.pdf` – Document file

### Why do we need files?

RAM is temporary storage. Its contents are generally lost when the computer is switched off.

Files allow us to store information permanently on:
- Hard Disk Drives (HDD)
- Solid State Drives (SSD)
- USB flash drives
- Memory cards

### Important Terminology

| Term | Meaning |
|---|---|
| File | Collection of related data |
| Filename | Name given to a file |
| Extension | Indicates the file type |
| Directory | Container used to organize files |
| Metadata | Information describing a file |
| File system | Method used by an OS to organize and manage files |

Example: `student.txt`

- `student` = Filename
- `.txt` = Extension
- Text document = File type

**Exam Point:** A file system provides a way to store, organize, retrieve and manage files on storage devices.

---

# 2. File Attributes

File attributes are the properties or information associated with a file.

The operating system maintains these attributes to manage files.

| Attribute | Explanation |
|---|---|
| Name | Human-readable filename |
| Identifier | Unique internal identification |
| Type | Type of file |
| Location | Where the file is stored |
| Size | Size of the file |
| Protection | Access permissions |
| Time and date | Creation, modification and access times |
| Owner | User who owns the file |

**Important:** File attributes are metadata. They describe a file rather than being the actual contents of the file.

---

# 3. File Operations

An operating system provides several operations to work with files.

| Operation | Purpose |
|---|---|
| Create | Creates a new file |
| Open | Opens a file |
| Read | Retrieves data from a file |
| Write | Stores data in a file |
| Append | Adds data at the end |
| Seek | Moves the file pointer |
| Close | Closes an opened file |
| Delete | Removes a file |
| Truncate | Removes file contents but retains the file |
| Rename | Changes the filename |

### Important Differences

**Delete vs Truncate**

- Delete: Removes the file itself from the file system.
- Truncate: Removes the contents but keeps the file.

**Read vs Write vs Append**

- Read: Gets existing data.
- Write: Stores data, potentially replacing existing contents depending on the operation.
- Append: Adds data at the end of existing contents.

---

# 4. File Access Methods

File access methods describe how data inside a file is accessed.

There are three major methods:

1. Sequential Access
2. Direct Access (Random Access)
3. Indexed Access

## 4.1 Sequential Access

In sequential access, records are accessed one after another in order.

Example:

`A → B → C → D → E`

To reach record D, you generally pass through A, B and C.

**Advantages:**
- Simple to implement.
- Suitable for processing data in order.
- Useful for log files and sequential processing.

**Disadvantages:**
- Accessing a specific record can be slow.
- You may need to pass through preceding records.

## 4.2 Direct Access (Random Access)

In direct access, any record can be accessed directly without reading all previous records.

Example:

A file contains 100 records. You want record number 75.

With direct access, you can go directly to record 75.

**Advantages:**
- Fast access to specific records.
- Useful for databases.
- Records can be accessed in different orders.

**Disadvantages:**
- Requires support for locating records.
- More complex than simple sequential access.

## 4.3 Indexed Access

Indexed access uses an additional data structure called an **index** to locate records.

The index stores keys and pointers to corresponding records.

Example:

| Student ID | Record location |
|---|---|
| 101 | Block 5 |
| 102 | Block 8 |
| 103 | Block 12 |
| 104 | Block 20 |

**Advantages:**
- Efficient record searching.
- Supports faster access to specific records.
- Useful for large files and databases.

**Disadvantages:**
- Additional storage is required for the index.
- Index maintenance creates overhead.

### Comparison of File Access Methods

| Feature | Sequential | Direct | Indexed |
|---|---|---|---|
| Access | One after another | Direct location | Through index |
| Speed for specific records | Can be slow | Fast | Fast |
| Extra index required | No | Not necessarily | Yes |
| Complexity | Simple | Moderate | Higher |
| Typical use | Logs | Database files | Large indexed files |

**Important:** Indexed access uses an index to locate records. Direct access does not necessarily require an index.

---

# 5. File Allocation Methods

File allocation describes how disk blocks are assigned to a file.

A hard disk or SSD is divided into units called **blocks** for storage management.

There are three major file allocation methods:

1. Contiguous Allocation
2. Linked Allocation
3. Indexed Allocation

## 5.1 Contiguous Allocation

In contiguous allocation, all blocks belonging to a file are stored next to each