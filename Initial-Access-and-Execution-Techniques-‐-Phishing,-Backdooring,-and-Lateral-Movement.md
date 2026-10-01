# Task 1: Macro Creation and Delivery

After installing Microsoft Word on the Windows 10 VM, open Word.


## Making a RAT

Generating the payload through the Kali Attack VM.

<img width="875" height="208" alt="image" src="https://github.com/user-attachments/assets/3721ea4a-3bcd-432f-82da-a73554ed6872" />

Host it as usual with 

`python3 -m http.server 80` On another terminal.

<img width="650" height="196" alt="image" src="https://github.com/user-attachments/assets/8d71c5c1-eb70-452e-b4ca-c35356f81b8c" />


Set up a session with msf.

<img width="715" height="209" alt="image" src="https://github.com/user-attachments/assets/ae8240e3-3c2c-48f5-be17-c474223b2aa5" />







Navigate to View -> Macros -> View Macros

Enter "AutoOpen" as the Macro name and click create.

<img width="452" height="382" alt="image" src="https://github.com/user-attachments/assets/6d95faa2-2163-4e04-90f4-4c31d0d06221" />


Within VBA editor, you will be met with the default content. Paste the macro code provided within the assignment document.

Replace the line bolded within the document with your IP and port in use.


<img width="1032" height="677" alt="image" src="https://github.com/user-attachments/assets/285b965d-15e6-4dcc-8b14-0f8453c2cc19" />



After pasting the code, press the green "run" button shown in the picture. Once successful, a meterpreter session will start.


<img width="825" height="285" alt="image" src="https://github.com/user-attachments/assets/f3d787b6-8d68-4691-8585-f04fe48316d6" />


This is a successful session. You can use `getuid` or `sysinfo` for confirmation.





## How the macro achieves code execution

The macro can be executed by absuing the Word's ability to run VBA automatically when a document is open. When the document opens and macros are eanbled, Word looks for a subroutine named `AutoOpen` and executes it without any more interactions. While the document itself is no exploit, it can weaponize trusted and already built-in Windows scripting component to run a second stafe payload. 

## MITRE ATT&CK Technique IDs

* T1566: Phishing 
* T1294.002: User Execution: Malicious File
* T1105: Ingress Tool Transfer


Questions

#1: Why is the "AutoOpen" macro name significant?

AutoOpen is a reserved macro name in Microsoft Word. Word automatically executes any macro named `AutoOpen` the moment a document is opened, with no menu required for the user. 


#2: What defensive measures can organizations implement to block macro-based attacks?

* Disable macros by default

System administrators can configure office with GPO, (Group Policy Object)to disable all macros.

*  Only Allow Signed macros

Require that macros be digitally signed by a trusted publisher, and block all unsigned macros. Unsigned macros can be flagged by Antivirus.


[Video](https://drive.google.com/drive/folders/1AJExhnh_IC-HJW8YXMXrO6Fn7hy33qSI?dmr=1&ec=wgc-drive-%5Bmodule%5D-goto)

# Backdoor an Executable



## Lab setup

Download PuTTY to use to backdoor.

<img width="686" height="277" alt="image" src="https://github.com/user-attachments/assets/2150e904-3bc9-4c86-948f-d19a8dcdb342" />


Start `sudo systemctl start ssh`. This is so you can prove backdoored PuTTY still connects later.



Build the backdoored exe with msfvenom. The -x flag sets the template, and -k keeps the original app working

<img width="1189" height="72" alt="image" src="https://github.com/user-attachments/assets/405602a4-e96d-4f1f-ac72-721990b240c4" />

<img width="1125" height="137" alt="image" src="https://github.com/user-attachments/assets/7f2a8bf7-771e-4489-9093-4149fc67b06f" />

It will confirm saying that it was saved.

Host it as usual on the web server on port 80.

<img width="702" height="97" alt="image" src="https://github.com/user-attachments/assets/3d8c73a3-6889-4e17-86b8-b358e5b3524a" />




When you go onto your Windows 10 VM, navigate to 10.0.17.67:80/putty_backdoored.exe. It will give you a download, just double click it to have it downloaded.


<img width="892" height="232" alt="image" src="https://github.com/user-attachments/assets/df0cbde9-fe2d-44e0-8a8b-bcde1b9eb6fb" />

Once double clicked, a pop up is likely going to ask if you are sure you want to run the file. Choose yes

<img width="463" height="341" alt="image" src="https://github.com/user-attachments/assets/73030f29-2447-4a0e-ace8-54592ec93c1c" />



<img width="482" height="451" alt="image" src="https://github.com/user-attachments/assets/fb821ad1-5d6f-45ed-879c-246ae163ec1c" />

You will get a normal PuTTY menu. To prove it works normally, you can SSH into the kali server using port 22.

<img width="499" height="454" alt="image" src="https://github.com/user-attachments/assets/069d65a5-ab80-4111-90f0-8d2c36d5f39b" />



Use PuTTY as normal within the victim Windows 10 to show that it is working as normal.

<img width="637" height="387" alt="image" src="https://github.com/user-attachments/assets/89b6aebb-09e8-4641-81a7-8b735553fc72" />

[Video](https://drive.google.com/drive/folders/1AJExhnh_IC-HJW8YXMXrO6Fn7hy33qSI?dmr=1&ec=wgc-drive-%5Bmodule%5D-goto)


# Credential-Based Lateral Movement with PSExec


Configure the Windows 10 VM to allow PSExec by adding the required registry key

```
REG ADD HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\system /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f
```

Disable **all** Windows Firewall on the Windows 10 VM.


Go to Kali, and set up an msf exploit with psexec this time. 

<img width="748" height="304" alt="image" src="https://github.com/user-attachments/assets/21c80f57-c2ff-4369-be40-6b239bf95652" />


This is what your payload should look like. Double check if everything was input correctly with `show options`


<img width="1022" height="649" alt="image" src="https://github.com/user-attachments/assets/098aee4a-bed1-4538-aebe-48e2c9c7ca29" />


Once you hit run, it will look a little different.

<img width="1036" height="250" alt="image" src="https://github.com/user-attachments/assets/15aa3736-3272-47bc-85fd-0cdb2ebbd30d" />


Confirmation with common commands

<img width="766" height="489" alt="image" src="https://github.com/user-attachments/assets/6368640c-42b0-4ff2-8254-b379a6c55ade" />


<img width="1061" height="673" alt="image" src="https://github.com/user-attachments/assets/85e419ea-65af-49a3-9f41-d681f3975db2" />

<img width="1127" height="675" alt="image" src="https://github.com/user-attachments/assets/e354d369-9314-4d10-9dfd-d86780c9c69b" />


## 5 enumeration commands of my choice

<img width="859" height="637" alt="image" src="https://github.com/user-attachments/assets/9da78a83-41e3-436b-a6dc-5615aebc1060" />


<img width="822" height="435" alt="image" src="https://github.com/user-attachments/assets/5ca2c041-9418-43e4-b2ad-f8b3a9ba9e69" />


<img width="804" height="99" alt="image" src="https://github.com/user-attachments/assets/3b9adbd5-acfe-4cb1-8f0b-3c82490554ec" />



<img width="279" height="49" alt="image" src="https://github.com/user-attachments/assets/a194558d-74d5-40ef-aade-81a4d375ca3c" />


<img width="450" height="66" alt="image" src="https://github.com/user-attachments/assets/677676cd-6158-49d6-9e4c-dc435b7d7eaa" />



## Explanation of PSExec and how it achieves lateral movement.


The PSExec module authenticates to the target system over SMB using stolen credentials. Once it is authenticated it uploads a service binary to the Admin share, which creates a Windows service pointing to that binary and starts it. Windows services run as NT AUTHORITY\SYSTEM by default, which is why the session had the highest possible privledge level on the Windows machine. The reverse_https technique blends in with normal HTTPS web traffic which is why it makes detection harder.

MITRE ATT&CK Techniques

* T1021.002 - Remote Services: SMB/Windows Admin Shares

* T1078 - Valid accounts

* T1071.001 Application Layer Protocol: Web Protocols

## Questions

1. Why use reverse_https instead of reverse_tcp?

HTTPS traffic blends with normal web browsing, is encrypted which prevents payload inspections, and avoids the more well known Meterpreter TCP signatures that are usually flags. HTTPS callbacks survive longer in monitored environments


2. Why is using a non default port important?

The port 4444 is Metasploit's default and is explicitly signature in almost all firewall ruleset. A port such as 8443 is not default and avoid the detection rules and blends in which expected traffic, as 8443 is a common HTTPS alternate port. 

3. Which enumeration command revealed the most valuable information for lateral movement?

`hashdump` revealed the moist information for lateral movement. The hashes it showed can be used in the pass=-the-hash attacks against other systems on the network without making it harder for the attacker. 


4. How does getuid confirm the stolen credential attack was successful?

`getuid` returned `NT AUTHORITY\SYSTEM` confirms the attack was successful. Although the output showed system instead of champuser, this is PSExec behavior. It authenticates over SMB using the stolen credentials, then deploys a service than runs as system.


[Video](https://drive.google.com/drive/folders/1AJExhnh_IC-HJW8YXMXrO6Fn7hy33qSI?dmr=1&ec=wgc-drive-%5Bmodule%5D-goto)

# RDP as Initial Access


Head to Windows VM to turn on RDP.

Press Win + R for run, and type `sysdm.cpl` and enter. You will be met with this screen.

<img width="425" height="483" alt="image" src="https://github.com/user-attachments/assets/6183c955-6b24-4a1d-b56d-7f949a9a80bd" />


Head to the remote tab.

Hit "Allow remote connections to this computer"

<img width="428" height="484" alt="image" src="https://github.com/user-attachments/assets/53d11cc2-b65a-4a9c-9e3c-d90ecddd63a8" />



Then hit Apply -> Okay.

Check if port 3389 is listening on port 3389.

<img width="573" height="100" alt="image" src="https://github.com/user-attachments/assets/b55c06c9-00ea-4b6d-8b7e-eafad866b3e6" />


Download remmina through the Kali terminal

Open Remmina with just `remmina`

Once open, you'll be met with a new terminal. Press on the + Sign.

<img width="1246" height="674" alt="image" src="https://github.com/user-attachments/assets/3a70b351-d4c4-4063-9317-7f7932d1caf2" />



Use the IP and credentials to remote into the Windows VM

<img width="771" height="426" alt="image" src="https://github.com/user-attachments/assets/ab620363-7260-42e2-a5de-204d9f590220" />


Continue to "connect". Now you will be in the Windows VM successfully. 

<img width="1238" height="750" alt="image" src="https://github.com/user-attachments/assets/ec5ca9d1-e18c-4e31-a232-7f0e086b3ca3" />





## How RDP is used for initial access and lateral movement

RDP gives full access to a remote Windows system. Threat actors can use RDP in different ways. For initial access, they can obtain credentials through phishing, credential dumps, and brute force and then authenticate over port 3389 from the internet. Groups such as Scattered Spider have used this technique. For lateral movement, attackers who already have a foothold use harvested internal credentials to RDP between machines inside the network, and move towards higher priority targets. 

MITRE ATT&CK Techniques

* T1021.001  Remote Services: RDP

* T1078 - Valid accounts

* T1133 External Remote services

Questions to answer

1. How does RDP session differ from a MeterPreter session in terms of attacker capabilities?

* RDP gives a full desktop, and the attacker can see and interact with the computer fully as if they are actually there. They can open anything deemed as useful. Meterpreter is a command interface, that can process inject, hashdump, and pivot- but does not have graphical interface. RDP can be used better for situational awareness and manual interaction while Meterpreter is better for more "sneaky" and scripted attacks.


2. Why is RDP a preferred method for attackers who want to interact with a graphical environment?

RDP gives the attackers full interactive desktop which is the same what a real user sees. They can use this to access different applications with web portals, database management tools, and more. You can also grab credentials if they are stored within a password manager like Google's ability to remember passwords.

3. What network monitoring indicators would suggest unauthorized RDP access?

One of them would be if a user that usually would not use RDP, like an insider IP, a sales person for example, be using RDP sessions would likely be flagged. Also RDP sessions outside of business hours would likely be flagged and investigated as well. Multiple failed attempts that could be followed with a successful login can be brute force, which would also be flagged.


4. How can organizations restrict RDP access to reduce the attack surface?

Disabling RDP on systems that do not need it would be a big way to avoid attacks like this. They can also restrict access with firewall rules so only specific trusted IPs (like a system administrator) would be able to RDP into other work stations. 

[Video](https://drive.google.com/drive/folders/1AJExhnh_IC-HJW8YXMXrO6Fn7hy33qSI?dmr=1&ec=wgc-drive-%5Bmodule%5D-goto)