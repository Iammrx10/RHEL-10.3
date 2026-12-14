# **Phase 1 – Practical Projects: Linux User, Group, Permission and Sudo Administration**



RHCSA Preparation

RHEL 9/10

Beginner to Intermediate



These three projects simulate real-world responsibilities of a Junior Linux System Administrator managing users, groups, access permissions and administrative privileges in an enterprise environment.

You will build a fictional company's Linux user-management environment on your RHEL virtual machine.

## **Project scenario: Enterprise Linux User Management**

Imagine you have just been employed as a Junior Linux System Administrator at **TechNova Solutions Ltd.**

The company has three departments:

1. IT Department
2. Human Resources (HR)
3. Finance Department

Your responsibility is to:

- Create and manage employee accounts.
- Organize users into departmental groups.
- Restrict access to sensitive departmental files.
- Assign appropriate file permissions.
- Configure controlled administrative privileges using sudo.
- Test and document access controls.

# **Project 1: Enterprise User and Group Management**

Practical Lab 01

User administration

**Objective:** Create employee accounts and departmental groups using Linux command-line tools.

### **Step 1. Create departmental groups**

```
sudo groupadd IT
sudo groupadd HR
sudo groupadd Finance
```

Verify:

```
getent group IT
getent group HR
getent group Finance
```

**What you are learning:**

- `groupadd`: Creates a new group.
- `getent`: Retrieves account and group information.
- `/etc/group`: Stores local group information.

### **Step 2. Create employee accounts**

Create fictional employees:

| Employee | Department | Username  |
| -------- | ---------- | --------- |
| John     | IT         | john      |
| Mary     | HR         | mary      |
| David    | Finance    | david     |
| Admin    | IT         | adminuser |

Commands:

```
sudo useradd -m -s /bin/bash john
sudo useradd -m -s /bin/bash mary
sudo useradd -m -s /bin/bash david
sudo useradd -m -s /bin/bash adminuser
```

Understand the options:

- `useradd`: Creates a user.
- `-m`: Creates the user's home directory.
- `-s`: Specifies the login shell.
- `/bin/bash`: Bash shell.

### **Step 3. Assign users to their departments**

```
sudo usermod -aG IT john
sudo usermod -aG HR mary
sudo usermod -aG Finance david
sudo usermod -aG IT adminuser
```

Important:

`-aG` appends a user to supplementary groups without removing their existing supplementary group memberships.

### **Step 4. Set employee passwords**

```
sudo passwd john
sudo passwd mary
sudo passwd david
sudo passwd adminuser
```

### **Step 5. Verify user and group membership**

```
id john
id mary
id david
id adminuser
```

Additional commands:

```
getent passwd john
getent group IT
cat /etc/passwd
cat /etc/group
```

**Expected outcome:** Four employee accounts exist, each associated with the appropriate department.

# **Project 2: Linux File Permission and Access Control Lab**

Practical Lab 02

File security

**Objective:** Implement departmental access restrictions so employees cannot access confidential files belonging to other departments.

### **Step 1. Create the company directory structure**

```
sudo mkdir -p /company/{IT,HR,Finance}
```

Check the structure:

```
tree /company
```

If `tree` is unavailable:

```
find /company -type d
```

### **Step 2. Create departmental files**

```
sudo touch /company/IT/technical-report.txt
sudo touch /company/HR/employee-records.txt
sudo touch /company/Finance/payroll.txt
```

Add sample information:

```
echo "IT Infrastructure Documentation" | sudo tee /company/IT/technical-report.txt

echo "Confidential Employee Records" | sudo tee /company/HR/employee-records.txt

echo "Confidential Payroll Information" | sudo tee /company/Finance/payroll.txt
```

### **Step 3. Assign departmental ownership**

```
sudo chown -R root:IT /company/IT
sudo chown -R root:HR /company/HR
sudo chown -R root:Finance /company/Finance
```

Understand:

- `chown`: Changes ownership.
- `root`: File owner.
- `IT`, `HR`, `Finance`: Departmental groups.
- `-R`: Applies changes recursively.

### **Step 4. Configure permissions**

```
sudo chmod 2770 /company/IT
sudo chmod 2770 /company/HR
sudo chmod 2770 /company/Finance
```

Set file permissions:

```
sudo chmod 660 /company/IT/technical-report.txt
sudo chmod 660 /company/HR/employee-records.txt
sudo chmod 660 /company/Finance/payroll.txt
```

**Understanding Linux permissions**

For example:

```
-rw-rw---- 
```

| Permission  | Meaning        |
| ----------- | -------------- |
| Owner: rw-  | Read and write |
| Group: rw-  | Read and write |
| Others: --- | No access      |

What does `2770` mean?

- `2`: Setgid bit.
- `7`: Owner has read, write and execute.
- `7`: Group has read, write and execute.
- `0`: Others have no permissions.

The Setgid bit ensures newly created files and directories inherit the directory's group ownership in the normal case.

### **Step 5. Verify permissions**

```
ls -ld /company/*
ls -lR /company
```

### **Step 6. Test access as different employees**

Test John's access:

```
sudo -u john ls /company/IT
```

Test whether John can access HR:

```
sudo -u john ls /company/HR
```

Test whether Mary can access Finance:

```
sudo -u mary ls /company/Finance
```

Test whether David can access Finance:

```
sudo -u david ls /company/Finance
```

Expected results

| Test            | Expected result   |
| --------------- | ----------------- |
| John → IT       | Access granted    |
| John → HR       | Permission denied |
| Mary → HR       | Access granted    |
| Mary → Finance  | Permission denied |
| David → Finance | Access granted    |
| David → IT      | Permission denied |

Note: These tests assume the users are not members of other departmental groups and that the directories have the permissions configured above.

# **Project 3: Sudo Privilege Management Lab**

Practical Lab 03

Privilege management

**Objective:** Implement controlled administrative access so that only authorized employees can execute privileged commands.

### **Step 1. Understand sudo**

`sudo` means *Superuser Do*.

It allows an authorized user to execute commands with elevated privileges.

For example:

```
sudo dnf update
```

This executes the command with administrative privileges.

### **Step 2. Inspect sudo privileges**

```
sudo -l
```

This displays the privileges available to the current user.

Inspect the sudoers configuration:

```
sudo cat /etc/sudoers
```

Important: Never edit `/etc/sudoers` directly using an ordinary text editor.

Use:

```
sudo visudo
```

### **Step 3. Create a dedicated administrative group**

```
sudo groupadd sysadmins
```

Add the authorized administrator:

```
sudo usermod -aG sysadmins adminuser
```

Configure sudo access:

```
sudo visudo -f /etc/sudoers.d/sysadmins
```

Add:

```
%sysadmins ALL=(ALL:ALL) ALL
```

Save and exit.

This rule means members of the `sysadmins` group can execute commands as any user or group on any host, subject to normal sudo authentication and policy.

### **Step 4. Validate the configuration**

```
sudo visudo -c
```

Expected result: sudoers syntax is valid.

### **Step 5. Test administrative privileges**

Check the administrator's privileges:

```
sudo -l -U adminuser
```

Check an ordinary employee:

```
sudo -l -U john
```

After logging in again, or starting a fresh login session, test:

```
sudo -iu adminuser
sudo whoami
```

Expected output:

```
root
```

Test as John:

```
sudo -iu john
sudo whoami
```

Expected result: John should not have permission to execute unrestricted sudo commands.

**Security lesson:** Employees should receive only the privileges necessary to perform their responsibilities. Avoid giving everyone unrestricted root access.

# **Final Project: Documented Enterprise User-Management Environment**

Final deliverable

At the end of the three projects, you should have a working Linux environment that demonstrates enterprise user administration, access control and privilege management.

## **1. Expected directory structure**

```
/company/
├── IT/
│   └── technical-report.txt
├── HR/
│   └── employee-records.txt
└── Finance/
    └── payroll.txt
```

## **2. Evidence and documentation checklist**

**Project completion**

### **15/15**

Create four employee accounts

Create three departmental groups

Assign employees to their departmental groups

Set employee passwords

Create the company directory structure

Create departmental documents

Configure ownership using chown

Configure permissions using chmod

Verify permissions using ls -l

Test access using sudo -u

Configure the sysadmins group

Configure sudoers using visudo

Validate sudo configuration using visudo -c

Test authorized and unauthorized sudo access

Document command outputs and screenshots

Reset checklist

## **3. Documentation template**

Create a project directory:

```
mkdir -p ~/RHCSA-Projects/User-Management/{commands,screenshots,results,notes}
```

Create your documentation:

```
cd ~/RHCSA-Projects/User-Management

touch notes/project-report.md
touch results/user-audit.txt
touch results/permission-tests.txt
touch results/sudo-tests.txt
```

Your `project-report.md` should contain:

```

# Enterprise Linux User Management Project

## 1. Project Overview
Objective:
Build an enterprise user-management environment.

Operating System:
Red Hat Enterprise Linux 9/10

Virtualization:
VMware Workstation

## 2. User and Group Management
- Users created:
- Groups created:
- Group memberships:
- Verification commands:

## 3. File Permissions and Access Control
- Directory structure:
- File ownership:
- Permission settings:
- Access tests:
- Expected versus actual results:

## 4. Sudo Privilege Management
- Administrative group:
- Sudo configuration:
- Syntax validation:
- Privilege tests:

## 5. Troubleshooting
- Problems encountered:
- Root causes:
- Solutions implemented:

## 6. Lessons Learned
Explain what you learned about Linux
user administration, permissions and security.

## 7. Conclusion
Summarize the completed project and
its relevance to enterprise Linux administration.

```

## **4. RHCSA examination skills gained**

| Skill                           | RHCSA relevance       |
| ------------------------------- | --------------------- |
| `useradd`, `usermod`, `userdel` | User administration   |
| `groupadd`, `groupmod`          | Group administration  |
| `passwd`                        | Password management   |
| `chmod`                         | File permissions      |
| `chown`                         | Ownership management  |
| `umask`                         | Default permissions   |
| `sudo`, `visudo`                | Privilege management  |
| `id`, `getent`                  | Account verification  |
| `ls -l`                         | Permission inspection |

**Additional challenge:** Extend this project by implementing ACLs with `setfacl` and `getfacl`, allowing a specific employee from another department to access one approved file without giving them access to the entire departmental directory.

## **Recommended free learning resources**

[Red Hat Documentation](https://images.openai.com/static-rsc-4/i1QT-qtQWn-ueWQklMRs5yxlWh7ivYakoHj919SoUvNbJwLWnBXSzlkkYbUzVTWpxibgKelZw8zl6giqs8jZtl-l0N-A3uZDT7_prsrsOAlEkNPXDxwFf8poHyg8Ze3zN86nzpah3fDahsooleALneK9VUt-Yp70tazGiTiOH6o?purpose=inline)

**Red Hat Enterprise Linux Documentation**

Official reference for users, groups, permissions and sudo.

[RHEL 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9?utm_source=chatgpt.com)

[RHEL 用户和组管理：Linux 系统管理实战 | LabEx](https://images.openai.com/static-rsc-4/XfccKhMabnhX6tAuVMqrau9r_4xl31u0nNfinZIF32rWHLhXoJ7bVyyk-jS5RdduRKHJq5WaobaNJaf-vGna3TAcVXTUgy4cvchApYsT9rB9EUud4DzqXhzp62mnFiZ-zTP0mPf9cwreiK-9FoX8Avlv1htu71gG4j9Dpc3NQ1U?purpose=inline)

**Red Hat Enable Sysadmin**

Practical Linux administration tutorials and examples.

[Explore tutorials](https://www.redhat.com/sysadmin/?utm_source=chatgpt.com)

[Understanding the man pages in Linux](https://images.openai.com/static-rsc-4/UCtGEIyBNl7mgLBmNacgrrLy8e5fLVJIqCSJ8osn0WN0a5TiEMolKUo-Tec8QgkIiInjrhxgsCobjhKakT-1UpiNIke40KrXFcZWy2NmGr6Pq1thAUGhsLz9BiEGpu5K6sawZ0t8EgzidWlYK17E4r1hod0__QlA5oVd7cpBFZg?purpose=inline)

**Linux Manual Pages**

Learn to use the built-in documentation rather than relying on Google.

```
man useradd
man usermod
man chmod
man chown
man sudoers
```

**My recommendation:** Do not just execute these commands. For every permission test, explain *why* access was granted or denied. That is the difference between memorizing Linux commands and developing the troubleshooting skills of a Linux System Administrator.

Your next step should be to complete all three projects on your RHEL VMware machine, capture terminal screenshots, and publish the finished project on GitHub as an RHCSA practical portfolio.
