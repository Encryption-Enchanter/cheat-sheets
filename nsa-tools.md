# 🦅 NSA Cyber Tools — Encryption Enchanter

Real security tools developed by the National Security Agency and released open-source.

## 🐉 Ghidra — reverse engineering framework

- Install: `sudo apt install ghidra` (Debian/Ubuntu/Kali) · `sudo dnf install ghidra` (Fedora/RHEL)
- Launch: `ghidra` or `ghidraRun`
- **File → Import File...** — load a binary (EXE, ELF, DLL)
- **Analysis → Auto Analyze** — automated analysis
- **Window → Listing** — disassembly (assembly code)
- **Window → Decompiler** — decompiled C-like code
- **Search → For Strings / For References** — readable strings, code references
- Tips: multiple architectures (x86, x64, ARM, MIPS); bookmarks for important locations; comments with `;`; export to C/JSON

## 🐟 GRASSMARLIN — ICS/SCADA security assessment

- Install: `git clone https://github.com/NSACYBER/GRASSMARLIN.git` → `./setup.sh`
- `./grassmarlin.sh -h` — help · `-s <IP/CIDR>` — scan a target network · `-v` — verbose
- Options: `-s <target>` (e.g. 192.168.1.0/24), `-p <profile>`, `-o <folder>`, `-t <threads>`, `-q` quiet
- Identifies devices, services and misconfigurations in industrial networks

## 💧 Apache NiFi — data flow automation (originally NSA "NiagaraFiles")

- Install: download from downloads.apache.org/nifi, extract, `./nifi.sh start`
- `./nifi.sh start | stop | status | restart | run` (foreground/debug)
- Web UI: `http://localhost:8080/nifi` — visual drag-and-drop data flows
- Import Template / Export Flow from the menu; Controller → Services for processors

## 🗄️ Apache Accumulo — scalable data store (NSA, large-scale data)

- Install: download from downloads.apache.org/accumulo, extract, `./bin/accumulo init`
- `./bin/accumulo start | stop | status | shell`
- Shell: `createtable <table>`, `tables`, `insert <table> <row> <cf> <cq> <value>`, `scan <table>`, `deletetable <table>`
- Billions of rows, cell-level security and access control

## 💾 DCP — forensic imaging & data collection

- Install: `git clone https://github.com/NSACYBER/DCP.git` → `./build.sh`
- `dcpu -h` help · `dcpu -l` modules · `dcpu --list-devices` detect storage
- `dcpu --collect /dev/sdX -o /mnt/evidence` — acquire a forensic image
- Options: `--collect <device>`, `--output <path>`, `--format <e01|raw>`, `--hash <md5|sha1|sha256>`, `--verify`, `--log <file>`
- Verified, tamper-evident images (hash-based), modular and scriptable

## 🐧 SELinux — Security-Enhanced Linux (Mandatory Access Control)

- Install: `sudo dnf install selinux-policy-targeted` (RHEL-based) · `sudo apt install policycoreutils selinux-basics` (Debian/Ubuntu)
- `getenforce` — current mode (Enforcing/Permissive/Disabled) · `sestatus` — detailed status
- `setenforce 1` — Enforcing (active protection) · `setenforce 0` — Permissive (log only)
- `semanage fcontext -a -t <type> "<path>"` — add a file context rule
- `restorecon -Rv <path>` — apply correct contexts (recursive)
- `chcon -t <type> <file>` — temporarily change file context
- `audit2why < /var/log/audit/audit.log` — explain AVC denials
- `ausearch -m avc -ts recent` — search recent denials
- `audit2allow -a -M <module>; semodule -i <module>.pp` — create & load a custom policy
- Limits the impact of exploits and malware; fine-grained control over processes, files, services

## 🧩 SIMP — Linux security automation (System Integrity Management Platform)

- Install: `git clone https://github.com/NSA/SIMP.git` → `./install.sh`
- `simp --help` · `simp module list` · `simp deploy` · `simp report`
- `simp bootstrap` — prepare a new system · `simp profile apply <profile>`
- `simp site list | update | deploy` — manage configured sites (nodes)
- Automates Linux hardening, enforces STIG/CIS baselines, Puppet-based

---

*Compiled from study material collected by Radu.*

Made by Encryption Enchanter — Petcu Radu Valentin
