# Fusion HCM Sync Integration Use Cases

The six use cases below each add **new skills** on top of those, in increasing difficulty:

| # | Use case | Difficulty | New things you'll learn |
|---|---|---|---|
| 1 | **Employee Profile Lookup** | ⭐ | `fields` on nested children, XPath predicates (`[EmailType='W1']`), "not found" handling, deriving a status |
| 2 | **Work Phone Upsert** | ⭐⭐ | 3-way upsert (create / update / no-change), **PATCH**, normalising input, extracting the `workersUniqID` hash from `links` |
| 3 | **Manager's Team List** | ⭐⭐ | `publicWorkers` (integer IDs), **While-loop paging inside a sync flow**, **Data Stitch append**, a path segment as a template param |
| 4 | **Absence Booking with Validations** | ⭐⭐⭐ | **Lookups** (code translation), date validation trick, overlap check, **scope fault handler that returns a business answer** |
| 5 | **Bulk Work-Phone Update (partial success)** | ⭐⭐⭐ | Request arrays, **For-Each + per-record Scope**, counters, **Call Integration** (reuse #2), duplicate-in-batch check, summary **Notification** |
| 6 | **Line Manager Change** | ⭐⭐⭐⭐ | Two-person lookup, **multi-level hash IDs**, **`Effective-Of` header** (date-effective), PATCH vs POST on `managers`, circular-manager check, notification to new manager |

> ⚠️ **Golden habit before every build:** run each Fusion call in **Postman** against your pod first, then paste the **real response** as the sample JSON in the OIC wizard. Attribute names can vary slightly by release; `/describe` on a resource shows its exact attributes.

---

## 0. Common setup (do this once)

### 0.1 Project
Create an OIC 3 project: **`HCM_SYNC_USECASES`** (all integrations, connections and lookups below live here).

### 0.2 Connections

| Connection name | Adapter | Role | Settings |
|---|---|---|---|
| **`HCM_SYNC_REST_TRIGGER`** | REST | Trigger | Security: OAuth 2.0 *or* Basic Auth (whatever your instance allows) |
| **`FUSION_HCM_REST`** | REST | Invoke | Connection type: **REST API Base URL** · URL: `https://<your-pod>/hcmRestApi/resources/11.13.18.05` · Security: **Basic Authentication** with the **integration user** |

> You can do the same with the **Oracle HCM Cloud adapter** (pick the Workers business object). The plain REST adapter is used here because it shows you exactly what's happening on the wire.

### 0.3 Standard headers on every Fusion invoke
In each invoke wizard tick **"Configure request headers" → Custom**, add:
- `REST-Framework-Version` → map the constant **`4`**
- `Effective-Of` → only in Use Case 6

### 0.4 Standard response envelope (all six use cases)
Every trigger response starts with the same three fields so callers can always check them:

```json
{ "status": "SUCCESS | NOT_FOUND | VALIDATION_ERROR | ...", "message": "human readable text", "personNumber": "100234" }
```

Business outcomes (not found, invalid input) are returned **as a normal response with a status**. Technical failures (Fusion down, 401) go to the **Global Fault Handler** → notification → re-throw, so the caller gets an error response.

### 0.5 Global Fault Handler (same in every integration)
1. **Logger**: `concat('FAULT: ', $GlobalFault/errorCode, ' ', $GlobalFault/reason)`
2. **Notification** to your support DL: subject `concat('[OIC] ', <integration name>, ' failed for ', $personNumber)`, body: error code, reason, details
3. **Re-throw Fault** (caller receives an error response)

### 0.6 Two tricks you'll reuse

**Trick A: get the hash `UniqID` out of a `self` link** (Fusion says clients must not build hash keys; read them from the response):
```
Worker self href:      https://<pod>/hcmRestApi/resources/11.13.18.05/workers/00020000000EACED...
workersUniqID        = substring-after($workerSelfHref, '/workers/')

Assignment self href:  .../workers/{W}/child/workRelationships/{P}/child/assignments/{A}
workersUniqID        = substring-before(substring-after($asgHref, '/workers/'), '/child/')
assignmentsUniqID    = substring-after($asgHref, '/child/assignments/')
```
To get links, **don't send `onlyData=true`** on that call.

**Trick B: compare dates safely in XPath**: XPath 1.0 turns strings into numbers for `<`/`>`, so `'2026-12-10' > '2026-12-01'` doesn't work. Convert first:
```
number(translate('2026-12-10', '-', ''))   →  20261210
today: number(translate(substring(string(current-date()), 1, 10), '-', ''))
```

### 0.7 Business identifiers
In every integration, set **Person Number** as the **primary business identifier** (and request ID / manager PN as secondary where present) so you can search instances in Observability.

---

## Use Case 1 · Employee Profile Lookup ⭐

### Business story
The **IT helpdesk portal** shows an employee card when an agent types a Person Number: name, work email, work phone, legal employer, department, location, hire date and whether the person is **ACTIVE** or **TERMINATED**. The agent is waiting on screen → **sync**.

### What's new for you
- One call that pulls the worker **plus 4 child collections** using `fields`
- **XPath predicates** to pick the *right* row (work email, primary assignment)
- **Empty `items` ≠ error**: handle "not found" as a business answer
- **Deriving** a field (status) that Fusion doesn't return directly

### Contract
`GET /employees/{personNumber}`

```json
// Response
{
  "status": "SUCCESS",
  "message": "Employee found",
  "personNumber": "100234",
  "displayName": "Aesh Kumar",
  "firstName": "Aesh",
  "lastName": "Kumar",
  "workEmail": "aesh.kumar@vision.com",
  "workPhone": "+91 80 41234567",
  "legalEmployer": "Vision India",
  "hireDate": "2026-08-01",
  "employmentStatus": "ACTIVE",
  "terminationDate": "",
  "department": "IT Shared Services",
  "location": "BLR_TECHPARK",
  "assignmentNumber": "E100234"
}
```

### Build steps

**Step 1 · Create integration**
- Type: Application · Name: **`HCM_EMP_PROFILE_GET_SYNC`** · Identifier auto · Version `01.00.0000`

**Step 2 · Trigger: REST (`HCM_SYNC_REST_TRIGGER`)**
| Wizard field | Value |
|---|---|
| Endpoint name | `GetEmployeeProfile` |
| Description | Returns an employee card for the helpdesk |
| Relative URI | `/employees/{personNumber}` |
| Action | **GET** |
| Options | ☐ request payload · ☑ **response** |
| Template params | `personNumber` (string) *(auto-detected)* |
| Response | JSON sample above |

**Step 3 · Assign `AssignInputs`**
| Variable | Expression |
|---|---|
| `varPN` | `normalize-space(personNumber)` |
| `varQ` | `concat("PersonNumber='", $varPN, "'")` |

**Step 4 · Switch `ValidateInput`**
- Route 1: `string-length($varPN) = 0 or string-length($varPN) > 30` → **Map to response**: status `VALIDATION_ERROR`, message "Invalid Person Number" → *(flow ends with this response)*
- Otherwise → continue

**Step 5 · Invoke `GetWorker` (`FUSION_HCM_REST`)**
| Wizard field | Value |
|---|---|
| Endpoint name | `GetWorker` |
| Relative URI | `/workers` |
| Action | **GET** |
| Query params | `q`, `fields`, `onlyData`, `limit` |
| Custom header | `REST-Framework-Version` |
| Response | Paste the Postman response |

Map to `GetWorker` request:
| Target | Source |
|---|---|
| `q` | `$varQ` |
| `fields` | `PersonNumber,DisplayName;names:FirstName,LastName;emails:EmailType,EmailAddress,PrimaryFlag;phones:PhoneType,CountryCodeNumber,AreaCode,PhoneNumber;workRelationships:LegalEmployerName,StartDate,TerminationDate,PrimaryFlag;workRelationships.assignments:AssignmentNumber,DepartmentName,LocationCode,PrimaryFlag` |
| `onlyData` | `true` *(no links needed here, so keep it small)* |
| `limit` | `1` |
| `REST-Framework-Version` | `4` |

> Note: `fields` with child accessors (`emails:...`) already brings the children back. Fusion's docs say `fields` and `expand` shouldn't be combined; if both are sent, only `fields` is used.

**Step 6 · Switch `WorkerFound?`**
- Route 1: `count($GetWorker_Response/items) = 0` → Map: status `NOT_FOUND`, message `concat('No employee visible with Person Number ', $varPN)`
- Otherwise → Step 7

**Step 7 · Map to trigger response** (`items[1]` = `$w`)
| Response field | XPath |
|---|---|
| `displayName` | `$w/DisplayName` |
| `firstName` / `lastName` | `$w/names[1]/FirstName` / `$w/names[1]/LastName` |
| `workEmail` | `$w/emails[EmailType='W1'][1]/EmailAddress` |
| `workPhone` | `concat('+', $w/phones[PhoneType='W1'][1]/CountryCodeNumber, ' ', $w/phones[PhoneType='W1'][1]/AreaCode, ' ', $w/phones[PhoneType='W1'][1]/PhoneNumber)` *(wrap in a Switch/if so it's empty when no W1 phone)* |
| `legalEmployer` | `$w/workRelationships[PrimaryFlag='true'][1]/LegalEmployerName` |
| `hireDate` | `$w/workRelationships[PrimaryFlag='true'][1]/StartDate` |
| `terminationDate` | `$w/workRelationships[PrimaryFlag='true'][1]/TerminationDate` |
| `employmentStatus` | if `TerminationDate` is empty → `ACTIVE`; else if `number(translate(TerminationDate,'-',''))` > today-number → `ACTIVE (LEAVING)`; else `TERMINATED` |
| `department` / `location` / `assignmentNumber` | `$w/workRelationships[PrimaryFlag='true'][1]/assignments[PrimaryFlag='true'][1]/DepartmentName` etc. |
| `status` / `message` | `SUCCESS` / `Employee found` |

**Step 8 · Tracking & activate**: business identifier = `personNumber` → Save → Activate (tracing **Audit** while testing).

### Test cases
| # | Input | Expected |
|---|---|---|
| 1 | Valid active PN | SUCCESS, ACTIVE, all fields |
| 2 | PN with no work phone | SUCCESS, `workPhone` empty (no "+  " junk) |
| 3 | PN that doesn't exist | NOT_FOUND |
| 4 | Terminated worker | TERMINATED + terminationDate |
| 5 | Worker with a future termination date | ACTIVE (LEAVING) |
| 6 | Worker with 2 work relationships (rehire) | Values from the **primary** relationship |
| 7 | 40-character input | VALIDATION_ERROR |

### Edge cases to think about
- **No access ≠ not found**: if the integration user's security doesn't cover that legal employer, Fusion returns empty `items` → you'd say NOT_FOUND. Test with a worker outside your data role and note the behaviour.
- **Multiple W1 emails** (history): `[1]` picks the first; consider `[PrimaryFlag='true']` first.
- **Global/rehired workers**: always filter on the primary work relationship and primary assignment.

### Interview angle
*"How do you return 'employee not found' from a sync OIC API?"* → GET with `q`, check `count(items)=0`, and return a business status in the response. It isn't a technical fault, so don't throw one; and remember empty can also mean "no data access".

---

## Use Case 2 · Work Phone Upsert ⭐⭐

### Business story
When IT issues a **desk phone**, the telephony system calls OIC to put the number on the employee's record in Fusion. It may be a **new** number, a **changed** number, or the **same** number sent again (retries happen). The telephony system waits for the result → **sync**.

### What's new for you (vs your email use case)
- **Three outcomes**: CREATED (POST) · UPDATED (**PATCH**) · NO_CHANGE
- **Normalising** input before comparing (`080-4123 4567` vs `08041234567`)
- **Extracting `workersUniqID`** from the worker's `self` link (Trick A)
- Returning **which action happened**, which makes retries safe (idempotent)

### Contract
`POST /employees/{personNumber}/work-phone`

```json
// Request
{ "countryCode": "91", "areaCode": "80", "phoneNumber": "4123-4567", "legislationCode": "IN" }

// Response
{ "status": "SUCCESS", "message": "Work phone updated", "personNumber": "100234",
  "action": "UPDATED", "phoneId": 300100180005738, "oldNumber": "41230000", "newNumber": "41234567" }
```

### Build steps

**Step 1 · Integration**: **`HCM_WORK_PHONE_UPSERT_SYNC`**

**Step 2 · Trigger `UpsertWorkPhone`**
| Field | Value |
|---|---|
| Relative URI | `/employees/{personNumber}/work-phone` |
| Action | **POST** |
| Request / Response | JSON samples above |

**Step 3 · Assign `NormaliseInput`**
| Variable | Expression |
|---|---|
| `varPN` | `normalize-space(personNumber)` |
| `varNumber` | `translate(phoneNumber, ' -().', '')` *(strip spaces, dashes, brackets, dots)* |
| `varArea` | `translate(areaCode, ' -()', '')` |
| `varCC` | `translate(countryCode, ' +', '')` |

**Step 4 · Switch `ValidatePhone`** → VALIDATION_ERROR response if any of these is true:
- `string-length($varNumber) < 6 or string-length($varNumber) > 15`
- `translate($varNumber, '0123456789', '') != ''` *(contains non-digits)*
- `string-length($varCC) = 0`

**Step 5 · Invoke `GetWorkerPhones`** (GET `/workers`)
| Param | Value |
|---|---|
| `q` | `concat("PersonNumber='", $varPN, "'")` |
| `fields` | `PersonId,PersonNumber;phones:PhoneId,PhoneType,CountryCodeNumber,AreaCode,PhoneNumber` |
| `onlyData` | **don't send** (you need `links`) |
| `limit` | `1` |

**Step 6 · Switch `WorkerFound?`** → `count(items)=0` → NOT_FOUND response

**Step 7 · Assign `ExtractIds`**
| Variable | Expression |
|---|---|
| `varWorkerUniq` | `substring-after($GetWorkerPhones/items[1]/links[rel='self']/href, '/workers/')` |
| `varPhoneId` | `$GetWorkerPhones/items[1]/phones[PhoneType='W1'][1]/PhoneId` |
| `varOldNumber` | `translate($GetWorkerPhones/items[1]/phones[PhoneType='W1'][1]/PhoneNumber, ' -().', '')` |
| `varOldArea` | `translate(.../phones[PhoneType='W1'][1]/AreaCode, ' -()', '')` |

**Step 8 · Switch `DecideAction`**

**Route A: no work phone** (`string-length($varPhoneId) = 0`)
- **Invoke `CreateWorkerPhone`**: POST `/workers/{workersUniqID}/child/phones`
  - Template `workersUniqID` ← `$varWorkerUniq`
  - Body: `PhoneType`=`W1`, `CountryCodeNumber`=`$varCC`, `AreaCode`=`$varArea`, `PhoneNumber`=`$varNumber`, `LegislationCode`=`legislationCode`, `PrimaryFlag`=`false`
- Response: action `CREATED`, phoneId ← POST response `PhoneId`

**Route B: same number** (`$varOldNumber = $varNumber and $varOldArea = $varArea`)
- No invoke. Response: action `NO_CHANGE`, message "Number already up to date"

**Route C: otherwise** (different number)
- **Invoke `UpdateWorkerPhone`**: PATCH `/workers/{workersUniqID}/child/phones/{PhoneId}`
  - Templates ← `$varWorkerUniq`, `$varPhoneId`
  - Body: only `CountryCodeNumber`, `AreaCode`, `PhoneNumber` (PATCH = send only what changes)
- Response: action `UPDATED`, oldNumber/newNumber

**Step 9 · Business identifiers**: `personNumber` (primary), `action` (secondary) → Activate.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Worker has no W1 phone | CREATED; check in Fusion UI |
| 2 | Call again with same payload | NO_CHANGE (idempotent ✅) |
| 3 | Same number, different formatting (`4123 4567`) | NO_CHANGE (normalisation ✅) |
| 4 | New number | UPDATED, oldNumber shown |
| 5 | Letters in the number | VALIDATION_ERROR, no Fusion call |
| 6 | Invalid PN | NOT_FOUND |
| 7 | Worker has **two** W1 phones | Updates the first. Decide your rule (primary first?) |

### Edge cases
- **Hash IDs change** after some updates, so always read them fresh from the GET in the same run; never store them.
- **Phone types are lookup codes** (`W1` work, `H1` home, `WM` work mobile, `HM` home mobile): confirm the codes in your pod.
- **Retries after a timeout**: thanks to NO_CHANGE, a retry can't create a second phone. That's the whole point of the GET-first design.

### Interview angle
*"Make a create-or-update integration safe to retry."* → GET first, compare normalised values, branch to POST / PATCH / no-op, and return the action taken.

---

## Use Case 3 · Manager's Team List (with paging) ⭐⭐

### Business story
The **manager dashboard** (built in Visual Builder) shows "My team". Large managers (e.g. a plant head) can have **hundreds of indirect reports**. The page asks OIC for either **direct reports** or **all reports**, and waits → **sync**, but it must **page** Fusion results.

### What's new for you
- **`publicWorkers`** resource: simple **integer IDs** (`PersonId`, `AssignmentId`) in the path, no hashes
- **While-loop paging** with `limit` / `offset` / `hasMore` **inside a sync flow** (with guards)
- **Data Stitch → Append** to collect pages into one response array
- A **path segment as a template param** (`{reportsChild}`), set **only by your own logic**, never by the caller

### Contract
`GET /managers/{personNumber}/team?scope=DIRECT|ALL`

```json
{
  "status": "SUCCESS", "message": "Team fetched", "personNumber": "100500",
  "managerName": "Priya Sharma", "scope": "ALL", "totalReturned": 137, "truncated": false,
  "reports": [
    { "personNumber": "100234", "displayName": "Aesh Kumar", "level": 1, "managerPersonNumber": "100500" }
  ]
}
```

### Build steps

**Step 1 · Integration**: **`HCM_MANAGER_TEAM_GET_SYNC`**

**Step 2 · Trigger `GetManagerTeam`**: GET `/managers/{personNumber}/team`, query param `scope` (string), response sample above.

**Step 3 · Assign `Init`**
| Variable | Value |
|---|---|
| `varPN` | `normalize-space(personNumber)` |
| `varScope` | `translate(normalize-space(scope), 'abcdefghijklmnopqrstuvwxyz', 'ABCDEFGHIJKLMNOPQRSTUVWXYZ')`; default to `DIRECT` when empty |
| `varReportsChild` | `DIRECT` → `directReports` · `ALL` → `allReports` *(set with a Switch: caller text never goes into the URL)* |
| `varOffset` | `0` |
| `varPageSize` | `100` |
| `varHasMore` | `'true'` |
| `varLoops` | `0` |
| `varMaxRows` | `1000` *(response-size guard for a sync API)* |

**Step 4 · Switch `ValidateScope`**: if `varScope` not in (`DIRECT`,`ALL`) → VALIDATION_ERROR.

**Step 5 · Invoke `GetManager`** (GET `/publicWorkers`)
| Param | Value |
|---|---|
| `q` | `concat("PersonNumber='", $varPN, "'")` |
| `fields` | `PersonId,PersonNumber,DisplayName;assignments:AssignmentId,PrimaryFlag` |
| `onlyData` | `true` |

→ Switch: not found → NOT_FOUND.
→ Assign: `varPersonId` = `items[1]/PersonId`, `varAsgId` = `items[1]/assignments[PrimaryFlag='true'][1]/AssignmentId`

**Step 6 · While `PageReports`**
Condition: `$varHasMore = 'true' and $varLoops < 20 and count($varReports/reports) < $varMaxRows`

Inside the loop:
1. **Invoke `GetReportsPage`**: GET `/publicWorkers/{PersonId}/child/assignments/{AssignmentId}/child/{reportsChild}`
   - Templates: `PersonId` ← `$varPersonId`, `AssignmentId` ← `$varAsgId`, `reportsChild` ← `$varReportsChild`
   - Query: `limit` ← `$varPageSize`, `offset` ← `$varOffset`, `onlyData` ← `true`, `orderBy` ← `PersonNumber`
   - Response sample: run **both** `directReports` and `allReports` in Postman and merge the attributes (`allReports` also has `Level`, `ManagerPersonNumber`)
2. **For-Each `item` in `GetReportsPage/items`** → **Data Stitch** on `varReports`: operation **Append**, target `reports`, value = new element mapped from `PersonNumber`, `DisplayName`, `Level` (default `1` for directReports), `ManagerPersonNumber` (default `$varPN`)
3. **Assign `NextPage`**
   - `varOffset` = `$varOffset + $GetReportsPage/count` *(advance by what you actually received)*
   - `varHasMore` = `string($GetReportsPage/hasMore)`
   - `varLoops` = `$varLoops + 1`

**Step 7 · Map to response**
- `reports` ← `$varReports/reports`
- `totalReturned` ← `count($varReports/reports)`
- `truncated` ← `$varHasMore = 'true'` *(loop stopped by a guard, not by the end of data)*
- `managerName` ← `GetManager/items[1]/DisplayName`

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Manager with 3 direct reports, scope DIRECT | 3 rows, 1 loop |
| 2 | Same manager, scope ALL | Includes level 2+ rows |
| 3 | Set `varPageSize=2` temporarily | Several loops; check the activity stream offsets 0,2,4... |
| 4 | Employee with no reports | SUCCESS, empty list, `totalReturned=0` |
| 5 | scope=`xyz` | VALIDATION_ERROR |
| 6 | Very large org (or `varMaxRows=5` in test) | `truncated=true` |

### Edge cases
- **`hasMore` boolean vs string**: if the loop never exits or never starts, check how you compare it. The `varLoops` guard protects you either way.
- **Sync time budget**: 20 pages × ~1 s is fine; 2,000 pages isn't. That's why there are guards and a `truncated` flag (and why huge orgs should use an extract or report, not a live call).
- **Why not let the caller pass `directReports` in the URL?** A caller-controlled path segment could point your integration at any child resource. Map from a whitelist only.
- `publicWorkers` returns **directory-style** data; it's the right resource for "who's on my team", not for HR-only fields.

### Interview angle
*"How do you page a Fusion REST collection inside OIC?"* → While on `hasMore` with `limit`/`offset`, advance by `count`, append with Data Stitch, guard with a max-loop counter and response cap.

---

## Use Case 4 · Absence Booking with Validations ⭐⭐⭐

### Business story
Employees request leave in a **third-party HR mobile app**. The app sends its own leave codes (`AL`, `SL`, `CL`). OIC must translate them to Fusion absence types, validate the request, **reject overlapping leave**, create the absence in Fusion, and tell the app **instantly** whether it worked → **sync**.

### What's new for you
- **OIC Lookup** for code translation (`AL` → Fusion absence type name)
- **Date validation** with the numeric trick (Trick B)
- **Overlap check** with a `q` expression across two dates
- **Scope fault handler that turns a Fusion 400 into a business response** (instead of failing the whole call)
- A **Notification** when the mapping is missing (a config problem HR must fix)

### Contract
`POST /absences`

```json
// Request
{ "personNumber": "100234", "leaveCode": "AL", "startDate": "2026-12-22", "endDate": "2026-12-26", "comments": "Year-end break" }

// Response
{ "status": "SUCCESS", "message": "Absence submitted", "personNumber": "100234",
  "absenceEntryId": 300100555123456, "fusionAbsenceType": "Annual Leave", "absenceStatus": "SUBMITTED" }
```
Other statuses: `VALIDATION_ERROR`, `NOT_FOUND`, `INACTIVE_EMPLOYEE`, `UNKNOWN_LEAVE_CODE`, `OVERLAP`, `FUSION_REJECTED`.

### Build steps

**Step 0 · Lookup** `HCM_LEAVE_TYPE_MAP` (in the project)
| SOURCE_CODE | FUSION_ABSENCE_TYPE |
|---|---|
| AL | *(exact absence type name in your pod, e.g. "Annual Leave")* |
| SL | *(e.g. "Sick Leave")* |
| CL | *(e.g. "Casual Leave")* |

**Step 1 · Integration**: **`HCM_ABSENCE_CREATE_SYNC`**

**Step 2 · Trigger `CreateAbsence`**: POST `/absences`, request/response samples above.

**Step 3 · Assign `Prepare`**
| Variable | Expression |
|---|---|
| `varPN` | `normalize-space(personNumber)` |
| `varStartNum` | `number(translate(startDate, '-', ''))` |
| `varEndNum` | `number(translate(endDate, '-', ''))` |
| `varTodayNum` | `number(translate(substring(string(current-date()),1,10), '-', ''))` |
| `varAbsType` | `dvm:lookupValue('HCM_LEAVE_TYPE_MAP', 'SOURCE_CODE', leaveCode, 'FUSION_ABSENCE_TYPE', 'NOT_FOUND')` *(insert via the mapper's Lookup function wizard)* |

**Step 4 · Switch `ValidateRequest`** (first matching route wins)
| Route | Condition | Response status / message |
|---|---|---|
| 1 | `string-length(startDate) != 10 or string-length(endDate) != 10 or string($varStartNum) = 'NaN'` | VALIDATION_ERROR "Dates must be YYYY-MM-DD" |
| 2 | `$varEndNum < $varStartNum` | VALIDATION_ERROR "End date before start date" |
| 3 | `leaveCode != 'SL' and $varStartNum < $varTodayNum` | VALIDATION_ERROR "Only sick leave can be backdated" |
| 4 | `$varAbsType = 'NOT_FOUND'` | **Notification** to HRIS team: `concat('Leave code ', leaveCode, ' has no mapping in HCM_LEAVE_TYPE_MAP')` → UNKNOWN_LEAVE_CODE |
| otherwise | — | continue |

**Step 5 · Invoke `GetWorker`** (GET `/workers`)
- `q` = PN filter · `fields` = `PersonId,PersonNumber;workRelationships:LegalEmployerName,PrimaryFlag,TerminationDate` · `onlyData=true`
- Switch: no items → NOT_FOUND · primary WR has `TerminationDate` before start date → INACTIVE_EMPLOYEE
- Assign `varPersonId` = `items[1]/PersonId`, `varEmployer` = `items[1]/workRelationships[PrimaryFlag='true'][1]/LegalEmployerName`

**Step 6 · Invoke `GetOverlaps`** (GET `/absences`)
| Param | Value |
|---|---|
| `q` | `concat('personId=', $varPersonId, " and startDate <= '", endDate, "' and endDate >= '", startDate, "'")` |
| `fields` | `personAbsenceEntryId,absenceType,startDate,endDate,absenceStatusCd` |
| `onlyData` | `true` |
| `REST-Framework-Version` | `4` (needed for `and` / `<=` expressions) |

> Overlap rule: an existing absence overlaps when **existing.start ≤ new.end AND existing.end ≥ new.start**.

**Step 7 · Switch `HasOverlap?`**
- Condition: `count($GetOverlaps/items[not(contains(absenceStatusCd,'WITHDRAWN'))]) > 0` *(ignore withdrawn ones; confirm the status codes in your pod)*
- → OVERLAP response: `concat('Overlaps existing ', items[1]/absenceType, ' from ', items[1]/startDate, ' to ', items[1]/endDate)`

**Step 8 · Scope `CreateAbsenceScope`**
- **Invoke `PostAbsence`**: POST `/absences`
  | Body field | Source |
  |---|---|
  | `personNumber` | `$varPN` |
  | `employer` | `$varEmployer` |
  | `absenceType` | `$varAbsType` |
  | `startDate` / `endDate` | request |
  | `absenceStatusCd` | `SUBMITTED` |
  | `comments` | request |
- **Assign** `varResultStatus` = `SUCCESS`, `varAbsenceId` = response `personAbsenceEntryId`
- **Scope Fault Handler (Default)**:
  - Assign `varResultStatus` = `FUSION_REJECTED`, `varResultMsg` = `$CreateAbsenceScope fault details` (Fusion's message, e.g. not eligible, insufficient balance)
  - Logger the error code + details
  - *(No re-throw: the caller gets a clean business answer)*

**Step 9 · Map response** from `varResultStatus` / `varResultMsg` / `varAbsenceId`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Valid AL, future dates | SUCCESS + absence visible in Fusion |
| 2 | Same request again | OVERLAP (protects against double-taps) |
| 3 | End before start | VALIDATION_ERROR, no Fusion call |
| 4 | AL with a past start date | VALIDATION_ERROR |
| 5 | SL backdated 2 days | SUCCESS |
| 6 | leaveCode `XX` | UNKNOWN_LEAVE_CODE + email to HRIS |
| 7 | Employee not eligible for that type | FUSION_REJECTED with Fusion's message |
| 8 | Dates `22-12-2026` | VALIDATION_ERROR |

### Edge cases
- **Lookup returns the default** silently if someone mistypes a code in the lookup → that's why the NOT_FOUND default + notification exist.
- **Half days / hours** (`startDateDuration`, `endDateDuration`) aren't covered here. Note that as a stretch goal.
- **Time zones**: `current-date()` is the OIC instance's date; near midnight IST this can differ from the user's "today". Mention it in an interview to show awareness.
- **Overlap check + create isn't atomic**: two requests at the same second could both pass the check. Fusion's own validation is the final guard, so catch its 400.

### Interview angle
*"How do you translate codes between systems in OIC?"* → Lookups + `lookupValue()` with a default value that you check. *"How do you return a Fusion validation error to a sync caller without failing the instance?"* → wrap the invoke in a Scope, set status/message variables in the fault handler, build the response after the Scope.

---

## Use Case 5 · Bulk Work-Phone Update with Partial Success ⭐⭐⭐

### Business story
An **office relocation**: Facilities uploads up to **25 employees' new desk numbers** from a small admin screen and wants one answer showing which ones succeeded. One bad record must **not** stop the others → **sync, partial success**.

### What's new for you
- **Array in the request** + **For-Each**
- **Scope per record** so one failure doesn't break the batch
- **Call Integration** → reuse **Use Case 2** instead of copying its logic
- **Counters** and a **results array** (Data Stitch)
- **Batch-level validation**: size cap (5-minute sync limit) and **duplicate Person Numbers**
- **Summary Notification** to the requester when something failed

### Contract
`POST /employees/work-phones/batch`

```json
// Request
{
  "requestId": "RELOC-BLR-2026-12-02-01",
  "requestedBy": "facilities.blr@vision.com",
  "records": [
    { "personNumber": "100234", "countryCode": "91", "areaCode": "80", "phoneNumber": "41234567", "legislationCode": "IN" },
    { "personNumber": "100235", "countryCode": "91", "areaCode": "80", "phoneNumber": "41234568", "legislationCode": "IN" }
  ]
}

// Response
{
  "status": "PARTIAL_SUCCESS", "message": "23 of 25 processed", "requestId": "RELOC-BLR-2026-12-02-01",
  "total": 25, "created": 4, "updated": 18, "noChange": 1, "failed": 2,
  "results": [ { "personNumber": "100234", "status": "SUCCESS", "action": "UPDATED", "message": "" } ]
}
```

### Build steps

**Prerequisite:** `HCM_WORK_PHONE_UPSERT_SYNC` (Use Case 2) is **activated** in the same project.

**Step 1 · Integration**: **`HCM_WORK_PHONE_BATCH_SYNC`**

**Step 2 · Trigger `BatchUpdateWorkPhones`**: POST `/employees/work-phones/batch`, samples above (make sure the sample has **2+ records** so OIC treats `records` as an array).

**Step 3 · Switch `ValidateBatch`**
| Route | Condition | Response |
|---|---|---|
| 1 | `count(records) = 0 or count(records) > 25` | REJECTED "Batch must have 1–25 records" |
| 2 | `string-length(requestId) = 0` | REJECTED "requestId is mandatory" |
| 3 | `count(records[personNumber = preceding-sibling::records/personNumber]) > 0` | REJECTED "Duplicate personNumber in batch" |

> Why 25? Each record ≈ 2–3 Fusion calls ≈ 1–3 s. 25 records stays comfortably inside the **5-minute** sync limit even on a slow day.

**Step 4 · Assign `InitCounters`**: `varCreated=0`, `varUpdated=0`, `varNoChange=0`, `varFailed=0`

**Step 5 · For-Each `rec` in `records`** (current element name: `currentRecord`)

&nbsp;&nbsp;**Scope `ProcessRecord`**
1. **Call Integration `CallUpsertPhone`** → select `HCM_WORK_PHONE_UPSERT_SYNC` / `UpsertWorkPhone`
   - Map template `personNumber` and body fields from `currentRecord`
2. **Switch `CountResult`** on the child's response
   - `status='SUCCESS' and action='CREATED'` → `varCreated = varCreated + 1`
   - `status='SUCCESS' and action='UPDATED'` → `varUpdated + 1`
   - `status='SUCCESS' and action='NO_CHANGE'` → `varNoChange + 1`
   - otherwise (NOT_FOUND / VALIDATION_ERROR) → `varFailed + 1`
3. **Data Stitch `AppendResult`** → Append to `varResults/results`: personNumber, child `status`, child `action`, child `message`

&nbsp;&nbsp;**Scope Fault Handler (Default)** *(technical failure in the child, e.g. Fusion 503)*
- `varFailed = varFailed + 1`
- Data Stitch append: personNumber, status `ERROR`, message = fault reason
- *(no re-throw, so the loop continues with the next record)*

**Step 6 · Assign `Summarise`**
- `varProcessed` = `varCreated + varUpdated + varNoChange`
- `varBatchStatus` = `SUCCESS` if `varFailed=0`; `FAILED` if `varProcessed=0`; else `PARTIAL_SUCCESS`

**Step 7 · Switch `NotifyIfFailures`**: `varFailed > 0` →
**Notification** To: `requestedBy` · Subject: `concat('[OIC] Phone batch ', requestId, ': ', varFailed, ' failed')` · Body: an HTML table of the failed rows (map from `varResults/results[status!='SUCCESS']`)

**Step 8 · Map response** from counters + `varResults`. Business identifiers: `requestId` (primary), `requestedBy`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | 3 valid records | SUCCESS, counters correct |
| 2 | Run the same batch again | All NO_CHANGE |
| 3 | 1 invalid PN among 5 | PARTIAL_SUCCESS, failed=1, email sent |
| 4 | 26 records | REJECTED, no Fusion calls |
| 5 | Same PN twice | REJECTED (duplicate) |
| 6 | Deactivate the child integration, then run | All ERROR via the scope fault handler; the batch still returns a response |

### Edge cases
- **Parent and child versions**: if you change the child's response shape, the parent's mapping breaks. Version deliberately and retest both.
- **Each Call Integration is its own instance**: you'll see 1 parent + N child instances in Observability (good for tracing; also consumes messages).
- **Order of results** follows the input order; callers may rely on it.
- For hundreds or thousands of rows, **don't** grow this API; switch to an **async** or file/HDL design.

### Interview angle
*"How do you make sure one bad record doesn't fail the whole batch?"* → For-Each with a Scope per record, catch faults in the scope handler, record the result, continue; return counters + per-record results; cap the batch size for the sync time limit.

---

## Use Case 6 · Line Manager Change ⭐⭐⭐⭐

### Business story
A **reorg tool** used by HR Business Partners sends: "From **1 January 2027**, employee **100234** reports to **100777**." OIC must validate both people, update the **line manager** on the employee's **primary assignment** with the right **effective date**, keep history, tell the **new manager** by email, and confirm to the tool immediately → **sync**.

### What's new for you
- Looking up **two people** and validating the relationship
- **Multi-level hash IDs**: worker → work relationship → assignment → manager
- **Date-effective write** with the **`Effective-Of`** header (`RangeMode=UPDATE`, `RangeStartDate`)
- **PATCH existing manager record vs POST a new one**
- **Circular manager** check (A reports to B and B to A)
- **Notification** to a person found dynamically (the new manager's work email)

### Contract
`POST /employees/{personNumber}/line-manager`

```json
// Request
{ "newManagerPersonNumber": "100777", "effectiveDate": "2027-01-01", "requestedBy": "hrbp.south@vision.com" }

// Response
{ "status": "SUCCESS", "message": "Line manager updated", "personNumber": "100234",
  "action": "UPDATED", "oldManagerAssignmentNumber": "E100500", "newManagerAssignmentNumber": "E100777",
  "effectiveDate": "2027-01-01" }
```
Other statuses: `VALIDATION_ERROR`, `NOT_FOUND`, `MANAGER_NOT_FOUND`, `MANAGER_INACTIVE`, `CIRCULAR_REPORTING`, `NO_CHANGE`, `FUSION_REJECTED`.

### Build steps

**Step 1 · Integration**: **`HCM_LINE_MANAGER_CHANGE_SYNC`**

**Step 2 · Trigger `ChangeLineManager`**: POST `/employees/{personNumber}/line-manager`, samples above.

**Step 3 · Switch `ValidateInput`**
| Route | Condition | Response |
|---|---|---|
| 1 | `normalize-space(personNumber) = normalize-space(newManagerPersonNumber)` | VALIDATION_ERROR "Employee can't report to themselves" |
| 2 | `string-length(effectiveDate) != 10 or string(number(translate(effectiveDate,'-',''))) = 'NaN'` | VALIDATION_ERROR "effectiveDate must be YYYY-MM-DD" |

**Step 4 · Invoke `GetEmployee`** (GET `/workers`, **with links**)
| Param | Value |
|---|---|
| `q` | employee PN filter |
| `fields` | `PersonNumber,DisplayName;workRelationships:PeriodOfServiceId,PrimaryFlag,TerminationDate;workRelationships.assignments:AssignmentId,AssignmentNumber,PrimaryFlag;workRelationships.assignments.managers:ManagerAssignmentId,ManagerAssignmentNumber,ManagerType` |
| `onlyData` | **not sent** (you need the `self` links of the assignment and manager rows) |
| `limit` | `1` |

→ Switch: no items → NOT_FOUND

**Step 5 · Assign `ExtractEmployeeIds`** (`$wr` = primary work relationship, `$asg` = its primary assignment)
| Variable | Expression |
|---|---|
| `varAsgHref` | `$asg/links[rel='self']/href` |
| `varWorkerUniq` | `substring-before(substring-after($varAsgHref, '/workers/'), '/child/')` |
| `varPOS` | `$wr/PeriodOfServiceId` |
| `varAsgUniq` | `substring-after($varAsgHref, '/child/assignments/')` |
| `varEmpAsgNumber` | `$asg/AssignmentNumber` |
| `varCurMgrAsgNumber` | `$asg/managers[ManagerType='LINE_MANAGER'][1]/ManagerAssignmentNumber` |
| `varMgrUniq` | `substring-after($asg/managers[ManagerType='LINE_MANAGER'][1]/links[rel='self']/href, '/child/managers/')` |

**Step 6 · Invoke `GetNewManager`** (GET `/workers`, `onlyData=true`)
- `fields` = `PersonNumber,DisplayName;emails:EmailType,EmailAddress;workRelationships:PrimaryFlag,TerminationDate;workRelationships.assignments:AssignmentId,AssignmentNumber,PrimaryFlag;workRelationships.assignments.managers:ManagerAssignmentNumber,ManagerType`

**Step 7 · Switch `ValidateManager`**
| Route | Condition | Response |
|---|---|---|
| 1 | `count(items) = 0` | MANAGER_NOT_FOUND |
| 2 | manager's primary WR `TerminationDate` exists and its number ≤ effective-date number | MANAGER_INACTIVE |
| 3 | manager's own LINE_MANAGER `ManagerAssignmentNumber = $varEmpAsgNumber` | CIRCULAR_REPORTING "100777 already reports to 100234" |
| 4 | manager's primary `AssignmentNumber = $varCurMgrAsgNumber` | NO_CHANGE |

Assign `varNewMgrAsgId`, `varNewMgrAsgNumber`, `varNewMgrEmail` (`emails[EmailType='W1'][1]/EmailAddress`), `varNewMgrName`.

**Step 8 · Assign `BuildHeader`**
- `varEffectiveOf` = `concat('RangeMode=UPDATE;RangeStartDate=', effectiveDate)`

**Step 9 · Scope `UpdateManagerScope`** → **Switch `PatchOrPost`**

**Route A: employee already has a line manager** (`string-length($varMgrUniq) > 0`)
- **Invoke `PatchManager`**: PATCH `/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}/child/assignments/{assignmentsUniqID}/child/managers/{managersUniqID}`
  | Mapping | Value |
  |---|---|
  | Templates | `$varWorkerUniq`, `$varPOS`, `$varAsgUniq`, `$varMgrUniq` |
  | Header `Effective-Of` | `$varEffectiveOf` |
  | Header `REST-Framework-Version` | `4` |
  | Body | `ManagerAssignmentId` = `$varNewMgrAsgId`, `ActionCode` = `MANAGER_CHANGE` |
- `varAction` = `UPDATED`

**Route B: no line manager yet**
- **Invoke `PostManager`**: POST `/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}/child/assignments/{assignmentsUniqID}/child/managers`
  - Same templates (no managersUniqID) and the same `Effective-Of` header
  - Body: `ManagerAssignmentId`, `ManagerType` = `LINE_MANAGER`, `ActionCode` = `MANAGER_CHANGE`
- `varAction` = `CREATED`

**Scope Fault Handler**: `varStatus` = `FUSION_REJECTED`, `varMsg` = fault details (e.g. future-dated changes exist after the effective date), Logger, **no re-throw**.

**Step 10 · Switch `NotifyNewManager`**: if `varStatus = SUCCESS` and `varNewMgrEmail` not empty →
**Notification** To: `$varNewMgrEmail` · CC: `requestedBy` · Subject: `concat('New team member from ', effectiveDate)` · Body: `concat($varEmpName, ' (', personNumber, ') will report to you from ', effectiveDate, '.')`

**Step 11 · Map response** · Business identifiers: `personNumber` (primary), `newManagerPersonNumber`, `effectiveDate`.

### Test cases
| # | Scenario | Expected |
|---|---|---|
| 1 | Employee with a manager, future date | UPDATED; Fusion shows a **new row from that date**, old manager kept before it |
| 2 | Same request again | NO_CHANGE |
| 3 | Employee without a manager | CREATED |
| 4 | Employee = manager | VALIDATION_ERROR (no Fusion calls) |
| 5 | New manager terminated before the effective date | MANAGER_INACTIVE |
| 6 | New manager currently reports to the employee | CIRCULAR_REPORTING |
| 7 | A future-dated assignment change already exists after the effective date | FUSION_REJECTED with Fusion's message |
| 8 | Manager has no work email | SUCCESS, no notification (no failure) |

### Edge cases
- **"Current" vs "as of effective date"**: the GET returns data **as of today**. For a date months ahead, the manager on that date might already differ (another future change). Fusion REST supports reading date-effective data as of a given date; check the `effectiveDate` query parameter on the workers resource in your pod.
- **UPDATE vs CORRECTION**: a reorg is a real change → `UPDATE` (keeps history). If HR entered the wrong manager yesterday and wants it fixed as if it never happened → `CORRECTION`. Expose this as an input only if HR really needs it.
- **Future-dated rows**: a plain UPDATE can be rejected when later changes exist. Fusion has other range modes for that (e.g. replace/reconcile variants); handle it via FUSION_REJECTED first and escalate to HR.
- **Indirect circular reporting** (A → B → C → A) isn't caught by the one-level check. Mention it as a known limit, or reuse Use Case 3's `allReports` to check deeper.
- **Hash IDs are tied to the effective row**: always take them from the same GET you just ran.

### Interview angle
*"How do you update a date-effective HCM object via REST from OIC?"* → Find the hash IDs from the parent's `self` links, PATCH the child with `Effective-Of: RangeMode=UPDATE;RangeStartDate=<date>` (a custom header in the REST adapter), send `ActionCode`, and explain UPDATE vs CORRECTION and the future-dated-rows problem.

---

## Suggested build order & time

| Day | Build | Time |
|---|---|---|
| 1 | Use Case 1 + Use Case 2 | ~3 h |
| 2 | Use Case 3 | ~2 h |
| 3 | Use Case 4 (lookup, scope fault handler) | ~3 h |
| 4 | Use Case 5 (reuses UC2) | ~2–3 h |
| 5 | Use Case 6 | ~3–4 h |

For each one, finish by writing **3 lines** in your notes: *what broke, why, how I fixed it*. Those become your **debugging stories** for the project interview.

---

## Quick reference: patterns used across all six

```
q filter            concat("PersonNumber='", $pn, "'")
Pick right row      emails[EmailType='W1'][1] · workRelationships[PrimaryFlag='true'][1]
Empty result        count(items) = 0  → business status, not a fault
Hash ID             substring-after(links[rel='self']/href, '/workers/')   (no onlyData!)
Normalise           translate(x, ' -().', '')   ·   digits only: translate(x,'0123456789','')=''
Dates               number(translate(d, '-', ''))  then compare
Upsert              GET → compare → POST | PATCH | NO_CHANGE
Paging              While hasMore & guard → offset += count → Data Stitch append
Partial success     For-Each → Scope per record → fault handler records & continues
Business error      Scope fault handler sets status vars → build response after scope
Date-effective      Effective-Of: RangeMode=UPDATE;RangeStartDate=YYYY-MM-DD
Reuse               Call Integration (child must be active)
```