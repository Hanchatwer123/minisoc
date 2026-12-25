# MiniSOC
This is my practice of installing, setting up, and installing Wazuh on Ubuntu to achieve mini SOC. I installed Ubuntu Server due to ARM MacOS M4 processor specifics.

## Linux fundamentals:
# Linux Filesystem:
- /etc - configuration files. In this folder lies SSH keys (/etc/ssh/sshd_config), user lists (/etc/passwd/), and password hashes (/etc/shadow).
- /var/log - main folder needed for SIEM. In this folder lies system logs and authorization history.
- /bin, /sbin, /usr/bin - Utility files. Might be swapped by adversaries to hide their attacks.
- /tmp - temporary folder that any user can write to. Used by adversaries to launch malicious files from this folder.

# Users and permissions:
- **whoami** outputs current user's username. If inputted by root user, outputs root.
- **id** shows UserID, GroupID, and all group memberships of the current user. Used for quick identity checks. (its not the name of the user, but the UID, GID that give permissions). So UID, GID 0 are all root and have all permissions. WHereas, UID 1000+ don't have all of the permissions.
- **useradd** creates new users with the capability of setting the UID, GID, and all other permissions.
- **sudo** means superuser do or basically execute commands with administrative privileges in Linux. sudo -l shows what users are allowed or forbidden to run the sudo command.
- **passwd** sets or resets password for the account. Usually user can change only its own password, whereas root can change any user's password.
- **chmod** means change mode and used to change file or directory permissions to read, write and execute. It's basically rwx, but in digital form. chmod 755 means everyone can run, but only owner can edit. (rwx r-x r-x). chmod 600 means owner can only run and write, others cannot do anything (rw- --- ---).
- **chown** means change owner. It lets change ownership of the directory or files. chown new_owner file.

 Wazuh generates alert when trying to read /etc/shadow due to other users (not in group or not owner) not having the permission to do anything with the directory. (---, no read, write or execute). New user addition also lets to set the user's permissions which may be exploited. That's why it also causes alert in Wazuh.


# Processes:
- **ps (ps aux)** - display information about current processes. It shows ProcessIDs, process ownership, CPU usage, memory consumption, and filter processes. ps aux gives more detailed information, like: CPU usage, memory usage, process owner, start time, command name.


# System logs:
SIEM analyses system logs. Wazuh will read and send files to the Ubuntu server.

- /var/log/auth.log - All SSH entries, sudo usage, and user addition are all written to this file.
- /var/log/syslog - general system events.
- journalctl - utility to check and read log files.

Input this line in terminal:
```
tail -f /var/log/auth.log 
```

In the new terminal window execute sudo and input wrong password. Previous terminal will show logs in live. This is stepping stone to detect and alert suspicious activities in Wazuh.

# Basic Bash commands:

