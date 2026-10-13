# Routing and routing protocols
## Why Routing
### Routers are devices that transfer packets between different networks
Ip network uses the Network ID portion of the IP address to identify the specific network
### Having no routers would be like having no post offices
There would only be 1 zip code for the entire network
All systems would be in the same Broadcast Domain
So, broadcast protocols like ARP would go to all systems
### Routers inspect the Layer 3 header of packets
### Makes decisions based on the IP network address information in the packet
## Switching and routing Tables
### Switching is Layer 2
Look at Layer 2 headers and monitor the MAC address
Switches keep track of MAC addresses and the ports they are on
Will forward packets to the appropriate port based on MAC
### Routing is Layer 3
Builds table of Network IDs and the IP of the nest router in that direction
Inspects packets for Network ID of IP address and forwards to the next router on the way
Doesn't need to know the whole path- just the next router
## Routing tables
### At a minimum, routers need to have:
Network address: the address of a network
Subnet Mask: The subnet mask for that network, so it knows how many bits are in the Network ID
Next Hop: Ip address of a neighboring router it can send the packet to to reach the network
Interface: Which of the routers own physical interfaces it can send the packet out of the reach the next hop
### May contain other data like distance (how many hops to the network) and preference if there are more than one entries for the same route