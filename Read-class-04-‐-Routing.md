# [VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)
1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?

The network mode in Virtual Box capable of doing so is Not Attached.
When a network adapter is set to "Not Attached" mode, it means that the adapter is present in the virtual machine, but it is not connected to any physical or virtual network. It's like having an unused network adapter in the virtual machine's configuration. In this mode, the virtual machine is unaware of any network adapter and does not have network connectivity. This mode is useful in situations where you want the virtual machine to be completely isolated from the network, for security, testing, or network configuration purposes. (However, I found that “Disconnected” mode does pretty much the same).

2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?

The network mode that would suit best for this purpose would be Bridged mode.
 By configuring the VM to use Bridged mode, it will obtain an IP address from the local DHCP server, just like any other device on the network. This allows other devices on the LAN to communicate directly with the VM server as if it were a physical machine on the network. To sum up, Bridged mode is the preferred choice because it easily integrates the VM into the existing network infrastructure.

3. What are the three options of promiscuous mode and what does each do?

In the context of networking and virtualization, Promiscuous mode refers to a mode of operation for a network interface controller (NIC) that allows the NIC to intercept and read all network traffic that it receives, regardless of whether the traffic is intended for the NIC's specific MAC address. Promiscuous mode is often used for network monitoring and analysis purposes.
In VirtualBox, the three promiscuous mode options are:

Deny: Default mode. Adapter only receives traffic addressed to it.
Allow VMs: Adapter receives all traffic on its network segment.
Allow All: Adapter receives all traffic on the physical network.

4. What is Port Forwarding?

Port forwarding is a way to make services on a home network, like a web server or game server, accessible from the internet. It works by directing incoming internet traffic to specific devices or computers on a network, allowing us to access those services remotely. It's like setting up a pathway through the router to let external requests reach the right place inside the network. This is handy for things like hosting websites, accessing files remotely, or playing games online from an outside environment.

Personal reflection:

Understanding all Virtual Box network settings is indeed a great way to perform multiple services and actions in a more isolated and secure environment. In the near future I would like to be capable of creating and designing several networks from scratch depending on some specific needs and requisites.

## Things I want to know more about

I would like to see all these network modes working on a Cisco Packet Tracer environment for example.