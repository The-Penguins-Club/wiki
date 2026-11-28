---
title: Users and Permissions
description: How Linux users and groups work, what root and sudo are, and how to read and change file permissions with chmod, chown, and umask.
sidebar:
  order: 4
---

Linux was designed from the start for many users sharing one computer. Every file has an owner, and permissions decide who can read, change, or run it. This system is a big part of why Linux is secure. This page explains how it works and how to change permissions safely.

## Users and groups

Every person (and many system services) has a **user account**. Each user has:

- A **username**, such as `penguin`
- A numeric **user ID (UID)**. Regular users usually start at 1000.
- A **home folder**, such as `/home/penguin`
- A **primary group** and possibly other groups

A **group** is a set of users. Groups make it easy to give several users the same access. For example, members of a group may be allowed to use `sudo` or Docker.

See who you are and which groups you belong to:

```bash
whoami
id
groups
```

```text
uid=1000(penguin) gid=1000(penguin) groups=1000(penguin),27(sudo)
```

User accounts are listed in `/etc/passwd`, and groups in `/etc/group`. Passwords are stored as hashes in `/etc/shadow`, which only root can read.

## Root and sudo

**root** is the superuser (administrator). Root has UID 0 and can do anything: read any file, delete anything, change any setting. That power makes it dangerous to use for everyday work.

Instead, regular users run single commands as root with **sudo** ("superuser do"):

```bash
sudo apt update
```

sudo asks for **your own** password (not root's), then runs the command with root rights. It remembers your password for a few minutes.

Who may use sudo is decided by group membership. The admin group is `sudo` on Debian and Ubuntu, and `wheel` on Fedora and Arch. The first user created during installation is usually added automatically.

:::caution
`sudo` means "I know what I'm doing". Only use it when a command needs it, and never paste a `sudo` command you do not understand. To edit the sudo configuration, always use `sudo visudo`, which checks for errors before saving. A broken sudo config can lock you out of admin access.
:::

### Managing users (quick reference)

```bash
sudo adduser alex            # Debian/Ubuntu: interactive, friendly
sudo useradd -m alex         # all distros: create user with a home folder
sudo passwd alex             # set alex's password
sudo usermod -aG sudo alex   # add alex to the sudo group (use wheel on Fedora/Arch)
```

The `-a` in `usermod -aG` means **append**. Without it, the user is removed from every other supplementary group. Group changes take effect at the next login.

## Reading permissions with ls -l

Run `ls -l` to see permissions:

```bash
ls -l
```

```text
-rw-r--r-- 1 penguin penguin  2048 Nov 28 10:15 notes.txt
drwxr-xr-x 2 penguin penguin  4096 Nov 28 10:20 projects
-rwxr-xr-x 1 penguin penguin   512 Nov 28 10:30 backup.sh
```

Taking the first line apart:

| Part | Meaning |
| --- | --- |
| `-` | File type: `-` is a regular file, `d` a directory, `l` a symbolic link |
| `rw-` | Permissions for the **owner** (user) |
| `r--` | Permissions for the **group** |
| `r--` | Permissions for **others** (everyone else) |
| `1` | Number of hard links |
| `penguin` | Owner |
| `penguin` | Group |
| `2048` | Size in bytes |
| `Nov 28 10:15` | Last modified |
| `notes.txt` | Name |

## What r, w, and x mean

| Letter | On a file | On a directory |
| --- | --- | --- |
| `r` (read) | Read the contents | List the files inside |
| `w` (write) | Change the contents | Create, delete, and rename files inside |
| `x` (execute) | Run it as a program | Enter it (`cd`) and access files inside |
| `-` | Permission not granted | Permission not granted |

So `-rw-r--r--` means: the owner can read and write; the group and others can only read.

## Octal (numeric) permissions

Each permission has a number: **r = 4**, **w = 2**, **x = 1**. Add them up for each of owner, group, and others:

| Number | Letters | Meaning |
| --- | --- | --- |
| 7 | `rwx` | read, write, execute |
| 6 | `rw-` | read, write |
| 5 | `r-x` | read, execute |
| 4 | `r--` | read only |
| 0 | `---` | nothing |

Common combinations:

| Octal | Letters | Typical use |
| --- | --- | --- |
| `644` | `rw-r--r--` | Normal files |
| `755` | `rwxr-xr-x` | Folders and scripts/programs |
| `600` | `rw-------` | Private files, such as SSH private keys |
| `700` | `rwx------` | Private folders, such as `~/.ssh` |

## Changing permissions with chmod

`chmod` (change mode) changes permissions. You can use numbers:

```bash
chmod 644 notes.txt
chmod 600 ~/.ssh/id_ed25519
```

Or letters, which change only what you specify. Use `u` (user/owner), `g` (group), `o` (others), or `a` (all), with `+` to add, `-` to remove, and `=` to set exactly:

```bash
chmod +x backup.sh       # make a script executable
chmod g-w shared.txt     # remove write from the group
chmod o= private.txt     # remove all permissions from others
```

Add `-R` to apply changes recursively to a folder and everything inside it.

:::danger[Do not "fix" problems with chmod 777]
`chmod 777` gives everyone full control of a file. It is almost never the right fix and can create security holes. Never run `chmod -R` or `chown -R` on system folders like `/`, `/etc`, or `/usr`: it can break your system in ways that are hard to repair.
:::

## Changing ownership with chown

`chown` (change owner) changes who owns a file. It usually needs `sudo`:

```bash
sudo chown alex report.txt            # change the owner
sudo chown alex:developers report.txt # change owner and group
sudo chown -R penguin:penguin ~/project  # recursively, for a whole folder
```

`chgrp` changes only the group.

## umask: default permissions

When you create a new file, its permissions come from the **umask**, a value that removes permissions from the default. Check yours with:

```bash
umask
```

A common value is `0022`, which removes write permission for group and others. New files then get `644` and new folders `755`. Some distros use `0002` for regular users, giving `664` and `775`. You rarely need to change the umask.

## Next steps

- [Processes and Services](/linux/processes-and-services/)
- [The Linux Filesystem](/linux/filesystem/)
- [Security](/security/)
