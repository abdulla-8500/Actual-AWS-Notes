# 🐧 LINUX COMPLETE NOTES
## Beginner to Advanced — Simple English

---

# 1. What is Linux?

Linux is an open-source operating system used to manage computer hardware, software, files, processes, memory, and other system resources.

### Simple Definition

Linux is an operating system that allows users to interact with a computer using commands or a graphical interface.

### Why Do We Use Linux?

- To manage files and directories.
- To run applications and services.
- To manage users and permissions.
- To monitor processes and system resources.
- To manage networks.
- To run web servers and other applications.

### Examples of Linux Distributions

- Ubuntu
- Debian
- Red Hat Enterprise Linux (RHEL)
- Fedora
- Rocky Linux
- Linux Mint

**Remember:** Linux technically refers to the kernel. A Linux distribution combines the Linux kernel with system tools, libraries, package management, and other software.

---

# 2. Linux Architecture

Linux architecture explains how users, applications, the kernel, and hardware work together.

### Main Components

**1. Hardware**

Hardware includes the CPU, RAM, hard disk, SSD, network card, keyboard, and other physical devices.

**2. Kernel**

The kernel is the core part of the operating system. It manages hardware and system resources.

Its main responsibilities include:

- Process management
- Memory management
- Device management
- File-system management
- Network management
- Security and access control

**3. System Libraries**

System libraries provide functions that applications can use to request operating system services.

**4. Shell**

A shell allows users to interact with the operating system through commands.

Examples:

- Bash
- Zsh
- Fish
- Dash

**5. System Utilities and Applications**

System utilities help users perform tasks such as managing files, checking processes, and monitoring the system.

Examples: `ls`, `cp`, `grep`, and `ps`.

Applications include text editors, web servers, and database software.

**6. User**

A user interacts with Linux through a shell, graphical interface, or application.

### Simplified Architecture

```text
User
  |
  v
Shell or Application
  |
  v
System Libraries and System Calls
  |
  v
Kernel
  |
  v
Hardware
```

This is a simplified view. The exact path depends on the operation being performed.

### Example

When a user runs the `ls` command:

1. The user enters `ls` in the terminal.
2. The shell interprets the command and starts the program.
3. The program requests directory information through operating system interfaces.
4. The kernel accesses the required file-system information and checks permissions.
5. The program displays the directory contents.

**Remember:** The shell and kernel are different. The shell accepts commands; the kernel manages system resources.

---

# 3. Linux File-System Hierarchy

Linux stores files and directories in a tree-like structure that starts from the root directory `/`.

| Directory | Purpose |
|---|---|
| `/` | Root of the entire file system |
| `/home` | Home directories of regular users |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/var` | Variable data, such as logs and application data |
| `/tmp` | Temporary files |
| `/usr` | Many user applications, libraries, and utilities |
| `/bin` | Essential user commands; often linked to `/usr/bin` on modern systems |
| `/sbin` | System administration commands; often linked to `/usr/sbin` on modern systems |
| `/dev` | Files representing devices |
| `/proc` | Virtual file system containing process and kernel information |
| `/sys` | Information about devices and the kernel |
| `/boot` | Files needed to boot the system |
| `/mnt` | Common temporary mount point |
| `/media` | Common mount point for removable media |
| `/opt` | Optional application software |
| `/lib` | Essential shared libraries; often linked to `/usr/lib` on modern systems |

**Important:** The exact directory layout can vary between Linux distributions.

---

# 4. Basic Linux Commands

### `pwd`

Displays the current working directory.

```bash
pwd
```

### `ls`

Lists files and directories.

```bash
ls
ls -l
ls -a
ls -lh
```

- `ls -l`: Displays detailed information.
- `ls -a`: Includes hidden files.
- `ls -lh`: Displays file sizes in a human-readable format.

### `cd`

Changes the current directory.

```bash
cd /home
cd ..
cd ~
cd -
```

- `cd ..`: Moves to the parent directory.
- `cd ~`: Moves to the current user's home directory.
- `cd -`: Returns to the previous working directory.

### `clear`

Clears the terminal screen.

```bash
clear
```

### `whoami`

Displays the current username.

```bash
whoami
```

### `hostname`

Displays the system hostname.

```bash
hostname
```

### `date`

Displays the current date and time.

```bash
date
```

### `cal`

Displays a calendar if the utility is installed.

```bash
cal
```

---

# 5. File and Directory Management

### `mkdir`

Creates a directory.

```bash
mkdir projects
mkdir -p projects/linux/notes
```

`-p` creates missing parent directories as needed.

### `touch`

Creates an empty file if it does not exist. If the file exists, it updates its timestamps.

```bash
touch notes.txt
```

### `cp`

Copies files or directories.

```bash
cp file.txt backup.txt
cp file.txt /home/user/
cp -r folder1 folder2
```

`-r` copies directories recursively.

### `mv`

Moves or renames files and directories.

```bash
mv old.txt new.txt
mv file.txt /home/user/
```

### `rm`

Removes files.

```bash
rm file.txt
rm -r folder1
```

**Warning:** `rm` normally does not move files to a recycle bin. Check the path before removing anything.

### `rmdir`

Removes an empty directory.

```bash
rmdir empty_folder
```

### Absolute and Relative Paths

**Absolute path:** Starts from `/`.

```bash
/home/user/notes.txt
```

**Relative path:** Starts from the current working directory.

```bash
documents/notes.txt
```

---

# 6. Viewing and Searching Files

### `cat`

Displays file contents.

```bash
cat notes.txt
```

### `less`

Displays a file one screen at a time.

```bash
less notes.txt
```

Press `q` to quit.

### `head`

Displays the first 10 lines by default.

```bash
head notes.txt
head -n 5 notes.txt
```

### `tail`

Displays the last 10 lines by default.

```bash
tail notes.txt
tail -n 20 notes.txt
tail -f /var/log/syslog
```

`tail -f` follows new lines added to a file.

### `grep`

Searches for text patterns.

```bash
grep "error" app.log
grep -i "error" app.log
grep -n "error" app.log
grep -r "error" /home/user/logs/
```

- `-i`: Ignores case.
- `-n`: Shows line numbers.
- `-r`: Searches recursively.

### `find`

Searches for files and directories.

```bash
find /home/user -name "notes.txt"
find /home/user -type f
find /home/user -type d
```

- `-type f`: Regular files.
- `-type d`: Directories.

### `wc`

Counts lines, words, and bytes.

```bash
wc notes.txt
wc -l notes.txt
wc -w notes.txt
```

### `sort`

Sorts lines of text.

```bash
sort names.txt
sort -r names.txt
```

### `uniq`

Removes adjacent duplicate lines.

```bash
sort names.txt | uniq
```

Sorting first helps group identical lines together.

### `cut`

Extracts fields or characters from each line.

```bash
cut -d ':' -f 1 /etc/passwd
```

This extracts the first colon-separated field from each line.

---

# 7. Input, Output, Redirection, and Pipes

Linux commands commonly use standard input, standard output, and standard error.

| Stream | Number | Meaning |
|---|---:|---|
| Standard input | 0 | Input received by a command |
| Standard output | 1 | Normal command output |
| Standard error | 2 | Error messages |

### Output Redirection: `>`

Writes output to a file, replacing its previous contents.

```bash
ls > files.txt
```

### Append Output: `>>`

Adds output to the end of a file.

```bash
date >> log.txt
```

### Input Redirection: `<`

Reads input from a file.

```bash
sort < names.txt
```

### Redirect Errors

```bash
command 2> errors.txt
```

### Redirect Both Output and Errors

```bash
command > output.txt 2>&1
```

This sends standard output and standard error to the same file.

### Pipe: `|`

Sends the output of one command to another command.

```bash
ls -l | less
ps aux | grep nginx
cat access.log | wc -l
```

A pipe connects commands so the output of one can become the input of the next.

---

# 8. Linux File Permissions

Linux permissions control who can read, modify, or execute files and directories.

### Three Permission Groups

- **User (u):** The file owner.
- **Group (g):** Users belonging to the file's group.
- **Others (o):** Other users.

### Permission Types

| Permission | Symbol | Meaning for a File | Meaning for a Directory |
|---|---|---|---|
| Read | `r` | Read contents | List directory entries |
| Write | `w` | Modify contents | Create, remove, or rename entries, subject to other restrictions |
| Execute | `x` | Run the file if executable | Enter or traverse the directory |

### Check Permissions

```bash
ls -l
```

Example:

```text
-rwxr-xr--
```

This represents:

- Owner: `rwx`
- Group: `r-x`
- Others: `r--`

### `chmod`

Changes file permissions.

```bash
chmod 755 script.sh
chmod 644 notes.txt
chmod u+x script.sh
```

Numeric permissions:

| Number | Permission |
|---:|---|
| 0 | `---` |
| 1 | `--x` |
| 2 | `-w-` |
| 3 | `-wx` |
| 4 | `r--` |
| 5 | `r-x` |
| 6 | `rw-` |
| 7 | `rwx` |

For example, `755` means owner has `rwx`, while group and others have `r-x`.

### `chown`

Changes the owner of a file or directory.

```bash
sudo chown user file.txt
sudo chown user:group file.txt
```

### `chgrp`

Changes the group ownership.

```bash
sudo chgrp developers file.txt
```

**Remember:** Use permissions that provide only the access needed. Avoid giving everyone full permissions without a reason.

---

# 9. Users and Groups

Linux supports multiple users. Each user can have different permissions.

### `id`

Displays the current user's UID, GID, and groups.

```bash
id
id username
```

### `who`

Displays users currently logged in.

```bash
who
```

### `w`

Displays logged-in users and their activity.

```bash
w
```

### `useradd`

Creates a user account.

```bash
sudo useradd -m username
```

`-m` creates the user's home directory.

### `passwd`

Sets or changes a user's password.

```bash
sudo passwd username
```

### `usermod`

Modifies an existing user account.

```bash
sudo usermod -aG developers username
```

`-aG` adds the user to supplementary groups without replacing existing supplementary group memberships.

### `groupadd`

Creates a group.

```bash
sudo groupadd developers
```

### `userdel`

Deletes a user account.

```bash
sudo userdel username
```

Review the account and its data before deleting a user. Deleting an account does not necessarily remove all files owned by that user.

---

# 10. Root User and `sudo`

### Root User

The root user is the system's administrator and has extensive privileges.

### `sudo`

Runs an authorized command with elevated privileges.

```bash
sudo apt update
sudo systemctl status ssh
```

### Why Do We Use `sudo`?

Some tasks require administrative permissions, such as installing software, changing system configuration, and managing services.

**Remember:** Use `sudo` only when necessary. Avoid running commands with elevated privileges if ordinary user permissions are sufficient.

---

# 11. Package Management

A package manager installs, updates, and removes software.

The commands depend on the Linux distribution.

### Ubuntu and Debian: APT

Update the package list:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Install a package:

```bash
sudo apt install nginx
```

Remove a package:

```bash
sudo apt remove nginx
```

Search for a package:

```bash
apt search nginx
```

### RHEL-Based Systems: DNF

Install a package:

```bash
sudo dnf install nginx
```

Update packages:

```bash
sudo dnf upgrade
```

Remove a package:

```bash
sudo dnf remove nginx
```

**Remember:** `apt` is commonly used on Ubuntu and Debian. `dnf` is commonly used on modern Fedora and RHEL-based systems.

---

# 12. Process Management

A process is a running instance of a program.

### `ps`

Displays process information.

```bash
ps
ps aux
```

### `top`

Displays running processes and system resource usage interactively.

```bash
top
```

### `htop`

Provides an interactive process viewer if installed.

```bash
htop
```

### `pgrep`

Finds process IDs by process name or pattern.

```bash
pgrep nginx
```

### `kill`

Sends a signal to a process.

```bash
kill PID
kill -9 PID
```

A normal `kill PID` sends `SIGTERM` by default, asking the process to terminate. `kill -9 PID` sends `SIGKILL`, which forces termination and does not allow normal cleanup.

**Best practice:** Try normal termination first. Use `SIGKILL` only when necessary.

### `jobs`

Displays jobs started in the current shell.

```bash
jobs
```

### `bg` and `fg`

Resume or bring shell jobs into the background or foreground.

```bash
bg
fg
```

These commands work with jobs managed by the current shell.

---

# 13. System Resource Monitoring

### `free`

Displays memory usage.

```bash
free -h
```

The `available` value estimates how much memory can be used by applications without needing significant swapping. It is often more useful than looking only at `free` memory.

### `uptime`

Displays how long the system has been running and its load averages.

```bash
uptime
```

### `df`

Displays available and used space on mounted file systems.

```bash
df -h
```

### `du`

Estimates the space used by files and directories.

```bash
du -sh /home/user
du -sh *
```

### `lscpu`

Displays CPU information.

```bash
lscpu
```

### `lsmem`

Displays information about memory ranges if supported.

```bash
lsmem
```

### `vmstat`

Displays information about processes, memory, swapping, and CPU activity.

```bash
vmstat
```

**Remember:** `df` reports file-system space. `du` estimates the space used by files and directories. Their results can differ, including when deleted files are still held open by a process.

---

# 14. Disks and File Systems

### `lsblk`

Lists block devices and their partitions.

```bash
lsblk
```

### `blkid`

Displays file-system type and UUID information for block devices.

```bash
sudo blkid
```

### `mount`

Displays mounted file systems or mounts a file system.

```bash
mount
```

### `umount`

Unmounts a mounted file system.

```bash
sudo umount /mnt/data
```

Use the actual mount point and ensure the file system is not in use.

### `du` and `df`

- `df -h`: Shows available and used file-system space.
- `du -sh directory`: Estimates how much space a directory uses.

**Important:** A disk or partition must have a suitable file system before it can be used like a normal file-system mount. Mounting makes that file system accessible at a directory called a mount point.

---

# 15. Archive and Compression Commands

### `tar`

Creates or extracts archive files.

Create an archive:

```bash
tar -cvf archive.tar folder/
```

Extract an archive:

```bash
tar -xvf archive.tar
```

Create a gzip-compressed archive:

```bash
tar -czvf archive.tar.gz folder/
```

Extract a gzip-compressed archive:

```bash
tar -xzvf archive.tar.gz
```

### `gzip`

Compresses a file.

```bash
gzip file.txt
```

### `gunzip`

Decompresses a gzip-compressed file.

```bash
gunzip file.txt.gz
```

### Common `tar` Options

| Option | Meaning |
|---|---|
| `-c` | Create an archive |
| `-x` | Extract an archive |
| `-v` | Show processed files |
| `-f` | Specify the archive file |
| `-z` | Use gzip compression |

---

# 16. Links in Linux

Linux supports hard links and symbolic links.

### Symbolic Link

A symbolic link points to a path.

```bash
ln -s file.txt shortcut.txt
```

If the original target is moved or deleted, the symbolic link may stop working.

### Hard Link

A hard link refers to the same underlying file data through another directory entry.

```bash
ln file.txt hardlink.txt
```

Hard links normally cannot cross file-system boundaries. Creating hard links to directories is generally restricted.

**Remember:** A symbolic link points to a path. A hard link refers to the same underlying file.

---

# 17. Environment Variables

Environment variables store values that programs and shells can use.

### `echo`

Displays a variable's value.

```bash
echo $HOME
echo $PATH
```

### `env`

Displays exported environment variables.

```bash
env
```

### `export`

Makes a shell variable available to child processes.

```bash
export APP_ENV=development
```

### `unset`

Removes a shell variable.

```bash
unset APP_ENV
```

### Common Environment Variables

| Variable | Meaning |
|---|---|
| `HOME` | User's home directory |
| `PATH` | Directories searched for executable commands |
| `USER` | Commonly contains the current username |
| `SHELL` | User's configured login shell on many systems |
| `PWD` | Current working directory in the shell |

---

# 18. Text Editors

Text editors allow users to create and modify files.

### `nano`

Opens a file in the Nano editor.

```bash
nano notes.txt
```

Common shortcuts:

- `Ctrl + O`: Save the file.
- `Ctrl + X`: Exit.
- `Ctrl + W`: Search.

### `vim`

Opens a file in Vim.

```bash
vim notes.txt
```

Basic Vim commands:

- `i`: Enter insert mode.
- `Esc`: Return to normal mode.
- `:w`: Save.
- `:q`: Quit.
- `:wq`: Save and quit.
- `:q!`: Quit without saving changes.

---

# 19. Linux Networking Commands

### `ip addr`

Displays network interfaces and IP addresses.

```bash
ip addr
```

### `ip route`

Displays the routing table.

```bash
ip route
```

### `ping`

Tests network reachability using ICMP echo requests, where permitted.

```bash
ping -c 4 example.com
```

A failed ping does not always mean the destination is unavailable. Firewalls may block ICMP.

### `ss`

Displays socket information.

```bash
ss -tuln
```

Common options:

- `-t`: TCP sockets.
- `-u`: UDP sockets.
- `-l`: Listening sockets.
- `-n`: Numeric addresses and ports.

### `curl`

Transfers data to or from a URL.

```bash
curl https://example.com
curl -I https://example.com
```

`-I` requests response headers.

### `wget`

Downloads files from the web.

```bash
wget https://example.com/file.zip
```

### `getent`

Queries system databases, including name-service databases.

```bash
getent hosts example.com
```

### `traceroute`

Shows the network path toward a destination if installed and supported.

```bash
traceroute example.com
```

### `hostname -I`

Displays configured IP addresses on many Linux systems.

```bash
hostname -I
```

---

# 20. Services and `systemctl`

A service is a background program that provides a function, such as SSH access or web serving.

On many Linux distributions, `systemd` manages services.

### Check Service Status

```bash
systemctl status ssh
```

The service name can differ between distributions.

### Start a Service

```bash
sudo systemctl start ssh
```

### Stop a Service

```bash
sudo systemctl stop ssh
```

### Restart a Service

```bash
sudo systemctl restart ssh
```

### Reload a Service

```bash
sudo systemctl reload nginx
```

Reload works only if the service supports it.

### Enable a Service at Boot

```bash
sudo systemctl enable ssh
```

### Disable a Service at Boot

```bash
sudo systemctl disable ssh
```

### Enable and Start a Service

```bash
sudo systemctl enable --now ssh
```

**Remember:**

- `start` starts the service now.
- `enable` configures the service to start automatically at boot.
- `restart` stops and starts the service.
- `reload` asks a supported service to reload its configuration.

---

# 21. Linux Logs

Logs record system and application events. They help users understand errors and investigate problems.

### Common Log Directory

```text
/var/log/
```

Examples of log files may include:

- `/var/log/syslog` on some Debian-based systems.
- `/var/log/messages` on some RHEL-based systems.
- `/var/log/auth.log` on some Debian-based systems.

The exact files depend on the distribution and logging configuration.

### `journalctl`

Reads logs collected by systemd's journal.

Show recent journal entries:

```bash
journalctl -n 50
```

Show logs for a service:

```bash
journalctl -u nginx
```

Follow new journal entries:

```bash
journalctl -f
```

Show logs from the current boot:

```bash
journalctl -b
```

### `tail -f`

Follows new lines added to a log file.

```bash
tail -f /var/log/syslog
```

Use the log file that exists on your system.

---

# 22. Scheduling Tasks with Cron

Cron runs scheduled commands and scripts.

### `crontab -e`

Opens the current user's cron schedule for editing.

```bash
crontab -e
```

### `crontab -l`

Lists the current user's scheduled cron jobs.

```bash
crontab -l
```

### Cron Format

```text
* * * * * command
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

### Example: Run Every Day at 9:00 AM

```cron
0 9 * * * /home/user/backup.sh
```

This schedules the script to run every day at 9:00 AM according to the cron environment's time settings.

**Remember:** Ensure the script has appropriate permissions and use suitable paths in scheduled jobs.

---

# 23. SSH

SSH stands for Secure Shell. It allows users to connect securely to another computer over a network.

### Connect to a Remote System

```bash
ssh username@server_ip
```

### Connect Using a Private Key

```bash
ssh -i private-key.pem username@server_ip
```

### Copy a File to a Remote System

```bash
scp file.txt username@server_ip:/home/username/
```

### Copy a File from a Remote System

```bash
scp username@server_ip:/home/username/file.txt .
```

### Important SSH Points

- The SSH server must be running on the destination.
- The destination must be reachable over the network.
- The username and authentication method must be valid.
- The firewall must allow the SSH connection.
- Private keys must be protected.

---

# 24. Hardware and System Information

### `uname`

Displays kernel and system information.

```bash
uname
uname -r
uname -a
```

### `lscpu`

Displays CPU information.

```bash
lscpu
```

### `lsblk`

Displays block devices and partitions.

```bash
lsblk
```

### `free -h`

Displays memory information.

```bash
free -h
```

### `df -h`

Displays file-system disk usage.

```bash
df -h
```

### `uptime`

Displays system uptime and load averages.

```bash
uptime
```

---

# 25. Useful Shell Operators

### Semicolon: `;`

Runs commands one after another, regardless of whether the previous command succeeds.

```bash
date; pwd; whoami
```

### AND: `&&`

Runs the next command only if the previous command succeeds.

```bash
mkdir test && cd test
```

### OR: `||`

Runs the next command only if the previous command fails.

```bash
cd missing_directory || echo "Directory not found"
```

### Background: `&`

Starts a command in the background of the current shell.

```bash
sleep 60 &
```

### Wildcard: `*`

Matches zero or more characters in file-name patterns.

```bash
ls *.txt
```

### Question Mark: `?`

Matches one character in a shell filename pattern.

```bash
ls file?.txt
```

---

# 26. Exit Status

A command returns an exit status when it finishes.

- `0`: Usually means success.
- Non-zero: Usually indicates failure or another condition.

### Check the Last Exit Status

```bash
echo $?
```

Example:

```bash
ls
echo $?
```

The value of `$?` is the exit status of the most recently completed command or pipeline, depending on the shell and what ran immediately before it.

### Use Exit Status with Operators

```bash
mkdir test && echo "Directory created"
```

The message runs only if `mkdir` succeeds.

```bash
cd missing || echo "Command failed"
```

The message runs if `cd` fails.

---

# 27. Basic Bash Scripting

A shell script is a file containing commands that a shell can run.

### Create a Script

Create a file named `hello.sh`:

```bash
nano hello.sh
```

Add:

```bash
#!/bin/bash

echo "Hello, Linux!"
```

The first line identifies the interpreter used to run the script.

### Give Execute Permission

```bash
chmod +x hello.sh
```

### Run the Script

```bash
./hello.sh
```

You can also run it with Bash:

```bash
bash hello.sh
```

### Variables

```bash
#!/bin/bash

name="Sam"
echo "Hello, $name"
```

Do not put spaces around `=` when assigning a shell variable.

### User Input

```bash
#!/bin/bash

echo "Enter your name:"
read name
echo "Hello, $name"
```

### If-Else

```bash
#!/bin/bash

read -p "Enter a number: " number

if [ "$number" -gt 10 ]; then
    echo "Greater than 10"
else
    echo "10 or less"
fi
```

This example assumes the user enters a valid integer.

### For Loop

```bash
#!/bin/bash

for number in 1 2 3 4 5
do
    echo "$number"
done
```

### While Loop

```bash
#!/bin/bash

count=1

while [ "$count" -le 5 ]
do
    echo "$count"
    count=$((count + 1))
done
```

### Functions

```bash
#!/bin/bash

greet() {
    echo "Hello!"
}

greet
```

### Important Scripting Practices

- Quote variables when appropriate, such as `"$name"`.
- Use meaningful variable names.
- Check command results when failures matter.
- Avoid running destructive commands without checking their targets.
- Use the correct interpreter for the script.

---

# 28. Important Linux System Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Protected password-related account information |
| `/etc/group` | Group information |
| `/etc/hostname` | System hostname on many distributions |
| `/etc/hosts` | Local hostname-to-address mappings |
| `/etc/resolv.conf` | DNS resolver configuration; may be managed by other services |
| `/etc/fstab` | File systems configured for mounting |
| `/etc/ssh/sshd_config` | SSH server configuration on many systems |
| `/etc/sudoers` | Sudo authorization configuration |

**Important:** Do not edit system configuration files without understanding the changes. Use the appropriate administrative permissions.

---

# 29. Practical Linux Workflows

### Workflow 1: Find a File

```bash
find /home/user -name "notes.txt"
```

### Workflow 2: Search for an Error in a Log

```bash
grep -i "error" app.log
```

### Workflow 3: Check Disk Space

```bash
df -h
du -sh /home/user
```

### Workflow 4: Check a Process

```bash
ps aux | grep nginx
```

The `grep` command may also match its own search command. For service status, `systemctl status nginx` may be more direct when the service is managed by systemd.

### Workflow 5: Check Listening Ports

```bash
ss -tuln
```

### Workflow 6: Check a Service

```bash
systemctl status nginx
```

### Workflow 7: Read Recent Logs

```bash
journalctl -u nginx -n 50
```

### Workflow 8: Check Memory

```bash
free -h
```

These workflows combine commands already introduced in the notes.

---

# 30. Common Linux Troubleshooting

### Problem: Permission Denied

Possible reasons:

- The current user does not have the required permissions.
- The file or directory permissions do not allow the operation.
- The operation requires administrative privileges.

Check:

```bash
ls -l filename
whoami
```

Use `sudo` only when the task genuinely requires it and you are authorized.

### Problem: Command Not Found

Possible reasons:

- The command is not installed.
- The command name is incorrect.
- The executable is not in the shell's `PATH`.

Check:

```bash
command -v command_name
echo "$PATH"
```

Replace `command_name` with the actual command.

### Problem: Disk Is Full

Check:

```bash
df -h
du -sh /home/user
```

### Problem: Service Is Not Running

Check:

```bash
systemctl status service_name
journalctl -u service_name -n 50
```

Replace `service_name` with the actual service name.

### Problem: Cannot Connect to a Server

Check:

```bash
ip addr
ip route
getent hosts example.com
ss -tuln
```

These commands check interface information, routes, name resolution, and listening sockets. Additional checks may be needed depending on the problem.

---

# 31. Linux Interview Questions and Answers

### 1. What is Linux?

Linux is an open-source operating system kernel. Linux distributions combine it with system tools and software to provide a complete operating system.

### 2. What is the kernel?

The kernel is the core part of the operating system. It manages processes, memory, hardware, and other system resources.

### 3. What is a shell?

A shell is a program that allows users to interact with the operating system through commands.

### 4. What is the difference between Linux and a Linux distribution?

Linux is the kernel. A Linux distribution includes the kernel along with system tools, libraries, package management, and other software.

### 5. What is the root directory?

The root directory `/` is the top-level directory of the Linux file-system hierarchy.

### 6. What is the difference between an absolute and relative path?

An absolute path starts from `/`. A relative path is interpreted from the current working directory.

### 7. What is a process?

A process is a running instance of a program.

### 8. What is the difference between `kill` and `kill -9`?

`kill` sends `SIGTERM` by default, asking a process to terminate. `kill -9` sends `SIGKILL`, forcing termination without allowing normal cleanup.

### 9. What is the difference between `df` and `du`?

`df` displays file-system space usage. `du` estimates the space used by files and directories.

### 10. What is `sudo`?

`sudo` allows an authorized user to run a command with elevated privileges.

### 11. What is the difference between `>` and `>>`?

`>` replaces the target file's contents. `>>` appends output to the file.

### 12. What is a pipe?

A pipe `|` sends one command's output to another command as input.

### 13. What is cron?

Cron is a scheduling service used to run commands or scripts at specified times.

### 14. What is SSH?

SSH is a protocol used to connect securely to remote systems.

### 15. What is the difference between `start` and `enable` in systemd?

`start` starts a service now. `enable` configures it to start automatically during boot.

### 16. What is a symbolic link?

A symbolic link is a file that points to another path.

### 17. What is `grep` used for?

`grep` searches text for matching patterns.

### 18. What is an environment variable?

An environment variable stores a value that a process can use, such as `PATH` or `HOME`.

### 19. What is a shell script?

A shell script is a file containing commands that a shell can execute.

### 20. What is an exit status?

An exit status is a numeric result returned by a command. Zero usually indicates success, while a non-zero value usually indicates failure or another condition.

---

# 32. Quick Revision

| Command | Use |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files and directories |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `touch` | Create a file or update timestamps |
| `cp` | Copy files or directories |
| `mv` | Move or rename |
| `rm` | Remove files or directories |
| `cat` | Display file contents |
| `less` | Read a file page by page |
| `head` | Show the beginning of a file |
| `tail` | Show the end of a file |
| `grep` | Search text |
| `find` | Find files and directories |
| `wc` | Count lines, words, and bytes |
| `chmod` | Change permissions |
| `chown` | Change ownership |
| `id` | Show user and group IDs |
| `ps` | Display process information |
| `top` | Monitor processes |
| `kill` | Send a signal to a process |
| `free -h` | Display memory usage |
| `df -h` | Display file-system space |
| `du -sh` | Estimate directory size |
| `lsblk` | List block devices |
| `ip addr` | Show network interfaces |
| `ip route` | Show routes |
| `ping` | Test ICMP reachability |
| `ss -tuln` | Show listening sockets |
| `curl` | Transfer data from a URL |
| `systemctl` | Manage systemd services |
| `journalctl` | Read systemd journal logs |
| `crontab` | Manage cron schedules |
| `ssh` | Connect to a remote system |
| `tar` | Create or extract archives |

---

# 33. Essential Concepts to Remember

- Linux is open-source, and its kernel manages system resources.
- A Linux distribution combines the kernel with other software.
- `/` is the root directory.
- `/home` commonly stores regular users' home directories.
- `/etc` stores system configuration files.
- The shell and kernel perform different jobs.
- File permissions control access.
- Processes are running instances of programs.
- `sudo` provides elevated privileges to authorized users.
- `df` and `du` report different kinds of disk usage.
- `systemctl` manages services on systemd-based systems.
- `journalctl` reads systemd journal logs.
- SSH provides secure remote access.
- Cron schedules commands and scripts.
- Shell scripts automate command-line tasks.

---

# 34. Daily Linux Practice Checklist

Use this checklist to track your practice.

- [ ] Navigate directories using `pwd`, `ls`, and `cd`.
- [ ] Create, copy, move, and remove test files.
- [ ] Read files using `cat`, `less`, `head`, and `tail`.
- [ ] Search text using `grep` and locate files using `find`.
- [ ] Practice redirection and pipes.
- [ ] Understand permissions using `ls -l` and `chmod`.
- [ ] Check users and groups using `id` and related commands.
- [ ] View processes using `ps` and `top`.
- [ ] Check memory and disk space using `free`, `df`, and `du`.
- [ ] View network information using `ip` and `ss`.
- [ ] Check a service using `systemctl`.
- [ ] Read logs using `journalctl`.
- [ ] Create and run a simple Bash script.
- [ ] Revise the interview questions.

---

# 35. Final Revision Advice

Learn Linux in this order:

1. Basic commands and directory navigation.
2. File and directory management.
3. Viewing, searching, and processing text.
4. Permissions, users, and groups.
5. Processes and system resources.
6. Disks and file systems.
7. Networking commands.
8. Services and logs.
9. SSH and task scheduling.
10. Basic shell scripting.

**Best way to learn:** Understand what a command does, practise it on a test file or directory, and learn when to use it. Avoid running unfamiliar destructive commands on important files or systems.
