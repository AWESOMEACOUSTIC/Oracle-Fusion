# Orchestration Actions Through Real HCM Scenarios

---

## Coverage map

| Action | S1 Employee Snapshot (sync) | S2 New-Hire Account Watcher (async) | S3 Contact File Load (scheduled) | S4 Reorg Manager Reassignment (async) |
|---|:-:|:-:|:-:|:-:|
| **Assign** | ✅ | ✅ | ✅ | ✅ |
| **Global variables** (scalar) | ✅ | ✅ | ✅ | ✅ |
| **Global variables** (object) | | | ✅ | ✅ |
| **Switch** | ✅ | ✅ | ✅ | ✅ |
| **Map** | ✅ (multi-source merge) | | ✅ | ✅ |
| **Parallel** | ✅ (4 branches) | | | ✅ (2 branches) |
| **While** | | ✅ (polling) | | ✅ (paging + retry) |
| **Wait** | | ✅ (dynamic backoff) | | ✅ (throttle + retry) |
| **For-Each** | | | ✅ (nested) | ✅ (×3) |
| **Scope** + fault handler | | ✅ | ✅ (file + record level) | ✅ (retry pattern) |
| **Data Stitch: Assign** | | | ✅ | ✅ |
| **Data Stitch: Append** | | | ✅ | ✅ |
| **Data Stitch: Remove** | | | | ✅ |
| **Stage File** | | | ✅ Read in Segments · Write · Zip | ✅ Write |
| **Notification** | | ✅ | ✅ (+ attachment) | ✅ (+ attachment) |
| *Bonus:* Logger · Throw New Fault · FTP adapter | Logger | Logger · Throw New Fault | Logger · FTP | Logger · Throw New Fault |

**Suggested order:** S1 → S2 → S3 → S4 (S4 combines almost everything).

> ⚠️ As before: run each Fusion call in **Postman** first, paste real responses into the wizard, and confirm attribute names and lookup codes on your pod.

---

## Before you start: the actions in one page

| Action | What it does | Key rules & gotchas |
|---|---|---|
| **Assign** | Sets **scalar** variables (string, number, boolean, date) with expressions | Scalars only; for objects/arrays use **Data Stitch** |
| **Global variables** | Integration-level variables visible everywhere in the flow. Types: String, Number, Boolean, Date, DateTime, **Object** | An **Object** variable needs a schema that already exists in the integration (e.g. from a trigger, invoke or Stage File definition). Avoid updating globals inside a **parallel** For-Each |
| **Switch** | If / else-if / otherwise routing | Takes the **first** branch that evaluates to true; order your conditions from most specific to least |
| **Map** | Transforms one or more sources into a target shape | Can use **several sources** at once (great after Parallel) |
| **Parallel** | Runs up to **5 branches** at the same time | No branch-specific fault handling (faults go to the **global** fault handler); **don't sync global variables** across branches; each extra branch uses an extra concurrency slot; branch outputs (invoke responses) are usable after the Parallel |
| **While** | Loops while a condition is true | Always add a **max-iterations guard**; iteration limits apply (check current service limits) |
| **Wait** | Pauses the flow for a set time | Allowed in sync, async, scheduled and fire-and-forget flows; duration can be an **expression**; in a **sync** flow it eats into the 5-minute limit |
| **For-Each** | Loops over a repeating element | Optional "process items in parallel"; don't combine that with global-variable updates |
| **Scope** | Groups actions with their **own fault handler** (OIC's try/catch) | Continue after a fault by **not** re-throwing in the handler |
| **Data Stitch** | Builds/edits **complex** variables: **Assign**, **Append**, **Remove** | Reset a list with Assign before reusing it; Remove with an XPath predicate |
| **Stage File** | File toolbox: List, Read Entire File, Read File in Segments, Write (incl. append), Zip, Unzip, Encrypt, Decrypt | Read Entire File is for files up to **100 MB**; use **segments** for bigger files; encrypt/decrypt up to **1 GB** |
| **Notification** | Sends email (with optional attachments) | Default method: **500 KB** body, **2 MB** total including attachments |

---

# S1 · Employee Snapshot API (Sync) — **Parallel · Map · Switch · Assign · Global vars**

### Business story
The HR helpdesk portal shows a one-page **employee snapshot**: profile, line manager, direct reports and upcoming absences. Called **sequentially**, the four Fusion calls take ~4 × 700 ms. The helpdesk complains the page is slow. Since the calls **don't depend on each other** (once you know the person's IDs), run them **in parallel**.

### What you'll learn
- **Parallel**: when it helps (independent calls), and its limits
- **Map with multiple sources**: merging four responses into one
- **Switch** for validation and not-found handling
- **Assign** + **scalar global variables** for IDs and timing
- **Logger** to *prove* the speed-up (sequential v1 vs parallel v2)

### Flow
```
REST trigger GET /employees/{personNumber}/snapshot
 │
 ├─ Assign  gv_PN, gv_StartTs
 ├─ Switch  ValidateInput ── invalid → Map error response → END
 ├─ Invoke  GetPublicWorker (find PersonId + AssignmentId)
 ├─ Switch  Found? ── no → Map NOT_FOUND → END
 ├─ Assign  gv_PersonId, gv_AsgId, gv_Today
 ├─ Parallel ┬─ B1 Invoke GetWorkerProfile
 │           ├─ B2 Invoke GetManagers
 │           ├─ B3 Invoke GetDirectReports
 │           └─ B4 Invoke GetUpcomingAbsences
 ├─ Logger  "snapshot took …"
 ├─ Map     (4 sources) → trigger response
 └─ Return
```

### Global variables
| Name | Type | Purpose |
|---|---|---|
| `gv_PN` | String | Person Number (trimmed) |
| `gv_PersonId` | Number | From publicWorkers |
| `gv_AsgId` | Number | Primary assignment ID |
| `gv_Today` | String | `YYYY-MM-DD` |
| `gv_StartTs` | DateTime | For timing |

### Contract
`GET /employees/{personNumber}/snapshot`
```json
{
  "status": "SUCCESS", "personNumber": "100234", "displayName": "Aesh Kumar",
  "workEmail": "aesh@vision.com", "department": "IT Shared Services", "location": "BLR_TECHPARK",
  "lineManager": { "assignmentNumber": "E100500", "managerType": "LINE_MANAGER" },
  "directReportsCount": 3,
  "directReports": [ { "personNumber": "100301", "displayName": "Ravi N" } ],
  "upcomingAbsences": [ { "absenceType": "Annual Leave", "startDate": "2026-12-22", "endDate": "2026-12-26" } ]
}
```

### Build steps

**1. Integration** `HCM_EMP_SNAPSHOT_SYNC` (App Driven) · **Trigger** `GetSnapshot`: REST, GET, URI `/employees/{personNumber}/snapshot`, response sample above.

**2. Global variables** (canvas → Global variables icon → `+`): create the five variables above.

**3. Assign `InitVars`**
| Variable | Expression |
|---|---|
| `gv_PN` | `normalize-space(personNumber)` |
| `gv_StartTs` | `current-dateTime()` |
| `gv_Today` | `substring(string(current-date()), 1, 10)` |

**4. Switch `ValidateInput`**
- Route `Invalid`: `string-length($gv_PN) = 0 or string-length($gv_PN) > 30` → **Map** to response: status `VALIDATION_ERROR`
- Otherwise → continue

**5. Invoke `GetPublicWorker`**: GET `/publicWorkers` · `q` = `concat("PersonNumber='", $gv_PN, "'")` · `fields` = `PersonId,PersonNumber,DisplayName;assignments:AssignmentId,PrimaryFlag` · `onlyData` = `true`

**6. Switch `Found?`**: `count(items) = 0` → Map `NOT_FOUND` response

**7. Assign `SetIds`**: `gv_PersonId` = `items[1]/PersonId` · `gv_AsgId` = `items[1]/assignments[PrimaryFlag='true'][1]/AssignmentId`

**8. Parallel `GatherSnapshot`** (Actions → Parallel; it starts with 2 branches, add 2 more)
| Branch | Invoke | Endpoint & params |
|---|---|---|
| B1 | `GetWorkerProfile` | GET `/workers` · `q` = PN · `fields` = `PersonNumber,DisplayName;emails:EmailType,EmailAddress;workRelationships:PrimaryFlag;workRelationships.assignments:PrimaryFlag,DepartmentName,LocationCode` · `onlyData=true` |
| B2 | `GetManagers` | GET `/publicWorkers/{PersonId}/child/assignments/{AssignmentId}/child/managers` · templates ← `gv_PersonId`, `gv_AsgId` |
| B3 | `GetDirectReports` | GET `/publicWorkers/{PersonId}/child/assignments/{AssignmentId}/child/directReports` · `limit=50` · `onlyData=true` |
| B4 | `GetUpcomingAbsences` | GET `/absences` · `q` = `concat('personId=', $gv_PersonId, " and startDate >= '", $gv_Today, "'")` · `orderBy=startDate` · `limit=10` · header `REST-Framework-Version: 4` |

Each branch contains **only its invoke (and its request map)**: keep variable updates (Assign) **after** the Parallel.

**9. Logger `Timing`**: `concat('Snapshot gathered for ', $gv_PN, ' started at ', $gv_StartTs, ' finished at ', current-dateTime())`

**10. Map `BuildSnapshot`**: open the final response map; in **Sources** you'll see `GetWorkerProfile`, `GetManagers`, `GetDirectReports` and `GetUpcomingAbsences` responses together:
| Target | Source |
|---|---|
| `displayName` | `GetWorkerProfile/items[1]/DisplayName` |
| `workEmail` | `GetWorkerProfile/items[1]/emails[EmailType='W1'][1]/EmailAddress` |
| `department` / `location` | primary WR → primary assignment `DepartmentName` / `LocationCode` |
| `lineManager` | `GetManagers/items[ManagerType='LINE_MANAGER'][1]` fields |
| `directReportsCount` | `count(GetDirectReports/items)` |
| `directReports` | for-each `GetDirectReports/items` → `personNumber`, `displayName` |
| `upcomingAbsences` | for-each `GetUpcomingAbsences/items` → type, start, end |

### Try this (the learning part)
1. Build **v01.00** with the four invokes **in sequence**; call it 5 times; note the times from the Logger.
2. Build **v02.00** with the **Parallel**; call it 5 times; compare. Write down the difference: that's your interview answer to *"When would you use Parallel?"*
3. **Break a branch**: map an invalid template value in B3. Notice the **whole instance faults** (global fault handler), not just the reports section: no branch-level fault handling. Decide: is that acceptable for this screen? (If not, the "best effort" alternative is sequential calls, each in its own **Scope** that sets a default when it fails.)

### Gotchas
- **Max 5 branches**, and each extra branch takes a concurrency slot: a 4-branch flow called by 100 users at once uses **4×** the slots.
- **Don't write the same global variable in two branches**; global variables aren't synchronised across branches.
- Parallel is for **independent** work. Anything that needs another call's output (like `PersonId`) must run **before** the Parallel.

---

# S2 · New-Hire Account Watcher (Async) — **While · Wait · Switch · Scope · Assign · Global vars · Notification · Throw New Fault**

### Business story
When a new hire is created, Fusion creates their **user account** later (background processes). IT needs the **username** to prepare the laptop and email, and the manager wants to know the account is ready. Today someone refreshes the screen manually. Your integration is called right after the hire (fire-and-forget), then **polls** Fusion until the account exists and has roles, **waiting longer between each check** (backoff). If roles are still missing after a few checks, it tries **auto-provisioning** once. If nothing appears in about an hour, it alerts the IAM team and leaves the instance **Errored** so it can be **resubmitted** later.

### What you'll learn
- **While** with a two-part condition (found? / attempts left?)
- **Wait** with a **dynamic duration** (expression) and **exponential backoff**
- **Switch** with several outcomes inside a loop
- **Scope** so one failed poll doesn't kill the watcher
- **Throw New Fault** to make a business failure visible (and resubmittable) in monitoring
- **Notification** to different audiences per outcome

### Flow
```
REST trigger POST /internal/new-hire-account-watch   (no response → 202, async)
 │
 ├─ Assign  init (found='N', attempt=0, waitSecs=60, maxAttempts=8)
 ├─ While  gv_Found='N' and gv_Attempt < gv_MaxAttempts
 │   ├─ Scope PollOnce
 │   │   ├─ Invoke GetUserAccount (userAccounts by PersonNumber, expand roles)
 │   │   └─ Switch ┬─ no account yet            → (nothing)
 │   │             ├─ SuspendedFlag = true       → gv_Found='SUSPENDED'
 │   │             ├─ account but 0 roles, attempt≥3, not tried → Invoke autoprovisionRoles; gv_AutoTried='Y'
 │   │             └─ account + roles            → gv_Found='Y', gv_Username
 │   │   Fault handler → Logger (transient error), carry on
 │   ├─ Assign gv_Attempt + 1
 │   └─ Switch gv_Found='N' → Wait gv_WaitSecs → Assign gv_WaitSecs = min(gv_WaitSecs×2, 900)
 └─ Switch outcome ┬─ 'Y'         → Notification (manager + IT)
                   ├─ 'SUSPENDED' → Notification (IAM)
                   └─ otherwise   → Notification (IAM, high priority) → Throw New Fault
```

### Global variables
| Name | Type | Initial |
|---|---|---|
| `gv_Found` | String | `'N'` (values: N / Y / SUSPENDED) |
| `gv_Attempt` | Number | `0` |
| `gv_MaxAttempts` | Number | `8` |
| `gv_WaitSecs` | Number | `60` |
| `gv_AutoTried` | String | `'N'` |
| `gv_Username` | String | `''` |
| `gv_GUID` | String | `''` |

### Contract
`POST /internal/new-hire-account-watch` (fire-and-forget, so configure **no response**)
```json
{ "personNumber": "100901", "displayName": "Riya Menon", "managerEmail": "priya.sharma@vision.com",
  "itMailbox": "it.onboarding@vision.com", "iamMailbox": "iam.support@vision.com" }
```

### Build steps

**1. Integration** `HCM_NEWHIRE_ACCOUNT_WATCH_ASYNC` · **Trigger** `WatchAccount`: REST, POST, request sample above, **no response**. Business identifier: `personNumber`.

**2. Global variables** as in the table.

**3. Assign `Init`**: set the initial values (yes, even though they have defaults; explicit init makes the flow readable and safe on resubmit).

**4. While `PollUntilReady`**: condition `$gv_Found = 'N' and $gv_Attempt < $gv_MaxAttempts`

Inside the While:

**4a. Scope `PollOnce`**
- **Invoke `GetUserAccount`**: GET `/userAccounts` · `q` = `concat("PersonNumber='", personNumber, "'")` · `expand` = `userAccountRoles` · `onlyData` = `true`
- **Switch `AccountState`** (order matters: first true wins)
  | Route | Condition | Actions |
  |---|---|---|
  | `NotYet` | `count(items) = 0` | *(Logger "not yet")* |
  | `Suspended` | `items[1]/SuspendedFlag = 'true'` | Assign `gv_Found = 'SUSPENDED'` |
  | `NoRolesTryProvision` | `count(items[1]/userAccountRoles) = 0 and $gv_Attempt >= 3 and $gv_AutoTried = 'N'` | Assign `gv_GUID = items[1]/GUID` → **Invoke `AutoProvisionRoles`**: POST `/userAccounts/{GUID}/action/autoprovisionRoles` (content type `application/vnd.oracle.adf.action+json`) → Assign `gv_AutoTried = 'Y'` |
  | `Ready` | `string-length(items[1]/Username) > 0 and count(items[1]/userAccountRoles) > 0` | Assign `gv_Found = 'Y'`, `gv_Username = items[1]/Username` |
  | Otherwise | account exists, roles not there yet | *(nothing; keep polling)* |
- **Fault handler (Default)**: Logger `concat('Poll ', $gv_Attempt, ' failed: ', <fault reason>)`. **No re-throw**: one failed poll (e.g. a 503 during maintenance) shouldn't stop the watcher.

**4b. Assign `NextAttempt`**: `gv_Attempt = $gv_Attempt + 1`

**4c. Switch `NeedToWait`**: `$gv_Found = 'N' and $gv_Attempt < $gv_MaxAttempts`
- **Wait `Backoff`**: configure the duration with the **expression** `$gv_WaitSecs` (seconds)
- **Switch `CapBackoff`**:
  - `$gv_WaitSecs * 2 > 900` → Assign `gv_WaitSecs = 900`
  - otherwise → Assign `gv_WaitSecs = $gv_WaitSecs * 2`

> Backoff math: waits of 60 + 120 + 240 + 480 + 900 + 900 + 900 s ≈ **59 minutes** over 8 attempts. That's well inside the **6-hour** async limit, and only 8 calls instead of 60 one-minute polls.

**5. Switch `Outcome`** (after the While)
| Route | Condition | Actions |
|---|---|---|
| `Ready` | `$gv_Found = 'Y'` | **Notification** To: `managerEmail` CC: `itMailbox` · Subject: `concat('Account ready for ', displayName)` · Body: `concat('Username: ', $gv_Username, '. Person Number: ', personNumber, '. Checked ', $gv_Attempt, ' time(s).')` |
| `Suspended` | `$gv_Found = 'SUSPENDED'` | **Notification** To: `iamMailbox`: "New hire 100901 has a **suspended** account; possibly a rehire with an old account. Please review." |
| Otherwise | gave up | **Notification** To: `iamMailbox` (subject starts with `[ACTION]`) → **Throw New Fault** code `ACCOUNT_NOT_PROVISIONED`, reason `concat('No ready account for ', personNumber, ' after ', $gv_Attempt, ' checks')` |

### Try this
1. Set `gv_MaxAttempts = 3` and `gv_WaitSecs = 10` for testing; call it with a Person Number that **has** an account → `Ready` on attempt 1.
2. Call it with a **fake** Person Number → watch three polls with 10 → 20 → (no wait after the last) seconds in the activity stream, then the IAM email and an **Errored** instance.
3. Resubmit that errored instance from **Observability → Errors**. Note that it starts from the beginning (`Init`), which is why explicit initialisation matters.
4. Remove the Scope and break the invoke (wrong URI): the first failed poll kills the whole watcher. Put the Scope back.

### Gotchas
- **While conditions are re-evaluated before each pass**: update counters **inside** the loop or it never ends.
- **Wait in a sync flow** counts against the 5-minute limit, which is why this watcher is **async**.
- Throwing a fault at the end is deliberate: a "silent success" with no account would hide a real problem. Async instances can be **resubmitted**; sync ones can't.

---

# S3 · Nightly Contact Details File Load (Scheduled) — **Stage File · For-Each (nested) · Scope · Switch · Assign · Global vars (object) · Data Stitch · Map · Notification**

### Business story
The company's **telephony and email provisioning team** drops a CSV every night with new **work emails** and **desk phone numbers** (after onboarding, relocations, number changes). HR wants them in Fusion by morning. Bad rows must **not** stop good rows, and HR Ops needs an **error file** and a **summary** every morning. If **no file arrives**, that's also a problem: someone should be told.

### What you'll learn
- **FTP adapter** (List, Download, Move) with **OIC File Server** or any SFTP
- **Stage File**: **Read File in Segments**, **Write File**, **Zip**
- **Nested For-Each** (files → records)
- **Two levels of Scope**: file-level and record-level fault handling
- **Switch** for validation and routing by contact type
- **Global variables of type Object** + **Data Stitch Assign & Append** to collect errors
- **Map** from a global object variable into a CSV structure
- **Notification with an attachment**

### Input file
`/inbound/hcm/contacts/CONTACTS_20261203.csv`
```csv
PersonNumber,ContactType,EmailAddress,CountryCode,AreaCode,PhoneNumber
100234,EMAIL,aesh.kumar@vision.com,,,
100235,PHONE,,91,80,41234567
100236,EMAIL,not-an-email,,,
999999,PHONE,,91,80,41239999
```

### Error file produced
`ERRORS_<runId>.csv`
```csv
FileName,LineNo,PersonNumber,ContactType,ErrorCode,ErrorMessage
CONTACTS_20261203.csv,4,100236,EMAIL,INVALID_EMAIL,Email format is invalid
CONTACTS_20261203.csv,5,999999,PHONE,NOT_FOUND,No worker with this Person Number
```

### Flow
```
Schedule (daily 05:30 IST)
 ├─ Assign  init counters, gv_RunId
 ├─ Stage File  WriteErrorHeader (defines the error-file schema)
 ├─ Data Stitch  Assign gv_Errors = empty
 ├─ FTP  ListFiles /inbound/hcm/contacts  (CONTACTS_*.csv)
 ├─ Switch  NoFiles? → Notification "no file received" → END
 ├─ For-Each file
 │   └─ Scope ProcessFile   (fault → stitch append file-level error, move file to /error)
 │       ├─ FTP Download → stage
 │       ├─ Stage File  Read File in Segments (200 rows)
 │       │   └─ For-Each record
 │       │       └─ Scope ProcessRecord  (fault → gv_Failed+1, stitch append error)
 │       │           ├─ Assign gv_Total+1, gv_Line+1
 │       │           ├─ Switch Validate → invalid → stitch append error, gv_Skipped+1
 │       │           ├─ Invoke GetWorkerContacts
 │       │           ├─ Switch Found? → no → stitch append NOT_FOUND
 │       │           ├─ Switch ContactType ┬─ EMAIL → upsert email (POST / PATCH / no change)
 │       │           │                     └─ PHONE → upsert phone
 │       │           └─ Assign gv_Success+1 (or gv_NoChange+1)
 │       ├─ FTP Move file → /archive
 │       └─ Assign gv_Files+1
 ├─ Switch  ErrorsExist?
 │   ├─ Map gv_Errors → Stage File Write ERRORS_<runId>.csv
 │   ├─ Stage File Zip → FTP upload → /outbound/hcm/contacts/errors
 │   └─ Notification HR Ops + attachment
 └─ Notification summary (always)
```

### Global variables
| Name | Type | Purpose |
|---|---|---|
| `gv_RunId` | String | `RUN_20261203_0530` |
| `gv_Files`, `gv_Total`, `gv_Success`, `gv_NoChange`, `gv_Skipped`, `gv_Failed` | Number | Counters |
| `gv_Line` | Number | Line number inside the current file (reset per file) |
| `gv_CurrentFile` | String | File being processed |
| `gv_Errors` | **Object** (schema = error-file record list) | All errors of the run |
| `gv_OneError` | **Object** (schema = one error record) | Built per error, then appended |

> **How to get a schema for an Object variable:** global Object variables need a schema that already exists in the integration. The easy trick: add the **Stage File `WriteErrorHeader`** action first (Write File, with the error CSV sample above as its schema). Its record structure now exists, and you can pick it as the type of `gv_Errors` / `gv_OneError`.

### Connections
| Connection | Type | Notes |
|---|---|---|
| `HCM_FILES_SFTP` | FTP adapter (SFTP) | Point it at **OIC File Server** (enable it under Settings → File Server, create a user and folders) or your training SFTP |
| `FUSION_HCM_REST` | REST invoke | As before |

### Build steps

**1. Integration** `HCM_CONTACTS_FILE_LOAD_SCH` (**Schedule**). Schedule later: daily, e.g. iCal `FREQ=DAILY;BYHOUR=5;BYMINUTE=30` (mind the instance time zone).

**2. Global variables** as in the table (create `gv_Errors`/`gv_OneError` after step 4).

**3. Assign `InitRun`**: counters = 0 · `gv_RunId` = `concat('RUN_', translate(substring(string(current-dateTime()),1,16), '-:T', ''))`

**4. Stage File `WriteErrorHeader`**: operation **Write File** · file name `concat('ERRORS_', $gv_RunId, '.csv')` · output directory `/errors` · schema: **sample delimited file** (the error CSV above, with header) · map: write nothing yet (or only the header). *Its purpose here is to give you the schema.*

**5. Data Stitch `ResetErrors`**: `gv_Errors` → operation **Assign** → empty value. *(Good habit: always reset collection variables at the start.)*

**6. Invoke `ListInboundFiles`** (FTP): operation **List Files** · directory `/inbound/hcm/contacts` · file pattern `CONTACTS_*.csv`

**7. Switch `AnyFiles?`**
- `count(ListInboundFiles/.../file) = 0` → **Notification** to HR Ops: "No contact file received for today's run (`gv_RunId`). Check with the telephony team." → *(end)*
- Otherwise → continue

**8. For-Each `EachFile`** over the listed files (current element `currentFile`; **not** in parallel, because we update global counters)

&nbsp;&nbsp;**8a. Assign** `gv_CurrentFile` = `currentFile/filename` · `gv_Line = 1` (header is line 1)

&nbsp;&nbsp;**8b. Scope `ProcessFile`**
1. **Invoke `DownloadFile`** (FTP): operation **Download File** · input directory/file from `currentFile` · download directory: a stage folder (e.g. `/stage/contacts`)
2. **Stage File `ReadContacts`**: operation **Read File in Segments** · file reference/directory from the download response · **segment size 200** · schema: sample contacts CSV (with header; tick "file has header")
   - Inside the segment scope → **For-Each `EachRecord`** over the segment's records (current element `rec`)
     - **Scope `ProcessRecord`**
       1. **Assign** `gv_Total = $gv_Total + 1`, `gv_Line = $gv_Line + 1`
       2. **Switch `ValidateRecord`**
          | Route | Condition | Actions |
          |---|---|---|
          | `MissingPN` | `string-length(normalize-space(rec/PersonNumber)) = 0` | stitch error `MISSING_PERSON_NUMBER`; `gv_Skipped+1` |
          | `BadType` | `rec/ContactType != 'EMAIL' and rec/ContactType != 'PHONE'` | stitch error `INVALID_CONTACT_TYPE` |
          | `BadEmail` | `rec/ContactType='EMAIL' and (not(contains(rec/EmailAddress,'@')) or not(contains(substring-after(rec/EmailAddress,'@'),'.')))` | stitch error `INVALID_EMAIL` |
          | `BadPhone` | `rec/ContactType='PHONE' and translate(rec/PhoneNumber,'0123456789','') != ''` | stitch error `INVALID_PHONE` |
          | Otherwise | valid | continue to step 3 |
          
          **"Stitch error"** = two Data Stitch statements (build once and copy for each route):
          - **Data Stitch `BuildError`**: `gv_OneError` → **Assign** → FileName = `$gv_CurrentFile`, LineNo = `$gv_Line`, PersonNumber = `rec/PersonNumber`, ContactType = `rec/ContactType`, ErrorCode = `'INVALID_EMAIL'`, ErrorMessage = `'Email format is invalid'`
          - **Data Stitch `AppendError`**: `gv_Errors/record` → **Append** → `gv_OneError`
       3. **Invoke `GetWorkerContacts`**: GET `/workers` · `q` = PN · `fields` = `PersonNumber;emails:EmailAddressId,EmailType,EmailAddress;phones:PhoneId,PhoneType,CountryCodeNumber,AreaCode,PhoneNumber` · **keep links** (you need `workersUniqID`)
       4. **Switch `WorkerFound?`** → not found → stitch error `NOT_FOUND`
       5. **Assign** `varWorkerUniq` = `substring-after(items[1]/links[rel='self']/href,'/workers/')`
       6. **Switch `ByContactType`**
          - `EMAIL` → nested **Switch**: no W1 email → **POST** `/workers/{workersUniqID}/child/emails` (`EmailType=W1`) · same address (case-insensitive) → `gv_NoChange+1` · different → **PATCH** `/workers/{workersUniqID}/child/emails/{EmailAddressId}`
          - `PHONE` → same pattern on `/child/phones` (`PhoneType=W1`)
       7. **Assign** `gv_Success = $gv_Success + 1` (on the create/update paths)
     - **Fault handler of `ProcessRecord`**: `gv_Failed+1` → stitch error with ErrorCode = fault code, ErrorMessage = `substring(<fault reason>, 1, 200)` → **no re-throw** (next record continues)
3. **Invoke `ArchiveFile`** (FTP): **Move File** from `/inbound/hcm/contacts/<file>` to `/archive/hcm/contacts/<file>` *(use Move if your adapter version offers it; otherwise write to archive + delete)*
4. **Assign** `gv_Files = $gv_Files + 1`

&nbsp;&nbsp;**Fault handler of `ProcessFile`** (whole file unreadable, download failed…): stitch error with LineNo `0`, ErrorCode `FILE_FAILED` → FTP move the file to `/error/hcm/contacts` → continue with the next file

**9. Switch `ErrorsExist?`**: `count($gv_Errors/record) > 0`
1. **Stage File `WriteErrors`**: **Write File** `ERRORS_<runId>.csv` (append = No) · **Map**: `gv_Errors/record` → file records (one-to-one; the header comes from the schema)
2. **Stage File `ZipErrors`**: **Zip Files** · directory = the errors directory · zip name `concat('ERRORS_', $gv_RunId, '.zip')`
3. **Invoke `UploadErrorZip`** (FTP Write File): `/outbound/hcm/contacts/errors/`
4. **Notification `ErrorReport`** To HR Ops · Subject `concat('[Contacts load] ', $gv_Failed + $gv_Skipped, ' rows need attention (', $gv_RunId, ')')` · **Attachment** = the error CSV file reference from `WriteErrors`

**10. Notification `RunSummary`** (always): files, total, success, no change, skipped, failed (an HTML table in the body)

**11. Logger** the same summary at Production level (shows in the activity stream even with minimal tracing).

### Try this
1. Run with the 4-row sample → expect `success=2, skipped=1 (bad email), failed/notFound=1`, one error file, two emails.
2. Run with **no file** → "no file received" email.
3. Create a 1,000-row file (copy the good rows) → watch 5 segments of 200 in the activity stream.
4. Upload a file with a **wrong header** → which scope catches it? Does the next file still run?
5. Remove `ResetErrors` and run twice in a row in test mode → are old errors carried over? (In a fresh instance they shouldn't be. Keep the reset anyway: on projects, flows get refactored into loops and resets save you.)

### Gotchas
- **Don't tick "process in parallel"** on these For-Each loops: they update global counters and lists.
- **Read Entire File** is simpler but limited to 100 MB and holds everything in memory; segments scale.
- **CSV realities**: UTF-8 BOM in the first column name, commas inside quoted values, trailing empty lines, Windows line endings. Test them.
- **Message usage**: 1,000 rows × 2–3 calls = thousands of calls. For tens of thousands of rows nightly, **HDL** is the right tool (you'll learn it in SaaS integration); this design fits hundreds of rows.

---

# S4 · Reorg: Reassign a Manager's Team (Async) — **Parallel · While (paging + retry) · For-Each · Scope · Wait (throttle + backoff) · Data Stitch (Assign/Append/Remove) · Global vars · Switch · Map · Stage File · Notification · Throw New Fault**

### Business story
A manager is leaving or a team is moving: **all direct reports** of manager **A** must report to manager **B** from an effective date, **except** a few people HR names (they're going elsewhere). Teams can be large (50–300 people), so it runs **async**. Fusion may **throttle** (HTTP 429) a burst of updates, so you pace the updates and **retry transient errors**. HR wants a **results file** listing who moved and who didn't.

### What you'll learn (this is the "everything" build)
- **Parallel** to fetch both managers at once
- **While** for paging *and* **While** as a **retry loop**
- **For-Each** over request arrays and collected lists
- **Data Stitch Remove** to exclude people from a list, plus **Assign** and **Append**
- **Wait** for **throttling** (pause every N records) and for **retry backoff**
- **Scope** fault handler that decides **retry vs give up** based on the error code
- **Map + Stage File Write** to produce a CSV from a global object
- **Notification with attachment** + **Throw New Fault** when nothing succeeded

### Contract
`POST /corehr/reorg/reassign-team` (async, no response)
```json
{ "oldManagerPersonNumber": "100500", "newManagerPersonNumber": "100777", "effectiveDate": "2027-01-01",
  "excludePersonNumbers": [ "100301", "100322" ], "requestedBy": "hrbp.south@vision.com" }
```

### Results file
```csv
PersonNumber,DisplayName,Result,Attempts,Message
100234,Aesh Kumar,MOVED,1,
100245,Neha S,MOVED,2,Retried after 429
100260,Arjun P,FAILED,1,Future-dated assignment change exists
```

### Global variables
| Name | Type | Purpose |
|---|---|---|
| `gv_Reports` | Object (list: personNumber, displayName) | Work list of people to move |
| `gv_Results` | Object (list: results-file record) | Output |
| `gv_OneResult` | Object (one results record) | Built then appended |
| `gv_Offset`, `gv_Loops`, `gv_PageCount` | Number | Paging |
| `gv_HasMore` | String | Paging flag |
| `gv_Done` | String | `N` / `Y` / `F` per person |
| `gv_Tries` | Number | Retry counter per person |
| `gv_Processed`, `gv_Moved`, `gv_Failed` | Number | Totals |
| `gv_EffectiveOf` | String | `RangeMode=UPDATE;RangeStartDate=…` |
| `gv_NewMgrAsgId` | Number | Target manager's assignment ID |
| `gv_OldPersonId`, `gv_OldAsgId` | Number | For the directReports call |
| `gv_LastError` | String | Last fault message |

> Schemas for the Object variables: add the **Stage File `WriteResults`** action (results CSV sample) early to get the results-record schema; for `gv_Reports`, use the **directReports** invoke response's `items` structure (or another tiny CSV schema via Stage File).

### Flow
```
REST trigger (async)
 ├─ Assign  init + gv_EffectiveOf
 ├─ Parallel ┬─ B1 GetOldManager (publicWorkers → PersonId, AssignmentId)
 │           └─ B2 GetNewManager (workers → active?, AssignmentId)
 ├─ Switch  Validate (not found / same person / new manager inactive) → Notification reject → END
 ├─ Data Stitch  reset gv_Reports, gv_Results
 ├─ While  gv_HasMore='true' and gv_Loops < 20         ← PAGING
 │   ├─ Invoke GetDirectReportsPage
 │   ├─ For-Each item → Data Stitch Append to gv_Reports
 │   └─ Assign offset += count, hasMore, loops+1
 ├─ For-Each excluded PN → Data Stitch REMOVE gv_Reports/report[personNumber = excluded]
 ├─ Switch  Nothing to move? → Notification → END
 ├─ For-Each report in gv_Reports  (sequential)
 │   ├─ Assign gv_Done='N', gv_Tries=0
 │   ├─ While gv_Done='N' and gv_Tries < 3                ← RETRY
 │   │   └─ Scope MoveOne
 │   │       ├─ Invoke GetReportIds (hash IDs, current line manager)
 │   │       ├─ Switch Already reports to new manager? → gv_Done='Y'
 │   │       ├─ Switch Has line manager? → PATCH managers : POST managers  (Effective-Of)
 │   │       └─ Assign gv_Done='Y'
 │   │       Fault → Assign tries+1, gv_LastError
 │   │               Switch transient (429/502/503/504)? → Wait 30×tries s
 │   │                                       otherwise   → Assign gv_Done='F'
 │   ├─ Data Stitch Assign gv_OneResult → Append to gv_Results
 │   ├─ Assign counters
 │   └─ Switch every 10th record → Wait 5 s                ← THROTTLE
 ├─ Map gv_Results → Stage File Write RESULTS_….csv
 ├─ Notification requestedBy + HR Ops (attachment)
 └─ Switch gv_Moved = 0 and gv_Failed > 0 → Throw New Fault
```

### Build steps

**1. Integration** `HCM_REORG_REASSIGN_TEAM_ASYNC` · **Trigger** `ReassignTeam`: REST POST, request sample above, **no response**. Business identifiers: `oldManagerPersonNumber`, `newManagerPersonNumber`, `effectiveDate`.

**2. Assign `Init`**: `gv_Offset=0`, `gv_Loops=0`, `gv_HasMore='true'`, `gv_Processed=0`, `gv_Moved=0`, `gv_Failed=0`, `gv_EffectiveOf = concat('RangeMode=UPDATE;RangeStartDate=', effectiveDate)`

**3. Parallel `GetBothManagers`** (2 branches)
| Branch | Invoke | Details |
|---|---|---|
| B1 | `GetOldManager` | GET `/publicWorkers` · `q` = old PN · `fields` = `PersonId,PersonNumber,DisplayName;assignments:AssignmentId,PrimaryFlag` · `onlyData=true` |
| B2 | `GetNewManager` | GET `/workers` · `q` = new PN · `fields` = `PersonNumber,DisplayName;workRelationships:PrimaryFlag,TerminationDate;workRelationships.assignments:AssignmentId,AssignmentNumber,PrimaryFlag` · `onlyData=true` |

**4. Assign `SetManagerIds`** (after the Parallel): `gv_OldPersonId`, `gv_OldAsgId` from B1; `gv_NewMgrAsgId` from B2's primary WR/assignment

**5. Switch `ValidateRequest`**
| Route | Condition | Action |
|---|---|---|
| `SamePerson` | old PN = new PN | Notification to `requestedBy`: rejected → end |
| `OldNotFound` | `count(GetOldManager/items) = 0` | Notification → end |
| `NewInvalid` | `count(GetNewManager/items) = 0` or the new manager's primary WR has a `TerminationDate` on/before `effectiveDate` | Notification → end |

**6. Data Stitch `ResetLists`**: `gv_Reports` → Assign (empty) · `gv_Results` → Assign (empty)

**7. While `PageDirectReports`**: `$gv_HasMore = 'true' and $gv_Loops < 20`
1. **Invoke `GetDirectReportsPage`**: GET `/publicWorkers/{PersonId}/child/assignments/{AssignmentId}/child/directReports` · templates ← `gv_OldPersonId`, `gv_OldAsgId` · `limit=100`, `offset=$gv_Offset`, `orderBy=PersonNumber`, `onlyData=true`
2. **For-Each `EachReportInPage`** → **Data Stitch `AppendReport`**: `gv_Reports/report` → **Append** → `{ personNumber: PersonNumber, displayName: DisplayName }`
3. **Assign `NextPage`**: `gv_Offset = $gv_Offset + GetDirectReportsPage/count` · `gv_HasMore = string(GetDirectReportsPage/hasMore)` · `gv_Loops = $gv_Loops + 1`

**8. For-Each `EachExclusion`** over `excludePersonNumbers` (current element `excl`)
- **Data Stitch `RemoveExcluded`**: variable `gv_Reports/report[personNumber = $excl]` → operation **Remove**

**9. Switch `AnythingToMove?`**: `count($gv_Reports/report) = 0` → Notification "No reports to move" → end

**10. For-Each `EachReport`** over `gv_Reports/report` (current element `r`; **sequential**)

&nbsp;&nbsp;**10a. Assign `ResetPerPerson`**: `gv_Done='N'`, `gv_Tries=0`, `gv_LastError=''`

&nbsp;&nbsp;**10b. While `RetryMove`**: `$gv_Done = 'N' and $gv_Tries < 3`

&nbsp;&nbsp;&nbsp;&nbsp;**Scope `MoveOne`**
1. **Invoke `GetReportIds`**: GET `/workers` · `q` = `r/personNumber` · `fields` = `PersonNumber;workRelationships:PeriodOfServiceId,PrimaryFlag;workRelationships.assignments:AssignmentNumber,PrimaryFlag;workRelationships.assignments.managers:ManagerAssignmentId,ManagerType` · **keep links**
2. **Assign** hash IDs (same `substring-after` tricks as before): `varWorkerUniq`, `varPOS`, `varAsgUniq`, `varMgrUniq`
3. **Switch `AlreadyMoved?`**: current LINE_MANAGER `ManagerAssignmentId = $gv_NewMgrAsgId` → Assign `gv_Done='Y'`, `gv_LastError='Already reporting to new manager'` *(makes the whole job safe to re-run)*
4. Otherwise **Switch `PatchOrPost`**:
   - `string-length($varMgrUniq) > 0` → **Invoke `PatchManager`**: PATCH `.../assignments/{assignmentsUniqID}/child/managers/{managersUniqID}` · headers `Effective-Of = $gv_EffectiveOf`, `REST-Framework-Version = 4` · body `{ "ManagerAssignmentId": $gv_NewMgrAsgId, "ActionCode": "MANAGER_CHANGE" }`
   - otherwise → **Invoke `PostManager`**: POST `.../child/managers` · body adds `"ManagerType": "LINE_MANAGER"`
   - **Assign** `gv_Done = 'Y'`

&nbsp;&nbsp;&nbsp;&nbsp;**Fault handler of `MoveOne`**
1. **Assign** `gv_Tries = $gv_Tries + 1` · `gv_LastError = substring(<fault reason/details>, 1, 200)`
2. **Switch `TransientOrNot`** (check the fault payload once in the activity stream to see where the HTTP status appears)
   - `contains(<error code>, '429') or contains(<error code>, '503') or contains(<error code>, '502') or contains(<error code>, '504')` → **Wait `RetryBackoff`**: expression `30 * $gv_Tries` seconds *(30 s, then 60 s)*
   - otherwise (400 business error, e.g. future-dated change) → **Assign** `gv_Done = 'F'` *(retrying a 400 is pointless)*

> Retrying is safe here because every attempt **re-reads** the person first (step 1) and skips if they already report to the new manager (step 3). That's how you make retries of a write idempotent.

&nbsp;&nbsp;**10c. Data Stitch `RecordResult`**
- `gv_OneResult` → **Assign** → PersonNumber = `r/personNumber`, DisplayName = `r/displayName`, Result = (`MOVED` if `gv_Done='Y'` else `FAILED`; use two Switch routes with one stitch each), Attempts = `$gv_Tries + 1`, Message = `$gv_LastError`
- `gv_Results/record` → **Append** → `gv_OneResult`

&nbsp;&nbsp;**10d. Assign `Count`**: `gv_Processed + 1`; `gv_Moved + 1` or `gv_Failed + 1`

&nbsp;&nbsp;**10e. Switch `Throttle`**: `$gv_Processed mod 10 = 0` → **Wait `Pace`** 5 seconds *(10 updates, then breathe: avoids 429s instead of just reacting to them)*

**11. Stage File `WriteResults`**: Write File `concat('REORG_', oldManagerPersonNumber, '_', effectiveDate, '.csv')` · **Map**: `gv_Results/record` → CSV records

**12. Notification `ReorgReport`** To `requestedBy`, CC HR Ops · Subject `concat('Reorg ', oldManagerPersonNumber, ' → ', newManagerPersonNumber, ': ', $gv_Moved, ' moved, ', $gv_Failed, ' failed')` · **Attachment**: the results file reference

**13. Switch `TotalFailure?`**: `$gv_Moved = 0 and $gv_Failed > 0` → **Throw New Fault** `REORG_FAILED` (instance shows as Errored; support investigates)

### Try this
1. Use a test manager with 3–5 reports; exclude one → results file has the others, and the excluded person is untouched in Fusion.
2. **Re-run** the same request → every row says "Already reporting to new manager". You've proven idempotency.
3. Force a business error for one person (e.g. create a future-dated assignment change for them in Fusion first) → `FAILED` after **1** attempt (not 3).
4. Temporarily treat 400 as "transient" in the Switch → see 3 attempts with 30 s / 60 s waits, then revert. That shows why retry rules must depend on the error code.
5. Set `limit=2` in paging with 5 reports → watch 3 pages in the activity stream.

### Gotchas
- **Don't modify the list you're looping over.** You iterate `gv_Reports` and write results into a *different* variable (`gv_Results`). Removals happen **before** the loop.
- **Reset per-person variables** at the start of each iteration (`gv_Done`, `gv_Tries`, `gv_LastError`), or the previous person's values leak into the next one.
- **Time budget**: 300 people × (2 calls + 5 s every 10) ≈ a few minutes; worst case with retries is still far below 6 hours. Do this math in interviews.
- **Order of the reorg**: if the people moving are themselves managers, their own teams stay with them (only the line above changes). Confirm that's what HR expects.

---

## Self-check: can you explain each action in one line?

| Action | Your one-liner (fill in after building) | Where you used it |
|---|---|---|
| Assign | | S1–S4 |
| Global variables (scalar / object) | | S1–S4 / S3–S4 |
| Switch | | all |
| Map | | S1, S3, S4 |
| Parallel | | S1, S4 |
| While | | S2, S4 |
| Wait | | S2, S4 |
| For-Each | | S3, S4 |
| Scope | | S2, S3, S4 |
| Data Stitch Assign / Append / Remove | | S3, S4 |
| Stage File (Read Segments / Write / Zip) | | S3, S4 |
| Notification (+ attachment) | | S2, S3, S4 |

## Interview questions these builds prepare you for

1. **"When do you use Parallel, and what are its limits?"** Independent calls only; max 5 branches; no branch-level fault handling; don't share global variables across branches; each branch uses a concurrency slot. (S1)
2. **"How do you poll a long-running process in OIC?"** While + Wait with backoff, a max-attempts guard, a Scope so one failed poll doesn't end the loop, and a fault at the end so the instance can be resubmitted. (S2)
3. **"How do you process a large file without one bad row failing everything?"** Read in segments, For-Each with a per-record Scope, collect errors with Data Stitch into a global object, write an error file, notify. (S3)
4. **"Assign vs Data Stitch?"** Assign = scalars; Data Stitch = complex/object variables with Assign, Append and Remove operations. (S3, S4)
5. **"How do you handle throttling (429) from Fusion?"** Prevent it (pace with Wait every N calls, avoid chatty designs) and react to it (retry loop with increasing waits, only for transient codes). (S4)
6. **"How do you make a bulk update safe to re-run?"** Re-read before each write and skip if the target state already exists. (S4)