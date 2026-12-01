---
title: Linux Introduction
description: What Linux is, how it differs from a distro, where it came from, and where it runs today.
sidebar:
  order: 1
---

This section teaches you how Linux works, from the kernel and distros up to the command line, files, permissions, software, and services. It is written for beginners, but intermediate users should find useful refreshers too.

## What is Linux?

Linux is a free and open source operating system **kernel**. The kernel is the core of an operating system. It controls the hardware and system resources (CPU, memory, disks, network) and lets applications use them.

Key points:

- Free and open source, licensed under the GNU GPL version 2
- Stable and secure
- Runs on servers, desktops, phones, routers, and embedded devices

## Linux vs. a distro

Strictly speaking, "Linux" is only the kernel. A **distribution** (or **distro**) is a complete operating system built around that kernel.

A Linux distro includes:

- The Linux kernel
- A package manager, for installing and updating software
- System tools and libraries (many from the GNU project)
- A desktop environment, or a minimal setup for servers

Examples of distros:

- Ubuntu
- Debian
- Fedora
- Arch Linux

The simple idea: **Linux is the core; a distro is the complete system.**

## A short history

In 1991, Linus Torvalds, then a student in Finland, started Linux as a hobby project. He wanted a free Unix-like kernel for his PC, and he shared the code online. Developers around the world joined in and improved it.

Combined with tools from the GNU project, Linux became a full, free operating system. Over time it:

- Became stable and widely used
- Was adopted by companies, universities, and governments
- Grew to power most servers, cloud systems, and Android phones

## Linux on servers vs. desktops

### Linux servers

Servers run services such as websites, databases, and file storage.

- Usually no graphical interface; you manage them from the command line, often over SSH
- Focus on stability, performance, and long-term support
- Used for web hosting, databases, and cloud infrastructure

Examples: Debian, Ubuntu Server, Fedora Server, and Red Hat Enterprise Linux (RHEL) along with community rebuilds like AlmaLinux and Rocky Linux.

### Linux desktops

Desktops are for daily personal work.

- A graphical interface with windows, menus, and apps
- Friendly tools for settings and software
- Good for browsing, coding, media, office work, and gaming

Examples: Ubuntu Desktop, Linux Mint, and Fedora Workstation.

## The Linux desktop today

Modern Linux desktops focus on usability and polish. Popular **desktop environments** (the look and feel of your graphical session) include:

- GNOME
- KDE Plasma
- Xfce
- Cinnamon

Trends:

- Better hardware support out of the box
- The move from the older X11 display system to Wayland
- Easy app installs through Flatpak and Flathub
- Much better gaming, thanks to Steam and Proton

## Linux on servers today

Linux runs the large majority of the world's servers and all of the world's top supercomputers. You will find it in:

- Web hosting
- Cloud platforms such as AWS, Google Cloud, and Azure
- Data centers
- Containers, with tools like Docker, Podman, and Kubernetes

## In this section

- [Command Line Basics](/linux/command-line-basics/): the terminal, the shell, and your first commands
- [The Linux Filesystem](/linux/filesystem/): how directories are laid out and how disks are mounted
- [Users and Permissions](/linux/users-and-permissions/): users, groups, `sudo`, and `chmod`
- [Package Managers](/linux/package-managers/): installing and updating software with apt, dnf, pacman, and Flatpak
- [Processes and Services](/linux/processes-and-services/): managing running programs and systemd services

New to Linux entirely? Start with [Getting Started](/getting-started/).
