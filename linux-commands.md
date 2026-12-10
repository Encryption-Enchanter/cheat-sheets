# 🐧 Linux Commands Cheat Sheet - Encryption Enchanter

Comenzile pe care le folosesc zilnic in Cybersecurity.

## 📁 Navigare & Fisiere

pwd                 # Unde sunt acum?
ls -la              # Listeaza toate fisierele, inclusiv ascunse
cd /etc             # Intra in folderul /etc
mkdir proiect       # Creeaza folder
rm -rf folder       # Sterge folder (ATENTIE!)
cp fisier backup    # Copiaza
mv vechi nou        # Muta / redenumeste
cat fisier.txt      # Afiseaza continut
nano fisier.txt     # Editeaza fisier

## 🔍 Cautare & Info

find / -name "*.txt"    # Cauta fisiere .txt
grep -r "parola" .      # Cauta textul "parola" in fisiere
ps aux                  # Ce procese ruleaza?
top                     # Monitor live
df -h                   # Spatiu liber pe disc
free -h                 # Memorie RAM

## 🌐 Retea - CCNA / Securitate

ip a                    # Adresa mea IP
ping 8.8.8.8            # Am internet?
ss -tuln                # Ce porturi sunt deschise?
netstat -tuln           # La fel, varianta veche
curl ifconfig.me        # IP-ul meu public
traceroute google.com   # Pe unde trece conexiunea?

## 📦 Update - Debian / Ubuntu

sudo apt update && sudo apt upgrade -y
sudo apt install nmap

## 📦 Update - Arch

sudo pacman -Syu
sudo pacman -S nmap

## 📦 Update - Fedora

sudo dnf update -y
sudo dnf install nmap

## 🔐 Permisiuni - FOARTE IMPORTANT

chmod +x script.sh     # Fa scriptul executabil
chmod 777 fisier       # Toata lumea are acces (NU face asta pe server!)
sudo su                # Devin root
whoami                 # Cine sunt eu?

## 🛠️ Tool-uri de Hacker Etic
nmap -sV 192.168.1.1   # Scaneaza porturi + versiuni
nmap -A 192.168.1.1    # Scanare agresiva completa
