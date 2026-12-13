# 🔐 Cryptography Concepts — Encryption Enchanter

## ⬇️ Cryptographic downgrade attacks

*When security gets weaker than it should be.*

**What is it?** A protocol downgrade happens when a connection that supports modern security standards is forced or tricked into using an older, weaker protocol or cryptographic configuration.

**How it works:** client and server both support TLS 1.3/1.2, but an attacker interferes with the negotiation and the connection falls back to the weaker option.

**Why it's dangerous:** older protocols or cipher suites may contain known weaknesses:
- Reduced encryption strength
- Exposure to previously fixed vulnerabilities
- Weaker authentication mechanisms
- Increased opportunities for cryptographic attacks

**How it's prevented:**
- Disable obsolete protocol versions
- Enforce modern TLS configurations
- Implement downgrade protection mechanisms
- Keep cryptographic libraries updated
- Monitor suspicious connection negotiation

> 💡 **Key takeaway:** Encryption isn't automatically secure just because it exists. The protocol version and cryptographic configuration matter just as much.

## 🔤 5 encoding types every hacker should know — NOT encryption

| Encoding | Example |
| :--- | :--- |
| **Base64** | `Hello` → `SGVsbG8=` |
| **URL encoding** | space → `%20` |
| **Hex** | `Hi` → `48 69` |
| **Binary** | `A` → `01000001` |
| **ROT13** | `Hello` → `Uryyb` |

> Encoding hides nothing. Anyone can decode it.

---

*Compiled from study material collected by Radu; encoding list by @redforged.*

Made by Encryption Enchanter — Petcu Radu Valentin
