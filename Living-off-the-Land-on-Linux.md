# Baseline Enumeration

##1. Current users, groups, and privleges

command: `id`

<img width="1259" height="70" alt="image" src="https://github.com/user-attachments/assets/fbf2000d-0be9-4348-8f70-713cae873132" />


What it does: Prints the current user's UID, primary GID, and all the supplementary group memberships in numeric and name form.

It reveals whether the account has sudo, wheel or docker group permissions which determines privledge escalation paths available without any exploijt.

[MITRE T1033 - System Owner/User Dsicovery](https://attack.mitre.org/techniques/T1033/)

## 2. Running processes

command: `ps aux`

<img width="1030" height="686" alt="image" src="https://github.com/user-attachments/assets/ab5515f1-f816-4105-8cd6-feadfc0e23fe" />

What it does: Lists every running processes on the system with owner, PID, CPI/memory usage, and the full command line arguments used to start it.

It reveals credentials passed on the command line, custom application paths, monitorng/EDR agents, and service account names that can be targeted for lateral movement.

[MITRE: T1057 - Process Discovery](https://attack.mitre.org/techniques/T1057/)

## 3. Open network sockets and connections

Command: `ss -tilpn`

<img width="1246" height="137" alt="image" src="https://github.com/user-attachments/assets/0baaabe7-d318-40ec-9d91-e87fc5a2c2b5" />


What it does: Lists all listening and established TCP or UDP sockets with their local or remote address:port and the owning process name.

It teveals which services accept network connections, wheter ports aare exposed to the network or only localhost and any active outbound connections thaty may indicate C2 activity.

[MITRE: T1049 - System Network Connections Discovery](https://attack.mitre.org/techniques/T1049/)

## 4. Running services

command: `systemctl list-units --type=sservice --state=running`

<img width="960" height="473" alt="image" src="https://github.com/user-attachments/assets/8faade1b-f696-4b09-b3a6-b88be8e0164c" />


What it does: Lists evert systemd service unit that is currently active and running

This reveals the full software stack running on the host, like web servers, databases, backup agents, and monitoring tools. Each of these has a potential attack surface

[MITRE: T1007 - System Service Discovery](https://safeguard.sh/resources/blog/mitre-attack-t1007-system-service-discovery)



## 5. All Local users 

Command: `cat /etc/passwd`

<img width="522" height="331" alt="image" src="https://github.com/user-attachments/assets/73b59f43-e8f4-4f41-b38d-7d889624f893" />

What it reveals: The output reveals to the attacker records per account, so accounts with UID 0 beyond root are red flags. There are also accounts whose shell field is `/bin/bash` or `/bin/sh` which are interactive, but accounts that are `/sbin/nologin` or `/bin/false` are service accounts that can not be directory logged into. The Home Directory paths can tell attackers where sensitive data is stored, such as SSH keys, configurations, and history files.

[MITRE ATT&CK: T1087.001](https://attack.mitre.org/techniques/T1087/)



## 6. All Local groups

Command `cat /etc/group` 

<img width="532" height="556" alt="image" src="https://github.com/user-attachments/assets/765693d6-3eee-48c3-9639-9cee99bc5d40" />


What it reveals: `/etc/group` maps the group names to GIDs and their member usernames. An attacker is able to cross reference all the information her with `/etc/passwd` 
