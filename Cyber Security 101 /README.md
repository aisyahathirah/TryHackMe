# Linux Fundamentals Part 1

**Learning Path:** Cybersecurity 101  
**Platform:** TryHackMe  
**Topic:** Linux Fundamentals  
**Status:** Completed

## 1. Room Overview

This room introduces the fundamentals of navigating and interacting with a Linux operating system through the command-line interface (CLI).

It covers essential Linux commands, file and directory navigation, searching for files and text, and using shell operators to control command execution and output.

## 2. Essential Linux Commands

These commands are commonly used to navigate the filesystem, identify the current user, and inspect files and directories.

| Command | Function | Example |
|---|---|---|
| `echo` | Displays text in the terminal. | `echo "TryHackMe"` |
| `whoami` | Displays the currently logged-in username. | `whoami` |
| `ls` | Lists files and directories. | `ls` |
| `ls -la` | Lists all files, including hidden files, with detailed information. | `ls -la` |
| `cd` | Changes the current working directory. | `cd folder4` |
| `cat` | Displays the contents of a file. | `cat note.txt` |
| `pwd` | Displays the full path of the current working directory. | `pwd` |

## 3. Searching for Files and Content

Linux provides built-in utilities to locate files and search for specific text within files.

| Command | Function | Example |
|---|---|---|
| `find` | Searches for files and directories based on specified criteria. | `find / -name passwords.txt 2>/dev/null` |
| `grep` | Searches for specific text or patterns inside files. | `grep "THM" access.log` |

**Key differences:**

- `find` searches for files and directories.
- `grep` searches for text within files.

These commands are particularly useful when investigating system files, searching through log files, or locating specific information.

## 4. Shell Operators and Redirection

Shell operators allow multiple commands to be executed together and control how command output is handled.

| Operator | Function | Example |
|---|---|---|
| `&` | Runs a command in the background. | `command &` |
| `&&` | Executes the second command only if the first command succeeds. | `cmd1 && cmd2` |
| `>` | Redirects output into a file, overwriting existing content. | `echo "example" > notes.txt` |
| `>>` | Redirects output into a file, appending to existing content. | `echo "TryHackMe" >> notes.txt` |

**Important distinction:**

- `>` replaces the existing file content.
- `>>` preserves existing content and adds new output at the end.

## 5. Key Takeaways

Through this room, I learned the fundamentals of interacting with a Linux system using the terminal.

Key concepts covered:

- Navigating directories and understanding the Linux filesystem.
- Identifying the current user and working directory.
- Viewing files and listing directory contents.
- Searching for files using `find` and searching file contents using `grep`.
- Understanding command execution through shell operators.
- Redirecting terminal output into files.

**Practical Application:** These foundational commands are useful in system administration, troubleshooting, log analysis, and cybersecurity investigations, particularly when working with Linux-based systems.

---

*Part of my ongoing hands-on cybersecurity learning journey through TryHackMe's Cybersecurity 101 learning path.*
