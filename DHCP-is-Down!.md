## NOOOOO!!! DHCP IS DOWN:(((

![ticket](https://github.com/user-attachments/assets/06958a76-ba62-4f60-b6fe-8a0a4f719c56)

## Configurations thus far

Domain: laura.local (laura.thomas-roy-adm)

ad02-laura
- 10.0.5.6/24

dhcp02-laura
- 10.0.5.33/24

wks02-laura
- auto-assigned IP config via DHCP

fw02-laura
- 10.0.5.2/24

fs01-laura
- 10.0.5.8/24
- admin name: Administrator

web02-laura
- 10.0.5.10

## Set Static IP Address

First, I want to give the workstation a static IP address (10.0.5.150) so I can still have it work without DHCP for the time being.

![ipv4 change](https://github.com/user-attachments/assets/c46be1f9-b5e3-45ca-8264-156c7a1f6033)

## Configure DHCP in AD on FS01

From the AD's Server Manager, I navigated to the Add Roles and Features Wizard and installed the DHCP role onto FS01.

![install DHCP on FS](https://github.com/user-attachments/assets/4fd31d3a-86b1-4fb1-91b6-4ba9465eeafc)

Once this is done, a post-configuration wizard will pop up. Keep the default authorization, or change it so it looks like this:

![post install wizard](https://github.com/user-attachments/assets/fb6ca191-6db8-4217-ad89-0927bb2c7d5b)

Next, I want to install the DHCP Server Tools feature onto ad02-laura. This will give me a GUI on the Active Directory to configure file share.

![rsat dhcp server tools](https://github.com/user-attachments/assets/93fee212-388a-4eb0-a9f6-a02485f83ecb)

## Configure DHCP Scope

Now that the DHCP service is installed, I need to create a scope for the IP ranges. This will allow me to select a valid IP range to have available for lease on the DHCP client computers across the network. 

I first create a new scope (IPv4) after opening my new DHCP tool:

![new scope](https://github.com/user-attachments/assets/04e10d3f-ffbd-4e0d-b67a-607e37af2581)

> before I did this, I had to add the file server as the authorized DHCP server. All I did to add it was right click DHCP > Add Server... > add fs01-laura!

I configured the new scope as such:

![wizard pt1](https://github.com/user-attachments/assets/a00ca1c6-8a97-4d96-b6c0-16d02f2375c5)

> I added no exclusions/delay!

![wizard pt2](https://github.com/user-attachments/assets/dd4161be-b15c-43eb-ae81-2501ca3adeec)

> Yes, I want to configure [DHCP] options now

![wizard pt3](https://github.com/user-attachments/assets/3e9f9752-14fa-45b0-bfb4-2552fb104e71)

![wizard pt4](https://github.com/user-attachments/assets/68999781-64f2-4d6f-a261-b8c27de2b6b9)

> I kept WINS Servers empty!

> Selected yes, I want to activate this scope now

![finished wizard](https://github.com/user-attachments/assets/62873654-6c87-4233-bb00-14c04bd25106)

> yay!

Now, I can test if my DHCP server works! I start by restarting wks01-laura, as this grabs the new DHCP address. Then, I run `ipconfig /release` and `ipconfig /renew` from a command prompt:

![release/renew](https://github.com/user-attachments/assets/54b4ea2c-b9c7-4f3b-bb2f-62643a2fa3d4)

Going back to ad01-laura, I can ensure this change was reflected by right-clicking "Scope [10.0.5.0] Office" > Display Statistics... 

![display stats](https://github.com/user-attachments/assets/06000217-a74b-42ba-b500-c53d6e12afb5)

Here, I can see that I have one address leased. This is my workstation! Yay!

![stats](https://github.com/user-attachments/assets/26cbcefe-7d2f-485b-802c-61f8ec3f444e)

**This concludes my work for this lab!**