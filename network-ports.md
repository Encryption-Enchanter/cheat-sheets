# 🚪 25 Common Networking Ports — Encryption Enchanter

*Essential ports every IT professional should know.*

| Port | Service | What it does |
| :--- | :--- | :--- |
| **20** | FTP (Data) | File transfer, data channel |
| **21** | FTP (Control) | File transfer, control channel |
| **22** | SSH | Secure remote login and administration |
| **23** | Telnet | Remote login, unencrypted |
| **25** | SMTP | Sending email between mail servers |
| **53** | DNS | Name resolution: names to IP addresses |
| **67** | DHCP (Server) | Assigns IP addresses to clients |
| **68** | DHCP (Client) | Obtains an IP address from DHCP |
| **69** | TFTP | Trivial File Transfer Protocol, simple file transfer |
| **80** | HTTP | Web traffic, unencrypted |
| **110** | POP3 | Retrieve email from a server (download) |
| **143** | IMAP | Access and sync email on the server |
| **161** | SNMP | Network monitoring and management |
| **162** | SNMP (Trap) | Receive alerts and notifications from devices |
| **389** | LDAP | Directory services: user and resource lookup |
| **443** | HTTPS | Secure web traffic, HTTP over TLS/SSL |
| **3389** | RDP | Remote Desktop (Windows) |
| **3306** | MySQL | MySQL database service |
| **5432** | PostgreSQL | PostgreSQL database service |
| **6379** | Redis | In-memory data store (caching) |
| **8080** | HTTP-Alt | Alternative HTTP, often for web apps |
| **8443** | HTTPS-Alt | Alternative HTTPS, secure web apps |
| **27017** | MongoDB | MongoDB database service |
| **11211** | Memcached | Distributed memory caching service |
| **5900** | VNC | Remote desktop, Virtual Network Computing |

## ➕ More ports worth knowing

| Port | Service | What it does |
| :--- | :--- | :--- |
| **88** | Kerberos | Authentication in Windows/Active Directory domains |
| **123** | NTP | Time synchronisation — wrong time breaks logins and certificates |
| **135** | MS-RPC | Windows remote procedure calls, classic attack surface |
| **137–139** | NetBIOS | Old Windows file/printer sharing and name service |
| **179** | BGP | Routing between networks on the internet |
| **389/636** | LDAP / LDAPS | Directory services; 636 is the TLS version — prefer it |
| **445** | SMB | Windows file sharing — famous for EternalBlue/WannaCry |
| **465** | SMTPS | Email submission over TLS |
| **514** | Syslog | Sending logs to a central server (UDP) |
| **587** | SMTP Submission | The correct port for clients sending email |
| **993** | IMAPS | IMAP over TLS |
| **995** | POP3S | POP3 over TLS |
| **1194** | OpenVPN | VPN tunnel |
| **1433** | MS SQL Server | Microsoft database service |
| **1521** | Oracle DB | Oracle database service |
| **1723** | PPTP | Old, broken VPN protocol — avoid |
| **2049** | NFS | Linux/Unix network file sharing |
| **5060** | SIP | VoIP phone calls signalling |
| **51820** | WireGuard | Modern, fast VPN tunnel (UDP) |
| **8883** | MQTT over TLS | IoT messaging, secure version |

> 💡 Unencrypted ones to watch: Telnet (23), FTP (20/21), HTTP (80), POP3 (110), LDAP (389) — credentials travel in plain text. Prefer SSH (22), SFTP, HTTPS (443) and LDAPS (636).

---

*Compiled from study material collected by Radu; original chart by UCFYX.*

Made by Encryption Enchanter — Petcu Radu Valentin
