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

---

*Compiled from study material collected by Radu; original posts by @mramaechina, @3s.cop.laptops.an and @cyberwithjohann.*

Made by Encryption Enchanter — Petcu Radu Valentin
