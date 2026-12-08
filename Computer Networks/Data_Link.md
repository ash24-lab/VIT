# Chapter 5 – Data Link Layer
## VITMEE Computer Networks – Complete Study Notes

---

## 1. Introduction to Data Link Layer

The **Data Link Layer** is the second layer of the OSI model.

**Definition:** The Data Link Layer is responsible for transferring data between two directly connected devices over a physical link.

### Functions of Data Link Layer

1. **Framing:** Divides a continuous stream of bits into manageable units called frames.
2. **Physical Addressing:** Uses MAC addresses to identify devices on a local network.
3. **Error Control:** Detects and handles transmission errors.
4. **Flow Control:** Prevents a fast sender from overwhelming a slow receiver.
5. **Access Control:** Determines which device can transmit data over a shared medium.

### Important Facts

- OSI layer number: 2
- Data unit: Frame
- Standard MAC address size: 48 bits (6 bytes)
- MAC address is commonly represented in hexadecimal.

Example MAC address:

`00:1A:2B:3C:4D:5E`

---

## 2. Error Detection and Error Correction

During data transmission, bits may become corrupted.

**Error Detection:** Identifies whether transmitted data contains an error.

**Error Correction:** Identifies and corrects corrupted bits, depending on the technique.

### 2.1 Types of Transmission Errors

**1. Single-bit Error**

Only one bit changes during transmission.

Example:

- Sent: `101101`
- Received: `101001`

**2. Burst Error**

Two or more bits in a data unit are affected.

Example:

- Sent: `10110110`
- Received: `10001110`

### 2.2 Parity Check

Parity is a simple error detection technique.

There are two types:

#### A. Even Parity

The total number of 1s must be even.

Example:

Data: `1011001`

Number of 1s = 4.

Since four is already even, the parity bit is `0`.

Transmitted data: `10110010`

#### B. Odd Parity

The total number of 1s must be odd.

For the same data:

Number of 1s = 4.

Add parity bit `1` to make the total odd.

Transmitted data: `10110011`

**Important Points:**

- Even parity makes the total number of 1s even.
- Odd parity makes the total number of 1s odd.
- Parity can detect an odd number of bit errors.
- It cannot detect all even-numbered bit errors.
- Simple parity checking cannot correct errors.

### 2.3 Checksum

Checksum is an error detection technique commonly used in network protocols.

#### Working Procedure

1. Sender divides data into equal-sized binary sections.
2. Adds all sections using 1's complement arithmetic.
3. Takes the 1's complement of the sum.
4. Sends the checksum along with the data.
5. Receiver performs the same calculation to check for errors.

#### Example

Data:

- `1010`
- `1100`

Addition:

```text
  1010
+ 1100
------
 10110
```

Add the carry back:

```text
0110 + 1 = 0111
```

Take 1's complement:

```text
0111 → 1000
```

Checksum = `1000`

**Important Points:**

- Checksum uses 1's complement addition.
- It is used for error detection.
- The receiver checks the result using the received checksum.

### 2.4 Cyclic Redundancy Check (CRC)

CRC is a powerful error detection technique.

It uses **modulo-2 division**, which is performed using XOR operations.

#### XOR Truth Table

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Remember:
- Same bits = 0
- Different bits = 1

#### CRC Working Procedure

Suppose:

- Data = `1101`
- Divisor (Generator) = `1011`

**Step 1:** Find the divisor length.

Divisor contains 4 bits.

**Step 2:** Append zeros to the data.

Number of zeros = Divisor length − 1

= 4 − 1 = 3

```text
Original data = 1101
After appending zeros = 1101000
```

**Step 3:** Divide using XOR-based modulo-2 division.

Remainder = `001`

**Step 4:** Append the remainder to the original data.

```text
Original data = 1101
CRC remainder = 001

Transmitted data = 1101001
```

**Important Points:**

- CRC stands for Cyclic Redundancy Check.
- Uses modulo-2 division.
- Uses XOR operations.
- Uses a generator polynomial.
- Effective at detecting burst errors.
- Used for error detection, not direct error correction.

### 2.5 Hamming Code

Hamming code is an error detection and correction technique.

It can identify the position of a single-bit error and correct it.

#### Parity Bit Positions

Parity bits are placed at positions that are powers of 2.

- Position 1
- Position 2
- Position 4
- Position 8
- Position 16, etc.

Example: Four data bits.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Type | P1 | P2 | D1 | P4 | D2 | D3 | D4 |

Where:
- P = Parity bit
- D = Data bit

#### Formula for Number of Parity Bits

\[
2^r \geq m+r+1
\]

Where:

- `r` = Number of parity bits.
- `m` = Number of data bits.

Example:

If the number of data bits is 4:

\[
2^3 \geq 4+3+1
\]

\[
8 \geq 8
\]

Therefore, 3 parity bits are required.

#### Syndrome

The receiver recalculates parity checks.

The results form a binary number called the **syndrome**.

The syndrome identifies the position of a single-bit error.

Example:

Syndrome = `101`

Binary `101` = Decimal 5.

Therefore, bit position 5 is corrupted.

The receiver can flip that bit to correct the error.

**Important Points:**

- Hamming code can correct single-bit errors.
- Standard Hamming code has minimum Hamming distance 3.
- Extended Hamming code provides SECDED:
  - Single Error Correction.
  - Double Error Detection.

### 2.6 Comparison of Error Detection Techniques

| Technique | Main Purpose |
|---|---|
| Parity Check | Error detection |
| Checksum | Error detection |
| CRC | Error detection |
| Hamming Code | Error correction and detection |

---

## 3. Data Link Control and Protocols

Data Link Control manages communication between two directly connected devices.

Its two major responsibilities are:

1. Flow Control.
2. Error Control.

### 3.1 Flow Control

Flow control prevents a fast sender from overwhelming a slow receiver.

Important techniques:

- Stop-and-Wait.
- Sliding Window.

### 3.2 Error Control

Error control handles transmission problems such as:

- Lost frames.
- Damaged frames.
- Lost acknowledgements.
- Duplicate frames.

A common error-control mechanism is ARQ.

### 3.3 ARQ

ARQ stands for **Automatic Repeat reQuest**.

It is an error-control mechanism in which the receiver requests retransmission when necessary.

Three important ARQ protocols:

1. Stop-and-Wait ARQ.
2. Go-Back-N ARQ.
3. Selective Repeat ARQ.

### Important Terms

**ACK – Acknowledgement**

Indicates successful reception of a frame.

**NAK – Negative Acknowledgement**

Indicates that a frame was received incorrectly or should be retransmitted.

**Timeout**

If the expected acknowledgement does not arrive within a specified time, the sender retransmits the frame.

---

## 4. Stop-and-Wait Protocol

Stop-and-Wait is the simplest flow-control protocol.

The sender sends one frame and waits for an acknowledgement before sending the next frame.

### Working Procedure

1. Sender sends Frame 1.
2. Receiver receives Frame 1.
3. Receiver sends ACK.
4. Sender receives ACK.
5. Sender sends Frame 2.
6. The process continues.

### What Happens if a Frame Is Lost?

1. Sender sends a frame.
2. Receiver does not receive it.
3. Sender waits for an acknowledgement.
4. Timeout occurs.
5. Sender retransmits the frame.

### What Happens if ACK Is Lost?

1. Receiver successfully receives the frame.
2. Receiver sends ACK.
3. ACK gets lost.
4. Sender does not receive ACK.
5. Sender retransmits the frame after timeout.
6. Receiver identifies the duplicate using sequence numbers.

### Sequence Numbers

Stop-and-Wait ARQ commonly uses two sequence numbers:

`0` and `1`

They alternate.

| Frame | Sequence Number |
|---|---|
| First frame | 0 |
| Second frame | 1 |
| Third frame | 0 |
| Fourth frame | 1 |

### Important Characteristics

- Only one frame can be outstanding at a time.
- Sender waits for ACK before sending the next frame.
- Uses timeout and retransmission.
- Uses sequence numbers 0 and 1.
- Simple but inefficient for long-delay networks.

---

## 5. Go-Back-N ARQ

Go-Back-N is a sliding-window protocol.

Unlike Stop-and-Wait, it allows the sender to transmit multiple frames before waiting for acknowledgements.

### Sliding Window

A sliding window is a mechanism that allows multiple frames to be transmitted within a permitted range.

Example:

Window size = 4

The sender can transmit:

`0, 1, 2, 3`

### Working of Go-Back-N

Suppose the sender transmits:

`0, 1, 2, 3, 4`

But Frame 2 is lost.

What happens?

1. Receiver correctly receives Frame 0.
2. Receiver correctly receives Frame 1.
3. Frame 2 is lost.
4. Receiver receives Frame 3, which is out of order.
5. Receiver discards Frame 3 and subsequent out-of-order frames.
6. Sender retransmits Frame 2 and all subsequent outstanding frames.

Example:

Retransmitted frames:

`2, 3, 4`

### Important Characteristics

- Uses sliding window.
- Sender can send multiple frames.
- Receiver window size is 1.
- Receiver accepts only frames in the correct order.
- Out-of-order frames are discarded.
- Uses cumulative acknowledgements.
- Retransmits the missing frame and subsequent outstanding frames.

### Go-Back-N Window Size Formula

If the sequence number field contains `m` bits:

\[
W_s \leq 2^m-1
\]

Where:

- `Ws` = Sender window size.
- `m` = Number of sequence number bits.

Example:

If `m = 3`:

\[
W_s \leq 2^3-1
\]

\[
W_s \leq 8-1=7
\]

Maximum sender window size = 7.

---

## 6. Selective Repeat ARQ

Selective Repeat is another sliding-window protocol.

It retransmits only the frames that are lost or damaged.

### Working of Selective Repeat

Suppose the sender transmits:

`0, 1, 2, 3, 4`

But Frame 2 is lost.

What happens?

1. Receiver correctly receives Frame 0.
2. Receiver correctly receives Frame 1.
3. Frame 2 is lost.
4. Receiver receives Frame 3 and stores it.
5. Receiver receives Frame 4 and stores it.
6. Sender retransmits only Frame 2.
7. Once Frame 2 arrives, receiver can deliver the frames in order.

### Important Characteristics

- Uses sliding window.
- Multiple frames can be transmitted.
- Receiver accepts and buffers out-of-order frames.
- Only lost or damaged frames are retransmitted.
- More efficient than Go-Back-N when errors occur.
- Requires more receiver memory and complexity.

### Selective Repeat Window Size Formula

For an `m`-bit sequence number field:

\[
W_s \leq 2^{m-1}
\]

\[
W_r \leq 2^{m-1}
\]

Where:

- `Ws` = Sender window size.
- `Wr` = Receiver window size.
- `m` = Number of sequence number bits.

Example:

If `m = 3`:

\[
W_s \leq 2^{3-1}=4
\]

\[
W_r \leq 4
\]

Maximum sender window size = 4.

Maximum receiver window size = 4.

---

## 7. Comparison of Stop-and-Wait, Go-Back-N and Selective Repeat

| Feature | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Technique | One frame at a time | Sliding window | Sliding window |
| Sender window | 1 | Multiple | Multiple |
| Receiver window | 1 | 1 | Multiple |
| Out-of-order frames | Not applicable | Discarded | Buffered |
| Retransmission | Lost/error frame | Error frame and subsequent outstanding frames | Only lost/error frames |
| Complexity | Low | Medium | High |
| Efficiency | Low | Better | Generally highest |

### Window Size Formula Comparison

| Protocol | Maximum Window Size |
|---|---|
| Stop-and-Wait | 1 |
| Go-Back-N | \(2^m-1\) |
| Selective Repeat | \(2^{m-1}\) |

Where `m` represents the number of bits used for sequence numbers.

### Example 1: Go-Back-N

Question: A Go-Back-N protocol uses 4-bit sequence numbers. Find the maximum sender window size.

Solution:

\[
W_s=2^m-1
\]

\[
W_s=2^4-1
\]

\[
W_s=16-1=15
\]

Answer = **15**

### Example 2: Selective Repeat

Question: A Selective Repeat protocol uses 4-bit sequence numbers. Find its maximum sender window size.

Solution:

\[
W_s=2^{m-1}
\]

\[
W_s=2^{4-1}
\]

\[
W_s=2^3=8
\]

Answer = **8**

---

## 8. Framing Techniques

Framing divides a continuous stream of bits into manageable frames.

Four common framing techniques:

1. Character Count.
2. Byte Stuffing.
3. Bit Stuffing.
4. Physical-Layer Coding Violations.

### 8.1 Character Count

A field in the frame header indicates the number of bytes in the frame.

### 8.2 Byte Stuffing

Special bytes are inserted into the data to distinguish actual data from frame-control bytes.

If a special flag byte appears inside the data, an escape byte is inserted before it.

### 8.3 Bit Stuffing

In bit-oriented protocols such as HDLC, a 0 is inserted after five consecutive 1s in the transmitted data.

Example:

Original data:

`01111110`

After stuffing:

`011111010`

The inserted 0 prevents the data from being mistaken for a frame delimiter.

### 8.4 Physical-Layer Coding Violations

Certain reserved or invalid signal patterns are used to identify frame boundaries.

---

## 9. HDLC

HDLC stands for **High-Level Data Link Control**.

It is a bit-oriented Data Link Layer protocol.

### Important Features

- Provides framing.
- Supports error control.
- Supports flow control.
- Uses bit stuffing.
- Uses frames.

**Exam Point:** HDLC is a bit-oriented protocol.

---

## 10. PPP

PPP stands for **Point-to-Point Protocol**.

It is used for communication over point-to-point links.

### Important Features

- Operates at the Data Link Layer.
- Provides framing.
- Supports multiple Network Layer protocols.
- Does not provide reliable delivery through Data Link Layer retransmission.

---

## 11. LLC and MAC Sublayers

In IEEE 802 architecture, the Data Link Layer is divided into two sublayers.

### 11.1 LLC – Logical Link Control

Functions:

- Provides an interface to the Network Layer.
- Helps identify Network Layer protocols.
- Supports logical link control functions.

### 11.2 MAC – Media Access Control

Functions:

- Controls access to the transmission medium.
- Handles MAC addressing.
- Helps manage shared-medium access.

### Comparison

| LLC | MAC |
|---|---|
| Logical Link Control | Media Access Control |
| Provides interface to Network Layer | Controls access to transmission medium |
| Helps identify Network Layer protocols | Handles MAC addressing |

---

# 12. Important VITMEE Revision Table

| Question | Answer |
|---|---|
| Data Link Layer number | 2 |
| Data unit | Frame |
| Standard MAC address size | 48 bits |
| Even parity | Total number of 1s is even |
| Odd parity | Total number of 1s is odd |
| Checksum operation | 1's complement addition |
| CRC operation | XOR / Modulo-2 division |
| Hamming code | Error correction |
| ARQ full form | Automatic Repeat reQuest |
| ACK | Acknowledgement |
| NAK | Negative Acknowledgement |
| Stop-and-Wait sequence numbers | 0 and 1 |
| Go-Back-N receiver window | 1 |
| Go-Back-N retransmission | Missing frame and subsequent outstanding frames |
| Selective Repeat | Retransmits only affected frames |
| Go-Back-N maximum window | \(2^m-1\) |
| Selective Repeat maximum window | \(2^{m-1}\) |
| HDLC | Bit-oriented protocol |
| PPP | Point-to-Point Protocol |
| Bit stuffing | Insert 0 after five consecutive 1s |
| IEEE 802 Data Link sublayers | LLC and MAC |

---

# 13. Important Formulas

### Hamming Code

\[
2^r \geq m+r+1
\]

Where:

- `r` = Number of parity bits.
- `m` = Number of data bits.

### Go-Back-N

\[
W_s \leq 2^m-1
\]

### Selective Repeat

\[
W_s \leq 2^{m-1}
\]

\[
W_r \leq 2^{m-1}
\]

### CRC

Number of appended zeros:

\[
\text{Zeros}=\text{Divisor length}-1
\]

---

# 14. Most Important Topics for VITMEE

Give extra attention to these concepts while revising:

1. Functions of Data Link Layer.
2. Single-bit and burst errors.
3. Even and odd parity.
4. Checksum calculation.
5. CRC and XOR division.
6. Hamming code and parity bit formula.
7. Flow control and error control.
8. ARQ protocols.
9. Stop-and-Wait ARQ.
10. Go-Back-N ARQ.
11. Selective Repeat ARQ.
12. Window size calculations.
13. Differences between the three ARQ protocols.
14. Framing techniques.
15. HDLC and PPP.
16. LLC and MAC sublayers.

**Final Revision Advice:** Memorize the comparison tables and formulas, but make sure you understand how CRC, Hamming code and the three ARQ protocols work. These are especially useful for solving concept-based and numerical MCQs.

---

**End of Chapter 5 – Data Link Layer**  
**VITMEE Computer Networks Preparation**