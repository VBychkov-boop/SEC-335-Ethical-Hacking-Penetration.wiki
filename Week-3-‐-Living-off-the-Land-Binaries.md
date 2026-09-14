# Living Off the Land

- Living off the Land binaries are real Windows executables that threat actors use to carry attacks. Because these binaries ship with Windows and are signed by Microsoft, they blend in with normal system activity and often bypass application allow listing rules and antivirus detection.

State-sponsored threat groups, including Volt Typhoon (PRC-linked), have used LOLBin techniques to compromise and maintain persistent access to US critical infrastructure networks. The Australians Cyber Security Centre 9ACSC) and the National Security Agency (NSA) jointly published advisories documenting these techniques. 

# Lab Environment Setup

Use Windows 10 VM. Need standard user and admin access. No special software installation is required. All LOLBins used within assignment are native Windows binares.

# Task 1: LOLBin Identification and Documentation


| Binary (Path)  | Legitimate Purpose | Abuse Method | Mitre Att&ck ID | Advisory Reference
| ------------- | ------------- |
| wmic.exe C:\Windows\System32\wbem\wmic.exe  | Command-line front end for Windows Management Instrumentatio (WMI) queries and manages local/remote system config, hardware and processes  | A| | 
| Content Cell  | Content Cell  |