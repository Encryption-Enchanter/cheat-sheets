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

## System32 vs SysWOW64 — why the names look backwards

On 64-bit Windows 11:

- **System32** contains native **64-bit** Windows system files, used by 64-bit applications and the operating system itself
- **SysWOW64** contains **32-bit** system files and libraries, allowing older 32-bit applications to run on 64-bit Windows

Microsoft uses **WOW64** (Windows 32-bit on Windows 64-bit) to support 32-bit applications on 64-bit Windows. The folder names stayed for backward compatibility, so they look swapped.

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
