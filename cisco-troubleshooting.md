# 🔀 Cisco Troubleshooting — Encryption Enchanter

## User in the wrong VLAN — trace it in two commands

A user says they're in the wrong VLAN. Don't guess — trace **user → MAC → port → VLAN**:

1. **Find the user's MAC address**, then on the switch run:
   - `show mac address-table` — shows which port and VLAN the switch learned that MAC on
2. **Confirm the port configuration:**
   - `show running-config interface g1/0/1` — check the port's `switchport access vlan` line; if it shows the wrong VLAN, that's your culprit — just fix it

> 💡 The chain to remember: **user → MAC → port → VLAN**. Two commands, no guessing. A classic interview scenario — save it.

---

*Compiled from study material collected by Radu; original video by @techshortcutdaily.*

Made by Encryption Enchanter — Petcu Radu Valentin
