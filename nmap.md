# 🗺️ Nmap Cheat Sheet - Encryption Enchanter

Cum scanezi o retea ca un profesionist.

## 🎯 Scanari de baza
- nmap 192.168.1.1 - Scaneaza porturile comune
- nmap 192.168.1.1-100 - Scaneaza 100 de IP-uri
- nmap 192.168.1.0/24 - Scaneaza toata reteaua
- nmap scanme.nmap.org - Scaneaza un domeniu

## 🔍 Scanari detaliate
- nmap -sV 192.168.1.1 - Afla versiunea serviciilor
- nmap -A 192.168.1.1 - Scanare agresiva, tot: OS, versiuni, scripturi
- nmap -O 192.168.1.1 - Detecteaza sistemul de operare
- nmap -Pn 192.168.1.1 - Sari peste ping, scaneaza direct

## ⚡ Scanari rapide / ascunse
- nmap -F 192.168.1.1 - Scanare rapida, doar porturile comune
- nmap -sS 192.168.1.1 - Scanare stealth SYN, mai greu de detectat
- nmap -T4 192.168.1.1 - Mai rapid
- nmap -p 80,443 192.168.1.1 - Scaneaza doar porturile 80 si 443

## 📄 Salvare rezultate
- nmap -oN rezultat.txt 192.168.1.1 - Salveaza in fisier text
- nmap -oX rezultat.xml 192.168.1.1 - Salveaza in XML

## ⚠️ Reguli
- Scaneaza DOAR reteaua ta sau cu permisiune!
- Nmap e tool de aparare, nu de atac.
- Nu scana IP-uri straine fara acord, e ilegal!

Made by Encryption Enchanter - Petcu Radu Valentin
