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

---

*Compiled from study material collected by Radu; original posts by @mramaechina and @3s.cop.laptops.an.*

Made by Encryption Enchanter — Petcu Radu Valentin
