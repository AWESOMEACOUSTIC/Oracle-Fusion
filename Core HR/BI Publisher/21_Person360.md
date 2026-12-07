# Oracle Fusion Core HR × BI Publisher — The "Employee 360° Profile" Mega Scenario
---

## Table of Contents

0. [The Problem Statement](#0-the-problem-statement)
1. [Requirement → Concept Map](#1-requirement--concept-map)
2. [Core HR Data Map (the tables behind one person)](#2-core-hr-data-map-the-tables-behind-one-person)
3. [Prerequisites](#3-prerequisites)
4. [Step 1 – Create the Data Model](#step-1--create-the-data-model)
5. [Step 2 – List of Values (independent + cascading)](#step-2--list-of-values-independent--cascading)
6. [Step 3 – Parameters (mandatory/optional, independent/dependent)](#step-3--parameters)
7. [Step 4 – Datasets (all the SQL)](#step-4--datasets-all-the-sql)
8. [Step 5 – Parent–Child Linking](#step-5--parentchild-linking)
9. [Step 6 – Group-Level & Global-Level Aggregation](#step-6--group-level--global-level-aggregation)
10. [Step 7 – Validate the XML & Save Sample Data](#step-7--validate-the-xml--save-sample-data)
11. [Step 8 – Event Triggers](#step-8--event-triggers)
12. [Step 9 – Bursting Definition](#step-9--bursting-definition)
13. [Step 10 – RTF Layout](#step-10--rtf-layout)
14. [Step 11 – Create the Report](#step-11--create-the-report)
15. [Step 12 – Report Jobs (schedule, trigger, burst, monitor, ESS)](#step-12--report-jobs)
16. [Step 13 – Test Matrix](#step-13--test-matrix)
17. [Troubleshooting Cheat Sheet](#troubleshooting-cheat-sheet)
18. [Rapid-Fire Interview Round](#rapid-fire-interview-round)
19. [Practice Extensions](#practice-extensions)

---

## 0. The Problem Statement

### Business story

**NovaTech Global** runs Oracle Fusion Cloud HCM across several legal employers (NovaTech India Pvt Ltd, NovaTech US Inc, …).
HR Operations needs one report, the **"Employee 360° Profile"**, that shows *everything about a worker on one page*:

| Area | What HR wants to see |
|---|---|
| **Identity** | Person number, title (Mr/Ms/Dr), first/middle/last name, known-as, display name, date of birth, age, sex, marital status |
| **Contact** | All addresses (home, mailing…), all phones (work, mobile, home…), all emails (work, home…), with the primary one flagged |
| **Identifications** | National identifiers (e.g. PAN, SSN), passports, citizenship, with numbers **masked** to the last 4 characters |
| **Work relationships** | Every period of service with the chosen legal employer: start date, original hire date, termination date, years of service, worker type |
| **Assignments** | For each work relationship: every assignment with its number, status, person type, **business unit, department, job (job title), position, grade, location**, category, working hours |
| **Manager** | Line manager's person number, name and email for each assignment |
| **Summaries** | Per person: number of phones/emails/addresses/IDs, total years of service. Per work relationship: assignment count and total working hours. Report-wide: total workers, average age, total years of service |

### Parameters (exactly 3)

| # | Parameter | Mandatory? | Type | Depends on | Notes |
|---|---|---|---|---|---|
| 1 | **Legal Employer** (`P_LEGAL_EMPLOYER`) | ✅ Mandatory | Menu (single) | — (**independent**) | Drives everything |
| 2 | **Department** (`P_DEPARTMENT`) | Optional | Menu (**multi-select**, "All") | Legal Employer (**dependent**) | Only departments that have workers in the chosen LE |
| 3 | **Person Number** (`P_PERSON_NUMBER`) | Optional | Menu (single) | Legal Employer + Department (**dependent**) | Only people in the chosen LE/departments |

This is a **3-level cascading LOV**: LE → Department → Person.

### Delivery requirements

1. HR can **run it online** for one person or for a whole department.
2. Every Monday, a **scheduled job** must email **each worker their own profile PDF**, with their line manager on CC. This is **bursting**.
3. The weekly job must **only fire if something changed** (new hire or assignment change in the last 7 days) for that legal employer. This is a **schedule trigger**.
4. The report must be monitored through **Report Job History**, and it should also be possible to run it from **Scheduled Processes**, i.e. as an ESS job.

---

## 1. Requirement → Concept Map

| Requirement | BIP / HCM concept used |
|---|---|
| Person + names + legislative info | Master dataset, date-effective joins, `NAME_TYPE='GLOBAL'`, lookups |
| Addresses / phones / emails / IDs (many per person) | **Child datasets** + **element-level links** (parent–child) |
| Work relationships → assignments | **3-level hierarchy** (Person → POS → Assignment) |
| Org / position / job / grade / location / manager | Joins on `PER_ALL_ASSIGNMENTS_M`, `_TL`/`_VL` objects, `USERENV('LANG')` |
| LE mandatory, Dept/Person optional | Query-level mandatory/optional handling, `COALESCE` trick for multi-select |
| Dept depends on LE, Person depends on both | **Cascading LOVs**, "Refresh other parameters on change" |
| Counts per person / per work relationship | **Group-level aggregation** |
| Totals across the whole report | **Global-level aggregation** |
| Only run if data changed | **Schedule trigger** (event trigger) |
| Email each worker their own PDF | **Bursting** (Split By / Deliver By + bursting SQL) |
| Weekly run + monitoring | **Report jobs**, Job History, ESS job definition |

---

## 2. Core HR Data Map (the tables behind one person)

### 2.1 The Fusion person model in one picture

```
                                PER_PERSONS  (DOB, town/country of birth — NOT date-tracked)
                                     │ person_id
                                     ▼
 PER_PERSON_NAMES_F ◄──────── PER_ALL_PEOPLE_F ────────► PER_PEOPLE_LEGISLATIVE_F
 (title, first/last,          (person_number,           (sex, marital status,
  display name; GLOBAL         primary_email_id,         one row per legislation)
  vs local names)              primary_phone_id,
                               mailing_address_id)
        ┌─────────────────────────┼──────────────────────────────┬──────────────────────┐
        ▼                         ▼                              ▼                      ▼
 PER_PERSON_ADDR_USAGES_F    PER_PHONES               PER_EMAIL_ADDRESSES     PER_NATIONAL_IDENTIFIERS
        │ address_id         (not date-tracked:       (not date-tracked:      PER_PASSPORTS
        ▼                     date_from/date_to)       date_from/date_to)     PER_CITIZENSHIPS
 PER_ADDRESSES_F
                                     │ person_id
                                     ▼
                         PER_PERIODS_OF_SERVICE   ← WORK RELATIONSHIP (one per legal employer stint)
                                     │ period_of_service_id
                                     ▼
                         PER_ALL_ASSIGNMENTS_M    ← EMPLOYMENT TERMS (type ET/CT…) + ASSIGNMENTS (type E/C…)
              ┌──────────┬──────────┼───────────┬────────────┬─────────────┬────────────────┐
              ▼          ▼          ▼           ▼            ▼             ▼                ▼
     FUN_ALL_BUSINESS  HR_ORG_    PER_JOBS_   HR_ALL_      PER_GRADES_  HR_LOCATIONS_   PER_ASSIGNMENT_
     _UNITS_V          UNITS_F_TL F_VL        POSITIONS_   F_VL         ALL_F_VL        SUPERVISORS_F
     (business unit)   (dept)     (job title) F_VL                      (location)      (line manager)
```

### 2.2 Table catalogue: what to pull and how to filter

| Table / View | Key columns you'll use | Must-have filter |
|---|---|---|
| `PER_ALL_PEOPLE_F` | `PERSON_ID`, `PERSON_NUMBER`, `START_DATE`, `PRIMARY_EMAIL_ID`, `PRIMARY_PHONE_ID`, `MAILING_ADDRESS_ID` | Date-effective |
| `PER_PERSONS` | `DATE_OF_BIRTH`, `TOWN_OF_BIRTH`, `COUNTRY_OF_BIRTH` | None (not date-tracked) |
| `PER_PERSON_NAMES_F` | `TITLE`, `FIRST_NAME`, `MIDDLE_NAMES`, `LAST_NAME`, `KNOWN_AS`, `FULL_NAME`, `DISPLAY_NAME` | `NAME_TYPE = 'GLOBAL'` + date-effective |
| `PER_PEOPLE_LEGISLATIVE_F` | `SEX`, `MARITAL_STATUS`, `LEGISLATION_CODE` | Date-effective + pick the right `LEGISLATION_CODE` |
| `PER_PERSON_ADDR_USAGES_F` | `PERSON_ID`, `ADDRESS_ID`, `ADDRESS_TYPE` | Date-effective |
| `PER_ADDRESSES_F` | `ADDRESS_LINE_1..3`, `TOWN_OR_CITY`, `REGION_1/2`, `POSTAL_CODE`, `COUNTRY` | Date-effective |
| `PER_PHONES` | `PHONE_TYPE`, `COUNTRY_CODE_NUMBER`, `AREA_CODE`, `PHONE_NUMBER` | `DATE_FROM`/`DATE_TO` |
| `PER_EMAIL_ADDRESSES` | `EMAIL_TYPE`, `EMAIL_ADDRESS` | `DATE_FROM`/`DATE_TO` |
| `PER_NATIONAL_IDENTIFIERS` | `NATIONAL_IDENTIFIER_TYPE`, `NATIONAL_IDENTIFIER_NUMBER`, `LEGISLATION_CODE` | — |
| `PER_PASSPORTS` | `PASSPORT_TYPE`, `PASSPORT_NUMBER`, `ISSUING_COUNTRY`, `EXPIRATION_DATE` | — |
| `PER_CITIZENSHIPS` | `LEGISLATION_CODE`, `CITIZENSHIP_STATUS`, `DATE_FROM`, `DATE_TO` | — |
| `PER_PERIODS_OF_SERVICE` | `PERIOD_OF_SERVICE_ID`, `LEGAL_ENTITY_ID`, `DATE_START`, `ORIGINAL_DATE_OF_HIRE`, `ACTUAL_TERMINATION_DATE`, `PERIOD_TYPE`, `PRIMARY_FLAG` | — (not date-tracked) |
| `PER_ALL_ASSIGNMENTS_M` | `ASSIGNMENT_ID`, `ASSIGNMENT_NUMBER`, `ASSIGNMENT_TYPE`, `PRIMARY_FLAG`, `ASSIGNMENT_STATUS_TYPE_ID`, `PERSON_TYPE_ID`, `BUSINESS_UNIT_ID`, `LEGAL_ENTITY_ID`, `ORGANIZATION_ID`, `JOB_ID`, `POSITION_ID`, `GRADE_ID`, `LOCATION_ID`, `NORMAL_HOURS` | Date-effective **+ `EFFECTIVE_LATEST_CHANGE='Y'`** + `ASSIGNMENT_TYPE IN ('E','C')` |
| `PER_ASSIGNMENT_SUPERVISORS_F` | `ASSIGNMENT_ID`, `MANAGER_ID`, `MANAGER_ASSIGNMENT_ID`, `MANAGER_TYPE`, `PRIMARY_FLAG` | Date-effective + `MANAGER_TYPE='LINE_MANAGER'` |
| `HR_ORGANIZATION_UNITS_F_TL` | `ORGANIZATION_ID`, `NAME` | Date-effective + `LANGUAGE = USERENV('LANG')` |
| `PER_LEGAL_EMPLOYERS` | `ORGANIZATION_ID`, `NAME`, `LEGISLATION_CODE` | Date-effective |
| `FUN_ALL_BUSINESS_UNITS_V` | `BU_ID`, `BU_NAME` | — |
| `PER_JOBS_F_VL` / `HR_ALL_POSITIONS_F_VL` / `PER_GRADES_F_VL` | `*_CODE`, `NAME` | Date-effective |
| `HR_LOCATIONS_ALL_F_VL` | `LOCATION_CODE`, `LOCATION_NAME`, `TOWN_OR_CITY`, `COUNTRY` | Date-effective |
| `PER_ASSIGNMENT_STATUS_TYPES_TL` | `USER_STATUS` | `LANGUAGE = USERENV('LANG')` |
| `PER_PERSON_TYPES_TL` | `USER_PERSON_TYPE` | `LANGUAGE = USERENV('LANG')` |
| `HCM_LOOKUPS` | `LOOKUP_TYPE`, `LOOKUP_CODE`, `MEANING` | Lookup type (`SEX`, `TITLE`, `MAR_STATUS`, `PHONE_TYPE`, `EMAIL_TYPE`, `ADDRESS_TYPE`) |

### 🎯 Interview checkpoint: data model fundamentals

> **Q1. What's the difference between `_F` and `_M` tables?**
> **A.** `_F` tables are date-tracked with **one row per effective date range** (`EFFECTIVE_START_DATE`/`EFFECTIVE_END_DATE`). `_M` tables are date-tracked **and support multiple changes on the same day**. Each same-day change gets an `EFFECTIVE_SEQUENCE`, and only the last change of the day has `EFFECTIVE_LATEST_CHANGE = 'Y'`. That's why every `PER_ALL_ASSIGNMENTS_M` query needs `EFFECTIVE_LATEST_CHANGE = 'Y'`. Without it you can get duplicate assignment rows for the same date.

> **Q2. Why is date of birth in `PER_PERSONS` and not in `PER_ALL_PEOPLE_F`?**
> **A.** DOB doesn't change over time, so it isn't date-tracked. Fusion keeps non-date-effective person attributes (DOB, town/country of birth) in `PER_PERSONS` and date-effective ones in `PER_ALL_PEOPLE_F`.

> **Q3. Why `NAME_TYPE = 'GLOBAL'`?**
> **A.** A person can have a **global name** plus **local (legislative) names**, e.g. a Japanese name in local script. Each is a row in `PER_PERSON_NAMES_F` with a different `NAME_TYPE`. Skipping the filter gives one row per name type, which duplicates the person.

> **Q4. Explain the three-tier employment model and where each tier lives.**
> **A.** **Work Relationship** → `PER_PERIODS_OF_SERVICE` (one per legal employer stint). **Employment Terms** → `PER_ALL_ASSIGNMENTS_M` with `ASSIGNMENT_TYPE` = `ET`/`CT`/`NT`/`PT`. **Assignment** → the same table with `ASSIGNMENT_TYPE` = `E`/`C`/`N`/`P`. Terms and assignments share one table, so you filter `ASSIGNMENT_TYPE IN ('E','C')` to get real assignments only.

> **Q5. A person has two periods of service. When does that happen?**
> **A.** (a) **Rehire**: terminated and hired again, which gives a new work relationship. (b) **Global transfer / concurrent employment** under a *different legal employer*. A work relationship is always tied to **one legal employer** (`LEGAL_ENTITY_ID`).

> **Q6. `PAPF.START_DATE` vs `PPOS.DATE_START` vs `PPOS.ORIGINAL_DATE_OF_HIRE`?**
> **A.** `PAPF.START_DATE` is when the **person record** starts (earliest). `PPOS.DATE_START` is the start of **that particular work relationship**. `ORIGINAL_DATE_OF_HIRE` is an entered value that keeps the very first hire date for rehires. It is often used for seniority.

> **Q7. Are phones and emails date-tracked?**
> **A.** No. `PER_PHONES` and `PER_EMAIL_ADDRESSES` use `DATE_FROM`/`DATE_TO`, not effective dates. The **primary** phone/email is identified by `PER_ALL_PEOPLE_F.PRIMARY_PHONE_ID` / `PRIMARY_EMAIL_ID`.

> **Q8. Why `LANGUAGE = USERENV('LANG')` on `_TL` tables? What's a `_VL`?**
> **A.** `_TL` tables keep **one row per installed language**. Without the language filter, every row is multiplied by the number of languages. A `_VL` view is the base table joined to `_TL` for the session language, so it's already filtered.

> **Q9. How do you find a person's legal employer name, department name and business unit?**
> **A.** From the assignment: `LEGAL_ENTITY_ID` → `PER_LEGAL_EMPLOYERS` (or `HR_ORGANIZATION_UNITS_F_TL` + classification `HCM_LEMP`). `ORGANIZATION_ID` → `HR_ORGANIZATION_UNITS_F_TL` (department; classification `DEPARTMENT`). `BUSINESS_UNIT_ID` → `FUN_ALL_BUSINESS_UNITS_V`.

> **Q10. Where is the manager stored, and can there be more than one?**
> **A.** `PER_ASSIGNMENT_SUPERVISORS_F`, at **assignment** level (not person level). `MANAGER_ID` is the manager's `PERSON_ID`. There can be several managers by `MANAGER_TYPE` (line manager, project manager…), so filter `MANAGER_TYPE = 'LINE_MANAGER'` and `PRIMARY_FLAG = 'Y'`. For the full upward chain (manager's manager and beyond), use the denormalized hierarchy table `PER_MANAGER_HRCHY_DN`.

---

## 3. Prerequisites

| Item | Value in this scenario |
|---|---|
| Roles | BI Author / BI Publisher Data Model Developer (to build), plus a role with HCM data access to see data |
| Catalog folder | `/Shared Folders/Custom/Human Capital Management/NovaTech/` (always build under **Custom**. Seeded folders get overwritten in upgrades) |
| Data source | `ApplicationDB_HCM` |
| Navigation | Navigator → Tools → **Reports and Analytics** → **Browse Catalog** (or open `/analytics` then Catalog) |
| Email delivery server | Configured by the admin in BI Publisher Administration → Delivery → Email (needed for bursting) |

> 🎯 **Q11. Why must we save under `/Custom`?**
> **A.** Oracle owns the seeded folders. Quarterly updates can replace their contents, and you can't safely edit them. `/Custom` is preserved across updates. To change a seeded report, **copy it into Custom** and edit the copy.

> 🎯 **Q12. Which data source for HCM, and what happens if you pick the wrong one?**
> **A.** `ApplicationDB_HCM`. Each Fusion pillar has its own data source (`ApplicationDB_FSCM` for financials/SCM, `ApplicationDB_CRM`). With the wrong source, HCM tables may be unreachable or return nothing.

---

## Step 1 – Create the Data Model

1. Browse Catalog → **New → Data Model**.
2. **Properties** (left pane → Data Model):
   - Default Data Source: `ApplicationDB_HCM`
   - XML output: keep **Include Parameter Tags** ticked (parameter values print into the XML, handy for showing them in the report header)
   - Keep **Include Empty Tags for Null Elements** ticked. The RTF can then check `PHONE_NUMBER=''` safely, and the XML structure stays stable.
3. Save immediately as `NT_Employee_360_DM` in `/Custom/Human Capital Management/NovaTech/`.

**Build order** (this order avoids errors): **LOVs → Parameters → Datasets → Links → Aggregations → Triggers → Bursting → View Data → Save Sample.**

> 🎯 **Q13. Why create LOVs before parameters?**
> **A.** A Menu parameter must point at an existing LOV. Building the LOVs first saves you from going back to rewire the parameters.

---

## Step 2 – List of Values (independent + cascading)

Data Model → **List of Values → +** → Type **SQL Query**, Data Source `ApplicationDB_HCM`.

### LOV 1: `LOV_LEGAL_EMPLOYER` (independent)

```sql
SELECT ple.name            AS display_value,   -- column 1 = what user sees
       ple.organization_id AS return_value     -- column 2 = what is passed to :P_LEGAL_EMPLOYER
FROM   per_legal_employers ple
WHERE  TRUNC(SYSDATE) BETWEEN ple.effective_start_date AND ple.effective_end_date
ORDER  BY ple.name
```

### LOV 2: `LOV_DEPARTMENT` (dependent on Legal Employer)

Departments aren't linked to a legal employer directly. They're linked through the people assigned to them, so we derive the list from assignments:

```sql
SELECT DISTINCT
       dept.name            AS display_value,
       dept.organization_id AS return_value
FROM   per_all_assignments_m      paam,
       hr_organization_units_f_tl dept
WHERE  paam.legal_entity_id         = :P_LEGAL_EMPLOYER          -- ⬅ cascading bind
AND    paam.organization_id         = dept.organization_id
AND    dept.language                = USERENV('LANG')
AND    TRUNC(SYSDATE) BETWEEN dept.effective_start_date AND dept.effective_end_date
AND    paam.assignment_type         IN ('E','C')
AND    paam.effective_latest_change = 'Y'
AND    TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
ORDER  BY 1
```

### LOV 3: `LOV_PERSON` (dependent on Legal Employer AND Department)

```sql
SELECT DISTINCT
       papf.person_number || ' - ' || ppnf.display_name AS display_value,
       papf.person_number                               AS return_value
FROM   per_all_people_f      papf,
       per_person_names_f    ppnf,
       per_all_assignments_m paam
WHERE  papf.person_id = ppnf.person_id
AND    papf.person_id = paam.person_id
AND    ppnf.name_type = 'GLOBAL'
AND    TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
AND    TRUNC(SYSDATE) BETWEEN ppnf.effective_start_date AND ppnf.effective_end_date
AND    TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
AND    paam.effective_latest_change = 'Y'
AND    paam.assignment_type         IN ('E','C')
AND    paam.legal_entity_id         = :P_LEGAL_EMPLOYER                           -- parent 1
AND   (paam.organization_id IN (:P_DEPARTMENT) OR COALESCE(:P_DEPARTMENT, NULL) IS NULL) -- parent 2 (optional, multi)
ORDER  BY 1
```

### 🎯 Interview checkpoint: LOVs

> **Q14. In a 2-column SQL LOV, which column is displayed and which is passed?**
> **A.** **Column 1 is displayed, column 2 is passed** to the parameter. With a single column, the same value is both displayed and passed.

> **Q15. What makes an LOV "cascading"?**
> **A.** Two things together. (1) The child LOV's SQL **references the parent parameter as a bind variable** (`:P_LEGAL_EMPLOYER`). (2) The **parent parameter** has **"Refresh other parameters on change"** ticked, so the page re-runs dependent LOVs when the user changes the parent. If you miss (2), the child LOV stays stale until the page reloads.

> **Q16. Why derive departments from assignments instead of listing all departments?**
> **A.** Departments are enterprise-level orgs, not owned by a legal employer. Listing all of them would let users pick a department with zero workers in the chosen LE, which means empty output and a confused user. Deriving from assignments shows **only valid combinations**.

> **Q17. Can an LOV SQL use `SELECT DISTINCT` and `ORDER BY`? Any limit?**
> **A.** Yes to both. The practical limit is volume: huge LOVs (tens of thousands of rows) make the parameter page slow. Cascading itself reduces the volume, and that's one of the reasons to use it.

---

## Step 3 – Parameters

Data Model → **Parameters → +** (create them **in this order**: parent before child).

| Setting | `P_LEGAL_EMPLOYER` | `P_DEPARTMENT` | `P_PERSON_NUMBER` |
|---|---|---|---|
| Data Type | String | String | String |
| Default Value | *(blank)* | *(blank)* | *(blank)* |
| Parameter Type | Menu | Menu | Menu |
| Display Label | Legal Employer \* | Department | Person |
| List of Values | `LOV_LEGAL_EMPLOYER` | `LOV_DEPARTMENT` | `LOV_PERSON` |
| Multiple Selection | ☐ | ☑ | ☐ |
| Can select all | ☐ (forces a real choice) | ☑ → **NULL Value Passed** | ☑ → **NULL Value Passed** |
| Refresh other parameters on change | ☑ | ☑ | ☐ |
| Role | **Independent, mandatory** | **Dependent, optional** | **Dependent, optional** |

> Why "String" for IDs? Menu values are passed as text anyway, and Oracle implicitly converts in `paam.legal_entity_id = :P_LEGAL_EMPLOYER`. Keeping the type consistent avoids "invalid number" surprises with multi-select.

### 3.1 Making `P_LEGAL_EMPLOYER` mandatory: the layered approach

**Layer 1 (UI):** Don't enable "Can select all", and label it with `*`. The user can't choose "All".

**Layer 2 (query level, silent):** use a **plain equality**, without `NVL` or `OR :P IS NULL`:

```sql
AND paam.legal_entity_id = :P_LEGAL_EMPLOYER
```
If the parameter is NULL, `col = NULL` evaluates to *unknown*, so **zero rows** come back. That's safe, but silent.

**Layer 3 (query level, loud):** force a database error when it's missing, so the user knows *why* nothing came back:

```sql
AND 1 = CASE WHEN :P_LEGAL_EMPLOYER IS NULL THEN 1/0 ELSE 1 END   -- ORA-01476 if not supplied
```

**Layer 4 (layout):** show a friendly message when there's no data:
```
<?if:count(//G_PERSON)=0?>No workers found. Please select a Legal Employer (mandatory).<?end if?>
```

### 3.2 Optional parameter patterns

```sql
-- ✅ Optional single-value
AND (papf.person_number = :P_PERSON_NUMBER OR :P_PERSON_NUMBER IS NULL)

-- ✅ Optional MULTI-select (with "Can select all" = NULL Value Passed)
AND (paam.organization_id IN (:P_DEPARTMENT) OR COALESCE(:P_DEPARTMENT, NULL) IS NULL)

-- ❌ The NVL trap
AND paam.position_id = NVL(:P_POSITION, paam.position_id)   -- silently drops rows where position_id IS NULL
```

### 🎯 Interview checkpoint: parameters

> **Q18. "How would you make a parameter mandatory at the query level?"**
> **A.** Use it in a **straight equality with no NULL handling** (`col = :P`). A NULL value then makes the predicate *unknown*, so no rows return. To make it fail loudly, add a guard such as `AND 1 = CASE WHEN :P IS NULL THEN 1/0 ELSE 1 END`, which raises ORA-01476. Back it up at UI level (no "Select All", default value, asterisk label) and with a "no data" message in the layout. It's layered because classic BIP parameters don't give you a dependable server-side "required" check on every release.

> **Q19. How do you make a parameter optional?**
> **A.** `(col = :P OR :P IS NULL)`. If the user leaves it blank, the second half is TRUE for every row, so the filter is effectively switched off.

> **Q20. Why not `col = NVL(:P, col)`?**
> **A.** When `col` itself is NULL, `NULL = NULL` is unknown, so those rows **disappear** even though the user wanted "all". Example: assignments without a position vanish. `(col = :P OR :P IS NULL)` doesn't have this problem.

> **Q21. Explain `COALESCE(:P_DEPARTMENT, NULL) IS NULL` for multi-select.**
> **A.** For a multi-select parameter, BIP **expands** the bind into a comma-separated list: `IN (:P)` becomes `IN (101, 102, 103)`. Writing `:P IS NULL` would then become `101, 102, 103 IS NULL`, which is a syntax error. `COALESCE(:P, NULL)` becomes `COALESCE(101,102,103,NULL)`, which is valid for any count of values, and it's NULL only when nothing was selected.

> **Q22. "All Values Passed" vs "NULL Value Passed"?**
> **A.** *All Values Passed* sends **every LOV value** into the `IN` list. That's slow, it can hit SQL expression-list limits (ORA-01795 above 1,000 values), and it only covers values in the LOV. *NULL Value Passed* sends NULL, and your SQL treats NULL as "no filter". **NULL Value Passed + `COALESCE` trick** is the scalable pattern.

> **Q23. Independent vs dependent parameter?**
> **A.** An **independent** parameter's LOV doesn't reference any other parameter (Legal Employer). A **dependent** parameter's LOV binds to one or more other parameters (Department → LE; Person → LE + Department), so its values change based on the parent selection.

> **Q24. Menu vs Text vs Date parameter types?**
> **A.** *Menu* is backed by an LOV (validated choices, can be multi-select). *Text* is free text, optionally comma-separated values. *Date* gets a date picker plus a format mask, and supports expressions like `{$SYSDATE()$}` or `{$FIRST_DAY_OF_MONTH()$}` as default values.

> **Q25. How would you add an "As-of Date" without changing the SQL much?**
> **A.** Add `P_EFFECTIVE_DATE` (Date, default `{$SYSDATE()$}`) and replace every `TRUNC(SYSDATE)` with `NVL(:P_EFFECTIVE_DATE, TRUNC(SYSDATE))`. That gives you **historical** reporting, e.g. "what did this person look like on 01-Jan-2026?". (We stayed at 3 parameters here, as required.)

> **Q26. What are BIP system variables? Give a security use.**
> **A.** Built-in binds like `:xdo_user_name`, `:xdo_user_roles`, `:xdo_user_report_locale`. Example: restrict data to the logged-in user (`WHERE pu.username = :xdo_user_name`, joining `PER_USERS`) to build a "My Profile" version of this report.

---

## Step 4 – Datasets (all the SQL)

Data Model → **Data Sets → + → SQL Query** → Data Source `ApplicationDB_HCM`.

We create **7 datasets**, which become 7 groups:

```
G_PERSON (master)
 ├── G_ADDRESS
 ├── G_PHONE
 ├── G_EMAIL
 ├── G_IDENTIFIER
 └── G_POS  (work relationship)
      └── G_ASSIGNMENT
```

> **Naming rule:** give the linking column a **unique alias in every child** (`ADDR_PERSON_ID`, `PH_PERSON_ID`…). BIP element names must be unique across the data model. If you duplicate them, BIP auto-renames them (`PERSON_ID_1`), and that breaks your layout references.

### 4.1 `DS_PERSON` → group `G_PERSON` (master)

```sql
SELECT papf.person_id                                   AS person_id,
       papf.person_number                               AS person_number,
       ttl.meaning                                      AS title,
       ppnf.first_name                                  AS first_name,
       ppnf.middle_names                                AS middle_names,
       ppnf.last_name                                   AS last_name,
       ppnf.known_as                                    AS known_as,
       ppnf.display_name                                AS display_name,
       pp.date_of_birth                                 AS date_of_birth,
       TRUNC(MONTHS_BETWEEN(TRUNC(SYSDATE), pp.date_of_birth) / 12) AS age,
       pp.town_of_birth                                 AS town_of_birth,
       sex.meaning                                      AS sex,
       mar.meaning                                      AS marital_status,
       papf.start_date                                  AS person_start_date,
       (SELECT pea.email_address
          FROM per_email_addresses pea
         WHERE pea.email_address_id = papf.primary_email_id)          AS primary_email,
       (SELECT '+' || ph.country_code_number || ' ' || ph.area_code || ph.phone_number
          FROM per_phones ph
         WHERE ph.phone_id = papf.primary_phone_id)                   AS primary_phone
FROM   per_all_people_f    papf
JOIN   per_persons         pp    ON pp.person_id = papf.person_id
JOIN   per_person_names_f  ppnf  ON ppnf.person_id = papf.person_id
                                AND ppnf.name_type = 'GLOBAL'
                                AND TRUNC(SYSDATE) BETWEEN ppnf.effective_start_date AND ppnf.effective_end_date
LEFT JOIN per_people_legislative_f ppl
                                 ON ppl.person_id = papf.person_id
                                AND TRUNC(SYSDATE) BETWEEN ppl.effective_start_date AND ppl.effective_end_date
                                AND ppl.legislation_code =
                                    (SELECT ple.legislation_code
                                       FROM per_legal_employers ple
                                      WHERE ple.organization_id = :P_LEGAL_EMPLOYER
                                        AND TRUNC(SYSDATE) BETWEEN ple.effective_start_date AND ple.effective_end_date)
LEFT JOIN hcm_lookups ttl ON ttl.lookup_type = 'TITLE'      AND ttl.lookup_code = ppnf.title
LEFT JOIN hcm_lookups sex ON sex.lookup_type = 'SEX'        AND sex.lookup_code = ppl.sex
LEFT JOIN hcm_lookups mar ON mar.lookup_type = 'MAR_STATUS' AND mar.lookup_code = ppl.marital_status
WHERE  TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
-- ── Mandatory parameter guard (loud failure) ──
AND    1 = CASE WHEN :P_LEGAL_EMPLOYER IS NULL THEN 1/0 ELSE 1 END
-- ── Population: worker has an assignment in the chosen LE (and dept, if given) ──
AND    EXISTS (SELECT 1
                 FROM per_all_assignments_m paam
                WHERE paam.person_id               = papf.person_id
                  AND paam.legal_entity_id         = :P_LEGAL_EMPLOYER                       -- mandatory
                  AND paam.assignment_type         IN ('E','C')
                  AND paam.effective_latest_change = 'Y'
                  AND TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
                  AND (paam.organization_id IN (:P_DEPARTMENT)
                       OR COALESCE(:P_DEPARTMENT, NULL) IS NULL))                             -- optional multi
-- ── Optional person ──
AND   (papf.person_number = :P_PERSON_NUMBER OR :P_PERSON_NUMBER IS NULL)                    -- optional single
ORDER  BY papf.person_number
```

> 🎯 **Q27. Why `EXISTS` instead of joining assignments into the master query?**
> **A.** A person can have **several assignments**. Joining would return the person once per assignment and **duplicate the master row**, which breaks the hierarchy and doubles every child. `EXISTS` only tests membership, so you get one row per person, guaranteed. The assignments themselves come in through their own child dataset.

> 🎯 **Q28. Why filter `PER_PEOPLE_LEGISLATIVE_F` by legislation code?**
> **A.** A person who has worked in two countries has **one legislative row per legislation** (IN, US…). Without the filter the master row duplicates. Because the report is per legal employer, we take the LE's legislation code. That's the legally relevant sex/marital status record.

> 🎯 **Q29. Why `LEFT JOIN` for lookups and legislative data?**
> **A.** These values are often blank (no title, no marital status). An inner join would **drop the whole person** just because one optional attribute is missing.

> 🎯 **Q30. Will terminated employees appear? Why?**
> **A.** Yes. On termination Fusion **doesn't end-date the person or the assignment**. It creates a new assignment row from termination date + 1 to `31-12-4712` with an **inactive** status. A `SYSDATE` filter still finds a row, and the status column shows "Inactive – Payroll Eligible" or similar. To get active workers only, add `paam.assignment_status_type = 'ACTIVE'` (or check `PPOS.ACTUAL_TERMINATION_DATE IS NULL`).

### 4.2 `DS_ADDRESS` → `G_ADDRESS`

```sql
SELECT ppau.person_id                 AS addr_person_id,
       pa.address_id                  AS address_id,
       adt.meaning                    AS address_type,
       pa.address_line_1, pa.address_line_2, pa.address_line_3,
       pa.town_or_city, pa.region_1, pa.region_2, pa.postal_code,
       ft.territory_short_name        AS country,
       CASE WHEN pa.address_id = papf.mailing_address_id THEN 'Y' ELSE 'N' END AS is_mailing
FROM   per_person_addr_usages_f ppau
JOIN   per_addresses_f          pa   ON pa.address_id = ppau.address_id
                                    AND TRUNC(SYSDATE) BETWEEN pa.effective_start_date AND pa.effective_end_date
JOIN   per_all_people_f         papf ON papf.person_id = ppau.person_id
                                    AND TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
LEFT JOIN fnd_territories_tl    ft   ON ft.territory_code = pa.country
                                    AND ft.language = USERENV('LANG')
LEFT JOIN hcm_lookups           adt  ON adt.lookup_type = 'ADDRESS_TYPE'
                                    AND adt.lookup_code = ppau.address_type
WHERE  TRUNC(SYSDATE) BETWEEN ppau.effective_start_date AND ppau.effective_end_date
```

> 🎯 **Q31. Why is there a `PER_PERSON_ADDR_USAGES_F` table at all? Why not put `PERSON_ID` on the address?**
> **A.** Addresses are **shared structures**: locations and other entities also use `PER_ADDRESSES_F`. The usage table says *which person* uses *which address* for *which purpose* (`ADDRESS_TYPE` = HOME, MAIL…), and it date-tracks that usage independently of the address text.

### 4.3 `DS_PHONE` → `G_PHONE`

```sql
SELECT ph.person_id            AS ph_person_id,
       ph.phone_id             AS phone_id,
       pt.meaning              AS phone_type,
       '+' || ph.country_code_number || ' ' || ph.area_code || ph.phone_number AS full_phone,
       ph.extension            AS extension,
       CASE WHEN ph.phone_id = papf.primary_phone_id THEN 'Y' ELSE 'N' END AS is_primary
FROM   per_phones        ph
JOIN   per_all_people_f  papf ON papf.person_id = ph.person_id
                             AND TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
LEFT JOIN hcm_lookups    pt   ON pt.lookup_type = 'PHONE_TYPE' AND pt.lookup_code = ph.phone_type
WHERE  TRUNC(SYSDATE) BETWEEN ph.date_from AND NVL(ph.date_to, TO_DATE('4712-12-31','YYYY-MM-DD'))
```

### 4.4 `DS_EMAIL` → `G_EMAIL`

```sql
SELECT pea.person_id           AS em_person_id,
       pea.email_address_id    AS email_address_id,
       et.meaning              AS email_type,
       pea.email_address       AS email_address,
       CASE WHEN pea.email_address_id = papf.primary_email_id THEN 'Y' ELSE 'N' END AS is_primary
FROM   per_email_addresses pea
JOIN   per_all_people_f    papf ON papf.person_id = pea.person_id
                               AND TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
LEFT JOIN hcm_lookups      et   ON et.lookup_type = 'EMAIL_TYPE' AND et.lookup_code = pea.email_type
WHERE  TRUNC(SYSDATE) BETWEEN pea.date_from AND NVL(pea.date_to, TO_DATE('4712-12-31','YYYY-MM-DD'))
```

> 🎯 **Q32. Why `NVL(date_to, '4712-12-31')`?**
> **A.** An open-ended phone or email has `DATE_TO = NULL`. `BETWEEN date_from AND NULL` is unknown, so **current** records would be excluded. 31-Dec-4712 is Oracle's conventional "end of time".

### 4.5 `DS_IDENTIFIER` → `G_IDENTIFIER` (three sources, one group)

```sql
SELECT pni.person_id                                       AS id_person_id,
       'National Identifier'                               AS id_category,
       pni.national_identifier_type                        AS id_type,
       '****' || SUBSTR(pni.national_identifier_number, -4) AS id_number_masked,
       pni.legislation_code                                AS id_country,
       pni.issue_date                                      AS valid_from,
       pni.expiration_date                                 AS valid_to
FROM   per_national_identifiers pni
UNION ALL
SELECT ppt.person_id, 'Passport', ppt.passport_type,
       '****' || SUBSTR(ppt.passport_number, -4),
       ppt.issuing_country, ppt.issue_date, ppt.expiration_date
FROM   per_passports ppt
UNION ALL
SELECT pc.person_id, 'Citizenship', pc.citizenship_status,
       NULL, pc.legislation_code, pc.date_from, pc.date_to
FROM   per_citizenships pc
```

> 🎯 **Q33. Why `UNION ALL` and not `UNION`?**
> **A.** `UNION` sorts and removes duplicates, which costs extra and can wrongly merge two genuinely identical-looking rows. The three branches are **different categories by design**, so no duplicates are possible and `UNION ALL` is correct and faster.

> 🎯 **Q34. How do you protect sensitive identifiers in BIP?**
> **A.** (1) **Mask in SQL** (`'****'||SUBSTR(x,-4)`), so the full value never reaches the XML. Masking only in the layout leaves it visible in XML/Data output. (2) Restrict access to the report and data model folder by role. (3) Use secured views so the user only sees people they're authorized for (see Q61).

### 4.6 `DS_POS` → `G_POS` (work relationships)

```sql
SELECT ppos.person_id              AS pos_person_id,
       ppos.period_of_service_id   AS period_of_service_id,
       DECODE(ppos.period_type, 'E','Employee', 'C','Contingent Worker',
                                'N','Nonworker','P','Pending Worker')   AS worker_type,
       ple.name                    AS legal_employer,
       ppos.date_start             AS relationship_start,
       ppos.original_date_of_hire  AS original_hire_date,
       ppos.actual_termination_date AS termination_date,
       ppos.primary_flag           AS is_primary_relationship,
       ROUND(MONTHS_BETWEEN(NVL(ppos.actual_termination_date, TRUNC(SYSDATE)),
                            ppos.date_start) / 12, 2)                   AS years_of_service,
       CASE WHEN ppos.actual_termination_date IS NULL
              OR ppos.actual_termination_date >= TRUNC(SYSDATE)
            THEN 'Active' ELSE 'Ended' END                              AS relationship_status
FROM   per_periods_of_service ppos
JOIN   per_legal_employers    ple ON ple.organization_id = ppos.legal_entity_id
                                 AND TRUNC(SYSDATE) BETWEEN ple.effective_start_date AND ple.effective_end_date
WHERE  ppos.legal_entity_id = :P_LEGAL_EMPLOYER
ORDER  BY ppos.date_start
```

### 4.7 `DS_ASSIGNMENT` → `G_ASSIGNMENT` (with org, job, position, grade, location, manager)

```sql
SELECT paam.period_of_service_id        AS asg_pos_id,
       paam.assignment_id               AS assignment_id,
       paam.assignment_number           AS assignment_number,
       paam.assignment_name             AS assignment_name,
       paam.primary_flag                AS is_primary_assignment,
       pastt.user_status                AS assignment_status,
       pptt.user_person_type            AS person_type,
       bu.bu_name                       AS business_unit,
       dept.name                        AS department,
       pj.job_code                      AS job_code,
       pj.name                          AS job_title,
       pos.position_code                AS position_code,
       pos.name                         AS position_name,
       pg.name                          AS grade,
       loc.location_code                AS location_code,
       loc.location_name                AS location_name,
       loc.town_or_city                 AS location_city,
       loc.country                      AS location_country,
       paam.assignment_category         AS assignment_category,
       NVL(paam.normal_hours, 0)        AS normal_hours,
       paam.frequency                   AS hours_frequency,
       mgr.manager_person_number        AS manager_person_number,
       mgr.manager_name                 AS manager_name,
       mgr.manager_email                AS manager_email
FROM   per_all_assignments_m paam
LEFT JOIN per_assignment_status_types_tl pastt
       ON pastt.assignment_status_type_id = paam.assignment_status_type_id
      AND pastt.language = USERENV('LANG')
LEFT JOIN per_person_types_tl pptt
       ON pptt.person_type_id = paam.person_type_id
      AND pptt.language = USERENV('LANG')
LEFT JOIN fun_all_business_units_v bu
       ON bu.bu_id = paam.business_unit_id
LEFT JOIN hr_organization_units_f_tl dept
       ON dept.organization_id = paam.organization_id
      AND dept.language = USERENV('LANG')
      AND TRUNC(SYSDATE) BETWEEN dept.effective_start_date AND dept.effective_end_date
LEFT JOIN per_jobs_f_vl pj
       ON pj.job_id = paam.job_id
      AND TRUNC(SYSDATE) BETWEEN pj.effective_start_date AND pj.effective_end_date
LEFT JOIN hr_all_positions_f_vl pos
       ON pos.position_id = paam.position_id
      AND TRUNC(SYSDATE) BETWEEN pos.effective_start_date AND pos.effective_end_date
LEFT JOIN per_grades_f_vl pg
       ON pg.grade_id = paam.grade_id
      AND TRUNC(SYSDATE) BETWEEN pg.effective_start_date AND pg.effective_end_date
LEFT JOIN hr_locations_all_f_vl loc
       ON loc.location_id = paam.location_id
      AND TRUNC(SYSDATE) BETWEEN loc.effective_start_date AND loc.effective_end_date
LEFT JOIN (SELECT pasf.assignment_id,
                  mp.person_number   AS manager_person_number,
                  mn.display_name    AS manager_name,
                  me.email_address   AS manager_email
             FROM per_assignment_supervisors_f pasf
             JOIN per_all_people_f   mp ON mp.person_id = pasf.manager_id
                                       AND TRUNC(SYSDATE) BETWEEN mp.effective_start_date AND mp.effective_end_date
             JOIN per_person_names_f mn ON mn.person_id = pasf.manager_id
                                       AND mn.name_type = 'GLOBAL'
                                       AND TRUNC(SYSDATE) BETWEEN mn.effective_start_date AND mn.effective_end_date
             LEFT JOIN per_email_addresses me ON me.email_address_id = mp.primary_email_id
            WHERE pasf.manager_type = 'LINE_MANAGER'
              AND pasf.primary_flag = 'Y'
              AND TRUNC(SYSDATE) BETWEEN pasf.effective_start_date AND pasf.effective_end_date) mgr
       ON mgr.assignment_id = paam.assignment_id
WHERE  paam.assignment_type         IN ('E','C')
AND    paam.effective_latest_change = 'Y'
AND    TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
AND    paam.legal_entity_id         = :P_LEGAL_EMPLOYER
ORDER  BY paam.primary_flag DESC, paam.assignment_number
```

### 🎯 Interview checkpoint: the assignment query

> **Q35. Why are position, grade and location `LEFT JOIN`s?**
> **A.** Many enterprises are **job-based, not position-based**, so `POSITION_ID` is NULL. Grades and locations can also be blank. An inner join would hide those assignments entirely, which is a classic "where did my employee go?" bug.

> **Q36. "Title" appears twice in this report. Explain.**
> **A.** **Name title** (Mr/Ms/Dr) is `PER_PERSON_NAMES_F.TITLE`, decoded through lookup `TITLE`. **Job title** is the job name from `PER_JOBS_F_VL` through `PAAM.JOB_ID`. Some customers also call the *position* name the "title". Ask which one the business means.

> **Q37. Why didn't you apply the Department parameter in the assignment dataset too?**
> **A.** The department filter decides **which people** are in scope (the master `EXISTS`). Once a person qualifies, HR wants their **complete** picture, including a second assignment in another department. Filtering the child as well would show partial profiles. It's a **business decision**, so confirm it with the requirement owner.

> **Q38. Why join the manager through an inline view instead of directly?**
> **A.** The manager needs three tables (supervisor → people → names → email), all with date filters. Packaging that as one inline view keyed on `ASSIGNMENT_ID` keeps the main query readable. A single `LEFT JOIN` also guarantees that missing manager data never drops the assignment.

> **Q39. What is `PAAM.PRIMARY_FLAG` vs `PPOS.PRIMARY_FLAG`?**
> **A.** `PPOS.PRIMARY_FLAG` marks the person's **primary work relationship** (for people with concurrent relationships). `PAAM.PRIMARY_FLAG` marks the **primary assignment within** a relationship. A worker has exactly one primary assignment in their primary relationship, and that's the one most single-row reports use.

> **Q40. Scalar subquery vs join: when would you prefer each?**
> **A.** A scalar subquery (like `primary_email` in the master) is neat for **one value per row via a unique key**. A join is better when you need **several columns** from the same table, or for large volumes where the optimizer can hash-join. Scalar subqueries execute per row, although Oracle caches repeated inputs.

---

## Step 5 – Parent–Child Linking

In the Data Model **Diagram** view, click the parent element's link icon → **Create Link** → choose the child element.

| # | Parent group . element | Child group . element | Type |
|---|---|---|---|
| 1 | `G_PERSON.PERSON_ID` | `G_ADDRESS.ADDR_PERSON_ID` | Element-level |
| 2 | `G_PERSON.PERSON_ID` | `G_PHONE.PH_PERSON_ID` | Element-level |
| 3 | `G_PERSON.PERSON_ID` | `G_EMAIL.EM_PERSON_ID` | Element-level |
| 4 | `G_PERSON.PERSON_ID` | `G_IDENTIFIER.ID_PERSON_ID` | Element-level |
| 5 | `G_PERSON.PERSON_ID` | `G_POS.POS_PERSON_ID` | Element-level |
| 6 | `G_POS.PERIOD_OF_SERVICE_ID` | `G_ASSIGNMENT.ASG_POS_ID` | Element-level |

Result: the child groups now **nest inside** the parent in the XML, so each person carries only their own addresses, phones and so on.

### 🎯 Interview checkpoint: linking

> **Q41. Element-level link vs group-level link?**
> **A.** **Element-level**: you specify *which parent element joins which child element*, and BIP's data engine does the join for each parent row. **Group-level**: you link the *groups* only, which establishes the hierarchy. You then write the join yourself inside the child SQL by referencing the parent element as a **bind variable**, e.g. `WHERE ppau.person_id = :PERSON_ID`. Group-level gives you control (complex join conditions, index-friendly predicates). Element-level is quicker to set up and the more common choice.

> **Q42. Why link instead of writing one big SQL with all joins?**
> **A.** One big join of person × addresses × phones × emails × IDs × assignments is a **Cartesian explosion**: 2 addresses × 3 phones × 2 emails × 3 IDs = 36 rows for one person, all duplicated. Linked datasets keep each **one-to-many** branch independent, and the XML stays naturally hierarchical.

> **Q43. Can you create hierarchy from a single dataset without links?**
> **A.** Yes. In the data structure, use **Group by** on an element, e.g. group a flat person-assignment query by `PERSON_ID`. BIP then splits it into a parent group and a child group. That works well for a **single** one-to-many branch. With many independent branches (like ours), linked datasets are cleaner.

> **Q44. Your child group comes back empty even though the child SQL returns rows. Why?**
> **A.** Usual suspects: (1) **data type mismatch** between the linked elements (number vs string), (2) linked to the wrong element, (3) the child's date filters exclude the rows, (4) the parent row isn't in scope. Check the element data types in the Structure tab first.

> **Q45. Performance concern with linked datasets?**
> **A.** Each child is resolved per parent row. For thousands of parents, that means many child lookups. Mitigations: restrict child SQL to the same population (e.g. `legal_entity_id = :P_LEGAL_EMPLOYER` as in `G_POS`/`G_ASSIGNMENT`), keep joins index-friendly, or flatten into a grouped single query when there's only one branch. For huge populations, schedule the report instead of running it online.

---

## Step 6 – Group-Level & Global-Level Aggregation

### 6.1 Group-level aggregates (summary per parent instance)

In the Diagram, **drag a child element onto the parent group's aggregate area** (the "Drag element here to create aggregate" strip at the bottom of the parent group). Then click the function icon to pick Count/Sum/Average/Min/Max/First/Last, and set **Value if Null = 0**.

| New element (in parent) | Function | Source element | Parent group |
|---|---|---|---|
| `CS_ADDRESS_COUNT` | Count | `G_ADDRESS.ADDRESS_ID` | `G_PERSON` |
| `CS_PHONE_COUNT` | Count | `G_PHONE.PHONE_ID` | `G_PERSON` |
| `CS_EMAIL_COUNT` | Count | `G_EMAIL.EMAIL_ADDRESS_ID` | `G_PERSON` |
| `CS_ID_COUNT` | Count | `G_IDENTIFIER.ID_CATEGORY` | `G_PERSON` |
| `CS_TOTAL_SERVICE_YRS` | Sum | `G_POS.YEARS_OF_SERVICE` | `G_PERSON` |
| `CS_ASG_COUNT` | Count | `G_ASSIGNMENT.ASSIGNMENT_ID` | `G_POS` |
| `CS_TOTAL_HOURS` | Sum | `G_ASSIGNMENT.NORMAL_HOURS` | `G_POS` |

### 6.2 Global-level aggregates (one value for the whole report)

**Drag the element onto the "Global Level Functions" box** in the Diagram.

| New element | Function | Source |
|---|---|---|
| `GL_TOTAL_WORKERS` | Count | `G_PERSON.PERSON_ID` |
| `GL_AVG_AGE` | Average | `G_PERSON.AGE` |
| `GL_TOTAL_SERVICE_YRS` | Sum | `G_POS.YEARS_OF_SERVICE` |

Global elements sit directly under `<DATA_DS>`. In the layout, reference them with an absolute path: `<?/DATA_DS/GL_TOTAL_WORKERS?>`.

### 6.3 Bonus: an expression element and a group filter

- **Expression** (in `G_PERSON`, via Add Element by Expression): `FULL_NAME_TITLE = concat(TITLE,' ',DISPLAY_NAME)`
- **Group filter** on `G_IDENTIFIER`: to show only valid documents, filter `VALID_TO` ≥ today. (It's usually better to do this in SQL, as explained in Q49.)

### 🎯 Interview checkpoint: aggregation

> **Q46. Group-level vs global-level aggregation?**
> **A.** **Group-level** computes **one value per parent instance**: phones *per person*, assignments *per work relationship*. It's created as a new element inside the **parent** group. **Global-level** computes **one value for the entire dataset**, e.g. total workers in the report. It's created at the top `DATA_DS` level.

> **Q47. Where does a group-level aggregate element physically appear?**
> **A.** In the **parent** group, not the child. You aggregate the child's element, but the result belongs to the parent instance. So `CS_PHONE_COUNT` lives in `G_PERSON`, while `PHONE_ID` lives in `G_PHONE`.

> **Q48. Aggregate in the data model or in the RTF (`<?count(G_PHONE)?>`)? Which is better?**
> **A.** **Data model** aggregates are computed once by the data engine during XML generation. They're **reusable across all layouts** (RTF, Excel, eText), visible in the data, and usable in **bursting/conditions**. **RTF** aggregates are computed by XSL at formatting time and exist only in that one template. Prefer the data model for business totals and RTF for presentation-only math.

> **Q49. Group filter vs SQL `WHERE`?**
> **A.** A SQL `WHERE` filters **at the database**, so fewer rows travel. A group filter filters **after** the data is fetched, inside the data engine. Use group filters only when the condition depends on something the SQL can't easily see (e.g. derived/aggregate elements). Otherwise filter in SQL for performance.

> **Q50. What does "Value if Null" do on an aggregate?**
> **A.** When the child group has **no rows** (a person with no phones), the aggregate would be empty. Setting Value if Null to `0` prints `0` instead of blank, which makes layout conditions like `<?if:CS_PHONE_COUNT=0?>` reliable.

> **Q51. Can you Sum a character element?**
> **A.** No. Sum and Average need **numeric** elements. If BIP inferred the element as a string, fix the data type in the SQL (`TO_NUMBER`) or in the element properties. Count works on any type.

---

## Step 7 – Validate the XML & Save Sample Data

1. Click **View Data**. Pick a Legal Employer, optionally a department and a person → **View**.
2. Check the tree structure:

```xml
<DATA_DS>
  <P_LEGAL_EMPLOYER>300000046987012</P_LEGAL_EMPLOYER>
  <P_DEPARTMENT/>
  <P_PERSON_NUMBER>1001</P_PERSON_NUMBER>
  <GL_TOTAL_WORKERS>1</GL_TOTAL_WORKERS>
  <GL_AVG_AGE>34</GL_AVG_AGE>
  <GL_TOTAL_SERVICE_YRS>6.42</GL_TOTAL_SERVICE_YRS>
  <G_PERSON>
    <PERSON_ID>300000047110233</PERSON_ID>
    <PERSON_NUMBER>1001</PERSON_NUMBER>
    <TITLE>Mr.</TITLE>
    <DISPLAY_NAME>Arjun Mehta</DISPLAY_NAME>
    <SEX>Male</SEX>
    ...
    <CS_PHONE_COUNT>2</CS_PHONE_COUNT>
    <CS_TOTAL_SERVICE_YRS>6.42</CS_TOTAL_SERVICE_YRS>
    <G_ADDRESS> ... </G_ADDRESS>
    <G_PHONE> ... </G_PHONE>
    <G_PHONE> ... </G_PHONE>
    <G_EMAIL> ... </G_EMAIL>
    <G_IDENTIFIER> ... </G_IDENTIFIER>
    <G_POS>
      <PERIOD_OF_SERVICE_ID>...</PERIOD_OF_SERVICE_ID>
      <LEGAL_EMPLOYER>NovaTech India Pvt Ltd</LEGAL_EMPLOYER>
      <CS_ASG_COUNT>1</CS_ASG_COUNT>
      <G_ASSIGNMENT>
        <ASSIGNMENT_NUMBER>E1001</ASSIGNMENT_NUMBER>
        <DEPARTMENT>Platform Engineering</DEPARTMENT>
        <JOB_TITLE>Senior Software Engineer</JOB_TITLE>
        <POSITION_NAME>SSE - Platform</POSITION_NAME>
        <LOCATION_NAME>Bengaluru Tech Park</LOCATION_NAME>
        <MANAGER_NAME>Priya Rao</MANAGER_NAME>
        ...
      </G_ASSIGNMENT>
    </G_POS>
  </G_PERSON>
</DATA_DS>
```
3. Click **Save as Sample Data**, then **Save** the data model.

> 🎯 **Q52. Why "Save as Sample Data"?**
> **A.** The layout editor and Template Builder for Word need XML to design against. With sample data saved, the report designer can preview layouts **without hitting the database**. It also documents the expected structure for whoever maintains the report next.

> 🎯 **Q53. View Data shows correct values but the report output is blank. Where do you look?**
> **A.** The layout. Most often an **XPath/element name mismatch** (case-sensitive: `display_name` ≠ `DISPLAY_NAME`), a `for-each` on the wrong group, or a relative path used where an absolute path was needed (e.g. a global aggregate referenced from inside `G_PERSON` without `/DATA_DS/`).

---

## Step 8 – Event Triggers

Data Model → **Event Triggers → +**

### 8.1 Schedule Trigger: `TRG_HR_CHANGES` (works in Fusion Cloud)

- **Type:** Schedule
- **Language:** SQL Query
- **Data Source:** `ApplicationDB_HCM`

```sql
SELECT 'Y' AS change_found
FROM   per_all_assignments_m paam
WHERE  paam.legal_entity_id  = :P_LEGAL_EMPLOYER
AND    paam.assignment_type  IN ('E','C')
AND    paam.last_update_date >= TRUNC(SYSDATE) - 7     -- new hires / changes in the last week
AND    ROWNUM = 1
```

How it behaves: when a scheduled job uses this trigger, BIP **runs the trigger SQL at each scheduled time**. **Rows returned → the report runs. No rows → that instance is skipped.** No changes this week means no email spam.

### 8.2 Before Data / After Data triggers (know them for the interview)

| Trigger | When it fires | Typical use (on-premise) |
|---|---|---|
| **Before Data** | Before dataset SQL runs | Populate a temp/staging table, set context, validate parameters, raise an error for a missing mandatory parameter |
| **After Data** | After the XML is generated | Audit log ("report run by X"), update a "last sent" flag, clean temp tables |

These call a **PL/SQL function returning BOOLEAN** from the package named in **Data Model Properties → Oracle DB Default Package**, e.g. `nt_bip_pkg.before_data`.

### 🎯 Interview checkpoint: triggers

> **Q54. What types of event triggers does BIP have?**
> **A.** **Before Data** and **After Data** (data-model execution hooks, PL/SQL) and **Schedule triggers** (SQL that decides whether a scheduled job instance should run).

> **Q55. Can you use Before/After Data triggers in Oracle Fusion Cloud (SaaS)?**
> **A.** Practically **no** for custom logic. They need a **custom PL/SQL package compiled in the database**, and in SaaS customers can't create database objects. In Fusion, you push that logic into SQL (CTEs, `WITH` clauses, analytic functions) or into a downstream integration (e.g. OIC). **Schedule triggers** are SQL-only, so they **are** usable in Fusion. That's why this scenario uses one.

> **Q56. Schedule trigger vs just adding the condition to the report SQL?**
> **A.** A condition in the report SQL still **runs the job** and produces an empty report or empty emails. A schedule trigger stops the job instance **before** the report runs: no output, no deliveries, no wasted resources.

> **Q57. How does the trigger know which Legal Employer to check?**
> **A.** Trigger SQL can reference the data model's parameters as bind variables (`:P_LEGAL_EMPLOYER`). The values come from the job's submitted parameters, so the same trigger works for any LE you schedule.

---

## Step 9 – Bursting Definition

Data Model → **Bursting → +**

| Field | Value |
|---|---|
| Name | `BURST_EMP_PROFILE` |
| Type | SQL Query |
| Data Source | `ApplicationDB_HCM` |
| **Split By** | `/DATA_DS/G_PERSON` |
| **Deliver By** | `/DATA_DS/G_PERSON/PERSON_ID` |

### Bursting SQL

```sql
SELECT papf.person_id                                        AS "KEY",          -- must match Deliver By values
       'NT_Employee_360_Layout'                              AS TEMPLATE,       -- layout NAME in the report
       'en-US'                                               AS LOCALE,
       'PDF'                                                 AS OUTPUT_FORMAT,
       'EMAIL'                                               AS DEL_CHANNEL,
       'Asia/Kolkata'                                        AS TIMEZONE,
       'Gregorian'                                           AS CALENDAR,
       papf.person_number || '_Employee_360_Profile'         AS OUTPUT_NAME,
       'true'                                                AS SAVE_OUTPUT,
       NVL(wem.email_address, 'hr-ops@novatech.example')     AS PARAMETER1,     -- To
       mgr_em.email_address                                  AS PARAMETER2,     -- Cc (line manager)
       'hr-noreply@novatech.example'                         AS PARAMETER3,     -- From
       'Your Employee 360 Profile - ' || papf.person_number  AS PARAMETER4,     -- Subject
       'Hi, please find your HR profile attached. Report any discrepancies to HR.' AS PARAMETER5, -- Body
       'true'                                                AS PARAMETER6,     -- Attachment
       'hr-helpdesk@novatech.example'                        AS PARAMETER7,     -- Reply-To
       NULL                                                  AS PARAMETER8      -- Bcc
FROM   per_all_people_f      papf
JOIN   per_all_assignments_m paam ON paam.person_id = papf.person_id
                                 AND paam.primary_flag = 'Y'
                                 AND paam.assignment_type IN ('E','C')
                                 AND paam.effective_latest_change = 'Y'
                                 AND TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
LEFT JOIN per_email_addresses wem ON wem.person_id = papf.person_id
                                 AND wem.email_type = 'W1'                     -- work email
                                 AND TRUNC(SYSDATE) BETWEEN wem.date_from AND NVL(wem.date_to, TO_DATE('4712-12-31','YYYY-MM-DD'))
LEFT JOIN per_assignment_supervisors_f pasf
                                  ON pasf.assignment_id = paam.assignment_id
                                 AND pasf.manager_type = 'LINE_MANAGER'
                                 AND pasf.primary_flag = 'Y'
                                 AND TRUNC(SYSDATE) BETWEEN pasf.effective_start_date AND pasf.effective_end_date
LEFT JOIN per_all_people_f mgr    ON mgr.person_id = pasf.manager_id
                                 AND TRUNC(SYSDATE) BETWEEN mgr.effective_start_date AND mgr.effective_end_date
LEFT JOIN per_email_addresses mgr_em ON mgr_em.email_address_id = mgr.primary_email_id
WHERE  TRUNC(SYSDATE) BETWEEN papf.effective_start_date AND papf.effective_end_date
AND    paam.legal_entity_id = :P_LEGAL_EMPLOYER
AND   (paam.organization_id IN (:P_DEPARTMENT) OR COALESCE(:P_DEPARTMENT, NULL) IS NULL)
AND   (papf.person_number = :P_PERSON_NUMBER OR :P_PERSON_NUMBER IS NULL)
```

**Email channel parameter map** (worth memorizing):

| Column | EMAIL meaning |
|---|---|
| PARAMETER1 | To |
| PARAMETER2 | Cc |
| PARAMETER3 | From |
| PARAMETER4 | Subject |
| PARAMETER5 | Message body |
| PARAMETER6 | Attachment (`true`/`false`) |
| PARAMETER7 | Reply-To |
| PARAMETER8 | Bcc |

*(For FTP/SFTP the meaning changes: server, username, password, remote directory, remote file name, secure flag.)*

### 🎯 Interview checkpoint: bursting

> **Q58. Split By vs Deliver By?**
> **A.** **Split By** decides how the XML is **cut into chunks**: one chunk per `G_PERSON`. **Deliver By** is the element whose value is **matched to the `KEY` column** of the bursting query, which tells BIP *where* each chunk goes. They're often the same level, but they can differ, e.g. split by department and deliver by department manager.

> **Q59. What if `KEY` values don't match the Deliver By values?**
> **A.** That chunk is generated but has **no delivery instructions**, so nothing is delivered for it. The usual cause is a data type or format mismatch (number vs padded string) or a different population in the bursting SQL.

> **Q60. Why apply the same parameter filters inside the bursting query?**
> **A.** So the bursting query's population **matches the report's population**. Extra people in the bursting SQL do no harm (no chunk to deliver), but **missing** people never receive their PDF. The bursting SQL can reference the data model parameters directly.

> **Q61. A worker has no work email. What happens, and how did you handle it?**
> **A.** Delivery for that key fails (no recipient), and the failure shows in the job history. We used `NVL(work_email, 'hr-ops@…')`, so HR gets the profile to handle manually, with no silent loss.

> **Q62. Can each recipient get a different format or layout?**
> **A.** Yes. `TEMPLATE`, `OUTPUT_FORMAT`, `LOCALE` and `DEL_CHANNEL` are **per row**. Managers could get Excel while employees get PDF, or Indian employees could get an `hi-IN` locale layout.

> **Q63. Does bursting happen when you run the report online?**
> **A.** **No.** Bursting happens only through a **scheduled job** where you choose to use the bursting definition. Online runs produce a single, unsplit document.

> **Q64. Where is the `TEMPLATE` value defined?**
> **A.** It must equal the **layout name** given in the report editor (Step 11), not the RTF file name. A mismatch gives a "template not found" error in the burst job.

---

## Step 10 – RTF Layout

1. Download the sample XML (Data Model → View Data → Export, or use the saved sample).
2. In **MS Word + BI Publisher Template Builder**: Load XML → insert fields, tables and repeating groups.
3. Key structure (form fields shown as their underlying code):

```
<?for-each@section:G_PERSON?>                         ← new section per person: page numbers & headers reset

  [HEADER]  Employee 360° Profile — <?DISPLAY_NAME?> (<?PERSON_NUMBER?>)   Page <?page?>

  ── Personal ──
  Title: <?TITLE?>   Name: <?FIRST_NAME?> <?MIDDLE_NAMES?> <?LAST_NAME?>   Known as: <?KNOWN_AS?>
  DOB: <?format-date:DATE_OF_BIRTH;'MEDIUM'?>   Age: <?AGE?>   Sex: <?SEX?>   Marital: <?MARITAL_STATUS?>

  ── Addresses (<?CS_ADDRESS_COUNT?>) ──
  <?for-each:G_ADDRESS?>
    <?ADDRESS_TYPE?> | <?ADDRESS_LINE_1?>, <?TOWN_OR_CITY?>, <?POSTAL_CODE?>, <?COUNTRY?>
    <?if:IS_MAILING='Y'?>(Mailing)<?end if?>
  <?end for-each?>

  ── Phones (<?CS_PHONE_COUNT?>) ──
  <?if:CS_PHONE_COUNT=0?>No phone on record<?end if?>
  <?for-each:G_PHONE?> <?PHONE_TYPE?>: <?FULL_PHONE?> <?if:IS_PRIMARY='Y'?>★<?end if?> <?end for-each?>

  ── Emails ── (same pattern)    ── Identifications ── (same pattern with ID_NUMBER_MASKED)

  ── Employment ──   Total service: <?CS_TOTAL_SERVICE_YRS?> yrs
  <?for-each:G_POS?>
    <?LEGAL_EMPLOYER?> | <?WORKER_TYPE?> | Start <?format-date:RELATIONSHIP_START;'MEDIUM'?>
    | Status <?RELATIONSHIP_STATUS?> | Assignments: <?CS_ASG_COUNT?> | Hours: <?CS_TOTAL_HOURS?>

    <?for-each:G_ASSIGNMENT?>
      <?ASSIGNMENT_NUMBER?> | <?ASSIGNMENT_STATUS?> | <?BUSINESS_UNIT?> | <?DEPARTMENT?>
      | <?JOB_TITLE?> | <?POSITION_NAME?> | <?GRADE?> | <?LOCATION_NAME?> (<?LOCATION_CITY?>)
      | Manager: <?MANAGER_NAME?> (<?MANAGER_PERSON_NUMBER?>)
      <?if:ASSIGNMENT_STATUS!='Active - Payroll Eligible'?> → highlight row (conditional format) <?end if?>
    <?end for-each?>
  <?end for-each?>

<?end for-each?>

── Report Summary (prints once, after all people) ──
Total workers: <?/DATA_DS/GL_TOTAL_WORKERS?>   Avg age: <?/DATA_DS/GL_AVG_AGE?>
Total service years: <?/DATA_DS/GL_TOTAL_SERVICE_YRS?>
```

4. Preview in Template Builder (PDF), then save as `NT_Employee_360.rtf`.

### 🎯 Interview checkpoint: layout

> **Q65. `for-each` vs `for-each@section`?**
> **A.** `@section` makes each iteration a **new document section**. Headers/footers can show that iteration's data (the person's name in the header), page numbering **restarts** per person, and there's an automatic page break. That's essential for "one profile per person" and for clean bursting output.

> **Q66. How else can you force a page break per record?**
> **A.** `<?split-by-page-break:?>` placed just before `<?end for-each?>`. Unlike `@section`, it doesn't reset page numbers or allow data-driven headers.

> **Q67. Why `/DATA_DS/GL_TOTAL_WORKERS` with a leading slash?**
> **A.** It's an **absolute XPath**. Global aggregates sit under `DATA_DS`, not inside `G_PERSON`. A relative `<?GL_TOTAL_WORKERS?>` inside the person loop would look for the element in the current `G_PERSON` context and find nothing.

> **Q68. How do you sort inside RTF?**
> **A.** `<?for-each:G_ASSIGNMENT?><?sort:ASSIGNMENT_NUMBER;'ascending';data-type='text'?>`. Sorting in SQL is still preferred because it's cheaper.

> **Q69. How do you handle date formatting from XML?**
> **A.** BIP emits dates in canonical ISO format. Use `<?format-date:ELEMENT;'MEDIUM'?>` or a mask such as `<?format-date:ELEMENT;'DD-MON-YYYY'?>`. Locale-aware masks follow the report locale.

---

## Step 11 – Create the Report

1. Catalog → **New → Report** → **Use Data Model** → select `NT_Employee_360_DM`.
2. **Upload** layout: name it **`NT_Employee_360_Layout`** (this is the `TEMPLATE` value used in bursting), type RTF, locale English, then upload `NT_Employee_360.rtf`.
3. **View a List** → set **Default Format = PDF**, and enable additional outputs (Excel, HTML) if HR wants them.
4. **Parameters** button (in the report editor): confirm all 3 are **Show**n, order LE → Department → Person, display type menu.
5. **Properties → General**:
   - ☑ **Run report online** (for ad-hoc single-person runs)
   - ☑ **Enable Bursting** → select `BURST_EMP_PROFILE`
6. Save as `NT_Employee_360_Profile` in `/Custom/Human Capital Management/NovaTech/`.
7. **Permissions**: grant BI consumer roles for HR Ops on the folder.

### 🎯 Interview checkpoint: report

> **Q70. Data model vs report: why separate objects?**
> **A.** The **data model** is the data (SQL, parameters, structure). The **report** is the presentation (layouts, formats, properties, bursting toggle). One data model can serve **many reports** (HR version, manager version, Excel extract), so the logic is written once.

> **Q71. Can you hide a data model parameter in the report?**
> **A.** Yes. In the report's Parameters settings, untick **Show** and supply a default. It's useful for fixed values (e.g. a constant LE in a country-specific copy of the report).

> **Q72. Online run times out on a big department. What do you do?**
> **A.** Online execution has a timeout and size limits, so **schedule** the report: scheduled jobs run in the background and save the output. Also review the SQL (indexes, population filters) and use bursting to break the output into smaller documents.

---

## Step 12 – Report Jobs

### 12.1 Schedule the weekly bursting job (with trigger)

Open the report → **Schedule**:

| Tab | Settings |
|---|---|
| **General** | Legal Employer = *NovaTech India Pvt Ltd*, Department = All, Person = All |
| **Output** | ☑ **Use Bursting Definition to Determine Output & Delivery Destination** (the bursting SQL now decides format, recipients and channel) |
| **Schedule** | Frequency **Weekly**, every **Monday 08:00** IST, start date today, no end date |
| | ☑ **Use Trigger** → Data Model `NT_Employee_360_DM`, Trigger `TRG_HR_CHANGES` |
| **Notification** | Notify HR-Ops on **Failure** / **Warning** |

Submit with a job name: `NT_Weekly_Emp360_Burst_IN`.

### 12.2 Monitor

- **Report Jobs** (Catalog → Home → *Report Jobs*): view, edit, pause, resume or delete the schedule.
- **Report Job History**: each run with status (Success / Failed / Skipped), and for bursting, **each split document and its delivery status** (sent / failed per email).
- Click a history instance → **output** → republish or resend if needed.

### 12.3 Optional: expose as an ESS job ("Scheduled Processes")

Business users often prefer **Navigator → Tools → Scheduled Processes**:

1. Setup and Maintenance → *Manage Enterprise Scheduler Job Definitions and Job Sets for Human Capital Management and Related Applications*.
2. Create a job definition: Job Type **BIPJobType**, Report ID = `/Custom/Human Capital Management/NovaTech/NT_Employee_360_Profile.xdo`, default output PDF.
3. Define the ESS parameters **in the same order** as the data model parameters (LE, Department, Person).
4. Users then submit it like any process, and it appears in Scheduled Processes with logs and output.

### 🎯 Interview checkpoint: report jobs

> **Q73. Report job vs report job history?**
> **A.** **Report Jobs** lists the **schedule definitions** (future/recurring jobs: edit, pause, delete). **Report Job History** lists **executed instances**: status, output, delivery details, errors.

> **Q74. The job shows "Success" but some employees didn't get an email. Where do you look?**
> **A.** Job History → the instance → **bursting delivery details**. Each split document has its own delivery status. Typical causes: null/invalid email (PARAMETER1), KEY mismatch, or rejection by the email server.

> **Q75. Status shows "Skipped". Is that a failure?**
> **A.** No. The **schedule trigger returned no rows**, so no qualifying changes happened that week, and the report correctly didn't run.

> **Q76. Why must ESS parameters be in the same order as the data model's?**
> **A.** ESS passes parameters **positionally** to the BIP report. If they're out of order, the department ID lands in the LE parameter and you get wrong or no data.

> **Q77. BIP schedule vs ESS job: when do you use which?**
> **A.** A **BIP schedule** is quick to set up from the catalog, and it's where you get bursting and schedule triggers. An **ESS job** fits users who work in Scheduled Processes, can be included in **job sets**, can be triggered from integrations (e.g. OIC/ERP Integration services), and gives a standard Fusion process log.

> **Q78. Can you schedule the same report for several legal employers?**
> **A.** Yes. Either create one schedule per LE (each with its own parameter value), or make LE multi-select and adapt the SQL. Keeping one job per LE gives separate monitoring and different times per time zone.

---

## Step 13 – Test Matrix

| # | Test case | Input | Expected |
|---|---|---|---|
| T1 | Mandatory missing | LE blank | Error (ORA-01476 guard) / "Please select Legal Employer" |
| T2 | LE only | LE = India | Every worker with an E/C assignment in India; global totals match |
| T3 | Cascading check | Change LE | Department & Person LOVs refresh to only valid values |
| T4 | Multi-dept | 2 departments | Only workers in those depts, but **all** their assignments shown (Q37) |
| T5 | Single person | LE + Person | One profile; children belong only to that person |
| T6 | No phone | Person with 0 phones | "No phone on record", `CS_PHONE_COUNT = 0` |
| T7 | Rehire | Person with 2 PPOS in same LE | Two `G_POS` blocks; `CS_TOTAL_SERVICE_YRS` = sum |
| T8 | Terminated | Ex-employee | Appears with inactive status, termination date shown |
| T9 | Job-based (no position) | Assignment w/o position | Assignment still shown, position blank |
| T10 | Multi-legislation person | Worked in IN and US | One person row (legislation filter works) |
| T11 | Burst | Schedule 2 people | 2 PDFs, each to the right person, manager CC'd |
| T12 | Burst, no email | Worker w/o work email | Goes to `hr-ops@` fallback |
| T13 | Trigger | No changes in 7 days | Instance **Skipped** |
| T14 | Masking | Any ID | Only last 4 chars visible in output **and** XML |

**Reconciliation SQL** (run it and compare with `GL_TOTAL_WORKERS`):
```sql
SELECT COUNT(DISTINCT paam.person_id)
FROM   per_all_assignments_m paam
WHERE  paam.legal_entity_id = :P_LEGAL_EMPLOYER
AND    paam.assignment_type IN ('E','C')
AND    paam.effective_latest_change = 'Y'
AND    TRUNC(SYSDATE) BETWEEN paam.effective_start_date AND paam.effective_end_date
```

---

## Troubleshooting Cheat Sheet

| Symptom | Likely cause | Fix |
|---|---|---|
| Person repeated many times | Missing `NAME_TYPE='GLOBAL'`, `LANGUAGE` filter, `EFFECTIVE_LATEST_CHANGE`, or a join to assignments in master | Add the filter / use `EXISTS` |
| Person missing | Inner join on an optional table (position, legislative, lookup) | `LEFT JOIN` |
| Current phones/emails missing | `DATE_TO` NULL in `BETWEEN` | `NVL(date_to, 4712-12-31)` |
| ORA-00920/00907 with multi-select | `:P IS NULL` on a multi-value bind | `COALESCE(:P, NULL) IS NULL` |
| ORA-01795 | "All Values Passed" with more than 1,000 values | NULL Value Passed |
| Child group empty | Link data type mismatch / wrong element | Align types, relink |
| Element renamed `_1` | Duplicate element names across datasets | Unique aliases |
| Dependent LOV doesn't change | "Refresh other parameters on change" not ticked on the parent | Tick it |
| Burst: no deliveries | KEY ≠ Deliver By values; TEMPLATE name mismatch | Align values / layout name |
| Global total blank in layout | Relative path | `/DATA_DS/GL_…` |

---

## Rapid-Fire Interview Round

> **Q79. Where is a person's sex stored?** `PER_PEOPLE_LEGISLATIVE_F.SEX` (lookup `SEX`).
> **Q80. Person number column?** `PER_ALL_PEOPLE_F.PERSON_NUMBER`.
> **Q81. Assignment status: code vs user status?** `PAAM.ASSIGNMENT_STATUS_TYPE` (system: ACTIVE/INACTIVE/SUSPENDED) vs `PER_ASSIGNMENT_STATUS_TYPES_TL.USER_STATUS` (display).
> **Q82. Person type for an assignment?** `PAAM.PERSON_TYPE_ID` → `PER_PERSON_TYPES_TL.USER_PERSON_TYPE`.
> **Q83. Table for manager hierarchy levels?** `PER_MANAGER_HRCHY_DN`.
> **Q84. What does `ASSIGNMENT_TYPE='ET'` mean?** Employment *terms* row for an employee.
> **Q85. Country name from a code?** `FND_TERRITORIES_TL.TERRITORY_SHORT_NAME`.
> **Q86. What is `effective_sequence`?** The order of multiple same-day changes in an `_M` table.
> **Q87. Max number of columns in a bursting query for parameters?** `PARAMETER1`–`PARAMETER10` (their meaning depends on the channel).
> **Q88. Default data source for HCM BIP?** `ApplicationDB_HCM`.
> **Q89. What does "Include Empty Tags for Null Elements" do?** Emits `<TAG/>` for nulls, so the XML structure is stable for layouts and conditions.
> **Q90. Can a data model have multiple bursting definitions?** Yes. The report or schedule picks which one to use.
> **Q91. How to secure HCM data in custom BIP?** Join secured list views (`PER_PERSON_SECURED_LIST_V`, `PER_ASSIGNMENT_SECURED_LIST_V`, `PER_DEPARTMENT_SECURED_LIST_V`, `PER_LEGAL_EMPLOYER_SECURED_LIST_V`) so the running user's HCM data roles apply. Base tables bypass data security.
> **Q92. Why might the same report show different results to two users?** Secured views, different session languages (`_TL`), or a parameter default based on `:xdo_user_name`.
> **Q93. `TRUNC(SYSDATE)` vs `SYSDATE` in effective-date filters?** Effective dates are stored without time. `SYSDATE` carries a time component, so trunc it to avoid edge cases on end dates.
> **Q94. What does `MAILING_ADDRESS_ID` on the person point to?** The address chosen as the person's mailing address (`PER_ADDRESSES_F.ADDRESS_ID`).
> **Q95. Which table holds FTE?** `PER_ASSIGN_WORK_MEASURES_F` (unit `FTE`, `VALUE`).
> **Q96. One data model, two layouts: can bursting pick per row?** Yes, through the `TEMPLATE` column.
> **Q97. Is bursting possible to FTP/UCM instead of email?** Yes. Change `DEL_CHANNEL` and the `PARAMETERn` meanings for that channel.
> **Q98. Can you call a BIP report from OIC?** Yes. Through the BIP web service (`ExternalReportWSSService` → `runReport`), the report output comes back base64-encoded.
> **Q99. How do you debug slow SQL in a data model?** Run it in a SQL tool against the same data source with real bind values, check the plan, remove functions on indexed columns, filter the population early, and avoid Cartesian joins.
> **Q100. Explain your whole design in 30 seconds.** *"One master person dataset scoped by an `EXISTS` on assignments, so there are no duplicates. Each one-to-many area (addresses, phones, emails, IDs, work relationships → assignments) is its own linked child, which avoids a Cartesian explosion. The LE parameter is mandatory at query level; department and person are optional, cascading and NULL-safe. Counts and totals are aggregated in the data model so every layout and burst can reuse them. A schedule trigger skips quiet weeks, and bursting emails each worker their own PDF with the manager on CC."*

---

## Practice Extensions

Do these after you've built the main scenario. Each one stretches a concept:

1. **As-of date:** add `P_EFFECTIVE_DATE` and replace `TRUNC(SYSDATE)` everywhere (Q25).
2. **Manager chain:** add a `G_MGR_CHAIN` child using `PER_MANAGER_HRCHY_DN` to print levels 1–3.
3. **Excel layout + per-row format:** managers get XLSX, employees get PDF (`OUTPUT_FORMAT` per row).
4. **Split by Department, deliver to the department manager:** a second bursting definition (Split By ≠ Deliver By).
5. **Secured version:** swap `PER_ALL_PEOPLE_F` for `PER_PERSON_SECURED_LIST_V` and test with two users holding different data roles.
6. **"My Profile" self-service version:** filter by `:xdo_user_name` via `PER_USERS`, with no parameters at all.
7. **eText output:** a pipe-delimited file of the same data for a downstream vendor (introduces eText templates).

---