# 🗺️ Nmap Cheat Sheet — Encryption Enchanter

How to scan a network like a professional.

> ⚠️ **Disclaimer — Ethical use only.** Use Nmap only on your own network or with explicit written permission. Scanning systems you don't own without authorisation is illegal. This cheat sheet is for learning and authorised security testing only. Nmap is a defence tool, not an attack tool.

## 🎯 Basic scans

- `nmap 192.168.1.1` — Scan the common ports
- `nmap 192.168.1.1-100` — Scan 100 IP addresses
- `nmap 192.168.1.0/24` — Scan the whole network
- `nmap scanme.nmap.org` — Scan a domain (official test target)

## 🔍 Detailed scans

- `nmap -sV 192.168.1.1` — Detect service versions
- `nmap -A 192.168.1.1` — Aggressive scan: OS, versions, scripts
- `nmap -O 192.168.1.1` — Detect the operating system
- `nmap -Pn 192.168.1.1` — Skip ping, scan directly

## ⚡ Fast / stealth scans

- `nmap -F 192.168.1.1` — Fast scan, common ports only
- `nmap -sS 192.168.1.1` — Stealth SYN scan, harder to detect
- `nmap -T4 192.168.1.1` — Faster timing
- `nmap -p 80,443 192.168.1.1` — Scan only ports 80 and 443

## 📄 Saving results

- `nmap -oN result.txt 192.168.1.1` — Save to a text file
- `nmap -oX result.xml 192.168.1.1` — Save as XML

## ⚠️ Rules

- Scan **only** your own network, or with permission!
- Nmap is a defence tool, not an attack tool.
- Never scan other people's IPs without agreement — it's illegal!

---

Made by Encryption Enchanter — Petcu Radu Valentin
