# I Love Purchasing — Open 312-ERP Purchasing Compatibility Directory

[![Website: ilovepurchasing.com](https://img.shields.io/badge/Website-ilovepurchasing.com-1F513F)](https://ilovepurchasing.com)
[![Pricing: Free under $5M/yr in POs](https://img.shields.io/badge/Pricing-Free%20under%20%245M%2Fyr%20in%20POs-16a34a)](https://ilovepurchasing.com/#pricing)
[![Verified ERPs: 312 Auto-Setup](https://img.shields.io/badge/Verified%20ERPs-312%20Auto--Setup-2563eb)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md)
[![Dataset: Parquet / CSV / JSON](https://img.shields.io/badge/Dataset-Parquet%20%7C%20CSV%20%7C%20JSON-C9941A)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/data/erp-purchasing-compatibility-312.csv)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/LICENSE)

> I Love Purchasing (by Lancaster Agentic LLC) connects 312 verified ERP and inventory systems to ChatGPT, Claude, Microsoft Copilot, Town, and any MCP-compatible AI alongside a browser purchasing workspace so purchasing teams analyze stockout risk, manage vendor lead times, review AI reorder proposals, and create or export purchase orders with per-person Read-Only or Read & Write permissions and zero stored business records.

**Capabilities at a glance:** Live ERP inventory sync · Stockout risk, overstock & days-of-inventory forecasting · Vendor lead-time & volume-tier tracking · AI Proposal side panel · Direct PO creation (58 ERPs) or ready-to-import PO CSV/PDF export (254 ERPs) · Per-person `Off`, `Read-Only` (Blue), and `Read & Write` (Green) permissions · Unlimited teammates & AI agents · Free under $5M/yr in annual POs.

---

## Quick Links & Open Dataset Files

- **Website & Interactive Demo:** [https://ilovepurchasing.com](https://ilovepurchasing.com)
- **Web App:** [https://app.ilovepurchasing.com](https://app.ilovepurchasing.com)
- **Full 312-ERP Compatibility Directory:** [`docs/supported-erps.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md)
- **Open Structured Dataset (CC0-1.0, Updated 2026-12-18):**
  - [`data/erp-purchasing-compatibility-312.parquet`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/data/erp-purchasing-compatibility-312.parquet) (Apache Parquet, typed schema)
  - [`data/erp-purchasing-compatibility-312.csv`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/data/erp-purchasing-compatibility-312.csv) (UTF-8 CSV, 312 rows)
  - [`data/erp-purchasing-compatibility-312.json`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/data/erp-purchasing-compatibility-312.json) (JSON with schema & counts)
- **Security, DPA & Subprocessors:** [`SECURITY.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/SECURITY.md) · [`docs/security.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/security.md) · [`docs/dpa.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/dpa.md) · [`docs/subprocessors.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/subprocessors.md)
- **Legal & Trust:** [Security](https://ilovepurchasing.com/security) · [Terms of Service](https://ilovepurchasing.com/terms) · [Privacy Policy](https://ilovepurchasing.com/privacy) · [DPA](https://ilovepurchasing.com/dpa) · [Subprocessors](https://ilovepurchasing.com/subprocessors) · [security.txt](https://ilovepurchasing.com/.well-known/security.txt)
- **Operator:** **Lancaster Agentic LLC** (`Sarasota, FL, USA`) · Support: [support@ilovepurchasing.com](mailto:support@ilovepurchasing.com)

---

## Verified Auto-Setup ERP & Inventory Systems (312 Systems Across 11 Verticals)

I Love Purchasing supports **312 verified commercial auto-setup ERP and inventory connectors** (**47** Tier 0 built connectors, **13** Tier 1 verified direct-PO APIs, and **252** Tier 2A verified read-sync + PO CSV/PDF export connectors):

| Vertical | Verified Systems | Representative Verified Systems |
|---|---:|---|
| [**Ecommerce & Omnichannel**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/ecommerce-omnichannel.md) | 111 | Shopify, WooCommerce, BigCommerce, Magento, Descartes Sellercloud, Linnworks, Brightpearl |
| [**ERP & Wholesale Distribution**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/erp-wholesale-distribution.md) | 60 | QuickBooks Online, Oracle NetSuite, Acumatica, Odoo, Microsoft Dynamics 365 Business Central, Zoho Inventory, Zoho Books, Xero, Sage Intacct, Unleashed Software, Cin7 Core, inFlow Inventory |
| [**Manufacturing & MRP**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/manufacturing-mrp.md) | 34 | Katana, ERPNext, MRPeasy, Cetec ERP, InvenTree, Epicor Kinetic, Infor CloudSuite Industrial |
| [**Warehouse, WMS & 3PL**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/warehouse-wms-3pl.md) | 29 | ShipHero, Ordoro, SKULabs, Veeqo, Flxpoint, Mintsoft, Zenventory |
| [**Retail & POS**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/retail-pos.md) | 20 | Square, Lightspeed Retail (X-Series & R-Series), Heartland Retail, Epos Now, Loyverse POS |
| [**Field Service, MRO & CMMS Parts**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/field-service-mro-cmms-parts.md) | 19 | Limble CMMS, MaintainX, UpKeep CMMS, RepairDesk, MyGadgetRepairs, Zuper |
| [**Food, Beverage & Restaurant Inventory**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/food-beverage-restaurant-inventory.md) | 12 | Infor CloudSuite Food & Beverage, Apicbase, Clover Restaurant POS, Cropster, Caterflow |
| [**Automotive, Fleet & Shop Parts**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/automotive-fleet-shop-parts.md) | 10 | Fleetio, Fullbay, Tire Base, autoGMS, Dealersway |
| [**Specialty Vertical Supply (Apparel, Print, Cannabis, Rental)**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/specialty-vertical-supply.md) | 8 | Current RMS, Booqable, commonsku, PrintNow, Flourish Software |
| [**Construction & Building Supply**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/construction-building-supply.md) | 6 | DMSi Agility, Knowify, Contractor Commerce, DeckBuild, QR-Inventory |
| [**Agriculture & Equipment**](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/verticals/agriculture-equipment.md) | 3 | Agvance, Local Line, Vinsight |

Browse the complete table in [`docs/supported-erps.md`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md) or click any vertical above to inspect per-ERP purchasing pages and guides.

---

## Pricing

| Plan | Eligibility | Price | What's Included |
|---|---|---|---|
| **Free** | Businesses with **$5M or less** in yearly purchase orders | **$0** (no credit card required, no per-seat fees) | Unlimited teammates and seats · ChatGPT, Claude, Microsoft Copilot, Town & any MCP AI · Live ERP inventory analysis & PO creation/export · Per-person permissions · Zero stored business records |
| **Over $5M/yr** | Businesses with **over $5M** in yearly purchase orders | **14-day full-access free trial** (no credit card required), with option to purchase a **one-time lifetime license** | Everything in Free · Direct onboarding & custom ERP support · Workflow customizations to match your exact purchasing process |

---

## Security, Privacy & Per-Person Permissions

- **Per-person permissions:** Workspace admins assign access individually per teammate as **Off**, **Read-Only** (Blue), or **Read & Write** (Green)—so warehouse staff, finance, or junior buyers can run view-only reorder analysis while PO creation stays restricted to authorized buyers.
- **Zero stored business records:** ERP inventory, vendor, and purchase order views run transiently without permanent shadow databases of customer business records, with zero data resale and zero AI model training on customer data.
- **Encrypted credentials:** Bring-your-own OAuth tokens and API keys are envelope-encrypted at rest (AES-256) in an isolated workspace vault and transmitted strictly over TLS.
- **Honest compliance scope:** Lancaster Agentic LLC does **not** claim SOC 2, ISO 27001, HIPAA, or PCI-DSS certifications for I Love Purchasing and does **not** execute Business Associate Agreements (BAAs). Clinical healthcare/EHR systems and PHI are strictly excluded.

---

## Independent Integration Notice & Takedown Policy

I Love Purchasing is an independent software service operated by **Lancaster Agentic LLC** and is not affiliated with, endorsed by, or sponsored by any listed ERP, accounting, inventory, or AI software vendor. All third-party product names and trademarks remain the property of their respective owners and are used strictly for factual compatibility identification.

- **Vendor listing or trademark removal (24-48h):** [legal@lancasteragentic.com](mailto:legal@lancasteragentic.com)
- **DMCA notices (17 U.S.C. § 512):** Designated DMCA Agent, Lancaster Agentic LLC — [dmca@lancasteragentic.com](mailto:dmca@lancasteragentic.com)
- **Security vulnerability reports:** [security@lancasteragentic.com](mailto:security@lancasteragentic.com) ([`/.well-known/security.txt`](https://ilovepurchasing.com/.well-known/security.txt))
- **General support & privacy requests:** [support@ilovepurchasing.com](mailto:support@ilovepurchasing.com) · [privacy@lancasteragentic.com](mailto:privacy@lancasteragentic.com)
