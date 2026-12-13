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

## MBR vs GPT and disk partitioning

Partitioning divides a physical disk into logical sections (partitions) — organising data, installing multiple OS, improving disk management.

**MBR** (Master Boot Record) is the traditional scheme: boot loader and partition table in the first sector (512 bytes). **GPT** (GUID Partition Table) is modern: partition info in multiple locations, more robust.

| Point | MBR | GPT |
| :--- | :--- | :--- |
| Partition limit | Up to 4 primary (or 3 primary + 1 extended) | Many more partitions |
| Disk size | Up to 2 TB | Larger than 2 TB (up to 9.4 ZB) |
| Boot mode | Legacy BIOS | UEFI |
| Reliability | Less reliable, single copy | Backup partition table at end of disk |

**GPT layout:** **ESP** (EFI System Partition) stores UEFI boot files · **MSR** (Microsoft Reserved) do not delete · **Primary** install Windows and store data · **Recovery** Windows Recovery Environment (WinRE). Manage partitions with Disk Management (`diskmgmt.msc`).

> For modern Windows installations, UEFI + GPT is recommended.

## Windows boot process

1. **Power On** — system receives power, CPU starts execution
2. **Firmware (BIOS/UEFI)** — POST (Power-On Self Test), initialises hardware
3. **Boot Manager** — BIOS uses MBR, or UEFI loads Boot Manager from the EFI System Partition
4. **BCD** (Boot Configuration Data, `\Boot\BCD`) — boot entries and options
5. **Winload** (`winload.efi` / `winload.exe`) — loads required files, prepares the OS environment
6. **Kernel loading** — kernel (`ntoskrnl.exe`), drivers and HAL into memory
7. **Services & Session Manager** — `smss.exe` starts, services initialise, user session created
8. **Login screen** — `logonui.exe`; after authentication, user profile loads

**Common boot issues:** boot device not found · BCD missing/corrupt · missing or corrupt `winload.efi`/kernel files · incompatible or bad drivers · bad sectors or file system corruption.

> Keep regular backups and create restore points to recover from boot problems.

## WinRE, imaging and deployment basics

**WinRE** (Windows Recovery Environment) troubleshoots and repairs Windows; boots from installation media or local disk. Tools: Startup Repair, System Restore, Command Prompt, Uninstall Updates, Reset this PC, System Image Recovery.

**Sysprep** prepares a Windows installation for imaging/deployment by removing device-specific information: `/generalize /oobe /shutdown` before capturing the image.

**Imaging** captures the exact state of an installation (OS, apps, settings, data). Tools: DISM, WBAdmin, Clonezilla. Capture (WIM/VHD) and Apply (deploy to target).

**PXE Boot** (Preboot eXecution Environment) boots from a server over the network; requires DHCP, TFTP and WDS.

| Method | Purpose | Key components | Best used for |
| :--- | :--- | :--- | :--- |
| Imaging (WIM/VHD) | Capture & deploy OS | DISM, WinPE, Image | Mass OS deployment |
| Sysprep | Generalize for reuse | Sysprep.exe | Before capturing image |
| PXE Boot | Network boot clients | DHCP, TFTP, WDS | Network deployments |
| MDT | Automate deployments | MDT, WDS, ADK | Enterprise OS deployment |
| Autopilot | Cloud-first deployment | Intune, Entra ID | Modern devices (cloud) |
| SCCM/MECM | Manage & deploy | SCCM, DP, Client | Large enterprise management |

**MDT** (Microsoft Deployment Toolkit): Deployment Share, Task Sequence, Rules, Drivers, Applications; uses WinPE; works with WDS and AD. **Autopilot**: cloud-based for Windows 10/11, device registration + profile in Intune, zero-touch or user-driven, needs internet and Entra ID. **SCCM/MECM** (ConfigMgr): Site Server, DP, SQL DB, Clients; OS deployment, software distribution, patch management, inventory, reporting; on-prem and cloud.

**Typical flow:** Plan → Prepare → Capture → Deploy → Configure → Support. Always test your image in a VM before large-scale deployment.

## Active Directory introduction

**Active Directory (AD)** is Microsoft's directory service for Windows domain networks: it stores information about objects on the network and makes it available to authorised users and administrators. **AD DS** (Active Directory Domain Services) is the core service in Windows Server managing users, computers and resources.

**Purpose:** centralised management of users, computers and resources; secure authentication and authorisation; simpler administration; policy management across the organisation. **Authentication** verifies identity at logon; **authorisation** determines what resources users may access.

**Major components:** **Domain Controller (DC)** server storing AD data and authenticating users · **Users** individual accounts · **Computers** devices joined to the domain · **Groups** collections for easier management and permissions · **Policies (GPOs)** configure user and computer settings.

## Domain, tree and forest

- **Domain** — logical grouping of objects sharing a common database and security boundary (e.g. `ashramacademy.local`)
- **Tree** — one or more domains sharing a contiguous namespace, with automatic two-way transitive trust (root + `sales.ashramacademy.local`, `hr.ashramacademy.local`)
- **Forest** — highest level; collection of one or more trees; own schema, configuration and global catalog; trees can have non-contiguous namespaces and still trust each other

All domains in a forest share the same **schema** (object types and attributes). Forests manage multiple trees/namespaces, separate administrative control, allow mergers/acquisitions, and provide a clear security boundary.

| Feature | Domain | Tree | Forest |
| :--- | :--- | :--- | :--- |
| Definition | Logical grouping of objects | One or more domains, contiguous namespace | One or more trees |
| Namespace | Part of a tree's namespace | Shares contiguous namespace | May have non-contiguous namespace |
| Trust | N/A | Automatic two-way transitive within tree | Two-way trust between trees |
| Schema | Uses forest schema | Uses forest schema | Own schema |

## Domain Controller and domain join

A **Domain Controller** authenticates users and computers, stores and manages the directory database, and applies security policies. Key functions: authentication, policy application (Group Policies), directory database (users, groups, computers, OUs).

**Domain join:** 1. Client asks DNS to locate a DC → 2. DNS returns the DC's IP → 3. Client contacts DC, sends authentication request → 4. DC validates credentials and permissions → 5. Computer account created in AD → 6. Restart, log in with domain credentials.

> Always ensure DNS is configured correctly on the client — without proper DNS, domain join fails because the computer cannot locate the Domain Controller.

## AD Users and Computers (ADUC) and OUs

**ADUC** is an MMC snap-in to manage users, groups, computers and Organizational Units in AD DS. **Users** represent people, **Computers** represent joined devices, **OUs** are containers organising objects for management, delegation and Group Policy.

**Why OUs:** logical structure; permissions/admin control delegated at OU level; GPOs linked to OUs; easier management and scalability. Example: `OU=HR` (Employees, Managers), `OU=IT` (Servers, Workstations), `OU=Sales` (Domestic, International).

**Common ADUC tasks:** create/modify/disable/delete user accounts; reset passwords; create and manage security groups; add computers to the domain; move objects between OUs; delegate control of OUs; link GPOs; enable/disable accounts; view/modify object properties; search for objects.

> Use OUs and groups instead of individual settings for better security and easy management.

## Users and groups

A **user** is an individual allowed to access a computer/network, with a profile, permissions, settings and unique credentials. A **group** is a collection of users — assign permissions to groups, members inherit them.

**Security groups** manage access to files, folders, printers and applications (assign permissions). **Distribution groups** send email to many users at once; no access permissions.

**Group scopes:** **Local** exists on one computer, manages local resources (Administrators on a server) · **Global** users from its own domain, manages access within a domain (Finance_Users) · **Universal** users/groups from any domain in the forest, access across domains (All_Employees).

**Best practice:** assign permissions to groups, not individual users; least privilege; organise by roles and responsibilities; regularly review membership and permissions.

## Trust relationships and Global Catalog

A **trust relationship** is a secure link between two AD domains (or forests) allowing users from one domain to access resources in another. Needed for resource sharing, multi-domain administration, mergers and acquisitions.

> Trust does not automatically mean full access — permissions are still controlled by ACLs on resources.

**By direction:** **One-way** access in one direction only (A trusts B: users in A can access B, not vice versa) · **Two-way** access both directions. **By transitivity:** **Transitive** A trusts B and B trusts C → A automatically trusts C · **Non-transitive** limited to the specified domain only.

A **Global Catalog (GC)** is a special domain controller storing a partial replica of every object in the entire forest: all user objects (name, logon, email, phone), universal group membership, domain/configuration/schema naming context, partial attribute set (PAS). Enabled on at least one DC in each domain.

---

*Compiled from study material collected by Radu; original handwritten notes series, pages 3–18 of 18.*

Made by Encryption Enchanter — Petcu Radu Valentin
