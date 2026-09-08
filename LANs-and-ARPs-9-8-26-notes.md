### Local Area Network
## Remember - a LAN allows connections of devices on the same local network
## Means that devices on a LAN can only communicate "NIC-to-NIC"
## NICs will only pay attention to packets with its own MAC address as the Destination MAC
## OR - Layer 2 Broadcasts with all FF's in the Destination MAC
### LAN- HUBs
## LANs have evolved from using a linear bus to then a "Star" Bus - which really took the linear model and put it in Star from with Hubs
### Hubs
## Hubs are "dumb" Layer 1 devices
## they do not inspect any packet addresses - just send all packets out all ports
## The NICs will accept or discard based on the NIC
### LAN Devices-Switches
## Most modern LANs use a "switched star" topology
## In these networks, "switches" connect devices
## Switches are Layer 2 devies - and inspect packets for MAC addresses
## Keep track of what MAC addresses are connected to which physical ports.
### Switch lookup tables
## Switches store MAC address and Port information in a table
# Different Names for table
CAM Table
MAC Table
Lookup Table
## In diagram:
# C sending to A
# Switch knows to just send to Port 2
### how do switched build Table
## Learn addresses by watching packets
## When switch is first turned on, it acts like a hub until table is built
## When switches don't know a MAC, it will "flood" out all ports, like a hub
### Hubs versus Switches
## Ethernet Hubs (Obsolete)
# Layer 1 device - Only examine the bits

### Address Resolution Protocol
## Imagine computer A wants to communicate with computer C, how does it know Computer C's MAC address
## Computer A only knows computer C's IP address (hostname) but NICs will only pick up packets with their MAC address, so Computer A has to get computer 's MAC address