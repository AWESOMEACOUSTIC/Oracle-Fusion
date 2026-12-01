# Fusion HCM Core HR: Project-Grade Sync Use Cases

These are the kind of interfaces you meet on real Fusion HCM projects. None of them is "call one API and return". Each one **collects data from several places**, checks it against **business rules a client would actually enforce**, and only then **writes to Fusion**. A wrong write here means a wrong payslip, a compliance breach or a broken org chart.

| # | Use case | Why the client cares | Calls before the write |
|---|---|---|---|
| 1 | **New Hire from ATS** with pre-hire checks | Duplicate persons, hires into closed positions, wrong legal employer → payroll & audit problems | 5–6 |
| 2 | **Rehire of an ex-employee** | Rehiring someone flagged "not eligible", or before the cooling-off period, is a policy breach | 4–5 |
| 3 | **Promotion into a position** | Promotions drive pay, grade and approval chains; wrong position/grade = wrong salary band | 5 |
| 4 | **Internal Transfer** (department + location + manager) | Cross-country moves need a different process; wrong manager = wrong approvals and security | 5 + 2 writes |
| 5 | **Working-Hours Change** (full-time ↔ part-time) | Changes pay, FTE reporting and benefits eligibility | 3–4 |
| 6 | **Contingent Worker Extension** | Co-employment and tenure-limit risk; needs a valid purchase order (cross-pillar check in Procurement) | 4 |

> ⚠️ **Golden rules for every build**
> 1. Run each Fusion call in **Postman** first and paste the **real response** into the OIC wizard. Attribute names and lookup codes (action codes, reason codes, grade codes, assignment categories) **differ by pod and configuration**: confirm with `/describe` and with your functional consultant.
> 2. Never write to Fusion until **every** validation has passed (fail fast, write once).
> 3. After a write, **read it back** for critical changes (confirm), then notify.

---

## 0. Common foundation (build once, reuse everywhere)

### 0.1 Project & connections

Project: **`HCM_COREHR_SYNC`**

| Connection | Adapter / role | Settings |
|---|---|---|
| `COREHR_REST_TRIGGER` | REST · Trigger | OAuth 2.0 (or Basic) |
| `FUSION_HCM_REST` | REST · Invoke | Base URL `https://<pod>/hcmRestApi/resources/11.13.18.05` · Basic Auth · HCM integration user |
| `FUSION_FSCM_REST` | REST · Invoke | Base URL `https://<pod>/fscmRestApi/resources/11.13.18.05` · Basic Auth · user with PO read access *(Use Case 6 only)* |

Every Fusion invoke sends the custom header **`REST-Framework-Version: 4`**. Writes on date-effective objects also send **`Effective-Of`**.

### 0.2 Lookups (OIC → Lookups, inside the project)

| Lookup | Columns | Used in | Example rows |
|---|---|---|---|
| `HCM_GRADE_RANK` | `GRADE_CODE` → `RANK` | UC3 | `G05→5`, `G06→6`, `M01→10` |
| `HCM_REHIRE_COOLING_DAYS` | `TERM_REASON` → `DAYS` | UC2 | `RESIGNATION→0`, `END_OF_CONTRACT→0`, `INVOLUNTARY→365`, `MISCONDUCT→NEVER` |
| `HCM_MIN_PT_HOURS` | `LEGISLATION` → `MIN_WEEKLY_HOURS` | UC5 | `IN→20`, `GB→16`, `US→20` |
| `HCM_STD_WEEKLY_HOURS` | `LEGAL_EMPLOYER` → `HOURS` | UC5 | `Vision India→48`, `Vision UK→37.5` |
| `HCM_ASG_CATEGORY` | `FULL_PART` → `CATEGORY` | UC5 | `FULL_TIME→FR`, `PART_TIME→PR` *(your pod's codes)* |
| `HCM_CWK_MAX_MONTHS` | `LEGISLATION` → `MONTHS` | UC6 | `IN→24`, `DE→18`, `GB→24` |

> Business rules live in **lookups**, not hard-coded in maps, so HR can change a cooling-off period without a code deployment. Interviewers like hearing this.

### 0.3 JavaScript library `hcmDateUtils.js` (Libraries → Register)

XPath is weak at date arithmetic, so register these once and call them with a **JavaScript** action:

```javascript
// Dates are 'YYYY-MM-DD' strings
function daysBetween(fromDate, toDate) {
  var a = new Date(fromDate + 'T00:00:00Z');
  var b = new Date(toDate + 'T00:00:00Z');
  return Math.round((b.getTime() - a.getTime()) / 86400000);
}

function addDays(date, days) {
  var d = new Date(date + 'T00:00:00Z');
  d.setUTCDate(d.getUTCDate() + Number(days));
  return d.toISOString().substring(0, 10);
}

function monthsBetween(fromDate, toDate) {
  var a = new Date(fromDate + 'T00:00:00Z');
  var b = new Date(toDate + 'T00:00:00Z');
  var months = (b.getUTCFullYear() - a.getUTCFullYear()) * 12 + (b.getUTCMonth() - a.getUTCMonth());
  if (b.getUTCDate() < a.getUTCDate()) { months = months - 1; }
  return months;
}
```
After upload, set parameter types (string/number) in the library metadata. Remember the **15-second** JavaScript execution limit; these run in milliseconds.

### 0.4 Shared child integration A: `HCM_WORKER_CONTEXT_GET_SYNC`

Almost every use case needs the same facts about a person. Build it **once** and call it with **Call Integration**.

**Trigger:** `POST /internal/worker-context` · request `{ "personNumber": "100234", "asOfDate": "2027-01-01" }`

**Invoke `GetWorker`** (GET `/workers`, **no `onlyData`**, so links come back)
| Param | Value |
|---|---|
| `q` | `concat("PersonNumber='", personNumber, "'")` |
| `effectiveDate` | `asOfDate` *(reads date-effective data as of that date; confirm the parameter on your pod)* |
| `fields` | `PersonId,PersonNumber,DisplayName,DateOfBirth;emails:EmailType,EmailAddress;workRelationships:PeriodOfServiceId,LegalEmployerName,LegislationCode,WorkerType,StartDate,TerminationDate,ProjectedTerminationDate,PrimaryFlag;workRelationships.assignments:AssignmentId,AssignmentNumber,PrimaryFlag,EffectiveStartDate,BusinessUnitName,DepartmentId,DepartmentName,LocationId,LocationCode,PositionId,JobId,GradeId,GradeCode,NormalHours,Frequency,FullPartTime,AssignmentCategory;workRelationships.assignments.managers:ManagerAssignmentId,ManagerAssignmentNumber,ManagerType` |

**Response (flattened, primary work relationship + primary assignment)**
```json
{
  "found": true, "active": true,
  "personId": 300100111, "personNumber": "100234", "displayName": "Aesh Kumar", "workEmail": "aesh@vision.com",
  "workerUniqID": "00020000000EACED...", "periodOfServiceId": 300100222, "assignmentUniqID": "00020000000EACED...",
  "legalEmployerName": "Vision India", "legislationCode": "IN", "workerType": "E",
  "startDate": "2026-08-01", "terminationDate": "", "projectedTerminationDate": "",
  "assignmentId": 300100333, "assignmentNumber": "E100234", "assignmentEffectiveStartDate": "2026-08-01",
  "businessUnitName": "Vision India BU", "departmentId": 3001, "departmentName": "IT Shared Services",
  "locationId": 4001, "locationCode": "BLR_TECHPARK", "positionId": 5001, "jobId": 6001,
  "gradeId": 7001, "gradeCode": "G05", "normalHours": 48, "frequency": "W",
  "fullPartTime": "FULL_TIME", "assignmentCategory": "FR",
  "lineManagerAssignmentId": 300100999, "lineManagerAssignmentNumber": "E100500", "managersUniqID": "00020000000EACED..."
}
```
Key mappings:
- `workerUniqID` = `substring-before(substring-after($asgSelfHref,'/workers/'),'/child/')`
- `assignmentUniqID` = `substring-after($asgSelfHref,'/child/assignments/')`
- `managersUniqID` = `substring-after(managers[ManagerType='LINE_MANAGER'][1]/links[rel='self']/href,'/child/managers/')`
- `active` = primary WR has no `TerminationDate`, or it's later than `asOfDate`

### 0.5 Shared child integration B: `HCM_POSITION_CHECK_SYNC`

**Trigger:** `POST /internal/position-check` · `{ "positionCode": "POS-IT-0042", "businessUnitName": "Vision India BU", "asOfDate": "2027-01-01" }`

**Invoke `GetPosition`** (GET `/positions`)
| Param | Value |
|---|---|
| `q` | `concat("PositionCode='", positionCode, "'")` *(add the BU filter your pod supports, e.g. `BusinessUnitId`; or query `positionsLovV2`, which allows `BusinessUnitName`)* |
| `effectiveDate` | `asOfDate` |
| `expand` | `validGrades` |
| `onlyData` | `true` |

**Response**
```json
{ "found": true, "positionId": 5002, "positionCode": "POS-IT-0042", "positionName": "IT Lead",
  "activeStatus": "A", "hiringStatus": "APPROVED", "headCount": 1, "fte": 1, "fullPartTime": "FULL_TIME",
  "jobId": 6002, "departmentId": 3001, "locationId": 4001, "businessUnitId": 2001,
  "validGradeIds": [7002, 7003], "usable": true, "reason": "" }
```
`usable` = `found and activeStatus='A' and hiringStatus='APPROVED'`; otherwise `reason` = `POSITION_INACTIVE` / `POSITION_NOT_APPROVED` (e.g. PROPOSED or FROZEN) / `POSITION_NOT_FOUND`.

> **Vacancy (headcount) check:** `HeadCount` tells you how many incumbents are allowed, but not how many there are now. On projects this is done one of three ways: (a) Fusion's own position incumbent validation (configured by the functional team; your write then fails with a 400 you must catch), (b) a small **BI Publisher report** called from OIC that counts active assignments on the position, (c) a REST query on worker assignments filtered by `PositionId`, if your pod supports that filter. Agree on one with the functional lead; the use cases below assume (a) + catch the 400, and mark where (b) plugs in.

### 0.6 Standard response & fault design
Every trigger returns:
```json
{ "status": "SUCCESS | <BUSINESS_CODE> | FUSION_REJECTED | PARTIAL_COMPLETE",
  "message": "...", "personNumber": "...", "checks": [ { "rule": "POSITION_APPROVED", "result": "PASS" } ] }
```
- **Business rule failures** → normal response with a specific status and **the list of checks** (the caller sees exactly which rule failed).
- **Fusion 4xx on the write** → scope fault handler → `FUSION_REJECTED` + Fusion's message.
- **Technical failures** (401, 5xx, child integration down) → global fault handler → Notification to support → re-throw.
- **Never log** national IDs, dates of birth or bank data in Logger/notifications; mask them: `concat('****', substring($nid, string-length($nid) - 3))`.

### 0.7 The pattern every use case follows
```
1. VALIDATE INPUT      (no calls: formats, mandatory fields, dates)
2. GATHER              (worker context, position, manager, lookups, other pillars)
3. VALIDATE BUSINESS   (all rules → collect PASS/FAIL into "checks")
4. ACT                 (one write, or ordered writes with partial-failure handling)
5. CONFIRM             (read back critical values)
6. NOTIFY              (HR / manager / payroll / downstream teams)
7. RESPOND             (status + checks + key IDs)
```

---

## Use Case 1 · New Hire from ATS with Pre-Hire Validation

### Business story
Recruiting runs in a **third-party ATS**. When an offer is accepted, the ATS calls OIC with the candidate's details and the **position** they're hired into. The ATS waits for a **Person Number** to show on the candidate's record and to trigger IT provisioning.

**What goes wrong on real projects without checks:**
- The same person gets **two person records** (they worked here before, or the ATS resent the request) → two payroll records, broken history.
- Hires into a **frozen / not-approved position** → budget breach.
- Manager in another legal employer, or already terminated → approvals routed to nobody.
- Hire dates far in the past → retro payroll.

### Contract
`POST /corehr/hires`
```json
{
  "candidateId": "ATS-77812",
  "firstName": "Riya", "lastName": "Menon", "dateOfBirth": "1999-04-12",
  "personalEmail": "riya.menon@gmail.com",
  "legislationCode": "IN", "nationalIdType": "ORA_HRX_AADHAAR", "nationalId": "123412341234",
  "legalEmployerName": "Vision India", "businessUnitName": "Vision India BU",
  "positionCode": "POS-IT-0042", "managerPersonNumber": "100500", "hireDate": "2027-01-04"
}
```
Response (success)
```json
{ "status": "SUCCESS", "message": "Employee created", "candidateId": "ATS-77812",
  "personNumber": "100901", "assignmentNumber": "E100901",
  "checks": [ { "rule": "NO_DUPLICATE_NATIONAL_ID", "result": "PASS" }, { "rule": "POSITION_APPROVED", "result": "PASS" } ] }
```
Business statuses: `ALREADY_HIRED`, `DUPLICATE_ACTIVE`, `REHIRE_REQUIRED`, `POSSIBLE_DUPLICATE`, `POSITION_NOT_USABLE`, `BU_MISMATCH`, `MANAGER_INVALID`, `HIRE_DATE_OUT_OF_WINDOW`, `FUSION_REJECTED`.

### API call map
| # | Call | Endpoint | Why |
|---|---|---|---|
| C1 | Duplicate by national ID | GET `/workers?q=nationalIdentifiers.NationalIdentifierNumber='…'` | Is this person already in Fusion? |
| C2 | Duplicate by name + DOB | GET `/workers?q=names.LastName='…' and DateOfBirth='…'` | Catches records created without a national ID |
| C3 | Position check | Call `HCM_POSITION_CHECK_SYNC` | Position active, approved, right BU |
| C4 | Manager context | Call `HCM_WORKER_CONTEXT_GET_SYNC` | Manager active on the hire date, same legal employer |
| C5 | Date window | JavaScript `daysBetween` | Not more than 30 days back, not more than 120 days ahead |
| W1 | Create employee | POST `/workers` + `Effective-Of: RangeStartDate=<hireDate>` | The hire |
| R1 | Confirm | (from W1 response) | Person Number + assignment number |

> Filtering on child attributes (`names.LastName`, `nationalIdentifiers.…`) is supported by the workers resource. Test the exact syntax in Postman, and make sure the integration user has access to national identifiers.

### Decision rules
| Check | Rule | Fail status |
|---|---|---|
| R1 | C1 found + active WR in **same LE** with `StartDate = hireDate` | `ALREADY_HIRED` (return the existing PN: a safe retry) |
| R2 | C1 found + any active WR | `DUPLICATE_ACTIVE` |
| R3 | C1 found + all WRs terminated | `REHIRE_REQUIRED` (return PN; caller uses Use Case 2) |
| R4 | C1 empty but C2 finds a match | `POSSIBLE_DUPLICATE` → **Notification to HR Ops**, no hire |
| R5 | `C3.usable = false` | `POSITION_NOT_USABLE` + reason |
| R6 | Position's BU ≠ request BU | `BU_MISMATCH` |
| R7 | Manager not found / not active on hire date / different legal employer | `MANAGER_INVALID` |
| R8 | `daysBetween(today, hireDate) < -30 or > 120` | `HIRE_DATE_OUT_OF_WINDOW` |

### Build steps

**Step 1 · Integration** `HCM_NEW_HIRE_CREATE_SYNC` (App Driven)

**Step 2 · Trigger `CreateHire`** (`COREHR_REST_TRIGGER`)
| Field | Value |
|---|---|
| Relative URI | `/corehr/hires` |
| Action | POST |
| Request / Response | JSON samples above (make `checks` a 2-item array in the sample) |

**Step 3 · Switch `ValidateInput`** (no Fusion calls yet)
- Any mandatory field empty → `VALIDATION_ERROR` listing the missing fields
- `string-length(hireDate) != 10` or `dateOfBirth` invalid → `VALIDATION_ERROR`
- Age check: JavaScript `daysBetween(dateOfBirth, hireDate) < 18*365` → `VALIDATION_ERROR` "Under minimum working age" *(use your client's legal rule)*

**Step 4 · Assign `Init`**: `varToday` = `substring(string(current-date()),1,10)`, `varMaskedNid` = masked national ID, `varChecks` (empty array variable)

**Step 5 · Invoke `C1_FindByNationalId`** (GET `/workers`)
- `q` = `concat("nationalIdentifiers.NationalIdentifierNumber='", nationalId, "'")`
- `fields` = `PersonNumber;workRelationships:LegalEmployerName,StartDate,TerminationDate,PrimaryFlag`
- `onlyData` = `true`

**Step 6 · Switch `DuplicateDecision`** (R1 → R2 → R3, in that order). Each route maps its response and ends the flow. Otherwise, Data Stitch → append `{rule: NO_DUPLICATE_NATIONAL_ID, result: PASS}` to `varChecks`.

**Step 7 · Invoke `C2_FindByNameDob`** (GET `/workers`)
- `q` = `concat("names.LastName='", lastName, "' and DateOfBirth='", dateOfBirth, "'")`
- `fields` = `PersonNumber,DisplayName,DateOfBirth`
- Switch: `count(items) > 0` →
  - **Notification** to HR Ops: subject `concat('Possible duplicate for candidate ', candidateId)`, body: candidate name, DOB, the matching Person Numbers, masked national ID
  - Response `POSSIBLE_DUPLICATE` (HR decides; no hire)

**Step 8 · Call Integration `C3_PositionCheck`** → `HCM_POSITION_CHECK_SYNC` with positionCode, BU, `asOfDate = hireDate`
- Switch: `usable='false'` → `POSITION_NOT_USABLE`
- *(Optional vacancy plug-in (b): invoke a BIP report counting incumbents; if `count ≥ headCount` → `NO_VACANCY`)*

**Step 9 · Call Integration `C4_ManagerContext`** → `HCM_WORKER_CONTEXT_GET_SYNC` with managerPersonNumber, `asOfDate = hireDate`
- Switch: `found='false' or active='false' or legalEmployerName != request.legalEmployerName` → `MANAGER_INVALID`

**Step 10 · JavaScript `C5_DateWindow`** → `daysBetween(varToday, hireDate)` → Switch on the result → `HIRE_DATE_OUT_OF_WINDOW`

**Step 11 · Scope `W1_CreateEmployee`**
- **Invoke `CreateWorker`**: POST `/workers`
  - Custom headers: `Effective-Of` = `concat('RangeStartDate=', hireDate)`, `REST-Framework-Version` = `4`
  - Body mapping:

```json
{
  "DateOfBirth": "<dateOfBirth>",
  "names": [ { "LegislationCode": "<legislationCode>", "FirstName": "<firstName>", "LastName": "<lastName>" } ],
  "emails": [ { "EmailType": "H1", "EmailAddress": "<personalEmail>", "PrimaryFlag": true } ],
  "nationalIdentifiers": [ { "LegislationCode": "<legislationCode>", "NationalIdentifierType": "<nationalIdType>",
                             "NationalIdentifierNumber": "<nationalId>", "PrimaryFlag": true } ],
  "workRelationships": [ {
      "LegalEmployerName": "<legalEmployerName>", "WorkerType": "E", "PrimaryFlag": true,
      "assignments": [ {
          "ActionCode": "HIRE",
          "BusinessUnitName": "<businessUnitName>",
          "PositionId": "<C3.positionId>",
          "JobId": "<C3.jobId>", "DepartmentId": "<C3.departmentId>", "LocationId": "<C3.locationId>",
          "managers": [ { "ManagerAssignmentId": "<C4.assignmentId>", "ManagerType": "LINE_MANAGER", "ActionCode": "HIRE" } ]
      } ]
  } ]
}
```
  > Send job, department and location **explicitly** even though they come from the position. Don't rely on position defaulting through the API; values like FTE or grade step aren't always synchronised the way they are in the UI.
  > If your pod rejects the nested `managers` on create, remove it and add the manager with a second call (POST `.../assignments/{id}/child/managers`), using the partial-failure handling from Use Case 4.
- **Assign** `varPN` = response `PersonNumber`, `varAsgNumber` = `workRelationships[1]/assignments[1]/AssignmentNumber`
- **Scope fault handler** → `FUSION_REJECTED` + Fusion's message (e.g. invalid national ID format, headcount exceeded)

**Step 12 · Notification** (success) to the hiring manager (`C4.workEmail`) and the HR shared mailbox: "Riya Menon (100901) joins on 4 Jan 2027 as IT Lead."

**Step 13 · Respond** · Business identifiers: `candidateId` (primary), `personNumber`, `positionCode`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Brand-new candidate, approved position | SUCCESS + Person Number |
| 2 | ATS retries the same request | `ALREADY_HIRED` with the **same** Person Number (no second person) |
| 3 | National ID belongs to an active employee | `DUPLICATE_ACTIVE` |
| 4 | National ID belongs to an ex-employee | `REHIRE_REQUIRED` |
| 5 | No national ID match but same last name + DOB | `POSSIBLE_DUPLICATE` + HR email |
| 6 | Position is FROZEN | `POSITION_NOT_USABLE` |
| 7 | Manager terminated last month | `MANAGER_INVALID` |
| 8 | Hire date 90 days in the past | `HIRE_DATE_OUT_OF_WINDOW` |
| 9 | Position full and Fusion enforces headcount | `FUSION_REJECTED` with Fusion's message |

### Edge cases (talk about these in interviews)
- **Name + DOB false positives** (common names): that's why it routes to HR instead of auto-rejecting.
- **Personal data in logs**: mask national IDs; set tracing back to Production after testing so payloads aren't kept.
- **Sync time**: 5 lookups + 1 create is a few seconds, well inside 5 minutes. A hire with documents, photos and many children would push you toward async.
- **ATS sends updates after hire** (start date moved): that's a different integration (change start date), not a re-run of this one.

---

## Use Case 2 · Rehire of an Ex-Employee

### Business story
A former employee rejoins. Fusion must **reuse the same person record** (history, Person Number) and add a **new work relationship**. HR policy: no rehire if they were marked **not recommended for rehire**, and a **cooling-off period** depends on why they left (e.g. 0 days after resignation, 365 days after involuntary exit, never after misconduct).

**What goes wrong without checks:** a second person is created (breaks history), someone dismissed for misconduct is rehired, or a rehire lands on top of a still-active relationship.

### Contract
`POST /corehr/rehires`
```json
{ "personNumber": "100120", "legalEmployerName": "Vision India", "businessUnitName": "Vision India BU",
  "positionCode": "POS-FIN-0007", "managerPersonNumber": "100500", "rehireDate": "2027-02-01",
  "rehireReasonCode": "REHIRE_BACKFILL", "requestedBy": "hr.ops@vision.com" }
```
Statuses: `SUCCESS`, `NOT_FOUND`, `STILL_ACTIVE`, `NOT_RECOMMENDED_FOR_REHIRE`, `NEVER_REHIRE`, `COOLING_OFF`, `REHIRE_BEFORE_TERMINATION`, `POSITION_NOT_USABLE`, `MANAGER_INVALID`, `FUSION_REJECTED`.

### API call map
| # | Call | Endpoint | Why |
|---|---|---|---|
| C1 | Person + **all** work relationships | GET `/workers?q=PersonNumber='…'` with `fields` on `workRelationships` and the latest assignment's action/reason | Status, termination date, rehire flag, termination reason |
| C2 | Cooling-off rule | Lookup `HCM_REHIRE_COOLING_DAYS` by termination reason | Policy |
| C3 | Gap since termination | JavaScript `daysBetween(lastTerminationDate, rehireDate)` | Compare to C2 |
| C4 | Position | Call `HCM_POSITION_CHECK_SYNC` | As in UC1 |
| C5 | Manager | Call `HCM_WORKER_CONTEXT_GET_SYNC` | As in UC1 |
| W1 | Add work relationship | POST `/workers/{workersUniqID}/child/workRelationships` + `Effective-Of: RangeStartDate=<rehireDate>` | The rehire |

### Decision rules
| Rule | Fail status |
|---|---|
| Person not found | `NOT_FOUND` |
| Any WR without `TerminationDate` (or terminating after `rehireDate`) | `STILL_ACTIVE` |
| `rehireDate` ≤ latest `TerminationDate` | `REHIRE_BEFORE_TERMINATION` |
| Latest WR's rehire recommendation = No | `NOT_RECOMMENDED_FOR_REHIRE` |
| Lookup days = `NEVER` | `NEVER_REHIRE` |
| `daysBetween(termDate, rehireDate)` < lookup days | `COOLING_OFF` (include the earliest allowed date via `addDays`) |
| Position / manager checks fail | as in UC1 |

### Build steps

**Step 1 · Integration** `HCM_REHIRE_SYNC` · **Trigger** `RehireWorker`: POST `/corehr/rehires`

**Step 2 · Switch `ValidateInput`**: mandatory fields, date format

**Step 3 · Invoke `C1_GetPersonHistory`** (GET `/workers`, keep links)
- `q` = PN filter
- `fields` = `PersonNumber,DisplayName;workRelationships:PeriodOfServiceId,LegalEmployerName,WorkerType,StartDate,TerminationDate,PrimaryFlag,<rehire recommendation attribute>;workRelationships.assignments:ActionCode,ReasonCode,EffectiveStartDate`
  > The work relationship has a **Rehire Recommendation** (Yes/No) captured at termination. Find its exact REST attribute name with `/describe` on your pod. The termination action/reason is on the assignment row created by the termination: confirm in Postman which fields carry it.
- **Assign**
  - `varWorkerUniq` = `substring-after(items[1]/links[rel='self']/href, '/workers/')`
  - `varLatestWR` = the work relationship with the **latest** `TerminationDate`. In XPath 1.0 there's no `max()` on dates, so either (a) a For-Each that keeps the highest `number(translate(TerminationDate,'-',''))` in a variable, or (b) a small JS function `latestDate(csvOfDates)`. Option (a) is good For-Each + Assign practice.
  - `varTermReason` = that relationship's termination `ReasonCode` (or `ActionCode`, per your config)

**Step 4 · Switch `EligibilityRules`** (in the order of the table above)
- `STILL_ACTIVE`: `count(items[1]/workRelationships[not(TerminationDate) or TerminationDate='']) > 0`
- `NOT_RECOMMENDED_FOR_REHIRE`: rehire flag = `N` / `false`
- **Lookup** `varCoolDays` = `dvm:lookupValue('HCM_REHIRE_COOLING_DAYS','TERM_REASON',$varTermReason,'DAYS','0')`
- `NEVER_REHIRE`: `$varCoolDays = 'NEVER'`
- **JavaScript** `daysBetween($varLatestTermDate, rehireDate)` → `varGap`
- `COOLING_OFF`: `$varGap < number($varCoolDays)` → also JavaScript `addDays($varLatestTermDate, $varCoolDays)` → `earliestRehireDate` in the message

**Step 5 · Call `C4_PositionCheck`** and **`C5_ManagerContext`** (as in UC1 steps 8–9)

**Step 6 · Scope `W1_AddWorkRelationship`**
- **Invoke** POST `/workers/{workersUniqID}/child/workRelationships`
  - Template `workersUniqID` ← `$varWorkerUniq`
  - Headers: `Effective-Of` = `concat('RangeStartDate=', rehireDate)`, `REST-Framework-Version` = `4`
  - Body:
```json
{ "LegalEmployerName": "<legalEmployerName>", "WorkerType": "E", "PrimaryFlag": true,
  "assignments": [ { "ActionCode": "<rehire action code, e.g. HIRE_ADD_WORK_RELATION or REHIRE>",
                     "ReasonCode": "<rehireReasonCode>", "BusinessUnitName": "<businessUnitName>",
                     "PositionId": "<C4.positionId>", "JobId": "<C4.jobId>",
                     "DepartmentId": "<C4.departmentId>", "LocationId": "<C4.locationId>",
                     "managers": [ { "ManagerAssignmentId": "<C5.assignmentId>", "ManagerType": "LINE_MANAGER" } ] } ] }
```
  > Oracle's "Add a Work Relationship" example uses `HIRE_ADD_WORK_RELATION`; many clients configure a dedicated **rehire** action. Use what your functional team set up, because reports and approvals key off it.
- Fault handler → `FUSION_REJECTED`

**Step 7 · Notification** to `requestedBy` + new manager · **Respond** (PN unchanged + new assignment number)

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Resigned 2 years ago, recommended | SUCCESS, same PN, new WR |
| 2 | Still active | `STILL_ACTIVE` |
| 3 | Terminated (involuntary) 100 days ago | `COOLING_OFF` + earliest date |
| 4 | Terminated for misconduct | `NEVER_REHIRE` |
| 5 | Rehire flag = No | `NOT_RECOMMENDED_FOR_REHIRE` |
| 6 | Rehire date = termination date | `REHIRE_BEFORE_TERMINATION` |
| 7 | Person had 3 past relationships | Uses the **latest** termination |
| 8 | Unknown reason code (not in lookup) | Default `0` days. Is that safe? Discuss with HR (maybe default to "manual review" instead) |

### Edge cases
- **Rehire into a different legal employer/country** = different legislation, national ID type and payroll: often handled as a separate flow.
- **Pending worker / offer already exists** for the person (created by Recruiting) → Fusion rejects; surface the message clearly.
- **Default values in lookups are business decisions**: "unknown reason → allow" vs "unknown reason → manual review" belongs in the design doc, not in your head.

---

## Use Case 3 · Promotion into a Position

### Business story
Promotions are approved in a **talent/workflow tool** (or a custom VBCS app). Once approved, OIC must move the employee into the **new position** with the right **grade**, from the approved **effective date**. Payroll and compensation depend on it.

**What goes wrong without checks:** "promotion" into a lower grade (actually a demotion), a grade not valid for the position, a frozen position, a promotion dated before the employee's last change (overwrites history), or the same request applied twice.

### Contract
`POST /corehr/promotions`
```json
{ "personNumber": "100234", "targetPositionCode": "POS-IT-0042", "targetGradeCode": "G06",
  "effectiveDate": "2027-04-01", "reasonCode": "PROMOTION_MERIT", "approvalRef": "WF-2027-0311",
  "requestedBy": "hrbp.south@vision.com" }
```
Statuses: `SUCCESS`, `NOT_FOUND`, `INACTIVE`, `SAME_POSITION`, `POSITION_NOT_USABLE`, `GRADE_NOT_VALID_FOR_POSITION`, `NOT_A_PROMOTION`, `EFFECTIVE_DATE_TOO_EARLY`, `ALREADY_APPLIED`, `FUSION_REJECTED`.

### API call map
| # | Call | Why |
|---|---|---|
| C1 | `HCM_WORKER_CONTEXT_GET_SYNC` (as of `effectiveDate`) | Current position, grade, assignment row start date, hash IDs |
| C2 | `HCM_POSITION_CHECK_SYNC` (target, with `validGrades`) | Target usable, its job/dept/location, valid grades |
| C3 | GET grade ID for `targetGradeCode` (grades LOV resource on your pod) **or** read it from the position's `validGrades` | Need `GradeId` for the write |
| C4 | Lookup `HCM_GRADE_RANK` for current + target grade | Is it really a promotion? |
| C5 | `HCM_WORKER_CONTEXT_GET_SYNC` as of **4712-12-31** | Detect **future-dated** changes after the effective date |
| W1 | PATCH assignment, `Effective-Of: RangeMode=UPDATE;RangeStartDate=<date>`, `ActionCode=PROMOTION` | The promotion |
| R1 | `HCM_WORKER_CONTEXT_GET_SYNC` again (as of `effectiveDate`) | Confirm position & grade are now correct |

### Decision rules
| Rule | Fail status |
|---|---|
| C1 not found / not active on effective date | `NOT_FOUND` / `INACTIVE` |
| C1 position = target **and** grade = target | `ALREADY_APPLIED` (safe retry) |
| C1 position = target but grade differs | `SAME_POSITION` (it's a grade change, a different process) |
| C2 not usable | `POSITION_NOT_USABLE` |
| Target grade not in C2 `validGradeIds` | `GRADE_NOT_VALID_FOR_POSITION` |
| `rank(target) ≤ rank(current)` | `NOT_A_PROMOTION` (route to transfer/demotion) |
| `effectiveDate` < C1 `assignmentEffectiveStartDate` | `EFFECTIVE_DATE_TOO_EARLY` (would split existing history) |
| C5 `assignmentEffectiveStartDate` > `effectiveDate` | `FUTURE_CHANGE_EXISTS` (HR must review the later change first) |

### Build steps

**Step 1 · Integration** `HCM_PROMOTION_SYNC` · **Trigger** `PromoteWorker`: POST `/corehr/promotions`

**Step 2 · Switch `ValidateInput`**: mandatory fields, date format, `approvalRef` present (no approval reference → no promotion; that's an audit requirement)

**Step 3 · Call `C1_Context`** (asOfDate = effectiveDate) → Switch NOT_FOUND / INACTIVE

**Step 4 · Call `C2_TargetPosition`** → Switch POSITION_NOT_USABLE

**Step 5 · Assign `ResolveGrade`**
- `varTargetGradeId` = grade ID for `targetGradeCode` (C3)
- `varCurRank` = `dvm:lookupValue('HCM_GRADE_RANK','GRADE_CODE',C1.gradeCode,'RANK','0')`
- `varNewRank` = same for `targetGradeCode`

**Step 6 · Switch `PromotionRules`** (table order): ALREADY_APPLIED → SAME_POSITION → GRADE_NOT_VALID (`count(C2.validGradeIds[. = $varTargetGradeId]) = 0`) → NOT_A_PROMOTION (`number($varNewRank) <= number($varCurRank)`) → EFFECTIVE_DATE_TOO_EARLY (numeric date compare)

**Step 7 · Call `C5_FutureCheck`** (asOfDate = `4712-12-31`) → Switch: `number(translate(C5.assignmentEffectiveStartDate,'-','')) > number(translate(effectiveDate,'-',''))` → `FUTURE_CHANGE_EXISTS`

**Step 8 · Scope `W1_Promote`**
- **Invoke** PATCH `/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}/child/assignments/{assignmentsUniqID}`
  - Templates ← C1 `workerUniqID`, `periodOfServiceId`, `assignmentUniqID`
  - Headers: `Effective-Of` = `concat('RangeMode=UPDATE;RangeStartDate=', effectiveDate)`, `REST-Framework-Version` = `4`
  - Body:
```json
{ "ActionCode": "PROMOTION", "ReasonCode": "<reasonCode>",
  "PositionId": "<C2.positionId>", "JobId": "<C2.jobId>", "GradeId": "<varTargetGradeId>",
  "DepartmentId": "<C2.departmentId>", "LocationId": "<C2.locationId>" }
```
- Fault handler → `FUSION_REJECTED` (e.g. headcount exceeded on the position, invalid reason code)

**Step 9 · Call `R1_Confirm`** (asOfDate = effectiveDate) → Switch: position or grade not as expected → `status = PARTIAL_COMPLETE` + Notification to HR Ops *(rare, but this is how you catch silent defaulting)*

**Step 10 · Notification** to the employee's manager + `requestedBy`: "Promotion to IT Lead (G06) effective 1 Apr 2027 recorded. Ref WF-2027-0311."

**Step 11 · Respond** · Business identifiers: `personNumber`, `approvalRef`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | G05 → G06 into an approved position | SUCCESS; Fusion history shows a new row from the effective date |
| 2 | Same request again | `ALREADY_APPLIED` |
| 3 | G06 → G05 | `NOT_A_PROMOTION` |
| 4 | Grade not valid for the position | `GRADE_NOT_VALID_FOR_POSITION` |
| 5 | Effective date before the last assignment change | `EFFECTIVE_DATE_TOO_EARLY` |
| 6 | A transfer already exists dated after the promotion | `FUTURE_CHANGE_EXISTS` |
| 7 | Grade code missing in the rank lookup | Rank `0` → `NOT_A_PROMOTION`. Better: treat a missing rank as a config error and notify |

### Edge cases
- **Salary** isn't part of Core HR; the compensation team handles the pay change (or a separate salary integration). Mention it so the interviewer sees you know where the boundary is.
- **Manager change on promotion**: if the new position reports elsewhere, chain Use Case 4's manager step.
- **Multiple assignments**: always act on the **primary** assignment of the **primary** relationship, unless the request specifies an assignment number.

---

## Use Case 4 · Internal Transfer (Department + Location + Manager)

### Business story
An employee moves from **IT Shared Services, Bangalore** to **Finance Operations, Pune** with a **new line manager** from a given date. The request comes from an HR service portal.

**What goes wrong without checks:** a location in **another country** is entered (that's a **global transfer**: new legal employer, payroll and tax, so it can't be a simple transfer); the department is inactive; the new manager is in a different department or terminated; the department is updated but the manager isn't, leaving approvals with the old manager.

### Contract
`POST /corehr/transfers`
```json
{ "personNumber": "100234", "targetDepartmentName": "Finance Operations", "targetLocationCode": "PUNE_HINJEWADI",
  "newManagerPersonNumber": "100777", "effectiveDate": "2027-03-01", "reasonCode": "TRANSFER_BUSINESS_NEED",
  "requestedBy": "hrbp.west@vision.com" }
```
Statuses: `SUCCESS`, `NO_CHANGE`, `NOT_FOUND`, `DEPARTMENT_INVALID`, `LOCATION_INVALID`, `GLOBAL_TRANSFER_REQUIRED`, `MANAGER_INVALID`, `MANAGER_NOT_IN_TARGET_DEPT`, `CIRCULAR_REPORTING`, `FUTURE_CHANGE_EXISTS`, `PARTIAL_COMPLETE`, `FUSION_REJECTED`.

### API call map
| # | Call | Endpoint | Why |
|---|---|---|---|
| C1 | Employee context (as of date) | Call `HCM_WORKER_CONTEXT_GET_SYNC` | IDs, current dept/location/manager, legislation code |
| C2 | Department | GET `/departmentsLov?q=Name='…'&effectiveDate=…` *(or the departments resource on your pod)* | Exists and active on the date → `DepartmentId` |
| C3 | Location | GET `/locations?q=LocationCode='…'` | Active, and **country** of the location |
| C4 | New manager context | Call `HCM_WORKER_CONTEXT_GET_SYNC` | Active, department, legal employer, own manager |
| C5 | Future-change check | Context as of `4712-12-31` | Don't overwrite later changes |
| W1 | Transfer | PATCH assignment, `ActionCode=TRANSFER`, `Effective-Of: RangeMode=UPDATE;…` | Dept + location |
| W2 | Manager | PATCH `.../managers/{managersUniqID}` (or POST if none), same `Effective-Of` | New line manager |
| R1 | Confirm | Context as of date | Both writes visible |

### Decision rules
| Rule | Status |
|---|---|
| Target dept = current, location = current, manager = current | `NO_CHANGE` |
| Department not found / inactive on date | `DEPARTMENT_INVALID` |
| Location not found / inactive | `LOCATION_INVALID` |
| Location country ≠ employee's work relationship `legislationCode` | `GLOBAL_TRANSFER_REQUIRED` |
| Manager not found / inactive / different legal employer | `MANAGER_INVALID` |
| Manager's department ≠ target department *(client policy; some allow cross-dept managers; make it a lookup flag)* | `MANAGER_NOT_IN_TARGET_DEPT` |
| Manager's own line manager is this employee | `CIRCULAR_REPORTING` |
| Later-dated change exists | `FUTURE_CHANGE_EXISTS` |

### Build steps

**Step 1 · Integration** `HCM_INTERNAL_TRANSFER_SYNC` · **Trigger** `TransferWorker`: POST `/corehr/transfers`

**Step 2 · Switch `ValidateInput`** · employee ≠ new manager

**Step 3 · Call `C1_EmployeeContext`** (asOf = effectiveDate) → NOT_FOUND / inactive

**Step 4 · Invoke `C2_GetDepartment`**: GET `/departmentsLov` · `q` = `concat("Name='", targetDepartmentName, "'")` · `effectiveDate` = effectiveDate · `onlyData=true` → Switch `count(items)=0` → `DEPARTMENT_INVALID` · Assign `varDeptId`

**Step 5 · Invoke `C3_GetLocation`**: GET `/locations` · `q` = `concat("LocationCode='", targetLocationCode, "'")` · `fields` = location ID, status and **country** attributes (check `/describe`) → Switch:
- not found / inactive → `LOCATION_INVALID`
- `country != C1.legislationCode` → `GLOBAL_TRANSFER_REQUIRED` *(message: "Moving to another country needs the global transfer / change legal employer process")*

**Step 6 · Call `C4_ManagerContext`** → Switch MANAGER_INVALID → MANAGER_NOT_IN_TARGET_DEPT (`C4.departmentId != $varDeptId`) → CIRCULAR_REPORTING (`C4.lineManagerAssignmentNumber = C1.assignmentNumber`)

**Step 7 · Switch `NoChange?`**: `C1.departmentId = $varDeptId and C1.locationCode = targetLocationCode and C1.lineManagerAssignmentId = C4.assignmentId` → `NO_CHANGE`

**Step 8 · Call `C5_FutureCheck`** → `FUTURE_CHANGE_EXISTS`

**Step 9 · Assign** `varEffectiveOf` = `concat('RangeMode=UPDATE;RangeStartDate=', effectiveDate)`, `varW1Done` = `'N'`, `varW2Done` = `'N'`

**Step 10 · Scope `W1_TransferAssignment`**
- PATCH assignment (templates from C1) · headers `Effective-Of`, `REST-Framework-Version`
- Body: `{ "ActionCode": "TRANSFER", "ReasonCode": "<reasonCode>", "DepartmentId": "<varDeptId>", "LocationId": "<C3.locationId>" }`
- Assign `varW1Done = 'Y'`
- Fault handler → `varStatus = FUSION_REJECTED`, message → **skip W2** (Switch after the scope)

**Step 11 · Scope `W2_ChangeManager`** (only if `varW1Done='Y'`)
- If `C1.managersUniqID` exists → PATCH `.../assignments/{assignmentsUniqID}/child/managers/{managersUniqID}` with body `{ "ManagerAssignmentId": "<C4.assignmentId>", "ActionCode": "TRANSFER" }`
- else → POST `.../child/managers` with `ManagerType = LINE_MANAGER`
- Same `Effective-Of` header *(because W1 already created a row starting on that date, this update hits the same date; test this on your pod, as some configurations want `CORRECTION` for the second change on the same day)*
- Assign `varW2Done = 'Y'`
- **Fault handler** → `varStatus = PARTIAL_COMPLETE` and:
  - **Notification** to HR Ops (high priority): "Transfer for 100234 effective 2027-03-01: department & location **updated**, line manager **NOT updated** (Fusion said: …). Please set manager 100777 manually."
  - Response tells the caller exactly what's done and what isn't

> **Why not roll back W1 automatically?** Undoing a date-effective change (e.g. deleting the new row) is itself a risky write that can also fail, and HR may prefer to fix just the manager. On projects, the agreed approach is usually **"stop, report precisely, let a human finish"**. If your pod accepts the manager nested inside the same assignment PATCH, one call makes the whole thing atomic: test it, and prefer it if it works.

**Step 12 · Call `R1_Confirm`** → compare dept/location/manager → mismatch → PARTIAL_COMPLETE + notification

**Step 13 · Notification** to old manager, new manager and employee · **Respond** with `varW1Done`, `varW2Done`

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Valid same-country transfer with new manager | SUCCESS; both visible from the date |
| 2 | Same request again | `NO_CHANGE` |
| 3 | Location in Singapore for an India employee | `GLOBAL_TRANSFER_REQUIRED` |
| 4 | Inactive department | `DEPARTMENT_INVALID` |
| 5 | New manager in another department | `MANAGER_NOT_IN_TARGET_DEPT` |
| 6 | New manager reports to the employee | `CIRCULAR_REPORTING` |
| 7 | Simulate a W2 failure (invalid manager assignment ID mapped on purpose) | `PARTIAL_COMPLETE` + HR Ops email; W1 change visible |

### Edge cases
- **Direct reports of the transferring employee**: if they're a manager, their team doesn't move automatically. Ask the business: do reports stay, or move with them? That's a separate (often async) integration.
- **Position-based clients**: a transfer is usually a **position change**, so use UC3's position path instead of raw department/location.
- **Security & approvals** follow the department/manager, so a half-finished transfer is a real risk. That's why partial-failure handling matters here more than anywhere.

---

## Use Case 5 · Working-Hours Change (Full-time ↔ Part-time)

### Business story
An employee moves from **48 h/week full-time** to **24 h/week part-time** (e.g. after returning from leave). This changes **FTE**, **assignment category**, **pay** (pro-rated) and often **benefits eligibility**. The request comes from an HR portal and must be validated against **position** and **legal minimums**.

**What goes wrong without checks:** hours above the standard (FTE > 1), part-time hours on a full-time-only position, hours below the legal/policy minimum, FTE not updated (reports say 1.0 while pay says 0.5), payroll and benefits teams never told.

### Contract
`POST /corehr/working-hours`
```json
{ "personNumber": "100234", "newWeeklyHours": 24, "effectiveDate": "2027-02-01",
  "reasonCode": "WORK_HOURS_REDUCTION", "requestedBy": "hr.ops@vision.com" }
```
Response
```json
{ "status": "SUCCESS", "personNumber": "100234", "oldHours": 48, "newHours": 24, "standardHours": 48,
  "newFte": 0.5, "newFullPartTime": "PART_TIME", "newAssignmentCategory": "PR", "checks": [ ... ] }
```

### API call map
| # | Call | Why |
|---|---|---|
| C1 | `HCM_WORKER_CONTEXT_GET_SYNC` (as of date) | Current hours, frequency, FTE inputs, category, position, legal employer |
| C2 | Position (`HCM_POSITION_CHECK_SYNC` by C1's position, if position-based) | Position full/part-time, position FTE |
| C3 | Lookup `HCM_STD_WEEKLY_HOURS` (by legal employer) | Standard hours for FTE calculation |
| C4 | Lookup `HCM_MIN_PT_HOURS` (by legislation) | Minimum allowed |
| C5 | Lookup `HCM_ASG_CATEGORY` | New assignment category code |
| W1 | PATCH assignment (`NormalHours`, `Frequency`, `FullPartTime`, `AssignmentCategory`) + work measure FTE | The change |

### Calculations & rules
```
standard  = lookup(HCM_STD_WEEKLY_HOURS, C1.legalEmployerName)
newFte    = round(newWeeklyHours div standard * 100) div 100          (e.g. 24/48 = 0.5)
fullPart  = if newWeeklyHours >= standard then 'FULL_TIME' else 'PART_TIME'
category  = lookup(HCM_ASG_CATEGORY, fullPart)
```
| Rule | Status |
|---|---|
| `C1.frequency != 'W'` *(hours stored per month/day)* | Convert, or `UNSUPPORTED_FREQUENCY` (decide with the functional team) |
| `newWeeklyHours = C1.normalHours` | `NO_CHANGE` |
| `newWeeklyHours > standard` | `HOURS_ABOVE_STANDARD` |
| `newWeeklyHours < min` | `BELOW_MINIMUM_HOURS` |
| Position is FULL_TIME and `fullPart = PART_TIME` | `POSITION_CONFLICT` ("Move to a part-time position or update the position first") |
| Standard-hours lookup missing | `CONFIG_ERROR` + notify HRIS (don't guess an FTE) |

### Build steps

**Step 1 · Integration** `HCM_WORKING_HOURS_CHANGE_SYNC` · **Trigger** `ChangeWorkingHours`: POST `/corehr/working-hours`

**Step 2 · Switch `ValidateInput`**: `newWeeklyHours` numeric and > 0 (`string(number(newWeeklyHours)) != 'NaN'`), date format

**Step 3 · Call `C1_Context`** → NOT_FOUND / inactive

**Step 4 · Assign `Calculate`** (lookups + formulas above) → `varStd`, `varMin`, `varFte`, `varFullPart`, `varCategory`

**Step 5 · Call `C2_Position`** *(only if `C1.positionId` is not empty)*

**Step 6 · Switch `HoursRules`** (table order) → each failure returns status + `checks`

**Step 7 · Scope `W1_UpdateHours`**
- PATCH assignment · headers `Effective-Of: RangeMode=UPDATE;RangeStartDate=<date>`, `REST-Framework-Version: 4`
- Body:
```json
{ "ActionCode": "ASG_CHANGE", "ReasonCode": "<reasonCode>",
  "NormalHours": 24, "Frequency": "W", "FullPartTime": "PART_TIME", "AssignmentCategory": "PR",
  "workMeasures": [ { "Unit": "FTE", "Value": 0.5 } ] }
```
  > Work measures (FTE, headcount) are a **child** of the assignment. Check on your pod whether they update in the same PATCH; if not, PATCH the `workMeasures` child for `Unit = FTE` as a second write, with UC4's partial-failure pattern. Also check whether your client lets Fusion **calculate FTE automatically** from hours; then you send hours and only verify FTE in the confirm step.
- Fault handler → FUSION_REJECTED

**Step 8 · Confirm** (context again as of date; optionally GET the `workMeasures` child) → FTE and category as expected?

**Step 9 · Notifications** (this is what makes it project-grade)
- **Payroll team**: "Hours for 100234 change 48 → 24 from 2027-02-01. Check pro-rated pay for February."
- **Benefits team** (if `fullPart` changed): "Employee moves to PART_TIME; review benefits eligibility."
- Employee's manager

**Step 10 · Respond** with old/new values and `checks`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | 48 → 24 (India, standard 48) | SUCCESS, FTE 0.5, PART_TIME, category PR, payroll + benefits emails |
| 2 | 24 → 48 | SUCCESS, FULL_TIME, category FR |
| 3 | 60 h | `HOURS_ABOVE_STANDARD` |
| 4 | 10 h (min 20) | `BELOW_MINIMUM_HOURS` |
| 5 | Part-time on a full-time position | `POSITION_CONFLICT` |
| 6 | Legal employer missing from the standard-hours lookup | `CONFIG_ERROR` + HRIS email |
| 7 | Same hours again | `NO_CHANGE` |
| 8 | 30 h when standard is 37.5 | FTE 0.8 (rounding check) |

### Edge cases
- **Rounding**: 37.5 h standard and 25 h → 0.6667; agree on decimals with payroll.
- **Monthly or daily frequency** on some legislations: normalise before comparing, or reject clearly.
- **Retro effective dates** after payroll has run for that period → retro pay. Many clients block back-dating beyond the last payroll period; that's a good extra rule.

---

## Use Case 6 · Contingent Worker Extension (with Purchase Order Check)

### Business story
A **contingent worker** (agency contractor) is due to end on 31 Mar 2027. The manager wants to extend them to 30 Sep 2027. The request comes from a vendor-management portal.

**Why it's crucial:** many countries and client policies limit how long a contractor can work through an agency (co-employment / permanent-employment risk), and extensions must be **funded by a valid purchase order**. Extending without checks creates legal exposure and unpaid agency invoices. This use case also teaches a **cross-pillar** call (HCM + Procurement).

### Contract
`POST /corehr/cwk-extensions`
```json
{ "personNumber": "C200045", "newEndDate": "2027-09-30", "poNumber": "PO-IN-778812",
  "requestedByPersonNumber": "100500", "reason": "Project phase 2" }
```
Statuses: `SUCCESS`, `NOT_FOUND`, `NOT_A_CONTINGENT_WORKER`, `NOT_ACTIVE`, `REQUESTER_NOT_MANAGER`, `END_DATE_NOT_LATER`, `TENURE_LIMIT_EXCEEDED`, `PO_INVALID`, `FUSION_REJECTED` (+ warning `TENURE_NEAR_LIMIT`).

### API call map
| # | Call | Endpoint | Why |
|---|---|---|---|
| C1 | CWK context | Call `HCM_WORKER_CONTEXT_GET_SYNC` | Worker type, start date, projected end date, line manager, legislation |
| C2 | Requester context | Call `HCM_WORKER_CONTEXT_GET_SYNC` (requestedByPersonNumber) | Is the requester really the CWK's line manager? |
| C3 | Tenure | JavaScript `monthsBetween(C1.startDate, newEndDate)` + lookup `HCM_CWK_MAX_MONTHS` | Legal/policy cap |
| C4 | Purchase order | GET `/purchaseOrders?q=OrderNumber='…'` on **`FUSION_FSCM_REST`** | PO exists, open, right supplier/agency (fields per your Procurement setup) |
| W1 | Extend | PATCH work relationship `ProjectedTerminationDate` (and the assignment's projected end date if your config uses it) | The extension |

### Decision rules
| Rule | Status |
|---|---|
| `C1.workerType != 'C'` | `NOT_A_CONTINGENT_WORKER` (employees use a different process) |
| Not active today | `NOT_ACTIVE` (an ended placement needs a "renew placement", not an extension) |
| `C2.assignmentId != C1.lineManagerAssignmentId` | `REQUESTER_NOT_MANAGER` (**authorization inside the integration**: the portal can't be trusted alone) |
| `newEndDate ≤ C1.projectedTerminationDate` | `END_DATE_NOT_LATER` |
| `monthsBetween(startDate, newEndDate) > maxMonths` | `TENURE_LIMIT_EXCEEDED` (include the maximum allowed end date) |
| PO not found / not open / supplier mismatch | `PO_INVALID` |
| Tenure within 2 months of the cap | Proceed, but add warning `TENURE_NEAR_LIMIT` and notify HR |

### Build steps

**Step 1 · Integration** `HCM_CWK_EXTENSION_SYNC` · **Trigger** `ExtendPlacement`: POST `/corehr/cwk-extensions`

**Step 2 · Switch `ValidateInput`**: date format, PO number present

**Step 3 · Call `C1_CwkContext`** (asOf = today) → NOT_FOUND / NOT_A_CONTINGENT_WORKER / NOT_ACTIVE

**Step 4 · Call `C2_RequesterContext`** → REQUESTER_NOT_MANAGER

**Step 5 · Switch** END_DATE_NOT_LATER (numeric date compare)

**Step 6 · Tenure**
- Lookup `varMaxMonths` = `dvm:lookupValue('HCM_CWK_MAX_MONTHS','LEGISLATION',C1.legislationCode,'MONTHS','NOT_FOUND')` → `NOT_FOUND` → `CONFIG_ERROR` + notify
- JavaScript `monthsBetween(C1.startDate, newEndDate)` → `varTenure`
- Switch: `varTenure > varMaxMonths` → `TENURE_LIMIT_EXCEEDED` (JS `addDays` isn't month-exact; for the message, compute the max end date in a small JS `addMonths` function, which is a good extension exercise)
- `varTenure >= varMaxMonths - 2` → `varWarning = 'TENURE_NEAR_LIMIT'`

**Step 7 · Invoke `C4_GetPurchaseOrder`** (connection `FUSION_FSCM_REST`): GET `/purchaseOrders` · `q` = `concat("OrderNumber='", poNumber, "'")` · `fields` = order number, status, supplier (+ amounts/dates your client uses) · `onlyData=true`
- Switch: not found, status not open, or supplier ≠ the CWK's agency (where you store it: assignment supplier fields or a DFF) → `PO_INVALID`

**Step 8 · Scope `W1_Extend`**
- PATCH `/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}` · body `{ "ProjectedTerminationDate": "<newEndDate>" }` · header `REST-Framework-Version: 4`
- If your configuration also tracks the projected end on the **assignment**, PATCH the assignment too (date-effective, so `Effective-Of` applies), with UC4's partial-failure pattern
- Fault handler → FUSION_REJECTED

**Step 9 · Confirm** (context again) → projected end = `newEndDate`?

**Step 10 · Notifications**
- Manager + vendor-management mailbox: "Placement for C200045 extended to 30 Sep 2027 under PO-IN-778812."
- If `TENURE_NEAR_LIMIT`: HR compliance: "C200045 will reach 22 of 24 allowed months. Plan conversion or exit."

**Step 11 · Respond** (status + warning + checks) · Business identifiers: `personNumber`, `poNumber`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Valid extension within tenure, open PO | SUCCESS |
| 2 | Employee PN instead of CWK | `NOT_A_CONTINGENT_WORKER` |
| 3 | Requester isn't the line manager | `REQUESTER_NOT_MANAGER` |
| 4 | New end date earlier than current | `END_DATE_NOT_LATER` |
| 5 | Would exceed 24 months | `TENURE_LIMIT_EXCEEDED` |
| 6 | 23 months | SUCCESS + `TENURE_NEAR_LIMIT` + compliance email |
| 7 | Closed or unknown PO | `PO_INVALID` |
| 8 | Fusion Procurement connection down | Global fault → support notified → caller gets an error |

### Edge cases
- **Two pillars, two security setups**: the FSCM user needs PO read access in the right procurement BU. Missing access looks like "PO not found", so test with a known PO.
- **Placement already ended**: that's "renew placement" (a new work relationship), similar to UC2 for contingent workers.
- **Tenure rules differ** by country and agency contract; keep them in lookups and document the source (HR/legal) in the design doc.

---

## How to talk about these in the project interview

Use this structure for any of the six (60–90 seconds):

1. **Business need**: "HR needs X; if we get it wrong, Y happens (payroll / compliance / approvals)."
2. **Gather**: "Before writing, the integration fetches A, B, C (worker context, position, manager, PO)."
3. **Validate**: "It applies these rules… business failures return a specific status with the failed checks; nothing is written."
4. **Act**: "One date-effective PATCH with `Effective-Of` and the right action code. Where two writes are needed, failures after the first are reported precisely instead of silently retried."
5. **Confirm & notify**: "Read back the critical fields, then notify payroll / HR / manager."
6. **Non-functional**: "Sync because a human is waiting; ~6 calls, well within 5 minutes; masked personal data; idempotent on retry; rules in lookups; shared child integrations for reuse."

---

## Quick reference

```
FAIL FAST        validate input → gather → validate business → THEN write
REUSE            HCM_WORKER_CONTEXT_GET_SYNC · HCM_POSITION_CHECK_SYNC via Call Integration
RULES IN LOOKUPS cooling-off days · grade rank · min hours · std hours · CWK max months
DATES            JS library: daysBetween · addDays · monthsBetween   (15 s JS limit)
DATE-EFFECTIVE   Effective-Of: RangeMode=UPDATE;RangeStartDate=YYYY-MM-DD  (+ ActionCode, ReasonCode)
CREATE           Effective-Of: RangeStartDate=<hire/rehire date>
FUTURE ROWS      read as of 4712-12-31 → later EffectiveStartDate? → stop
IDEMPOTENT       check "already applied" before writing → return the existing result
TWO WRITES       W1 ok + W2 failed → PARTIAL_COMPLETE + precise HR notification (no blind rollback)
CONFIRM          read back after critical writes (catches silent defaulting)
PRIVACY          mask national IDs; never log DOB/NID; tracing back to Production
CROSS-PILLAR     hcmRestApi + fscmRestApi = two connections, two security setups
```