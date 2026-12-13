# 🪟 Windows System Administrator Notes — Encryption Enchanter

## Windows fundamentals: editions and versions

Windows is a graphical operating system by Microsoft. It manages computer hardware and software resources and provides services for programs and users.

**Major client editions:** **Home** personal/basic use · **Pro** professionals & small businesses · **Enterprise** large organisations, advanced management & security · **Education** academic institutions & students.

**Server editions:** Windows Server OS manages networks, users, data and services. Major versions: Server 2016, 2019, 2022.

**Client OS vs Server OS:** client is used by end users and runs applications (Windows 10, 11); server provides services and manages users, data & resources (Server 2016/2019/2022).

> Home = basic use, Pro = office/business, Enterprise = large organisations, Server = infrastructure management.

## Windows architecture

Windows is a layered OS designed for a secure, stable, efficient environment for running applications.

- **User Mode** — limited access; used by applications and services
- **Kernel Mode** — full access to hardware and system resources

**Layers:** User Mode = Applications (Notepad, Chrome) + Services (Print Spooler, Windows Update) → Kernel Mode = Kernel (core) + Device Drivers + HAL (Hardware Abstraction Layer).

**Important components:** **Kernel** core of the OS, manages CPU, memory, processes and I/O · **HAL** uniform interface between hardware and kernel · **Device Drivers** let the OS talk to hardware · **Services** background tasks, system-level functionality · **Applications** programs used by end users.

**32-bit (x86) vs 64-bit (x64):** max RAM ~4 GB vs many TB; performance lower vs higher; future support limited vs better. Always use 64-bit for systems with more than 4 GB RAM.

> ⭐ Exam tip: kernel mode has full hardware access; user mode is restricted for safety.

## Services, processes and threads

- **Process** — a running program; has its own memory space and resources
- **Thread** — smallest execution unit within a process; threads share the process memory
- **Service** — background program, no user interface (e.g. Print Spooler, Windows Update, DHCP Client)

| Feature | Process | Thread | Service |
| :--- | :--- | :--- | :--- |
| Definition | A running program | Smallest execution unit | Background program |
| Memory | Own memory space | Shares with process | Runs in system context |
| User interaction | Usually yes | No (within process) | No |
| Example | notepad.exe | A thread in Chrome | Print Spooler |

**Service states:** Running (active) · Stopped (not running) · Disabled (cannot be started).

> View processes in Task Manager; manage services with `services.msc`. If an application is slow, check CPU and RAM usage in Task Manager.

## System32, SysWOW64 and environment variables

- **System32** — special folder with important system files; on 64-bit Windows it mainly contains **64-bit** system files
- **SysWOW64** (Windows-on-Windows 64) — contains **32-bit** system files on 64-bit Windows, for compatibility
- **WOW64** — the compatibility layer that lets 32-bit apps run on 64-bit Windows

**Environment variables** store settings and paths used by Windows and applications:

| Variable | Points to |
| :--- | :--- |
| `%SystemRoot%` | Windows installation directory |
| `%PATH%` | Locations where executable files are found |
| `%TEMP%` | Temporary files folder |
| `%USERPROFILE%` | Current user's profile folder |
| `%ProgramFiles%` | Program Files folder |

Example: `echo %PATH%` displays the current PATH value.

## Windows Registry

The Registry is a hierarchical database storing settings and configuration for Windows, hardware, installed applications and users.

**Major hives:** **HKLM** HKEY_LOCAL_MACHINE · **HKCU** HKEY_CURRENT_USER · **HKCR** HKEY_CLASSES_ROOT · **HKU** HKEY_USERS · **HKCC** HKEY_CURRENT_CONFIG.

Keys are like folders, subkeys are keys inside keys, values store the actual data. **Value types:** `REG_SZ` string · `REG_DWORD` 32-bit number · `REG_BINARY` binary data. Edit with **Regedit** (`regedit.exe`).

> ⚠️ Always take a backup before editing the Registry.

## Windows installation methods

- **Clean Install** — fresh copy on a blank/formatted disk; new PCs or troubleshooting
- **In-place Upgrade** — newer version, keeps apps, settings and files
- **Bootable USB/DVD** — install from USB/DVD media; common for fresh installs
- **ISO Install** — mount the ISO and run setup.exe from within Windows
- **Network Install** — over the network, e.g. WDS (Windows Deployment Services)
- **Image-based Deployment** — pre-configured image to many systems (Sysprep + imaging tools)

**Clean install flow:** Download ISO → Create boot media → Boot system → Choose disk → Install Windows. Enterprises may use PXE, MDT or Autopilot for large deployments.

> Clean install removes the old OS; upgrade keeps apps and data.

## BIOS vs UEFI

**BIOS** (Basic Input/Output System) initialises hardware and starts the OS. **UEFI** (Unified Extensible Firmware Interface) is the modern firmware with advanced features and better security.

| Feature | BIOS | UEFI |
| :--- | :--- | :--- |
| Boot speed | Slower | Faster |
| Partition support | MBR only | GPT and MBR |
| Security | No Secure Boot | Supports Secure Boot |
| User interface | Text-based (legacy) | GUI-based (modern) |
| Max disk support | Up to 2 TB | Greater than 2 TB |

UEFI Secure Boot prevents unauthorised OS from loading and ensures system integrity. Modern systems mainly use UEFI.

> ⭐ Exam tip: BIOS is older; UEFI is newer, faster and more secure.

---

*Compiled from study material collected by Radu; original handwritten notes series, pages 3–9 of 18.*

Made by Encryption Enchanter — Petcu Radu Valentin
