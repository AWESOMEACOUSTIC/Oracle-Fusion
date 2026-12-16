# AP Invoice Load (FBDI) using OIC: Understanding and Interview Prep Guide

> **Integration:** `Jagannath Load AP Invoices` (Integration 1 of the FBDI pattern)
> **How to use this guide:** Read Part 0 until the story clicks. Everything after it is detail attached to the same story, in the same format as your ESS guide.

---

## Table of Contents

0. [The whole thing in plain English (read this first)](#0-the-whole-thing-in-plain-english)
1. [FBDI fundamentals](#1-fbdi-fundamentals)
2. [The three files FBDI needs](#2-the-three-files-fbdi-needs)
3. [What happens inside Fusion after you hand over the zip](#3-what-happens-inside-fusion)
4. [Big-picture sequence diagram](#4-big-picture-sequence-diagram)
5. [Your integration, step by step](#5-your-integration-step-by-step)
6. [End-to-end runtime trace with example payloads](#6-end-to-end-runtime-trace)
7. [Things to check and fix in your build](#7-things-to-check-and-fix-in-your-build)
8. [Production hardening](#8-production-hardening)
9. [What Integration 2 (callback) will do](#9-what-integration-2-will-do)
10. [FBDI vs HDL vs ESS export: connecting your trainings](#10-connecting-your-trainings)
11. [Situational and scenario questions with model answers](#11-situational-and-scenario-questions)
12. [Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

---

## 0. The whole thing in plain English

### The "sending forms to a government office" analogy 📮

Your ESS integration was about **getting a file out** of Fusion. This one is the opposite: **sending data into** Fusion.

Imagine you need to submit a batch of applications to a government office:

1. You fill a **summary form**: one row per application (the **invoice header file**).
2. You fill a **detail form**: every item of every application. Each row carries the **application's reference number**, so the office can match details to the right summary (the **invoice lines file**, linked by **INVOICE_ID**).
3. You write a **covering letter**: *"Dear Payables Office, please process these with procedure X, for Business Unit India, source Y, batch Z"* (the **.properties file**).
4. You put all three papers into **one envelope** (the **zip**).
5. You keep a **photocopy** of the envelope for yourself (the **notification email** with the zip attached).
6. You hand the envelope to a **courier** (the **ERP Cloud adapter: Import Bulk Data**). The courier:
   - drops it in the office's **inbox** (uploads to **UCM**),
   - a clerk **copies the forms into the register** (the **Load Interface File for Import** job fills the **interface tables**),
   - an officer **checks and approves** each application, and **rejects** the bad ones (the **Import Payables Invoices** job creates real invoices or records **rejections**).
7. The courier gives you a **receipt number** straight away (the **request ID**). The **result letter** comes later (the **callback**, handled by **Integration 2**).

Map that onto your build:

| Government office | Your OIC build |
|---|---|
| Someone gives you the application details | REST trigger `POST /ap/invoice` with an `invoices` list |
| Office-specific info (which office, which batch) | **Assign** reads Business Unit, Import Set and Source from a **lookup** |
| Summary form | **Stage File** writes `ApInvoicesInterface.csv` |
| Detail form, filled application by application | **For-each** invoice → write `ApInvoiceLinesInterface.csv` (**append**) |
| Reference number on every page | **`vInvoiceId`** counter, the same ID on header and lines |
| Covering letter | **Stage File** writes `APInvoice.properties` |
| Envelope | **Stage File: Zip Files** → `Jagan_APInv.zip` |
| Photocopy for yourself | **Notification** with the zip attached |
| Courier | **Invoke `startFBDI`**: ERP Cloud adapter → **Import Bulk Data** |
| Receipt number | Response mapped back to the caller |
| Result letter later | **Callback** → Integration 2 |

> 💡 **The single most important idea:** FBDI is **file-based**. OIC's job in this integration is to **build the exact files Fusion expects, zip them, and hand them over**. Fusion then **loads** them into interface tables and **imports** them into real AP tables in the **background**. That's why, as in ESS, the **result comes later** through a callback.

### In one paragraph (your interview pitch)

> "This integration loads AP invoices into Oracle Fusion using **FBDI**. It exposes a **REST POST** endpoint that receives a list of invoices with their lines. It reads environment-specific parameters, like **Business Unit, Import Set and Source**, from a **lookup** keyed by the integration's identifier. Using **Stage File**, it writes the two FBDI CSV files, **`ApInvoicesInterface.csv`** for headers and **`ApInvoiceLinesInterface.csv`** for lines. A **for-each** loop appends each invoice's lines, and a running **`vInvoiceId`** links lines to their header. It also writes a **`.properties`** file that tells ERP **which import job to run and with what parameters**. It then **zips** the three files, emails the zip for reference, and calls the **ERP Cloud adapter's Import Bulk Data** operation. That uploads the zip to **UCM**, runs **Load Interface File for Import** to fill the **AP interface tables**, and then runs **Import Payables Invoices** to create the invoices. The final status comes back asynchronously through a **callback**, which a second integration handles."

---

## 1. FBDI fundamentals

### 1.1 What is FBDI?

**FBDI = File-Based Data Import.** It is Oracle Fusion ERP's standard way to **load data in bulk** from outside: invoices, journals, suppliers, receipts and so on.

**Why it exists:** Creating 5,000 invoices one at a time through REST would be slow and would hit API limits. FBDI takes **one zip of CSV files**, loads all rows at once into **interface (staging) tables**, then **validates and imports** them with a background ESS job.

### 1.2 The two-stage idea (very important)

```
CSV files ──(Load Interface File for Import)──► INTERFACE tables ──(Import job)──► BASE tables
                                                   (staging)                       (real data)
```

| Stage | Job | Tables (AP example) | What happens |
|---|---|---|---|
| **1. Load** | *Load Interface File for Import* | `AP_INVOICES_INTERFACE`, `AP_INVOICE_LINES_INTERFACE` | CSV rows are copied into the staging tables. No business validation yet. |
| **2. Import** | *Import Payables Invoices* | `AP_INVOICES_ALL`, `AP_INVOICE_LINES_ALL` (plus distributions) | Each row is validated (supplier, BU, amounts, accounts…). Good rows become real invoices. Bad rows are **rejected** and recorded in `AP_INTERFACE_REJECTIONS`. |

> **Interview line:** "FBDI is a two-step process. First the CSVs are loaded into interface tables. Then the import job validates them and moves the valid records into the base tables. Rejected records stay in the interface with rejection reasons."

### 1.3 Key terms

| Term | Meaning | Your example |
|---|---|---|
| **FBDI template** | Oracle's Excel template per object. Its macro generates the CSV files and the zip. | *Payables Standard Invoice Import* template |
| **Interface CSV** | The exact CSV file the load job expects, with a **fixed file name** and **fixed column order** | `ApInvoicesInterface.csv`, `ApInvoiceLinesInterface.csv` |
| **INVOICE_ID** | The key that **links** a header row to its line rows (it isn't the invoice number) | `101`, `102`, … from `vInvoiceId` |
| **Business Unit** | AP invoices belong to a BU | From the lookup (`India Business Unit`) |
| **Source** | Where the invoices came from. It must be a valid Payables source. | From the lookup |
| **Import Set** | A batch label, so the import job processes **only this batch** | From the lookup |
| **UCM** | Universal Content Management, Fusion's file store where the zip is uploaded | AP import account (`fin$/payables$/import$`) |
| **Request ID** | ID of the ESS job run that was started | Returned after Import Bulk Data |

### 1.4 How does OIC know the right format?

You don't guess the format. You take it from Oracle's **FBDI template** for the object. The template's instructions tab and columns define:
- the **file names** (`ApInvoicesInterface.csv`, `ApInvoiceLinesInterface.csv`),
- the **column order** (Invoice ID, Business Unit, Source, Invoice Number, Amount, Invoice Date, Supplier…),
- the **date format** (**`YYYY/MM/DD`**), which is why your `vCurrDate` uses `[Y0001]/[M01]/[D01]`.

Your sample files `APInv.txt` and `APInvLine.txt` were built from those template columns, so the Stage File actions write CSVs **in the same shape the load job expects**.

---

## 2. The three files FBDI needs

| File | What it contains | Written by | Why it matters |
|---|---|---|---|
| **`ApInvoicesInterface.csv`** | **One row per invoice** (header): Invoice ID, BU, Source, Invoice Number, Amount, Date, Supplier, Site, Currency, Import Set… | `writeInvFile` (once, before the loop) | Becomes `AP_INVOICES_INTERFACE` |
| **`ApInvoiceLinesInterface.csv`** | **One row per invoice line**: Invoice ID, Line Number, Line Type, Amount, Description… | `writeInvLineFile` (inside the loop, **append**) | Becomes `AP_INVOICE_LINES_INTERFACE` |
| **`APInvoice.properties`** | **One line** describing **which ESS import job to run** and its **parameters** | `writePropsFile` | Tells ERP what to do with the CSVs |

### 2.1 The file names are not optional

The **Load Interface File for Import** job recognises each CSV **by its name** and maps it to the right interface table using a control file. If you name it `ApInvoices.csv` or `apinvoicesinterface.csv`, the load won't map it. Your names match the template exactly.

### 2.2 The properties file explained

Your properties schema columns are: `jobPath, jobName, zipFilePrefix, arg1, arg2, …`. That matches Oracle's properties-file format:

```text
<job package path>,<job definition name>,<zip file prefix>,<param1>,<param2>,...,<paramN>
```

Illustrative example (check the real job's parameter order in your instance):

```text
/oracle/apps/ess/financials/payables/invoices/transactions,APXIIMPT,Jagan_APInv,<Business Unit>,<Ledger>,<Source>,<Import Set>,...
```

| Piece | Meaning |
|---|---|
| `jobPath` + `jobName` | Which ESS job imports the data. For AP, that's **Import Payables Invoices** (`APXIIMPT`). |
| `zipFilePrefix` | A prefix ERP uses to identify the uploaded data file |
| `arg1…argN` | The import job's **parameters, in exact positional order**: Business Unit, Source, Import Set and so on |

> 🔗 **The link to your ESS learning:** just like `parameterList` in `exportBulkData`, these arguments are **positional**. Put Source where Business Unit should be, and the job fails or processes the wrong data. Order matters, again.

**Where do the values come from?** `vBusinessUnit`, `vSource` and `vImportSet` (from the lookup) are mapped into `arg…` columns in the `writePropsFile` map. That's how values held **outside the code** reach the import job.

---

## 3. What happens inside Fusion

When `startFBDI` calls **Import Bulk Data**, the ERP Cloud adapter (which uses `ErpIntegrationService.importBulkData` underneath) sets off this chain:

```
1. Upload       Jagan_APInv.zip ──► UCM (AP import account, e.g. fin$/payables$/import$)
2. Load         ESS: "Load Interface File for Import"
                   reads ApInvoicesInterface.csv     → AP_INVOICES_INTERFACE
                   reads ApInvoiceLinesInterface.csv → AP_INVOICE_LINES_INTERFACE
3. Import       ESS: "Import Payables Invoices"  (parameters from the .properties file)
                   valid rows   → AP_INVOICES_ALL / AP_INVOICE_LINES_ALL
                   invalid rows → stay in interface + AP_INTERFACE_REJECTIONS
4. Notify       Callback / ERP Integration Inbound Event (with request IDs and status)
                   → picked up by Integration 2
```

You can watch steps 2 and 3 in Fusion under **Scheduled Processes**, the same place you saw your ESS job.

> 🔁 **Mirror of ESS:** ESS export used `exportBulkData` and the **ERP Integration *Outbound* Event**. FBDI import uses `importBulkData` and the **ERP Integration *Inbound* Event**. Same pattern, opposite direction.

---

## 4. Big-picture sequence diagram

```mermaid
sequenceDiagram
    participant C as Caller
    participant I1 as OIC Integration 1<br/>(Jagannath Load AP Invoices)
    participant L as OIC Lookup
    participant V as OIC VFS (/home, /output)
    participant M as Mailbox
    participant F as Fusion ERP (UCM + ESS)
    participant I2 as OIC Integration 2<br/>(Callback)

    C->>I1: POST /ap/invoice { invoices: [...] }
    I1->>L: lookupValue → Business Unit, Import Set, Source
    I1->>V: write ApInvoicesInterface.csv (all headers)
    loop for each invoice
        I1->>I1: vInvoiceId = vInvoiceId + 1
        I1->>V: append lines → ApInvoiceLinesInterface.csv
    end
    I1->>V: write APInvoice.properties
    I1->>V: zip /home → /output/Jagan_APInv.zip
    I1->>M: email zip (reference copy)
    I1->>F: Import Bulk Data (zip)
    F-->>I1: request ID (immediately)
    I1-->>C: response (request ID / status)
    Note over F: Upload to UCM → Load Interface File for Import<br/>→ Import Payables Invoices
    F->>I2: Callback / Inbound event (status, request IDs)
    Note over I2: Check status, download logs/rejections,<br/>notify success or failure
```

---

## 5. Your integration, step by step

### Step 1: REST trigger `apInvoice`: `POST /ap/invoice`

| Setting | Value | Why |
|---|---|---|
| Relative URI | `/ap/invoice` | Resource-style name for "AP invoices" |
| Verb | **POST** | It **creates** data in Fusion (a side effect). Correct REST usage, and better than the GET you used in ESS. ✅ |
| Request payload | ✅ configured | Carries the `invoices` list (each invoice with its lines) |
| Response | ✅ configured | Returns the outcome (request ID / status) to the caller |

The request is wrapped as `execute/request-wrapper/invoices`, and `invoices` **repeats**. That's what the for-each loops over later.

### Step 2: Assign `Assignments1`: set up variables

| Variable | Value | Why |
|---|---|---|
| `vBusinessUnit` | `lookupValue('Jagannath_Parameter_Values', 'Integration_ID', identifier, 'Parameter1', 'India Business Unit')` | BU for the invoices and the import job. Default: `India Business Unit`. |
| `vImportSet` | `lookupValue(…, 'Parameter2', '')` | Batch label for the import job |
| `vSource` | `lookupValue(…, 'Parameter3', '')` | Payables source |
| `vWorkDir` | `'/home'` | One folder for all the FBDI files |
| `vInvoiceId` | `'100'` | Starting value for the header–line link key |
| `vCurrDate` | `format-dateTime(current-dateTime(), '[Y0001]/[M01]/[D01]')` | Today in **FBDI's date format `YYYY/MM/DD`** |

**How the lookup works here:**

```
lookupValue( lookup name,                 'Jagannath_Parameter_Values'
             source column,               'Integration_ID'
             source value,                identifier   ← this integration's own identifier ($self metadata)
             target column,               'Parameter1' / 'Parameter2' / 'Parameter3'
             default if not found )       'India Business Unit' / '' / ''
```

So the lookup is a **parameter table for many integrations**:

| Integration_ID | Parameter1 | Parameter2 | Parameter3 |
|---|---|---|---|
| JAGANNATH_LOAD_AP_INVOICES | India Business Unit | JAGAN_IMPORT_SET | EXTERNAL_SOURCE |
| (another integration) | … | … | … |

**Why this design is good:** Business Unit, Source and Import Set **differ between DEV, TEST and PROD**. Keeping them in a lookup means you change a **lookup row**, not the integration. This is the "externalise configuration" idea from the lookups lesson.

**Why `vWorkDir` is a variable:** all three Write actions and the Zip action use the same folder. If you ever change it, you change one place.

### Step 3: Map `writeInvFile` → Stage File `writeInvFile` (header CSV)

| Setting | Value | Why |
|---|---|---|
| Operation | **Write File** | Create the header CSV |
| File name | `'ApInvoicesInterface.csv'` | **Exact FBDI file name** |
| Directory | `vWorkDir` (`/home`) | Same folder as the other files |
| Append | ❌ | Written **once** with **all** invoices, so there's nothing to append |
| Schema | Sample delimited document **`APInv.txt`** | Gives the structure (columns) of the CSV |
| Record / Recordset | `rec` / `recSet` | In the mapper, `recSet` holds many `rec`s: **one `rec` = one CSV row** |
| Delimiter | Comma | CSV |
| Character set | UTF8 | Handles special characters in supplier names and descriptions |
| Optionally enclosed by | `"` | A value containing a comma (`"Steel rods, 10mm"`) is wrapped in quotes so it **doesn't split into two columns** |

**What the map does:** for each invoice in the request, it creates one `rec` with Invoice ID, BU (`vBusinessUnit`), Source (`vSource`), Import Set (`vImportSet`), invoice number, amount, date, supplier details and so on. All headers are written in **one shot**.

> 🔑 The header's **Invoice ID must equal** the ID the loop later puts on that invoice's lines (101, 102, …). See section 7, check #1.

### Step 4: For-each `ForEach1`: loop over invoices

| Setting | Value |
|---|---|
| Repeating element | `/execute/request-wrapper/invoices` |
| Current element | `currInvoice` |

**Why a loop for lines but not for headers?** Lines are **nested inside each invoice**, and every line row must carry **its parent invoice's ID**. Looping invoice by invoice lets you attach the current `vInvoiceId` to that invoice's lines.

#### 4a. Assign `Assignments2`: `vInvoiceId = $vInvoiceId + 1`

- It runs **first** in each iteration, so invoice 1 → **101**, invoice 2 → **102**, and so on.
- `vInvoiceId` was declared **outside the loop** (Step 2), so its value **carries over** between iterations, the same idea as `vOutputFileRef` in ESS.

#### 4b. Map `writeInvLineFile` → Stage File `writeInvLineFile` (lines CSV)

| Setting | Value | Why |
|---|---|---|
| Operation | Write File | |
| File name | `'ApInvoiceLinesInterface.csv'` | **Exact FBDI file name** |
| Directory | `vWorkDir` | |
| **Append** | ✅ | Each iteration **adds** the current invoice's lines to the **same** file. Without append, every iteration would **overwrite** the file, leaving only the last invoice's lines. |
| Schema | `APInvLine.txt`, `rec`/`recSet`, comma, UTF8, `"` | Same idea as the header |

**What the map does:** for each line of `currInvoice`, it writes one `rec` with **Invoice ID = `vInvoiceId`**, line number, line type (for example `ITEM`), amount, description and so on.

### Step 5: Map `writePropsFile` → Stage File `writePropsFile` (properties file)

| Setting | Value |
|---|---|
| Operation | Write File |
| File name | `'APInvoice.properties'` |
| Directory | `vWorkDir` |
| Append | ❌ |
| Schema | `props.txt`, columns `jobPath, jobName, zipFilePrefix, arg1, arg2, …`, comma, UTF8 |

**What the map does:** writes **one row**: the import job path and name, the zip prefix, then the job parameters in order. `vBusinessUnit`, `vSource` and `vImportSet` go into their argument positions, and constants like `'N'` fill the others.

**Why a `.properties` file?** Without it, ERP wouldn't know **which** import job to run or **with what parameters**. It's the "covering letter" in the envelope.

### Step 6: Stage File `zipFiles`: Zip

| Setting | Value | Why |
|---|---|---|
| Operation | **Zip Files** | FBDI expects **one zip** |
| File name | `'Jagan_APInv.zip'` | The zip's name |
| Directory to zip | `vWorkDir` (`/home`) | **Everything in `/home`** goes into the zip: the 2 CSVs + the properties file |
| Output directory | `'/output'` | A **different** folder, so the zip isn't created **inside the folder being zipped** |

> 💡 **Why the folder matters:** Zip Files zips the **whole directory**. Keep `/home` clean, holding only the three FBDI files. The VFS is **per instance**, so another run's files never mix with yours.

### Step 7: Notification `Notification1`

| Field | Value |
|---|---|
| From | `no_reply@cognizant.com` |
| Subject | `AP Invoice Load File` |
| Body | "Hi, Please find the file attached. Thanks, Oracle Fusion Team" |
| Attachment | `$zipFiles/…/ZipResponse/…/ICSFile/FileReference`, the zip |

**Why it's useful in training:** you can **open the zip from the email** and confirm the CSVs and properties file look right (columns, dates, IDs, no header rows) **before** wondering why Fusion rejected something. It's the "photocopy of the envelope". In production, see section 8.

### Step 8: Map `startFBDI` → Invoke `startFBDI` (ERP Cloud adapter)

| Setting | Value |
|---|---|
| Adapter | **Oracle ERP Cloud** |
| Action | **Import Bulk Data into Oracle ERP Cloud** |
| Map | The **zip file reference** from `zipFiles` → the adapter's file input (plus a file name or other fields the adapter asks for) |

The ERP adapter offers three actions:

| Option | Meaning | When |
|---|---|---|
| Query, Create, Update or Delete Information | Call services or business objects (like `exportBulkData` in ESS) | Real-time or individual operations |
| **Import Bulk Data into Oracle ERP Cloud** ✅ | **Upload zip + run Load Interface + run the import job + optional callback**, all in one | **FBDI** |
| Send Files to ERP Cloud | **Only upload** a file to UCM | When you just need the file in UCM, and something else processes it |

**Why Import Bulk Data:** one adapter call does the **upload + load + import** chain from section 3. You'd otherwise need several separate service calls.

### Step 9: Map `apInvoice` (trigger response)

Maps the Import Bulk Data response (**request ID**) back to the REST caller. As in ESS, the caller gets a **receipt number immediately**, not the final result. The invoices are still being loaded and imported in the background.

---

## 6. End-to-end runtime trace

### 6.1 Caller → Integration 1 (illustrative payload)

```http
POST /ap/invoice
```
```json
{
  "invoices": [
    {
      "invoiceNumber": "INV-1001", "supplierName": "Tata Steel Ltd", "supplierSite": "HYD",
      "invoiceAmount": 11800, "invoiceDate": "2026/12/16", "currency": "INR",
      "lines": [
        { "lineNumber": 1, "lineType": "ITEM", "amount": 10000, "description": "Steel rods, 10mm" },
        { "lineNumber": 2, "lineType": "ITEM", "amount": 1800,  "description": "Transport" }
      ]
    },
    {
      "invoiceNumber": "INV-1002", "supplierName": "Infosys Ltd", "supplierSite": "BLR",
      "invoiceAmount": 50000, "invoiceDate": "2026/12/16", "currency": "INR",
      "lines": [
        { "lineNumber": 1, "lineType": "ITEM", "amount": 50000, "description": "Consulting Dec" }
      ]
    }
  ]
}
```

### 6.2 Variables after `Assignments1`

```text
vBusinessUnit = India Business Unit
vImportSet    = JAGAN_IMPORT_SET
vSource       = EXTERNAL_SOURCE
vWorkDir      = /home
vInvoiceId    = 100
vCurrDate     = 2026/12/16
```

### 6.3 Files in `/home` (illustrative columns; the real order follows the FBDI template)

**`ApInvoicesInterface.csv`**, written once:
```text
101,India Business Unit,EXTERNAL_SOURCE,INV-1001,11800,2026/12/16,Tata Steel Ltd,,HYD,INR,...,JAGAN_IMPORT_SET,...
102,India Business Unit,EXTERNAL_SOURCE,INV-1002,50000,2026/12/16,Infosys Ltd,,BLR,INR,...,JAGAN_IMPORT_SET,...
```

**`ApInvoiceLinesInterface.csv`**, built by the loop:
```text
Iteration 1: vInvoiceId 100 → 101
101,1,ITEM,10000,"Steel rods, 10mm",...      ← quotes protect the comma
101,2,ITEM,1800,Transport,...
Iteration 2: vInvoiceId 101 → 102  (append)
102,1,ITEM,50000,Consulting Dec,...
```

**`APInvoice.properties`**:
```text
/oracle/apps/ess/financials/payables/invoices/transactions,APXIIMPT,Jagan_APInv,India Business Unit,...,EXTERNAL_SOURCE,JAGAN_IMPORT_SET,...
```

### 6.4 Zip and email

```text
/output/Jagan_APInv.zip
 ├── ApInvoicesInterface.csv
 ├── ApInvoiceLinesInterface.csv
 └── APInvoice.properties
```
An email "AP Invoice Load File" arrives with the zip attached.

### 6.5 Import Bulk Data → Fusion

```text
Response to OIC: request ID e.g. 1234567 (immediately)
Caller receives: { "requestId": 1234567 }   ← Integration 1 completes
```

Fusion → Scheduled Processes:
```text
Load Interface File for Import   → SUCCEEDED   (rows now in AP_INVOICES_INTERFACE / AP_INVOICE_LINES_INTERFACE)
Import Payables Invoices         → SUCCEEDED   (INV-1001, INV-1002 created in AP_INVOICES_ALL)
```
If, say, supplier site `BLR` were invalid: INV-1002 is **rejected** and the reason goes to `AP_INTERFACE_REJECTIONS`, while INV-1001 is still created.

### 6.6 Callback → Integration 2 (section 9)

---

## 7. Things to check and fix in your build

| # | Check / issue | Why it matters | Fix |
|---|---|---|---|
| 1 | **Header Invoice ID must match line Invoice ID.** The loop gives lines 101, 102… What does the **header map** (`writeInvFile`) put in Invoice ID? | If the header has `INV-1001` or a different number, **lines won't link to headers**, so the import rejects or orphans them. Check this first. | In the header map use the **same rule**, e.g. `100 + position()` inside the for-each over invoices, so invoice 1 → 101, invoice 2 → 102. Or build headers inside the loop too. |
| 2 | **Hard-coded start `vInvoiceId = '100'`** | Every run produces 101, 102… again. If an earlier run's rows are still in the interface tables (for example, rejected and not purged), the IDs **collide**. | Make IDs unique per run: a numeric base from date/time (like `yyMMddHHmm`) × 1000 + counter, kept within the column's numeric length. Or use a DB sequence. |
| 3 | **`vInvoiceId` is a string (`'100'`) used in arithmetic.** The red underline under `$vInvoiceId + 1` is the warning. | XPath converts it, but the type warning is a code smell and can cause odd formatting (e.g. `101.0`). | Initialise as a number (`100`) or use `number($vInvoiceId) + 1`. Check the CSV shows `101`, not `101.0`. |
| 4 | **Header rows in the files.** Your props schema has **"Use First Row as Column Headers" ✅**. | FBDI CSVs must contain **data rows only**, and the properties file should be **one line**. If Stage File writes the header row (`jobPath,jobName,…`), ERP reads it as data. | Open the zip from the email and check. If a header row appears, rebuild the schema from a sample **without** a header row. Do the same for `APInv.txt` and `APInvLine.txt`. |
| 5 | **Default Business Unit `'India Business Unit'`** in the lookup call | If the lookup row is missing (say, a new environment), invoices **silently load into India BU**, which is wrong in a different country or company. | No silent default for critical values: default to `''`, then **Throw New Fault** if BU, Source or Import Set is empty. |
| 6 | **Static Import Set** | Every run uses the same batch name, so it's harder to trace or re-process one specific run. | Make it run-unique, e.g. `concat(vImportSet, '_', format-dateTime(current-dateTime(),'[Y0001][M01][D01][H01][m01][s01]'))`, and return it to the caller. |
| 7 | **Empty request** (`invoices` has 0 items) | You'd send an empty zip and run jobs for nothing. | Switch at the start: if `count(invoices) = 0`, return a validation error. |
| 8 | **No fault handling** around Stage File and `startFBDI` | A UCM or ERP failure fails the whole instance with a generic error. | Wrap the stage-file block and the invoke in **Scopes**. In the fault handler, log the Import Set, email support, and return a clear error. |
| 9 | **Email with financial data attached** | Supplier names and amounts in email are a data-privacy risk, and the default notification size limit (2 MB total) is easily exceeded by big loads. | Keep it for DEV only (or behind a lookup flag). In PROD, email only a summary (count, Import Set, request ID). |
| 10 | **Response content** | The caller should be able to **correlate** later. | Return `requestId` **and** `importSet` (and the invoice count). Add requestId / importSet as **business identifiers**. |
| 11 | **Callback enabled?** | Without a callback (or event), you never learn whether invoices were **rejected**. Load "SUCCEEDED" doesn't mean every invoice imported. | Make sure the Import Bulk Data configuration requests a callback, and build Integration 2. |

---

## 8. Production hardening

1. **Validate before building files:** mandatory fields (supplier, amount, date, at least one line), and the **header amount equals the sum of its line amounts**, because AP rejects mismatches. Use a Switch + Throw New Fault, and return the list of bad invoices.
2. **Unique, traceable keys:** unique Invoice IDs and a unique Import Set per run (fixes #2 and #6).
3. **Externalised config:** BU, Source, Import Set prefix, job path/name, recipients and an "email zip" flag, all in the **lookup**.
4. **Fault handling:** scopes + a global fault handler that logs and alerts with the Import Set.
5. **Callback-driven completion:** Integration 2 checks status, downloads logs and rejections, and alerts.
6. **Size awareness:** very large loads mean bigger files and longer runs. For thousands of invoices, use an **asynchronous** or **scheduled** pattern (for example, read a source file from SFTP) rather than a synchronous REST call that must finish within 5 minutes.
7. **Least-privilege integration user:** roles to upload to the AP UCM account and run Load Interface + Import Payables Invoices.
8. **Reprocessing story:** rejected rows stay in the interface tables. Know the options: correct them through the Payables **Correct Import Errors** spreadsheet and re-import, or **purge** and reload with new IDs.

---

## 9. What Integration 2 will do

Just like ESS had a "receive" integration, FBDI has a **callback** integration.

```
TRIGGER  ERP Cloud adapter → business event "ERP Integration Inbound Event"
         (raised when the importBulkData flow completes; filter on your job / import)
   → Read status + request IDs + document ID from the event
   → Switch on status
        SUCCEEDED → (optional) confirm counts, notify "N invoices imported"
        WARNING / ERROR →
             download the execution details / logs (getDocumentForDocumentId or downloadESSJobExecutionDetails)
             unzip → find the log/report → email support with the Import Set and request ID
```

**Key point for interviews:** "The Load job succeeding doesn't mean every invoice imported. The **Import Payables Invoices** report and the **rejections** tell you which invoices failed, so the callback integration must check the **import** status and rejections, not just the load."

> 🔁 It's the same shape as your ESS Integration 2: event trigger → filter → download zip → unzip → loop → pick the file → notify.

---

## 10. Connecting your trainings

| | **HDL** (HCM) | **FBDI** (ERP), this one | **ESS exportBulkData** (ERP) |
|---|---|---|---|
| Direction | **Inbound** | **Inbound** | **Outbound** |
| File format | `.dat` files (pipe-delimited, METADATA/MERGE lines) | **CSV files with fixed names** + `.properties` | Fusion produces the output (CSV/XML) |
| Adapter action | HCM adapter: HDL import | ERP adapter: **Import Bulk Data** | ERP adapter: `exportBulkData` |
| Underlying service | HCM Data Loader | `ErpIntegrationService.importBulkData` | `ErpIntegrationService.exportBulkData` |
| Who builds the zip | **You** (OIC) | **You** (OIC) | **Fusion** |
| Staging | HDL stage tables | **Interface tables** (`AP_*_INTERFACE`) | n/a |
| Final tables | HCM base tables (PER_…) | **AP base tables** (`AP_INVOICES_ALL`…) | n/a |
| How you learn it finished | **Polling** (While + Wait) | **Callback / Inbound event** | **Outbound event** |
| Integrations | 1 | **2** (load + callback) | **2** (submit + receive) |
| Param passing | HDL file/attributes | **`.properties` (positional)** | **`parameterList` (positional)** |

> **Interview gold:** "HDL and FBDI are the inbound bulk loaders: HDL for HCM, FBDI for ERP. ESS exportBulkData is the outbound counterpart. FBDI and exportBulkData both run through ErpIntegrationService and notify through business events, while my HDL integration used polling."

---

## 11. Situational and scenario questions

**Q1. What is FBDI?**
File-Based Data Import, Fusion ERP's bulk inbound mechanism. Data is provided as CSV files in a zip, loaded into interface tables, then validated and imported into base tables by an ESS import job.

**Q2. Explain the two stages of FBDI.**
First, *Load Interface File for Import* copies the CSV rows into interface tables like `AP_INVOICES_INTERFACE`. Second, the object's import job (*Import Payables Invoices*) validates them and creates real invoices in base tables. Rejections stay in the interface with reasons.

**Q3. Which files did you generate and why?**
`ApInvoicesInterface.csv` for headers, `ApInvoiceLinesInterface.csv` for lines, and `APInvoice.properties`, which tells ERP which import job to run and with what parameters. The CSV names must match the FBDI template exactly, because the load job maps each file to its interface table by name.

**Q4. How do header and line records link?**
Through **INVOICE_ID**. Every line row carries its parent header's Invoice ID. In my integration, a counter `vInvoiceId` increments per invoice, and the same value must be used in the header row and its lines.

**Q5. Why is the lines file written inside a for-each with Append, but the header file outside?**
Headers map one-to-one to invoices, so one map writes them all at once. Lines are nested under each invoice and need the current invoice's ID, so I loop per invoice and **append** each invoice's lines to the same file. Without append, each iteration would overwrite it.

**Q6. Why declare `vInvoiceId` outside the loop?**
So its value persists across iterations and keeps incrementing. A variable declared inside would reset every time.

**Q7. What's in the properties file?**
One line: job package path, job name, zip file prefix, then the import job's parameters in positional order, like Business Unit, Source and Import Set.

**Q8. Why use a lookup for Business Unit, Source and Import Set?**
They differ per environment and can change. Keeping them in a lookup keyed by the integration identifier means I change data, not code, and one lookup can serve many integrations.

**Q9. What does the Zip step do, and why a different output folder?**
It zips everything in `/home` (the 2 CSVs + properties) into `Jagan_APInv.zip`. The output goes to `/output` so the zip isn't created inside the folder being zipped.

**Q10. Why "Import Bulk Data" and not "Send Files to ERP Cloud"?**
*Send Files* only uploads the file to UCM. *Import Bulk Data* uploads, runs Load Interface File for Import, runs the import job, and supports a callback, which is the complete FBDI flow.

**Q11. What happens behind the scenes after Import Bulk Data?**
Upload to UCM (AP import account) → Load Interface File for Import → Import Payables Invoices → callback / inbound event with status.

**Q12. Why is the date formatted `YYYY/MM/DD`?**
That's the date format FBDI CSVs expect. A different format makes the load or import fail on date fields.

**Q13. Why "Optionally enclosed by `\"`"?**
So values containing commas, like descriptions or supplier names, are quoted and don't shift columns. It's the same comma problem we saw with ESS `parameterList`.

**Q14. The integration succeeded, but invoices aren't in Fusion. Troubleshoot.**
(1) Check Scheduled Processes: did *Load Interface File for Import* and *Import Payables Invoices* run, and their status? (2) Check the import report or rejections: supplier, site, BU or Source invalid? Header amount ≠ sum of lines? (3) Open the emailed zip: file names, column order, date format, header rows, Invoice IDs linking. (4) Check the properties parameters: right order and values (BU, Source, Import Set).

**Q15. Load succeeded but import rejected some invoices. Where do you see why?**
In the Import Payables Invoices output report and the interface rejections (`AP_INTERFACE_REJECTIONS`). The callback integration should fetch and send these.

**Q16. What if the same request is sent twice?**
Today the Invoice IDs would repeat (101, 102…), and the invoices themselves could be duplicates. AP checks duplicate invoice numbers per supplier, so the second import gets rejected, but it's better to prevent it: unique IDs and Import Set per run, and duplicate checks before loading.

**Q17. Why is the result asynchronous?**
Load and import are background ESS jobs that may take minutes. The adapter returns a request ID immediately, and the final status arrives later through a callback, which a second integration handles. It's the same reason ESS needed two integrations.

**Q18. Why did you use POST here?**
The call creates data in Fusion, so it isn't safe or idempotent. POST is the correct verb. (In my ESS build I used GET, which I'd change to POST.)

**Q19. What would you change for 10,000 invoices?**
I wouldn't use a synchronous REST call that must finish in 5 minutes. I'd receive or pick up a source file (SFTP / file server), build the FBDI files in a scheduled or async integration, keep each zip within size limits, and maybe split into several Import Sets.

**Q20. FBDI vs REST API for invoices: when do you use which?**
REST is for small, real-time, single-record operations. FBDI is for bulk or batch loads. It's faster for volume and has built-in staging and rejection handling.

**Q21. FBDI vs HDL?**
Both are inbound bulk loaders. FBDI is for ERP and SCM, uses CSV + properties, and loads through interface tables and import jobs. HDL is for HCM, uses `.dat` files with METADATA/MERGE lines, and loads through HDL's own stage tables.

**Q22. How would you reprocess rejected invoices?**
Correct them in Fusion using the Payables import-correction spreadsheet and re-run the import, or purge the interface rows and resend with corrected data and new IDs and Import Set.

**Q23. Why email the zip?**
For training and debugging. It lets me verify the generated files. In production I'd send only a summary or failures, because of data privacy and notification size limits.

**Q24. Where does the zip go in Fusion?**
To UCM, into the AP import account (like `fin$/payables$/import$`), from where the load job reads it.

**Q25. What's `identifier` in your lookupValue?**
This integration's own identifier from its metadata (`$self`). The lookup has one row per integration, so the same lookup stores parameters for many integrations.

---

## 12. Quick revision cheat sheet

```text
FBDI            = File-Based Data Import = ERP bulk INBOUND via CSV files in a zip
2 stages        = Load Interface File for Import (CSV → *_INTERFACE)
                  → Import Payables Invoices (APXIIMPT) (interface → AP_INVOICES_ALL / lines)
                  rejects → AP_INTERFACE_REJECTIONS
Trigger         = REST POST /ap/invoice, request-wrapper/invoices (repeating), with response
Config          = lookupValue('Jagannath_Parameter_Values','Integration_ID', identifier, ParameterN, default)
                  → vBusinessUnit, vImportSet, vSource   (environment-specific, no code change)
Work dir        = vWorkDir '/home' (per-instance VFS)
Date            = '[Y0001]/[M01]/[D01]' → FBDI expects YYYY/MM/DD
Header file     = Stage File Write 'ApInvoicesInterface.csv', once, no append
Lines file      = For-each invoices → vInvoiceId+1 → Write 'ApInvoiceLinesInterface.csv' APPEND
Link key        = INVOICE_ID: same value on header and its lines (vInvoiceId)
CSV schema      = sample delimited doc, rec/recSet, comma, UTF8, enclosed by "
Properties      = 'APInvoice.properties': jobPath,jobName,zipPrefix,arg1..argN (POSITIONAL)
Zip             = Zip /home → /output/Jagan_APInv.zip
Email           = notification with zip (debug only)
Load            = ERP adapter → Import Bulk Data (importBulkData): UCM upload + Load + Import (+callback)
Response        = request ID to caller (async: final result later)
Integration 2   = ERP Integration INBOUND Event / callback → status → logs/rejections → notify
Must-check      = header/line ID match, unique IDs per run, no header rows in CSV/properties,
                  no silent BU default, unique Import Set, fault handling, callback enabled
Mirror of ESS   = ESS: exportBulkData + OUTBOUND event | FBDI: importBulkData + INBOUND event
```

---

### Final tip

If you get stuck in the interview, go back to the **envelope story**: *summary form → detail forms with the reference number → covering letter → seal the envelope → keep a photocopy → courier delivers → clerk enters into the register → officer approves or rejects → result letter comes later.* Every question about this integration maps to one of those steps, and the "result letter" is exactly where Integration 2 begins.