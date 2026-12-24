\# AWS EC2 SSH Client Troubleshooting



\## 1. Objective



Establish an SSH connection from a Windows machine to an

AWS EC2 Linux instance and troubleshoot connectivity and

authentication issues.



\## 2. Environment



\- Cloud Provider: AWS

\- Operating System: Amazon Linux 2023

\- Local Machine: Windows 11

\- SSH Client: Windows OpenSSH

\- Protocol: SSH

\- Port: 22



\## 3. Issues Encountered



\- Network connection timed out

\- Identity file not accessible

\- chmod command not recognized

\- Invalid private key format

\- Permission denied



\## 4. Resolution



\- Added an inbound SSH rule for TCP port 22.

\- Restricted SSH access to my public IP.

\- Verified the private key filename.

\- Used an OpenSSH-compatible private key.

\- Configured private key permissions using icacls.



\## 5. Validation



Successfully connected to the EC2 instance and executed

the following command.



```bash

df -h

```



Root filesystem utilization was 6%.



\## 6. Key Learnings



\- AWS Security Groups

\- SSH Authentication

\- PEM and PPK file formats

\- Windows File Permissions

\- Linux Disk Monitoring



\## 7. Status



Resolved

