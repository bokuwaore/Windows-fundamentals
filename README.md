# Windows-fundamentals
How to use windows past an average user
 ### [THM Room](https://tryhackme.com/room/windowsfundamentals1xbx)



<br />


<h2>Utilities Used</h2>

- <b>TryHackMe</b> 

<h2>Windows Fundamentals Part 1</h2>

Windows 11 has home and pro version. in the pro version you can do the Bitlocker Drive encription which encrypes your system drives, removable drives, and individual files

File system used in modern version of windows is New Technology File System. Before NTFS, it was FAT16/FAT32 (File Allocation Table) and HPFS (high Performance File system)

NTFS can automatically repair folders or files on disk using log information NTFS has limitations
- Supports files larger thatn 4GB
- permissions on folders and files/compression
- encryption (encryption file system)

  you can chek file system on windows by right clicking into properties on drive you are operating on called (C:\)

  NTFS Volumes lets you give full control, modify, read/execute, list folder contents, and write

  <img width="862" height="429" alt="image" src="https://github.com/user-attachments/assets/c376f38f-6387-4857-801a-9c09f918aed3" />

viewing permissionns on a folder:
- right click file or folder you want to check for permission
- go to properties
- click security tabe
- click group or user names

  Alternate Data Streams is a file attribute to windows

  Windows OS is found in C:\Windows and enviroment variable to the directory is %windir%

  System32 holds inmportant files that are critical for OS (deleting or altering files here can make windows break)

  Admin can make changes to system like add/delete users, modify groups and settings

  Standard can only mkae changes in files that the user made

  the commande lusrmgr.msc lets you see local user and group management descriptions

  User Account control promts a user with elevated permissions to confirm they are able to run those commands

in the control panel if you click programs then features it tells you who installed app, publisher and version of app

control panel give you more complex settings and actions

Task Manager provides info about application and what is currently running on system. Also shows CPU and RAM usage (ctrl + shift + esc gives shortcute to task manager)

Room Completion:
<img width="844" height="245" alt="image" src="https://github.com/user-attachments/assets/8638d2b4-fcb6-4afe-9016-f84c36d36738" />

<h1>Windows Fundamentals 2</h1>

**System Configuration**
used for advanced t/s and used for startup issues (need admin)
- General tab lets selection of devices and services for windows to load upon boot (Normal, Diag, Selective)
- Service lists all services configured for the system regardless of running or stopped
- startup lets you open task manager to manage startup items (press win + r or shell:startup)
  
View advanced system setting opens system properties
it lets you use extra virtual memory when physical RAM becomes full and making computer crash
You can create a crash dump to prevent Blue Screen of death and helps analysts understand what went wrong during the crash

msinfo32 lets you see the internals of your system

psshutdown lists system internals as the manufacturer
C:\Windows\System32\control.exe /name Microsoft.Troubleshooting is for t/s
control.exe opens control panel

**Computer Management**
- Task scheduler lets the omputer run tasks automatically like apps, scripts at any time
- Event viewer shows what events happened on the computer
  <img width="863" height="418" alt="image" src="https://github.com/user-attachments/assets/c1235041-e01f-4e6a-8387-fd1eed5eaf4e" />
  <img width="859" height="292" alt="image" src="https://github.com/user-attachments/assets/db90e3f0-f126-4b09-a118-21cd7b5b29a6" />

**System Information**

msinfo32 gathers info about your computer and displays a view of hardware, sys components, and software enviroments
Enviroment variables store data used by the OS and other programs

**Resource Monitor**

resmon desplayes CPU, memory, disk, and network usage info

**Command Prompt**
- hostname shows output of computer name
- whoami shows name of logged in user
- ipconfig shows net address setting for computer
- /? is like man for windows (ipconfig /?)
- cls clears command prompt screen
- netstat display protocal of stats and ucrrenct TCP/IP net connections
- to see man for net, you have to input net help
- ipconfig/all shows detailed information

 **Registery Editor**
  central hierarchal database used to store necessary info for one or more user, apps, and hardware on the system (regedt32.exe)
![Uploading image.png…]()







