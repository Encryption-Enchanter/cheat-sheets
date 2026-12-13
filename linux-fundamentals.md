# 🐧 Linux Fundamentals — Encryption Enchanter

Basic to advanced: what Linux is, directory structure, essential commands, users & permissions, CRUD operations, Vim and DevOps tools.

## What is Linux?

- Linux is an operating system, like Windows or macOS
- It is open-source, free to use, and widely supported
- Linux is used in servers, cloud computing, Android, embedded systems, and DevOps tools

**Core components:**

| Component | Role |
| :--- | :--- |
| **Kernel** | Talks to the hardware |
| **Shell** | Lets you run commands |
| **File System** | Organises and stores data |
| **GUI** | Optional visual interface |

> 💡 Start with the fundamentals.

## Directory structure — know where everything lives

The Linux file system looks confusing until you understand why each directory exists. Everything starts with a single forward slash, called the **root directory**. Unlike Windows, which has a root per drive (`C:\`, `D:\`), Linux organises everything into **one directory tree** — extra drives join the tree at mount points.

| Folder | Purpose |
| :--- | :--- |
| `/` | Root of the file system |
| `/etc` | System-wide configuration files |
| `/var` | Variable data: logs, caches, application data |
| `/home` | One folder per regular user |
| `/root` | Home directory of the root user |
| `/usr` | Installed software: programs, libraries, shared resources |
| `/opt` | Add-on / third-party software |
| `/dev` | Device files (hardware as special files) |
| `/proc` | Virtual: running processes and kernel info |
| `/sys` | Virtual: devices, drivers, kernel objects |
| `/run` | Temporary runtime data, in RAM |
| `/tmp` | Temporary scratch space |
| `/boot` | Startup files: kernel and initial RAM filesystem |
| `/mnt` | Manual mount points for extra disks |
| `/media` | Mount points for removable storage (USB sticks) |
| `/bin`, `/sbin`, `/lib` | Essential binaries/libraries — on modern distros, symlinks into `/usr` |

### Directory by directory

- **`/etc` — configuration.** System-wide config for the whole machine: `hosts`, `fstab`, `hostname`, SSH settings (`ssh/sshd_config`), network config (`netplan/`), web server config (`nginx/nginx.conf`). If a service is misconfigured, there's a good chance you'll be looking here. One bad line can stop the SSH service — service acting up? Check `/etc`.
- **`/var` — data that changes over time.** `log/` (syslog, auth.log, journal/), `cache/` (apt, man), `lib/` application data (dpkg, apt, systemd). Disk filling up or investigating an error? `/var/log` is a great place to check: `syslog` is the general system log, `auth.log` covers logins and sudo.
- **`/home` — users.** One folder per regular user, where they keep personal files, scripts, downloads and hidden configuration files (names starting with a dot, shown by `ls -a`). `~` is shorthand for your home: `~ = /home/alice`.
- **`/root` — root's home.** Note: `/root` ≠ `/`. `/` is the root directory; `/root` is the root user's home, separate from `/home`.
- **`/usr` — installed software.** `bin/` executable programs (ls, grep, python3), `lib/` libraries, `share/` shared resources (doc, man, zoneinfo). Installing a package spreads it out: program in `/usr/sbin/nginx`, settings in `/etc/nginx/`, logs in `/var/log/nginx/`. On many modern distributions (merged on Ubuntu since 19.04), `/bin`, `/sbin` and `/lib` are symbolic links to locations inside `/usr`.
- **`/opt` — add-on software.** Third-party applications, commonly with all their files in one folder (e.g. `/opt/acme-app/` with its own `bin/`, `lib/`, `share/`).
- **`/dev` — devices.** Linux represents devices through special files: storage drives (`/dev/sda`, block special), terminals (`/dev/tty`, character special), and virtual devices like `/dev/null`, which discards all input — nothing comes back (`echo hi > /dev/null`).
- **`/proc` — virtual, made live by the kernel.** Not stored on disk. Exposes running processes (one folder per process: `1/` systemd, `2/` kthreadd) and kernel info (`cpuinfo`, `meminfo`, `uptime`, `version`). Files show 0 bytes on disk — the kernel writes them as you read. Try `head -2 /proc/cpuinfo` and `head -3 /proc/meminfo`.
- **`/sys` — virtual.** A live view, not stored files: `devices/` (every device the kernel found), `bus/` drivers (`bus/pci/drivers/`), `kernel/` other kernel objects. For example, `ls /sys/class/net` shows your network interfaces (`enp0s25` Ethernet, `lo` loopback).
- **`/run` — runtime, in RAM (tmpfs).** Temporary runtime information: process ID files (`crond.pid` holds a service's PID) and service sockets (`dbus/system_bus_socket`). Normally cleared at reboot — empty until services recreate it.
- **`/tmp` — scratch space.** Temporary files; any user or program can write here (`mktemp` creates one). Don't store anything important here: emptied at every boot, and files unused for 30 days may be removed automatically.
- **`/boot` — startup files.** Needed during system startup: `vmlinuz` (the Linux kernel), `initrd.img` (initial RAM filesystem), `grub/`, `efi/`. Boot order: power on → firmware → GRUB bootloader → Linux kernel → system running.
- **`/mnt` and `/media` — mount points.** Where a device joins the tree: `/mnt` for manual mounts (extra disks), `/media/<user>/` for removable storage like USB sticks.

### When something breaks, look in

| Problem | Look in |
| :--- | :--- |
| Configuration | `/etc` |
| Logs / application errors | `/var/log` |
| Process information | `/proc` |
| Hardware / device information | `/dev` and `/sys` |

> 💡 The important thing isn't memorising every directory — it's knowing where to look when something goes wrong. Stop memorising, start understanding.

## Essential Linux commands

The commands you will use every day:

| Command | What it does |
| :--- | :--- |
| `pwd` | Show current directory |
| `ls` | List files and folders |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `touch` | Create an empty file |
| `cp` | Copy files or folders |
| `mv` | Move or rename files |
| `rm` | Delete files |
| `cat` | Show file contents |
| `clear` | Clear the terminal |
| `exit` | Close the terminal or shell |

## Users, permissions & ownership

Permissions decide who can do what.

**Users:**

- **root** — superuser with admin access
- **normal users** — limited access

**Permission groups:** owner · group · others

**Permission types:** `r` = read · `w` = write · `x` = execute

**Example:** `-rwxr-xr--`

- owner = `rwx`
- group = `r-x`
- others = `r--`

## Linux tools for DevOps

Linux powers modern infrastructure — used in cloud servers, CI/CD, Docker, Kubernetes, and automation.

**Package management:**

- `apt-get install <package-name>` (Debian/Ubuntu)
- `yum install <package-name>` (RHEL/CentOS, older)
- `dnf install <package-name>` (Fedora/RHEL)
- Also: `pacman`, `zypper`, `snap`, `flatpak`

**Processes & files:**

- `ps` — show running processes
- `top` — live system usage
- `kill` — stop a process
- `htop` — better system monitor
- `tar -cvf` — create archive
- `tar -xvf` — extract archive
- `gzip` / `gunzip` — compress and decompress files

**Important concepts:**

- **Shell script** — executable command file
- **Cron job** — scheduled task
- **Log files** — usually in `/var/log`
- **SSH** — remote login
- **sudo** — run commands with elevated privileges

## CRUD operations in Linux

Think of Linux actions as Create, Read, Update, and Delete — on files, directories, and file content.

**Create:**

- `touch filename.txt`
- `echo "Hello, Linux!" > hello.txt`
- `mkdir foldername`
- `mkdir -p devops/scripts/yaml`

**Read:**

- `cat filename.txt`
- `less filename.txt`
- `more filename.txt`
- `head filename.txt`
- `tail filename.txt`
- `ls` / `ls -l` / `ls -a`

**Update:**

- `echo "New line" >> file.txt`
- `nano filename.txt`
- `vim filename.txt`
- `sed -i 's/old/new/g' filename.txt`
- `mv oldname.txt newname.txt`

**Delete:**

- `rm filename.txt`
- `rm -r foldername`
- `rm -rf foldername`

### Practice exercise

Practice once, remember forever:

```bash
mkdir devops_practice
cd devops_practice
touch inventory.txt
echo "Server1: 192.168.1.1" >> inventory.txt
echo "Server2: 192.168.1.2" >> inventory.txt
sed -i 's/192.168.1.2/10.0.0.2/' inventory.txt
rm inventory.txt
```

**Useful extras:**

- Read one line: `sed -n '3p' filename.txt` or `awk 'NR==3' filename.txt`

## Vim editor — quick notes

Master the modal editor. Vim is a lightweight, powerful, scriptable text editor used in Linux and DevOps workflows.

**3 primary modes:**

- **Normal Mode** — navigation, deleting, copying
- **Insert Mode** — typing and editing text
- **Command-line Mode** — save, quit, search, run commands

**Enter or exit:**

| Mode | How to enter / exit |
| :--- | :--- |
| Normal Mode | Press `Esc` to return |
| Insert Mode | Press `i`, `I`, `a`, `A`, `o`, `O` (in Normal Mode) |
| Command-line Mode | Press `:` from Normal Mode |

**Normal mode actions:**

| Key(s) | Action |
| :--- | :--- |
| `h` `j` `k` `l` | Move cursor (left, down, up, right) |
| `w` / `b` | Next or previous word |
| `0` / `$` | Start or end of line |
| `gg` / `G` | Top or bottom of file |
| `dd` | Delete line |
| `yy` | Copy line |
| `p` | Paste |
| `u` | Undo |
| `Ctrl+r` | Redo |

## Bonus: Linux in real work

| Task | Linux command |
| :--- | :--- |
| Create a config file | `touch nginx.conf` |
| Read server logs | `less /var/log/syslog` |
| Update deployment YAML | `nano deployment.yaml` |
| Delete temporary files | `rm -rf /tmp/*` |
| Move backup | `mv backup.tar.gz /mnt/backup/` |

---

## 👥 User management

| Command | What it does |
| :--- | :--- |
| `whoami` | Current username |
| `id` | UID, GID and groups (permission troubleshooting) |
| `sudo adduser john` | Create a user interactively (home directory, group, password) |
| `sudo passwd john` | Set/change a user's password (non-root users change only their own) |
| `sudo deluser john` | Delete a user; `--remove-home` also deletes the home directory |
| `sudo usermod -aG sudo john` | Add user to a group (`-a` append, do not remove others) |
| `groups john` | Show a user's groups |

User must log out and back in for group changes to take effect. **Common groups:** `sudo` administrative privileges · `plugdev` access to device files · `dip` system software installation · `video` access to video devices. **User files:** `/etc/passwd` account information · `/etc/shadow` encrypted passwords (root only) · `/etc/group` group information.

> ⚠️ Root has full access — always use `sudo` for administrative commands, and be careful deleting users: data can be lost.

## 🧭 Navigation extras

- `clear` (or **Ctrl + L**) clears the screen; `reset` resets the terminal — neither deletes files or history
- `cd` / `cd ~` home · `cd ..` up one level · `cd ../..` up two · `cd /` root · `cd -` previous directory · `cd /path/to/folder` absolute path · `cd ~/folder` inside your home
- `pwd` shows where you are; `ls -la` lists everything including hidden files
- Linux is case-sensitive: `Documents` ≠ `documents`. Tab autocompletes folder names
- ⚠️ No Recycle Bin in Linux by default — `rm -r` deletes permanently

## ⌨️ Terminal shortcuts

| Shortcut | Action | Shortcut | Action |
| :--- | :--- | :--- | :--- |
| Ctrl + Alt + T | Open terminal | Ctrl + Shift + T | New terminal tab |
| Ctrl + Shift + W | Close tab | Ctrl + Shift + C / V | Copy / paste in terminal |
| Ctrl + L | Clear screen | Ctrl + C | Stop/cancel command |
| Ctrl + D | Exit shell / end input | Ctrl + Z | Suspend command |
| Ctrl + A / E | Beginning / end of line | Ctrl + U / K | Delete to beginning / to end |
| Ctrl + W | Delete previous word | ↑ / ↓ | Command history |
| Tab | Autocomplete | Tab ×2 | Show all possibilities |
| Ctrl + Alt | Release mouse/keyboard from a VMware guest | | |

> In the terminal, Ctrl + C stops a command — copying is Ctrl + Shift + C.

**More essentials:** Ctrl + R search earlier commands (reverse history search) · `!!` run the previous command again (classic: `sudo !!`) · `exit` close the current shell · `jobs` display shell jobs · `bg` continue a paused job in the background · `fg` return a job to the foreground

## 📦 File packing & compression

| Command | What it does |
| :--- | :--- |
| `tar cf archive.tar files/` | Bundle files into an archive |
| `tar xf archive.tar` | Unpack an archive |
| `tar tf archive.tar` | View archived file names |
| `gzip file` | Compress a file as `.gz` |
| `gunzip file.gz` | Restore a compressed file |

Common combo: `tar czf archive.tar.gz files/` create compressed · `tar xzf archive.tar.gz` extract compressed.

## ⚙️ Process management

`ps aux` list all running processes · `kill PID` request process termination · `killall name` stop processes matching a name · `jobs` / `bg` / `fg` shell job control (above)

*Compiled from study material collected by Radu; original series by DataWarlord Official (@datawarlord_official), filesystem deep-dive by SecureByDefault (@securebydefault.io), terminal/navigation/user-management charts by @linux_learning_hub.*

Made by Encryption Enchanter — Petcu Radu Valentin
