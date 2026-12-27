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
- **top (or htop, but requires installation)** - monitor CPU usage, memory, and swap usage in real time. Also views and manages processes interactively; sorts, filters, and searches processes;  displays process hierarchy; contrary to top, htop also supports keyboard and mouse interactions.
- **kill** - typically terminate, but also pause, resume or other actions processes based on ProcessIDs. (kill -9: force quit process; kill -19: pause process; kill -18: resume process)
- **ss (with parameter -tulpn)** - ss means socket statistics. It shows detailed information about network statistics, like: state, amount of data queued for receiving or sending, ip address and port, protocol type (TCP or UDP). Parameter -tulpn shows listening TCP and UDP sockets with numeric address and port and process information.


Launch local python server with
```
python3 -m http.server 8000
```
then find PID with
```
ps aux | grep python
```
and then find what port does it utilize with
```
ss -tulpn
```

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
-  **cd** - change directory. Used to get into file directory.
-  **ls** - lists all files and directories. **ls -la** shows all hidden files and directories with permissions, owner, size, and modification time.
-  **pwd** - shows full path of the current working directory. i.e. /home/shital/logs/
-  **cp** - copies files. It may overwrite files, copy to a new file, and copy to a directory. It can also copy directory to a directory, but needs to be used with parameter -r.
-  **rm** - deletes file permanently from the directory. It can be also used to delete directory (use -r)
-  **mkdir** - means make directory. Creates one or several directories.
-  **cat** - used to read and write to a file. To write use cat > file.
-  **less** - view contents of a file but one page at a time with scroll. Shortcuts: Space to a next page, b to previous, q to quit. Can be used to search specific contents using /pattern.


Must know commands for analytics:

- **grep** - used to search specific words, phrases, or patterns inside text files. grep [options] pattern [files]
- **awk and cut** - awk used to scan and process text. It is better than cat or less because it can select lines, print chosen columns, calculate totals, or reshape data. For example, ```awk '{print $1, $3}' file.txt ``` prints the first and third fields from each line.

 cut is used to extract specific parts of each line from a file. Must be used with parameters, otherwise error. -b is byte (cut -b 1,2,3
 file.txt: extracts first three bytes from the start of each line). -c is specific characters (cut -c 2,3,5 file.txt) will extract 2nd, 3rd, and
 5th characters from the start of each line.
- **|** - sends output of one command into another (ls -l | less) will show output of ls -l one page at a time. Can be chained more than 1 time.
- **find** - shows path of a file or directory based on a name, type, size, date or other conditions. find [path] [options] [expression]

    * Path: Where to start searching (e.g., ~/Documents).
    * Options: Refine your search (e.g., -type for files/directories).
    * Expression: Criteria like filenames or sizes.








## Wazuh 

To check first alert, one can do this:
```
sudo ls /root
``` 
this will trigger a sudo attempt. Input wrong password and then press Ctrl + C to cancel. In wazuh dashboard go to Threat Hunting, click Events tab, and failed attempt can be seen there.


# Wazuh Fundamentals:
1. **SIEM Architecture**:
   
   * Wazuh Manager - brain (core) of the system. Analyzes data from the agents and compare them with the rules and gives threats levels.
   * Wazuh Indexer - indexes all of the events and lets user to search them all.
   * Wazuh Dashboard - web-interface that lets user to analyze events and control agents.
Data goes like this: Agent -> Wazuh Manager -> Wazuh Indexer -> Wazuh Dashboard.

2. **Agents**:
   
Agent is software that is installed on a system to read system logs, look for change in important files, search for vulnerabilities and send them to Wazuh Manager.

3. **Security Events**:
   
It is something that happened in the system and gets recorded. For example, successful or not SSH entry, sudo command, creation of file or directory in /etc, etc.

4. **Alerts**:
   
Alert is a signal that happens when an event gets matched with any of rules. Alerts in Wazuh have levels. They are:
* 3 - 5: informational (sudo command or user entry)
* 7 - 10: suspicious activity (edit in system file, multiple failed SSH entries)
* 12 - 15: critical threats (brute-force attack, attempt to give permissions, malware)
 Wazuh also gives alerts to techniques and strategies MITRE ATT&CK (e.g. T1110 - brute-force attack).
