# AD DS and DNS: Lab Summary
In this lab, we configured a system on a Windows Server 2019 VM that is able to provide Domain Name and Active Directory Services for our 10.0.5.0/24 network.

# Important Terms
* **DNS:**
* **domain controller:**
* **domain administrator:**
* **forest:**
* **DSRM (Directory Services Restore Mode):**
* **TLD (top level domain):**
* **PTR (pointer) record:** a type of DNS record that translates an IP address into a domain name
* **Forward Lookup Zone:** 

# Lab Procedure
> Before starting the lab, make sure I can ping the default gateway(fw01) @ 10.0.5.2. If I can't, I know something isn't configured correctly and I need to fix it before moving on.

### Server 2019
The first thing to do for this lab is to edit the VM properties for ad01. Such configurations will look like this: 

![Config Settings](https://github.com/user-attachments/assets/6666d083-50c3-4e22-a458-d4cdce94eddf)

`!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!` 

Once these are done, I can move onto starting the VM and configuring Server 2019.
> It's important to read and plan what I'm doing in the lab before I do anything! This will keep me from making silly mistakes.

For setting up, I will use the default settings with the following exceptions:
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

After rebooting, the Local Server Settings Screen should look like this:

`PICTURE!!!!!!!!!!!!!!!!!!!!!!!!`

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

To add a reverse primary lookup for all IP addresses in the 10.0.5.0/24, I selected "New Zone..." when right-clicking Reverse Lookup Zones (in DNS Manager). Next, I create a new PTR record by `!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`




### Create Named Domain Users on ad01


### Prepping wks01 to Join laura.local


### Joining wks01 to my New Domain





# Important Notes
- 
