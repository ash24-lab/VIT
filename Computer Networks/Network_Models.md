# Chapter 1 – Network Models (Introduction)
## VITMEE Computer Networks – Study Notes

---

## 1. What is a Computer Network?

A **computer network** is a collection of two or more computers or devices connected together to share information and resources.

### Examples
- Laptop connected to a printer.
- Mobile phone connected to Wi-Fi.
- Computers sharing files in an office.
- Devices communicating through the Internet.

## 2. Why Do We Need Computer Networks?

The main purposes of computer networks are:

| Purpose | Explanation |
|---|---|
| Resource sharing | Sharing printers, storage devices, etc. |
| File sharing | Transferring files between computers. |
| Communication | Email, messaging and video calls. |
| Information sharing | Accessing websites and databases. |
| Remote access | Accessing another computer over a network. |

**Important exam point:** Resource sharing is one of the primary purposes of computer networks.

---

## 3. What is a Network Model?

A **network model** is a structured framework that divides network communication into different layers, with each layer performing specific functions.

### Why Do We Divide Networking into Layers?

Without dividing networking into layers, developing and maintaining a network would be complicated.

Layered architecture makes network communication easier to design, understand and maintain.

### Advantages of Layered Architecture

1. Reduces complexity.
2. Makes troubleshooting easier.
3. Allows independent development of layers.
4. Provides standardization.
5. Improves compatibility between different systems.

**Important exam point:** A network model divides communication into smaller layers to simplify network design and implementation.

---

## 4. What is a Protocol?

A **protocol** is a set of rules that governs communication between devices in a network.

Protocols define:
- What type of data is transmitted.
- How data is transmitted.
- When data is transmitted.
- How errors are handled.

### Examples of Network Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Transfers web pages. |
| HTTPS | Provides secure web communication. |
| FTP | Transfers files. |
| TCP | Provides reliable data delivery. |
| IP | Provides addressing and packet delivery. |
| SMTP | Sends emails. |
| DNS | Converts domain names into IP addresses. |

**Remember:** Protocol = Rules of communication.

---

## 5. Protocol vs Service vs Interface

These are three important concepts in layered network architecture.

### A. Protocol

A protocol is a set of rules followed by corresponding layers on different devices to communicate.

### B. Service

A service is the function or facility that one layer provides to the layer above it.

### C. Interface

An interface is the boundary through which adjacent layers interact and access services.

### Comparison

| Protocol | Service | Interface |
|---|---|---|
| Rules of communication. | Function provided by a layer. | Boundary between adjacent layers. |
| Between peer layers. | Provided to the upper layer. | Between adjacent layers. |

### Simple Example – Restaurant

- **Service:** The restaurant provides food.
- **Interface:** The waiter is the point of interaction.
- **Protocol:** Rules followed while ordering and serving food.

---

## 6. What are Peer Layers?

**Peer layers** are corresponding layers in two different devices.

For example:

Imagine Computer A and Computer B both have five network layers.

The Transport Layer in Computer A communicates logically with the Transport Layer in Computer B.

These corresponding layers are called peer layers.

### Important Difference

- Same-level layers on different devices = Peer layers.
- Adjacent layers within the same device = Communicate through interfaces.

---

## 7. Important VITMEE Revision Points

1. A computer network connects devices to share information and resources.
2. A network model divides communication into different layers.
3. Each layer performs specific functions.
4. Protocol means rules of communication.
5. Service means facilities provided by a layer to the layer above it.
6. Interface connects adjacent layers.
7. Peer layers are corresponding layers on different devices.
8. Layered architecture reduces complexity.
9. Layered architecture simplifies troubleshooting.
10. Protocols ensure that devices follow common communication rules.

---

## 8. Important Definitions – Quick Revision

| Term | Definition |
|---|---|
| Computer Network | A collection of connected devices that share information and resources. |
| Network Model | A framework that divides network communication into layers. |
| Protocol | A set of rules governing network communication. |
| Service | A function provided by one layer to the layer above it. |
| Interface | A boundary through which adjacent layers interact. |
| Peer Layers | Corresponding layers on different devices. |
| Layered Architecture | An approach that divides network communication into smaller functional layers. |

---

## 9. VITMEE Quick MCQ Revision

**Q1. What is a computer network?**

Answer: A collection of connected devices that share resources.

**Q2. What is the main purpose of a network model?**

Answer: To divide communication into manageable layers.

**Q3. What is a protocol?**

Answer: A set of rules governing communication.

**Q4. What is an interface in layered architecture?**

Answer: A boundary through which adjacent layers interact.

**Q5. What are peer layers?**

Answer: Corresponding layers on different devices.

---

## 10. Most Important Topics to Memorize

For quick revision before VITMEE, concentrate on:

- Definition of Computer Network.
- Definition of Network Model.
- Advantages of Layered Architecture.
- Definition of Protocol.
- Protocol vs Service vs Interface.
- Peer Layers.

**End of Chapter 1 – Network Models (Introduction)**

**Next Chapter:** Chapter 2 – Internet Model (TCP/IP Model)