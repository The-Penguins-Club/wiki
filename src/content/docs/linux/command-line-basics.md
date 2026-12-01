---
title: Command Line Basics
description: A beginner's guide to the Linux terminal, covering navigation, working with files, getting help, history, pipes, and redirection.
sidebar:
  order: 2
---

The command line lets you control your computer by typing commands. It can look intimidating, but you only need a few commands to get going, and they work on almost every Linux system, desktop or server. This page is for complete beginners.

## Terminal vs. shell

Two words you will see a lot:

- The **terminal** (or terminal emulator) is the window you type into. Examples: GNOME Terminal (Console), Konsole, and Xfce Terminal. Open it from your app menu, or try **Ctrl+Alt+T** on many desktops.
- The **shell** is the program running inside the terminal. It reads your commands, runs them, and shows the results. Most distros use **Bash** by default. Others include **Zsh** and **fish**.

When the terminal opens, you see a **prompt**, something like:

```text
penguin@laptop:~$
```

This shows your username (`penguin`), the computer's name (`laptop`), and your current folder (`~`, which means your home folder). The `$` means you are a normal user. A `#` means you are root (the administrator).

Type a command, press **Enter**, and the shell runs it. Commands are **case-sensitive**: `ls` works, `LS` does not.

Most commands follow this pattern:

```text
command -options arguments
```

For example, in `ls -l /etc`, `ls` is the command, `-l` is an option (long format), and `/etc` is the argument (what to list).

## Navigating

| Command | What it does |
| --- | --- |
| `pwd` | **P**rint **w**orking **d**irectory: shows which folder you are in |
| `ls` | **L**i**s**t the files in the current folder |
| `ls -l` | List with details: permissions, owner, size, date |
| `ls -a` | List **a**ll files, including hidden ones (names starting with `.`) |
| `cd folder` | **C**hange **d**irectory into `folder` |
| `cd ..` | Go up one level, to the parent folder |
| `cd` or `cd ~` | Go to your home folder |
| `cd -` | Go back to the previous folder |

Try it:

```bash
pwd
ls
cd Documents
ls -la
cd ..
```

Options can be combined: `ls -la` is the same as `ls -l -a`.

To learn how folders are organized and the difference between absolute and relative paths, see [The Linux Filesystem](/linux/filesystem/).

## Working with files and folders

| Command | What it does |
| --- | --- |
| `mkdir notes` | Make a new directory called `notes` |
| `mkdir -p a/b/c` | Make nested directories, creating parents as needed |
| `touch todo.txt` | Create an empty file (or update the time on an existing one) |
| `cp file.txt copy.txt` | Copy a file |
| `cp -r folder backup` | Copy a folder and everything inside it (`-r` means recursive) |
| `mv old.txt new.txt` | Rename a file |
| `mv file.txt Documents/` | Move a file into another folder |
| `rm file.txt` | Remove (delete) a file |
| `rm -r folder` | Remove a folder and everything inside it |
| `rmdir folder` | Remove a folder only if it is empty |

:::danger[rm does not use the Trash]
Files deleted with `rm` are gone; there is no Trash to restore them from. Be extra careful with `rm -r`, and never run `rm -rf` on a path you have not double-checked, especially with `sudo`. Use `rm -i` to be asked before each deletion while you are learning.
:::

`cp` and `mv` also overwrite existing files without asking. Add `-i` (interactive) to be asked first.

### Names with spaces

The shell splits commands on spaces. Wrap names that contain spaces in quotes:

```bash
cd "My Documents"
```

## Viewing files

| Command | What it does |
| --- | --- |
| `cat file.txt` | Print the whole file to the screen. Best for short files. |
| `less file.txt` | Open the file in a scrollable viewer. Press **q** to quit, **/** to search. |
| `head file.txt` | Show the first 10 lines. `head -n 20` shows 20. |
| `tail file.txt` | Show the last 10 lines. |
| `tail -f logfile` | **F**ollow a file and show new lines as they are added. Press **Ctrl+C** to stop. |

To edit text files in the terminal, `nano` is the friendliest editor for beginners. Save with **Ctrl+O** and exit with **Ctrl+X**.

## Getting help

You do not need to memorize every option. Linux has help built in:

- **`man ls`** opens the **man**ual page for `ls`. Scroll with the arrow keys, search with `/`, and quit with **q**.
- **`ls --help`** prints a short summary of options. Most commands support `--help`.
- **[tldr](https://tldr.sh/)** shows short, practical examples instead of the full manual. Install it from your package manager (the package is often called `tldr`), then run `tldr tar`.

## Shortcuts that save time

### Tab completion

Start typing a command, file, or folder name and press **Tab**. The shell completes it for you. If there are several matches, press **Tab** twice to see them all. This saves typing and avoids typos.

### History

- Press the **Up** and **Down** arrows to scroll through previous commands.
- Run `history` to see a numbered list of recent commands.
- Press **Ctrl+R** and start typing to search your history. Press **Ctrl+R** again for older matches, and **Enter** to run.

### Other useful keys

| Keys | What it does |
| --- | --- |
| **Ctrl+C** | Stop the running command |
| **Ctrl+L** | Clear the screen (same as `clear`) |
| **Ctrl+A** / **Ctrl+E** | Jump to the start / end of the line |
| **Ctrl+Shift+C** / **Ctrl+Shift+V** | Copy / paste in most terminal apps |

Note that **Ctrl+C** in a terminal means "stop", not "copy".

## Pipes and redirection

Commands can be combined. This is one of the most powerful ideas in Linux.

### Redirection

By default, a command prints its output to the screen. You can send it to a file instead:

```bash
ls -l > files.txt      # write output to files.txt (overwrites it)
echo "hello" >> notes.txt   # append to the end of notes.txt
```

:::caution
A single `>` replaces the file's contents without warning. Use `>>` to add to the end.
:::

Error messages go to a separate stream. Use `2>` to redirect them:

```bash
find / -name "*.conf" 2> /dev/null
```

`/dev/null` is a special file that throws away anything written to it, so this hides the "Permission denied" errors.

### Pipes

A **pipe** (`|`) sends the output of one command into the input of another:

```bash
ls -l /etc | less          # scroll through a long listing
history | grep apt         # find past commands containing "apt"
cat /etc/passwd | wc -l    # count the lines in a file
```

`grep` searches for text, and `wc -l` counts lines. You can chain as many pipes as you like.

## Running commands as administrator

Some commands change the system and need administrator rights. Put `sudo` in front:

```bash
sudo apt update
```

You will be asked for your own password. Learn more in [Users and Permissions](/linux/users-and-permissions/).

## Next steps

- [The Linux Filesystem](/linux/filesystem/)
- [Users and Permissions](/linux/users-and-permissions/)
- [Package Managers](/linux/package-managers/)
