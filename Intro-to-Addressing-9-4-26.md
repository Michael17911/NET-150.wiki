# The MAC address
## How is the destination and source addresses for the data determined within a LAN?
## Networked devices, have an electronic hardware interface to the LAN called a Network Interface Card (NIC)
## NIC contains a unique network address called to MAC address
## The MAC address is 6 bytes (48 bits) in length.
## Displayed in 12 hexadecimal digits.
### Ex: 33:c4:d8:90:e2:fb
## A MAC address is a string of 48 1's and 0's
## They provide Layer 2 Addressing
## Used by NICs to send data from one device to the next.
## Users want to use addresses that are assigned logically (not automated at a factory like MAC addresses)
## Also need to use "logical" layer 3 addresses like IP Addressing
# IP Addressing
## MAC address provides the physical address for the NIC but no information as to its network location, what LAN, building, city, or country resides.
## IP addressing provides a solution to worldwide addressing.
# Network Addressing
## 3 components to a computers network address
## 1. Network ID: First part of IP Address
### Like: ZIP code
## 2. host ID: Second part of IP Address
### Like: Street address
## 3. MAC address: unique to every network adapter
### Also like a street address
# Network Addressing: IP Address
## 32 bit number
## Typically displayed as four 8-bit numbers with dots in between.
### Called dotted decimal notation
### Each 8-bit number is called an octet
## Binary IP Address: 10000001101010100001001011011100
## Translated to dotted decimal: 129.170.18.220
## IP Address includes both the Network ID and Host ID
## Network ID is always at the beginning.
### IP address is always 32 bits but the Network ID can be different lengths, anywhere from 8 to 30 bits,
### Host ID is whatever is left over
### Subnet Mask - defines how many bits are in the Network ID
## Example:
### Binary IP Address: 10000001101010100001001011011100
### Translated to dotted decimal: 129.170.18.220
### Subnet mask is /24, means first 24 bits are the Network ID
### Network ID is 129.170.18, Host ID is 220
## An organization "owns" 129.170.0.0/16
## Means they can assign any IP address from 129.170.0.1 to 129.170.255.254
## Subnet Masks also written in dotted decimal
### /16 is also 255.255.0.0
### /24 is 255.255.255.0
### Basically - all 1's for the Network ID
# OSI and Addressing
## Layer 3 of the OSI model (Network Layer) would have IP addresses of sender and reciever,
## Layer 2 (datalink layer) would have the MAC addresses of the current (source) and next hop (destination)
# Wireshark
## Popular tool for "capturing" network traffic
### also called "sniffing"
## Captures all traffic to and from local host
## Will parse packet "headers" and display the info in an organized way
## Can filter results to show specific sessions, protocols, hosts, etc
# Running Wirshark
## View interfaces under "capture"
### Will show you which NIC is processing traffic
## Smart Capture - let it run for a bit- stop capture
## View results:
### What activity are you seeing?
### can you interpret different layers of the OSI model?
# Wireshark Decode
## Wireshark will display the MAC Address in Ethernet Header, the IP Addresses, and - show the Hex/binary from actual packet
