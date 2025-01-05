# What is CEF (Cisco Express Forwarding)?
Cisco Express Forwarding is a Cisco-proprietary form of layer 3 forwarding (packet switching) intended for growing networks with varying / dynamic traffic patterns.

## Notes on Packet Switching

Packet Switching can be either very efficient or very inefficient for the CPU.

Process Switching (the oldest method for Packet Switching back in the 1980s - 1990s) would analyze every packet using the Router's CPU, compare each packet to the Routing table, and forward those packets out to the correct interface.

This became incredibly inefficient with much faster networking standards (eg. Gigabit and 10 Gigabit Ethernet).

Common uses for Process Switching:

* SSH-ing into a router
* Debugging a packet

