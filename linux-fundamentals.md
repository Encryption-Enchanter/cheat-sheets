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

| Folder | Purpose |
| :--- | :--- |
| `/` | Root of the file system |
| `/home` | User folders |
| `/bin` | Essential command binaries |
| `/etc` | System configuration files |
| `/var` | Variable files, especially logs |
| `/tmp` | Temporary files |
| `/usr` | User programs and libraries |
| `/root` | Home directory of the root user |
| `/dev` | Device files |
| `/proc` | System and process information |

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

*Compiled from study material collected by Radu; original series by DataWarlord Official (@datawarlord_official).*

Made by Encryption Enchanter — Petcu Radu Valentin
