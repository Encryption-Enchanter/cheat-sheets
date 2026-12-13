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
- `nmap -oA results TARGET` — Save all major formats

## 🧰 Full command reference

| Command | Description |
| :--- | :--- |
| `nmap TARGET` | Basic target scan |
| `nmap -sS TARGET` | TCP SYN scan |
| `nmap -sT TARGET` | TCP connect scan |
| `nmap -sU TARGET` | UDP port scan |
| `nmap -sV TARGET` | Service version detection |
| `nmap -O TARGET` | Operating system detection |
| `nmap -A TARGET` | Advanced detection scan |
| `nmap -sn TARGET` | Host discovery only |
| `nmap -Pn TARGET` | Skip host discovery |
| `nmap -F TARGET` | Fast port scan |
| `nmap -p 80,443 TARGET` | Scan specific ports |
| `nmap -p- TARGET` | Scan all TCP ports |
| `nmap --top-ports 100 TARGET` | Scan 100 common ports |
| `nmap -sC TARGET` | Default NSE scripts |
| `nmap --script safe TARGET` | Run safe NSE scripts |
| `nmap --script-help default` | Display NSE script help |
| `nmap -T4 TARGET` | Faster timing profile |
| `nmap -6 TARGET` | IPv6 scanning |
| `nmap -v TARGET` | Verbose output |
| `nmap --open TARGET` | Show open or possibly open ports |
| `nmap --reason TARGET` | Explain port states |
| `nmap -n TARGET` | Disable DNS resolution |
| `nmap -oN scan.txt TARGET` | Save normal output |
| `nmap -oX scan.xml TARGET` | Save XML output |
| `nmap -oA results TARGET` | Save all major formats |

## ⚠️ Rules

## 📶 Who's on your Wi-Fi?

Find all devices on your own network — ping scan, host discovery only, no port scan (fast & safe, great for home networks and troubleshooting):

```bash
sudo nmap -sn 192.168.1.0/24
```

- `sudo` — run with admin (root) privileges (needed on Linux/macOS)
- `-sn` — ping scan: which hosts are up, nothing more
- `192.168.1.0/24` — the network range to scan (use your own router's range)

## 🎯 Target syntax

| Goal | Syntax |
| :--- | :--- |
| Scan an IP | `nmap <target-ip>` |
| Scan a host | `nmap www.example.com` |
| Scan a range of IPs | `nmap <ip-address-range>` |
| Scan a subnet | `nmap <ip-address>/24` |
| Scan targets from a text file | `nmap -iL <list.txt>` |

- Scan **only** your own network, or with permission!
- Nmap is a defence tool, not an attack tool.
- Never scan other people's IPs without agreement — it's illegal!

---

Made by Encryption Enchanter — Petcu Radu Valentin
