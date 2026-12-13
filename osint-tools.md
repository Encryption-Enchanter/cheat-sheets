# 🕵️ OSINT Tools — Encryption Enchanter

Open-source intelligence tools, starting with reverse image and face search.

> ⚠️ **Disclaimer — Ethical use only.** Use OSINT tools for legitimate research, defence and learning. Respect privacy laws (including GDPR) and never use them to harass, stalk or dox people.

## Reverse image & face search

| Tool | What it does |
| :--- | :--- |
| [PimEyes](https://pimeyes.com) | Face search engine: find where a face appears online |
| [Yandex Images](https://yandex.com/images/) | Reverse image search, often strong on faces and objects |
| [Google Lens](https://lens.google.com) | Visual search from a photo: objects, places, similar images |
| [TinEye](https://tineye.com) | Reverse image search: find exact copies of an image |
| [facecheck.id](https://facecheck.id) | Face recognition search across social media and the web |

> 💡 Legitimate uses: check if your own photos are being misused, verify a suspicious profile picture, or investigate a scam account using stolen images.

## Metadata & EXIF — what a photo file reveals

Photos can carry hidden metadata (EXIF): camera model, timestamps, and sometimes GPS coordinates of where the photo was taken.

| Tool | What it does |
| :--- | :--- |
| [ExifTool](https://exiftool.org) | The standard tool to read, write and edit metadata in files |
| [FotoForensics](https://fotoforensics.com) | Online image forensics: metadata, error level analysis |
| [Metapicz](https://metapicz.com) | View EXIF metadata of an uploaded photo |
| [CameraTrace](https://cameratrace.com) | Find photos taken by a specific camera via serial number |
| Exif Remover | Strip EXIF metadata from a photo before sharing it |
| Image Forensics Analyzer | Analyse an image for editing and metadata clues |
| [Forensically](https://29a.ch/photo-forensics) | Free suite of image forensics tools in the browser |
| Kwai EXIF Scanner | Online EXIF metadata scanner |
| EXIF View Online | View a photo's EXIF data in the browser |
| Imago Forensics | Open-source image forensics framework |
| Metadata2Go | Online metadata viewer for many file types |
| Photo Investigator | Mobile app to inspect and edit photo metadata |
| [MAT2](https://0xacab.org/jvoisin/mat2) | Metadata Anonymisation Toolkit: clean metadata from files |
| [Exiv2](https://exiv2.org) | Command-line tool and library for image metadata |
| Hunchly Inspector | Metadata and image analysis for OSINT investigations |

> 🛡️ **Defensive tip:** before posting your own photos, check and strip their EXIF metadata — GPS coordinates can reveal your home. Tools like MAT2 and Exif Remover exist exactly for that.

## More reverse image search engines

| Tool | What it does |
| :--- | :--- |
| [Bing Visual Search](https://www.bing.com/images/searchbyimage) | Microsoft's reverse image search |
| [Baidu Image Search](https://graph.baidu.com) | Chinese reverse image search engine |
| [Social Catfish](https://socialcatfish.com) | Reverse image search aimed at spotting fake profiles |
| [Berify](https://berify.com) | Reverse image search across many sources |
| [Karma Decay](https://karmadecay.com) | Reverse image search for Reddit reposts |

## 🔭 Reconnaissance tools (explore • scan • gather)

| Tool | What it does |
| :--- | :--- |
| **Nmap** | Network discovery and port/service scanning |
| **Masscan** | Internet-scale fast port scanning |
| **Amass** | Subdomain enumeration and attack-surface mapping |
| **Subfinder** | Passive subdomain discovery |
| **httpx** | Probe hosts for live HTTP services |
| **WhatWeb** | Identify web technologies |
| **Shodan** | Search engine for internet-connected devices |
| **theHarvester** | Emails, subdomains and hosts from public sources |
| **Recon-ng** | Modular reconnaissance framework |
| **OSINT Framework** | Directory of OSINT tools by category (osintframework.com) |
| **Censys** | Internet-wide scan data for hosts and certificates |
| **SecurityTrails** | Historical DNS and domain data |
| **TinEye** | Reverse image search |
| **Google Dorking** | Advanced search operators to find exposed information |
| **Wayback Machine** | Archived versions of websites (web.archive.org) |

## 🕵️ The OSINT Detective — essential commands

**Sherlock** — username investigation across hundreds of platforms:
- `sherlock <username>` — search a username across many platforms
- `sherlock <username> -o results.txt` — save results to a file
- `sherlock <username> --print-found` — show only platforms where it was found
- `sherlock <username> --tor` — search via Tor for more privacy

**Maltego** — link analysis: visualise relationships between people, domains, companies:
- `maltego` — start Maltego (CE)
- Run a **transform** on a selected entity from the Transform Hub
- Import CSV/graph files with multiple entities; export the investigation graph for later analysis

**theHarvester** — emails, subdomains, hosts, IPs from public sources:
- `theHarvester -d example.com -b all` — search all available sources
- `theHarvester -d example.com -b google` — Google only
- `theHarvester -d example.com -l 500 -b all -f results.html` — limit results, save to HTML
- `theHarvester -d example.com -b linkedin` — LinkedIn only

**SpiderFoot** — automated OSINT, correlates domains/IPs/emails/usernames:
- `python3 sf.py -l` — list all available modules
- `python3 sf.py -s example.com` — start an investigation on a domain
- `python3 sf.py -s example.com -m all` — use all modules for a full scan
- `python3 sf.py -s example.com -o results` — save results to a directory

**Shodan** — search engine for internet-connected devices, services and systems:
- `port:80` — devices with HTTP
- `port:443 country:RO` — HTTPS devices in a country
- `org:"Vodafone"` — devices from a specific organisation
- `os:"Windows"` — devices running Windows
- `product:"Apache"` — devices using Apache server

**ExifTool** — read/analyse metadata (camera details, timestamps, GPS):
- `exiftool image.jpg` — show all metadata
- `exiftool -gps:all image.jpg` — extract only GPS location data
- `exiftool -DateTimeOriginal image.jpg` — original creation date/time
- `exiftool -a -u -g1 image.jpg` — all metadata including hidden, detailed view

## 👤 5 ways to find social accounts (OSINT)

1. **Start with a username** — search the exact handle first
2. **Sherlock / WhatsMyName** — checks hundreds of sites at once
3. **Reverse image search** — profile photos get reused
4. **Breach check sites** — linked emails show old accounts
5. **Cross-check bios & links** — shared links connect profiles

> OSINT on public info only. Never impersonate.

## 🔎 5 cybersecurity search engines

1. **Shodan** — exposed webcams, servers and IoT devices, by product name or port
2. **Censys** — all hosts, websites and certificates of an organisation; map your attack surface
3. **GreyNoise** — separate harmless internet noise (crawlers) from actual targeted attacks
4. **Hunter.io** — professional email addresses associated with a company domain
5. **ZoomEye** — devices, websites and services by the components and technologies they use

## 📱 Phone number OSINT

> ⚠️ Only investigate numbers you own or are authorised to check (e.g. identifying a scam caller). Never use these to track or harass anyone.

**Reverse lookup** (who is calling): Truecaller, Sync.ME, Getcontact, Whitepages, NumLookup (freemium); Sky Dialer, USPhoneBook (free).

**Carrier intelligence** (operator, line type, country): Twilio Lookup, FreeCarrierLookup, Veriphone, Numverify (freemium).

**Reconnaissance** (open source): PhoneInfoga, Phunter, SpiderFoot (FOSS); Maltego (freemium).

**Breach exposure** (was this number leaked?): Have I Been Zuckered, Trend Micro Data Leak Checker (free); Have I Been Pwned, LeakCheck (freemium).

**Account discovery** (which accounts use this number): Ignorant, Bellingcat Telegram Phone Number Checker (FOSS).

---

*Compiled from study material collected by Radu; original lists by @korvexia, Prince Coder (@mohsin.coder), @anastasis_king, @redforged, @your_tech_guyz and Dan Nanni (study-notes.org).*

Made by Encryption Enchanter — Petcu Radu Valentin
