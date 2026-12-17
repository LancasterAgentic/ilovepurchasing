# Security Policy — I Love Purchasing

> **Operator / Legal Entity:** Lancaster Agentic LLC (`Sarasota, FL, USA`)  
> **Canonical Security Page:** [https://ilovepurchasing.com/security](https://ilovepurchasing.com/security)  
> **RFC 9116 `security.txt`:** [https://ilovepurchasing.com/.well-known/security.txt](https://ilovepurchasing.com/.well-known/security.txt)  
> **Security Contact:** [security@lancasteragentic.com](mailto:security@lancasteragentic.com)

---

## Reporting a Vulnerability

If you discover a security vulnerability affecting `ilovepurchasing.com`, `app.ilovepurchasing.com`, our ERP connectors, or our MCP endpoints, please report it privately to **[security@lancasteragentic.com](mailto:security@lancasteragentic.com)** rather than opening a public GitHub issue.

Please include:
- Affected URL, endpoint, or connector component
- Clear steps to reproduce the issue
- Potential impact and any suggested remediation

We acknowledge vulnerability reports promptly and work to verify and remediate confirmed issues as quickly as possible. Please do not probe third-party customer ERPs, access data that does not belong to you, or perform denial-of-service testing.

---

## Core Security Controls

1. **Granular Per-Person Permissions:** Workspace administrators assign each teammate **Off**, **Read-Only** (Blue), or **Read & Write** (Green) permissions per connected ERP or inventory workspace.
2. **Envelope-Encrypted Credentials:** Bring-your-own OAuth tokens and API keys are encrypted in transit via TLS and envelope-encrypted at rest (AES-256) inside isolated workspace vaults.
3. **Zero Stored Permanent Business Records:** Inventory, vendor, and purchase order workflows run against connected systems transiently without maintaining permanent shadow databases of customer ERP records, and customer data is never sold or used to train machine-learning models.
4. **Strict Tenant Isolation & Disconnection Control:** Workspaces are isolated at the application and database layer; customers can disconnect integrations, revoke OAuth grants, or delete workspaces at any time.

---

## Honest Compliance & Prohibited Data Scope

- **No Unverified Certifications:** Lancaster Agentic LLC does **not** hold or claim SOC 2 Type II, ISO 27001, FedRAMP, HIPAA, or PCI-DSS certifications for I Love Purchasing.
- **No HIPAA / No BAA:** I Love Purchasing is built strictly for commercial inventory and purchasing operations. Lancaster Agentic LLC does **not** execute Business Associate Agreements (BAAs). Do not connect clinical EHR systems or transmit Protected Health Information (PHI), payment cardholder data (PAN/CVV), or government-issued identification numbers.

---

## Related Trust Documentation

- [Security Architecture (`docs/security.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/security.md)
- [Data Processing Addendum (`docs/dpa.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/dpa.md)
- [Infrastructure Subprocessors (`docs/subprocessors.md`)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md)
- [Terms of Service](https://ilovepurchasing.com/terms) · [Privacy Policy](https://ilovepurchasing.com/privacy) · [Acceptable Use Policy](https://ilovepurchasing.com/aup)
