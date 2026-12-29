# Technical Self-Verification Guide

This checklist is designed for security reviewers, educators, IT administrators, and technically curious users who wish to independently inspect **RR Raj OfficePro** at **[https://www.rrrajofficepro.com](https://www.rrrajofficepro.com)**.

No proprietary access or special software is required—only a modern web browser (and optionally `curl`).

---

## 1. Verify Transport Security (HTTPS & HSTS)

From your browser's Developer Tools (**Security** tab) or via terminal:

```bash
curl -sI [https://www.rrrajofficepro.com](https://www.rrrajofficepro.com)
```

Confirm the presence of:
- `HTTP/2 200` (or `HTTP/3`)
- `Strict-Transport-Security` header with `max-age`, `includeSubDomains`, and `preload`
- `X-Content-Type-Options: nosniff`
- `Content-Security-Policy`
- Valid TLS 1.3 certificate

---

## 2. Verify On-Device Document Handling

1. Open any core authoring workspace (e.g., **Lekh**, **Ganak**, **Drishya**, or **Smriti**).
2. Open **DevTools → Network**.
3. Type unique test text into a new document, insert sample spreadsheet data, or create a sample note.
4. Confirm there are **no outbound `POST`/`PUT` requests** carrying your document body to remote servers while editing.

---

## 3. Verify Isolated Security Workspace (**Kavach**)

1. Open **[https://www.rrrajofficepro.com/kavach/app/](https://www.rrrajofficepro.com/kavach/app/)**.
2. Inspect the `Content-Security-Policy` response header in **DevTools → Network**.
3. Confirm **`connect-src 'none'`** is enforced, instructing the browser itself to block outbound network requests from that isolated workspace.

---

## 4. Verify Cryptographic Script Integrity (SHA-384 SRI)

1. Open **DevTools → Elements** (or View Page Source).
2. Inspect loaded `<script>` and stylesheet tags referencing hashed assets.
3. Confirm the presence of `integrity="sha384-..."` attributes ensuring the browser verifies each asset's cryptographic digest prior to execution.

---

## 5. Verify Offline Continuity

1. Visit a core workspace once while online so its service worker registers.
2. In **DevTools → Network** (or **Application → Service Workers**), toggle **Offline**.
3. Reload the workspace and confirm core authoring remains available without an active internet connection.

---

## 6. Verify External Link Hygiene

1. Inspect outbound anchor tags using `target="_blank"`.
2. Confirm appropriate `rel="noopener"` protection to prevent reverse-tabnabbing across browser tabs.

---

## 7. Verify Domain Integrity & Indexing Controls

Check our public machine-readable files directly:
- `https://www.rrrajofficepro.com/robots.txt`
- `https://www.rrrajofficepro.com/sitemap.xml`
- `https://www.rrrajofficepro.com/privacy/`

Confirm that legal and privacy documentation is directly readable and transparent to both users and standard crawlers.

---

## Reporting a Discrepancy

If any check above produces an unexpected result in your browser:
- For **general verification confirmations or UX notes**, open a public **GitHub Issue**.
- For **potential security vulnerabilities**, follow the private reporting instructions in **[SECURITY.md](./SECURITY.md)**.
