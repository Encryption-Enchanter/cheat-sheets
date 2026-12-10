# 🐍 Python Security Cheat Sheet - Encryption Enchanter

Functiile pe care le folosesc in toate proiectele mele de securitate.

## 🔐 Hash - SHA-256
- import hashlib - Importa libraria de hash
- hashlib.sha256("parola".encode()).hexdigest() - Hash SHA-256
- hashlib.md5("text".encode()).hexdigest() - Hash MD5, NU folosi pentru parole!

## 🔒 Criptare simpla XOR
- key = hashlib.sha256("parola".encode()).digest() - Genereaza cheie din parola
- bytes([b ^ key[i % len(key)] for i, b in enumerate(data)]) - Cripteaza cu XOR

## 🌐 Retea - Socket
- import socket - Importa libraria de retea
- s = socket.socket() - Creeaza un socket
- s.connect_ex((host, port)) - Verifica daca un port e deschis
- s.settimeout(0.5) - Nu astepta mai mult de 0.5 secunde

## 🔍 Regex - Cautare in text
- import re - Importa libraria de regex
- re.findall(r"\\d+\\.\\d+\\.\\d+\\.\\d+", text) - Gaseste toate IP-urile
- re.match(r"^\\d+", text) - Verifica daca incepe cu cifre

## 📄 Base64 - Codare
- import base64 - Importa libraria
- base64.b64encode(data) - Codifica in Base64
- base64.b64decode(data) - Decodifica din Base64

## 📊 Counter - Numarare
- from collections import Counter - Importa Counter
- Counter(lista).most_common() - Vezi cele mai frecvente elemente

## 📅 Data si ora
- from datetime import datetime - Importa datetime
- datetime.now() - Data si ora acum

Made by Encryption Enchanter - Petcu Radu Valentin
