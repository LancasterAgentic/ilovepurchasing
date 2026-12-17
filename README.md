# I Love Purchasing

[![Website: ilovepurchasing.com](https://img.shields.io/badge/Website-ilovepurchasing.com-1F513F)](https://ilovepurchasing.com)
[![Pricing: Free under $5M/yr in POs](https://img.shields.io/badge/Pricing-Free%20under%20%245M%2Fyr%20in%20POs-16a34a)](https://ilovepurchasing.com/#pricing)
[![Verified ERPs: 313 Auto-Setup](https://img.shields.io/badge/Verified%20ERPs-313%20Auto--Setup-2563eb)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/LICENSE)

> I Love Purchasing (by Lancaster Agentic LLC) connects 313 verified ERP and inventory systems to ChatGPT, Claude, Copilot, Town, and any MCP-compatible AI alongside a browser purchasing app so teams analyze stockout risk, review AI proposals, manage vendor lead times, and create or export purchase orders with per-person Read-Only or Read & Write permissions and zero stored business records.

**Capabilities at a glance:** Live ERP inventory sync · Stockout risk, overstock & days-of-inventory forecasting · Vendor lead-time & volume-tier tracking · AI Proposal side panel · Direct PO creation (58 ERPs) or ready-to-import PO CSV/PDF export (255 ERPs) · Per-person `Off`, `Read-Only` (Blue), and `Read & Write` (Green) permissions · Unlimited teammates & AI agents.

---

## Quick Links

- **Website & Interactive Demo:** [https://ilovepurchasing.com](https://ilovepurchasing.com)
- **Web App:** [https://app.ilovepurchasing.com](https://app.ilovepurchasing.com)
- **Verified Auto-Setup ERP Catalog (313 Systems):** [`docs/supported-erps.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md)
- **Security Policy & Architecture:** [`SECURITY.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/SECURITY.md) · [`docs/security.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/security.md) · [ilovepurchasing.com/security](https://ilovepurchasing.com/security)
- **Data Processing Addendum (DPA):** [`docs/dpa.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/dpa.md) · [ilovepurchasing.com/dpa](https://ilovepurchasing.com/dpa)
- **Subprocessors:** [`docs/subprocessors.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md) · [ilovepurchasing.com/subprocessors](https://ilovepurchasing.com/subprocessors)
- **Legal & Trust:** [Terms of Service](https://ilovepurchasing.com/terms) · [Privacy Policy](https://ilovepurchasing.com/privacy) · [Acceptable Use Policy](https://ilovepurchasing.com/aup) · [security.txt](https://ilovepurchasing.com/.well-known/security.txt)
- **Operator:** **Lancaster Agentic LLC** (`Sarasota, FL, USA`) · Support: [support@ilovepurchasing.com](mailto:support@ilovepurchasing.com)

---

## What I Love Purchasing Does

I Love Purchasing pairs a dedicated browser purchasing workspace (`app.ilovepurchasing.com`) with native Model Context Protocol (MCP) connectivity for your existing AI assistants. Purchasing teams connect their current ERP, accounting, warehouse, manufacturing, or ecommerce inventory system using their own OAuth sign-in or API keys—without replacing their ERP.

1. **Connect your ERP in seconds or minutes:** Link QuickBooks Online, NetSuite, Acumatica, Odoo, Microsoft Dynamics 365 Business Central, Zoho Inventory, Zoho Books, Unleashed, Shopify, Xero, Cin7 Core, Katana, inFlow Inventory, and 300 more verified auto-setup systems.
2. **Work inside your AI assistant or browser app:** Ask ChatGPT, Claude, Microsoft Copilot, Town, Cursor, Gemini, or any MCP-compatible AI to analyze low-stock SKUs, factor in vendor lead times and open purchase orders, and build reorder proposals—or inspect every item visually in the browser purchasing workspace.
3. **Create or export purchase orders with human review:** Generate purchase orders directly inside 58 native-PO systems (or export ready-to-import CSV/PDF POs across 255 additional read-sync systems) after buyer review.

---

## Pricing

| Plan | Eligibility | Price | What's Included |
|---|---|---|---|
| **Free** | Businesses with **$5M or less** in yearly purchase orders | **$0** (no credit card required, no per-seat fees) | Unlimited teammates and seats · ChatGPT, Claude, Copilot, Town & any MCP AI · Live ERP inventory analysis & PO creation/export · Per-person permissions · Zero stored business records |
| **Over $5M/yr** | Businesses with **over $5M** in yearly purchase orders | **14-day full-access free trial** (no credit card required), with option to purchase a **one-time lifetime license** | Everything in Free · Direct onboarding & custom ERP support · Workflow customizations to match your exact purchasing process |

Subject to reasonable technical fair-use limits and our [Terms of Service](https://ilovepurchasing.com/terms). Accounts are never auto-billed without affirmative opt-in.

---

## Supported AI Assistants

I Love Purchasing works with the AI tools your team already uses over remote Streamable HTTP MCP and OAuth 2.1:

- **ChatGPT**
- **Claude** (Claude.ai, Claude Desktop, Claude Code)
- **Microsoft Copilot**
- **Town**
- **Google Gemini**, **Perplexity**, **Cursor**, **VS Code**, **Windsurf**, and any MCP-compatible AI client

---

## Security, Privacy & Per-Person Permissions

- **Per-person permissions:** Workspace administrators configure access individually per teammate as **Off**, **Read-Only** (Blue), or **Read & Write** (Green)—so warehouse staff, finance, or junior buyers can run view-only reorder analysis while purchase order creation stays restricted to authorized buyers.
- **Zero stored business records:** I Love Purchasing processes ERP inventory, vendor, and purchase order views transiently without keeping permanent shadow databases of customer business records, never sells customer data, and never trains machine-learning models on customer records.
- **Encrypted credentials:** Bring-your-own OAuth tokens and API keys are envelope-encrypted at rest (AES-256) in your isolated workspace vault and transmitted strictly over TLS. Disconnect any ERP or rotate credentials at any time.
- **Honest compliance scope:** Lancaster Agentic LLC does **not** claim SOC 2, ISO 27001, HIPAA, or PCI-DSS certifications for I Love Purchasing and does **not** execute Business Associate Agreements (BAAs). Do not connect clinical EHR systems or transmit Protected Health Information (PHI), payment card numbers (PAN/CVV), or government-issued ID numbers.

Full documentation: [`SECURITY.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/SECURITY.md) · [`docs/security.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/security.md) · [`docs/dpa.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/dpa.md) · [`docs/subprocessors.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md).

---

## Verified Auto-Setup ERP & Inventory Systems (313 Systems)

I Love Purchasing currently supports **313 verified commercial auto-setup ERP and inventory connectors** (**47** Tier 0 built connectors, **13** Tier 1 verified direct-PO APIs, and **253** Tier 2A verified read-sync + PO CSV/PDF export connectors):

| Vertical | Verified Systems | Representative Verified Systems |
|---|---:|---|
| **ERP & Wholesale Distribution** | 60 | QuickBooks Online, Oracle NetSuite, Acumatica, Odoo, Microsoft Dynamics 365 Business Central, Zoho Inventory, Zoho Books, Xero, Sage Intacct, Unleashed Software, Cin7 Core, inFlow Inventory |
| **Ecommerce & Omnichannel** | 112 | Shopify, WooCommerce, BigCommerce, Magento, Descartes Sellercloud, Linnworks, Brightpearl |
| **Manufacturing & MRP** | 34 | Katana, ERPNext, MRPeasy, Cetec ERP, InvenTree, Epicor Kinetic, Infor CloudSuite Industrial |
| **Warehouse, WMS & 3PL** | 29 | ShipHero, Ordoro, SKULabs, Veeqo, Flxpoint, Mintsoft, Zenventory |
| **Retail & POS** | 20 | Square, Lightspeed Retail (X-Series & R-Series), Heartland Retail, Epos Now, Loyverse POS |
| **Field Service, MRO & CMMS Parts** | 19 | Limble CMMS, MaintainX, UpKeep CMMS, RepairDesk, MyGadgetRepairs, Zuper |
| **Food, Beverage & Restaurant Inventory** | 12 | Infor CloudSuite Food & Beverage, Apicbase, Clover Restaurant POS, Cropster, Caterflow |
| **Automotive, Fleet & Shop Parts** | 10 | Fleetio, Fullbay, Tire Base, autoGMS, Dealersway |
| **Specialty Vertical Supply** | 8 | Current RMS, Booqable, commonsku, PrintNow, Flourish Software |
| **Construction & Building Supply** | 6 | DMSi Agility, Knowify, Contractor Commerce, DeckBuild, QR-Inventory |
| **Agriculture & Equipment** | 3 | Agvance, Local Line, Vinsight |

Browse the complete table of all **313 verified systems** with tier, purchase order mode, authentication method, and per-ERP guides in [`docs/supported-erps.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md).

---

## Independent Integration Notice & Takedown Policy

I Love Purchasing is an independent software service operated by **Lancaster Agentic LLC** and is not affiliated with, endorsed by, or sponsored by any listed ERP, accounting, inventory, or AI software vendor. All third-party product names and trademarks remain the property of their respective owners and are used strictly for factual compatibility identification.

- **Vendor listing or trademark removal (24-48h):** [legal@lancasteragentic.com](mailto:legal@lancasteragentic.com)
- **DMCA notices (17 U.S.C. § 512):** Designated DMCA Agent, Lancaster Agentic LLC — [dmca@lancasteragentic.com](mailto:dmca@lancasteragentic.com)
- **Security vulnerability reports:** [security@lancasteragentic.com](mailto:security@lancasteragentic.com) ([`/.well-known/security.txt`](https://ilovepurchasing.com/.well-known/security.txt))
- **General support & privacy requests:** [support@ilovepurchasing.com](mailto:support@ilovepurchasing.com) · [privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com)
