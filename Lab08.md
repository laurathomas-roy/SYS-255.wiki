# Bash Scripting Lab

In this lab, we 

> definitions taken from the internet, not my words!!!!

# Important Terms
* **Bourne Again Shell (Bash)**: powerful command-line interpreter and scripting language primarily used in Unix-like operating systems like Linux and macOS, allowing users to interact with the system and automate tasks. 
# Important Commands
* **

# Lab Procedure

The first thing I did in this lab was run a powershell script to see who is logged in, as well as the OS version. Next, I SSHed into `laura@web01-laura`, using `sudo -i` to elevate my privileges. From here, I can run a bash script to check BASH version as well as its file path:

![ssh](https://github.com/user-attachments/assets/2e81a1ad-599c-4002-b1b4-17fef0439fea)

If I want to know the file path of environment variable, I can type in `echo $PATH`. Furthermore, if I want to get more details about the environment, I can type in `env`:

![env](https://github.com/user-attachments/assets/e04de5f1-ad1d-449a-9fd2-0a8a0f6d0700)

If I exit out of root user, I can examine a difference in my `echo $PATH` command and that the file path is not the same:

![user $PATH](https://github.com/user-attachments/assets/0a5dc722-6239-4d9f-9524-a6a9548ba378)

## Shortcuts

### Tab Completion

If I press the tab key when typing in paths or commands, they will frequently autofill. For example, I navigated to `/usr/share/help/` by simply typing `cd /c (TAB) sh (TAB) he (TAB)`. Easy! 

![image](https://github.com/user-attachments/assets/59f21ae9-cedd-44eb-9ab1-217e9239b5e6)

> `cd -` allows me to go back to the previous directory I was in

### Up and Down Arrows

Using the up and down arrows allows me to go through my history of used commands that I could use again easily.

### History

The `history` command allows me to see previously used commands. This can be a huge vulnerability! 

**This concludes my work for this lab!**