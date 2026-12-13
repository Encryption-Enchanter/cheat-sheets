# 🔌 MAC Address — Encryption Enchanter

**MAC** stands for **Media Access Control**. A MAC address is a hardware address that identifies a network interface in a local network.

Example: `A4:5E:60:12:AB:9F`

## Structure

| Part | Bytes | Meaning |
| :--- | :--- | :--- |
| `A4:5E:60` | 3 bytes | **OUI** — the manufacturer |
| `12:AB:9F` | 3 bytes | **Device Identifier** — the interface |

## What does MAC do?

- Identifies a network interface
- Helps deliver frames in a LAN
- Used in the MAC tables of switches
- Manages devices in a local network

## IP vs MAC address

| | IP Address | MAC Address |
| :--- | :--- | :--- |
| Type | Logical | Hardware |
| OSI Layer | 3 | 2 |
| Purpose | Routing | Frame delivery |
| Example | `192.168.1.10` | `A4:5E:60:12:AB:9F` |

## OSI model — where MAC lives

7. Application
6. Presentation
5. Session
4. Transport
3. Network
2. **Data Link (MAC address)** ⬅️
1. Physical

## How to see your MAC (Linux / Termux)

```bash
ip link
# or
ip addr
```

Look for the line: `link/ether a4:5e:60:12:ab:9f`

## Key takeaways

- A MAC address is a unique hardware ID
- It works at Layer 2 (Data Link)
- It helps devices communicate in a LAN
- It's different from an IP address

---

*Compiled from study material collected by Radu; original infographic by Zero Black Demon — Cyber Security.*

Made by Encryption Enchanter — Petcu Radu Valentin
