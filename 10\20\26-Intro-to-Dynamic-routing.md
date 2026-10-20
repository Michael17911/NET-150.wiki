# Routing Tables
## At a minimum, router tables need to have:
### Network Address
### Subnet Mask
### Next Hop
### Interface
# How are Routing Tables Built
## Static
### Network admins type them into the router configuration
### Does not scale well with larger networks
## Dynamic
### Use protocols so that the routers can send routing table information to their neighbors
# Routing Protocols
## Routing protocols are just protocols
## Routers use the protocols to send info to one another about networks and how to access them
## Routers use the info to build their routing tables
## RIP as a Routing Protocol
### Routing Information Protocols
## Routers use "routing protocols" to exchange routing information with each other
### IGP is used to refer to the process running on routers inside an organizations network
### EGP is used to refer to the process running between routers bordering directly connected ISP networks
# What is an IGP?
## **Interior** Gateway Protocol
## Within an Organization
## Carries information about internal infrastructure prefixes
## Widely used IGPs:
### RIPv2
### OSPF
### ISIS
# What is an EGP?
## Exterior Gateway Protocol
## Used to convey routing information between Organizations
## De-coupled from the IGP
## Current widely-use EGP is BGP (Border Gateway Protocol)
# Why do we need an EGP
## Scaling to large network
### Hierarchy
### Limit scope of faliure
## Define Administrative Boundary
## Policy
### Control reachability of prefixes
### Merge separate organzations
### Connect multiple IGPs
# Dynamic IGP types
## Distance Vector - Like RIPv2
### Routers send out broadcasts/multicasts with their routing table
### Other routers listen, and update their tables accordingly
### Typically send tables every 30-60 seconds
### Routing preference is based solely on Hops (how many routers between networks)
### Very easy to configure - great for simple/smaller networks - but it's noisy (a lot of broadcasts), slow to coverage, does not scale to larger or more complex networks.
# Configuring RIPv2
## On cisco routers, configuring RIPv2 is pretty simple:
### 1. Enable RIP by using the router rip global config command
 R1(config)# router rip
### 2. Instruct the router to use RIPv2 with the version 2 command
R1(config-router)# version 2
### 3. Telling RIP which connected networks to advertise by using one or mmore network commands
R1(router-config)#network 192.168.3.0
R1(router-config)#network 192.168.1.0
# Link state IGP
## Alternative to Distance Vector protocols like RIP
### more popular method for IGP
### Routers figure out who their neighbors are
### After initial convergence - only send Hello's (keep-alives) and Link State updates with changes
### Uses more advanced route-selection metrics (notably - bandwidth)