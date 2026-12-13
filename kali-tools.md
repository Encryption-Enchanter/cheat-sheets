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

## 🦠 Malware analysis tools

- **Ghidra** — `ghidra` — NSA's free reverse-engineering suite
- **Radare2** — `r2 <file>` — command-line reverse engineering framework
- **Cutter** — `cutter <file>` — graphical front-end for radare2/rizin
- **Binary Ninja** — `binaryninja <file>` — commercial reverse-engineering platform
- **FLOSS** — `floss <file>` — extract obfuscated strings from malware
- **YARA** — `yara <rules.yar> <file>` — pattern matching to identify malware families
- **Volatility 3** — `volatility3 -f <mem.dmp> windows.info` — memory forensics
- **Strings** — `strings -a <file> | less` — readable text inside a binary
- **Binwalk** — `binwalk -e <file>` — extract embedded files
- **UPX** — `upx -d <file>` — unpack a UPX-packed executable

## 🕵️ OSINT tools

- **Sherlock** — `sherlock <username>` — find a username across social networks
- **Holehe** — `holehe <email>` — check which sites an email is registered on
- **Maltego** — `maltego` — graphical link analysis for investigations
- **SpiderFoot** — `sf.py -l <domain> -t all` — automated OSINT collection
- **FOCA** — `foca` — extract metadata from documents
- **RTK (Recon Toolkit)** — `rtk -d <domain> -o results/` — automated reconnaissance

## 🧬 API & parameter hunting

- `katana -u https://example.com -f qurl` — Extract URLs with parameters
- `cat urls.txt | gf xss` — Filter potential XSS vectors (also `gf sqli`, `gf ssrf`)
- `cat urls.txt | qsreplace TEST > mut.txt` — Replace all parameter values
- `cat urls.txt | unfurl -u keypairs` — Extract parameter key-value pairs
- `curl -si https://example.com/api/health` — Inspect API response & headers
- `curl -s https://example.com/openapi.json -o api.json` — Download OpenAPI specification
- `jq -r '.info.title,.info.version' api.json` — Get API name and version
- `jq -r '.paths | keys[]' api.json` — List all available API routes
- `jq -r '.servers[]?.url' api.json` — Extract API base URLs
- `jq -r '.components.schemas | keys[]' api.json` — Discover API data models
- `jq -r '.paths[].get.operationId // empty' api.json` — List GET operation IDs
- `yq '.paths | keys' openapi.yaml` — Extract API paths from YAML
- `curl -si -X OPTIONS https://example.com/api/` — Check allowed HTTP methods

## 🟨 JavaScript intelligence

- `katana -u https://example.com -jc -d 2` — Crawl and collect JS files (`-jsl` deep parsing, `-em js` enumerate assets, `-xhr -j` capture XHR/API requests)
- `gau example.com | grep -E '\.js($|\?)'` — Find JS files from archives
- `curl -s https://example.com/app.js -o app.js` — Download JS for analysis
- `rg -o 'https?://[^"\s]+' app.js | sort -u` — Extract absolute URLs
- `rg -o '/api/[A-Za-z0-9_/?=&.-]+' app.js` — Find possible API routes
- `rg -n 'fetch\(|axios\.|XMLHttpRequest' .` — Locate HTTP request logic
- `rg -n 'baseURL|apiUrl|endpoint' .` — Find API configuration
- `rg -n 'sourceMappingURL' .` / `find . -name '*.map'` — Detect source maps
- `rg -n 'Bearer |Authorization|apiKey' .` — Find auth tokens and API keys
- `rg -n 'wss?://[^"\s]+' .` — Discover WebSocket endpoints

## 🎯 Smart web fuzzing (ffuf)

- `ffuf -w dirs.txt -u https://example.com/FUZZ` — Discover hidden directories (swap wordlist for files, API endpoints, parameters `?FUZZ=1`, IDs `?id=FUZZ` for IDOR, vhosts with `-H 'Host: FUZZ'`)
- `-mc 200,301,403` — Match specific status codes
- `-ac` — Auto-filter false positives
- `-fs 4242` / `-fw 50` — Filter by response size / word count
- `-recursion` — Recursive content discovery
- `-e .php,.txt,.bak` — Test specific file extensions
- `-of csv -o hits.csv` — Export results to CSV
- `feroxbuster -u https://example.com -w dirs.txt -d 2` — Fast & recursive web scan
- `gobuster dir -u https://example.com -w dirs.txt -t 5` — Parallel directory discovery

## 🔎 Advanced text mining

- `rg -ni 'token|secret|password' src/` — Search for sensitive keywords
- `rg -n 'TODO|FIXME|DEBUG' src/` — Find developer notes in code
- `rg -o 'https?://[^"\s]+' logs/` — Extract URLs from log files
- `rg -o '\b[0-9]{1,3}(\.[0-9]{1,3}){3}\b' .` — Find IPv4 addresses (regex)
- `grep -RniE '(sql|syntax) error' logs/` — Detect error messages
- `jq -r '.[] | .url // empty' endpoints.json` — Extract URLs from JSON data
- `jq -r 'select(.status==403) | .url' scan.jsonl` — List forbidden (403) URLs
- `jq -s 'group_by(.status) | map(length)' scan.jsonl` — Count results by status code
- `awk -F/ '{print $3}' urls.txt | sort -u` — Extract unique hostnames
- `awk -F'?' '{print $1}' urls.txt | sort -u` — Remove query parameters
- `grep -Ei '\.(bak|old|zip)(\?|$)' urls.txt` — Find backup or archived files
- `sort urls.txt | uniq -c | sort -nr | head` — Show most frequent URLs
- `diff -u baseline.txt current.txt | head -80` — Compare changes

## 🌐 DNS & port intelligence

- `dig +short NS example.com` — Identify nameservers (also `MX` mail servers, `TXT`, `CAA` certificate policies)
- `dig +trace example.com` — Trace DNS delegation
- `dig -x 203.0.113.10 +short` — Reverse DNS lookup
- `dig @1.1.1.1 example.com +short` — Query alternate resolver
- `dnsx -l subs.txt -aaaa -resp` — Map IPv6 addresses (`-asn` ASNs, `-cdn` CDN detection)
- `naabu -host example.com -tp 100 -rate 20` — Scan top 100 ports
- `naabu -l subs.txt -p 80,443,8080 -rate 20` — Find web service ports
- `nmap -sV -p 80,443 example.com` — Fingerprint services
- `nmap --script ssl-cert -p 443 example.com` — Inspect TLS certificate

## 📡 Network analysis (extra)

- `iftop -i eth0` — Real-time bandwidth usage per host
- `nethogs eth0` — Show bandwidth per process
- `host example.com` — Quick DNS information lookup

## 📊 Monitoring & forensics (incident response)

- `top` / `htop` — Real-time process and resource monitor
- `ps aux | grep <process>` — Find a specific running process
- `kill -9 <PID>` — Forcefully terminate a process
- `journalctl -xe` — Detailed system logs (systemd)
- `dmesg -T` — Kernel messages with timestamps
- `logwatch` — Summarised system log report
- `inotifywait -m /path` — Monitor file changes in real time
- `sha256sum file.iso` — SHA-256 hash of a file
- `rkhunter --check` — Scan for rootkits and system anomalies
- `sleuthkit (tsk_recover)` — Recover deleted files from a disk image

## 🎯 Subdomain hunting (passive recon)

- `subfinder -d example.com -all -silent` — Deep passive recon (`-dL roots.txt` batch, `-recursive` nested)
- `amass enum -passive -d example.com` — Discover OSINT assets
- `gau --subs example.com | unfurl -u domains` — Extract archived hosts
- `waybackurls example.com | unfurl -u domains` — Mine historical hosts
- `dnsx -l subs.txt -a -resp -silent` — Resolve IPv4 addresses (`-cname` aliases)
- `httpx -l subs.txt -sc -title -silent` — Find responsive websites (`-td -cdn` technologies)
- `grep -Ei '(api|admin|auth)' subs.txt` — Find interesting hosts
- `grep -Ei '(^|[.])(dev|stage)[.]' subs.txt` — Locate dev environments
- `comm -13 <(sort old.txt) <(sort subs.txt)` — Detect newly found hosts
- `subfinder -d example.com -silent | anew subs.txt` — Track new assets

## 🗄️ URL archive mining

- `gau --subs example.com > urls.txt` — Collect archived URLs (`--providers wayback`, `--blacklist png,jpg,css`, `--from 202401 --to 202611` date range)
- `waybackurls example.com > wb.txt` — Extract Wayback URLs
- `cat urls.txt | uro > clean.txt` — Remove URL noise & duplicates
- `cat urls.txt | unfurl -u domains` — Unique domains (`paths`, `keys`, `keypairs`)
- `grep -Ei '\.(js|json)(\?|$)' urls.txt` — Find JS and JSON files
- `grep -E '\?.+=' urls.txt | sort -u` — Find parameterised URLs
- `grep -Ei '(api|graphql|swagger)' urls.txt` — Discover API references
- `cat urls.txt | httpx -silent -mc 200` — Check responsive URLs
- `cat urls.txt | anew master.txt` — Save newly found URLs

## 🖥️ HTTP fingerprinting (httpx)

- `httpx -l hosts.txt -sc -title -silent` — Titles and status codes
- `-td -server` — Detect web technologies; `-ip -asn` IPs and ASN; `-cdn` CDN providers; `-location` redirect targets
- `-mc 200,401,403` — Filter status codes; `-path /robots.txt` / `-path /sitemap.xml` — find those files
- `-http2` — HTTP/2 support; `-rt` response times; `-favicon` favicon hashes; `-hash simhash` content fingerprint; `-jarm` TLS (JARM) fingerprint; `-ss` screenshots; `-json -o http.jsonl` structured export

## 🦈 Wireshark — follow the traffic

- Capture on your interface, then filter: `ftp` shows only FTP traffic
- **Right-click a packet → Follow → TCP Stream** to read the whole conversation in order
- Classic lesson: FTP sends username and password in **plain text** — in the capture you can read the login directly (`USER`, `PASS`, "230 Login successful"). That is why SFTP/FTPS exist.
- Useful filters: `http`, `dns`, `tcp.port == 21`, `ip.addr == 192.168.1.10`

---

*Compiled from study material collected by Radu; original series by Anastasis Vasileiadis (@anastasis_king), @mramaechina and @robosecurity, Windows list by @fsocietysector.*

Made by Encryption Enchanter — Petcu Radu Valentin
