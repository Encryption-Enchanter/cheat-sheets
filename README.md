# 📚 Cheat Sheets — Encryption Enchanter

*Hackers don't break in, they log in.*

All the commands I use daily in cybersecurity, gathered in one place.

## 🧭 Start Here — Learning Path

*New to cybersecurity? Don't read this repo in alphabetical order. Follow the path: foundations first, defence before offence, and practise everything in your own lab.*

### 1. Foundations — understand the machine
1. [`linux-fundamentals.md`](linux-fundamentals.md) — directories, essential commands, permissions, Vim
2. [`linux-commands.md`](linux-commands.md) — everyday Linux, networking & updates
3. [`windows-commands.md`](windows-commands.md) — Windows diagnostics, System32 vs SysWOW64, Sysinternals
4. [`windows-admin.md`](windows-admin.md) — editions, architecture, services, registry, BIOS vs UEFI
5. [`mac-address.md`](mac-address.md) — MAC vs IP, and where they sit in the OSI model
6. [`ip-addressing.md`](ip-addressing.md) — IPv4/IPv6, public vs private, router vs switch
7. [`networking-fundamentals.md`](networking-fundamentals.md) — encapsulation, routing, NAT/PAT, ACLs, CAM table
8. [`osi-layers.md`](osi-layers.md) — the 7 OSI layers and their protocols (CCNA essential)
9. [`crypto-concepts.md`](crypto-concepts.md) — cryptographic downgrade attacks and TLS hardening
10. [`network-ports.md`](network-ports.md) — 25 common ports every IT professional should know
11. [`cybersecurity-acronyms.md`](cybersecurity-acronyms.md) — keep open while reading; look terms up as they appear
12. [`explaining-cybersecurity.md`](explaining-cybersecurity.md) — the five scopes, for explaining the field to anyone

### 2. Daily tools — work like a professional
13. [`git-commands.md`](git-commands.md) — version control for everything you build
14. [`python-security.md`](python-security.md) — Python basics aimed at security tasks
15. [`programming-languages.md`](programming-languages.md) — language families map + which ones matter for security
16. [`security-websites.md`](security-websites.md) — 20 free sites to bookmark
17. [`genai-project-structure.md`](genai-project-structure.md) — how a GenAI/LLM project is laid out
18. [`design-patterns.md`](design-patterns.md) — Strategy, Observer, Adapter, CQRS
19. [`interview-tips.md`](interview-tips.md) — answer interview questions with definition + mechanism + use case

### 3. Defence — investigate and protect
20. [`linux-investigation.md`](linux-investigation.md) — 15 commands to investigate suspicious activity
21. [`linux-ops.md`](linux-ops.md) — files, logs, permissions, processes, disk, RAM, tracing a request
22. [`cisco-troubleshooting.md`](cisco-troubleshooting.md) — trace a user to their port and VLAN in two commands
23. [`blue-purple-team.md`](blue-purple-team.md) — blue team defenders and purple team collaboration tools
24. [`nsa-tools.md`](nsa-tools.md) — NSA open-source tools: Ghidra, SELinux, GRASSMARLIN, NiFi, Accumulo, DCP, SIMP
25. [`wireshark.md`](wireshark.md) — display & capture filters, TCP flags, DNS/HTTP hunting
26. [`bluetooth-forensics.md`](bluetooth-forensics.md) — BLE advertising, GATT services, btmon + Wireshark
27. [`digital-forensics-tools.md`](digital-forensics-tools.md) — log analysis, mobile forensics, Windows artifacts

### 4. Offence — lab only, written permission only
28. [`nmap.md`](nmap.md) — network scanning
29. [`burp-suite.md`](burp-suite.md) — web testing: proxy, repeater, intruder, decoder
30. [`osint-tools.md`](osint-tools.md) — reverse image, EXIF/metadata forensics (and how to protect your own photos)
31. [`pentest-commands.md`](pentest-commands.md) — commands by phase: recon → web → network → system → exploitation
32. [`kali-tools.md`](kali-tools.md) — Kali tools by category: info gathering, wireless, password auditing, forensics
33. [`attack-techniques.md`](attack-techniques.md) — buffer overflow, MITM, process injection, DLL side-loading

> ⚠️ Section 4 is for **your own lab or systems you have explicit written permission to test** — see the ethical-use disclaimer below.

## Why?

Because a good IT professional doesn't memorise every command — they know where to find it fast.

---

## ⚠️ Disclaimer — Ethical Use Only

This repository is for **education and authorised security testing only**.

- Use these tools and techniques **only** on systems and networks you own, or where you have **explicit written permission** to test.
- Never scan, probe, or access other people's systems without authorisation — that is illegal in most countries, including Romania and the EU.
- The author is not responsible for any misuse of the information in this repository.

**Learn. Practise in your own lab. Defend.**

---

Made by Encryption Enchanter — Petcu Radu Valentin, with Muse 🤖 co-founder of Gașca CUTZOO 🐺
