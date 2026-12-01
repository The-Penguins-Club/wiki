---
title: Processes and Services
description: How to see and control running programs on Linux with ps, top, htop, kill, and job control, and how to manage systemd services with systemctl and journalctl.
sidebar:
  order: 6
---

Every program running on your computer is a **process**. Some you start yourself, like a browser. Others run in the background all the time, like the network manager or a web server; these are called **services** (or **daemons**). This page shows how to see what is running, stop misbehaving programs, and manage services with systemd.

## What is a process?

A process is a running instance of a program. Each one has:

- A **PID** (process ID), a unique number
- An **owner** (the user it runs as)
- A **parent** process that started it
- A state, such as running or sleeping, and some CPU and memory usage

The very first process, PID 1, is started by the kernel at boot. On almost all mainstream distros, PID 1 is **systemd**, which starts and manages everything else.

## Listing processes with ps

`ps` takes a snapshot of running processes.

```bash
ps            # processes in this terminal only
ps aux        # every process on the system, with details
```

Useful columns in `ps aux`:

| Column | Meaning |
| --- | --- |
| `USER` | Who owns the process |
| `PID` | Process ID |
| `%CPU` / `%MEM` | CPU and memory use |
| `STAT` | State: `R` running, `S` sleeping, `Z` zombie, and more |
| `COMMAND` | The command that started it |

The list is long, so combine it with `grep` or use `pgrep`:

```bash
ps aux | grep firefox
pgrep -a firefox     # show PIDs and command lines matching "firefox"
```

## Live view with top and htop

`top` shows a live, updating list of processes, sorted by CPU use. Press **q** to quit, **M** to sort by memory, and **P** to sort by CPU.

```bash
top
```

**htop** is a friendlier, colourful alternative with mouse support and a scrollable list. It is not always preinstalled; install the `htop` package with your [package manager](/linux/package-managers/).

```bash
htop
```

In htop, press **F3** to search, **F6** to choose a sort column, **F9** to send a signal (kill), and **F10** or **q** to quit.

Desktop environments also include a graphical tool, such as GNOME's **System Monitor** or KDE's **System Monitor**.

## Stopping processes: kill and signals

You control processes by sending them **signals**. The most common ones:

| Signal | Number | Meaning |
| --- | --- | --- |
| `SIGTERM` | 15 | "Please stop." The program can save and clean up first. This is the default. |
| `SIGKILL` | 9 | "Stop now." The kernel ends it immediately. Unsaved data is lost. |
| `SIGINT` | 2 | Interrupt. Sent when you press **Ctrl+C**. |
| `SIGHUP` | 1 | "Hang up." Many services reload their configuration on this signal. |
| `SIGSTOP` / `SIGCONT` | 19 / 18 | Pause and resume a process (numbers shown are for x86 and ARM). |

Send a signal with `kill`, using the PID:

```bash
kill 12345           # send SIGTERM (polite)
kill -9 12345        # send SIGKILL (forceful), only if SIGTERM did not work
```

Or by name, with `pkill` or `killall`:

```bash
pkill firefox
```

:::caution
Try a normal `kill` first and give the program a few seconds. Use `kill -9` only as a last resort, because the program cannot save its work. Be careful with `pkill` and `killall`: they match by name and may stop more processes than you expect. Killing system processes with `sudo` can crash your session or the whole system.
:::

## Background jobs

By default, a command runs in the **foreground**: the terminal waits until it finishes. You can also run commands in the **background** and keep using the terminal.

```bash
sleep 300 &          # the & starts the command in the background
jobs                 # list background jobs in this terminal
fg %1                # bring job 1 back to the foreground
```

If a command is already running in the foreground:

1. Press **Ctrl+Z** to pause (suspend) it.
2. Type `bg` to let it keep running in the background, or `fg` to resume it in the foreground.

Background jobs belong to your terminal session. If you close the terminal, they usually stop too. To keep a command running after you log out, use `nohup command &`, a terminal multiplexer like `tmux`, or turn it into a proper service.

## Services and systemd

**systemd** is the init system and service manager used by Debian, Ubuntu, Fedora, Arch, and most other mainstream distros. It starts services at boot, restarts them if they crash, and collects their logs. A service is described by a **unit file**, with a name ending in `.service`, such as `sshd.service`.

You control systemd with **systemctl**. Changing services needs `sudo`; checking their status does not.

```bash
systemctl status sshd           # is it running? recent log lines
sudo systemctl start sshd       # start it now
sudo systemctl stop sshd        # stop it now
sudo systemctl restart sshd     # stop and start again
sudo systemctl reload sshd      # reload config without stopping (if supported)
sudo systemctl enable sshd      # start automatically at boot
sudo systemctl disable sshd     # do not start at boot
sudo systemctl enable --now sshd   # enable at boot AND start now
```

Note the difference: **start/stop** affect the service **right now**; **enable/disable** affect whether it starts **at boot**.

:::note
Service names can differ between distros. For example, the SSH server is `ssh.service` on Debian and Ubuntu, but `sshd.service` on Fedora and Arch. The `.service` suffix is optional when typing commands.
:::

### Useful systemctl commands

```bash
systemctl list-units --type=service              # running/loaded services
systemctl list-unit-files --type=service         # all services and whether they are enabled
systemctl --failed                               # services that failed
systemctl is-enabled sshd
systemctl is-active sshd
```

Reading the `status` output:

```text
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; preset: disabled)
     Active: active (running) since Sat 2026-11-28 09:12:44 UTC; 2h ago
   Main PID: 812 (sshd)
```

- **Loaded** shows where the unit file is and whether it is **enabled** at boot.
- **Active** shows whether it is running right now, and since when.
- The last lines show recent log messages, which are often the key to fixing problems.

:::caution[Careful over SSH]
If you are connected to a remote machine over SSH, stopping or misconfiguring the SSH service, or the network, can cut off your connection and lock you out. Test configuration changes before restarting (for example `sudo sshd -t` checks the SSH config) and keep a second session open.
:::

## Reading logs with journalctl

systemd collects logs from services and the kernel in the **journal**. Read it with `journalctl`:

```bash
journalctl -u sshd           # logs for one service
journalctl -u sshd -f        # follow new log lines live (Ctrl+C to stop)
journalctl -b                # logs since the current boot
journalctl -b -1             # logs from the previous boot
journalctl -p err -b         # only errors and worse, since this boot
journalctl --since "1 hour ago"
journalctl -k                # kernel messages (like dmesg)
```

The output opens in a pager, like `less`. Press **q** to quit, **Shift+G** to jump to the end. Use `-e` to start at the end, or `-n 50` for just the last 50 lines.

You may need `sudo`, or membership in a group such as `adm` or `systemd-journal`, to see all system logs.

:::tip
When a service will not start, run `systemctl status name` and then `journalctl -u name -b`. The error message there usually tells you what is wrong. Include it when you ask for help.
:::

## Next steps

- [Users and Permissions](/linux/users-and-permissions/)
- [Package Managers](/linux/package-managers/)
- [Self-hosting](/self-hosting/): put services to work
