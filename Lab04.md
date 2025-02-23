# DHCP Lab

For this lab, we installed and configured a Linux DHCP service on dhcp01-laura.local in Rocky Linux.

> definitions are from the web!

# Important Terms
* **DHCP**: network protocol that automatically assigns IP addresses to devices that connect to a network
* **PuTTY**: free and open-source terminal emulator, network file transfer application, and serial console for Windows platforms. It allows you to connect to remote computers or devices using various protocols such as secure socket shell (SSH), Telnet, login, and more.

# Important Commands
* **ipconfig /release**: releases your current IP address configuration on a Windows computer
* **ipconfig /renew**: renews an IP address on a Windows computer. It instructs the DHCP client to renegotiate the IP address lease with the DHCP server on the router
* **firewall-cmd --add-service=dhcp --permanent**: allows a user to permanently add the DHCP service to a firewall
* **firewall-cmd --reload**: reloads firewall completely
* **firewall-cmd --list-all**: lists all firewall settings

# Lab Procedure

The first step of this lab was to install PuTTY from the web so I can SSH from AD01 to DCHP01. After installing PuTTY on wks01, I can connect by typing in *dhcp01-laura* as my Host Name.

![putty connection](https://github.com/user-attachments/assets/471497b4-fbe9-4def-a36a-84dd35a085ec)

![putty connection pt2](https://github.com/user-attachments/assets/f2fcefa4-5b36-4d7c-bf37-f1b10a94ae75)

From here, I can log into my server as laura and use my credentials that I had set.

![login dhcp from putty](https://github.com/user-attachments/assets/a4f63f27-20cf-43a8-9e57-b95ec9a13a7f)

After I do this, I can begin to install DHCP using the yum update manager. I can use the command `sudo yum install dhcpd` to do so. 

> note: the lab says to install this as `sudo yum install dhcp`, but this is not a recognized batch file or program. I used **dhcpd** instead, and this works.

Once installed, I can use `sudo -i` to become the root user for a short period. After this, I want to edit the dhcp configuration file, located at `/etc/dhcp/dhcpd.conf`. I used **nano** for this. I added the following lines:

![dhcpd.conf](https://github.com/user-attachments/assets/be119cad-c0a8-4b25-8220-7de8652d4768)

To start the dhcpd service, I did as such:

![systemctl start and status](https://github.com/user-attachments/assets/8493e5be-96fd-4d39-89ed-382e89ea9dd1)

> it's important to restart programs when changes are made to them! the service may not have updated!

Next, I enabled dhcpd to prevent it from failing when the system inevitably reboots:

![systemctl enable](https://github.com/user-attachments/assets/5c432046-e214-4ebd-bbd3-048eaa44b53b)

I moved onto configuring the firewall to allow the incoming DHCP requests. The DHCP server cannot work without this change. To do this, I ran the following commands:

![firewall add](https://github.com/user-attachments/assets/e33a2e90-2f71-4bb2-a868-0d7563d55b89)

> This adds the ports associated with DHCP permanently. The --permanent flag is VERY important to have, as if I didn't, the firewall wouldn't be configured properly with a reboot. To complete this change, I reload the firewall and check that the service has been added properly.

The next portion of the lab is done on wks01. I can exit out of ssh and PuTTY, and move to the IPv4 properties of Ethernet0. I changed the properties to use dynamic addressing rather than the static that I had before:

![ipv4 reconfig](https://github.com/user-attachments/assets/59b5cdce-af88-44b9-a0f9-f274ed4c7b8a)

With this, I can check my configuration with `ipconfig /all` to see if the DHCP server is there. As well as this, I can see if my domain name, netmask, and gateway are set properly.

![finished ipconfig /all](https://github.com/user-attachments/assets/e5f626c3-1cfd-4453-b5f4-1275987cade1)

For the next part of the lab, I was supposed to take a screenshot of the DHCP log associated with wks01's request for DHCP information. However, I was unable to find this on my VMs, and several of my classmates ran into the same issue. If I were to do this and it was working, however, I would use the command `sudo cat /var/log/messages | grep wks01-laura`. 

The second-to-last part of this lab was to run a capture session against wks01's Ethernet0 adapter. In an elevated cmd prompt, I can use `ipconfig /release` to release my current DHCP release. I can then renew it using `ipconfig /renew`. Lastly, I can check the configuration using `ipconfig /all`. Capturing this in Wireshark, I was able to find DHCP traffic:

![wireshark capture](https://github.com/user-attachments/assets/2cf8419c-76d3-451b-ab71-09808133b894)

Lastly, I figured out how to change the default lease time given to dhcp clients to 1 hour with a max lease time of four hours. I made these changes in the DHCP configuration file:

![lease time conf](https://github.com/user-attachments/assets/333be84a-3b1e-41ce-a3c0-f42c8d93c378)

Here's those changes confirmed:

![lease time confirmed](https://github.com/user-attachments/assets/cafd9671-bc2d-424d-9a5f-43546cb9b155)

**This concludes my work for this lab!**

# Important Notes
- In order to pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager
- Whenever you change or create a service configuration file, you generally need to start or restart the service involved.
- Don't forget the --permanent flag, nor forget to reload the firewall! 