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

---

*Compiled from study material collected by Radu.*

Made by Encryption Enchanter — Petcu Radu Valentin
