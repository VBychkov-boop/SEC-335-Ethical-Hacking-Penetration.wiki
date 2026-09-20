Study Guide

# What is Enumeration?

Enumeration s the phase where aqn attacker maps out a compromised host. Before exfiltrating data, you need to know what is on the target. Things like running processes, network connections, user accounts, group memberships, firewall rules and system configurations are all things taken into consideration when planning out an attack. This information tells you what data is worth stealing, and how to move laterally or how to enumerate privilege's - if that is their goal.

Attackers use LOLBins for enumeration because these binaries are already on the system and signed by Microsoft. Running net user or tasklist does not trigger antivirus or defender the same way uploading nmap.exe would. 

**The main goal is to look like normal system activity while  gathering intelligence.**


# Exfiltration

Exfiltration is the unauthorized transfer of data from a target network to an attacker controlled system. Once yoiu have collected and staged data, you need to move it off the target without triggering alerts.


Common exfiltration methods include

* **File transfer over C2 channels**: Using Meterpreter's download command or similar tools to pull files through an established command and control connection.

* **Standard protocols:** Transferring data over HTTP, HTTPS, FTP or SMB, which may blend with legitimate traffic.

* **Non-standard protocols:** Hiding in data in protocols not typically used for file transfer, such aqs ICMP (ping), DNS queries or SMPTP (email.).

Non standard exfiltration is harder to detect because network monitoring tools often allow these protocols through firewalls. A ping packet can carry a few bytes of data. A DNS query can encode data in subdomain labels. An email can attach a file. Defenders must inspect payload content, not just protocol headers, to catch these techniques,


# Compression

Before exfiltration, attackers compress collected files to reduce transfer size and bindle multiple files into a single archive. Password-protected archives add a later of protection: even if intercepted, the archive contents remain encrypted.

Windows provides several native compression tools-

* makecab: creates a .cab files, used by WIndows Update and installer packages.

* PowerShell Compress-ArchiveL Creates a .zip using .NET compression

Third party tools, such as 7-Zip and tar offer addiontal format support and password protection.


# Lab Enviornment Setup

Download the command-line version of 7-Zip to your Windows VM

Use the native Windows version of the tar command 

Read the documentation for PowerShell's Compress-Archive cmdlet

Read how to use makecab to create compressed files

Read how to decompress each of the compressed file types you create

# Lab Start

## Task 1: Enumeration (30 points)


I had made a .bat file for my script, as I feel it is easier than Powershell scripting.

<img width="836" height="629" alt="image" src="https://github.com/user-attachments/assets/09808619-83b4-4696-88b6-9d27ea131ba5" />

This is my script.
