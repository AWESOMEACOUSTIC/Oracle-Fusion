# Oracle Fusion Payables — Create Invoice (UI Deep Dive, Release 26D)

> **Series:** FBDI-from-the-UI-up · **Part:** AP Invoices (manual entry) · **Next:** AP Payments → AR
> **Instance used:** Vision demo, *University US Business Unit*, invoice **AESH_891** matched to PO **UN331974** (Dell Inc.)
> **Goal:** For every field on the Create Invoice page, know **what** it is, **why** it exists, **when** you touch it, **where it comes from (defaulting)**, **where it lands (table.column)**, and **which FBDI column feeds it**, well enough to answer a 20-year Oracle veteran.

---

## Table of Contents

1. [The big picture: why an AP invoice exists](#1-the-big-picture-why-an-ap-invoice-exists)
2. [The enterprise structure behind the header](#2-the-enterprise-structure-behind-the-header)
3. [Anatomy of the Create Invoice page](#3-anatomy-of-the-create-invoice-page)
4. [Invoice Header, field by field](#4-invoice-header-field-by-field)
5. [Show More: the hidden header fields](#5-show-more-the-hidden-header-fields)
6. [Lines region, field by field](#6-lines-region-field-by-field)
7. [Taxes and Totals regions (below the lines)](#7-taxes-and-totals-regions-below-the-lines)
8. [What happens after you click: Save, Validate, Approve, Account](#8-what-happens-after-you-click-save-validate-approve-account)
9. [Reading your own screenshot: what AESH_891 is telling you](#9-reading-your-own-screenshot-what-aesh_891-is-telling-you)
10. [Behind the scenes: tables and sample SQL](#10-behind-the-scenes-tables-and-sample-sql)
11. [Bridge to FBDI: UI field → interface column → base column](#11-bridge-to-fbdi-ui-field--interface-column--base-column)
12. [Interview questions: basic → tricky → scenario](#12-interview-questions-basic--tricky--scenario)
13. [Topics you might be missing (cover these next)](#13-topics-you-might-be-missing-cover-these-next)
14. [Sources](#14-sources)

---

## 1. The big picture: why an AP invoice exists

### 1.1 Where the AP invoice sits in Procure-to-Pay (P2P)

```
Requisition ──► Purchase Order ──► Receipt ──► SUPPLIER INVOICE ──► Validation ──► Approval ──► Accounting ──► Payment ──► GL
 (need)          (commitment)      (proof)      (the bill)           (checks)       (people)     (SLA→GL)      (cash out)
 Self Service    Purchasing        Receiving    PAYABLES ◄── you are here
 Procurement
```

* A **purchase order (PO)** is *your* promise to buy. It's a commitment, not a debt.
* A **receipt** is proof that the goods or services arrived.
* The **supplier invoice** is the supplier's demand for money. Once it is validated and accounted, the organization records a **liability**: money it legally owes.

**The core accounting idea:** an AP invoice moves an obligation onto the balance sheet.

| Event | Typical entry (simplified) |
|---|---|
| Invoice validated & accounted (unmatched / period-end accrual PO) | **Dr** Expense (or Asset)  **Cr** AP Liability |
| Invoice matched to a PO with **accrue at receipt** | **Dr** AP Accrual (clears the receipt accrual)  **Cr** AP Liability (+ any price variance goes to IPV) |
| Recoverable tax on the invoice | **Dr** Recoverable Tax  (part of the same entry) |
| Payment (next guide) | **Dr** AP Liability  **Cr** Cash / Cash Clearing |

### 1.2 The "three-document" control world

Payables protects the company from paying for things it didn't **order** (PO), didn't **receive** (receipt) or didn't **accept** (inspection). This is **matching**:

| Match level | Compares invoice against | Typical use |
|---|---|---|
| **2-way** | PO quantity and price | Services, low-risk items |
| **3-way** | PO + **received** quantity | Most goods |
| **4-way** | PO + received + **accepted** (inspected) quantity | Regulated or quality-controlled goods |

The level is set on the **PO schedule** (it defaults from purchasing setup, the supplier site or the item). Payables only *enforces* it during validation by placing holds.

### 1.3 Two kinds of invoice you'll enter

| | **PO-matched** (like AESH_891) | **Unmatched / non-PO** |
|---|---|---|
| Lines created by | Matching to PO schedules, distributions or receipts | You type them in |
| Account comes from | PO distribution (charge or accrual account) | Distribution combination, distribution set, or defaulting rules |
| Header defaults from | The PO (BU, supplier, LE, terms…) | Supplier site and invoice options |
| Risk control | Matching tolerances and holds | Approval workflow; optional *Matching Required* hold |

---

## 2. The enterprise structure behind the header

You **must** be able to draw this in an interview. Almost every header field is a node in this picture:

```
Primary Ledger (chart of accounts + calendar + currency + accounting method)
 └── Legal Entity (LE)  ─ the company the law recognizes; owns tax registrations
      └── Business Unit (BU) ─ performs business functions (Payables Invoicing, Payments, Procurement...)
             ▲
             │ Supplier Site ASSIGNMENT (site ↔ client BU, with bill-to BU)
             │
 Supplier (Dell Inc., #1255)  ── POZ_SUPPLIERS
   └── Supplier Site (Dell Univ US) ── POZ_SUPPLIER_SITES_ALL_M   (purpose: Pay / Purchasing)
         └── Site Assignments ── POZ_SITE_ASSIGNMENTS_ALL_M       (which BUs can use this site)
```

**Key BU roles on a PO (these drive the invoice header):**

| BU role | Meaning | Why AP cares |
|---|---|---|
| **Procurement BU** | Negotiates and issues the PO | Owns the supplier site (sites are created under the procurement BU) |
| **Requisitioning BU** | Where the need came from; usually bears the cost | Budgetary control on PO-matched invoices checks this BU |
| **Bill-to BU** | Processes the supplier invoices for that PO | **Becomes the invoice Business Unit** when you match the PO |
| **Sold-to Legal Entity** | The LE legally liable for the purchase | Becomes the invoice **Legal Entity** |

> 💡 **Interview line:** "The invoice BU isn't the BU that bought the goods. It's the PO's *bill-to BU*, which lets a shared-service center process invoices centrally for many requisitioning BUs."

---

## 3. Anatomy of the Create Invoice page

**Navigation:** Navigator → Payables → Invoices → Tasks panel → **Create Invoice**.
Siblings in the same panel: Create Invoice from Spreadsheet (ADFdi), Create Recurring Invoices, Manage Invoices.
(Releases 26A/26B also introduced the AI **Payables Agent** for touchless invoice ingestion. The classic Payables work area remains available.)

```
┌─ Page title bar ─────────────────────────────────────────────────────────────────────┐
│ Create Invoice: [?]        [▣] Invoice Actions ▼ | Save and Create Next | Save | Save and Close | Cancel │
├─ Invoice Header ─ (Show More) ───────────────────────────────────────────────────────┤
│  Left column: Identifying PO, BU, Supplier, Supplier No., Supplier Site, LE, Invoice Group │
│  Middle:      Number, Amount (Currency), Type, Description                            │
│  Right:       Date, Payment Terms, Terms Date, Requester, Attachments, Note           │
├─ Lines ─ [Match Invoice Lines ▼][➜]  toolbar: View, +, ✕, Detach, Allocate▼, Cancel Line, Distributions │
│   Column-group links: Distribution | Budgetary Control | Reference | Tax | Purchase Order | Inventory | Asset | Project │
├─ Taxes (summary / detail tax lines) ─────────────────────────────────────────────────┤
├─ Totals (Items, Freight, Misc, Tax, Prepayments, Withholding, Total, ...) ───────────┤
└──────────────────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Top-bar buttons

| Button | What it does | Why it matters |
|---|---|---|
| **[▣] icon** (left of Invoice Actions) | Toggles the invoice image / attachment viewer panel (hover over it to confirm in your instance) | Lets you key the invoice while looking at the scanned image (common with IDR / Payables Agent) |
| **Invoice Actions ▼** | The action menu: Validate, Calculate Tax, Approval actions, Account (Draft / Final / Final Post), Manage Holds, Apply/Unapply Prepayments, Edit Installments, Budgetary Control (check/reserve funds), Cancel Invoice, View Accounting, etc. Exact items depend on status and role | This is how you move the invoice through its lifecycle without leaving the page |
| **Save and Create Next** | Commits, then opens a blank Create Invoice page | High-volume keying |
| **Save** | Commits to the base tables and stays on the page | The invoice now exists with status *Not validated* |
| **Save and Close** | Commits and returns | — |
| **Cancel** | Discards **unsaved** changes. It is NOT "Cancel Invoice" | ⚠️ Classic trick question: *Cancel* (button) ≠ *Cancel Invoice* (action, which reverses a saved invoice to zero) |

---

## 4. Invoice Header, field by field

**Format for each field:**
- **What:** what it is in business terms
- **Why:** the control or accounting reason it exists
- **When / How:** when you touch it, and how it behaves
- **Defaults from:** where the value comes from automatically
- **Stored in:** base table.column
- **FBDI:** the AP_INVOICES_INTERFACE column
- **Interview angle:** what a senior person will probe

---

### 4.1 Identifying PO  *(your value: UN331974)*

- **What:** The purchase order this invoice is billing against, entered at the **header**.
- **Why:** It's a *defaulting accelerator and a filter*. Enter it first, and Fusion pulls the **Business Unit (bill-to BU), Supplier, Legal Entity (sold-to LE)**, and often the **Supplier Site** and **Payment Terms** from the PO. It also pre-filters the **Match Invoice Lines** search to this PO.
- **When / How:** Enter it **first** for PO-backed invoices. After you enter it, BU and Supplier turn **read-only** (greyed in your screenshot) because they're now dictated by the PO.
- **Important nuance:** The Identifying PO does **not by itself create lines**. You still have to *match* lines to PO schedules or receipts (Section 6.2). You can also match lines to **other POs** from the same supplier, BU and LE. One invoice can match many POs, and one PO can be billed by many invoices.
- **Why might a PO not appear in the LOV?** The PO isn't approved or open, it's finally closed, it's for another supplier or BU, or the supplier site isn't a valid **pay site** with an assignment to the PO's bill-to BU.
- **Stored in:** `AP_INVOICES_ALL.PO_HEADER_ID` (header reference). The real matching link lives on lines and distributions: `AP_INVOICE_LINES_ALL.PO_HEADER_ID / PO_LINE_ID / PO_LINE_LOCATION_ID / PO_DISTRIBUTION_ID`.
- **FBDI:** `PO_NUMBER` on the header. The import must find an approved, open PO for the supplier that isn't finally matched, and it can **derive the supplier and site from the PO** if you leave them blank.
- **Interview angle:** *"If header PO_NUMBER is given in FBDI, does import create lines automatically?"* No. Lines still need PO references, or the import must derive them from line-level PO columns or the item and description. The header PO mainly drives **derivation** (supplier, site, terms) and **validation** (line POs must agree with it).

---

### 4.2 Business Unit  *(University US Business Unit, read-only here)*

- **What:** The **invoicing business unit** that owns and processes the invoice.
- **Why:** The BU decides **which setups apply**: Invoice Options (Manage Invoice Options is defined per BU), the ledger and legal entities available, tolerances, approval rules, budgetary control, document sequencing, and **data security** (users see invoices only for the BUs their role grants).
- **When / How:**
  - PO-matched: defaults from the PO **bill-to BU** and is locked.
  - Unmatched: defaults from your **default BU** (profile or data access), or you pick it. It must be a BU where the supplier site has an **assignment**.
- **Stored in:** `AP_INVOICES_ALL.ORG_ID` (Fusion still uses the EBS-era column name ORG_ID for BU).
- **FBDI:** `OPERATING_UNIT` (name) or `ORG_ID`. If both are given and they disagree, the record is rejected. If you leave both blank, the import uses the **submitting user's BU** (from the job role's data access). That's a classic cause of "why did my invoices land in the wrong BU?".
- **Interview angle:** *"Why does Fusion call it ORG_ID if it's a BU?"* Backward compatibility with the EBS Operating Unit model. In Fusion the BU took over that role, and the multi-org striping (`*_ALL` tables + `ORG_ID`) remains.

---

### 4.3 Supplier  *(Dell Inc., read-only here)*

- **What:** The trading partner you owe money to.
- **Why:** Everything payable-related hangs off the supplier: tax reporting (1099 / income tax type), defaults (terms, pay group, payment method), holds (*Hold all payments*), and the duplicate-invoice check.
- **When / How:** Defaults from the Identifying PO. For unmatched invoices you search by name or number. Only **active** suppliers appear, and the supplier must have at least one **pay site** assigned to the BU.
- **Stored in:** `AP_INVOICES_ALL.VENDOR_ID` → `POZ_SUPPLIERS.VENDOR_ID`. The supplier *name* lives on the party: `POZ_SUPPLIERS.PARTY_ID → HZ_PARTIES.PARTY_NAME`. (In Fusion, suppliers are **TCA parties**.)
- **FBDI:** `VENDOR_NAME`, `VENDOR_NUM` or `VENDOR_ID`. One of VENDOR_ID, VENDOR_NUM, VENDOR_SITE_ID or PO_NUMBER is required.
- **Interview angle:** *"Supplier name has a comma and FBDI broke. Why?"* The FBDI macro generates a **CSV**. A comma inside a value can shift columns unless it's quoted properly. This is a known FBDI pitfall, so use VENDOR_NUM where possible.

---

### 4.4 Supplier Number  *(1255, display only)*

- **What:** The supplier's unique number (`POZ_SUPPLIERS.SEGMENT1`).
- **Why:** It's a human-friendly key. **In integrations and FBDI, prefer the number over the name**, because names can be duplicated, have special characters, or change.
- **FBDI:** `VENDOR_NUM`, which the import uses to derive VENDOR_ID.

---

### 4.5 Supplier Site  *(Dell Univ US)*

- **What:** The supplier's **address/location** that you deal with. For invoices it must be a **Pay site** (site purpose *Pay* enabled).
- **Why:** The site is the *workhorse of defaulting*: payment terms, pay group, payment method, invoice currency, payment currency, remit-to bank account, tolerances, withholding, *Hold unmatched invoices*, *Invoice amount limit*, *Hold all payments*, and the **liability account** (through the site assignment). It also decides **where the payment goes** (bank account and address).
- **When / How:**
  - PO-matched: often defaults from the PO site *if that site is a pay site*. The LOV shows only pay sites with a valid **site assignment to the PO's bill-to BU**. You **can choose a different pay site** than the PO's (for example, purchasing site ≠ remit-to/pay site).
  - Unmatched: pick from pay sites assigned to the invoice BU.
- **Stored in:** `AP_INVOICES_ALL.VENDOR_SITE_ID` → `POZ_SUPPLIER_SITES_ALL_M.VENDOR_SITE_ID`, `VENDOR_SITE_CODE`.
- **FBDI:** `VENDOR_SITE_CODE` (name) or `VENDOR_SITE_ID`. It must be a valid, active **pay site**, or the invoice is **rejected**.
- **Interview angle:** *"Supplier site exists but isn't in the LOV. Why?"* Check four things: (1) Pay purpose not enabled, (2) no **site assignment** for this BU, (3) the site or assignment is inactive (inactive date), (4) for PO-matched invoices, no assignment to the PO's **bill-to BU**.

---

### 4.6 Legal Entity  *(University US Legal Entity)*

- **What:** The legal company that is liable for the debt.
- **Why:** The LE drives **tax** (first-party tax registration; tax determination uses the LE), **document sequencing** (when sequencing is by legal entity), **intercompany**, and statutory reporting. It also filters matching: the **Match Invoice Lines** page shows only POs and receipts with the **same LE as the invoice**.
- **When / How:** PO-matched: comes from the PO's sold-to LE. Unmatched: defaults from the BU's ledger context. If the BU maps to several LEs, you choose one.
- **Stored in:** `AP_INVOICES_ALL.LEGAL_ENTITY_ID` → `XLE_ENTITY_PROFILES`.
- **FBDI:** `LEGAL_ENTITY_NAME` or `LEGAL_ENTITY_ID`. Oracle documents it as **required when matching to a PO**.

---

### 4.7 Invoice Group

- **What:** A **label that batches invoices together**, for example "DEC-W2-DELL" or a scanning batch name. (EBS called this an *invoice batch*.)
- **Why:** It lets you **find, validate, approve or pay a set of invoices together** (Validate Payables Invoices and payment process requests can filter by invoice group). It also supports control totals and team workload splits.
- **When / How:** Optional, **unless** the BU's Invoice Option **"Require invoice grouping"** is enabled. Then you must enter one.
- **Stored in:** `AP_INVOICES_ALL.BATCH_ID` → `AP_BATCHES_ALL` (batch name).
- **FBDI:** It is an **import process parameter** (*Invoice Group*). Every invoice imported in that run gets tagged with it. For the *Spreadsheet* source you give the spreadsheet invoice group name.
- **Interview angle:** *"How do you re-validate only the invoices from yesterday's FBDI load?"* Import them with a unique **Invoice Group**, then run *Validate Payables Invoices* filtered by that group. A clean operational answer like that impresses interviewers.

---

### 4.8 Number  *(AESH_891, required)*

- **What:** The **supplier's** invoice number, as printed on their document. It is *not* an Oracle-generated ID.
- **Why:** It's the primary **duplicate-payment control**. Oracle documents that the invoice number must be **unique for the supplier**. Paying the same bill twice is the #1 AP audit finding.
- **When / How:** Type it exactly as printed. Watch for leading zeros, prefixes and spaces: "INV-001" and "INV001" are *different* to the system, but a human auditor sees a duplicate.
- **Related controls:**
  - **Invoice Option "Enable duplicate invoice hold during validation":** re-evaluates possible-duplicate conditions at validation.
  - Some auditors also run **duplicate detection reports** on fuzzy matches (same supplier + amount + date).
- **Stored in:** `AP_INVOICES_ALL.INVOICE_NUM`. The system key is `AP_INVOICES_ALL.INVOICE_ID`, which comes from a sequence and is never shown on screen.
- **Voucher number vs invoice number:** if **document sequencing** is enabled, Fusion also assigns a sequential *voucher number* (`DOC_SEQUENCE_VALUE` / `VOUCHER_NUM`). That is your **internal** audit number. The invoice number is the **supplier's**.
- **FBDI:** `INVOICE_NUM`. A duplicate for the same supplier is **rejected** at import. Also note `INVOICE_ID` in the FBDI header is just a **linking key** between header and line rows in the file. It is **not** the final AP_INVOICES_ALL.INVOICE_ID.
- **Interview angle:** *"What's the difference between INVOICE_ID in AP_INVOICES_INTERFACE and AP_INVOICES_ALL?"* In the interface it's a user-supplied key that links header and line rows (the PK is INVOICE_ID + LOAD_REQUEST_ID). In the base table it's the system-generated surrogate key.

---

### 4.9 Amount + Currency  *(USD 243.00, required)*

- **What:** The **total amount the supplier billed**, *including tax, freight and miscellaneous charges*, in the **invoice currency**.
- **Why:** It's a **control total**. During validation Fusion compares the header amount with the **sum of all lines** (item + freight + misc + tax). If they differ, the invoice gets a **Line Variance** hold. This catches keying errors.
- **Currency (the "USD -" dropdown):**
  - Defaults from the **supplier site**, else the Invoice Options default. For PO-matched invoices it must match the **PO currency**.
  - If the invoice currency ≠ the **ledger currency**, it's a **foreign-currency invoice**. Under Show More you'll then need a **Conversion Rate Type** (Corporate / Spot / User), **Conversion Date** and **Rate**. A missing rate causes a **No Rate** hold at validation.
  - **Payment currency** can differ from invoice currency (cross-currency payments, covered in the payments guide).
- **Sign rules:** Standard ≥ 0, Credit memo < 0, Debit memo < 0.
- **Stored in:** `AP_INVOICES_ALL.INVOICE_AMOUNT`, `INVOICE_CURRENCY_CODE`, `EXCHANGE_RATE`, `EXCHANGE_RATE_TYPE`, `EXCHANGE_DATE`, `BASE_AMOUNT` (amount in ledger currency).
- **FBDI:** `INVOICE_AMOUNT`, `INVOICE_CURRENCY_CODE`, `EXCHANGE_RATE_TYPE`, `EXCHANGE_DATE`, `EXCHANGE_RATE`. With rate type *User* you **must** give EXCHANGE_RATE. If EXCHANGE_DATE is null, the import uses the accounting date.
- **Interview angle:** *"Header amount 243, lines total 240 + tax 3, but the invoice is still on Line Variance. Why?"* Tax probably wasn't **calculated** yet, so tax lines don't exist. Or tax is **inclusive** and you keyed gross line amounts. Or freight was keyed outside the lines. Recalculate tax and re-validate.

---

### 4.10 Type  *(Standard, required)*

- **What:** The **invoice type**, which drives sign, behavior and accounting event class.
- **The Fusion 26D invoice types (from the Payables guide):**

| Type | What it is | Created how |
|---|---|---|
| **Standard** | Supplier's bill for goods or services | Manual, FBDI, IDR / Payables Agent, Supplier Portal, REST |
| **Prepayment** | Advance payment to a supplier. Status after validation is *Unpaid*. Later **applied** to standard invoices | Manual (FBDI does **not** support creating prepayments) |
| **Credit memo** | Supplier-issued document giving you credit (negative) | Manual or FBDI |
| **Debit memo** | *You* record a credit because the supplier didn't send a credit memo (negative) | Manual |
| **Withholding tax** | Automatically generated invoice to the **tax authority** for amounts withheld (manual creation possible if *Allow manual withholding* is on) | System (validation or payment time) |
| **Interest** | Automatically generated for interest on **overdue** invoices | System, at payment |
| **Standard invoice request** | Non-PO invoice from Supplier Portal awaiting the **requester's approval** | Supplier Portal |
| **Credit memo invoice request** | Non-PO credit memo from Supplier Portal awaiting approval | Supplier Portal |
| **Payment request** | Request from **Expenses or Receivables** to pay someone who is **not a supplier** (e.g., a customer refund) | Expenses / Receivables / FBDI (separate import) |

- **Why it matters:** The type changes the **accounting event class** (Invoices / Credit Memos / Debit Memos / Prepayments), allowed **sign**, whether **matching to an invoice** is allowed (credit and debit memos can match to the original invoice or PO), and **payment behavior** (prepayments are paid first, then applied).
- **Stored in:** `AP_INVOICES_ALL.INVOICE_TYPE_LOOKUP_CODE` (STANDARD, CREDIT, DEBIT, PREPAYMENT, AWT, INTEREST, PAYMENT REQUEST, …).
- **FBDI (26D doc):** `INVOICE_TYPE_LOOKUP_CODE` accepts **STANDARD or CREDIT**. If blank, it's derived from the amount sign (negative → CREDIT, otherwise STANDARD).
- **Interview angle:** *"Credit memo vs debit memo?"* Both reduce what you owe. A **credit memo** originates from the **supplier's** document. A **debit memo** is **your** document, raised when the supplier won't send one (for example, you returned goods). EBS also had *Mixed* and *PO Price Adjustment* types. In Fusion, price corrections are handled through **price correction** matching instead.

---

### 4.11 Description

- **What:** Free text describing the invoice.
- **Why:** It helps approvers and auditors, and it can flow to the **accounting entry descriptions** (through SLA description rules) and reports.
- **Defaults:** For PO-matched invoices, imports can default it from the PO line item description.
- **Stored in:** `AP_INVOICES_ALL.DESCRIPTION`. **FBDI:** `DESCRIPTION`.

---

### 4.12 Date  *(11/12/2026, required)*

- **What:** The **invoice date** printed by the supplier.
- **Why:** It drives several things depending on setup:
  - **Terms Date**, when Terms Date Basis = *Invoice* (→ due date → payment timing → discounts).
  - **Accounting Date**, when Accounting Date Basis is invoice-based. Then the date must fall in an **open or future** AP period.
  - **Conversion date** for foreign-currency invoices (by default).
  - Aging and audit (DPO, days payable outstanding).
- **Stored in:** `AP_INVOICES_ALL.INVOICE_DATE`. **FBDI:** `INVOICE_DATE`. If blank, the **import submission date** is used. With the *Enable Legal Entity Time Zone* profile on, the date follows the LE time zone.
- **Interview angle:** *"Invoice date vs accounting (GL) date vs terms date vs budget date?"* That's four different dates for four different purposes: **document, books, payment clock, budget consumption**. See the cheat sheet in 4.15.

---

### 4.13 Payment Terms  *(Net 30, required)*

- **What:** The agreed rule for **when** to pay and what **discount** applies (e.g., *Net 30*, *2/10 Net 30*).
- **Why:** Payment terms **generate the installments** (scheduled payments) that the payment run picks up. Each installment has a **due date** and optional **discount dates**. They can be defined as:
  - **Days** after the terms date (Net 30)
  - **Fixed date**
  - **Calendar** (Payables special calendar periods, e.g., to avoid weekends)
  - **Day of month** (e.g., pay on the 15th of next month)
  - Multiple installments and multiple discount tiers
- **Defaulting order (Oracle's 26D import documentation, mirrored by the UI):**
  1. Value given on the invoice header
  2. Terms on the **Identifying PO** (header)
  3. Terms on the POs matched on lines (only if a single set of terms is involved)
  4. **Supplier site**
  5. **Invoice Options** (BU level)
- **Change behavior:** If you change terms on an existing invoice, **installments are recalculated**, and any manual installment adjustments are lost.
- **Stored in:** `AP_INVOICES_ALL.TERMS_ID` → `AP_TERMS_B / AP_TERMS_TL / AP_TERMS_LINES`. Installments → **`AP_PAYMENT_SCHEDULES_ALL`** (DUE_DATE, GROSS_AMOUNT, AMOUNT_REMAINING, DISCOUNT_DATE, PAYMENT_STATUS_FLAG, HOLD_FLAG).
- **FBDI:** `TERMS_NAME` or `TERMS_ID` (use one).
- **Interview angle:** *"Where do you see when an invoice will be paid?"* Not in AP_INVOICES_ALL. Look in **AP_PAYMENT_SCHEDULES_ALL.DUE_DATE**. One invoice can have many installments, and the payment process request selects **installments**, not invoices.

---

### 4.14 Terms Date  *(11/12/2026, required)*

- **What:** The **start date of the payment-terms clock**. Due date = terms date + terms days.
- **Why:** Businesses disagree about when the clock starts: the invoice date? When we received the paper invoice? When the goods arrived? The **Terms Date Basis** (supplier site → Invoice Options) answers this. Typical values:

| Terms Date Basis | Clock starts at |
|---|---|
| Invoice | Invoice date |
| Invoice received | Date AP received the invoice (*Invoice Received Date* under Show More) |
| Goods received | Receipt date (*Goods Received Date*) |
| Current | System date when the invoice is entered |

- **Related setting – Receipt acceptance days** (Invoice Options): the number of days added to the goods received date when recalculating installments, giving time to inspect goods before the clock starts.
- **Stored in:** `AP_INVOICES_ALL.TERMS_DATE`, with the inputs in `INVOICE_RECEIVED_DATE` and `GOODS_RECEIVED_DATE`. The basis itself is a setup value (supplier site / Invoice Options), not something you key on the invoice.
- **FBDI:** `TERMS_DATE`. If null, it's derived from the Terms Date Basis, using `GOODS_RECEIVED_DATE` or `INVOICE_RECEIVED_DATE` when the basis calls for them.

### 4.15 Date cheat sheet (memorize this table)

| Date | Purpose | Defaults from | Stored in |
|---|---|---|---|
| **Invoice Date** | The document's date | Typed (FBDI: submission date if blank) | AP_INVOICES_ALL.INVOICE_DATE |
| **Terms Date** | Starts the payment-terms clock | Terms Date Basis | AP_INVOICES_ALL.TERMS_DATE |
| **Accounting Date** (GL date) | Which **period** the accounting hits | Accounting Date Basis (Invoice Options); line overrides header | AP_INVOICES_ALL.ACCOUNTING_DATE / LINES / DISTRIBUTIONS.ACCOUNTING_DATE |
| **Budget Date** | Which **budget period** the funds check consumes | Budget Date Basis; line overrides header | AP_INVOICES_ALL / LINES / DISTRIBUTIONS.BUDGET_DATE |
| **Conversion Date** | Which day's exchange rate | Accounting date by default | AP_INVOICES_ALL.EXCHANGE_DATE |
| **Invoice Received / Goods Received** | Feed the terms date and accounting date | Typed | AP_INVOICES_ALL.INVOICE_RECEIVED_DATE / GOODS_RECEIVED_DATE |
| **Due Date / Discount Date** | When to pay / pay early | Payment terms applied to terms date | AP_PAYMENT_SCHEDULES_ALL |

**Accounting date defaulting order (Oracle 26D import doc):** line → header → import parameter → Accounting Date Basis. With basis *Goods received or invoice date*, the goods received date is used if present, else the invoice date. With basis *Goods received or system date*, it's the goods received date if present, else the system date.

---

### 4.16 Requester

- **What:** The **employee who requested** the goods or services.
- **Why:** It is mainly an **approval routing attribute**. Oracle's import doc states the requester drives approval rules (e.g., route to the requester or the requester's manager hierarchy in the invoice approval workflow, BPM/AMX rules). It's also used for **non-PO invoice requests** from Supplier Portal (the requester approves them).
- **When / How:** For PO-matched invoices, approval often isn't needed (the PO was already approved), depending on rules. For **non-PO** invoices the requester is critical.
- **Stored in:** `AP_INVOICES_ALL.REQUESTER_ID` → person (HCM worker). Line-level requester: `AP_INVOICE_LINES_ALL.REQUESTER_ID`.
- **FBDI:** header `REQUESTER_ID`. Lines also accept `REQUESTER_FIRST_NAME / LAST_NAME / EMPLOYEE_NUM` to derive the ID. It must be an active employee.

---

### 4.17 Attachments  *(None +)*

- **What:** Files or URLs attached to the invoice (the scanned image, a contract, a delivery note).
- **Why:** **Audit evidence**. Invoice Options can enforce rules: *Prevent deletion of invoice attachments* (after approval or validation), and for Supplier Portal invoices, *Require attachment*.
- **FBDI:** The template supports **URL attachments only** (there's an attachment URL column). You can't embed files in the FBDI zip for invoices.
- **Stored in:** the common attachments framework, `FND_ATTACHED_DOCUMENTS` / `FND_DOCUMENTS` (entity name for AP invoices).

### 4.18 Note

- **What:** Collaborative notes (who said what, when). Different from Description: notes are *threaded comments* with author and timestamp, often used during holds resolution or approval queries.

---

## 5. Show More: the hidden header fields

Click **Show More** to reveal more header attributes, typically grouped by topic (labels can vary slightly by release and role). Know them by **purpose**:

### 5.1 General / dates

| Field | What & why | Table column / FBDI |
|---|---|---|
| **Invoice Received Date** | When AP physically or electronically received the invoice; can drive the terms date | INVOICE_RECEIVED_DATE |
| **Goods Received Date** | Can drive the terms date and accounting date | GOODS_RECEIVED_DATE |
| **Accounting Date** | Header GL date (default for lines) | ACCOUNTING_DATE / FBDI `GL_DATE` |
| **Budget Date** | Header budget date for budgetary control (lines can override) | BUDGET_DATE |
| **Document Category / Voucher Number** | Document sequencing: an internal gapless audit number. Category override allowed only if *Allow document category override* is set and sequencing is by Ledger or LE | DOC_CATEGORY_CODE, VOUCHER_NUM |
| **Discountable Amount** | Portion eligible for early-pay discount (tax and freight can be excluded by Invoice Options) | AMOUNT_APPLICABLE_TO_DISCOUNT |
| **Routing Attributes** | Extra attributes used by the approval and routing rules (often from IDR scanning) | ROUTING_ATTRIBUTE1-4 |
| **Unique Remittance Identifier / Check Digit** | A payment reference some countries require (e.g., structured references in Nordic and European banking) | — |

### 5.2 Payment

| Field | What & why |
|---|---|
| **Payment Method** | Check, EFT/electronic, wire… Defaults from supplier (payee) → site → Payments setup rules. Drives which **payment process profile** and format are used |
| **Pay Group** | Category used to **select** invoices in a payment run (e.g., *Employees*, *Utilities*, *Standard*). Default: supplier site → supplier → Invoice Options |
| **Payment Priority** | 1-99, used to select or sequence payments |
| **Remit-to Bank Account** | Which supplier bank account receives EFT payments |
| **Pay Alone** | Pay this invoice on **its own payment document** and don't group it with others (FBDI: `EXCLUSIVE_PAYMENT_FLAG`) |
| **Remit-to Supplier / Address** | **Third-party payments**: pay a *different* party (e.g., a factoring company) on behalf of this supplier. Overriding it on installments needs the *Allow remit-to supplier override* option |
| **Payment Reason / Comments, Settlement Priority, Bank Charge Bearer, Delivery Channel** | Bank and regulatory instructions passed through to the payment file |
| **Payment Currency** | Currency you pay in (cross-currency payments) |

> These are deep-dived in the **Payments** guide. For now, know that **AP decides *what* and *when*; Oracle Payments (IBY) decides *how***.

### 5.3 Accounting

| Field | What & why |
|---|---|
| **Liability Distribution** | The AP **liability (credit) account**. Defaults from the **supplier site assignment** (per BU), else Common Options. Stored in `ACCTS_PAY_CODE_COMBINATION_ID` |
| **Conversion Rate Type / Date / Rate** | For foreign-currency invoices (see 4.9) |

### 5.4 Tax

| Field | What & why |
|---|---|
| **Taxation Country** | Which country's tax rules apply (drives the tax regime in Fusion Tax / ZX) |
| **Document Fiscal Classification** | A tax driver for special document treatment in some countries |
| **First-Party Tax Registration Number / Taxpayer ID** | **Your** LE's registration used on this invoice (FBDI: FIRST_PARTY_REGISTRATION_NUM) |
| **Supplier Tax Registration Number** | The supplier's registration (FBDI: THIRD_PARTY_REGISTRATION_NUM) |
| **Tax Control Amount** | The tax amount printed on the supplier invoice. If calculated tax ≠ control amount, you get a **tax variance hold** (a tax-level control total) |
| **Withholding Tax Group** | Taxes withheld from the supplier and remitted to the authority (FBDI: AWT_GROUP_NAME; line-level wins) |

### 5.5 Additional Information

- **Descriptive Flexfields (DFFs):** customer-defined attributes (ATTRIBUTE_CATEGORY, ATTRIBUTE1-15 and numeric/date attributes). FBDI fills them through ATTRIBUTE columns.
- **Global DFFs (GDF):** country localizations (GLOBAL_ATTRIBUTE*). Some localizations **require** them, or the import rejects the invoice.

---

## 6. Lines region, field by field

### 6.1 The three layers: header → lines → distributions

```
AP_INVOICES_ALL           (1)  "what the supplier billed"
  └── AP_INVOICE_LINES_ALL       (n)  "what was billed": item, freight, misc, tax, prepay
         └── AP_INVOICE_DISTRIBUTIONS_ALL (n)  "how it's ACCOUNTED": account, amount, GL date, project, asset
  └── AP_PAYMENT_SCHEDULES_ALL  (n)  "when to PAY": installments
  └── AP_HOLDS_ALL              (n)  "why we can't pay / account yet"
```

> 💡 **Interview line:** "Lines describe the commercial content. Distributions carry the accounting. Validation is what generates distributions from lines (from the PO, distribution set, account defaults or allocations) and calculates tax lines. SLA then builds journal entries from the distributions."

### 6.2 The matching choice list: [Match Invoice Lines ▼] [➜]

- **What:** A choice list next to the *Lines* title with a **Go** arrow. The default action, **Match Invoice Lines**, opens a dialog that lists PO schedules, receipts or consumption advices (based on the PO schedule's match option and setup) that are available to bill.
- **What matching does:** it **creates invoice lines from PO schedules**, **creates distributions from PO distributions** (proration applies if a schedule has several distributions), and **updates billed quantity and amount** on the PO schedule and distributions.
- **What you can match to:**
  - **Purchase order** (schedule or distribution). The PO schedule's **match option = Order**.
  - **Receipt** (match option = Receipt). This avoids holds on partial shipments and reduces exchange-rate variance. It's critical when **periodic costing** is used.
  - **Receipt charges**: freight, tax or misc from another supplier (e.g., the carrier) matched to the goods receipt so the cost lands on the item (**landed cost**).
  - **Consumption advice**: for **consigned** inventory you pay for only when consumed.
- **Rules on the match dialog:** only POs and receipts with the **same legal entity** as the invoice appear. You enter **quantity** (quantity-based lines) or **amount** (amount-based or service lines), and optionally **unit price** and **final match**.
- **Final match:** tells Purchasing this is the **last** invoice for that schedule, which closes it for invoicing (requires *Allow final matching* in Invoice Options). It can't be undone easily.

### 6.3 The lines toolbar

| Control | Purpose |
|---|---|
| **View ▼** | Show/hide columns, reorder, freeze, query by example |
| **➕ (Add Row)** | Add a manual line (non-PO item, freight or misc) |
| **Other icons** (next to ➕) | Typically duplicate/edit row and similar row actions (hover to confirm the tooltip in your instance) |
| **✕ (Delete)** | Delete an **unsaved or unvalidated** line. After validation or accounting you **cancel** lines instead |
| **Detach** | Pop the table out full-screen; great for invoices with many lines |
| **Allocate ▼** | Spread **freight/misc** lines across item lines: **Allocate All Lines** (prorate across all item lines, less inclusive tax) or **Allocate Specific Lines** (choose lines and specify amounts or percentages). Tax is calculated first to find the allocable amount. Allocations can be edited until distributions are generated |
| **Cancel Line** | Reverses a line on a saved invoice (creates reversing distributions, keeps audit trail). Different from Delete |
| **Distributions** | Opens the **distributions** of the selected line: account, amount, GL date, project, asset, budgetary control |

**Allocation example (Oracle doc):** Items 75 + 25 USD, freight 10 USD → freight distributions 7.50 and 2.50 USD, charged to the same accounts as the item lines they follow.

### 6.4 Column-group links (they jump the table horizontally)

`Distribution | Budgetary Control | Reference | Tax | Purchase Order | Inventory | Asset | Project`

These are **not separate pages**. They scroll to groups of columns on the same lines table.

#### A. Core line columns

| Column | What / Why | Stored in · FBDI (AP_INVOICE_LINES_INTERFACE) |
|---|---|---|
| **Number** | Line number, unique within the invoice | LINE_NUMBER · `LINE_NUMBER` (duplicates reject the record) |
| **Type** | **Item**, **Freight**, **Miscellaneous** (manual types). **Tax** lines come from tax calculation or manual tax entry. **Prepay** lines appear when you apply prepayments | LINE_TYPE_LOOKUP_CODE · `LINE_TYPE_LOOKUP_CODE` (ITEM, TAX, MISCELLANEOUS, FREIGHT) |
| **Amount** | Line amount. For matched lines = quantity × unit price | AMOUNT · `AMOUNT` |
| **Description** | Line text (defaults from the PO item description when matched) | DESCRIPTION |

#### B. Distribution group — *how will this line be accounted?*

You give **one** of these, never several:

| Column | What / Why | Notes |
|---|---|---|
| **Distribution Set** | A template that splits a line by **percentages** across accounts (e.g., 60% Dept A, 40% Dept B). *Full* sets define the accounts and percentages; *skeleton* sets give accounts only and you fill amounts | **Not for PO-matched lines** (the import rejects a set on a matched line) · FBDI `DISTRIBUTION_SET_NAME` |
| **Distribution Combination** | The **GL account** (chart-of-accounts segments) to charge for a non-PO line. The magnifier icon opens the account segment picker | FBDI `DIST_CODE_CONCATENATED` (or DIST_CODE_COMBINATION_ID). Can also come from **Intelligent Defaulting** / **Transaction Account Definition** rules, or the IDR/Payables Agent defaulting setup |
| **Accounting Date** | Line GL date (overrides header) | Must be in an open/future period · `ACCOUNTING_DATE` |
| **Prorate Across All Item Lines** | Only for **freight/misc** lines: spreads that charge across all item lines (disabled for Item lines, as you see on line 1 in your screenshot) | FBDI `PRORATE_ACROSS_FLAG` = Y; with `LINE_GROUP_NUMBER` you prorate only across lines in the same group |

> **Distribution generation priority:** PO match → distribution set → distribution combination → allocation/proration → account defaulting rules. If nothing supplies an account, validation fails with an account-related hold, or no distributions are created.

#### C. Budgetary Control group  *(visible because Vision's University BU uses budgetary control)*

| Column | What / Why |
|---|---|
| **Budget Date** | Which **control budget period** this spend consumes. Defaults from the header, else the **Budget Date Basis** invoice option |
| **Status (Funds Status)** | Result of the funds check: *Not attempted* (no check run yet, as in your screenshot), *Passed*, *Reserved*, *Reserved-partial*, *Failed*, *Not applicable*… |

- **Why:** Public-sector and university customers **must not spend beyond budget**. Budgetary control checks the invoice amount against the control budget and **reserves funds** during **validation**. Insufficient funds or other errors place a funds hold (e.g., *Funds could not be reserved for invoice line*).
- **When does an invoice need budgetary control?** It depends on the case:
  - **PO-matched:** BC is enabled for the PO's **requisitioning BU** + the *Payables Invoicing* business function + transaction type *Matched Invoice*. (Usually the PO already **reserved** funds as an *obligation*. The invoice **liquidates** the obligation and records an *expenditure*.)
  - **Unmatched:** BC is enabled for the **invoice BU** + Payables Invoicing + the relevant transaction type.
- **Reserved-partial:** some distributions passed and others failed.
- **Common failure:** the budget date falls outside the control budget's date range (very common with **project** budgets).

#### D. Reference group
Line-level references such as **Requester**, external references, and other line identifiers used for approval routing and reporting.

#### E. Tax group — *tax drivers* for the tax engine (Fusion Tax / ZX)

| Column | Why |
|---|---|
| **Tax Classification** | Directly points to a tax rate code (shortcut for rules) |
| **Ship-to / Ship-from / Location of Final Discharge** | Place-of-supply rules (which jurisdiction taxes it) |
| **Product Type** (Goods/Services), **Product Category**, **Product Fiscal Classification**, **Intended Use**, **User-Defined Fiscal Classification**, **Transaction Business Category** | Inputs to tax determination rules |
| **Tax Control Amount / Assessable Value** | Control total from the paper document / the taxable base |

FBDI equivalents: `TAX_CLASSIFICATION_CODE`, `SHIP_TO_LOCATION_CODE`, `PRODUCT_TYPE`, `PRODUCT_CATEGORY`, `PRIMARY_INTENDED_USE`, `TRX_BUSINESS_CATEGORY`, `CONTROL_AMOUNT`, `ASSESSABLE_VALUE`, and for manual tax lines `TAX_REGIME_CODE`, `TAX`, `TAX_STATUS_CODE`, `TAX_JURISDICTION_CODE`, `TAX_RATE_CODE`, `TAX_RATE`.

#### F. Purchase Order group  *(populated on matched lines)*

| Column | Stored in |
|---|---|
| PO Number, Line, Schedule, Distribution | PO_HEADER_ID, PO_LINE_ID, PO_LINE_LOCATION_ID, PO_DISTRIBUTION_ID |
| Receipt Number / Line | RCV_TRANSACTION_ID |
| Consumption Advice | consumption advice references |
| Quantity, UOM, Unit Price | QUANTITY_INVOICED, UNIT_MEAS_LOOKUP_CODE, UNIT_PRICE |
| Final Match | FINAL_MATCH_FLAG |
| Match Type (e.g., price correction / quantity correction) | — |

FBDI: `PO_NUMBER`, `PO_LINE_NUMBER`, `PO_SHIPMENT_NUM`, `PO_DISTRIBUTION_NUM`, `RECEIPT_NUMBER`, `RECEIPT_LINE_NUMBER`, `QUANTITY_INVOICED`, `UNIT_PRICE`, `UNIT_OF_MEAS_LOOKUP_CODE`, `FINAL_MATCH_FLAG`, `PRICE_CORRECTION_FLAG` + `PRICE_CORRECT_INV_NUM`.
Shortcuts the import accepts to find the PO line: `INVENTORY_ITEM_ID`, `ITEM_DESCRIPTION`, `VENDOR_ITEM_NUM`, or `SHIP_TO_LOCATION_CODE` to find the schedule. Each must identify **exactly one** PO line or schedule.

#### G. Inventory group
Item number and description for item-based lines, which feed costing and landed cost (item-level freight absorption).

#### H. Asset group — *send this spend to Fixed Assets*

| Column | Why |
|---|---|
| **Track as Asset** | Sends the distribution to Assets via **Create Mass Additions**. It is auto-set when the account is an **asset clearing / CIP clearing** account of an asset category |
| **Asset Book, Asset Category** | Default book and category for the mass addition |
| **Manufacturer, Model, Serial Number, Warranty** | Asset details carried to FA |

FBDI: `ASSETS_TRACKING_FLAG`, `ASSET_BOOK_TYPE_CODE`, `ASSET_CATEGORY_ID`, `SERIAL_NUMBER`, `MANUFACTURER`, `MODEL_NUMBER`, `WARRANTY_NUMBER`.

#### I. Project group — *charge the cost to a project (PPM integration)*

| Column | Why |
|---|---|
| **Project, Task, Expenditure Item Date, Expenditure Type, Expenditure Organization** (plus Contract / Funding Source when grants are used) | The **PJC (project costing) attributes**. The **expense account can be derived** from them (via project account rules), and the cost flows to Project Costing |

FBDI: `PROJECT_ID / TASK_ID / EXPENDITURE_TYPE / EXPENDITURE_ITEM_DATE / EXPENDITURE_ORGANIZATION_ID` (in the template, the project columns appear by name/number).
> Note: Release **26A** added an opt-in feature, *Project Details Capture on Purchase Order Matched Invoices*. Check whether it's enabled in your Vision instance.

---

## 7. Taxes and Totals regions (below the lines)

### 7.1 Taxes
- Shows **summary tax lines** (per tax/rate) and **detail tax lines** (per invoice line).
- Tax is **calculated** by Fusion Tax (ZX) on **Calculate Tax** or **Validate** (and on allocation actions).
- Tax lines become **TAX** type invoice lines with their own distributions (recoverable vs non-recoverable portions).
- Tables: **`ZX_LINES`** (detail tax), `ZX_LINES_SUMMARY`, `ZX_REC_NREC_DIST` (recoverable/non-recoverable distributions). AP mirrors them as TAX lines in `AP_INVOICE_LINES_ALL` and distributions in `AP_INVOICE_DISTRIBUTIONS_ALL`.
- **Inclusive vs exclusive** tax: inclusive means the item amount already contains tax, and the engine carves it out.

### 7.2 Totals
Items, Freight, Miscellaneous, Tax, **Prepayments applied**, **Withholding**, **Total**, and the amounts paid/due. Use it to eyeball the **header amount = total** check before validating.

---

## 8. What happens after you click: Save, Validate, Approve, Account

### 8.1 Lifecycle and statuses

```
[Save] ─► Validation: Not validated
           │
[Validate] ─► generates distributions, calculates tax & withholding, checks matching
           │   tolerances, currency, periods, project data, budgetary control → applies/releases HOLDS
           ├─ holds? ─► Validation: Needs revalidation ─► fix / release ─► Validate again
           └─ clean  ─► Validation: Validated
                        │
[Approval] (if Invoice Options → Enable invoice approval) ─► Initiated → Approved / Rejected (Force approve if allowed)
                        │
[Account]  Create Accounting (SLA) ─► Draft / Final / Final Post ─► Transfer to GL ─► GL journal (posted)
                        │
[Pay]      Payment Process Request selects INSTALLMENTS (AP_PAYMENT_SCHEDULES_ALL) ─► Paid / Partially paid
```

**Invoice Options that change this flow** (BU level):
- **Enable invoice approval**: invoices can't be **paid** until approved.
- **Require validation before approval**: send for approval only after validation.
- **Accounting preference**: *Account regardless of approval status* / *Require accounting before approval* / *Require approval before accounting*.
- **Allow force approval**: managers can bypass the workflow.
- **Hold unmatched invoices**: places a *Matching Required* hold on invoices not matched to a PO or receipt. This can be set **per supplier** (Yes / No / Default from Payables options).
- **Recalculate invoice installments**: installments are recalculated during validation, e.g., using a later goods received date plus receipt acceptance days.

### 8.2 Validation in detail (Oracle 26D)

Validation is **required before an invoice can be paid or accounted**. Run it with the *Validate* action or the **Validate Payables Invoices** ESS process, using option **All** (everything not validated, including invoices with unreleased holds) or **New** (only distributions entered since the last run). It can be scheduled with **AutoIncrement** dates. During validation Fusion:

1. **Generates distributions** (defaults, distribution sets, overlays, freight/misc allocations)
2. **Calculates tax** and creates tax lines and distributions
3. **Calculates withholding** (and creates AWT invoices if the calculation point is *Invoice*)
4. **Checks matching** variances against **tolerances** (supplier tolerance templates first, else Invoice Options)
5. **Applies or releases holds**
6. Validates **project** data, **currency** (rates), and **period** status
7. Runs **budgetary control** (reserves funds or places funds holds)

### 8.3 Holds you must know

| Hold (typical name) | Cause | Fix |
|---|---|---|
| **Line Variance** | Header amount ≠ sum of lines | Correct the amount or lines, recalculate tax |
| **Distribution Variance** | Line amount ≠ sum of its distributions | Fix distributions (can trigger the *account coding workflow* if enabled) |
| **Matching Required** | Unmatched invoice where *Hold unmatched invoices* = Yes | Match to a PO or receipt, or release with a reason |
| **Qty Ord** | Billed qty > ordered qty (beyond tolerance) | PO change or invoice correction |
| **Qty Rec** | Billed qty > received qty (3-way) | Receive the goods, then revalidate (releases automatically) |
| **Qty Accepted** (4-way) | Billed > accepted qty | Inspect/accept |
| **Amt Ord / Amt Rec** | Amount-based equivalents | — |
| **Price** | Invoice unit price > PO price (beyond tolerance) | Price correction, PO update, or release |
| **No Rate** | Foreign currency, no exchange rate | Enter the rate or load daily rates, revalidate |
| **Dist Acct Invalid** | Account end-dated or not allowed | Fix the account |
| **Funds holds** (e.g., insufficient funds / funds reservation failed) | Budgetary control failure | Budget transfer or adjustment, correct budget date, revalidate |
| **Tax variance / tax calculation holds** | Tax control amount mismatch, tax errors | Fix tax drivers, recalculate |
| **Supplier / site holds** (*Hold all payments*, *Invoice amount limit*, *Hold unvalidated invoices*) | Supplier site setup | Release or change the setup |
| **Possible duplicate** | Duplicate invoice conditions | Investigate; cancel or release |

- **System holds** are released automatically when the condition is fixed and you **revalidate**. **Manual holds** (including *user-defined holds*, an opt-in feature since 24D) must be released by a user with a release reason.
- **Validation holds** block accounting and payment. A **scheduled payment hold** (on an installment, `AP_PAYMENT_SCHEDULES_ALL.HOLD_FLAG`) blocks only payment.
- Table: **`AP_HOLDS_ALL`** (HOLD_LOOKUP_CODE, HOLD_REASON, RELEASE_LOOKUP_CODE, RELEASE_REASON, HOLD_DATE). Lookups: `AP_HOLD_CODES`.

### 8.4 Accounting (SLA)

- Payables doesn't write GL journals directly. **Subledger Accounting (SLA / XLA)** creates entries from accounting **events**:
  - Event classes for invoices: **Invoices** (Validated, Adjusted, Canceled), **Credit Memos**, **Debit Memos**, **Prepayments**, **Prepayment Applications**.
- Tables: `XLA_TRANSACTION_ENTITIES` (ENTITY_CODE = 'AP_INVOICES', SOURCE_ID_INT_1 = INVOICE_ID) → `XLA_EVENTS` → `XLA_AE_HEADERS` → `XLA_AE_LINES` → `XLA_DISTRIBUTION_LINKS` (links back to `AP_INVOICE_DISTRIBUTIONS_ALL`) → GL (`GL_JE_HEADERS`, `GL_JE_LINES`, via `GL_IMPORT_REFERENCES`).
- Flags: `AP_INVOICE_DISTRIBUTIONS_ALL.ACCOUNTING_EVENT_ID`, `POSTED_FLAG`; `AP_INVOICES_ALL.APPROVAL_READY_FLAG`, `WFAPPROVAL_STATUS`, `PAYMENT_STATUS_FLAG`, `CANCELLED_DATE`.
- **Validation status** isn't a single column on the header. It's derived from the distributions' **`MATCH_STATUS_FLAG`** (e.g., A = validated, T = tested but not validated, N/null = never validated) plus `AP_HOLDS_ALL`. Reports often call the Payables status function used in the standard reports. (Confirm the function name your team uses in BIP queries.)

---

## 9. Reading your own screenshot: what AESH_891 is telling you

| Observation | What it means |
|---|---|
| **BU and Supplier are greyed out** | You entered **Identifying PO UN331974** first, so they were **derived from the PO** and locked |
| **Supplier Site = Dell Univ US** and **LE = University US Legal Entity** | Pay site with an assignment to the PO's bill-to BU; LE from the PO's sold-to LE |
| **Payment Terms = Net 30**, **Terms Date = Invoice Date (11/12/2026)** | Terms came from the PO or site. The Terms Date Basis is most likely *Invoice*, so due date = 12-Dec-2026 (11/12 + 30 days) |
| **Budget Date and Funds Status = "Not attempted"** | The University BU in Vision runs **budgetary control**. No funds check has run yet. It will run at **validation** |
| **4 Item lines with no amounts or accounts**, typed manually | ⚠️ These are **unmatched** item lines. For a PO-backed invoice you should normally **use Match Invoice Lines ➜** so the lines get PO references, quantities, prices and **PO distributions (accounts)**. Manual item lines with no amount or account will fail validation, and if *Hold unmatched invoices* applies, they'll trigger **Matching Required**. Delete the empty rows and use the match action instead |
| **Header Amount 243.00** | After matching, the sum of lines + tax must equal 243.00, or you get a **Line Variance** hold |

**Suggested hands-on exercise (do it in Vision):**
1. Delete the empty lines → choose **Match Invoice Lines → Go** → select a schedule of UN331974 → enter quantity → OK.
2. Check the **Purchase Order** column group to see the references. Open **Distributions** to see the account copied from the PO.
3. **Invoice Actions → Calculate Tax**, then compare **Totals** with 243.00.
4. **Invoice Actions → Validate**. Note the validation status, holds and funds status.
5. Try a deliberate error: change the header amount to 250 → validate → see the **Line Variance** hold → fix → revalidate.
6. **Invoice Actions → Account in Draft → View Accounting** to see Dr Accrual/Expense, Cr Liability.
7. Run the SQL in Section 10 in BIP to see what you created.

---

## 10. Behind the scenes: tables and sample SQL

### 10.1 Table map

| Area | Table | Key columns |
|---|---|---|
| Invoice header | **AP_INVOICES_ALL** | INVOICE_ID, INVOICE_NUM, VENDOR_ID, VENDOR_SITE_ID, ORG_ID, LEGAL_ENTITY_ID, INVOICE_TYPE_LOOKUP_CODE, INVOICE_AMOUNT, INVOICE_CURRENCY_CODE, INVOICE_DATE, TERMS_ID, TERMS_DATE, ACCOUNTING_DATE, SOURCE, BATCH_ID, PAYMENT_STATUS_FLAG, WFAPPROVAL_STATUS, CANCELLED_DATE, SET_OF_BOOKS_ID |
| Lines | **AP_INVOICE_LINES_ALL** | INVOICE_ID, LINE_NUMBER, LINE_TYPE_LOOKUP_CODE, AMOUNT, PO_HEADER_ID, PO_LINE_LOCATION_ID, RCV_TRANSACTION_ID, QUANTITY_INVOICED, UNIT_PRICE, BUDGET_DATE |
| Distributions | **AP_INVOICE_DISTRIBUTIONS_ALL** | INVOICE_DISTRIBUTION_ID, INVOICE_ID, INVOICE_LINE_NUMBER, DISTRIBUTION_LINE_NUMBER, DIST_CODE_COMBINATION_ID, AMOUNT, ACCOUNTING_DATE, MATCH_STATUS_FLAG, POSTED_FLAG, ACCOUNTING_EVENT_ID, PO_DISTRIBUTION_ID |
| Installments | **AP_PAYMENT_SCHEDULES_ALL** | INVOICE_ID, PAYMENT_NUM, DUE_DATE, GROSS_AMOUNT, AMOUNT_REMAINING, PAYMENT_STATUS_FLAG, HOLD_FLAG |
| Holds | **AP_HOLDS_ALL** | INVOICE_ID, LINE_LOCATION_ID, HOLD_LOOKUP_CODE, RELEASE_LOOKUP_CODE |
| Invoice groups | AP_BATCHES_ALL | BATCH_ID, BATCH_NAME |
| Terms | AP_TERMS_B / AP_TERMS_TL / AP_TERMS_LINES | TERM_ID, NAME, DUE_DAYS |
| Supplier | POZ_SUPPLIERS (+ HZ_PARTIES), POZ_SUPPLIER_SITES_ALL_M, POZ_SITE_ASSIGNMENTS_ALL_M | VENDOR_ID, SEGMENT1, VENDOR_SITE_ID, VENDOR_SITE_CODE |
| BU / LE / Ledger | FUN_ALL_BUSINESS_UNITS_V, XLE_ENTITY_PROFILES, GL_LEDGERS | BU_ID, BU_NAME, LEGAL_ENTITY_ID, LEDGER_ID |
| Accounts | GL_CODE_COMBINATIONS | CODE_COMBINATION_ID, SEGMENT1..n |
| PO side | PO_HEADERS_ALL, PO_LINES_ALL, PO_LINE_LOCATIONS_ALL, PO_DISTRIBUTIONS_ALL | PO_HEADER_ID, QUANTITY_BILLED, AMOUNT_BILLED, MATCH_OPTION, RECEIPT_REQUIRED_FLAG, INSPECTION_REQUIRED_FLAG |
| Receipts | RCV_SHIPMENT_HEADERS / LINES, RCV_TRANSACTIONS | RECEIPT_NUM, TRANSACTION_ID |
| Tax | ZX_LINES, ZX_LINES_SUMMARY, ZX_REC_NREC_DIST | TRX_ID = INVOICE_ID, APPLICATION_ID = 200 |
| Accounting | XLA_TRANSACTION_ENTITIES, XLA_EVENTS, XLA_AE_HEADERS, XLA_AE_LINES, XLA_DISTRIBUTION_LINKS | APPLICATION_ID = 200 (Payables) |
| FBDI interface | AP_INVOICES_INTERFACE, AP_INVOICE_LINES_INTERFACE, AP_INTERFACE_REJECTIONS | INVOICE_ID, LOAD_REQUEST_ID, STATUS, REJECT_LOOKUP_CODE |

> **Matching from 2-way to 3-way/4-way in tables:** `PO_LINE_LOCATIONS_ALL.RECEIPT_REQUIRED_FLAG` (Y → 3-way) and `INSPECTION_REQUIRED_FLAG` (Y → 4-way). `MATCH_OPTION` = 'P' (Order) or 'R' (Receipt).

### 10.2 Sample SQL (BIP-style; adjust names to your instance)

**Invoice header with supplier, site, BU, LE, terms**

```sql
SELECT aia.invoice_id,
       aia.invoice_num,
       aia.invoice_type_lookup_code,
       aia.invoice_amount,
       aia.invoice_currency_code,
       aia.invoice_date,
       aia.terms_date,
       hp.party_name          supplier_name,
       ps.segment1            supplier_number,
       pssm.vendor_site_code  supplier_site,
       bu.bu_name             business_unit,
       xep.name               legal_entity,
       att.name               payment_terms,
       aia.source
FROM   ap_invoices_all            aia
JOIN   poz_suppliers              ps   ON ps.vendor_id       = aia.vendor_id
JOIN   hz_parties                 hp   ON hp.party_id        = ps.party_id
JOIN   poz_supplier_sites_all_m   pssm ON pssm.vendor_site_id = aia.vendor_site_id
JOIN   fun_all_business_units_v   bu   ON bu.bu_id           = aia.org_id
LEFT JOIN xle_entity_profiles     xep  ON xep.legal_entity_id = aia.legal_entity_id
LEFT JOIN ap_terms_tl             att  ON att.term_id        = aia.terms_id
                                      AND att.language       = USERENV('LANG')
WHERE  aia.invoice_num = 'AESH_891';
```

**Lines → distributions → account, with PO reference**

```sql
SELECT aila.line_number,
       aila.line_type_lookup_code,
       aila.amount                 line_amount,
       pha.segment1                po_number,
       aida.distribution_line_number,
       aida.amount                 dist_amount,
       aida.accounting_date,
       aida.match_status_flag,     -- A = validated
       aida.posted_flag,
       gcc.segment1||'-'||gcc.segment2||'-'||gcc.segment3 account   -- extend to your COA
FROM   ap_invoices_all              aia
JOIN   ap_invoice_lines_all         aila ON aila.invoice_id = aia.invoice_id
LEFT JOIN ap_invoice_distributions_all aida ON aida.invoice_id = aila.invoice_id
                                          AND aida.invoice_line_number = aila.line_number
LEFT JOIN po_headers_all            pha  ON pha.po_header_id = aila.po_header_id
LEFT JOIN gl_code_combinations      gcc  ON gcc.code_combination_id = aida.dist_code_combination_id
WHERE  aia.invoice_num = 'AESH_891'
ORDER  BY aila.line_number, aida.distribution_line_number;
```

**Installments and open holds**

```sql
SELECT apsa.payment_num, apsa.due_date, apsa.gross_amount,
       apsa.amount_remaining, apsa.payment_status_flag, apsa.hold_flag
FROM   ap_payment_schedules_all apsa
WHERE  apsa.invoice_id = :p_invoice_id;

SELECT aha.hold_lookup_code, aha.hold_reason, aha.hold_date,
       aha.release_lookup_code, aha.release_reason
FROM   ap_holds_all aha
WHERE  aha.invoice_id = :p_invoice_id
AND    aha.release_lookup_code IS NULL;          -- still open
```

**Accounting created for the invoice**

```sql
SELECT xah.event_type_code, xah.accounting_date, xah.gl_transfer_status_code,
       xal.accounting_class_code, xal.entered_dr, xal.entered_cr, xal.code_combination_id
FROM   xla_transaction_entities xte
JOIN   xla_ae_headers xah ON xah.entity_id = xte.entity_id
                         AND xah.application_id = xte.application_id
JOIN   xla_ae_lines   xal ON xal.ae_header_id = xah.ae_header_id
                         AND xal.application_id = xah.application_id
WHERE  xte.application_id  = 200
AND    xte.entity_code     = 'AP_INVOICES'
AND    xte.source_id_int_1 = :p_invoice_id;
```

---

## 11. Bridge to FBDI: UI field → interface column → base column

**FBDI object:** *Payables Standard Invoice Import* (template workbook with sheets for invoice headers and lines).
**Flow:** fill template → macro *Generate CSV File* (zip) → **Load Interface File for Import** (Import Payables Invoices as the process) → data lands in **AP_INVOICES_INTERFACE / AP_INVOICE_LINES_INTERFACE** → **Import Payables Invoices** (parameters: BU, Ledger, **Source**, Import Set, **Invoice Group**, Hold/Hold Reason, Accounting Date, Purge, Summarize Report) → base tables → **Validate**. Fix errors with the **Correct Import Errors** spreadsheet or reload. Rejections: **AP_INTERFACE_REJECTIONS** and the import report.

### 11.1 Header mapping

| UI field | FBDI column (AP_INVOICES_INTERFACE) | Base column (AP_INVOICES_ALL) | Import behavior to remember |
|---|---|---|---|
| (link key) | INVOICE_ID | — | Only links header to lines in the file |
| Business Unit | OPERATING_UNIT / ORG_ID | ORG_ID | Blank → user's BU; mismatch → reject |
| Source | SOURCE | SOURCE | Must be a valid source (e.g., External); the import runs **by source** |
| Number | INVOICE_NUM | INVOICE_NUM | Duplicate per supplier → reject |
| Amount | INVOICE_AMOUNT | INVOICE_AMOUNT | Sign must match type; decimals per currency |
| Currency | INVOICE_CURRENCY_CODE | INVOICE_CURRENCY_CODE | Blank → from supplier site |
| Type | INVOICE_TYPE_LOOKUP_CODE | INVOICE_TYPE_LOOKUP_CODE | STANDARD / CREDIT; blank → by amount sign |
| Date | INVOICE_DATE | INVOICE_DATE | Blank → submission date |
| Identifying PO | PO_NUMBER | (derivation) | Can derive supplier/site/terms |
| Supplier / Number | VENDOR_NAME / VENDOR_NUM / VENDOR_ID | VENDOR_ID | One of supplier, site or PO is required |
| Supplier Site | VENDOR_SITE_CODE / VENDOR_SITE_ID | VENDOR_SITE_ID | Must be an active pay site, else reject |
| Legal Entity | LEGAL_ENTITY_NAME / LEGAL_ENTITY_ID | LEGAL_ENTITY_ID | Required for PO-matched invoices |
| Description | DESCRIPTION | DESCRIPTION | — |
| Payment Terms | TERMS_NAME / TERMS_ID | TERMS_ID | Header → PO → matched POs → site → invoice options |
| Terms Date | TERMS_DATE | TERMS_DATE | Blank → Terms Date Basis |
| Invoice/Goods Received Date | INVOICE_RECEIVED_DATE / GOODS_RECEIVED_DATE | same | Used by date bases |
| Accounting Date | GL_DATE | ACCOUNTING_DATE | Line → header → parameter → basis |
| Requester | REQUESTER_ID (and name/number variants) | REQUESTER_ID | Active employee |
| Conversion | EXCHANGE_RATE_TYPE / EXCHANGE_DATE / EXCHANGE_RATE | same | *User* type requires a rate |
| Pay Group | PAY_GROUP_LOOKUP_CODE | PAY_GROUP_LOOKUP_CODE | Site → supplier → invoice options |
| Payment Method | PAYMENT_METHOD_CODE (template) | (Payments) | Payee/site defaults |
| Liability Distribution | ACCTS_PAY_CODE_COMBINATION_ID / concatenated | ACCTS_PAY_CODE_COMBINATION_ID | Blank → site assignment |
| Pay Alone | EXCLUSIVE_PAYMENT_FLAG | EXCLUSIVE_PAYMENT_FLAG | — |
| Budget Date | BUDGET_DATE | BUDGET_DATE | Line wins; else Budget Date Basis |
| Document Category / Voucher | DOC_CATEGORY_CODE / VOUCHER_NUM | same | Needs active sequence |
| Withholding Tax Group | AWT_GROUP_NAME | AWT_GROUP_ID | Line-level wins |
| Remit-to | REMIT_TO_SUPPLIER_NAME / REMIT_TO_ADDRESS_NAME | AP_PAYMENT_SCHEDULES_ALL | Needs a third-party relationship |
| Prepayment application | PREPAY_NUM / PREPAY_APPLY_AMOUNT / PREPAY_GL_DATE | (prepay lines) | Apply an existing paid prepayment |
| Tax registrations | FIRST_PARTY_REGISTRATION_NUM / THIRD_PARTY_REGISTRATION_NUM | *_REGISTRATION_ID | — |
| Calculate tax | CALC_TAX_DURING_IMPORT_FLAG / ADD_TAX_TO_INV_AMT_FLAG (template columns) | — | Calculate tax at import / add tax to the invoice amount |
| DFF / GDF | ATTRIBUTE_CATEGORY, ATTRIBUTE1-15 / GLOBAL_ATTRIBUTE* | same | Must match the flexfield structure |
| Attachments | Attachment URL columns | FND attachments | **URLs only** |
| Invoice Group | *(import parameter)* | BATCH_ID | — |

> ⚠️ Tax-flag columns and some payment columns appear in the FBDI **template** but not in the interface-table doc page that was checked. Always verify against the template version for your release (26D).

### 11.2 Line mapping

| UI field | FBDI column (AP_INVOICE_LINES_INTERFACE) | Behavior |
|---|---|---|
| Number | LINE_NUMBER | Duplicate → reject |
| Type | LINE_TYPE_LOOKUP_CODE | ITEM, FREIGHT, MISCELLANEOUS, TAX |
| Amount | AMOUNT | = QUANTITY_INVOICED × UNIT_PRICE if matched |
| Description | DESCRIPTION | PO item description if blank and matched |
| Distribution Set | DISTRIBUTION_SET_NAME | Not with PO match, proration or an account |
| Distribution Combination | DIST_CODE_CONCATENATED | Must be valid in the ledger's COA |
| Accounting Date | ACCOUNTING_DATE | Open/future period |
| Prorate Across All Item Lines | PRORATE_ACROSS_FLAG (+ LINE_GROUP_NUMBER) | Only on non-item lines |
| Budget Date | BUDGET_DATE | Overrides header |
| PO references | PO_NUMBER, PO_LINE_NUMBER, PO_SHIPMENT_NUM, PO_DISTRIBUTION_NUM, RELEASE_NUM | Must resolve to exactly one line/schedule; the PO overrides the supplier |
| Receipt references | RECEIPT_NUMBER, RECEIPT_LINE_NUMBER | Schedule match option must be Receipt |
| Quantity / Price / UOM | QUANTITY_INVOICED, UNIT_PRICE, UNIT_OF_MEAS_LOOKUP_CODE | Qty = amount ÷ price if blank |
| Final Match | FINAL_MATCH_FLAG | Ignored for receipt matches |
| Price correction | PRICE_CORRECTION_FLAG, PRICE_CORRECT_INV_NUM | Corrects price without changing billed qty |
| Tax drivers & manual tax | TAX_CLASSIFICATION_CODE, PRODUCT_TYPE, …, TAX_REGIME_CODE, TAX, TAX_RATE_CODE … | — |
| Asset | ASSETS_TRACKING_FLAG, ASSET_BOOK_TYPE_CODE, ASSET_CATEGORY_ID … | Auto-Y if the account is an asset clearing account |
| Project | project, task, expenditure type/org/date | Validated against Projects |
| 1099 | TYPE_1099, INCOME_TAX_REGION | Supplier must be federally reportable |
| Requester | REQUESTER_EMPLOYEE_NUM / names / ID | Active employee |

---

## 12. Interview questions: basic → tricky → scenario

### 12.1 Fundamentals

1. **Header vs lines vs distributions?** Header = the document (who, how much, when to pay). Lines = what was billed (item, freight, misc, tax, prepay). Distributions = accounting (account, amount, GL date, project, asset). Installments live separately in AP_PAYMENT_SCHEDULES_ALL.
2. **Which BU does a PO-matched invoice belong to?** The PO's **bill-to BU**.
3. **Name the invoice types in Fusion.** Standard, Prepayment, Credit memo, Debit memo, Withholding tax, Interest, Standard invoice request, Credit memo invoice request, Payment request.
4. **What does validation do?** It generates distributions, calculates tax and withholding, checks matching tolerances, currency, periods and project data, runs budgetary control, and applies or releases holds. It is required before payment and accounting.
5. **What's an invoice group?** A batch label for invoices. It's mandatory if *Require invoice grouping* is on. It's stored through AP_BATCHES_ALL, and FBDI sets it as an import parameter.
6. **Where are installments and due dates?** AP_PAYMENT_SCHEDULES_ALL, generated from payment terms applied to the terms date.
7. **2-way vs 3-way vs 4-way?** PO / + receipt / + inspection acceptance. Controlled at the PO schedule (receipt-required and inspection-required flags).
8. **Match option Order vs Receipt?** Set on the PO schedule. It decides whether the invoice matches to the PO schedule or to receipts.

### 12.2 Tricky (the "20-year veteran" ones)

9. **"Identifying PO populates the supplier. So does it create lines?"** No. It defaults header attributes and filters the match. Lines are created only when you match (or explicitly reference PO lines in FBDI).
10. **"Cancel button vs Cancel Invoice?"** The button discards unsaved edits. *Cancel Invoice* sets the amount to zero, reverses distributions, creates a *cancelled* accounting event, and releases PO billed quantities.
11. **"Delete vs cancel a line?"** Delete only before validation or accounting. After that you cancel, which creates reversals and keeps history.
12. **"Why does the PO site LOV not show the supplier site?"** It isn't a pay site, there's no site assignment to the PO's bill-to BU, or the site or assignment is inactive.
13. **"Can the invoice supplier site differ from the PO supplier site?"** Yes. The PO site may be purchasing-only. The invoice can use another **pay** site assigned to the bill-to BU.
14. **"Invoice date vs terms date vs accounting date vs budget date?"** See the cheat sheet in 4.15. Emphasize *document / payment clock / period / budget period*.
15. **"Payment terms defaulting hierarchy at import?"** Header → header PO → matched line POs (if one set of terms) → supplier site → invoice options. Conflicting sources cause a **reject**.
16. **"Accounting date hierarchy at import?"** Line → header → import parameter → Accounting Date Basis.
17. **"Why can't I create a prepayment through FBDI?"** The standard invoice FBDI doesn't support prepayment creation, but you **can apply** an existing paid prepayment (PREPAY_NUM / PREPAY_APPLY_AMOUNT).
18. **"What's INVOICE_ID in the FBDI header sheet?"** A linking key between header and line rows in the file. The PK in the interface is INVOICE_ID + LOAD_REQUEST_ID. It is not the final AP invoice ID.
19. **"Distribution set on a PO-matched line?"** Not allowed. The import rejects it, because PO-matched lines take accounts from the PO distributions.
20. **"Line Variance vs Distribution Variance hold?"** Line variance: header ≠ Σ lines. Distribution variance: a line ≠ Σ its distributions.
21. **"Why does an invoice need budgetary control?"** Matched: BC enabled for the PO's **requisitioning BU** + Payables invoicing function + Matched Invoice type. Unmatched: BC enabled for the **invoice BU** + function + type.
22. **"Funds status Reserved-partial?"** Some distributions passed and others failed, at line or header level.
23. **"Which holds release automatically?"** System holds (e.g., Qty Rec, Price, No Rate, Line Variance) release on revalidation once the condition is fixed. Manual and user-defined holds need a user release.
24. **"How is validation status stored?"** It's derived from the distributions' MATCH_STATUS_FLAG plus open holds. It isn't one header column.
25. **"Who decides the liability account?"** The supplier site assignment (per BU), else common options. It's stored in ACCTS_PAY_CODE_COMBINATION_ID.
26. **"Why ORG_ID in Fusion?"** Legacy multi-org naming. ORG_ID = BU_ID.
27. **"How does a receipt match reduce exchange variance?"** The receipt is closer in time to the invoice than the PO is, so the rate difference is smaller.
28. **"Freight from a carrier for goods from another supplier?"** Match the carrier's invoice to the **receipt charges** of the goods receipt. The freight becomes part of the item cost (landed cost), and the PO billed quantities don't change.
29. **"Final match: what and why?"** It closes the PO schedule for further invoicing. It requires *Allow final matching*. It's used when the supplier won't bill again.
30. **"Price correction?"** A matched invoice that adjusts the **unit price** of earlier billed quantities without changing quantity billed. FBDI: PRICE_CORRECTION_FLAG + PRICE_CORRECT_INV_NUM.

### 12.3 Scenario questions (answer out loud)

31. *"An FBDI load put 500 invoices into the wrong BU. What happened, and how do you prevent it?"* OPERATING_UNIT was blank, so the import defaulted the BU from the submitting user's data access. Populate OPERATING_UNIT, restrict the integration user's data access, and validate counts per BU after import.
32. *"Invoices imported but never got paid."* Check validation status and holds (AP_HOLDS_ALL), approval status (WFAPPROVAL_STATUS), installments (AP_PAYMENT_SCHEDULES_ALL: due date, hold flag, amount remaining), pay group and payment method vs the PPR selection criteria, and supplier *Hold all payments*.
33. *"A supplier sent the same invoice twice with 'INV-10' and 'INV10'."* The system sees two different numbers. Controls: the duplicate invoice hold option, fuzzy duplicate reports, approval rules. Cancel the duplicate. If it's already paid, void or refund (payments guide).
34. *"The invoice is fully validated, but the GL doesn't show it."* Accounting not created (run Create Accounting), created in draft, or not transferred/posted. Trace XLA_AE_HEADERS.GL_TRANSFER_STATUS_CODE → GL_IMPORT_REFERENCES → GL_JE_HEADERS.
35. *"3-way-matched invoice stuck on Qty Rec hold."* Goods not received in Receiving yet. Receive them, then revalidate (the hold releases automatically). Or adjust the tolerance if the business allows it.

---

## 13. Topics you might be missing (cover these next)

These are often asked and directly related to invoice entry:

- [ ] **Credit memos & debit memos:** matching to the original invoice or PO, and how they net in payments
- [ ] **Prepayments:** create → pay → apply/unapply; temporary vs permanent; inclusive vs exclusive; *Settlement days*
- [ ] **Invoice tolerances:** quantity vs amount templates, price %, quantity %, max ship amount
- [ ] **Invoice approval workflow:** BPM/AMX rules, requester-based routing, force approval
- [ ] **Holds deep dive:** user-defined holds (opt-in since 24D), hold release reasons, holds on installments
- [ ] **Installments:** edit installments, recalculation, discounts (pay date basis *Discount* vs *Due*)
- [ ] **Withholding tax & 1099:** AWT groups, calculation point (invoice vs payment), TYPE_1099 / INCOME_TAX_REGION
- [ ] **Recurring invoices** and **Create Invoice from Spreadsheet (ADFdi)**: a different path than FBDI
- [ ] **Invoice capture:** IDR and the newer **Payables Agent** (26A/26B, AI ingestion)
- [ ] **Self-service invoices** (Supplier Portal) and their invoice options
- [ ] **Multi-period accounting** (not supported with accrue-at-receipt PO matches)
- [ ] **Intercompany invoices** and **third-party payments**
- [ ] **REST alternative** to FBDI: the `/invoices` REST resource, and when to prefer it (small, real-time volumes)
- [ ] **FBDI deep dive (next guide):** template sheets, CSV generation, UCM account (`fin/payables/import`), ESS job chain, `AP_INTERFACE_REJECTIONS` reject codes, Correct Import Errors, purge, ImportBulkData via OIC with callback

---

## 14. Sources

Oracle Fusion Cloud Financials documentation (26D where available):

- Invoice Open Interface Table AP_INVOICES_INTERFACE (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/fappp/invoice-open-interface-table-ap-invoices-interface.html
- Invoice Open Interface Table AP_INVOICE_LINES_INTERFACE (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/fappp/invoice-open-interface-table-ap-invoice-lines-interface.html
- Matching Invoice Lines (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/fappp/matching-invoice-lines.html
- Invoice Types (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/fappp/invoice-types.html
- Guidelines for Invoice Options (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/faipp/guidelines-for-invoice-options.html
- How Invoices Are Validated (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/fappp/how-invoices-are-validated.html
- Freight and Miscellaneous Charge Allocations (26D): https://docs.oracle.com/en/cloud/saas/financials/26d/fappp/freight-and-miscellaneous-charge-allocations.html
- Payment Terms (26B): https://docs.oracle.com/en/cloud/saas/financials/26b/fappp/payment-terms.html
- How Payables Standard Invoice Import Data Is Processed (25B): https://docs.oracle.com/en/cloud/saas/financials/25b/fappp/how-payables-standard-invoice-import-data-is-processed.html
- Select Supplier Site Based on Purchase Order (24C): https://docs.oracle.com/en/cloud/saas/financials/24c/fappp/how-you-select-supplier-site-based-on-purchase-order.html
- Considerations for Purchase Order Creation (BU roles): https://docs.oracle.com/en/cloud/saas/procurement/24d/oaprc/considerations-for-purchase-order-creation.html
- Why does this invoice have budgetary control actions? (23D): https://docs.oracle.com/en/cloud/saas/financials/23d/fappp/why-does-this-invoice-have-budgetary-control-actions.html
- Funds status partially reserved (25C): https://docs.oracle.com/en/cloud/saas/financials/25c/fappp/what-does-it-mean-when-an-invoice-has-a-funds-status-of.html
- How Invoices and Payments Are Accounted (25D): https://docs.oracle.com/en/cloud/saas/financials/25d/fappp/how-invoices-and-payments-are-accounted.html
- Payables Agent (26B readiness): https://docs.oracle.com/en/cloud/saas/readiness/erp/26b/fins26b/26B-fin-wn-f43769.htm

> **Verification note:** Table and column names in Sections 8–11 follow Oracle's interface documentation and the standard Fusion data model. Some UI labels (toolbar icon tooltips, Show More groupings) and the exact FBDI template column set can differ slightly by release and role. Confirm them on your 26D Vision instance and in the 26D FBDI template before quoting them verbatim in an interview.