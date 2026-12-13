# HDL Department (Organization) Load using OIC — Interview Prep Guide

> **Who this is for:** Aesh, explaining an OIC → HCM Data Loader (HDL) integration that loads Departments, to a 20+ year Fusion HCM / OIC interviewer.
> **How to use it:** Read Part 1 and Part 2 once to get the full picture. Then use Part 4 to fix your build, and drill Part 6 (situational Q&A) until you can answer every question out loud without notes.

---

## Table of Contents

1. [The 60-second pitch](#1-the-60-second-pitch)
2. [Big picture: what HDL is and why OIC is used](#2-big-picture-what-hdl-is-and-why-oic-is-used)
3. [Anatomy of Organization.dat (the most important section)](#3-anatomy-of-organizationdat)
4. [Component-by-component walkthrough: what, why, concept](#4-component-by-component-walkthrough)
5. [End-to-end runtime trace with sample data](#5-end-to-end-runtime-trace)
6. [Things to fix in your build before the interview](#6-things-to-fix-in-your-build-before-the-interview)
7. [Production hardening: what a senior interviewer wants to hear](#7-production-hardening)
8. [Situational and scenario questions with model answers](#8-situational-and-scenario-questions)
9. [Quick revision cheat sheet](#9-quick-revision-cheat-sheet)

---

## 1. The 60-second pitch

Practice saying this out loud. A senior interviewer usually opens with *"Walk me through your integration."*

> "I built an **app-driven orchestration** in OIC that loads **Departments** into Oracle Fusion HCM in bulk using **HCM Data Loader**.
>
> A source system calls a **REST trigger** (`POST /hdl/dept`) with an **array of departments**. Each one has a name, a location code and a source system ID. I read the **SourceSystemOwner** from an **OIC lookup** so it isn't hardcoded. I then use **Stage File** actions to build an HDL-format **`Organization.dat`** file in OIC's virtual file system. It has two components: the **Organization** lines and the **OrgUnitClassification** lines. The second write **appends** to the same file. I **zip** the file and use the **Oracle HCM Cloud Adapter's HDL action** to upload it to **UCM** and submit an **Import and Load** job, which returns a **process ID**.
>
> I then **poll** the job status in a **While loop** with a **Wait**. When the status is COMPLETED, ERROR or CANCELLED, I build a result message from the import line counts and the load object counts and return the process ID and status to the caller. For debugging, I email myself the generated zip."

If you can say that smoothly, you have already shown that you understand the **flow**, the **file format**, the **adapter**, and **asynchronous job handling**.

---

## 2. Big picture: what HDL is and why OIC is used

### 2.1 What is HCM Data Loader (HDL)?

- HDL is Oracle Fusion HCM's **bulk data loading tool**. It is used for data migration (go-live conversion) and for ongoing incremental loads.
- It reads **`.dat` files**: pipe-delimited text files whose **file name identifies the business object**, for example `Organization.dat`, `Worker.dat` or `Location.dat`.
- The `.dat` files are **zipped** and uploaded to **Oracle WebCenter Content (UCM)**. HDL then processes them in **two phases**:

| Phase | What happens | What is validated | Counts reported |
|---|---|---|---|
| **Import** | File lines → HDL **staging tables** | File format: correct attribute names, delimiters, data types, mandatory keys | **Data line counts** (lines) |
| **Load** | Staging tables → Fusion **base (application) tables** | **Business rules**: Does the location exist? Is the classification valid? Are there date conflicts? | **Object counts** (business objects) |

> 🎯 **Interview gold:** "Import success but Load error" means the file was **well-formed**, but the **data broke a business rule**. For example, the LocationCode doesn't exist. "Import error" means the **file itself** is wrong, for example a misspelled attribute or a wrong date format.

### 2.2 Why automate HDL with OIC?

Without OIC, a person must build the `.dat` file by hand, zip it, and upload it in **My Client Groups → Data Exchange → Import and Load Data**. With OIC:

- The source system sends **JSON**. OIC does the **transformation** into HDL format, so the source system never needs to know HDL syntax.
- The process is **repeatable, auditable and monitorable**: you can track instances, use business identifiers and add fault handling.
- OIC's **Oracle HCM Cloud Adapter** already wraps the hard parts: the UCM upload and the HDL web service call (`importAndLoadData`, `getDataSetStatus`).

### 2.3 Why HDL and not the HCM REST API for departments?

| Use HDL when… | Use REST/SOAP when… |
|---|---|
| Volume is large (hundreds to millions of rows) | A small number of records must change in near real time |
| Data migration or periodic sync | A user action in another app must reflect immediately |
| You need **MERGE** (create-or-update) semantics and source keys | You need an immediate synchronous success/failure per record |
| The object has no REST support, or REST is too chatty | The object is well supported by REST |

> **Model answer:** "Departments are usually created in batches from a source HR or ERP system. HDL gives us bulk processing, MERGE (upsert) semantics and source-key cross-referencing, so we don't need to look up Fusion IDs. REST would mean one call per department and our own create-vs-update logic."

### 2.4 Architecture diagram

```mermaid
flowchart LR
    A[Source System] -- "POST /hdl/dept<br/>JSON array of depts" --> B[OIC REST Trigger]
    B --> C[Assign: read lookup<br/>SourceSystemOwner, dates, file name]
    C --> D[Stage File WRITE<br/>Organization lines]
    D --> E[Stage File WRITE + APPEND<br/>OrgUnitClassification lines]
    E --> F[Stage File ZIP]
    F --> G[Notification<br/>email zip for debugging]
    G --> H[HCM Adapter: Submit HDL job<br/>upload to UCM + importAndLoad]
    H -- processId --> I{While status not<br/>COMPLETED/ERROR/CANCELLED}
    I --> J[HCM Adapter: Query HDL status]
    J --> K{Switch on status}
    K -- COMPLETED/ERROR/CANCELLED --> L[Build result message]
    K -- otherwise --> M[Wait 40s] --> I
    L --> N[Response to caller<br/>processId + status]
```

---

## 3. Anatomy of Organization.dat

This is the section senior interviewers probe hardest. If you understand the file, you understand HDL.

### 3.1 A Department is an Organization with a classification

In Fusion HCM, a **Department is not a separate table**. It is an **Organization** that carries the **Department classification** (code `DEPARTMENT`). The same Organization object can also be a Legal Employer, Business Unit, Division and so on, depending on its classifications.

That is why the file is **`Organization.dat`** and it has **two components (discriminators)**:

| Component (discriminator) | What it represents | Why it's needed |
|---|---|---|
| `Organization` | The org itself: name, location, effective dates | Creates the organization record |
| `OrgUnitClassification` | Which classification the org carries (Department) plus its reference data set | Without it, the org isn't a "Department" |

> ⚠️ **Terminology correction:** In your notes you wrote *"we have two objects in the organization"*. Say instead: **"Organization is one business object with two components (discriminators), Organization and OrgUnitClassification. I write them as two blocks in the same `Organization.dat` file."** A 20-year interviewer will notice the difference.

The Organization business object has other components too, such as extra information (flexfield) components. You only used the two that a basic Department needs.

### 3.2 Line types: METADATA and MERGE

Every block in a `.dat` file has:

1. **One `METADATA` line**. It declares which attributes, and in what order, the following data lines will supply. Think of it as the column header.
2. **One or more data lines** that start with an **instruction**:

| Instruction | Meaning |
|---|---|
| `MERGE` | **Create if it doesn't exist, update if it does** (upsert). Matched using the key. |
| `DELETE` | Delete the record (only for objects or components that support it) |
| `SET` | File-level processing directives (for example, purge-future-changes behaviour) |
| `COMMENT` | Ignored line, useful for documentation |

Rules to remember:

- **Delimiter:** pipe `|` by default.
- **Default date format:** `YYYY/MM/DD`, which is why your variable is `1951/01/01`.
- **Encoding:** UTF-8, which is why you selected UTF-8 in the stage file.
- **File name = business object name.** `Organization.dat` tells HDL which object to load. A wrong name means HDL won't recognise it.
- **Parent before child.** The `Organization` block must come before the `OrgUnitClassification` block, because the classification references its parent organization.
- A **blank EffectiveEndDate** means "end of time" (4712/12/31).

### 3.3 Your generated file (illustrative, matching your mapper)

```text
METADATA|Organization|EffectiveStartDate|EffectiveEndDate|ClassificationName|Name|LocationCode|LocationSetCode|SourceSystemOwner|SourceSystemId
MERGE|Organization|1951/01/01||Department|Finance|BLR_HQ|COMMON|AESH|DEPT_FIN_001
MERGE|Organization|1951/01/01||Department|HR Operations|BLR_HQ|COMMON|AESH|DEPT_HR_002
METADATA|OrgUnitClassification|EffectiveStartDate|EffectiveEndDate|ClassificationName|SetCode|OrganizationId(SourceSystemId)|SourceSystemOwner|SourceSystemId|Status
MERGE|OrgUnitClassification|1951/01/01||Department|COMMON|DEPT_FIN_001|AESH|DEPT_FIN_001_CLS|A
MERGE|OrgUnitClassification|1951/01/01||Department|COMMON|DEPT_HR_002|AESH|DEPT_HR_002_CLS|A
```

*(Exact columns depend on your `Organization.txt` / `orgClassification.txt` samples. `ClassificationCode = DEPARTMENT` is the code-based equivalent of `ClassificationName = Department`.)*

What each attribute is for:

| Attribute | Purpose |
|---|---|
| `EffectiveStartDate` / `EffectiveEndDate` | Organizations are **date-effective**. The record is valid from start to end. |
| `Name` | Department name (from `deptName`) |
| `ClassificationName` / `ClassificationCode` | Tells HDL which classification this org is validated against |
| `LocationCode` | The department's location. **It must already exist in Fusion**, or the Load fails. |
| `LocationSetCode` | Locations are **set-enabled** (reference data sets), so HDL needs the set to find the right location |
| `SetCode` (on classification) | Departments are also **set-enabled**. This is the reference data set the department belongs to (for example `COMMON`). |
| `Status` (on classification) | `A` = Active. `I` = Inactive is how you deactivate a department instead of deleting it. |
| `SourceSystemOwner` + `SourceSystemId` | The **source key** (see 3.4) |

### 3.4 Keys: how HDL identifies records

HDL supports **four key types**:

| Key type | Example | When used |
|---|---|---|
| **Source key** | `SourceSystemOwner` + `SourceSystemId` | ✅ **Recommended** for integrations. Your source system's own ID. |
| **Oracle Fusion GUID** | Generated GUID | When you have extracted Fusion data |
| **Surrogate ID** | `OrganizationId = 300000012345` | Internal numeric primary key. Not known to external systems. |
| **User key** | Name + set code, and similar | Human-readable natural key. Fragile if names change. |

**Why source keys?** The source system only knows its own ID (`DEPT_FIN_001`). HDL stores a **cross-reference** between `AESH + DEPT_FIN_001` and the Fusion surrogate ID. When you send the same source key again with MERGE, HDL **updates** the department instead of creating a duplicate. That makes the integration **idempotent and re-runnable**.

> 🎯 **Prerequisite interviewers love:** the `SourceSystemOwner` value (`AESH`) must be **registered in Fusion** as a value of the common lookup **`HRC_SOURCE_SYSTEM_OWNER`**. If it isn't, the load fails. Your OIC lookup only stores the value. It does **not** register it in Fusion.

### 3.5 The "hint": `OrganizationId(SourceSystemId)`

The `OrgUnitClassification` line has to say **which organization it belongs to**. The parent's real `OrganizationId` is a Fusion surrogate number we don't know. So we write the column header as:

```
OrganizationId(SourceSystemId)
```

That reads as: *"The value in this column is the parent's **SourceSystemId**, not its surrogate OrganizationId. Resolve it for me."* The bracketed part is the **key-type hint**. HDL looks up the parent using the source key (with the same SourceSystemOwner) and fills in the real ID.

> If the hint is missing, HDL treats `DEPT_FIN_001` as a numeric surrogate ID, and the line fails.

### 3.6 Why `1951/01/01` as the start date?

- An organization **must exist on or before** the date anything references it. Assignments, positions and back-dated hires can all point to a department.
- A very early date ensures that **any historical transaction** can reference the department. Conversions commonly use an early "beginning of time" date for foundation data such as locations, departments and jobs.
- In real life, this date should be **configurable** (lookup or input), not hardcoded. You did put it in a variable, which is good.

---

## 4. Component-by-component walkthrough

For every component: **what you did → why → the concept behind it → what they might ask.**

### 4.1 Input payload design

```json
{ "depts": [ { "deptName": "abc", "locationCode": "abc", "sourceSystemId": "abc" } ] }
```

- **Why an array?** So that **one call can load many departments**. HDL is a bulk tool, and making one HDL job per department would be wasteful. Each array element becomes one MERGE line.
- **Why only these 3 fields?** They are the **minimum the business must supply**:
  - `deptName`: department name (mandatory on Organization)
  - `locationCode`: where the department sits
  - `sourceSystemId`: unique key from the source, needed for MERGE and cross-reference
- **Everything else is derived or constant in OIC**: SourceSystemOwner (lookup), dates (variable), classification (`Department`), set codes (`COMMON`), and the METADATA/MERGE keywords.
- **Design principle:** keep the **contract simple for the source system**. OIC owns HDL-specific knowledge, so the source system stays **decoupled** from Fusion's file format.

### 4.2 Connection: Oracle HCM Cloud Adapter (role: Invoke)

- **Host:** the Fusion HCM URL (Oracle Vision demo instance in training).
- **Security policy:** Username Password Token. This is the Fusion integration user's credentials.
- **Role = Invoke** because OIC is **calling into** Fusion (submitting HDL, querying status). It is not being called by Fusion.
- The **same HCM Cloud Adapter connection** offers several actions (your screenshot shows them):
  - Query, Create, Update or Delete Information (SOAP/REST services)
  - Subscribe to Updates (via ATOM feed)
  - **Import Bulk Data using HCM Data Loader (HDL)** ← you used this
  - Receive Files from HCM Cloud (for example HCM Extract output)
  - Send Files to HCM Cloud
- ⚠️ Your notes say *"we create the connection using HDL Adapter"*. Be precise: **there is no separate HDL adapter. It is the Oracle HCM Cloud Adapter with the "Import Bulk Data using HDL" action.**
- The Fusion user needs privileges to **run HDL and upload to UCM**. In training this is usually an integration-specialist style role. In projects, a dedicated **integration user** is used, never a personal account.

### 4.3 Lookup: storing SourceSystemOwner

```xpath
dvm:lookupValue('AESH_PARAM_VAL', 'Integration_ID', $self/ics:metadata/ics:integration/ics:identifier, 'Parameter1', '')
```

How to read the function: `lookupValue(lookupName, sourceColumn, sourceValue, targetColumn, defaultValue)`.

1. Open lookup **`AESH_PARAM_VAL`**
2. In column **`Integration_ID`**, find the row whose value equals **this integration's identifier** (read at runtime from `$self` metadata)
3. Return the value from column **`Parameter1`** → `AESH`
4. If no row matches, return the default `''` (empty)

**Why this design?**

- **No hardcoding.** If the source system owner changes between environments (DEV/TEST/PROD) or projects, you edit the lookup, **not the integration code**, so no re-activation is needed.
- **One generic parameter lookup for many integrations.** Each integration finds its own row using its **own identifier** (`$self`). That makes the pattern reusable: Parameter2, Parameter3 and so on can hold other config.
- Lookups (formerly DVMs, Domain Value Maps) are OIC's built-in **key-value / cross-reference tables**.

> ⚠️ **Gotcha:** the `Integration_ID` row value must **exactly equal the integration's identifier**. Your integration is named "AESH HCM HDL Dept". Its auto-generated identifier is probably something like `AESH_HCM_HDL_DEPT` unless you changed it. If the row says `AESH_LOAD_DEPT` and the identifier differs, the lookup returns `''` silently and every line goes to HDL with a **blank SourceSystemOwner**, so the Load fails. **Check this.**

### 4.4 Trigger: REST, `POST /hdl/dept`, with request and response

- **App-driven orchestration** because the integration starts **when a source system calls it**. A **scheduled** integration would be used to pull a file from FTP on a schedule.
- **POST** because we are **sending data to create or update** resources.
- **Request + response configured** makes this a **synchronous** integration. The caller waits for the response (processId + status).
- **Concept to know:** synchronous OIC integrations have a **300-second (5-minute) timeout** and return a timeout error if they run longer. Since you poll HDL inside the flow, a slow HDL job could push you past 5 minutes. See section 7.1. This is the **#1 design critique** a senior interviewer might raise.

### 4.5 Assign: variables

| Variable | Value | Why |
|---|---|---|
| `vSourceSystemOwner` | lookup value (`AESH`) | Read once, reuse in both mappers |
| `vWorkingDir` | `/home` | Folder in OIC's **virtual file system** where the `.dat` is built |
| `vEffectiveStartDate` | `1951/01/01` | Single place to change the date; HDL `YYYY/MM/DD` format |
| `vDatFile` | `Organization.dat` | File name must match the business object |
| `vHDLStatus` | `'smash'` (dummy) | **Initialises** the loop variable to a **non-terminal** value so the While condition is **true on first entry** |
| `vResultMsg` | dummy text | Initialised, then overwritten in the Switch |

> **Concept:** OIC's **Virtual File System (VFS)** is temporary storage **scoped to the integration instance**. Files are cleaned up when the instance completes, so `/home` in one run never clashes with `/home` in another concurrent run.

### 4.6 Stage File #1: `writeOrgData` (Write File)

- **Why Stage File?** HDL needs a **physical file**. Stage File lets OIC **write, read, zip, unzip and list files** in the VFS. The output is a **FileReference** (a pointer to the file), not the file content in memory. That is efficient for big files.
- **Schema from sample CSV (`Organization.txt`)**: OIC generates the record structure (an NXSD schema) from your sample. The **header row of the sample gives the element names** (METADATA, Organization, EffectiveStartDate, …).
- **Record name `rec`, record set `recSet`**: one `rec` = one output line. `recSet` = the set of all lines.
- **Delimiter `|`**: HDL's delimiter.
- **UTF-8**: HDL's required encoding. It also handles non-English department names.
- **Terminated by `${eol}`**: each record ends with a newline, so one line per record.
- **Mandatory column (METADATA has `*` in your screenshot)**: every HDL line **must begin with an instruction keyword** (METADATA/MERGE…). Making that column required enforces that no line can be written without it.

### 4.7 Mapper of `writeOrgData`: the two-record trick

This is the cleverest part of the build. Make sure you can explain it from your screenshots.

- You **duplicated `rec`** in the target, giving `rec 1 of 2` and `rec 2 of 2`.
- **`rec 1 of 2` = the METADATA line.** It is **not** connected to any source. Every field is a **hardcoded literal** (the "T" icons): `METADATA`, `Organization`, `EffectiveStartDate`, `EffectiveEndDate`, … Output: **exactly one** header line.
- **`rec 2 of 2` = the MERGE lines.** You connected **`depts` (the repeating array) → `rec`**. In XSLT that creates an **`xsl:for-each` over `depts`**, so **one MERGE line is produced per department** in the request.
  - `METADATA` ← `'MERGE'` (literal), `Organization` ← `'Organization'` (literal)
  - `EffectiveStartDate` ← `$vEffectiveStartDate`
  - `Name` ← `deptName`, `LocationCode` ← `locationCode`, `SourceSystemId` ← `sourceSystemId`
  - `ClassificationName` ← `'Department'`, `LocationSetCode` ← literal set code
  - `SourceSystemOwner` ← should be `$vSourceSystemOwner` (see section 6, item 4)
  - `EffectiveEndDate` left unmapped → blank → end of time

> **Answer to "how do you know how many MERGE lines to write?"** "I don't hardcode a count. Mapping the `depts` array to the repeating `rec` makes the XSLT loop with for-each, so the number of MERGE lines always equals the number of array elements in the request."

### 4.8 Stage File #2: `writeOrgClassificationData` (Write File + **Append**)

- Same settings as #1, but with the sample `orgClassification.txt` and **"Append to existing file" ticked**.
- **Why append?** Both components must be in the **same `Organization.dat`**, with Organization first and OrgUnitClassification second. Without append, the second write **overwrites** the file. You'd lose all Organization lines and only send classifications, which would fail because the parents don't exist.
- **Why two Stage File writes instead of one?** The two blocks have **different METADATA columns**, so they need **two different record schemas**. One stage write has one schema. Two writes into the same file (the second appending) is the standard OIC pattern for multi-component `.dat` files.
- **Order of actions = order in the file = parent before child.**

### 4.9 Mapper of `writeOrgClassificationData`

- Same two-record pattern: one hardcoded METADATA line, then a for-each over `depts` producing MERGE lines.
- The header contains **`OrganizationId(SourceSystemId)`**, the **hint** (section 3.5), mapped from each dept's `sourceSystemId`. This links each classification line to its parent Organization line through the source key.

### 4.10 Stage File #3: `zipFiles` (Zip File)

- **Why zip?** HDL accepts **zip files** containing one or more `.dat` files. The HCM adapter's HDL action expects a zip reference.
- **Directory to zip:** `vWorkingDir` (`/home`). This zips **everything** in that folder, which is just `Organization.dat` here.
- **Output directory:** `/output`. Keep it **separate** from `/home`, so the zip isn't trying to include itself.
- **File name `'AeshtryFile'`**: works, but best practice is a **unique, meaningful name with a `.zip` extension**, for example `Department_<timestamp>.zip`. That makes it traceable in UCM and in the HDL Data Sets screen. See section 7.

### 4.11 Notification: email the zip (debug)

- Attachment = the zip's **FileReference** from the Zip response.
- **Why:** you can open the exact file sent to HDL and check the columns, order and values. That is very useful in training.
- **What to say in an interview:** "I added it for **debugging in DEV**. In production I would remove it, or send it only on failure. Emailing HR data creates a **data-privacy risk**, and OIC has notification size and volume limits."

### 4.12 Invoke `invokeHDL`: Submit an HCM Data Loader job

Settings:

| Setting | Value | Meaning |
|---|---|---|
| Action | Import Bulk Data using HCM Data Loader | HCM adapter's HDL capability |
| Operation | **Submit** an HCM Data Loader job | Upload + start Import and Load |
| Security Group | `FAFusionImportExport` | **UCM security group** the uploaded file is stored under |
| Doc Account | `hcm$/dataloader$/import$` | **UCM account** for HDL import files. It is the path `hcm/dataloader/import` with UCM's `$` separator notation. HDL picks files up from here. |
| File Encryption | NONE | Alternatives: **PGP signed / unsigned**, for sensitive data such as salaries or national IDs. Requires PGP keys set up in Fusion. |

What the adapter does behind the scenes:

1. **Uploads the zip to UCM (WebCenter Content)**, which returns a **Content ID**
2. **Calls the HDL web service** to **import and load** that content
3. Returns a **`processId`**, the HDL job identifier

**Mapper:** you map the **FileReference** (from the Zip response), plus the **file name** and **file type**, so the adapter knows which file to upload and what it is.

> **Why does the adapter only return a processId and not a success/failure?** Because HDL is **asynchronous**. It is a background ESS job that may take seconds or hours. The submit call only **queues** the job. That is why polling is needed.

### 4.13 While loop + `getHDLStatus` + Assign + Switch + Wait (polling pattern)

**Loop condition (correct XPath, lowercase `and`):**

```xpath
$vHDLStatus != 'COMPLETED' and $vHDLStatus != 'ERROR' and $vHDLStatus != 'CANCELLED'
```

**Inside the loop:**

1. **`getHDLStatus`**: HCM adapter → *Query the status of an HCM Data Loader job (Import and Load)*. Input: the **`processId`** from `invokeHDL`.
2. **Assign** `vHDLStatus = …/DATA_SET/STATUS`, the overall data-set status.
3. **Switch:**
   - **COMPLETED** → message = `<import success lines> rows imported and <load success objects> loaded`
   - **CANCELLED** → `'The HDL Job Was Cancelled'`
   - **ERROR** → message = `<success> out of <total> rows imported and <success> out of <total> loaded`
   - **Otherwise** (still running) → **Wait 40 seconds**, then the loop re-checks

Concepts:

- **Polling pattern:** HDL can't call OIC back, so OIC **asks repeatedly** until a **terminal state** is reached.
- **Why Wait?** Without it, the loop would hit Fusion with status calls continuously. That is wasteful, could throttle the server, and burns OIC resources. 40 s is a reasonable **polling interval**.
- **Terminal vs non-terminal states:** COMPLETED, ERROR and CANCELLED are terminal. Anything else (not started, in progress) means keep waiting. Check your instance's actual response to see the exact in-progress values.
- **Why the dummy `'smash'` initial value:** the While condition is checked **before** the first iteration. It must be non-terminal so the loop runs at least once.
- **Why IMPORT uses `DATA_LINE_COUNTS` and LOAD uses `OBJECT_COUNT`:** Import counts **file lines**. Load counts **business objects**. One department typically produces **2 lines** (Organization + classification) but is **1 object**. So for 2 departments you'd expect about 4 lines imported and 2 objects loaded. Explaining this shows real understanding.

### 4.14 Final mapper (trigger response)

- Map **`processId`** → `requestId` and **status** → `status` (consider also returning `vResultMsg`).
- **Why return processId?** The caller (or a support person) can use it to find the data set in **Data Exchange → Import and Load Data** and see the detailed errors.

### 4.15 Business Identifiers: `locationCode`, `deptName`, `sourceSystemId`

- **What:** fields from the payload that OIC **indexes against each instance**, so you can **search the Monitoring / Instances page** by them. OIC 3 calls them business identifiers. Older OIC called them tracking fields. You can define **up to 3**, and **one is primary**.
- **Why these:** support people search by "which department failed?", so the source ID and name are natural choices.
- **Caveat to mention:** `depts` is an **array**. Business identifiers capture **a single value**, effectively the **first** element. For a 50-department batch you can only search by the first department. A better identifier might be a **batch ID** passed in the request.

---

## 5. End-to-end runtime trace

**Request**

```json
{
  "depts": [
    { "deptName": "Finance",       "locationCode": "BLR_HQ", "sourceSystemId": "DEPT_FIN_001" },
    { "deptName": "HR Operations", "locationCode": "BLR_HQ", "sourceSystemId": "DEPT_HR_002" }
  ]
}
```

**Step by step**

| # | Action | Result |
|---|---|---|
| 1 | REST trigger receives JSON | 2 departments in `depts` |
| 2 | Assign | `vSourceSystemOwner=AESH`, `vDatFile=Organization.dat`, `vHDLStatus='smash'` |
| 3 | writeOrgData | `/home/Organization.dat` = 1 METADATA + 2 MERGE (Organization) |
| 4 | writeOrgClassificationData (append) | + 1 METADATA + 2 MERGE (OrgUnitClassification) |
| 5 | zipFiles | `/output/AeshtryFile` containing `Organization.dat` |
| 6 | Notification | Email with zip attached |
| 7 | invokeHDL | Zip uploaded to UCM; HDL Import and Load submitted → `processId = 123456` |
| 8 | Loop iteration 1 | Status = in progress → Wait 40 s |
| 9 | Loop iteration 2 | Status = COMPLETED → message `"4 rows imported and 2 loaded"` |
| 10 | Response | `{ "requestId": 123456, "status": "COMPLETED" }` |

**Where to verify in Fusion:** My Client Groups → Data Exchange → **Import and Load Data** → find the data set → check Import/Load status and **messages per line**. Then confirm the department exists through the Departments task or a BI query.

---

## 6. Things to fix in your build before the interview

These are in your notes or screenshots. Fix them, or be ready to explain them, because a sharp interviewer reading your flow could catch them.

| # | Issue | Why it matters | Fix |
|---|---|---|---|
| 1 | **`vHDLStaus` vs `vHDLStatus`** (typo in the assign/switch notes) | If the assign writes a different variable from the one the While checks, the loop condition **never changes**, giving an **infinite loop** until timeout | Use one variable name everywhere |
| 2 | **`AND` uppercase** in the While condition | XPath operators are **case-sensitive lowercase** (`and`, `or`) | `... != 'ERROR' and ...` |
| 3 | **Route 3 (ERROR) expression is broken**: it starts with a quote `'concat(...` and ends with leftover text `)e HDL Job Was Cancelled'` | The quote makes it a **literal string**, so the concat never runs | Remove the outer quotes and the trailing text |
| 4 | **SourceSystemOwner shows a "T" (literal)** in the `rec 2 of 2` screenshot | If you typed `AESH` directly, **the lookup is pointless** | Map `$vSourceSystemOwner` |
| 5 | **Lookup name confusion**: notes say lookup `AESH_LOAD_DEPT`, but the expression uses `AESH_PARAM_VAL` | Shows unclear understanding if asked | Lookup **name** = `AESH_PARAM_VAL`. Row key (`Integration_ID`) = your integration **identifier**. Make sure they match. |
| 6 | **`vEffectiveStartDate` vs `$vEffStartDate`** (screenshot) | Naming inconsistency | Pick one |
| 7 | **Response naming**: `request_id` / `requestId` / `processId` | Contract confusion | Use one name consistently, for example `processId` |
| 8 | **"HDL Adapter"** in notes | Factually imprecise | "Oracle HCM Cloud Adapter, HDL action" |
| 9 | **"Two objects"** | Terminology | "One business object, two components/discriminators" |
| 10 | **Zip name `AeshtryFile`** with no extension or uniqueness | Hard to trace in UCM / Data Sets | `concat('Dept_', <timestamp>, '.zip')` |

---

## 7. Production hardening

A 20+ year interviewer will often ask: *"This works in training. What would you change for production?"* These are your answers.

### 7.1 Synchronous + polling is a timeout risk

- Synchronous integrations are limited to **300 seconds**. OIC 3 does allow a Wait action in synchronous integrations, but the 300-second ceiling still applies. A busy HDL server can easily exceed 5 minutes.
- Oracle's own design guidance is to model any synchronous integration that takes more than about two minutes as an asynchronous flow instead.
- **Better designs:**
  - **Option A (async):** make the REST trigger **fire-and-forget** (no response). Poll inside, then report the result by email, a callback, or by updating the source system.
  - **Option B (split):** the sync integration **submits and returns `processId` immediately**. A second **scheduled** integration polls the status and notifies.
  - **Option C:** respond immediately, then call an async **child integration** to do the polling.

### 7.2 Guard against infinite loops

Add a **counter** (`vLoopCount`) and a **max iterations** check, for example 30 × 40 s ≈ 20 minutes:

```xpath
$vHDLStatus != 'COMPLETED' and $vHDLStatus != 'ERROR' and $vHDLStatus != 'CANCELLED' and $vLoopCount < 30
```

After the loop, if the status is still non-terminal, report **"Timed out waiting for HDL, check processId X"**.

### 7.3 Fault handling

- Wrap invokes in a **Scope** with a **fault handler**, or rely on the **Global Fault Handler**. Send a failure notification that includes the instance ID, processId and error message.
- Handle the case where `invokeHDL` **fails to submit** (bad credentials, UCM down). Right now that would crash the flow with no meaningful response.

### 7.4 Get the actual error messages, not just counts

Counts tell you *how many* failed, not *why*. Options:

- The **Import and Load Data** screen in Fusion (manual)
- Fusion's **`dataLoadDataSets` REST resource**, which can return data set status, business object summaries, and the messages raised against a data set. You can call it from OIC and send the actual messages back.
- **Failed-lines file**: Fusion can generate a file of only the failed lines, which can be corrected and reloaded

### 7.5 Input validation (fail fast)

At the start, use a Switch:

- `count($depts) = 0` → return a 400-style error. Otherwise you'd write a METADATA-only file and submit a pointless job.
- Required fields blank → reject before building the file.

### 7.6 Configuration instead of hardcoding

Move the **effective date, set codes, classification name, email recipients and polling interval** into the parameter lookup (Parameter2, Parameter3…). Then change between environments without redeploying.

### 7.7 Security and data protection

- Use a **dedicated integration user** in Fusion with least-privilege roles, not a personal login.
- Use **PGP encryption** for sensitive objects. Department data is low sensitivity. Worker or salary data is high.
- Remove the debug email, or send it only on error and only to a controlled mailbox.

### 7.8 Volume and performance

- HDL itself is built for **very large volumes**. The bottleneck is the **OIC payload** (REST request size) and the 300 s sync limit.
- For large conversions, use a **scheduled integration** that reads a source file from **FTP/Object Storage**, transforms it in **segments** (Stage File read in chunks), and submits **one zip**. You can also tune HDL threads/parallelism in **Configure HCM Data Loader**.

### 7.9 Data dependency order

- **Locations must be loaded before Departments.** The department's `LocationCode` must already exist.
- Typical foundation load order: **Locations → Organizations (Departments, Business Units) → Jobs/Grades → Positions → Workers**.

---

## 8. Situational and scenario questions

Read the question, answer out loud, then compare with the model answer.

**Q1. Why did you use HDL instead of the HCM REST API?**
Bulk volume, MERGE (upsert) semantics, and source-key cross-referencing, so we don't need to look up Fusion IDs or write create-vs-update logic. REST is better for a handful of real-time changes.

**Q2. The HDL job shows Import = Success but Load = Error. What does that tell you?**
The file is **syntactically correct**: attributes, delimiters and dates are fine. But the **data violated a business rule**. Typical causes: the LocationCode doesn't exist, SourceSystemOwner isn't registered, the set code is invalid, or there is a date conflict. I'd check the line-level messages in Import and Load Data, or through `dataLoadDataSets`.

**Q3. Import itself fails. What are the usual causes?**
A misspelled attribute in METADATA, the wrong delimiter, a wrong date format (not `YYYY/MM/DD`), a wrong file name (not `Organization.dat`), non-UTF-8 encoding, or a missing mandatory key attribute.

**Q4. The source system sends the same department twice. What happens?**
Because I use **MERGE** with a **source key**, the second send **updates** the existing department instead of creating a duplicate. The integration is **idempotent**.

**Q5. The business wants to rename a department. How?**
Send the same `sourceSystemId` with the new `deptName`. MERGE finds the department by source key and updates it. Organizations are date-effective, so the EffectiveStartDate determines **from when** the new name applies.

**Q6. How do you delete or deactivate a department?**
Normally you **don't delete** it. Departments are referenced by assignments and history. You **inactivate** it, for example by setting the classification `Status` to Inactive. DELETE is only appropriate for wrongly created, unreferenced data.

**Q7. What is `OrganizationId(SourceSystemId)`?**
A **key-type hint**. It tells HDL that the value is the **parent organization's source system ID**, not its numeric surrogate ID, so HDL resolves the parent through the source key.

**Q8. Why must Organization lines come before OrgUnitClassification lines?**
Parent before child. The classification references its organization, so the organization must be defined first in the file. That's why the first stage write creates the file and the second **appends**.

**Q9. What if you forget "Append to existing file" on the second Stage File?**
The second write **overwrites** `Organization.dat`. Only classification lines are sent, the parent organizations don't exist, and the load fails.

**Q10. What is SourceSystemOwner, and where must it be configured?**
It identifies **which source system** the data comes from. Together with SourceSystemId it forms the **source key**. Its value must exist in Fusion's **`HRC_SOURCE_SYSTEM_OWNER`** lookup. In OIC I keep the value in a lookup to avoid hardcoding.

**Q11. Why did you use an OIC lookup and not just hardcode `AESH`?**
It is **environment- and project-specific config**. A lookup lets me change it **without editing or re-activating** the integration. And by keying the lookup on the integration identifier (`$self`), one parameter lookup serves many integrations.

**Q12. What if the lookup row is missing?**
`lookupValue` returns the **default** (`''`). The file would have a blank SourceSystemOwner and the load would fail. To be safe I'd add a check after the Assign: if the value is empty, throw a fault with a clear message.

**Q13. Why Stage File? Why not just build a string?**
HDL needs a **file**. Stage File writes delimited files from a schema, appends, and zips. It returns a **file reference** instead of holding the content in memory, which scales for large files. It also uses the instance-scoped **virtual file system**, so concurrent runs don't collide.

**Q14. How does your mapper know how many MERGE lines to create?**
I map the repeating **`depts` array to `rec`**, which generates an **`xsl:for-each`**. One MERGE line per array element. The METADATA line is a separate, hardcoded `rec` instance.

**Q15. Why does HDL return only a processId and not success or failure?**
HDL runs as an **asynchronous background job**. Submit only queues it. The outcome has to be **polled** with the status operation.

**Q16. Your integration is synchronous with polling. What's the risk?**
The **300-second sync timeout**. A slow HDL run makes the caller get a timeout even though HDL keeps running. I would redesign as **async**, or **return the processId immediately and poll in a separate scheduled integration**.

**Q17. What if HDL returns a status you didn't expect? Can the loop run forever?**
Yes. That's why I'd add a **max-iteration counter** and handle "still running after N tries" separately.

**Q18. Why 40 seconds in the Wait?**
It is a balance. Polling too often wastes calls and load on Fusion. Polling too rarely delays the response. It should really be **configurable**.

**Q19. 2 departments: Import shows 4 lines, Load shows 2 objects. Is something wrong?**
No. Import counts **file lines** (Organization + classification = 2 lines per department). Load counts **business objects** (1 department = 1 object).

**Q20. The department's location doesn't exist yet. What happens, and how do you prevent it?**
The **Load fails** for that department (others can still succeed). Prevent it by enforcing **load order**: Locations first. Optionally validate the location in OIC before submitting.

**Q21. How would you return actual error messages to the caller?**
After an ERROR status, call Fusion's **`dataLoadDataSets`** REST resource (data set messages), or a BI report on the HDL message tables, and map the messages into the response or a notification.

**Q22. What are UCM, the security group and the doc account here?**
UCM (Oracle WebCenter Content) is Fusion's **content server**. The adapter uploads the zip there under the security group **`FAFusionImportExport`** and the account **`hcm$/dataloader$/import$`** (that is, `hcm/dataloader/import`), which is where HDL reads import files from.

**Q23. When would you use PGP encryption?**
For sensitive data such as salaries, national identifiers and bank details, so the file is protected at rest in UCM. It needs PGP keys configured in Fusion and in OIC.

**Q24. How would you load 1 lakh departments, or 5 lakh workers?**
Not through a REST JSON payload. Use a **scheduled integration** that reads a **source file from FTP/Object Storage**, transforms it in **segments**, writes the `.dat`, zips it and submits **one HDL job**. Tune HDL parallelism in Configure HCM Data Loader, and monitor asynchronously.

**Q25. HDL vs HSDL vs HCM Extracts vs REST: when do you use each?**
- **HDL**: bulk inbound loads, file-based, automated
- **HSDL** (Spreadsheet Data Loader): business users loading through a **spreadsheet template**, with no file building
- **HCM Extracts**: **outbound**, getting data **out** of Fusion
- **REST/SOAP**: real-time, record-level inbound or outbound

**Q26. Why app-driven and not scheduled?**
The trigger is a **source system pushing data** when it has changes. If instead we picked up files from FTP every night, it would be a **scheduled** integration.

**Q27. Why these business identifiers? Any limitation?**
They let support **search instances** by department. Limitation: the payload is an **array**, so only one value (the first) is captured per instance. A batch ID is a better primary identifier.

**Q28. How did you test it?**
I triggered it from OIC's **Test/Run** with sample JSON, checked the **emailed zip** to inspect the generated `.dat`, tracked the instance in **OIC Monitoring**, confirmed the data set in **Import and Load Data**, and verified the department in Fusion.

**Q29. An empty `depts` array is sent. What happens now, and what should happen?**
Now: a file with only METADATA lines is built and submitted, which is a wasted or error job. It should **reject the request up front** with a validation error.

**Q30. Why 1951/01/01 as the start date?**
Foundation data must exist **on or before** any transaction that references it. An early date allows back-dated hires and history to reference the department. In production it should be configurable.

**Q31. How does OIC authenticate to Fusion, and how is your REST trigger secured?**
Outbound to Fusion: the HCM adapter connection with **Username Password Token** for a dedicated integration user. Inbound: the OIC REST trigger is protected by OIC's own authentication (OAuth or basic auth), and the caller needs permission to invoke integrations.

**Q32. If you had to load Departments AND Locations in one run, how?**
Put both `Location.dat` and `Organization.dat` in the **same zip**. HDL processes objects in **dependency order**. Alternatively, run them as **separate sequential jobs**, Locations first, waiting for completion.

---

## 9. Quick revision cheat sheet

```text
HDL         = HCM Data Loader, bulk inbound, .dat files, zipped, via UCM
Phases      = IMPORT (file → staging, format checks, LINE counts)
              LOAD   (staging → base tables, business rules, OBJECT counts)
File        = Organization.dat  (file name = business object)
Components  = Organization (parent) → OrgUnitClassification (child, Department)
Lines       = METADATA (header) + MERGE (upsert) | DELETE | SET | COMMENT
Format      = pipe |, YYYY/MM/DD, UTF-8, blank end date = 4712/12/31
Keys        = Source key (SourceSystemOwner + SourceSystemId) ← recommended
              GUID | Surrogate ID | User key
Owner reg   = Fusion lookup HRC_SOURCE_SYSTEM_OWNER
Hint        = OrganizationId(SourceSystemId) → resolve parent by source key
Adapter     = Oracle HCM Cloud Adapter → "Import Bulk Data using HDL"
              Submit (returns processId) | Query status (Import and Load)
UCM         = Security group FAFusionImportExport, account hcm$/dataloader$/import$
Stage File  = Write (Org) → Write+APPEND (Classification) → Zip
Mapper      = rec 1 = hardcoded METADATA; rec 2 = for-each over depts (MERGE)
Lookup      = dvm:lookupValue(lookup, srcCol, $self identifier, 'Parameter1', default)
Polling     = While (not COMPLETED/ERROR/CANCELLED) → status → Switch → Wait 40s
Sync limit  = 300 s → long HDL jobs: make async / split submit & poll
Must-adds   = loop counter, fault handler, input validation, unique zip name,
              error messages via dataLoadDataSets, remove debug email in PROD
Load order  = Locations → Departments → Jobs/Grades → Positions → Workers
```

---

### Final tip for the interview

When you're asked a scenario question, answer in this order: **(1) what happens, (2) why it happens (the concept), (3) how you'd detect it, (4) how you'd fix or prevent it.** Senior interviewers are less impressed by memorised steps than by your ability to **reason about failure modes**, and that four-part structure shows it every time.