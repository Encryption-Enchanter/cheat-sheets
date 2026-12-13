# 🔀 Cisco Troubleshooting — Encryption Enchanter

## User in the wrong VLAN — trace it in two commands

A user says they're in the wrong VLAN. Don't guess — trace **user → MAC → port → VLAN**:

1. **Find the user's MAC address**, then on the switch run:
   - `show mac address-table` — shows which port and VLAN the switch learned that MAC on
2. **Confirm the port configuration:**
   - `show running-config interface g1/0/1` — check the port's `switchport access vlan` line; if it shows the wrong VLAN, that's your culprit — just fix it

> 💡 The chain to remember: **user → MAC → port → VLAN**. Two commands, no guessing. A classic interview scenario — save it.

## 🌐 Cisco IPv6 configuration

**Enable IPv6 globally** (turns on IPv6 routing):
```
Router1# configure terminal
Router1(config)# ipv6 unicast-routing
```

**Enable IPv6 on an interface** (creates the link-local address):
```
Router1(config)# interface FastEthernet0/0
Router1(config-if)# ipv6 enable
Router1(config-if)# no shutdown
```

**Configure an address with EUI-64** (host part built from the MAC address):
```
Router1(config)# interface FastEthernet0/0
Router1(config-if)# ipv6 address 2001:AAAA:BBBB:CCCC::/64 eui-64
Router1(config-if)# end
```

## 🧭 OSPFv3 configuration (IPv6)

OSPFv3 runs over IPv6, uses link-local addresses (fe80::/10) for neighbours, and is configured **per interface** with its area — there are no `network` statements like OSPFv2.

```
R1# configure terminal
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:1::1/64
R1(config-if)# ipv6 ospf 1 area 0
R1(config-if)# no shutdown
R1(config)# interface g0/1
R1(config-if)# ipv6 address 2001:db8:2::1/64
R1(config-if)# ipv6 ospf 1 area 0
R1(config-if)# no shutdown
R1(config)# ipv6 router ospf 1
R1(config-rtr)# router-id 1.1.1.1
R1(config)# end
```

> ⚠️ The router-id is still a 32-bit dotted value, even in IPv6. The process command is `ipv6 router ospf 1` (not `router ospf 1`, which is the IPv4 form).

## 🛡️ DHCP snooping — stop rogue DHCP servers

A rogue DHCP server hands clients fake IP/gateway/DNS settings and hijacks their traffic. DHCP snooping makes the switch drop DHCP *server* messages (offers/acks) on **untrusted** ports; only the port toward the real DHCP server is **trusted**.

```
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 10,20
Switch(config)# interface fastethernet 0/1
Switch(config-if)# ip dhcp snooping trust
Switch(config)# interface fastethernet 0/2
Switch(config-if)# ip dhcp snooping limit rate 5
```

- `ip dhcp snooping` — enable globally
- `ip dhcp snooping vlan 10,20` — enable per VLAN
- `ip dhcp snooping trust` — trusted port (toward the real DHCP server / uplinks)
- `ip dhcp snooping limit rate 5` — rate-limit DHCP packets on untrusted ports (anti-DoS)

> ⚠️ All ports are untrusted by default — if you forget the trust port, nobody gets an IP address.

## 🛡️ Dynamic ARP Inspection (DAI) — stop ARP spoofing

DAI validates ARP packets against the DHCP snooping binding table and blocks forged ARP messages on untrusted ports — the defence against ARP spoofing / man-in-the-middle on the LAN. Valid ARP is allowed, invalid ARP is blocked.

```
SW1(config)# vlan 10
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10
SW1(config)# ip arp inspection vlan 10
SW1(config)# interface fa0/24
SW1(config-if)# switchport mode trunk
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# ip arp inspection trust
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# ip arp inspection limit rate 15
```

- DAI depends on DHCP snooping: the binding table (IP ↔ MAC ↔ port) is its source of truth, so enable snooping first
- Trunk/uplink ports are **trusted** for both snooping and ARP inspection
- Access ports stay untrusted; `ip arp inspection limit rate 15` rate-limits ARP on them
- Static-IP hosts need static ARP ACL entries, or DAI will block them

## 🧪 Lab: DNS server configuration in Packet Tracer

1. Build the topology: DNS server + switch + PCs/laptops, cabled to the switch
2. Give the server a static IP (Config → IP Configuration)
3. On the server: **Services → DNS** → turn the DNS service **On**
4. Add a resource record: Name `www.example.com`, Type **A Record**, Address = the web server's IP → **Add**
5. (Optional) **Services → HTTP** → edit `index.html` so the site has a page to serve
6. On each client: static IP, subnet mask, and **DNS Server = the DNS server's IP**
7. Test: open the client's Web Browser and browse to `www.example.com` — if the page loads, name resolution works

---

*Compiled from study material collected by Radu; original video by @techshortcutdaily, DNS lab by @clouddevopsengineer.*

Made by Encryption Enchanter — Petcu Radu Valentin
