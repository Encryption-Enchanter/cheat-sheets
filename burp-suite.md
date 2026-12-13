# 🕷️ Burp Suite Beginner — Encryption Enchanter

Common tools, shortcuts and quick examples for beginners. Burp Suite sits between your browser and the website, letting you see and modify the HTTP requests your browser sends.

> ⚠️ **Disclaimer — Ethical use only.** Only test websites you own or have explicit permission to test. Unauthorised testing is illegal in most countries, including Romania/EU.

## 1. Basic setup

```text
browser → Burp → website
```

- Default proxy listener: `127.0.0.1:8080`
- Or use Burp's built-in browser, already set up

## 2. Proxy — see what your browser sends

- **Intercept is on** — hold each request so you can edit it before it leaves
- **Forward** — send the held request on
- **Drop** — throw the request away
- **HTTP history** — every request and response, logged
- **Open browser** — Burp's own browser, already set up
- **Target > Scope** — only log the site you're testing, so the history stays clean

## 3. Core tools

- **Target** — site map of every page and request Burp has seen
- **Repeater** — edit one request and resend it, as many times as you like
- **Intruder** — send many requests automatically, swapping values from a list
- **Decoder** — encode and decode Base64, URL, hex

## 4. More tools — compare, log, organise

- **Comparer** — spot the difference between two responses
- **Sequencer** — test how random session tokens are
- **Logger** — every request any Burp tool makes
- **Organizer** — save interesting requests for later
- **Extensions (BApp Store)** — add free community add-ons
- **Dashboard** — running tasks and the event log

## 5. Keyboard shortcuts (default, Windows/Linux)

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+R` | Send request to Repeater |
| `Ctrl+I` | Send request to Intruder |
| `Ctrl+Space` | Send it (in Repeater) |
| `Ctrl+F` | Forward an intercepted request |
| `Ctrl+T` | Turn intercept on or off |
| `Ctrl+Shift+B` | Base64-decode the selected text |

## 6. Repeater workflow

1. **Right-click > Send to Repeater** — copy a request from HTTP history
2. **Change one value** — e.g. `?id=1` becomes `?id=2`
3. **Send, then read the response** — did the status code, length or content change?

> 💡 Change one thing at a time, so you know what caused the difference.

## 7. Decoder basics

- **Decode as > Base64** — turn Base64 back into readable text
- **Decode as > URL** — `%20` becomes a space again
- **Hash > SHA-256** — get the hash of any value

## 8. Intruder attack types

Mark where the payloads go with `§` markers, then pick how the lists are combined:

| Type | How it works |
| :--- | :--- |
| **Sniper** | One list, one position at a time |
| **Battering ram** | Same value in every position |
| **Pitchfork** | Several lists, stepped together |
| **Cluster bomb** | Every combination of the lists |

> ℹ️ In the free **Community Edition**, Intruder works but is deliberately slowed down.

## 9. Status codes basics

| Code | Meaning |
| :--- | :--- |
| `200` | OK, it worked |
| `302` | Redirect (often after a login) |
| `403` | Forbidden |
| `500` | Server error (something broke) |

## 10. Beginner examples — common tests & what they show

| Test | What it checks |
| :--- | :--- |
| `?id=1` → `?id=2` | Can you see someone else's data? (broken access control / IDOR) |
| `price=100` → `price=1` | Does the server re-check the price, or trust the client? |
| Delete the Cookie header | Does the page still load without authentication? |
| `name=test'` | A database error hints at SQL injection |
| `q=<b>hi</b>` | Bold text back? The input isn't encoded (possible XSS) |
| `role=user` → `role=admin` | Can you give yourself more access? (privilege escalation) |

## Short reference

| Tool | Short meaning |
| :--- | :--- |
| Proxy | Catch and edit traffic |
| Target | Map the site |
| Repeater | Edit and resend |
| Intruder | Automate payloads |
| Decoder | Encode / decode |
| Comparer | Diff two items |

---

*Compiled from study material collected by Radu; original cheat sheet by @cyber.dojo.app (Cyber Dojo).*

Made by Encryption Enchanter — Petcu Radu Valentin
