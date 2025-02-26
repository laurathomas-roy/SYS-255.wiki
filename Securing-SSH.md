## Securing SSH from remote root access: RockyOS

*"Allowing remote access to a known user account like Administrator or Root is a terrible idea!  It allows an attacker to conduct an exhaustive attack using dictionaries of passwords against these known user accounts. A security best practice is to disable Remote access as root."*

To disable SSH root user access to dhcp01-laura, I had to add a small edit to a file, more specifically, `/etc/ssh/sshd_config`. This is the SSH configuration file.

The first step is to open this file using an editor such as **vim** or **nano**. I used nano for my config changes. 

From the config file, I searched for the line `PermitRootLogin` and changed `Yes` to `No`. 

> Save the file by pressing **Ctrl + S** and quit by pressing **Ctrl + X!**

I restarted the SSH service by running `systemctl restart sshd`. After this is done, I create failed login attempts on root by trying to ssh in as the root user. I can then check the logs to see if it worked:

![deliverable1](https://github.com/user-attachments/assets/83a11cfa-23e9-464e-9a35-e676eee0c69c)

With this, my SSH has been secured from remote root access!