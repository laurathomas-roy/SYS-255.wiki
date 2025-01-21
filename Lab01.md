# Lab Summary
In this lab, we were introduced to VMware Vsphere, and began to make a small enterprise network. This lab focused specifically on configuring my network's LAN to make it unique to my own personally configured Windows 10 workstation. As well as this, we configured the workstation to access the internet via firewall, specifically pfSense.

# Important Terms
* WAN: Wide Area Network, connects smaller networks (ex LANs)
* LAN: Local Area Network, group of devices in same location. Allows devices to communicate
* default gateway: device, usually a router, that allows access to other networks
* pfSense: free/open-source firewall, router, and default gateway
* cabling: the connection of systems/devices to a network

# Network Configurations on vCenter
To do this lab, I had to change the configuration of my VM to assign the first network adapter to WAN and the second to LAN. I achieved this by going to Actions > Edit Settings... > Virtual Hardware. Then, I changed Network Adapter 1 to WAN and added a new device (Network Adapter 2) and set it to LAN. This was done on my **fw01 VM**. This virtually cables the networks.

![VM configuration](https://github.com/user-attachments/assets/ca961d17-f184-4baf-86ca-0ec783007fbc)

I made sure that the settings of my Network Adapter 1 on wks01 was let to LAN.

# Network Configurations on fw01
To configure the network, we used pfSense. I had to make sure the interfaces were assigned to the appropriate network, as well as configure the IP addresses on each interface. This meant the first interface should be WAN-associated and the second should be LAN-associated (Net Adapter 1 vs. 2). PfSense assumes that the first interface is wired to my WAN, so I had to make sure to configure my networks correctly. The image below shows what the pfSense menu looks like:

![pfSense menu](https://github.com/user-attachments/assets/fcb74f63-b2ad-48cf-afd1-35468ba71ee1)

As mentioned, I needed to configure my WAN and LAN correctly. This is done by utilizing **option 1** (Assign Interfaces) and **option 2** (Set interface(s) to IP address). First, I assigned interfaces **(Option 1)**. I chose not to configure the VLANs now. I set WAN to em0 and LAN to em1. 

> It is important to check that the MAC addresses match up with those in vCenter! MAC addresses can be seen when option 1 is first selected. If the MAC addresses do not match, this means the networks are not cabled correctly!

Successful setup will look like this:

![assign interfaces](https://github.com/user-attachments/assets/cddb80d6-e64f-46a0-a5e1-3f1561c6eb23)

Next, I set up the interface IP addresses **(Option 2)**. I selected 1 to pick the WAN interface. When doing this, I do **not** want to set up DHCP, as we want to do this manually. My WAN IP is 10.0.17.x/24. The WAN upstream gateway is 10.0.17.2, as well as the IPv4 name server. I skipped over IPv6 configuration, as we were not using it. Lastly, I responded no when asked about HTTP for the GUI, as we wanted to secure HTTPS. Once WAN is done, I selected 2 for the LAN interface. Process is the same except for LAN, the IP is 10.0.5.2, which is the same for everyone. I also do not have an upstream LAN gateway, as I am the gateway for LAN. This left me with the following configuration:

![IP config](https://github.com/user-attachments/assets/ff752601-1bc9-4bb0-8564-06a4e64809e6)

This completes my configuration on fw01. 

# Network Configurations on wks01

After finishing the configuration on fw01, I move to my Windows 10 workstation, wks01. I want to make sure my vCenter network configuration looks like this:

![LAN config win10](https://github.com/user-attachments/assets/830fb42e-ba0a-49ae-a45f-9b7b9109111a)

After this step, I had to change the name of my computer. I achieved this by opening File Explorer > This PC > Properties > Change Settings > Change (next to "To rename this computer..."). I made the new name of my computer wks01-laura. 

Next, I made a new admin account on the Workstation. This was done by going to Account System Settings (lusrmgr.msc) > Users > Add New User (laura.thomas-roy-loc). I made sure to check off that the password will never expire.

> -loc means that this is the local admin account!

Still within lusrmgr.msc, I added my new user to the Administrators group by going to Properties > Member Of > Add... and typing Administrators into the prompted box. Logging out/in makes the user an Administrator.

![whoami hostname](https://github.com/user-attachments/assets/3b825547-5ebe-44f7-bf87-b970c44704b2)

I want to manually configure the IPv4 settings on the workstation by going to:

**Network and Sharing Center > Ethernet 0 Properties > IPv4 Properties > Internet Protocol Version 4**

I want to check the network configuration and make any changes if needed. This is what it should look like:

![IPv4 properties](https://github.com/user-attachments/assets/73e80360-b618-4667-b385-ef02444c6fa3)

Lastly, to complete the setup of my firewall, I need to adjust the settings from my browser to allow the connection to work. I navigated to the LAN IP address (10.0.5.2) in my browser and logged into pfSense.

> USER: admin   PASS: workstation

I made the following changes to the configuration of my firewall:

- host name: fw1-laura
- domain: laura.local
- primary DNS: 8.8.8.8
- secondary DNS: 1.1.1.1

![pfSense Wizard](https://github.com/user-attachments/assets/d544eda9-debf-4584-89d4-2c086ec0fd4e)

- RFC1918 Networks: Uncheck "Block private networks from entering via WAN"

![RFC1918 Networks](https://github.com/user-attachments/assets/36621c30-05b2-4ed4-bc3b-1fd55392ebfc)

This concludes the work for the lab!

# Important Notes
- It is very important to check the MAC addresses match up, as this signifies a cabled network
- Configuring the firewall is vital as it acts as a gateway. The firewall is responsible for providing routing services between my LAN and the class's WAN.
- I need to make an administrative account to complete this lab and (most likely) future labs.

Make sure you include at least three tech terms from the lecture or lab which were interesting, and expand on them (background, new features/directions, pros/cons, etc.), and reference creditable sources you used.