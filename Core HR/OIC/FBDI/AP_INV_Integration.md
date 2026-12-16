# AP Invoice Load using FBDI in OIC: Complete Guide (Integration 1 + Integration 2)

> **Integrations covered:**
> 1. **`Jagannath Load AP Invoices`**: receives invoices, builds the FBDI files, zips them, and starts the import.
> 2. **`Callback`**: wakes up when Fusion finishes the import and emails an HTML status report with the logs attached.
>
> **How to use this guide:** Read Part 0 until the story clicks. Everything after it hangs on the same story. This version is built from **your own notes and screenshots**, so the field names, XSLT and arguments match what you actually built. It replaces the earlier draft.

---

## Table of Contents

0. [The whole thing in plain English (read this first)](#0-the-whole-thing-in-plain-english)
1. [FBDI fundamentals](#1-fbdi-fundamentals)
2. [Before you build: Fusion setup and the lookup](#2-before-you-build)
3. [Integration 1, step by step](#3-integration-1-step-by-step)
4. [What happens inside Fusion](#4-what-happens-inside-fusion)
5. [Integration 2 (Callback), step by step](#5-integration-2-callback-step-by-step)
6. [Big-picture sequence diagram](#6-big-picture-sequence-diagram)
7. [End-to-end runtime trace with example data](#7-end-to-end-runtime-trace)
8. [Things to check and fix in your build](#8-things-to-check-and-fix)
9. [Production hardening](#9-production-hardening)
10. [FBDI vs ESS vs HDL: connecting your trainings](#10-connecting-your-trainings)
11. [Situational and scenario questions with model answers](#11-situational-and-scenario-questions)
12. [Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

---

## 0. The whole thing in plain English

### The "sending forms to a government office" analogy 📮

Your ESS integration was about **getting a file out** of Fusion. FBDI is the opposite: **sending data into** Fusion.

Imagine submitting a batch of applications to a government office:

1. You fill a **summary form**: one row per application (**invoice header file**).
2. You fill a **detail form**: every item of every application, each row carrying the **application's reference number** so the office can match it (**invoice lines file**, linked by **Invoice ID**).
3. You write a **covering letter**: *"Please process these with procedure APXIIMPT, for Business Unit US1, source IMPORTACAO, batch 4311"* (**.properties file**).
4. You put all three into **one envelope** (**zip**), and you **photocopy** it for yourself (**email** with the zip).
5. A **courier** delivers it (**ERP Cloud adapter → Import Bulk Data**). You get a **receipt number** at once (**request ID**).
6. Inside the office, a clerk **copies the forms into the register** (**Load Interface File for Import** → interface tables), and an officer **approves or rejects** each application (**Import Payables Invoices** → real invoices or rejections).
7. Later, the office **sends you a result letter** listing every desk the envelope passed through and its status, with the official report enclosed (**callback** → **Integration 2** emails an **HTML status table** with the **log zip** attached).

| Government office | Your OIC build |
|---|---|
| Someone gives you the application details | **Int 1** REST trigger `POST /ap/invoice` |
| Office-specific details | **Assign** reads BU, Import Set, Source from the **lookup** |
| Summary form | `ApInvoicesInterface.csv`, written once |
| Detail form, application by application | **For-each** → `ApInvoiceLinesInterface.csv` (**append**) |
| Reference number on every page | **Invoice ID**: `xsd:integer($vInvoiceId) + position()` on headers, `vInvoiceId + 1` in the loop |
| Covering letter | `APInvoice.properties`: job path, job name, zip prefix, 14 arguments |
| Envelope + photocopy | **Zip** + **Notification** |
| Courier + receipt number | **startFBDI** (Import Bulk Data, **callback enabled**) → `process_id` |
| Result letter | **Int 2** callback trigger → filter → **HTML table** of jobs and child jobs → email with **log zip** |

> 💡 **The single most important idea (same as ESS):** handing over the data and learning the result happen at **two separate moments**, so they're **two integrations**. Integration 1 **sends the envelope**. Integration 2 **reads the result letter**.

### In one paragraph (your interview pitch)

> "I built an FBDI integration to load AP invoices into Fusion. **Integration 1** exposes a **REST POST** endpoint that receives invoices with their lines. It reads the **Business Unit, Import Set and Source** from a **lookup**. Using **Stage File**, it writes the two FBDI CSVs with the exact template names: **`ApInvoicesInterface.csv`** for headers and **`ApInvoiceLinesInterface.csv`** for lines. The mapper derives the **invoice type** (CREDIT when the amount is negative, otherwise STANDARD) and the **currency conversion** fields (rate type User or Corporate, conversion date and rate, all blank for USD). Lines are appended inside a **for-each**, and a running **Invoice ID** links them to their headers. It then writes an **`APInvoice.properties`** file with the **Import Payables Invoices** job (`APXIIMPT`) and its **14 positional arguments**, zips everything, and calls the **ERP Cloud adapter's Import Bulk Data** with **callback enabled**. The request ID goes back to the caller. **Integration 2** is triggered by the **ERP callback** when the import finishes. It keeps only my documents by checking that the **document name starts with my prefix**, loops through the **jobs and their child jobs** to build an **HTML status table**, and emails it with the **log/output zip** that the callback provides."

---

## 1. FBDI fundamentals

### 1.1 What is FBDI?

**FBDI = File-Based Data Import.** It's Oracle Fusion ERP's standard way to **bulk-load** data (invoices, journals, suppliers…) from outside, using **CSV files in a zip**.

**Why it exists:** creating thousands of invoices one REST call at a time is slow and hits API limits. FBDI loads all rows at once into **staging (interface) tables**, then a background **ESS import job** validates and creates the real records.

### 1.2 The two stages

```
CSV files ──(Load Interface File for Import)──► INTERFACE tables ──(Import Payables Invoices)──► BASE tables
                                                AP_INVOICES_INTERFACE                            AP_INVOICES_ALL
                                                AP_INVOICE_LINES_INTERFACE                       AP_INVOICE_LINES_ALL
                                                                                    rejects ──► AP_INTERFACE_REJECTIONS
```

| Stage | Job | What happens |
|---|---|---|
| **Load** | *Load Interface File for Import* | CSV rows are copied into the interface tables. Only file-level checks happen here. |
| **Import** | *Import Payables Invoices* (`APXIIMPT`) | Business validation (supplier, site, BU, source, amounts, rates…). Valid rows → real invoices. Invalid rows → **rejected** with reasons. |

> **Interview line:** "FBDI is a two-step process. The load job moves the CSV data into interface tables, then the import job validates it and creates the records in the base tables. Rejected rows stay in the interface with rejection reasons."

### 1.3 Key terms

| Term | Meaning | Your value |
|---|---|---|
| **FBDI template** | Oracle's Excel template for an object. It defines file names, columns and order. | Payables Standard Invoice Import |
| **Interface CSV** | A CSV with a **fixed name** and **fixed column order** | `ApInvoicesInterface.csv`, `ApInvoiceLinesInterface.csv` |
| **Invoice ID** | The **internal key** linking a header to its lines (it's **not** the invoice number) | 101, 102, … |
| **Business Unit** | The AP operating unit the invoice belongs to | `US1 Business Unit` |
| **Source** | Where the invoices come from. It must be a valid Payables source in Fusion. | `IMPORTACAO` |
| **Import Set** | A batch label, so the import job picks **only this batch** | `4311` |
| **UCM** | Fusion's file store where the zip is uploaded | AP import account |
| **Callback** | Fusion notifying OIC when the whole FBDI chain completes | Received by Integration 2 |

---

## 2. Before you build

### 2.1 Three things every AP invoice header needs

From your notes: **Business Unit**, **Import Set** (also called interface group) and **Import Source**.

> ⚠️ **They must already exist in Fusion.** If the BU name or Source doesn't exist (or is misspelled), the import **rejects** the invoices. OIC can't fix that. It's configuration data in Fusion.

### 2.2 The lookup `Jagannath_Parameter_Values`

| Integration_ID | Parameter1 | Parameter2 | Parameter3 |
|---|---|---|---|
| *(this integration's identifier)* | US1 Business Unit | 4311 | IMPORTACAO |

| Variable | Expression | Value |
|---|---|---|
| `vBusinessUnit` | `lookupValue('Jagannath_Parameter_Values','Integration_ID', identifier,'Parameter1','India Business Unit')` | US1 Business Unit |
| `vImportSet` | `lookupValue(…,'Parameter2','')` | 4311 |
| `vSource` | `lookupValue(…,'Parameter3','')` | IMPORTACAO |

**How `lookupValue` reads:** *"In lookup **Jagannath_Parameter_Values**, find the row whose **Integration_ID** column equals **this integration's identifier**, and return **ParameterN**. If no row matches, return the default."*

**Why a lookup:** BU, Source and Import Set **change per environment** (DEV/TEST/PROD) and per business need. With a lookup you change **data, not code**, and one lookup can hold parameters for **many integrations** (one row each).

> ⚠️ The Integration_ID cell must hold the **exact identifier** of the integration (as shown in its details, e.g. `JAGANNATH_LOAD_AP_INVOICES`). If it doesn't match, every call silently returns the **default**: `India Business Unit` for BU and `''` for the others. See section 8.

---

## 3. Integration 1 step by step

### Canvas at a glance

```
Trigger (apInvoice) → Assign (Assignments1) → Map → Stage File writeInvFile (headers CSV)
→ For-each invoices [ Assign vInvoiceId+1 → Map → Stage File writeInvLineFile (APPEND) ]
→ Map → Stage File writePropsFile (.properties) → Stage File zipFiles
→ Notification1 → Map → Invoke startFBDI (Import Bulk Data, callback) → Map (response)
```

---

### Step 1: REST trigger `apInvoice`

| Setting | Value | Why |
|---|---|---|
| URI | `/ap/invoice` | Resource-style name |
| Method | **POST** | It **creates** data in Fusion, so POST is the correct verb ✅ |
| Request | ✅ | The invoice list |
| Response | ✅ | `{ "process_id": 1 }`, the request ID returned to the caller |

**Request payload:**

```json
{
  "invoices": [
    {
      "vendorName": "abc", "vendorSite": "abc",
      "invoiceAmount": 1.1, "invoiceNumber": "abc",
      "currency": "abc", "exchangeRate": 1.1, "description": "abc",
      "lines": [ { "lineType": "abc", "amount": 1.1, "description": "abc" } ]
    }
  ]
}
```

- `invoices` **repeats** (many invoices), and each invoice has a repeating `lines` array. This **two-level shape** is why the headers and lines are written differently.
- There's **no invoice date** in the payload, so the integration uses **today** (`vCurrDate`).

---

### Step 2: Assign `Assignments1`

| Variable | Value | Why |
|---|---|---|
| `vBusinessUnit` / `vImportSet` / `vSource` | From the lookup | The three mandatory header values |
| `vWorkDir` | `'/home'` | One folder for all files. Every Stage File action uses it. |
| `vInvoiceId` | `'100'` | Starting point for Invoice IDs |
| `vCurrDate` | `format-dateTime(current-dateTime(),'[Y0001]/[M01]/[D01]')` | Today in **FBDI's required date format `YYYY/MM/DD`** |

**Why `/home` and not a fixed shared folder?** The Stage File area is a **per-instance virtual file system**. Two parallel runs each get their own `/home`, so their files never mix.

---

### Step 3: Stage File `writeInvFile` → `ApInvoicesInterface.csv`

#### 3a. Configure Operation

| Setting | Value | Why |
|---|---|---|
| Operation | **Write File** | Create the header CSV |
| File name | `'ApInvoicesInterface.csv'` | **Must match the template's name exactly.** The load job identifies each file **by name** to know which interface table it goes into. |
| Directory | `vWorkDir` | |
| Append | ❌ | All headers are written **in one go** |

#### 3b. Schema: how you built the sample file (and why each step)

1. Copy the **column headings** from the FBDI template (the `AP_INVOICES_INTERFACE` sheet) into Notepad++.
2. **Remove the `*`**. The template marks mandatory columns with `*`, and `*` isn't valid in an XML element name, which is what OIC turns each column into.
3. **Replace tabs with commas**. Excel copies cells tab-separated, but the CSV must be **comma-separated**.
4. Save as `.txt`, drag it in, then set:

| Setting | Value | Why |
|---|---|---|
| Record name | `rec` | One row = one `rec` element in the mapper |
| Recordset name | `recSet` | The repeating container of rows |
| Field delimiter | Comma | CSV |
| Character set | UTF8 | Special characters in supplier names and descriptions |
| Optionally enclosed by | `"` | Values with commas (`"Steel rods, 10mm"`) stay in **one column** |
| Terminated by | `${eol}` | Each record ends with an **end-of-line**, so one invoice per line |

> The sample's **column order = the template's column order**, so the CSV OIC writes lines up exactly with what the load job expects.

#### 3c. The mapper (header fields)

**Shape:** map the request's **`invoices` array → `rec` array**. One invoice in the request = one `rec` = one CSV row. If the caller sends 3 invoices, you get 3 rows.

| CSV column | Mapped from | Why |
|---|---|---|
| **Invoice ID** | `xsd:integer($vInvoiceId) + position()` | Unique key per invoice: 100+1 = **101**, 100+2 = **102**… `position()` is the invoice's position in the array. `xsd:integer()` converts the string `'100'` into a number. |
| Business Unit | `$vBusinessUnit` | From the lookup |
| Source | `$vSource` | From the lookup |
| Invoice Number | `invoiceNumber` | The business invoice number |
| Invoice Amount | `invoiceAmount` | Header total |
| Invoice Date | `$vCurrDate` | Today, `YYYY/MM/DD` |
| Supplier Name | `vendorName` | Must exist in Fusion |
| Supplier Site | `vendorSite` | Must exist for that supplier and BU |
| Invoice Currency | `currency` | |
| Payment Currency | `currency` | Same as invoice currency here |
| Description | `description` | |
| Import Set | `$vImportSet` | Links rows to this batch. **Must equal the Import Set argument** in the properties file. |
| **Invoice Type** | XSLT logic (3d) | CREDIT or STANDARD |
| Payment Terms | `'Immediate'` (hard-coded) | Due immediately |
| **Conversion Rate Type / Date / Rate** | XSLT logic (3e) | Currency conversion |

#### 3d. Invoice Type logic (XSLT)

**Requirement:** if the invoice amount is **less than 0**, it's a **CREDIT** memo. Otherwise it's **STANDARD**.

```xml
<ns24:Invoice_Type>
  <xsl:choose>
    <xsl:when test="ns21:invoiceAmount &lt; 0">
      <xsl:value-of select="'CREDIT'"/>
    </xsl:when>
    <xsl:otherwise>
      <xsl:value-of select="'STANDARD'"/>
    </xsl:otherwise>
  </xsl:choose>
</ns24:Invoice_Type>
```

| Piece | Meaning |
|---|---|
| `xsl:choose / when / otherwise` | XSLT's **if / else-if / else** |
| `&lt;` | The `<` sign written **escaped**. The XSLT itself is XML, and a raw `<` inside an attribute would break it. |
| `select="'CREDIT'"` | **Single quotes inside double quotes** mean a **text literal**. Without the inner quotes, `select="CREDIT"` means *"the child element named CREDIT"*, which doesn't exist, so the result would be **blank**. (Your notes show it without quotes. See section 8, #2.) |

**Why it matters:** a credit memo with a negative amount must be imported as type CREDIT. A STANDARD invoice with a negative amount would be rejected.

#### 3e. Currency conversion logic (XSLT)

**The business rule:** US1 Business Unit's ledger currency is **USD**. An invoice in **USD** needs **no conversion**. A **foreign-currency** invoice (GBP, EUR…) needs to know **how to convert** to USD:

| Situation | Conversion Rate Type | Conversion Date | Conversion Rate |
|---|---|---|---|
| Currency = **USD** | *(blank)* | *(blank)* | *(blank)* |
| Foreign currency, **exchange rate provided** | **User** | Today | The **given rate** |
| Foreign currency, **no rate provided** | **Corporate** | Today | *(blank)*: Fusion picks the **corporate daily rate** for that date |

**User vs Corporate:**
- **User:** "I'm telling you the rate", so the rate must be supplied.
- **Corporate:** "Use the company's standard daily rate", so Fusion looks it up in **GL Daily Rates** for that date. The rate **must exist** in Fusion, or the invoice is rejected.

**Rate Type:**
```xml
<ns24:Conversion_Rate_Type>
  <xsl:choose>
    <xsl:when test="ns21:currency='USD'">
      <xsl:value-of select="''"/>
    </xsl:when>
    <xsl:when test="fn:exists(ns21:exchangeRate) and ns21:exchangeRate != ''">
      <xsl:value-of select="'User'"/>
    </xsl:when>
    <xsl:otherwise>
      <xsl:value-of select="'Corporate'"/>
    </xsl:otherwise>
  </xsl:choose>
</ns24:Conversion_Rate_Type>
```

**Conversion Date:**
```xml
<ns24:Conversion_Date>
  <xsl:choose>
    <xsl:when test="ns21:currency='USD'">
      <xsl:value-of select="''"/>
    </xsl:when>
    <xsl:otherwise>
      <xsl:value-of select="xp20:format-dateTime(fn:current-dateTime(),'[Y0001]/[M01]/[D01]')"/>
    </xsl:otherwise>
  </xsl:choose>
</ns24:Conversion_Date>
```

**Conversion Rate:**
```xml
<ns24:Conversion_Rate>
  <xsl:choose>
    <xsl:when test="ns21:currency='USD'">
      <xsl:value-of select="''"/>
    </xsl:when>
    <xsl:when test="fn:exists(ns21:exchangeRate) and ns21:exchangeRate != ''">
      <xsl:value-of select="ns21:exchangeRate"/>
    </xsl:when>
    <xsl:otherwise>
      <xsl:value-of select="''"/>
    </xsl:otherwise>
  </xsl:choose>
</ns24:Conversion_Rate>
```

**Why both `fn:exists(...)` and `!= ''`?** The caller can "not provide" a rate in **two ways**: by leaving the field out entirely (`exists` is false), or by sending it empty (`"exchangeRate": ""`). Checking both covers both cases.

**Why the `when` order matters:** `xsl:choose` takes the **first** match. USD is checked **first**, so a USD invoice with a rate still gets no conversion.

#### 3f. Testing in the mapper (the ▶ play icon)

Your test plan covers every branch:

| Test object | Data | Expected |
|---|---|---|
| 1 | currency **USD** | Rate type / date / rate **blank**, STANDARD |
| 2 | currency **GBP**, `exchangeRate` **removed** | **Corporate**, today's date, rate blank |
| 3 | currency foreign, **exchangeRate kept** | **User**, today's date, the given rate |
| (extra) | negative `invoiceAmount` | **CREDIT** |

> Testing each branch in the mapper **before** running end to end is a good habit to mention in interviews. It catches logic errors without waiting for Fusion to reject invoices.

---

### Step 4: For-each over invoices (lines file)

| Setting | Value |
|---|---|
| Repeating element | `/ns12:execute/ns16:request-wrapper/ns16:invoices` |
| Current element | `currInvoice` |

**Why loop for lines but not headers?** Each invoice has its **own** lines, and every line row must carry **its parent's Invoice ID**. Looping invoice by invoice lets you stamp the right ID on each invoice's lines.

#### 4a. Assign `Assignments2`: `vInvoiceId = $vInvoiceId + 1`

- It runs **before** writing lines, so invoice 1's lines get **101**, invoice 2's get **102**…
- This **matches the header formula** `100 + position()`: invoice 1 → 101, invoice 2 → 102. ✅ Header and lines link correctly.
- `vInvoiceId` lives **outside** the loop, so the value **carries forward** between iterations.

#### 4b. Stage File `writeInvLineFile` → `ApInvoiceLinesInterface.csv`

| Setting | Value | Why |
|---|---|---|
| Operation | Write File | |
| File name | `'ApInvoiceLinesInterface.csv'` | **Exact template name** |
| Directory | `vWorkDir` | |
| **Append** | ✅ | Each iteration **adds** this invoice's lines. Without append, each iteration **overwrites** the file and only the last invoice's lines survive. |
| Schema | `APInvLine.txt` (built the same way from the `AP_INVOICE_LINES_INTERFACE` sheet), rec / recSet, comma, UTF8, `"` | |

#### 4c. Lines mapper

**Shape:** map **`currInvoice/lines` array → `rec` array**, one line = one row.

| CSV column | Mapped from | Why |
|---|---|---|
| Invoice ID | `$vInvoiceId` | **Links the line to its header** |
| Line Number | `position()` | 1, 2, 3… **within this invoice** (position restarts for each invoice) |
| Line Type | `lineType` | e.g. ITEM |
| **Amount** | `amount` | **Mandatory.** Your notes don't list it, so make sure it's mapped (section 8, #4). |
| Description | `description` | |

---

### Step 5: Stage File `writePropsFile` → `APInvoice.properties`

#### 5a. How you got the arguments (a very good practice)

You **ran *Import Payables Invoices* manually** in Fusion (Scheduled Processes) with the right values, then read the **parameters the job actually received** (argument1…14). This tells you the **exact positional order** without guessing.

| Arg | Captured value | What it likely is (confirm on the job's parameter screen) | How you map it |
|---|---|---|---|
| argument1 | null | (unused) | `#NULL` / blank |
| **argument2** | 300000046987012 | **Business Unit (ID)** | constant (better: lookup) |
| argument3 | N | flag | `'N'` |
| argument4–6 | null | optional parameters | `#NULL` / blank |
| argument7 | 1000 | numeric setting from the manual run | `'1000'` |
| **argument8** | **IMPORTACAO** | **Source** | **`$vSource`** |
| **argument9** | 234567 | **Import Set** | **`$vImportSet`** |
| argument10 | N | flag (e.g. purge) | `'N'` |
| argument11 | N | flag (e.g. summarize report) | `'N'` |
| **argument12** | 300000046975971 | **Ledger (ID)** | constant (better: lookup) |
| argument13 | null | optional | `#NULL` / blank |
| argument14 | 1 | number of parallel processes | `'1'` |

> ⚠️ **Check your arg8 and arg9 mapping.** Your notes label `argument8 IMPORTACAO (vImportSet)` and `argument9 234567 (vSource)`, but the **values** show argument8 is the **Source** (IMPORTACAO is a source name) and argument9 is the **Import Set** (a number, like your 4311). Since `vSource = IMPORTACAO` and `vImportSet = 4311`, the map must be **arg8 ← vSource** and **arg9 ← vImportSet**. If they're swapped, the job looks for source "4311", finds nothing, and imports nothing. (Section 8, #1.)

#### 5b. Configure Operation and schema

| Setting | Value | Why |
|---|---|---|
| Operation | Write File | |
| File name | `'APInvoice.properties'` | The **`.properties` extension is mandatory**. That's how ERP recognises the job-instruction file in the zip. |
| Directory | `vWorkDir` | |
| Schema | `props.txt` with columns `jobPath,jobName,zipFilePrefix,arg1,…,arg14` | |

#### 5c. Mapper

| Column | Value |
|---|---|
| jobPath | `'/oracle/apps/ess/financials/payables/invoices/transactions/'` |
| jobName | `'APXIIMPT'` (Import Payables Invoices) |
| zipFilePrefix | Your prefix (e.g. `'Jagan'`), which **must match the zip name** (Step 6) |
| arg1–arg14 | As in the table above |

**Resulting single line** (illustrative):
```text
/oracle/apps/ess/financials/payables/invoices/transactions/,APXIIMPT,Jagan,#NULL,300000046987012,N,#NULL,#NULL,#NULL,1000,IMPORTACAO,4311,N,N,300000046975971,#NULL,1
```

> 🔗 **Link to ESS:** this is the FBDI version of `parameterList`. **Positional** again: the wrong order means the wrong behaviour, usually with **no clear error**.

---

### Step 6: Stage File `zipFiles`

| Setting | Value | Why |
|---|---|---|
| Operation | **Zip Files** | FBDI needs **one zip** |
| File name | e.g. `'Jagan_APInv.zip'` | **The part before `_` must equal `zipFilePrefix`** in the properties file |
| Directory to zip | `vWorkDir` (`/home`) | Zips **everything** in `/home`: 2 CSVs + properties |
| Output directory | `'/output'` | A **different** folder, so the zip isn't created **inside the folder being zipped** |

> ⚠️ **One prefix, three places:** the **zip name**, the **zipFilePrefix** in the properties file, and the **filter in Integration 2** (`starts-with(DOCUMENTNAME,'Jagan')`) must all agree. Your notes use `aesh` / `aesh_apinv.zip`, while the screenshot and filter use `Jagan`. If the zip is `aesh_…`, Integration 2's filter **never matches**. (Section 8, #5.)

---

### Step 7: Notification `Notification1`

| Field | Value |
|---|---|
| From | `'no_reply@cognizant.com'` |
| Subject | `'AP Invoice Load File'` |
| Body | Hi, Please find the file attached. Thanks, Oracle Fusion Team |
| Attachment | `$zipFiles/ns204:ZipResponse/ns205:ZipResponse/ns200:ICSFile/ns200:FileReference` |

**Why it's useful:** you can **open the exact zip sent to Fusion** and verify columns, dates, Invoice IDs, quotes and the properties line. It's the "photocopy of the envelope" for debugging. In production, see section 9.

---

### Step 8: Invoke `startFBDI` (ERP Cloud adapter)

| Wizard step | Your choice | Why |
|---|---|---|
| Action | **Import Bulk Data into Oracle ERP Cloud** | Upload + load + import in one operation |
| Import process | **Import Payables Invoices** | Tells the adapter which FBDI object/job and UCM area this is |
| **Enable callback** | ✅ | Fusion will **notify OIC** when the whole chain finishes, which is what **triggers Integration 2** |
| Mapper | **File name, file reference, file type** | The zip's name (this becomes the **DOCUMENTNAME** that Integration 2 filters on), the zip content from `zipFiles`, and the type (zip) |

**The three ERP adapter options:**

| Option | Meaning |
|---|---|
| Query, Create, Update or Delete Information | Call services or business objects (you used this for `exportBulkData` in ESS) |
| **Import Bulk Data into Oracle ERP Cloud** ✅ | Full FBDI: upload → load → import → callback |
| Send Files to ERP Cloud | **Only** upload a file to UCM |

### Step 9: Final trigger mapper

`result` → **`process_id`**. The caller gets the **request ID immediately** (the receipt number). The actual load and import continue in the background. This ID also appears in the callback, which is how you **correlate** the two integrations.

---

## 4. What happens inside Fusion

```
1. Upload     zip → UCM (AP import account)
2. Load       ESS "Load Interface File for Import"
                 ApInvoicesInterface.csv     → AP_INVOICES_INTERFACE
                 ApInvoiceLinesInterface.csv → AP_INVOICE_LINES_INTERFACE
3. Import     ESS "Import Payables Invoices" (APXIIMPT) with the 14 arguments from .properties
                 valid   → AP_INVOICES_ALL / AP_INVOICE_LINES_ALL (+ distributions)
                 invalid → stay in interface, reasons in AP_INTERFACE_REJECTIONS
4. Callback   Fusion sends the completion message (summary status, jobs, child jobs,
              document name) → OIC Integration 2
```

You can watch steps 2–3 (and their **child jobs**) in **Scheduled Processes**. That's the same tree Integration 2 turns into an HTML table.

---

## 5. Integration 2 (Callback) step by step

### Canvas at a glance

```
Trigger (ERP adapter callback)
→ Switch: DOCUMENTNAME starts with 'Jagan'?
     → Assign vTabData = ''
     → For-each JOBS (currJob)
          → Assign: add the job row + open the child table
          → For-each CHILD (currChildJob)
               → Assign: add a child row
          → Assign: close the child table
     → Notification (HTML body + log zip attachment)
```

---

### Step 1: Trigger: ERP Cloud adapter callback

| Setting | Value |
|---|---|
| Adapter | Oracle ERP Cloud (same connection, **Trigger** role) |
| Name | `callback` |
| Purpose | **Receive callback message upon completion of FBDI bulk import job submitted via another integration** |
| Bulk import process | **Import Payables Invoices** |

**How it works:** when you **activate** this integration, OIC registers with Fusion to receive the completion message for **Import Payables Invoices** bulk imports. Every time such an import (submitted with callback enabled) finishes, Fusion **pushes** the message, and this integration runs.

**What arrives (illustrative structure; open a real instance's activity stream to see yours):**

```xml
<onEvent>
  <ErpImportBulkDataEvent>
    <SUMMARYSTATUS>SUCCEEDED</SUMMARYSTATUS>
    <JOBS>
      <JOBNAME>Load Interface File for Import</JOBNAME>
      <DOCUMENTNAME>Jagan_APInv.zip</DOCUMENTNAME>
      <REQUESTID>2345678</REQUESTID>
      <STATUS>SUCCEEDED</STATUS>
      <CHILD><JOBNAME>Transfer File</JOBNAME><STATUS>SUCCEEDED</STATUS></CHILD>
      <CHILD><JOBNAME>Load File to Interface</JOBNAME><STATUS>SUCCEEDED</STATUS></CHILD>
    </JOBS>
    <JOBS>
      <JOBNAME>Import Payables Invoices</JOBNAME>
      <DOCUMENTNAME>Jagan_APInv.zip</DOCUMENTNAME>
      <REQUESTID>2345690</REQUESTID>
      <STATUS>SUCCEEDED</STATUS>
      <CHILD><JOBNAME>Import Payables Invoices Report</JOBNAME><STATUS>SUCCEEDED</STATUS></CHILD>
    </JOBS>
  </ErpImportBulkDataEvent>
  <ICSFile><FileReference>…</FileReference></ICSFile>
</onEvent>
```

| Field | Meaning | Used for |
|---|---|---|
| `SUMMARYSTATUS` | Overall result of the whole chain | `P_SUM_STS` in the email |
| `JOBS` (repeats) | Each **main job** (Load, Import…) | Outer loop, one table row each |
| `JOBNAME`, `STATUS` | Job name and its status | Table columns |
| `DOCUMENTNAME` | The **zip name** you sent | **Filter** (Switch) and a table column |
| `CHILD` (repeats inside JOBS) | **Sub-jobs** of each main job | Inner loop, nested table rows |
| `ICSFile/FileReference` | The **log/output files** of the run, already available as a file reference | **Email attachment** |

> 🔁 **Compare with ESS:** in ESS Integration 2 you had to **download** the zip yourself with `getDocumentForDocumentId`. Here the ERP callback trigger **already provides the files** as `ICSFile/FileReference`, so you attach them directly. No download step.

---

### Step 2: Switch, the filter on DOCUMENTNAME

```xpath
fn:starts-with(/ns16:onEvent/inp1:ErpImportBulkDataEvent/inp1:JOBS/inp1:DOCUMENTNAME, 'Jagan') = true()
```

**Why:** the callback fires for **every** Import Payables Invoices bulk import in the pod: yours, other trainees', other integrations'. You only want to report **your** loads. Your zip name starts with `Jagan`, so this condition keeps only your documents.

**Switch vs trigger filter (good interview contrast with ESS):**

| ESS Integration 2 | FBDI Integration 2 |
|---|---|
| Filter **at the trigger** (XPath filter expression) | Filter **inside**, using a **Switch** |
| Unrelated events **don't create an instance** at all | Unrelated callbacks **still create an instance**, which takes no action and ends |

Both work. The trigger-level filter is cleaner (fewer instances and billing messages). The Switch is simpler to build and test.

> 💡 Every action below sits **inside** the Switch's true branch. There's no "otherwise" branch, so other people's callbacks simply end quietly.

---

### Step 3: Building the HTML status table

The email shows a table of **each main job** with a **nested table of its child jobs**. OIC has no "table builder", so you **build the HTML as a text string** in a variable, piece by piece, using loops.

#### 3a. `vTabData = ''`
Start with an **empty string**, declared **outside** the loops so it keeps growing across iterations.

#### 3b. Outer for-each: `JOBS` → `currJob`
For **each main job**, append its row and open a nested table for its children:

```xpath
concat($vTabData,
  '<tr><td>', $currJob/inp1:JOBS/inp1:JOBNAME,
  '</td><td>', $currJob/inp1:JOBS/inp1:DOCUMENTNAME,
  '</td><td>', $currJob/inp1:JOBS/inp1:STATUS,
  '</td></tr><tr colspan="3"><table><tr><td>Child Job Name</td><td>Child Job Status</td></tr>')
```

In plain words: *"Take what I've built so far, and add: a row with this job's name, document and status, then start a small table for its child jobs, with a heading row."*

#### 3c. Inner for-each: `$currJob/…/CHILD` → `currChildJob`
For **each child job** of the current job, append one row:

```xpath
concat($vTabData,
  '<tr><td>', $currChildJob/inp1:CHILD/inp1:JOBNAME,
  '</td><td>', $currChildJob/inp1:CHILD/inp1:STATUS, '</td></tr>')
```

#### 3d. After the inner loop: close the child table
```xpath
concat($vTabData, '</table></tr>')
```

**Why nested loops?** The data is **two-level**, with jobs that contain child jobs. The outer loop walks the jobs and the inner loop walks each job's children. That's the same "loop inside a loop" idea as invoices → lines in Integration 1.

**Why `concat($vTabData, …)` every time?** Each Assign **adds to** the string instead of replacing it, which is like `text = text + "more"` in Java. That's why it starts as `''` and lives outside the loops.

**What `vTabData` looks like at the end (illustrative):**
```html
<tr><td>Load Interface File for Import</td><td>Jagan_APInv.zip</td><td>SUCCEEDED</td></tr>
<tr colspan="3"><table><tr><td>Child Job Name</td><td>Child Job Status</td></tr>
  <tr><td>Transfer File</td><td>SUCCEEDED</td></tr>
  <tr><td>Load File to Interface</td><td>SUCCEEDED</td></tr>
</table></tr>
<tr><td>Import Payables Invoices</td><td>Jagan_APInv.zip</td><td>SUCCEEDED</td></tr>
<tr colspan="3"><table><tr><td>Child Job Name</td><td>Child Job Status</td></tr>
  <tr><td>Import Payables Invoices Report</td><td>SUCCEEDED</td></tr>
</table></tr>
```

> Small HTML fix in section 8 (#14): `colspan` belongs on a `<td>`, and a nested table should sit **inside** a `<td>`.

---

### Step 4: Notification (HTML email + attachment)

**Body:**
```html
<html><body>
Hi,<br>
The load status for FBDI Job is as below<br>
Summary Status : {P_SUM_STS}<br>
<table border="1">
  <tr><td>Job Name</td><td>Doc Name</td><td>Status</td></tr>
  {P_TAB_DATA}
</table>
Thanks<br>Oracle Fusion Team
</body></html>
```

| Parameter | Value | Meaning |
|---|---|---|
| `P_SUM_STS` | `…/ErpImportBulkDataEvent/SUMMARYSTATUS` | Overall status |
| `P_TAB_DATA` | `$vTabData` | The rows you built, inserted **inside** the table |
| Attachment | `…/ICSFile/FileReference` | The **log/output zip** from the callback |

**Why the attachment matters:** the **Import Payables Invoices report** and logs inside it show **which invoices were rejected and why**. That's essential, because "SUCCEEDED" on the job doesn't guarantee every invoice was imported (section 8, #16).

---

## 6. Big-picture sequence diagram

```mermaid
sequenceDiagram
    participant C as Caller
    participant I1 as Integration 1<br/>(Load AP Invoices)
    participant V as OIC VFS (/home, /output)
    participant M as Mailbox
    participant F as Fusion ERP (UCM + ESS)
    participant I2 as Integration 2<br/>(Callback)

    C->>I1: POST /ap/invoice {invoices:[...]}
    I1->>I1: lookup → BU, Import Set, Source
    I1->>V: write ApInvoicesInterface.csv (all headers, ID = 100+position())
    loop each invoice
        I1->>I1: vInvoiceId = vInvoiceId + 1
        I1->>V: append its lines → ApInvoiceLinesInterface.csv
    end
    I1->>V: write APInvoice.properties (APXIIMPT + 14 args)
    I1->>V: zip /home → /output/Jagan_APInv.zip
    I1->>M: email zip (debug copy)
    I1->>F: Import Bulk Data (callback ON)
    F-->>I1: request ID
    I1-->>C: { "process_id": request ID }
    Note over F: Upload → Load Interface File for Import<br/>→ Import Payables Invoices
    F->>I2: Callback (SUMMARYSTATUS, JOBS, CHILD, DOCUMENTNAME, log files)
    Note over I2: Switch: DOCUMENTNAME starts with 'Jagan'?
    Note over I2: Loop JOBS → loop CHILD → build HTML in vTabData
    I2->>M: HTML status email + log zip attached
```

---

## 7. End-to-end runtime trace

### 7.1 Request (three invoices, one per branch)

```json
{
  "invoices": [
    { "vendorName": "Lee Supplies", "vendorSite": "LEE US1", "invoiceAmount": 1000,
      "invoiceNumber": "JAG-001", "currency": "USD", "description": "Office supplies",
      "lines": [ { "lineType": "ITEM", "amount": 600, "description": "Paper" },
                 { "lineType": "ITEM", "amount": 400, "description": "Toner" } ] },

    { "vendorName": "Lee Supplies", "vendorSite": "LEE US1", "invoiceAmount": 500,
      "invoiceNumber": "JAG-002", "currency": "GBP", "description": "UK service",
      "lines": [ { "lineType": "ITEM", "amount": 500, "description": "Support" } ] },

    { "vendorName": "Lee Supplies", "vendorSite": "LEE US1", "invoiceAmount": -200,
      "invoiceNumber": "JAG-003", "currency": "EUR", "exchangeRate": 1.08, "description": "Return",
      "lines": [ { "lineType": "ITEM", "amount": -200, "description": "Returned goods" } ] }
  ]
}
```

### 7.2 Header CSV (key columns only; the real column order follows the template)

| Invoice ID | Invoice No | Amount | Currency | Type | Rate Type | Conv. Date | Rate | Import Set | Source |
|---|---|---|---|---|---|---|---|---|---|
| 101 | JAG-001 | 1000 | USD | STANDARD | | | | 4311 | IMPORTACAO |
| 102 | JAG-002 | 500 | GBP | STANDARD | Corporate | 2026/12/16 | | 4311 | IMPORTACAO |
| 103 | JAG-003 | -200 | EUR | **CREDIT** | **User** | 2026/12/16 | **1.08** | 4311 | IMPORTACAO |

### 7.3 Lines CSV, built by the loop

```text
Iteration 1 (vInvoiceId 100 → 101):  101,1,ITEM,600,Paper   |  101,2,ITEM,400,Toner
Iteration 2 (101 → 102), append:      102,1,ITEM,500,Support
Iteration 3 (102 → 103), append:      103,1,ITEM,-200,Returned goods
```

Each header's Invoice ID (100 + position) **equals** its lines' Invoice ID (counter). ✅

### 7.4 Properties, zip, email, invoke

```text
APInvoice.properties:
/oracle/apps/ess/financials/payables/invoices/transactions/,APXIIMPT,Jagan,#NULL,300000046987012,N,#NULL,#NULL,#NULL,1000,IMPORTACAO,4311,N,N,300000046975971,#NULL,1

/output/Jagan_APInv.zip = ApInvoicesInterface.csv + ApInvoiceLinesInterface.csv + APInvoice.properties
Email "AP Invoice Load File" with the zip
Import Bulk Data → request ID 2345670 → caller gets { "process_id": 2345670 }
```

### 7.5 Fusion

```text
Load Interface File for Import → SUCCEEDED (rows in AP_*_INTERFACE)
Import Payables Invoices       → SUCCEEDED
   JAG-001 → created
   JAG-002 → created if a Corporate GBP→USD rate exists for 2026/12/16, else REJECTED
   JAG-003 → created as a credit memo
```

### 7.6 Integration 2

```text
Callback arrives, DOCUMENTNAME = Jagan_APInv.zip → Switch TRUE
vTabData built: 2 job rows, each with its child-job table
Email: "Summary Status : SUCCEEDED" + table + log zip attached
(Someone else's callback: DOCUMENTNAME = Ravi_APInv.zip → Switch FALSE → instance ends quietly)
```

---

## 8. Things to check and fix

### Integration 1

| # | Check / issue | Why it matters | Fix |
|---|---|---|---|
| 1 | **arg8 / arg9 labels swapped in your notes.** Notes: `arg8 IMPORTACAO (vImportSet)`, `arg9 234567 (vSource)`. | IMPORTACAO is a **Source**, so argument8 = Source and argument9 = Import Set. If mapped as labelled, the job gets source "4311" and imports nothing, often with no obvious error. | **arg8 ← `$vSource`**, **arg9 ← `$vImportSet`**. The Import Set in the CSV must equal arg9. |
| 2 | **Invoice Type literals without quotes** in your notes: `select="CREDIT"`, `select="STANDARD">` (also not self-closed) | Without inner quotes, XSLT reads `CREDIT` as an **element name**, so the result is **blank**. The unclosed tag is a syntax error. | `select="'CREDIT'"` and `select="'STANDARD'"/>`. If your test showed STANDARD, your real code already has quotes. Just correct the notes. |
| 3 | **Closing-tag typo in notes:** Conversion Date block ends with `</ns24:Conversion_Rate_Type>` | Mismatched tags break the XSLT | Close with the same element you opened |
| 4 | **Line Amount missing from your lines-mapper notes** | Amount is mandatory on lines, and **header amount must equal the sum of its line amounts**, or AP rejects the invoice | Map `amount`. For credits, lines must be negative too. |
| 5 | **Prefix mismatch:** notes `aesh` / `aesh_apinv.zip`, screenshot `Jagan_APInv.zip`, Integration 2 filter `'Jagan'` | Zip name, `zipFilePrefix` and the Integration 2 filter must agree, or the callback is ignored | Pick one prefix and use it in all three places. Ideally keep it in the lookup. |
| 6 | **Lookup key must equal the integration identifier** | If not, defaults are used silently: BU = `India Business Unit` (not even your BU) and Import Set/Source = `''` | Put the exact identifier in Integration_ID. Change the BU default to `''` and **Throw New Fault** if any of the three is empty. |
| 7 | **Hard-coded BU ID (arg2) and Ledger ID (arg12)** while the CSV BU name comes from the lookup | IDs **differ per pod/environment**, and a CSV BU and an argument BU that disagree cause confusing results | Add `Parameter4 = BU ID`, `Parameter5 = Ledger ID` to the lookup |
| 8 | **"null" arguments** | Mapping the text `'null'` passes the word *null* to the job | Use the ERP convention `#NULL` (or blank). Check what your map writes. |
| 9 | **Ledger currency `'USD'` hard-coded in XSLT** | A BU with an INR or GBP ledger would convert wrongly | Keep the ledger currency in the lookup |
| 10 | **Corporate rate must exist** | If no GL daily rate exists for the currency and date, the invoice is **rejected** | Ensure daily rates are loaded, or require `exchangeRate` for foreign currency |
| 11 | **Invoice ID starts at 100 every run** | Leftover interface rows from failed runs can **collide** with 101, 102… | Use a run-unique numeric base (date-time based) |
| 12 | **Email with the zip** | Supplier and amount data in email is a privacy risk, and there are notification size limits | DEV only, or behind a lookup flag |
| 13 | **No validation or fault handling** | Empty `invoices`, missing lines or UCM errors fail unclearly | Switch + Throw New Fault for validation, Scope around `startFBDI` |

### Integration 2

| # | Check / issue | Why it matters | Fix |
|---|---|---|---|
| 14 | **HTML structure:** `<tr colspan="3"><table>…</table></tr>` | `colspan` is a `<td>` attribute, and a table can't sit directly in a `<tr>`. Some mail clients render it badly. | Open with `'<tr><td colspan="3"><table border="1"><tr><td>Child Job Name</td><td>Child Job Status</td></tr>'` and close with `'</table></td></tr>'` |
| 15 | **Filter is broad:** `starts-with(DOCUMENTNAME,'Jagan')` | Any other "Jagan…" document (another trainee, another of your integrations) matches too | Use a more specific prefix (e.g. `Jagan_APInv`), or the exact per-run file name |
| 16 | **SUCCEEDED ≠ all invoices imported** | Import Payables Invoices can **succeed while rejecting some invoices** | Mention it in interviews. Improve by putting a status-aware **subject** (`AP Load - SUCCEEDED/ERROR`) and checking the import report or rejections. |
| 17 | **Correlation with Integration 1** | The caller got `process_id`, but the email doesn't show request IDs | Add a **REQUESTID** column to the table |
| 18 | **No branching on failure** | Failures and successes go to the same audience in the same way | Switch on `SUMMARYSTATUS`: success → business users; error → support, with the log zip |

---

## 9. Production hardening

1. **Validate first:** mandatory fields, at least one line, header amount = sum of lines, foreign currency → rate or corporate rate available.
2. **Unique keys:** run-unique Invoice IDs and Import Set (and return them in the response).
3. **Everything configurable in the lookup:** BU name + ID, Ledger ID, Source, Import Set prefix, zip prefix, ledger currency, recipients, an "email zip" flag.
4. **Fault handling:** Scopes around file writing and `startFBDI`, a global fault handler alerting support with the Import Set.
5. **Volume:** for thousands of invoices, read a source file (SFTP / file server) in a **scheduled or async** integration, rather than a sync REST call bound by the 5-minute limit.
6. **Status-aware callback:** different subject and recipients for success and error, with rejected invoices surfaced.
7. **Reprocessing story:** rejected rows remain in the interface. Correct them in Fusion and re-import, or purge and resend with new IDs.
8. **Least-privilege integration user:** UCM upload to the AP account, plus running Load Interface and Import Payables Invoices.

---

## 10. Connecting your trainings

| | **ESS exportBulkData** | **FBDI importBulkData** (this) | **HDL** |
|---|---|---|---|
| Direction | **Outbound** | **Inbound** (ERP) | **Inbound** (HCM) |
| Who builds the zip | Fusion | **You** (OIC) | **You** (OIC) |
| Files | Output + `.log` | 2 CSVs (fixed names) + `.properties` | `.dat` files |
| Parameters | `parameterList` (**positional**) | `.properties` args (**positional**) | Inside the `.dat` |
| Adapter action | ERP: Query/Create… → `exportBulkData` | ERP: **Import Bulk Data** | HCM adapter: HDL |
| Completion | **Outbound event** + trigger filter | **Callback** + Switch filter | **Polling** (While + Wait) |
| Getting the files back | `getDocumentForDocumentId` → unzip → loop | Callback **provides** `ICSFile` directly | Status query |
| Integrations | 2 | **2** | 1 |
| Staging | — | Interface tables + rejections | HDL stage tables |

> **Interview gold:** "ESS export and FBDI import are mirror images on the same ErpIntegrationService: one pulls a file out, one pushes a file in. Both are asynchronous, so both use a second integration triggered by Fusion. My HDL integration instead polled with While + Wait, which is simpler but wasteful."

---

## 11. Situational and scenario questions

**Q1. What is FBDI, and why use it instead of the REST API?**
File-Based Data Import: bulk loading through CSVs in a zip. REST suits small, real-time, record-by-record work. FBDI suits volume, with built-in staging, validation and rejection handling.

**Q2. Explain the two stages of FBDI.**
*Load Interface File for Import* loads the CSVs into interface tables. *Import Payables Invoices* validates them and creates invoices in the base tables, and rejected rows keep their reasons.

**Q3. What three values does every AP header need from your side, and where do they come from?**
Business Unit, Import Set and Source, from a lookup keyed by the integration identifier, so they can change per environment without code changes. They must already exist in Fusion.

**Q4. Why must the CSV names be exactly `ApInvoicesInterface.csv` and `ApInvoiceLinesInterface.csv`?**
The load job identifies each file by name to know which interface table and control file to use. A different name isn't loaded.

**Q5. How did you create the CSV schema?**
I copied the column names from the FBDI template, removed the `*` (it's invalid in XML element names), replaced tabs with commas, saved it as `.txt`, and used it as a sample delimited document with rec/recSet, comma, UTF8, enclosed by `"`, and terminated by end-of-line.

**Q6. Why "optionally enclosed by `\"`"?**
So values containing commas stay in one column. Otherwise every following column shifts.

**Q7. How do headers and lines link?**
Through Invoice ID. Headers get `xsd:integer($vInvoiceId) + position()` (101, 102…). In the loop, `vInvoiceId` increments before writing each invoice's lines, so the lines get the same 101, 102….

**Q8. Why is the header file written once but the lines file inside a loop with Append?**
Headers map one-to-one with the invoices array, so one map writes all rows. Lines are nested per invoice and need that invoice's ID, so I loop and append. Without append, each iteration would overwrite the file.

**Q9. Why `xsd:integer($vInvoiceId)`?**
`vInvoiceId` is a string (`'100'`). Casting it to an integer makes the addition numeric.

**Q10. Explain your Invoice Type logic.**
Using `xsl:choose`: when `invoiceAmount < 0` (written `&lt;` because XSLT is XML), the type is CREDIT, otherwise STANDARD. Literals must be quoted: `select="'CREDIT'"`.

**Q11. Explain the conversion logic.**
For USD (the ledger currency) all three conversion fields are blank. For a foreign currency: if a rate is given, the type is User and the rate is the given one. Otherwise the type is Corporate, the rate is blank, and Fusion uses the corporate daily rate for the conversion date, which is today.

**Q12. User vs Corporate rate type?**
User means the supplier or system provides the rate. Corporate means Fusion takes the company's standard daily rate from GL for that date, which must exist or the invoice is rejected.

**Q13. Why check both `fn:exists(exchangeRate)` and `exchangeRate != ''`?**
The rate can be missing in two ways, with the field absent or present but empty. Both should mean "no rate provided".

**Q14. How did you test the mapper logic?**
With the mapper's test (▶) using dummy data: one USD invoice, one GBP without a rate, one with a rate, and a negative amount. That covers every branch before running end to end.

**Q15. What's in the properties file, and how did you find the arguments?**
Job path, job name (`APXIIMPT`), zip prefix, then 14 positional arguments. I ran Import Payables Invoices manually in Fusion and copied the parameters it received, so I knew the exact order: argument2 BU ID, argument8 Source, argument9 Import Set, argument12 Ledger ID, and so on.

**Q16. What if two arguments are swapped?**
The job runs with wrong values. For example, it looks for a source that doesn't exist, and imports nothing, often without an obvious error. Parameter order is positional, like ESS `parameterList`.

**Q17. Why must the zip prefix match the zip file name?**
The properties file's zip prefix identifies the data file, and in my design the same prefix is what Integration 2 filters on. All three must agree.

**Q18. Why zip `/home` but output to `/output`?**
Zip Files zips the whole directory. Writing the zip elsewhere avoids it including itself, and `/home` should only hold the three FBDI files.

**Q19. Import Bulk Data vs Send Files to ERP Cloud?**
Send Files only uploads to UCM. Import Bulk Data uploads, runs the load and import jobs, and supports callback.

**Q20. Why enable callback?**
So Fusion notifies OIC when the whole chain finishes. That's what triggers Integration 2. Without it, I'd have to poll.

**Q21. What does the caller receive, and why not the final result?**
The request ID (`process_id`) immediately. Load and import are asynchronous ESS jobs that can take minutes, so the result comes later through the callback.

**Q22. Why does Integration 2 need a filter?**
The callback fires for every Import Payables Invoices bulk import in the pod. The Switch on `starts-with(DOCUMENTNAME,'Jagan')` keeps only my loads.

**Q23. Filter in a Switch vs at the trigger: difference?**
A trigger filter stops unrelated messages from creating instances at all. A Switch still creates an instance that does nothing. The trigger filter saves instances and messages, and the Switch is easier to build and test.

**Q24. What are JOBS and CHILD in the callback?**
JOBS are the main ESS jobs in the chain (Load Interface File for Import, Import Payables Invoices). CHILD are their sub-jobs (like the transfer/load steps or the import report). Each has a name and status.

**Q25. How did you build the HTML table?**
I started `vTabData` as an empty string outside the loops. The outer for-each over JOBS appends a row per job and opens a child table. The inner for-each over CHILD appends child rows. Then I close the child table. Finally I pass `vTabData` into the notification body as a parameter.

**Q26. Why nested for-each?**
The data is two-level, with jobs that contain child jobs. It's the same pattern as invoices containing lines in Integration 1.

**Q27. Where do the attached logs come from?**
The ERP callback trigger provides the run's files as `ICSFile/FileReference`. Unlike ESS, I didn't need `getDocumentForDocumentId`.

**Q28. Summary status SUCCEEDED, but a business user says one invoice is missing. Why?**
The import job can succeed while rejecting individual invoices (invalid supplier site, missing corporate rate, amount mismatch). I'd check the Import Payables Invoices report in the attached zip and the interface rejections.

**Q29. Load succeeded, but nothing was imported at all. What do you check?**
The properties arguments (Source and Import Set positions), whether the CSV's Source and Import Set match those arguments, the BU name and ID consistency, and whether the Source exists in Fusion.

**Q30. How do you correlate Integration 1 and Integration 2?**
The request ID returned as `process_id` appears in the callback's job details, and the document (zip) name is shared. I'd add REQUESTID to the email table and use the zip name and Import Set as business identifiers.

**Q31. How would you reprocess rejected invoices?**
Correct them in Fusion and re-run the import, or purge the interface rows and resend corrected data with new IDs and a new Import Set.

---

## 12. Quick revision cheat sheet

```text
FBDI            = File-Based Data Import: ERP bulk INBOUND via CSVs in a zip
Stages          = Load Interface File for Import (CSV → AP_*_INTERFACE)
                  → Import Payables Invoices APXIIMPT (→ AP_INVOICES_ALL / LINES; rejects → AP_INTERFACE_REJECTIONS)
Mandatory 3     = Business Unit, Import Set, Source (lookup; must exist in Fusion)
Lookup          = lookupValue('Jagannath_Parameter_Values','Integration_ID', identifier,'ParameterN', default)

INT 1
Trigger         = REST POST /ap/invoice → response { process_id }
Variables       = vBusinessUnit, vImportSet, vSource, vWorkDir '/home', vInvoiceId '100',
                  vCurrDate '[Y0001]/[M01]/[D01]' (FBDI date format)
Schema          = template headers → remove * → tabs→commas → .txt; rec/recSet, comma, UTF8, ", ${eol}
Header CSV      = 'ApInvoicesInterface.csv', write once; invoices[] → rec[]
                  Invoice ID = xsd:integer($vInvoiceId) + position()
                  Invoice Type: amount < 0 → 'CREDIT' else 'STANDARD'   (quote literals!)
                  USD → no conversion; rate given → User + rate; no rate → Corporate (daily rate)
                  Conversion Date = today (non-USD); Payment Terms 'Immediate'
Lines CSV       = for-each invoices: vInvoiceId+1 → 'ApInvoiceLinesInterface.csv' APPEND
                  Invoice ID = $vInvoiceId, Line No = position(), Line Type, AMOUNT, Description
Properties      = 'APInvoice.properties': jobPath,APXIIMPT,zipPrefix,arg1..arg14 (POSITIONAL)
                  arg2 BU ID, arg8 SOURCE, arg9 IMPORT SET, arg12 LEDGER ID, arg14 = 1
Zip             = /home → /output/<prefix>_APInv.zip   (prefix = zipFilePrefix = Int 2 filter)
Invoke          = ERP adapter → Import Bulk Data → Import Payables Invoices → CALLBACK ON
                  map file name, file reference, file type; result → process_id

INT 2
Trigger         = ERP adapter callback (completion of FBDI import submitted via another integration)
Filter          = Switch: starts-with(DOCUMENTNAME,'Jagan')
HTML table      = vTabData='' → for-each JOBS (row + open child table)
                  → for-each CHILD (child rows) → close child table
Email           = HTML body with {P_SUM_STS} (SUMMARYSTATUS) + {P_TAB_DATA}; attach ICSFile (logs)

Must-check      = arg8←vSource / arg9←vImportSet, quoted XSLT literals, line Amount mapped,
                  same prefix in 3 places, lookup key = identifier, no silent BU default,
                  #NULL not 'null', SUCCEEDED ≠ zero rejections, colspan on <td>
Mirror of ESS   = ESS: exportBulkData + outbound event + manual download
                  FBDI: importBulkData + callback + files provided (ICSFile)
```

---