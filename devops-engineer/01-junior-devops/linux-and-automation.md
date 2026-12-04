# 🐧 Learns Linux and Automation

## 📖 Overview
Linux is the undisputed king of the cloud. Over 90% of the world's top web servers run on Linux. As a Junior DevOps Engineer, mastering the Linux command line is non-negotiable. Furthermore, you must learn how to string these commands together using automation (scripting) to eliminate repetitive manual tasks.

## 🧠 Key Concepts to Master

### 1. The Linux Command Line (CLI)
*   **Navigation:** `pwd`, `ls`, `cd`, `mkdir`, `rm`, `cp`, `mv`
*   **Text Processing:** `cat`, `grep`, `awk`, `sed`, `tail`, `head`
*   **File Permissions:** Understanding `chmod` (e.g., 755, 644) and `chown`.
*   **Process Management:** `ps`, `top`, `htop`, `kill`, `systemctl` (managing services).
*   **Package Management:** `apt` (Debian/Ubuntu) or `yum/dnf` (RedHat/CentOS).
*   **Networking:** `ping`, `curl`, `wget`, `netstat`, `ss`, `ssh`, `scp`.

### 2. Automation & Scripting
*   **Bash Scripting:** Variables, loops (`for`, `while`), conditionals (`if`, `else`), and functions.
*   **Cron Jobs:** Scheduling scripts to run automatically (e.g., daily backups).
*   **Basic Python:** While Bash is great for system tasks, Python is often used for more complex automation (e.g., interacting with APIs).

## 🛠️ Tools to Explore
*   **Shell:** Bash, Zsh
*   **Text Editors:** Vim, Nano
*   **Version Control for Scripts:** Git

## 🎯 Actionable Goals (How to Practice)

1.  **Disk Space Monitor:** Write a Bash script that checks the disk usage of the `/` partition. If it exceeds 85%, have the script output a warning to a log file and send an email (using `mailx` or a webhook).
2.  **Automated Backup:** Create a Cron job that tars (compresses) a specific directory every night at 2 AM and moves the archive to a different folder, deleting backups older than 7 days.
3.  **User Creation:** Write a Python script that reads a CSV file of employee names and automatically creates Linux user accounts for them.