# Linux Sudo and Privilege Management

## 1. Overview

This practical demonstrates user privilege management in Linux using `sudo`.

The `sudo` command allows authorised users to execute commands with elevated privileges, usually as the root user, without directly logging in as root.

In this practical, I learned how to:

- Create normal Linux users.
- Understand why normal users cannot perform administrative tasks.
- Configure sudo permissions.
- Edit the sudoers file safely using `visudo`.
- Grant command-specific sudo permissions.
- Create a group for administrative users.
- Add users to supplementary groups.
- Verify sudo permissions.
- Check password ageing information.

## 2. Environment

| Detail | Information |
|---|---|
| Operating System | Red Hat Enterprise Linux |
| Shell | Bash |
| Administrative User | root |
| Practice Users | max, mark |
| Administrative Group | sysadmin |
| Configuration File | /etc/sudoers |

## 3. Understanding sudo

`sudo` stands for Superuser Do.

It allows authorised users to execute commands with elevated privileges.

### Checking the current user

```bash
whoami
```

Output:

```text
root
```

### Creating a user

```bash
useradd max
passwd max
```

A new user named `max` was created and assigned a password.

## 4. Testing Normal User Permissions

After creating `max`, I switched to the user account.

```bash
su - max
```

I attempted to create another user without sudo:

```bash
useradd mark
```

Output:

```text
useradd: Permission denied.
useradd: cannot lock /etc/passwd; try again later.
```

This happened because a normal user does not have permission to modify system account files.

I then tested the sudo command:

```bash
sudo useradd mark
```

Initially, the command was denied because `max` was not authorised in the sudoers configuration.

This demonstrated the difference between normal-user permissions and administrative privileges.

### Screenshot 1 – User Creation and Initial Sudo Access

![Sudo User Creation](screenshots/sudo-user-creation.png)

## 5. Configuring Sudo Permissions

The sudoers configuration file is:

```bash
/etc/sudoers
```

It controls which users and groups can execute commands with elevated privileges.

I opened the configuration file:

```bash
vi /etc/sudoers
```

For safe editing, Linux provides the `visudo` command.

```bash
visudo
```

`visudo` checks the sudoers file for syntax errors before saving the configuration.

### Verifying sudo permissions

```bash
sudo -l -U max
```

My output showed:

```text
User max may run the following commands on server:
(ALL) NOPASSWD: ALL, !/usr/sbin/useradd
```

This configuration allows `max` to execute commands as root without a password, except for the explicitly excluded `useradd` command under that rule.

### Important sudoers syntax

| Syntax | Meaning |
|---|---|
| `ALL` | All commands or applicable hosts/users, depending on its position |
| `NOPASSWD` | Does not require password authentication for the matching command |
| `PASSWD` | Requires password authentication |
| `!command` | Excludes a matching command in that rule |
| `%groupname` | Refers to a Linux group |

## 6. Creating Files Using sudo

I tested the difference between creating a file as a normal user and creating a file using sudo.

### Creating files without sudo

```bash
touch file
touch 1
```

Checking the files:

```bash
ls -l
```

The files were owned by `max`.

### Creating a file using sudo

```bash
sudo touch file2
```

Checking ownership:

```bash
ls -l
```

Output:

```text
-rw-r--r--. 1 max  max  0 file
-rw-r--r--. 1 max  max  0 1
-rw-r--r--. 1 root root 0 file2
```

The file `file2` belongs to root because the command was executed with root privileges.

### Screenshot 2 – File Ownership Using sudo

![Sudo File Ownership](screenshots/sudo-file-ownership.png)

## 7. Command-Specific Sudo Permissions

Sudo permissions can be configured to allow or restrict particular commands.

I tested different commands using the users `max` and `mark`.

For example:

```bash
sudo useradd roy
sudo userdel -r roy
sudo touch file1
sudo mkdir file3
```

The results demonstrated that permission depends on the sudoers rules configured for the user.

For `mark`, I checked the configured permissions:

```bash
sudo -l -U mark
```

Output:

```text
User mark may run the following commands on server:
(ALL) NOPASSWD: ALL, !/bin/mkdir
(ALL) ALL
```

**Important observation:** The second `(ALL) ALL` rule also grants broad command access. Therefore, the earlier exclusion of `mkdir` does not provide an effective restriction in this configuration. During the practical, `mark` successfully executed `sudo mkdir p1`.

A command restriction must be tested against all matching sudoers rules, not just one rule.

### Screenshot 3 – Command-Specific Sudo Permissions

![Command Restrictions](screenshots/command-restrictions.png)

## 8. Creating an Administrative Group

Instead of configuring sudo permissions separately for every user, permissions can be assigned to a group.

I created a group named `sysadmin`.

```bash
groupadd sysadmin
```

I checked the group:

```bash
tail -4 /etc/group
```

I added `mark` to the supplementary group:

```bash
usermod -G sysadmin mark
```

I verified the group membership:

```bash
id mark
```

Output:

```text
uid=4447(mark) gid=4447(mark) groups=4447(mark),4449(sysadmin)
```

I also checked the group entry:

```bash
getent group sysadmin
```

Output:

```text
sysadmin:x:4449:mark
```

### Important note

The `-G` option replaces the existing supplementary group list.

To add a supplementary group without replacing existing supplementary groups, use:

```bash
usermod -aG sysadmin mark
```

Group membership alone does not automatically grant sudo privileges. The group must also be authorised in the sudoers configuration.

### Screenshot 4 – Group-Based Sudo Management

![Group Based Sudo](screenshots/group-based-sudo.png)

## 9. Changing a User UID

I practised changing the UID of the user `mark`.

```bash
usermod -u 1321 mark
```

I verified the change:

```bash
tail -4 /etc/passwd
```

The entry for `mark` showed UID `1321`.

Changing a UID can affect ownership of existing files. A system administrator should check and correct file ownership where necessary.

## 10. Password Ageing Information

Linux provides the `chage` command to view and manage password ageing settings.

I checked the password ageing information of `mark`.

```bash
chage -l mark
```

The output displayed:

- Last password change
- Password expiry date
- Password inactive period
- Account expiry date
- Minimum number of days between password changes
- Maximum number of days between password changes
- Warning period before password expiry

This helps administrators monitor account password policies.

### Screenshot 5 – Password Ageing

![Sudo Password Ageing](screenshots/sudo-password-ageing.png)

## 11. Validating the Sudoers Configuration

After editing the sudoers file, I checked its syntax using:

```bash
visudo -c
```

Output:

```text
/etc/sudoers: parsed OK
```

This confirms that the sudoers file passed the syntax check.

I also checked user permissions using:

```bash
sudo -l -U max
sudo -l -U mark
```

These commands display the sudo permissions configured for each user.

## 12. Important Commands Reference

| Command | Purpose |
|---|---|
| `sudo command` | Execute a command with elevated privileges |
| `sudo -l` | List the current user's sudo permissions |
| `sudo -l -U username` | Check another user's sudo permissions |
| `visudo` | Safely edit the sudoers file |
| `visudo -c` | Validate sudoers syntax |
| `su - username` | Switch to another user |
| `useradd username` | Create a user |
| `groupadd groupname` | Create a group |
| `usermod -aG group user` | Add a user to a supplementary group |
| `id username` | Display user and group IDs |
| `getent group groupname` | Display group information |
| `chage -l username` | Display password ageing information |

## 13. Security Best Practices

- Use `visudo` instead of directly editing `/etc/sudoers`.
- Give users only the privileges they require.
- Avoid granting `NOPASSWD: ALL` without a specific requirement.
- Verify sudo permissions using `sudo -l`.
- Check sudoers syntax using `visudo -c`.
- Avoid sharing passwords and password hashes.
- Review group membership and administrative access regularly.

## 14. Learning Outcomes

After completing this practical, I learned:

1. The difference between root and normal-user privileges.
2. How sudo provides elevated command execution.
3. How to configure sudo permissions.
4. How to use `visudo` safely.
5. How to understand command-specific sudo rules.
6. How to create administrative groups.
7. How to manage supplementary group membership.
8. How to verify sudo permissions.
9. How to check password ageing information.

## 15. Conclusion

This practical helped me understand Linux privilege management using sudo.

I gained hands-on experience with user permissions, sudoers configuration, group-based administration, command restrictions and password ageing.

These skills are important for Linux system administration and day-to-day server management.
