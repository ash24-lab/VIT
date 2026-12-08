# Chapter 3 -- OSI Model

## VITMEE Computer Networks Notes

------------------------------------------------------------------------

## 1. Introduction to the OSI Model

**OSI** stands for **Open Systems Interconnection**.

The OSI model is a reference model developed by the **International
Organization for Standardization (ISO)** to explain how different
computer systems communicate over a network.

It divides network communication into **seven layers**. Each layer
performs specific functions.

### Why do we use the OSI model?

Dividing communication into layers makes networking easier to
understand, design and troubleshoot.

Advantages of layered architecture:

1.  Reduces complexity.
2.  Makes troubleshooting easier.
3.  Allows independent development of layers.
4.  Provides standardization.
5.  Improves compatibility between different systems.

------------------------------------------------------------------------

## 2. The Seven Layers of the OSI Model

The seven layers, from top to bottom, are:

    Layer number Layer name
  -------------- --------------
               7 Application
               6 Presentation
               5 Session
               4 Transport
               3 Network
               2 Data Link
               1 Physical

### Mnemonic to remember the layers

From Layer 1 to Layer 7:

**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.

-   P -- Physical
-   D -- Data Link
-   N -- Network
-   T -- Transport
-   S -- Session
-   P -- Presentation
-   A -- Application

------------------------------------------------------------------------

## 3. Functions of the Seven Layers

### Layer 1 -- Physical Layer

**Main function:** Transmission of raw bits.

The Physical Layer is responsible for transmitting 0s and 1s through a
physical communication medium.

Important functions:

-   Transmits raw bits (0s and 1s).
-   Defines physical transmission characteristics.
-   Defines cables and connectors.
-   Deals with signal transmission.
-   Defines data transmission rates.
-   Handles bit synchronization.

Examples:

-   Ethernet cables.
-   Fiber optic cables.
-   Wireless radio signals.
-   Repeaters and hubs.

**Important exam points:**

-   Data unit: **Bits**
-   Layer: **Layer 1**
-   Main responsibility: **Transmission of raw bits**

### Layer 2 -- Data Link Layer

**Main function:** Node-to-node delivery.

The Data Link Layer transfers data between directly connected devices.

Important functions:

1.  **Framing:** Divides data into frames.
2.  **Physical addressing:** Uses MAC addresses.
3.  **Error detection:** Detects transmission errors.
4.  **Flow control:** Controls the rate of data transmission.
5.  **Access control:** Determines who can use a shared transmission
    medium.

Important terms:

-   Data unit: **Frame**
-   Address: **MAC address**
-   Devices: **Switch and Bridge**
-   Examples of protocols/technologies: **Ethernet and PPP**

**Important exam points:**

-   Data Link Layer = Frames + MAC address.
-   It is Layer 2.

### Layer 3 -- Network Layer

**Main function:** Source-to-destination delivery across networks.

The Network Layer determines how packets travel from one network to
another. It helps data reach its destination through multiple networks
and routers.

Important functions:

1.  **Logical addressing:** Uses IP addresses.
2.  **Routing:** Determines the path for packets.
3.  **Packet forwarding:** Sends packets towards their destination.
4.  **Internetworking:** Connects different networks.

Important terms:

-   Data unit: **Packet**
-   Address: **IP address**
-   Device: **Router**
-   Protocols: **IP and ICMP**

**Important exam points:**

-   Network Layer = Packets + IP address + Routing.
-   It is Layer 3.

### Layer 4 -- Transport Layer

**Main function:** End-to-end delivery.

The Transport Layer provides communication between applications running
on different devices.

Important functions:

1.  **Segmentation:** Divides data into smaller segments.
2.  **Reassembly:** Reconstructs the original data.
3.  **Flow control:** Controls the transmission rate.
4.  **Error control:** Handles delivery errors and recovery where
    supported.
5.  **Process-to-process delivery:** Uses port numbers.

#### TCP and UDP

  TCP                             UDP
  ------------------------------- ---------------------------------------------
  Transmission Control Protocol   User Datagram Protocol
  Connection-oriented             Connectionless
  Reliable delivery               No guaranteed delivery
  Uses acknowledgements           No acknowledgement mechanism built into UDP
  More overhead                   Less overhead
  Example: File transfer          Examples: Live streaming and DNS queries

Remember:

-   **TCP:** Reliable and connection-oriented.
-   **UDP:** Connectionless; delivery is not guaranteed.
-   Both TCP and UDP belong to the **Transport Layer**.

Important terms:

-   TCP data unit: **Segment**
-   UDP data unit: **Datagram**
-   Addressing: **Port numbers**

### Layer 5 -- Session Layer

**Main function:** Establishing, managing and terminating sessions.

A session is a communication interaction between two devices or
applications.

Important functions:

1.  Establishes sessions.
2.  Maintains sessions.
3.  Terminates sessions.
4.  Provides dialog control.
5.  Provides synchronization through checkpoints.

Example:

If a long communication process is interrupted, session synchronization
can help resume from a previously established checkpoint, depending on
the application and implementation.

**Important exam point:** Session Layer = Session establishment,
management and termination.

### Layer 6 -- Presentation Layer

**Main function:** Data translation, encryption and compression.

The Presentation Layer helps ensure that data is represented in a form
the receiving system can understand.

Three important functions:

1.  **Translation:** Converts data into suitable formats.
2.  **Encryption and decryption:** Protects information.
3.  **Compression and decompression:** Reduces and restores data size.

Examples:

-   ASCII and character encoding.
-   JPEG image format.
-   Data encryption.
-   Data compression.

**Important exam point:** Presentation Layer = Translation +
Encryption + Compression.

### Layer 7 -- Application Layer

**Main function:** Providing network services to applications.

This is the topmost layer of the OSI model.

Application-layer protocols are involved when users browse websites,
send emails or transfer files.

Important protocols:

  Protocol   Function
  ---------- -------------------------------
  HTTP       Transfers web pages
  HTTPS      Secure web communication
  FTP        File transfer
  SMTP       Sending emails
  POP3       Retrieving emails
  IMAP       Accessing and managing emails
  DNS        Domain name resolution

**Important exam point:** Application Layer = Network services to
applications.

------------------------------------------------------------------------

## 4. OSI Protocol Data Units (PDU)

**PDU** stands for **Protocol Data Unit**.

It refers to the unit of data handled at a particular layer.

  OSI layer      Data unit (PDU)
  -------------- --------------------------------
  Application    Data
  Presentation   Data
  Session        Data
  Transport      Segment (TCP) / Datagram (UDP)
  Network        Packet
  Data Link      Frame
  Physical       Bits

### Data transformation sequence

As data moves down the OSI layers at the sender:

**Data → Segment/Datagram → Packet → Frame → Bits**

Remember:

-   Upper three layers: Data
-   Transport Layer: Segment (TCP) or Datagram (UDP)
-   Network Layer: Packet
-   Data Link Layer: Frame
-   Physical Layer: Bits

------------------------------------------------------------------------

## 5. Encapsulation and Decapsulation

### Encapsulation

When data travels from the sender's Application Layer down to the
Physical Layer, each layer adds its own control information where
necessary.

This process is called **encapsulation**.

Example of sending the message `HELLO`:

1.  Application Layer: Creates the data.
2.  Transport Layer: Adds transport information, such as a TCP header.
3.  Network Layer: Adds an IP header.
4.  Data Link Layer: Adds a frame header and trailer.
5.  Physical Layer: Transmits bits.

### Decapsulation

At the receiver's end, the reverse process happens.

Each layer processes and removes its corresponding control information
before passing the remaining data to the next higher layer.

This is called **decapsulation**.

### Encapsulation vs Decapsulation

  Encapsulation                   Decapsulation
  ------------------------------- -------------------------------------------
  Happens at the sender side      Happens at the receiver side
  Data moves from top to bottom   Data moves from bottom to top
  Adds control information        Processes and removes control information

------------------------------------------------------------------------

## 6. Addressing in the OSI Model

Three important types of addresses are:

  -----------------------------------------------------------------------
  Address                 OSI layer               Purpose
  ----------------------- ----------------------- -----------------------
  MAC address             Data Link (Layer 2)     Identifies a network
                                                  interface on a local
                                                  link

  IP address              Network (Layer 3)       Identifies a network
                                                  interface for logical
                                                  network communication

  Port number             Transport (Layer 4)     Identifies an
                                                  application/process
                                                  endpoint
  -----------------------------------------------------------------------

### Easy way to remember

-   **MAC → Layer 2**
-   **IP → Layer 3**
-   **Port → Layer 4**

------------------------------------------------------------------------

## 7. Network Devices and Their OSI Layers

  Network device   OSI layer
  ---------------- ------------------------------------
  Hub              Physical (Layer 1)
  Repeater         Physical (Layer 1)
  Bridge           Data Link (Layer 2)
  Switch           Data Link (Layer 2)
  Router           Network (Layer 3)
  Gateway          Can operate across multiple layers

### Important device-layer facts

-   Hub = Layer 1
-   Repeater = Layer 1
-   Bridge = Layer 2
-   Switch = Layer 2
-   Router = Layer 3

------------------------------------------------------------------------

## 8. OSI Model vs TCP/IP Model

Both models explain how computers communicate over networks, but they
have different numbers of layers.

### Number of layers

-   OSI Model: **7 layers**
-   Common four-layer TCP/IP Model: **4 layers**

### Layer mapping

  OSI Model      TCP/IP Model
  -------------- ----------------
  Application    Application
  Presentation   Application
  Session        Application
  Transport      Transport
  Network        Internet
  Data Link      Network Access
  Physical       Network Access

### Important differences

  -----------------------------------------------------------------------
  OSI Model                           TCP/IP Model
  ----------------------------------- -----------------------------------
  7 layers                            4 layers in the common four-layer
                                      model

  Developed by ISO                    Developed through DARPA/DoD
                                      research

  Reference model                     Protocol suite and architectural
                                      model

  Separates Session and Presentation  Includes their functions in the
  layers                              Application layer

  Separates Data Link and Physical    Combines them in the Network Access
  layers                              layer
  -----------------------------------------------------------------------

**Important:** TCP/IP is the practical architecture used for Internet
communication.

------------------------------------------------------------------------

## 9. Important VITMEE Revision Table

  Question                                              Answer
  ----------------------------------------------------- --------------
  How many OSI layers are there?                        7
  What is the topmost layer?                            Application
  What is the bottommost layer?                         Physical
  Which layer is responsible for routing?               Network
  Which layer is responsible for encryption?            Presentation
  Which layer is responsible for sessions?              Session
  Which layer is responsible for framing?               Data Link
  Which layer is responsible for end-to-end delivery?   Transport
  Which layer is responsible for bits?                  Physical
  MAC address belongs to which layer?                   Data Link
  IP address belongs to which layer?                    Network
  Port number belongs to which layer?                   Transport
  TCP belongs to which layer?                           Transport
  UDP belongs to which layer?                           Transport
  HTTP belongs to which layer?                          Application
  What is the PDU of the Network Layer?                 Packet
  What is the PDU of the Data Link Layer?               Frame
  What is the PDU of the Physical Layer?                Bits
  At which layer does a traditional switch operate?     Data Link
  At which layer does a router operate?                 Network

------------------------------------------------------------------------

## 10. Quick Revision -- Must Remember

1.  OSI = Open Systems Interconnection.
2.  OSI was developed by ISO.
3.  OSI has seven layers.
4.  Physical Layer transmits bits.
5.  Data Link Layer handles frames and MAC addressing.
6.  Network Layer handles packets, IP addressing and routing.
7.  Transport Layer handles end-to-end delivery and port numbers.
8.  TCP is connection-oriented and provides reliable delivery.
9.  UDP is connectionless and does not guarantee delivery.
10. Session Layer establishes, manages and terminates sessions.
11. Presentation Layer handles translation, encryption and compression.
12. Application Layer provides network services to applications.
13. Encapsulation adds control information as data moves down the
    layers.
14. Decapsulation processes and removes control information as data
    moves up the layers.
15. Hub and repeater operate at Layer 1.
16. Bridge and traditional switch operate at Layer 2.
17. Router operates at Layer 3.
18. The common TCP/IP model has four layers.

------------------------------------------------------------------------

## 11. Important MCQ Practice Topics

Make sure you can answer questions about:

-   The correct order of the seven OSI layers.
-   The main function of each layer.
-   The PDU of each layer.
-   Which layer uses MAC addresses, IP addresses and port numbers.
-   Which OSI layer uses TCP and UDP.
-   Which layer performs routing.
-   Which layer performs encryption and compression.
-   Which layer handles framing.
-   The OSI layer associated with hubs, switches, bridges and routers.
-   Encapsulation and decapsulation.
-   Differences between OSI and TCP/IP models.

**End of Chapter 3 -- OSI Model**
