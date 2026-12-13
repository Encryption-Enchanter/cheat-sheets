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

*Compiled from study material collected by Radu; original series by @DyogoCodes.*

Made by Encryption Enchanter — Petcu Radu Valentin
