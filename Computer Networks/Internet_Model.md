# Chapter 2 – Internet Model (TCP/IP Model)
## VITMEE Computer Networks – Study Notes

---

## 1. Introduction to Internet Model

The **Internet Model**, commonly called the **TCP/IP Model**, is a networking architecture used for communication over the Internet.

TCP/IP stands for:
- **TCP:** Transmission Control Protocol
- **IP:** Internet Protocol

It explains how data travels from one device to another over a network.

The traditional TCP/IP model contains **4 layers**.

### Four Layers of TCP/IP Model

From top to bottom:

1. Application Layer
2. Transport Layer
3. Internet Layer
4. Network Access Layer

---

## 2. Application Layer

**Position:** Layer 4 (Topmost layer)

### Definition
The Application Layer provides network services to applications used by people.

### Functions
- Provides network services to applications.
- Supports web browsing.
- Supports email communication.
- Supports file transfer.
- Supports domain name resolution.

### Important Protocols

| Protocol | Full Form / Purpose |
|---|---|
| HTTP | Hypertext Transfer Protocol – Web communication |
| HTTPS | Secure HTTP – Secure web communication |
| FTP | File Transfer Protocol – File transfer |
| SMTP | Simple Mail Transfer Protocol – Sending emails |
| POP3 | Post Office Protocol version 3 – Retrieving emails |
| IMAP | Internet Message Access Protocol – Accessing emails |
| DNS | Domain Name System – Converts domain names into IP addresses |
| DHCP | Dynamic Host Configuration Protocol – Automatic IP configuration |

### Important Exam Points
- HTTP and HTTPS belong to the Application Layer.
- FTP is used for file transfer.
- SMTP is used for sending emails.
- DNS converts domain names into IP addresses.
- DHCP automatically provides network configuration, including IP addresses.

---

## 3. Transport Layer

**Position:** Layer 3

### Definition
The Transport Layer provides communication between processes running on different devices.

### Functions
1. **Segmentation:** Dividing data into smaller units.
2. **Reassembly:** Combining received segments.
3. **Flow Control:** Controlling the rate of data transmission.
4. **Error Control:** Handling transmission errors and loss.
5. **Process-to-Process Delivery:** Using port numbers to identify applications.

### Important Transport Layer Protocols

There are two major transport protocols:

### A. TCP – Transmission Control Protocol

TCP is a **connection-oriented and reliable transport protocol**.

It provides mechanisms to ensure reliable data delivery.

#### Features of TCP
- Connection-oriented.
- Reliable data delivery.
- Acknowledgements.
- Error detection.
- Retransmission of lost data.
- Flow control.
- Ordered delivery.

**Example:** Downloading a file using a TCP-based application.

### B. UDP – User Datagram Protocol

UDP is a **connectionless transport protocol**.

It provides simpler transmission without TCP-style delivery guarantees.

#### Features of UDP
- Connectionless.
- No delivery guarantee.
- No acknowledgement mechanism at the UDP level.
- No retransmission mechanism at the UDP level.
- Low protocol overhead.
- No guarantee of packet ordering.

**Example:** Real-time voice and video communication.

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Acknowledgements | No UDP acknowledgements |
| Retransmission supported | No UDP retransmission |
| Ordered delivery | No ordering guarantee |
| More protocol overhead | Less protocol overhead |
| Generally higher latency | Often lower latency |

### Important Exam Points
- TCP is reliable and connection-oriented.
- UDP is connectionless.
- TCP supports acknowledgements and retransmission.
- UDP does not provide TCP-style reliability.
- TCP and UDP belong to the Transport Layer.

---

## 4. Internet Layer

**Position:** Layer 2

### Definition
The Internet Layer is responsible for delivering packets from the source device to the destination device across interconnected networks.

### Functions
1. Logical addressing.
2. Routing.
3. Packet forwarding.
4. Internetwork communication.

### Important Protocols

| Protocol | Purpose |
|---|---|
| IP | Logical addressing and packet delivery |
| ICMP | Error reporting and diagnostic messages |
| IGMP | IPv4 multicast group management |
| IPsec | Security for IP communication |

### IP Address

An IP address is a logical address used to identify a network interface in an IP network.

**Example of IPv4 address:**

`192.168.1.10`

There are two major IP versions:

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Older IP version | Newer IP version |
| Example: 192.168.1.10 | Example: 2001:db8::1 |

### Important Exam Points
- IP belongs to the Internet Layer.
- Routers operate primarily at the Internet Layer.
- IP provides connectionless, best-effort delivery.
- IPv4 uses 32 bits.
- IPv6 uses 128 bits.
- ICMP is used for error reporting and diagnostics.

---

## 5. Network Access Layer

**Position:** Layer 1 (Bottommost layer)

It is also called the **Network Interface Layer** or **Link Layer**.

### Definition
The Network Access Layer handles the transmission of data over the actual network medium.

### Functions
- Framing.
- Physical addressing (MAC addresses).
- Media access control.
- Transmission over wired or wireless networks.

### Examples of Technologies
- Ethernet.
- Wi-Fi.
- PPP (Point-to-Point Protocol).

### MAC Address

A MAC address is a hardware-level address associated with a network interface.

**Example:**

`00:1A:2B:3C:4D:5E`

### Important Exam Points
- MAC addresses are associated with Network Access / Data Link functionality.
- Switches primarily operate at the Data Link Layer.
- Ethernet and Wi-Fi are associated with Network Access functionality.

---

## 6. Complete TCP/IP Model Comparison Table

| Layer | Main Function | Examples |
|---|---|---|
| Application | Network services for applications | HTTP, FTP, SMTP, DNS |
| Transport | Process-to-process delivery | TCP, UDP |
| Internet | Logical addressing and routing | IP, ICMP |
| Network Access | Framing and network transmission | Ethernet, Wi-Fi |

---

## 7. Data Transmission in TCP/IP Model

Consider an example:

You send a message from your mobile phone to your friend's laptop.

The data passes through all four TCP/IP layers.

### At the Sender's Side

1. **Application Layer:** Creates the data.
2. **Transport Layer:** Divides data into segments or transport units.
3. **Internet Layer:** Adds IP addressing information and creates packets.
4. **Network Access Layer:** Creates frames and transmits them.

### At the Receiver's Side

The reverse process happens:

1. Network Access Layer receives the frame.
2. Internet Layer processes the packet.
3. Transport Layer processes the segment.
4. Application Layer delivers the data to the appropriate application.

### Encapsulation

**Definition:** Encapsulation is the process of adding layer-specific information to data as it moves down the layers at the sender's side.

### Decapsulation

**Definition:** Decapsulation is the process of removing and processing layer-specific information as data moves up the layers at the receiver's side.

**Remember:**
- Sender → Encapsulation.
- Receiver → Decapsulation.

---

## 8. Important VITMEE One-Mark Questions

| Question | Answer |
|---|---|
| How many layers are in the traditional TCP/IP model? | 4 |
| What is the topmost layer? | Application Layer |
| What is the bottommost layer? | Network Access Layer |
| Which protocol provides reliable delivery? | TCP |
| Which protocol is connectionless? | UDP |
| Which protocol is used for web communication? | HTTP |
| Which protocol provides secure web communication? | HTTPS |
| Which protocol is used for sending emails? | SMTP |
| Which protocol is used for domain name resolution? | DNS |
| Which protocol provides automatic IP configuration? | DHCP |
| Which protocol provides logical addressing? | IP |
| Which protocol handles error reporting and diagnostics? | ICMP |
| What is the size of an IPv4 address? | 32 bits |
| What is the size of an IPv6 address? | 128 bits |
| Which layer handles framing and network transmission? | Network Access Layer |

---

## 9. Important Points to Memorize

1. TCP/IP stands for Transmission Control Protocol / Internet Protocol.
2. The traditional TCP/IP model has four layers.
3. Application Layer is the topmost layer.
4. Network Access Layer is the bottommost layer.
5. TCP is connection-oriented and reliable.
6. UDP is connectionless.
7. HTTP and HTTPS are Application Layer protocols.
8. SMTP is used for sending emails.
9. FTP is used for file transfer.
10. DNS converts domain names into IP addresses.
11. DHCP provides automatic network configuration.
12. IP belongs to the Internet Layer.
13. ICMP is used for error reporting and diagnostics.
14. IPv4 uses 32 bits.
15. IPv6 uses 128 bits.
16. MAC addresses are associated with Network Access / Data Link functionality.
17. Encapsulation happens at the sender.
18. Decapsulation happens at the receiver.

---

## 10. Quick Revision – Layer and Protocol Mapping

| Protocol / Technology | TCP/IP Layer |
|---|---|
| HTTP | Application |
| HTTPS | Application |
| FTP | Application |
| SMTP | Application |
| POP3 | Application |
| IMAP | Application |
| DNS | Application |
| DHCP | Application |
| TCP | Transport |
| UDP | Transport |
| IP | Internet |
| ICMP | Internet |
| IGMP | Internet |
| IPsec | Internet |
| Ethernet | Network Access |
| Wi-Fi | Network Access |
| PPP | Network Access |

---

**End of Chapter 2 – Internet Model (Lessons Covered So Far)**

*VITMEE preparation: Focus especially on the four layers, their functions, protocol mapping, TCP vs UDP, IPv4 vs IPv6, and encapsulation vs decapsulation.*