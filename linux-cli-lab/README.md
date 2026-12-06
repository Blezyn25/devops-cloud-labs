# Linux CLI Fundamentals Lab (EC2)

Hands-on practice covering Linux server access, filesystem navigation, file management, permissions, ownership, user administration, package installation, and shell script execution on an AWS EC2 instance (linux-class).

## Environment Setup
* Cloud Provider: AWS EC2 
* Instance Name: linux-class
* Access Method: Launched via the AWS Management Console and connected directly via the browser/web terminal.

## Core Commands & Workflows Practiced

### 1. Navigation & Directory Inspection
* pwd — Verified current working directory (/home/ec2-user).
* cd / cd .. — Navigated between home and project directories (~/mydemo).
* ls / ls -al — Listed directory contents, hidden files, ownership, and permission strings.
* tree — Installed the tree package and visualized directory/file hierarchies.

### 2. File & Directory Management
* mkdir — Created working directories.
* touch — Created empty files (e.g., deploy.sh).
* nano — Created and edited file contents in the terminal.
* cp & mv — Copied, moved, and renamed files and directories.
* cat, head, tail — Viewed full file contents as well as the top and bottom lines of files.

### 3. Permissions, Ownership & User Administration
* **Permissions (chmod):** Interpreted rwx permission blocks (owner, group, others) from ls -al and granted execution rights using chmod u+x deploy.sh.
* **Ownership & Groups (chown):** Modified file and directory user/group ownership.
* Users & Packages: Switched users, configured user passwords, and installed system packages (yum / dnf).

### 4. Basic Shell Scripting
* Verified the bash interpreter path using which bash (/usr/bin/bash).
* Added the shebang (#!/usr/bin/bash) and runnable shell commands (echo) inside deploy.sh, then executed it with ./deploy.sh.

### 5. AWS EBS Volume & Disk Space Management
* Increased the EBS volume size in the AWS EC2 Console.
* Verified block devices and disk usage (lsblk / df -h) and extended the partition and filesystem so Linux recognized the added storage.

## Key Troubleshooting Takeaway
* Issue: Running ./deploy.sh after chmod u+x deploy.sh initially threw a command not found error because the file contained plain text instead of valid shell commands and lacked a shebang line.
* Fix: Checked the interpreter location via which bash, added #!/usr/bin/bash on line 1, replaced plain text with valid Linux commands (echo), saved in nano, and executed ./deploy.sh cleanly.
