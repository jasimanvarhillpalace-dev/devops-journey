DAY 001 – LINUX FOUNDATIONS
Date: 09 December 2026
Month 1 | Week 1 | DevOps Job-Readiness Plan

==================================================
NOTEBOOK 1 – CONCEPTS
==================================================

1. WHAT IS AN OPERATING SYSTEM (OS)?

An Operating System is system software that manages computer hardware and software resources and provides an environment for applications to run.

Main responsibilities:
- Process management – manages running programs.
- Memory management – manages RAM.
- File management – manages files and directories.
- Device management – manages hardware devices.
- Security – controls access and permissions.
- Networking – manages network communication.
Examples: Windows, Linux and macOS.

2. WHAT IS LINUX?

Linux is an open-source, Unix-like operating system family built around the Linux kernel.

Linux is widely used in:
- Web servers.
- Cloud computing.
- Data centres.
- Containers.
- Embedded systems.
- Supercomputers.
WHY COMPANIES USE LINUX:
- Open source – source code is publicly available.
- Stability – can run for long periods reliably.
- Security – provides permissions and access controls.
- Performance – uses system resources efficiently.
- Automation – supports shell scripts and automation tools.
- Cloud support – widely supported by AWS, Azure and GCP.
3. WHAT IS THE LINUX KERNEL?

The kernel is the core component of an operating system.

It acts as a bridge between applications and computer hardware.

Main responsibilities:
- CPU management.
- Memory management.
- Process management.
- Device management.
- Filesystem management.
- Networking.
Example: When an application needs memory, it requests the service through the kernel.

4. WHAT IS A SHELL?

A shell is a program that interprets user commands and communicates with the operating system.

Example:

    ls

The shell interprets this command and requests the appropriate operation.

POPULAR SHELLS:
- Bash – Bourne Again Shell; widely used in Linux.
- Zsh – Feature-rich interactive shell.
- Fish – User-friendly shell.
- Sh – Traditional Unix shell.
TERMINAL VS SHELL:
- Terminal – application or interface where you type commands.
- Shell – program that interprets commands.
Remember: A terminal is not the same thing as a shell.

5. WHAT IS A LINUX DISTRIBUTION?

A Linux distribution (distro) is a complete operating system built around the Linux kernel, bundled with utilities, libraries, package management tools and applications.

Examples:
- Ubuntu – popular beginner-friendly distribution.
- Debian – known for stability.
- Fedora – includes relatively recent technologies.
- Red Hat Enterprise Linux (RHEL) – enterprise-focused distribution.
IMPORTANT:

Linux = Kernel.

Ubuntu, Debian, Fedora and RHEL = Linux distributions.

6. WSL, WSL1, WSL2 AND VIRTUAL MACHINES

WHAT IS WSL?

WSL stands for Windows Subsystem for Linux.

It allows users to run a Linux environment directly on Windows without setting up a traditional dual-boot system.

WSL1 VS WSL2:

WSL1:
- Uses a compatibility layer.
- Translates Linux system calls.
- Does not use a real Linux kernel.
- Has more limited compatibility.
WSL2:
- Uses a real Linux kernel.
- Runs inside a lightweight managed virtual machine.
- Provides better Linux compatibility.
- Supports modern Linux development workflows.
- Works well with Docker.
WHAT IS A VIRTUAL MACHINE (VM)?

A Virtual Machine is a software-based computer that runs its own operating system using virtualised hardware.

Examples: VMware and VirtualBox.

WSL2 VS TRADITIONAL VM:
- WSL2 is managed and integrated with Windows.
- A traditional VM usually has separately configured virtual hardware, memory and storage.
- WSL2 is convenient for Linux development.
- Traditional VMs are useful for testing complete operating systems and isolated environments.
Our learning environment: Windows 11 + WSL2 + Ubuntu.

7. UNDERSTANDING THE LINUX COMMAND PROMPT

Example:

    jasim@server:~/project$

Meaning:
- jasim – Username.
- server – Hostname.
- ~ – User's home directory.
- /project – Current directory inside home.
- $ – Regular user prompt.
IMPORTANT SYMBOLS:
- $ – Usually indicates a regular user.
- – Usually indicates the root user.
- ~ – Home directory.
- / – Root directory.
8. IMPORTANT LINUX TERMINOLOGY

Kernel – Core of the operating system.

Shell – Interprets commands.

Terminal – Interface for entering commands.

Distribution – Complete OS package built around the Linux kernel.

Root user – Administrator account.

Hostname – Computer's network name.

Process – Running instance of a program.

CLI – Command Line Interface.

GUI – Graphical User Interface.

Open source – Source code is available for inspection and modification under its licence.
==================================================
NOTEBOOK 2 – PRACTICAL COMMANDS
==================================================

1. LINUX SYSTEM INFORMATION COMMANDS

COMMAND: uname -a

Purpose: Displays Linux kernel and system information.

Usage:

    uname -a

COMMAND: cat /etc/os-release

Purpose: Displays Linux distribution details.

Usage:

    cat /etc/os-release

COMMAND: whoami

Purpose: Displays the current username.

Usage:

    whoami

COMMAND: hostname

Purpose: Displays the computer hostname.

Usage:

    hostname

COMMAND: pwd

Purpose: Displays the current working directory.

Usage:

    pwd

2. WINDOWS POWERSHELL – WSL COMMANDS

IMPORTANT: These commands are executed in Windows PowerShell, not inside Ubuntu.

COMMAND: wsl --status

Purpose: Shows WSL configuration and status.

COMMAND: wsl --list --verbose

Purpose: Lists installed Linux distributions and their WSL versions.

COMMAND: wsl --shutdown

Purpose: Shuts down running WSL distributions.

COMMAND: wsl

Purpose: Starts the default Linux distribution.

EXAMPLES:

    wsl --status

    wsl --list --verbose

Example output:

NAME      STATE      VERSION
    Ubuntu    Running    2

This indicates Ubuntu is running using WSL2.

To stop WSL:

    wsl --shutdown

To reopen Ubuntu:

    wsl
