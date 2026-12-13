# 🎤 Coding Interview Tips — Encryption Enchanter

How to answer: not one vague line, but a clear definition with the mechanism and a practical use. The pattern that wins interviews.

## What is an API?

❌ "A way to get data."
✅ An API is a **contract**: you send a request in an agreed format, and the service returns a structured response.

## What is a REST API?

❌ "An API for the web."
✅ A REST API exposes **resources** through predictable URLs and uses standard HTTP methods — GET, POST, PUT, DELETE — to operate on them.

## What is a closure in JavaScript?

❌ "A function inside a function."
✅ A closure is when a function remembers variables from its outer scope, even after the outer function has finished running.

## What is event bubbling?

❌ "It goes up."
✅ Event bubbling means an event starts at the target element and propagates upward through its ancestors unless propagation is stopped.

## What is async/await?

❌ "It makes async code easier."
✅ async/await is syntax built on promises that lets you write asynchronous code in a readable, sequential style while still being non-blocking.

## What is debouncing?

❌ "It delays a function."
✅ Debouncing ensures a function runs only after a pause in repeated events — useful for search inputs, resize handlers and rate control.

## SQL vs NoSQL?

❌ "One is relational."
✅ SQL databases use structured tables and relationships; NoSQL databases are more flexible for document, key-value or wide-column data models, depending on the use case.

## `==` vs `===` in JavaScript?

❌ "`===` is stricter."
✅ `==` compares after type coercion. `===` compares both value and type, so there are no surprises.

## `let` vs `const` vs `var`?

❌ "const cannot change."
✅ `var` is function-scoped and can be hoisted in confusing ways. `let` and `const` are block-scoped, and `const` prevents reassignment of the binding.

## Web security testing — Q&A

**Primary goal of web application security testing?**
To identify security flaws before they are exploited by attackers.

**Primary focus of web application penetration testing?**
Identifying and exploiting vulnerabilities to validate risks.

**Security testing vs penetration testing?**
Security testing is broader and includes both manual and automated techniques, while penetration testing focuses on manual exploitation of vulnerabilities.

**Purpose of code review and static analysis?**
To identify coding flaws and security misconfigurations.

**Why do organisations run bug bounty programs?**
To involve a broader pool of external experts in identifying vulnerabilities.

**Automated tool commonly used in web app security testing?**
Burp Suite.

**OWASP risk rating:** Likelihood (threat agent + vulnerability factors) × Impact (technical + business) → overall risk severity (Note / Low / Moderate / High / Critical).

---

*Compiled from study material collected by Radu; original series by DataWarlord Official (@datawarlord_official) and NTECH (@ordunoble).*

Made by Encryption Enchanter — Petcu Radu Valentin
