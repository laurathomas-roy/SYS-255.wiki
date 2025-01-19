# Lab Summary
In this lab, we were introduced to VMware Vsphere, and began to make a small enterprise network. This lab focused specifically on configuring my network's LAN to make it unique to my own personally configured Windows 10 workstation. As well as this, we configured the workstation to access the internet via firewall, specifically pfSense.

# Important Terms
* WAN: Wide Area Network, connects smaller networks (ex LANs)
* LAN: Local Area Network, group of devices in same location. Allows devices to communicate
* default gateway: device, usually a router, that allows access to other networks
* pfSense: free/open-source firewall, router, and default gateway

# Network Configurations on vCenter
To do this lab, I had to change the configuration of my VM to assign the first network adapter to WAN and the second to LAN. I achieved this by going to Actions > Edit Settings... > Virtual Hardware. Then, I changed Network Adapter 1 to WAN and added a new device (Network Adapter 2) and set it to LAN. This was done on my **fw01 VM**. This virtually cables the networks.

![VM configuration](https://github.com/user-attachments/assets/ca961d17-f184-4baf-86ca-0ec783007fbc)

I made sure that the settings of my Network Adapter 1 on wks01 was let to LAN.

# Network Configurations on fw01
To configure the network, we used pfSense. I had to make sure the interfaces were assigned to the appropriate network, as well as configure the IP addresses on each interface. This meant the first interface should be WAN-associated and the second should be LAN-associated (Net Adapter 1 vs. 2). PfSense assumes that the first interface is wired to my WAN, so I had to make sure to configure my networks correctly.

> It is important to check that the MAC addresses match up with those in vCenter, which I had double checked. 

I set WAN to em0 and LAN to em1 (done by following the first option in pfSense menu).

* I set up the interface IP addresses next. When doing this, I do **not** want to set up DHCP, as we want to do this manually. My WAN IP is 10.0.17.x/24. The WAN upstream gateway is 10.0.17.2, as well as the IPv4 name server. For LAN, the IP is 10.0.5.2, which is the same for everyone. This left me with the following configuration:

![IP config](https://github.com/user-attachments/assets/ff752601-1bc9-4bb0-8564-06a4e64809e6)




All or Nothing -
This week journal should include a course journal page for SYS255 that has an initial entry, your notes on your fw01, network + server configurations beyond than just commands.

Make sure you include at least three tech terms from the lecture or lab which were interesting, and expand on them (background, new features/directions, pros/cons, etc.), and reference creditable sources you used.