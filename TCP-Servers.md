## Event Queues
Much of the NodeJS architecture is built around the use of events. All objects that emit events in NodeJS are instances of the EventEmitter constructor. EventEmitter’s are a great way to handle controlling asynchronous events. Functions can be registered as listeners for an event on instances of the EventEmitter class. These instances can emit events and pass the listener’s data.

## OSI Model "Open Systems Interconnection Reference Model"
 Over time, several different conceptual models have also been developed to help describe the different networking solutions.

 The seven layer OSI model has continued to accurately describe the different processes in computer networking, and is still widely used as a point of reference while working in networked systems today

|#   | Layer    |Function                                                                | Examples      |
|----|:----------:|:----------------------------------------------------------------------:|--------------:|
| 1  | Physical   | transmission and reception of raw data streams over a physical medium  | USB, Bluetooth|    
|2   |	Data Link | Reliable transmission of frames between to physical layer nodes        |Ethernet       |
| 3  | Network    | Managing the network through addressing, routing, and traffic control  | IP and ICMP   |
| 4  | Transport  | Reliable transmission of data between points on a network              |  TCP and UDP  |
| 5  | Session    | Manages a session though passing data back and fourth                  | NetBios &(RPC)|
| 6  | Present    | Data translating, including encryption, character encoding             | Strings encod |
| 7  |Application | Height Level APIs                                                      | HTTP          |

## Internet Protocol Suite
 It is the conceptual model for the protocols used by the internet. It is often referred to as TCP/IP because the IP and TCP were the original protocols in the suite. It is described using four layers - Link, Internet, Transport, and Application.

| Layer        | Function                                                                          | Examples         |
|--------------|:---------------------------------------------------------------------------------:|-----------------:|
| Application  | Provides high level data exchange for use in user application development         | HTTP             |
| Transport    | Provides process to process data exchange                                         | TCP, UDP, µTP    |
| Internet     | Maintains computer addressing and identification and manages packet routing       | IPv4, IPv6, ICMP |
|Link layer    | Used to move packets between two different hosts                                  | MAC, ARP, DSL    |

## TCP " Transmission Control Protocol"
It is widely used by application layer protocols in the Internet Protocol Suite. TCP creates a two way communication between two hosts and provides reliable, ordered, and error checked byte streams between the applications. TCP data transfers manage network congestion and use flow control to limit the rate a sender transfers data to guarantee reliable delivery. Each IP packet between the hosts carries a single TCP Segment. A TCP segment is made up of header and data sections.

#### TCP HEADER
The TCP Header is used at each end to control the type of interaction being sent. It contains the following information