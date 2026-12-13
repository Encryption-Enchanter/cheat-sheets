# 🐧 Linux Commands Cheat Sheet — Encryption Enchanter

The commands I use daily in cybersecurity.

## 📁 Navigation & files

- `pwd` — Where am I now?
- `ls -la` — List all files, including hidden ones
- `cd /etc` — Enter the /etc folder
- `mkdir project` — Create a folder
- `rm -rf folder` — Delete a folder (CAREFUL!)
- `cp file backup` — Copy
- `mv old new` — Move / rename
- `cat file.txt` — Show contents
- `nano file.txt` — Edit a file

## 🔍 Search & info

- `find / -name "*.txt"` — Find .txt files
- `grep -r "password" .` — Search for the text "password" in files
- `ps aux` — What processes are running?
- `top` — Live monitor
- `df -h` — Free disk space
- `free -h` — RAM memory

## 🌐 Networking — CCNA / Security

- `ip a` — My IP address
- `ping 8.8.8.8` — Do I have internet?
- `ss -tuln` — Which ports are open?
- `curl ifconfig.me` — My public IP
- `traceroute google.com` — Which route does the connection take?

## 📦 Updates — Debian / Ubuntu

- `sudo apt update && sudo apt upgrade -y`
- `sudo apt install nmap`

## 📦 Updates — Arch

- `sudo pacman -Syu`
- `sudo pacman -S nmap`

## 📦 Updates — Fedora

- `sudo dnf update -y`
- `sudo dnf install nmap`

## 🔐 Permissions

- `chmod +x script.sh` — Make the script executable
- `sudo su` — Become root
- `whoami` — Who am I?

## 🛠️ Nmap

- `nmap -sV 192.168.1.1` — Scan ports + versions
- `nmap -A 192.168.1.1` — Full aggressive scan

> ⚠️ Scan only your own network or with explicit permission. See the disclaimer in the [README](README.md).

---

Made by Encryption Enchanter — Petcu Radu Valentin
