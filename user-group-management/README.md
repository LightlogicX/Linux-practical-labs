# Linux User and Group Management

## 1. Project Overview

This project documents my hands-on practice of Linux user and group management on Red Hat Enterprise Linux (RHEL).

User and group management is an important responsibility of a Linux System Administrator. It helps administrators create accounts, manage user access, configure login settings, and organize users into groups.

In this practical, I performed the following operations:

- Understanding Linux user and group configuration files.
- Creating and deleting local users.
- Modifying user information.
- Changing UID and login shell.
- Changing user home directories.
- Setting user passwords.
- Renaming user accounts.
- Creating, modifying, renaming, and deleting groups.
- Adding users to supplementary groups.
- Verifying user and group information.

## 2. Environment

| Component | Details |
|---|---|
| Operating System | Red Hat Enterprise Linux (RHEL) |
| Virtualization | VMware Workstation |
| Access | Root user |
| Practical Type | Linux System Administration |

---

## 3. Understanding Linux User Management

Linux identifies each user through a unique User ID (UID).

Common UID ranges on RHEL-based systems:

| UID | Description |
|---|---|
| 0 | Root user |
| 1–999 | Commonly used for system and service accounts |
| 1000 and above | Commonly used for regular user accounts |

**Note:** UID ranges depend on the Linux distribution and system configuration. They can be configured in `/etc/login.defs`.

### Checking UID configuration

Configuration file:

```bash
/etc/login.defs
```

Command:

```bash
grep -E '^(UID_MIN|UID_MAX|SYS_UID_MIN|SYS_UID_MAX)' /etc/login.defs
```

This command displays the configured UID allocation ranges.

---

## 4. Understanding the `/etc/passwd` File

The `/etc/passwd` file stores information about local user accounts.

**File location:**

```bash
/etc/passwd
```

### Displaying user information

Command:

```bash
cat /etc/passwd
```

Example output:

```text
pratiksha:x:1000:1000:pratiksha:/home/pratiksha:/bin/bash
```

### Understanding the seven fields

Each user entry contains seven fields separated by colons (`:`).

| Field | Example | Description |
|---|---|---|
| 1 | pratiksha | Login username |
| 2 | x | Password information stored in `/etc/shadow` |
| 3 | 1000 | User ID (UID) |
| 4 | 1000 | Primary Group ID (GID) |
| 5 | pratiksha | User comment or description |
| 6 | /home/pratiksha | Home directory |
| 7 | /bin/bash | Default login shell |

**Important points:**

- `/etc/passwd` contains user account information.
- The `x` symbol indicates that password information is stored in `/etc/shadow`.
- Regular users created with the default RHEL configuration generally receive home directories under `/home`.
- A custom home directory can be specified while creating a user.
- System accounts may use different home directories and login shells.

### Displaying the last four user entries

```bash
tail -4 /etc/passwd
```

This displays the last four lines of the `/etc/passwd` file.

---

## 5. Understanding the `/etc/shadow` File

The `/etc/shadow` file stores password hashes and password-aging information for Linux accounts.

**File location:**

```bash
/etc/shadow
```

Command:

```bash
cat /etc/shadow
```

### Understanding password field values

| Value | Description |
|---|---|
| `!!` | No usable password has been set |
| `*` | Password-based authentication is disabled |
| `$6$...` | SHA-512 crypt password hash |

**Important points:**

- Passwords are stored as hashes, not readable plain text.
- The `x` in `/etc/passwd` refers to password information stored in `/etc/shadow`.
- The `/etc/shadow` file contains sensitive authentication information.
- Never publish actual password hashes on GitHub.

For security, this project does not include actual password hashes or screenshots of password hashes.

---

## 6. Understanding the `/etc/group` File

The `/etc/group` file stores local group information.

**File location:**

```bash
/etc/group
```

Command:

```bash
cat /etc/group
```

Example output:

```text
data:x:4446:alex
```

### Understanding the four fields

| Field | Example | Description |
|---|---|---|
| 1 | data | Group name |
| 2 | x | Group password information stored in `/etc/gshadow` |
| 3 | 4446 | Group ID (GID) |
| 4 | alex | Supplementary group members |

### Displaying the last four groups

```bash
tail -4 /etc/group
```

---

## 7. Creating a User with a Custom Home Directory

The `useradd` command is used to create a new local user.

**Syntax:**

```bash
useradd [options] USERNAME
```

### Practical command

```bash
useradd -d /tmp/jerry jerry
```

**Explanation:**

- `useradd` – Creates a new user account.
- `-d` – Specifies the user's home directory.
- `/tmp/jerry` – Custom home directory.
- `jerry` – Username.

### Checking the directory

```bash
ls /tmp
```

The `jerry` directory appeared in the output.

### Switching to the new user

```bash
su - jerry
```

### Checking the current directory

```bash
pwd
```

Output:

```text
/tmp/jerry
```

This verifies that the user's home directory is `/tmp/jerry`.

### Screenshot – Custom Home Directory

![Custom Home Directory](screenshots/custom-home-directory.png)

---

## 8. Understanding and Changing the Login Shell

A login shell is the command interpreter started when a user logs in.

Example:

```text
/bin/bash
```

### Changing the login shell to `/sbin/nologin`

Command:

```bash
usermod -s /sbin/nologin pratiksha
```

**Explanation:**

- `usermod` – Modifies an existing user account.
- `-s` – Changes the login shell.
- `/sbin/nologin` – Prevents normal interactive login.
- `pratiksha` – Username.

### Verifying the change

```bash
tail -4 /etc/passwd
```

Example:

```text
pratiksha:x:1000:1000:pratiksha:/home/pratiksha:/sbin/nologin
```

### Testing the login

```bash
su - pratiksha
```

Output:

```text
This account is currently not available.
```

### Changing the shell back to Bash

```bash
usermod -s /bin/bash pratiksha
```

This restores the user's login shell to Bash.

### Screenshot – Login Shell Modification

![Login Shell Modification](screenshots/login-shell.png)

---

## 9. Changing a User's Home Directory

The `usermod` command can change the home directory of an existing user.

**Syntax:**

```bash
usermod -d NEW_HOME_DIRECTORY -m USERNAME
```

### Practical command

```bash
usermod -d /tmp/pratiksha -m pratiksha
```

**Explanation:**

- `usermod` – Modifies an existing user.
- `-d` – Specifies the new home directory.
- `-m` – Moves the contents of the old home directory to the new location.
- `/tmp/pratiksha` – New home directory.
- `pratiksha` – Username.

### Verifying the change

```bash
tail -4 /etc/passwd
```

Example output:

```text
pratiksha:x:1000:1000:pratiksha:/tmp/pratiksha:/bin/bash
```

The home directory field now shows `/tmp/pratiksha`.

---

## 10. Modifying User Information Using `usermod`

The `usermod` command is used to modify an existing user account.

### 10.1 Changing the User Comment

Command:

```bash
usermod -c "tom jerry" jerry
```

**Explanation:**

- `-c` – Changes the comment field.
- `"tom jerry"` – New user comment.
- `jerry` – Username.

Verify:

```bash
tail -4 /etc/passwd
```

Example output:

```text
jerry:x:1002:1002:tom jerry:/tmp/jerry:/bin/bash
```

### 10.2 Changing the User ID (UID)

Command:

```bash
usermod -u 4444 jerry
```

**Explanation:**

- `-u` – Changes the UID.
- `4444` – New UID.
- `jerry` – Username.

Verify:

```bash
tail -4 /etc/passwd
```

Example output:

```text
jerry:x:4444:1002:tom jerry:/tmp/jerry:/bin/bash
```

The UID changed from `1002` to `4444`, while the primary GID remained `1002`.

**Note:** Changing a UID can affect file ownership. Existing files outside the user's home directory may need ownership checks and updates.

---

## 11. Setting a User Password Using `passwd`

The `passwd` command is used to set or change a user's password.

Command:

```bash
passwd jerry
```

During this practical:

- Entered a new password.
- The system displayed a weak-password warning because the password was shorter than eight characters.
- The password update completed successfully.

Example message:

```text
BAD PASSWORD: The password is shorter than 8 characters
passwd: all authentication tokens updated successfully.
```

### Checking password status

```bash
passwd -S jerry
```

This displays the password status without displaying the password hash.

**Security note:** Never publish real password hashes or passwords in a public repository.

---

## 12. Switching Between User Accounts Using `su`

The `su` command is used to switch from one user account to another.

### Switching to jerry

```bash
su - jerry
```

The `-` option starts a login shell and loads the target user's login environment.

### Switching to another user

```bash
su - pratiksha
```

### Returning to the previous account

```bash
logout
```

This command exits the current login shell.

---

## 13. Renaming a User Using `usermod`

The `-l` option changes the login name of an existing user.

**Syntax:**

```bash
usermod -l NEW_USERNAME OLD_USERNAME
```

### Practical example

```bash
usermod -l mose rose
```

This changes the username from `rose` to `mose`.

### Renaming the user back

```bash
usermod -l rose mose
```

Another practical example:

```bash
usermod -l pratik pratiksha
```

This changes the username from `pratiksha` to `pratik`.

To restore the original username:

```bash
usermod -l pratiksha pratik
```

### Verifying the username

```bash
tail -4 /etc/passwd
```

**Important:** The `-l` option changes the login name only. It does not automatically rename the user's home directory or mail spool.

---

## 14. Creating and Deleting Users

### 14.1 Creating a User

Command:

```bash
useradd alex
```

This creates a new local user named `alex`.

With the default RHEL configuration, the user's home directory is created under `/home`.

### Checking the home directory

```bash
ls /home
```

Example:

```text
alex
```

### Verifying the user account

```bash
tail -4 /etc/passwd
```

Example output:

```text
alex:x:4445:4445::/home/alex:/bin/bash
```

### 14.2 Deleting a User

Command:

```bash
userdel -r alex
```

**Explanation:**

- `userdel` – Deletes a user account.
- `-r` – Also removes the user's home directory and mail spool.
- `alex` – Username.

### 14.3 Creating the User Again

```bash
useradd alex
```

This creates the user account again using the default configuration.

### 14.4 Deleting Another User

```bash
userdel -r jerry
```

This removes the `jerry` account, its home directory, and its mail spool.

**Important:** Use `userdel -r` carefully because it deletes the user's home directory and mail spool.

---

## 15. Group Management

Groups are used to organize users and manage access permissions in Linux.

### 15.1 Checking User and Group Information

Command:

```bash
id alex
```

Example output:

```text
uid=4445(alex) gid=4445(alex) groups=4445(alex)
```

This displays:

- UID – User ID.
- GID – Primary Group ID.
- Groups – Primary and supplementary group memberships.

### 15.2 Creating a Group Using `groupadd`

Command:

```bash
groupadd data
```

This creates a new group named `data`.

Verify:

```bash
tail -4 /etc/group
```

Example output:

```text
data:x:4446:
```

### 15.3 Adding a User to a Supplementary Group

Command:

```bash
usermod -G data alex
```

**Explanation:**

- `usermod` – Modifies an existing user.
- `-G` – Specifies supplementary groups.
- `data` – Group name.
- `alex` – Username.

Verify:

```bash
id alex
```

Example output:

```text
uid=4445(alex) gid=4445(alex) groups=4445(alex),4446(data)
```

Check the group file:

```bash
tail -4 /etc/group
```

Example:

```text
data:x:4446:alex
```

**Important:** `-G` replaces the existing supplementary group list. Use `-aG` to append a supplementary group without removing existing supplementary memberships.

### 15.4 Changing a Group ID (GID)

Command:

```bash
groupmod -g 1234 alex
```

**Explanation:**

- `groupmod` – Modifies an existing group.
- `-g` – Changes the GID.
- `1234` – New GID.
- `alex` – Group name.

Verify:

```bash
tail -4 /etc/group
```

Example:

```text
alex:x:1234:
```

### 15.5 Renaming a Group

Command:

```bash
groupmod -n software data
```

This changes the group name from `data` to `software`.

Verify:

```bash
tail -4 /etc/group
```

Example output:

```text
software:x:4446:alex
```

### 15.6 Deleting a Group

Command:

```bash
groupdel software
```

This deletes the group named `software`.

Verify:

```bash
tail -4 /etc/group
```

The `software` group should no longer appear.

---

## 16. Practical Screenshots

The following screenshots demonstrate selected user and group management operations.

### Screenshot 1 – Creating a User with a Custom Home Directory

![Custom Home Directory](screenshots/custom-home-directory.png)

### Screenshot 2 – Changing the Login Shell

![Login Shell Modification](screenshots/login-shell.png)

### Screenshot 3 – Renaming User Accounts

![User Renaming](screenshots/user-renaming.png)

### Screenshot 4 – Creating and Modifying Groups

![Group Management](screenshots/group-management.png)

### Screenshot 5 – Modifying User Information

![User Modification](screenshots/user-modification.png)

---

## 17. Important Linux Commands Practised

| Command | Purpose |
|---|---|
| `cat /etc/passwd` | Displays user account information |
| `cat /etc/group` | Displays group information |
| `cat /etc/shadow` | Displays password and aging information (restricted) |
| `tail -4 /etc/passwd` | Displays the last four user entries |
| `tail -4 /etc/group` | Displays the last four group entries |
| `useradd` | Creates a user |
| `usermod` | Modifies a user |
| `userdel` | Deletes a user |
| `passwd` | Sets or changes a password |
| `su -` | Switches to a login shell for another user |
| `id` | Displays user and group IDs |
| `groupadd` | Creates a group |
| `groupmod` | Modifies a group |
| `groupdel` | Deletes a group |
| `grep` | Searches for matching text |
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |

---

## 18. Learning Outcomes

Through this practical, I learned how to:

- Understand Linux user and group management.
- Understand the `/etc/passwd`, `/etc/shadow`, and `/etc/group` files.
- Understand UID and GID values.
- Check UID allocation settings in `/etc/login.defs`.
- Create users with default and custom home directories.
- Change a user's login shell.
- Change a user's home directory.
- Modify user comments and UIDs.
- Set and verify user passwords.
- Switch between user accounts using `su`.
- Rename and delete user accounts.
- Create and delete local users.
- Create, modify, rename, and delete groups.
- Add users to supplementary groups.
- Verify user and group information using Linux commands.

---

## 19. Conclusion

This practical helped me understand how Linux administrators manage local users and groups.

I gained hands-on experience with important account management commands and configuration files in Red Hat Enterprise Linux.

These exercises are useful for Linux System Administration, user account management, and Linux Support roles.

**Project:** Linux User and Group Management  
**Operating System:** Red Hat Enterprise Linux (RHEL)  
**Virtualization:** VMware Workstation  
**Practical Environment:** Personal Linux Lab
