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

  
