# Chapter 6 – Network Layer
## VITMEE Computer Networks Notes

---

## 1. Introduction to Network Layer

### What is the Network Layer?

The Network Layer is the **third layer of the OSI model**. It is responsible for delivering packets from the source device to the destination device across different networks.

For example, when a person in Chennai sends data to someone in Delhi, the Network Layer helps deliver the data through multiple networks and routers.

### Main Functions of Network Layer

| Function | Explanation |
|---|---|
| Logical Addressing | Uses IP addresses to identify devices. |
| Routing | Determines the best path for packets. |
| Forwarding | Sends packets to the next destination. |
| Internetworking | Connects different networks. |
| Fragmentation | Divides packets when required by network MTU in IPv4. |

**Important:** The Network Layer mainly deals with logical addressing and routing.

### What is a Packet?

Data is divided into smaller units before transmission.

At the Network Layer, the data unit is called a **Packet**.

### Data Units of OSI Layers

| OSI Layer | Data Unit |
|---|---|
| Application Layer | Data |
| Presentation Layer | Data |
| Session Layer | Data |
| Transport Layer | Segment (TCP) / Datagram (UDP) |
| Network Layer | Packet |
| Data Link Layer | Frame |
| Physical Layer | Bits |

**Exam Point:** The PDU (Protocol Data Unit) of the Network Layer is called a Packet.

---

## 2. Internetworking

### What is Internetworking?

Internetworking is the process of connecting two or more different computer networks so that they can communicate and exchange data.

Example:

A college may have:
- Computer Lab Network
- Library Network
- Administration Network

Connecting these separate networks allows computers in all three networks to communicate.

### What is an Internetwork?

An internetwork is a collection of interconnected networks that communicate using common networking protocols.

**Example:** The Internet is the biggest example of an internetwork.

### Why is Internetworking Needed?

1. To connect different networks.
2. To share resources between networks.
3. To enable communication between geographically separated devices.
4. To allow different organizations to communicate.
5. To provide access to the Internet.

### Devices Used in Internetworking

**Router:**

A router connects different networks and forwards packets between them.

Example:

- Network A = 192.168.1.0/24
- Network B = 192.168.2.0/24

A router can connect these two networks and forward packets between them.

**Gateway:**

A gateway is a device or system that connects networks, sometimes performing protocol translation.

### Important Terminology

| Term | Meaning |
|---|---|
| LAN | Local Area Network |
| WAN | Wide Area Network |
| Internetwork | Connected collection of networks |
| Router | Device that connects networks and forwards packets |
| Gateway | Device or system that connects networks, sometimes performing protocol translation |

**Exam Point:** The Internet is an example of an internetwork.

---

## 3. Routing

### What is Routing?

Routing is the process of selecting the best path for packets to travel from a source network to a destination network.

A packet may have multiple possible paths to reach its destination. Routing determines a suitable path.

### What is a Router?

A router is a networking device that forwards packets between different networks based on destination IP addresses and routing information.

### What is a Routing Table?

A routing table is a table maintained by a router that contains information about available destinations and how to reach them.

Example:

| Destination Network | Next Hop |
|---|---|
| 192.168.1.0/24 | Direct |
| 192.168.2.0/24 | Router A |
| 192.168.3.0/24 | Router B |

- Destination Network: Where the packet needs to go.
- Next Hop: The next router or destination to which the packet should be sent.

**Exam Point:** Routers use routing tables to make forwarding decisions.

### Routing vs Forwarding

| Routing | Forwarding |
|---|---|
| Finds the best path | Sends packets to the next hop |
| Builds or updates routing information | Uses the forwarding table |
| Network-wide path decision | Local router operation |
| Control-plane function | Data-plane function |

**Easy way to remember:**
- Routing = Deciding the road.
- Forwarding = Moving the packet to the next step.

---

## 4. Types of Routing

Routing can be broadly classified into two types:

1. Static Routing
2. Dynamic Routing

### 4.1 Static Routing

In static routing, the network administrator manually configures the routes in the router.

Example:

An administrator manually tells a router:

"To reach Network B, send packets through Router 2."

**Advantages:**
- Simple for small networks.
- No routing-update traffic.
- Predictable routing.

**Disadvantages:**
- Manual configuration is required.
- Difficult to manage large networks.
- Routes do not automatically adapt to network failures.

### 4.2 Dynamic Routing

In dynamic routing, routers automatically learn routes and update their routing information using routing protocols.

Example:

If one network path fails, routers can learn about another available path and update their routing tables.

**Advantages:**
- Automatically adapts to network changes.
- Suitable for large networks.
- Reduces manual configuration.

**Disadvantages:**
- Requires more processing and memory.
- Routing updates consume network resources.
- More complex to configure.

### Static Routing vs Dynamic Routing

| Static Routing | Dynamic Routing |
|---|---|
| Manually configured | Automatically learned |
| No automatic adaptation | Can adapt to topology changes |
| Suitable for small/simple networks | Suitable for larger networks |
| Less routing overhead | More routing overhead |

---

## 5. Unicast Routing

### What is Unicast?

Uni = One.

Unicast means **one-to-one communication**.

Unicast routing is the process of forwarding packets from one source to one specific destination.

### Example

Sending a WhatsApp message to one friend or sending a file to one computer.

### Characteristics of Unicast Routing

1. One source communicates with one destination.
2. Each packet is directed towards a specific destination IP address.
3. Routers use routing tables to forward packets.
4. Commonly used for web browsing, email and file downloads.

### Important Unicast Routing Protocols

| Protocol | Full Form / Purpose |
|---|---|
| RIP | Routing Information Protocol |
| OSPF | Open Shortest Path First |
| BGP | Border Gateway Protocol |
| IS-IS | Intermediate System to Intermediate System |

### 5.1 RIP – Routing Information Protocol

RIP is a **Distance Vector Routing Protocol**.

It uses **Hop Count** as its routing metric.

#### What is Hop Count?

Hop count is the number of routers a packet passes through to reach its destination.

Example:

- Path A has 2 router hops.
- Path B has 4 router hops.

RIP prefers Path A because it has fewer hops.

#### Important RIP Facts

- Uses hop count.
- Maximum usable hop count is 15.
- Hop count 16 means unreachable.
- Uses distance-vector routing.

**Remember: RIP = Distance Vector + Hop Count.**

### 5.2 OSPF – Open Shortest Path First

OSPF is a **Link State Routing Protocol**.

It uses link cost to determine the shortest/best path.

#### Important OSPF Facts

- Uses link-state routing.
- Uses Dijkstra's shortest path algorithm.
- Suitable for large enterprise networks.
- Commonly uses cost as its routing metric.

**Remember: OSPF = Link State + Dijkstra's Algorithm.**

### 5.3 BGP – Border Gateway Protocol

BGP is used to exchange routing information between different **Autonomous Systems (AS)**.

#### What is an Autonomous System?

An Autonomous System is a group of IP networks and routers managed by a single organization or administrative authority under a common routing policy.

Example:

Different Internet Service Providers (ISPs) operate their own Autonomous Systems.

BGP helps exchange routing information between them.

#### Important BGP Facts

- BGP is a Path Vector Routing Protocol.
- It is used for inter-domain routing.
- It is the main routing protocol used between Autonomous Systems on the Internet.

**Remember: BGP = Path Vector + Between Autonomous Systems.**

### RIP vs OSPF vs BGP

| Feature | RIP | OSPF | BGP |
|---|---|---|---|
| Type | Distance Vector | Link State | Path Vector |
| Metric / Selection | Hop Count | Cost | Path Attributes |
| Algorithm | Bellman-Ford family | Dijkstra | Path-vector decision process |
| Usage | Routing within an AS | Routing within an AS | Routing between ASes |

**Very Important for VITMEE:**

- RIP → Distance Vector
- OSPF → Link State
- BGP → Path Vector

---

## 6. Multicast Routing

### What is Multicast?

Multi = Many.

Multicast means **one-to-many communication to a selected group of receivers**.

Multicast routing is the process of delivering packets from one source to multiple receivers that belong to a particular multicast group.

### Example

A teacher conducts an online class with 100 students.

The teacher wants to send the same live video stream to all 100 students who have joined the class.

Multicast can distribute the data through shared network paths.

### What is a Multicast Group?

A multicast group is a collection of devices that want to receive the same multicast data.

Devices can join or leave the group.

Example:

- Student A joins a live lecture.
- Student B joins a live lecture.
- Student C joins a live lecture.

All three devices become members of the multicast group.

### Characteristics of Multicast Routing

1. One source sends data to multiple selected receivers.
2. Receivers must join a multicast group.
3. Routers can replicate packets where paths branch.
4. Reduces unnecessary duplicate traffic compared with separate unicast transmissions to each receiver.

### What is a Multicast Tree?

A multicast tree is a distribution structure that connects a source to multiple receivers.

Instead of sending separate copies along every path from the source, the network can distribute packets through shared branches.

#### Types of Multicast Distribution Trees

**1. Source-Based Tree**

- A separate tree is constructed for each source.
- The source is the root of the tree.
- Often called a shortest-path tree.

**2. Shared Tree**

- Multiple sources can use a common distribution tree.
- The tree is typically rooted at a central router called a Rendezvous Point (RP) in protocols such as PIM-SM.

For VITMEE, understand the basic difference rather than going deeply into tree algorithms.

### Important Multicast Protocols

| Protocol | Purpose |
|---|---|
| IGMP | Manages IPv4 multicast group membership between hosts and local routers |
| PIM | Protocol Independent Multicast; supports multicast routing |
| DVMRP | Distance Vector Multicast Routing Protocol |
| MOSPF | Multicast extensions to OSPF |

### 6.1 IGMP – Internet Group Management Protocol

IGMP is used in IPv4 networks to manage multicast group membership.

It allows hosts to inform nearby routers about joining or leaving multicast groups.

Example:

When your device wants to receive a multicast stream, it can join the relevant multicast group using IGMP.

**Remember: IGMP = Multicast Group Membership Management.**

### 6.2 PIM – Protocol Independent Multicast

PIM is a multicast routing protocol.

It is called protocol independent because it can use routing information provided by different unicast routing protocols.

#### Types of PIM

1. PIM-DM – Dense Mode.
2. PIM-SM – Sparse Mode.

### PIM-DM vs PIM-SM

| PIM-DM | PIM-SM |
|---|---|
| Assumes receivers are densely distributed | Assumes receivers are sparsely distributed |
| Initially floods multicast traffic, then prunes unwanted branches | Uses explicit joining of multicast distribution paths |
| Flood-and-prune approach | Join-based approach |

---

## 7. Types of Network Communication

There are three major types of network communication:

1. Unicast
2. Multicast
3. Broadcast

### 7.1 Unicast

One sender → One receiver.

Example: Sending a file to one computer.

### 7.2 Multicast

One sender → Selected group of receivers.

Example: Multicast live video streaming.

### 7.3 Broadcast

One sender → All devices in the broadcast domain.

Example: IPv4 ARP request.

### Unicast vs Multicast vs Broadcast

| Feature | Unicast | Multicast | Broadcast |
|---|---|---|---|
| Communication | One-to-one | One-to-many selected group | One-to-all |
| Receivers | One | Multiple selected | All in broadcast domain |
| Group membership | Not required | Required | Not required |
| IPv4 address type | Unicast address | Class D addresses | Broadcast address |
| Example | Web browsing | Live multicast stream | ARP request |

### Important IPv4 Multicast Address Range

**224.0.0.0 to 239.255.255.255**

This is the Class D address range.

### Traditional IPv4 Address Classes

| Class | Address Range | Purpose |
|---|---|---|
| Class A | 1.0.0.0 – 126.255.255.255 | Traditionally unicast |
| Class B | 128.0.0.0 – 191.255.255.255 | Traditionally unicast |
| Class C | 192.0.0.0 – 223.255.255.255 | Traditionally unicast |
| Class D | 224.0.0.0 – 239.255.255.255 | Multicast |
| Class E | 240.0.0.0 – 255.255.255.255 | Experimental / Reserved |

**Important Note:** Classful addressing is historical. Modern IP networks use CIDR (Classless Inter-Domain Routing).

---

## 8. Unicast Routing vs Multicast Routing

| Unicast Routing | Multicast Routing |
|---|---|
| One source to one destination | One source to multiple group members |
| Uses unicast destination IP | Uses multicast destination IP |
| No multicast group membership needed | Multicast group membership is needed |
| Commonly uses RIP, OSPF, BGP | Commonly uses PIM, DVMRP |
| Individual destination delivery | Group-based delivery |

---

## 9. Important VITMEE Revision Questions

| Question | Answer |
|---|---|
| Which OSI layer handles routing? | Network Layer |
| What is the PDU of Network Layer? | Packet |
| Which device connects different networks? | Router |
| What is internetworking? | Connecting multiple networks |
| What is routing? | Selecting the best path |
| What is forwarding? | Sending packets to the next hop |
| Which protocol uses hop count? | RIP |
| Which protocol uses Dijkstra's algorithm? | OSPF |
| Which protocol uses path-vector routing? | BGP |
| What is BGP used for? | Inter-domain routing |
| What is unicast? | One-to-one |
| What is multicast? | One-to-many selected group |
| What is broadcast? | One-to-all in a broadcast domain |
| What is the IPv4 multicast range? | 224.0.0.0 – 239.255.255.255 |
| Which protocol manages IPv4 multicast membership? | IGMP |
| Which protocol supports multicast routing? | PIM |
| What is the full form of RIP? | Routing Information Protocol |
| What is the full form of OSPF? | Open Shortest Path First |
| What is the full form of BGP? | Border Gateway Protocol |
| What is the full form of IGMP? | Internet Group Management Protocol |
| What is the full form of PIM? | Protocol Independent Multicast |
| What is the full form of DVMRP? | Distance Vector Multicast Routing Protocol |
| What is the full form of IS-IS? | Intermediate System to Intermediate System |

---

## 10. Important Points to Memorise Before VITMEE

1. Network Layer is the third layer of the OSI model.
2. The Network Layer PDU is Packet.
3. Routers connect different networks.
4. Internetworking means connecting multiple networks.
5. Routing means selecting the best path.
6. Forwarding means sending packets to the next hop.
7. Static routing requires manual configuration.
8. Dynamic routing automatically learns and updates routes.
9. RIP is a Distance Vector routing protocol.
10. RIP uses Hop Count.
11. RIP maximum usable hop count is 15.
12. Hop count 16 in RIP means unreachable.
13. OSPF is a Link State routing protocol.
14. OSPF uses Dijkstra's algorithm.
15. BGP is a Path Vector routing protocol.
16. BGP is used between Autonomous Systems.
17. Unicast means one-to-one communication.
18. Multicast means one-to-many selected group communication.
19. Broadcast means one-to-all communication within a broadcast domain.
20. IPv4 Class D addresses are used for multicast.
21. IPv4 multicast range is 224.0.0.0 – 239.255.255.255.
22. IGMP manages IPv4 multicast group membership.
23. PIM is a multicast routing protocol.
24. PIM-DM uses a flood-and-prune approach.
25. PIM-SM uses a join-based approach.
26. Multicast trees can be source-based or shared.

---

## 11. Quick Revision – Most Important Comparisons

| Topic | Remember |
|---|---|
| Routing vs Forwarding | Path selection vs Packet forwarding |
| Static vs Dynamic | Manual vs Automatic |
| RIP vs OSPF | Distance Vector vs Link State |
| OSPF vs BGP | Link State vs Path Vector |
| Unicast vs Multicast | One-to-one vs One-to-selected-many |
| Multicast vs Broadcast | Selected group vs All devices in broadcast domain |
| PIM-DM vs PIM-SM | Flood-and-prune vs Join-based |

---

## End of Chapter 6 – Network Layer

**VITMEE Preparation Tip:**

Give special attention to these topics:

1. RIP vs OSPF vs BGP.
2. Unicast vs Multicast vs Broadcast.
3. Static vs Dynamic Routing.
4. Routing vs Forwarding.
5. IGMP and PIM.
6. IPv4 Multicast Address Range.

These are particularly useful for conceptual and comparison-based MCQs.

**Chapter 6 Complete!**