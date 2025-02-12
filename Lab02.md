# AD DS and DNS: Lab Summary
In this lab, we configured a system on a Windows Server 2019 VM that is able to provide Domain Name and Active Directory Services for our 10.0.5.0/24 network.

# Important Terms
* **DNS:** a system that translates domain names into IP addresses
* **domain controller:** server that manages a network's security and identity
* **domain administrator:** user who manages and controls a network domain's settings
* **forest:** logical container in an Active Directory configuration that contains domains, users, computers, and group policies
* **DSRM (Directory Services Restore Mode):** boot mode for Windows Server domain controllers that allows administrators to repair and restore Active Directory (AD)
* **TLD (top level domain):** one of the domains at the highest level in the hierarchical Domain Name System of the Internet after the root domain
* **PTR (pointer) record:** a type of DNS record that translates an IP address into a domain name
* **Forward Lookup Zone:** part of a Domain Name System (DNS) server that maps domain names to IP addresses

# Lab Procedure
> Before starting the lab, make sure I can ping the default gateway(fw01) @ 10.0.5.2. If I can't, I know something isn't configured correctly and I need to fix it before moving on.

### Server 2019
The first thing to do for this lab is to edit the VM properties for ad01. Such configurations will look like this: 

![Config Settings](https://github.com/user-attachments/assets/6666d083-50c3-4e22-a458-d4cdce94eddf)

Once these are done, I can move onto starting the VM and configuring Server 2019. For setting up, I will use the default settings with the following exceptions:
- Product Key -> do this later
- Administrator Password
> Make a STRONG password and remember it!!! If forgotten, it is a PAIN to set back up! It will end up being the Domain Administrator's password later.

### Host and Network Configuration
If not running currently, find and invoke Server Manager (Start Menu). 
> I will be ignoring prompts for installation of the server admin center for now, we won't be exploring this in this course.
I can either begin the configuration changes in the Local Server Manager or via the network icon on the bottom-right in the task bar (change Ethernet adapter options for IPv4 properties). To begin configuration, I need to change the following:
- **IP Address:** 10.0.5.5
- **Netmask:** 255.255.255.0
- **Gateway:** 10.0.5.2 (make sure fw01 is running)
- **DNS:** 10.0.5.2
- **Discoverable Option:** if dialog shows up, select YES for those systems on my LAN
- **Time:** UTC-5:00 Eastern Time
- **Computer Name:** ad01-laura
> This reboot will take forever. Do something else while waiting!

It is important to check that my hostname has been set and that I have external connectivity. I can check this by running commands in the terminal, such as `whoami` or `ping google.com`. 

### Installing the ADDS Role
In Server Manager, I navigated to the Manage menu -> Add Roles and Features. The configuration is default except for the following:

- Select ADDS -> Add Features
- Choose restart destination server option -> select yes
> This will also take forever

### Promotion
Before doing anything, I made sure my AD was named "AD01-LAURA" and my wks was named "WKS01-LAURA."
The server needs to configured to be the primary domain controller for my domain, laura.local. To do this, I clicked the link, "Promote this server to a domain controller." PLEASE make sure you have the host name correctly set before doing this.

Next, I created a new forest. I named it laura.local. I entered a DSRM password, which will be used to recover my directory if something goes wrong.

### DNS
The .local top level domain (TLD) triggers an error during installation, as it isn't a valid TLD (.com, .gov, .edu, etc). Since this is an internal domain, however, it is fine as is.

> Fun fact: the naming of local domains is a debate between sysadmins!

Once again, install and reboot. It will take a while. When done, log in as the **Domain Admin** (creds in AD), not the Local Admin (creds stored locally within Windows OS).
> The difference between the two accounts is that Domain Admins have power over everything within AD domain, Local Admins have power over everything within a singular installed OS. NOT within AD.

My ad01 server's network config has now changed a bit. My DNS server points to 127.0.0.1 (local loopback, points back to itself), and DNS queries are now forwarded to fw01 to turn forward to its DNS server, rather than be handled locally.

The next step is adding a DNS record. We currently cannot access fw01 by name, but only by IP address. Adding the DNS record allows us to resolve the domain name fw01.laura.local to 10.0.5.2. I achieved this by navigating to the **DNS Manager** from the Server Manager/DNS/ad01 context menu.

Next, I need to find/expand the forward lookup zone for my new domain, laura.local. I right click and select New Host (A or AAAA name) from the DNS manager. Next, add a reference to fw01, clicking "Create associated (PTR) record." Now, I am able to resolve a host by its hostname. However, I cannot do the opposite. I do this by creating a reverse lookup zone.

To add a reverse primary lookup for all IP addresses in the 10.0.5.0/24, I selected "New Zone..." when right-clicking Reverse Lookup Zones (in DNS Manager). New PTRs for the fw01 and ad01 should be in the reverse lookup zone, but I was unable to complete this step due to not having access to vCenter.

To make sure the PTRs were properly created, I went back into the forward lookup zone and unapplied/reapplied the PTR record. I can check my success by looking for the entries in the reverse lookup zones.

Creating Named Domain Users was next on ad01. In the AD, I created laura.thomas-roy-adm and laura.thomas-roy. Adm was added to the **Domain Admins** group.

![{new users}](https://github.com/user-attachments/assets/9b538c13-8335-4766-840f-b4ae452b0166)

Lastly, I set my wks01's DNS to the AD's address, which should be 10.0.5.5. Once this is done, I can try and ping by hostname and domain.
> MAKE SURE YOU DO THIS. I can run into many problems if the new system trying to join the domain doesn't refer to the domain's DNS server.

This step allowed me to finish the lab by joining WKS01 to my new domain. I went to the control panel > System > System Properties > Change... and made wks01-laura a member of laura.local domain. I was prompted to enter my adm user and password, and then I successfully added it to the laura domain!

This lab had a lot of challenges, as we lost access to vCenter so some capabilities of the lab were unable to be accomplished. I did not have access to fw01, and we did not have a network connection outside of host-only.

Edit: I did the lab again once we gained back access to our VMs on vsphere. It went well, and the only problems I ran into came from waiting around for reboots/installations.

# Important Notes
- Before starting the lab, make sure I can ping the default gateway(fw01) @ 10.0.5.2. If I can't, I know something isn't configured correctly and I need to fix it before moving on.
- Make a STRONG password and remember it!!! If forgotten, it is a PAIN to set back up! It will end up being the Domain Administrator's password later.
- Reboots will take forever. Do something else while waiting!
- The difference between the two accounts is that Domain Admins have power over everything within AD domain, Local Admins have power over everything within a singular installed OS. NOT within AD.
- Make sure you refer to the domain's DNS server when joining laura.local!! Set wks01's DNS to 10.0.5.5 (ad01's address).
