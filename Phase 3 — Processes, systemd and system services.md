# **Phase 3 — Processes, systemd and System Services**

Weeks 5–6

RHCSA Preparation

RHEL 9/10

**Main objective:** Develop the ability to manage, monitor, troubleshoot and maintain running Linux systems in an enterprise environment.

In this phase, you will learn how Linux handles running programs, how system services operate, how the system boots, how to investigate service failures, and how to automate administrative tasks.

We will use **Red Hat Enterprise Linux (RHEL) 9/10 in VMware** for the practical exercises.

## **1. Understanding Linux processes**

A process is simply a program that is currently running on a Linux system.

For example:

- When you open Firefox, Linux creates a process.
- When you run `dnf update`, Linux creates a process.
- When you start the SSH service, Linux runs a service process.
- When you execute a Bash script, Linux creates a process to execute it.

### **Important process concepts**

| Concept    | Explanation                                                             |
| ---------- | ----------------------------------------------------------------------- |
| PID        | Process ID: unique identifier assigned to a process.                    |
| PPID       | Parent Process ID: identifies the process that created another process. |
| UID        | User ID responsible for running the process.                            |
| Signal     | A notification sent to a process to request an action.                  |
| Foreground | Process currently occupying your terminal.                              |
| Background | Process running without occupying your terminal.                        |
| Priority   | Determines how the CPU scheduler treats a process relative to others.   |

### **Commands to understand and practise**

**1. View running processes**

```
ps aux
```

Explanation:

- `ps`: displays process information.
- `a`: displays processes associated with terminals.
- `u`: displays user-oriented information.
- `x`: includes processes without controlling terminals.

**2. View processes in real time**

```
top
```

Install the alternative monitoring tool:

```
sudo dnf install htop -y
htop
```

**3. Search for a process**

```
pgrep sshd
pgrep -a sshd
```

**4. Terminate a process**

```
kill PID
```

Force termination when necessary:

```
kill -9 PID
```

Find and terminate processes by name:

```
pkill firefox
```

Be careful with `pkill`: it can terminate multiple matching processes.

**5. Manage process priorities**

```
nice -n 10 command
```

Change the priority of an existing process:

```
sudo renice 5 -p PID
```

Remember:

- Lower nice value = higher scheduling priority.
- Higher nice value = lower scheduling priority.
- Normal nice value = 0.
- Nice values generally range from -20 to 19.

### **Practical Lab 1: Linux Process Management**

**Scenario:** You are a Junior Linux System Administrator responsible for investigating a server experiencing performance problems.

Tasks:

1. Display all running processes.
2. Identify the top CPU-consuming processes.
3. Identify the top memory-consuming processes.
4. Find the PID of the SSH service.
5. Start a background process.
6. Find its PID.
7. Terminate the process using its PID.
8. Run a command with a different priority.
9. Investigate the parent-child relationship between processes.

Useful commands:

```
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
pgrep -a sshd
pstree -p
jobs
bg
fg
```

Install `pstree` if necessary:

```
sudo dnf install psmisc -y
```

## **2. Foreground and background processes**

Linux allows you to execute programs in the foreground or background.

**Foreground execution**

```
ping google.com
```

The terminal remains occupied until you stop the command.

Press:

```
Ctrl + C
```

**Background execution**

```
ping google.com &
```

The `&` symbol instructs Linux to execute the process in the background.

View background jobs:

```
jobs
```

Suspend a foreground process:

```
Ctrl + Z
```

Resume it in the background:

```
bg
```

Bring it back to the foreground:

```
fg
```

**Practical understanding:** A Linux administrator should know how to manage long-running processes without unnecessarily occupying terminal sessions.

## **3. Understanding Linux signals**

Signals allow the operating system or users to communicate with running processes.

| Signal  | Number | Purpose                                              |
| ------- | ------ | ---------------------------------------------------- |
| SIGHUP  | 1      | Hangup; often used to request configuration reloads. |
| SIGINT  | 2      | Interrupt a process.                                 |
| SIGKILL | 9      | Forcefully terminate a process.                      |
| SIGTERM | 15     | Request graceful termination.                        |
| SIGSTOP | 19     | Stop a process.                                      |
| SIGCONT | 18     | Resume a stopped process.                            |

Examples:

```
kill -15 PID
kill -9 PID
kill -STOP PID
kill -CONT PID
```

**Important:** Always try `SIGTERM` before `SIGKILL`. A process receiving SIGKILL cannot perform normal cleanup.

# **4. Understanding systemd**

[Linux from Power-Up to User. Understanding the Linux boot process is… | by Shlomi Menahem | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/OAXvDRMcU968_yKAw6uJFIkNIoOelasHm06KpfIvgHNPipw5xYI7BcQhWwfQOvvyLmrtc7T1zYOeFJyalKu1sfK1cvnlG1mS3BpEWOlB4TuBTq7F7QfGXhPubjysQ08Fcrz4s3NTlQ9N0cgPPPpvsH_Z1dh5OhOWRpB0PUTm1iI?purpose=inline)

[medium.com](https://medium.com/%40shlomi.menahem/linux-from-power-up-to-user-0495e6d4676d?utm_source=chatgpt.com)

Systemd is the system and service manager used by modern RHEL systems.

It is responsible for:

- Starting system services.
- Managing system processes.
- Handling system startup.
- Managing dependencies between services.
- Monitoring service failures.
- Managing system targets.
- Supporting scheduled tasks through timers.

The systemd process normally runs as PID 1.

Check it:

```
ps -p 1 -o pid,comm,args
```

Expected process name:

```
systemd
```

### **4.1 Understanding systemctl**

`systemctl` is the command-line tool used to communicate with systemd.

Let's use SSH as an example.

Check SSH service status:

```
sudo systemctl status sshd
```

Start SSH:

```
sudo systemctl start sshd
```

Stop SSH:

```
sudo systemctl stop sshd
```

Restart SSH:

```
sudo systemctl restart sshd
```

Reload SSH configuration where supported:

```
sudo systemctl reload sshd
```

Enable SSH at boot:

```
sudo systemctl enable sshd
```

Disable SSH at boot:

```
sudo systemctl disable sshd
```

Enable and start SSH immediately:

```
sudo systemctl enable --now sshd
```

Check whether SSH is enabled:

```
systemctl is-enabled sshd
```

Check whether SSH is running:

```
systemctl is-active sshd
```

**Understand the difference:**

| Command      | What it does                                                |
| ------------ | ----------------------------------------------------------- |
| start        | Starts the service now.                                     |
| stop         | Stops the service now.                                      |
| restart      | Stops and starts the service.                               |
| reload       | Reloads configuration without a full restart, if supported. |
| enable       | Configures the service to start automatically at boot.      |
| disable      | Removes automatic startup configuration.                    |
| enable --now | Enables and starts the service immediately.                 |

### **4.2 List system services**

```
systemctl list-units --type=service
```

Show all installed service unit files:

```
systemctl list-unit-files --type=service
```

Display failed services:

```
systemctl --failed
```

### **4.3 Understanding systemd targets**

Targets are groups of systemd units that define the system's operating state.

Check the default target:

```
systemctl get-default
```

Display available targets:

```
systemctl list-units --type=target
```

Common targets:

| Target            | Explanation                                  |
| ----------------- | -------------------------------------------- |
| poweroff.target   | Shuts down the system.                       |
| rescue.target     | Single-user rescue environment.              |
| multi-user.target | Multi-user, non-graphical environment.       |
| graphical.target  | Multi-user environment with graphical login. |
| reboot.target     | Restarts the system.                         |

Change the default target:

```
sudo systemctl set-default multi-user.target
```

Change it back to graphical mode:

```
sudo systemctl set-default graphical.target
```

Switch targets immediately:

```
sudo systemctl isolate multi-user.target
```

**Warning:** Changing targets can terminate your graphical session. Practise this in a VMware virtual machine, not on a production server.

# **5. Understanding the Linux boot process**

[Boot Process - Red Hat Enterprise Linux 7 - INTERMEDIATE - Skillsoft](https://images.openai.com/static-rsc-4/mo19rL5AacsHRm9NhXi8fpDG9JS7rDwLz0HO5pk9RqP7smq9kjbi0EQVCXWumucEQla4sHnmPy9djs9LmxvqTKZVvoGSsh8QzQ6thz0fPUxBVTuufYHQXuI5XsdKo8rGfhioK1fJTl_Lk-KAUmAbI36gUH2CQW4_TpJ76YlEARk?purpose=inline)

[skillsoft.com](https://www.skillsoft.com/course/boot-process-0c0fe909-feaf-11e6-8638-0242c0a80b06?utm_source=chatgpt.com)

When you power on a Linux server, several components work together to bring the operating system online.

The simplified boot sequence:

1. **BIOS / UEFI**

   Initialises hardware and identifies the boot device.
2. **GRUB2**

   Loads the selected Linux kernel and initramfs.
3. **Linux Kernel**

   Initialises hardware, memory management and core kernel subsystems.
4. **initramfs**

   Provides the early userspace environment needed to locate and mount the real root filesystem.
5. **systemd (PID 1)**

   Starts the system's required services and targets.
6. **Login**

   The system becomes available for user interaction.

Useful commands:

```
systemctl get-default
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

These commands help you investigate boot performance.

# **6. Managing system services**

For this practical exercise, we will install Apache HTTP Server.

Apache is a web server that allows a Linux machine to host websites.

[How to install a LAMP stack on Oracle Linux  | Our Code World](https://images.openai.com/static-rsc-4/8zDod_LC7ab0v6OeACPjrGFLzXQ4Jezl91pc3Nf6X3o5w18Szj27mmMV4P7Tsv3h8d3m5UeBkUadMeUnvLnkq45HVN2iCv_H-6mZ4brNU3iyASYAmHYtQdpxq4lEuJdmEKGFqItILoxfjNtWTG06jEDfWqTE7JWY2W3U3RvKb6s?purpose=inline)

[ourcodeworld.com](https://ourcodeworld.com/articles/read/1445/how-to-install-a-lamp-stack-on-oracle-linux?utm_source=chatgpt.com)

### **Practical Lab 2: Install and configure Apache**

**Step 1: Update package information and install Apache**

```
sudo dnf install httpd -y
```

**Step 2: Check Apache status**

```
sudo systemctl status httpd
```

**Step 3: Start Apache**

```
sudo systemctl start httpd
```

**Step 4: Enable Apache at boot**

```
sudo systemctl enable httpd
```

**Step 5: Create a test website**

```
echo "Welcome to my RHEL Enterprise Web Server" | sudo tee /var/www/html/index.html
```

**Step 6: Configure the firewall**

```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

**Step 7: Test the web server**

```
curl http://localhost
```

Expected output:

```
Welcome to my RHEL Enterprise Web Server
```

You can also open the VM's IP address in a browser:

```
hostname -I
```

**Step 8: Stop Apache and test again**

```
sudo systemctl stop httpd
curl http://localhost
```

The request should fail because Apache is no longer running.

Restart it:

```
sudo systemctl start httpd
```

# **7. Understanding journald and Linux logging**

Linux systems generate logs to record events, errors, warnings and system activities.

Systemd uses a logging service called `systemd-journald`.

The `journalctl` command allows administrators to investigate these records.

### **Essential commands**

View all available journal entries:

```
journalctl
```

View recent entries with additional context:

```
journalctl -xe
```

View SSH service logs:

```
sudo journalctl -u sshd
```

View logs from the current boot:

```
journalctl -b
```

View logs from the previous boot:

```
journalctl -b -1
```

Follow logs in real time:

```
journalctl -f
```

View logs from the last hour:

```
journalctl --since "1 hour ago"
```

View only error-level messages:

```
journalctl -p err
```

### **7.1 Persistent logging**

By default, journal storage may be volatile depending on the system configuration.

To configure persistent journal storage:

```
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

Check journal storage:

```
journalctl --disk-usage
```

Check the journald configuration:

```
sudo vi /etc/systemd/journald.conf
```

Look for:

```
Storage=persistent
```

Uncomment or configure this setting, then restart journald:

```
sudo systemctl restart systemd-journald
```

**Why this matters:** Persistent logs allow administrators to investigate events that occurred before a reboot.

# **8. CPU and memory monitoring**

A Linux administrator must understand how to identify resource consumption.

Imagine users reporting that a server is becoming slow.

You need to investigate whether the issue is related to CPU, RAM, disk space or running processes.

### **CPU monitoring**

```
top
```

Check system uptime and load averages:

```
uptime
```

### **Memory monitoring**

```
free -h
```

Display memory information:

```
cat /proc/meminfo
```

### **Disk monitoring**

```
df -h
```

Check directory disk usage:

```
du -sh /var/log
```

### **Monitor processes consuming resources**

```
ps aux --sort=-%cpu | head
```

```
ps aux --sort=-%mem | head
```

Understand these metrics:

| Metric           | Meaning                                                           |
| ---------------- | ----------------------------------------------------------------- |
| CPU usage        | How much processor capacity is being used.                        |
| Load average     | Average system load over 1, 5 and 15 minutes.                     |
| Total memory     | Installed or available system RAM.                                |
| Used memory      | Memory currently in use.                                          |
| Available memory | Estimated memory available for new applications without swapping. |
| Swap             | Disk-backed memory used when RAM is under pressure.               |

Remember: High load average does not automatically mean CPU overload. You must investigate what is contributing to the load.

# **9. Scheduling automated tasks**

Linux administrators automate repetitive activities using scheduling tools.

Two important tools are:

- Cron: executes scheduled tasks repeatedly.
- At: executes a task once at a specified time.

### **9.1 Cron scheduling**

Open the current user's crontab:

```
crontab -e
```

List scheduled tasks:

```
crontab -l
```

Remove the current user's crontab:

```
crontab -r
```

Example cron expression:

```
0 2 * * * /usr/local/bin/backup.sh
```

This runs the backup script every day at 2:00 AM.

Understand the five fields:

## **Cron expression**

# **0 2 \* \* \***

| Field   | Value | Meaning                   |
| ------- | ----- | ------------------------- |
| Minute  | 0     | At minute zero            |
| Hour    | 2     | At 2 AM                   |
| Day     | \*    | Every day                 |
| Month   | \*    | Every month               |
| Weekday | \*    | Every weekday of the week |

### **9.2 At scheduling**

Schedule a one-time task:

```
at 10:30 PM
```

Enter your command:

```
echo "Backup reminder" >> /tmp/backup-reminder.txt
```

Press `Ctrl + D` to submit.

List pending jobs:

```
atq
```

Remove a scheduled job:

```
atrm JOB_ID
```

Install and start the required services if necessary:

```
sudo dnf install at cronie -y
sudo systemctl enable --now atd
sudo systemctl enable --now crond
```

### **9.3 Systemd timers**

Systemd timers provide another way to schedule tasks.

List system timers:

```
systemctl list-timers
```

List all timers:

```
systemctl list-timers --all
```

Timers are particularly useful when you want scheduled jobs managed and monitored through systemd.

# **10. Practical labs — Weeks 5–6**

These are the exercises you should complete before moving to Phase 4.

## **Week 5 — Process and service management**

Week 5

| Lab   | Practical exercise                  |
| ----- | ----------------------------------- |
| Lab 1 | Linux Process Management            |
| Lab 2 | Foreground and Background Processes |
| Lab 3 | Signals and Process Priorities      |
| Lab 4 | Install and Configure Apache        |
| Lab 5 | Manage Services Using systemctl     |
| Lab 6 | Understand systemd Targets and Boot |

**Week 5 deliverable:** A working RHEL server with Apache installed, configured and managed through systemd.

## **Week 6 — Logging, monitoring and automation**

Week 6

| Lab   | Practical exercise                       |
| ----- | ---------------------------------------- |
| Lab 1 | Investigate Failed systemd Services      |
| Lab 2 | Investigate System Logs Using journalctl |
| Lab 3 | Configure Persistent Journal Logging     |
| Lab 4 | Investigate CPU and Memory Consumption   |
| Lab 5 | Create an Automated Backup Using Cron    |
| Lab 6 | Explore systemd Timers                   |

**Week 6 deliverable:** A documented monitoring and troubleshooting environment with automated backup scheduling.

# **11. Mini-project: Linux Service Monitoring and Troubleshooting Lab**

Major practical project

**Project scenario:**

You have been assigned responsibility for maintaining a RHEL enterprise web server.

The company reports the following problems:

1. The website occasionally becomes unavailable.
2. The Apache service does not always start after reboot.
3. Server performance becomes slow.
4. The administrator cannot easily identify service failures.
5. Backups are currently performed manually.

Your responsibility is to investigate and resolve these problems.

### **Project implementation**

**Task 1 — Build the environment**

Install Apache:

```
sudo dnf install httpd -y
```

Create a test website:

```
echo "Enterprise Linux Server" | sudo tee /var/www/html/index.html
```

**Task 2 — Configure service management**

```
sudo systemctl enable --now httpd
```

Verify:

```
systemctl is-active httpd
systemctl is-enabled httpd
```

**Task 3 — Simulate a service failure**

Stop Apache:

```
sudo systemctl stop httpd
```

Investigate:

```
systemctl status httpd
sudo journalctl -u httpd -n 50
```

Restore the service:

```
sudo systemctl start httpd
```

**Task 4 — Investigate resource consumption**

```
uptime
free -h
top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Record your observations.

**Task 5 — Create an automated backup script**

Create a script:

```
sudo vi /usr/local/bin/backup-web.sh
```

Add:

```
#!/bin/bash

SOURCE="/var/www/html"
DESTINATION="/var/backups/web"

mkdir -p "$DESTINATION"

tar -czf "$DESTINATION/web-backup-$(date +%F-%H%M%S).tar.gz" "$SOURCE"

echo "Backup completed: $(date)"
```

Make it executable:

```
sudo chmod +x /usr/local/bin/backup-web.sh
```

Run it:

```
sudo /usr/local/bin/backup-web.sh
```

Verify the backup:

```
sudo ls -lh /var/backups/web/
```

**Task 6 — Schedule automated backups**

Edit the root crontab:

```
sudo crontab -e
```

Add:

```
0 2 * * * /usr/local/bin/backup-web.sh
```

Verify:

```
sudo crontab -l
```

**Task 7 — Document your findings**

Create a project report:

```
mkdir -p ~/rhel-phase3-project/{scripts,logs,backups,documentation}
```

Document:

- Server configuration.
- Installed services.
- Service startup configuration.
- Troubleshooting procedures.
- Journal investigation.
- CPU and memory findings.
- Backup script.
- Cron configuration.
- Screenshots of successful tests.

# **12. RHCSA examination preparation**

For RHCSA preparation, pay particular attention to these practical objectives:

| Skill               | What you should demonstrate                   |
| ------------------- | --------------------------------------------- |
| Process management  | Identify and manage running processes.        |
| Service management  | Start, stop, restart and enable services.     |
| systemd             | Understand targets and service dependencies.  |
| Logging             | Investigate system and service logs.          |
| Resource monitoring | Identify CPU, memory and process consumption. |
| Scheduling          | Configure recurring scheduled tasks.          |
| Troubleshooting     | Diagnose and resolve service failures.        |

Do not just memorise commands. Practise completing administrative tasks without referring to your notes.

## **13. Recommended free learning resources**

[Red Hat Documentation](https://images.openai.com/static-rsc-4/i1QT-qtQWn-ueWQklMRs5yxlWh7ivYakoHj919SoUvNbJwLWnBXSzlkkYbUzVTWpxibgKelZw8zl6giqs8jZtl-l0N-A3uZDT7_prsrsOAlEkNPXDxwFf8poHyg8Ze3zN86nzpah3fDahsooleALneK9VUt-Yp70tazGiTiOH6o?purpose=inline)

**Red Hat Enterprise Linux Documentation**

Official documentation for RHEL system administration.

[RHEL 9 Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9?utm_source=chatgpt.com)

[Understanding Man Pages in Linux \[Beginner's Guide\]](https://images.openai.com/static-rsc-4/OE2XJw33ebcw5fGXDkKQrQmdvSyGJ6uvn2zryEHu-3O_u0WV3JwQcjuH0omlGRQd3Nm6w275avoJ3lv_zw0-FEwtfqOy05TXG4wW3meAr1iXB5uNKCH3rUTN22DUTzowwMw4s8fWmmVckATFzWErgEM21Qj3o_4VYpWJ93gUcLw?purpose=inline)

**Linux Manual Pages**

Learn commands directly from the system.

```
man ps
man systemctl
man journalctl
man crontab
```

[HUB - Bridge the Gap](https://images.openai.com/static-rsc-4/cEjKzJQSexEtSbcj341a8J_Q_8n7qdGfUdHmwZ8ppoc24gxhCjMeavqpBx9RpPeslqN_C9ZkhwbyFrk2ppdt61WZ16DzEgG1lebzV9sQ1tpLFR7Pe2GF_nwpFYI6986vMPHLLU9QZXuXZewxicZ2wr6KIEjMDjP8Gw6Xl4apvLI?purpose=inline)

**Red Hat Learning**

Explore free learning resources and administration courses.

[Red Hat Training](https://www.redhat.com/en/services/training-and-certification?utm_source=chatgpt.com)

[Embrace systemd-resolved | Ctrl blog](https://images.openai.com/static-rsc-4/-BwNrL3xy6bF0eaFTXPL8T_9AAg9-xkbIbdzxIAIvJdCq8fZ3kOp_Z9zpMMVqSUnCPwyc1wMUiJg8IF4sjtYXtR2Pw45jihcpteuv99hcCuBku4erjdaImERpdLRhKy4vLJ15pAqWRvIN0KKZyY9gkslQc2ENW4VaZPAP3-mSIs?purpose=inline)

**systemd Documentation**

Learn about units, services, targets and timers.

[systemd Manual](https://www.freedesktop.org/software/systemd/man/latest/?utm_source=chatgpt.com)

## **14. Phase 3 completion checklist**

Use this checklist to track your progress.

**Your Phase 3 progress**

# **0%**

0 of 16 tasks completed

Explain Linux processes, PID and PPID.

Identify and terminate processes safely.

Manage foreground and background processes.

Understand Linux signals and priorities.

Explain systemd and PID 1.

Manage services using systemctl.

Understand systemd targets and boot sequence.

Install and configure Apache on RHEL.

Investigate failed systemd services.

Read and filter logs using journalctl.

Configure persistent journald storage.

Monitor CPU, RAM and disk consumption.

Create a backup script.

Schedule recurring jobs using cron.

Understand systemd timers.

Complete and document the mini-project.

Reset checklist

## **My recommendation**

Do not rush through this phase. Process management, systemd, journald and troubleshooting are fundamental skills for a Linux System Administrator.

They will also become useful when you eventually transition towards Linux Kernel Testing, where understanding processes, system behaviour, logs and failures is essential.

**Your guiding principle for this phase:**

Build → Start → Monitor → Break → Investigate → Fix → Document.

Your next phase should be **Phase 4 — Storage Management, Partitions, Filesystems, LVM and Swap**, which will build on your RHEL administration skills.
