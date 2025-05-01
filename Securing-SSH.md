Remote root login is a major security risk. I edited the /etc/ssh/sshd_config file and set PermitRootLogin no, then restarted the sshd service. I tested from a Windows machine using SSH (via PowerShell) and confirmed the root user could no longer log in. The log showed the failed attempt. Root’s UID is 0, and the SSH daemon blocks remote access for this UID when PermitRootLogin is set to no.

Steps Taken:

sudo nano /etc/ssh/sshd_config

Set PermitRootLogin no

sudo systemctl restart sshd

Tested login attempt from PowerShell on Windows

Verified denial in /var/log/secure

Found root UID with id root