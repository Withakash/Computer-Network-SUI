# 🌐 Topic 2: Computer Networks and Network Components

> **Student Notes | Beginner Friendly | Detailed Explanation with Examples and Diagrams**

This topic explains what a computer network is, which devices participate in a network, how devices are connected, what hardware and software are required, and how clients communicate with servers.

---

## 📚 Learning Outcomes

After studying this topic, you should be able to:

- Define a computer network and explain why networks are used.
- Identify end devices such as computers, smartphones and servers.
- Explain the roles of hubs, switches and routers.
- Understand network interfaces, NICs and MAC addresses.
- Describe the role of network software, drivers and protocols.
- Explain client–server communication using real-life examples.

## 🗂️ Topics Covered

1. [Definition and purpose of a computer network](#1-definition-and-purpose-of-a-computer-network)
2. [End devices: computers, phones and servers](#2-end-devices-computers-phones-and-servers)
3. [Connecting devices: hub, switch and router](#3-connecting-devices-hub-switch-and-router)
4. [Network software and network interface](#4-network-software-and-network-interface)
5. [Basic client–server example](#5-basic-clientserver-example)
6. [Complete network example](#6-complete-example-a-college-network)
7. [Quick revision sheet](#7-quick-revision-sheet)
8. [Practice questions](#8-practice-questions)

---

# 1. Definition and Purpose of a Computer Network

## 1.1 What is a Computer Network?

Imagine a college computer laboratory containing 30 computers.

Students may need to:

- Send files from one computer to another.
- Use the same printer.
- Access the internet.
- Open notes stored on a college server.
- Communicate with other users.

Connecting these computers so that they can communicate and share resources creates a **computer network**.

> 🟢 **Definition:** A computer network is a group of two or more computing devices connected together to communicate, exchange data and share resources.

In simple words, a computer network allows different devices to talk to each other and share information.

### Simple network diagram

```mermaid
flowchart TB
    A[Computer A] --- S((Network))
    B[Laptop B] --- S
    C[Smartphone C] --- S
    D[Printer] --- S
    S --- E[Server]
```

The diagram shows different devices connected through a network. They can exchange information and use shared resources, depending on the network configuration and permissions.

## 1.2 Understanding the Definition

Let's break the definition into smaller parts.

### A. Two or more devices

A basic network needs at least two devices that can communicate.

Examples:

- Two computers connected together.
- A smartphone connected to a laptop.
- Hundreds of computers connected in a college.

### B. Connected together

Devices need a way to connect.

There are two common connection methods:

| Wired connection | Wireless connection |
|---|---|
| Uses a physical cable. | Uses wireless signals. |
| Example: Ethernet cable. | Example: Wi-Fi. |
| Common in computer labs and offices. | Common in homes, colleges and public spaces. |

### C. Communicate and exchange data

Connected devices can send and receive information.

Examples:

- Sending a WhatsApp message.
- Sharing a PDF file.
- Opening a website.
- Sending an email.
- Attending a video meeting.

### D. Share resources

Devices can share resources instead of requiring a separate resource for every user.

Examples:

- One printer shared by 20 computers.
- One internet connection used by multiple devices.
- Files stored on a central server and accessed by authorized users.

## 1.3 Purpose of a Computer Network

Why do we need computer networks?

### 1. Data and file sharing 📁

Users can exchange documents, images, videos and other files between devices.

**Example:** A student sends an assignment PDF to a classmate.

### 2. Hardware sharing 🖨️

Multiple computers can use the same hardware device.

**Example:** Twenty computers in a laboratory use one network printer.

### 3. Internet sharing 🌍

Multiple devices can access the internet through a shared network connection.

**Example:** Your phone, laptop and smart TV use the same home Wi-Fi router.

### 4. Communication 💬

People can communicate through email, messaging, voice calls and video calls.

**Example:** Students attend an online class using Google Meet.

### 5. Centralized data management 🗄️

Data can be stored and managed at a central location. This can make it easier to organize, back up and control access to information.

**Example:** A college stores student records on a central server.

## 1.4 Where are Computer Networks Used?

| Place | How a network is used |
|---|---|
| College | Online classes, attendance, file sharing and computer labs |
| Bank | ATM services, transactions and account information |
| Hospital | Patient records, appointments and reports |
| Office | Email, shared files, printers and meetings |
| Home | Wi-Fi, streaming, gaming and smart devices |
| E-commerce | Online shopping, payments and order management |

## 1.5 Wired and Wireless Networks

```mermaid
flowchart TD
    N[Network Connections]
    N --> W[Wired]
    N --> WL[Wireless]
    W --> E[Ethernet cable]
    W --> F[Optical fibre]
    WL --> WF[Wi-Fi]
    WL --> M[Mobile network]
```

- **Wired network:** Devices communicate through physical cables.
- **Wireless network:** Devices communicate using electromagnetic signals, without requiring a cable between every device and the network access point.

> 💡 **Remember:** A computer network is the connected system of devices. Data communication is the process of exchanging data between those devices.

---

# 2. End Devices: Computers, Phones and Servers

## 2.1 What are End Devices?

Think about these situations:

- Your laptop opens a website.
- Your phone sends a WhatsApp message.
- A college computer accesses student records.
- A server stores and provides files to students.

These devices are called **end devices**.

> 🟢 **Definition:** End devices are devices connected to a network that act as the source or destination of data communication.

In simple words, end devices are the devices users use to send, receive, access or store information over a network.

They are called *end devices* because they are generally located at the endpoints of a communication process.

### Example

When you send a message to a friend:

- Your phone is the source of the message.
- Your friend's phone is the destination.
- Both phones are end devices.

## 2.2 Types of End Devices

### A. Computers and laptops 💻

A computer is one of the most common end devices in a network.

It can:

- Send and receive files.
- Access websites.
- Communicate with other computers.
- Access shared printers.
- Connect to servers.

**Example:** In a college computer laboratory, 30 computers connect to the college network. Each computer can access the internet and authorized shared resources.

A computer can work as a client. It can also provide services to other devices if it is configured to do so.

### B. Smartphones 📱

A smartphone is also an end device.

It can connect to networks using:

- Wi-Fi.
- Mobile networks such as 4G and 5G.

It can:

- Send messages.
- Make voice and video calls.
- Browse websites.
- Upload and download files.
- Access online applications.

**Example:** When you open Instagram, your phone sends requests through a network and receives posts, images and videos.

### C. Servers 🖥️

A **server** is a computer or software system that provides data, resources or services to other devices over a network.

In simple words, a server is a service provider in a network.

**Example: College website**

1. A student opens the college website on a laptop.
2. The laptop requests website content.
3. The web server receives the request.
4. The server sends the required content back.
5. The browser displays the website.

### Common server types

| Server type | Purpose | Example |
|---|---|---|
| Web server | Provides website content | College website |
| File server | Stores and shares files | Shared notes repository |
| Database server | Stores and manages structured data | Student records |
| Mail server | Handles email services | College email system |

> ⚠️ **Important:** A server is also an end device. It is not the same as a router or switch. A server provides services; a router or switch helps move network traffic.

## 2.3 How Do End Devices Communicate?

Suppose you send a PDF assignment from your laptop to your friend's laptop.

```mermaid
flowchart LR
    A[Your laptop<br/>Sender] --> N[Network]
    N --> B[Friend's laptop<br/>Receiver]
```

The basic process:

1. Your laptop creates or selects the PDF.
2. It sends data through the network.
3. Network devices help carry the data towards its destination.
4. Your friend's laptop receives the data.

Both laptops are end devices. Network devices help connect them and forward traffic.

## 2.4 End Devices vs Connecting Devices

| End devices | Connecting devices |
|---|---|
| Act as the source or destination of communication. | Connect network segments or forward traffic. |
| Examples: computer, phone, server, network printer. | Examples: hub, switch, router. |
| Usually run user applications or provide services. | Help data travel through the network. |

> 💡 **Memory tip:** End device = communicates using the network. Connecting device = helps devices connect and move traffic.

---

# 3. Connecting Devices: Hub, Switch and Router

Imagine a college laboratory with 30 computers. All computers need to communicate with each other and access the internet.

How can we connect them?

We use networking hardware called **connecting devices**.

> 🟢 **Definition:** Connecting devices are hardware devices used to connect computers and other devices in a network and help data travel between them.

Three important devices are:

1. Hub
2. Switch
3. Router

## 3.1 Hub

### What is a Hub?

A **hub** is a basic networking device that connects multiple computers in a network and sends incoming signals to all other connected ports.

In simple words, a hub does not check which connected computer is the intended destination. It repeats the incoming signal to the other ports.

### How does a Hub work?

Imagine four computers connected to one hub. Computer A wants to send data to Computer C.

```mermaid
flowchart TB
    A[Computer A] --> H((Hub))
    H --> B[Computer B]
    H --> C[Computer C]
    H --> D[Computer D]
```

1. Computer A sends a signal to the hub.
2. The hub repeats it through all other connected ports.
3. Computers B, C and D receive the signal.
4. Computer C is the intended destination and processes the relevant data; the others ignore it.

### Real-life analogy

Imagine a teacher announcing in a classroom:

"Akash, please come to the front."

Everyone hears the announcement, but only Akash needs to respond.

A traditional hub works in a similar way: it sends the signal to all other connected ports.

### Important points about Hub

- Connects multiple devices.
- Repeats incoming signals to all other connected ports.
- Does not learn MAC addresses.
- Operates at the **Physical Layer (Layer 1)** of the OSI model.
- Can cause unnecessary traffic and collisions in traditional shared Ethernet.
- Traditional Ethernet hubs are now mostly obsolete; switches are used instead.

## 3.2 Switch

### What is a Switch?

A **switch** is a networking device that connects multiple devices in a Local Area Network (LAN) and forwards Ethernet frames based on MAC addresses.

In simple words, a switch learns which device is reachable through which port and uses that information to forward data.

### How does a Switch work?

Suppose four computers are connected to a switch. Computer A wants to send data to Computer C.

```mermaid
flowchart TB
    A[Computer A] --> S((Switch))
    S -.-> B[Computer B]
    S ==>|Forward to destination port| C[Computer C]
    S -.-> D[Computer D]
```

For a known unicast destination:

1. Computer A sends an Ethernet frame to the switch.
2. The switch examines the destination MAC address.
3. It checks its MAC address table.
4. It identifies the port associated with Computer C.
5. It forwards the frame through that port.

B and D do not receive that particular known-unicast frame.

### What is a MAC Address?

**MAC** stands for **Media Access Control**.

A MAC address is a link-layer address associated with a network interface and used for communication on a local network.

Example:

```text
00:1A:2B:3C:4D:5E
```

A MAC address is commonly written in hexadecimal.

Think of it as a local network identity associated with an interface.

### What is a MAC Address Table?

A switch maintains a table that maps learned MAC addresses to switch ports.

Example:

| MAC address (illustrative) | Switch port |
|---|---|
| AA:AA:AA | Port 1 |
| BB:BB:BB | Port 2 |
| CC:CC:CC | Port 3 |
| DD:DD:DD | Port 4 |

When a frame arrives, the switch uses its MAC address table to decide where to forward it.

**How does a switch learn?**

A switch examines the **source MAC address** of incoming frames and records the port on which that source was seen. It then uses the learned table to forward frames to known destinations.

### Real-life analogy

Imagine a college receptionist who knows where each department is located. When someone asks for the Computer Science department, the receptionist directs them to the correct place rather than announcing the question to the entire college.

### Important points about Switch

- Connects devices within a LAN.
- Uses MAC addresses to make Layer 2 forwarding decisions.
- Learns and maintains a MAC address table.
- Reduces unnecessary traffic compared with a hub.
- A typical Ethernet switch operates at the **Data Link Layer (Layer 2)**.
- Advanced Layer 3 switches can also perform routing.

> ⚠️ **A useful detail:** A switch does not always send traffic to only one port. Unknown-destination unicast frames and broadcast frames may be flooded within the relevant VLAN.

## 3.3 Router

### What is a Router?

A **router** is a networking device that connects different IP networks and forwards packets between them using IP addresses and routing information.

In simple words, a router helps data travel from one network to another.

Examples:

- Your home network connects to your internet service provider's network.
- A college network connects to the internet.
- One office network communicates with another network.

### How does a Router work?

Suppose your laptop is connected to your home Wi-Fi and you open a website.

```mermaid
flowchart LR
    L[Laptop] --> R[Home router]
    R --> I[Internet / other networks]
    I --> W[Website server]
    W --> I
    I --> R
    R --> L
```

1. Your laptop creates a request for the website.
2. The request travels through your local network to the router.
3. The router examines the destination IP address.
4. It uses its routing table to select the next hop or outgoing interface.
5. The packet travels through other networks towards the destination.
6. A response is routed back towards your device.

### What is an IP Address?

**IP** stands for **Internet Protocol**.

An IP address is a logical address used to identify a network interface for communication across IP networks.

Example IPv4 address:

```text
192.168.1.10
```

An IP address helps networks deliver packets towards the correct destination.

### Real-life analogy

Imagine sending a parcel from Indore to Delhi.

- A local delivery centre receives the parcel.
- Sorting centres help forward it towards Delhi.
- The parcel moves through different locations.
- It reaches the destination address.

Routers work in a similar way: they forward packets between networks based on destination IP addresses and routing information.

### Important points about Router

- Connects different IP networks.
- Uses IP addresses to forward packets.
- Maintains a routing table.
- Commonly connects a home or college network to the internet.
- Performs the main function of the **Network Layer (Layer 3)**.
- Home routers often combine routing, switching and Wi-Fi access point functions in one device.

## 3.4 Difference Between Hub, Switch and Router

| Feature | Hub | Switch | Router |
|---|---|---|---|
| Main purpose | Connect devices and repeat signals | Connect devices in a LAN | Connect different IP networks |
| Address used for forwarding | No address learning | MAC address | IP address |
| Typical OSI layer | Layer 1 | Layer 2 | Layer 3 |
| Basic forwarding behaviour | Repeats to other ports | Forwards based on MAC table | Forwards based on routing table |
| Intelligence | Very basic | Learns MAC-to-port information | Uses routes to choose next hop |
| Common use today | Mostly obsolete | Very common | Very common |

### Easy memory formula

- **Hub → Everyone:** repeats signals to all other ports.
- **Switch → Local device/port:** forwards known unicast frames based on MAC address.
- **Router → Other network:** forwards packets using IP routing information.

---

# 4. Network Software and Network Interface

A laptop and a Wi-Fi router are available. But how does the laptop actually connect to the network? How does it know how to send and receive data?

Two important things are required:

1. **Network Interface:** Provides a connection point to the network.
2. **Network Software:** Helps the device manage and use that connection.

## Part A: Network Interface

## 4.1 What is a Network Interface?

> 🟢 **Definition:** A network interface is a hardware or logical interface through which a device connects to a network and communicates with other devices.

In simple words, a network interface acts like a connection point between your computer and a network.

Examples:

- A laptop connects using Wi-Fi.
- A desktop connects using an Ethernet cable.
- A smartphone connects using Wi-Fi or a mobile network.

## 4.2 What is NIC?

**NIC** stands for **Network Interface Card**.

A NIC is a hardware component that allows a computer or another device to connect to a network.

A NIC can be:

- Built into the motherboard.
- Available as a separate expansion card.
- Available as an external USB network adapter.

Examples include:

- Desktop PCIe Ethernet card.
- USB-to-Ethernet adapter.
- Internal laptop Wi-Fi adapter.

## 4.3 Types of Network Interfaces

### A. Wired Network Interface

A wired network interface connects a device using a physical cable, commonly an Ethernet cable.

Examples:

- Desktop computer Ethernet port.
- Laptop Ethernet adapter.
- USB-to-Ethernet adapter.

### B. Wireless Network Interface

A wireless network interface connects a device without a physical network cable between the device and access point.

Examples:

- Laptop Wi-Fi adapter.
- Smartphone Wi-Fi interface.
- Wireless USB adapter.

### Wired vs Wireless Interface

| Feature | Wired interface | Wireless interface |
|---|---|---|
| Connection | Physical cable | Wireless radio signals |
| Common technology | Ethernet | Wi-Fi |
| Mobility | Limited by cable | More flexible |
| Example | Desktop Ethernet port | Laptop Wi-Fi adapter |

## 4.4 MAC Address of a Network Interface

A network interface commonly has a MAC address used for local network communication.

Example:

```text
A4:5E:60:12:AB:9F
```

Important points:

- MAC addresses are commonly represented in hexadecimal.
- Ethernet and Wi-Fi interfaces have MAC addresses.
- A device with both Ethernet and Wi-Fi may have separate MAC addresses for each interface.
- MAC addresses can sometimes be changed or randomized through software. Therefore, they should not be treated as guaranteed permanent identifiers.

## 4.5 Checking Network Interfaces Using Commands

You can inspect network interfaces using terminal commands.

### On Linux (Ubuntu)

Display network interfaces:

```bash
ip link
```

Display interfaces and their IP addresses:

```bash
ip addr
```

Example interface names:

```text
lo
enp3s0
wlan0
```

| Interface example | Meaning |
|---|---|
| `lo` | Loopback interface |
| `enp3s0` | Example Ethernet interface |
| `wlan0` | Example Wi-Fi interface |

**Note:** Actual interface names depend on the operating system, hardware and configuration. Modern Linux systems may use names such as `enp0s3` or `wlp2s0`.

### On macOS

Display network interface information:

```bash
ifconfig
```

List hardware ports and their associated device names:

```bash
networksetup -listallhardwareports
```

You may see names such as:

- `en0`
- `en1`
- `lo0`

The exact names vary by Mac model and configuration.

## Part B: Network Software

## 4.6 What is Network Software?

> 🟢 **Definition:** Network software is a collection of programs, services and protocols that allow devices to communicate and exchange data over a network.

In simple words:

Network hardware provides the connection, while network software helps devices use that connection properly.

For example, a laptop needs software to:

- Connect to a Wi-Fi network.
- Obtain network settings.
- Open websites.
- Send messages.
- Receive files.

## 4.7 Main Components of Network Software

### A. Network Operating System

A network operating system provides features for managing network resources, users, permissions and services.

Examples:

- Windows Server.
- Ubuntu Server.
- Red Hat Enterprise Linux.

**Example:** A college server stores student records. Its operating system helps manage files, users, permissions and network services.

### B. Device Drivers

A **device driver** is software that helps the operating system communicate with a hardware device.

For example, a laptop has a Wi-Fi adapter. The operating system needs suitable driver support to use that hardware.

Think of a driver as a translator between the operating system and hardware.

```mermaid
flowchart TB
    A[Application] --> B[Operating System]
    B --> C[Network driver]
    C --> D[Network interface hardware]
    D --> E[Network]
```

### C. Network Protocols

A **network protocol** is a set of rules that devices follow while communicating.

Without common rules, devices may not understand each other's communication.

Important examples:

| Protocol | Main purpose |
|---|---|
| HTTP | Transfers web content |
| HTTPS | Secure web communication |
| TCP | Provides reliable, ordered transport |
| IP | Addressing and packet forwarding between networks |
| DNS | Resolves domain names to IP addresses |
| DHCP | Automatically provides IP configuration |
| FTP | Transfers files |

These protocols work at different layers and perform different jobs. They will be studied in detail in later topics.

### D. Network Applications

Network applications are programs that use a network to provide services to users.

Examples:

| Application | Network use |
|---|---|
| Web browser | Opens websites |
| WhatsApp | Sends and receives messages |
| Email application | Sends and receives emails |
| Video conferencing application | Supports online audio and video communication |
| Cloud storage application | Uploads, downloads and synchronizes files |

## 4.8 Hardware vs Software in Networking

Imagine you want to open a website on your laptop.

| Network hardware | Network software |
|---|---|
| Wi-Fi adapter | Wi-Fi driver and connection manager |
| Ethernet port | Network configuration services |
| Router hardware | Router firmware and routing software |
| Network cable | Protocols that define communication |
| Network interface card | Operating system networking components |

**Remember:**

- Hardware provides the physical or wireless capability to connect.
- Software manages the connection and communication.
- Protocols define the rules for communication.

Both hardware and software work together.

## 4.9 Complete Example: Laptop Connecting to Wi-Fi

Suppose you connect your laptop to your home Wi-Fi.

```mermaid
flowchart TD
    A[Laptop] --> B[Wi-Fi network interface]
    B --> C[Operating system and network software]
    C --> D[Wi-Fi router / access point]
    D --> E[Internet]
    E --> F[Website server]
```

The process:

1. The laptop's Wi-Fi adapter detects available wireless networks.
2. The operating system's networking software manages the connection.
3. The laptop connects to the selected Wi-Fi network.
4. DHCP may provide an IP address and other network settings.
5. Network protocols help transfer data.
6. When you open a website, the browser sends a request over the network.
7. The laptop receives the website's response.

This example shows how network hardware and software work together.

---

# 5. Basic Client–Server Example

You open Google Chrome on your laptop and type a website address.

Within a few seconds, the webpage appears.

But where does the webpage come from? Is the entire website stored inside your laptop?

Usually, no. Your laptop requests the webpage from a server over a network.

This is the basic idea of **client–server communication**.

## 5.1 What is a Client?

> 🟢 **Definition:** A client is a device or software application that requests data or services from another computer or system over a network.

In simple words, a client is the one that asks for something.

Examples:

- Your laptop opening a website.
- Your smartphone requesting a video.
- A browser requesting a webpage.
- An application requesting student records.

A client does not always mean a physical computer. A software application running on a computer can also act as a client.

## 5.2 What is a Server?

> 🟢 **Definition:** A server is a computer or software system that provides data, resources or services to clients over a network.

In simple words, a server is the one that receives requests and provides the required service.

Examples:

- Web servers provide websites.
- Video servers provide video content.
- College servers provide student information.
- File servers provide stored documents.

A server can serve many clients at the same time.

## 5.3 How Does Client–Server Communication Work?

The basic communication has two important messages:

- **Request:** Sent by the client to ask for information or a service.
- **Response:** Sent by the server after processing the request.

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Web Server
    C->>S: Request a webpage
    Note over S: Receives and processes request
    S-->>C: Response with webpage content
    Note over C: Browser displays the webpage
```

### Step 1: Request

The client sends a request to the server.

**Example:** You type a website address in your browser.

### Step 2: Processing

The server receives the request and processes it. It may find the requested file, retrieve data from a database or perform another operation.

### Step 3: Response

The server sends a response to the client.

**Example:** The server sends the webpage content to your browser.

### Step 4: Display

The browser receives the response and displays the webpage.

## 5.4 Real-Life Example: Opening a Website

Suppose you open:

```text
https://www.example.com
```

A simplified process is:

1. You open a web browser on your laptop.
2. Your browser acts as a client.
3. DNS helps resolve the domain name to an IP address.
4. The browser establishes communication with the web server.
5. The browser sends an HTTP request over a secure HTTPS connection.
6. The server receives and processes the request.
7. The server sends an HTTP response containing website content.
8. The browser displays the website.

### Important terms

| Term | Meaning |
|---|---|
| Client | Requests a service |
| Server | Provides a service |
| Request | Message sent by client |
| Response | Reply sent by server |
| HTTP | Protocol used for web communication |
| HTTPS | HTTP communication protected using TLS |

## 5.5 Example: College Student Portal

Imagine your college has an online student portal. You want to check your attendance.

```mermaid
sequenceDiagram
    actor Student
    participant B as Browser (Client)
    participant W as College Web Server
    participant DB as Database Server
    Student->>B: Opens student portal
    B->>W: Sends login / attendance request
    W->>DB: Requests relevant student record
    DB-->>W: Returns attendance information
    W-->>B: Sends response
    B-->>Student: Displays attendance
```

Let's understand:

1. You open the student portal on your laptop.
2. Your browser sends a login or attendance request.
3. The college web server receives the request.
4. The server checks the login and retrieves relevant attendance information from a database.
5. The server sends the result back.
6. Your browser displays your attendance.

| Component | Role |
|---|---|
| Student laptop | Client device |
| Web browser | Client application |
| College web server | Provides website service |
| Database server | Stores student information |
| Network | Carries requests and responses |

A real college system may use multiple servers, each performing a different job.

## 5.6 Difference Between Client and Server

| Feature | Client | Server |
|---|---|---|
| Main role | Requests services | Provides services |
| Communication | Sends requests | Receives and responds |
| Resources | Uses services | Shares services or resources |
| Example | Web browser | Web server |
| Number | Many clients can exist | One server can serve many clients |

### Easy analogy

Think about a restaurant:

- Customer asks for food.
- Restaurant receives the order.
- Kitchen prepares the food.
- Restaurant serves the food.

Similarly:

- Client sends a request.
- Server processes the request.
- Server sends a response.

## 5.7 Can One Computer Act as Both Client and Server?

**Yes!**

A computer can act as a client in one communication and as a server in another.

Example:

- Your laptop requests a webpage from a website. It acts as a **client**.
- You run a file-sharing service on your laptop and another computer requests a file from it. Your laptop acts as a **server**.

Therefore, client and server describe the role a device or application plays in a particular communication. They are not necessarily permanent types of computers.

## 5.8 Client–Server vs Peer-to-Peer

Another networking architecture is called **Peer-to-Peer (P2P)**.

| Client–Server | Peer-to-Peer |
|---|---|
| A server provides services to clients. | Peers can share resources directly. |
| Service management is often centralized. | Resource sharing is more distributed. |
| A server may serve many clients. | Each peer can act as both requester and provider. |
| Example: College portal. | Example: Direct file sharing between peers. |

---

# 6. Complete Example: A College Network

Let's combine everything studied in this topic.

Imagine a college has:

- Student laptops and smartphones.
- Faculty computers.
- A computer laboratory.
- Network printers.
- A college server.
- Switches and routers.
- Wired and wireless network interfaces.

### Simplified college network diagram

```mermaid
flowchart TB
    Internet((Internet))
    R[College Router]
    S[Network Switch]
    AP[Wi-Fi Access Point]
    PC1[Lab Computer 1]
    PC2[Lab Computer 2]
    PC3[Faculty Computer]
    P[Network Printer]
    Server[College Server]
    Phone[Student Smartphone]
    Laptop[Student Laptop]

    Internet --- R
    R --- S
    S --- PC1
    S --- PC2
    S --- PC3
    S --- P
    S --- Server
    S --- AP
    AP -. Wi-Fi .- Phone
    AP -. Wi-Fi .- Laptop
```

### Identify the components

| Component | Category | Role |
|---|---|---|
| Student laptop | End device | Accesses college resources |
| Faculty computer | End device | Shares and accesses information |
| Student smartphone | End device | Accesses Wi-Fi and online services |
| College server | End device | Provides services and stores data |
| Network printer | End device | Receives print jobs |
| Switch | Connecting device | Connects devices in the LAN |
| Router | Connecting device | Connects the college network to other networks |
| Wi-Fi access point | Connecting device | Allows wireless devices to join the LAN |
| Ethernet / Wi-Fi adapter | Network interface | Connects an end device to the network |
| Network protocols | Network software rules | Define how devices communicate |
| Browser | Client application | Requests website content |

> 💡 **Important:** A Wi-Fi access point provides wireless connectivity to a network. A home wireless router often combines an access point, Ethernet switch and router in one physical device.

---

# 7. Quick Revision Sheet

## 7.1 Important Definitions

| Term | Simple definition |
|---|---|
| Computer network | Connected devices that communicate and share resources |
| End device | Source or destination of network communication |
| Server | System that provides services to clients |
| Hub | Layer 1 device that repeats signals to other ports |
| Switch | Usually a Layer 2 device that forwards frames using MAC addresses |
| Router | Layer 3 device that forwards packets between IP networks |
| Network interface | Hardware or logical connection point to a network |
| NIC | Network Interface Card |
| MAC address | Link-layer address associated with a network interface |
| Network software | Programs and services that support network communication |
| Device driver | Software that helps the OS communicate with hardware |
| Protocol | Rules followed during communication |
| Client | Device or application that requests a service |
| Request | Message asking for information or a service |
| Response | Reply containing the result or requested information |

## 7.2 Important Differences

### End Device vs Connecting Device

- End device: Sends, receives or provides data/services.
- Connecting device: Connects network devices or forwards traffic.

### Hub vs Switch vs Router

- Hub: Repeats signals to all other ports.
- Switch: Uses MAC addresses to forward frames within a LAN.
- Router: Uses IP addresses and routing information to forward packets between networks.

### Hardware vs Software

- Hardware: Physical components such as NICs, cables, switches and routers.
- Software: Operating system services, drivers, applications and protocols.

### Client vs Server

- Client: Requests a service.
- Server: Provides a service.

## 7.3 One-Minute Memory Map

```mermaid
flowchart TD
    A[Computer Networks and Components]
    A --> B[Computer Network]
    A --> C[End Devices]
    A --> D[Connecting Devices]
    A --> E[Network Interface and Software]
    A --> F[Client-Server]
    B --> B1[Communication and sharing]
    C --> C1[Computer, phone, server]
    D --> D1[Hub, switch, router]
    E --> E1[NIC, MAC, drivers, protocols]
    F --> F1[Request and response]
```

---

# 8. Practice Questions

Try answering these questions without looking at the notes.

## A. Multiple Choice Questions (MCQs)

**1. What is a computer network?**

a) A single computer  
b) A group of connected devices that communicate  
c) A programming language  
d) An operating system  

**2. Which of the following is an end device?**

a) Router  
b) Switch  
c) Smartphone  
d) Hub  

**3. Which device forwards incoming signals to all other connected ports?**

a) Router  
b) Hub  
c) Server  
d) NIC  

**4. Which address does a typical Layer 2 switch use to forward Ethernet frames?**

a) IP address  
b) MAC address  
c) Email address  
d) Website address  

**5. Which device connects different IP networks?**

a) Hub  
b) Switch  
c) Router  
d) Keyboard  

**6. What is the full form of NIC?**

a) Network Internet Connection  
b) Network Interface Card  
c) New Internet Computer  
d) Network Internal Cable  

**7. Which command displays network interfaces on Linux?**

a) `mkdir`  
b) `ip link`  
c) `touch`  
d) `clear`  

**8. Which of the following is a network protocol?**

a) HTTP  
b) Monitor  
c) Keyboard  
d) Mouse  

**9. In client–server communication, who sends the request?**

a) Server  
b) Client  
c) Router only  
d) Switch only  

**10. Can a computer act as both a client and a server?**

a) Yes  
b) No  
c) Only on Wi-Fi  
d) Only on Linux  

## B. Short Answer Questions

1. Define a computer network.
2. Write any five purposes of a computer network.
3. What are end devices? Give three examples.
4. What is a server? Explain any two types of servers.
5. Explain the working of a hub.
6. What is a switch? How does it use a MAC address table?
7. What is a router? Why is it required?
8. Differentiate between a hub, switch and router.
9. What is a NIC?
10. Differentiate between wired and wireless network interfaces.
11. What is a MAC address?
12. What is network software?
13. What is a device driver?
14. Define a network protocol and give four examples.
15. Explain client–server communication with a diagram.

## C. Practical Thinking Questions

**1.** A college has 25 computers and one printer. The college wants all computers to use the same printer. What networking benefit does this demonstrate?

**2.** Your laptop is connected to Wi-Fi. Which component provides the wireless network interface?

**3.** Computer A sends data to Computer B on the same LAN. Which device commonly forwards the Ethernet frame using a MAC address table?

**4.** Your home laptop accesses a website outside your local network. Which device forwards packets towards other networks?

**5.** You open a college student portal and check your attendance. Identify the client, web server and database server.

---

## ✅ Final Summary

A computer network connects devices so that they can communicate and share resources.

- **End devices** are the source or destination of communication.
- **Connecting devices** help devices connect and forward network traffic.
- A **hub** repeats signals to other connected ports.
- A **switch** forwards Ethernet frames using MAC addresses.
- A **router** forwards packets between IP networks.
- A **network interface** provides a connection point to a network.
- **Network software** manages communication and provides protocols and services.
- A **client** requests a service, while a **server** provides it.

> 🎯 **The most important concept:** Network communication requires devices, connections, interfaces, software and agreed rules. These components work together to make services such as websites, messaging, file sharing and online portals possible.

---

**End of Topic 2: Computer Networks and Network Components**
