# 🌐 Networking Fundamentals — Encryption Enchanter

## Why networks exist

Networks exist because sharing is cheaper and more useful than duplicating: one printer for ten people, one file server, one internet connection for a whole building. Technically they provide **resource sharing**, **communication** and **centralized management** (updates, backups, security policies in one place).

> ⚠️ Centralization cuts both ways: one managed server is easy to protect, but one compromised server can affect everyone. Every shared resource is also a shared target.

## LAN, WAN, WLAN and the internet

- **LAN** (Local Area Network) — small area: home, office, campus. Own equipment, high speed, low delay
- **WAN** (Wide Area Network) — large area, offices in different cities. Leased provider links, lower speed, higher delay
- **WLAN** — a LAN over radio waves (Wi-Fi) instead of cables
- **Internet** — a global network of networks: LANs and WANs connected together, with traffic crossing equipment owned by strangers

## Encapsulation: data, segment, packet, frame

Each layer wraps the data above it and adds its own header:

| Layer | Unit | Header adds |
| :--- | :--- | :--- |
| Application (7–5) | Data | the message itself |
| Transport (4) | Segment | port numbers (src 51234, dst 443) |
| Network (3) | Packet | IP addresses (src, dst) |
| Data Link (2) | Frame | MAC addresses (src, dst = gateway) + FCS |

Decapsulation reverses this at the receiver. Each layer only worries about its own job: Ethernet never needs to understand IP addresses; IP never needs to understand web pages. Each layer is also where attacks and defenses live: ARP spoofing at the frame layer, IP spoofing at the packet layer, port scans probing the segment layer.

## IP vs MAC

> The IP address finds the device **across networks**; the MAC address delivers to the device **on the local network**. Analysts read both, and trust neither blindly.

A **MAC address** is a 48-bit hardware address, six pairs of hex digits (e.g. `02:1A:2B:3C:4D:5E`). It changes never when a laptop moves home → office (the IP does), and it cannot reach a device across the internet. MACs can be spoofed in seconds — never assume a MAC proves which device sent traffic.

Find yours: Windows `ipconfig /all` ("Physical Address"), Linux `ip link` ("link/ether").

## Private and public IP addresses

| Private range | Written as | Size | Typical use |
| :--- | :--- | :--- | :--- |
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | ~16.7 million | Large organizations |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | ~1 million | Medium networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | ~65,000 | Homes and small offices |

`/8`, `/12`, `/16` = how many bits identify the network. Internet routers drop traffic addressed to private ranges, so a private address is never directly reachable from the internet.

> 🔍 In a log, a private address means traffic stayed internal; a public address means it crossed the internet. Internal-to-internal suggests lateral movement; internal-to-external suggests data leaving or a connection to an attacker's server.

## Same network vs different network

The **subnet mask** defines "my network"; the **default gateway** is the exit door to every other network.

**Same network** (ana-pc 192.168.10.10 → ben-pc 192.168.10.20): mask says same network → ARP asks "who has 192.168.10.20?" → frame addressed directly to ben-pc's MAC, packet addressed to ben-pc's IP.

**Different network** (ana-pc → web-srv 10.10.10.10): mask says remote → frame addressed to the **gateway's MAC**, but the IP packet inside is still addressed to the **web server's IP**. The frame gets the data to the next hop; the packet names the final destination.

## Routing between two subnets

1. Sender decides the destination is remote → sends to its default gateway
2. Frame: source MAC = sender, destination MAC = router interface; packet IPs are the real endpoints
3. Switch forwards the frame to the router by destination MAC (Layer 2)
4. Router decapsulates, reads destination IP
5. Router looks up its routing table → outgoing interface
6. Router rebuilds the frame: source MAC = its outgoing interface, destination MAC = final host (ARP if needed)
7. Second switch forwards by destination MAC
8. Destination receives the packet; IP stack passes data to the application

> ⭐ **Every router hop rebuilds the frame but keeps the IP addresses.** If you remember one sentence, remember that one.

Inter-subnet delivery is a relay: the sender frames for its gateway, the router routes by IP and re-frames for the next network, and the receiver gets a packet whose IP addresses never changed.

## NAT and PAT: sharing one public address

**NAT** (Network Address Translation) lets many devices with private addresses share one public IP. The router rewrites the source IP on the way out and rewrites it back on the return trip.

**PAT** (Port Address Translation) also translates the source port, so sessions can be told apart:

| Device | Private source | Public source (after NAT) | Destination |
| :--- | :--- | :--- | :--- |
| ana-pc | 192.168.10.10:50001 | 203.0.113.10:61001 | 203.0.113.45:443 |
| ben-pc | 192.168.10.20:50001 | 203.0.113.10:61002 | 203.0.113.45:443 |

The router keeps a translation table mapping each public port back to the private device. Most home/small-office "NAT" is actually PAT.

> NAT/PAT is address sharing, **not security** — the firewall does the protecting. For forensics, NAT destroys the one-to-one link between a public IP and an internal device; logs must record ports and timestamps.

## Basic ACL concepts

An **ACL** (Access Control List) is a list of rules on a router/firewall/switch that permits or denies packets by source IP, destination IP, protocol and port.

- **First match wins** — rules are checked top to bottom; put specific rules first, general last
- **Implicit deny** — anything matching nothing is dropped; misordered ACLs cause mysterious outages
- **Direction matters** — inbound vs outbound behave differently; always confirm which you configured
- **Stateless on routers** — each packet judged alone; return traffic needs its own permit rule (stateful firewalls handle this better)

Weak or missing ACLs are a common assessment finding: "any to any" rules between sensitive subnets undo the benefit of routing them separately.

## Home router vs enterprise router

| Feature | Home router | Enterprise router |
| :--- | :--- | :--- |
| Management | Web interface | SSH, console, central platform |
| Routing | NAT/PAT, one default route | Static + dynamic (OSPF, BGP), multiple WAN links |
| Filtering | Basic firewall, simple ACLs | Layered ACLs, firewall/IDS/IPS integration |
| Redundancy | None | Redundant hardware, failover, dual power |
| Logging | Minimal, on-device | Centralized to a SIEM |
| Updates | Manual, often neglected | Managed, tested, scheduled |

> A router is a high-value target: always on, rarely patched, privileged position. Harden it: no default credentials, no WAN admin, encrypted access only, patched firmware. Disabling WAN admin beats a strong password — it removes the attack surface entirely.

## Switches and the CAM table

A switch works at **Layer 2** and forwards each Ethernet frame to the correct device using MAC addresses. Unlike a hub (which repeats every frame to every port), a switch sends frames only to the right port, making casual eavesdropping harder — but it encrypts nothing and authenticates nobody; MACs travel in plaintext and can be spoofed.

The **MAC address table (CAM table)** maps each known MAC to a switch port and VLAN. Each entry stores: MAC address, port, VLAN, type (**dynamic** learned from traffic, expires on an aging timer; **static** entered manually, does not expire). A frame for an unknown MAC falls back to flooding.

> The CAM table is the switch's source of truth. The **MAC flooding attack** fills it with fake entries so the switch stops making smart forwarding decisions. Monitor table size and unexpected growth as a Layer 2 health signal.

## Subnet masks and the default gateway

An IP address alone does not say which part names the network and which names the device — the **subnet mask** draws that line. In `255.255.255.0`, the 255s mark the network portion and the 0 the host portion: 192.168.10.10 with that mask is on network 192.168.10.0, and 192.168.10.1–192.168.10.254 are local.

The **default gateway** is the router address used when the destination is on a different network — the route of last resort, used when no more specific route matches. Without a correct gateway, a computer talks to its neighbors but reaches nothing beyond its own network.

> "Can reach LAN, cannot reach internet" almost always points at the gateway or the router beyond it. A too-broad mask can silently expose a host: it may treat remote addresses as local and skip the firewall at the gateway.

## Client and server

Clients request, servers provide. Attackers usually target servers for data and compromise clients for entry.

## Router vs switch: Layer 3 vs Layer 2

| Feature | Switch (Layer 2) | Router (Layer 3) |
| :--- | :--- | :--- |
| Forwards based on | MAC address | IP address |
| Data unit | Frame | Packet |
| Separates networks | No — connects devices within one subnet | Yes — connects different subnets |
| Broadcast domain | Forwards broadcasts | Stops broadcasts; each interface starts a new one |
| Decision table | MAC address table (learned) | Routing table (configured or learned) |

Attackers think in layers: Layer 2 tricks like ARP spoofing do not cross routers, because routers terminate broadcasts and rebuild frames. Segmenting with routers limits how far a breach can spread.

> **Routing changes frames, not IP addresses** (unless NAT is applied).

## Practical routing commands

**Windows:** `ipconfig` IP/mask/gateway (read the active adapter; beware VPN/virtual adapters and IPv6 confusion) · `route print` your own routing table — the `0.0.0.0` row is the default gateway, "On-link" means direct delivery, no router · `tracert` hop-by-hop path; first hop is your gateway, asterisks do not always mean failure.

**Linux:** `ip addr` interfaces and addresses with prefix lengths (ignore loopback `lo`) · `ip route` routing table — the `default via` line is your gateway; a missing default line means no internet-bound traffic can leave, a second default from a VPN changes all routing · `ping` ICMP echo — "Destination Host Unreachable" suggests local routing/ARP trouble, "Request timed out" may just be a firewall dropping probes · `traceroute` / `tracepath` (tracepath needs no special privileges).

> Learn what normal looks like on your own machine first. Every troubleshooting session and investigation starts by comparing "now" against "normal."

## Troubleshooting: PC cannot reach the other subnet

Work the checks in order; each rules out one cause:

1. **Local network healthy?** Ping the gateway. Failure = local: cable/Wi-Fi, IP config, switch
2. **Gateway configured?** Check `ipconfig` / `ip route`. Missing/wrong gateway is the most common cause of "local works, remote does not"
3. **Router alive and forwarding?** Both interfaces up, routing table contains the far subnet. A down interface removes its connected route
4. **Far side knows the way back?** Routing must work in both directions
5. **ACL blocking?** Check both interfaces; remember order and direction
6. **Host firewall blocking?** Ping failing while TCP connects is the classic symptom
7. **NAT interfering?** Between private subnets there should be no NAT; wrongly applied NAT breaks the return path

Document what you find at each step — in a SOC, that record is your evidence trail. Attackers cause exactly these symptoms: a rogue DHCP server handing out a wrong gateway, a malicious static route. Troubleshooting skill and investigation skill are the same skill applied to different causes.

## Routing tables and the three kinds of routes

A **routing table** is the router's map: destination network, subnet mask, next hop or outgoing interface, route type and metric. The router matches the destination IP **longest match first** (a /24 beats a /16); if nothing matches, it uses the default route; if there is none, the packet is dropped. The router does not care about the source.

| Destination | Mask | Next hop | Interface | Type | Metric |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 192.168.10.0 | 255.255.255.0 | Directly connected | eth0 | Connected | 0 |
| 192.168.20.0 | 255.255.255.0 | Directly connected | eth1 | Connected | 0 |
| 10.10.10.0 | 255.255.255.0 | 192.168.20.2 | eth1 | Static | 1 |
| 0.0.0.0 | 0.0.0.0 | 192.168.20.2 | eth1 | Default | 1 |

- **Connected routes** — networks the router is physically attached to; appear automatically when an interface is configured and up
- **Static routes** — typed in manually; simple and predictable, best for small networks or backup paths; weakness: if the path fails, nobody updates them
- **Default route** — 0.0.0.0/0, "all other destinations"; how a small network reaches the whole internet; belongs at the edge, toward the ISP

> Routes control which paths traffic can take. A stray static route can create an unauthorized path between networks; attackers with router access add routes to redirect traffic. Audit routing tables like firewall rules: every entry should have a known reason to exist.

## The default gateway, deeper

The gateway must be **on the same subnet** as the device, because the device must reach it directly at Layer 2 before any routing happens. A wrong or missing gateway means no outbound traffic — and also a hardening technique. If an attacker changes a device's gateway to their own machine, they intercept all off-subnet traffic (gateway-based man-in-the-middle). SOC analysts check gateway settings when a host's traffic goes somewhere unexpected.

## Limitations of NAT

- **NAT is not a firewall.** It does not inspect traffic, block attacks, or enforce policy — it only rewrites addresses. The firewall in the home router blocks unsolicited inbound traffic, not NAT
- NAT breaks protocols that carry IP addresses inside their data (older VPN/voice), unless an ALG helper fixes them
- Hosting from inside needs port-forwarding rules, which punch holes that must be managed
- Translation tables are finite; a flood of connections can fill the table and deny service to legitimate users
- NAT hides internal structure (obscurity, not security) and complicates investigations: identifying a subscriber needs exact timestamps and ports

## Defensive configuration checklist (routers)

- Unique strong admin password and non-default username on every router
- Disable WAN-side remote administration; manage from LAN or VPN only
- Disable Telnet and HTTP management; SSH and HTTPS only
- Update firmware on a schedule and verify the update applied
- Every routing-table entry documented; remove stale static routes
- ACLs enforce segmentation: only required traffic crosses between subnets
- ACL rules ordered specific → general, reviewed after every change
- Default route only where it belongs (toward the ISP); internal routers route explicitly
- Router logs (logins, config changes, ACL denies) sent to a central SIEM
- Back up configurations and test restoring them
- Home routers: change the default Wi-Fi password, check for unknown connected devices

> A router you cannot log into securely is a router you do not really control. Management-plane security comes before data-plane filtering.

## Routers in security work

- **Segmentation via routing** — separate subnets with a router between them create boundaries where ACLs and firewalls can be enforced; without routed boundaries, one compromised machine threatens all
- **Route misconfiguration risks** — wrong/missing/overly broad routes open unauthorized paths or blackhole traffic; route hijacking redirects traffic with false announcements
- **Exposed management interfaces** — an admin page reachable from the internet invites brute-force; Shodan-style scanning finds these constantly
- **SOC use** — routing knowledge turns an IP pair into a physical path with log sources at each hop
- **Pentest use (authorized only)** — local route tables and traceroute map reachable subnets; each discovered route expands the in-scope map. Never without written authorization and a defined scope

## TCP vs UDP

TCP trades speed for reliability; UDP trades reliability for speed. File downloads use TCP (every byte must arrive); DNS uses UDP (a quick question, retry is cheap); live video uses UDP (a lost frame from half a second ago is pointless to resend).

Most attacks and defenses are TCP-aware: port scans probe TCP, firewalls track TCP state, IDS reassemble TCP streams. UDP has no connection state and is harder to track — which is why **DNS tunneling** (hiding stolen data inside DNS queries) is a classic attacker technique.

## Why this matters for analysts

- IP addresses appear in firewall logs; reading a log starts with internal vs external
- MAC addresses matter in local troubleshooting; the ARP table reveals impersonation
- Subnet knowledge defines network boundaries for scoping, rules and monitors
- Gateways are choke points: natural places for firewalls, logging, inspection
- Encapsulation layers locate problems: "IP right, MAC wrong" = local; "MAC right, IP unexpected" = routing or spoofing
- Addressing mistakes are security mistakes

> When you inherit any network, first document its addressing: subnets, gateways, which addresses are public. You cannot defend a network you cannot map.

## What a computer network is

A computer network is two or more computing devices linked by a **transmission medium** (cables or wireless signals) that follow common rules, called **protocols**, so they can exchange data. Devices are called **hosts** when they use the network, or **nodes** when counting every connected point, including networking equipment.

> A network is devices plus connections plus agreed rules. Security work is the study of how those rules are followed, bent, or broken.

## How a router forwards: three steps

1. **Decapsulate** — strip the incoming frame, read the destination IP from the packet header
2. **Decide** — look the destination IP up in the routing table
3. **Re-encapsulate and forward** — build a new frame for the outgoing interface: source MAC = router's outgoing interface, destination MAC = next hop

A router processes millions of packets per second and drops packets it cannot deliver or queue.

## Router management interfaces

- **Web interface (HTTP/HTTPS)** — browser panel, common on home routers; the most attacked surface on consumer devices
- **SSH** — encrypted command-line access, the enterprise standard; Telnet sends credentials in plaintext and should never be used
- **Console port** — physical serial connection for initial setup and recovery; requires physical access, itself a security boundary

Secure administration: change default credentials immediately, strong unique credentials per device in a password manager, no WAN-side remote admin, HTTPS/SSH only, firmware updated (router vulnerabilities are exploited at scale by botnets), back up config before changes, review admin access regularly, log logins and config changes to a central server.

> ⚠️ If you can reach your router's admin page from outside your network, so can everyone else.

---

*Compiled from study material collected by Radu; original playbook pages by @tnjokersec.*

Made by Encryption Enchanter — Petcu Radu Valentin
