# Linux Lab
In this lab, we configured RockyOS, our dhcp01 VM. We also learned of basic Linux commands and how to utilize them.

# Important Terms
* **RockyOS**: open-source OS
* **nmtui**: text-based user interface (TUI) for managing network connections using NetworkManager
* **wheel group**: Linux's local admin group on Rocky OS

# Important Commands
* **ping -n #**: ping certain number of times
* **ssh laura@dhcp01-laura**: used to access and manage remote systems
* **pwd**: shows present working directory
* **cd**: change directory
* **cd ..**: navigate to previous directory
* **cd \~**: navigates to home directory
* **ls -l**: long listing of files/directories
* **ls -la**: shows hidden files
* **man (cmd)**: displays manual page for given commands
* **mkdir**: make directory
* **yum install (package name)**: installs package specified
* **groups**: displays the groups the current user is a member of
* **sudo -i**: allows you to act as root user for an extended period of time (until exit)
* **history | head -n 10**: shows first ten commands recorded in history file

# Lab Procedure

### Network Configuration

The first step of this lab was to change the network connection on vCenter to my SYS255-LAN-laura.thomas-roy network. After this, I booted up the VM!

I was able to log into the root login by using the default passwords on Canvas. We need to change network configurations for setting up the DHCP, and we achieve this through **nmtui**. To get to the interface, I simply type *nmtui* in the terminal. I am met with this screen:

![nmtui home page](https://github.com/user-attachments/assets/ed262e76-d30a-4e82-acc2-65b64a78f36f)

The first thing I want to do is navigate to the "Edit a Connection" option. 

> I can use the arrow keys/tab/enter to navigate the interface.

I navigate "Edit a connection" > "ens192" to edit the IP config. Here is what it should look like after implementing our given configurations:

![nmtui config](https://github.com/user-attachments/assets/45dd5289-5683-418f-900e-4032889b9262)

> I MUST make sure that the \<Automatic\> setting next to "IPv4 CONFIGURATION" is set to \<Manual\> instead. If I don't do this, my network connectivity will not work.

I can now exit this menu and navigate to the "Set system hostname" option. From there, I set my hostname to **dhcp01-laura**.

![hostname](https://github.com/user-attachments/assets/3b3dc822-9058-49df-9481-67d9b3ca8644)

I can now fully exit out of the nmtui interface and enter the CLI again. I want to restart the network using **systemctl restart network**, and then check the configuration with **ifconfig**. If everything is done correctly, I should see the new values properly integrated:

![ifconfig](https://github.com/user-attachments/assets/9c875a57-7aa5-43e5-a718-dab8c5300310)

### User Setup

Our next step is to add a named user who is a member of the "wheel" group. This can be done quite simply:

* sign into root user
* command `useradd laura`
* command `passwd laura`, type in a password for user
* command `usermod -aG wheel laura` to add user **laura** to wheel group

### Connectivity Check

After this is all done, I logged into my named user, **laura**, and pinged ad01-laura, fw01-laura, and google.com:

![pings](https://github.com/user-attachments/assets/63233e09-e8ae-4339-b6ce-0c5d00c92ac0)

> I know the pings are successful due to 0% packet loss.

### DNS

I needed to add A and PTR records for dhcp01-laura to the DNS config on ad01-laura. This was done easily by following the steps from [[Lab02]], specifically how to create a new host for the Forward Lookup Zone:

![PTR record](https://github.com/user-attachments/assets/968d5c5a-e5f1-4e09-8fe9-8d736d909050)

 I can finally test my connectivity and reverse lookup by pinging my dhcp01-laura server from wks01-laura:

![dhcp ping](https://github.com/user-attachments/assets/f951327b-b408-4857-9510-d3381f1da0f6)

### SSH 

I moved on to starting a successful SSH session on wks01-laura. This was done as such:

![ssh](https://github.com/user-attachments/assets/d0bf2eee-05e9-42fa-9ddd-864271e021d4)

> make sure you're logged in as your admin account during this!

### History

The last part of this lab was a lot more exploration, as we looked at how to see our command histories. This can be done with `history | head -n 10` to show my first ten commands recorded in my history file:

![history cmd](https://github.com/user-attachments/assets/a1212a37-282d-46c9-b38f-c32af761a24b)

I am able to get a better look at my history file by running `cat .bash_history`. To clear the history, I can use `history -c`.

 A security concern of the history file is that it is able to contain sensitive information, such as passwords, as it records anything that is entered into the command line. This means an attacker could potentially grab hold of your sensitive information. However, with this file you are able to easily and efficiently obtain previously used commands from the terminal without hassle. This makes for a much better user experience, as well as an easier method of troubleshooting issues.

# Important Notes
- I can use the arrow keys/tab/enter to navigate the nmtui interface.
- I MUST make sure that the \<Automatic\> setting next to "IPv4 CONFIGURATION" is set to \<Manual\> instead. If I don't do this, my network connectivity will not work.
- Make sure you're logged in as your admin account while sshing into dhcp01-laura.

# New Linux Commands
* **mv**: moves/renames files
* **touch**: creates an empty file
* **grep**: searches for lines in a file or something else for a specific search pattern
* **tar**: extract/compress files
* **kill**: kill a process
* **alias**: create shortcuts for regularly used commands/other purposes