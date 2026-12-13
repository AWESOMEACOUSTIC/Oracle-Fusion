# ESS Job using OIC — Understanding + Interview Prep Guide

> **Who this is for:** Aesh. You said this one feels very difficult, so this guide **starts from zero** with a plain-English story. Only after that does it go into components, examples, bugs and interview questions.
> **How to use it:** Read Part 0 slowly until the story clicks. Everything after that is detail hung on the same story.

---

## Table of Contents

0. [The whole thing in plain English (read this first)](#0-the-whole-thing-in-plain-english)
1. [ESS fundamentals](#1-ess-fundamentals)
2. [ERP Integration Service: the operations you used](#2-erp-integration-service)
3. [Why TWO integrations? (sync vs async, the key idea)](#3-why-two-integrations)
4. [Big-picture sequence diagram](#4-big-picture-sequence-diagram)
5. [Integration 1: AESH SUBMIT ESS JOB, step by step](#5-integration-1-submit)
6. [Integration 2: Receive event, download, email, step by step](#6-integration-2-receive)
7. [End-to-end runtime trace with example payloads](#7-end-to-end-runtime-trace)
8. [Things to fix in your build](#8-things-to-fix-in-your-build)
9. [Production hardening](#9-production-hardening)
10. [ESS vs BIP runReport vs HDL: connecting your three trainings](#10-connecting-your-three-trainings)
11. [Situational and scenario questions with model answers](#11-situational-and-scenario-questions)
12. [Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

---

## 0. The whole thing in plain English

### The food-court analogy 🍔

Think of a busy food court:

1. You go to the counter and **order a burger** (you **submit** a job).
2. The cashier **doesn't make you stand there** until it's cooked. They hand you a **token number, #57**, straight away (the **request ID**).
3. You walk away. The kitchen cooks **in the background** (the **ESS job runs**).
4. When it's ready, the **screen flashes "Token 57 ready!"** (a **business event**).
5. You go back, **show your token** and collect a **tray** (you **download the zip** using the document ID).
6. On the tray there's the **burger** and a **receipt** (the **output file** and the **.log file**). You take the burger (you **skip the .log**).
7. You give the burger to your friend (you **email it**).

Map that onto your build:

| Food court | Your OIC build |
|---|---|
| Ordering at the counter | **Integration 1** calls `exportBulkData` |
| Token number | **Request ID** returned immediately |
| Kitchen cooking | **ESS job** running in Fusion (it runs your BIP report) |
| Screen flashing "57 ready" | **ERP Integration Outbound Event** fired by Fusion |
| Watching the screen for *your* token only | **Filter expression** on the job name |
| Collecting the tray | **Integration 2** calls `getDocumentForDocumentId` → zip |
| Burger + receipt on the tray | **Unzip** → output file + `.log` file |
| Taking only the burger | **For-each + Switch**: skip files ending in `.log` |
| Giving it to a friend | **Notification** with the output attached |

> 💡 **The single most important idea:** submitting the job and receiving the result are **two separate moments in time**, so they are **two separate integrations**. Integration 1 **orders**. Integration 2 **wakes up when the order is ready**. Once this clicks, the rest is detail.

### In one paragraph (your interview pitch)

> "I submit a custom ESS job (which runs a BIP employee report) from OIC using the **Oracle ERP Cloud Adapter**, calling **`ERPIntegrationService.exportBulkData`** with the job's package path and name, a **comma-separated parameter list** (effective date, last name, first name), and the job option **`EnableEvent=Y`**. That call returns a **request ID** straight away, which I return to the caller. The job runs **asynchronously** in Fusion. When it finishes, Fusion packages the output and log into a **zip in UCM** and raises the **ERP Integration Outbound Event**. A **second integration** subscribes to that event through the ERP adapter **trigger**, with a **filter expression** so it reacts only to my job. It reads the **document ID** from the event, downloads the zip with **`getDocumentForDocumentId`**, **unzips** it, loops through the files to pick the **non-log output file**, and **emails** it with the job name and request ID."

---

## 1. ESS fundamentals

### 1.1 What is ESS?

**ESS = Enterprise Scheduler Service.** It is Fusion's **background job engine**. Every **"Scheduled Process"** you run in Fusion (Navigator → Tools → **Scheduled Processes**) is an ESS job: payroll runs, imports, reports, purges.

Why background jobs exist: some work takes **minutes or hours** (big reports, imports). Making the user or calling system wait in a single request would time out, so the work is **queued and run in the background**.

### 1.2 Key terms

| Term | Meaning | Your example |
|---|---|---|
| **Job definition** | The blueprint: what to run, which parameters, what output | `XX_JT_20261106_EMP_REP` |
| **Job type** | What kind of program it runs: **BIP report**, PL/SQL, Java, … | A **BIP job** that runs your employee report |
| **Package / path** | The folder the definition lives in | `/oracle/apps/ess/custom/Jagan/Oct26/` |
| **Display name** | Human-friendly name shown in Scheduled Processes | `Jagannath 20261106 Employee Details Report` |
| **Parameters (arguments)** | Inputs, **positional**: `argument1`, `argument2`, `argument3`… | date, last name, first name |
| **Job set** | A group of jobs run together | (not used) |
| **Request ID** | Unique number for **one run** of a job | e.g. `987654` |
| **Output / Log** | Files the run produces: the report output, plus a log of what happened | `.csv` and `.log` |

### 1.3 Where to find the internal name and path (your step 5)

Setup and Maintenance → search for **"Manage Enterprise Scheduler Job Definitions and Job Sets"** (the one for Financial, Supply Chain Management and Related Applications) → find your job → note:

- **Name** = `XX_JT_20261106_EMP_REP` (internal name, **not** the display name)
- **Path** = `/oracle/apps/ess/custom/Jagan/Oct26/`
- **Parameters** tab → their **order** (argument1, 2, 3…). **Order matters** (see section 8, bug #1).

> **Why schedule it manually first?** To prove the job works in Fusion, and to see its parameters and output **before** automating. That way, if OIC fails later, you know the issue is in OIC and not in the job. It's a good habit to mention.

### 1.4 ESS job lifecycle (status values)

```
WAIT → READY → RUNNING → SUCCEEDED
                       ↘ WARNING
                       ↘ ERROR
             (or CANCELLED at any time)
```

You'll see these in Scheduled Processes, in status APIs, and in event payloads.

---

## 2. ERP Integration Service

### 2.1 What it is

**`ErpIntegrationService`** is a **SOAP web service** in Fusion (WSDL: `https://<pod>/fscmService/ErpIntegrationService?WSDL`). It provides operations for bulk data import and export, which makes it the standard way to run inbound and outbound data flows from outside Fusion.

You call it through the **Oracle ERP Cloud Adapter**, which **already knows the WSDL**. That's why you just browsed "Services → ERPIntegrationService" instead of pasting a WSDL like you did for BIP.

### 2.2 The operations worth knowing

| Operation | What it does | When |
|---|---|---|
| **`exportBulkData`** ← you used | Submits an ESS job, **then packages its output + log into a zip in UCM**, then notifies by callback/event | **Outbound**: run a report job and get the file |
| **`getDocumentForDocumentId`** ← you used | Downloads a document (your zip) from UCM by **document ID** | Fetch the result |
| `submitESSJobRequest` | Just submits an ESS job, returns a request ID | Run any job when you don't need the packaged output |
| `getESSJobStatus` | Returns the status of a request ID | **Polling** alternative |
| `downloadESSJobExecutionDetails` | Downloads the output/log of a request ID | Fetch results without exportBulkData |
| `importBulkData` | Uploads a file + runs an import job (FBDI) | **Inbound** bulk loads (ERP's equivalent of HDL) |
| `getDocumentIdsForFilePrefix` | Finds document IDs by file name prefix | Polling for a file without a callback |

### 2.3 Why `exportBulkData` and not `submitESSJobRequest`?

`exportBulkData` does **more work for you**:

1. It runs your reporting job.
2. It **automatically submits a second job**, *"Upload Interface Error and Output Details to UCM"*. That job extracts, zips and uploads the output and logs to UCM.
3. It names the zip **`ExportBulkData_<JobName>_<RequestId>.zip`** and places it in the Attachment security group.
4. It **tells you when it's done** through a callback or business event, which includes the **document ID** of the zip.

With `submitESSJobRequest`, you would have to **poll** `getESSJobStatus` yourself and then call `downloadESSJobExecutionDetails`.

> **One-liner:** "`submitESSJobRequest` only *starts* a job. `exportBulkData` starts it, **packages the output in UCM, and notifies me when it's ready**. That's the complete outbound pattern."

### 2.4 The `exportBulkData` request fields

```xml
<typ:exportBulkData>
  <typ:jobName>/oracle/apps/ess/custom/Jagan/Oct26/,XX_JT_20261106_EMP_REP</typ:jobName>
  <typ:parameterList>2026-12-13,Sharma,Riya</typ:parameterList>
  <typ:jobOptions>EnableEvent=Y</typ:jobOptions>
  <typ:callbackURL>#NULL</typ:callbackURL>
  <typ:notificationCode>30</typ:notificationCode>
</typ:exportBulkData>
```

| Field | Meaning | Your value |
|---|---|---|
| **`jobName`** | Job package path and job name, **separated by a comma** | `/oracle/apps/ess/custom/Jagan/Oct26/,XX_JT_20261106_EMP_REP` |
| **`parameterList`** | Job arguments as **one comma-separated string**, in **argument order** | `date,lastName,firstName` |
| **`jobOptions`** | Processing options. **`EnableEvent=Y`** tells Fusion to raise the business event on completion. | `EnableEvent=Y` |
| `callbackURL` | Alternative to events: a URL Fusion calls back. `#NULL` = none. | not used |
| **`notificationCode`** | A two-digit code that decides the notification type and when it's sent. These are **Fusion's own** bell/email notifications, separate from your OIC email. | `30` |

**Notification code, as commonly documented:**
first digit = **type** (1 = email, 2 = bell, 3 = email + bell). Second digit = **when** (0 = always, 1 = on success, 2 = on failure).
So **`30` = email + bell, whatever the outcome.** Verify the meaning against your release's docs before quoting it as fact.

**Response:** just the **request ID** (`result` = `987654`). That's why your notes say *"Only request_id will be in the response"*. The call returns **as soon as the job is queued**, not when it finishes.

---

## 3. Why two integrations?

This is the concept that makes ESS "click". Interviewers **will** ask it.

### 3.1 Synchronous vs asynchronous

| | Synchronous | Asynchronous |
|---|---|---|
| Caller waits for the final result? | Yes | No, it gets an **acknowledgement** (a request ID) |
| Good for | Fast operations (seconds) | **Long-running** work (minutes or hours) |
| OIC limit | 300 s for sync integrations | No such wait problem |
| Example | BIP `runReport` | **ESS job**, HDL job |

An ESS job may take 30 seconds or 3 hours, so you **can't hold one integration open** waiting for it. You split the work:

- **Integration 1 (submit):** *"Please run the job."* → gets a request ID → **ends**.
- **Integration 2 (receive):** **sleeps** until Fusion says *"job done"* → **wakes up** → processes the output.

### 3.2 How do you find out a background job finished? Three patterns

| Pattern | How | You used it in |
|---|---|---|
| **Polling (pull)** | Keep asking "done yet?" in a loop with waits | **HDL** training (While + Wait + status) |
| **Business event (push)** | Fusion **announces** "done", and a subscribed integration fires | **This ESS** training ✅ |
| **Callback URL (push)** | Fusion **calls a URL you gave it** when done | (alternative here) |

**Why events beat polling:**

- **No wasted calls.** Polling asks again and again, while an event fires exactly once, when needed.
- **No long-running OIC instance** sitting in a loop.
- **Instant reaction** when the job completes.

**The trade-off:** you need **two integrations**, and you need a way to **correlate** the result back to the request. That's the request ID.

Both callbacks and events are supported for `exportBulkData`. Oracle positions events as the alternative to use if the callback approach gives trouble.

---

## 4. Big-picture sequence diagram

```mermaid
sequenceDiagram
    participant C as Caller
    participant I1 as OIC Integration 1<br/>(AESH SUBMIT ESS JOB)
    participant F as Fusion (ESS + UCM)
    participant I2 as OIC Integration 2<br/>(Receive & Email)
    participant M as Mailbox

    C->>I1: GET /emp/ess?firstName=Riya&lastName=Sharma
    I1->>F: exportBulkData(jobName, "date,last,first", EnableEvent=Y)
    F-->>I1: requestId = 987654 (immediately)
    I1-->>C: { "requestId": 987654 }
    Note over F: ESS job runs in background<br/>(executes the BIP report)
    Note over F: Upload job zips output + log into UCM<br/>→ DocumentId 1234567
    F->>I2: ERP Integration Outbound Event<br/>(JOBNAME, REQUESTID, DOCUMENTID, status)
    Note over I2: Filter: only my JOBNAME passes
    I2->>F: getDocumentForDocumentId(1234567)
    F-->>I2: zip content
    Note over I2: Unzip → loop files → pick non-.log file
    I2->>M: Email with output attached + job name + request ID
```

---

## 5. Integration 1: Submit

### 5.1 Connection `AESH_ERP_CONNECT`

| Setting | Value | Why |
|---|---|---|
| Adapter | **Oracle ERP Cloud** | It has ERPIntegrationService built in, plus **business event subscription** |
| Role | **Trigger and Invoke** | **Invoke** to call `exportBulkData` / `getDocumentForDocumentId`. **Trigger** so Integration 2 can **receive business events** from Fusion. |
| URL | Fusion pod host | The adapter discovers the service and event catalogs from it |
| Security | Username Password Token | Fusion integration user (WS-Security) |

> **Why one connection for both integrations?** It's the same Fusion system, used in both directions. The **Trigger** role is what lets OIC register an **event subscription** with Fusion when Integration 2 is activated.

### 5.2 REST trigger `empRepTrigger`: `GET /emp/ess`

- Query params `firstname`, `lastname`: optional report filters.
- Response `{ "requestId": 1 }`: the caller gets the **token number**.
- The flow is **fast and synchronous**, because it only queues the job.
- ⚠️ **Design critique to raise yourself:** submitting a job **changes state** (it creates a job run), so a REST purist would use **POST**, not GET. GET should be safe and repeatable. Section 8.

### 5.3 Invoke `submitESSJob`

ERP Cloud Adapter → *Query, Create, Update or Delete Information* → Browse by **Services** → **ERPIntegrationService** → operation **`exportBulkData`**.

### 5.4 Mapper of `submitESSJob`

```text
jobName          = "/oracle/apps/ess/custom/Jagan/Oct26/,XX_JT_20261106_EMP_REP"
parameterList    = concat(format-dateTime(current-dateTime(),'[Y0001]-[M01]-[D01]'), ",", <arg2>, ",", <arg3>)
jobOptions       = "EnableEvent=Y"
notificationCode = "30"
```

**Why each part:**

- **jobName:** ESS needs the **package path + internal name** to find the job definition. The comma separates the two parts. (Oracle's own examples also keep a trailing `/` before the comma.)
- **parameterList:** ESS arguments are **positional**, so values must be in the **exact order of argument1, argument2, argument3**, separated by commas.
- **Today's date as argument1:** the report is **date-effective** (same idea as the BIP training): "give me employees as of today".
- **`EnableEvent=Y`:** **without this, no event is raised, and Integration 2 never fires.** This is the #1 silent failure.
- **notificationCode `30`:** Fusion also sends its own email/bell notification. This is **independent** of OIC's notification.

### 5.5 Trigger mapper

`exportBulkDataResponse/result` → `requestId`. The caller now holds the token, which can be **correlated** with the email from Integration 2 (it includes the same request ID).

### 5.6 Business identifiers: `firstName`, `lastName`

Searchable in monitoring. Better: also track the **requestId**, because it is the **correlation key** between Integration 1 and Integration 2. It is always present and unique.

---

## 6. Integration 2: Receive

### 6.1 Trigger: ERP Cloud Adapter → Business Event

| Setting | Value |
|---|---|
| Connection | `AESH_ERP_CONNECT` (trigger role) |
| Option | **Receive Business Events raised within ERP Cloud** |
| Event | **ERP Integration Outbound Event**: "export bulk data is completed via ERP Integration web service" |
| Filter | XPath on the event payload (6.6) |

**How it works:** when you **activate** this integration, OIC **registers a subscription** with Fusion. When **any** `exportBulkData` job completes (with events enabled), Fusion **pushes** the event to OIC, and this integration runs once per event.

> ⚠️ "**Any**" is the key word. Every exportBulkData completion in the pod, from **any** integration or **any** trainee, will trigger it. That's why you need the **filter** (6.6).

### 6.2 What the event payload looks like (illustrative)

```xml
<ErpExportBulkDataEvent xmlns="http://xmlns.oracle.com/apps/financials/commonModules/shared">
  <SUMMARYSTATUS>SUCCEEDED</SUMMARYSTATUS>
  <DOCUMENTID>1234567</DOCUMENTID>
  <JOBS>
    <JOBNAME>Jagannath 20261106 Employee Details Report</JOBNAME>
    <JOBPATH>/oracle/apps/ess/custom/Jagan/Oct26</JOBPATH>
    <REQUESTID>987654</REQUESTID>
    <STATUS>SUCCEEDED</STATUS>
  </JOBS>
</ErpExportBulkDataEvent>
```

*(Open a real instance's activity stream in OIC to see your exact payload. `JOBS` may appear more than once, for example also for the upload job.)*

What you use from it:

| Field | Used for |
|---|---|
| **`DOCUMENTID`** | Input to `getDocumentForDocumentId`, to fetch the zip |
| **`JOBNAME`** | Filter expression + email body (`P_JOB_NAME`) |
| **`REQUESTID`** | Email body (`P_PROC_ID`), the **correlation** with Integration 1 |
| `SUMMARYSTATUS` / `STATUS` | Should be checked before processing (section 8) |

### 6.3 Invoke `downloadOutputFile`: `getDocumentForDocumentId`

- **Mapper:** `DocumentId ← $eventPayload/…/DOCUMENTID`
- **Returns:** the **zip content** (`result/Content`), which OIC treats as a **file reference** you can pass to Stage File.
- **Security:** this operation can only download files uploaded to the attachments security group, or to a UCM account in the **FAFusionImportExport** security group. The exportBulkData zip lands in the attachments group, so it qualifies. *(Same UCM concept as in your HDL training.)*

### 6.4 Stage File `unzipFiles`: Unzip

| Setting | Value | Why |
|---|---|---|
| Operation | **Unzip File** | The download is a zip |
| File reference | `$downloadOutputFile/…/result/Content` | The zip from the previous step |
| Directory | `/home` | Where the extracted files go, in OIC's per-instance virtual file system |

The zip typically contains **two kinds of files**. exportBulkData packs CSV, XML or text output files together with `.log` files into the single zip.

```
ExportBulkData_<JobName>_987654.zip
 ├── <output file>.csv   ← what we want
 └── 987654.log          ← job log, not needed
```

**Assign `vOutputFileRef = ''`** before the loop: it initialises the variable that will hold the chosen file's reference.

### 6.5 For-each + Switch: pick the output, skip the log

```text
For-each  repeating element = $unzipFiles/…/FileList/ICSFile      (current element: currFile)
   Switch   fn:ends-with($currFile/…/Properties/filename, '.log') = fn:false()
      Assign  vOutputFileRef = $currFile/…/FileReference
```

In plain words: *"For each file in the zip, if its name does **not** end with `.log`, remember it as the output file."*

**Why a loop?** Unzip returns a **list** of files. You don't know the order or exact names in advance, so you **inspect each one**.

**Why a variable declared outside the loop?** So the value **survives after the loop ends** and the notification can use it.

> Cleaner equivalent condition: `not(ends-with(lower-case($currFile/.../filename), '.log'))`. The `lower-case` also handles `.LOG`.

### 6.6 The filter expression (the trickiest bit)

```xml
<xpathExpr xmlns:ns15="http://xmlns.oracle.com/apps/financials/commonModules/shared">
    $eventPayload/ns15:JOBS/ns15:JOBNAME='Jagannath 20261106 Employee Details Report'
</xpathExpr>
```

Decode it piece by piece:

| Piece | Meaning |
|---|---|
| `<xpathExpr …>` | Wrapper the adapter expects for a filter |
| `xmlns:ns15="…/commonModules/shared"` | **Declares the namespace** of the event's elements. Without it, XPath can't match `JOBS`/`JOBNAME`. |
| `$eventPayload` | The incoming event message |
| `ns15:JOBS/ns15:JOBNAME = '…'` | Pass **only** events whose job name equals my job's **display name** |

**Why you copied the namespace from the mapper's XSLT code view:** OIC generates prefixes like `ns15` automatically. The XSLT shows you **exactly which URI** that prefix maps to for the event schema, so your filter uses the same namespace the payload actually has.

**Why filter at the trigger, not with a Switch inside?** Without a filter, OIC **creates an instance for every unrelated event**. That costs billing messages, clutters monitoring, and could email other people's outputs. A trigger filter means unrelated events **don't start your integration at all**.

> ⚠️ Note that the **filter uses the display name** (`Jagannath 20261106 Employee Details Report`), while the **submit uses the internal name** (`XX_JT_20261106_EMP_REP`). Know which is which, because the interviewer may ask.

### 6.7 Notification

```text
Body:   Hi, Please find the output for ESS Job attached.
        Process Id: {P_PROC_ID}       ← JOBS/REQUESTID
        Job Name:   {P_JOB_NAME}      ← JOBS/JOBNAME
Attachment: $vOutputFileRef
```

`{P_…}` are **placeholders** replaced at runtime by the parameter values you mapped. Including the request ID lets the person **correlate** this email with the request ID that Integration 1 returned.

---

## 7. End-to-end runtime trace

**1. Caller → Integration 1**

```http
GET /emp/ess?firstname=Riya&lastname=Sharma
```

**2. Integration 1 → Fusion (`exportBulkData`)**

```text
jobName       = /oracle/apps/ess/custom/Jagan/Oct26/,XX_JT_20261106_EMP_REP
parameterList = 2026-12-13,Sharma,Riya        ← argument order: date, LAST, FIRST
jobOptions    = EnableEvent=Y
```

**3. Fusion → Integration 1 → Caller** (within seconds)

```json
{ "requestId": 987654 }
```

Integration 1 instance **completes**.

**4. In Fusion** (Scheduled Processes shows it):
- `987654` Jagannath 20261106 Employee Details Report → RUNNING → SUCCEEDED
- An upload job then zips the output and log into UCM → DocumentId `1234567`

**5. Fusion → Integration 2:** an ERP Integration Outbound Event with JOBNAME = your display name → **the filter passes** → a new instance starts.
*(Someone else's export finishing → the filter fails → no instance.)*

**6. Integration 2:**
`getDocumentForDocumentId(1234567)` → zip → unzip → files `[EMP_987654.csv, 987654.log]` → loop → `vOutputFileRef` = the csv → email sent.

**7. Mailbox:**

```text
Subject: ESS Output
Hi, Please find the output for ESS Job attached.
Process Id: 987654
Job Name: Jagannath 20261106 Employee Details Report
[attachment: EMP_987654.csv]
```

---

## 8. Things to fix in your build

| # | Issue | Why it matters | Fix |
|---|---|---|---|
| 1 | **Parameter order mismatch.** The job is `argument1 = date, argument2 = LAST name, argument3 = FIRST name`, but your concat sends `date, FirstName, LastName`. | ESS parameters are **positional**. A first name goes into the last-name filter, so you get **wrong or empty output with no error**. | `concat(date, ",", lastName, ",", firstName)` |
| 2 | `"[Y001]"` in the date picture | Works for 2026, but the intended 4-digit picture is `[Y0001]` | `[Y0001]-[M01]-[D01]` |
| 3 | **Job status not checked** in Integration 2 | If the job **ERRORS**, the zip may contain only a `.log`. `vOutputFileRef` stays `''` and the email fails or arrives without an attachment. | Switch on `SUMMARYSTATUS`/`STATUS`: on success email the output, on error **email the log** to support |
| 4 | **No output file found** case | Same as above | After the loop: if `vOutputFileRef = ''`, send an "output missing" alert |
| 5 | **GET used to submit a job** | GET should be safe and idempotent. Submitting creates a job run (a side effect). | Use **POST** |
| 6 | **Commas inside values** (e.g. last name "Rao, Jr") | parameterList is **comma-separated**, so a comma inside a value shifts every argument | Validate or strip commas in names |
| 7 | **Optional params blank** | `2026-12-13,,` passes empty strings. Usually fine, but for null parameters the ERP Integration convention is `#NULL`. | Check how your job treats blanks. Use `#NULL` if needed. |
| 8 | **Filter only on display name** | If someone renames the job's display name, the integration silently stops firing | Mention it. Optionally also filter on `JOBPATH`, or keep the name in a lookup. |
| 9 | Multiple non-log files in the zip | The loop keeps the **last** one only | Fine for one output. For several, attach all or pick by extension. |
| 10 | Business identifiers miss **requestId** | requestId is the correlation key across both integrations | Add requestId as an identifier in both integrations |

---

## 9. Production hardening

1. **Status-aware processing:** branch on success / warning / error (fix #3).
2. **Fault handling:** scope + fault handler around `getDocumentForDocumentId` and the unzip. Alert support with the request ID.
3. **Correlation and audit:** log the requestId in both integrations. Store a "submitted → completed" record (a DB table or OIC lookup) if the caller needs a status check.
4. **Externalise config:** job path, job name, display name for the filter, notification code and email recipients belong in a **lookup**.
5. **Don't email large or sensitive data:** OIC notifications have attachment size limits, and HR data in email is a privacy risk. For real feeds, push the output to **SFTP / Object Storage / a target API**.
6. **Fallback if the event never arrives** (event delivery issue, or `EnableEvent` missing): a scheduled "sweeper" integration that checks `getESSJobStatus` for submitted requests that are older than N minutes.
7. **Least-privilege integration user:** it needs roles to submit the job, read the BI report's data, and download from UCM.
8. **Avoid unnecessary noise:** notificationCode `30` (email + bell always) may be noisy in production. Use "on failure only", or let OIC handle notifications.

---

## 10. Connecting your three trainings

| | **HDL** | **BIP runReport** | **ESS (exportBulkData)** |
|---|---|---|---|
| Direction | Inbound (load into Fusion) | Outbound (read) | Outbound (read; can run any job) |
| Adapter | Oracle HCM Cloud Adapter | SOAP Adapter (BIP WSDL) | Oracle ERP Cloud Adapter |
| Service | HCM Data Loader | ExternalReportWSSService | ErpIntegrationService |
| Sync / async | **Async** job | **Sync** call | **Async** job |
| How you learn it finished | **Polling** (While + Wait) | Response returns the data | **Business event** (push) |
| File involved | You **build** a .dat → zip → UCM | Base64 bytes → decode | Fusion **builds** a zip in UCM → you download → unzip |
| Number of integrations | 1 | 1 | **2** (submit + receive) |
| Volume / time | Large | Small to medium (300 s / 10 MB constraints) | **Large, long-running** |
| UCM security | FAFusionImportExport, hcm$/dataloader$/import$ | — | Attachments group / FAFusionImportExport |

> **Interview gold:** "Why not just call BIP `runReport` like before?" → "`runReport` is **synchronous**, so it's bound by OIC's 300-second limit and message-size limits. Running the report **as an ESS job** moves the work to the **background**, supports **bigger, longer reports**, gives an **audit trail in Scheduled Processes**, and with exportBulkData Fusion **packages and notifies** for me."

---

## 11. Situational and scenario questions

**Q1. What is ESS?**
Enterprise Scheduler Service, Fusion's background job engine. Every scheduled process (reports, imports, payroll) is an ESS job with a definition, parameters, a request ID per run, and an output plus a log.

**Q2. Why submit through ERPIntegrationService?**
It is Oracle's supported SOAP service for running ESS jobs and bulk import/export from outside Fusion, and the ERP Cloud Adapter exposes it without manual WSDL handling.

**Q3. `exportBulkData` vs `submitESSJobRequest`?**
`submitESSJobRequest` only submits. `exportBulkData` submits, **packages the output + log into a zip in UCM**, and **notifies** through a callback or event with the **document ID**. That makes it the full outbound pattern.

**Q4. Why two integrations?**
The job is asynchronous and may run for minutes or hours. Integration 1 submits and returns a request ID straight away. Integration 2 is **event-triggered** when the job completes. One integration waiting would hit sync timeouts and waste resources.

**Q5. What does `EnableEvent=Y` do? What if you forget it?**
It tells Fusion to raise the **ERP Integration Outbound Event** when the export completes. Without it, the job still runs, but **no event fires**, so Integration 2 never runs. It's a silent failure.

**Q6. Event vs callback vs polling: which and why?**
Events and callbacks **push**: no wasted calls, instant reaction. Polling **pulls** in a loop: simpler, single integration, but wasteful and long-running. For exportBulkData both callbacks and events are supported. I used events, with a filter.

**Q7. Why do you need a filter expression?**
The event fires for **every** exportBulkData completion in the pod. Without a filter my integration would run for other people's jobs too. The filter on JOBNAME makes it react only to mine, and it does so **before** an instance is created.

**Q8. Why does the filter declare `xmlns:ns15`?**
The event elements live in the `…/commonModules/shared` namespace. XPath must declare that namespace to match `JOBS/JOBNAME`. I took the exact URI from the mapper's XSLT view.

**Q9. Internal name vs display name: where is each used?**
`jobName` in exportBulkData uses **path + internal name** (`XX_JT_20261106_EMP_REP`). The event's `JOBNAME`, which I filter on, carries the **display name**.

**Q10. The job ran successfully but the report output was wrong or empty. What do you check?**
**Parameter order first.** ESS arguments are positional. Mine are date, last name, first name. Then the date format, then blank vs `#NULL` handling. Then run it manually in Scheduled Processes with the same values and compare.

**Q11. The job shows SUCCEEDED in Fusion but no email arrived. Troubleshoot.**
(1) Was `EnableEvent=Y` passed? (2) Is Integration 2 **activated**, with the event subscription registered? (3) Does the **filter** exactly match the display name (case, spaces)? (4) Look in OIC monitoring for failed instances (download or unzip errors). (5) Check notification limits and the recipient.

**Q12. What's inside the zip and why loop?**
The output file(s) plus the job **.log**. Unzip returns a **list**, so I loop and pick files that **don't end in `.log`**.

**Q13. The job errored. What does your integration do now, and what should it do?**
Now it would look for a non-log file, find none, and send an email without an attachment (or fail). It should **check the status** and, on error, send the **log** to support with the request ID.

**Q14. Why role "Trigger and Invoke" on the connection?**
**Invoke** for calling exportBulkData and getDocumentForDocumentId. **Trigger** for subscribing to Fusion **business events**. One connection is enough because it's the same Fusion system used in both directions.

**Q15. How does the caller know which email belongs to their request?**
Integration 1 returns the **request ID**. Integration 2 includes `REQUESTID` from the event in the email. The request ID is the **correlation key**.

**Q16. What's notificationCode 30?**
A two-digit code for Fusion's **own** notifications. First digit = type, second = when. As commonly documented, `30` is email + bell regardless of outcome. It's separate from OIC's notification.

**Q17. What are the UCM implications of getDocumentForDocumentId?**
It downloads by document ID, but only from the attachments security group or an FAFusionImportExport account. exportBulkData's zip lands in the attachments group, so it works.

**Q18. A user passes a last name with a comma. What breaks?**
`parameterList` is comma-separated, so every following argument shifts. Validate or sanitise inputs.

**Q19. Why not call BIP `runReport` directly like your other integration?**
runReport is **synchronous**: 300 s, 10 MB constraints. ESS runs in the **background** for large or long reports, gives an audit trail, and with exportBulkData Fusion packages and notifies.

**Q20. Why use the ERP adapter for an employee (HCM) report?**
ESS is a common Fusion platform service, and ERPIntegrationService is the supported web service to submit ESS jobs and retrieve their output. The custom job runs a BIP report that can read HCM tables. *(Be ready to say the job definition was created in the Financials/SCM ESS setup task, which is where custom jobs like this are commonly defined.)*

**Q21. What if the event never arrives (outage, mis-configuration)?**
Add a **sweeper**: a scheduled integration that finds submitted request IDs with no completion after N minutes and checks `getESSJobStatus`, then downloads with `downloadESSJobExecutionDetails`.

**Q22. Two users submit at the same time. Any conflict?**
No. Each submit gets a unique request ID, each completion raises its own event, and each Integration 2 instance has its own virtual file system (`/home` is per instance).

**Q23. Why initialise `vOutputFileRef = ''` before the loop?**
A variable assigned inside a loop must be **declared outside** it to be usable after the loop. Initialising it also lets you detect "no output found".

**Q24. How would you send the output to SFTP instead of email?**
Replace the notification with an **FTP adapter invoke (write file)** using `vOutputFileRef`. Email is only for demos or small files.

**Q25. What's the ESS job lifecycle?**
WAIT → READY → RUNNING → SUCCEEDED / WARNING / ERROR, or CANCELLED.

**Q26. How do you find the job's internal name, path and parameters?**
Setup and Maintenance → Manage Enterprise Scheduler Job Definitions and Job Sets → open the job: Name, Path, and the Parameters tab (with their order). I also run it once manually to confirm it works.

**Q27. What's the REST equivalent of ERPIntegrationService?**
The **`/fscmRestApi/resources/11.13.18.05/erpintegrations`** resource, with `OperationName` such as `exportBulkData` or `getDocumentForDocumentId`.

**Q28. Inbound equivalent in ERP?**
`importBulkData` (FBDI): upload a zip and run the import job. It's ERP's counterpart to HDL.

---

## 12. Quick revision cheat sheet

```text
ESS            = Enterprise Scheduler Service = Fusion background jobs (Scheduled Processes)
Job            = definition (path + internal name), positional params (argument1..n),
                 request ID per run, output + .log
Lifecycle      = WAIT → READY → RUNNING → SUCCEEDED/WARNING/ERROR (CANCELLED)
Adapter        = Oracle ERP Cloud Adapter, role Trigger + Invoke, Username Password Token
Service        = ErpIntegrationService (SOAP, /fscmService/ErpIntegrationService?WSDL)
Submit         = exportBulkData(jobName="path,NAME", parameterList="a,b,c",
                 jobOptions="EnableEvent=Y", notificationCode="30") → requestId
Behind scenes  = job runs → "Upload Interface Error and Output Details to UCM"
                 → ExportBulkData_<JobName>_<RequestId>.zip → documentId
Notify         = ERP Integration Outbound Event (or callback URL) → DOCUMENTID, JOBNAME, REQUESTID
Receive        = Integration 2: event trigger + FILTER on JOBNAME (namespace declared)
Download       = getDocumentForDocumentId(DOCUMENTID) → zip
Process        = Stage File UNZIP → for-each files → skip *.log → vOutputFileRef
Deliver        = Notification attachment (demo) / SFTP or API (prod)
Why 2 flows    = async job: submit (token) ≠ receive (ready) → event-driven
Patterns       = Polling (HDL) | Event (this) | Callback URL
Bugs to fix    = param ORDER (date,last,first), [Y0001], check status, no-output case,
                 POST not GET, commas in values, requestId as business identifier
Names          = submit uses INTERNAL name; event/filter shows DISPLAY name
```

---

### Final tip

If you get stuck in the interview, go back to the **token story**: *order → token → kitchen cooks → screen flashes → collect tray → take burger, leave receipt → hand it over.* Every question about this integration maps to one of those steps, and narrating it calmly shows you understand the **asynchronous design**, which is exactly what a 20-year interviewer is testing.