# 🪟 Windows Commands — Encryption Enchanter

Essential Windows commands for diagnostics, networking and cleanup. Run them in Command Prompt or PowerShell; some need an elevated (administrator) prompt.

## Processes & network

- `tasklist` — List the processes currently running on your PC
- `ping google.com` — Test whether your PC can reach Google
- `ipconfig /all` — Show configuration details for all network adapters
- `netstat -ano` — List network connections and their process IDs
- `tracert google.com` — Trace the network path from your PC to Google

## Disk & system repair

- `chkdsk C:` — Check the C: drive for file system errors
- `sfc /scannow` — Scan and repair protected Windows system files

## Cleanup

- `del /q/f/s %TEMP%\*` — Delete files in your temporary folder and its subfolders

## 25 Windows IT commands

Some commands require parameters, elevated privileges, or additional installation.

| Command | What it does |
| :--- | :--- |
| `systeminfo` | View system details |
| `hostname` | Show computer name |
| `whoami` | Show current identity |
| `tasklist` | List active processes |
| `pnputil` | Manage driver store |
| `winget` | Manage installed apps |
| `sc query` | Check service status |
| `wevtutil` | Read Windows events |
| `schtasks` | List scheduled tasks |
| `gpresult` | Check applied policies |
| `ipconfig` | View IP configuration |
| `nslookup` | Query DNS records |
| `ping` | Test host reachability |
| `tracert` | Trace network hops |
| `netstat` | List network sessions |
| `route` | Inspect IP routes |
| `getmac` | Show MAC addresses |
| `net use` | Show network mappings |
| `chkdsk` | Check volume errors |
| `sfc` | Verify system files |
| `dism` | Service OS images |
| `robocopy` | Copy files reliably |
| `icacls` | View file permissions |
| `powercfg` | Check power settings |
| `perfmon` | Monitor performance |

## System32 vs SysWOW64 — why the names look backwards

On 64-bit Windows 11:

- **System32** contains native **64-bit** Windows system files, used by 64-bit applications and the operating system itself
- **SysWOW64** contains **32-bit** system files and libraries, allowing older 32-bit applications to run on 64-bit Windows

Microsoft uses **WOW64** (Windows 32-bit on Windows 64-bit) to support 32-bit applications on 64-bit Windows. The folder names stayed for backward compatibility, so they look swapped.

## CMD vs PowerShell

| | Command Prompt (CMD) | Windows PowerShell |
| :--- | :--- | :--- |
| **Main purpose** | Basic command-line commands and simple system tasks | Commands plus powerful scripting for automation and system administration |
| **Commands** | Traditional text-based commands (`dir`, `copy`, `ipconfig`) | Cmdlets (`Get-Process`, `Get-Service`); can also run most CMD commands |
| **Scripting** | Limited (batch files, `.bat`) | Powerful scripting language (`.ps1` scripts, advanced automation) |
| **Output** | Plain text | Rich, structured objects that can be filtered and piped |
| **Best for** | Basic troubleshooting, quick one-off commands | System administration, automation, managing multiple systems, complex data |
| **Common users** | General users, help desk | IT administrators, system engineers, advanced users |
| **Examples** | `dir`, `ipconfig`, `ping`, `copy`, `net user` | `Get-Process`, `Get-Service`, `Get-ADUser`, `Get-NetIPConfiguration`, `Restart-Computer` |

> 💡 **Best practice:** CMD for simple, quick tasks; PowerShell when you need more control, automation, or to manage multiple systems. Learn both — PowerShell is the future.

## 📶 Your laptop remembers every Wi-Fi password

Windows stores every network you ever joined — and the password is readable in plain text by anyone using your logged-in account.

- `netsh wlan show profiles` — list every saved Wi-Fi network
- `netsh wlan show profile name="NetworkName" key=clear` — show that network's password ("Key Content"); may need Run as administrator
- `netsh wlan delete profile name="NetworkName"` — forget an old network for good

**Why it matters:** anyone with 10 seconds on your unlocked laptop gets your home and office Wi-Fi passwords.

**Fix:** lock it every time you walk away — **Win + L** — and delete old networks you no longer use. On a Mac, saved passwords live in **Keychain Access** → search the network → Show password (needs your login).

## Sysinternals — 5 free Microsoft tools every defender should know

| Tool | What it answers |
| :--- | :--- |
| **Process Explorer** | Task Manager on steroids: full process tree, handles, DLLs |
| **Autoruns** | Everything that auto-starts on the machine |
| **Process Monitor** | What is a program doing right now: live file, registry and network activity |
| **TCPView** | Who talks to the internet: live connections and which process owns them |
| **Sysmon** | The defender's logger: detailed process and connection logs for detection |

All free from Microsoft Sysinternals (learn.microsoft.com/sysinternals).

## 🪟 74 Windows commands reference

Open Command Prompt: **Win + R → cmd → Enter**.

### Network & system basics

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `ipconfig` | IP configuration | `ipconfig /all` |
| `systeminfo` | System information | `systeminfo` |
| `netstat` | Network statistics | `netstat -ano` |
| `whoami` | Current user | `whoami` |
| `getmac` | MAC address (`/v` verbose) | `getmac /v` |
| `hostname` | Computer name | `hostname` |
| `ver` | Windows version | `ver` |
| `winver` | Windows version and build | `winver` |
| `ping` | Test connectivity | `ping -n 4 example.com` |
| `tracert` | Trace route | `tracert example.com` |
| `nslookup` | Query DNS | `nslookup example.com` |
| `tasklist` | Running processes | `tasklist` |
| `taskkill` | End a process (`/IM` image name, `/F` force) | `taskkill /IM notepad.exe /F` |

### Files, folders & disks

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `sfc` | Scan and repair system files | `sfc /scannow` |
| `chkdsk` | Check disk for errors | `chkdsk C:` |
| `diskpart` | Manage disks and partitions | `diskpart` then `list disk` |
| `format` | Format a drive | `format /?` |
| `xcopy` | Copy files and directories | `xcopy C:\source D:\dest /E` |
| `robocopy` | Advanced file copy | `robocopy C:\source D:\dest /E` |
| `dir` | List files and directories | `dir C:\` |
| `cd` | Change directory | `cd C:\Users` |
| `md` | Create directory | `md NewFolder` |
| `rd` | Remove directory | `rd OldFolder` |
| `del` | Delete files | `del C:\file.txt` |
| `copy` | Copy files | `copy C:\file.txt D:\` |
| `move` | Move files | `move C:\file.txt D:\` |
| `ren` | Rename | `ren oldname.txt newname.txt` |
| `type` | Display text file | `type C:\file.txt` |
| `find` | Search text in files | `find "error" C:\log.txt` |
| `findstr` | Search strings in files | `ipconfig /all \| findstr DNS` |
| `sort` | Sort file contents | `sort < names.txt` |
| `comp` | Compare two files | `comp file1.txt file2.txt` |
| `fc` | Compare files, show differences | `fc file1.txt file2.txt` |

### Administration & services

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `tree` | Directory structure, graphically | `tree C:\` |
| `attrib` | Change file attributes | `attrib +r C:\file.txt` |
| `cipher` | File encryption (EFS) | `cipher /e C:\SecretFolder` |
| `compact` | File compression | `compact /c C:\folder` |
| `powercfg` | Power settings | `powercfg /energy` |
| `shutdown` | Shut down or restart | `shutdown /?` |
| `gpupdate` | Update Group Policy | `gpupdate /force` |
| `gpresult` | Group Policy results | `gpresult /r` |
| `net user` | Manage user accounts | `net user` |
| `net localgroup` | Manage local groups | `net localgroup Administrators` |
| `net start` | Start a service | `net start "Print Spooler"` |
| `net stop` | Stop a service | `net stop "Print Spooler"` |
| `netsh` | Network configuration | `netsh wlan show profiles` |
| `sc` | Manage Windows services | `sc query` |
| `reg` | Manage registry | `reg query HKLM\Software` |
| `runas` | Run as a different user | `runas /user:Admin cmd` |
| `schtasks` | Schedule commands and programs | `schtasks /query` |

### System information & management

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `wmic` | Legacy WMI tool — deprecated, use PowerShell CIM cmdlets | `wmic os get Caption,Version` |
| `assoc` | File extension associations | `assoc .txt` |
| `ftype` | File types | `ftype txtfile` |
| `driverquery` | Installed device drivers | `driverquery` |
| `msinfo32` | System information | `msinfo32` |
| `mmc` | Microsoft Management Console | `mmc` |
| `eventvwr` | Event Viewer | `eventvwr` |
| `services.msc` | Services console | `services.msc` |

**Modern PowerShell alternatives:** `Get-CimInstance Win32_OperatingSystem` (OS details) · `Get-CimInstance Win32_BIOS` (BIOS) · `Get-CimInstance Win32_ComputerSystem` (computer).

### Windows tools & command-line essentials

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `devmgmt.msc` | Device Manager | `devmgmt.msc` |
| `diskmgmt.msc` | Disk Management | `diskmgmt.msc` |
| `taskmgr` | Task Manager | `taskmgr` |
| `perfmon` | Performance Monitor | `perfmon` |
| `resmon` | Resource Monitor | `resmon` |
| `msconfig` | System Configuration | `msconfig` |
| `control` | Control Panel | `control` |
| `mstsc` | Remote Desktop Connection | `mstsc` |
| `cleanmgr` | Disk Cleanup | `cleanmgr` |
| `defrag` | Analyse drive fragmentation | `defrag C: /A` |
| `fsutil` | List drives | `fsutil fsinfo drives` |
| `path` | Display or set PATH | `path` |
| `set` | Environment variables | `set` |
| `echo` | Display text | `echo Hello World` |
| `cls` | Clear the screen | `cls` |
| `query` | List session-host processes | `query process *` |

---

*Compiled from study material collected by Radu; original posts by @mramaechina, @3s.cop.laptops.an and @cyberwithjohann.*

Made by Encryption Enchanter — Petcu Radu Valentin
