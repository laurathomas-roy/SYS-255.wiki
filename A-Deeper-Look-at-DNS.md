**1. In your capture, what are the destination IP addresses, ports and protocols for DNS traffic?**

In my capture, the destination IP addresses for DNS traffic are 10.0.5.100 (wks01’s IP address) and 10.0.5.5 (DNS server). The port is 53. The protocol is User Datagram Protocol (UDP).


**2. Perform some basic research.  Does DNS ever use a protocol different than the one found in Deliverable 1?  If so, why?**

DNS uses two protocols, TCP and UDP. DNS switches to TCP when it is needed, but uses UDP by default. This is because UDP is much faster and lightweight than TCP. However, TCP gets used when UDP is blocked by a firewall, when DNS responses are larger than 512 bytes, and more. Most importantly, DNS uses UDP for name resolution queries/responses, while TCP is used for zone transfers.


**3. Figure out how to create a display filter showing only DNS traffic, provide a screenshot that shows at least six DNS packets.**

Here is a screenshot of my filtered wireshark capture, in which I typed dns in the filter box to only show DNS traffic:

![DNS capture](https://github.com/user-attachments/assets/24578214-d322-4cf9-a5a6-8d29236b4ea5)


**4. For use case 1, what are the authoritative name servers for the .edu top level domain?**

For use case 1, the authoritative name server for the .edu TLD is a.edu-servers.net.


**5. For use case 1, Provide a screenshot that shows the reply code from your .edu lookup (note this will be part of the flags field)**

Here’s a screenshot of the reply code from my laura_abc.edu lookup:

![laura_abc.edu lookup](https://github.com/user-attachments/assets/e074b30b-9f25-4b81-828b-8a1caebf6e0d)


**6. For use case 2, provide a screenshot showing the Answer's section of the DNS response for the fw01-laura query.**

Here’s a screenshot of the Answers section of the DNS response for my fw01-laura query:

![Answers DNS](https://github.com/user-attachments/assets/7bdc94e3-0b29-4c8e-8ace-4775f826b682)


**7. For use case 3, what server responds to the dns request for champlain.edu, & is it authoritative?**

For use case 3, the server that responds to the DNS request for champlain.edu is champlain.edu. It is not authoritative.


**8. What are the different types of DNS Records?  Provide a brief description of each in your own words. There are dozens of DNS record types, so discuss the more common ones (< 10 of them) but more than (CNAME,A,PTR) discussed in class.**

![DNS record types](https://github.com/user-attachments/assets/a4451a39-4ace-4203-b038-05bc9adfd685)





