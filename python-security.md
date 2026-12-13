# 🐍 Python Security Cheat Sheet — Encryption Enchanter

The functions I use in all my security projects.

> ⚠️ **Disclaimer — Ethical use only.** Use these techniques only on your own systems or with explicit written permission, for learning and authorised security testing.

## 🔐 Hashing — SHA-256

- `import hashlib` — Import the hashing library
- `hashlib.sha256("password".encode()).hexdigest()` — SHA-256 hash
- `hashlib.md5("text".encode()).hexdigest()` — MD5 hash, do NOT use for passwords!

## 🔒 Simple XOR encryption

- `key = hashlib.sha256("password".encode()).digest()` — Generate a key from a password
- `bytes([b ^ key[i % len(key)] for i, b in enumerate(data)])` — Encrypt with XOR

## 🌐 Networking — Sockets

- `import socket` — Import the networking library
- `s = socket.socket()` — Create a socket
- `s.connect_ex((host, port))` — Check if a port is open
- `s.settimeout(0.5)` — Don't wait more than 0.5 seconds

## 🔍 Regex — Searching text

- `import re` — Import the regex library
- `re.findall(r"\d+\.\d+\.\d+\.\d+", text)` — Find all IP addresses
- `re.match(r"^\d+", text)` — Check if it starts with digits

## 📄 Base64 — Encoding

- `import base64` — Import the library
- `base64.b64encode(data)` — Encode to Base64
- `base64.b64decode(data)` — Decode from Base64

## 📊 Counter — Counting

- `from collections import Counter` — Import Counter
- `Counter(my_list).most_common()` — See the most frequent items

## 📅 Date & time

- `from datetime import datetime` — Import datetime
- `datetime.now()` — Current date and time

---

Made by Encryption Enchanter — Petcu Radu Valentin
