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
