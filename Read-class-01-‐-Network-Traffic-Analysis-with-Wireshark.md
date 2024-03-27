**Read Class 01 - Diogo Figueiredo | 13/03/2024**


## 1. What does “OSI” stand for?

OSI stands for Open System Interconnect. It was created by ISO in 1984, a company whose objective is to define the global standards for trusted good and services.

## **2. List the 7 layers of the OSI model and what each one is responsible for.**

The OSI model is composed of 7 layers:

1- Physical: the layer that represents the lowest level of abstraction. It consists of all the physical cables and materials involved in connection between the devices. These cables are responsible for the transmission of info in the form of bits. 
Examples of these components are Hubs, NIC, Ethernet Cables and Optical Fibers. Protocols such as Wifi, USB, Bluetooth and RJ45 are defined at this layer as well.

2. Data-Link: this layer is responsible for encoding and decoding the electrical signals into bits and the transmission of data between devices on the same network segment and defining the communication rules, knowN as protocols. It's divided in 2 sub-layers:
- MAC (Media Access Control) 
- LLC (Logical Link Control)
Apart from these, in essence, DLL is responsible for physical addressing, frame structure (organizing data into frames), error detection and correction, flow control (mechanisms to prevent overwhelming flow of data)

3. Network:  responsible for routing and forwarding data packets across different networks, ensuring data transmission between devices regardless of their physical locations.

4. Transport: This layer, also called "Heart of the OSI model" manages end-to-end communication and ensures reliable data (know as segments) delivery between hosts, providing mechanisms such as segmentation, flow control, and error recovery. The 2 protocols used are TCP (Transmission Control Protocol) and UDP (User Datagram Protocol). Both of them have advantages and disadvantages, depending on which type of situation they are used for.

5. Session: establishes, manages, and terminates sessions between applications, facilitating communication and coordination between them.

6. Presentation: known as Translation layer, responsible for data translation, encryption, and compression, ensuring that data exchanged between applications is in a way that can be understood across the different systems.

 7. Application:  represents the interface for the user to interact with the network. It encompasses protocols (SMTP - Single Mail Transfer Protocol) that support user applications, such as web browsers, email clients, and transferring files.




# **3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?**

Network Layer, Data Link Layer, and Physical Layer are considered the Lower Layers or Hardware Layers because they are related to the physical components that allow the communication in a network. Although transport layer is not included on this list, some sources include it as well, saying that hardware components like NIC and switches are involved to ensure reliable data delivery.

# **4. How can the OSI model be used in troubleshooting?**

Understanding OSI model is vital in order to know how to troubleshoot. Problems can occur at any layer so having a good understanding of what encompasses each one will help me make a diagnosis of what is possibly wrong.

# **What is Wireshark?**

Wireshark is a network protocol analyzer. This application is used for packet sniffing that involves 3 main things: packet capture, filtering and visualization.
From the point of view of an information security professional, Wireshark will help understand network traffic analysis, the protocols involved in different type of communications, troubleshooting issues and so on.
On the other hand, Wireshark doesn’t replace knowledge. It comes from the security professional's ability to analyze what this tool is showing and make the right decisions or implement any changes on the network if necessary.

# **What is a packet?**

A packet is a basic unit of data that is transmitted over a network. It consists of two main parts: the header and the payload.





# **What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?**

As mentioned above, Wireshark is used, ethically, by network and security professionals to capture, interpret, filter and inspect data packets to effectively troubleshoot. (“What is Wireshark and how to use it” in Comptia). I consider this the benevolent or well-meaning purposes.
However, placed in the wrong-intentioned hands, it can be misused for malicious activities such as: network sniffing, password cracking, network hijacking, denial of service (DoS), Network Reconnaissance and Man-in-the-Middle (MitM) Attacks. All these unauthorized actions violate privacy laws, computer security policies and ethical standards.




## Things I want to know more about
Have a look at some of the ISO certifications required for Cybersecurity roles;
      -     Simple tips on how I can defend myself against these type of malicious attacks.
