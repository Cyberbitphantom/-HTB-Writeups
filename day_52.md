DAY 52 – RDP AND WINDOWS ENUMERATION

Objective:
Understand Remote Desktop Protocol (RDP), connect to Windows from Kali Linux, and perform basic Windows enumeration.

1. RDP (Remote Desktop Protocol)
- RDP allows users to remotely access and control a Windows desktop.
- Default TCP port: 3389.
- Kali Linux can connect using FreeRDP.

2. Tools Used
- Nmap: Identify open ports and services.
- xfreerdp: Connect to Windows remotely.
- ping: Check network connectivity.

3. Commands Practiced

Check connectivity:
ping -c 4 TARGET_IP

Scan RDP:
nmap -sV -p 3389 TARGET_IP

Connect through RDP:
xfreerdp /v:TARGET_IP /u:USERNAME

Connect with a password:
xfreerdp /u:USERNAME /p:PASSWORD /cert:ignore /v:TARGET_IP

4. Windows Enumeration

hostname
- Displays the computer name.

whoami
- Displays the currently logged-in user.

systeminfo
- Displays operating system, hardware, network and system information.

whoami /priv
- Displays privileges assigned to the current account.

net user user
- Displays information about a Windows user account, including group membership.

5. Lab Findings
- Target IP: 10.112.167.37
- Operating System: Windows Server 2019 Standard Evaluation
- Architecture: 64-bit
- Hostname: WIN-QBA94KB3IOF
- Username: user
- RDP Port: 3389
- RDP Service: Microsoft Terminal Services
- Local Group: Users
- Account Type: Standard user

6. Important Concepts
- Authentication: Verifies who you are.
- Authorization: Determines what you can access.
- Privileges: Define operations your account can perform.
- NLA: Network Level Authentication.
- TLS Certificate: Helps verify the identity of the remote server.
- Privilege Escalation: Obtaining higher permissions by exploiting a security weakness.

Conclusion:
Successfully connected from Kali Linux to a Windows Server 2019 machine using FreeRDP. Identified RDP through Nmap and performed basic Windows enumeration. Confirmed that the authenticated account belongs to the standard Users group rather than Administrators.