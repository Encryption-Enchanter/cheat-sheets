# 🔎 Linux Investigation — Encryption Enchanter

15 Linux commands to investigate suspicious activity on your own server.

> ⚠️ **Safety reminder:** Preserve evidence before making changes. Investigate only systems you own or are authorised to examine.

## 👤 Who accessed my server?

- `who -a` — Display recorded login and system session information
- `loginctl list-sessions` — List current sessions managed by systemd-logind
- `last -i` — Review login history with IP addresses
- `sudo lastb -i` — Review recorded failed logins with IP addresses
- `sudo journalctl -t sshd -n 50` — Review the latest 50 log entries tagged sshd

## ⚙️ What is running on my server?

- `ps -eo pid,ppid,user,args` — Inspect processes, parent IDs, owners and arguments
- `sudo ss -tulpn` — Identify listening ports and their associated processes
- `sudo ss -tpn state established` — Inspect established TCP connections and their processes
- `sudo readlink /proc/PID/exe` — Identify the executable associated with a process
- `sudo lsof -p PID` — Inspect files and sockets opened by a specific process

> 💡 **Pro tip:** Replace `PID` with the actual process ID. An unfamiliar process is not automatically malicious.

## 🔑 Could someone still have access?

- `cat ~/.ssh/authorized_keys` — Review authorised SSH keys for your current account
- `sudo crontab -l` — Inspect scheduled tasks configured for root
- `ls -la /etc/cron.d` — Inspect system-wide cron configuration files
- `systemctl list-timers --all` — Review loaded scheduled systemd timers
- `sudo journalctl -t sudo -n 50` — Review the latest 50 log entries tagged sudo

---

## 🐧 The /proc filesystem

`/proc` is a virtual filesystem: the kernel exposes live system and process information as files you can simply `cat`.

**System-wide:**

| Path | What it shows |
| :--- | :--- |
| `/proc/cmdline` | Kernel parameters passed during boot |
| `/proc/cpuinfo` | CPU details (model, cores, speed) |
| `/proc/diskstats` | Disk I/O stats (read/write requests, bytes, time) |
| `/proc/filesystems` | Supported filesystem types |
| `/proc/interrupts` | Interrupt counts per CPU |
| `/proc/loadavg` | Load averages over 1, 5 and 15 minutes |
| `/proc/meminfo` | Memory usage (total, free, buffers) |
| `/proc/mounts` | Mounted filesystems (type, mount point) |
| `/proc/stat` | Overall system stats (CPU, interrupts, context switches) |
| `/proc/swaps` | Active swap spaces (size, used) |
| `/proc/uptime` | System uptime and idle time |
| `/proc/version` | Kernel version and build information |

**Network:** `/proc/net/dev` per-interface stats (RX/TX packets, bytes, errors) · `/proc/net/tcp` IPv4 TCP sockets (addresses, ports, states, queues) · `/proc/net/route` kernel IPv4 routing table · `/proc/net/sockstat` socket statistics (allocated, orphaned).

**Per process** (`/proc/[PID]/`): `cmdline` command-line arguments · `io` I/O stats · `maps` memory layout (code, data, libraries) · `stat` process statistics (CPU time, memory, state) · `status` detailed status (state, memory, threads) · `fd/` open file descriptors · `net/` network namespace info.

**Kernel tuning:** `/proc/sys/net/ipv4/conf/eth0/` — IPv4 settings of an interface (writable; this is where `sysctl` values live).

## 🛡️ Cybersecurity toolkit

| Command | What it does |
| :--- | :--- |
| `lynis audit system` | Audit system security |
| `clamscan -r .` | Scan files for malware (ClamAV) |
| `sha256sum file` | Calculate file hash |
| `ss -tuln` | List listening ports |
| `sudo ufw status` | Check firewall rules |
| `last` | Review login history |
| `sudo chage -l user` | Check password expiry |
| `getfacl file` | View file permissions (ACLs) |
| `sudo lsof -i` | Find network processes |
| `journalctl -p err` | Review system errors |

## 📋 Log files that tell you everything

**journalctl** — start here. `journalctl -p err` errors and above (priority levels: emerg, alert, crit, err, warning, notice, info, debug); add `--since today` for just today. `journalctl -xe` is the first command when a service fails to start: `-x` adds catalog explanations, `-e` jumps to the end. Filter by service and time: `journalctl -u sshd --since "1 hour ago"`. Previous boot: `journalctl -b -1` shows what happened before the reboot that "fixed" it.

**/var/log/messages** — the catch-all log (kernel, services, network; RHEL-family, written by rsyslog from journald). `tail -f /var/log/messages` follow live; `grep NetworkManager /var/log/messages` search a service. On Debian/Ubuntu the equivalent is `/var/log/syslog`.

**/var/log/secure** — authentication, sudo, PAM (RHEL-family; Debian/Ubuntu: `/var/log/auth.log`). `grep "Failed password" /var/log/secure` failed SSH attempts — if someone brute-forced your server, this file tells you. `grep "sudo:" /var/log/secure` successful sudo usage.

**/var/log/audit/audit.log** — SELinux and security events. Don't read it raw: `ausearch -m avc -ts recent` for recent SELinux denials, pipe to `audit2why` to understand why and get the fix.

**Kernel:** `dmesg -T | tail -30` — human-readable timestamps instead of seconds since boot.

**Login history:** `last` who logged in successfully (reads `/var/log/wtmp`); `lastb` who failed (reads `/var/log/btmp`); `last reboot` reboot times. Both files are binary — don't `cat` them.

*Compiled from study material collected by Radu; original series by @DyogoCodes, /proc chart by Dan Nanni (study-notes.org), log-files series by Haruna Adoga (@haruna_adoga).*

Made by Encryption Enchanter — Petcu Radu Valentin
