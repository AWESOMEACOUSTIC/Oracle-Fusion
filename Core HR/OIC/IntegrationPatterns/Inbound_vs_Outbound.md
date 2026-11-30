# Inbound vs Outbound Interfaces

---

## 1. The idea in one minute

Think of **Oracle Fusion as your house**.

- **Inbound** = things coming **into** the house: groceries, parcels, new furniture.
  → Data coming **into Fusion**: new hires, supplier invoices, journals, bank statements.
- **Outbound** = things going **out of** the house: letters you post, rubbish collection.
  → Data going **out of Fusion**: payroll vendor files, payment files to the bank, new-hire info to Active Directory.

**The golden rule:** "inbound" and "outbound" are always said **from Fusion's point of view** (the system you are implementing). ADP sending a file *out* is still an **inbound** interface for your Fusion project.

---

## 2. Why Oracle Cloud needs inbound and outbound interfaces

Fusion **never runs alone**. Even after go-live, the company still has:
- **Legacy systems** whose data must be migrated in (conversion)
- **Banks** (statements in, payment files out)
- **Vendors** (payroll, benefits carriers, invoice scanning)
- **Other SaaS apps** (Salesforce, Okta, LMS, Kronos)
- **Government / tax portals** (statutory reports out)

Fusion is the **system of record** for HR and Finance, but it has to **receive** data it doesn't create and **share** data others need. Interfaces are those pipes.

---

## 3. The Fusion toolbox: which tool for which direction

### 3.1 Inbound tools (data INTO Fusion)

| Tool | Pillar | Volume | Typical use |
|---|---|---|---|
| **HDL (HCM Data Loader)** | HCM | Bulk | Workers, assignments, element entries, absences (`.dat` files, zipped, uploaded to UCM) |
| **HSDL (HCM Spreadsheet Data Loader)** | HCM | Small/medium | Business users loading from a spreadsheet |
| **FBDI (File-Based Data Import)** | ERP | Bulk | AP invoices, GL journals, AR invoices, suppliers, assets (CSV templates → zip → import job) |
| **ADFdi spreadsheets** | ERP | Small/medium | Users entering journals/invoices from Excel |
| **REST APIs (POST / PATCH)** | Both | Single records, real time | Create a worker, update an absence, create one invoice |
| **SOAP services** | Both | Varies | `loadAndImportData`, ERP Integration Service, HCM Data Loader service |

### 3.2 Outbound tools (data OUT of Fusion)

| Tool | Pillar | Style | Typical use |
|---|---|---|---|
| **BI Publisher (BIP) reports** | Both | Bulk, scheduled or on demand | Custom SQL data model → CSV/XML/fixed-length file for a vendor or bank |
| **HCM Extracts** | HCM | Bulk, scheduled | Payroll vendor files, benefits feeds, full or delta worker data |
| **Atom feeds** | HCM | Change events (polled) | New hire, termination, assignment change → downstream systems |
| **Business events** | ERP / SCM | Real-time push | Invoice approved, supplier created, PO approved |
| **REST APIs (GET)** | Both | Small queries, real time | Look up one worker, check invoice status |
| **BICC (BI Cloud Connector)** | Both | Very large, warehouse-style | Bulk extracts for data warehouses |

> 💡 Quick memory hook: **"HDL & FBDI bring it IN. BIP, Extracts, Atom & Events send it OUT. REST goes both ways."**

---

## 4. What a typical interface looks like end to end

### 4.1 Inbound pattern: AP invoices via FBDI (ERP, P2P)

```
OCR tool drops CSV on SFTP
        │
        ▼
OIC (scheduled) ── read file (FTP adapter / Stage File)
        │
        ▼
Transform → AP Invoice FBDI format (ApInvoicesInterface.csv + lines)
        │
        ▼
Zip → ERP adapter "Import Bulk Data" (uploads to UCM + runs import jobs)
        │                                       returns request ID (sync)
        ▼
Fusion runs Load Interface File → Import Payables Invoices (async)
        │
        ▼
Callback integration ◀── Fusion callback event
        │
        ▼
Read status + error report → email success/rejected rows to AP team
```

### 4.2 Inbound pattern: new hires via HDL (HCM)

```
Recruiting tool → CSV on SFTP → OIC reads & maps → Worker.dat (METADATA + MERGE lines)
→ zip → HCM adapter uploads to UCM & submits HDL → poll status (While + Wait)
→ read errors → notify HR
```

### 4.3 Outbound pattern: payroll vendor file (HCM)

```
HCM Extract scheduled in Fusion (or triggered)  ──▶  output ready
        │
        ▼
OIC (scheduled) picks up extract output (HCM adapter "Extract Bulk Data")
        │
        ▼
Transform to vendor layout → PGP encrypt → SFTP to vendor → notify
```

### 4.4 Outbound pattern: event-driven (ERP)

```
Invoice approved in Fusion → ERP business event → OIC (ERP adapter trigger)
→ map → call treasury / 3rd-party REST API
```

---

## 5. Conversion vs Interface (often confused, often asked)

| | **Conversion** | **Interface** |
|---|---|---|
| When | **One-time** (or a few mock runs) before go-live | **Recurring**, forever after go-live |
| Direction | Almost always **inbound** | Inbound **or** outbound |
| Purpose | Migrate legacy data into Fusion (open invoices, employee history, suppliers) | Keep Fusion and other systems in sync day to day |
| Tools | FBDI, HDL (bulk) | FBDI, HDL, REST, BIP, extracts, events, Atom |
| Example | Load 10 years of employee history at go-live | Daily new hires from the recruiting tool |

---

## 6. Mapping to real Oracle Fusion business requirements

### 6.1 Fusion HCM

| Requirement | Direction | Tool / pattern |
|---|---|---|
| Load **new hires** from an external recruiting system (ATS) | **Inbound** | HDL (bulk) or HCM REST (one at a time) |
| Load **time cards** from Kronos / a badge system | **Inbound** | HDL or REST |
| Load **bonus / allowance** element entries from a commission system | **Inbound** | HDL (ElementEntry.dat) |
| Migrate **10 years of employee history** at go-live | **Inbound (conversion)** | HDL |
| Send **employee & pay data** to the payroll vendor (ADP) every pay cycle | **Outbound** | HCM Extract → OIC → PGP → SFTP |
| **New hire / termination** → create or disable account in Active Directory / Okta | **Outbound** | Atom feed (polled by scheduled OIC) → REST |
| **Benefits enrolment** file to the insurance carrier | **Outbound** | HCM Extract → carrier format |
| **Headcount** to the finance data warehouse | **Outbound** | BIP / BICC |

### 6.2 Fusion ERP: Procure-to-Pay (P2P)

| Requirement | Direction | Tool / pattern |
|---|---|---|
| **Supplier invoices** from OCR / Coupa | **Inbound** | FBDI (AP invoice import) + callback |
| **Supplier master** from the legacy system at go-live | **Inbound (conversion)** | FBDI (supplier import) |
| **Bank statements** into Cash Management | **Inbound** | Bank statement import |
| **Payment file** to the bank after the payment run | **Outbound** | BIP payment format template → OIC → bank SFTP |
| **Approved invoice** → external treasury platform in real time | **Outbound** | ERP business event → OIC → REST |
| **Supplier master** → procurement portal | **Outbound** | Business event or BIP |

### 6.3 Fusion ERP: Order-to-Cash (O2C)

| Requirement | Direction | Tool / pattern |
|---|---|---|
| **AR invoices** from an external billing system | **Inbound** | FBDI (AutoInvoice) |
| **Customers** from Salesforce | **Inbound** | REST or FBDI (bulk) |
| **Customer receipts** from the bank lockbox file | **Inbound** | Lockbox import |
| **Invoices / payment status** back to Salesforce | **Outbound** | BIP report or REST GET → OIC → Salesforce |
| **Customer statements** to a customer portal | **Outbound** | BIP |

### 6.4 General Ledger
| Requirement | Direction | Tool |
|---|---|---|
| **Journals** from a legacy or sub-ledger system | **Inbound** | FBDI (Journal Import) |
| **Trial balance** to a consolidation tool | **Outbound** | BIP / BICC |

### 6.5 Bidirectional interfaces (both ways)
Many business flows are **two interfaces back to back**:
- **P2P:** invoice **inbound** from OCR → payment status **outbound** back to the supplier portal.
- **O2C:** customer **inbound** from Salesforce → invoice/balance **outbound** back to Salesforce.
- **HCM:** worker **outbound** to Okta → Okta username/email **inbound** back to Fusion (REST PATCH on the worker).

---

## 7. A second trap: OIC's "trigger/invoke" vs Fusion's "inbound/outbound"

These are **two different points of view**:

| Term | Point of view | Meaning |
|---|---|---|
| **Inbound / Outbound** | **Fusion's** | Is data going into Fusion or out of it? |
| **Trigger / Invoke** | **OIC's** | Is this connection *starting* the integration (trigger) or being *called by* it (invoke)? |

Example: an **outbound** BIP report interface often starts with a **scheduled** integration where OIC **invokes** Fusion to run the report. The data flows **out** of Fusion, yet Fusion is on the **invoke** side. Don't mix the two vocabularies in an interview.

---

## 8. Key points to remember

1. **Always describe direction from Fusion's point of view.** Name both systems: "inbound from ADP into Fusion HCM".
2. **Inbound bulk:** HDL (HCM), FBDI (ERP). **Inbound real time:** REST POST/PATCH.
3. **Outbound bulk:** HCM Extracts, BIP, BICC. **Outbound change events:** Atom feeds (HCM), business events (ERP). **Outbound queries:** REST GET.
4. Inbound bulk loads go through **UCM** (files uploaded) and **ESS jobs** (processing), then you **poll** (HDL) or wait for a **callback** (FBDI).
5. **Conversion = one-time migration (inbound); interface = recurring (either direction).**
6. **Load order matters inbound:** reference data first (suppliers before invoices, departments/jobs before workers).
7. **A "Succeeded" job can still have rejected rows.** Always read the error report.
8. Outbound files usually contain **PII or bank data** → **PGP encrypt** and use SFTP.
9. Outbound **delta** interfaces (only changes since last run) use a **schedule parameter / last-run date**, updated **only after a successful run**.
10. **Trigger/invoke** is OIC's vocabulary; **inbound/outbound** is Fusion's. Keep them separate.

---

## 9. Edge cases (where things go wrong)

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | **Direction confusion** ("the ADP outbound") | Team builds the wrong thing or misreads the design doc | Always say "into Fusion" / "out of Fusion" and name both systems |
| 2 | **Job "Succeeded" but rows missing** | FBDI/HDL job completes with **some rows rejected** | Read the error/log report; for FBDI, check interface/rejection tables via the import report; notify with row-level details |
| 3 | **Partial load** (9,950 of 10,000 loaded) | Re-running the whole file can **duplicate** the 9,950 | Reprocess only failed rows; use natural keys (Invoice Number + Supplier, Source System Owner/ID in HDL) so reloads are safe |
| 4 | **Wrong load order** | Invoice for a supplier that doesn't exist yet → rejected | Sequence loads: suppliers → sites → invoices; departments → jobs → workers |
| 5 | **Outbound delta misses changes** | Last-run date updated even though the run failed → next run skips records | Update the schedule parameter **only after success** |
| 6 | **Future-dated changes in HCM** | A hire dated next month doesn't appear in today's Atom feed (by default changes appear once effective) | Agree with the downstream team when they need the data (on effective date vs on entry) |
| 7 | **Outbound file is empty** | Is it "no data today" or "the integration user can't see the data"? | Check **data security roles** of the integration user; agree with the vendor whether to send an empty file or nothing |
| 8 | **Date & number formats** | Inbound load fails on `01-12-2026` vs `2026/12/01` | Format in the mapper to what the template expects (HDL/FBDI commonly use `YYYY/MM/DD`) |
| 9 | **Huge outbound report** | Online BIP report runs too long and times out | Schedule the BIP report, use bursting, or switch to HCM Extract / BICC for volume |
| 10 | **Unencrypted PII leaves the company** | Compliance breach | PGP-encrypt every outbound file with personal or bank data |
| 11 | **Same record inbound from two sources** | Two systems update the same worker field and overwrite each other | Define **one system of record per field** in the design |
| 12 | **Fusion quarterly update** changes a template column | Inbound FBDI loads start failing | Retest interfaces every quarter; keep templates versioned |

---

## 10. Scenario-based interview Q&A

**Q1. What is an inbound and an outbound interface, and why does Oracle Cloud need them? Give one HCM and one ERP example of each.**
> Inbound interfaces bring data into Oracle Fusion; outbound interfaces send Fusion data out to other systems. Fusion never runs alone: legacy systems, banks, vendors and other SaaS apps still need to exchange data with it.
> - **HCM inbound:** new hires from the recruiting system loaded via HDL.
> - **HCM outbound:** a worker extract sent to the payroll vendor every pay cycle.
> - **ERP inbound:** supplier invoices from an OCR tool loaded via AP FBDI.
> - **ERP outbound:** a payment file generated by BI Publisher and sent to the bank.

**Q2. Which tools would you use for bulk inbound in HCM vs ERP?**
> HCM: HCM Data Loader (HDL), with `.dat` files zipped and uploaded to UCM, then the HDL import-and-load job. ERP: FBDI, using CSV templates zipped and imported via the ERP adapter's "Import Bulk Data" action with a callback. For single real-time records in either pillar: REST APIs.

**Q3. The client wants a daily file of new hires and terminations sent to their payroll vendor. Design it.**
> It's an outbound, scheduled, delta interface. Two options:
> 1. An **HCM Extract** with change-only logic, scheduled in Fusion; a scheduled OIC integration picks up the output using the HCM adapter's Extract Bulk Data option.
> 2. Poll the **New Hire and Termination Atom feeds** from a scheduled OIC integration.
> Then: transform to the vendor's layout, PGP-encrypt, SFTP to the vendor, mark Person Number as the business identifier, update the last-run parameter only after success, and email a run summary or errors. I'd choose the extract for a structured payroll file and Atom feeds for event-style provisioning.

**Q4. We have 50,000 open AP invoices in the legacy system at go-live. How do you load them?**
> That's a **conversion** (one-time inbound). Load suppliers and supplier sites first, then use the AP Invoice FBDI template: transform legacy data to the template, zip, import through the ERP adapter with callback, and reconcile counts and amounts against the legacy system. Run mock conversions in test first and fix rejections before the production load.

**Q5. What's the difference between a conversion and an interface?**
> A conversion is a one-time migration of legacy data into Fusion at go-live (almost always inbound, bulk, FBDI/HDL). An interface is a recurring data exchange that runs after go-live, in either direction.

**Q6. The FBDI import job shows "Succeeded" but the AP team says 200 invoices are missing. What do you check?**
> "Succeeded" only means the job ran, not that every row loaded. I'd check the import job's output and log, the rejection details for the interface records (e.g. invalid supplier site, closed period, duplicate invoice number, bad date format), and my callback integration's error-report handling. Then I'd fix the data at the source, reload only the rejected rows, and make sure the callback emails rejected rows next time.

**Q7. The OCR tool sends an invoice for a supplier that doesn't exist in Fusion yet. What happens and how should the design handle it?**
> The invoice row will be rejected in the import. The design should handle load order: suppliers (and sites) must exist first. Options: a supplier sync interface that runs before the invoice load; a validation step in OIC (look up the supplier via REST, route unknown suppliers to an exceptions file or email); and clear error notifications to the AP team.

**Q8. Is an Atom feed inbound or outbound? What about an ERP business event?**
> Both are **outbound**: they carry changes out of Fusion to other systems. Atom feeds are pulled (OIC polls them on a schedule); business events are pushed (Fusion publishes them and the ERP adapter trigger receives them).

**Q9. How do you build an outbound delta (only changes since last run)?**
> Store the last successful run timestamp in a schedule parameter. Each run, query or extract changes after that timestamp, process them, and update the parameter only at the end of a successful run. If the run fails, the next run picks up the same changes again, so the downstream load should be idempotent.

**Q10. An outbound interface sent an empty file, but HR insists there were changes. What's your first suspicion?**
> Data security: the integration user's data roles may not cover those business units, legal employers or departments, so the extract or report legitimately returns nothing for that user. I'd run the same extract or report as the integration user, compare it with a privileged user, and then check the delta logic (wrong last-run date, timezone shift, future-dated records).

**Q11. In OIC, the outbound BIP interface uses an "invoke" connection to Fusion. Isn't invoke "outbound"?**
> Different points of view. Trigger/invoke is OIC's vocabulary: who starts the integration and who is called. Inbound/outbound is Fusion's: which way the data moves. In a BIP outbound interface, OIC invokes Fusion to run the report, and the data flows out of Fusion, so it's an outbound interface built with an invoke connection.

**Q12. Re-running an inbound load created duplicate invoices. How do you prevent that?**
> Make it idempotent: check whether the invoice (Invoice Number + Supplier) already exists before including it, reprocess only rejected rows, and track processed files (move or rename them after success so the same file isn't picked up twice). Fusion's duplicate invoice-number validation also helps, but don't rely on it alone. For HDL, use stable source keys (SourceSystemOwner/SourceSystemId) so MERGE updates instead of creating new records.

---

## 11. Quick revision cheat sheet

```
DIRECTION = from FUSION's point of view (name both systems)
INBOUND  (into Fusion):  HDL / HSDL (HCM) · FBDI / ADFdi (ERP) · REST POST/PATCH · SOAP
OUTBOUND (out of Fusion): HCM Extracts · BIP · BICC · Atom feeds (HCM) · Business events (ERP) · REST GET
Bulk inbound flow: file → transform → zip → UCM → ESS job → poll (HDL) / callback (FBDI) → read errors
CONVERSION = one-time, go-live, inbound | INTERFACE = recurring, either direction
Load order: reference data first (suppliers → invoices, depts/jobs → workers)
"Succeeded" ≠ all rows loaded → read error report
Delta: last-run date updated ONLY after success
Trigger/Invoke = OIC's view | Inbound/Outbound = Fusion's view
```

---

## 12. Hands-on practice (45 minutes)

1. **Classify your landscape.** Make a table of 10 interfaces for an imaginary client (use the examples above). For each: source → target, inbound or outbound, real time or bulk, Fusion tool, OIC pattern (scheduled / app-driven / event).
2. **Explore the templates.** Download the **AP Invoice FBDI template** and look at the `.dat` structure of **Worker** in the HDL documentation. Note the mandatory columns and the date format they expect.
3. **Read the adapter options.** Create (or open) an **Oracle HCM Cloud** connection and step through the invoke wizard: find the HDL import option and the Extract Bulk Data option. Do the same with the **Oracle ERP Cloud** adapter: find "Import Bulk Data" and the callback / business events on the trigger side.
4. **Interview drill.** Answer **Q1** out loud in under 90 seconds with the four examples (HCM in/out, ERP in/out). This exact question is in your roadmap's interview angle for this topic.