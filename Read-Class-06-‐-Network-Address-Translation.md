# Read Class 06: Network Address Translation

My personal note on this topic is that NAT, in a way, saved the Internet. It was a genius move, the ability of translating multiple private IP addresses into a single one when it comes to accessing the external network (Internet). Also, It’s never too much to emphasize the excitement of the learning journey I’ve been experiencing. This concept of NAT just added (again) an extra layer of knowledge that, little by little, is taking us to a deeper sense of really understanding what’s going on.

## Reading
### What is the main purpose for implementing NAT on a network?

NAT stands for network address translation. It’s a way to map multiple private addresses inside a local network to a public IP address before transferring the information onto the internet. Currently there are more than 200 billion devices on the Internet, something incompatible with the capacity of the number of IP addresses that can be created with IPv4, which are only around 4 billion. Therefore, NAT was created to conserve the IP addresses, by consolidating multiple private IP addresses into one public IP address. This helps to keep more public IP addresses available even while private IP addresses proliferate. 
Last but not the least important, with NAT, security is enhanced  by hiding internal IP addresses from external networks.

### At what layer of the OSI model does NAT happen?

NAT happens at the layer 3 (Network) of the OSI model.

### What happens to packets when NAT runs out of addresses in the pool of available IPs?

This phenomenon is called **“NAT exhaustion”**, which can lead to various consequences such as:
Inability to establish new connections
Connection Drop or Timeout: existing connection can be dropped because NAT will try to provide one of the IP addresses already being used, causing disconnection of the device that was using that IP;
Therefore, the packets will be handled differently:
      -     Packet Dropping: NAT will drop the packets if it cannot allocate an available IP        address from its pool. This can result in connection failures or timeouts for those packets.
      -     Queueing or Delay: increased latency and delay, while NAT is still figuring which IP address to assign.

### What disadvantage does using NAT pose for routers?

         
The main disadvantages that NAT poses to routers are:
     -      Complicates tunneling protocols such as IPsec, because IPsec relies on the original IP addresses and headers for secure communication. 
     -      NAT will interfere on the normal routing function by modifying the transport layer information, such as port numbers.
