# 🐉 Kali Linux Tools by Category — Encryption Enchanter

Essential Kali tools organised by category, with the command that starts each one.

> ⚠️ **Disclaimer — Ethical use only.** Use these tools only on your own systems, in your own lab, or with explicit written permission for authorised security testing. Unauthorised access is illegal in most countries, including Romania/EU.

## 🔭 Information gathering

- **Nmap** — `nmap -A target.com` — network scanning and service detection
- **theHarvester** — `theHarvester -d target.com` — emails, subdomains and hosts from public sources
- **Amass** — `amass enum -d target.com` — subdomain enumeration
- **Recon-ng** — `recon-ng` — modular reconnaissance framework
- **WhatWeb** — `whatweb target.com` — identify web technologies
- **DNSRecon** — `dnsrecon -d target.com` — DNS enumeration
- **Subfinder** — `subfinder -d target.com` — passive subdomain discovery
- **Assetfinder** — `assetfinder --subs-only target.com` — related domains and subdomains

## 🛡️ Vulnerability analysis

- **Nessus** — `nessus` — commercial vulnerability scanner (Tenable)
- **OpenVAS** — `openvas-start` — open-source vulnerability scanner
- **Nikto** — `nikto -h target.com` — web server scanner
- **Wapiti** — `wapiti -u target.com` — web application vulnerability scanner
- **Nuclei** — `nuclei -u target.com` — template-based vulnerability scanning
- **WPScan** — `wpscan --url target.com` — WordPress vulnerability scanner
- **Skipfish** — `skipfish -o output target.com` — web application reconnaissance scanner

## 🌐 Web application analysis

- **Burp Suite** — `burpsuite` — intercepting proxy and web testing platform
- **OWASP ZAP** — `zaproxy` / `zap.sh -daemon -port 8080` — free intercepting proxy and scanner
- **SQLmap** — `sqlmap -u target.com` — automated SQL injection testing
- **Commix** — `commix -u target.com` — command injection testing
- **Gobuster** — `gobuster dir -u target.com -w wordlist.txt` — directory and file brute-forcing

## 📶 Wireless analysis

- **Airgeddon** — `airgeddon` — multi-use wireless auditing framework
- **Aircrack-ng** — `aircrack-ng capture.cap` — crack WEP/WPA keys from a capture
- **Airodump-ng** — `airodump-ng wlan0mon` — capture wireless traffic
- **Aireplay-ng** — `aireplay-ng --deauth 10 -a BSSID wlan0mon` — inject wireless frames
- **Airmon-ng** — `airmon-ng start wlan0` — enable monitor mode
- **Kismet** — `kismet` — wireless network detector and sniffer
- **Reaver** — `reaver -i wlan0mon -b BSSID -vv` — WPS brute-force attack
- **Wifite** — `wifite --kill` — automated wireless auditing

## 🔑 Password auditing

- **Hydra** — `hydra -L users.txt -P pass.txt target` — online login brute-forcing
- **John the Ripper** — `john --wordlist=rockyou.txt hash.txt` — offline password cracking
- **Hashcat** — `hashcat -m 0 hash.txt rockyou.txt` — GPU password cracking
- **Medusa** — `medusa -h target -U users.txt -P pass.txt` — parallel login brute-forcing
- **CeWL** — `cewl target.com -w wordlist.txt` — build a wordlist from a website
- **Crunch** — `crunch 8 12 abc123 -o list.txt` — generate wordlists
- **RSMangler** — `rsmangler --file wordlist.txt --output mutated.txt` — mutate wordlists
- **Ophcrack** — `ophcrack -g -f hashes.txt` — Windows password cracking with rainbow tables

## 💥 Exploitation tools

- **Metasploit** — `msfconsole` — exploitation framework
- **BeEF** — `beef-xss` — browser exploitation framework
- **RouterSploit** — `routersploit` — router and embedded device exploitation
- **Exploit-DB / Searchsploit** — `searchsploit <keyword>` — search public exploits offline
- **PowerSploit** — PowerShell post-exploitation modules

## 🔬 Digital forensics

- **Autopsy** — `autopsy` — graphical disk forensics platform
- **Volatility** — `volatility -f mem.raw` — memory forensics
- **Foremost** — `foremost -i disk.img -o out/` — recover deleted files
- **Scalpel** — `scalpel disk.img -o out/` — file carving
- **Bulk Extractor** — `bulk_extractor disk.img -o out/` — extract artefacts from disk images
- **Binwalk** — `binwalk -e firmware.bin` — analyse and extract embedded files
- **Strings** — `strings file.bin` — extract readable text from binaries
- **ExifTool** — `exiftool image.jpg` — read file metadata

## 🎯 Vulnerability scanning (extra)

- **Vulnscan** — `vulnscan --url target.com` — vulnerability scanning
- **Masscan** — `masscan -p1-65535 target.com` — high-speed port scanning
- **Unicornscan** — `unicornscan -mT target.com` — asynchronous port scanning
- **Arachni** — `arachni target.com` — web application security scanner

---

*Compiled from study material collected by Radu; original series by Anastasis Vasileiadis (@anastasis_king), Windows list by @fsocietysector.*

Made by Encryption Enchanter — Petcu Radu Valentin
