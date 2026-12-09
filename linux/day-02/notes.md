DAY 002 – LINUX FILESYSTEM FOUNDATIONS
Date: 10 December 2026
Month 1 | Week 1 | Linux Foundations
Project Thread: Linux and Networking Admin Lab

==================================================
NOTEBOOK 1 – CONCEPTS
==================================================

1. WHAT IS A LINUX FILESYSTEM?

A filesystem is a method used by an operating system to organise, store, manage and retrieve files and directories.

Linux uses a hierarchical filesystem structure.

Unlike Windows, Linux uses a single directory tree that starts from the root directory (/).

Example:

/
    ├── home
    ├── etc
    ├── var
    ├── usr
    ├── tmp
    ├── bin
    └── root

2. IMPORTANT LINUX DIRECTORIES

/ – ROOT DIRECTORY
- The starting point of the entire Linux filesystem.
- All files and directories exist under root.
- Every Linux filesystem begins from /.
 /home – USER HOME DIRECTORIES
- Contains home directories of normal users.
- Each user normally has a separate home directory.
Example:

    /home/jasim_anvar

/etc – CONFIGURATION FILES
- Contains system-wide configuration files.
- Used to configure Linux services and applications.
Example:

    /etc/nginx

This directory may contain Nginx configuration files.

/var – VARIABLE DATA
- Stores data that changes during system operation.
- Contains logs, cache and application data.
Important location:

    /var/log

Used to store system and application log files.

/usr – USER SPACE PROGRAMS

- Contains many user-space programs, libraries and resources.

Example:

    /usr/bin

Contains many executable programs.

/tmp – TEMPORARY FILES
- Stores temporary files.
- Temporary files may be automatically deleted by the system.
/bin – ESSENTIAL COMMANDS
- Contains essential executable commands.
- On modern Ubuntu systems, /bin is generally a symbolic link to /usr/bin.
3. ABSOLUTE PATH VS RELATIVE PATH

A path specifies the location of a file or directory.

ABSOLUTE PATH:

An absolute path starts from the root directory (/).

Example:

    /home/jasim_anvar/projects/devops/notes.txt

Characteristics:
- Starts with /.
- Gives the complete location.
- Does not depend on the current directory.
RELATIVE PATH:

A relative path specifies a location based on the current working directory.

Example:

If your current directory is:

    /home/jasim_anvar

Then:

    projects/devops

refers to:

    /home/jasim_anvar/projects/devops

Characteristics:
- Does not start with /.
- Depends on the current directory.
4. SPECIAL PATH SYMBOLS

. – CURRENT DIRECTORY

Represents the current directory.

Example:

    cd .

This keeps you in the same directory.

.. – PARENT DIRECTORY

Represents one directory level above the current directory.

Example:

Current location:

    /home/jasim_anvar/projects

Command:

    cd ..

New location:

    /home/jasim_anvar

~ – HOME DIRECTORY

Represents the current user's home directory.

Example:

    cd ~

Takes you directly to your home directory.

5. LINUX DIRECTORY NAVIGATION

Navigation means moving between directories in Linux.

Three important commands:

pwd – Shows where you are.

ls – Shows files and directories.

cd – Changes your current directory.

Examples:

    pwd

    ls

    cd Documents

    cd ..

    cd ~

    cd /

    cd -

6. CREATING FILES AND DIRECTORIES

DIRECTORY:

A directory is a container used to organise files and other directories.

FILE:

A file stores information such as text, configuration, scripts or application data.

mkdir – Make Directory

Creates a new directory.

Example:

    mkdir projects

touch – Create an Empty File

Creates an empty file if it does not already exist.

Example:

    touch notes.txt

mkdir -p – Create Nested Directories

Creates multiple levels of directories, including missing parent directories.

Example:

    mkdir -p devops/linux/day2

This creates:

devops/
        linux/
            day2/

rmdir – Remove Empty Directory

Removes an empty directory.

Example:

    rmdir day1

7. VIEWING FILE CONTENTS

cat – Display Entire File

Displays the complete contents of a file.

Example:

    cat notes.txt

less – View Large Files Page by Page

Example:

    less notes.txt

Useful controls:
- Space – Next page.
- b – Previous page.
- /word – Search for a word.
- q – Quit.
head – View Beginning of File

Displays the first 10 lines by default.

Example:

    head notes.txt

Display only two lines:

    head -n 2 notes.txt

tail – View End of File

Displays the last 10 lines by default.

Example:

    tail notes.txt

Display the last two lines:

    tail -n 2 notes.txt

tail -f – Monitor Log Files Continuously

Continuously displays new lines added to a file.

Example:

    tail -f application.log

Press Ctrl + C to stop monitoring.

REAL-WORLD DEVOPS USE:

When an application runs on a Linux server, it generates log messages.

A DevOps engineer can use:

    tail -f /var/log/syslog

to monitor new system log messages.

8. OUTPUT REDIRECTION – > AND >>

The greater-than symbols are used to redirect command output into files.
– OVERWRITE FILE CONTENTS

Example:

    echo "Welcome to Linux" > notes.txt

Writes the text into notes.txt.

If the file already contains information, its previous contents are replaced.

>> – APPEND CONTENTS

Example:

    echo "Learning DevOps" >> notes.txt

Adds new content at the end of the file without replacing existing content.

IMPORTANT DIFFERENCE:
= Overwrites existing content.

>> = Appends new content.

9. COPYING, MOVING AND RENAMING FILES

cp – COPY

Creates a copy of a file.

Example:

    cp notes.txt backup.txt

Copies notes.txt into backup.txt.

Copy a file into another directory:

    cp notes.txt day1/

mv – MOVE

Moves a file from one directory to another.

Example:

    mv notes.txt day1/

mv – RENAME

The same command can rename files.

Example:

    mv old.txt new.txt

Changes the filename from old.txt to new.txt.

rm – DELETE FILE

Deletes a file.

Example:

    rm notes.txt

rmdir – DELETE EMPTY DIRECTORY

Example:

    rmdir day1

IMPORTANT:

Linux rm normally deletes files without sending them to a recycle bin. Be careful when using it.

10. LINUX FILE PERMISSIONS

Linux permissions control who can read, modify and execute files.

There are three basic permissions:

r – READ

Allows a user to view file contents.

w – WRITE

Allows a user to modify file contents.

x – EXECUTE

Allows a user to execute a file or access a directory.

11. THREE TYPES OF USERS

u – USER

The owner of the file.

g – GROUP

Users belonging to the file's group.

o – OTHERS

Everyone else.

Example:

    -rwxr-xr--

Permission breakdown:

Owner:  rwx
    Group:  r-x
    Others: r--

Meaning:
- Owner can read, write and execute.
- Group can read and execute.
- Others can only read.
12. UNDERSTANDING chmod

chmod means CHANGE MODE.

It is used to change file permissions.

Example:

    chmod u+x script.sh

Adds execute permission for the owner.

Other examples:

    chmod u-w notes.txt

Removes write permission from the owner.

    chmod a+r notes.txt

Gives read permission to all users.

Here:

u = Owner.

g = Group.

o = Others.

a = All users.

13. NUMERIC FILE PERMISSIONS

Linux also represents permissions using numbers.

Read (r) = 4

Write (w) = 2

Execute (x) = 1

The numbers are added together.

Examples:

rwx = 4 + 2 + 1 = 7

rw- = 4 + 2 = 6

r-x = 4 + 1 = 5

r-- = 4

IMPORTANT PERMISSION VALUES:

755:

Owner:  rwx
    Group:  r-x
    Others: r-x

Command:

    chmod 755 script.sh

644:

Owner:  rw-
    Group:  r--
    Others: r--

Command:

    chmod 644 notes.txt

14. UNDERSTANDING chown

chown means CHANGE OWNER.

It changes the ownership of a file or directory.

Example:

    sudo chown jasim notes.txt

Changes the file owner to jasim.

sudo runs a command with administrator privileges.

Appropriate privileges are required to change ownership.

15. IMPORTANT DIFFERENCE BETWEEN chmod AND chown

chmod:

Changes file permissions.

Example:

    chmod 644 notes.txt

chown:

Changes file ownership.

Example:

    sudo chown jasim notes.txt

Remember:

chmod = Who can access the file and what they can do.

chown = Who owns the file.

==================================================
NOTEBOOK 2 – PRACTICAL COMMANDS
==================================================

1. FILESYSTEM AND NAVIGATION COMMANDS

    pwd

Purpose: Display current working directory.

    ls

Purpose: List files and directories.

    ls -l

Purpose: Display files with detailed information.

    ls -a

Purpose: Display hidden files.

    ls -la

Purpose: Display all files, including hidden files, with details.

    cd ~

Purpose: Go to home directory.

    cd /

Purpose: Go to root directory.

    cd ..

Purpose: Move one directory level up.

    cd -

Purpose: Return to the previous directory.

    cd /var/log

Purpose: Move to a specific absolute path.

2. FILE AND DIRECTORY CREATION

    mkdir projects

Purpose: Create a directory.

    mkdir day1 day2 day3

Purpose: Create multiple directories.

    mkdir -p devops/linux/day2

Purpose: Create nested directories.

    touch notes.txt

Purpose: Create an empty file.

    touch file1.txt file2.txt

Purpose: Create multiple empty files.

    rmdir day1

Purpose: Remove an empty directory.

3. VIEWING FILE CONTENTS

    cat notes.txt

Purpose: Display the entire file.

    less notes.txt

Purpose: View file page by page.

    head notes.txt

Purpose: Display the first 10 lines.

    head -n 2 notes.txt

Purpose: Display the first two lines.

    tail notes.txt

Purpose: Display the last 10 lines.

    tail -n 2 notes.txt

Purpose: Display the last two lines.

    tail -f application.log

Purpose: Monitor new log entries continuously.

4. FILE CONTENT CREATION

    echo "Welcome to Linux" > notes.txt

Purpose: Write content and overwrite existing content.

    echo "Learning DevOps" >> notes.txt

Purpose: Append content without overwriting existing content.

5. COPYING, MOVING AND DELETING

    cp notes.txt backup.txt

Purpose: Copy a file.

    cp notes.txt day1/

Purpose: Copy a file into a directory.

    mv notes.txt day1/

Purpose: Move a file.

    mv old.txt new.txt

Purpose: Rename a file.

    rm notes.txt

Purpose: Delete a file.

    rmdir day1

Purpose: Remove an empty directory.

6. FILE PERMISSIONS

    ls -l

Purpose: View file permissions.

    chmod u+x script.sh

Purpose: Add execute permission to owner.

    chmod u-w notes.txt

Purpose: Remove write permission from owner.

    chmod a+r notes.txt

Purpose: Give read permission to everyone.

    chmod 755 script.sh

Purpose: Owner gets rwx; group and others get r-x.

    chmod 644 notes.txt

Purpose: Owner gets rw-; group and others get r--.

    sudo chown jasim notes.txt

Purpose: Change file ownership to jasim.

7. IMPORTANT SYMBOLS

/ = Root directory.

~ = Home directory.

. = Current directory.

.. = Parent directory.
= Overwrite file contents.

>> = Append file contents
