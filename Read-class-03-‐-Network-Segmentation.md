# Network Segmentation
## [CIDR Block Notation Explained in 2 Minutes](https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

1. What is CIDR notation? a CIDR block?

CIDR stands for Classless Inter-Domain Routing.
In CIDR notation, an IP address is followed by a forward slash (/) and a number, which represents the number of significant bits in the network prefix. This number specifies the size of the network portion of the IP address.
CIDR block refers to a range of IP addresses specified using CIDR notation

2. How many octets are found in an IPv4 address?

4

3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?

The range goes from 0-255.

4. What does the final digit after the “/” represent in an IPv4 address?

“The final digit after the “/” represents how many bits make up the mask” (Nicholas.M, in CIDR Block Notation Explained in 2 Minutes)
The best way to understand it is with an example.
For example, the CIDR block 192.168.1.0/24 represents an IP address (192.168.1.0) and a network prefix length of 24 bits. This means that the first 24 bits of the IP address represent the network, and the remaining 8 bits represent the host (devices on the network).

5. How many IP addresses are in the CIDR block 10.0.0.0/24?
In this CIDR block, there are only 8 bits remaining for the host portion. This means that there are 2^8 combinations = 256. There are 2 IP addresses reserved: Network address, representing the first Ip address of this CIDR block→ 10.0.0.0 . And the Broadcast address is the last IP of the CIDR block→ 10.0.0.255

## [What Is Network Segmentation and Why Does It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)
1. In your own words, describe network segmentation.

I believe that network segmentation is a way of cutting a network into several different ones. The reasons why technicians do segmentation of networks are mainly related to security and about segmenting and isolating the main network into smaller ones depending on the organization of the company. (for example: each department of a company only have access to a smaller part of the network)

2. Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?

I don’t agree with this statement because, in my opinion, network segmentation serves as another protection layer against a criminal intrusion, so it’s still important. In case the threat actor finds a way in through that firewall, the whole system gets immediately compromised. However, if you add those extra layers of segmentation and protection, it can be disencouraging for the “hacker” to continue his pursuit.

3. What is a screened subnet?

A screened subnet, also called a “triple-homed” setup is a type of network architecture that includes three important components for security:
The first is a public interface that connects to the global Internet.
The second is a middle zone, often called a demilitarized zone, that acts as a buffer.
The third is an additional subnet that connects to an intranet or other local architecture.
Commonly used by enterprise systems that need additional protection from outside attacks.

4. Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?

These are examples of physical security measures.





























