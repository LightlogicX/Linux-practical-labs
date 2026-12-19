# Linux File Permissions and Access Control

## 1. Project Overview

This practical project demonstrates how to manage file and directory permissions in Linux using commands such as `chmod`, `chown`, `chgrp`, and `umask`.

The purpose is to understand how Linux controls access for file owners, groups, and other users.

## 2. Environment

- Operating System: Red Hat Enterprise Linux (RHEL)
- User: root
- Shell: Bash
- Practice Environment: Virtual Machine

## 3. Understanding Linux Permissions

Linux uses three basic permissions:

| Permission | Symbol | Description |
|---|---|---|
| Read | r | Read file contents or list directory contents |
| Write | w | Modify a file or create/delete directory entries |
| Execute | x | Execute a file or access a directory |

Permissions are assigned to three categories:

- User (u): File owner
- Group (g): Group owner
- Others (o): All other users

## 4. Creating Files and Directories

Create files and directories:

```bash
touch file1
touch file2
mkdir dir1
ls -l
```

Check file permissions:

```bash
ls -l file1
```

Example output:

```text
-rw-r--r--. 1 root root 0 file1
```

## 5. Hard Link

Create a hard link:

```bash
ln file1 hardlink
ls -l
```

Observation:

Both `file1` and `hardlink` refer to the same file data and have the same inode. Their link count becomes 2.

Changing ownership or permissions through one name also affects the other.

## 6. Changing File Ownership – chown

Change the owner and group of a file:

```bash
chown mark:max file1
ls -l file1
```

Change only the owner:

```bash
chown rose file2
```

The `chown` command is used to change file ownership.

## 7. Changing File Permissions – chmod

### Symbolic method

Remove write permission from user and group:

```bash
chmod ug-w file1
```

Add write permission to the owner:

```bash
chmod u+w file1
```

Remove read permission from group and others:

```bash
chmod go-r file2
```

Add read permission to the group:

```bash
chmod g+r file2
```

### Numeric method

Example:

```bash
chmod 600 file2
ls -l file2
```

Permission values:

| Number | Permission |
|---|---|
| 0 | No permission |
| 1 | Execute |
| 2 | Write |
| 3 | Write + Execute |
| 4 | Read |
| 5 | Read + Execute |
| 6 | Read + Write |
| 7 | Read + Write + Execute |

Examples:

- `755` = rwxr-xr-x
- `644` = rw-r--r--
- `600` = rw-------

## 8. Changing Group Ownership – chgrp

Change the group ownership:

```bash
chgrp sysadmin file2
ls -l file2
```

Verify group membership:

```bash
id max
```

Add a user to a supplementary group:

```bash
usermod -G sysadmin max
```

Verify:

```bash
id max
```

Give the group read permission:

```bash
chmod g+r file2
```

Test access by switching to the user:

```bash
su - max
cd /project
cat file2
```

## 9. Testing File Access

Change file ownership:

```bash
chown mark file2
```

Remove read permission from group and others:

```bash
chmod 600 file2
```

Switch to another user and test:

```bash
su - max
cd /project
cat file2
```

Expected result: Permission denied if the user does not have the required read permission.

## 10. Understanding umask

The `umask` command controls the default permissions assigned to newly created files and directories.

Check the current umask:

```bash
umask
```

Change umask:

```bash
umask 0000
```

Create a file and directory:

```bash
touch 1
mkdir d1
ls -l
```

Try another value:

```bash
umask 0111
touch 2
mkdir d2
ls -l
```

### Observations

| Umask | New file permissions | New directory permissions |
|---|---|---|
| 0000 | 666 | 777 |
| 0022 | 644 | 755 |
| 0111 | 666 | 666 |

Note: Execute permission is not normally included in the default permissions of a regular file.

The umask affects newly created files and directories. It does not modify existing permissions.

Restore the usual default:

```bash
umask 0022
```

## 11. Directory Permissions

Create a test directory:

```bash
mkdir permission-test
touch permission-test/file1 permission-test/file2
```

Check its permissions:

```bash
ls -ld permission-test
ls -l permission-test
```

Directory permission meanings:

- Read (`r`): List directory entries.
- Write (`w`): Create, delete and rename entries, normally together with execute permission.
- Execute (`x`): Enter the directory and access entries, subject to permissions.

Further experiments with directory permissions will be documented here.

## 12. Screenshots

### File Creation and Hard Link

![File creation and hard link practical](screenshots/file-creation-and-hardlink.webp)

### File Permissions and Ownership

![File permissions and ownership practical](screenshots/file-permissions-and-ownership.webp)

### File Access Testing

![Testing file access with different users](screenshots/file-access-testing.webp)

### Umask Practical

![Understanding umask values](screenshots/umask-practical.webp)

### Directory Navigation and Umask

![Directory navigation and umask practical](screenshots/directory-navigation-umask.webp)

## 13. Important Commands

| Command | Purpose |
|---|---|
| `ls -l` | Display file permissions and ownership |
| `ls -ld` | Display directory permissions |
| `chmod` | Change permissions |
| `chown` | Change owner |
| `chgrp` | Change group |
| `umask` | Set default permission mask |
| `ln` | Create a hard link |
| `id` | Display user and group information |

## 14. Learning Outcomes

After completing this practical, I learned:

- How Linux file permissions work.
- Difference between user, group and other permissions.
- How to change permissions using symbolic and numeric methods.
- How to change file owner and group.
- How hard links work.
- How group membership affects file access.
- How umask controls default permissions.
- How to test file access using different Linux users.

## 15. Conclusion

This project provides hands-on practice with Linux file permissions and access control. It helps build an understanding of Linux ownership, permission management and user access restrictions.
