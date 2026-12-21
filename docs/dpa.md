# Data Processing Addendum (DPA) — I Love Purchasing

> **Canonical URL:** [https://ilovepurchasing.com/dpa](https://ilovepurchasing.com/dpa)  
> **Effective Date:** December 10, 2026  
> **Legal Entity (Processor):** Lancaster Agentic LLC (`Florida, USA`)  
> **Privacy Contact:** [privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com)

---

## 1. Scope and Roles

This Data Processing Addendum ("DPA") supplements the I Love Purchasing [Terms of Service](https://ilovepurchasing.com/terms) between your organization ("Customer", acting as **Data Controller**) and **Lancaster Agentic LLC** (acting as **Data Processor**) to the extent applicable data protection laws govern personal data processed through `ilovepurchasing.com` and `app.ilovepurchasing.com`.

I Love Purchasing is offered strictly to businesses for commercial or organizational purchasing operations, not to consumers for personal or household use.

---

## 2. Categories of Data Processed

- **Workspace & Account Administration Data:** Work email addresses, organization name, team roles, per-person permission settings (`Off`, `Read-Only`, `Read & Write`), authentication state, and audit metadata.
- **Encrypted Customer Credentials:** Customer-supplied OAuth tokens and API keys sealed at rest using AES-256 envelope encryption inside the workspace vault.
- **Per-Company Isolated ERP Sync Data:** Inventory levels, sales history, vendor records, lead times, and purchase order data synchronized into per-company isolated storage on our purchasing server to power forecasting views and create purchase orders directed by the Customer. Lancaster Agentic LLC enforces tenant isolation, does not sell customer data, and does not train machine-learning models on connected business records.

---

## 3. Prohibited Regulated Data

I Love Purchasing is **not** designed for regulated clinical healthcare workflows, is **not** HIPAA-compliant, and **Lancaster Agentic LLC does not execute Business Associate Agreements (BAAs)**. Customers may not transmit Protected Health Information (PHI), payment cardholder data (PAN/CVV), or government-issued identification numbers through the Service.

---

## 4. Security Measures & Subprocessors

Lancaster Agentic LLC implements:
- TLS encryption in transit for web, API, and MCP traffic
- AES-256 envelope encryption at rest for Customer Credentials
- Server-side per-person role and permission enforcement (`Off`, `Read-Only`, `Read & Write`)
- Tenant-isolated workspace storage and allow-list scrubbed error monitoring

Customer authorizes Lancaster Agentic LLC to engage the infrastructure subprocessors listed in [`docs/subprocessors.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md) and published live at [https://ilovepurchasing.com/subprocessors](https://ilovepurchasing.com/subprocessors).

---

## 5. Data Subject Rights, Deletion & Contact

Workspace configuration and sealed credentials are retained only while a workspace remains active and are purged upon integration disconnection, workspace deletion, or written request to **[privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com)**, subject to routine encrypted backup rotation and applicable legal obligations.

- **Privacy & Deletion Requests:** [privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com)
- **Security Reports:** [security@lancasteragentic.com](mailto:security@lancasteragentic.com)
- **General Support:** [support@ilovepurchasing.com](mailto:support@ilovepurchasing.com)
- **Related Documents:** [Security Architecture (`docs/security.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/security.md) · [Subprocessors (`docs/subprocessors.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md) · [Privacy Policy](https://ilovepurchasing.com/privacy)
