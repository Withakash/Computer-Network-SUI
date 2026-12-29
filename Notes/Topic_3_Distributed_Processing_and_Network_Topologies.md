# 🌐 Topic 3: Distributed Processing and Network Topologies

> **Student Notes | Beginner Friendly | Detailed Explanations | Real-Life Examples | Diagrams**

This topic explains how processing work can be organized, what a network topology means, how common network topologies are arranged, and how to compare their advantages and limitations.

---

## 📚 Learning Outcomes

After studying this topic, you should be able to:

- Explain centralized and distributed processing.
- Differentiate between centralized and distributed processing.
- Define network topology and identify its types.
- Explain bus, star, ring, mesh and hybrid topologies with diagrams.
- Compare the advantages and limitations of common topologies.
- Select a suitable topology for a simple real-world situation.

## 🗂️ Topics Covered

1. [Centralized and distributed processing](#1-centralized-and-distributed-processing)
2. [Meaning of network topology](#2-meaning-of-network-topology)
3. [Bus topology](#3-bus-topology)
4. [Star topology](#4-star-topology)
5. [Ring topology](#5-ring-topology)
6. [Mesh topology](#6-mesh-topology)
7. [Hybrid topology](#7-hybrid-topology)
8. [Comparison of common topologies](#8-comparison-of-common-topologies)
9. [Choosing a suitable topology](#9-choosing-a-suitable-topology)
10. [Quick revision sheet](#10-quick-revision-sheet)
11. [Practice questions](#11-practice-questions)

---

# 1. Centralized and Distributed Processing

Before learning network topologies, let's understand how processing work can be organized in a computer system.

Imagine a college has 1,000 students. The college needs to manage student information, attendance records, examination results, fees and library information. Should one central computer handle most of the work, or should several computers share the work?

These questions introduce two approaches:

1. **Centralized processing**
2. **Distributed processing**

## 1.1 What is Processing?

In computing, **processing** means performing operations on data to produce useful information.

Examples:

- Calculating a student's percentage.
- Checking whether a password is correct.
- Searching for a student's attendance record.
- Calculating the total amount of a shopping order.
- Generating an examination result.

A computer receives data, performs operations on it, and produces a result.

## 1.2 Centralized Processing

### Definition

> 🟢 **Centralized processing** is an approach in which most of the processing and control are handled by one central computer or central system.

In simple words, one main computer or server performs the major processing work for many connected users or devices.

### Real-life example: College student system

Imagine a college has 500 student computers or devices accessing a central student management server.

The server handles important operations such as:

- Checking student login details.
- Retrieving attendance records.
- Calculating or displaying results.
- Managing student information.

The students' devices send requests to the central system and receive responses.

### Diagram: Centralized processing

```mermaid
flowchart TB
    S[Central Computer / Server]
    A[Client Computer 1] --> S
    B[Client Computer 2] --> S
    C[Client Computer 3] --> S
    D[Client Computer 4] --> S
    E[Client Computer 5] --> S
```

In this arrangement, one central system handles the main processing. Other computers access its services, while data and control may be managed centrally.

### More examples

| Example | Centralized role |
|---|---|
| College portal | Central server manages student records and requests |
| Bank's central systems | Central systems process and maintain account information |
| Company database | Central database system stores shared business data |
| Library management system | Central system manages book and member records |

### Advantages of Centralized Processing

**1. Easier management**  
The main system can be managed from one central location.

**2. Centralized data control**  
Data can be maintained in a central system, making consistent administration easier.

**3. Easier backup and monitoring**  
Administrators can plan backups, updates and monitoring around central systems.

**4. Consistent information**  
Users can access information maintained by the same central system, reducing conflicting copies when the system is designed appropriately.

### Limitations of Centralized Processing

**1. Single point of failure**  
If the central system fails and there is no backup or failover arrangement, many users may lose access to the service.

**2. Performance bottleneck**  
If too many users send requests at the same time, the central system may become overloaded.

**3. Dependence on the central system**  
Users may not be able to complete important tasks if the central system or its network connection becomes unavailable.

**4. Scaling can be difficult**  
As the number of users and amount of work increase, the central system may need more processing power, memory, storage or additional supporting systems.

> 💡 **Remember:** Centralized processing does not mean that every connected device has no processing ability. It means that the major or specified processing responsibility is concentrated in a central system.

## 1.3 Distributed Processing

### Definition

> 🟢 **Distributed processing** is an approach in which processing tasks are divided among multiple connected computers or systems that work together.

In simple words, instead of one computer doing all the work, several computers share the processing work.

Each computer may perform a particular part of a task, and the systems communicate over a network to coordinate their work.

### Real-life example: Online shopping

Imagine you order a product from an e-commerce website. Different systems may handle different responsibilities:

- One service manages user login.
- Another service manages product information.
- Another service processes orders.
- Another service handles payments.
- Another service manages delivery updates.

These services may run on different computers or servers and communicate through a network.

### Diagram: Distributed processing

```mermaid
flowchart TB
    U[User / Client]
    N[Network]
    U --> N
    N --> A[System 1<br/>Login service]
    N --> B[System 2<br/>Product service]
    N --> C[System 3<br/>Order service]
    N --> D[System 4<br/>Payment service]
    A <--> B
    B <--> C
    C <--> D
```

The diagram is a simplified illustration. Real systems may use more services, databases, queues and communication mechanisms.

### More examples

| Example | How processing is distributed |
|---|---|
| Cloud computing | Workloads run across multiple connected computers |
| Search engines | Different systems handle crawling, indexing and search requests |
| Online shopping | Separate services handle accounts, products, orders and payments |
| Scientific computing | Large calculations are divided among multiple computers |
| Distributed databases | Data and database operations are managed across multiple systems |

### Advantages of Distributed Processing

**1. Workload sharing**  
A large task can be divided among multiple systems.

**2. Better scalability**  
Capacity can often be increased by adding more computers or service instances.

**3. Improved availability when designed for it**  
If a system has suitable redundancy and failover, some services may continue even when one computer fails.

**4. Parallel processing**  
Multiple systems can perform parts of a task at the same time, potentially reducing the total processing time.

**5. Resource sharing**  
Different computers can contribute processing power, storage or specialized services.

### Limitations of Distributed Processing

**1. More complex management**  
Multiple systems must be configured, monitored, updated and maintained.

**2. Network dependency**  
Systems need network communication to exchange information. Network failures or delays can affect the application.

**3. Data consistency challenges**  
When data is stored or updated across multiple systems, keeping all copies consistent can be difficult.

**4. Security complexity**  
More systems and communication paths need to be secured.

**5. Troubleshooting difficulty**  
A problem may involve several computers or services, making it harder to identify the cause.

## 1.4 Centralized vs Distributed Processing

| Feature | Centralized processing | Distributed processing |
|---|---|---|
| Processing location | Mainly one central system | Multiple connected systems |
| Workload | Concentrated at central system | Shared across systems |
| Management | Usually simpler to centralize | More complex across systems |
| Scalability | May require upgrading central system | Can often add systems or instances |
| Failure impact | Central failure may affect many users | Depends on redundancy and system design |
| Network use | Clients communicate with central system | Systems communicate with one another |
| Example | Traditional central student database system | Multiple services working together in an online platform |

### Easy analogy

Imagine a classroom assignment with 40 questions.

- **Centralized approach:** One student completes all 40 questions and shares the answers.
- **Distributed approach:** Four students each complete 10 questions, then combine their work.

This analogy explains the basic idea of sharing or concentrating work. Real computing systems require coordination, communication and error handling.

> ⚠️ **Important distinction:** Centralized/distributed processing and network topology describe different things.
>
> - **Processing approach:** Where and how computing work is performed.
> - **Network topology:** How network devices and connections are arranged.

---

# 2. Meaning of Network Topology

## 2.1 What is Network Topology?

Imagine you have five computers. You can connect them in different ways: all to one main cable, all to a central switch, in a circular path, or through many direct connections.

The arrangement of devices and connections is called **network topology**.

> 🟢 **Definition:** Network topology is the physical or logical arrangement of devices (nodes) and communication links in a computer network.

In simple words, network topology describes how computers and other network devices are connected and how communication paths are organized.

## 2.2 What are Nodes and Links?

### Node

A **node** is a device or connection point in a network.

Examples: computer, server, printer, router or switch.

### Link

A **link** is a communication connection between two nodes.

Examples: Ethernet cable, fibre-optic cable or wireless communication link.

```mermaid
flowchart LR
    A[Node A] ---|Link| B[Node B]
    B ---|Link| C[Node C]
```

Here, A, B and C are nodes, while the lines represent links.

## 2.3 Physical and Logical Topology

### A. Physical Topology

Physical topology describes the actual physical arrangement of network devices and cables.

It answers questions such as:

- Where are the computers placed?
- Which cable connects to which device?
- Is there a central switch?
- Are devices connected in a ring?

**Example:** In a computer lab, all computers are physically connected to one central switch. This is a physical star topology.

### B. Logical Topology

Logical topology describes how data flows through a network, regardless of the exact physical cable arrangement.

It answers questions such as:

- How does data move from one device to another?
- Which devices receive a transmitted frame?
- What communication path does data follow?

Physical and logical topology can be different. For example, a network may physically use a star arrangement but have a different logical data-flow behaviour depending on its technology.

## 2.4 Types of Network Topology

The common topologies covered in this topic are:

1. Bus topology.
2. Star topology.
3. Ring topology.
4. Mesh topology.
5. Hybrid topology.

---

# 3. Bus Topology

## 3.1 What is Bus Topology?

> 🟢 **Definition:** Bus topology is a network arrangement in which all devices are connected to a single main communication cable called the **backbone**.

In simple words, all computers share one main cable through which data travels.

### Diagram: Bus topology

```mermaid
flowchart LR
    T1((Terminator)) --- A[Computer A] --- B[Computer B] --- C[Computer C] --- D[Computer D] --- T2((Terminator))
```

The main line represents the backbone cable. Traditional bus networks use terminators at both ends of the backbone to prevent signal reflections.

## 3.2 How Does Bus Topology Work?

Suppose Computer A wants to send data to Computer C.

1. Computer A places data onto the shared backbone cable.
2. The signal travels along the cable.
3. Other connected devices can detect the signal.
4. The intended destination accepts and processes the data.
5. Other devices ignore data that is not meant for them.

All devices share the same communication medium.

## 3.3 Real-Life Analogy

Imagine a long announcement speaker system in a school. One announcement is sent through a common line and can be heard in multiple classrooms.

A traditional bus network is similar because devices share one communication cable.

## 3.4 Advantages of Bus Topology

**1. Less cable required**  
Devices share one main backbone, so less cable may be needed for a small network.

**2. Low initial cost**  
A simple bus arrangement can be inexpensive to set up.

**3. Simple for small networks**  
The basic arrangement is easy to understand.

**4. No central switch required**  
The traditional bus arrangement does not need a central switch to connect every device.

## 3.5 Limitations of Bus Topology

**1. Backbone failure affects the network**  
If the main cable breaks, communication across the network can stop.

**2. Performance decreases as traffic increases**  
Many devices sharing the same medium can create congestion and collisions in traditional shared Ethernet.

**3. Fault detection can be difficult**  
Finding the exact location of a cable or connection problem may be difficult.

**4. Limited cable length and number of devices**  
The cable type and technology impose limits on the length of the backbone and the number of connected devices.

**5. Difficult to expand and maintain**  
Adding devices or troubleshooting the shared cable may disrupt the network.

## 3.6 Where Was Bus Topology Used?

- Older Ethernet networks using coaxial cable.
- Small and simple legacy network installations.
- Some industrial or specialized communication systems use bus-like arrangements, although their technologies and rules may differ.

Traditional bus Ethernet is rarely used in modern computer LANs. Star-based Ethernet is much more common.

---

# 4. Star Topology

## 4.1 What is Star Topology?

> 🟢 **Definition:** Star topology is a network arrangement in which every device is connected to a central connecting device, usually a switch or hub.

In simple words, all computers connect to one central device, and communication passes through that device.

### Diagram: Star topology

```mermaid
flowchart TB
    S((Central Switch))
    S --- A[Computer A]
    S --- B[Computer B]
    S --- C[Computer C]
    S --- D[Computer D]
    S --- E[Printer]
```

The central device may be a switch. In modern Ethernet LANs, switches are commonly used.

## 4.2 How Does Star Topology Work?

Suppose Computer A wants to send data to Computer C.

1. Computer A sends an Ethernet frame to the central switch.
2. The switch checks the destination MAC address.
3. The switch identifies the destination port using its MAC address table.
4. The switch forwards the frame through the port connected to Computer C.
5. Computer C receives the frame.

The central switch helps devices communicate.

## 4.3 Real-Life Analogy

Imagine a college reception desk. Different departments communicate through the reception desk, which helps direct messages to the correct department.

The central switch in a star network plays a similar connecting role.

## 4.4 Advantages of Star Topology

**1. Easy to install**  
Each device connects separately to the central switch.

**2. Easy to add devices**  
A new computer can usually be connected by adding another cable to an available switch port.

**3. Easy troubleshooting**  
If one computer's cable fails, the problem is usually limited to that device's connection.

**4. Good performance with switches**  
Modern switches can provide dedicated links to connected devices and forward traffic efficiently.

**5. Easy network management**  
The central switch provides a convenient point for monitoring and managing connected devices.

## 4.5 Limitations of Star Topology

**1. Central device failure affects the network**  
If the central switch fails, devices connected through it may lose communication with one another.

**2. More cable may be required**  
Every device needs an individual connection to the central device.

**3. Higher initial hardware cost**  
A switch and enough ports are required to connect all devices.

**4. Central device capacity is limited**  
The number of directly connected devices depends on the number of available ports and the network design.

## 4.6 Where is Star Topology Used?

- College computer laboratories.
- Office LANs.
- Home Ethernet networks.
- School computer rooms.
- Many modern wired LAN installations.

> 💡 **Important:** Star topology is widely used in modern LANs because it is easy to expand, manage and troubleshoot.

---

# 5. Ring Topology

## 5.1 What is Ring Topology?

> 🟢 **Definition:** Ring topology is a network arrangement in which each device is connected to two neighbouring devices, forming a closed loop or ring.

In simple words, every computer is connected to the next computer, and the last computer connects back to the first.

### Diagram: Ring topology

```mermaid
flowchart TB
    A[Computer A] --- B[Computer B]
    B --- C[Computer C]
    C --- D[Computer D]
    D --- E[Computer E]
    E --- A
```

The connections form a circular path.

## 5.2 How Does Ring Topology Work?

In some ring networks, data travels around the ring in one direction. In other designs, communication may use both directions.

A traditional token-ring approach uses a special control frame called a **token**.

Simplified token-based operation:

1. A token circulates around the ring.
2. A device that wants to send data waits for the token.
3. The device captures the token and sends its data.
4. The data travels around the ring towards the destination.
5. The destination receives the data.
6. The token becomes available again according to the network's rules.

Not every ring network uses token passing; it is one well-known method.

## 5.3 Real-Life Analogy

Imagine students sitting in a circle and passing a note from one student to the next. The note moves around the circle until it reaches the intended student.

This resembles the basic idea of data moving around a ring.

## 5.4 Advantages of Ring Topology

**1. Organized data transmission**  
Some ring protocols control access to the medium, reducing collisions.

**2. Predictable access**  
In token-based networks, devices get an organized opportunity to transmit.

**3. Can perform consistently under certain loads**  
Some ring technologies provide predictable behaviour when many devices need to transmit.

**4. No central switch required in a basic ring**  
The devices are connected in a loop rather than all connecting to one central device.

## 5.5 Limitations of Ring Topology

**1. Link or device failure can interrupt communication**  
In a simple single ring, a broken link or failed device may stop communication around the ring.

**2. Adding or removing devices can be disruptive**  
Changes may require the ring to be interrupted or reconfigured.

**3. Troubleshooting can be difficult**  
A fault anywhere in the ring may affect communication.

**4. Data may pass through intermediate devices**  
Depending on the technology, data may need to travel through several devices before reaching its destination.

## 5.6 Where is Ring Topology Used?

- Legacy Token Ring networks.
- Some fibre-optic metropolitan and industrial networks.
- Specialized network systems that use ring-based protection or redundancy.

Modern office Ethernet LANs generally use star or hierarchical star arrangements instead of a simple ring.

---

# 6. Mesh Topology

## 6.1 What is Mesh Topology?

> 🟢 **Definition:** Mesh topology is a network arrangement in which devices are connected through multiple links, providing more than one possible communication path.

In simple words, devices have multiple connections so that data can use another available path if one connection fails.

There are two common types:

1. Full mesh topology.
2. Partial mesh topology.

## 6.2 Full Mesh Topology

In a **full mesh**, every device has a direct connection to every other device.

### Diagram: Full mesh topology

```mermaid
flowchart TB
    A[Node A] --- B[Node B]
    A --- C[Node C]
    A --- D[Node D]
    B --- C
    B --- D
    C --- D
```

For four devices, every device has a direct link to the other three devices.

### Number of links in a full mesh

If there are `n` devices, the number of direct links required in a full mesh is:

\[
L = \frac{n(n-1)}{2}
\]

Where:

- `L` = total number of links.
- `n` = number of devices.

**Example: 4 devices**

\[
L = \frac{4(4-1)}{2} = \frac{4 \times 3}{2} = 6
\]

So, a full mesh of 4 devices requires **6 direct links**.

**Example: 5 devices**

\[
L = \frac{5(5-1)}{2} = \frac{5 \times 4}{2} = 10
\]

A full mesh of 5 devices requires **10 direct links**.

## 6.3 Partial Mesh Topology

In a **partial mesh**, only some devices have direct connections to multiple other devices. Not every device is connected directly to every other device.

### Diagram: Partial mesh

```mermaid
flowchart TB
    A[Node A] --- B[Node B]
    A --- C[Node C]
    B --- C
    B --- D[Node D]
    C --- E[Node E]
```

Partial mesh can provide alternative paths without requiring every possible link.

## 6.4 How Does Mesh Topology Work?

Suppose Node A wants to send data to Node D. In a mesh network, there may be multiple possible paths:

- A → D, if a direct link exists.
- A → B → D.
- A → C → D.

The network can use an available route according to its routing or forwarding rules.

If one link fails, another path may still be available, provided the network has been designed and configured to use it.

## 6.5 Real-Life Analogy

Imagine a city with several roads connecting different areas. If one road is blocked, a driver may use another road to reach the destination.

Mesh topology provides multiple communication paths in a similar way.

## 6.6 Advantages of Mesh Topology

**1. High redundancy**  
Multiple links can provide backup communication paths.

**2. Better fault tolerance**  
A single link failure may not disconnect the network if another usable path exists.

**3. Flexible routing**  
Data can travel through different available paths.

**4. High reliability when properly designed**  
Multiple paths can help maintain communication during certain failures.

## 6.7 Limitations of Mesh Topology

**1. High installation cost**  
A full mesh requires many cables, ports or wireless links.

**2. Complex installation**  
A large number of connections makes planning and setup more difficult.

**3. Complex management**  
The network may need more configuration and monitoring.

**4. Difficult expansion in full mesh**  
Adding one new device to a full mesh requires direct links to all existing devices.

**5. More physical resources**  
Additional links and interfaces increase hardware and maintenance requirements.

## 6.8 Where is Mesh Topology Used?

- Wireless mesh networks.
- Some backbone and wide-area network designs.
- Critical communication systems that need redundant paths.
- Networks where alternative paths improve resilience.

> 💡 **Important:** A full mesh provides a direct link between every pair of devices. A partial mesh connects only selected pairs and is usually less expensive.

---

# 7. Hybrid Topology

## 7.1 What is Hybrid Topology?

> 🟢 **Definition:** Hybrid topology is a network arrangement created by combining two or more different network topologies.

In simple words, a hybrid topology combines different topology types to build a network that suits an organization's requirements.

For example, one department may use a star topology, while another department uses a different arrangement. These sections are connected to form a larger network.

## 7.2 Diagram: Hybrid Topology

The following example combines multiple star networks through a central backbone.

```mermaid
flowchart TB
    B[Central Backbone / Core Network]
    B --- S1((Switch 1))
    B --- S2((Switch 2))
    B --- S3((Switch 3))
    S1 --- A[Computer A]
    S1 --- C[Computer B]
    S1 --- D[Printer]
    S2 --- E[Computer C]
    S2 --- F[Computer D]
    S3 --- G[Server]
    S3 --- H[Computer E]
```

This is a simplified hierarchical arrangement in which multiple star networks are connected through a central network.

## 7.3 How Does Hybrid Topology Work?

1. Different sections of a network use different topology arrangements.
2. The sections are connected through suitable network devices or links.
3. Devices communicate within their own sections and across the larger network.
4. The overall network uses a combination of topology structures.

## 7.4 Real-Life Example: College Campus

Imagine a college has three buildings:

- Building A: Computer laboratory.
- Building B: Administration department.
- Building C: Library.

Each building uses a star topology with a local switch. The building networks connect to a central campus network.

This larger network is a hybrid or hierarchical design because it combines multiple network sections.

## 7.5 Advantages of Hybrid Topology

**1. Flexible design**  
Different areas can use the topology that best suits their requirements.

**2. Scalable**  
New departments, buildings or network sections can be added through suitable network connections.

**3. Can improve reliability**  
A suitable design can isolate failures within one section and provide redundant links between sections.

**4. Suitable for large networks**  
It can connect different network designs across a campus or organization.

**5. Can be optimized**  
The network can balance cost, performance, expansion and reliability.

## 7.6 Limitations of Hybrid Topology

**1. High design complexity**  
Combining multiple topologies requires careful planning.

**2. Higher cost**  
More network devices, links and equipment may be required.

**3. Complex management**  
Administrators need to understand and manage multiple network sections.

**4. Troubleshooting can be difficult**  
A problem may occur within one section or in the connection between sections.

## 7.7 Where is Hybrid Topology Used?

- College and university campuses.
- Large office buildings.
- Corporate networks.
- Industrial networks.
- Large organizations with multiple departments or branches.

---

# 8. Comparison of Common Topologies

## 8.1 Topology Comparison Table

| Feature | Bus | Star | Ring | Mesh | Hybrid |
|---|---|---|---|---|---|
| Basic arrangement | One shared backbone | Devices connect to a central device | Devices form a closed loop | Multiple links between devices | Combination of topologies |
| Central device | Not required | Required | Not required in a basic ring | Not necessarily | Depends on design |
| Cable/link requirement | Relatively low for small networks | Separate link to central device for each device | Links between neighbouring devices | High, especially full mesh | Depends on combination |
| Expansion | Can be difficult | Usually easy | Can be disruptive | Can be complex | Flexible but needs planning |
| Fault impact | Backbone failure can affect all | Central device failure can affect connected devices | Single-ring link/device failure can interrupt ring | Alternative paths may help | Depends on design |
| Cost | Low for simple legacy setup | Moderate | Depends on technology | High for full mesh | Often moderate to high |
| Common modern use | Rare in Ethernet LANs | Very common | Specialized/legacy use | Wireless and critical networks | Large organizations |

## 8.2 Advantages and Limitations at a Glance

| Topology | Main advantage | Main limitation |
|---|---|---|
| Bus | Less cable in a simple setup | Backbone failure can stop communication |
| Star | Easy to manage and expand | Central device is a critical dependency |
| Ring | Organized access in some designs | A simple ring can be disrupted by one failure |
| Mesh | Multiple possible communication paths | Expensive and complex |
| Hybrid | Flexible and scalable design | Complex planning and management |

## 8.3 Which Topology is More Reliable?

There is no single answer for every network. Reliability depends on the design, equipment and redundancy.

- **Bus:** A backbone failure can affect the whole network.
- **Star:** Failure of one endpoint cable usually affects only that endpoint, but central switch failure can affect many devices.
- **Ring:** A basic single ring can be interrupted by one link or device failure; protected rings may have alternate paths.
- **Mesh:** Multiple links can provide alternative paths.
- **Hybrid:** Reliability depends on how the different sections are connected and protected.

---

# 9. Choosing a Suitable Topology

The best topology depends on the network's size, budget, performance requirements, expansion plans and reliability needs.

### Situation 1: Small computer laboratory

**Possible choice: Star topology**

Why?

- Computers can connect to a central switch.
- It is easy to add computers.
- Faults can be isolated more easily.

### Situation 2: Critical network requiring alternative paths

**Possible choice: Mesh or a redundant hybrid design**

Why?

- Multiple communication paths can be available.
- Some link failures may be handled without losing connectivity.

### Situation 3: Large college campus

**Possible choice: Hybrid or hierarchical star design**

Why?

- Each building can have its own local network.
- Building networks can connect to a campus core.
- The network can grow department by department.

### Situation 4: Old small network using a shared coaxial cable

**Possible choice: Bus topology**

Why?

- Traditional bus Ethernet used a shared backbone.
- It is useful to understand historically, although it is rarely used in modern Ethernet LANs.

---

# 10. Quick Revision Sheet

## 10.1 Important Definitions

| Term | Meaning |
|---|---|
| Processing | Performing operations on data |
| Centralized processing | Main processing handled by one central system |
| Distributed processing | Processing tasks shared among multiple systems |
| Network topology | Physical or logical arrangement of network devices and links |
| Node | Device or connection point in a network |
| Link | Communication connection between nodes |
| Physical topology | Actual physical arrangement of devices and cables |
| Logical topology | How data flows through a network |
| Backbone | Main communication cable or network path |
| Redundancy | Extra resources or paths that can help when something fails |
| Full mesh | Every device has a direct link to every other device |
| Partial mesh | Only selected devices have multiple direct links |
| Hybrid topology | Combination of two or more topologies |

## 10.2 Topology Memory Map

```mermaid
flowchart TD
    A[Network Topologies]
    A --> B[Bus]
    A --> C[Star]
    A --> D[Ring]
    A --> E[Mesh]
    A --> F[Hybrid]
    B --> B1[One shared backbone]
    C --> C1[Central switch or hub]
    D --> D1[Closed loop]
    E --> E1[Multiple links / paths]
    F --> F1[Combination of topologies]
```

## 10.3 Easy Memory Tricks

- **Bus:** One main road shared by all devices.
- **Star:** Every device connects to a central point.
- **Ring:** Devices form a circle.
- **Mesh:** Multiple connections and possible paths.
- **Hybrid:** Combination of different arrangements.

---

# 11. Practice Questions

Try answering these questions without looking at the notes.

## A. Multiple Choice Questions (MCQs)

**1. What is centralized processing?**

a) Processing shared equally by all devices  
b) Main processing handled by one central system  
c) Processing without a computer  
d) Processing only through wireless networks

**2. Which approach divides processing tasks among multiple connected systems?**

a) Centralized processing  
b) Distributed processing  
c) Bus topology  
d) Ring topology

**3. What does network topology describe?**

a) Computer screen size  
b) Arrangement of network devices and links  
c) Programming language  
d) Operating system version

**4. Which topology uses one main communication cable?**

a) Star  
b) Mesh  
c) Bus  
d) Ring

**5. Which topology connects every device to a central switch or hub?**

a) Bus  
b) Star  
c) Ring  
d) Mesh

**6. Which topology forms a closed loop?**

a) Ring  
b) Bus  
c) Star  
d) Hybrid

**7. In a full mesh of four devices, how many direct links are required?**

a) 4  
b) 5  
c) 6  
d) 8

**8. Which topology combines two or more different topologies?**

a) Bus  
b) Ring  
c) Hybrid  
d) Star

**9. Which topology can provide multiple alternative communication paths?**

a) Bus  
b) Mesh  
c) Simple ring  
d) Simple star

**10. What is a major limitation of star topology?**

a) It has no central device  
b) Failure of the central device can affect connected devices  
c) Every device must connect to every other device  
d) It cannot use switches

## B. Short Answer Questions

1. Define processing in computing.
2. Explain centralized processing with a suitable example.
3. Write four advantages of centralized processing.
4. Explain distributed processing with a suitable example.
5. Write four advantages and four limitations of distributed processing.
6. Differentiate between centralized and distributed processing.
7. Define network topology.
8. Differentiate between physical and logical topology.
9. What are nodes and links in a network?
10. Explain bus topology with a neat diagram.
11. Explain star topology with a neat diagram.
12. Explain ring topology with a neat diagram.
13. Differentiate between full mesh and partial mesh topology.
14. Explain hybrid topology with a suitable example.
15. Compare the advantages and limitations of bus, star, ring, mesh and hybrid topologies.

## C. Numerical Practice: Full Mesh Links

Use the formula:

\[
L = \frac{n(n-1)}{2}
\]

Where:

- `L` = number of direct links.
- `n` = number of devices.

Calculate the number of links required for:

1. 3 devices.
2. 4 devices.
3. 5 devices.
4. 6 devices.
5. 8 devices.

**Answer check:**

| Number of devices (n) | Number of links (L) |
|---:|---:|
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |
| 6 | 15 |
| 8 | 28 |

## D. Practical Thinking Questions

**1.** A computer laboratory has 40 computers. Every computer connects to one central switch. Identify the topology and explain why it is suitable.

**2.** A network uses one long cable to which all computers are attached. Identify the topology. What may happen if the main cable breaks?

**3.** Five devices are connected in a closed circular path. Identify the topology.

**4.** A network has multiple direct links between its devices so that another route may be available if one link fails. Which topology does this describe?

**5.** A college has separate star networks in three buildings, and the building networks connect to a campus core network. Which topology arrangement does this represent?

**6.** A college's student portal depends on one central server. Explain one advantage and one possible risk of this processing arrangement.

---

## ✅ Final Summary

- **Centralized processing:** Main processing work is handled by one central system.
- **Distributed processing:** Processing work is divided among multiple connected systems.
- **Network topology:** The physical or logical arrangement of devices and communication links.
- **Bus topology:** All devices share one main backbone cable.
- **Star topology:** Every device connects to a central device.
- **Ring topology:** Devices form a closed loop.
- **Mesh topology:** Devices have multiple connections; a full mesh connects every pair directly.
- **Hybrid topology:** Two or more topology types are combined.

> 🎯 **The most important concept:** Processing architecture explains where computing work is performed, while network topology explains how devices and communication links are arranged. Both are important when designing a computer network.

---

**End of Topic 3: Distributed Processing and Network Topologies**
