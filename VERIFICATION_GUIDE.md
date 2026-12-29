# Technical Self-Verification Guide

This checklist is designed for security reviewers, educators, IT administrators, and technically curious users who wish to independently inspect **RR Raj OfficePro** at **[https://www.rrrajofficepro.com](https://www.rrrajofficepro.com)**.

No proprietary access or special software is required—only a modern web browser (and optionally `curl`).

---

## 1. Verify Transport Security (HTTPS & HSTS)

From your browser's Developer Tools (**Security** tab) or via terminal:

```bash
curl -sI [https://www.rrrajofficepro.com](https://www.rrrajofficepro.com)
