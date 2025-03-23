**#1: List five common Linux directories and briefly state their purpose**
- **/bin:** contains executable files and binaries used by the user
- **/etc:** contains system configuration files
- **/home:** home directory, is the default directory
- **/opt:** contains optional/third-party software
- **/tmp:** contains temporary files and data, usually deleted upon reboot

**#2: Which command would you use to change directories to /etc/sysconfig/network-scripts/?**
- To change directories to /etc/sysconfig/network-scripts/, I would use the **cd** command. 

![deliverable2](https://github.com/user-attachments/assets/6286a9e5-1786-43a5-8762-8816ea323f73)

**#3: Figure out how to create a directory called "assignment" within your /home/yourname/sys255 directory. What command would you use to copy the /etc/hosts file to your new directory?**
- To create a directory called “assignment” within my /home/yourname/sys255 directory, I would use **mkdir.**

![mkdir cmd](https://github.com/user-attachments/assets/24751b4d-f69e-4488-9703-5bb8488e2a03)

- To copy the /etc/hosts file to my new directory, I use the cp command.

![cp cmd](https://github.com/user-attachments/assets/4df25c23-5613-41de-94b5-51afbab9bca4)

**#4: What are the two major text editors used in Linux?**
- The two major text editors used in Linux are **nano** and **vim**. 

![nano](https://github.com/user-attachments/assets/3f990df4-205b-4a4b-afd5-b98af35d8028)
> nano

![image](https://github.com/user-attachments/assets/e9b4335c-d843-4ce9-9099-572b24c47726)
> vim

**#5: Which file contains a list of user accounts in Linux?**
- The file that contains a list of user accounts in Linux is **/etc/passwd.**

![/etc/passwd](https://github.com/user-attachments/assets/139a86d6-e2c5-49ca-8ab0-a0efc8032b06)

**#6: Which command would you use to create a user account named champlain and set its password.**
- To create a user account named champlain, I would use the command **useradd**. To set its password, I can log into the account and type **passwd**. 

**#7: Which command is used to search for words or files as a pipe ("|") after a command? (example: command : ______ search)**
- The **grep** command is used to search for words or files as a pipe after a command.

![grep cmd](https://github.com/user-attachments/assets/87d11191-9777-47ba-951d-933deeb98392)

**#8: In your own words, please list out the process for setting a static IP address on CentOS Linux**
- To set a static IP address on RockyOS, I first type **nmtui** to get that interface. From there, I am able to edit the connection. I changed the IPv4 addresses to manual and typed in the given configuration (IP address, gateway, DNS server, search domains, subnet masks). Next, I can set the hostname (dhcp01-laura). Lastly, I exit the interface and restart the network **(systemctl restart network)**. This should configure the IP address. 
- [[Lab03]] 

**#9: What is a shell in Linux?**
- A shell is a CLI that makes you able to interact with the operating system by utilizing commands. 

**#10: What is the difference between su and sudo -i?**
- Sudo su allows you to elevate your user permissions for the entirety of your session. Sudo -i allows you to run a few commands with elevated privileges until you decide to go back to previous privileges (command **exit**).

**#11: You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?**
- To find more information about a specific command, you can use the **man** command. This is a manual which gives information about how to use a command with all its different flags.

![man cmd](https://github.com/user-attachments/assets/87dcc0ea-dc4a-4e54-8b79-698981426073)

**#12: What command would you use (be specific) to find out who is logged into the computer right now?**
- The command used to see who is logged into the computer right now is **whoami**.

![whoami cmd](https://github.com/user-attachments/assets/6f524499-f415-4b21-b09b-86d63a79737b)

**This concludes my work for this assignment!**