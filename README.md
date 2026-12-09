# 19CS416-CS-Ex-3-Linux-Commands

### NAME: JAYASHREE J
### REGISTER NUMBER: 212225040145

**Linux** is an open-source operating system, and its kernel is the heart of the OS, facilitating communication between hardware and software. One of the key advantages of Linux is its customizability; developers can modify the Linux kernel to create their own tailored operating systems.

## Linux Commands

Linux commands are executed in the terminal, which is case-sensitive. This guide covers some basic and advanced commands used in Linux.

### 1. `ls` Command

The `ls` command is used to display a list of contents in a directory.

**Syntax:** 
```bash
ls
```

**Output:**
<img width="1417" height="202" alt="image" src="https://github.com/user-attachments/assets/84d5a577-e13f-49c8-9c74-81182f48ee60" />


### 2. `pwd` Command

The `pwd` command displays the location of the current working directory.

**Syntax:**
```bash
pwd
```

**Output:**
<img width="403" height="244" alt="image" src="https://github.com/user-attachments/assets/bd907d97-7e8f-4632-baa2-fb634e6a90d3" />


### 3. `mkdir` Command

The `mkdir` command is used to create a new directory.

**Syntax:**
```bash
mkdir <directory_name>
```

**Output:**
<img width="1528" height="295" alt="image" src="https://github.com/user-attachments/assets/c49fc4d3-a4d2-4d09-bb0f-d19be0c23187" />


### 4. `rmdir` Command

The `rmdir` command is used to delete a directory.

**Syntax:**
```bash
rmdir <directory_name>
```

**Output:**
<img width="831" height="224" alt="image" src="https://github.com/user-attachments/assets/760f2516-82df-4eea-8b79-c4a1d16421f0" />


### 5. `cd` Command

The `cd` command is used to change the current directory.

**Syntax:**
```bash
cd <directory_name>
```

**Output:**
<img width="542" height="184" alt="image" src="https://github.com/user-attachments/assets/3feb0537-c1f7-4849-b2b0-e0442962dd61" />


### 6. `cat` Command

The `cat` command is used to create, display, and concatenate files.

**Syntax:**
```bash
cat [OPTION]... [FILE]...
```

**Output:**
<img width="688" height="388" alt="image" src="https://github.com/user-attachments/assets/c41b0a5c-1a0a-4f93-8c2c-848989b53ae2" />


### 7. `cp` Command

The `cp` command is used to copy files or directories.

**Syntax:**
```bash
cp <source_file> <destination_file>
```

**Output:**
<img width="598" height="393" alt="image" src="https://github.com/user-attachments/assets/c2db9a24-ee24-4e0b-9f94-6ec6cabe1e6f" />


### 8. `gedit` Command

`gedit` is a general-purpose text editor used to create and edit text files.

**Syntax:**
```bash
gedit <file_name>
```

**Output:**
<img width="457" height="70" alt="image" src="https://github.com/user-attachments/assets/444d0a43-3935-4f03-9f20-1bb1b2112556" />


### 9. `su` Command

The `su` command provides administrative access to another user.

**Syntax:**
```bash
su <username>
```

**Output:**
<img width="469" height="178" alt="image" src="https://github.com/user-attachments/assets/961c18ef-462c-4f0a-aafd-eaa0598075b2" />


### 10. `mv` Command

The `mv` command is used to move a file or directory from one location to another.

**Syntax:**
```bash
mv <file_name> <directory_path>
```

**Output:**
<img width="646" height="568" alt="image" src="https://github.com/user-attachments/assets/609f975f-efd9-4b2e-994c-277b30d8cecf" />


### 11. `rename` Command

The `rename` command is used to rename files.

**Syntax:**
```bash
rename 's/old-name/new-name/' <files>
```

**Output:**
<img width="555" height="79" alt="image" src="https://github.com/user-attachments/assets/a46edc87-1022-4b78-bbbe-6880cf462fc9" />


### 12. `head` Command

The `head` command displays the first 10 lines of a file.

**Syntax:**
```bash
head <file_name>
```

**Output:**
<img width="672" height="449" alt="image" src="https://github.com/user-attachments/assets/7dd8a506-7135-4db7-9203-233fe40c9bfe" />


### 13. `tail` Command

The `tail` command displays the last 10 lines of a file.

**Syntax:**
```bash
tail <file_name>
```

**Output:**
<img width="726" height="454" alt="image" src="https://github.com/user-attachments/assets/5ba432a6-f0ea-4762-b9bb-db42414e607b" />


### 14. `id` Command

The `id` command displays the user ID (UID) and group ID (GID).

**Syntax:**
```bash
id
```

**Output:**
<img width="1912" height="232" alt="image" src="https://github.com/user-attachments/assets/4d168a25-f66d-4c06-a682-44dbdfcc1f50" />


### 15. `grep` Command

The `grep` command is used to search for a pattern within files.

**Syntax:**
```bash
command | grep <search_word>
```

**Output:**
<img width="969" height="231" alt="image" src="https://github.com/user-attachments/assets/b8b9da69-6cb7-4edc-93c7-756024486226" />


### 16. `tr` Command

The `tr` command is used to translate or delete characters.

**Syntax:**
```bash
command | tr <old> <new>
```

**Output:**
<img width="793" height="504" alt="image" src="https://github.com/user-attachments/assets/d216b305-806a-4982-93af-d04f202499f4" />


### 17. `chmod` Command

The `chmod` command is used to change the access mode (permissions) of a file.

**Syntax:**
```bash
chmod <options> <permissions> <file_name>
```

**Output:**
<img width="571" height="159" alt="image" src="https://github.com/user-attachments/assets/b9f7e92e-cbd4-48bc-9729-2163db2ed882" />


### 18. `tar` Command

The `tar` command is used to create or extract archive files.

**Syntax:**
```bash
tar [options] [archive-file] [files_to_archive]
```

**Output:**
<img width="736" height="135" alt="image" src="https://github.com/user-attachments/assets/77fc76e2-8aff-4882-8efa-0f2bb4c8f46c" />


### 19. `chown` Command

The `chown` command is used to change the ownership of a file.

**Syntax:**
```bash
chown <owner_name> <file_name>
```

**Output:**
<img width="628" height="181" alt="image" src="https://github.com/user-attachments/assets/b4d8be28-5a7e-4e08-a6da-e99f873c39db" />


### 20. `make` Command

The `make` command is used to build and maintain groups of programs.

**Syntax:**
```bash
make [-f makefile] [options] [targets]
```

**Output:**
<img width="1101" height="406" alt="image" src="https://github.com/user-attachments/assets/87970a1a-7fd0-4e36-907d-d8079768eebe" />


### 21. `ifconfig` Command

The `ifconfig` command is used to configure network interfaces.

**Syntax:**
```bash
ifconfig [options] [interface]
```

**Output:**
<img width="1576" height="625" alt="image" src="https://github.com/user-attachments/assets/0e595a31-b482-4bfd-942c-011eeca3a944" />


### 22. `chmod 777` Command

The `chmod 777` command gives read, write, and execute permissions to the owner, group, and others.

**Syntax:**
```bash
chmod 777 <file_name>
chmod -R 777 /path/to/file/or/folder
```

**Output:**
<img width="604" height="169" alt="image" src="https://github.com/user-attachments/assets/5a25c0ca-d95a-4eab-bdc7-2ec278b5dbcf" />


### 23. `host` Command

The `host` command is used to display the IP address for a given domain name.

**Syntax:**
```bash
host <domain_name> or <ip_address>
```

**Output:**
<img width="1842" height="232" alt="image" src="https://github.com/user-attachments/assets/cbb5df85-7657-463c-84c9-be090e444e4d" />


### 24. `gzip` Command

The `gzip` command is used to compress files, replacing the original file with a compressed one with a `.gz` extension.

**Syntax:**
```bash
gzip <file1> <file2> <file3>...
```

**Output:**
<img width="1138" height="474" alt="image" src="https://github.com/user-attachments/assets/6b9c0e0d-d1c3-4118-ab8d-e43951dbc6e8" />


### 25. `sort` Command

The `sort` command is used to sort the contents of a file alphabetically.

**Syntax:**
```bash
sort <file_name>
```

**Output:**
<img width="610" height="369" alt="image" src="https://github.com/user-attachments/assets/37928b41-0480-4dba-a281-02fd888d6a97" />


### 26. `cal` Command

The `cal` command displays the current month's calendar with the current date highlighted.

**Syntax:**
```bash
cal
```

**Output:**
<img width="649" height="310" alt="image" src="https://github.com/user-attachments/assets/c513d2c9-d3f7-4e65-a270-7c056c243553" />


### 27. `clear` Command

The `clear` command clears the terminal screen.

**Syntax:**
```bash
clear
```

**Output:**
<img width="556" height="76" alt="image" src="https://github.com/user-attachments/assets/909a86a8-b17e-47ff-ba03-a7676e2330e0" />


### 28. `mail` Command

The `mail` command is used to send emails from the command line.

**Syntax:**
```bash
mail
```

**Output:**
<img width="706" height="151" alt="image" src="https://github.com/user-attachments/assets/feca9186-1cda-40f4-a0fa-538d4954e36f" />


### 29. `df` Command

The `df` command displays the disk space usage of file systems.

**Syntax:**
```bash
df
```

**Output:**
<img width="1561" height="436" alt="image" src="https://github.com/user-attachments/assets/77239b26-97e5-468f-b90a-a018e60c5c88" />


### 30. `find` Command

The `find` command is used to search for files in a directory hierarchy.

**Syntax:**
```bash
find <directory> -name <file_name>
```

**Output:**
<img width="898" height="432" alt="image" src="https://github.com/user-attachments/assets/c9bcc8ba-4fab-41fe-b388-2dba37e30552" />


## Result:
Linux commands are executed in the linux terminal successfully.
