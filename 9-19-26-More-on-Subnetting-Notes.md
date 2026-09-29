### VLSM Tables - Knowing the Increments
## As we see with /23, there are certain patterns that can help us figure out network addresses
# /23 - 3rd octet increment of 2 (always even)
# /22 - 3rd octet increment of 4 (always multiple of 4)
# /21 - 3rd octet increment of 8 (always multiple of 8)
### Private IP's and Modern Networks
## IPv4 "exhaustion"
# All IPv4 addresses have been assigned by IANA
# Most organizations have their own limited Public IP addresses, or get some from their ISP
# Organizations typically have more systems than public IP's - So...
## Must use Private IP Ranges for internal systems
# 10.0.0.0/8
# 172.16.0.0/12
# 192.168.0.0/24
## Private IP ranges are not routable on the internet
### Champlain Example
## Champlain has 216.93.144.0/20
## Those IP's are used on some subnets
## Wireless and some other subnets use 172.16.0.0 networks
## NAT (Network Address Translation) is used to "map" private to public IP's in an efficient manner