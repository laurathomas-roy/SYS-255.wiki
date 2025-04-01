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

- nano `info.sh` (swapped to PuTTY because nano interface is bad in pwsh)

![image](https://github.com/user-attachments/assets/e89a7c06-51eb-4220-885c-a36d71cbb599)

![image](https://github.com/user-attachments/assets/786c91e4-ada8-42ae-ac4b-1fff0e0774dd)

"Or, the more common thing to do is to change the file permissions to executable for the current user and leverage the [shebang](https://docs.rockylinux.org/books/learning_bash/01-first-script/?h=shebang) line.  Note: in order to execute a file, the file must have the executable flag set.  The call to the script must be prepended with ./ in order to execute in the current directory.  If there is another test.sh in the path, then it could be invoked with just test.sh."

![image](https://github.com/user-attachments/assets/a01dd4b7-43c1-4618-b0ec-7275de8daace)

### Parsing script


We are going to work with the /etc/group and /etc/passwd files.  We will run through the example using /etc/group, and you will extend the example to do similar things with the /etc/passwd file.

![image](https://github.com/user-attachments/assets/9638de46-1b8b-4c9f-830a-f6a58159a209)

This one line command (i.e. “one-liner”) will parse the /etc/group file and pluck out the first, third and fourth fields as shown below using [awk](https://archive.org/details/pdfy-MgN0H1joIoDVoIC7/mode/2up):

![image](https://github.com/user-attachments/assets/9831436c-7029-4f1a-8cc1-d2a189907028)

In many cases, we wish to filter the results of a script or command down using grep.  In this case, we only want to show entries with the group "wheel", this should show your sudo users.

![image](https://github.com/user-attachments/assets/a9004450-7877-4626-9a8c-6c0581c60b3c)

![image](https://github.com/user-attachments/assets/d128939c-ddd7-4ca5-a0b5-3a5fa900f236)

### Brace expansion

- yum install tree

![image](https://github.com/user-attachments/assets/d1d10f53-1479-428c-b743-ee4dc9f26ea7)

### Loops

![image](https://github.com/user-attachments/assets/31f3358f-7a01-4da7-8b1e-7749ea76c50e)

![image](https://github.com/user-attachments/assets/7c69f25a-bbf6-4c45-a42b-b3ff3c858c13)

![image](https://github.com/user-attachments/assets/5e0436db-4e54-4a99-8bfc-cf317f8ffac9)


**This concludes my work for this lab!**