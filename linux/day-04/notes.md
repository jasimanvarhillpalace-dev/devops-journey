# Day 4 — Linux Processes, Packages, systemd and Logs

## 1. Process
A process is a program that is currently running on a computer.

- Every process has a PID (Process ID).
- Linux assigns resources such as CPU and memory to processes.
- Example: Nginx running on Ubuntu.

## 2. Foreground and Background
- Foreground: A process attached to the terminal. The terminal waits for it.
- Background: A process runs without occupying the terminal.
- `&` starts a command in the background.

## 3. Signals
A signal is a notification sent to a process.

- SIGTERM (15): Requests graceful termination.
- SIGKILL (9): Forces immediate termination.
- Try SIGTERM before SIGKILL.

## 4. Process and Thread
- Process: A running program with its own virtual memory space and resources.
- Thread: A unit of execution inside a process.
- One process can contain multiple threads.
- Threads in one process share its memory.

## 5. Process Monitoring
- `ps aux`: Displays process information (snapshot).
- `top`: Continuously monitors running processes.
- `P`: Sort by CPU usage.
- `M`: Sort by memory usage.

## 6. Nice Value
Nice values influence CPU scheduling priority.

- -20: Highest priority.
- 0: Default priority.
- +19: Lowest priority.
- Higher nice value means lower priority.

## 7. Package Management
A package is a bundle of software files and installation information.

APT:
- Higher-level package manager.
- Finds and installs software from configured repositories.
- Handles dependencies.

DPKG:
- Lower-level Debian package manager.
