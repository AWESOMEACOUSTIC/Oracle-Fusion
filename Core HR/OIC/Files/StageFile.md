# Stage File Action in Oracle Integration (OIC): Complete Study Guide

> **Goal of this guide:** If an interviewer says *"Tell me about Stage File in OIC"*, you should be able to explain **what it is, why it exists, every operation, the limits, the gotchas, and a real project use case**, clearly and with confidence.

---

## Table of Contents

1. [What is Stage File? (The 30-second answer)](#1-what-is-stage-file-the-30-second-answer)
2. [Why do we need Stage File?](#2-why-do-we-need-stage-file)
3. [Core concepts you MUST know](#3-core-concepts-you-must-know)
4. [All Stage File operations, one by one](#4-all-stage-file-operations-one-by-one)
5. [Defining the file structure (Schema options)](#5-defining-the-file-structure-schema-options)
6. [Limits and numbers to remember](#6-limits-and-numbers-to-remember)
7. [Useful XPath functions with Stage File](#7-useful-xpath-functions-with-stage-file)
8. [Stage File vs FTP Adapter vs File Server](#8-stage-file-vs-ftp-adapter-vs-file-server)
9. [Use case: Payments file from ERP to Bank (end to end)](#9-use-case-payments-file-from-erp-to-bank-end-to-end)
10. [Bonus pattern: Stage File in FBDI integrations](#10-bonus-pattern-stage-file-in-fbdi-integrations)
11. [Best practices](#11-best-practices)
12. [Common mistakes and errors](#12-common-mistakes-and-errors)
13. [Interview questions and answers](#13-interview-questions-and-answers)
14. [Last-minute revision cheat sheet](#14-last-minute-revision-cheat-sheet)

---

## 1. What is Stage File? (The 30-second answer)

> **Stage File** is a built-in **action** in OIC orchestration integrations. You use it to **read, write, list, zip, unzip, encrypt and decrypt files** that are already inside OIC, in a temporary staging area (a virtual file system).
>
> It needs **no connection and no credentials**. It lets you **define the file format** (CSV, XML, JSON) so the content becomes structured data you can map. It also supports **chunked reading (Read File in Segments)**, so you can process files larger than the 10 MB message limit.

**Memorize this line:**
> "Stage File is OIC's in-memory/temporary file workbench. Adapters like FTP *bring files in and send files out*, and Stage File *does the work on the file in between*."

---

## 2. Why do we need Stage File?

Think of a file-based integration as a kitchen:

| Kitchen | OIC |
|---|---|
| Delivery truck brings raw vegetables | **FTP Adapter / REST attachment** brings the file into OIC |
| **Kitchen counter where you cut, cook and pack** | **Stage File action** reads, transforms, writes, zips and encrypts |
| Delivery truck takes the packed food out | **FTP Adapter / ERP Adapter / REST** sends the file out |

### Problems Stage File solves

1. **Parsing files into structured data.** A raw CSV is just text. Stage File converts it into XML records (`Recordset > Record > fields`) that you can map in the mapper.
2. **Large files (>10 MB).** OIC has a ~10 MB message limit. *Read File in Segments* reads the file in chunks of records, so files up to about 1 GB (CSV) can be processed.
3. **Building output files.** You can write records into a new file in a new format, appending chunk by chunk.
4. **Packaging and security.** You can zip files (for example for FBDI uploads) and PGP-encrypt them (for example for bank files) **without an external server**.
5. **Fewer network calls.** Writing record by record directly to FTP with "append" means one network call per record, which is slow. Oracle itself recommends writing to a **stage directory** first and then sending the final file in one go.

---

## 3. Core concepts you MUST know

### 3.1 It is an *Action*, not an *Adapter*
- Found in the **Actions** palette (with Assign, Switch, For-Each, Scope and others).
- **No connection** is configured. There are no credentials and no security policy.
- Available in **orchestration** integrations (scheduled and app-driven).

### 3.2 The file must already be *inside* OIC
Stage File cannot go to an FTP server by itself. The file must first be brought in by:
- **FTP Adapter**: *Download File* (to a download directory) or *Read File* (gives a file reference)
- **REST Adapter**: multipart attachments (trigger) or a stream reference (invoke response)
- **SOAP Adapter**: MTOM attachments
- **File Server action**, ERP/HCM adapters (for example a BIP report output or an extract download)
- A previous **Stage File Write / Zip / Unzip / Encrypt / Decrypt** (their outputs are file references too)

### 3.3 File Reference (very important)
- A **file reference** is a **pointer/handle** to file content stored inside OIC. It is **not** the content itself.
- Passing references around keeps the message payload tiny, even for big files.
- Most Stage File operations let you choose:
  **Configure File Reference = Yes**: give the reference
  **Configure File Reference = No**: give **file name + directory**
- Examples of where references come from: `ICSFile/fileReference` (from List Files or a Write), FTP Read output, REST `attachmentReference`, SOAP MTOM.

### 3.4 The staging area is temporary (scope-based)
- Files you **Write** with Stage File are **local/virtual files**.
- They live only **within the scope where they were created**. When the integration moves out of that scope (or the instance ends), they are **deleted automatically**.
- You **cannot browse** them like a real server. To keep a file, you must **send it out** (FTP, ERP, REST, File Server).
- Only the **Write File** operation creates new local files. Zip, Unzip, Encrypt and Decrypt also produce output files in the staging area.

### 3.5 Directory paths are *logical*
- You type paths like `/stage/payments/out`. They don't need to exist beforehand. They are virtual folders.
- Best practice: make them **unique per run** (for example add a timestamp or the instance ID) so files from different runs never mix.

### 3.6 Behind the scenes: NXSD
- When you upload a sample CSV, OIC generates an **NXSD (Native Format XSD)**. This schema tells OIC how to convert the flat text into XML, and back again.
- Interview keyword: *"Stage File uses an NXSD schema to translate native (flat) format to XML."*

---

## 4. All Stage File operations, one by one

OIC 3 (Gen3) gives **8 operations**:

| # | Operation | One-line purpose |
|---|---|---|
| 1 | **Read Entire File** | Read the whole file (< 10 MB) into structured data in one go |
| 2 | **Read File in Segments** | Read a large file in chunks of records (chunking) |
| 3 | **Write File** | Write records into a new file, or append to an existing staged file |
| 4 | **Zip File** | Zip a whole staged directory into one .zip |
| 5 | **Unzip File** | Extract a .zip into a staged directory |
| 6 | **Encrypt File** | PGP-encrypt a file (optionally sign it) |
| 7 | **Decrypt File** | PGP-decrypt a file (optionally verify the signature) |
| 8 | **List Files** | List the files in a staged directory, with their references |

> **Note:** PGP **Sign / Verify** are not separate operations. They appear as **options** inside Write/Encrypt (Sign) and Read/Decrypt (Verify).

---

### 4.1 Read Entire File

**When:** The file is small (**< 10 MB**) and you want all records at once.

| Property | Meaning |
|---|---|
| Configure File Reference | Yes = use a reference. No = give a file name |
| File Name / File Reference | Which file to read |
| Directory to read from | Staged directory (when using a file name) |
| Remove Trailer | *None*, *Last row*, or *Last n rows*. Useful when files end with a summary or trailer line |
| Decrypt Content | Decrypt while reading (choose the PGP private key) |
| Verify Content | Verify a PGP signature (enabled when Decrypt is selected) |
| Schema | CSV / XSD / sample XML / **sample JSON**, or opaque |

**Output:** a structured payload (for example `Recordset/Record[]`) that you loop over with **For-Each** or map directly.

**Error if too big:** `File size Exceeds threshold of 10MB`, so switch to **Read File in Segments**.

---

### 4.2 Read File in Segments (Chunking) ⭐ *Most asked in interviews*

**When:** Large files (> 10 MB, up to ~**1 GB CSV**), or whenever you want to process the file in batches.

**How it works:**
- OIC splits the file into **segments of N records** (the segment size).
- The Stage File action becomes a **scope/container** on the canvas. You drop actions *inside* it (Map, Invoke, Stage Write and so on), and they run **once per segment**.
- Inside, you get a variable (for example `$StageSegments`) that holds the records **of the current segment only**.

| Property | Meaning |
|---|---|
| Configure File Reference / File Name / Directory | Same as Read Entire File |
| **Segment Size** | Records per segment. **Minimum 200, maximum 2000**. OIC 3 recommends **2000** |
| **Sequential Processing** | Checkbox. If ticked, segments run **one after another, in order** |
| Remove Trailer | None / last row / last n rows |

**Parallel vs Sequential (important!):**
- By **default, segments can be processed in parallel**, which is faster.
- Processing becomes **sequential** (degree of parallelism = 1) when:
  1. You tick **Sequential Processing**, **or**
  2. You **update a variable declared outside** the stage action from inside it (for example a running total). OIC then shows the warning *"Stage File Read File in Segments includes action that will result in segments being processed sequentially."*
- Use sequential when **record order matters** (for example appending to one output file in the same order as the input).

**Restrictions:**
- **JSON and opaque schemas are NOT supported** for segmented reads (CSV/delimited and XML with a repeating batch element are fine). If you use them, you get a runtime error such as *"NXSD has infinite loop" / "Stage Read Failed"*.
- **Nested chunking is not allowed.** A child Stage File inside a segmented read cannot itself do another segmented read.

**How to get totals (sum/count) across segments without killing parallelism:**
Oracle's recommended pattern:
1. Inside the segment, compute `count(...Record)` and `sum(...Amount)` **for that segment**.
2. **Append** those per-segment results to a small temp file with a Stage Write.
3. After the loop, read that small file and **sum the per-segment values**.

---

### 4.3 Write File

**When:** You want to create an output file (CSV, fixed-length, XML, JSON or opaque) in the staging area.

| Property | Meaning |
|---|---|
| File Name | Output file name. Can be **dynamic** via the mapper/expression (for example with a date) |
| Output Directory | Staged directory to write into |
| **Append to Existing File** | Adds records to the end of the file if it already exists (classic use: inside segments) |
| Get file attributes value on mapper | Calculates **size and checksum**. **Off by default** because it is performance-heavy |
| Encrypt | PGP-encrypt while writing (select the **target's public key**) |
| Sign | PGP-sign while writing |
| Schema | Defines the output structure |

**Output:** `ICSFile` with `fileReference`, `filename` and `directory` (plus size/checksum if enabled). This **file reference** is what you pass to FTP Write, the ERP adapter and so on.

**Gotchas:**
- **There is no built-in header row.** For a CSV with column headings, write the header explicitly (a common approach: a first Write with a one-record "header" schema, then append the data).
- **Appending JSON or XML produces an invalid document** (two root elements). Append is meant for **flat files** (CSV, delimited, fixed-length).
- Be careful when **appending to the same file from parallel loops**. Use sequential processing so records aren't lost or reordered.

---

### 4.4 Zip File

**When:** You need one `.zip` containing one or more files. This is **very common for FBDI** (ERP/HCM bulk imports) and for sending many files together.

| Property | Meaning |
|---|---|
| File Name | Name of the zip to create (for example `ApInvoices.zip`) |
| Directory to zip | **Whole staged directory** that gets zipped |
| Output Directory | Where the zip is placed (**keep it different** from the directory being zipped) |
| Get file attributes value on mapper | Size and checksum |

**Output:** `ICSFile` with a **file reference** to the zip.
**Restriction:** Not available for files uploaded through the **Connectivity Agent**.

---

### 4.5 Unzip File

**When:** An inbound zip contains several files that you need to process individually.

| Property | Meaning |
|---|---|
| Configure File Reference | Yes = zip reference. No = zip file name + directory |
| Zip File Directory | Where the zip is (when using a name) |
| Directory to Unzip | Target staged directory for the extracted files |

**Typical pattern:**
`Unzip → List Files (on unzip dir) → For-Each file → Read`
**Restriction:** Connectivity Agent files can be unzipped **only via a file reference**.

---

### 4.6 Encrypt File

**When:** A partner (for example a bank) wants files **PGP-encrypted**.

| Property | Meaning |
|---|---|
| File Reference / File Name / Output Directory | Input and output |
| PGP Key | Key used for encryption |
| Sign Content | Optionally sign the file as well |
| Max size | **1 GB** |

**PGP rule you must say correctly in an interview:**
| Action | Key used |
|---|---|
| **Encrypt** | **Receiver's PUBLIC key** |
| **Decrypt** | **Your own PRIVATE key** |
| **Sign** | **Your own PRIVATE key** |
| **Verify signature** | **Sender's PUBLIC key** |

PGP keys are uploaded in OIC under **Settings → Certificates** (type: PGP).
**Keep the input and output paths different**, otherwise OIC reads and writes the same file at the same time and can corrupt it.

---

### 4.7 Decrypt File

**When:** An inbound file is PGP-encrypted (for example a bank statement `.pgp`).

| Property | Meaning |
|---|---|
| File Reference / File Name / Output Directory | Input and output |
| PGP Key | Your **private key** |
| Verify Content | Optionally verify the sender's signature |
| Max size | **1 GB** |

> Tip: For small files you can skip a separate Decrypt and use **Decrypt Content** directly in **Read Entire File**.

---

### 4.8 List Files

**When:** You need to know what files exist in a staged directory, for example after an FTP *Download File* or after *Unzip*.

| Property | Meaning |
|---|---|
| Directory to list files from | Staged directory |
| File Pattern | Wildcard filter, for example `*.csv` or `Payments_*.txt` |
| List Files Recursively | Include sub-directories |
| Get file attributes value on mapper | Size and checksum |

**Output:** `ICSFiles/ICSFile[]`, where each has a `fileReference`, `filename` and `directory`. Loop with **For-Each** and read each file.
**Restriction:** Files uploaded through the **Connectivity Agent** can't be listed.

---

## 5. Defining the file structure (Schema options)

Schema configuration appears for **Read** and **Write** operations.

**First question OIC asks:** *"Do you want to specify the structure for the contents of the file?"*
- **No → Opaque schema.** The file is treated as a binary blob (PDF, PNG, ZIP, pass-through copy). You **can't map fields**, only move the file around.
- **Yes → choose one of:**

| Format option | Use it for | Segments supported? |
|---|---|---|
| **Sample delimited document (CSV)** | CSV, pipe, tab, semicolon, space-delimited files | ✅ Yes |
| **XML schema (XSD)** | When you have an XSD (or a ZIP of nested XSDs). Pick the root element and optionally a **Repeating Batch Element** for chunking | ✅ Yes (with a batch element) |
| **Sample XML document** (single or no namespace) | When you only have a sample XML | ✅ Yes (with a batch element) |
| **Sample JSON document** | JSON files | ❌ **No.** Read Entire File and Write File only |

### CSV schema settings (know these!)
| Setting | Meaning |
|---|---|
| Delimited data file | Drag and drop a sample. **First row is treated as the column header** |
| **Record Name** | Name of each repeating row element (for example `Payment`) |
| **Recordset Name** | Root element (for example `Payments`) |
| Field Delimiter | Single space, comma, semicolon, tab, or pipe |
| Character Set | Encoding used when reading the sample (for example UTF-8) |
| **Optionally Enclosed By** | For example `"`, so `"Mumbai, India"` stays one field |
| **Mark All As Optional** | By default all fields are **mandatory**. Tick this so empty values don't fail. At least one field must remain mandatory |
| Data types | You can set a type per column |

**Resulting structure example:**
```xml
<Payments>             <!-- Recordset Name -->
  <Payment>            <!-- Record Name (repeats) -->
    <PaymentId>P001</PaymentId>
    <VendorName>ABC Traders</VendorName>
    <Amount>15000.50</Amount>
  </Payment>
  ...
</Payments>
```

**Schema rules:**
- Schema names must **not contain special characters** such as `#`, or activation fails.
- Two stage actions with **different structures** must not share the **same root element name/namespace**. Keep them unique (for example `Payments` vs `BankPayments`).

---

## 6. Limits and numbers to remember

| Item | Value |
|---|---|
| Read Entire File | **< 10 MB** |
| Read File in Segments | CSV files up to **~1 GB** |
| Segment size | **Min 200, Max 2000** records (Gen3 recommended: **2000**) |
| Encrypt / Decrypt max file size | **1 GB** |
| JSON in segmented read | ❌ Not supported |
| Opaque schema in segmented read | ❌ Not supported |
| Nested chunking | ❌ Not allowed |
| Connection needed | ❌ None |
| Staged file lifetime | Until the integration leaves the scope where it was created |

> Limits can change between OIC releases. Always mention *"as per current Gen3 documentation"* in interviews. It shows maturity.

---

## 7. Useful XPath functions with Stage File

| Function | Use |
|---|---|
| `oraext:encodeReferenceToBase64(fileReference)` | Converts a staged file (for example a zip) into a **Base64 string**. Used when an API expects Base64 content, for example the ERP `importBulkData` SOAP payload |
| `oraext:decodeBase64ToReference(base64String)` | Converts Base64 content received from an API **into a file reference**, which you can then Stage Read/Write/Unzip |
| `xp20:format-dateTime(fn:current-dateTime(), "[Y0001][M01][D01]")` | Builds dynamic file names such as `BANKPAY_20261214.txt` |
| `count($StageRead/.../Record)` | Number of records (in a segment, only that segment's count) |
| `sum(...Amount)` | Total of a column |
| `concat()` | Build dynamic directory/file names |

---

## 8. Stage File vs FTP Adapter vs File Server

| Point | **Stage File (Action)** | **FTP Adapter** | **File Server (OIC's built-in SFTP)** |
|---|---|---|---|
| What is it? | Action for processing files inside OIC | Adapter that talks to **external** FTP/SFTP servers | SFTP server **embedded in OIC** |
| Connection needed? | ❌ No | ✅ Yes | Uses the File Server action/connection |
| Location of files | Temporary virtual staging area | Remote server | Persistent storage inside OIC |
| Persistence | **Temporary** (deleted after scope) | Permanent on the server | Permanent until deleted |
| Parse file to structured data? | ✅ Yes (CSV/XML/JSON schemas) | ✅ Read File (small files) | Via Stage File afterwards |
| Large file chunking | ✅ Read in Segments | ❌ (download, then stage) | ❌ (then stage) |
| Zip/Unzip | ✅ Both | Unzip option on download | ❌ |
| PGP Encrypt/Decrypt | ✅ | ✅ (some operations) | ❌ (use Stage File) |
| Typical role | **Process** | **Bring in / send out** | **Store / exchange with partners** |

**Interview line:**
> "FTP Adapter and File Server are about *where* the file lives. Stage File is about *what we do* with the file inside the integration."

---

## 9. Use case: Payments file from ERP to Bank (end to end)

### 9.1 Business scenario

Every night, **Oracle ERP** drops a supplier payments file on an **SFTP** server:
`/erp/outbound/payments/Payments_20261214.csv`

The **bank** needs:
1. A **pipe-delimited** file in its own format, with a **header record**
2. Only payments with **status = APPROVED**
3. Amounts formatted with **2 decimals**
4. The file must be **zipped** and **PGP-encrypted** with the **bank's public key**
5. Uploaded to the bank's SFTP: `/bank/inbound/`
6. After success, the source file is moved to `/erp/outbound/payments/archive/`

The file can have **100,000+ rows (> 10 MB)**, so we must use **Read File in Segments**.

### 9.2 Sample input file (ERP)
```csv
PaymentId,VendorId,VendorName,BankAccount,IFSC,Amount,Currency,PaymentDate,Status
P001,V100,ABC Traders,123456789012,HDFC0001234,15000.5,INR,2026-12-14,APPROVED
P002,V101,XYZ Supplies,987654321098,ICIC0005678,8200,INR,2026-12-14,REJECTED
P003,V102,"Sharma & Sons, Pune",555566667777,SBIN0009999,42000.75,INR,2026-12-14,APPROVED
TRL,3
```
*(Note the trailer `TRL,3` on the last line, and the vendor name with a comma inside quotes.)*

### 9.3 Expected output file (Bank)
```
H|COGNIZANTCORP|20261214|INR
D|P001|ABC Traders|123456789012|HDFC0001234|15000.50
D|P003|Sharma & Sons, Pune|555566667777|SBIN0009999|42000.75
```
Final file sent: `BANKPAY_20261214.zip.pgp`

### 9.4 Integration flow diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│  SCHEDULE TRIGGER  (Daily 11:30 PM)                                        │
└───────────────┬──────────────────────────────────────────────────────────┘
                ▼
   [1] ASSIGN  → v_runId, v_inDir, v_outDir, v_zipDir, v_encDir, v_fileName
                ▼
   [2] FTP: Download File  (ERP SFTP → OIC dir v_inDir, pattern Payments_*.csv)
                ▼
   [3] STAGE: List Files  (v_inDir, *.csv)  →  ICSFiles/ICSFile[]
                ▼
   [4] STAGE: Write File  (HEADER record → v_outDir/BANKPAY_<date>.txt)
                ▼
   [5] FOR-EACH ICSFile ───────────────────────────────────────────────┐
   │        ▼                                                          │
   │   [6] STAGE: Read File in Segments (fileReference, CSV schema,    │
   │        segment size 2000, Remove Trailer = Last row, Sequential)  │
   │   │        ▼                                                      │
   │   │   [7] MAP  (filter Status='APPROVED', format to bank layout)  │
   │   │        ▼                                                      │
   │   │   [8] STAGE: Write File (APPEND → BANKPAY_<date>.txt)         │
   │   └── end segments                                                │
   └──────────────────────────────────────────────────── end for-each ─┘
                ▼
   [9]  STAGE: Zip File      (zip v_outDir  →  v_zipDir/BANKPAY_<date>.zip)
                ▼
   [10] STAGE: Encrypt File  (zip reference, Bank PUBLIC key → v_encDir)
                ▼
   [11] FTP: Write File      (encrypted fileReference → Bank SFTP /bank/inbound)
                ▼
   [12] FTP: Move File       (source file → /erp/outbound/payments/archive)
                ▼
   [13] Notification (success email with record count)

   ⚠ Scope Fault Handler → notification email to support + rethrow/stop
```

### 9.5 Step-by-step configuration

#### Step 0: Prerequisites
- Two **FTP connections**: `ERP_SFTP` and `BANK_SFTP` (SFTP, port 22, credentials/keys).
- Upload the **bank's PGP public key** under **Settings → Certificates → Upload → Type: PGP → Public**.
- Create a **Scheduled Integration**: `ERP_TO_BANK_PAYMENTS`.

#### Step 1: Assign variables
| Variable | Expression (idea) |
|---|---|
| `v_runId` | `xp20:format-dateTime(fn:current-dateTime(), "[Y0001][M01][D01][H01][m01][s01]")` |
| `v_date` | `xp20:format-dateTime(fn:current-dateTime(), "[Y0001][M01][D01]")` |
| `v_inDir` | `concat("/stage/", $v_runId, "/in")` |
| `v_outDir` | `concat("/stage/", $v_runId, "/out")` |
| `v_zipDir` | `concat("/stage/", $v_runId, "/zip")` |
| `v_encDir` | `concat("/stage/", $v_runId, "/enc")` |
| `v_fileName` | `concat("BANKPAY_", $v_date, ".txt")` |

> **Why unique directories?** Each run gets its own folders, so files never mix. Also, **Zip zips the entire directory**, so the output folder must contain only the files you want inside the zip.

#### Step 2: FTP Adapter, Download File
- Operation: **Download File**
- Input directory: `/erp/outbound/payments`
- File name pattern: `Payments_*.csv` (or mapped dynamically)
- Download directory: `$v_inDir` (mapped)

#### Step 3: Stage File, List Files
- Directory: `$v_inDir`
- File Pattern: `*.csv`
- Output: `ICSFiles/ICSFile` (each with `fileReference`, `filename`, `directory`)

#### Step 4: Stage File, Write File (header record)
- File name: `$v_fileName`, Output directory: `$v_outDir`
- Schema: a CSV sample with **one record** (pipe delimiter), for example `RecType|Company|FileDate|Currency`
- Mapping: `RecType = "H"`, `Company = "COGNIZANTCORP"`, `FileDate = $v_date`, `Currency = "INR"`
- **Append: unchecked** (this creates the file)

> Why a separate write? Stage Write has **no built-in header support**, so we write the header first and then append the details.

#### Step 5: For-Each over files
- Repeating element: `ICSFiles/ICSFile`
- Current element name: `currentFile`

#### Step 6: Stage File, Read File in Segments
| Field | Value |
|---|---|
| Configure File Reference | **Yes** → `$currentFile/fileReference` |
| Segment Size | **2000** |
| Sequential Processing | ✅ **Checked** (the bank file must keep input order, and we append to one file) |
| Remove Trailer | **Last row** (drops `TRL,3`) |
| Schema | Sample delimited (CSV) |
| Record Name / Recordset Name | `Payment` / `Payments` |
| Field Delimiter | Comma |
| Optionally Enclosed By | `"` (keeps `"Sharma & Sons, Pune"` as one field) |
| Mark All As Optional | ✅ |

#### Step 7: Map (inside the segment), the transformation
Map from the **segment's records** to the **bank detail schema**:

```text
Target: BankPayments/BankPayment   (for-each over $StageSegments/.../Payment
                                      with filter [Status = 'APPROVED'])

RecType      = "D"
PaymentRef   = PaymentId
Beneficiary  = VendorName
AccountNo    = BankAccount
IFSC         = IFSC
Amount       = format-number(Amount, '0.00')     → 15000.5 → 15000.50
```

Filter expression in the for-each (mapper → developer view):
```xpath
$StageSegments/nsmpr1:Payments/nsmpr1:Payment[nsmpr1:Status = 'APPROVED']
```

#### Step 8: Stage File, Write File (APPEND details)
| Field | Value |
|---|---|
| File name | `$v_fileName` (same as the header) |
| Output directory | `$v_outDir` |
| **Append to Existing File** | ✅ **Checked** |
| Schema | Pipe-delimited sample: `RecType\|PaymentRef\|Beneficiary\|AccountNo\|IFSC\|Amount` |

> The root element name here (`BankPayments`) must differ from the header schema root and the input schema root.

#### Step 9: Stage File, Zip File
- File name: `concat("BANKPAY_", $v_date, ".zip")`
- Directory to zip: `$v_outDir`
- Output directory: `$v_zipDir` ← **different from** `v_outDir`

#### Step 10: Stage File, Encrypt File
- File reference: output of Zip (`ICSFile/fileReference`)
- File name: `concat("BANKPAY_", $v_date, ".zip.pgp")`
- Output directory: `$v_encDir` ← **unique output path**
- PGP key: **Bank's public key**

#### Step 11: FTP Adapter, Write File (to Bank)
- Connection: `BANK_SFTP`, Operation: **Write File**
- Output directory: `/bank/inbound`
- Schema: **opaque / no structure** (we're only sending a binary file)
- Mapping: `FileReference ← Encrypt output fileReference`, `filename ← encrypted file name`

#### Step 12: FTP Adapter, Move File (archive source)
- From `/erp/outbound/payments/<filename>` to `/erp/outbound/payments/archive/<filename>`

#### Step 13: Error handling
- Wrap steps 2–12 in a **Scope**. In its **Fault Handler**:
  - Send an email with `$ScopeFault/errorCode`, `reason` and `details`
  - **Do NOT archive** the source file, so the next run (or a resubmit) can pick it up again
- Track key info in **Tracking fields / Activity stream logging** (for example the file name and run ID).

### 9.6 What this use case demonstrates (say this in an interview)
✅ File reference vs file name
✅ **List Files** after FTP download
✅ **Read in Segments** for large files, with sequential processing and Remove Trailer
✅ CSV schema with `Optionally Enclosed By` and Mark All As Optional
✅ Filtering and formatting in the mapper
✅ **Write with Append** + a separate header write
✅ **Zip**, then **PGP Encrypt** with the right key
✅ Sending the final file reference with FTP Write, and archiving
✅ Unique staging directories per run + fault handling

### 9.7 How to explain this in 60 seconds (interview script)
> "In one integration I designed, ERP dropped a nightly payments CSV on SFTP and the bank needed it in a pipe-delimited format, zipped and PGP-encrypted. It was a scheduled integration. I used the FTP adapter to download the file into OIC, then a Stage File **List Files** to get file references. Because the file could exceed 10 MB, I used **Read File in Segments** with a segment size of 2000, sequential processing to preserve order, and 'Remove Trailer' to drop the trailer row. Inside each segment, I filtered approved payments, formatted amounts, and used a Stage **Write with Append** to build the bank file. Since Write doesn't support headers, I wrote the header record first. Then I used Stage **Zip** and **Encrypt** with the bank's public PGP key, pushed it with FTP Write, archived the source, and wrapped everything in a scope with a fault handler that sends alerts and leaves the source unarchived for reprocessing."

---

## 10. Bonus pattern: Stage File in FBDI integrations

This is directly relevant to **Oracle Fusion ERP/HCM** projects.

**FBDI (File-Based Data Import)** needs the data as **CSV files in a ZIP**, uploaded to UCM and then imported with an ESS job.

```
Source data (DB / REST / FTP file)
      ▼
Stage Write  → ApInvoicesInterface.csv        ┐  same staged
Stage Write  → ApInvoiceLinesInterface.csv    ┘  directory
      ▼
Stage Zip    → ApInvoices.zip   (zip that directory)
      ▼
ERP Cloud Adapter → "Import Bulk Data into Oracle ERP Cloud"
      (pass the zip's FILE REFERENCE; the adapter handles UCM upload + ESS import)
      ▼
(Optional) Callback integration → read the import status / errors
```

**Key points:**
- Use the **exact column order** of the FBDI template (the CSV has **no header row** in FBDI. This fits nicely with Stage Write, which has no header).
- If you call `ErpIntegrationService.importBulkData` via **SOAP directly**, convert the zip with `oraext:encodeReferenceToBase64(zipFileReference)`.
- HCM uses **HDL (.dat files)** in a similar way: Stage Write a `.dat` → Zip → HCM Adapter (Import Bulk Data into HCM).

---

## 11. Best practices

1. **Use file references, not raw content.** Pass references between actions to keep payloads small.
2. **Unique staging directories per run** (timestamp or instance ID), so there are no collisions or mixed files.
3. **Separate input/output directories** for Zip, Encrypt and Decrypt.
4. **Segment size 2000** (Gen3 recommendation) unless the records are very wide.
5. **Prefer parallel segments.** Only use sequential when order matters or you must append to a single file.
6. **Don't update outer variables inside segments** unless needed (it forces sequential). Use the "write per-segment totals to a temp file" pattern instead.
7. **Mark All As Optional** for CSV schemas when fields can be blank.
8. **Use `Optionally Enclosed By = "`** for real-world CSVs (names with commas).
9. **Don't append JSON/XML.** Append only flat files.
10. **Turn on "Get file attributes" only when needed** (it's slow).
11. **Write to stage first, then FTP once.** Don't append to FTP record by record.
12. **Archive or move the source only after success.** Keep failed files for reprocessing.
13. **Keep schema root names unique** across stage actions, and **avoid special characters** in schema names.
14. Add **tracking fields** (file name, run ID, record count) for monitoring.

---

## 12. Common mistakes and errors

| Symptom / Error | Cause | Fix |
|---|---|---|
| `File size Exceeds threshold of 10MB` | Read Entire File on a big file | Use **Read File in Segments** |
| `NXSD has infinite loop` / `Stage Read Failed` | JSON or opaque schema used with segmented read | Use CSV, or XML with a repeating batch element |
| Integration activation fails | Special characters (`#`) in the schema name, or duplicate root element/namespace across stage actions | Rename, and make root names unique |
| Output file missing records / jumbled | Parallel segments appending to one file | Tick **Sequential Processing** |
| Invalid XML/JSON output | Used **Append** with XML/JSON | Build the full document, then write once |
| Fields shift / wrong column values | Commas inside values | Set **Optionally Enclosed By = "** |
| Runtime failure on blank fields | Fields mandatory by default | **Mark All As Optional** |
| Zip contains unexpected files / zip inside itself | Zip output dir = directory being zipped, or a reused dir | Separate, unique directories |
| Corrupted encrypted file | Same input and output path in Encrypt/Decrypt | Use different output directories |
| "File not found" in a later step | File created in an inner scope and used outside it | Staged files die with their scope, so restructure or send the file out within the scope |
| Can't List/Zip agent files | Connectivity Agent restriction | Use a file reference where supported, or move the file via the adapter first |
| CSV has no header row | Stage Write has no header support | Write the header explicitly first, then append |

---

## 13. Interview questions and answers

### 🟢 Basic

**Q1. What is the Stage File action in OIC?**
A built-in action in orchestration integrations that processes files inside OIC's temporary staging area. It can read (entire or in segments), write, zip, unzip, encrypt, decrypt and list files. It needs no connection.

**Q2. Is Stage File an adapter? Does it need a connection?**
No. It's an **action**, not an adapter. It needs no connection, credentials or security policy.

**Q3. What operations does Stage File support?**
Read Entire File, Read File in Segments, Write File, Zip File, Unzip File, Encrypt File, Decrypt File, List Files (8 in Gen3). Sign and Verify are options within those operations.

**Q4. Can Stage File fetch a file from an FTP server directly?**
No. The file must already be inside OIC, for example downloaded by the FTP adapter, received as a REST/SOAP attachment, or produced by a previous stage action.

**Q5. What is a file reference?**
A pointer/handle to file content stored in OIC. Passing the reference instead of the content keeps payloads small, and most stage operations and adapters accept it.

**Q6. Where are staged files stored, and for how long?**
In a temporary virtual staging area inside OIC. They exist only within the scope where they were created and are deleted automatically when the integration leaves that scope or the instance ends. You can't browse them.

**Q7. What file formats can Stage File understand?**
Delimited (CSV, pipe, tab and so on) via a sample file, XML via an XSD or sample XML, JSON via a sample JSON, or opaque (no structure, for binary files).

**Q8. What is an opaque schema?**
Choosing "No" for structure. The file is treated as binary. You can move, zip or send it, but you can't map its fields. It's used for PDFs, images, zips and pass-through copies.

### 🟡 Intermediate

**Q9. What's the difference between Read Entire File and Read File in Segments?**
Read Entire File loads the whole file in one go (< 10 MB) and supports JSON. Read File in Segments splits the file into chunks of 200–2000 records, processes each chunk inside the action's scope, handles large files (~1 GB CSV), and doesn't support JSON or opaque schemas.

**Q10. How do you process a 200 MB CSV file in OIC?**
Download it into OIC (FTP Download), then use Stage File **Read File in Segments** with the file reference and a segment size of ~2000. Process each segment inside (map, write/append, or invoke the target), then zip or send the output.

**Q11. What is segment size? What are its limits?**
The number of records per chunk. Minimum 200, maximum 2000. Gen3 recommends 2000.

**Q12. Are segments processed in parallel or sequentially?**
In parallel by default. They become sequential if you tick *Sequential Processing*, or if you update a variable declared outside the stage action from inside it (OIC shows a warning).

**Q13. How do you calculate a total amount or count across all segments?**
Updating an outer variable forces sequential processing, so the better way is: inside each segment, compute the segment's count/sum and append it to a small staged file. After the loop, read that file and sum it up.

**Q14. Can we read a JSON file larger than 10 MB with Stage File?**
Not with Read in Segments, because JSON isn't supported there. Options: ask the source to send CSV or XML instead, read XML with a repeating batch element, or have the source split the file.

**Q15. How do you add a header row to a CSV created with Stage Write?**
Stage Write has no built-in header support. Do a first Write with a one-record header schema (with literal column names), then Append the data records with the data schema.

**Q16. What does "Remove Trailer" do?**
It skips the last row or last *n* rows while reading. This is useful when files end with a trailer or summary line (for example `TRL,1500`) that doesn't match the record structure.

**Q17. What is "Optionally Enclosed By"?**
A CSV schema setting (usually `"`) so that a delimiter inside quotes is treated as part of the value, for example `"Sharma & Sons, Pune"`.

**Q18. Why use Stage Write and then FTP Write, instead of writing directly to FTP with append?**
Appending record by record to FTP makes one network call per write, which is slow and fragile. Writing to the stage directory is local and fast. You then send the final file in a single FTP call (Oracle's recommendation).

**Q19. How do you process multiple files inside a ZIP?**
Stage **Unzip** (by file reference) into a directory → Stage **List Files** on that directory → **For-Each** file → **Read** each (entire or segments).

**Q20. What does Zip File zip, a file or a directory?**
A whole **directory**. So put only the required files in that directory, and keep the zip's output directory different.

### 🔴 Advanced / Scenario-based

**Q21. Which PGP key do you use to encrypt a file for a bank? And to decrypt a file from the bank?**
Encrypt with the **bank's public key**. Decrypt with **our private key**. For signing, use our private key. For verifying the bank's signature, use the bank's public key. Keys are uploaded in Settings → Certificates (PGP).

**Q22. What is the max file size for Encrypt/Decrypt?**
1 GB (per current Gen3 docs).

**Q23. You get "NXSD has infinite loop / Stage Read Failed". Why?**
A JSON or opaque schema was used with Read File in Segments, which isn't supported.

**Q24. Integration activation failed after adding a second stage read with a different CSV. Why?**
Two stage actions with different structures share the same root element name/namespace, or the schema name has special characters. Make the root/recordset names unique.

**Q25. How do you send a staged zip to an API that expects Base64 content?**
Use `oraext:encodeReferenceToBase64(fileReference)` in the mapper. For the reverse (Base64 from an API to a file), use `oraext:decodeBase64ToReference()` and then a stage read.

**Q26. How is Stage File used in FBDI?**
Stage Write builds the interface CSVs (in the template's column order) in one directory, Stage Zip zips them, and the ERP Cloud Adapter's *Import Bulk Data* operation takes the zip's file reference (it uploads to UCM and runs the ESS import).

**Q27. What restrictions apply to files uploaded through the Connectivity Agent?**
List Files and Zip can't use them. Read (entire/segments) and Unzip can use them **only through a file reference**.

**Q28. A file written inside a scope isn't found later. Why?**
Staged files live only within the scope where they were created and are deleted when execution leaves it. Create them in the scope where they're used, or send them out before leaving the scope.

**Q29. What does "Get file attributes value on mapper" do, and why is it off by default?**
It calculates file **size and checksum**, which are available in the mapper. It is performance-intensive, so enable it only when you need it (for example to validate size or send a checksum to a partner).

**Q30. How would you make a file-based integration restartable/safe?**
Unique staging directories per run, a scope with a fault handler, archive/move the source only after success, tracking fields for file name and run ID, alert notifications, and, for very large files, write per-segment results so you can reconcile counts.

**Q31. Can Stage File be used in an app-driven integration?**
Yes. It is used in orchestration integrations, both scheduled and app-driven. For example, a REST trigger receives a multipart attachment and Stage File reads it using its attachment reference.

**Q32. Difference between Stage File, FTP Adapter and File Server?**
FTP Adapter connects to external servers to bring files in or send them out. File Server is OIC's embedded SFTP for persistent storage and exchange. Stage File is the temporary in-integration workbench for parsing, transforming, chunking, zipping and encrypting.

---

## 14. Last-minute revision cheat sheet

```
STAGE FILE = ACTION (not adapter) → no connection
Works on files ALREADY in OIC (FTP download, REST/SOAP attachment, previous stage)
Temporary, scope-based virtual files → auto-deleted

8 OPERATIONS
 Read Entire File    → < 10 MB, supports JSON, Remove Trailer, Decrypt+Verify
 Read in Segments    → large files (~1 GB CSV), 200–2000 records/segment (rec. 2000)
                       parallel by default; sequential if checkbox OR outer var updated
                       NO JSON, NO opaque, NO nested chunking
 Write File          → Append option, NO header support, don't append XML/JSON
                       Encrypt + Sign options, file attributes (size/checksum) optional
 Zip File            → zips a whole DIRECTORY; no agent files
 Unzip File          → by name or reference; agent files only by reference
 Encrypt / Decrypt   → PGP, max 1 GB, unique output path
 List Files          → pattern + recursive; returns ICSFile (fileReference, filename, directory)

PGP: Encrypt = receiver PUBLIC | Decrypt = my PRIVATE
     Sign    = my PRIVATE      | Verify  = sender PUBLIC
     Keys → Settings > Certificates (PGP)

SCHEMA: CSV sample | XSD | sample XML | sample JSON | opaque
 CSV: Record Name, Recordset Name, delimiter, Optionally Enclosed By ("),
      Mark All As Optional, first row = header
 Unique root names; no special chars (#) in schema names
 NXSD = native-format schema behind the scenes

FUNCTIONS: oraext:encodeReferenceToBase64 | oraext:decodeBase64ToReference

CLASSIC PATTERNS
 FTP Download → Stage List → For-Each → Stage Read (segments) → Map → Stage Write (append)
 Unzip → List → For-Each → Read
 Write CSVs → Zip → ERP Import Bulk Data (FBDI)
 Write → Zip → Encrypt → FTP Write (bank file)
```

---

### ✅ Self-check: can you answer these without looking?
1. Why can't you Read Entire File on a 50 MB file, and what do you use instead?
2. Name two things that make segment processing sequential.
3. How do you add a header to a CSV written by Stage File?
4. Which key encrypts a file for a partner?
5. What happens to staged files after the scope ends?
6. Why must the Zip output directory differ from the directory being zipped?
7. Which schema type is not supported in segmented reads?

If you can answer all 7 confidently, you're interview-ready on Stage File. 🚀

---
*Reference: Oracle Integration 3 documentation, "Process Files in Scheduled Integrations with a Stage File Action" and related topics. Limits are as documented at the time of writing and may change between releases.*