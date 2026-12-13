# BI Publisher (BIP) Report using OIC — Interview Prep Guide

> **Who this is for:** Aesh, explaining an OIC integration that runs a Fusion BI Publisher report through SOAP, reads its CSV or XML output, and returns employees as JSON. The interviewer has 20+ years of Fusion and OIC experience.
> **How to use it:** Learn the pitch (Part 1) and the "why" sections (Part 2) first. Then go through the build (Part 4), fix the issues in Part 6, and drill the Q&A in Part 8 out loud.

---

## Table of Contents

1. [The 60-second pitch](#1-the-60-second-pitch)
2. [Big picture: BIP, and why call it from OIC](#2-big-picture)
3. [BIP fundamentals you must know](#3-bip-fundamentals-you-must-know)
4. [Component-by-component walkthrough](#4-component-by-component-walkthrough)
5. [End-to-end runtime trace with examples](#5-end-to-end-runtime-trace)
6. [Things to fix in your build before the interview](#6-things-to-fix-in-your-build)
7. [Production hardening](#7-production-hardening)
8. [Situational and scenario questions with model answers](#8-situational-and-scenario-questions)
9. [Quick revision cheat sheet](#9-quick-revision-cheat-sheet)

---

## 1. The 60-second pitch

> "I built an **app-driven, synchronous REST integration** in OIC (`GET /emp/{format}`) that returns employee details (person number, full name, designation) as **JSON**. It takes optional **firstName / lastName** query parameters.
>
> First I **validate the format path parameter** with a **Throw New Fault** that is skipped when the format is `csv` or `xml`. I compute today's **effective date**, and I default the name filters to blank. Then I **invoke the BIP SOAP service `ExternalReportWSSService.runReport`** through a SOAP connection. I pass the **report path**, the **output format**, and **three parameters** (effective date, first name, last name).
>
> BIP returns the output as **Base64 `reportBytes`**. I **decode it into a file reference** in OIC's virtual file system. A **Switch** then picks the parser: for **CSV** I use a **Stage File Read** with a delimited schema, and for **XML** I use a **Stage File Read** with the report's XML schema (`DATA_DS`). Finally I **map the repeating rows to the JSON `emps` array** in the response.
>
> I chose BIP over the HCM REST APIs because one SQL query can **join workers, names, assignments and jobs** and return everything **in one call**. With REST that would be many paginated calls plus child-resource calls."

---

## 2. Big picture

### 2.1 What is BI Publisher in Fusion?

- **BI Publisher (BIP)** is Fusion's **reporting engine**. It runs **SQL against the Fusion database**, produces **XML data**, and optionally applies a **layout template** to render **PDF, Excel, RTF, CSV, HTML** and other formats.
- It is reached at `https://<pod>/xmlpserver/…` and exposes **SOAP web services**, so other systems (like OIC) can run reports programmatically.

### 2.2 Two ways OIC uses BIP (from your notes)

| Purpose | Output format | What OIC does with it |
|---|---|---|
| **Use the data** in the integration (transform, send to another system, return as API) | **xml** or **csv** | Decode → Stage File **Read** → map fields |
| **Deliver a document** (payslip, letter, report) | pdf / excel / rtf | Decode → **attach** to email / push to SFTP / upload somewhere. No parsing. |

Your integration is the **first pattern**: BIP as a **data source**.

### 2.3 "BIP can email reports itself. Why route through OIC?"

Your note said *"In BIP we hardcode the email address."* Be careful with that. **It's only half true**, and a senior interviewer may push back.

- A **simple BIP schedule** delivers to recipients you type in, which are **static**.
- But **BIP bursting** splits a report on a data element and delivers each piece to recipients that come **from the data itself** (a delivery SQL). So BIP **can** send dynamic emails. For example, each manager gets only their team's rows.

**Better answer:** use OIC when you need **orchestration beyond reporting**:

- Recipients or destinations come from **another system** or from business logic. Bursting only knows what's in Fusion's database.
- The output must be **transformed** or **combined with other sources** before sending.
- It goes to **APIs, SFTP, Object Storage or third-party apps**, not just email.
- You need **conditional logic, retries, error handling, monitoring**, a single audit trail, or an **API** the caller can hit on demand (like yours).

### 2.4 BIP vs Fusion REST GET APIs (core interview topic)

**Your example, made concrete.** Fetch person number, full name and designation for **2,000 employees**:

| Approach | Calls needed (roughly) |
|---|---|
| **REST** (`/hcmRestApi/resources/…/workers`) | Workers list is **paginated**: at most 500 records per call, so **≥ 4 calls**. Names and assignments are **child resources**, which means more calls, or `expand=` (heavier payloads). Designation might need **another resource** (jobs). That can grow to **hundreds or thousands of calls** if done per employee (the "N+1 problem"). |
| **BIP** | **1 call.** One SQL joins people, names, assignments and jobs, and returns all 2,000 rows. |

Fusion REST is built around paginating with `limit` and `offset`, and Oracle documents a **500-record-per-call** ceiling for its APIs (for example SCM). This is why REST is a poor fit for bulk extraction.

| | **BIP (SQL)** | **REST GET API** |
|---|---|---|
| Calls for bulk/joined data | ✅ **One call**, any joins | ❌ Many: pagination + child resources |
| Who writes the joins | ❌ **You**: SQL must be written and **tuned** | ✅ **Oracle**: joins and logic are built in |
| Knowledge needed | Fusion **table structure** (`PER_ALL_PEOPLE_F`, …) | Just the resource and its fields |
| Complex data (20–30 tables) | Hard to write and tune; risk of slow queries | Easy: Oracle handles it |
| Upgrade safety | Custom SQL can break if tables change | **Supported and versioned** contract |
| Data security | Raw SQL on base tables **bypasses role-based data security** unless you use **secured views** | Runs **as the user**, so data security is applied |
| Write operations | ❌ Read-only | ✅ POST/PATCH/DELETE |
| Best for | **Bulk / outbound / joined** data | **Real-time, few records, CRUD** |

> **One-liner to remember:** "BIP = one call, but **I** own the query. REST = Oracle owns the joins, but I pay in **number of calls**."

**Mention these REST tricks** to show balance: `expand=` (include child resources), `fields=` (fewer attributes), `q=` (filter on the server), `onlyData=true` (strips links), and `limit/offset/hasMore` (pagination).

### 2.5 Other outbound options (shows breadth)

| Tool | Use when |
|---|---|
| **BIP report** | Custom joined data, moderate volume, on demand |
| **HCM Extracts** | HCM-specific bulk outbound with delta/changes-only logic, delivered as files |
| **REST APIs** | Real-time, record-level reads and writes |
| **BICC** (BI Cloud Connector) | Very large bulk extraction to a data warehouse, mainly ERP/SCM |
| **ATOM feeds / Business events** | Near-real-time change notifications (new hire, termination…) |

### 2.6 Architecture diagram

```mermaid
flowchart LR
    A[Client] -- "GET /emp/{format}?firstName=&lastName=" --> B[OIC REST Trigger]
    B --> C{Throw fault unless<br/>format = csv or xml}
    C --> D[Assign: vEffDate,<br/>vFirstName, vLastName]
    D --> E[Switch: firstName exists?]
    E --> F[Switch: lastName exists?]
    F --> G[SOAP Invoke<br/>ExternalReportWSSService.runReport]
    G -- Base64 reportBytes --> H[Assign: decodeBase64ToReference]
    H --> I{format}
    I -- csv --> J[Stage File Read<br/>delimited schema]
    I -- xml --> K[Stage File Read<br/>XML schema DATA_DS]
    J --> L[Map → JSON emps]
    K --> L
    L --> M[Response]
```

---

## 3. BIP fundamentals you must know

### 3.1 Data Model vs Report

| Object | Extension | Contains |
|---|---|---|
| **Data Model** | `.xdm` | **SQL data sets**, **parameters** (`:P_FIRST_NAME`), LOVs, **groups** (hierarchy), bursting definition |
| **Report** | `.xdo` | Points to a data model, plus **layouts** (RTF / Excel / eText templates) and **allowed output formats** |

- `reportAbsolutePath` in `runReport` points to the **`.xdo` report**, not the data model. For example: `/Custom/Training/EMP_RPT.xdo`.
- Custom content lives under **`/Shared Folders/Custom`**. Oracle-delivered content should never be edited directly.

### 3.2 An example data model SQL (for your report)

```sql
SELECT papf.person_number   AS PERSON_NUMBER,
       ppnf.full_name       AS FULL_NAME,
       pjf.name             AS DESIGNATION
FROM   per_all_people_f        papf,
       per_person_names_f      ppnf,
       per_all_assignments_m   paam,
       per_jobs_f_vl           pjf
WHERE  ppnf.person_id         = papf.person_id
AND    ppnf.name_type         = 'GLOBAL'
AND    paam.person_id         = papf.person_id
AND    paam.primary_flag      = 'Y'
AND    paam.assignment_type   = 'E'
AND    paam.job_id            = pjf.job_id (+)
-- date-effective filtering: pick the row valid on the effective date
AND    TO_DATE(:P_EFF_DATE,'YYYY-MM-DD') BETWEEN papf.effective_start_date AND papf.effective_end_date
AND    TO_DATE(:P_EFF_DATE,'YYYY-MM-DD') BETWEEN ppnf.effective_start_date AND ppnf.effective_end_date
AND    TO_DATE(:P_EFF_DATE,'YYYY-MM-DD') BETWEEN paam.effective_start_date AND paam.effective_end_date
AND    TO_DATE(:P_EFF_DATE,'YYYY-MM-DD') BETWEEN pjf.effective_start_date (+) AND pjf.effective_end_date (+)
-- optional filters: blank parameter = no filter
AND    (ppnf.first_name = :P_FIRST_NAME OR :P_FIRST_NAME IS NULL)
AND    (ppnf.last_name  = :P_LAST_NAME  OR :P_LAST_NAME  IS NULL)
```

Concepts this example shows (expect questions on all of them):

- **Date-effective tables** (`_F`, `_M` suffix): one person has **many rows over time**. Without `:P_EFF_DATE BETWEEN start AND end` you get **duplicate rows**. That's why your integration computes **`vEffDate` = today**.
- **`_M` tables** (assignments) can have multiple changes on the same date. Real queries often add `effective_latest_change = 'Y'`.
- **Optional parameters** with `(col = :P OR :P IS NULL)`. That's why you default `vFirstName`/`vLastName` to blank: blank means "no filter".
- **Outer join `(+)`** on jobs, so employees **without a job** still appear.
- **Column aliases** become **CSV headers / XML element names**. Your OIC sample file must match them **exactly**.

### 3.3 What the output looks like

**CSV** (single group, flat):

```text
PERSON_NUMBER,FULL_NAME,DESIGNATION
1001,"Sharma, Riya",Software Engineer
1002,Arjun Rao,HR Manager
```

**XML** (BIP data XML, root `DATA_DS`, rows in group `G_1`):

```xml
<DATA_DS>
  <P_EFF_DATE>2026-12-13</P_EFF_DATE>
  <G_1>
    <PERSON_NUMBER>1001</PERSON_NUMBER>
    <FULL_NAME>Sharma, Riya</FULL_NAME>
    <DESIGNATION>Software Engineer</DESIGNATION>
  </G_1>
  <G_1>
    <PERSON_NUMBER>1002</PERSON_NUMBER>
    <FULL_NAME>Arjun Rao</FULL_NAME>
    <DESIGNATION>HR Manager</DESIGNATION>
  </G_1>
</DATA_DS>
```

> Notice `"Sharma, Riya"`: the name contains a comma, so CSV must **enclose** it in double quotes. Otherwise the parser splits it into two columns. See section 6.

### 3.4 CSV vs XML: when to use which (your notes, with an example)

**Rule:** **flat data → CSV. Hierarchical (parent → child → grandchild) → XML.**

**Example:** 2 departments, each with 3 employees.

CSV must **repeat the parent on every row**:

```text
DEPT,EMP
Finance,Riya
Finance,Arjun
Finance,Meera
HR,Kabir
HR,Neha
HR,Ishaan
```

XML writes the **parent once** and nests the children:

```xml
<G_DEPT><DEPT>Finance</DEPT>
  <G_EMP><EMP>Riya</EMP></G_EMP><G_EMP><EMP>Arjun</EMP></G_EMP><G_EMP><EMP>Meera</EMP></G_EMP>
</G_DEPT>
```

- **Single group (flat):** CSV is **smaller**, because there are no opening/closing tags on every value.
- **Multi-level hierarchy:** XML avoids repeating parent data, and **keeps the structure**, so you can map parent → child arrays directly in OIC. With many parent attributes and many children, XML can also be **smaller**.
- **XML is also safer for messy text** (commas, quotes, newlines inside values), because there are no delimiter problems.

### 3.5 The BIP SOAP services

| Service | Note |
|---|---|
| **`ExternalReportWSSService`** ← you used this | Credentials go in the **WS-Security header** (WSS), not the payload. This is the recommended service for runReport. |
| `PublicReportService` / `v2/ReportService` (older) | Username and password are passed **inside the SOAP body**, which is less secure |
| **`ScheduleReportWSSService`** | **Schedules** the report as a job. Oracle recommends it for **large data volumes**, because it allows longer query and processing timeouts. |

**`runReport` request** (what your mapper produces):

```xml
<pub:runReport xmlns:pub="http://xmlns.oracle.com/oxp/service/PublicReportService">
  <pub:reportRequest>
    <pub:attributeFormat>csv</pub:attributeFormat>
    <pub:parameterNameValues>
      <pub:item><pub:name>P_EFF_DATE</pub:name><pub:values><pub:item>2026-12-13</pub:item></pub:values></pub:item>
      <pub:item><pub:name>P_FIRST_NAME</pub:name><pub:values><pub:item>Riya</pub:item></pub:values></pub:item>
      <pub:item><pub:name>P_LAST_NAME</pub:name><pub:values><pub:item></pub:item></pub:values></pub:item>
    </pub:parameterNameValues>
    <pub:reportAbsolutePath>/Custom/Training/EMP_RPT.xdo</pub:reportAbsolutePath>
    <pub:sizeOfDataChunkDownload>-1</pub:sizeOfDataChunkDownload>
  </pub:reportRequest>
  <pub:appParams/>
</pub:runReport>
```

**Response:**

```xml
<runReportResponse>
  <runReportReturn>
    <reportBytes>UEVSU09OX05VTUJFUixGVUxMX05BTUUs...</reportBytes>   <!-- Base64 -->
    <reportContentType>text/plain</reportContentType>
  </runReportReturn>
</runReportResponse>
```

Key request fields:

| Field | Meaning |
|---|---|
| `attributeFormat` | Output type: `csv`, `xml`, `pdf`, `excel`, … The report must allow that format. Use **lowercase** values such as `csv` and `xml`. |
| `attributeTemplate` | Which layout to use (optional; otherwise the default layout) |
| `parameterNameValues/item` | One `item` per parameter. **`name` must match the data model parameter name exactly.** `values/item` holds the value (a parameter can take multiple values). |
| `reportAbsolutePath` | Catalog path to the `.xdo` |
| `sizeOfDataChunkDownload = -1` | Return the **whole output in one response**. A positive size returns a **file ID**, and you then pull pieces with `downloadReportDataChunk`, which is meant for very large documents. |

**Faults declared in the WSDL** (you selected them during invoke setup):

| Fault | Typical cause |
|---|---|
| `InvalidParameterException` | Wrong report path, a bad parameter name/value, or a format the report doesn't allow |
| `AccessDeniedException` | The integration user lacks BI roles or permission on the catalog folder |
| `OperationFailedException` | Report failed to run: SQL error, timeout, data too large |

---

## 4. Component-by-component walkthrough

### 4.1 REST trigger: `GET /emp/{format}`

| Setting | Value | Why |
|---|---|---|
| Method | **GET** | We are **reading** data. GET is safe and idempotent, with no request body. |
| Resource URI | `/emp/{format}` | `{format}` is a **template (path) parameter**. The caller chooses `csv` or `xml`. |
| Query parameters | `firstName`, `lastName` | **Optional filters**. Query params are the REST convention for filtering. |
| Response | JSON `{ "emps": [ { empNum, fullName, designation } ] }` | A clean, consumer-friendly contract. The caller never sees BIP. |

- **Path parameter vs query parameter:** path params **identify** a resource and are required. Query params **filter or modify** a request and are optional. That's why name filters are query params.
- Request and response on the same call means this is a **synchronous** integration, with the **300-second** limit (see section 7).
- **Design point to raise yourself:** the response is **JSON in both cases**, so `format` only changes **how OIC fetches from BIP**, not what the caller receives. In training this shows both parsing techniques. In production, OIC would usually **decide the format internally** and not expose it to callers.

### 4.2 Throw New Fault with a skip condition (input validation)

```
Code     : 'UNRECOGNIZED_FORMAT'
Reason   : concat('Format provided ', format, ' is unknown. Valid values are xml or csv')
Skip if  : (format = 'csv') or (format = 'xml')
```

- **How it works:** a Throw New Fault action **always throws unless its skip condition is true**. A valid format skips it. Anything else (`pdf`, `json`, `abc`) throws a fault immediately.
- **Why put it first?** **Fail fast**. Don't waste a BIP run (database load, time) on a request you'll reject anyway.
- **Why not a Switch?** A Switch + Throw also works. The skip condition is just **compact**: one action instead of two.
- The fault code and reason reach the caller as an error response, and are handled by a **fault handler / global fault handler** if you have one.

**Example:** `GET /emp/pdf` → fault `UNRECOGNIZED_FORMAT: Format provided pdf is unknown. Valid values are xml or csv`.

### 4.3 Assign: initialise variables

```xpath
vEffDate   = format-dateTime(current-dateTime(), '[Y0001]-[M01]-[D01]')   → '2026-12-13'
vFirstName = ""
vLastName  = ""
```

- **`vEffDate`:** Fusion HR tables are **date-effective**, so the query needs "as of which date". Today gives the **current** record. The **picture string** `[Y0001]-[M01]-[D01]` formats the date as `YYYY-MM-DD`, matching the `TO_DATE(:P_EFF_DATE,'YYYY-MM-DD')` in SQL. BIP parameters are passed as **strings**, so the format must match exactly.
- **Blank defaults:** if the caller doesn't send a filter, we still pass the parameter, **empty**. The SQL treats empty as "no filter". Initialising also guarantees the variable **exists** before it is used in the mapper.

### 4.4 Two Switches: `fn:exists(firstName)` / `fn:exists(lastName)`

- Query parameters are **optional**. If the caller doesn't send one, the element is **absent**. Reading an absent element is risky in mapping, so we **check first, then assign**.
- If it exists, `vFirstName = firstName`. Otherwise it stays `""`.
- ⚠️ **Edge case:** `?firstName=` (present but empty) passes `exists()` with an empty value. That's harmless here (empty = no filter), but a stronger check is:
  ```xpath
  string-length(normalize-space(/ns189:execute/ns189:QueryParameters/ns193:firstName)) > 0
  ```
- `= true()` is redundant, because `fn:exists()` already returns a boolean.
- **Alternative design** (good to mention): one Assign with an if-expression, or handle it directly in the mapper. Fewer actions, same result.

### 4.5 SOAP connection + Invoke `runReport`

- **Connection:** **SOAP Adapter** using the WSDL `https://<pod>/xmlpserver/services/ExternalReportWSSService?wsdl`, with security policy **Username Password Token** (WS-Security). Role: **Invoke**.
- **Why a generic SOAP adapter, not the HCM adapter?** BIP is exposed as a **standard SOAP web service**. The SOAP adapter just reads the WSDL. *(Teams also often use the ERP Cloud adapter's BIP-report capability. Know that it exists.)*
- **Service / operation:** `ExternalReportWSSService` → `runReport`, with `runReportInput` → `runReportOutput`.
- **Request-Response** message exchange is **synchronous**: OIC waits for BIP to finish and return the bytes.
- **Integration user** needs BI roles that allow it to **run the report** and **read the catalog folder** where it lives. Otherwise you get `AccessDeniedException`.

### 4.6 Mapper of `runReport`

| Target | Source |
|---|---|
| `attributeFormat` | the `format` path parameter (`csv`/`xml`) |
| `parameterNameValues/item` ×3 | **duplicated 3 times**, once per data model parameter: `P_EFF_DATE ← vEffDate`, `P_FIRST_NAME ← vFirstName`, `P_LAST_NAME ← vLastName` |
| `item/name` | **Literal** parameter name. It must match the data model **exactly** (case-sensitive). |
| `item/values/item` | The value |
| `reportAbsolutePath` | `/Custom/.../EMP_RPT.xdo` (better kept in a **lookup** than hardcoded) |
| `sizeOfDataChunkDownload` | `-1` → full output in one response |

> **Why duplicate the `item` node?** `parameterNameValues` is a **list**. Each parameter is one `item` with a name and values. Three parameters → three items. It's the same idea as duplicating `rec` in the HDL mapper: one target node per literal instance.

### 4.7 Assign: `decodeBase64ToReference`

```xpath
vReportOutput = oraext:decodeBase64ToReference($runReport/tns:runReportResponse/tns:runReportReturn/tns:reportBytes)
```

- **Why Base64?** SOAP/XML can't carry raw binary or arbitrary text safely, so BIP **encodes** the output in Base64.
- **What the function does:** decodes the Base64 string and **writes it as a file in OIC's virtual file system**, returning a **file reference** (a pointer).
- **Why a reference and not a string?** **Stage File Read** works on **files**, and references avoid holding big content in memory.
- **Limit to know:** OIC caps `encodeReferenceToBase64` and `decodeBase64ToReference` at **10 MB**, and Oracle Integration messaging has a **10 MB** message size limit. A large report breaks this design (see section 7).

### 4.8 Switch: `format = 'csv'` vs otherwise (`xml`)

The fault already guarantees the format is `csv` or `xml`, so **Otherwise = xml** (not pdf; see section 6).

#### Route 1: Stage File `readOutputCsv`

| Setting | Value | Why |
|---|---|---|
| Operation | **Read Entire File** | Small/medium output, read in one go |
| File reference | `vReportOutput` | The decoded BIP output |
| Remove trailer | None | BIP CSV has no trailer row |
| Structure | **Sample delimited document** (your `csv.txt`) | OIC generates the record schema |
| Record / RecordSet | `rec` / `recSet` | One `rec` per CSV row |
| Delimiter | `,` | BIP CSV is comma-delimited |
| Character set | UTF-8 | Handles non-English names |
| Optionally enclosed by | should be **`"`** | Handles commas inside values |
| Terminated by | `${eol}` | One record per line |
| **Column header ticked** | yes | **The first line is a header, not data.** Without it, "PERSON_NUMBER" would come out as an employee. |
| One column mandatory | e.g. PERSON_NUMBER | Every valid row must have a person number |

**Mapper (to trigger response):** `recSet/rec` (repeating) → `emps` (array), which creates a **for-each**.
`PERSON_NUMBER → empNum`, `FULL_NAME → fullName`, `DESIGNATION → designation`.

#### Otherwise: Stage File `readOutputXml`

| Setting | Value | Why |
|---|---|---|
| Operation | Read Entire File | |
| File reference | `vReportOutput` | |
| Structure | **Sample XML document (single or no namespace)** → `EMP_DM.xml` | BIP data XML has **no namespace** |
| Schema element | **`DATA_DS`** | The **root element** of BIP's data XML (default data set name) |

**Mapper:** `DATA_DS/G_1` (repeating group) → `emps`, with the same field mapping.

> **Why both routes end in the same JSON:** the **response contract stays stable** no matter how the data was fetched. That's loose coupling.

### 4.9 Business identifiers: `format`, `firstName`, `lastName`

- Instances become **searchable** in OIC monitoring, for example "show me all calls where firstName = Riya".
- **Primary identifier** should be a value that is **always present**. `format` is mandatory, so it's a better **primary** than the optional name fields.

---

## 5. End-to-end runtime trace

**Example 1: CSV, filtered**

```http
GET /ic/api/integration/v1/flows/rest/AESH_BIP_EMP/1.0/emp/csv?firstName=Riya
```

| # | Step | Result |
|---|---|---|
| 1 | Trigger | `format=csv`, `firstName=Riya`, no lastName |
| 2 | Throw fault | **Skipped** (csv is valid) |
| 3 | Assign | `vEffDate=2026-12-13`, names blank |
| 4 | Switch firstName | exists → `vFirstName=Riya` |
| 5 | Switch lastName | absent → stays `""` |
| 6 | runReport | BIP runs SQL with `P_FIRST_NAME=Riya`, `P_LAST_NAME=''` → Base64 CSV |
| 7 | Decode | `vReportOutput` = file reference |
| 8 | Switch | csv route → Stage File Read CSV |
| 9 | Map | rows → `emps` |

**Response**

```json
{
  "emps": [
    { "empNum": "1001", "fullName": "Sharma, Riya", "designation": "Software Engineer" }
  ]
}
```

**Example 2: invalid format**

```http
GET /emp/pdf
```

→ The fault is thrown before any BIP call: `UNRECOGNIZED_FORMAT`.

**Example 3: no filters, XML**

```http
GET /emp/xml
```

→ Both parameters blank → SQL returns **all** employees valid today → XML route → the full `emps` array.
⚠️ In a real tenant with lakhs of employees, this is exactly the call that **breaks size and time limits** (section 7).

---

## 6. Things to fix in your build

| # | Issue in notes/build | Why it matters | Fix |
|---|---|---|---|
| 1 | `decodeBase64ToReference(oraext:decodeBase64ToReference(...))`: **decoded twice** | The second call tries to decode a **file reference** as Base64, which gives an error or garbage | `oraext:decodeBase64ToReference($runReport/.../reportBytes)`, once |
| 2 | Notes say **"Otherwise (which is pdf)"** | Wrong: the fault already blocks pdf. Otherwise = **xml**. If you say "pdf" in the interview, it shows confusion. | "Otherwise handles xml" |
| 3 | `vlastName` vs `vLastName` | XPath variable names are case-sensitive, so this could be a different or undefined variable | Use one name |
| 4 | Fault reason concat has **no spaces** | Output: "Format providedpdfis unknown" | `concat('Format provided ', format, ' is unknown…')` |
| 5 | **Optionally enclosed by `''`** | Names like `Sharma, Riya` split into two columns | Use `"` (double quote) |
| 6 | Format is **case-sensitive** | `CSV` or `Xml` would be rejected | `lower-case(format) = 'csv'` in both the skip condition and the switch, and pass lowercase to BIP |
| 7 | `fn:exists()` lets `?firstName=` through | Fine here, but be ready to explain | `string-length(normalize-space(..)) > 0` |
| 8 | "In BIP we hardcode email" | Bursting supports **data-driven** recipients | Use the nuanced answer in section 2.3 |
| 9 | Report path hardcoded in the mapper | Paths differ by environment | Put it in a lookup |
| 10 | Sample CSV/XML headers vs report aliases | Mismatch → fields come out **empty**, with no error | Generate the sample **from the actual report output** |

---

## 7. Production hardening

### 7.1 Size and time limits

- Synchronous trigger → **300-second** limit. A slow BIP query times out for the caller.
- `decodeBase64ToReference` and OIC message size → **10 MB** each.
- `runReport` is interactive. For big volumes, Oracle points to **`ScheduleReportWSSService`**, which runs the report as a scheduled job with more generous query and processing timeouts.

**Better design for large data:**

1. A **scheduled** integration calls `ScheduleReportWSSService` (or a BIP schedule delivers to **UCM/SFTP**)
2. Poll the job status (the same polling idea as HDL)
3. Download the output as a file → Stage File **Read in segments** (chunks) → process in batches
4. Or use **HCM Extracts / BICC** for truly bulk data

### 7.2 Mandatory guardrails for a "get all employees" API

- **Require at least one filter**, or add **pagination parameters** (`limit/offset` passed into SQL with `OFFSET … FETCH NEXT … ROWS ONLY`)
- Return **HTTP 400** for bad input (not a generic 500), with a clear message

### 7.3 Fault handling

- Wrap `runReport` in a **Scope** with **fault handlers** for `AccessDeniedException`, `InvalidParameterException` and `OperationFailedException`. Return a meaningful error and notify support.
- Handle **zero rows**: return `{ "emps": [] }`, not an error.

### 7.4 Query performance

- Filter on **indexed** columns. Avoid functions on columns in WHERE (for example `UPPER(first_name)` disables the index unless there's a function-based index).
- Always apply **effective-date** conditions to avoid duplicates.
- Select only the columns you need.
- Test with **production-like volumes**.

### 7.5 Security

- Use a **dedicated integration user** with only the BI roles it needs.
- **Data security:** raw SQL ignores role-based data security. Use **secured list views** where the data is sensitive, or restrict the API to trusted callers.
- Never return sensitive fields (national ID, salary) unless the contract truly needs them.

### 7.6 Config externalisation

Move the report path, default format and email recipients into a **lookup**, so environment changes need no redeploy.

---

## 8. Situational and scenario questions

**Q1. Why BIP instead of the HCM REST API?**
One SQL call can join people, names, assignments and jobs, and return all rows. REST caps each call at 500 records and needs child-resource calls, so 2,000 employees could mean hundreds of calls. The trade-off is that I must write and tune the SQL myself.

**Q2. When would you choose REST over BIP?**
Real-time access to a few records, write operations, complex objects where Oracle's joins and logic save effort, and anywhere **data security and upgrade safety** matter more than call count.

**Q3. BIP can schedule and email reports. Why use OIC?**
A simple schedule has **static** recipients. **Bursting** can do data-driven delivery from Fusion data. I use OIC when the logic or recipients come from **outside Fusion**, when the output must be **transformed or combined**, when it goes to **APIs/SFTP/third parties**, or when I need orchestration, retries, monitoring and an **on-demand API**.

**Q4. What is `ExternalReportWSSService` and why not `PublicReportService`?**
Both run reports. The WSS service uses **WS-Security headers** for credentials. The older service passes the **password in the SOAP body**, which is less secure.

**Q5. Why is the report output Base64, and what does `decodeBase64ToReference` do?**
SOAP can't safely carry raw bytes, so BIP Base64-encodes them. The function decodes the string into a **file in OIC's virtual file system** and returns a **reference**, which Stage File can read.

**Q6. What does `sizeOfDataChunkDownload = -1` mean?**
Return the **entire output in one response**. Otherwise BIP returns a file ID, and you download chunks with `downloadReportDataChunk`.

**Q7. Why did you duplicate the `item` node three times?**
`parameterNameValues` is a list. Each data model parameter is one item (name + values). I have three: effective date, first name, last name.

**Q8. The report runs fine in BIP but OIC returns no rows. What do you check?**
(1) **Parameter names** in the mapper match the data model exactly. (2) Effective date **format** matches `TO_DATE`. (3) **Case** of the name filters. (4) The integration **user's data access** differs from mine. (5) The stage-file **schema headers** match the actual output. A mismatch gives empty fields silently.

**Q9. You get `AccessDeniedException`.**
The integration user lacks BI roles or **permissions on the catalog folder** holding the report. Grant the role or the folder permission.

**Q10. You get `InvalidParameterException`.**
Wrong `reportAbsolutePath` (missing `.xdo`, wrong folder), a wrong parameter name, or an **output format the report doesn't allow**.

**Q11. CSV vs XML: which and why?**
CSV for **flat, single-group** data: smaller, simpler. XML for **hierarchical** data (department → employees → assignments): no repeated parent data, the structure is preserved, and there are no delimiter issues with commas or quotes in values.

**Q12. A name like `Sharma, Riya` shifts all columns. Why?**
The comma inside the value is treated as a delimiter. Set **"Optionally enclosed by"** to `"` so quoted values are parsed as one field, or use XML.

**Q13. Why did you tick "Column Header"?**
BIP CSV's first line is the header. Without the setting, OIC treats it as a data row, and the response contains a fake employee called "PERSON_NUMBER".

**Q14. What is `DATA_DS` and `G_1`?**
`DATA_DS` is the **root element** of BIP's data XML. `G_1` is the default name of the **first data group** (one element per row). Nested groups become nested elements.

**Q15. Why compute the effective date?**
Fusion HR tables are **date-effective** (multiple rows per person over time). Without filtering on a date, you get duplicates or future/past records. Today returns the **current** state.

**Q16. Why is the effective date formatted as `[Y0001]-[M01]-[D01]`?**
BIP parameters are strings. The SQL converts them with `TO_DATE(:P_EFF_DATE,'YYYY-MM-DD')`, so OIC must send exactly that format.

**Q17. The caller omits `firstName`. What happens?**
`fn:exists` is false, so `vFirstName` stays blank. The SQL condition `(:P_FIRST_NAME IS NULL OR …)` treats blank as "no filter", so all first names are returned.

**Q18. Why validate the format with Throw New Fault before calling BIP?**
**Fail fast**: no wasted database load or time on an invalid request, and the caller gets a clear message. The skip condition makes it one action.

**Q19. A full-tenant call with 3 lakh employees times out or fails. Why, and how would you redesign?**
It hits the **300 s sync** limit and the **10 MB** decode/message limits. Redesign: a scheduled/async flow with `ScheduleReportWSSService` (or BIP delivery to UCM/SFTP), then read the file **in segments**. Or use HCM Extracts/BICC. If it must stay an API, **require filters or paginate in SQL**.

**Q20. Why the SOAP adapter and not the HCM adapter?**
BIP is a **standard SOAP web service**, so the SOAP adapter consumes its WSDL directly. The ERP Cloud adapter also offers BIP report capabilities. Either is acceptable. I used the WSDL to understand the raw contract.

**Q21. Why GET and not POST?**
We're **reading** data. GET is safe, idempotent and cacheable, and filters naturally fit query parameters. POST makes sense only when the filter payload is large or complex.

**Q22. Path parameter vs query parameter: why is `format` a path param?**
In this design it selects the representation, and it's required. Name filters are optional, so they're query params. *(Be honest: format could equally be a query parameter or an `Accept` header. And since the response is always JSON, in production OIC would choose the format internally.)*

**Q23. How do you handle the report returning zero rows?**
Return an **empty `emps` array** with 200 OK, not an error. "No match" is a valid result.

**Q24. Is your BIP query respecting data security?**
Raw SQL on base tables does **not** automatically apply role-based data security. For sensitive data, use **secured list views** or restrict who can call the API.

**Q25. How would you tune a slow BIP query?**
Filter on indexed columns, avoid functions on indexed columns, apply effective-date filters early, select only the needed columns, check the explain plan, and avoid unnecessary outer joins and DISTINCT.

**Q26. What if the report must email a PDF to a dynamic recipient through OIC?**
`attributeFormat = pdf` → `decodeBase64ToReference` → **Notification** with the file reference as the attachment, with recipients from the request or a lookup. No Stage File Read, because we don't parse a PDF.

**Q27. Data model vs report: which path do you pass?**
The **report (`.xdo`)** path. The report references the data model (`.xdm`) and defines the layouts and allowed formats.

**Q28. Why business identifiers, and which should be primary?**
They make instances searchable in monitoring. Primary should be **always present**, so `format`, not the optional names.

**Q29. How did you test?**
I ran the report in BIP first with the same parameters, then called the OIC endpoint with each scenario (csv, xml, invalid format, with and without filters, a name with a comma) and checked activity-stream payloads in monitoring.

**Q30. HCM Extracts vs BIP for outbound HCM data?**
HCM Extracts is HCM's **bulk outbound tool**, with built-in **change-only (delta) logic**, scheduling and delivery. BIP is a **custom SQL report**: flexible and quick for on-demand or joined data. Large recurring feeds to payroll or benefits vendors usually go through **Extracts**. Ad hoc or API-style reads usually go through **BIP**.

---

## 9. Quick revision cheat sheet

```text
BIP            = Fusion reporting engine: SQL → XML data → (layout) → csv/xml/pdf/excel
Objects        = Data Model (.xdm: SQL, params, groups) | Report (.xdo: layouts, formats)
Service        = ExternalReportWSSService.runReport (WSS header auth, Request-Response)
Large data     = ScheduleReportWSSService / chunk download / Extracts / BICC
Request        = attributeFormat, parameterNameValues/item(name, values/item),
                 reportAbsolutePath (.xdo), sizeOfDataChunkDownload = -1 (all at once)
Response       = reportBytes (Base64) → oraext:decodeBase64ToReference → file ref
Faults         = InvalidParameter | AccessDenied | OperationFailed
CSV            = flat/single group, smaller; enclose with " ; tick column header
XML            = hierarchical; root DATA_DS, rows in G_1; no namespace
BIP vs REST    = BIP: 1 call + joins, you own/tune SQL, bypasses data security
                 REST: Oracle joins, secure, supported, but ≤500/call + child calls
Bursting       = BIP CAN do data-driven recipients → OIC for external logic/destinations
Effective date = date-effective tables → :P_EFF_DATE BETWEEN start AND end
Optional param = (col = :P OR :P IS NULL)
Limits         = sync 300 s, decodeBase64ToReference 10 MB, message 10 MB
Validation     = Throw New Fault + skip condition (fail fast)
Fixes          = single decode, otherwise = xml, lower-case(format), enclose ",
                 consistent variable names, spaces in concat
```

---

### Final tip

For any "BIP vs X" question, structure the answer as **volume → number of calls → who owns the logic → security → limits**. For any failure scenario: **what happens → why → how I'd detect it → how I'd fix it**. That's how a senior person thinks, and it's what the interviewer is listening for.

All the best, Aesh. 🚀