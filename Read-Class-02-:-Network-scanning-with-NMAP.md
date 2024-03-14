**# Network scanning with NMAP**

Network scanning is a powerful tool that will help us cybersecurity professionals to map, scan and analyze different networks and which ports are open. Nmap looks like a simple command, but the information that we can retrieve from it can serve us for different purposes like security analysis and network troubleshooting. 

**# Network scanning with NMAP**

[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)
What is a port? Describe it with an analogy that would help a family member understand.
As an individual with a background in hospitality, I think this analogy fits just perfectly. Imagine a hotel with multiple rooms and facilities, each offering different services to the guests. These different rooms are the ports. 
What does a port scanner send to a port to check the current status?
A port scanner sends a packet of network data to a port to check the current status.
When a port scanner sends a request to connect, what are the three possible responses? Describe them.
The 3 possibilities of response are: 
Open, accepted: the computer is ready to assist you
Closed, not listening: port is in use or unavailable
Filtered, dropped, blocked: no response at all

# **What is the difference between TCP and UDP?**
Transmission Control Protocol (TCP) and User Datagram Protocol (UDP) are both protocols of the transport layer.
 TCP is a connection-oriented protocol and it’s used in providing reliable delivery services. Some of the main advantages are the ability to maintain connection between sender and receiver and to ensure data is being all sent and in a particular order.
UDP, on the other hand, is an unreliable and connectionless protocol. It is mainly used for sending packets with no much concern about the flow and error control. Real time applications, like streaming, use the UDP protocol.

**# Common Ports**

List and describe the ports used for the following:
Telnet - TCP 23 telnet allows users to connect to port 80 of a website and download the HTML source code to the terminal. 
SSH - TCP 22 It manages systems and applications remotely and allows others to use another computer and perform several functions. It is a cryptographic network protocol and uses the client/server model
DNS - TCP and UDP 53 A DNS system consists of two parts: a server and a resolver. The server keeps information about which DNS names correspond to which IP addresses. A Resolver is the software on the DNS client who is asking the server for information.
SMTP - TCP 25 (plaintext) and 587(encrypted) used by mail servers and other [message transfer agents](https://en.wikipedia.org/wiki/Message_transfer_agent) to send and receive mail messages.
HTTP - TCP 80 is an application layer protocol designed to transfer information between networked devices.
HTTPS - TCP 443 and 8443 allow internet users to transmit data via a secure connection encrypted using an SSL/TLS certificate. The most common examples are ports 443 and 8443.RDP
Ping - there is no specific port number associated with ping. Ping is part of the protocol ICMP, located in the network layer so there is no port associated.