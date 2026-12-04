
# RHEL-10.3

# **RHCSA Practical Lab 1: Linux Filesystem, File Management, DNF Package Management and Manual Pages**

These six exercises are foundational RHCSA (Red Hat Certified System Administrator) practical skills. We will approach them as though you are administering a Linux server for a fictional company.

**Lab environment:** Red Hat Enterprise Linux (RHEL), Rocky Linux, or AlmaLinux.

**Recommended:** Use Rocky Linux 9/10 or AlmaLinux if you want a free RHEL-compatible environment. Most commands below also work on RHEL.

## **Lab objectives**

By the end of these exercises, you should be able to:

1. Create and organize a company's directory structure.
2. Create, edit, copy, move, and delete files.
3. Search Linux system logs using `grep`.
4. Install, update, and remove software using DNF.
5. Identify which installed package owns a file.
6. Navigate Linux manual pages to find command documentation.

# **Lab 1: Create a directory structure for a fictional company**

**Scenario:**

You have been employed as a Junior Linux System Administrator at a fictional company called `TechNova Solutions`.

The company wants you to organize its Linux server filesystem to support different departments.

### **Step 1: Create the company directory**

Open your terminal.

```
sudo mkdir -p /srv/technova
```

Explanation:

- `sudo`: Execute the command with administrative privileges.
- `mkdir`: Create a directory.
- `-p`: Create parent directories if they don't exist.
- `/srv/technova`: The directory location.

Why `/srv`?

Linux uses `/srv` to store data provided by services running on the system. It is a reasonable location for this company lab.

### **Step 2: Create department directories**

```
sudo mkdir -p /srv/technova/{HR,IT,Finance,Marketing,Operations}
```

This creates five department directories.

### **Step 3: Create subdirectories**

```
sudo mkdir -p /srv/technova/HR/{Employees,Recruitment,Reports}

sudo mkdir -p /srv/technova/IT/{Linux,Networking,Security,Backups}

sudo mkdir -p /srv/technova/Finance/{Payroll,Invoices,Budgets}

sudo mkdir -p /srv/technova/Marketing/{Campaigns,Designs,Reports}

sudo mkdir -p /srv/technova/Operations/{Projects,Documentation,Logs}
```

### **Step 4: View your directory structure**

```
tree /srv/technova
```

If `tree` is not installed:

```
sudo dnf install tree -y
```

Alternatively:

```
find /srv/technova -type d
```

Expected structure:

```
/srv/technova/
├── HR
│   ├── Employees
│   ├── Recruitment
│   └── Reports
├── IT
│   ├── Linux
│   ├── Networking
│   ├── Security
│   └── Backups
├── Finance
│   ├── Payroll
│   ├── Invoices
│   └── Budgets
├── Marketing
│   ├── Campaigns
│   ├── Designs
│   └── Reports
└── Operations
    ├── Projects
    ├── Documentation
    └── Logs
```

### **Step 5: Set ownership and permissions**

Assign ownership to root for now:

```
sudo chown -R root:root /srv/technova
```

Set directory permissions:

```
sudo chmod -R 755 /srv/technova
```

Understand the permissions:

| Permission | Meaning                |
| ---------- | ---------------------- |
| 7          | Read + Write + Execute |
| 5          | Read + Execute         |
| 4          | Read only              |
| 0          | No permission          |

**Important:** In a real company, you would normally create department-specific groups and assign access using group ownership and permissions rather than giving everyone access to every department.

### **Your challenge**

Create another department called `Engineering` with these subdirectories:

- Development
- Testing
- Production
- Documentation

# **Lab 2: Create files and manipulate them using the terminal**

**Scenario:**

The IT department needs you to create server documentation, configuration notes and operational reports.

### **Step 1: Navigate to the IT directory**

```
cd /srv/technova/IT
```

Check your current location:

```
pwd
```

`pwd` means Print Working Directory.

### **Step 2: Create files**

```
sudo touch server-inventory.txt
sudo touch network-report.txt
sudo touch security-policy.txt
```

`touch` creates empty files if they don't already exist.

### **Step 3: Write information into files**

Use `echo`:

```
echo "TechNova Linux Server Inventory" | sudo tee server-inventory.txt
```

Add more information:

```
echo "Server: RHEL Production Server" | sudo tee -a server-inventory.txt

echo "Operating System: Rocky Linux" | sudo tee -a server-inventory.txt

echo "Role: Web Server" | sudo tee -a server-inventory.txt
```

Understand the difference:

- `>` overwrites existing file content.
- `>>` appends content.
- `tee` writes standard input to a file and displays it on the terminal.
- `tee -a` appends instead of overwriting.

### **Step 4: Read file contents**

```
cat server-inventory.txt
```

Other useful commands:

```
less server-inventory.txt
```

```
head server-inventory.txt
```

```
tail server-inventory.txt
```

### **Step 5: Copy files**

```
sudo cp server-inventory.txt server-inventory-backup.txt
```

Verify:

```
ls -l
```

### **Step 6: Move and rename files**

```
sudo mv network-report.txt networking-report.txt
```

Move the file into the Networking directory:

```
sudo mv networking-report.txt Networking/
```

### **Step 7: Remove files**

```
sudo rm server-inventory-backup.txt
```

Remove an empty directory:

```
sudo mkdir temporary
sudo rmdir temporary
```

Be careful with `rm -r`: it recursively removes directories and their contents.

### **Important commands to understand**

| Command | Purpose                          |
| ------- | -------------------------------- |
| `touch` | Create an empty file             |
| `cat`   | Display file contents            |
| `less`  | Read files interactively         |
| `head`  | Display the beginning of a file  |
| `tail`  | Display the end of a file        |
| `cp`    | Copy files                       |
| `mv`    | Move or rename files             |
| `rm`    | Delete files                     |
| `mkdir` | Create directories               |
| `rmdir` | Remove empty directories         |
| `find`  | Search for files and directories |

### **Your challenge**

Create a file named `incident-report.txt` inside:

```
/srv/technova/IT/Security/
```

Write the following information:

```
Incident ID: INC-001
Department: IT Security
Severity: Medium
Status: Under Investigation
```

Then:

1. Display its contents.
2. Copy it into the Backups directory.
3. Rename the copied file to `incident-report-backup.txt`.
4. Verify both files exist.

# **Lab 3: Search system logs using grep**

**Scenario:**

An employee reports that a Linux server is experiencing authentication problems.

As the system administrator, you must investigate system logs.

Linux logs provide information about system activities, services, authentication attempts and errors.

### **Step 1: Understand Linux log locations**

Most traditional Linux system logs are stored in:

```
/var/log/
```

Explore:

```
ls -lh /var/log/
```

Common log files include:

| Log file            | Purpose                                      |
| ------------------- | -------------------------------------------- |
| `/var/log/messages` | General system messages on RHEL-like systems |
| `/var/log/secure`   | Authentication and security-related messages |
| `/var/log/cron`     | Cron job activity                            |
| `/var/log/boot.log` | Boot-related messages                        |

Some systems use systemd's journal instead of writing all logs to traditional files.

### **Step 2: Search for errors**

```
sudo grep -i "error" /var/log/messages
```

Explanation:

- `grep`: Search text.
- `-i`: Ignore uppercase and lowercase differences.
- `"error"`: Search term.
- `/var/log/messages`: File being searched.

### **Step 3: Search authentication logs**

```
sudo grep "Failed password" /var/log/secure
```

This searches for failed SSH or other password authentication attempts recorded in the file.

### **Step 4: Display line numbers**

```
sudo grep -in "failed" /var/log/secure
```

- `-i`: Case-insensitive.
- `-n`: Show line numbers.

### **Step 5: Count matching entries**

```
sudo grep -ic "failed" /var/log/secure
```

This counts matching lines, not necessarily individual events.

### **Step 6: Search multiple log files**

```
sudo grep -i "error" /var/log/*.log
```

This searches files ending in `.log` in `/var/log`.

### **Step 7: Investigate logs using journalctl**

On systemd-based systems:

```
sudo journalctl
```

Display recent logs:

```
sudo journalctl -n 50
```

Display logs from a particular service:

```
sudo journalctl -u sshd
```

Display errors:

```
sudo journalctl -p err
```

Display logs from the current boot:

```
sudo journalctl -b
```

### **Your challenge**

Perform the following investigations:

1. Find all occurrences of `error` in `/var/log/messages`.
2. Search `/var/log/secure` for failed password attempts.
3. Display the last 20 system log entries.
4. Find errors generated by the SSH service.

**Note:** If your system does not contain `/var/log/messages` or `/var/log/secure`, use `journalctl`. Rocky Linux and RHEL configurations can differ depending on logging setup.

# **Lab 4: Install and remove packages using DNF**

**Scenario:**

Your company needs additional Linux administration tools installed on its server.

You have been instructed to install `tree`, `wget` and `vim`.

DNF stands for Dandified YUM. It is the package manager used by modern RHEL distributions.

It manages software installation, removal, updates and dependencies.

### **Step 1: Check DNF version**

```
dnf --version
```

### **Step 2: Search for a package**

```
dnf search tree
```

Search for Vim:

```
dnf search vim
```

### **Step 3: Display package information**

```
dnf info tree
```

This displays details such as:

- Package name
- Version
- Architecture
- Repository
- Installation size

### **Step 4: Install packages**

```
sudo dnf install tree -y
```

Install multiple packages:

```
sudo dnf install wget vim -y
```

The `-y` option automatically answers yes to confirmation prompts.

### **Step 5: Verify installation**

```
rpm -q tree
```

Check the installed executable:

```
which tree
```

Run:

```
tree --version
```

### **Step 6: List installed packages**

```
dnf list installed
```

Search for a particular installed package:

```
dnf list installed tree
```

### **Step 7: Update packages**

Update a specific package:

```
sudo dnf update vim -y
```

Update all installed packages:

```
sudo dnf update -y
```

For a learning VM, review the changes before accepting updates rather than automatically using `-y`.

### **Step 8: Remove packages**

```
sudo dnf remove tree -y
```

Verify removal:

```
rpm -q tree
```

You should receive a message indicating that the package is not installed.

### **Important DNF commands**

| Command              | Function                                     |
| -------------------- | -------------------------------------------- |
| `dnf search`         | Search packages                              |
| `dnf info`           | Display package information                  |
| `dnf install`        | Install packages                             |
| `dnf remove`         | Remove packages                              |
| `dnf update`         | Update packages                              |
| `dnf list installed` | List installed packages                      |
| `dnf provides`       | Find packages providing a file or capability |
| `dnf repolist`       | Display enabled repositories                 |
| `dnf history`        | View package management history              |
| `dnf history info`   | Inspect a transaction                        |

# **Lab 5: Find out which package owns a particular file**

**Scenario:**

You are troubleshooting a Linux server and discover an executable file:

```
/usr/bin/curl
```

You want to know which installed RPM package provides this file.

This is an important system administration skill because it helps you identify the source of system binaries and configuration files.

### **Step 1: Locate the executable**

```
which curl
```

Expected result:

```
/usr/bin/curl
```

### **Step 2: Identify the owning package**

```
rpm -qf /usr/bin/curl
```

Explanation:

- `rpm`: Red Hat Package Manager.
- `-q`: Query.
- `-f`: Query the package owning a file.

Expected result will look similar to:

```
curl-<version>.el9.x86_64
```

The exact version depends on your distribution.

### **Step 3: Find which package provides a file that is not installed**

Suppose you want to find a package providing:

```
/usr/bin/tree
```

Use:

```
dnf provides /usr/bin/tree
```

DNF searches enabled repositories for a package providing that file.

### **Step 4: Find package information**

```
rpm -qi curl
```

This displays detailed information about the installed package.

### **Step 5: List files installed by a package**

```
rpm -ql curl
```

This displays files belonging to the installed curl package.

### **Step 6: Find configuration files belonging to a package**

```
rpm -qc openssh-server
```

This displays configuration files associated with the package.

### **Understand the difference**

| Command                      | Purpose                                      |
| ---------------------------- | -------------------------------------------- |
| `rpm -qf /path/to/file`      | Identify the installed package owning a file |
| `dnf provides /path/to/file` | Find a repository package providing a file   |
| `rpm -qi package`            | Display package information                  |
| `rpm -ql package`            | List package files                           |
| `rpm -qc package`            | List package configuration files             |

### **Your challenge**

Investigate these files:

```
rpm -qf /usr/bin/bash
rpm -qf /usr/bin/ssh
rpm -qf /usr/bin/sudo
```

If any file does not exist, locate its executable first:

```
command -v ssh
```

Then query the resulting path.

# **Lab 6: Read manual pages without using Google**

**Scenario:**

You are working on a production Linux server without internet access.

Your supervisor asks you to configure file permissions, but you cannot search Google.

You must use the Linux documentation system.

Linux provides manual pages, commonly called man pages.

### **Step 1: Open a manual page**

```
man ls
```

This opens the manual for the `ls` command.

### **Step 2: Understand the manual page sections**

A manual page commonly contains:

| Section     | Meaning                            |
| ----------- | ---------------------------------- |
| NAME        | Command name and description       |
| SYNOPSIS    | Command syntax                     |
| DESCRIPTION | Detailed explanation               |
| OPTIONS     | Available command options          |
| EXAMPLES    | Usage examples, when provided      |
| SEE ALSO    | Related commands and documentation |

### **Step 3: Navigate manual pages**

When inside a manual page:

| Key     | Function                 |
| ------- | ------------------------ |
| `Space` | Move down one page       |
| `b`     | Move up one page         |
| `Enter` | Move down one line       |
| `/word` | Search for a word        |
| `n`     | Find next occurrence     |
| `N`     | Find previous occurrence |
| `g`     | Go to beginning          |
| `G`     | Go to end                |
| `q`     | Quit                     |

### **Step 4: Learn about specific commands**

Read the manual for:

```
man mkdir
```

```
man chmod
```

```
man chown
```

```
man grep
```

```
man dnf
```

### **Step 5: Search for a command by description**

Suppose you want to find commands related to searching files.

```
man -k search
```

This searches manual page descriptions for the keyword.

Another example:

```
apropos permissions
```

`apropos` searches manual page descriptions for related topics.

### **Step 6: Read specific manual sections**

Some commands have multiple manual sections.

For example:

```
man 1 passwd
```

This displays the user command documentation.

```
man 5 passwd
```

This displays documentation about the `/etc/passwd` file format.

Understand the difference:

- Section 1: User commands.
- Section 5: File formats and configuration files.
- Section 8: System administration commands.

### **Step 7: Display a short command description**

```
whatis chmod
```

Example:

```
chmod - change file mode bits
```

### **Your challenge**

Without using Google, find answers to these questions:

1. What does `chmod` do?
2. What does `-R` mean in `chown`?
3. How do you display hidden files using `ls`?
4. How do you search for a word inside a manual page?
5. What is the difference between `man 1 passwd` and `man 5 passwd`?

# **Final practical assessment**



RHCSA preparation

**TechNova Linux Administration Assessment**



Imagine you have been assigned a fresh Rocky Linux server.

Complete the following tasks without copying the solutions above.

**Assessment progress**

### **0/10**

**1. Create the company directory structure under /srv/technova**

Include HR, IT, Finance and Operations.

**2. Create five files using terminal commands**

Use touch, echo and tee.

**3. Copy, rename and move files**

Demonstrate cp and mv.

**4. Search for errors in system logs**

Use grep and journalctl.

**5. Install tree and wget using DNF**

Verify both installations.

**6. Remove wget using DNF**

Verify that it is no longer installed.

**7. Identify the package owning /usr/bin/bash**

Use rpm -qf.

**8. Find the package providing /usr/bin/tree**

Use dnf provides.

**9. Read the chmod manual**

Use man chmod and find the recursive option.

**10. Document your results**

Record commands, outputs and lessons learned.

Reset assessment

## **How these labs relate to RHCSA**

| Practical skill        | RHCSA relevance            |
| ---------------------- | -------------------------- |
| Directory management   | Filesystem administration  |
| File manipulation      | File operations            |
| Log investigation      | System troubleshooting     |
| DNF package management | Software management        |
| RPM package queries    | Package administration     |
| Manual pages           | Command-line documentation |

**My recommendation:** Don't just memorize these commands. Understand what each command does, why you are using it, what happens behind the scenes, and how to verify that it worked.

For every lab, maintain a record in your Linux administration notebook:

- Objective
- Commands executed
- Explanation of each command
- Expected output
- Actual output
- Errors encountered
- How you resolved them

This will also help you build a portfolio of practical Linux administration projects.

**Next step:** I can take you through these six labs interactively, one at a time, using your Rocky Linux or RHEL virtual machine, explaining every command at both beginner and professional system administrator levels.
