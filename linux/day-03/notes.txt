Day 003 – Linux Notes
Topic: Linux Users, Groups, Permissions, sudo, Setgid and umask

These are your notes for Notebook 1 (Concepts) and Notebook 2 (Commands). You can copy them into your notebooks.
1. Linux File Permissions
Linux uses permissions to control who can access files and directories.

There are three categories of users:
Category	Meaning
Owner (u)	User who owns the file
Group (g)	Users belonging to the file's group
Others (o)	All other users

Linux has three basic permissions:
Permission	Symbol	Number	Meaning for files
Read	r	4	Read file contents
Write	w	2	Modify file contents
Execute	x	1	Run the file

For directories:
- r – List the directory contents.
- w – Create, delete and rename entries.
- x – Enter the directory and access items inside it, subject to their permissions.
2. Understanding Permission Output
Example:
-rwxr-xr--


Break it into four parts:
- | rwx | r-x | r--
    Owner Group Others


- - means it is a regular file.
- rwx means owner can read, write and execute.
- r-x means group can read and execute.
- r-- means others can only read.
Other file-type symbols:
- d – Directory.
- - – Regular file.
- l – Symbolic link.
3. Numeric Permissions (Octal)
We use numbers to represent permissions.
- Read = 4
- Write = 2
- Execute = 1
Add the numbers to get the permission value.
Permission	Calculation	Number
rwx	4+2+1	7
rw-	4+2	6
r-x	4+1	5
r--	4	4
-wx	2+1	3
-w-	2	2
--x	1	1
---	0	0

Common permission combinations
Number	Owner	Group	Others
644	rw-	r--	r--
755	rwx	r-x	r-x
600	rw-	---	---
700	rwx	---	---
777	rwx	rwx	rwx

Example: chmod 755 file.txt
- Owner gets full permissions.
- Group gets read and execute.
- Others get read and execute.
4. chmod – Change Permissions
chmod changes file or directory permissions.

Numeric method:
chmod 644 file.txt
chmod 755 script.sh
chmod 600 secret.txt


Symbolic method:
chmod u+x script.sh
chmod g+w file.txt
chmod o-r file.txt
chmod u=rwx file.txt
chmod a+r file.txt


Meaning of symbols:
Symbol	Meaning
u	Owner
g	Group
o	Others
a	All users
+	Add permission
-	Remove permission
=	Set exact permission

5. chown – Change Ownership
chown changes the owner and group of a file or directory.

Example:
sudo chown alice:appteam file.txt


This means:
- Owner becomes alice.
- Group becomes appteam.
To change only the owner:
sudo chown alice file.txt


To change only the group:
sudo chown :appteam file.txt


Difference:
- chmod changes permissions.
- chown changes ownership.
6. Linux Users and Groups
Linux supports multiple users and groups.

For example, imagine a company with two developers:
- Alice
- Bob
Both work on the same application.

Instead of giving permissions separately to each user, we can create a group called appteam.

Then add both developers to that group.
Example user structure
Group: appteam
Alice

Bob


Both users can receive permissions through the appteam group.

Creating users
sudo useradd -m alice
sudo useradd -m bob


-m means create a home directory for the user.
Creating a group
sudo groupadd appteam


Adding users to a group
sudo usermod -aG appteam alice
sudo usermod -aG appteam bob


Understanding the flags:
- -G – Specify supplementary groups.
- -a – Append to existing supplementary groups.
- -aG – Add a supplementary group without removing existing supplementary group memberships.
Important: Using -G without -a can replace the user's existing supplementary group list.
Check user information
id alice
groups alice
getent group appteam


id displays user ID, primary group and supplementary groups.

getent group appteam displays the group's information and supplementary members.
Primary and supplementary groups
- Primary group: The main group assigned to a user.
- Supplementary groups: Additional groups the user belongs to.
A user has one primary group but can belong to multiple supplementary groups.
7. Important Linux Account Files
Linux stores user and group information in system files.
File	Purpose
/etc/passwd	User account information
/etc/group	Group information
/etc/shadow	Password hashes and password aging information

Example:
cat /etc/passwd
cat /etc/group


A normal user generally cannot read /etc/shadow.

Example /etc/passwd entry:
alice:x:1001:1001:Alice:/home/alice:/bin/bash


Fields:
1. Username
2. Password placeholder
3. User ID (UID)
4. Primary Group ID (GID)
5. Comment
6. Home directory
7. Login shell
8. sudo and su
What is sudo?
sudo allows an authorized user to execute a command with elevated privileges, usually as root.

Example:
sudo apt update


Check the difference:
whoami
sudo whoami


First command displays your normal username.

Second command displays root.
What is su?
su switches to another user's account.

Example:
su - alice


It normally asks for Alice's password.
sudo -iu
sudo -iu alice


This switches to Alice's login environment using your sudo privileges. You do not need Alice's password.
- -i – Start a login shell.
- -u alice – Run as Alice.
To return to the previous user:
exit


Difference between sudo and su
sudo	su
Runs authorized commands as another user	Switches to another user
Usually used for individual admin commands	Can open another user's shell
Uses the current user's sudo authorization	Normally authenticates using target user's password

sudoers
The sudo configuration is stored in:
/etc/sudoers


Edit it safely using:
sudo visudo


visudo checks the configuration syntax before saving.
9. Least Privilege Principle
Least privilege means giving a user or application only the permissions it needs to perform its work.

Example:

A developer needs to edit application files.

We should give the developer access to the application folder rather than giving full root access.

Why is it important?
- Reduces security risks.
- Prevents accidental system changes.
- Limits damage if an account is compromised.
- Improves server security.
Avoid using chmod 777 as a quick fix.
10. Setgid on Directories
This is an important concept from today's practical lab.

Imagine Alice and Bob are working on the same application.

We create a shared directory:
/srv/company-app


We assign it to the appteam group:
sudo chown root:appteam /srv/company-app


Now enable Setgid:
sudo chmod 2770 /srv/company-app


What does 2770 mean?
Digit	Meaning
2	Enable Setgid
7	Owner gets rwx
7	Group gets rwx
0	Others get no permissions

What does Setgid do?
Normally, when Bob creates a file, that file may inherit Bob's primary group.

But when Setgid is enabled on a directory, newly created files inside it inherit the directory's group.

Example:
Shared directory
Folder owner

root

Folder group

appteam


Bob creates note.txt
File owner

bob

File group
appteam


Remember: Setgid controls group inheritance. It does not automatically guarantee group-write permission on the new file.
11. umask – Default Permission Control
umask controls which permissions are removed from newly created files and directories.

Linux starts with these default permission values:
Item	Starting permissions
Regular file	666
Directory	777

The umask removes selected permission bits.
Check umask
umask


Your output was:
0022


Set umask
umask 022


What does 022 mean?
It removes:
- Owner: Nothing.
- Group: Write permission.
- Others: Write permission.
The resulting permissions are:
Item	Default	umask	Result
File	666	022	644
Directory	777	022	755

This is why a new file created with umask 022 normally has permission 644.
Practical example
touch test.txt
mkdir testfolder
ls -l test.txt
ls -ld testfolder


Expected results:
-rw-r--r-- test.txt
drwxr-xr-x testfolder


Important: umask affects newly created items. It does not change existing permissions.
Setgid vs umask
Setgid	umask
Controls group inheritance	Controls permissions removed
Makes new files inherit directory group	Can remove group-write permission
Enabled using chmod 2770	Set using umask 022

Both are important when managing shared directories.
12. Linux Permission Troubleshooting
When a user cannot access a file, don't immediately change permissions.

Check the problem step by step.
Step 1: Check current user
whoami


Step 2: Check group membership
id
groups


Step 3: Check file permissions
ls -l file.txt


Step 4: Check directory permissions
ls -ld /path/to/directory


Step 5: Check every parent directory
namei -l /path/to/file


Remember: A user needs execute (x) permission on every parent directory to reach a file.
Step 6: Check group membership
getent group appteam


Important: Group membership changes
If you add a user to a group, their existing login session may not immediately receive the new group membership.

Use a fresh login session or:
newgrp appteam


to start a shell with the updated group membership.
