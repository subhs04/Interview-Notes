# ERP Systems — Architecture & Interview Notes

> **Target audience:** Senior engineer / architect moving from microservices domain to enterprise-level architecture.  
> **Context:** Telecom enterprise (BSS/OSS landscape) with partners like OEM vendors, SIM vendors, insurance providers.

---

## 1. What Is an ERP System?

**ERP (Enterprise Resource Planning)** is a category of integrated software that manages and automates core business processes across an entire enterprise through a **single, unified data model**.

Think of it this way — in your taxation system, you had dedicated microservices each owning a slice of the problem (extractor, processor, reporting). An ERP is conceptually the opposite philosophy: **one platform, one database, many modules** — Finance, HR, Supply Chain, Procurement, Manufacturing, CRM — all talking to a shared data core.

### The Core Idea

```
WITHOUT ERP (Siloed Systems)
─────────────────────────────────────────────────────
  Finance System   ──┐
  HR System        ──┤──► No shared data → manual reconciliation
  Procurement      ──┤    data duplication, inconsistency
  Inventory        ──┘

WITH ERP (Integrated Platform)
─────────────────────────────────────────────────────
               ┌──────────────────────────────┐
               │       SHARED DATA CORE        │
               │  (Single Source of Truth)     │
               └──────────┬───────────────────┘
        ┌─────────────────┼──────────────────────┐
        ▼                 ▼                       ▼
   Finance Module    Procurement Module    Supply Chain Module
   (GL, AP, AR)      (PO, Vendor Mgmt)    (Inventory, WMS)
        ▼                 ▼                       ▼
   HR Module         CRM Module           Manufacturing Module
   (Payroll, Leave)  (Sales, Orders)      (MRP, BOM)
```

### Key ERP Vendors
| Vendor | Platform | Typical Domain |
|--------|----------|----------------|
| SAP | S/4HANA, R/3 | Manufacturing, Telecom, Large Enterprise |
| Oracle | Oracle ERP Cloud, E-Business Suite | Finance-heavy, Telecom |
| Microsoft | Dynamics 365 | Mid-market |
| Workday | Workday | HR & Finance focused |
| Salesforce | (ERP extensions) | CRM-first |

---

## 2. How ERP Works — Core Architecture

### 2.1 The Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                      │
│         (Web UI, Fiori for SAP, Self-Service Portals)    │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│                  APPLICATION LAYER                        │
│                                                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Finance  │  │  Supply  │  │   HR &   │  │  CRM /  │ │
│  │ Module   │  │  Chain   │  │ Payroll  │  │  Sales  │ │
│  │ (FI/CO)  │  │ (MM/WM)  │  │  (HCM)  │  │  (SD)   │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│                                                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │
│  │ Procure- │  │ Manufac- │  │  Integration Layer   │  │
│  │ ment     │  │ turing   │  │  (APIs, Middleware)  │  │
│  │  (SRM)   │  │  (PP)    │  │                      │  │
│  └──────────┘  └──────────┘  └──────────────────────┘  │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│                    DATA LAYER                             │
│         Single Unified Database (HANA / Oracle DB)       │
│  Master Data: Vendors, Customers, Materials, Chart of    │
│  Accounts, Org Structure                                 │
└─────────────────────────────────────────────────────────┘
```

### 2.2 Master Data — The Heart of ERP

Everything in ERP revolves around **Master Data**. This is what makes it fundamentally different from microservices.

| Master Data Type | What It Contains | Used By |
|-----------------|------------------|---------|
| **Vendor Master** | Vendor ID, bank details, payment terms, tax codes, contact | Procurement, Finance, AP |
| **Material Master** | SKU, unit of measure, price, storage rules, BOM | Procurement, Inventory, Manufacturing |
| **Customer Master** | Customer profile, credit limit, delivery address, billing | Sales, AR, CRM |
| **Chart of Accounts** | GL account codes (e.g., 40100 = Telecom Revenue) | All Finance modules |
| **Org Structure** | Company → Plant → Storage Location → Cost Centre | All modules |

> **Key insight:** When a Purchase Order is raised in Procurement, it references the Vendor Master. When payment is processed, Finance uses the same Vendor Master. There is no data sync needed — it's the same record.

### 2.3 Document Principle

Every business event in ERP creates a **document** — an immutable, numbered record.

```
Real World Event         →    ERP Document
─────────────────────────────────────────────
Raise a PO               →    Purchase Order (PO #4500012345)
Goods arrive             →    Goods Receipt (GR #5000067890)
Vendor sends invoice     →    Vendor Invoice (IV #5105043210)
Finance pays vendor      →    Payment Document (FI #1400098765)
```

These documents are **linked** — you can trace from payment back to the originating PO. This is called the **document chain** and is critical for audit trails.

---

## 3. Core ERP Modules (SAP terminology, Oracle is analogous)

### 3.1 Finance (FI) & Controlling (CO)
- **GL (General Ledger):** All financial postings, trial balance, P&L
- **AP (Accounts Payable):** Vendor invoices, payment runs
- **AR (Accounts Receivable):** Customer invoices, collections
- **AA (Asset Accounting):** Depreciation, asset register
- **CO (Controlling):** Cost centers, profit centers, internal orders

### 3.2 Materials Management (MM) — Most relevant for Telecom hardware
- **Purchasing:** RFQ → PO → GR → Invoice Verification (the "Procure-to-Pay" cycle)
- **Inventory Management:** Goods movements, stock levels, warehouse
- **Vendor Evaluation:** Scoring vendors on quality, delivery, price

### 3.3 Sales & Distribution (SD)
- **Order Management:** Sales Order → Delivery → Billing
- **Pricing:** Condition technique — price = base + surcharges - discounts
- **Credit Management:** Real-time credit checks

### 3.4 Plant Maintenance (PM) / Service Management
- Used for network equipment maintenance in telecom

---

## 4. Key Business Processes (Flows)

### 4.1 Procure-to-Pay (P2P) — Most critical for vendor management

```
Business Need Identified
        │
        ▼
   Purchase Requisition (PR)      ← Created by department
   [ERP doc: PR #1000023456]
        │
        ▼
   Request for Quotation (RFQ)    ← Sent to multiple vendors
        │
        ▼
   Vendor Selection / PO          ← Purchase Order raised
   [ERP doc: PO #4500012345]
        │
        ▼
   Goods Receipt (GR)             ← Warehouse confirms delivery
   [ERP doc: GR #5000067890]      ← Inventory stock increases
        │
        ▼
   Invoice Verification           ← 3-way match: PO vs GR vs Invoice
   [ERP doc: IV #5105043210]
        │
        ▼
   Payment Run                    ← AP team executes, bank transfer
   [ERP doc: FI #1400098765]
```

**3-Way Match** is the critical control:
- PO quantity = GR quantity = Invoice quantity?
- PO price = Invoice price?
- If mismatch → blocked for payment, exception raised

### 4.2 Order-to-Cash (O2C) — Customer-facing

```
Customer Order
     │
     ▼
Sales Order (SO)      ← ERP creates, checks credit limit
     │
     ▼
Delivery Document     ← Warehouse picks, packs, ships
     │
     ▼
Goods Issue           ← Inventory decreases
     │
     ▼
Billing Document      ← Invoice sent to customer
     │
     ▼
Payment Receipt       ← AR cleared, GL updated
```

---

## 5. Telecom Context — ERP in BSS/OSS Landscape

In a telecom enterprise, ERP does NOT replace BSS/OSS. They coexist:

```
┌──────────────────────────────────────────────────────────────────┐
│                        CUSTOMER TOUCHPOINTS                       │
│              (App, Web, Retail Store, Call Centre)               │
└────────────────────────────┬─────────────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────────────┐
│                          BSS LAYER                                │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────────┐│
│  │  CRM        │  │  Order Mgmt  │  │  Billing / Revenue Mgmt  ││
│  │  (Salesforce│  │  (OMS)       │  │  (Amdocs, Comverse)      ││
│  │  / Siebel)  │  │              │  │                          ││
│  └─────────────┘  └──────────────┘  └──────────────────────────┘│
└────────────────────────────┬─────────────────────────────────────┘
                             │  Integration (APIs / Middleware)
┌────────────────────────────▼─────────────────────────────────────┐
│                          ERP LAYER                                │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────────┐│
│  │  Finance    │  │  Procurement │  │  Supply Chain / Inventory││
│  │  (FI/CO)    │  │  (MM/SRM)    │  │  (WM/EWM)               ││
│  └─────────────┘  └──────────────┘  └──────────────────────────┘│
│  ┌─────────────┐  ┌──────────────┐                              │
│  │  HR/Payroll │  │  Asset Mgmt  │  ← Network assets tracked   │
│  │  (HCM)      │  │  (PM/AM)     │    here                     │
│  └─────────────┘  └──────────────┘                              │
└────────────────────────────┬─────────────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────────────┐
│                          OSS LAYER                                │
│         Network Inventory, Provisioning, Fault Management        │
└──────────────────────────────────────────────────────────────────┘
```

**Rule of thumb:**
- **BSS** handles customer-facing processes (acquire, bill, retain)
- **ERP** handles back-office/financial processes (pay vendors, manage inventory, close books)
- **OSS** handles network-facing processes (provision, monitor, assure)

---

## 6. Telecom ERP Use Case 1 — Managing OEM Vendors

**Scenario:** Telecom buys network equipment (routers, base stations, RAN hardware) from OEMs like Ericsson, Nokia, Huawei.

### How It Works in ERP

**Step 1: Vendor Onboarding**
```
Vendor Master Record Created in ERP:
─────────────────────────────────────
Vendor ID    : V-10001
Name         : Ericsson AB
Category     : OEM / Network Equipment
Payment Terms: Net 60 (payment 60 days after invoice)
Currency     : USD
Bank Details : IBAN / SWIFT for payment
Tax Code     : VAT Registered EU
Approved     : Procurement + Legal + Finance sign-off
```

**Step 2: Material Master (what you're buying)**
```
Material Master Record:
─────────────────────────────────────
Material ID  : MAT-50023
Description  : Ericsson AIR 6449 Radio Unit
Type         : Equipment (not consumed, tracked as asset)
Unit of Meas.: Each
Valuation    : Moving Average Price
Storage Loc  : DC-London-Warehouse-A
Lead Time    : 12 weeks (procurement lead time)
```

**Step 3: Procurement Cycle for OEM Hardware**
```
Network Planning Team needs 500 Radio Units
          │
          ▼
  PR raised in ERP (PR #1000045678)
  Linked to: Network Rollout Project #NP-2025-Q2
          │
          ▼
  Procurement sends RFQ to Ericsson, Nokia (comparison)
          │
          ▼
  Ericsson wins → PO raised
  PO #4500098765
  500 × AIR 6449 Radio Unit @ $12,000 each = $6,000,000
  Delivery: Warehouse London DC
  Payment: Net 60 from GR date
          │
          ▼
  Goods arrive at warehouse
  GR posted → Inventory increases by 500 units
  Financial posting: DR Inventory $6M / CR GR-IR Account $6M
          │
          ▼
  Ericsson sends invoice → Invoice Verification in ERP
  3-Way Match passes → Invoice approved
  Financial posting: DR GR-IR $6M / CR AP (Ericsson) $6M
          │
          ▼
  60 days later → Payment Run
  $6M transferred to Ericsson bank account
  Financial posting: DR AP $6M / CR Bank $6M
          │
          ▼
  Equipment deployed to network site
  Asset Master created, capitalised on balance sheet
  Depreciation starts (e.g., 7-year straight line)
```

**Key ERP controls for OEM vendors:**
- Spend approvals (PO value requires CFO sign-off above £500K)
- Preferred vendor list — ERP blocks POs to unapproved vendors
- Budget check — PO will not post if budget exceeded
- Asset capitalisation threshold — items above £5K become fixed assets

---

## 7. Telecom ERP Use Case 2 — SIM Vendor Management (eSIM / pSIM)

**Scenario:** Telecom procures SIM cards (pSIM physical cards) and eSIM profiles from vendors like Giesecke+Devrient (G+D), Thales (Gemalto), IDEMIA.

This is more complex because SIMs are **serialised inventory** — each SIM has a unique ICCID (Integrated Circuit Card Identifier).

### pSIM (Physical SIM) Flow in ERP

```
Annual Demand Planning
  Forecast: 2 million SIMs needed for 2025
          │
          ▼
  Framework Agreement / Contract in ERP (outline agreement)
  Contract: 2M SIMs from G+D @ £0.85/SIM
  Validity: Jan–Dec 2025
  Release orders drawn against contract quarterly
          │
          ▼
  Q1 Release Order: 500K SIMs
  PO raised → G+D manufactures with telecom's OTA keys embedded
  Lead time: 8–10 weeks (SIM personalisation)
          │
          ▼
  Goods Receipt at SIM Warehouse:
  ┌────────────────────────────────────────────────────┐
  │ ERP Batch Management enabled for SIM material      │
  │ Each batch = one shipment with ICCID range         │
  │ e.g., Batch B2025Q1-001: ICCID 8944XXXXX to XXXXX │
  │ 500,000 units received, serialised tracking ON     │
  └────────────────────────────────────────────────────┘
          │
          ▼
  SIMs stored in secure warehouse
  ERP tracks: stock by location, batch, ICCID range
          │
          ▼
  SIM Fulfilment (integration with BSS/OMS):
  ─────────────────────────────────────────
  Customer places order (BSS / Order Management)
       │
       ▼
  Order Management System calls ERP API:
  "Reserve 1 SIM from batch B2025Q1-001"
       │
       ▼
  ERP decrements available stock
  Issues transfer order to pick SIM
  Returns ICCID to OMS
       │
       ▼
  SIM shipped to customer
  ERP posts goods issue → stock decreases
  COGS (Cost of Goods Sold) booked to P&L
```

### eSIM Flow — Key Difference

For eSIM, there is no physical inventory. Instead:

```
eSIM Profile Management (SM-DP+ Server — external to ERP)
─────────────────────────────────────────────────────────
  ┌──────────────────────┐         ┌─────────────────────┐
  │   ERP (SAP/Oracle)   │◄───────►│   SM-DP+ Server     │
  │                      │  API    │   (G+D / Thales)    │
  │  Tracks:             │         │                      │
  │  - Profile inventory │         │  Manages:            │
  │  - Vendor invoicing  │         │  - Profile download  │
  │  - Payment to vendor │         │  - EID binding       │
  │  - License/usage fees│         │  - OTA management    │
  └──────────────────────┘         └─────────────────────┘

ERP role for eSIM is primarily FINANCIAL:
  - Vendor pays per profile activated (consumption-based billing)
  - SM-DP+ sends monthly usage report to ERP
  - ERP creates service entry sheet (SES) — confirms consumption
  - Invoice matched against SES
  - Finance pays vendor
```

**Serialised inventory in ERP** is a key concept here — each SIM tracked by ICCID is analogous to tracking each server by serial number in your experience. ERP uses **batch management** or **serial number management** for this.

---

## 8. Telecom ERP Use Case 3 — Insurance Vendor Integration

**Scenario:** Telecom partners with an insurance provider (e.g., Asurion, Zurich) to offer device insurance to customers. Telecom acts as a **distribution agent** and earns commission.

### Business Model
```
Customer pays £8/month device insurance to Telecom
       │
Telecom remits premium minus commission to Insurer
       │
Commission earned: £2/month per policy
```

### ERP Flows Involved

**A. Revenue Recognition (Telecom side)**

```
BSS Billing System
  ├── Charges customer £8/month
  ├── Tags revenue as "Insurance Distribution Revenue" (separate GL)
  └── Sends daily revenue file to ERP via middleware/API

ERP Finance:
  DR: AR / Customer Ledger      £8.00
  CR: Insurance Revenue (GL)    £2.00  ← Commission earned
  CR: Insurance Premium Payable £6.00  ← Liability to insurer
```

**B. Vendor Settlement with Insurer (Monthly)**

```
Month-end process:
  1. ERP aggregates all insurance premium liabilities
  2. ERP generates remittance advice: policies × premium rate
  3. Reconciliation against insurer's own statement (like your 3-way match)
  4. AP invoice raised, payment run executed
  5. £6 × (number of active policies) transferred to insurer

Reconciliation challenge:
  BSS has: customer activations, cancellations, mid-month changes
  ERP has: financial ledger entries
  Insurer has: their own policy admin system
  → Three systems must agree on: policy count × premium
```

**C. Claims Processing (the tricky integration)**

```
Customer makes claim → Insurer pays customer directly
       │
       ▼
Insurer sends claim settlement file to Telecom
       │
       ▼
ERP Integration (via API or file):
  - For refunded premiums: DR Insurance Revenue / CR AP
  - For commission clawbacks: DR Commission Revenue / CR AP
  - Adjustment posted against original billing period
```

**D. Partner Integration Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                    TELECOM SYSTEMS                           │
│                                                              │
│  BSS Billing ──────► Integration Layer  ◄──── ERP (SAP)    │
│  (Amdocs)           (ESB / API Gateway)       FI/CO Module  │
│                            │                                 │
└────────────────────────────┼────────────────────────────────┘
                             │  HTTPS / SFTP / EDI
┌────────────────────────────▼────────────────────────────────┐
│                  INSURANCE PARTNER                           │
│                                                              │
│  Policy Admin System ◄──── File Exchange / API              │
│  Claims System       ────► Settlement Reports               │
└─────────────────────────────────────────────────────────────┘

Integration patterns used:
  - REST API: real-time policy status checks
  - SFTP file exchange: batch settlement (daily/monthly)
  - EDI (Electronic Data Interchange): for large insurers using legacy systems
  - Message Queue: for event-driven claims notifications
```

---

## 9. ERP Integration Patterns (from Microservices perspective)

Since you come from microservices, here's how ERP integration maps to familiar patterns:

| Microservices Pattern | ERP Equivalent | Notes |
|----------------------|----------------|-------|
| REST API | SAP OData / BAPI / RFC | SAP exposes BAPIs as function modules; OData for modern S/4HANA |
| Message Queue / Kafka | SAP Integration Suite (formerly CPI) / Oracle Integration Cloud | Async messaging between ERP and external systems |
| Database replication (Sybase) | IDoc (Intermediate Document) | SAP's proprietary async message format for inter-system exchange |
| Microservice contract | BAPI / RFC interface definition | Function signature defines in/out parameters |
| Event sourcing | Document principle + Change Docs | Every ERP change logged in change documents |
| Saga / compensation | Reversal documents | If a GR is wrong, you post a cancellation GR (reversal) |

### Modern ERP Integration Stack (what you'll see in enterprise)

```
External Systems (BSS, OMS, Partner APIs)
          │
          ▼
┌─────────────────────────────┐
│   API Gateway / ESB         │  e.g., MuleSoft, IBM MQ, SAP
│   (Integration Middleware)  │  Integration Suite
└─────────────┬───────────────┘
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
 REST API   IDoc/EDI  File-based
 (real-time)(async)   (batch)
    │         │         │
    └─────────┴─────────┘
              │
              ▼
         ERP Core (SAP S/4HANA / Oracle Cloud)
```

---

## 10. Common Interview Questions — ERP Architecture

**Q: What is the difference between ERP and microservices architecturally?**

ERP is a monolithic-by-design system optimised for **data consistency and process integration** across business functions via a shared data model. Microservices optimise for **independent deployability and scalability** at the cost of distributed data. In practice, large enterprises run both: ERP for back-office financial truth, microservices for customer-facing agility, with an integration layer between them.

**Q: How does ERP handle eventual consistency?**

It largely avoids it. Within ERP, all modules share one database — transactions are ACID. Cross-system consistency (ERP ↔ BSS ↔ partner) uses reconciliation jobs, error queues, and idempotent re-processing — very similar to what you built in the taxation system with Kafka consumers.

**Q: What is an IDoc?**

An IDoc (Intermediate Document) is SAP's native async messaging format — think of it as a structured XML/flat-file message posted to a queue. It's SAP's equivalent of a Kafka message. IDocs have a control record (metadata: sender, receiver, message type) and data records (the payload). A GoodsMovement IDoc triggers a GR in a downstream SAP system.

**Q: What is BAPI vs RFC?**

Both are SAP function modules callable remotely. RFC (Remote Function Call) is lower-level, synchronous. BAPI (Business API) is a higher-level, standardised RFC that corresponds to a business object method (e.g., `BAPI_PO_CREATE1` to create a Purchase Order programmatically).

**Q: In telecom, where does ERP sit vs BSS?**

BSS owns the customer relationship and revenue stream. ERP owns the financial books and supplier relationships. The reconciliation between BSS-billed revenue and ERP-recognised revenue is a critical integration point — often the source of month-end close challenges.

**Q: What is the 3-way match and why does it matter?**

3-way match is the control that prevents fraudulent or erroneous vendor payments. It compares: (1) what was ordered (PO), (2) what was received (GR), and (3) what was invoiced. All three must agree within tolerance. This is an automated ERP control — invoices that don't match are blocked and routed for manual review.

---

## 11. Quick Reference — SAP vs Oracle ERP

| Dimension | SAP S/4HANA | Oracle ERP Cloud |
|-----------|-------------|-----------------|
| Database | SAP HANA (in-memory) | Oracle Autonomous DB |
| UI Framework | SAP Fiori (SAPUI5 / React-based) | Oracle Fusion UI |
| Integration | SAP Integration Suite, IDocs, OData | Oracle Integration Cloud, REST/SOAP |
| Strengths | Manufacturing, Supply Chain, Telecom | Finance, HR, Telco (with specific modules) |
| Customisation | ABAP (proprietary language) | PL/SQL + Oracle Apex + BPM |
| Module naming | FI, CO, MM, SD, PP, PM, HCM | Financials, SCM, HCM, CX |
| Deployment | On-prem, Private Cloud, SaaS (Rise) | Primarily SaaS (OCI) |

---

## Key Takeaways for Interviews

1. **ERP = Single source of truth** for financial and operational data across the enterprise. Contrast this with microservices where each service owns its data.

2. **Master data is the foundation** — Vendor Master, Material Master, Customer Master. Without clean master data, ERP processes break.

3. **Document principle = immutable audit trail** — every business event produces a linked document. This is ERP's version of event sourcing.

4. **P2P (Procure-to-Pay) and O2C (Order-to-Cash)** are the two most important end-to-end flows. Know them cold.

5. **In telecom, ERP ≠ BSS/OSS**. ERP handles back-office. BSS handles customer. OSS handles network. Integration between them is where the complexity lives — and where your microservices/Kafka experience is directly relevant.

6. **3-way match** is the core financial control. Understand it — interviewers at enterprise level will ask.

7. **Serialised/Batch inventory** is how ERP tracks items like SIMs, handsets, network hardware — each unit trackable individually.
