# Linux Basic Commands

## Objective

To understand and practise basic Linux commands in Red Hat Enterprise Linux (RHEL), including directory navigation, file management, text operations, system information, and command help.

**Operating System:** Red Hat Enterprise Linux  
**Working Directory:** `/root/Linux-practical-labs/basic-command`

---

# 1. pwd Command

**Full form:** Print Working Directory

**Purpose:** Displays the full path of the current working directory.

**Syntax:**
```bash
pwd
```

**Practical execution:**

Command:
```bash
pwd
```

Output:
```text
/root/Linux-practical-labs/basic-command
```

**Result:** Successfully displayed the current working directory.

---

# 2. ls Command

**Full form:** List

**Purpose:** Displays files and directories in the current working directory.

**Syntax:**
```bash
ls
```

**Practical execution:**

Command:
```bash
ls
```

Output: Displays the available files and directories in the current location.

**Result:** Successfully listed files and directories.

---

# 3. ls -l Command

**Purpose:** Displays files and directories in long listing format, including permissions, ownership, size, and modification date.

**Syntax:**
```bash
ls -l
```

**Practical execution:**

Command:
```bash
ls -l
```

Output: Displays detailed information about files and directories.

**Result:** Successfully viewed detailed file and directory information.

---

# 4. ls -la Command

**Purpose:** Displays all files, including hidden files, in long listing format.

**Syntax:**
```bash
ls -la
```

**Practical execution:**

Command:
```bash
ls -la
```

Output: Displays hidden files, normal files, directories, permissions, ownership, and other details.

**Result:** Successfully displayed hidden and non-hidden files.

---

# 5. ll Command

**Purpose:** Displays files and directories in detailed listing format. On this RHEL system, `ll` is an alias for `ls -l`.

**Syntax:**
```bash
ll
```

**Practical execution:**

Command:
```bash
ll
```

Output: Displays detailed information about the current directory contents.

**Result:** Successfully used the `ll` alias to view directory contents.

---

# 6. cd Command

**Full form:** Change Directory

**Purpose:** Changes the current working directory.

**Syntax:**
```bash
cd directory_name
```

**Practical execution:**

Command:
```bash
cd basic-command/
pwd
```

Output:
```text
/root/Linux-practical-labs/basic-command
```

**Result:** Successfully changed the current working directory.

---

# 7. cd .. Command

**Purpose:** Moves from the current directory to its parent directory.

**Syntax:**
```bash
cd ..
```

**Practical execution:**

Command:
```bash
cd ..
pwd
```

Output:
```text
/root/Linux-practical-labs
```

**Result:** Successfully moved to the parent directory.

---

# 8. cd - Command

**Purpose:** Returns to the previous working directory.

**Syntax:**
```bash
cd -
```

**Practical execution:**

Command:
```bash
cd -
```

Output: Displays and switches to the previous working directory.

**Result:** Successfully returned to the previous directory.

---

# 9. mkdir Command

**Full form:** Make Directory

**Purpose:** Creates new directories.

**Syntax:**
```bash
mkdir directory_name
```

**Practical execution:**

Command:
```bash
mkdir folder1 f2 f3 f4
ls
```

Output:
```text
f2  f3  f4  folder1
```

**Result:** Successfully created multiple directories.

---

# 10. mkdir with Brace Expansion

**Purpose:** Creates multiple directories using a numeric range.

**Syntax:**
```bash
mkdir test{1..10}
```

**Practical execution:**

Command:
```bash
mkdir test{1..10}
ls
```

Output: Created directories named `test1` through `test10`.

**Result:** Successfully created multiple directories using brace expansion.

---

# 11. rmdir Command

**Full form:** Remove Directory

**Purpose:** Removes an empty directory.

**Syntax:**
```bash
rmdir directory_name
```

**Practical execution:**

Command:
```bash
mkdir demo
ls
rmdir demo
ls
```

Output: The `demo` directory appeared after creation and disappeared after removal.

**Result:** Successfully created and removed an empty directory.

---

# 12. rm Command

**Full form:** Remove

**Purpose:** Deletes files.

**Syntax:**
```bash
rm filename
```

**Practical execution:**

Command:
```bash
rm basic-command-1.png
```

Output: The terminal asked for confirmation before removing the regular file.

**Result:** Successfully removed the duplicate screenshot from the main practical folder.

---

# 13. rm -r Command

**Purpose:** Removes directories and their contents recursively.

**Syntax:**
```bash
rm -r directory_name
```

**Practical execution:**

Command:
```bash
rm -r file1
```

Output: The directory `file1` was removed.

**Result:** Successfully removed a directory using recursive removal.

---

# 14. rm -rf Command

**Purpose:** Forcefully removes files or directories and their contents without asking for confirmation.

**Syntax:**
```bash
rm -rf directory_name
```

**Practical execution:**

Command:
```bash
rm -rf test{1..10}
```

Output: Remaining test directories were removed without confirmation.

**Result:** Successfully removed multiple directories.

**Note:** Use `rm -rf` carefully, especially when logged in as root.

---

# 15. touch Command

**Purpose:** Creates an empty file or updates an existing file's timestamps.

**Syntax:**
```bash
touch filename
```

**Practical execution:**

Command:
```bash
touch test1.txt
touch project.txt test2.txt test
ls
```

Output: Created the files `test1.txt`, `project.txt`, `test2.txt`, and `test`.

**Result:** Successfully created empty files.

---

# 16. echo Command

**Purpose:** Displays text or writes text into a file.

**Syntax:**
```bash
echo "text" >> filename
```

**Practical execution:**

Command:
```bash
echo "hello it's test command" >> test
echo "today learn touch command" >> test
```

Output: Text was appended to the `test` file.

**Result:** Successfully added text to a file using the `echo` command.

---

# 17. cat Command

**Full form:** Concatenate

**Purpose:** Displays the contents of a file.

**Syntax:**
```bash
cat filename
```

**Practical execution:**

Command:
```bash
cat test
```

Output:
```text
hello it's test command
today learn touch command
```

**Result:** Successfully displayed file contents.

---

# 18. cp Command

**Full form:** Copy

**Purpose:** Copies files from one location to another.

**Syntax:**
```bash
cp source_file destination_file
```

**Practical execution:**

Command:
```bash
cp test project.txt
cat project.txt
```

Output: The contents of `test` were copied into `project.txt`.

**Result:** Successfully copied file contents.

---

# 19. mv Command

**Full form:** Move

**Purpose:** Moves or renames files and directories.

**Syntax:**
```bash
mv old_name new_name
```

**Practical execution:**

Command:
```bash
mv project.txt learing.txt
```

Later, corrected the filename:

```bash
mv learing.txt learning.txt
```

Output: The file was renamed to `learning.txt`.

**Result:** Successfully renamed a file using the `mv` command.

---

# 20. vi Command

**Full form:** Visual Editor

**Purpose:** Opens a text editor to create or modify file contents.

**Syntax:**
```bash
vi filename
```

**Practical execution:**

Command:
```bash
vi test
```

Output: Opened the `test` file in the vi editor, where text was added and edited.

**Result:** Successfully edited file contents using the vi editor.

---

# 21. head Command

**Purpose:** Displays the first 10 lines of a file by default.

**Syntax:**
```bash
head filename
```

**Practical execution:**

Command:
```bash
head test
head -3 test
```

Output: Displayed the first 10 lines and then the first 3 lines of the file.

**Result:** Successfully viewed the beginning of a file.

---

# 22. tail Command

**Purpose:** Displays the last 10 lines of a file by default.

**Syntax:**
```bash
tail filename
```

**Practical execution:**

Command:
```bash
tail test
tail -4 test
```

Output: Displayed the last 10 lines and then the last 4 lines of the file.

**Result:** Successfully viewed the end of a file.

---

# 23. less Command

**Purpose:** Opens a file for page-by-page viewing.

**Syntax:**
```bash
less filename
```

**Practical execution:**

Command:
```bash
less test
```

Output: Opened the file in the less viewer.

**Result:** Successfully viewed file contents using the less command.

---

# 24. date Command

**Purpose:** Displays the current system date and time.

**Syntax:**
```bash
date
```

**Practical execution:**

Command:
```bash
date
```

Output: Displays the system date and time, including the configured timezone.

**Result:** Successfully checked the system date and time.

---

# 25. whoami Command

**Purpose:** Displays the username of the currently logged-in user.

**Syntax:**
```bash
whoami
```

**Practical execution:**

Command:
```bash
whoami
```

Output:
```text
root
```

**Result:** Successfully identified the current logged-in user.

---

# 26. hostname Command

**Purpose:** Displays the system's hostname.

**Syntax:**
```bash
hostname
```

**Practical execution:**

Command:
```bash
hostname
```

Output:
```text
server
```

**Result:** Successfully displayed the system hostname.

---

# 27. hostname -I Command

**Purpose:** Displays the IP addresses assigned to the system.

**Syntax:**
```bash
hostname -I
```

**Practical execution:**

Command:
```bash
hostname -I
```

Output:
```text
192.168.198.131 10.88.0.1
```

**Result:** Successfully displayed the system's assigned IP addresses.

---

# 28. uname -a Command

**Purpose:** Displays complete system and kernel information.

**Syntax:**
```bash
uname -a
```

**Practical execution:**

Command:
```bash
uname -a
```

Output:
```text
Linux server 5.14.0-570.12.1.el9_6.x86_64 #1 SMP PREEMPT_DYNAMIC Fri Apr 4 10:41:31 EDT 2025 x86_64 x86_64 x86_64 GNU/Linux
```

**Result:** Successfully displayed complete kernel and system information.

---

# 29. uname -r Command

**Purpose:** Displays the currently running kernel release.

**Syntax:**
```bash
uname -r
```

**Practical execution:**

Command:
```bash
uname -r
```

Output:
```text
5.14.0-570.12.1.el9_6.x86_64
```

**Result:** Successfully checked the running kernel version.

---

# 30. ls --help Command

**Purpose:** Displays available options and usage information for the ls command.

**Syntax:**
```bash
ls --help
```

**Practical execution:**

Command:
```bash
ls --help
```

Output: Displays the help information and available options for `ls`.

**Result:** Successfully viewed command help information.

---

# 31. man Command

**Full form:** Manual

**Purpose:** Displays the manual page containing detailed information about a Linux command.

**Syntax:**
```bash
man command_name
```

**Practical execution:**

Command:
```bash
man ls
```

Output: Opened the manual page for the `ls` command.

**Result:** Successfully accessed the Linux manual page.

---

# 32. wc Command

**Full form:** Word Count

**Purpose:** Counts lines, words, and bytes in a file or input.

**Syntax:**
```bash
wc -l filename
wc -w filename
wc -c filename
```

**Practical execution:**

Command:
```bash
ls -1 screenshots/ | wc -l
```

Output:
```text
4
```

**Result:** Successfully counted the number of entries returned by the screenshot directory listing.

---

# Screenshot Evidence

The following screenshots show the practical execution of Linux basic commands in RHEL.

### Screenshot 1 – Directory Navigation and System Information

![Linux Basic Commands 1](screenshots/basic-commands-1.png)

### Screenshot 2 – Directory and File Management

![Linux Basic Commands 2](screenshots/basic-commands-2.png)

### Screenshot 3 – File Creation, Copying and Renaming

![Linux Basic Commands 3](screenshots/basic-commands-3.png)

### Screenshot 4 – Editing and Viewing Files

![Linux Basic Commands 4](screenshots/basic-commands-4.png)

---
# Learning Outcomes

After completing this practical, I gained hands-on experience with:

- Linux directory navigation and file listing.
- Creating and removing files and directories.
- Copying and renaming files.
- Writing, editing, and viewing text files.
- Checking system hostname, IP addresses, and kernel information.
- Using Linux manual pages and command help.


**Environment:** Red Hat Enterprise Linux (RHEL)  
**Access:** VMware Virtual Machine  
**User:** root  
**Practical:** Linux Basic Commands
