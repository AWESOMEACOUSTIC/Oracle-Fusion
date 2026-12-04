# BI Publisher + Oracle Integration Cloud (OIC): End-to-End Use Cases

> A study guide built around the same pattern as **AESH_SCHEDULE_APINV**:
> *problem → data model → template → report → OIC integration → interview questions.*
>
> Table and column names are from Oracle Fusion Cloud (ERP/HCM). Check them against the
> *Tables and Views* guide for your release before using them for real. Use the demo pod for practice only.

---

## Table of Contents

0. [Foundations you need for every use case](#0-foundations)
1. [Use Case 1: Supplier Invoice Statement PDF, emailed per supplier](#use-case-1)
2. [Use Case 2: Daily New Joiners CSV to a third-party SFTP (delta extract)](#use-case-2)
3. [Use Case 3: AR Overdue Invoice Reminders (read BIP data inside OIC)](#use-case-3)
4. [Use Case 4: Weekly Headcount Excel with multi-select parameters + error handling](#use-case-4)
5. [Use Case 5: Large GL Balance extract with chunked download (advanced)](#use-case-5)
6. [General interview question bank](#6-interview-bank)
7. [Troubleshooting cheat sheet](#7-troubleshooting)

---

<a id="0-foundations"></a>
## 0. Foundations

### 0.1 What BI Publisher (BIP) is in Fusion

BI Publisher is Fusion's reporting engine. A BIP **report** has two parts:

| Piece | File | What it holds |
|---|---|---|
| **Data Model** | `.xdm` | *What* data: SQL data sets, parameters, LOVs, groups, bursting |
| **Report** | `.xdo` | *How it looks*: layout templates (RTF, Excel, eText…), output formats, linked data model |

Both live in the **BI Catalog** (`https://<pod>/analytics` → Catalog). Custom work always goes under
**`/Shared Folders/Custom/...`**. Seeded folders get overwritten on upgrade.

### 0.2 The standard build order

```
1. Write & test SQL ──► 2. Data Model (.xdm) ──► 3. Save sample XML
                                                    │
4. Build template (RTF in Word + Template Builder) ◄┘
                                                    │
5. Create Report (.xdo), upload layout, set formats ◄┘
                                                    │
6. Test in BIP UI ──► 7. Call from OIC (runReport SOAP) ──► 8. Decode / deliver
```

### 0.3 Data Model essentials

- **Data set**: usually *SQL Query* against the Fusion schema (data source `ApplicationDB_FSCM`, `ApplicationDB_HCM`, or `ApplicationDB_CRM`, depending on the pillar).
- **Parameters**: SQL bind variables, `:P_NAME`. Types: Text, Date, Menu (LOV). Can be multi-select.
- **LOV**: a query that fills a parameter's dropdown.
- **Groups**: the structure of the XML output (`G_1`, or nested `G_HEADER` → `G_LINE`).
- **Output XML** always looks like:

```xml
<DATA_DS>
  <P_VENDOR_ID>300000047…</P_VENDOR_ID>   <!-- parameters echo here -->
  <G_1>
    <INVOICE_NUM>INV-1001</INVOICE_NUM>
    <AMOUNT>5000</AMOUNT>
  </G_1>
  <G_1> … </G_1>
</DATA_DS>
```

Useful SQL patterns:

```sql
-- Optional parameter (if not passed, ignore the filter)
AND (:P_STATUS IS NULL OR inv.status = :P_STATUS)

-- Multi-select parameter that also allows "All"
AND (COALESCE(NULL, :P_DEPT_ID) IS NULL OR paam.organization_id IN (:P_DEPT_ID))

-- Date-effective HCM tables (*_F, *_M): pick the row valid today
AND TRUNC(SYSDATE) BETWEEN t.effective_start_date AND t.effective_end_date
```

### 0.4 Template types

| Type | Built with | Best for |
|---|---|---|
| **RTF** | MS Word + *BI Publisher Template Builder* add-in | PDF/Word/Excel documents: statements, letters, invoices |
| **Excel template** | Excel + BIP Excel add-in | Formatted multi-sheet Excel output |
| **eText** | RTF tables with special command rows | Strict fixed-width or delimited bank/vendor files |
| **XPT** (Layout Editor) | Browser, drag and drop | Quick interactive layouts |
| *No template* | — | Raw data output (`xml`, `csv`) for integrations |

**Core RTF tags (form fields in Word):**

| Tag | Purpose |
|---|---|
| `<?for-each:G_1?>` … `<?end for-each?>` | Repeat a table row per record |
| `<?INVOICE_NUM?>` | Print a field |
| `<?if:AMOUNT_DUE>0?>` … `<?end if?>` | Condition |
| `<?sum(AMOUNT)?>` / `<?count(G_1)?>` | Aggregates |
| `<?format-number:AMOUNT;'999G999D00'?>` | Number format |
| `<?format-date:INVOICE_DATE;'DD-MON-YYYY'?>` | Date format |
| `<?for-each-group:G_1;./VENDOR_NAME?>` | Group in the template |
| `<?split-by-page-break:?>` | New page per group |

### 0.5 The OIC side: one SOAP service does most of the work

**Service:** `ExternalReportWSSService`

```
WSDL: https://<fa-host>/xmlpserver/services/ExternalReportWSSService?WSDL
```

**OIC connection:** SOAP Adapter → paste the WSDL → Security: **Username Password Token** → a
Fusion integration user who has BI roles and data access to the report's data.

**Operation `runReport`, request:**

```xml
<pub:runReport>
  <pub:reportRequest>
    <pub:attributeFormat>pdf</pub:attributeFormat>              <!-- pdf | xml | csv | xlsx | rtf -->
    <pub:attributeTemplate>Supplier_Statement</pub:attributeTemplate> <!-- layout name -->
    <pub:byPassCache>true</pub:byPassCache>
    <pub:flattenXML>false</pub:flattenXML>
    <pub:parameterNameValues>
      <pub:item>
        <pub:name>P_VENDOR_ID</pub:name>
        <pub:values>
          <pub:item>300000047626100</pub:item>                  <!-- repeat item for multi-select -->
        </pub:values>
      </pub:item>
    </pub:parameterNameValues>
    <pub:reportAbsolutePath>/Custom/AESH/Supplier Statement.xdo</pub:reportAbsolutePath>
    <pub:sizeOfDataChunkDownload>-1</pub:sizeOfDataChunkDownload> <!-- -1 = whole file in one response -->
  </pub:reportRequest>
  <pub:appParams/>
</pub:runReport>
```

**Response:**

```xml
<runReportResponse>
  <runReportReturn>
    <reportBytes>JVBERi0xLjQK…</reportBytes>   <!-- BASE64 of the output file -->
    <reportContentType>application/pdf</reportContentType>
    <reportFileID/>
  </runReportReturn>
</runReportResponse>
```

### 0.6 OIC building blocks you'll reuse

| Need | OIC tool |
|---|---|
| Run on a timer | **Scheduled integration** (Schedule trigger) |
| Remember a value between runs | **Schedule parameters** (e.g. `lastRunDate`) |
| Configuration outside code | **Lookups** + `lookupValue()` |
| Set variables | **Assign** |
| Loop on a condition | **While** |
| Loop over repeating XML | **For-Each** |
| Branching | **Switch** (routes + Otherwise) |
| Base64 → file | `decodeBase64ToReference(reportBytes)` |
| File → base64 | `encodeReferenceToBase64(fileRef)` |
| Read/write/zip temp files | **Stage File** |
| Email | **Notification** |
| Put files on a server | **FTP Adapter** (SFTP) |
| Errors | **Scope** + fault handler, **Global fault handler** |
| Find instances in Monitoring | **Tracking variables** (business identifiers) |

---

<a id="use-case-1"></a>
## Use Case 1: Supplier Invoice Statement PDF, emailed per supplier

> This is **exactly your AESH_SCHEDULE_APINV pattern**, written out from the start.

### 1.1 Problem statement

The AP team spends every Monday exporting invoice lists for key suppliers and emailing them by hand.
Suppliers keep asking: *"Which of our invoices are paid, and which are still open?"*

**Requirement:**
- Every Monday at 8 AM, for a **configurable list of suppliers**, generate a **PDF statement** of their invoices.
- Email each PDF to that supplier's contact.
- If a supplier name in the list doesn't exist in Fusion, email a *"Supplier Not Found"* alert.
- The business must be able to add or remove suppliers **without IT redeploying anything**.

### 1.2 Data model: `AESH_Supplier_Statement_DM.xdm`

**Parameter:** `P_VENDOR_ID` (Text)

```sql
SELECT  hp.party_name                         AS supplier_name,
        ps.segment1                           AS supplier_number,
        aia.invoice_num,
        aia.invoice_date,
        aia.invoice_currency_code             AS currency,
        aia.invoice_amount,
        NVL(aia.amount_paid, 0)               AS amount_paid,
        aia.invoice_amount - NVL(aia.amount_paid, 0) AS amount_due,
        DECODE(aia.payment_status_flag,
               'Y', 'Paid',
               'P', 'Partially Paid',
               'N', 'Unpaid')                 AS payment_status
FROM    ap_invoices_all  aia
JOIN    poz_suppliers    ps ON ps.vendor_id = aia.vendor_id
JOIN    hz_parties       hp ON hp.party_id  = ps.party_id
WHERE   aia.vendor_id = :P_VENDOR_ID
AND     aia.cancelled_date IS NULL
ORDER BY aia.invoice_date DESC
```

**Groups:** `G_1` holds one row per invoice.
Run the data model with a real `VENDOR_ID` → **Save As Sample Data**. You need this XML for the template.

### 1.3 Template: `Supplier_Statement.rtf`

In Word, use the Template Builder → *Load Sample XML* → build the layout:

```
┌──────────────────────────────────────────────────────────────┐
│  SUPPLIER STATEMENT                                          │
│  Supplier : <?SUPPLIER_NAME?>   (No. <?SUPPLIER_NUMBER?>)    │
│  Date     : <?format-date:sysdate();'DD-MON-YYYY'?>          │
├──────────┬────────────┬──────────┬──────────┬─────────┬──────┤
│Invoice # │ Date       │ Amount   │ Paid     │ Due     │Status│
├──────────┼────────────┼──────────┼──────────┼─────────┼──────┤
│<?for-each:G_1?><?INVOICE_NUM?> │ <?INVOICE_DATE?> │ … │ <?PAYMENT_STATUS?><?end for-each?> │
├──────────┴────────────┴──────────┴──────────┴─────────┴──────┤
│  Total Due: <?format-number:sum(G_1/AMOUNT_DUE);'999G999D00'?>│
└──────────────────────────────────────────────────────────────┘
```

Extra: highlight unpaid rows with `<?if:PAYMENT_STATUS='Unpaid'?>` (conditional formatting).

Note: `SUPPLIER_NAME` sits inside `G_1`. In the header (outside the loop), use `<?G_1[1]/SUPPLIER_NAME?>`, or move supplier details into a separate parent group in the data model.

### 1.4 Report: `/Custom/AESH/Supplier Statement.xdo`

- Data model: `AESH_Supplier_Statement_DM`
- Layout: upload `Supplier_Statement.rtf`, layout name **`Supplier_Statement`**
- Output formats: PDF (default), Excel
- Test in the BIP UI with a vendor ID. **The report is done.**

### 1.5 OIC integration: `AESH_SCHEDULE_APINV`

**Lookup `AESH_PARAM_VAL`:**

| Integration_ID | Parameter1 | Parameter2 |
|---|---|---|
| AESH_SCHEDULE_APINV | `Dell Inc.\|JBG\|Lee Supplies` | `a@x.com\|b@x.com\|c@x.com` |

**Flow:**

```
Schedule (Mon 08:00)
 └─ Assign1
     vSupplierList  = lookupValue('AESH_PARAM_VAL','Integration_ID',identifier,'Parameter1','')
     vEmailList     = lookupValue('AESH_PARAM_VAL','Integration_ID',identifier,'Parameter2','aesh@gmail.com')
     vSupplierCount = count(tokenize(vSupplierList,'\|'))
     vCurrIdx       = 1
 └─ While  number(vCurrIdx) <= number(vSupplierCount)
     ├─ Assign2
     │   vCurrSupplier = normalize-space(tokenize(vSupplierList,'\|')[number(vCurrIdx)])
     │   vCurrEmail    = normalize-space(tokenize(vEmailList,'\|')[number(vCurrIdx)])
     │   vCurrIdx      = vCurrIdx + 1
     ├─ Map → Invoke getSupplierID   (REST: GET /suppliers?q=Supplier='<vCurrSupplier>')
     └─ Switch
         ├─ count = 0  → Notification1 "Supplier Not Found" → To: vCurrEmail
         └─ Otherwise
              ├─ Map runReport      (SupplierId → P_VENDOR_ID, format pdf, path, template)
              ├─ Invoke runReport   (SOAP ExternalReportWSSService)
              ├─ Map savePDF        (decodeBase64ToReference(reportBytes))
              ├─ Stage File savePDF (write as Statement_<supplier>.pdf)
              └─ Notification2      (To: vCurrEmail, attach the PDF)
```

**Key mappings:**

| Target | Source / value |
|---|---|
| `getSupplierID / q` | `concat("Supplier='", $vCurrSupplier, "'")` |
| `parameterNameValues/item/name` | `'P_VENDOR_ID'` |
| `parameterNameValues/item/values/item` | `Items[1]/SupplierId` |
| `attributeFormat` | `'pdf'` |
| `attributeTemplate` | `'Supplier_Statement'` |
| `reportAbsolutePath` | `'/Custom/AESH/Supplier Statement.xdo'` |
| `sizeOfDataChunkDownload` | `-1` |

### 1.6 Edge cases

1. **Lists of different lengths** in the lookup → `vCurrEmail` is empty → the notification fails (To is mandatory). Validate before the loop: `count(tokenize(vEmailList,'\|')) = vSupplierCount`.
2. **Spaces around `|`** → name not found. Use `normalize-space()`.
3. **Index compared as text** → `'10' <= '3'` is true. Use `number()`.
4. **Apostrophe in a name** (`O'Brien`) breaks the `q` string. Use `replace(name,"'","''")`.
5. **Supplier with no invoices** → the PDF has an empty table. Decide: send it anyway, or skip (check whether `G_1` exists by using `xml` output first).
6. **Partial name match**: with `q=Supplier='X'` (exact match) this is OK. With `LIKE` you could get several matches; use `Items[1]`.

### 1.7 Interview questions (UC1)

1. **Why keep suppliers in a Lookup instead of hard-coding them?**
   Configuration changes without redeployment. The business edits the lookup, and the integration code stays the same.
2. **Why While and not For-Each here?**
   The list is a single delimited string, not a repeating XML element. For-Each needs a repeating node.
3. **What does `lookupValue()` take?**
   Lookup name, source column, source value, target column, default value.
4. **What does `runReport` return, and how do you turn it into a file?**
   Base64 in `reportBytes`. Use `decodeBase64ToReference()` → a file reference that can be attached, staged, or FTP'd.
5. **How do you prevent an infinite While loop?**
   Increment the counter in *every* pass, before any branching, and compare numerically.
6. **Why call REST getSupplierID first instead of passing the name to BIP?**
   To check that the supplier exists and send a clear alert, and to pass a stable ID (names aren't unique and can change).

---

<a id="use-case-2"></a>
## Use Case 2: Daily New Joiners CSV to a third-party SFTP (delta extract)

### 2.1 Problem statement

The company's badge/access-card vendor needs a daily file of **new joiners** (name, email, department,
job, hire date) so ID cards are ready on day 1. Today HR emails a spreadsheet, and people get missed.

**Requirement:**
- Daily at 6 AM, extract employees **hired since the last successful run** (delta, not the full population).
- Produce a **CSV**, named `NEW_JOINERS_YYYYMMDD.csv`, and put it on the vendor's **SFTP**.
- If the run fails, the next run must still pick up the missed hires.

### 2.2 Data model: `AESH_New_Joiners_DM.xdm`

**Parameters:** `P_FROM_DATE` (Date), `P_TO_DATE` (Date)
Note the **date format** set on the parameter (for example `yyyy-MM-dd`). OIC must send dates in exactly that format.

```sql
SELECT  papf.person_number,
        ppnf.first_name,
        ppnf.last_name,
        pea.email_address,
        TO_CHAR(ppos.date_start,'YYYY-MM-DD') AS hire_date,
        pd.name                                AS department,
        pj.name                                AS job
FROM    per_all_people_f        papf
JOIN    per_person_names_f      ppnf ON  ppnf.person_id = papf.person_id
                                     AND ppnf.name_type = 'GLOBAL'
                                     AND TRUNC(SYSDATE) BETWEEN ppnf.effective_start_date AND ppnf.effective_end_date
JOIN    per_periods_of_service  ppos ON  ppos.person_id = papf.person_id
JOIN    per_all_assignments_m   paam ON  paam.period_of_service_id = ppos.period_of_service_id
                                     AND paam.assignment_type = 'E'
                                     AND paam.primary_flag    = 'Y'
                                     AND paam.effective_latest_change = 'Y'
                                     AND TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
LEFT JOIN per_email_addresses   pea  ON  pea.email_address_id = papf.primary_email_id
LEFT JOIN per_departments       pd   ON  pd.organization_id = paam.organization_id
                                     AND TRUNC(SYSDATE) BETWEEN pd.effective_start_date AND pd.effective_end_date
LEFT JOIN per_jobs_f_vl         pj   ON  pj.job_id = paam.job_id
                                     AND TRUNC(SYSDATE) BETWEEN pj.effective_start_date AND pj.effective_end_date
WHERE   TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
AND     ppos.date_start >  :P_FROM_DATE
AND     ppos.date_start <= :P_TO_DATE
ORDER BY ppos.date_start
```

**HCM-specific concepts here:**
- `_F` tables are **date-effective** (they keep history by date ranges). `_M` tables are date-effective with **multiple changes per day**, so you filter `effective_latest_change = 'Y'`.
- `name_type = 'GLOBAL'` picks the global name format (one row per person).
- Primary assignment only (`primary_flag = 'Y'`) avoids duplicates for people with several assignments.

### 2.3 Template

Two options:

| Option | When |
|---|---|
| **No template, `attributeFormat = csv`** | The vendor accepts a plain CSV with column headers matching the SQL aliases. Simplest. |
| **eText (delimited) template** | The vendor needs exact headers, a trailer row with a record count, fixed column order, or a specific delimiter. |

eText concept (an RTF file containing tables): a *format setup* table (delimiter `,`, output character set) and a
*data* table that maps each output column to an XML element, plus an optional trailer row like `TOTAL,<count>`.

### 2.4 Report

`/Custom/AESH/New Joiners Extract.xdo`. Default output CSV. Test with a date range that has hires.

### 2.5 OIC integration: `AESH_NEW_JOINERS_SFTP`

**Schedule parameter:** `lastRunDate` (default `2026-01-01`). OIC remembers its value between runs.

```
Schedule (daily 06:00)
 └─ Assign
     vFromDate = $lastRunDate
     vToDate   = fn:format-dateTime(fn:current-dateTime(),'[Y0001]-[M01]-[D01]')
 └─ Scope "ExtractAndSend"
     ├─ Map → Invoke runReport
     │     P_FROM_DATE = vFromDate, P_TO_DATE = vToDate, format 'csv'
     ├─ Switch
     │   ├─ string-length(reportBytes) = 0 → (no hires) Assign: skip upload, still log
     │   └─ Otherwise
     │        └─ Map → Invoke FTP Write
     │              FileReference = decodeBase64ToReference(reportBytes)
     │              filename      = concat('NEW_JOINERS_', translate(vToDate,'-',''), '.csv')
     │              directory     = '/inbound/badges'
     ├─ Assign   lastRunDate = vToDate      ← ONLY after success
     └─ Fault handler → Notification to support (fault message + vFromDate/vToDate)
```

**Why move `lastRunDate` forward only at the end:** if the report or SFTP fails, the value stays where it was,
so tomorrow's run covers yesterday's window too. Nothing is lost. This is the standard delta pattern.

### 2.6 Edge cases

- **Date parameter format mismatch** → BIP ignores the parameter or errors. Match the data model's format exactly.
- **Back-dated hires** (entered today with a hire date last week) are missed if you filter on `date_start`. Fix: filter on `ppos.creation_date` / `last_update_date` for the delta, and output `date_start` as data.
- **Future-dated hires**: decide whether the vendor wants them in advance.
- **Duplicate files** after a rerun: include a run timestamp in the name, or have the vendor treat the file as an upsert.
- **Empty file**: send a header-only file, or nothing? Agree this with the vendor.

### 2.7 Interview questions (UC2)

1. **How do you build a delta (incremental) integration in OIC?**
   Schedule parameter `lastRunDate` → pass it as the from-date → update it only after success.
2. **What is the difference between `_F` and `_M` HCM tables?**
   `_F` = date-effective, one change per day. `_M` = multiple changes per day, so use `effective_latest_change='Y'`.
3. **CSV output: no template vs eText?**
   No template is fine for simple CSVs. eText gives exact control: headers, trailers, padding, fixed width.
4. **How does the FTP adapter take BIP output?**
   Map `decodeBase64ToReference(reportBytes)` to the write operation's file reference. No Stage File needed.
5. **The vendor says a person is missing from the file. How do you debug?**
   Check the instance's from/to dates in Monitoring → run the report in BIP with the same parameters → check the SQL filters (primary assignment, effective dates, back-dated hire).

---

<a id="use-case-3"></a>
## Use Case 3: AR Overdue Invoice Reminders (read BIP data inside OIC)

> New concept: this time BIP doesn't produce a document. It's a **data source**. OIC parses the XML and
> acts on **each row**.

### 3.1 Problem statement

The collections team chases overdue customer invoices by hand. They want an automatic reminder email to
each customer listing that customer's overdue invoices and the total, every weekday.
Customers with no email on file should be routed to the collections team.

### 3.2 Data model: `AESH_AR_Overdue_DM.xdm`

**Parameter:** `P_DAYS_OVERDUE` (Text, default `0`)

```sql
SELECT  hca.account_number,
        hp.party_name                AS customer_name,
        (SELECT hcp.email_address
           FROM hz_contact_points hcp
          WHERE hcp.owner_table_name  = 'HZ_PARTIES'
            AND hcp.owner_table_id    = hp.party_id
            AND hcp.contact_point_type = 'EMAIL'
            AND hcp.primary_flag      = 'Y'
            AND hcp.status            = 'A'
            AND ROWNUM = 1)          AS customer_email,
        aps.trx_number,
        TO_CHAR(aps.due_date,'YYYY-MM-DD') AS due_date,
        TRUNC(SYSDATE) - aps.due_date      AS days_overdue,
        aps.invoice_currency_code          AS currency,
        aps.amount_due_remaining
FROM    ar_payment_schedules_all aps
JOIN    hz_cust_accounts         hca ON hca.cust_account_id = aps.customer_id
JOIN    hz_parties               hp  ON hp.party_id         = hca.party_id
WHERE   aps.class  = 'INV'
AND     aps.status = 'OP'
AND     aps.amount_due_remaining > 0
AND     TRUNC(SYSDATE) - aps.due_date > NVL(:P_DAYS_OVERDUE, 0)
ORDER BY hca.account_number, aps.due_date
```

**Group break (important):** in the data model's diagram view, create a parent group on
`ACCOUNT_NUMBER, CUSTOMER_NAME, CUSTOMER_EMAIL` and a child group for the invoice columns. You can also add
a group-level aggregate `SUM(AMOUNT_DUE_REMAINING)` as `CS_TOTAL_DUE`.

Resulting XML:

```xml
<DATA_DS>
  <G_CUSTOMER>
    <ACCOUNT_NUMBER>1001</ACCOUNT_NUMBER>
    <CUSTOMER_NAME>Acme Corp</CUSTOMER_NAME>
    <CUSTOMER_EMAIL>ap@acme.com</CUSTOMER_EMAIL>
    <CS_TOTAL_DUE>12500</CS_TOTAL_DUE>
    <G_INVOICE>
      <TRX_NUMBER>INV-501</TRX_NUMBER><DUE_DATE>2026-11-01</DUE_DATE>
      <DAYS_OVERDUE>33</DAYS_OVERDUE><AMOUNT_DUE_REMAINING>7500</AMOUNT_DUE_REMAINING>
    </G_INVOICE>
    <G_INVOICE> … </G_INVOICE>
  </G_CUSTOMER>
  <G_CUSTOMER> … </G_CUSTOMER>
</DATA_DS>
```

Save this as sample XML. **OIC needs it to understand the structure.**

### 3.3 Template

**None needed for OIC** (`attributeFormat = xml`). Optionally, add an RTF layout too, so the collections team can
run the same report in the BIP UI as a PDF. One data model can serve both needs.

### 3.4 OIC integration: `AESH_AR_OVERDUE_REMINDERS`

```
Schedule (Mon–Fri 09:00)
 └─ Map → Invoke runReport   (format 'xml', P_DAYS_OVERDUE = '0')
 └─ Stage File "ReadReport"  — Read Entire File
      • Configure File Reference = Yes
      • File Reference = decodeBase64ToReference(runReportReturn/reportBytes)
      • Schema = upload the sample XML (or XSD) from 3.2
 └─ Switch
     ├─ count(ReadReport/DATA_DS/G_CUSTOMER) = 0 → stop (nothing overdue)
     └─ Otherwise
          └─ For-Each  G_CUSTOMER  (current element: $cust)
               ├─ Assign  vTrack = $cust/ACCOUNT_NUMBER     (tracking variable)
               └─ Switch
                   ├─ $cust/CUSTOMER_EMAIL = '' → Notification to collections@company.com
                   │                               "No email for customer <name>"
                   └─ Otherwise → Notification to $cust/CUSTOMER_EMAIL
                         Subject: concat('Overdue invoices – ', $cust/CUSTOMER_NAME)
                         Body:    You have {COUNT} overdue invoices totalling {TOTAL} {CUR}.
                         Params:  COUNT = count($cust/G_INVOICE)
                                  TOTAL = $cust/CS_TOTAL_DUE   (or sum($cust/G_INVOICE/AMOUNT_DUE_REMAINING))
                                  CUR   = $cust/G_INVOICE[1]/CURRENCY
```

### 3.5 Why this design

- **Group in the data model, loop in OIC**: one email per customer, not one per invoice.
- **For-Each** fits because `G_CUSTOMER` is a repeating XML element. (Compare UC1, where While was needed.)
- **Stage File with a file reference** turns the base64 report into typed XML that the mapper and For-Each can use.

### 3.6 Edge cases

- **Mixed currencies** for one customer → a single total is wrong. Group by customer + currency.
- **Very large output** → reading the whole file uses a lot of memory. Use *Read File in Segments* in Stage File, or filter more in SQL.
- **Duplicate reminders every day** → consider a "last reminded" rule (only 7, 15, 30 days overdue) in SQL.
- **Element names change** if someone edits the data model → the integration breaks silently. Freeze the data model, or version it.

### 3.7 Interview questions (UC3)

1. **How do you process BIP data row by row in OIC?**
   `attributeFormat = xml` → `decodeBase64ToReference` → Stage File *Read Entire File* with a sample XML or XSD → For-Each.
2. **For-Each vs While: when do you use each?**
   For-Each iterates over a repeating node in a payload. While iterates on a condition (counters, delimited strings, polling).
3. **Where should grouping happen, SQL, data model, or OIC?**
   As early as possible: SQL or data model group breaks. OIC should orchestrate, not crunch data.
4. **What is a tracking variable for?**
   A business identifier (e.g. customer number) shown in Monitoring, so you can find a specific instance.
5. **How do you handle a report that returns no rows?**
   Check `count(G_...) = 0` before the loop, or check for an empty `reportBytes` for other formats.

---

<a id="use-case-4"></a>
## Use Case 4: Weekly Headcount Excel with multi-select parameters + error handling

### 4.1 Problem statement

HR leadership wants a **weekly headcount Excel** for **selected departments** (the list changes each quarter),
emailed every Friday. When something fails, the support team must get an alert with the error details,
and leadership must not get a broken file.

### 4.2 Data model: `AESH_Headcount_DM.xdm`

**Parameters:**
- `P_DEPT_ID`: **Menu, multi-select**, LOV below, with *Can select all* enabled
- `P_AS_OF_DATE`: Date

**LOV `LOV_DEPARTMENTS`:**

```sql
SELECT name, organization_id
FROM   per_departments
WHERE  TRUNC(SYSDATE) BETWEEN effective_start_date AND effective_end_date
ORDER BY name
```

**Data set:**

```sql
SELECT  pd.name                 AS department,
        pj.name                 AS job,
        COUNT(DISTINCT paam.person_id) AS headcount
FROM    per_all_assignments_m paam
JOIN    per_departments       pd ON pd.organization_id = paam.organization_id
                                AND :P_AS_OF_DATE BETWEEN pd.effective_start_date AND pd.effective_end_date
LEFT JOIN per_jobs_f_vl       pj ON pj.job_id = paam.job_id
                                AND :P_AS_OF_DATE BETWEEN pj.effective_start_date AND pj.effective_end_date
WHERE   paam.assignment_type = 'E'
AND     paam.primary_flag    = 'Y'
AND     paam.assignment_status_type = 'ACTIVE'
AND     paam.effective_latest_change = 'Y'
AND     :P_AS_OF_DATE BETWEEN paam.effective_start_date AND paam.effective_end_date
AND     (COALESCE(NULL, :P_DEPT_ID) IS NULL OR paam.organization_id IN (:P_DEPT_ID))
GROUP BY pd.name, pj.name
ORDER BY pd.name, pj.name
```

`COALESCE(NULL, :P_DEPT_ID) IS NULL` is the standard trick for "if nothing (or All) is selected, don't filter".
A plain `:P_DEPT_ID IS NULL` can fail when several values are bound.

### 4.3 Template: `Headcount.rtf` → output **xlsx**

- Group by department: `<?for-each-group:G_1;./DEPARTMENT?>` … department subtotal `<?sum(current-group()/HEADCOUNT)?>` … `<?end for-each-group?>`
- Grand total: `<?sum(G_1/HEADCOUNT)?>`
- In report properties, enable the **Excel (xlsx)** output format. (For multiple sheets or Excel formulas, use an Excel template instead.)

### 4.4 OIC integration: `AESH_WEEKLY_HEADCOUNT`

**Lookup `AESH_PARAM_VAL`:** Parameter1 = `300000001|300000002|300000003` (department IDs),
Parameter2 = `hr.lead@x.com`

```
Schedule (Fri 17:00)
 └─ Assign  vDeptList = lookupValue(...,'Parameter1','')
            vTo       = lookupValue(...,'Parameter2','aesh@gmail.com')
            vAsOf     = format-dateTime(current-dateTime(),'[Y0001]-[M01]-[D01]')
 └─ Scope "BuildAndSend"
     ├─ Map → Invoke runReport   (format 'xlsx', multi-value P_DEPT_ID — see below)
     ├─ Map  → file ref = decodeBase64ToReference(reportBytes)
     ├─ Notification → To vTo, subject 'Weekly Headcount <vAsOf>', attach Headcount_<vAsOf>.xlsx
     └─ Fault Handler (Default)
          └─ Notification → To support@x.com
               Subject: 'AESH_WEEKLY_HEADCOUNT failed'
               Body: error code + reason from the fault object, instance id, vAsOf
```

**Mapping a multi-select parameter (the interesting part).** `values/item` must repeat once per department.
In the mapper's **code/XSLT view**:

```xml
<pub:item>
  <pub:name>P_DEPT_ID</pub:name>
  <pub:values>
    <xsl:for-each select="tokenize($vDeptList, '\|')">
      <pub:item><xsl:value-of select="normalize-space(.)"/></pub:item>
    </xsl:for-each>
  </pub:values>
</pub:item>
<pub:item>
  <pub:name>P_AS_OF_DATE</pub:name>
  <pub:values><pub:item><xsl:value-of select="$vAsOf"/></pub:item></pub:values>
</pub:item>
```

To mean "All departments", send **no** `values/item` for `P_DEPT_ID` (or omit the parameter), and the SQL's COALESCE trick returns everything.

### 4.5 Error handling layers in OIC

| Layer | Catches | Use for |
|---|---|---|
| **Scope fault handler** | Errors inside that scope | Business-friendly alerts; continue or stop |
| **Global fault handler** | Anything not caught | Last-resort alert / logging |
| **Re-throw / Stop** | — | End the instance as *Failed* so Monitoring shows it |

**Good practice:** after sending the alert in the fault handler, **re-throw** (or don't swallow the error), so the
instance shows as **Failed**, not *Succeeded*. Otherwise nobody looking at Monitoring notices the problem.

### 4.6 Interview questions (UC4)

1. **How do you pass multiple values to a BIP parameter from OIC?**
   Repeat `values/item` under one `parameterNameValues/item`, usually with `xsl:for-each` over `tokenize()` in the XSLT view.
2. **How do you write SQL for an optional multi-select parameter?**
   `(COALESCE(NULL, :P) IS NULL OR col IN (:P))`
3. **RTF with xlsx output vs an Excel template?**
   RTF→xlsx is quick and gives a table. An Excel template gives real Excel features: multiple sheets, formulas, named ranges.
4. **What is the difference between a scope fault handler and the global fault handler?**
   Scope = local and specific, can recover. Global = catches everything else for the whole integration.
5. **Your fault handler sends an email, but the instance shows "Succeeded". Why, and is that OK?**
   The error was handled and not re-thrown. Usually not OK for monitoring, so re-throw after alerting.

---

<a id="use-case-5"></a>
## Use Case 5: Large GL Balance extract with chunked download (advanced)

### 5.1 Problem statement

The group consolidation tool needs **trial balances for all ledgers** each month end. The file can be
hundreds of MB. A single `runReport` with `sizeOfDataChunkDownload = -1` times out or runs into OIC message-size limits.

**Requirement:** extract the period's balances, download them safely, and deliver one CSV to SFTP.

### 5.2 Data model: `AESH_GL_Balances_DM.xdm`

**Parameters:** `P_PERIOD_NAME` (Text, e.g. `NOV-26`), `P_LEDGER_ID` (optional)

```sql
SELECT  gl.name                                   AS ledger,
        gcc.segment1 AS company, gcc.segment2 AS cost_center, gcc.segment3 AS account,
        gb.period_name,
        gb.currency_code,
        NVL(gb.begin_balance_dr,0) - NVL(gb.begin_balance_cr,0)   AS opening_balance,
        NVL(gb.period_net_dr,0)    - NVL(gb.period_net_cr,0)      AS period_activity,
        (NVL(gb.begin_balance_dr,0) - NVL(gb.begin_balance_cr,0))
      + (NVL(gb.period_net_dr,0)    - NVL(gb.period_net_cr,0))    AS closing_balance
FROM    gl_balances          gb
JOIN    gl_code_combinations gcc ON gcc.code_combination_id = gb.code_combination_id
JOIN    gl_ledgers           gl  ON gl.ledger_id            = gb.ledger_id
WHERE   gb.actual_flag  = 'A'
AND     gb.period_name  = :P_PERIOD_NAME
AND     (:P_LEDGER_ID IS NULL OR gb.ledger_id = :P_LEDGER_ID)
```

Performance tips for big data models: select only the columns you need, filter on indexed columns,
avoid functions on filtered columns, and test the SQL's run time in BIP first.

### 5.3 Template

No template. `attributeFormat = csv` (flat data, smallest output).

### 5.4 OIC design A: chunked download with `downloadReportDataChunk`

The same `ExternalReportWSSService` has an operation for downloading in pieces:

```
1. runReport   with sizeOfDataChunkDownload = 5242880 (≈5 MB, in bytes)
     → response contains reportFileID (and no full reportBytes)

2. While  vOffset != -1
     ├─ Invoke downloadReportDataChunk(fileID = reportFileID,
     │                                 beginIdx = vOffset,
     │                                 size     = 5242880)
     │     → reportDataChunk (base64), reportDataOffset (next offset; -1 when finished)
     ├─ Append the decoded chunk to the target file
     │     (Stage File write with "append", or FTP write in append mode)
     └─ Assign vOffset = reportDataOffset

3. Deliver the assembled file to SFTP
```

> ⚠️ Verify the exact field names and the "end" value (`-1`) against the WSDL on your pod before you build this.
> Each chunk is base64 of a slice of the raw file, so decode each chunk separately and append the bytes in order.

### 5.5 OIC design B: let Fusion do the heavy lifting (often better)

For really large volumes, Oracle's recommended pattern is **not** to pull data through OIC synchronously:

| Option | Idea |
|---|---|
| **BIP schedule + FTP/UCM delivery** | Schedule the report in BIP itself, with delivery straight to SFTP. OIC isn't in the data path at all. |
| **ESS job via ERP Integration Service** | Register the report as an ESS job → OIC calls `submitESSJobRequest` → polls `getESSJobStatus` (While loop with Wait) → downloads output with `downloadESSJobExecutionDetails` → delivers. Asynchronous and scales better. |
| **BICC** | For bulk data-warehouse-style extracts of standard objects. |

### 5.6 Interview questions (UC5)

1. **runReport fails for large outputs. What are your options?**
   Chunked download (`downloadReportDataChunk`), ESS job + async polling, BIP-native scheduled delivery, or BICC for bulk extracts.
2. **What does `sizeOfDataChunkDownload` do?**
   `-1` returns the whole file in one response. A positive number (bytes) switches to chunked mode and returns a file ID.
3. **How would you poll an ESS job in OIC?**
   While loop on status (not SUCCEEDED/ERROR) + Wait action between calls + a maximum number of attempts to avoid looping forever.
4. **Why is CSV better than XML for big extracts?**
   No tag overhead, so the file is much smaller and faster to transfer and parse.
5. **How do you tune a slow BIP data model?**
   Filter early on indexed columns, remove unused columns, avoid row-by-row scalar subqueries, check the SQL plan, use bind parameters.

---

<a id="6-interview-bank"></a>
## 6. General interview question bank

### BI Publisher

1. **What are the components of a BIP report?**
   Data model (.xdm: data sets, parameters, LOVs, groups, bursting) + report (.xdo: layouts, output formats).
2. **Where do you save custom reports and why?**
   `/Shared Folders/Custom`. Seeded folders are replaced on upgrade.
3. **What is bursting?**
   Splitting one report run into many outputs by a key (e.g. per supplier), each delivered to its own destination (email, FTP), defined by a bursting query in the data model.
4. **How do you build an RTF template?**
   Word + Template Builder add-in → load sample XML → insert fields, tables, for-each loops → preview → upload as a layout.
5. **What does `<?for-each-group?>` do, vs a group break in the data model?**
   Groups at render time in the template, vs structuring the XML at data time. Data-model groups are reusable and lighter for the template.
6. **How do you handle optional parameters in SQL?**
   `(:P IS NULL OR col = :P)`. For multi-select: `(COALESCE(NULL,:P) IS NULL OR col IN (:P))`.
7. **What is a LOV, and how is it linked to a parameter?**
   A query (or fixed list) that fills a Menu-type parameter's dropdown.
8. **Report runs in BIP but returns nothing via OIC. Common causes?**
   Wrong parameter name (case-sensitive), wrong date format, integration user lacks data access, wrong `reportAbsolutePath`, cached result (`byPassCache`).

### OIC + BIP

9. **Which web service do you use to run BIP reports from OIC?**
   SOAP `ExternalReportWSSService` (`/xmlpserver/services/ExternalReportWSSService?WSDL`), operation `runReport`.
10. **Which security policy do you use on the SOAP connection?**
    Username Password Token, with a Fusion integration user that has the needed BI and data roles.
11. **What is in `reportBytes`, and what do you do with it?**
    Base64 output → `decodeBase64ToReference` → attach / stage / FTP, or Stage File read with a schema to parse it.
12. **Explain `parameterNameValues`.**
    A list of `item`s, each with a `name` and a `values` list of `item`s. Multi-select = several value items.
13. **Scheduled vs app-driven integration?**
    Scheduled = started by a timer (or Submit Now), can use schedule parameters. App-driven = started by an inbound request/event.
14. **What are schedule parameters?**
    Values stored between runs of a scheduled integration (e.g. `lastRunDate`) for delta processing.
15. **Lookup: what and why?**
    A key-value table in OIC used for configuration and code mapping (`lookupValue()`), editable without redeploying.
16. **Stage File operations you know?**
    Read entire file, read in segments, write file (and append), list files, zip/unzip, encrypt/decrypt.
17. **How do you make failures visible?**
    Scope + global fault handlers, alert notifications, re-throw so the instance shows *Failed*, tracking variables.
18. **How do you test an integration without spamming real users?**
    Point the lookup's email values at yourself, use a test SFTP folder, and use Submit Now with test parameter values.
19. **The same integration must run for different BUs with different settings. How?**
    Lookup rows keyed by BU, or schedule parameters, or separate schedules passing different parameter values.
20. **What do the tracking variables in the mapper sources do?**
    They're business identifiers for Monitoring search (primary + up to two more), set via the tracking configuration or an Assign.

### Scenario-based

21. **"The supplier says they never got the PDF." Walk me through it.**
    Monitoring → find the instance (tracking variable = supplier) → check the Switch path taken (found / not found) → check the notification recipient (`vCurrEmail`) → check the lookup alignment → check `reportBytes` wasn't empty.
22. **"After 10 suppliers were added, the integration stopped after the 3rd." Why?**
    String comparison of the index (`'10' <= '3'`). Fix with `number()`.
23. **"Customers received reminders twice today." Why?**
    Integration ran twice (schedule overlap or manual Submit Now), or the SQL has duplicate rows (missing effective-date/primary filters). Add idempotence, for example a "last sent" control.

---

<a id="7-troubleshooting"></a>
## 7. Troubleshooting cheat sheet

| Symptom | Likely cause | Fix |
|---|---|---|
| `reportBytes` empty | No data / parameter not applied | Run in BIP with the same values; check the parameter name case |
| *Report not found* / *InvalidParametersException* | Wrong `reportAbsolutePath` | Path must start at `/Custom/...` and end with `.xdo` |
| Wrong template used | `attributeTemplate` doesn't match the layout name | Use the layout **name**, not the file name |
| Date parameter ignored | Format mismatch | Send exactly the data model parameter's date format |
| Access denied | Integration user lacks BI role or folder permission | Grant BI roles + catalog permissions on the folder |
| Stale data | Cached result | `byPassCache = true` |
| Timeout on big report | Output too large for synchronous call | Chunked download / ESS / BIP-scheduled delivery |
| `q` error "Unable to create criteria item" (REST) | Attribute not queryable | Check `/describe` for `queryable: true` |
| Child rows cut short in REST `expand` | Top-level `limit` also caps children (framework v1) | Query the child endpoint with paging |
| While loop never ends | Counter not incremented on every path | Increment before the Switch; compare with `number()` |
| Notification fails "To required" | Empty email (lookup lists misaligned) | Validate list lengths; default/route to a support mailbox |

---