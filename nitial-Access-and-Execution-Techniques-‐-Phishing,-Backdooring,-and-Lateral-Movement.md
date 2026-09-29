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
