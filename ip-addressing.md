# 🌐 IP Addressing — Encryption Enchanter

An **IP address** (Internet Protocol) is a unique numerical address assigned to each device connected to a network. It helps devices identify each other and communicate — it works like a house address for devices.

## IPv4 format

An IPv4 address is **32 bits** long, written in dotted-decimal notation: 4 octets of 8 bits each, separated by dots, each octet 0–255.

Example: `192.168.1.10` = `11000000.10101000.00000001.00001010`

The address has a **network part** and a **host part**, and the split depends on the subnet mask — not on fixed octet positions. With the common `/24` mask (`255.255.255.0`), the first three octets identify the network (`192.168.1`) and the last octet identifies the host (`10`). A different mask moves the boundary.

> ⚠️ Simplified charts sometimes label octet 1–2 "network", octet 3 "subnet", octet 4 "host". That only happens to fit a `/24` home network — always check the mask.

## Public vs private

| Public IP | Private IP |
| :--- | :--- |
| Assigned by the ISP | Used in local networks (LAN) |
| Unique on the internet | Not unique on the internet |
| Used to communicate over the internet | Ranges: `10.0.0.0 – 10.255.255.255`, `172.16.0.0 – 172.31.255.255`, `192.168.0.0 – 192.168.255.255` |

An IP address may change (dynamic) or remain the same (static).

## IPv4 vs IPv6

| | IPv4 | IPv6 |
| :--- | :--- | :--- |
| Address length | 32-bit | 128-bit |
| Address format | Dotted decimal (192.168.1.1) | Hexadecimal (2001:0db8:85a3::8a2e:0370:7334) |
| No. of addresses | ~4.3 billion | ~340 undecillion |

## Router vs switch

Both are network devices, but they work at different layers.

| Feature | Router | Switch |
| :--- | :--- | :--- |
| Layer | Layer 3 (Network) | Layer 2 (Data Link) |
| Connects | Different networks | Same network |
| Address used | IP address | MAC address |
| Function | Routing | Switching |
| Example | Home router | Office switch |

> 💡 Use a **router** to go outside the network. Use a **switch** to connect inside the network.

---

*Compiled from study material collected by Radu; original notes by @engineering_4u.*

Made by Encryption Enchanter — Petcu Radu Valentin
