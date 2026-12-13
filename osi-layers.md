# 📚 OSI Layers & Network Protocols — Encryption Enchanter

The 7 layers, what each one does, and the protocols that live there. Essential for CCNA.

| Layer | Name | Job | Protocols |
| :--- | :--- | :--- | :--- |
| **7** | Application | User services, apps | HTTP/HTTPS, DNS, DHCP, FTP, TFTP, SSH, Telnet, SMTP, SNMP, POP3, NTP, BGP, RTP, BitTorrent |
| **6** | Presentation | Format, encrypt, compress | TLS/SSL, MIME, JPEG, PNG, GIF, MPEG, ASCII, JSON, XML, ASN.1, XDR, EBCDIC |
| **5** | Session | Connection, control | SIP, SMB, NFS, PPTP, RPC, PAP, AFP, SMPP, TLS |
| **4** | Transport | End-to-end, ports | TCP, UDP, SCTP, DCCP, AH, ESP, FCP |
| **3** | Network | IP, routing, path | IPv4, IPv6, ICMP, IGMP, OSPF, EIGRP, RIP/RIPv2, HSRP, VRRP, GLBP, NAT, MPLS, GRE, IPsec, IS-IS, ATM, IGRP |
| **2** | Data Link | Frames, MAC, LAN | Ethernet, VLAN, STP, CDP, LLDP, LACP, PPP, HDLC, Frame-Relay, CHAP, LLC, MAC, VTP, LCP |
| **1** | Physical | Bits on the wire | Cables, hubs, repeaters, electrical/optical/radio signals |

> 💡 Memory trick (bottom-up): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way — Physical, Data Link, Network, Transport, Session, Presentation, Application.

> 🔎 Troubleshooting by layer: start at Layer 1 (cable/link up?) and work up — most "network problems" live at layers 1–3.

---

*Compiled from study material collected by Radu; original infographic by RouteLab / UCFYX.*

Made by Encryption Enchanter — Petcu Radu Valentin
