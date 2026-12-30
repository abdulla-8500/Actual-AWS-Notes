# 🐧 COMPLETE LINUX ADMINISTRATION COURSE
## Day 1 to Day 12 – Beginner to Intermediate
### Detailed Theory | Commands | Practical Labs | Troubleshooting | Interview Preparation

**Operating System:** Ubuntu Linux  
**Level:** Beginner to Intermediate  
**Learning Approach:** Practical First  
**Target Roles:**
- Linux System Administrator
- AWS Cloud Engineer
- DevOps Engineer
- Cloud Support Associate
- Site Reliability Engineer (SRE)

---

# COURSE ROADMAP

| Day | Chapter | Main Learning |
|---|---|---|
| 01 | Linux Fundamentals | Linux, architecture, directories, basic commands |
| 02 | File and Directory Management | Create, copy, move, delete, navigate |
| 03 | File Content Management | Read, write, edit, search files |
| 04 | Permissions and Ownership | chmod, chown, chgrp, special permissions |
| 05 | Users and Groups | User creation, group management, sudo |
| 06 | Package Management | APT, DPKG, DNF, YUM, software installation |
| 07 | Process Management | PID, processes, signals, systemd services |
| 08 | Networking | IP, DNS, ports, SSH, SCP, firewall |
| 09 | Storage Management | Disks, partitions, filesystems, mounting, EBS |
| 10 | Shell Scripting | Variables, conditions, loops, functions, cron |
| 11 | Log Management | Logs, journalctl, grep, logrotate |
| 12 | System Monitoring | CPU, RAM, disk I/O, uptime, health checks |

---

# DAY 1 – LINUX FUNDAMENTALS AND BASIC COMMANDS

## 1. What is Linux?

### Technical Definition

Linux is an open-source, Unix-like operating system kernel. It manages communication between computer hardware and software.

A complete Linux operating system is generally provided through a Linux distribution, which includes the Linux kernel, system utilities, libraries, package management tools and applications.

### Simple Explanation

Jaise hum apne laptop mein Windows install karte hain, waise hi Linux bhi ek operating system hai.

Linux computer ke hardware resources manage karta hai:

- CPU
- RAM
- Hard Disk
- Network
- Running applications

Example: Jab tum AWS EC2 par Ubuntu server launch karte ho, toh us server par Linux operating system run karta hai.

### Why do companies use Linux?

1. Linux open-source hai.
2. Servers ke liye widely used hai.
3. Command-line se powerful administration possible hai.
4. Automation aur scripting easy hai.
5. Docker aur Kubernetes jaise tools Linux environments mein commonly run hote hain.
6. Cloud infrastructure mein Linux ka extensive use hota hai.

### Real Company Example

Suppose ek company ki website AWS EC2 Ubuntu instance par hosted hai.

Architecture:

```text
User Browser
     |
     v
Internet
     |
     v
AWS EC2 Instance
     |
     v
Ubuntu Linux
     |
     v
Nginx Web Server
     |
     v
Company Website
```

Linux administrator ka responsibility hai server ko configure, secure, monitor aur troubleshoot karna.

## 2. What is a Linux Distribution?

### Technical Definition

A Linux distribution is a complete operating system built around the Linux kernel with system utilities, libraries, package managers and additional software.

### Simple Explanation

Linux kernel akela complete user-friendly operating system nahi hota.

Different organizations kernel ke saath required software package karke complete operating system banati hain. Usko Linux distribution kehte hain.

### Popular Linux Distributions

| Distribution | Common Use |
|---|---|
| Ubuntu | Cloud servers, development |
| Debian | Stable servers |
| RHEL | Enterprise infrastructure |
| Amazon Linux | AWS environments |
| Fedora | Development and testing |
| Rocky Linux | Enterprise-compatible workloads |
| Kali Linux | Security testing |

### Practical: Check Linux Distribution

**Command:**

```bash
cat /etc/os-release
```

**Definition:** Displays identification information about the installed operating system distribution.

**Simple Explanation:** Is command se pata chalta hai tumhare system mein Ubuntu hai, Debian hai ya koi aur Linux distribution.

**Output Example:**

```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
VERSION_ID="24.04"
PRETTY_NAME="Ubuntu 24.04 LTS"
```

**Explanation:**

- `NAME`: Distribution name.
- `VERSION`: Human-readable version.
- `ID`: Distribution identifier.
- `VERSION_ID`: Version number.
- `PRETTY_NAME`: Complete display name.

**Company Use Case:** Jab production server par koi package install karna ho, toh pehle OS identify karna important hai. Ubuntu mein APT use hota hai, jabki RHEL-based systems mein DNF use hota hai.

## 3. Linux Architecture

Linux architecture ke important components:

### A. Hardware

Physical ya virtual resources:

- CPU
- RAM
- Disk
- Network Interface

### B. Kernel

**Definition:** Kernel is the core component of the operating system that manages hardware and system resources.

Simple meaning: Kernel hardware aur applications ke beech communication manage karta hai.

Examples of kernel responsibilities:

- Process management
- Memory management
- Device management
- Filesystem management
- Network management

### C. Shell

**Definition:** Shell is a command interpreter that accepts user commands and executes programs.

Simple meaning: Hum terminal mein commands type karte hain. Shell un commands ko interpret karke execute karta hai.

Examples:

- Bash
- Zsh
- Fish
- Dash

### D. System Utilities

Linux ke saath available tools and commands.

Examples:

```bash
ls
pwd
cp
mv
grep
chmod
```

### E. Applications

Applications Linux ke upar run hoti hain.

Examples:

- Nginx
- Jenkins
- Docker
- MySQL
- Python applications

## 4. Linux Basic Commands

### Command 1: `whoami`

**Technical Definition:** Displays the effective username of the current user.

**Simple Explanation:** Abhi tum Linux mein kis user account se logged in ho, ye batata hai.

**Syntax:**

```bash
whoami
```

**Example:**

```bash
whoami
```

Output:

```text
ubuntu
```

Explanation: Tum `ubuntu` user ke account se commands execute kar rahe ho.

**Why do we use it?**

- Current user identify karne ke liye.
- Permissions troubleshoot karne ke liye.
- Root access verify karne ke liye.

**Real-World Scenario:**

Suppose tum EC2 instance par SSH se connect hue ho. Tumhe check karna hai ki tum ubuntu user ho ya root user.

```bash
whoami
```

Root user ka output:

```text
root
```

### Command 2: `pwd`

**Technical Definition:** `pwd` stands for Print Working Directory. It displays the absolute path of the current working directory.

**Simple Explanation:** Tum terminal mein abhi kis folder ke andar ho, uska complete address batata hai.

**Syntax:**

```bash
pwd
```

Output:

```text
/home/ubuntu
```

Meaning:

- `/` – Root directory.
- `home` – Home directory location.
- `ubuntu` – User's home directory.

**Why do we use it?**

Kabhi-kabhi hum multiple directories mein navigate karte hain aur bhool jaate hain ki abhi kis location par hain.

Us situation mein:

```bash
pwd
```

**Real-World Scenario:** Production server par file delete karne se pehle `pwd` check karna important hai, taaki wrong directory mein operation execute na ho.

### Command 3: `hostname`

**Technical Definition:** Displays or sets the system's hostname.

**Simple Explanation:** Linux server ka naam batata hai.

**Syntax:**

```bash
hostname
```

Example output:

```text
ip-172-31-10-25
```

AWS EC2 instances mein hostname automatically generated ho sakta hai.

**Why do we use it?**

Jab company mein multiple servers hote hain, tab unki identity samajhne ke liye.

Example:

```text
jenkins-server
monitoring-server
web-server
database-server
```

### Command 4: `uname`

**Technical Definition:** Displays information about the system kernel.

**Simple Explanation:** Linux kernel ke baare mein information deta hai.

Basic:

```bash
uname
```

Output:

```text
Linux
```

Complete information:

```bash
uname -a
```

Important options:

| Option | Meaning |
|---|---|
| `-a` | All available system information |
| `-r` | Kernel release |
| `-m` | Machine architecture |
| `-n` | Network hostname |
| `-s` | Kernel name |

Examples:

```bash
uname -r
uname -m
uname -n
uname -s
```

**Output Explanation:**

```text
6.8.0-xx-generic
```

Ye kernel version ka example hai. Exact version tumhare installed Ubuntu version aur updates par depend karega.

**Company Use Case:** Kernel version check karne ke liye, especially jab kisi kernel-related compatibility issue ko troubleshoot karna ho.

### Command 5: `date`

**Technical Definition:** Displays or sets system date and time.

**Simple Explanation:** Server ki current date aur time batata hai.

```bash
date
```

Custom format:

```bash
date +"%Y-%m-%d"
```

Example:

```text
2026-12-23
```

Other format:

```bash
date +"%H:%M:%S"
```

Example:

```text
14:30:45
```

**Why useful?**

- Logs ka timestamp understand karne ke liye.
- Backup filenames create karne ke liye.
- Cron jobs schedule karne ke liye.
- Troubleshooting events correlate karne ke liye.

### Command 6: `history`

**Definition:** Displays previously executed commands from the shell history.

**Simple Explanation:** Terminal mein pehle kaun-kaun si commands execute ki thi, unki list show karta hai.

```bash
history
```

Last 10 commands:

```bash
history 10
```

Search command history:

```bash
history | grep apt
```

**Real-World Use Case:** Agar tumhe yaad nahi ki server par pehle kaunsa command execute kiya tha, history check kar sakte ho.

Note: Shell history complete audit log nahi hoti. Security investigations ke liye system audit logs bhi important hote hain.

### Command 7: `man`

**Definition:** Displays the manual page of a Linux command.

**Simple Explanation:** Kisi command ka official documentation terminal mein padhne ke liye.

Syntax:

```bash
man command_name
```

Example:

```bash
man ls
```

Useful keys:

| Key | Meaning |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `/word` | Search |
| `n` | Next search result |
| `q` | Exit |

**Why important?**

Senior Linux administrators har command ka option memorize nahi karte. Zaroorat ke according manual aur documentation read karte hain.

## 5. Linux Directory Structure

Linux mein ek hierarchical directory structure hota hai.

Sabse top-level directory:

```text
/
```

Isko root directory kehte hain.

### Important Directories

| Directory | Detailed Purpose |
|---|---|
| `/` | Complete filesystem hierarchy ka starting point |
| `/home` | Normal users ki personal directories |
| `/root` | Root user ki home directory |
| `/etc` | System and application configuration |
| `/var` | Variable data, logs, caches, spool data |
| `/tmp` | Temporary files |
| `/bin` | Essential user commands; modern systems mein `/usr/bin` ka symlink ho sakta hai |
| `/sbin` | System administration utilities; modern systems mein `/usr/sbin` se linked ho sakta hai |
| `/usr` | User applications, libraries and utilities |
| `/boot` | Kernel and bootloader files |
| `/dev` | Device interfaces |
| `/proc` | Kernel and process information virtual filesystem |
| `/opt` | Optional third-party applications |
| `/mnt` | Temporary/manual mount points |
| `/media` | Removable media mount locations |

### Practical

```bash
ls /
ls /home
ls /etc
ls /var
ls /tmp
ls /boot
ls /dev
ls /proc
```

**Company Use Case:**

- Application configuration: `/etc`
- Logs: `/var/log`
- Web files: `/var/www/html`
- Temporary data: `/tmp`
- Mounted storage: `/mnt` or `/data`

## 6. `ls` – List Directory Contents

**Technical Definition:** Lists files and directories.

**Simple Explanation:** Current folder ke andar kya-kya files aur folders hain, ye show karta hai.

Basic:

```bash
ls
```

Detailed:

```bash
ls -l
```

Hidden files:

```bash
ls -a
```

Human-readable file sizes:

```bash
ls -lh
```

Detailed listing including hidden files:

```bash
ls -la
```

Sort by modification time:

```bash
ls -lt
```

Recursive listing:

```bash
ls -R
```

### Understand `ls -l` Output

Example:

```text
-rw-r--r-- 1 ubuntu ubuntu 1024 Dec 23 notes.txt
```

| Field | Meaning |
|---|---|
| `-rw-r--r--` | File type and permissions |
| `1` | Hard link count |
| `ubuntu` | Owner |
| `ubuntu` | Group |
| `1024` | File size in bytes |
| `Dec 23` | Modification date |
| `notes.txt` | Filename |

### Day 1 Practical Lab

Execute each command:

```bash
whoami
pwd
hostname
uname -a
uname -r
uname -m
date
history
ls /
ls -la
cat /etc/os-release
```

### Day 1 Assignment

1. Check current username.
2. Check working directory.
3. Check hostname.
4. Check kernel version.
5. Identify Linux architecture.
6. Identify Ubuntu version.
7. Explore `/etc` and `/var`.
8. Execute `man ls`.
9. Explain Linux architecture.
10. Explain the purpose of `/home`, `/root`, `/etc` and `/var`.

### Day 1 Interview Questions

1. What is Linux?
2. What is a Linux distribution?
3. What is the Linux kernel?
4. What is a shell?
5. What is the difference between `/` and `/root`?
6. What is the purpose of `/etc`?
7. What is the purpose of `/var`?
8. What does `uname -r` display?
9. What does `pwd` do?
10. What is the difference between `ls` and `ls -la`?

---

# DAY 2 – FILE AND DIRECTORY MANAGEMENT

## 1. Understanding Files and Directories

### What is a File?

A file is a named object used to store information.

Examples:

```text
notes.txt
app.log
config.yaml
index.html
script.sh
```

### What is a Directory?

A directory is a filesystem object used to organize files and other directories.

Example:

```text
company/
├── aws/
├── devops/
├── linux/
└── scripts/
```

Linux administration mein files aur directories manage karna daily activity hai.

## 2. `cd` – Change Directory

### Technical Definition

Changes the current working directory of the shell.

### Simple Explanation

Ek folder se doosre folder mein jaana.

### Syntax

```bash
cd directory_path
```

Examples:

```bash
cd /home/ubuntu
cd /var/log
cd /etc
```

### Important Variations

```bash
cd /
```

Root directory mein jaata hai.

```bash
cd ..
```

Parent directory mein jaata hai.

```bash
cd ~
```

Current user's home directory mein jaata hai.

```bash
cd -
```

Previous working directory par return karta hai.

### Absolute vs Relative Path

**Absolute Path:** Root `/` se start hota hai.

```bash
cd /home/ubuntu/projects
```

**Relative Path:** Current directory ke reference se path diya jata hai.

```bash
cd projects
```

**Real-World Use Case:** Server par application logs `/var/log/myapp` mein hain. Administrator directly us location par navigate kar sakta hai.

## 3. `mkdir` – Make Directory

### Definition

Creates new directories.

### Simple Explanation

Naya folder create karne ke liye.

### Syntax

```bash
mkdir directory_name
```

Example:

```bash
mkdir project
```

Multiple directories:

```bash
mkdir aws devops linux
```

### Important Option: `-p`

Creates parent directories if they do not already exist.

```bash
mkdir -p company/project/backend
```

Agar `company` aur `project` exist nahi karte, toh command automatically unhe create karega.

### Practical Example

```bash
mkdir -p company_project/aws
mkdir -p company_project/devops
mkdir -p company_project/linux
```

Verify:

```bash
ls -R company_project
```

## 4. `touch` – Create Files

### Definition

Updates file access/modification timestamps and creates an empty file if it does not exist.

### Simple Explanation

Nayi empty file create karne ke liye use kar sakte hain.

Syntax:

```bash
touch filename
```

Example:

```bash
touch notes.txt
```

Multiple files:

```bash
touch file1.txt file2.txt file3.txt
```

**Real-World Use Case:** Configuration templates, empty log files aur script files create karne ke liye.

## 5. `cp` – Copy Files and Directories

### Definition

Copies files and directories from one location to another.

### Simple Explanation

Original file ko same rakhte hue uski duplicate copy create karna.

Syntax:

```bash
cp source destination
```

Example:

```bash
cp notes.txt backup.txt
```

Directory copy:

```bash
cp -r project project_backup
```

### Important Options

| Option | Meaning |
|---|---|
| `-r` | Copy directories recursively |
| `-i` | Ask before overwriting |
| `-v` | Show copied files |
| `-p` | Preserve file attributes where possible |
| `-a` | Archive mode; preserves more attributes and copies recursively |

Examples:

```bash
cp -i notes.txt backup.txt
cp -v notes.txt /tmp/
cp -a project project_backup
```

**Real-World Use Case:** Application configuration change karne se pehle backup copy create karna.

```bash
sudo cp -p /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup
```

## 6. `mv` – Move and Rename

### Definition

Moves files or directories between locations. It can also rename them.

### Simple Explanation

File ko ek location se doosri location par move karna ya uska naam change karna.

Move:

```bash
mv notes.txt /tmp/
```

Rename:

```bash
mv old.txt new.txt
```

Move directory:

```bash
mv project /home/ubuntu/
```

Useful options:

```bash
mv -i file.txt backup/
mv -v file.txt backup/
```

`-i` overwrite se pehle confirmation maangta hai.

## 7. `rm` – Remove Files

### Definition

Removes directory entries and files.

### Simple Explanation

Files delete karne ke liye.

Delete file:

```bash
rm notes.txt
```

Ask before deleting:

```bash
rm -i notes.txt
```

Verbose:

```bash
rm -v notes.txt
```

Remove directory and its contents:

```bash
rm -r project/
```

Force recursive removal:

```bash
rm -rf project/
```

### Important Safety

`rm -rf` dangerous ho sakta hai. Ye recursive aur forcefully delete karta hai.

Production server par use karne se pehle:

```bash
pwd
ls -la
```

Target path verify karo.

## 8. `rmdir`

### Definition

Removes empty directories.

```bash
rmdir empty_folder
```

Agar directory empty nahi hai toh command fail karega.

### Difference Between `rmdir` and `rm -r`

| `rmdir` | `rm -r` |
|---|---|
| Empty directory remove karta hai | Directory and contents remove karta hai |
| Files delete nahi karta | Files bhi delete karta hai |
| More restrictive | More powerful and risky |

## 9. Practical Lab – Company Project Structure

Create:

```bash
mkdir -p company_project/aws
mkdir -p company_project/devops
mkdir -p company_project/linux
```

Create files:

```bash
touch company_project/aws/ec2.txt
touch company_project/aws/s3.txt

touch company_project/devops/docker.txt
touch company_project/devops/jenkins.txt

touch company_project/linux/commands.txt
touch company_project/linux/permissions.txt
```

View:

```bash
ls -R company_project
```

Copy:

```bash
cp company_project/aws/ec2.txt ec2_backup.txt
```

Rename:

```bash
mv ec2_backup.txt ec2_notes.txt
```

Move:

```bash
mv ec2_notes.txt company_project/aws/
```

Verify:

```bash
ls -l company_project/aws/
```

### Day 2 Troubleshooting

**Problem:** `Permission denied`

Possible reason:
- Current user does not have write permission.
- Directory belongs to another user.
- Parent directory permissions prevent modification.

Check:

```bash
ls -ld directory_name
whoami
id
```

**Problem:** `No such file or directory`

Possible reason:
- Wrong path.
- Typing mistake.
- Parent directory does not exist.

Check:

```bash
pwd
ls -la
```

### Day 2 Assignment

1. Create `practice` directory.
2. Create three subdirectories.
3. Create five files.
4. Copy a file.
5. Move a file.
6. Rename a file.
7. Delete a practice file.
8. Remove an empty directory.
9. Explain absolute and relative paths.
10. Explain `cp -r` and `rm -r`.

### Day 2 Interview Questions

1. What is a directory?
2. What is the difference between absolute and relative paths?
3. What does `mkdir -p` do?
4. What does `touch` do?
5. Difference between `cp` and `mv`?
6. Difference between `rm` and `rmdir`?
7. What is recursive copying?
8. Why is `rm -rf` dangerous?

---

# DAY 3 – FILE CONTENT MANAGEMENT

## 1. Why Do We Need File Content Management?

Linux servers mein important information files mein store hoti hai.

Examples:

- Application logs
- Configuration files
- Shell scripts
- Database configuration
- Web server configuration

Administrator ko files read, create, modify aur search karni aani chahiye.

## 2. `cat` – Concatenate and Display Files

### Technical Definition

Reads files and writes their contents to standard output. It can also concatenate multiple files.

### Simple Explanation

File ke andar ka content terminal par display karne ke liye.

Syntax:

```bash
cat filename
```

Example:

```bash
cat notes.txt
```

Create a file using redirection:

```bash
cat > notes.txt
```

Text type karo aur save karne ke liye `Ctrl + D` press karo.

Append content:

```bash
cat >> notes.txt
```

Multiple files:

```bash
cat file1.txt file2.txt
```

Number non-empty lines:

```bash
cat -b notes.txt
```

**Important:** `cat > filename` existing file ka content overwrite kar sakta hai.

## 3. `echo` – Display or Write Text

### Definition

Writes text or variable values to standard output.

### Simple Explanation

Terminal par message display karne ya redirection ke through file mein text write karne ke liye.

```bash
echo "Hello Linux"
```

Write into a file:

```bash
echo "Learning Linux" > notes.txt
```

Append:

```bash
echo "Learning DevOps" >> notes.txt
```

Display variable:

```bash
name="Sam"
echo "$name"
```

## 4. Output Redirection

Linux commands normally output standard streams:

| Stream | Number | Purpose |
|---|---:|---|
| STDIN | 0 | Input |
| STDOUT | 1 | Normal output |
| STDERR | 2 | Error output |

### `>` – Overwrite

```bash
echo "First line" > file.txt
```

Existing content replace ho jayega.

### `>>` – Append

```bash
echo "Second line" >> file.txt
```

Existing content preserve hoga aur new line append hogi.

### `2>` – Redirect Errors

```bash
ls /wrong/path 2> error.txt
```

Error message file mein save hoga.

### `2>&1` – Redirect Errors to Same Destination as Output

```bash
command > output.txt 2>&1
```

Normal output aur errors dono output file mein redirect honge.

## 5. `less` – Read Large Files

### Definition

A terminal pager that lets you view file content one screen at a time.

### Simple Explanation

Badi file ko poora terminal par print karne ke bajaye page by page read karna.

```bash
less /var/log/syslog
```

Useful keys:

| Key | Meaning |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `g` | Beginning |
| `G` | End |
| `/error` | Search |
| `n` | Next match |
| `q` | Exit |

**Company Use Case:** Production server ke large log files inspect karne ke liye.

## 6. `more`

Displays file content page by page.

```bash
more notes.txt
```

`less` generally more flexible hota hai because it allows forward and backward navigation.

## 7. `head`

### Definition

Displays the first lines of a file.

```bash
head notes.txt
```

Default generally first 10 lines show karta hai.

First 5 lines:

```bash
head -n 5 notes.txt
```

**Use Case:** Configuration file ki starting information check karna.

## 8. `tail`

### Definition

Displays the last part of a file.

```bash
tail notes.txt
```

Last 20 lines:

```bash
tail -n 20 notes.txt
```

### `tail -f`

Follows a file as new data is appended.

```bash
tail -f /var/log/syslog
```

**Simple Explanation:** Application continuously log generate kar rahi hai. `tail -f` se new entries live dekh sakte ho.

Exit:

```text
Ctrl + C
```

## 9. `nano` – Text Editor

### Definition

Nano is a terminal-based text editor used to create and edit files.

Open:

```bash
nano notes.txt
```

Useful shortcuts:

| Shortcut | Purpose |
|---|---|
| `Ctrl + O` | Write/save |
| `Enter` | Confirm filename |
| `Ctrl + X` | Exit |
| `Ctrl + K` | Cut current line |
| `Ctrl + U` | Paste |
| `Ctrl + W` | Search |
| `Ctrl + G` | Help |

**Use Case:** Configuration file edit karna, script create karna aur quick changes.

## 10. `vim` – Text Editor

Vim is a modal text editor.

Open:

```bash
vim notes.txt
```

Important modes:

- Normal Mode: Navigation and editing commands.
- Insert Mode: Text insert karna.
- Command-line Mode: Save, quit, search etc.

Important keys:

| Key | Meaning |
|---|---|
| `i` | Insert mode |
| `Esc` | Normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `/word` | Search |

## 11. `grep` – Search Inside Files

### Technical Definition

Searches input text for lines matching a specified pattern.

### Simple Explanation

File ke andar kisi specific word, phrase ya pattern ko find karna.

Syntax:

```bash
grep "pattern" filename
```

Example:

```bash
grep "error" application.log
```

### Important Options

| Option | Meaning |
|---|---|
| `-i` | Case-insensitive search |
| `-n` | Show line numbers |
| `-c` | Count matching lines |
| `-v` | Show non-matching lines |
| `-r` | Recursive search |
| `-w` | Match whole words |
| `-E` | Extended regular expressions |

Examples:

```bash
grep -i "error" application.log
grep -n "error" application.log
grep -c "error" application.log
grep -v "error" application.log
grep -w "failed" application.log
```

Search in directories:

```bash
grep -r "database" ~/myapp/
```

### Real Company Scenario

Application users ko errors mil rahe hain. Tumhe logs mein database failures identify karne hain.

```bash
grep -in "database" /var/log/myapp/application.log
```

## 12. Day 3 Practical Lab – Application Log Analysis

Create directory:

```bash
mkdir -p ~/myapp/logs
```

Create log:

```bash
cat > ~/myapp/logs/application.log <<'EOF'
INFO Application started
INFO Database connected
WARNING High memory usage
ERROR Database connection failed
INFO Application restarted
ERROR API request failed
EOF
```

Read:

```bash
cat ~/myapp/logs/application.log
```

Find errors:

```bash
grep -i "error" ~/myapp/logs/application.log
```

Count errors:

```bash
grep -ic "error" ~/myapp/logs/application.log
```

Find line numbers:

```bash
grep -in "error" ~/myapp/logs/application.log
```

Show last 3 lines:

```bash
tail -n 3 ~/myapp/logs/application.log
```

Live monitoring:

```bash
tail -f ~/myapp/logs/application.log
```

Open another terminal and append:

```bash
echo "ERROR Payment service failed" >> ~/myapp/logs/application.log
```

First terminal mein new entry appear hogi.

### Day 3 Troubleshooting

**Problem:** `Permission denied`

Check:

```bash
ls -l filename
```

**Problem:** File not found

Check:

```bash
pwd
ls -la
```

**Problem:** `>` se content delete ho gaya.

Explanation: `>` overwrite karta hai. Existing content preserve karna ho toh `>>` use karo.

### Day 3 Assignment

1. Create a file using `cat`.
2. Write text using `echo`.
3. Explain `>` and `>>`.
4. Display first 5 lines using `head`.
5. Display last 5 lines using `tail`.
6. Open file with `nano`.
7. Open file with `vim`.
8. Search ERROR using `grep`.
9. Count errors.
10. Monitor log updates using `tail -f`.

### Day 3 Interview Questions

1. What is the difference between `cat` and `less`?
2. Difference between `head` and `tail`?
3. What does `tail -f` do?
4. Difference between `>` and `>>`?
5. What is grep?
6. Difference between `grep -i` and `grep -v`?
7. What is standard output?
8. What is standard error?

---

# DAY 4 – LINUX FILE PERMISSIONS AND OWNERSHIP

## 1. What are Linux File Permissions?

### Technical Definition

Linux file permissions control which users can read, write or execute a file or access a directory.

### Simple Explanation

Linux mein har user ko har file access karne ki permission automatically nahi milti.

Example:

- Developer ko application code modify karne dena.
- Tester ko code read karne dena.
- Normal users ko sensitive configuration modify karne se rokna.

Permissions isi control ko manage karti hain.

## 2. Three Permission Types

| Permission | Symbol | Numeric Value | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents |
| Write | `w` | 2 | Modify file |
| Execute | `x` | 1 | Execute file |

### Read Permission

File:

```text
cat file.txt
```

Read permission ke bina normal user file content read nahi kar sakta.

### Write Permission

File modify karne ke liye write permission required hoti hai.

### Execute Permission

Script ya executable program run karne ke liye execute permission required hoti hai.

For directories, permissions ka meaning slightly different hai:

- `r`: Directory entries list karna.
- `w`: Entries create, delete ya rename karna, subject to other permission rules.
- `x`: Directory traverse/access karna.

## 3. Three User Categories

Linux permissions teen categories ke liye defined hoti hain:

| Category | Symbol | Meaning |
|---|---|---|
| User | `u` | File owner |
| Group | `g` | File's group |
| Others | `o` | Other users |

## 4. Understand `ls -l`

Command:

```bash
ls -l
```

Example:

```text
-rwxr-xr-- 1 ubuntu developers 1200 Dec 23 app.sh
```

Breakdown:

```text
- rwx r-x r--
  |   |   |
  u   g   o
```

- `-`: Regular file.
- `rwx`: Owner can read, write and execute.
- `r-x`: Group can read and execute.
- `r--`: Others can only read.

## 5. `chmod` – Change Permissions

### Technical Definition

`chmod` modifies the permission bits of files and directories.

### Simple Explanation

File ka access control change karna.

Syntax:

```bash
chmod permissions filename
```

### Numeric Method

Values:

```text
Read    = 4
Write   = 2
Execute = 1
```

Calculate:

```text
7 = 4 + 2 + 1 = rwx
6 = 4 + 2     = rw-
5 = 4 + 1     = r-x
4 = 4         = r--
```

Examples:

```bash
chmod 755 script.sh
chmod 644 notes.txt
chmod 700 private.sh
chmod 600 secret.txt
chmod 664 shared.txt
```

### Understand 755

```bash
chmod 755 script.sh
```

Breakdown:

```text
7 = Owner: rwx
5 = Group: r-x
5 = Others: r-x
```

### Understand 644

```bash
chmod 644 notes.txt
```

Breakdown:

```text
6 = Owner: rw-
4 = Group: r--
4 = Others: r--
```

### Symbolic Method

```bash
chmod u+x script.sh
```

Owner ko execute permission add karta hai.

```bash
chmod g-w file.txt
```

Group se write permission remove karta hai.

```bash
chmod a+r file.txt
```

All users ko read permission deta hai.

```bash
chmod o-x script.sh
```

Others se execute permission remove karta hai.

### Important Options

| Option | Meaning |
|---|---|
| `-R` | Apply recursively |
| `-v` | Display changes |
| `-c` | Report only changed files |

Example:

```bash
sudo chmod -R 755 /var/www/html/
```

Recursive permissions carefully use karo. Har file aur subdirectory ko same permissions dena hamesha correct nahi hota.

## 6. `chown` – Change Ownership

### Definition

Changes the owner and optionally the group of a file or directory.

### Simple Explanation

File ka owner change karna.

Syntax:

```bash
chown owner filename
```

Example:

```bash
sudo chown ubuntu file.txt
```

Change owner and group:

```bash
sudo chown ubuntu:developers file.txt
```

Recursive:

```bash
sudo chown -R ubuntu:developers project/
```

## 7. `chgrp` – Change Group

### Definition

Changes the group ownership of a file or directory.

### Simple Explanation

File ka group change karna, owner ko change kiye bina.

```bash
sudo chgrp developers file.txt
```

Recursive:

```bash
sudo chgrp -R developers project/
```

### Difference

| Command | What it changes |
|---|---|
| `chmod` | Permissions |
| `chown` | Owner and optionally group |
| `chgrp` | Group only |

## 8. Special Permissions

### SUID

Set User ID allows an executable to run with the file owner's effective user ID.

```bash
chmod u+s program
```

Common example:

```bash
ls -l /usr/bin/passwd
```

### SGID

For directories, SGID causes newly created files and subdirectories to inherit the directory's group.

```bash
chmod g+s shared_project/
```

### Sticky Bit

On shared directories, sticky bit restricts deletion or renaming of entries to the file owner, directory owner or privileged user.

```bash
chmod +t shared/
```

Check:

```bash
ls -ld /tmp
```

## 9. Practical Lab – Developer Team Permissions

Create group:

```bash
sudo groupadd developers
```

Create user:

```bash
sudo adduser developer1
```

Add user:

```bash
sudo usermod -aG developers developer1
```

Create shared directory:

```bash
sudo mkdir -p /var/www/html/project
```

Change group:

```bash
sudo chgrp -R developers /var/www/html/project
```

Set permissions:

```bash
sudo chmod -R 775 /var/www/html/project
```

Set SGID:

```bash
sudo chmod g+s /var/www/html/project
```

Verify:

```bash
ls -ld /var/www/html/project
```

### Troubleshooting

**Problem:** Permission denied.

Investigate:

```bash
whoami
id
ls -ld /path/to/directory
ls -l /path/to/file
```

Check whether:
- Current user is correct.
- User belongs to required group.
- Directory has required execute permission.
- File has required read/write permission.

**Important:** `sudo chmod 777` is not a proper universal fix for permission problems. Identify the correct owner, group and permission first.

### Day 4 Assignment

1. Create a file.
2. Set permission `644`.
3. Change permission to `755`.
4. Create a group.
5. Change group ownership.
6. Change file owner.
7. Create shared directory.
8. Set SGID.
9. Explain SUID, SGID and sticky bit.
10. Explain `chmod`, `chown` and `chgrp`.

### Day 4 Interview Questions

1. What are Linux permissions?
2. Explain `r`, `w`, `x`.
3. Explain `755`.
4. Explain `644`.
5. Difference between `chmod` and `chown`?
6. What is recursive permission change?
7. What is SUID?
8. What is SGID?
9. What is sticky bit?
10. Why should `777` generally be avoided?

---

# DAY 5 – LINUX USERS AND GROUP MANAGEMENT

## 1. What is a Linux User?

### Technical Definition

A Linux user is an account identity used by the operating system to authenticate and authorize access to resources.

### Simple Explanation

Linux server par different people aur applications ke liye separate user accounts hote hain.

Example:

```text
ubuntu
developer1
developer2
tester1
jenkins
www-data
root
```

Har user ka apna UID aur permissions hota hai.

## 2. Types of Users

### Root User

- Superuser account.
- Usually UID 0.
- Has extensive administrative privileges.

### Normal User

- Regular human login account.
- Limited permissions.
- Can be granted sudo access.

### System User

- Usually created for services or applications.
- Used to run services with restricted privileges.

Example: Nginx commonly uses `www-data` on Ubuntu.

## 3. `whoami`

Displays the current effective username.

```bash
whoami
```

Example:

```text
ubuntu
```

## 4. `id`

Displays UID, primary GID and supplementary groups.

```bash
id
```

Example:

```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

Meaning:

- `uid`: User ID.
- `gid`: Primary group ID.
- `groups`: Group memberships.

Check another user:

```bash
id developer1
```

## 5. `useradd`

### Definition

Creates a new user account.

### Simple Explanation

Linux server par new user create karna.

Basic:

```bash
sudo useradd developer1
```

Create with home directory:

```bash
sudo useradd -m developer1
```

Specify shell:

```bash
sudo useradd -m -s /bin/bash developer1
```

Set password:

```bash
sudo passwd developer1
```

### Important Options

| Option | Meaning |
|---|---|
| `-m` | Create home directory |
| `-s` | Set login shell |
| `-u` | Specify UID |
| `-g` | Specify primary group |
| `-G` | Specify supplementary groups |
| `-d` | Specify home directory |

Ubuntu also provides:

```bash
sudo adduser developer1
```

`adduser` is an interactive helper on Ubuntu, whereas `useradd` is the lower-level account creation utility.

## 6. `usermod`

### Definition

Modifies an existing user account.

### Simple Explanation

Pehle se existing user ki settings change karna.

Add to group:

```bash
sudo usermod -aG developers developer1
```

Change shell:

```bash
sudo usermod -s /bin/bash developer1
```

Change home directory:

```bash
sudo usermod -d /home/newhome -m developer1
```

### Important: `-aG`

`-a` means append.

`-G` means supplementary groups.

Correct:

```bash
sudo usermod -aG developers developer1
```

Without `-a`, existing supplementary group membership can be replaced.

## 7. `userdel`

Deletes a user account.

```bash
sudo userdel developer1
```

Delete user and home directory:

```bash
sudo userdel -r developer1
```

Before deleting a production user:
- Check ownership of files.
- Check running processes.
- Check scheduled tasks.
- Check whether account is still required.

## 8. Group Management

### What is a Group?

A group is a collection of user accounts that can share permissions.

Example:

```text
developers
testers
admins
```

### `groupadd`

Create group:

```bash
sudo groupadd developers
```

### `groups`

Show group memberships:

```bash
groups
groups developer1
```

### `getent group`

Show group database entry:

```bash
getent group developers
```

### `groupdel`

Delete a group:

```bash
sudo groupdel developers
```

### `gpasswd`

Add user:

```bash
sudo gpasswd -a developer1 developers
```

Remove user:

```bash
sudo gpasswd -d developer1 developers
```

## 9. Important Linux User Files

### `/etc/passwd`

Stores user account information.

```bash
cat /etc/passwd
```

Typical structure:

```text
username:x:UID:GID:comment:home_directory:shell
```

### `/etc/shadow`

Stores password hashes and password aging information.

Access is restricted.

```bash
sudo less /etc/shadow
```

Do not share its contents.

### `/etc/group`

Stores group information.

```bash
cat /etc/group
```

### `/etc/gshadow`

Stores secure group administration information.

## 10. `sudo`

### Definition

Allows an authorized user to execute a command with elevated privileges.

### Simple Explanation

Normal user ko administrative command execute karne ki permission dena.

Example:

```bash
sudo apt update
```

Check permissions:

```bash
sudo -l
```

Edit sudoers safely:

```bash
sudo visudo
```

Avoid editing `/etc/sudoers` directly with a normal text editor.

## 11. Practical Lab – Company User Management

Create groups:

```bash
sudo groupadd developers
sudo groupadd testers
sudo groupadd admins
```

Create users:

```bash
sudo adduser dev1
sudo adduser test1
sudo adduser admin1
```

Add groups:

```bash
sudo usermod -aG developers dev1
sudo usermod -aG testers test1
sudo usermod -aG admins admin1
```

Verify:

```bash
id dev1
id test1
id admin1
```

Check group:

```bash
getent group developers
```

### Troubleshooting

**Problem:** User already exists.

Check:

```bash
id username
getent passwd username
```

**Problem:** User is not in the expected group.

Check:

```bash
groups username
id username
```

**Problem:** New group membership not visible in an existing session.

The user may need to log out and log in again, or start a new session.

### Day 5 Assignment

1. Create three users.
2. Create two groups.
3. Add users to groups.
4. Check UID and GID.
5. Explore `/etc/passwd`.
6. Understand `/etc/shadow`.
7. Check sudo permissions.
8. Explain `useradd` and `usermod`.
9. Explain `-aG`.
10. Explain root and normal users.

### Day 5 Interview Questions

1. What is a Linux user?
2. What is UID?
3. What is GID?
4. What is the root user?
5. Difference between `useradd` and `adduser`?
6. What is `/etc/passwd`?
7. What is `/etc/shadow`?
8. What is sudo?
9. Why is `usermod -aG` important?
10. What is a system user?

---

# DAY 6 – LINUX PACKAGE MANAGEMENT

## 1. What is Package Management?

### Technical Definition

Package management is the process of installing, updating, configuring and removing software packages on an operating system.

### Simple Explanation

Linux mein software install karne, update karne aur uninstall karne ke liye package managers use hote hain.

Examples:

- Git
- Nginx
- Docker
- Java
- Python
- Vim

## 2. What is a Package?

A package is a software distribution unit containing application files, metadata and sometimes dependency information.

Example:

```text
nginx package
git package
vim package
```

Packages can have dependencies. Package managers help resolve these dependencies.

## 3. Popular Package Managers

| Distribution | Package Manager |
|---|---|
| Ubuntu | APT |
| Debian | APT |
| RHEL | DNF |
| Fedora | DNF |
| Amazon Linux 2023 | DNF |
| Amazon Linux 2 | YUM |

## 4. APT – Advanced Package Tool

APT is the package management interface used by Debian-based distributions.

### `apt update`

```bash
sudo apt update
```

**Definition:** Refreshes the local package index from configured repositories.

**Simple Explanation:** Available software versions ki latest information download karta hai.

Important: Ye normally installed packages ko upgrade nahi karta.

### `apt upgrade`

```bash
sudo apt upgrade
```

**Definition:** Installs available upgrades for installed packages.

**Simple Explanation:** Jo packages already installed hain unko newer available versions par update karta hai.

### Difference Between `apt update` and `apt upgrade`

| `apt update` | `apt upgrade` |
|---|---|
| Package index refresh karta hai | Installed packages upgrade karta hai |
| Software install/update itself nahi karta | Available package upgrades install karta hai |

### `apt install`

```bash
sudo apt install git
```

Install package.

Automatically confirm:

```bash
sudo apt install git -y
```

`-y` confirmation prompts ke liye yes answer karta hai.

### `apt remove`

```bash
sudo apt remove git
```

Package remove karta hai, generally configuration files retain karta hai.

### `apt purge`

```bash
sudo apt purge git
```

Package aur associated system configuration files remove karta hai.

### `apt search`

```bash
apt search nginx
```

Package repositories mein search karta hai.

### `apt show`

```bash
apt show nginx
```

Package information show karta hai.

### `apt list --installed`

```bash
apt list --installed
```

Installed packages list karta hai.

### `apt autoremove`

```bash
sudo apt autoremove
```

Unused dependencies remove karta hai.

Production mein removal list review karne ke baad hi proceed karo.

## 5. DPKG

### Definition

DPKG is the low-level package management tool for Debian-based systems.

### Simple Explanation

APT high-level package manager hai, jabki DPKG individual `.deb` package files manage karta hai.

Check installed packages:

```bash
dpkg -l
```

Check specific package:

```bash
dpkg -s nginx
```

List installed package files:

```bash
dpkg -L nginx
```

Install local package:

```bash
sudo dpkg -i package.deb
```

Fix dependencies:

```bash
sudo apt --fix-broken install
```

## 6. DNF and YUM

RHEL-based distributions mein:

Install:

```bash
sudo dnf install nginx
```

Remove:

```bash
sudo dnf remove nginx
```

Update:

```bash
sudo dnf upgrade
```

Older YUM systems:

```bash
sudo yum install nginx
sudo yum remove nginx
sudo yum update
```

## 7. Practical Lab – Install Nginx on Ubuntu

### Step 1: Refresh package index

```bash
sudo apt update
```

### Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

### Step 3: Check version

```bash
nginx -v
```

### Step 4: Check service

```bash
sudo systemctl status nginx
```

### Step 5: Start service

```bash
sudo systemctl start nginx
```

### Step 6: Enable service at boot

```bash
sudo systemctl enable nginx
```

### Step 7: Test locally

```bash
curl http://localhost
```

### Step 8: Check listening port

```bash
sudo ss -tulnp | grep ':80'
```

### Step 9: Test in browser

If this is an EC2 instance:
- Allow inbound TCP port 80 in the Security Group.
- Confirm Nginx is running.
- Use the instance's public IP.

## 8. Troubleshooting

**Problem:** `Unable to locate package`

Possible reasons:
- Package index not refreshed.
- Incorrect package name.
- Repository configuration issue.

Try:

```bash
sudo apt update
apt search package_name
```

**Problem:** Nginx not starting.

Investigate:

```bash
sudo systemctl status nginx
sudo nginx -t
sudo journalctl -u nginx -n 50
```

### Day 6 Assignment

1. Run `apt update`.
2. Install Git.
3. Install Nginx.
4. Check versions.
5. Inspect a package using `apt show`.
6. Check installed packages.
7. Explain APT and DPKG.
8. Explain `remove` vs `purge`.
9. Test Nginx locally.
10. Explain APT vs DNF.

### Day 6 Interview Questions

1. What is package management?
2. What is APT?
3. What is DPKG?
4. Difference between `apt update` and `apt upgrade`?
5. Difference between `apt remove` and `apt purge`?
6. What is DNF?
7. How do you install Nginx?
8. How do you check installed packages?
9. What is a package dependency?

---

# DAY 7 – LINUX PROCESS MANAGEMENT

## 1. What is a Process?

### Technical Definition

A process is an instance of a running program with its own execution context and process identifier.

### Simple Explanation

Jab hum koi program run karte hain, toh operating system uski running instance create karta hai. Use process kehte hain.

Examples:

- Nginx
- Jenkins
- Java
- Python
- Docker daemon

## 2. PID and PPID

### PID

Process ID. Har process ka unique identifier hota hai.

### PPID

Parent Process ID. Ye batata hai ki process kis parent process se start hua.

## 3. `ps` – Process Status

**Definition:** Displays information about currently running processes.

Basic:

```bash
ps
```

All processes:

```bash
ps aux
```

Find Nginx:

```bash
ps aux | grep nginx
```

Top CPU processes:

```bash
ps aux --sort=-%cpu | head -10
```

Top memory processes:

```bash
ps aux --sort=-%mem | head -10
```

### Understand `ps aux`

| Column | Meaning |
|---|---|
| USER | Process owner |
| PID | Process ID |
| %CPU | CPU utilization |
| %MEM | Memory utilization |
| VSZ | Virtual memory size |
| RSS | Resident physical memory |
| TTY | Terminal |
| STAT | Process state |
| START | Start time |
| TIME | CPU time |
| COMMAND | Executed command |

## 4. `pstree`

Displays processes in a tree structure.

```bash
pstree
```

Show PIDs:

```bash
pstree -p
```

Useful for understanding parent-child process relationships.

## 5. `top`

### Definition

Displays a real-time view of system resource usage and running processes.

```bash
top
```

Important information:

- Load average
- CPU usage
- Memory usage
- Swap usage
- Running tasks
- Process list

Useful keys:

| Key | Purpose |
|---|---|
| `P` | Sort by CPU |
| `M` | Sort by memory |
| `1` | Individual CPU cores |
| `k` | Send signal to process |
| `q` | Exit |

## 6. `htop`

Interactive process viewer.

Install:

```bash
sudo apt install htop -y
```

Run:

```bash
htop
```

Advantages:

- Interactive process management.
- CPU and memory visualization.
- Easy process sorting.
- Process tree view.

## 7. `kill`

### Definition

Sends a signal to a process.

### Simple Explanation

Running process ko stop karne ya signal bhejne ke liye.

Syntax:

```bash
kill PID
```

Default signal is SIGTERM.

### Important Signals

| Signal | Number | Meaning |
|---|---:|---|
| SIGHUP | 1 | Hangup |
| SIGINT | 2 | Interrupt |
| SIGKILL | 9 | Force termination |
| SIGTERM | 15 | Request graceful termination |

Graceful termination:

```bash
kill -15 PID
```

Force termination:

```bash
kill -9 PID
```

**Important:** SIGKILL process ko cleanup karne ka chance nahi deta. Pehle graceful termination try karo.

## 8. `pkill`

Sends signals to processes based on their name or pattern.

```bash
pkill nginx
```

Caution: Multiple matching processes affect ho sakte hain. Pehle identify karo:

```bash
pgrep -a nginx
```

## 9. Background and Foreground Processes

Run in background:

```bash
sleep 300 &
```

Show jobs:

```bash
jobs
```

Suspend:

```text
Ctrl + Z
```

Resume in background:

```bash
bg
```

Bring foreground:

```bash
fg
```

## 10. What is a Linux Service?

A service is a background system component or application that is commonly managed by a service manager.

Examples:

- Nginx
- SSH
- Docker
- Jenkins

Ubuntu commonly uses systemd to manage services.

## 11. `systemctl`

### Definition

`systemctl` is the command-line interface used to control and inspect systemd units.

### Check Status

```bash
sudo systemctl status nginx
```

### Start

```bash
sudo systemctl start nginx
```

### Stop

```bash
sudo systemctl stop nginx
```

### Restart

```bash
sudo systemctl restart nginx
```

### Reload

```bash
sudo systemctl reload nginx
```

### Enable at Boot

```bash
sudo systemctl enable nginx
```

### Disable at Boot

```bash
sudo systemctl disable nginx
```

### Check Failed Services

```bash
systemctl --failed
```

### Difference Between Restart and Reload

| Restart | Reload |
|---|---|
| Stops and starts service | Requests configuration reload |
| May interrupt connections | Often avoids full restart |
| Used when reload is unsupported or full restart required | Used when service supports configuration reload |

## 12. Practical Lab – Process Management

Start test process:

```bash
sleep 500 &
```

Find PID:

```bash
ps aux | grep sleep
```

Inspect:

```bash
ps -p PID -f
```

Replace `PID` with actual number.

Terminate:

```bash
kill PID
```

Verify:

```bash
ps -p PID
```

Check Nginx:

```bash
sudo systemctl status nginx
```

### Troubleshooting

If service fails:

```bash
sudo systemctl status nginx
sudo journalctl -u nginx -n 50
sudo nginx -t
```

Check process:

```bash
pgrep -a nginx
```

### Day 7 Assignment

1. Start a background process.
2. Find PID.
3. View all processes.
4. Sort CPU-consuming processes.
5. Sort memory-consuming processes.
6. Install htop.
7. Start and stop Nginx.
8. Check failed services.
9. Explain PID and PPID.
10. Explain SIGTERM and SIGKILL.

### Day 7 Interview Questions

1. What is a process?
2. What is PID?
3. What is PPID?
4. What is a daemon?
5. Difference between `ps` and `top`?
6. Difference between SIGTERM and SIGKILL?
7. Difference between process and service?
8. Difference between restart and reload?
9. What is systemd?

---

# DAY 8 – LINUX NETWORKING

## 1. What is Networking?

### Technical Definition

Networking is the communication between two or more computing devices to exchange data and share resources.

### Simple Explanation

Jab tumhara laptop internet par kisi website se communicate karta hai, toh networking use hoti hai.

Cloud Engineer ke liye networking extremely important hai.

## 2. Important Networking Concepts

### IP Address

An IP address identifies a network interface within an IP network.

Example:

```text
192.168.1.10
```

### Public IP

An address used for communication over the public internet, subject to routing and security rules.

### Private IP

An address used inside private networks.

Examples:

```text
10.0.0.10
172.16.0.10
192.168.1.10
```

### DNS

Domain Name System translates domain names into IP addresses.

Example:

```text
google.com → IP address
```

### Port

A port identifies a network service or application endpoint on a host.

Common ports:

| Port | Service |
|---:|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 53 | DNS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 8080 | Common alternate web/application port |

### TCP and UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable ordered delivery | No built-in delivery guarantee |
| More protocol overhead | Lower overhead |
| Used by SSH and HTTP over TCP | Used by DNS in many cases and real-time traffic |

## 3. `ip addr`

Displays network interfaces and IP addresses.

```bash
ip addr
```

IPv4:

```bash
ip -4 addr
```

**Output explanation:**

- `lo`: Loopback interface.
- `eth0` or `ens...`: Network interface.
- `inet`: IPv4 address.
- `inet6`: IPv6 address.
- `UP`: Interface operational state.

## 4. `ip link`

Displays network interfaces and their link state.

```bash
ip link
```

Useful for checking whether network interfaces are up or down.

## 5. `ip route`

Displays routing table.

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev eth0
```

Meaning:

- `default`: Default route.
- `via`: Next-hop gateway.
- `dev`: Network interface.

## 6. `ping`

### Definition

Uses ICMP Echo Request and Echo Reply messages to test basic network reachability.

### Simple Explanation

Network par kisi destination tak basic connectivity check karna.

```bash
ping google.com
```

Send 4 packets:

```bash
ping -c 4 google.com
```

**Important:** ICMP blocked hone par ping fail ho sakta hai even if website's TCP port is reachable.

## 7. `ss`

### Definition

Displays socket statistics.

### Simple Explanation

Linux server par kaunse ports listen kar rahe hain, kaunse network connections active hain, ye check karne ke liye.

```bash
ss -tuln
```

Options:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric output |
| `-p` | Process information |

Show process information:

```bash
sudo ss -tulnp
```

Check port 80:

```bash
sudo ss -tulnp | grep ':80'
```

## 8. DNS Troubleshooting – `nslookup`

Install:

```bash
sudo apt install dnsutils -y
```

Command:

```bash
nslookup google.com
```

It displays DNS query results and the DNS server used.

## 9. `dig`

### Definition

A DNS lookup utility used to query DNS servers.

```bash
dig google.com
```

Only IP result:

```bash
dig +short google.com
```

MX record:

```bash
dig google.com MX
```

NS record:

```bash
dig google.com NS
```

A record:

```bash
dig google.com A
```

## 10. `curl`

### Definition

Transfers data using supported network protocols. Commonly used to test HTTP APIs and web endpoints.

```bash
curl https://example.com
```

Headers only:

```bash
curl -I https://example.com
```

Verbose:

```bash
curl -v https://example.com
```

### HTTP Status Codes

| Code | Meaning |
|---:|---|
| 200 | OK |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 500 | Internal server error |
| 502 | Bad gateway |
| 503 | Service unavailable |
| 504 | Gateway timeout |

## 11. `wget`

Downloads files from URLs.

```bash
wget https://example.com/file.zip
```

Specify output filename:

```bash
wget -O backup.zip https://example.com/file.zip
```

Resume:

```bash
wget -c https://example.com/file.zip
```

## 12. SSH

### Technical Definition

SSH is a cryptographic network protocol that provides secure remote login and command execution.

### Simple Explanation

Ek Linux server se doosre Linux server par remotely login karna.

Syntax:

```bash
ssh username@server_ip
```

AWS EC2:

```bash
chmod 400 my-key.pem

ssh -i my-key.pem ubuntu@PUBLIC_IP
```

Default port:

```text
22
```

### How SSH Authentication Works

Common methods:

- Password authentication.
- Public-key authentication.

Public-key authentication mein private key client ke paas hoti hai aur matching public key server par authorized keys mein configure hoti hai.

## 13. SCP

### Definition

Secure Copy uses SSH transport to transfer files between systems.

Local to remote:

```bash
scp -i my-key.pem file.txt ubuntu@PUBLIC_IP:/home/ubuntu/
```

Remote to local:

```bash
scp -i my-key.pem ubuntu@PUBLIC_IP:/home/ubuntu/file.txt .
```

Copy directory:

```bash
scp -r -i my-key.pem project/ ubuntu@PUBLIC_IP:/home/ubuntu/
```

## 14. UFW Firewall

### Definition

Uncomplicated Firewall is a frontend for managing host firewall rules on Ubuntu.

Check:

```bash
sudo ufw status
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Enable:

```bash
sudo ufw enable
```

Delete rule:

```bash
sudo ufw delete allow 80/tcp
```

**Important:** Remote server par firewall enable karne se pehle SSH access allow aur verify karo.

## 15. Important Networking Files

| File | Purpose |
|---|---|
| `/etc/hosts` | Local hostname mapping |
| `/etc/resolv.conf` | Resolver configuration |
| `/etc/hostname` | System hostname configuration |

Modern Ubuntu mein `systemd-resolved` DNS management handle kar sakta hai.

## 16. Practical Lab – Network Troubleshooting

Execute:

```bash
ip addr
ip link
ip route
ping -c 4 google.com
ss -tuln
nslookup google.com
dig +short google.com
curl -I https://google.com
```

### AWS EC2 Website Not Opening Scenario

Investigate in this order:

1. Is EC2 instance running?
2. Does it have a public IP or reachable route?
3. Is the Security Group allowing HTTP?
4. Is Nginx running?
5. Is port 80 listening?
6. Is UFW blocking traffic?
7. Is the subnet route table correct?
8. Is the Internet Gateway configured?
9. Are NACL rules allowing the required traffic?
10. Is DNS resolving correctly?

Useful commands:

```bash
sudo systemctl status nginx
sudo ss -tulnp
curl -I http://localhost
ip route
```

### Day 8 Assignment

1. Find server IP.
2. Find default gateway.
3. Ping a domain.
4. Check listening ports.
5. Resolve a domain using nslookup.
6. Use dig.
7. Test website with curl.
8. Connect using SSH.
9. Transfer file using SCP.
10. Explain UFW and Security Groups.

### Day 8 Interview Questions

1. What is an IP address?
2. Difference between public and private IP?
3. What is DNS?
4. What is a port?
5. Difference between TCP and UDP?
6. What is SSH?
7. What is SCP?
8. Difference between curl and wget?
9. What is a routing table?
10. What is UFW?

---

# DAY 9 – LINUX STORAGE AND DISK MANAGEMENT

## 1. What is Storage Management?

### Definition

Storage management involves identifying, partitioning, formatting, mounting and monitoring storage devices.

### Simple Explanation

Server mein storage manage karna, disk space check karna, new disk attach karna aur usko Linux mein accessible banana.

AWS Cloud Engineer ke liye ye important hai because EC2 instances use EBS volumes.

## 2. Important Storage Terms

### Disk

A physical or virtual storage device.

Example:

```text
/dev/sda
/dev/nvme1n1
```

### Partition

A logical division of a disk.

Example:

```text
/dev/sda1
/dev/sda2
```

### Filesystem

A filesystem defines how data is organized and stored.

Examples:

- ext4
- XFS
- Btrfs

### Mount

Mounting makes a filesystem accessible at a directory.

### Mount Point

The directory where the filesystem is attached.

Example:

```text
/data
```

### UUID

A filesystem's unique identifier.

## 3. `df`

### Definition

Reports filesystem disk space usage.

### Simple Explanation

Server ki disk mein kitni total, used aur available space hai, ye batata hai.

```bash
df
```

Human-readable:

```bash
df -h
```

Filesystem types:

```bash
df -Th
```

Inode usage:

```bash
df -i
```

Important columns:

| Column | Meaning |
|---|---|
| Filesystem | Device or filesystem |
| Size | Total size |
| Used | Used space |
| Avail | Available space |
| Use% | Percentage used |
| Mounted on | Mount point |

## 4. `du`

### Definition

Estimates the disk space used by files and directories.

### Simple Explanation

Kisi folder ya file ne kitni storage consume ki hai, ye check karna.

```bash
du -sh /var/log
```

Current directory:

```bash
du -sh .
```

Subdirectory sizes:

```bash
du -h --max-depth=1
```

Largest directories:

```bash
sudo du -xhd1 /var
```

### Difference Between `df` and `du`

| `df` | `du` |
|---|---|
| Filesystem-level usage | File and directory usage |
| Total/available disk space | Specific folder/file size |
| Useful for disk-full checks | Useful for finding large directories |

## 5. `lsblk`

Lists block devices.

```bash
lsblk
```

Show filesystem:

```bash
lsblk -f
```

Useful fields:

- NAME
- SIZE
- TYPE
- FSTYPE
- MOUNTPOINTS

## 6. `blkid`

Displays block device attributes including UUID and filesystem type.

```bash
sudo blkid
```

Example:

```text
/dev/sdb1: UUID="xxxx-xxxx" TYPE="ext4"
```

## 7. `fdisk`

Used to inspect and manage disk partition tables.

List disks:

```bash
sudo fdisk -l
```

Interactive:

```bash
sudo fdisk /dev/DEVICE
```

Useful options inside fdisk:

| Key | Purpose |
|---|---|
| `m` | Help |
| `p` | Print partition table |
| `n` | New partition |
| `d` | Delete partition |
| `w` | Write changes |
| `q` | Quit without saving |

**Critical:** Wrong disk select karne se data loss ho sakta hai.

## 8. `mkfs`

Creates a filesystem.

Example:

```bash
sudo mkfs.ext4 /dev/NEW_PARTITION
```

**Simple Explanation:** Partition ko ext4 filesystem format dena.

**Warning:** Formatting can destroy existing data. Only use on a confirmed empty practice disk or partition.

## 9. `mount`

Mounts a filesystem at a directory.

Create directory:

```bash
sudo mkdir -p /data
```

Mount:

```bash
sudo mount /dev/NEW_PARTITION /data
```

Verify:

```bash
df -h
findmnt /data
```

Unmount:

```bash
sudo umount /data
```

## 10. `/etc/fstab`

Stores filesystem mount configuration used during system startup.

### Why do we need it?

Normally manual mount reboot ke baad automatically restore nahi hota.

Permanent mounting ke liye `/etc/fstab` configure karte hain.

First find UUID:

```bash
sudo blkid
```

Backup file:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Example:

```text
UUID=YOUR-UUID /data ext4 defaults,nofail 0 2
```

Fields:

1. Filesystem identifier.
2. Mount point.
3. Filesystem type.
4. Mount options.
5. Dump setting.
6. Filesystem check order.

Validate:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /data
```

Incorrect fstab entries can affect boot. Backup and test before reboot.

## 11. `iostat`

Monitors CPU and disk I/O statistics.

Install:

```bash
sudo apt install sysstat -y
```

Run:

```bash
iostat
```

Extended:

```bash
iostat -xz 1 3
```

Important fields:

- `r/s`: Reads per second.
- `w/s`: Writes per second.
- `await`: Average I/O request time.
- `%util`: Device utilization indicator.

## 12. Practical Lab – AWS EBS Volume

### Scenario

You have an Ubuntu EC2 instance and need extra storage for application data.

Architecture:

```text
AWS EC2
   |
   +---- Root EBS Volume
   |
   +---- Additional EBS Volume
               |
               v
          Linux Device
               |
               v
            Partition
               |
               v
           ext4 Filesystem
               |
               v
             /data
```

### Steps

1. Create an EBS volume.
2. Select the same Availability Zone as EC2.
3. Attach it to EC2.
4. SSH into the instance.
5. Identify the new disk.

```bash
lsblk
```

6. Check existing filesystems.

```bash
lsblk -f
```

7. Confirm the correct empty practice disk.
8. Partition it if required using `fdisk`.
9. Format the new partition.

```bash
sudo mkfs.ext4 /dev/NEW_PARTITION
```

10. Create mount point.

```bash
sudo mkdir -p /data
```

11. Mount.

```bash
sudo mount /dev/NEW_PARTITION /data
```

12. Verify.

```bash
df -h
findmnt /data
```

13. Find UUID.

```bash
sudo blkid
```

14. Configure `/etc/fstab`.
15. Test.

```bash
sudo mount -a
```

**Never format or repartition your root device. Identify the actual device first. AWS device names may appear differently inside Linux, especially with NVMe-based instances.**

### Day 9 Assignment

1. Check disk usage.
2. Check inode usage.
3. Find large directories.
4. List block devices.
5. Find UUID.
6. Explain filesystem.
7. Explain mounting.
8. Explain `/etc/fstab`.
9. Explain EBS.
10. Explain `df` vs `du`.

### Day 9 Interview Questions

1. What is a disk?
2. What is a partition?
3. What is a filesystem?
4. What is mounting?
5. What is UUID?
6. Difference between `df` and `du`?
7. What is inode?
8. What is `/etc/fstab`?
9. What is EBS?
10. What happens if fstab is incorrectly configured?

---

# DAY 10 – SHELL SCRIPTING AND AUTOMATION

## 1. What is Shell Scripting?

### Technical Definition

Shell scripting is the process of writing a sequence of shell commands in a file so they can be executed together as an automated program.

### Simple Explanation

Jo commands hum manually terminal mein execute karte hain, unko ek file mein likhkar automatically execute kar sakte hain.

Example:

Instead of running:

```bash
date
hostname
free -h
df -h
uptime
```

One script can execute all of them.

### Why do we need scripting?

- Automate repetitive tasks.
- Create backups.
- Monitor server health.
- Automate deployments.
- Schedule maintenance.
- Reduce manual work.

## 2. What is Bash?

Bash means Bourne Again Shell.

It is a commonly used command interpreter and scripting language on Linux.

Check current shell:

```bash
echo $SHELL
```

Check Bash version:

```bash
bash --version
```

## 3. First Bash Script

Create:

```bash
nano first.sh
```

Write:

```bash
#!/bin/bash

echo "Hello Linux"
echo "Welcome to Shell Scripting"

date
whoami
hostname
pwd
```

### Understand the Script

`#!/bin/bash`

Shebang. Tells the system which interpreter should execute the script when launched directly.

`echo`

Displays text.

`date`

Displays date and time.

`whoami`

Displays current user.

`hostname`

Displays system hostname.

`pwd`

Displays current directory.

Save the file.

Add execute permission:

```bash
chmod +x first.sh
```

Execute:

```bash
./first.sh
```

Alternative:

```bash
bash first.sh
```

## 4. Variables

### Definition

A variable stores a value that can be reused in a script.

Example:

```bash
#!/bin/bash

name="Sam"
course="Linux"

echo "Name: $name"
echo "Course: $course"
```

Important: Bash variable assignment mein spaces nahi hote.

Correct:

```bash
name="Sam"
```

Incorrect:

```bash
name = "Sam"
```

## 5. User Input – `read`

Allows scripts to accept input from the user.

```bash
#!/bin/bash

read -p "Enter your name: " name

echo "Welcome $name"
```

Hidden input:

```bash
read -sp "Enter password: " password
echo
```

## 6. Arithmetic

```bash
#!/bin/bash

a=10
b=20

sum=$((a+b))

echo "Sum: $sum"
```

Operators:

| Operator | Purpose |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |

## 7. Conditional Statements – if/else

### Definition

Conditional statements execute different commands depending on whether a condition is true or false.

Example:

```bash
#!/bin/bash

read -p "Enter age: " age

if [ "$age" -ge 18 ]; then
    echo "Eligible"
else
    echo "Not eligible"
fi
```

### Comparison Operators

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

String comparison:

```bash
if [ "$name" = "Sam" ]; then
    echo "Hello Sam"
fi
```

## 8. Disk Usage Alert Script

```bash
#!/bin/bash

usage=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

echo "Root disk usage: ${usage}%"

if [ "$usage" -ge 80 ]; then
    echo "WARNING: Disk usage is high"
else
    echo "Disk usage is normal"
fi
```

Explanation:

- `df -P /`: Root filesystem usage.
- `awk`: Selects the usage field.
- `gsub`: Removes `%`.
- `if`: Compares the usage threshold.

**Real Company Scenario:** A system administrator can use such a script to detect when disk usage crosses a defined threshold.

Production alerting should include monitoring, notification and error handling.

## 9. For Loop

### Definition

Executes a block of commands repeatedly for each item in a list.

```bash
#!/bin/bash

for i in 1 2 3 4 5
do
    echo "Number: $i"
done
```

Loop through files:

```bash
for file in *.txt
do
    echo "$file"
done
```

## 10. While Loop

Executes commands repeatedly while a condition remains true.

```bash
#!/bin/bash

count=1

while [ "$count" -le 5 ]
do
    echo "$count"
    count=$((count+1))
done
```

## 11. Functions

### Definition

A function is a reusable block of commands.

```bash
#!/bin/bash

greet() {
    echo "Welcome to Linux"
}

greet
```

Function with argument:

```bash
#!/bin/bash

greet() {
    echo "Hello $1"
}

greet "Sam"
```

## 12. Script Arguments

Arguments pass values to a script when it is executed.

Script:

```bash
#!/bin/bash

echo "Script Name: $0"
echo "First Argument: $1"
echo "Second Argument: $2"
echo "Total Arguments: $#"
echo "All Arguments: $@"
```

Execute:

```bash
bash script.sh AWS DevOps
```

Special variables:

| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Number of arguments |
| `$@` | All arguments |
| `$?` | Exit status of previous command |
| `$$` | Current shell process ID |

## 13. File Test Operators

```bash
if [ -f file.txt ]; then
    echo "Regular file exists"
fi
```

| Operator | Meaning |
|---|---|
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-e` | Path exists |
| `-r` | Readable |
| `-w` | Writable |
| `-x` | Executable |

## 14. Case Statement

Used to select one branch from multiple possible values.

```bash
#!/bin/bash

read -p "Enter option: " option

case "$option" in
    start)
        echo "Starting service"
        ;;
    stop)
        echo "Stopping service"
        ;;
    restart)
        echo "Restarting service"
        ;;
    *)
        echo "Invalid option"
        ;;
esac
```

## 15. Backup Script

```bash
#!/bin/bash

SOURCE="$HOME/app"
BACKUP_DIR="$HOME/backup"

mkdir -p "$BACKUP_DIR"

BACKUP_FILE="$BACKUP_DIR/app_$(date +%F_%H-%M-%S).tar.gz"

if tar -czf "$BACKUP_FILE" -C "$HOME" app; then
    echo "Backup successful: $BACKUP_FILE"
else
    echo "Backup failed"
    exit 1
fi
```

### Understand `tar`

- `-c`: Create archive.
- `-z`: Compress using gzip.
- `-f`: Specify archive filename.

Extract:

```bash
tar -xzf backup.tar.gz
```

List archive:

```bash
tar -tzf backup.tar.gz
```

**Production Advice:** Backup tabhi useful hai jab restoration successfully test kiya gaya ho. Separate storage, retention and access control bhi required hain.

## 16. Cron Jobs

### Definition

Cron is a time-based job scheduler used to execute commands automatically at specified intervals.

Open crontab:

```bash
crontab -e
```

List jobs:

```bash
crontab -l
```

Cron format:

```text
minute hour day month weekday command
```

Examples:

Every day at 8 AM:

```text
0 8 * * * /home/ubuntu/backup.sh
```

Every 5 minutes:

```text
*/5 * * * * /home/ubuntu/health.sh
```

Every Sunday at midnight:

```text
0 0 * * 0 /home/ubuntu/backup.sh
```

### Important Cron Tips

- Use absolute paths.
- Ensure script has correct permissions.
- Redirect output to a log file.
- Check cron service status.
- Test script manually before scheduling.

Example:

```text
*/5 * * * * /home/ubuntu/health.sh >> /home/ubuntu/health.log 2>&1
```

## 17. Debugging Scripts

Syntax check:

```bash
bash -n script.sh
```

Debug execution:

```bash
bash -x script.sh
```

Check exit status:

```bash
echo $?
```

Generally:
- `0` means success.
- Non-zero means an error or other failure status.

### Day 10 Practical Assignment

1. Create a basic Bash script.
2. Create variables.
3. Accept user input.
4. Build a calculator.
5. Write if/else.
6. Create a for loop.
7. Create a while loop.
8. Write a function.
9. Create disk usage script.
10. Create backup script.
11. Schedule a cron job.
12. Debug a script.

### Day 10 Interview Questions

1. What is shell scripting?
2. What is Bash?
3. What is a shebang?
4. What are variables?
5. What is an if statement?
6. Difference between for and while?
7. What is a function?
8. What is `$1`?
9. What is `$?`?
10. What is cron?

---

# DAY 11 – LINUX LOG MANAGEMENT

## 1. What are Logs?

### Technical Definition

Logs are timestamped records of events generated by the operating system, services, applications and security components.

### Simple Explanation

Linux server par kya events hue, kis time hue aur kya errors aaye, unka record logs mein hota hai.

Examples:

- User login.
- Failed SSH attempts.
- Nginx requests.
- Application errors.
- Service startup failures.
- Kernel errors.

### Why are logs important?

Suppose company ki website suddenly down ho gayi.

Administrator ko pata karna hai:

- Nginx service kab fail hui?
- Application mein kya error aaya?
- Database connection fail hua?
- Koi unauthorized login attempt hua?
- Server reboot hua?

Logs help identify the root cause.

## 2. `/var/log`

Most traditional Linux log files are stored under:

```bash
/var/log
```

Explore:

```bash
ls -lh /var/log
```

Common Ubuntu log files:

| File | Purpose |
|---|---|
| `/var/log/syslog` | General system events |
| `/var/log/auth.log` | Authentication events |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dpkg.log` | Package operations |
| `/var/log/boot.log` | Boot-related messages |
| `/var/log/nginx/access.log` | Web requests |
| `/var/log/nginx/error.log` | Nginx errors |

Exact log files depend on distribution and logging configuration.

## 3. Read Log Files

```bash
cat /var/log/syslog
```

Large file:

```bash
less /var/log/syslog
```

Last 20 lines:

```bash
tail -n 20 /var/log/syslog
```

Live monitoring:

```bash
sudo tail -f /var/log/syslog
```

## 4. `journalctl`

### Definition

`journalctl` queries and displays logs collected by systemd-journald.

### Simple Explanation

Systemd-managed services aur system events ke logs read karne ke liye.

All journal entries:

```bash
sudo journalctl
```

Last 50 entries:

```bash
sudo journalctl -n 50
```

Live logs:

```bash
sudo journalctl -f
```

Current boot:

```bash
sudo journalctl -b
```

Previous boot:

```bash
sudo journalctl -b -1
```

Specific service:

```bash
sudo journalctl -u nginx
```

Only error priority:

```bash
sudo journalctl -p err
```

Logs since one hour ago:

```bash
sudo journalctl --since "1 hour ago"
```

### Company Use Case

Nginx service start nahi ho rahi.

Instead of reading all logs:

```bash
sudo journalctl -u nginx -n 50
```

Specific service logs inspect kar sakte ho.

## 5. `dmesg`

### Definition

Displays kernel ring buffer messages.

### Simple Explanation

Kernel-level messages jaise device initialization, hardware issues aur driver-related information check karna.

```bash
dmesg
```

Human-readable timestamps:

```bash
dmesg -T
```

Search errors:

```bash
dmesg -T | grep -i error
```

## 6. `grep` for Log Analysis

Search ERROR:

```bash
grep -i "error" application.log
```

Search FAILED:

```bash
grep -i "failed" application.log
```

Show line numbers:

```bash
grep -in "error" application.log
```

Count:

```bash
grep -ic "error" application.log
```

Search 404 responses:

```bash
grep ' 404 ' /var/log/nginx/access.log
```

Search 500 responses:

```bash
grep ' 500 ' /var/log/nginx/access.log
```

Exact log format may vary.

## 7. Authentication Logs

Successful SSH login events:

```bash
sudo grep "Accepted" /var/log/auth.log
```

Failed SSH login events:

```bash
sudo grep "Failed" /var/log/auth.log
```

Login history:

```bash
last
```

Failed login history where configured:

```bash
sudo lastb
```

### Security Use Case

Repeated failed SSH logins can indicate:
- Incorrect credentials.
- Misconfigured automation.
- Unauthorized access attempts.

Investigate source addresses, account names, timestamps and firewall/security policies.

## 8. Nginx Logs

Access log:

```bash
sudo tail -f /var/log/nginx/access.log
```

Error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

### Difference

| Access Log | Error Log |
|---|---|
| Records HTTP requests | Records server errors and operational messages |
| Shows request paths and status codes | Helps investigate server-side problems |
| Useful for traffic analysis | Useful for troubleshooting |

## 9. Logrotate

### Definition

Logrotate is a utility that automates log rotation, compression and retention.

### Simple Explanation

Logs continuously grow karte rehte hain. Agar old logs manage nahi kiye toh storage fill ho sakti hai.

Logrotate:
- Old logs rotate karta hai.
- Files compress kar sakta hai.
- Purane logs retain ya delete kar sakta hai.
- New log files create kar sakta hai.

Install:

```bash
sudo apt install logrotate -y
```

Main configuration:

```bash
/etc/logrotate.conf
```

Application configurations:

```bash
/etc/logrotate.d/
```

Example:

```text
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 0640 root adm
}
```

Meaning:

| Option | Purpose |
|---|---|
| `daily` | Daily rotation |
| `rotate 7` | Keep 7 rotated files |
| `compress` | Compress old logs |
| `missingok` | Ignore missing files |
| `notifempty` | Skip empty logs |
| `create` | Create a new log file |

Test configuration:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Debug mode simulates operations without actually rotating logs.

### Day 11 Practical Lab

Create logs:

```bash
mkdir -p ~/myapp/logs
nano ~/myapp/logs/application.log
```

Add:

```text
INFO Application started
INFO Database connected
WARNING High memory usage
ERROR Database connection failed
INFO Application restarted
ERROR API request failed
```

Search:

```bash
grep -i error ~/myapp/logs/application.log
```

Count:

```bash
grep -ic error ~/myapp/logs/application.log
```

Live:

```bash
tail -f ~/myapp/logs/application.log
```

### Troubleshooting

**Problem:** Log file not found.

Check:

```bash
ls -lh /var/log/
```

**Problem:** Permission denied.

Use authorized access:

```bash
sudo less /var/log/auth.log
```

**Problem:** Service logs not appearing in expected file.

Check systemd journal:

```bash
sudo journalctl -u SERVICE_NAME
```

### Day 11 Assignment

1. Explore `/var/log`.
2. Read syslog.
3. Check authentication logs.
4. Use journalctl.
5. Check Nginx logs.
6. Search failed logins.
7. Search HTTP errors.
8. Understand logrotate.
9. Explain access and error logs.
10. Explain why logs are important.

### Day 11 Interview Questions

1. What are logs?
2. Where are Linux logs stored?
3. What is journalctl?
4. What is dmesg?
5. What is auth.log?
6. Difference between access and error logs?
7. What is logrotate?
8. How do you check failed SSH logins?
9. How do you troubleshoot a failed service?

---

# DAY 12 – LINUX SYSTEM ADMINISTRATION AND MONITORING

## 1. What is System Monitoring?

### Technical Definition

System monitoring is the process of collecting and analyzing information about system resources, performance, availability and operational health.

### Simple Explanation

Server properly work kar raha hai ya nahi, uske CPU, RAM, disk, network aur services check karna.

### Important Monitoring Areas

| Resource | What to monitor |
|---|---|
| CPU | Utilization and load |
| RAM | Used and available memory |
| Disk | Space and inode usage |
| Disk I/O | Read/write performance |
| Network | Interfaces and connections |
| Processes | Resource consumption |
| Services | Running/failed state |
| Logs | Errors and warnings |

## 2. `hostnamectl`

Displays hostname and system information.

```bash
hostnamectl
```

Change hostname:

```bash
sudo hostnamectl set-hostname cloud-server
```

Verify:

```bash
hostname
```

**Company Use Case:** Multiple servers ko identify karne ke liye meaningful hostnames.

## 3. `lscpu`

### Definition

Displays detailed information about CPU architecture.

### Simple Explanation

Server mein kitne logical CPUs hain, architecture kya hai aur processor-related details kya hain, ye batata hai.

```bash
lscpu
```

Logical CPU count:

```bash
nproc
```

Detailed information:

```bash
cat /proc/cpuinfo
```

Count logical CPU entries:

```bash
grep -c processor /proc/cpuinfo
```

### AWS Example

EC2 instance ke available vCPU resources ko inspect karne ke liye `lscpu` use kar sakte ho.

## 4. `free`

### Definition

Displays memory and swap usage information.

### Simple Explanation

Server mein kitni RAM hai, kitni use ho rahi hai aur kitni available hai, ye batata hai.

```bash
free
```

Human-readable:

```bash
free -h
```

Example:

```text
               total    used    free  available
Mem:            3.8Gi   1.2Gi   1.0Gi     2.3Gi
Swap:           2.0Gi      0B   2.0Gi
```

Explanation:

- `total`: Total memory.
- `used`: Memory in use.
- `free`: Completely unused memory.
- `available`: Estimated memory available to applications.
- `swap`: Swap usage.

### Important Concept

Linux unused RAM ko filesystem cache aur buffers ke liye use kar sakta hai.

Isliye sirf `free` column dekhkar server memory pressure conclude nahi karna chahiye. `available` aur swap activity bhi check karo.

Live monitoring:

```bash
watch -n 2 free -h
```

## 5. `uptime`

### Definition

Displays how long the system has been running, logged-in users and load averages.

```bash
uptime
```

Example:

```text
14:30:00 up 10 days, 3:20, 2 users, load average: 0.50, 0.40, 0.30
```

Explanation:

- `10 days`: Server running duration.
- `3:20`: Additional hours and minutes.
- `2 users`: Logged-in users.
- `0.50`: 1-minute load average.
- `0.40`: 5-minute load average.
- `0.30`: 15-minute load average.

## 6. What is Load Average?

Load average represents the average number of tasks that are runnable or waiting in uninterruptible sleep over a time interval.

Linux displays:
- 1-minute load average.
- 5-minute load average.
- 15-minute load average.

### Important Example

Suppose server has 2 logical CPUs.

Load average:

```text
2.00
```

This may indicate a load comparable to the number of available logical CPUs, but interpretation also depends on I/O waits and workload behaviour.

**Important:** Load average and CPU utilization are not the same.

High load may result from:
- CPU-heavy tasks.
- Tasks waiting for disk I/O.
- Other blocked tasks.

## 7. `vmstat`

### Definition

Reports information about processes, memory, paging, block I/O and CPU activity.

### Simple Explanation

System ke CPU, memory aur process behaviour ka combined overview.

Install if required:

```bash
sudo apt install procps -y
```

Run:

```bash
vmstat
```

Continuous:

```bash
vmstat 2
```

Every two seconds report show hogi.

### Important Columns

| Column | Meaning |
|---|---|
| `r` | Runnable processes |
| `b` | Blocked processes |
| `swpd` | Used virtual memory |
| `free` | Free memory |
| `si` | Swap in |
| `so` | Swap out |
| `us` | User CPU time |
| `sy` | System CPU time |
| `id` | Idle CPU time |
| `wa` | I/O wait |

### Why use vmstat?

Agar server slow hai toh:
- Runnable processes check karo.
- Swap activity check karo.
- CPU idle percentage dekho.
- I/O wait observe karo.

## 8. `iostat`

### Definition

Reports CPU statistics and input/output statistics for devices and partitions.

### Simple Explanation

Disk read/write performance monitor karne ke liye.

Install:

```bash
sudo apt install sysstat -y
```

Run:

```bash
iostat
```

Extended statistics:

```bash
iostat -xz 1 3
```

### Important Columns

| Column | Meaning |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rMB/s` | Read throughput |
| `wMB/s` | Write throughput |
| `await` | Average I/O request time |
| `%util` | Device utilization indicator |

**Important:** Modern SSD and cloud volumes ke liye `%util` alone bottleneck ka proof nahi hai. Latency, throughput, queue depth and cloud volume limits bhi investigate karo.

## 9. `top`

### Definition

Displays a dynamic real-time view of running processes and system resource usage.

```bash
top
```

Top section mein:
- Uptime.
- Load average.
- Task count.
- CPU usage.
- Memory usage.
- Swap usage.

Process list mein:
- PID.
- User.
- CPU%.
- Memory%.
- Command.

Useful keys:

| Key | Purpose |
|---|---|
| `P` | Sort by CPU |
| `M` | Sort by memory |
| `1` | Individual CPU core view |
| `k` | Send signal |
| `q` | Exit |

## 10. `htop`

Install:

```bash
sudo apt install htop -y
```

Run:

```bash
htop
```

Benefits:

- Interactive monitoring.
- CPU core visualization.
- Memory monitoring.
- Process tree.
- Process search and sorting.

## 11. `watch`

### Definition

Executes a command repeatedly at a specified interval and displays the output.

### Simple Explanation

Ek command ko baar-baar manually execute karne ke bajaye automatically repeat karna.

Syntax:

```bash
watch -n SECONDS command
```

Examples:

```bash
watch -n 2 free -h
watch -n 5 df -h
watch -n 2 'ps aux --sort=-%cpu | head'
```

Exit:

```text
Ctrl + C
```

## 12. `systemctl` – Service Monitoring

List running services:

```bash
systemctl list-units --type=service --state=running
```

Failed services:

```bash
systemctl --failed
```

Nginx status:

```bash
sudo systemctl status nginx
```

Service logs:

```bash
sudo journalctl -u nginx -n 50
```

## 13. Complete Production Server Health Check

Suppose your manager says:

"Production server slow chal raha hai. Please investigate."

Follow this checklist.

### Step 1 – Identify server

```bash
hostnamectl
```

### Step 2 – Check kernel

```bash
uname -r
```

### Step 3 – Check CPU

```bash
lscpu
```

### Step 4 – Check RAM

```bash
free -h
```

### Step 5 – Check disk space

```bash
df -h
```

### Step 6 – Check uptime and load

```bash
uptime
```

### Step 7 – Check CPU-heavy processes

```bash
ps aux --sort=-%cpu | head -10
```

### Step 8 – Check memory-heavy processes

```bash
ps aux --sort=-%mem | head -10
```

### Step 9 – Check disk I/O

```bash
iostat -xz 1 3
```

### Step 10 – Check failed services

```bash
systemctl --failed
```

### Step 11 – Check system errors

```bash
sudo journalctl -p err -n 30
```

### Step 12 – Check application service

```bash
sudo systemctl status nginx
```

## 14. Automated Server Health Report

Create:

```bash
nano server_health.sh
```

Script:

```bash
#!/bin/bash

REPORT="server_report_$(date +%F_%H-%M-%S).txt"

{
    echo "========== SERVER HEALTH REPORT =========="
    echo ""

    echo "HOSTNAME"
    hostname
    echo ""

    echo "DATE"
    date
    echo ""

    echo "UPTIME"
    uptime
    echo ""

    echo "CPU INFORMATION"
    lscpu | grep -E 'Model name|CPU\(s\)|Architecture'
    echo ""

    echo "MEMORY USAGE"
    free -h
    echo ""

    echo "DISK USAGE"
    df -h
    echo ""

    echo "TOP CPU PROCESSES"
    ps aux --sort=-%cpu | head -6
    echo ""

    echo "FAILED SERVICES"
    systemctl --failed
    echo ""

    echo "========== REPORT COMPLETED =========="

} 2>&1 | tee "$REPORT"

echo "Report saved to: $REPORT"
```

Make executable:

```bash
chmod +x server_health.sh
```

Run:

```bash
./server_health.sh
```

Check:

```bash
ls -lh server_report_*.txt
cat server_report_*.txt
```

## 15. Production Troubleshooting Scenarios

### Scenario A – High CPU Usage

Commands:

```bash
top
ps aux --sort=-%cpu | head -10
```

Investigate:
- Which process uses CPU?
- Is CPU usage continuously high?
- Is it expected workload?
- Are there application errors?
- Is the process stuck?

Do not kill a production process without identifying its role.

### Scenario B – High Memory Usage

```bash
free -h
ps aux --sort=-%mem | head -10
```

Investigate:
- Memory-consuming process.
- Swap activity.
- Available memory.
- Possible memory leak.
- Application logs.

### Scenario C – Disk Full

```bash
df -h
sudo du -xhd1 /var
df -i
```

Investigate:
- Large log files.
- Backup directories.
- Application data.
- Inode exhaustion.

Don't blindly delete files.

### Scenario D – Nginx Down

```bash
sudo systemctl status nginx
sudo nginx -t
sudo journalctl -u nginx -n 50
```

Investigate configuration errors and port conflicts.

### Scenario E – Server Slow

```bash
uptime
top
free -h
vmstat 2
iostat -xz 1 3
```

Correlate CPU, memory, blocked tasks, swap and I/O behaviour.

### Day 12 Assignment

1. Check hostname.
2. Check kernel.
3. Check CPU.
4. Check RAM.
5. Check disk.
6. Check uptime.
7. Understand load average.
8. Monitor vmstat.
9. Monitor iostat.
10. Check top processes.
11. Check failed services.
12. Generate health report.

### Day 12 Interview Questions

1. What is system monitoring?
2. What is load average?
3. Difference between CPU utilization and load average?
4. Difference between free and available memory?
5. What is swap?
6. What is vmstat?
7. What is iostat?
8. How do you troubleshoot high CPU?
9. How do you troubleshoot high RAM?
10. How do you troubleshoot disk-full issues?

---

# FINAL PROJECT – LINUX SERVER ADMINISTRATION

## Project Title

Production-Style Linux Web Server Administration and Monitoring

### Scenario

You have joined an IT company as a Junior Linux Administrator.

Your manager provides an Ubuntu server and asks you to:

1. Inspect the Linux operating system.
2. Create users and groups.
3. Configure directory permissions.
4. Install Nginx.
5. Deploy a test web page.
6. Verify network connectivity.
7. Monitor processes and services.
8. Analyze logs.
9. Create a backup script.
10. Generate a server health report.

## Step 1 – System Information

```bash
whoami
hostnamectl
uname -a
lscpu
free -h
df -h
uptime
```

## Step 2 – User and Group Management

```bash
sudo groupadd developers
sudo groupadd testers

sudo adduser dev1
sudo adduser test1

sudo usermod -aG developers dev1
sudo usermod -aG testers test1
```

Verify:

```bash
id dev1
id test1
```

## Step 3 – Create Project Directory

```bash
sudo mkdir -p /var/www/html/company_app
```

Set group:

```bash
sudo chgrp -R developers /var/www/html/company_app
```

Set permissions:

```bash
sudo chmod -R 775 /var/www/html/company_app
```

Set SGID:

```bash
sudo chmod g+s /var/www/html/company_app
```

## Step 4 – Install Nginx

```bash
sudo apt update
sudo apt install nginx -y
```

Enable and start:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Verify:

```bash
sudo systemctl status nginx
```

## Step 5 – Deploy Test Web Page

```bash
echo "<h1>Welcome to Linux Server</h1>" | sudo tee /var/www/html/index.html
```

Test:

```bash
curl http://localhost
```

## Step 6 – Networking

```bash
ip addr
ip route
ss -tulnp
```

## Step 7 – Process Monitoring

```bash
top
ps aux --sort=-%cpu | head
```

## Step 8 – Log Analysis

```bash
sudo journalctl -u nginx -n 50
sudo tail -n 20 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/error.log
```

## Step 9 – Backup

```bash
mkdir -p ~/backup

tar -czf ~/backup/web_backup.tar.gz \
-C /var/www/html company_app
```

## Step 10 – Health Report

```bash
./server_health.sh
```

## Project Completion Checklist

- [ ] Linux system inspected.
- [ ] Users created.
- [ ] Groups created.
- [ ] Permissions configured.
- [ ] Nginx installed.
- [ ] Nginx enabled and running.
- [ ] Test website deployed.
- [ ] Networking checked.
- [ ] Processes monitored.
- [ ] Logs analyzed.
- [ ] Backup created.
- [ ] Health report generated.

---

# MASTER LINUX COMMAND REFERENCE

| Category | Commands |
|---|---|
| System Information | `uname`, `hostname`, `hostnamectl`, `lscpu` |
| Navigation | `pwd`, `cd`, `ls` |
| File Management | `touch`, `mkdir`, `cp`, `mv`, `rm`, `rmdir` |
| File Content | `cat`, `less`, `more`, `head`, `tail`, `nano`, `vim` |
| Search | `grep`, `find` |
| Permissions | `chmod`, `chown`, `chgrp` |
| Users | `whoami`, `id`, `useradd`, `usermod`, `userdel` |
| Groups | `groupadd`, `groupdel`, `groups`, `getent` |
| Packages | `apt`, `dpkg`, `dnf`, `yum` |
| Processes | `ps`, `top`, `htop`, `kill`, `pkill`, `pstree` |
| Services | `systemctl`, `journalctl` |
| Networking | `ip`, `ping`, `ss`, `curl`, `wget`, `dig`, `nslookup` |
| Remote Access | `ssh`, `scp` |
| Firewall | `ufw` |
| Storage | `df`, `du`, `lsblk`, `blkid`, `fdisk`, `mount`, `umount` |
| Scripting | `bash`, `echo`, `read`, `if`, `for`, `while` |
| Scheduling | `crontab` |
| Logs | `tail`, `grep`, `journalctl`, `dmesg`, `logrotate` |
| Monitoring | `free`, `uptime`, `vmstat`, `iostat`, `watch` |

---

# FINAL LEARNING CHECKLIST

After completing Day 1 to Day 12, you should be able to:

- [ ] Explain Linux architecture.
- [ ] Navigate Linux directories.
- [ ] Create, copy, move and delete files.
- [ ] Read and edit configuration files.
- [ ] Search and analyze text using grep.
- [ ] Understand file permissions.
- [ ] Manage file ownership.
- [ ] Create and manage users.
- [ ] Create and manage groups.
- [ ] Install and remove software.
- [ ] Manage processes.
- [ ] Manage systemd services.
- [ ] Configure basic networking.
- [ ] Connect to remote Linux servers using SSH.
- [ ] Transfer files using SCP.
- [ ] Manage host firewall rules.
- [ ] Inspect disks and filesystems.
- [ ] Mount additional storage.
- [ ] Understand AWS EBS integration.
- [ ] Write Bash scripts.
- [ ] Schedule cron jobs.
- [ ] Analyze Linux logs.
- [ ] Monitor CPU, RAM and disk.
- [ ] Troubleshoot common server issues.
- [ ] Generate a server health report.

---

# HOW TO STUDY THIS README

For every command, follow this learning method:

1. Read its technical definition.
2. Understand the simple explanation.
3. Understand why the command is required.
4. Study its syntax.
5. Understand each option and flag.
6. Execute the examples on Ubuntu.
7. Observe and understand the output.
8. Complete the practical assignment.
9. Explain the command in your own words.
10. Solve the real-world troubleshooting scenario.

**Golden Rule:**

Don't memorize commands blindly. Understand what the Linux system is doing when you execute each command.

A good Linux administrator does not just know commands. A good Linux administrator can investigate a problem, identify its root cause and fix it safely.

---
