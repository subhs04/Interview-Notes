# Telecom Billing Systems — Architecture & Interview Notes

> **Target audience:** Senior engineer / architect familiar with microservices and enterprise architecture (BSS/OSS context).  
> **Covers:** Amdocs, billing complexity, product catalog, mediation, rating, charging, and design patterns.

---

## 1. Why Billing Is the Hardest Problem in Telecom

Before we get into Amdocs — understand *why* billing is genuinely hard.

A bank charges you a fixed monthly fee. A retailer charges you a fixed product price. A telecom charges you based on:

- **How much** you used (data MB, call minutes, SMS count)
- **When** you used it (peak vs. off-peak, weekend rates)
- **Where** you used it (home network, roaming, international)
- **What plan** you're on (unlimited, capped, shared family pool)
- **What bundles** you bought (add-on packs, promotions applied)
- **What device** you're using (some plans are device-specific)
- **Which partner network** carried your call (interconnect rates)
- **Real-time** — for prepaid customers, your balance must be checked and decremented *before* you complete a call

Then multiply this across **tens of millions of customers**, producing **billions of usage events per day**, across **hundreds of product variants**, governed by **regulatory rules per jurisdiction**, generating **invoices in multiple formats** (PDF, EDI, API), and reconciling **revenue share** with wholesale partners.

This is not a billing problem — it's a **data engineering + real-time processing + financial system** problem at scale.

---

## 2. What Is Amdocs?

Amdocs is the dominant **BSS (Business Support Systems) vendor** in telecom. It provides a suite of software products that telecoms license and customise rather than build themselves.

### 2.1 Core Products

```
┌─────────────────────────────────────────────────────────────────┐
│                    AMDOCS BSS SUITE                             │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Amdocs CES (Customer Experience Systems)                │  │
│  │                                                          │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │  │
│  │  │ Product  │  │ Order    │  │ Customer │  │Billing │  │  │
│  │  │ Catalog  │  │ Mgmt     │  │ Mgmt/CRM │  │& Rev   │  │  │
│  │  │ (APC)    │  │ (OMS)    │  │          │  │Mgmt    │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └────────┘  │  │
│  │                                                          │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │  │
│  │  │Mediation │  │ Rating & │  │  Revenue Management  │  │  │
│  │  │          │  │ Charging │  │  & Partner Billing   │  │  │
│  │  └──────────┘  └──────────┘  └──────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

| Amdocs Product | What It Does |
|---------------|--------------|
| **Amdocs Product Catalog** | Define and manage all telecom products, plans, bundles, prices |
| **Amdocs OMS** (Order Mgmt) | Orchestrate customer orders from point of sale to provisioning |
| **Amdocs Billing** | Generate invoices, manage payment, collections |
| **Amdocs Mediation** | Collect raw network usage events, normalise, validate, enrich |
| **Amdocs Rating Engine** | Apply price plans to usage records → monetary value |
| **Amdocs Charging** (real-time) | Online Charging System (OCS) for prepaid / real-time balance |
| **Amdocs Revenue Management** | Wholesale billing, interconnect settlement, partner revenue share |

### 2.2 The Competitive Landscape

Amdocs doesn't operate alone. Other major BSS vendors:

| Vendor | Strengths |
|--------|-----------|
| **Amdocs** | End-to-end BSS suite, strong in North America, UK, APAC |
| **Comverse (Xura / Mavenir)** | Strong in prepaid / value-added services |
| **Ericsson (BSCS)** | Incumbent in European telcos, deep OSS/BSS integration |
| **Netcracker (NEC)** | Strong in digital transformation, cloud-native BSS |
| **Huawei BSS** | Deployed heavily in Asia, Africa, Middle East |
| **CSG Systems** | Strong in cable / North American telco billing |
| **In-house builds** | Rare for full billing; some telcos build specific modules |

---

## 3. Why Can't Telecoms Build Their Own Billing?

Short answer: **some do, partially. But the full stack is prohibitively expensive and risky.**

Here's the real breakdown:

### 3.1 Scale of the Problem

```
Large Telecom (e.g., Vodafone UK ~20M subscribers):
─────────────────────────────────────────────────────
  Daily voice CDRs         :  ~200 million
  Daily data usage records :  ~1.5 billion (per session)
  Real-time charging events:  ~50,000 per second (peak)
  Active price plans       :  ~5,000 variants
  Bill runs per month      :  ~20M invoices
  Regulatory jurisdictions :  UK, EU, roaming partners ~100+ countries
```

Processing this requires a battle-hardened system with years of optimisation. Building from scratch takes 5–8 years of engineering effort and hundreds of millions in investment — before you've solved any telecom-specific edge cases.

### 3.2 The Complexity Iceberg

What looks simple ("charge customer for usage") hides enormous complexity:

```
Visible:  Customer sees £45 bill
          ─────────────────────────────────────────────────
Hidden:
  ├── Was roaming in Germany — 3 different EU roaming rate tables applied
  ├── Used data in 4 sessions — each needs rating, then daily rollup
  ├── Has a family plan — data shared across 3 lines, pool management
  ├── Hit bundle limit mid-month — rate changed at exact depletion time
  ├── Bought an add-on pack at 14:32 on the 12th — prorated from that moment
  ├── Received a loyalty discount — complex eligibility rules
  ├── Called a premium rate number — requires special regulatory surcharge
  ├── Bill date is 23rd but joined on 8th — partial period proration
  ├── VAT treatment depends on product type (data vs. voice vs. equipment)
  └── PDF invoice must comply with OFCOM UK billing code requirements
```

Each of these is a solved problem in Amdocs after decades. Each is a project in a greenfield build.

### 3.3 The Regulatory Dimension

Telecoms are heavily regulated. In the UK alone:

- **OFCOM billing codes** — mandatory itemisation, dispute resolution windows
- **GDPR** — usage data is personal data; retention and access controls mandatory
- **EU roaming regulations** — fair use policies, roaming caps, mandatory notifications
- **Wholesale regulation** — interconnect rates set by regulators, auditable

Amdocs has these built in (localised per market). Building and maintaining compliance in-house is a continuous legal/engineering burden.

### 3.4 Why Some Telecoms Do Build Modules

Despite the above, some telecoms build specific components:

| What they build | Why |
|----------------|-----|
| Customised product catalogue front-end | Better UX, faster time-to-market |
| Internal reporting / analytics layer | Control over data, BI tool integration |
| Partner-specific integrations | BSS vendor too slow/expensive for bespoke integration |
| Real-time offer management | Competitive differentiation, ML-driven personalisation |

The pattern: **core billing engine = vendor; differentiation layer = in-house.**

---

## 4. Core Concept: Product Catalog

The product catalog is the **source of truth for everything a telecom sells**. Think of it as a master configuration system — not a database of customers, but a database of *what can be sold*.

### 4.1 What Lives in the Product Catalog

```
Product Catalog Hierarchy:
─────────────────────────────────────────────────────────────
  OFFERING
    └── Product (Commercial name: "Unlimited Max Plan")
          ├── Service (Technical capability: "Voice Service")
          │     └── Resource (Network element: "MSISDN / phone number")
          ├── Service (Technical capability: "Data Service")
          │     └── Resource (Network element: "IP address pool")
          └── Price Plan (Charging rules)
                ├── Recurring charge: £45/month
                ├── Bundle: Unlimited calls + texts
                ├── Data: 100GB included, then £5/GB
                └── Validity: 30 days rolling
```

### 4.2 Product Catalog vs. Product Offering

| Term | Meaning | Example |
|------|---------|---------|
| **Product Spec** | Template / blueprint | "Mobile Data Service" |
| **Product Offering** | Sellable instance with price | "Unlimited Max — £45/month" |
| **Bundle** | Group of offerings sold together | "Family Plan: 4 lines + shared 200GB" |
| **Add-On** | Supplementary to base plan | "International Calls Pack — £10/month" |
| **Promotion** | Time-limited price modification | "50% off for first 3 months" |

### 4.3 Price Plan Anatomy

A price plan defines **how to charge**. This is where rating rules live.

```
Price Plan: "Unlimited Max — Monthly"
─────────────────────────────────────────────────────────────
  Recurring Charge:
    £45.00 / month (advance billing, VAT inclusive)

  Included Allowances:
    Voice: Unlimited minutes (UK networks)
    SMS  : Unlimited texts (UK networks)
    Data : 100GB (UK)
    Data : 25GB (EU roaming, fair use)

  Overage Charges (when bundle exhausted):
    Data overage UK  : £5 per additional GB
    EU roaming excess: £0.012 per MB beyond 25GB
    International SMS: £0.35 per SMS

  Bolt-on Eligibility:
    Compatible add-ons: [International Calls Pack, Roaming Boost 5G]
    Incompatible with : [Sim Only Basic Plan]

  Validity:
    Term: 30-day rolling (no contract)
    Or   24-month contract (with handset subsidy)

  Proration:
    Mid-cycle join: charged daily rate × remaining days
    Mid-cycle cancel: no refund (or credit — depends on config)
```

### 4.4 Why the Product Catalog Is an Architectural Linchpin

The product catalog feeds every downstream system:

```
Product Catalog
     │
     ├──► CRM / Sales Channel     (what can I sell to this customer?)
     ├──► Order Management        (what needs to be provisioned?)
     ├──► Rating Engine           (what are the charge rules for this customer's plan?)
     ├──► Bill Generation         (what text appears on the invoice?)
     ├──► Self-Service Portal     (what can the customer see/upgrade to?)
     ├──► Network Provisioning    (what QoS/bandwidth tier to apply?)
     └──► ERP (via integration)   (what is the revenue recognition rule per product?)
```

Any change to a price plan must propagate correctly to all these consumers. This is why product catalog changes are treated as releases, not config changes — they have financial impact.

### 4.5 TMForum Product Catalog API (Industry Standard)

The Telecom industry standardises around **TM Forum Open APIs**. The Product Catalog API (TMF620) defines the canonical data model:

```json
{
  "productOffering": {
    "id": "PO-4521",
    "name": "Unlimited Max Plan",
    "lifecycleStatus": "Active",
    "validFor": { "startDateTime": "2024-01-01", "endDateTime": "2026-12-31" },
    "productOfferingPrice": [
      {
        "name": "Monthly Recurring Charge",
        "priceType": "recurring",
        "recurringChargePeriod": "month",
        "price": { "taxIncludedAmount": { "value": 45.00, "unit": "GBP" } }
      }
    ],
    "productSpecification": { "id": "PS-100", "name": "Mobile Postpaid Service" },
    "bundledProductOffering": [
      { "id": "PO-VO-001", "name": "Unlimited Voice" },
      { "id": "PO-DA-100", "name": "100GB Data UK" }
    ]
  }
}
```

---

## 5. Core Concept: Mediation

Mediation is the **ingestion and normalisation layer** that sits between the network and the billing system. It answers: "A network event happened — turn it into something billing can process."

### 5.1 What the Network Produces

Every network element (base station, GGSN, P-GW, IMS core, WiFi AP) generates raw usage records. These are not uniform:

```
Voice (traditional): CDR — Call Detail Record
  Raw from MSC (Mobile Switching Centre):
  A-number: 447911123456
  B-number: 442071234567
  Start: 2025-03-15 14:22:33
  Duration: 342 seconds
  Cell ID: 234-30-1234-56789
  Termination: Normal

Data (4G LTE): xDR from PGW (Packet Gateway):
  IMSI: 234300123456789
  APN: internet.vodafone.co.uk
  Session start: 2025-03-15 14:20:00
  Session end: 2025-03-15 14:58:43
  Uplink bytes: 12,345,678
  Downlink bytes: 234,567,890
  QCI: 9 (standard data)

VoIP/IMS: SIP-based CDR — completely different format
5G SA:    NWDAF-generated usage records — even more different
```

Different vendors, different network generations, different formats. Mediation normalises all of this.

### 5.2 Mediation Pipeline

```
NETWORK ELEMENTS                MEDIATION SYSTEM                  BILLING
─────────────────────────────────────────────────────────────────────────────

MSC (Voice)  ──► CDR files      ┌─────────────────────────────┐
GGSN/PGW     ──► xDR files  ──►│  1. COLLECTION              │
IMS Core     ──► SIP CDRs      │     Pull from NEs via FTP/   │
WiFi AP      ──► RADIUS logs   │     SFTP/SNMP or push-based  │
5G NWDAF     ──► Usage reports │                              │
                                │  2. PARSING / DECODING       │
                                │     Binary ASN.1 → readable  │
                                │     Vendor-specific formats   │
                                │     decoded to common schema  │
                                │                              │
                                │  3. VALIDATION               │
                                │     Reject/quarantine bad    │
                                │     records (missing fields, │
                                │     future dates, etc.)      │
                                │                              │
                                │  4. ENRICHMENT               │
                                │     IMSI → MSISDN lookup     │
                                │     Cell ID → location       │
                                │     Add tariff zone info     │
                                │     Add roaming partner data │
                                │                              │
                                │  5. DUPLICATE DETECTION      │
                                │     NEs resend on failure    │
                                │     Deduplicate by CDR ID    │
                                │                              │
                                │  6. AGGREGATION (optional)   │
                                │     Partial records from     │
                                │     multiple NEs merged      │
                                │                              │
                                │  7. OUTPUT / DISTRIBUTION    │
                                │     Normalised UDRs sent to  │
                                │     Rating, Real-time OCS,   │
                                │     Fraud, Analytics         │
                                └─────────────────────────────┘
                                              │
                                              ▼
                                    UDR (Usage Detail Record)
                                    — Normalised, enriched,
                                      deduplicated, validated
```

### 5.3 Mediation File Formats

You'll encounter these terms in architecture discussions:

| Format | Used For | Description |
|--------|----------|-------------|
| **CDR** | Voice calls | Call Detail Record — the classic telecom usage record |
| **xDR** | Any usage type | Generic "x Detail Record" — family term |
| **UDR** | Post-mediation | Usage Detail Record — normalised output of mediation |
| **ASN.1** | Raw network encoding | Binary format used by most network equipment (like Protobuf for telecom) |
| **TAP (TADIG)** | Roaming billing | Transfer Account Procedure — inter-operator roaming CDR exchange format |
| **NRTRDE** | Near-real-time roaming | Faster roaming file exchange to detect fraud/overage in near real-time |
| **IOT** | Inter-operator | Inter-Operator Tariff files — what partners charge for roaming |

### 5.4 Mediation Architecture Patterns

Modern mediation is essentially a **stream processing pipeline**:

```
Traditional (legacy, batch):
  NE → SFTP → File pickup → Process batch → Output file → Batch rating

Modern (event-driven, closer to what you built):
  NE → Kafka topic → Stream processor (Flink/Kafka Streams)
      → Enrichment microservice (IMSI lookup, location)
      → Validation service
      → UDR topic → Rating service / OCS

  Your taxation system parallel:
  Sybase → Extractor microservice → Kafka → Processor microservice
  Network element → Mediation collector → Kafka → Rating engine
```

The shift to streaming mediation is a major architectural trend — enables real-time charging, real-time fraud detection, real-time analytics.

---

## 6. Core Concept: Rating & Charging

These two terms are often confused. They are distinct:

### 6.1 Rating (Offline / Postpaid)

Rating is the process of taking a **usage record** and applying a **price plan** to produce a **monetary charge**.

```
Input:  UDR (Usage Detail Record)
        Customer: MSISDN 447911123456
        Event: Data session
        Volume: 2.5 GB
        Time: 2025-03-15 14:20–14:58
        Network: Home (UK)

Price Plan lookup:
        Customer is on "Unlimited Max Plan"
        Data allowance: 100GB included (UK)
        Current balance: 62GB remaining
        → 2.5GB consumed from bundle
        → Charge: £0.00 (within bundle)
        → New balance: 59.5GB remaining

Output: Rated Event
        Charge: £0.00
        Allowance consumed: 2.5GB from DATA_UK_100GB bundle
        Remaining: 59.5GB
```

If the customer was over their bundle:
```
        → 1.8GB from bundle (exhausted)
        → 0.7GB at overage rate £5/GB
        → Overage charge: £3.50
        → Bundle status: DEPLETED
```

Rating typically runs in **batch** for postpaid — all usage collected during the billing period, rated at bill run time.

### 6.2 Charging (Online / Real-Time)

Charging is rating's **real-time counterpart**, used for prepaid customers and real-time balance management.

```
Flow: Online Charging System (OCS)
───────────────────────────────────────────────────────────
  Customer makes call
        │
        ▼
  Network (P-CSCF / PCRF) sends real-time request to OCS
  "Customer 447911123456 wants to start a voice call.
   Please authorise and reserve credit."
        │
        ▼
  OCS checks balance: £12.50 remaining
  Reserves credit for estimated call duration (e.g., 10 mins = £0.50)
  Responds: AUTHORISED — 10-minute grant
        │
        ▼
  Call proceeds. At 9 minutes, OCS sends re-authorisation request.
  Call ongoing — reserve another 10 minutes.
        │
        ▼
  Customer hangs up at 9m 42s
  Network sends final usage report to OCS: 582 seconds
  OCS rates exactly: 582s at 2p/min = £0.19
  Deducts £0.19 from balance.
  Refunds unused reservation (£0.50 - £0.19 = £0.31).
        │
        ▼
  Updated balance: £12.31
```

The protocol for this is **Diameter Gy interface** (3GPP standard) — the real-time conversation between network and OCS. This is analogous to the synchronous Drools rule evaluation in your taxation engine, except with sub-second latency requirements.

### 6.3 Rating vs Charging Summary

| Dimension | Rating (Offline) | Charging (Online) |
|-----------|-----------------|-------------------|
| Timing | After-the-fact (batch) | Real-time (during the call/session) |
| Customer type | Postpaid | Prepaid (also hybrid/convergent) |
| Protocol | File-based (UDR) | Diameter Gy / Ro, REST |
| Latency | Minutes to hours | < 100ms |
| Failure mode | Bill could be wrong | Call/session blocked if OCS down |
| Your analogy | Year-end tax calculation | Real-time credit check at checkout |

---

## 7. End-to-End Billing Flow — Postpaid Customer

Putting it all together:

```
NETWORK → MEDIATION → RATING → BILL GENERATION → PAYMENT
─────────────────────────────────────────────────────────────────────────────

[Day 1–30: Usage Accumulation]

Customer uses phone
      │
      ▼
Network generates CDRs/xDRs every 30–60 mins
      │
      ▼
Mediation collects, parses, validates, enriches
      │
      ▼
UDRs stored in Rating Engine's input queue
      │
      ▼
Rating engine applies price plan → rated events stored
(Running balance of bundle consumption tracked)
      ─────────────────────────────────────────────────

[Bill Date — e.g., 23rd of each month]

Bill Run triggered (scheduled job or customer's anniversary date)
      │
      ▼
Billing system retrieves all rated events for period
      │
      ▼
Invoice calculation:
  + Recurring charge (monthly plan fee)
  + Usage charges (any overages)
  + One-time charges (activation, device installment)
  + Adjustments (credits, refunds applied)
  + Taxes (VAT, levies — jurisdiction-specific)
  ─────────────────────────────────────────────
  = Total due
      │
      ▼
Invoice generated:
  - PDF for customer (email / portal)
  - EDI 810 format for corporate customers
  - Data file to ERP for revenue recognition
      │
      ▼
Dunning / Collections:
  Day 0: Invoice issued, due date set (e.g., +14 days)
  Day 14: Payment due
  Day 21: Reminder
  Day 28: Late payment fee
  Day 35: Service restriction warning
  Day 42: Service suspended
  Day 60: Sent to collections
      │
      ▼
Payment received → AR cleared in ERP → Service continues
```

---

## 8. Interconnect & Wholesale Billing

Often overlooked, but critical for architects: telecoms bill **each other**.

### 8.1 Interconnect

When a Vodafone customer calls an O2 customer:
- Vodafone originates the call
- O2 terminates the call
- O2 charges Vodafone an **interconnect rate** for terminating

```
Vodafone Customer ──► Vodafone Network ──► O2 Network ──► O2 Customer
                                       │
                              Interconnect billing:
                              O2 charges Vodafone £X per minute
                              Monthly settlement between operators
```

ERP handles the settlement payment. The inter-operator CDR exchange uses the **TAP3** format.

### 8.2 Roaming Settlement

When a UK Vodafone customer uses data in Germany (Deutsche Telekom):
- DT provides the network
- DT charges Vodafone (via **TAP file exchange**)
- Vodafone charges the customer (at their roaming rate)
- **Margin** = what Vodafone charges customer - what DT charges Vodafone

Amdocs Revenue Management handles the wholesale side of this — receiving TAP files from roaming partners, rating them, and generating the inter-operator settlement invoices.

---

## 9. Key Architectural Concepts for Design

### 9.1 Convergent Billing

Modern billing systems aim to be **convergent** — one system for postpaid, prepaid, fixed, mobile, enterprise. Legacy systems had separate stacks for each. Convergence reduces cost but increases complexity.

```
Legacy (siloed):
  Prepaid OCS ──────────────── Separate stack
  Postpaid Billing ─────────── Separate stack
  Fixed Line Billing ────────── Separate stack
  Enterprise Billing ────────── Separate stack
  Each with own product catalog, mediation, rating

Convergent (modern):
  Single Platform
    ├── One Product Catalog (all products)
    ├── One Mediation (all network types)
    ├── Unified Rating/Charging Engine
    └── One Invoice — customer gets one bill for mobile + broadband + TV
```

### 9.2 Event-Based Billing vs. Subscription Billing

```
Subscription Billing:    Fixed monthly fee regardless of usage
                         Simple — just charge £45 on the 1st
                         Used for: fixed broadband, Netflix-style plans

Event-Based Billing:     Charge per usage event
                         Complex — needs mediation + rating
                         Used for: voice calls, SMS, data overages, roaming

Hybrid (most telecoms): Fixed subscription + event-based overages
                         E.g., £45/month + £5/GB after 100GB
```

### 9.3 The Billing Cycle Problem

Not all 20M customers bill on the same day. If they did:
- Massive batch processing spike once a month
- Customer service overwhelmed with billing queries one day per month

Solution: **Staggered billing cycles** — customers billed on their account anniversary date (date they joined). Smooths load across the month.

This means the rating system must always know which billing period a usage record belongs to — non-trivial when customers change plans mid-cycle.

### 9.4 Proration

When a customer changes plan mid-cycle, charges must be prorated:

```
Customer on £30/month plan, bills on 1st of month.
On 15th March, upgrades to £50/month plan.

March invoice:
  £30 × (14/31) = £13.55   ← old plan for 14 days
  £50 × (17/31) = £27.42   ← new plan for 17 days
  Total: £40.97

Options:
  Credit-then-charge: Issue credit for unused old plan,
                       charge for new plan from change date
  Deferred proration: Apply new plan from next bill date
                       (simpler, less accurate)
```

### 9.5 Revenue Recognition (ERP Integration Point)

When billing generates invoices, ERP must recognise revenue correctly. Under IFRS 15 (revenue accounting standard):

```
Customer pays £45 upfront for monthly plan on 15th March.

ERP treatment:
  15th March: DR Cash £45 / CR Deferred Revenue £45
              (money received, not yet earned)

  31st March: DR Deferred Revenue £24.19 / CR Revenue £24.19
              (16/31 days earned in March)

  30th April: DR Deferred Revenue £20.81 / CR Revenue £20.81
              (15/31 days earned in April, period complete)
```

This is the integration point between Amdocs Billing and Oracle/SAP ERP — daily/monthly revenue files flow from BSS to ERP for financial posting.

---

## 10. Designing a Billing System — Key Design Decisions

### 10.1 Online vs Offline Charging Architecture

```
Decision: Should rating happen before (online) or after (offline) usage?

Online (OCS):
  ✔ Real-time control — prevent bill shock, credit risk
  ✔ Required for prepaid
  ✗ Network must call OCS synchronously — latency critical path
  ✗ OCS becomes SPof — must be 99.999% available

Offline (Batch Rating):
  ✔ Simpler, decoupled from network
  ✔ Network not dependent on billing availability
  ✗ No real-time control — customer can exceed credit limit
  ✗ Usage-to-bill latency (customer sees charges 24h later)

Hybrid / Convergent Charging (modern):
  OCS for real-time balance control
  Batch rating for detailed invoice generation
  Same price plans used for both
```

### 10.2 Event Streaming Architecture for Mediation

```
Modern mediation design (stream processing):

Network Elements
      │
      ▼
Kafka Topics (one per event type):
  topic: cdr.voice.raw
  topic: cdr.data.raw
  topic: cdr.roaming.raw
      │
      ▼
Stream Processors (Kafka Streams / Apache Flink):
  - Parser: decode ASN.1 → JSON
  - Validator: schema validation, reject to dead-letter
  - Enricher: IMSI → MSISDN lookup (from HSS/HLR)
  - Deduplicator: sliding window, CDR ID check
      │
      ▼
Kafka Topics (normalised):
  topic: udr.voice.normalised
  topic: udr.data.normalised
      │
      ├──► Rating Engine (postpaid)
      ├──► OCS (prepaid real-time)
      ├──► Fraud Management System
      └──► Analytics / Data Warehouse
```

This is very close to your Sybase → Extractor → Kafka → Processor pattern. The concepts map directly.

### 10.3 Product Catalog Design Principles

```
Principle 1: Separate specification from instantiation
  ProductSpec (template) → ProductOffering (sellable instance)
  Change the template, all offerings inherit (if configured)

Principle 2: Price and product are separate concerns
  Product defines WHAT is sold.
  Price plan defines HOW MUCH it costs.
  Same product can have different prices in different channels
  (online vs. store vs. telesales)

Principle 3: Catalog versioning is mandatory
  A customer on 2022 price plan must be rated using 2022 rules
  even in 2025. Price plan changes must be versioned, not overwritten.
  effective_from / effective_to on every price rule.

Principle 4: Catalog as event source
  Every catalog change publishes an event.
  Downstream systems (rating, portal, ERP) subscribe.
  Never let downstream systems poll catalog — too much coupling.
```

---

## 11. Common Interview Questions — Billing Architecture

**Q: What is the difference between mediation and rating?**

Mediation collects raw network usage events and normalises them into a standard format (UDR). Rating takes those normalised records and applies price plan rules to produce monetary charges. Mediation is format transformation; rating is financial calculation.

**Q: What is the role of the product catalog in a telecom?**

The product catalog is the single source of truth for all sellable products, their attributes, bundling rules, and pricing. It drives sales channels, order management, network provisioning, and billing. Any change to what you sell must start in the catalog — it's the upstream dependency for the entire BSS chain.

**Q: Why is duplicate detection critical in mediation?**

Network elements re-transmit CDRs on failure (at-least-once delivery — exactly like Kafka consumer retries). Without deduplication, a customer could be charged twice for the same call. Deduplication typically uses a sliding time window with CDR IDs as the idempotency key — identical pattern to what you'd implement in a Kafka consumer for your taxation events.

**Q: What is the OCS and why must it be highly available?**

The Online Charging System is the real-time prepaid balance manager. The network makes a synchronous Diameter request to OCS before allowing a call/session. If OCS is unavailable, prepaid customers cannot make calls — it's a direct revenue and customer experience impact. Hence 99.999% availability (5-minute downtime/year) target. It's designed as an active-active cluster, often with in-memory data grids (Hazelcast, Redis, Oracle Coherence) for sub-millisecond balance lookups.

**Q: How does billing integrate with ERP?**

Billing generates invoice data which flows to ERP for revenue recognition, AR management, and financial reporting. The integration is typically: daily file feed (invoice details → ERP AR), monthly revenue summary (for P&L), and payment file (bank receipts fed back from ERP to billing to clear accounts). In modern stacks this is replaced with API-based or event-driven integration.

**Q: What is TAP and why does it exist?**

TAP (Transfer Account Procedure) is the GSM industry standard file format for exchanging roaming usage records between operators. When your customer roams on a foreign network, that operator must tell your billing system what was used. TAP files are the mechanism. They are exchanged via a clearing house (e.g., HSCSD or direct bilateral). TAP is being replaced by newer formats (NRTRDE for near-real-time) and eventually by API-based real-time roaming interfaces in 5G.

---

## 12. Key Takeaways

1. **Billing in telecom is a real-time data engineering problem at scale** — billions of events, sub-100ms latency for prepaid, complex rating rules. This is why vendors like Amdocs exist.

2. **The product catalog is the upstream anchor of the entire BSS** — everything downstream (order management, provisioning, rating, invoicing) derives from it. Keep it clean and versioned.

3. **Mediation is your ETL/stream processing layer** — it maps directly to the extractor/Kafka pattern you know. Modern mediation is event-driven, not batch file-based.

4. **Online vs. offline charging is a fundamental design split** — real-time (prepaid/OCS) vs. batch (postpaid/rating). Most modern telecoms need both.

5. **Amdocs exists because the problem is too broad and too regulated to build from scratch** — telecoms customise and integrate, they don't typically replace the core billing engine.

6. **Your microservices experience is directly applicable** — the event pipeline (network → mediation → rating → billing) is architecturally identical to distributed stream processing. The domain is different, the patterns are the same.
