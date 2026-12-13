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

## 🐍 Python basics for cyber

**Basics**

- `print("hi")` — Show text on screen
- `port = 22` — Store a value in a variable
- `input()` — Read what the user types
- `len(x)` — How long something is

**Strings**

- `s.split()` — Split into words
- `s.strip()` — Trim spaces and newlines
- `s.lower()` — Make it lowercase
- `f"{ip}:{port}"` — Build text with an f-string
- `"admin" in s` — Is it in the text?
- `s.encode()` — Text to bytes

**Files**

- `open("auth.log")` — Open a file
- `f.read()` — Read the whole file
- `f.readlines()` — List of lines
- `with open(...) as f:` — Auto-close the file when done

**Lists & dicts**

- `ips.append(x)` — Add to a list
- `for ip in ips:` — Loop over items
- `d.get("user")` — Read a dict key safely
- `sorted(ips)` — Sorted copy

**Important functions**

- `print()` — Display text or variables
- `len()` — Get length of an object
- `input()` — Receive user input
- `open()` — Open a file (like a log)
- `range()` — Generate a sequence of numbers
- `split()` — Split a string
- `join()` — Combine into a string
- `int()` — Convert to integer
- `encode()` — Convert text to bytes

**Modules for cyber**

- `import os` — Files, folders, paths
- `import socket` — Network connections
- `import hashlib` — Hash a file
- `import re` — Find patterns in text
- `import json` — Read JSON data

**Run it**

- `python3 scan.py` — Run a script
- `pip install requests` — Add a library
- `python3 -m venv env` — New virtual environment

---

*Python basics compiled from study material collected by Radu; original cheat sheets by @cyber.dojo.app (Cyber Dojo).*

Made by Encryption Enchanter — Petcu Radu Valentin
