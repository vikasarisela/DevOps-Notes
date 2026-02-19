


Usermod -g <groupname> <user>   - 

-g	Change primary group
-G	Set secondary (supplementary) groups
-aG  - to append secondary group not append

To remove user from secondary group 
You can remove user from primary group
Gpasswd -d <user-name> <groupname>

User resigned from company 
    1. Remove him from groups (primary and secondary)
     --> bring back to default situation  
Biggest disadvantage of removing directly from the groups 
--> if you delete user directly then default group will not be deleted 
   proper steps
Usermod -g vikas vikas
Userdel vikas    ()




/etc/ssh/sshd_config  --> ssh configuration 
Sshd -t --> Checks the syntax of the SSH server configuration file 
• Before restarting SSH service
• To avoid locking yourself out 
• To verify changes after editing sshd_config
• sshd -t validates the SSH daemon configuration file and reports syntax errors without starting the service.


Linux User Lifecycle: Creation, Groups, and Deletion Explained

1️⃣ User Creation
Command:
useradd catnnn
What happens internally:
    1. User account created
        ○ Entry added in /etc/passwd
catnnn:x:1003:1003::/home/catnnn:/bin/bash
        ○ 1003 = UID
        ○ 1003 = GID (primary group)
    2. Primary group
        ○ A main group is assigned:
            § If system uses UPG, a group named catnnn is created automatically
            § Otherwise, default group (users) is used
/etc/group
catnnn:x:1003:
    3. User Private Group (UPG)
        ○ Only for modern Linux with USERGROUPS_ENAB yes
        ○ Primary group = private group = username
        ○ Only the user is a member
    4. Secondary groups
        ○ Optional; none yet unless specified with -G
useradd -G sudo,docker vikas
        ○ Adds user to extra groups
    5. Home directory
        ○ Created automatically at /home/catnnn
        ○ Owned by user and primary group
    6. Skeleton files
        ○ /etc/skel contents copied into home (.bashrc, .profile)
2️⃣ After creation — Check info
id catnnn
Output:
uid=1003(catnnn) gid=1003(catnnn) groups=1003(catnnn)
    • Primary group = catnnn (private group)
    • Secondary groups = none (yet)
    • Home directory exists /home/catnnn
3️⃣ Modify user (optional)
    • Add secondary groups:
usermod -aG sudo,docker catnnn
id catnnn
Output:
uid=1003(catnnn) gid=1003(catnnn) groups=1003(catnnn),1004(sudo),1005(docker)
4️⃣ User Deletion
userdel catnnn
    • Removes user account from /etc/passwd
    • Primary group (private group) → deleted automatically if it’s a private group with no other members
    • Home directory → NOT deleted unless -r is used
Check home:
ls /home/catnnn
Check group:
getent group catnnn
Safe deletion:
userdel -r catnnn && groupdel catnnn  # if shared group, delete manually


Files and Permissions 

Read   4
Write  2 
Execute  1

    user   group   others
    u             g          o    


-rwxr-xr--
1st char → file type (- file, d directory)
Next 9 chars → permissions in 3 sets of 3:
Set	Position	Meaning
Owner	1-3	Read (r), Write (w), Execute (x)
Group	4-6	Permissions for primary group
Others	7-9	Permissions for everyone else

File types
Symbol	Type	Example
-	Regular file	file.txt
d	Directory	Documents/
l	Symbolic link	link -> file.txt
c	Character device	/dev/tty1
b	Block device	/dev/sda
s	Socket	/tmp/mysocket
p	Named pipe	/tmp/mypipe





