# tShell – Custom Unix Shell

A custom Unix shell implemented in **C**, designed to provide command-line interaction with support for process management, command pipelines, I/O redirection, and interactive file navigation features.

tShell demonstrates core operating system concepts through the implementation of process creation, program execution, inter-process communication, and POSIX system calls.

## Features

### Command Execution
- Execute external Linux commands using `fork()`, `execvp()`, and `waitpid()`.
- Support built-in commands such as `cd`, `pwd`, and `exit`.
- Support background command execution.

### Process Management
- Create child processes using `fork()`.
- Execute programs using `execvp()`.
- Synchronize parent and child processes using `waitpid()`.

### Pipes and I/O Redirection
- Support command pipelines using `|`.
- Support input redirection using `<`.
- Support output redirection using `>`.
- Support append redirection using `>>`.

### Interactive Shell Features
- Maintain command history.
- Manage directory bookmarks with add, go, and list operations.
- Display recently modified files.
- Provide recursive filename searching.
- Display directory structures using a tree-style view.
- Show live filename suggestions while typing search commands.
- Navigate the shell using keyboard arrow keys.

### Command Utilities
- `profile` – Measure command execution time and display process information.
- `workspace` – Display the current directory, history size, and bookmark count.
- `recent` – List recently modified files.
- `search` – Recursively search for files by name.
- `tree` – Display the directory hierarchy.

## Technology Stack

| Technology | Purpose |
|---|---|
| C | Core implementation |
| Linux / POSIX | Operating system interface |
| POSIX System Calls | Process and file management |
| GNU Readline | Command-line history and input support |
| GCC | Compilation |

## Project Structure

```text
tShell/
├── tshell.c
└── README.md
```

## Getting Started

### Prerequisites

- Linux or a POSIX-compatible environment
- GCC compiler
- GNU Readline development library

### Installation

Install the required dependencies on Ubuntu/Debian:

```bash
sudo apt update
sudo apt install gcc libreadline-dev
```

### Compilation

```bash
gcc -std=gnu11 tshell.c -o tshell -lreadline
```

### Run

```bash
./tshell
```

## Example Commands

```bash
# Basic commands
pwd
ls
cd Documents

# Command pipeline
ls | grep txt

# Input and output redirection
cat < input.txt
ls > output.txt
echo Hello >> output.txt

# Background execution
sleep 10 &

# Command history
history

# Directory bookmarks
bookmark add projects /home/user/projects
bookmark list
bookmark go projects

# File operations
search report.pdf
tree
recent

# Command profiling
profile ls

# Workspace information
workspace

# Exit shell
exit
```

## Operating System Concepts Demonstrated

- Process creation and execution
- Parent-child process synchronization
- Inter-process communication using pipes
- File descriptor management
- Input/output redirection using `dup2()`
- Signal handling using `sigaction()`
- Directory traversal using POSIX APIs
- Terminal input handling using `termios`

## Learning Outcomes

Through this project, I explored how command-line shells interact with the operating system, how processes are created and managed, and how Linux system calls enable command execution, file operations, and inter-process communication.

## Author

Jithendra

## License

This project is available for educational and learning purposes.
