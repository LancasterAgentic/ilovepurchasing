# Infrastructure Subprocessors — I Love Purchasing

> **Canonical URL:** [https://ilovepurchasing.com/subprocessors](https://ilovepurchasing.com/subprocessors)  
> **Updated:** December 10, 2026  
> **Legal Entity:** Lancaster Agentic LLC (`Florida, USA`)  
> **Privacy Contact:** [privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com)

Lancaster Agentic LLC uses the vetted cloud infrastructure subprocessors listed below to host and deliver I Love Purchasing (`ilovepurchasing.com` and `app.ilovepurchasing.com`). A current list of subprocessors is also available on request at [privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com).

| Subprocessor | Purpose | Data Processed | Region |
|---|---|---|---|
| **Cloudflare, Inc.** | Edge CDN, WAF, DNS, Pages hosting (`ilovepurchasing.com`), Workers, Turnstile anti-spam, D1 inquiry database (`site_inquiries`), cookieless Web Analytics | Website inquiries, edge request metadata, keyed anti-spam IP hashes | Global / United States |
| **Vercel Inc.** | Web application hosting, edge delivery, and anti-bot protection (`app.ilovepurchasing.com`) | HTTP request metadata, session cookies, web application traffic, anti-bot verification signals | United States / Global Edge |
| **Convex, Inc.** | Application database, authentication state, workspace permissions, audit logs, and AES-256 encrypted credential vault | Account identifiers, workspace settings, per-person permissions, sealed credentials, audit metadata | United States |
| **Hetzner Online GmbH** | Purchasing sync engine and ERP connector worker infrastructure | Transient ERP inventory, vendor, and purchase order processing and TLS termination | United States / Germany (EU) |
| **Resend, Inc.** | Transactional email delivery (sign-in verification codes, team invitations, inquiry notices) | Recipient email address, verification code, invitation or inquiry metadata | United States |
| **PostHog, Inc.** | Consent-gated product analytics and input- and text-masked session replay (EU, UK, and Switzerland strictly opt-in and blocked prior to consent; suppressed when GPC is active) | Anonymous funnel events, opaque hashed user IDs, masked DOM replay snapshots | United States (US Cloud) |
| **Functional Software, Inc. (Sentry)** | Allow-list scrubbed application error monitoring on `app.ilovepurchasing.com` (errors only, zero session replay, zero tracing) | Scrubbed error stack traces, request identifiers, and technical runtime metadata (zero raw payloads or credentials) | United States |
| **Google LLC (optional)** | Optional Sign in with Google SSO (only if chosen by user) | OAuth `openid`, email, and profile identity assertion | United States / Global |
| **Microsoft Corporation (optional)** | Optional Sign in with Microsoft SSO (only if chosen by user) | OAuth `openid`, email, and profile identity assertion | United States / Global |

---

## Related Trust Documents

- [Security Policy (`SECURITY.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/SECURITY.md)
- [Security Architecture (`docs/security.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/security.md)
- [Data Processing Addendum (`docs/dpa.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/dpa.md)
- [Privacy Policy](https://ilovepurchasing.com/privacy) · [Terms of Service](https://ilovepurchasing.com/terms)
