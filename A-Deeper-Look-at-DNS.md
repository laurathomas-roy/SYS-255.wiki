**1. In your capture, what are the destination IP addresses, ports and protocols for DNS traffic?**

In my capture, the destination IP addresses for DNS traffic are 10.0.5.100 (wks01’s IP address) and 10.0.5.5 (DNS server). The port is 53. The protocol is User Datagram Protocol (UDP).


**2. Perform some basic research.  Does DNS ever use a protocol different than the one found in Deliverable 1?  If so, why?**

DNS uses two protocols, TCP and UDP. DNS switches to TCP when it is needed, but uses UDP by default. This is because UDP is much faster and lightweight than TCP. However, TCP gets used when UDP is blocked by a firewall, when DNS responses are larger than 512 bytes, and more. Most importantly, DNS uses UDP for name resolution queries/responses, while TCP is used for zone transfers.


**3. Figure out how to create a display filter showing only DNS traffic, provide a screenshot that shows at least six DNS packets.**

Here is a screenshot of my filtered wireshark capture, in which I typed dns in the filter box to only show DNS traffic:
