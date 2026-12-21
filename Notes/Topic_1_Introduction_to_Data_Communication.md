# Topic 1: Introduction to Data Communication

> **Computer Networks | Beginner-friendly notes**
>
> These notes explain data communication using simple language, everyday examples, diagrams, and colourful revision boxes.

---

## Learning goals

After studying this topic, you should be able to:

- Explain the meaning and purpose of data communication.
- Identify the five basic components of data communication.
- Explain delivery, accuracy, timeliness, and jitter.
- Recognise data communication in everyday applications.
- Differentiate simplex, half-duplex, and full-duplex communication.

---

# 1. Meaning and Purpose of Data Communication

## 1.1 First, what is data?

**Data** means information that can be stored, processed, or communicated by a computer.

Examples:

- Text messages
- Photographs
- Videos
- Audio and voice notes
- Documents and PDF files
- Payment information

Computers represent digital information using **binary digits: 0 and 1**. For example, text, images, and audio are encoded into digital form so that devices can store and transmit them.

## 1.2 What is communication?

**Communication** is the process of exchanging information between two or more people or devices.

For example, when you tell your friend, “I will meet you at 10 AM,” you are communicating information.

## 1.3 What is data communication?

**Data communication is the process of exchanging data or information between two or more devices through a transmission medium.**

In simple words:

> Data communication happens when one device sends information and another device receives it.

### A simple example

You are in Indore and your friend is in Delhi. You send your friend a WhatsApp message:

> “Hello! How are you?”

Your phone sends the message through a network. The message travels through communication infrastructure, and your friend's phone receives it.

That exchange of information is **data communication**.

### Basic data communication diagram

```text
       SENDER                         RECEIVER
    Your phone                       Friend's phone
        |                                  ^
        |                                  |
        +------ Communication network -----+
                    Message
```

A more detailed view:

```mermaid
flowchart LR
    A["📱 Sender<br/>Your phone"] --> B["🌐 Communication network<br/>Transmission path"]
    B --> C["📱 Receiver<br/>Friend's phone"]
```

## 1.4 Purpose of data communication

Why do we need data communication? Let's understand its main purposes.

### A. Sharing information

Data communication allows people and devices to exchange information.

Examples:

- Sending a PDF to a friend.
- Sharing photographs.
- Sending emails.
- Transferring documents.

### B. Fast communication

Information can be exchanged quickly even when people are far apart.

**Example:** Sending a message from India to the USA in a few seconds.

### C. Sharing resources

Devices connected to a network can share resources.

**Example:** Thirty computers in a computer lab can use one shared network printer instead of having thirty separate printers.

### D. Remote access

A person can access information or another computer from a different location.

Examples:

- Accessing a college Learning Management System (LMS) from home.
- Connecting to an office computer remotely.
- Accessing files stored on a cloud server.

### E. Online transactions

Data communication makes digital transactions possible.

Examples:

- UPI payments
- Internet banking
- Online shopping
- ATM transactions

## 1.5 Where are computer networks and data communication used?

| Place / Area | Examples |
|---|---|
| Schools and colleges | Sharing notes, LMS, online exams, printing |
| Banks | ATM transactions, online banking, money transfers |
| Hospitals | Patient records, reports, appointments |
| E-commerce | Online shopping, payments, order tracking |
| Homes | Wi-Fi, smart TVs, phones, laptops |

## 1.6 Data communication vs. computer network

These two terms are related, but they do not mean exactly the same thing.

| Data Communication | Computer Network |
|---|---|
| The process of exchanging data. | A group of connected devices. |
| Focuses on transferring information. | Focuses on connecting devices. |
| Example: Sending a message. | Example: A home Wi-Fi network. |

**Easy analogy:**

- **Computer network:** The road system.
- **Data communication:** The movement of vehicles carrying goods on those roads.

A network provides the connection and infrastructure. Data communication uses that connection to exchange information.

> 🟦 **Remember:** A computer network connects devices. Data communication is the exchange of information between devices.

---

# 2. Basic Components of Data Communication

For data communication to take place, five basic components are involved:

1. Sender
2. Receiver
3. Message
4. Transmission medium
5. Protocol

## 2.1 Overview diagram

```mermaid
flowchart LR
    A["📤 Sender"] --> B["📦 Message"]
    B --> C["🛣️ Transmission medium"]
    C --> D["📥 Receiver"]
    E["📋 Protocol<br/>Rules followed during communication"] -.-> A
    E -.-> D
```

The diagram is a simplified learning model. In real networks, data may pass through several devices and links before reaching its destination.

## 2.2 Sender

**Definition:** A sender is a device or entity that sends data or information to another device.

In simple words, the sender is the person or device that starts communication by sending information.

**Example:** You type a WhatsApp message on your phone and press Send. Your phone is the sender.

Other examples:

- A laptop sending an email.
- A computer sending a document to a printer.
- A CCTV camera transmitting video to a monitoring system.
- A microphone sending audio data to a computer.

> 🟩 **Remember:** The sender does not have to be a human. It can be any device capable of sending data.

## 2.3 Receiver

**Definition:** A receiver is a device or entity that receives data or information sent by the sender.

In simple words, the receiver is the intended person or device that gets the information.

**Example:** Your friend's phone receives the WhatsApp message you sent. Your friend's phone is the receiver.

Other examples:

- A laptop receiving an email.
- A printer receiving a print command.
- A computer receiving a file.
- A television receiving a broadcast signal.

> 🟩 **Remember:** The receiver gets the transmitted data and processes or displays it.

## 2.4 Message

**Definition:** A message is the actual information or data being communicated between the sender and receiver.

In simple words:

> Whatever information you want to send is called the message.

**Example:** You send this message:

> “Good Morning! Have a nice day.”

Here:

- Sender: Your mobile phone
- Receiver: Your friend's mobile phone
- Message: “Good Morning! Have a nice day.”

### Types of messages

| Message type | Examples |
|---|---|
| Text | SMS, emails, documents |
| Image | JPG and PNG photographs |
| Audio | Voice notes, music |
| Video | Movies, video clips |

A message is not necessarily text. It can contain any kind of information.

## 2.5 Transmission medium

**Definition:** A transmission medium is the physical path or channel through which data travels from the sender to the receiver.

In simple words, it is the **road on which data travels**.

### Example: Sending a parcel

Imagine you want to send a parcel to your friend.

- You are the sender.
- Your friend is the receiver.
- The parcel is the message.
- The road or railway is the transportation path.

Similarly, data needs a path to travel from one device to another. That path is called the transmission medium.

### Types of transmission media

There are two major types:

#### A. Guided / Wired media

Data travels through a physical cable.

Examples:

1. **Twisted pair cable** – commonly used in Ethernet networks.
2. **Coaxial cable** – used in some cable communication systems.
3. **Optical fibre cable** – carries data as light signals and is used for high-speed communication.

#### B. Unguided / Wireless media

Data travels through electromagnetic waves without a physical cable connecting the communicating devices.

Examples:

1. **Radio waves** – used by Wi-Fi and mobile communication.
2. **Microwaves** – used in several wireless communication links.
3. **Infrared** – used in some short-range communication systems, such as traditional TV remotes.

| Example | Transmission medium |
|---|---|
| Computer connected using Ethernet | Usually twisted pair cable |
| Fibre internet connection | Optical fibre |
| Mobile network | Radio waves |
| Wi-Fi connection | Radio waves |
| Traditional TV remote | Infrared |

> 🟨 **Important:** Wireless does not mean data travels without a medium. Wireless data travels through space using electromagnetic waves.

## 2.6 Protocol

**Definition:** A protocol is a set of rules that controls how data is communicated between devices.

In simple words, a protocol is a common set of communication rules that devices follow.

### Real-life example

Imagine two people are trying to talk:

- Person A speaks Hindi.
- Person B understands only English.

They may have difficulty communicating because they do not share a common language.

Similarly, computers need agreed rules to exchange information properly.

Protocols define rules such as:

- How data should be formatted.
- How devices identify each other.
- How communication begins and ends.
- How errors are detected or handled.
- How data is sent and received.

### Some important network protocols

| Protocol | Main purpose |
|---|---|
| HTTP | Communication used to access web pages |
| HTTPS | Secure communication with websites |
| FTP | File transfer |
| TCP | Reliable, ordered delivery of data |
| IP | Addressing and routing packets |
| SMTP | Sending email |

Do not worry about memorising every protocol now. They will be studied in more detail later.

> 🟪 **Remember:** A protocol defines the rules that devices follow so they can communicate correctly.

## 2.7 All five components in one example

Suppose you send a photograph to your friend through WhatsApp.

| Component | Example |
|---|---|
| Sender | Your mobile phone |
| Receiver | Your friend's mobile phone |
| Message | The photograph |
| Transmission medium | Wi-Fi or mobile network radio link, plus other network links |
| Protocol | WhatsApp's application-level communication mechanisms and underlying network protocols |

**Quick memory trick:**

- Sender = Who sends?
- Receiver = Who receives?
- Message = What is sent?
- Transmission medium = Through what path?
- Protocol = According to which rules?

---

# 3. Characteristics of Data Communication

Is simply sending data from one device to another enough?

Imagine you send an important PDF to your friend, but:

- It reaches the wrong person.
- Some information is corrupted.
- It arrives too late.
- Audio packets arrive at irregular intervals during a call.

Communication would not be satisfactory.

Successful data communication has four important characteristics:

1. Delivery
2. Accuracy
3. Timeliness
4. Jitter

## 3.1 Delivery

**Definition:** Data communication must deliver data to the correct destination or intended receiver.

In simple words:

> Data must reach the person or device for whom it is intended.

### Example

You want to send an assignment to your teacher at `teacher@college.com`, but you accidentally send it to `student@college.com`.

The email was sent, but it reached the wrong person. This is a delivery problem.

**Other examples:**

- Sending a WhatsApp message to the correct contact.
- Sending money to the correct UPI ID.
- Sending a document to the correct email address.
- Sending a print command to the intended printer.

> 🟩 **Remember:** Delivery = Right destination.

## 3.2 Accuracy

**Definition:** Data communication must deliver data accurately, without errors, loss, or unwanted changes.

In simple words:

> The receiver should get the correct information that the sender intended to send.

### Example

Original message:

`Your exam is on Monday at 10 AM.`

Received message:

`Your exam is on Sunday at 10 AM.`

The information has changed. This is an accuracy problem.

### Why can data become inaccurate?

Possible reasons include:

- Transmission errors.
- Electrical or electromagnetic interference.
- Damaged communication equipment.
- Data corruption during transfer.

Communication systems use error-detection and error-correction techniques to help identify and handle transmission errors.

**Other examples:**

- A photograph should not have corrupted pixels.
- An audio file should not contain unwanted distortion.
- A bank transaction should process the correct amount.
- A document should arrive without unwanted changes.

> 🟩 **Remember:** Accuracy = Correct information.

## 3.3 Timeliness

**Definition:** Data communication must deliver data within the required time. Data that arrives too late may become useless.

In simple words:

> Data should reach the receiver when it is needed.

### Example 1: Online video calling

Imagine you are attending an online lecture. Your teacher asks a question, and you reply. But your voice reaches the teacher 30 seconds later.

The conversation becomes difficult because the response is delayed.

### Example 2: Online gaming

You press the fire button, but your action reaches the game server several seconds later. Your opponent may have already moved away.

### Example 3: Live stock market updates

If the price shown on your screen is 20 minutes old, it may not be useful for someone who needs current information.

Timeliness is especially important in:

- Video conferencing.
- Online gaming.
- Live sports streaming.
- Stock market updates.
- Real-time monitoring systems.

> 🟩 **Remember:** Timeliness = Data arrives at the right time.

## 3.4 Jitter

Jitter is a little more difficult, so let's understand it slowly.

**Definition:** Jitter is the variation in the delay of packets during data transmission.

In simple words:

> Jitter means that packets do not arrive at consistent time intervals.

### First, what is a packet?

A **packet** is a small unit of data sent across a network. Large messages and files are commonly divided into smaller units for transmission.

### Example

Imagine your phone is receiving audio packets during a video call.

| Packet | Illustrative arrival delay |
|---|---:|
| Packet 1 | 10 ms |
| Packet 2 | 12 ms |
| Packet 3 | 11 ms |
| Packet 4 | 50 ms |
| Packet 5 | 15 ms |

The first three packets have similar delays. Packet 4 takes much longer. The delays are varying, which is an example of jitter.

### Simple timing illustration

```text
More consistent arrival:
Packet 1     Packet 2     Packet 3     Packet 4
   |------------|------------|------------|

Variable arrival:
Packet 1  Packet 2                 Packet 3    Packet 4
   |--------|-------------------------|----------|
```

### What happens when jitter is high?

You may experience:

- Broken or choppy audio.
- Video freezing.
- Uneven voice playback.
- Lag during online gaming.

Jitter is important in:

- WhatsApp voice and video calls.
- Zoom and Google Meet.
- Online gaming.
- Live audio and video streaming.
- Internet-based telephone systems (VoIP).

### Difference between delay and jitter

Imagine two situations:

**Situation A:** Every packet takes exactly 100 ms to arrive.

**Situation B:** Packets take 20 ms, 80 ms, 150 ms, and 40 ms to arrive.

- In Situation A, the delay is 100 ms and is consistent.
- In Situation B, the delay varies significantly.

| Delay | Jitter |
|---|---|
| How long data takes to arrive. | How much the packet delay varies. |
| A constant delay can be high. | Jitter depends on variation in delay. |

> 🟩 **Remember:** Delay = How late? Jitter = How much does the delay vary?

## 3.5 Comparison of all four characteristics

| Characteristic | Meaning | Main question |
|---|---|---|
| Delivery | Data reaches the correct destination. | Did it reach the right person? |
| Accuracy | Data reaches without errors. | Is the data correct? |
| Timeliness | Data reaches when needed. | Did it arrive on time? |
| Jitter | Variation in packet arrival delay. | Did packets arrive consistently? |

### One example combining all four

Imagine you are attending an online class.

| Characteristic | What should happen? |
|---|---|
| Delivery | Teacher's audio and video should reach your device. |
| Accuracy | Teacher's words and video should not be corrupted. |
| Timeliness | Audio and video should arrive in time for the live lecture. |
| Jitter | Packets should arrive at reasonably consistent intervals. |

All four characteristics contribute to a good communication experience.

---

# 4. Simple Examples of Data Communication

Now let's connect the theory with everyday applications.

## 4.1 Sending a WhatsApp message

Imagine you are in Indore and your friend is in Delhi. You send:

`Hey! How are you?`

### Step-by-step working

1. You type a message.
2. You press Send.
3. Your phone prepares the message for transmission.
4. Data travels through Wi-Fi or mobile data and network infrastructure.
5. WhatsApp's systems help deliver the message.
6. Your friend's phone receives and displays it.

### Identify the five components

| Component | WhatsApp example |
|---|---|
| Sender | Your mobile phone |
| Receiver | Your friend's mobile phone |
| Message | “Hey! How are you?” |
| Transmission medium | Wireless links and network infrastructure |
| Protocol | WhatsApp application-level mechanisms and underlying network protocols |

### Characteristics involved

- **Delivery:** The message should reach your friend's account.
- **Accuracy:** Your friend should receive the correct message.
- **Timeliness:** The message should arrive without unnecessary delay.
- **Jitter:** Especially relevant to voice messages and calls, where packet timing matters.

## 4.2 Sending an email

Suppose you want to send your assignment PDF to your teacher.

### Step-by-step working

1. You open Gmail.
2. You enter the receiver's email address.
3. You write the subject and message.
4. You attach the PDF.
5. You click Send.
6. Your email travels through internet infrastructure.
7. The recipient's email service receives it.
8. Your teacher opens the email and downloads the attachment.

### Identify the five components

| Component | Email example |
|---|---|
| Sender | Your laptop or mobile |
| Receiver | Teacher's email system/device |
| Message | Email text and PDF attachment |
| Transmission medium | Network links, including wired and wireless links |
| Protocol | SMTP for sending; IMAP or POP3 can be used for receiving |

**Interesting fact:** SMTP stands for Simple Mail Transfer Protocol. It is used to send emails.

## 4.3 Video calling

Imagine you are attending an online class using Google Meet.

Your teacher is speaking, and you can see them on your laptop screen.

Unlike a text message, a video call involves continuous exchange of information.

Your device sends:

- Your voice.
- Your video.
- Actions such as muting or turning on your camera.

At the same time, your device receives similar information from other participants.

### Step-by-step working

1. Your camera captures video.
2. Your microphone captures your voice.
3. Your device converts the information into digital data.
4. The data is divided into packets for transmission.
5. Packets travel through the network.
6. Other participants' devices receive the packets.
7. Their devices process the data and play your audio and video.

The same process happens in the opposite direction.

**Important:** Video calling involves two-way communication. Both participants can send and receive data.

### Identify the five components

| Component | Video call example |
|---|---|
| Sender | Your device, camera and microphone |
| Receiver | Other participants' devices |
| Message | Audio and video |
| Transmission medium | Wi-Fi, Ethernet or mobile network |
| Protocol | Protocols such as RTP, along with other application and network protocols |

### Important characteristics

- **Timeliness:** Your voice should reach others quickly.
- **Jitter:** Audio packets should arrive at reasonably consistent intervals.

High jitter can make your voice sound broken or robotic.

## 4.4 Downloading a file from the internet

Suppose you want to download a Java PDF from your college LMS.

### Step-by-step working

1. You open the college website.
2. You select the PDF.
3. Your laptop sends a request to the server.
4. The server processes the request.
5. The server sends the file data back.
6. Your laptop receives the data.
7. The PDF is saved on your device.

**Important observation:** Your laptop acts as both a sender and a receiver.

- It sends a request to the server.
- It receives the PDF from the server.

Similarly, the server receives the request and sends the file.

### Identify the five components

| Component | File download example |
|---|---|
| Sender | Web server, when sending the file |
| Receiver | Your laptop |
| Message | PDF file |
| Transmission medium | Internet network infrastructure |
| Protocol | HTTPS, commonly used for secure web communication |

A downloaded file should also be checked for integrity. A corrupted file may not open or may not contain the intended information.

## 4.5 Online payment using UPI

Suppose you purchase something worth ₹500 at a shop. You scan the QR code using Google Pay or PhonePe and enter ₹500.

### Step-by-step working

1. You scan the shop's QR code.
2. You enter the amount.
3. You authorise the payment using your UPI PIN.
4. Your payment application communicates with the relevant payment infrastructure.
5. The payment request is processed through the banking and UPI systems.
6. The transaction status is returned.
7. You and the shop receive the payment result.

### Identify the five components

| Component | UPI example |
|---|---|
| Sender | Your payment application/device |
| Receiver | Payment infrastructure and relevant bank systems |
| Message | Payment request containing transaction details |
| Transmission medium | Internet/mobile network |
| Protocol | UPI-related communication and security standards, along with underlying network protocols |

### Important characteristics

- **Delivery:** The payment request must reach the intended payment system.
- **Accuracy:** The correct amount and transaction details must be processed.
- **Timeliness:** Payment confirmation should arrive quickly.
- **Jitter:** Less central than in a live video call because payment is not continuous real-time media.

## 4.6 Comparison of everyday examples

| Application | Message | Main purpose |
|---|---|---|
| WhatsApp | Text, images, audio | Personal communication |
| Email | Text and attachments | Formal communication |
| Video call | Audio and video | Real-time communication |
| File download | PDF, software, files | Data transfer |
| UPI payment | Transaction information | Digital payment |

---

# 5. Modes of Data Communication

When two devices communicate, information can travel in different directions.

There are three communication modes:

1. Simplex
2. Half-duplex
3. Full-duplex

## 5.1 Simplex mode

**Definition:** In simplex communication, data travels in only one direction.

One device sends information, and the other device only receives it.

```mermaid
flowchart LR
    A["📡 Sender"] -->|"Data flows one way"| B["📺 Receiver"]
```

### Example: Traditional television broadcasting

- A TV station broadcasts a programme.
- Your television receives it.
- Your television does not send the programme back to the broadcasting station.

Other examples:

- Traditional radio broadcasting.
- A basic one-way public announcement system.

> 🟦 **Remember:** Simplex = One direction only.

## 5.2 Half-duplex mode

**Definition:** In half-duplex communication, both devices can send and receive data, but not at the same time.

```mermaid
flowchart LR
    A["📻 Device A"] <-->|"Both directions, but take turns"| B["📻 Device B"]
```

### Example: Walkie-talkie

Imagine two security guards communicating using walkie-talkies.

- Person A speaks while Person B listens.
- Then Person B speaks while Person A listens.
- They take turns communicating.

> 🟨 **Remember:** Half-duplex = Both directions, one at a time.

## 5.3 Full-duplex mode

**Definition:** In full-duplex communication, both devices can send and receive data simultaneously.

```mermaid
flowchart LR
    A["📱 Device A"] -->|"Sending"| B["📱 Device B"]
    B -->|"Sending at the same time"| A
```

### Example: Telephone call

You can speak while the other person is also speaking. Both sides can transmit and receive information at the same time.

> 🟩 **Remember:** Full-duplex = Both directions simultaneously.

## 5.4 Comparison of the three modes

| Feature | Simplex | Half-duplex | Full-duplex |
|---|---|---|---|
| Direction | One way | Both ways | Both ways |
| Simultaneous communication | No | No | Yes |
| Example | TV broadcast | Walkie-talkie | Telephone call |

### Easy trick to remember

- **Simplex:** One direction.
- **Half-duplex:** Both directions, one at a time.
- **Full-duplex:** Both directions, simultaneously.

---

# 6. Complete Revision: Important Definitions

| Term | Easy meaning |
|---|---|
| Data | Information such as text, images, audio, video, and files |
| Data communication | Exchange of data between devices through a transmission medium |
| Sender | Device or entity that sends data |
| Receiver | Device or entity that receives data |
| Message | Actual information being communicated |
| Transmission medium | Path through which data travels |
| Protocol | Rules followed during communication |
| Delivery | Data reaches the correct destination |
| Accuracy | Data reaches without errors or unwanted changes |
| Timeliness | Data reaches when it is needed |
| Jitter | Variation in packet arrival delay |
| Packet | A small unit of data transmitted over a network |

## 6.1 Quick memory sheet

```text
DATA COMMUNICATION
        |
        +-- Five basic components
        |      1. Sender
        |      2. Receiver
        |      3. Message
        |      4. Transmission medium
        |      5. Protocol
        |
        +-- Four characteristics
        |      1. Delivery
        |      2. Accuracy
        |      3. Timeliness
        |      4. Jitter
        |
        +-- Communication modes
               1. Simplex
               2. Half-duplex
               3. Full-duplex
```

---

# 7. Practice Questions

Try answering these questions without looking at the notes.

## A. Multiple-choice questions

1. What is data communication?
   - A. Installing software
   - B. Exchanging data between devices
   - C. Formatting a computer
   - D. Turning on a computer

2. Which component represents the actual information being transferred?
   - A. Sender
   - B. Receiver
   - C. Message
   - D. Protocol

3. Which of these is a guided transmission medium?
   - A. Radio waves
   - B. Infrared
   - C. Optical fibre cable
   - D. Microwaves

4. What is the main purpose of a protocol?
   - A. To provide electricity
   - B. To define communication rules
   - C. To store photographs
   - D. To connect a keyboard

5. A message reaches the wrong person. Which characteristic is affected?
   - A. Accuracy
   - B. Delivery
   - C. Jitter
   - D. Timeliness

6. All packets take exactly 100 ms to arrive. Is there necessarily high jitter?
   - A. Yes
   - B. No, because the delay is consistent
   - C. Yes, because packets are involved
   - D. None of these

7. Which protocol is commonly used for sending emails?
   - A. SMTP
   - B. FTP
   - C. HTTP
   - D. IP

8. A walkie-talkie is an example of:
   - A. Simplex
   - B. Half-duplex
   - C. Full-duplex
   - D. None of these

9. Which communication mode allows simultaneous communication in both directions?
   - A. Simplex
   - B. Half-duplex
   - C. Full-duplex
   - D. One-way

10. When downloading a PDF, your laptop:
    - A. Only sends information
    - B. Only receives information
    - C. Sends a request and receives the file
    - D. Does not communicate with a server

## B. Short-answer questions

1. Define data communication.
2. Explain the five basic components of data communication.
3. What is a transmission medium? Explain guided and unguided media with examples.
4. What is a protocol? Give four examples of network protocols.
5. Explain the four characteristics of data communication.
6. Differentiate between delay and jitter.
7. Explain simplex, half-duplex, and full-duplex communication with examples.
8. Explain how an email is sent from one device to another.

## C. Practical thinking questions

1. You send a message to the wrong WhatsApp contact. Which characteristic is affected?
2. Your friend receives a message with incorrect words. Which characteristic is affected?
3. During an online lecture, your voice reaches the teacher very late. Which characteristic is affected?
4. During a video call, the audio keeps breaking because packets arrive at irregular intervals. What is this problem called?
5. You use a walkie-talkie to communicate with another person. Which communication mode is being used?

---

# 8. Final Takeaways

Before moving to the next topic, make sure you can explain these points in your own words:

- Data communication means exchanging information between devices.
- Its five basic components are sender, receiver, message, transmission medium, and protocol.
- Its four important characteristics are delivery, accuracy, timeliness, and jitter.
- Everyday examples include WhatsApp, email, video calling, file downloads, and UPI payments.
- The three communication modes are simplex, half-duplex, and full-duplex.

> 🎯 **Study tip:** Do not just memorise the definitions. Take an example such as sending a WhatsApp message and identify the sender, receiver, message, medium, and protocol. Then explain delivery, accuracy, timeliness, and jitter using that example.
