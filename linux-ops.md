# 🐧 Linux Ops — Encryption Enchanter

Everyday Linux server commands: navigation, files, logs, permissions, processes, disk, memory and requests.

## 01 — Find any file fast

Use `pwd`, `ls`, `cd` and `find` on any server.

- `pwd` — Check location
- `pwd -P` — Show the real path
- `ls -lah` — List files, including hidden ones and sizes
- `ls -ltr` — List by time, oldest first
- `cd /var/log` — Change folder
- `cd -` — Go to the last folder
- `cd ~` — Go home
- `find /var -size +1G` — Find big logs
- `find . -mmin -10` — Find new files (changed in the last 10 minutes)
- `find . -name '*.log'` — Find files by name

> 💡 Navigation basics that speed up every server task.

## 02 — Read every column of `ls -l`

Each line holds seven facts about one file.

- **First letter: file type** — `-` means file, `d` means folder, `l` means link
- **Next 9 letters: permissions** — three sets of `rwx`: owner, group, then others
- **Hard links** — the number after the permissions counts hard links
- **Owner and group** — fix the wrong owner with `chown app:app file`
- **Size in bytes** — add `-h` to read `12M` instead of `12582912`
- **Last change time (mtime)** — `ls -lt` puts the newest changed file on top

> 💡 Decode `ls -l` like a pro.

## 03 — Four ways to read a file

Pick the tool by the size of the file.

- `cat -n app.conf` — **cat** prints the whole file, with line numbers. Best for small files
- `less app.log`, then `/error` — **less** opens a big file one screen at a time; `/error` searches inside
- `head -n 50 app.log` — **head** shows the first lines of a file
- `tail -F app.log` — **tail -f** prints new log lines as they are written

> 💡 Choose the right file-reading command every time.

## 04 — Search logs with grep

Find the lines you need, then count them.

**Search a folder** — every file, with line numbers:

- `grep -rn TODO src/`
- `grep -rl redis .`

**Filter the noise** — skip noise, see what came next:

- `grep -i error a.log`
- `grep -v DEBUG a.log`
- `grep -A5 panic a.log`

**Count lines** — know how big the problem is:

- `grep -c 500 a.log`
- `wc -l a.log`

**Rank the top IPs** — most common values first:

```bash
cut -d' ' -f1 a.log | sort | uniq -c | sort -rn | head -5
```

> 💡 Search logs faster and spot issues sooner.

## 05 — Set permissions with chmod

Two ways to write the same rule.

**Letters** — changes only the bit you name:

- `chmod u+x run.sh` — `u+x` lets the owner run the file
- `chmod g-w file` — `g-w` stops the group from writing

**Numbers** — replaces all bits at the same time:

- `r=4, w=2, x=1` — add them per group
- `644` for files, `755` for scripts
- `chmod 600 .env` — only the owner can read/write

> ⚠️ **Never use 777.** Any user can then change your file.

**What rwx means — files vs directories** (the part most tutorials skip):

| Bit | Value | On a file | On a directory |
| :--- | :--- | :--- | :--- |
| `r` | 4 | Read it | List what's inside |
| `w` | 2 | Change it | Create and delete entries |
| `x` | 1 | Run it | Enter it (`cd`) |

**Each digit is a different group** — owner, group, others:

- `755` = `rwx` owner, `r-x` group, `r-x` others
- `644` = `rw-` owner, `r--` group, `r--` others

New files often start at 644 and folders at 755 because of `umask 022`. Some distros use 002 for users.

**Where you'll see them:**

| Mode | Used for |
| :--- | :--- |
| `600` | SSH private keys, secrets |
| `644` | Config and text files |
| `700` | Private scripts, `~/.ssh` |
| `755` | Programs, shared folders |
| `777` | Avoid — everyone can write |

**The hidden first digit — special bits:**

| Value | Bit | Meaning |
| :--- | :--- | :--- |
| 4 | **SUID** | Runs as the file's owner. `passwd` is 4755 |
| 2 | **SGID** | On a folder, new files inherit its group. 2770 for team folders |
| 1 | **Sticky** | On a folder, you can only delete your own files |

**Why `/tmp` is 1777:** `drwxrwxrwt` — everyone can create files, and the `t` (sticky bit) stops you deleting anyone else's. Check with `stat -c %a /tmp` (prints 1777) or `ls -ld /tmp` (look for the `t` at the end).

## 06 — See and stop processes

Find a process, watch it, then end it safely.

**List processes** — find PID, user and memory use:

- `ps aux --sort=-%mem`
- `ps -ef --forest`

**Watch live load** — press `M` in top to sort by RAM:

- `top -o %MEM`
- `top -p 1234`
- `top -b -n 1`

**Find by name** — get the PID from a name:

- `pgrep -a node`
- `pgrep -u www-data`

**Stop a process** — TERM lets it clean up first:

- `kill 1234`
- `kill -9 1234`
- `pkill -f gunicorn`

> 💡 Inspect processes safely before you kill them.

## 07–08 — Disk & RAM quick checks

Find what fills the disk and uses the RAM.

**See free space** — full inodes also stop writes:

- `df -h`
- `df -hT`
- `df -i`

**Find big folders** — sort to see the biggest first:

- `du -sh /var/log`
- `du -hd1 /var`
- `du -sh * | sort -h`

**Check memory** — read *available*, not *free*:

- `free -h`
- `free -h -s 2`

**Find held space** — deleted files can hold space:

- `lsof +L1`
- `lsof | grep deleted`

> 💡 Free disk space before it becomes an outage. Watch both disk usage and deleted-file space during incidents.

## 09 — Follow a request

Four commands show where a request stops. Check in order — the first step that fails is the problem.

1. `dig +short api.site.com` — Prints the IP. Empty means a DNS problem
2. `ss -tlnp | grep 8080` — `127.0.0.1:8080` means only local calls work
3. `curl -v api.site.com` — Shows the connect, headers and status code
4. `curl -w '%{time_total}'` — Prints total time in seconds, like `0.042`

> 💡 Trace every request step by step.

## Troubleshooting quick reference — 15 commands

**System & process diagnostics:** `top`, `htop`, `ps aux`, `df -h`, `free -h`

**System services & logs:**

- `systemctl status ssh` — Manage and check service status (SSH, Nginx...)
- `journalctl -xe` — System logs with detailed errors
- `journalctl -u <service>` — Logs for a specific service
- `dmesg | less` — Kernel messages (hardware, drivers, errors)
- `ss -tuln` — Open network ports and listening services
- `netstat -tulnp` — Network connections, ports and related processes

**Files, analysis & connectivity:**

- `grep -i "error" /var/log/*` — Search for errors in files and logs
- `find / -name "file.txt"` — Find files by name, size or type
- `tail -f /var/log/syslog` — Follow live logs in real time
- `ping -c 4 8.8.8.8` — Test network connectivity

**Network troubleshooting order (Windows or Linux):**

1. `ipconfig /all` (Windows) — IP address, subnet mask, default gateway, DNS servers; start here if one device loses connectivity
2. `ping` — Does the device respond, and how fast? Ping your default gateway first for local connectivity; a timeout can also mean ping traffic is blocked
3. `tracert` / `traceroute` — The hops traffic takes toward a destination; use when you suspect a problem along the route; `*` means that hop didn't reply in time
4. `nslookup` — Does DNS resolve a hostname to an IP? Use when you can reach a server by IP but its name won't resolve

---

## ⚡ Aliases — type less

Linux aliases let you replace long commands with something much shorter:

```bash
alias update='sudo apt update && sudo apt upgrade -y'  # 38 keystrokes -> 6
alias ll='ls -lah'          # detailed directory listing
alias ports='ss -tulpn'     # check listening ports
alias logs='journalctl -xe' # system logs
alias                       # list all your aliases
```

⚠️ An alias created directly in the terminal disappears when you close the shell. Add your aliases to `~/.bashrc`, then reload it with `source ~/.bashrc` — now they'll be there every time you open the terminal. (bash reads `~/.bashrc`; zsh reads `~/.zshrc`.)

## 🌐 Network down? Don't panic

| Step | Command | What it tells you |
| :--- | :--- | :--- |
| 1. Is anything even answering? | `ping -c 4 8.8.8.8` | Splits the problem in two fast: if an IP answers, your link is alive. If nothing comes back, stop blaming the app |
| 2. What address do I really have? | `ip a` | Lists every interface with its IP and state. No address, or the wrong one, means the problem is on this box. A 169.254.x.x address means DHCP never answered |
| 3. Who is listening on which port? | `ss -tulpn` | Every open listening port and the program that owns it. Service up but unreachable? Check it is listening where you think — 127.0.0.1 means local only, 0.0.0.0 means the world |
| 4. Is DNS the culprit? | `dig example.com +short` | Asks a DNS server what IP sits behind a name. Ping works by IP but not by name? That is DNS — the cause more often than anyone admits |
| 5. Ask the website directly | `curl -I https://example.com` | Fetches only the response headers. Status code in one line: 200 is fine, 502 is a broken backend, 403 is a permissions wall |

## 🔎 Find anything fast

| Tool | Command | What it does |
| :--- | :--- | :--- |
| **find** — search files by name | `find ~ -name "*.log"` | Walks through folders and lists every file that matches a name, size or date. Searches live, so always up to date. Add `-mtime -1` for files changed in the last day |
| **grep -r** — search inside files | `grep -rn "timeout" .` | Searches text inside files, down through every folder. `-n` shows the line number, `-i` ignores upper/lower case |
| **locate** — instant search by name | `locate nginx.conf` | Looks the name up in a pre-built index, so results come back instantly. Index updates about once a day — run `sudo updatedb` if a new file is missing |
| **which** — where does this command live | `which python3` | Shows the full path of the program that runs when you type a command. Wrong version running? This shows which copy your PATH finds first |
| **fd** — find, but friendlier | `fd report` | Modern, faster alternative to find: simple syntax, colored output, no flags to remember, skips `.git` and ignored files. Install from your package manager |

*Compiled from study material collected by Radu; original series by DataWarlord Official (@datawarlord_official), permissions deep-dive by Haruna Adoga (@haruna_adoga), troubleshooting by @DyogoCodes, network tools by @comptia.tutor, find-anything-fast by @techfairyanna.*

Made by Encryption Enchanter — Petcu Radu Valentin
