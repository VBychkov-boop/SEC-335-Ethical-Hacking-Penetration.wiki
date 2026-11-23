# Baseline Enumeration

## 1. Current users, groups, and privleges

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


What it reveals: `/etc/group` maps the group names to GIDs and their member usernames. An attacker is able to cross reference all the information with `/etc/passwd` in order to build a better picture of all account privileges.

MITRE ATT&CK: T1069.001 Permission Groups Discovery: Local Groups


## 7. Users in sudo Group

Command:
```
grep -E "^sudo|^wheel|^admin" /etc/group
getent group sudo
```

<img width="467" height="147" alt="image" src="https://github.com/user-attachments/assets/e197791c-4966-48d1-93e6-e604786e6e9c" />


What this reveals: This reveals every account that has the potential to reach root via sudo. An attacker can target these account specifically for credential stuffing attacks, and compromising any of them can give full access to the system. 

MITRE ATT&CK: T1068.001 Permission Groups Discovery: Local groups


## 8. Network configuration

Command: `ip addr show; ip route show; cat /etc/resolv.conf; cat /etc/hosts`

<img width="895" height="343" alt="image" src="https://github.com/user-attachments/assets/05f78e1f-850c-4195-9337-8d998f26f213" />


What this reveals: This output reveals all interface and their IP addresses. This also includes secondary IPs that could reach isolated network segments. It also exposes the routing table. `etf/resolv.conf` exposes the internal DNS  servers, which can be targetable and reveal the internal domain name. This also reveals hostnames that do not appear in public DNS.

MITRE ATT&CK: T1016 (System Network Configuration Discovery)

## 9. Firewall Policies

Command:


What this reveaks: Firewall rules tells an attacker what traffic is allowed or blocked. An empty INPUT chain means no host based firewall is enforced and all ports are reachable. Ruleths at allow inbound traffic only from a specific management IP reveal the management infrastructure. Outbound rules, or lack thereof, confirm wether a reverse-shell C2 callback will be blocked. 

MITRE ATT&CK: T1518.001 - Software Discovery: Security Software discovery

## 10. ARP Table

Command: `arp -n`


<img width="797" height="146" alt="image" src="https://github.com/user-attachments/assets/d0acf14d-bbd1-4d99-a8c0-953cdc7c2ca2" />


What it reveals: The ARP cache lists any recently communicated hosts, such as IP addresses, MAC addresses, and interface. This would be able to give attackers a decent map of live hosts withing sending any packets, as the cache was already populated by normal traffic.


## 11. SMB Sessions

Command:

```
smbstatus
ps aux | grep -iE "smb|nmb|winbind"
ss -tnp | grep -E ":139|:445"
```

Screenshot:


What this reveals: `smbstatus` , if Samba is running, shows active SMB sessions including the remote client IP, username, which shares are currently open. This directly exposes credential usage patterns, which users access which shares. Ports 139/445 in the `ss` output confirms whether an SMB service is listening. In the case that it is, the host may be exploitable via EternalBlue or misconfiugred shares. An active session to another host reveals credentials that could be reuseable. 

[MITE ATT&CK: T1049L System Network Connections Discovery and T1021.002 Remote Services: SMB/Windows Admin Shares](https://attack.mitre.org/techniques/T1021/002/) 

## 12. System Information

Command: ` uname -a; hostnamectl; cat /etc/os-release; lscpu; free -h`

Screenshot; 

What this reveals: `uname -a` provides the kernel version and build date, which attackers are able to cross references the build against any known and documented vulnerabilities to find any local privilege escalation exploits. `hostnamectl` and `/etc/os-release` reveal the exact distribution, version and variant and can narrow down known exploits. `lscpu` shows the architecture to select shellcode that fits. `free -h` shows available memory which can give the attacker more information about how large any payloads should be.

[MITRE ATT&CK: T1082: System Information Discovery] (https://attack.mitre.org/techniques/T1082/)

# Task 1  Threat Actor Tradecraft (Commands 13-32)

## 13. Sudo Privileges / NOPASSWD Entires

Command:

```
sudo -l 
cat /etc/sudoers 2>/dev/null
cat /etc/sudoers.d/* 2>/dev/null
```

<img width="1038" height="390" alt="image" src="https://github.com/user-attachments/assets/c6a6628a-6d87-4fb5-a875-8a5d4d624f3f" />


What this reveals: `sudo l` lists which commands the current user can run as root. the NOPASSWSD  entires are exploitable without knowint the root password.

[MITRE ATT*CK: 51548.003 Sudo & Sudo caching](https://attack.mitre.org/techniques/T1548/003/)


## 14. Logged in Users / Sessions / Login History

Command: `who; w; last -n 20; sudo last -n 20`

<img width="1072" height="189" alt="image" src="https://github.com/user-attachments/assets/a61f54cd-eb90-43b3-84dd-82ca388d22db" />

What it reveals: This reveals who is watching right now, and who has been here before. Active sessions reveal if an admin is logged in, which could be dangerous for an attacker. Login history reveals patterns, as to which ones are regularly used, at what time, etc. Source IPs in login recoreds map out wjere admins connect from. giving pivot targets outside the current machine.

[MITRE ATT&CK: T1033 System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)