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

## 🧱 Basic command syntax

```
nmap [scan type] [options] [target]
```

Example: `nmap -sS -p 22,80 10.0.0.5 -oN scan.txt`

**Target specification:** `nmap 10.0.0.5` one host · `nmap 10.0.0.5 10.0.0.6` listed hosts · `nmap 10.0.0.1-50` IP range · `nmap 10.0.0.0/24` whole subnet · `nmap -iL targets.txt` targets from file · `--exclude 10.0.0.1` skip listed hosts.

**Common scan techniques:** `-sS` TCP SYN ("stealth"), fast, default as root · `-sT` TCP connect, no root needed · `-sU` UDP scan, slower · `-sA` TCP ACK scan, maps firewall rules.

**Host discovery:** `-sn` ping sweep only · `-Pn` skip discovery, treat host as up · `-PS22,80` TCP SYN ping on chosen ports · `-PA80` TCP ACK ping · `-PR` ARP ping (local network only) · `-n` no DNS lookups (faster).

**Timing:** `-T0` Paranoid, extremely slow · `-T1` Sneaky, very slow · `-T2` Polite, slower, less bandwidth · `-T3` Normal, default · `-T4` Aggressive, faster, good on reliable networks · `-T5` Insane, very fast, can miss results.

**Beginner examples:** `nmap -A 10.0.0.5` versions+OS+scripts+traceroute · `nmap -sV -p 80,443 10.0.0.5` web service versions · `nmap -O 10.0.0.5` guess the OS · `nmap -sC -sV -oA lab 10.0.0.0/24` default scripts + versions, saved · `nmap -sn 10.0.0.0/24` hosts up, no port scan · `nmap -T4 -F 10.0.0.0/24` quick subnet scan.

## 🔍 Discovery, ports & detection

| Goal | Syntax |
| :--- | :--- |
| Ignore discovery (treat host as up) | `nmap -Pn <target>` |
| Host discovery only | `nmap -sn <target>` (old name: `-sP`) |
| Scan a single port | `nmap -p <port> <target>` |
| Scan a range of ports | `nmap -p <first>-<last> <target>` |
| Scan all 65535 ports | `nmap -p- <target>` |
| TCP and UDP ports together | `nmap -p U:<port>,T:<port> <target>` |
| Fast port scan | `nmap -F -v <target>` |
| No randomised port order | `nmap -r -v <target>` |
| Top N ports | `nmap --top-ports <N> -v <target>` |
| Port ratio scan | `nmap --port-ratio <0-1> -v <target>` |
| Service detection | `nmap -sV <target>` |
| Light service detection | `nmap -sV --version-intensity 0 <target>` |
| Aggressive service detection | `nmap -sV --version-intensity 5 <target>` |
| OS detection | `nmap -O <target>` |
| OS detection, limited tries | `nmap -O --max-os-tries <N> <target>` |
| OS detection, promising hosts only | `nmap -O --osscan-limit <target>` |
| OS detection, guess aggressively | `nmap -O --osscan-guess <target>` (alias `--fuzzy`) |
| OS via SMB script | `nmap --script smb-os-discovery <target>` |

## 📜 NSE scripts

| Goal | Syntax |
| :--- | :--- |
| Default safe scripts | `nmap -sC <target>` |
| Help for a script | `nmap --script-help=<scriptname>` |
| Specific script | `nmap --script=<scriptname>.nse <target>` |
| Set of scripts | `nmap --script="http-*" <target>` |
| Script arguments | `nmap --script=<scriptname> --script-args=<args> <target>` |

## 💾 Output formats

| Format | Syntax |
| :--- | :--- |
| Normal | `nmap -oN file.txt <target>` |
| XML | `nmap -oX file.xml <target>` |
| Grepable | `nmap -oG file.txt <target>` |
| Script-kiddie (joke format) | `nmap -oS file.txt <target>` |
| All formats | `nmap -oA basename <target>` |

## 🚪 Port-knocking

An obfuscation-as-security technique: a service port stays closed until the client "knocks" on a secret sequence of ports. Brute-forcing the knock sequence looks like:

```bash
for x in {1..10000}; do nmap -Pn -p $x <server_ip>; done
```

- Scan **only** your own network, or with permission!
- Nmap is a defence tool, not an attack tool.
- Never scan other people's IPs without agreement — it's illegal!

---

Made by Encryption Enchanter — Petcu Radu Valentin
