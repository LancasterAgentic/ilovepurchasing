# Security Architecture — I Love Purchasing

> **Canonical URL:** [https://ilovepurchasing.com/security](https://ilovepurchasing.com/security)  
> **Legal Entity:** Lancaster Agentic LLC (`Florida, USA`)  
> **Security Contact:** [security@lancasteragentic.com](mailto:security@lancasteragentic.com) · [/.well-known/security.txt](https://ilovepurchasing.com/.well-known/security.txt)

---

## 1. Per-Person Permissions & Least Privilege

I Love Purchasing enforces granular, server-side per-person permissions for every connected ERP or inventory workspace:

| Permission Level | UI Indicator | Capabilities |
|---|---|---|
| **Off** | Disabled | User and their linked AI assistants cannot read or write data for this system. |
| **Read-Only** | Blue | View inventory levels, sales velocity, vendor lead times, open POs, and AI reorder analysis; cannot create purchase orders. |
| **Read & Write** | Green | Full inventory analysis plus direct purchase order creation (on supported native-PO ERPs) or export after buyer review. |

Administrators can grant warehouse managers, finance teams, or junior buyers **Read-Only** forecasting access while restricting purchase order creation strictly to authorized buyers.

---

## 2. Encrypted Credentials & Per-Company Isolated Sync

- **Customer-Controlled Credentials (BYO OAuth & API Keys):** Organizations connect their own ERP accounts via OAuth 2.0/2.1 or customer-supplied API credentials. Credentials are transmitted exclusively over TLS and envelope-encrypted at rest (AES-256) inside our Convex-backed workspace vault.
- **Per-Company Isolated Sync & Zero AI Training:** I Love Purchasing maintains isolated per-company sync copies of ERP inventory, sales history, vendor, and open purchase order data on our purchasing server so forecasting and reorder analysis run quickly. We enforce strict tenant isolation, do not sell customer data, do not use customer data for advertising, and do not train machine-learning models on connected business records.
- **Immediate Revocation:** Workspace administrators can disconnect an ERP integration or close a workspace at any time. Static API keys should also be rotated or revoked directly inside the third-party ERP's settings upon disconnection.

---

## 3. Infrastructure & Control Plane Separation

I Love Purchasing separates its public website, workspace control plane, and purchasing connector runtime across vetted cloud providers (see [`docs/subprocessors.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md)):

- **Public Website & Edge Security (`ilovepurchasing.com`):** Hosted on Cloudflare Pages behind Cloudflare Edge CDN, WAF, DNS, HTTPS/HSTS (`max-age=31536000; includeSubDomains`), strict Content Security Policy (CSP), and Cloudflare Turnstile anti-spam.
- **Web App & Authentication (`app.ilovepurchasing.com`):** Hosted on Vercel with Convex managing authentication state, workspace tenancy, per-person permission enforcement, audit metadata, and the AES-256 encrypted credential vault.
- **Purchasing Sync Engine & ERP Connector Workers:** Operated on Hetzner Cloud infrastructure with TLS termination, allow-list scrubbed error monitoring (Sentry — errors only, zero session replay, zero raw payload capture), and zero public open administrative ports.

---

## 4. Compliance Posture & Out-of-Scope Regulated Data

To keep security reviews transparent and accurate:

- **No Invented Certifications:** Lancaster Agentic LLC does **not** claim SOC 2, ISO 27001, HIPAA, or PCI-DSS certification for I Love Purchasing.
- **No HIPAA / No BAA:** I Love Purchasing is designed strictly for commercial business purchasing and inventory workflows. Do not connect clinical EHR systems or transmit Protected Health Information (PHI), payment card numbers (PAN/CVV), or government-issued identification numbers.

---

## 5. Vulnerability Disclosure & Related Documents

Report suspected vulnerabilities or unauthorized access immediately to **[security@lancasteragentic.com](mailto:security@lancasteragentic.com)**.

- [Root Security Policy (`SECURITY.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/SECURITY.md)
- [Data Processing Addendum (`docs/dpa.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/dpa.md)
- [Infrastructure Subprocessors (`docs/subprocessors.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md)
- [Privacy Policy](https://ilovepurchasing.com/privacy) · [Terms of Service](https://ilovepurchasing.com/terms) · [Acceptable Use Policy](https://ilovepurchasing.com/aup)
