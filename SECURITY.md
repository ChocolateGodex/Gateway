# Security Policy

FamGate handles real money, so security reports get priority.

## Reporting a vulnerability

**Do not open a public issue.** Use GitHub's private
[Security Advisory](../../security/advisories/new) form, or email the maintainer.

Include: affected version/commit, a reproduction, and impact. Expect a reply
within 72 hours and a fix or mitigation within 14 days for anything serious.

## Out of scope

- Findings on your own misconfigured deployment (default admin password, `.env`
  committed, port 8000 exposed with plain HTTP, debug mode on)
- Anything requiring physical access to the host
- Rate-limit bypasses that need an already-valid API key with unlimited scope

## If you deployed this

| Must do | Why |
|---|---|
| `SECRET_KEY` / `CREDS_KEY` → 32-byte random | Session forgery + vault decryption |
| HTTPS in front (Caddy/nginx + real cert) | Checkout pages and API keys travel over the wire |
| Firewall: expose 80/443 only | App port `8000` should never be public |
| Strong admin password | Dashboard = every order + every credential |
| `chmod 600 .env` | Holds SMTP password, IMAP password, gateway secrets |
| Encrypt `data/` at rest or back it up encrypted | SQLite holds orders, UTRs, encrypted gateway keys |
| Rotate `fp_live_…` keys on any suspicion | Key + secret can create orders in your name |

## What the app already does

- Fernet (AES-128-CBC + HMAC) encrypted credential vault
- HMAC-SHA256 signatures on every outgoing webhook
- SSRF guards on webhook URLs (private ranges blocked)
- Global UTR de-duplication (one bank transfer can't pay twice)
- Per-key and per-IP rate limits
- Constant-time comparison for all signature checks

## Secrets that must never be committed

`.env`, `data/*.db`, `data/*.log`, any `*.pem` / `*.key`, and anything under
`data/mail_outbox.log` (contains OTPs in dev mode). `.gitignore` covers these —
double-check before pushing.
