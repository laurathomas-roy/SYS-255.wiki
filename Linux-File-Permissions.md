## Commands Used
- `useradd [username]` - adds user with specified username
- `passwd [username]` - changes password for specified user
- `groupadd [name]` - creates a group with specified name
- `usermod -aG [groupname] [username]` - adds user specified to the specified group
- `mkdir /[directory name]` - makes a directory
- `chgrp [group name] /[directory]` - applies group to specified directory
- `chmod g+w /[directory]` - gives write permissions to a group
- `chmod o-rwx` - removes permissions for people outside of a group (other)
- `su [user]` - allows you to temporarily become user
- `setfacl -m u:[user]:r /[file path]` - gives reading permissions to specified file/directory

## Procedure
For this lab, I needed to make three users: Alice, Bob, and Fred. Alice is a part of the Management group, and Bob and Fred are a part of the Marketing group. I used the following commands to create the users and groups:

- `useradd Alice`
- `passwd Alice`
- `groupadd Management`
- `usermod -aG Management Alice`
- `mkdir /management`

I did the same thing with Marketing, adding both Bob and Fred to this group. Next, I needed to make the /management directory a part of the Management group (same with Marketing, respectively):

- `chgrp Management /management`

I gave write permissions to the group with `chmod g+w /management`. I got rid of permissions from everyone outside the group (other) with `chmod o-rwx`. 

Lastly, I gave each user their proper file permissions using `setfacl -m u:[user]:(rwx) /[file path]`. For newproducts.txt, Fred was given `setfacl -m u:Fred:rw /marketing/newproducts.txt`, and Bob was given `setfacl -m u:Bob:r /marketing/newproducts.txt`. This made it so only Fred could write to the file, but both could read it.

I completed this lab pretty easily once I stopped overthinking how I wanted to do things.
