---
title: Try Linux Without Commitment
description: Ways to test Linux without replacing your current operating system, including live USBs, virtual machines, and WSL.
sidebar:
  order: 2
---

You do not have to wipe your computer to try Linux. This page covers three ways to test it while keeping your current system (Windows or macOS) untouched: a live USB, a virtual machine, and WSL on Windows.

## Option 1: Live USB

Most desktop distros can run as a **live system**. You write the installer image (an `.iso` file) to a USB stick, then start your computer from that stick. Linux runs straight from the USB and from memory (RAM). Your internal drive is not changed unless you choose to install.

**Good for:**

- Checking that your hardware works: Wi-Fi, sound, touchpad, screen, Bluetooth, webcam
- Getting a feel for a desktop on real hardware
- Rescuing files from a computer that will not boot

**Limits:**

- It is slower than an installed system, because USB sticks are slower than internal drives.
- Changes are usually lost when you shut down. Some tools, such as Ventoy, can add persistent storage, but it is extra setup.
- Some computers need settings changed before they will boot from USB.

**What you need:** a USB stick of 8 GB or more (its contents will be erased) and a tool to write the image. The steps for downloading, verifying, and writing the image are in [Installing Linux](/getting-started/installing-linux/). Just stop before the install step.

:::tip
Distros such as Ubuntu, Linux Mint, Fedora Workstation, and Pop!_OS boot straight into a live desktop, with an "Install" icon you can ignore. That makes them ideal for testing.
:::

## Option 2: Virtual machine

A **virtual machine (VM)** is a computer simulated in software. It runs inside your current operating system, in a window. The Linux running inside it (the **guest**) cannot see your real files unless you share them, so it is a safe playground.

**Good for:**

- Learning the command line and breaking things without worry
- Trying many distros quickly
- Taking **snapshots** (saved states) so you can roll back mistakes

**Limits:**

- The VM shares your computer's CPU and memory, so it is slower than real hardware.
- Graphics performance is limited, so it is not a good test for gaming.
- It does not tell you whether Linux supports your real Wi-Fi card or touchpad.

**Recommended resources:** give the VM at least 4 GB of RAM, 2 CPU cores, and 25 GB of disk space if your computer can spare it.

### VM software

| Tool | Runs on | Notes |
| --- | --- | --- |
| [VirtualBox](https://www.virtualbox.org/) | Windows, macOS (Intel and Apple silicon), Linux | Free and open source base package. Easy to start with. |
| [GNOME Boxes](https://apps.gnome.org/Boxes/) | Linux | Very simple. Can download some distros for you. |
| [virt-manager](https://virt-manager.org/) | Linux | Graphical front end for KVM/QEMU. More options, very fast on Linux. |

On Windows and macOS, VirtualBox is the usual free choice. GNOME Boxes and virt-manager are for when you already run Linux and want to test other distros.

:::note
Virtual machines need hardware virtualization (Intel VT-x or AMD-V) turned on in your firmware settings. It is on by default on most modern computers. If your VM software complains, look for "Virtualization", "SVM", or "VT-x" in your BIOS/UEFI settings.
:::

### Basic steps

1. Install the VM software.
2. Download a distro ISO (see [Choosing a Distro](/getting-started/choosing-a-distro/)).
3. Create a new VM and select the ISO as its boot disk.
4. Start the VM and install Linux inside it, just like on a real computer. The installer only sees the VM's virtual disk, so your real drive is safe.

## Option 3: WSL (Windows only)

The **Windows Subsystem for Linux (WSL)** lets you run a Linux distro inside Windows 10 and 11. WSL 2, the current version, runs a real Linux kernel in a lightweight VM managed by Windows.

To install it, open PowerShell or Windows Terminal as administrator and run:

```powershell
wsl --install
```

This installs Ubuntu by default. Run `wsl --list --online` to see other available distros. Restart when asked.

**Good for:**

- Learning the command line
- Programming and using Linux developer tools while staying on Windows

**Limits:**

- WSL is mainly a command-line environment. It can run graphical Linux apps, but it is not a full Linux desktop.
- You are still running Windows. It will not show you how Linux works with your hardware, drivers, or desktop.
- Low-level things, such as custom kernels or direct access to USB and other hardware, work differently or need extra setup.

WSL is a good way to practise the terminal, but not a real test of "living on Linux".

## Which option should I pick?

- **Want to see if Linux works on your laptop?** Use a live USB.
- **Want a safe place to learn and experiment?** Use a virtual machine.
- **Want the Linux command line on Windows for coding?** Use WSL.

Many people do all three: a VM to learn, a live USB to check their hardware, and then a real install.

## Next steps

- [Choosing a Distro](/getting-started/choosing-a-distro/)
- [Installing Linux](/getting-started/installing-linux/)
- [Command Line Basics](/linux/command-line-basics/)
