# 📶 Bluetooth Forensics (BLE) — Encryption Enchanter

> ⚠️ Scan and analyse only your own devices or with proper authorisation. Bluetooth data can be sensitive (e.g. health information).

*Invisible signals, visible evidence: many Bluetooth devices broadcast useful information even when they are not paired.*

## How Bluetooth leaves traces

Bluetooth devices constantly broadcast **advertising packets** (especially BLE) to announce their presence, even unpaired.

| Bluetooth Classic (BR/EDR) | Bluetooth Low Energy (BLE) |
| :--- | :--- |
| Higher data rate | Low power consumption |
| Audio, file transfer | Sensors, beacons, wearables, IoT |
| Usually requires pairing | Sends advertising packets |
| Less frequent advertising | May or may not require pairing |

**What can be revealed:** device name (sometimes), Bluetooth address (may be randomized), device type and class, service UUIDs, manufacturer information, RSSI (signal strength), other advertising data.

**Example advertising packet:** `02 01 06` flags (LE General Discoverable) · `0B 09 4D 79 44 65 76 69 63 65` complete local name "MyDevice" · `03 03 0F 18` Battery Service UUID 0x180F.

**Randomized addresses:** modern devices rotate addresses to prevent long-term tracking. A Bluetooth address is not always a permanent identifier for the same device. **Resolvable Private Addresses** can be resolved only by trusted devices.

## Discover BLE devices with bluetoothctl

```bash
bluetoothctl
[bluetooth]# power on
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan le on        # start LE scan
[bluetooth]# devices           # list discovered devices
[bluetooth]# info 4C:1D:96:2A:3F:7B   # details for one device
```

**Reading the output:** Bluetooth address (unique, may be randomized) · device name (sometimes visible) · device type (watch, headphones, sensor) · **RSSI** signal strength (not exact distance; affected by obstacles and interference) · advertising data (service UUIDs, manufacturer data).

## Explore GATT services

Apps like **nRF Connect** (Android/iOS) explore the GATT services and characteristics a BLE device exposes after connecting.

**Common GATT services:**

| Service | UUID | Reveals |
| :--- | :--- | :--- |
| Device Information | 0x180A | Manufacturer, model, serial number, hardware/firmware version |
| Battery Service | 0x180F | Battery level and status |
| Health & Fitness | 0x180D | Heart rate, steps, activity data |
| Environmental Sensing | 0x181A | Temperature, humidity, pressure |
| Custom Services | vendor UUID | Vendor-specific data |

Each service contains **characteristics** that can be read, written, or notify. Example: Battery Level (0x2A19), properties Read | Notify; raw value `40` hex = 64 → 64/255 ≈ 25%. Heart Rate Measurement (0x2A37): `10 58` → 88 bpm, sensor contact detected.

**Permissions:** Read (anyone can read) · Write (if allowed) · Notify (device pushes updates) · Authenticated (pairing/auth required) · Encrypted (data encrypted after pairing). Some data requires connection and pairing; manufacturers may hide or encrypt data.

## Capture and analyse traffic

```bash
sudo btmon -w capture.btsnoop
```

`btmon` (BlueZ) captures Bluetooth HCI traffic from your local adapter. Open the `.btsnoop` file in **Wireshark**.

**Wireshark display filters:** `bluetooth` all Bluetooth packets · `btle` BLE packets · `btle.advertising` advertising packets · `bthci_evt` HCI events · `btatt` ATT/GATT traffic (when connected) · `btle.scan_req` scan requests.

**Advertising packets** reveal address, name, service UUIDs (e.g. 0x180D Heart Rate, 0x180F Battery) and manufacturer data. **ATT/GATT traffic** shows read/write operations and actual values exchanged (when permitted). A single capture does not decode encrypted application data.

## Tools

- **bluetoothctl** (BlueZ) — scanning and device info on Linux
- **btmon** — capture HCI traffic from your device
- **Wireshark** — analyse .btsnoop files and packets
- **nRF Connect** — explore GATT services and characteristics
- **Mobile apps** — quick analysis on Android/iOS

## Analyse carefully, use responsibly

- Not every device shows its real name; an address is not a permanent identifier
- RSSI is not an exact distance measurement
- Services and characteristics vary between devices and manufacturers
- Some data is only available after connecting (with permission)
- Scan only in your own environment or with authorisation; respect privacy and local laws
- Real-world uses: home (identify your devices), office (unknown/unauthorized devices), travel (what is broadcasting around you), security (asset inventory and troubleshooting)

---

*Compiled from study material collected by Radu; original series by @cybertechdeveloper01 (pages 2–6 of 6).*

Made by Encryption Enchanter — Petcu Radu Valentin
