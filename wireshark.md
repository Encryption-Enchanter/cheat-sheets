# 🦈 Wireshark Beginner Cheat Sheet — Encryption Enchanter

> ⚠️ **Disclaimer — Ethical use only.** Only capture traffic on networks you own or have permission to monitor. Use these filters for defence, learning and authorised testing only.

## Basic filter syntax

`field operator value` — for example: `ip.addr == 10.0.0.5 && tcp.port == 80`

## Operators basics

| Operator | Meaning |
| :--- | :--- |
| `==` (eq) | Equals |
| `&&` (and) | Both must match |
| `\|\|` (or) | Either can match |
| `!` (not) | Hide whatever matches |

## Address filters (tell Wireshark what to show)

| Filter | What it shows |
| :--- | :--- |
| `ip.addr == 10.0.0.5` | Traffic to or from one host |
| `ip.src == 10.0.0.5` | Only traffic sent by it |
| `ip.dst == 10.0.0.5` | Only traffic sent to it |
| `ip.addr == 10.0.0.0/24` | A whole subnet |
| `eth.addr == 00:11:22:33:44:55` | Match a MAC address |
| `!(ip.addr == 10.0.0.1)` | Hide one host |

## Common protocol filters

| Filter | What it shows |
| :--- | :--- |
| `tcp` | Only TCP packets (web, email, SSH and more) |
| `udp` | Only UDP packets |
| `dns` | Only DNS lookups and replies |
| `http` | Only unencrypted web traffic |
| `arp` | Who-has-this-IP requests and replies |
| `icmp` | Pings and network error messages |
| `tls` | Encrypted traffic, like HTTPS |
| `dhcp` | Devices getting an IP address |
| `ssh` | Remote login sessions |
| `smb2` | Windows file sharing |

## Port filters (show specific ports)

| Filter | What it shows |
| :--- | :--- |
| `tcp.port == 443` | TCP port 443, either direction |
| `tcp.dstport == 22` | Only traffic going to port 22 |
| `udp.port == 53` | DNS over UDP |
| `tcp.port in {80 443}` | Any port in a set |
| `tcp.srcport == 80` | Only traffic coming from port 80 |
| `!(tcp.port == 22)` | Hide SSH traffic |

## HTTP & web filters

| Filter | What it shows |
| :--- | :--- |
| `http.request` | Only HTTP requests |
| `http.request.method == "POST"` | Data being sent, like form logins |
| `http.response.code == 404` | "Not found" responses |

## DNS filters

| Filter | What it shows |
| :--- | :--- |
| `dns.qry.name == "example.com"` | Lookups for one exact name |
| `dns.qry.name contains "google"` | Names that include a word |
| `dns.flags.response == 1` | DNS replies only |

## TCP flags & problems (beginner presets)

| Filter | What it shows |
| :--- | :--- |
| `tcp.flags.syn == 1` | SYN packets: connections starting |
| `tcp.flags.reset == 1` | Refused or cut-off connections |
| `tcp.analysis.retransmission` | Packets that had to be resent |
| `tcp.analysis.flags` | Every TCP problem Wireshark spotted |
| `tcp.stream eq 5` | One whole conversation |
| `frame.len > 1000` | Packets bigger than 1,000 bytes |

## Capture filters (set before capturing)

| Filter | What it captures |
| :--- | :--- |
| `host 10.0.0.5` | One host only |
| `net 10.0.0.0/24` | One subnet only |
| `port 53` | Port 53 only |
| `not arp` | Skip ARP packets |

## Beginner examples

| Filter | What it does |
| :--- | :--- |
| `http.request.method == "GET"` | Pages being requested |
| `dns && ip.src == 10.0.0.5` | DNS lookups from one host |
| `tls.handshake.type == 1` | TLS Client Hello (HTTPS starting) |
| `frame contains "password"` | Packets with that word inside |
| `icmp.type == 8` | Ping requests |
| `arp.opcode == 2` | ARP replies |
| `tcp.port == 3389` | Remote Desktop (RDP) traffic |
| `!(arp or dns or icmp)` | Hide background noise |
| `ip.dst == 8.8.8.8` | Traffic to Google's DNS |
| `udp.port == 67` | DHCP traffic |
| `http \|\| dns` | Web or DNS traffic together |

## Short reference

| Filter | Meaning |
| :--- | :--- |
| `ip.addr` | Host, either way |
| `ip.src` | Source IP |
| `ip.dst` | Destination IP |
| `tcp.port` | TCP port |
| `udp.port` | UDP port |
| `eth.addr` | MAC address |

**Follow a conversation:** right-click a packet → Follow → TCP Stream. Classic lesson: FTP sends username and password in plain text — that is why SFTP/FTPS exist.

---

## 🦈 Pro tips

- **DNS errors:** `dns.flags.rcode != 0` — failed or suspicious lookups (NXDOMAIN, SERVFAIL)
- **Find login attempts:** `http.request.method == "POST"`
- **Statistics → Conversations** — overview of endpoints, protocols and data transferred
- **Statistics → Protocol Hierarchy** — which protocols use the most bandwidth
- **Save filtered captures** — after filtering, File → Export Specified Packets saves only what you filtered, for later analysis
- Display filters only change what you **see**; they never modify the captured packets

*Compiled from study material collected by Radu; original cheat sheets by @cyber.dojo.app (Cyber Dojo) and @cybertechdeveloper01 / Anastasis Vasileiadis (@anastasis_king).*

Made by Encryption Enchanter — Petcu Radu Valentin
