# FBDI Masterclass — Part 1: General Ledger Journals
### From the "Create Journal" screen → to the Journal Import FBDI template
*Oracle Fusion Cloud Financials — Release 26D | Example instance: "Vision" / AU Council Primary Ledger*

> **How to use this guide**
> FBDI is just the bulk version of a screen. If you know **what each field on the screen means, why it exists, which setup controls it, and which table/column it lands in**, the FBDI template becomes easy to read. A senior technical person will test exactly that chain:
> **UI field → business purpose → setup that controls it → base table column → FBDI/interface column → validation/error if wrong.**
> Every field below is explained along that chain.

**Series roadmap**
1. **General Ledger Journals** ← *this file*
2. Payables Invoices (AP_INVOICES_INTERFACE / AP_INVOICE_LINES_INTERFACE)
3. Payables Payments (and what you *can't* load through FBDI)
4. Receivables Transactions (RA_INTERFACE_LINES_ALL / AutoInvoice) and Receipts

---

## Table of Contents
1. [The big picture: why GL journals exist and where FBDI fits](#1-the-big-picture)
2. [Foundation concepts you must know before touching the screen](#2-foundation-concepts)
3. [Screen walkthrough: page header and buttons](#3-page-header-and-buttons)
4. [Journal Batch region: every field](#4-journal-batch-region)
5. [Journal region: every field](#5-journal-region)
6. [Journal Lines region: every field and hidden column](#6-journal-lines-region)
7. [The Account pop-up: segments, aliases, combinations](#7-the-account-pop-up)
8. [Projected Balances panel](#8-projected-balances-panel)
9. [Journal lifecycle: Save → Complete → Approve → Funds → Post](#9-journal-lifecycle)
10. [Worked example: one council journal, UI and FBDI side by side](#10-worked-example)
11. [FBDI deep dive: JournalImportTemplate.xlsm column by column](#11-fbdi-deep-dive-the-template)
12. [FBDI end-to-end process flow](#12-fbdi-end-to-end-process)
13. [How Journal Import groups rows into batches and journals](#13-how-rows-become-batches-and-journals)
14. [Journal Import error codes (26D)](#14-journal-import-error-codes-26d)
15. [Setups behind the screen: checklist](#15-setups-behind-the-screen)
16. [Tables and SQL a technical interviewer expects you to know](#16-tables-and-sql)
17. [Interview questions with model answers](#17-interview-questions)
18. [Gotchas from real projects](#18-gotchas)
19. [One-page revision sheet](#19-revision-sheet)

---

<a id="1-the-big-picture"></a>
## 1. The big picture

### 1.1 What the General Ledger is for
The General Ledger (GL) is the **book of final record**. Every financial event of the organisation, such as a supplier invoice, a customer bill, payroll, depreciation or an accrual, eventually ends up as **balances by account by period** in the GL. Financial statements (Balance Sheet, Income Statement, Trial Balance) are built from those balances.

A **journal** is the instruction that changes those balances: "debit this account, credit that account, for this period."

### 1.2 Where journals come from (the 5 entry routes)

| # | Route | Source shown on journal | When you use it |
|---|-------|------------------------|-----------------|
| 1 | **Create Journal page** (your screenshots) | `Manual` | One-off adjustments, accruals, reclassifications, corrections |
| 2 | **Journal entry workbook** (ADFdi Excel, *Create Journal in Spreadsheet*) | Usually `Spreadsheet` | Many lines, entered by finance users, uploaded live |
| 3 | **FBDI, Journal Import template** | Whatever you put in *Journal Source* (e.g., `Spreadsheet`, or a custom source such as `Legacy Conversion`, `Payroll Interface`) | Bulk loads, data migration, external/legacy system integrations |
| 4 | **Subledgers via Subledger Accounting (SLA)** | `Payables`, `Receivables`, `Assets` … | AP/AR/FA create accounting → *Transfer to GL* → Journal Import runs internally |
| 5 | **Automatic GL processes** | `Allocations`, `Revaluation`, `AutoReverse`, `Balance Transfer`… | Period-end automation |

> **Key insight for interviews:** routes 2, 3 and 4 all end up in **the same interface table, `GL_INTERFACE`**, and the **same program, *Import Journals*** (historically "Journal Import"). FBDI is just one way of filling `GL_INTERFACE`. So if you understand Journal Import, you understand how *all* non-manual journals get into the GL.

### 1.3 The data flow you should be able to draw on a whiteboard

```
              ┌──────────────────────────────┐
 Legacy/3rd   │ JournalImportTemplate.xlsm   │  (Excel, macro-enabled)
 party data ─►│  GL_INTERFACE sheet          │
              └──────────────┬───────────────┘
                             │ "Generate CSV File" macro → GlInterface.zip (contains GlInterface.csv)
                             ▼
              ┌──────────────────────────────┐
              │ UCM (Universal Content Mgmt) │  account: fin/generalLedger/import
              └──────────────┬───────────────┘
                             │ ESS: Load Interface File for Import  (Import Process = Import Journals)
                             ▼
              ┌──────────────────────────────┐
              │ GL_INTERFACE  (STATUS = NEW) │  ◄── also filled by Subledger "Transfer to GL" & ADFdi workbook
              └──────────────┬───────────────┘
                             │ ESS: Import Journals  (validates, groups, creates)
                             ▼
              ┌──────────────────────────────────────────────┐
              │ GL_JE_BATCHES → GL_JE_HEADERS → GL_JE_LINES  │  status = Unposted
              │ (+ GL_IMPORT_REFERENCES if source keeps refs)│
              └──────────────┬───────────────────────────────┘
                             │ Approval (if required) / Funds reservation (if budgetary control)
                             │ ESS: Post Journals (manual, or AutoPost)
                             ▼
              ┌──────────────────────────────┐
              │ GL_BALANCES + GL Balances    │  → Financial reports, Trial balance, Account Inspector
              │ Cube (Essbase)               │
              └──────────────────────────────┘
```

---

<a id="2-foundation-concepts"></a>
## 2. Foundation concepts

Learn these properly. Half of the "why" questions in an interview are really about these.

### 2.1 Ledger: the "4 Cs"
A ledger is defined by four things:

| C | Meaning | In your screen |
|---|---------|----------------|
| **Chart of Accounts** | The account structure (segments) | Fund . Cost Centre . Account . Program . Activity |
| **Calendar** | The accounting periods | Monthly periods, e.g., `Dec-26` |
| **Currency** | Ledger (functional) currency | `AUD Australian Dollar` |
| **aCcounting method** | Rules SLA uses to account subledger transactions | e.g., Standard Accrual (or a public sector method) |

- **Primary ledger**: the main book of record for a legal entity (here: *AU Council Primary Ledger*).
- **Secondary ledger**: an alternate representation (different COA/calendar/method, e.g., for statutory vs. management reporting).
- **Reporting currency**: the same ledger expressed in another currency.

### 2.2 Data Access Set (DAS)
Shown at the top: **"Data Access Set: AU Council Primary Ledger"**.

- **What:** A security object that says *which ledgers* (and optionally *which balancing segment values*) the user can see and touch, with **Read Only** or **Read and Write** access.
- **Why:** A shared service centre may run 20 ledgers; a council accountant should only post to the council ledger, possibly only to certain Funds.
- **Rule:** All ledgers in one DAS must share the **same chart of accounts and accounting calendar**. That's why you can pick between several ledgers on one journal screen without anything breaking.
- **Where set:** *Manage Data Access Sets* (setup) → assigned to the user's role via *Manage Data Access for Users*.
- **FBDI angle:** *Import Journals* asks for a **Data Access Set** parameter. You can only import into ledgers your DAS gives you write access to. Error **EM29** = "no access to this ledger and account combination".

### 2.3 Chart of Accounts (COA) for this council
Your pop-up shows 5 segments: **Fund, Cost Centre, Account, Program, Activity**. This is a typical **public sector / local government** structure:

| Segment | Likely segment label (qualifier) | Business meaning in a council | Example values |
|---------|------------------|------------------------------|----------------|
| **Fund** | **Primary Balancing Segment** | Separately accountable pool of money. Each fund must balance on its own. | 100 General Fund, 200 Water Fund, 300 Capital Works Fund |
| **Cost Centre** | **Cost Center Segment** | Department/team responsible for spending | 2100 Waste Services, 3200 Parks & Gardens |
| **Account** | **Natural Account Segment** | *What* the money is: asset, liability, equity, revenue, expense | 61010 Electricity, 21500 Accrued Expenses, 41000 Rates Revenue |
| **Program** | (often no qualifier, or Management segment) | Service program the council reports on | 010 Roads, 020 Libraries |
| **Activity** | (no qualifier) | Finer detail inside a program | 0010 Maintenance, 0020 New construction |

> Treat these segment labels as the **likely** design. Confirm them in *Manage Chart of Accounts Structures* → segment *Segment Labels* in your instance. The **natural account** and **primary balancing** labels are mandatory on every Fusion COA. **Cost center** is mandatory if you use Assets or Expenses, and very common anyway.

**Why segment labels matter (a senior favourite):**
- **Primary balancing segment**: the system forces every journal to balance **per balancing segment value**. If you debit Fund 100 and credit Fund 200, Fusion auto-generates balancing lines (intercompany/intracompany balancing rules) so both funds balance. It's also what legal entities and DAS security are tied to.
- **Natural account**: the *account type* (Asset/Liability/Owner's Equity/Revenue/Expense) lives on this segment's values. It controls **year-end close**: revenue and expense balances roll into retained earnings and start the new year at zero, while balance sheet accounts carry forward.
- **Cost center**: used by Assets, Expenses and approval routing.
- **Intercompany segment** (if present): records the trading partner in intercompany balancing.

### 2.4 Account combination (Code Combination)
- One specific set of segment values, e.g., `100.2100.61010.010.0010`, is an **account combination**, stored once in **`GL_CODE_COMBINATIONS`** with a unique **`CODE_COMBINATION_ID` (CCID)**.
- Journal lines store the **CCID**, not the segment text.
- Combinations are created either up front by an administrator, or **dynamically** when a user or an import uses a new valid combination. This needs **"Dynamic combination creation allowed"** on the COA structure instance, plus passing **cross-validation rules (CVRs)**.

### 2.5 Accounting calendar and period statuses
Your batch shows **Accounting Period = Dec-26**.

| Status | Code in `GL_PERIOD_STATUSES.CLOSING_STATUS` | Can enter journals? | Can post? |
|--------|------|-----------------|-----------|
| Never Opened | N | No | No |
| **Future Enterable** | F | **Yes** | **No** |
| **Open** | O | Yes | Yes |
| Closed | C | No (reopen first) | No |
| Permanently Closed | P | No, ever | No |

> Oracle's 26D documentation confirms you can **create** journals in a future-enterable period but you can only **post** them once it's Open. This applies equally to imported journals.

**Adjusting periods** (e.g., `Adj-26`, period 13): used for audit/year-end adjustments. They overlap dates with the last regular period, so the date alone can't identify them. That's one reason the period is a separate field.

### 2.6 The journal hierarchy: Batch → Journal → Line

```
JOURNAL BATCH  (GL_JE_BATCHES)   — period, balance type, approval, funds, posting status
  └── JOURNAL  (GL_JE_HEADERS)   — ledger, accounting date, category, currency, conversion
        └── LINE (GL_JE_LINES)   — account (CCID), debit/credit, description
```

**Why three levels?**
- **Batch** = a *unit of work for control*: you approve, check funds, and **post a whole batch together**. Example: "December accruals" batch.
- **Journal** = a *balanced accounting entry* for **one ledger, one currency, one category**. Each journal must balance on its own (Dr = Cr).
- **Line** = the individual debit or credit.

> **Look at your screenshot:** *Ledger* sits at the **Journal** level, not the Batch level. So one batch can contain journals for **different ledgers** (within the DAS) and **different currencies**. That's a subtle point most people miss.

### 2.7 Journal Source and Journal Category
- **Source** = *where* the journal came from (Manual, Spreadsheet, Payables, Receivables, a custom "Legacy Conversion"…). It drives: approval requirement, freeze option, import using key, keeping import references, AutoPost selection, suspense account rules, reporting.
- **Category** = *what kind* of business event it is (Accrual, Adjustment, Reclass, Depreciation, Payroll…). It drives: reversal defaults (Journal Reversal Criteria Sets), document sequencing, suspense rules, AutoPost criteria, budgetary control options, reporting/filters.

Think of it as: **Source = who/what system; Category = why.**

### 2.8 Balance types
| Balance type | `ACTUAL_FLAG` | Meaning |
|---|---|---|
| **Actual** | `A` | Real financial transactions |
| **Encumbrance** | `E` | Commitments/obligations (POs, requisitions), mostly in public sector. Only available if encumbrance accounting is enabled |
| **Budget** | `B` | Exists in the interface table structure (inherited from EBS), but **Fusion GL budget balances are loaded through the separate budget import, not as journals**. In the Create Journal page you'll see Actual (and Encumbrance if enabled) |

### 2.9 Debits and credits refresher (council examples)
| Account type | Increases with | Council example |
|---|---|---|
| Asset | Debit | Cash at bank, Rates receivable, Infrastructure assets |
| Expense | Debit | Electricity, Salaries, Depreciation |
| Liability | Credit | Accrued expenses, Trade payables, Borrowings |
| Equity | Credit | Accumulated surplus, Reserves |
| Revenue | Credit | Rates revenue, Grants, User fees |

Example: an accrual for December electricity not yet invoiced: **Dr Electricity Expense / Cr Accrued Expenses**.

---

<a id="3-page-header-and-buttons"></a>
## 3. Page header and buttons

| Element | What it does | Behind the scenes |
|---|---|---|
| **Data Access Set: AU Council Primary Ledger** | Current security context; limits the ledgers in the Ledger LOV and the balancing segment values you can use | Changing DAS: *Journals work area → Change Data Access Set* (or the DAS link) |
| **Save** (with ▼) | Saves the batch with **Completion Status = Incomplete**. Dropdown typically has *Save and Close* / *Save and Create Another* | Rows in `GL_JE_BATCHES/HEADERS/LINES`; nothing validated for approval/funds yet |
| **Complete** (with ▼) | Validates the journal (balanced, valid accounts, open/future period…) and marks it **Complete**. If approval is required, this **submits it for approval**. With budgetary control, funds are checked/reserved as configured | Completion triggers the approval workflow (BPM human task for journal approval) |
| **Post** (with ▼) | Completes *and* submits the **Post Journals** process in one step. If approval is required, posting happens after approval | Posting updates `GL_BALANCES` and the balances cube; batch status → Posted |
| **Cancel** | Leaves without saving | — |

> **Why Save vs Complete exists:** Users often build large journals over hours or days. *Incomplete* journals are **drafts**: they're excluded from approval and posting, so a half-finished journal can't hit the books by accident (e.g., through AutoPost).

---

<a id="4-journal-batch-region"></a>
## 4. Journal Batch region (every field)

### 4.1 Journal Batch (name)
- **What:** Name of the batch, e.g., `DEC-26 Accruals – Utilities`.
- **Why:** Identification, searching, approval notifications, audit trail.
- **When/rules:** Optional on the page. If blank, Fusion derives a name. Per Oracle's naming topic, a manual batch name is built from **Source + Batch ID + date-time** (e.g., `Manual 254001 21-JAN-2022 13:49:19`). Names must be unique within the ledger/period combination.
- **Table:** `GL_JE_BATCHES.NAME`
- **FBDI:** **`REFERENCE1` (Batch Name)**. If blank, the import derives a name from **Journal Source, Balance Type, Group ID, Import process ID, and a Budgetary-Control-required indicator** (Oracle's example: `Spreadsheet A 72002 97252 N`). If you *do* supply REFERENCE1, the import still appends system identifiers to keep it unique. So never write reconciliation logic that expects the exact batch name you sent.
- **Best practice:** Use a naming convention in REFERENCE1 like `<Source>_<Period>_<RunID>` so you can find the batch later.

### 4.2 Description (batch)
- **What:** Free-text explanation of the batch.
- **Why:** Approvers and auditors read this first.
- **Table:** `GL_JE_BATCHES.DESCRIPTION`
- **FBDI:** **`REFERENCE2` (Batch Description)**. If blank, the import generates one (e.g., "Journal Import <source> <request id>").

### 4.3 \* Balance Type (Actual)
- **What:** Actual vs Encumbrance (see 2.8).
- **Why at batch level:** Posting treats actual and encumbrance balances as separate balance types. A batch is posted as one unit, so all its journals must be the same balance type.
- **Table:** `GL_JE_BATCHES.ACTUAL_FLAG` (`A` / `E`)
- **FBDI:** **`ACTUAL_FLAG`** ("Actual Flag"): `A` or `E`. For `E` you must also give **Encumbrance Type ID** (error **EE01/EE02** otherwise). Encumbrance journals can't be in a foreign currency (**EC10**) or STAT (**EE03**).

### 4.4 \* Accounting Period (Dec-26)
- **What:** The GL period the batch belongs to.
- **Why:** Balances are stored **by period**. Posting adds to that period's balances.
- **Rules:** Must be **Open** or **Future Enterable**. Every journal in the batch must be in that same period, and each journal's **Accounting Date** must fall inside it.
- **Table:** `GL_JE_BATCHES.DEFAULT_PERIOD_NAME` (and `GL_JE_HEADERS.PERIOD_NAME`)
- **FBDI:** Usually **derived from the Accounting Date** (`ACCOUNTING_DATE`, template label *"Effective Date of Transaction"*). The template also has a **`PERIOD_NAME`** column, which you need when the date is ambiguous (e.g., targeting an **adjusting period** that shares dates with the regular period). Wrong period → **EP01** (date not in an open/future-enterable period) or **EP02** (ledger has no such period).

### 4.5 Attachments (None ➕)
- **What:** Supporting documents (invoice copy, calculation workbook, email approval).
- **Why:** Audit evidence. Approvers can open them from the approval notification.
- **FBDI:** **Not supported in Journal Import.** Attachments are added in the UI afterwards (or through other APIs). Expect this question: *"How do you load attachments with FBDI journals?"* Answer: Journal Import doesn't carry attachments. Add them later through the UI, or through a REST/attachment-capable approach if the design requires it.

### 4.6 Read-only status fields (right side)

| Field | Your value | What it means | Values you'll see | Why it exists |
|---|---|---|---|---|
| **Source** | Manual | Origin of the batch | Manual, Spreadsheet, Payables, custom… | The page always creates *Manual* journals. Imported journals show their own source |
| **Approval Status** | **Required** | Journal approval is needed before posting | Not required, Required, In process, Approved, Rejected (and similar) | The ledger has **Enable Journal Approval** on, *and* the **Manual** source has **Require Journal Approval** on |
| **Funds Status** | **Not attempted** | Budgetary control check hasn't run yet | Not attempted, Passed, Failed, Reserved, Warning… | The council ledger has **budgetary control** (public sector), so expenses are checked against budget before posting |
| **Batch Status** | Unposted | Posting state | Unposted, Selected for posting, Processing, Posted, Error | Tells you whether balances have been updated |
| **Completion Status** | **Incomplete** | Draft vs finished | Incomplete, Complete | Drafts can't be approved/posted |

> **FBDI angle for status fields:** You don't load any of these. They are **outputs**. Imported journals are created **Complete** (they're ready to post), and approval applies if the *import source* has "Require Journal Approval". Funds checking happens at posting/reservation for sources/categories under budgetary control.

### 4.7 Batch "Show More"
Typically reveals fields like the **reversal** settings for the batch, **posting/approval details** (requester, approver, posted date), running totals, and error information. The exact fields vary with release and setup. Open it in Vision and note each one. You'll also see these in the batch's *Batch Actions*.

### 4.8 Batch Actions ▼
Typical actions: **Check Funds, Reserve Funds** (budgetary control), **Reverse** (batch reversal), **Delete, Copy**, view approval history, upload/print options. **Reverse batch** creates a separate reversal batch per journal, each named starting with "Reverses…".

---

<a id="5-journal-region"></a>
## 5. Journal region (every field)

The `◀ [dropdown] ▶ ➕ ✖` control on the right lets you **move between journals inside the same batch**, add a new journal, or delete one. This is visual proof that a batch holds multiple journals.

### 5.1 Journal (name)
- **What:** Name of this journal (header).
- **Rule:** Optional. If blank, derived (for the Create Journal page: **Source + Journal Header ID + date-time**, e.g., `Manual 373001 21-JAN-2022 16:49:19`).
- **Table:** `GL_JE_HEADERS.NAME`
- **FBDI:** **`REFERENCE4` (Journal Entry Name)**. If blank, Journal Import builds it from the **Category** (plus currency/conversion details where relevant).

### 5.2 Description (journal)
- **Table:** `GL_JE_HEADERS.DESCRIPTION`
- **FBDI:** **`REFERENCE5` (Journal Entry Description)**.
- **Tip:** Line descriptions default from the journal description in the UI if left blank. Not so in FBDI, so populate `REFERENCE10` explicitly.

### 5.3 \* Ledger (AU Council Primary Ledger)
- **What:** Which ledger this journal updates.
- **LOV comes from:** ledgers in your DAS with write access.
- **Why it's at journal level:** see 2.6.
- **Table:** `GL_JE_HEADERS.LEDGER_ID`
- **FBDI:** **`LEDGER_ID`** ("Ledger ID", required in the template). Newer templates also include a **Ledger Name** column. Check the 26D tooltip for which one your template version treats as mandatory. **How to find the Ledger ID:** *Manage Primary Ledgers* (add the ID column) or `SELECT ledger_id, name FROM gl_ledgers`.

### 5.4 \* Accounting Date (12/10/2026)
- **What:** The date the entry is effective for accounting.
- **Defaults:** System date (if it falls in the batch period) or the period's first/last date depending on context.
- **Rules:** Must be within the batch's Accounting Period. For **average daily balance (ADB)** ledgers it must also be a **business day** (EP04/EP05), and the date matters more because balances are computed daily.
- **Why it matters:** Defaults the **conversion date** for foreign currency, drives sequencing by date, and feeds ADB.
- **Table:** `GL_JE_HEADERS.DEFAULT_EFFECTIVE_DATE` (lines carry `EFFECTIVE_DATE`)
- **FBDI:** **`ACCOUNTING_DATE`** (template label *"Effective Date of Transaction"*). Format **`YYYY/MM/DD`**. This is the #1 cause of failed loads when Excel auto-formats dates.

### 5.5 \* Category
- **What:** Business classification (Accrual, Adjustment, Reclass…).
- **Rules:** Required. Categories flagged **"Exclude from Manual Journal Entry"** don't appear in this LOV (e.g., system categories used by subledgers).
- **Drives:** reversal defaults (Journal Reversal Criteria Set → auto-reversal of accruals next period), document sequencing assignments, suspense/AutoPost rules, budgetary control behaviour.
- **Table:** `GL_JE_HEADERS.JE_CATEGORY`
- **FBDI:** **`USER_JE_CATEGORY_NAME`** ("Journal Category"). Use the **user name** (e.g., `Accrual`), or the **category key** if the source uses *Import Using Key*. Invalid → **EM01**.

### 5.6 Currency (AUD Australian Dollar)
- **What:** **Entered currency** of the journal.
- **Rules:** One currency per journal. A **STAT** currency journal is a pure statistical journal (quantities, not money).
- **Table:** `GL_JE_HEADERS.CURRENCY_CODE`
- **FBDI:** **`CURRENCY_CODE`**. Invalid → **EC08**.

### 5.7 Conversion Date / Conversion Rate Type / Conversion Rate / Inverse Conversion Rate
Your screen: Conversion Date = 12/10/2026, Rate Type = **User**, Rate = **1**, Inverse = **1**.

- **What:** How entered amounts are converted to **ledger currency (accounted amounts)**.
- **Why they show 1:** Entered currency AUD = ledger currency AUD, so the rate is fixed at 1 and accounted = entered.
- **For foreign currency (e.g., USD):**
  - **Rate type** `Corporate` / `Spot` (or custom) → the system looks up the rate in **Daily Rates** (`GL_DAILY_RATES`) for the **conversion date**.
  - **Rate type `User`** → you type the rate yourself.
  - **Inverse rate** = 1/rate, shown for convenience (AUD per USD vs USD per AUD).
- **Tables:** `GL_JE_HEADERS.CURRENCY_CONVERSION_TYPE / _DATE / _RATE`
- **FBDI:** **`USER_CURRENCY_CONVERSION_TYPE`**, **`CURRENCY_CONVERSION_DATE`**, **`CURRENCY_CONVERSION_RATE`**; optionally `ACCOUNTED_DR/CR` ("Converted Debit/Credit Amount").
  - Ledger-currency lines → leave conversion columns blank.
  - `User` type without a rate → **EC01**.
  - Foreign line with neither rate type nor accounted amount → **EC03**.
  - No daily rate exists for that type/date → **EC06**.
  - Ledger/STAT currency line where entered ≠ accounted → **EC12**.

### 5.8 Journal "Show More"
Fields commonly revealed (depending on setup):

| Field | Purpose | FBDI column |
|---|---|---|
| **Reference** (journal reference) | External reference, e.g., legacy document number | **`REFERENCE6`** (Journal Entry Reference) |
| **Reversal Period** | Period in which the reversing journal should be created | **`REFERENCE8`** (Reversal Period) |
| **Reversal Date** | Only for **average daily balance** ledgers | (date-based reversal, ADB only) |
| **Reversal Method** | **Switch Debit or Credit** (default; amount moves to the other column) or **Change Sign** (same column, negative amount) | **`REFERENCE9`** (Reversal Method) |
| Reversal flag | Whether the journal should be reversed | **`REFERENCE7`** (Reverse Journal flag, Y/N) |
| **Reversal Status / Reversal Journal / Originating Journal** | Read-only links between original and reversal | — |
| **Legal Entity** | Needed when journal **sequencing is by legal entity** | **Legal Entity Identifier** column (EM34/EM35 errors if inconsistent with sequencing mode) |
| **Sequence Name / Number** | Document (gapless/audit) sequencing per ledger/category | Generated; manual sequences can't be used with import (**EM18**) |
| **Clearing Company** | Which balancing segment value acts as the clearing company when a journal spans several balancing segment values | **Clearing Company** column |
| **Captured Information / Additional Information** | Descriptive flexfields at journal level | Captured Info DFF columns |

> **Reversal interview point:** For accruals, set *Category = Accrual* with a **Journal Reversal Criteria Set** (Reversal Period = *Next Period*, Automatic Reversal = Yes). Then the **AutoReverse** process reverses December accruals on the first day of January without anyone touching them.

---

<a id="6-journal-lines-region"></a>
## 6. Journal Lines region

Toolbar: **Actions, View, Format**, ➕ add row, duplicate row, ✖ delete row, freeze, **Detach** (full screen), Wrap, and **Columns Hidden: 9**.

### 6.1 Line
- **What:** Line number (1, 2, 3…).
- **Table:** `GL_JE_LINES.JE_LINE_NUM`
- **FBDI:** Line numbers are **assigned by Journal Import**. Oracle Support notes that imported lines **don't necessarily keep your file's row order**. If order matters for review, put a sequence in a reference column (e.g., `REFERENCE21`) or in the line description.

### 6.2 \* Account
- **What:** The account combination (CCID). Type it with delimiters (e.g., `100-2100-61010-010-0010`) or open the **Account pop-up** (section 7).
- **Validations at entry time:**
  1. Each segment value exists, is **enabled**, and is within its **start/end dates**.
  2. Segment value allows **posting** (*Detail posting allowed*; parent/summary values can't be posted to).
  3. **Cross-validation rules (CVRs)** pass, e.g., "Fund 200 Water can only use Cost Centres 5xxx".
  4. **Segment value security**: you're allowed to use those values.
  5. DAS: you have write access to the balancing segment value.
  6. If the combination is new and **dynamic insertion** is allowed, it gets created.
- **Table:** `GL_JE_LINES.CODE_COMBINATION_ID` → `GL_CODE_COMBINATIONS`
- **FBDI:** **`SEGMENT1` … `SEGMENT30`**, in the order the segments are defined in the COA structure (here SEGMENT1 = Fund … SEGMENT5 = Activity). Unused segments stay blank. Errors:
  - **EF01** account inactive for the accounting date
  - **EF02** detail posting not allowed (you used a parent value)
  - **EF03** disabled account
  - **EF04** invalid: check cross-validation rules and segment values
  - **EF05** no account with that combination ID
  - **WF02** suspense account was used instead (when "Post Account Errors to Suspense" = Yes)
- **Security nuance (documented):** when Journal Import **creates a new combination**, cross-validation rules (and segment value security) are enforced. If the combination **already exists**, no check is done.

### 6.3 Entered (AUD): Debit / Credit
- **What:** Amount in the **journal currency**.
- **Rules:** A line has either a debit or a credit (not both). The journal must balance: **total entered Dr = total entered Cr** (and in ledger currency). Negative amounts are allowed (e.g., for Change Sign reversals) but are unusual in manual entry.
- **Balancing behaviour:**
  - Ledger option **"Require manually entered journals balance by currency"** forces UI/workbook journals to balance in each entered currency.
  - **Suspense:** if the ledger **Enable Suspense** option is on, *imported* unbalanced journals are balanced to a suspense account and flagged **WU01**. If it's off → **EU02** (rejected).
  - **By balancing segment:** if lines span Fund 100 and Fund 200, intercompany/intracompany balancing rules generate balancing lines automatically.
- **Table:** `GL_JE_LINES.ENTERED_DR / ENTERED_CR`
- **FBDI:** **`ENTERED_DR`** / **`ENTERED_CR`** ("Entered Debit Amount" / "Entered Credit Amount").

### 6.4 Accounted Debit / Credit (*hidden column*)
- **What:** Amount in **ledger currency** (AUD). Equal to entered for AUD journals.
- **Table:** `GL_JE_LINES.ACCOUNTED_DR / ACCOUNTED_CR`
- **FBDI:** **`ACCOUNTED_DR` / `ACCOUNTED_CR`** ("Converted Debit/Credit Amount"). Supply only when you want to dictate the converted amount (e.g., matching legacy translated values exactly). Otherwise the import calculates it from the rate.

### 6.5 Unit of Measure / Statistical Quantity
- **What:** Non-monetary quantity recorded alongside money, e.g., *kilometres of road resealed*, *tonnes of waste collected*, *FTE*.
- **When it appears:** The UoM is set on **statistical units of measure** defined for **natural account values** (*Manage Statistical Units of Measure*). If the account has a UoM, you can enter a quantity on the monetary line.
- **Why councils love it:** cost-per-unit KPIs (cost per tonne of waste, cost per km of road) straight from the GL.
- **Table:** `GL_JE_LINES.STAT_AMOUNT`
- **FBDI:** **`STAT_AMOUNT`** ("Statistical Amount"). For a **STAT currency** line, the quantity goes in `ENTERED_DR/CR` instead (**EM07**).

### 6.6 Description (line)
- **Table:** `GL_JE_LINES.DESCRIPTION`
- **FBDI:** **`REFERENCE10`** (Journal Entry Line Description).

### 6.7 The 9 hidden columns (View → Columns)
Open *View → Columns* in your instance to confirm. Commonly hidden columns include:
- **Accounted Debit / Accounted Credit** (ledger currency)
- **Reconciliation Reference**: used with GL account reconciliation (ledger option to enable). FBDI: **Reconciliation Reference** column (`JGZZ_RECON_REF`)
- **Journal line DFF** (context + attributes): FBDI: *Context field for Journal Entry Line DFF* (`ATTRIBUTE_CATEGORY`) + `ATTRIBUTE1-20`, plus typed `ATTRIBUTE_DATE1-5` and `ATTRIBUTE_NUMBER1-5`
- **Tax / global DFF** columns (country-specific)
- **Account description**, **Conversion rate** per line, etc.

> **FBDI DFF typing (confirmed in 26D docs):** Journal Lines DFF uses `ATTRIBUTE_DATE1-5` / `ATTRIBUTE_NUMBER1-5`; the Journals Captured Information DFF uses `ATTRIBUTE_DATE6-10` / `ATTRIBUTE_NUMBER6-10`. Both are validated. The "Additional Information" field can only be entered on the Create/Edit Journal pages, not through import.

### 6.8 Total row
Running totals of debits and credits. If they're not equal, *Complete* raises an error (unless suspense rules apply).

---

<a id="7-the-account-pop-up"></a>
## 7. The Account pop-up

Opened from the 🔍 icon next to the Account field.

| Element | What it is | Why / where it comes from |
|---|---|---|
| **Hide Segments** (toggle) | Show/hide the individual segment fields | Usability |
| **Alias** | A **shorthand alias**: a nickname for a full or partial combination, e.g., `ELEC-WASTE` = `100.2100.61010.010.0010` | Setup: *Manage Shorthand Aliases*. Speeds entry and reduces errors. **FBDI doesn't accept aliases**; you must give actual segment values |
| **Fund / Cost Centre / Account / Program / Activity** | One LOV per segment, in COA order | Values come from each segment's **value set**. LOVs are filtered by **segment value security**, enabled flags and dates. **Dependent/related value sets** may filter (e.g., Activity depends on Program) |
| **Search** | Finds **existing combinations** matching the partial values you entered | Queries `GL_CODE_COMBINATIONS` |
| **Reset** | Clears the entries | — |
| **OK** | Validates the combination (enabled, posting allowed, CVRs, security). Creates it if new and dynamic insertion is allowed | Error here = an EF-type error in import |
| **Cancel** | Close without choosing | — |

**Interview-grade detail on the pop-up:**
- **Value set** → defines allowed values for a segment (validation type: *Independent*, *Dependent*, *Table*; format; max length).
- **Value attributes** on each segment value: *Enabled*, *Start/End Date*, *Summary* (parent), *Allow Posting*, *Allow Budgeting*, *Account Type* (natural account only), *Third-Party Control Account*, *Reconciliation flag*, *Financial Category*.
- **Control accounts** (e.g., AP liability, AR receivables) are flagged so **manual journals can't hit them**. Only subledgers can. The 26D docs note **Journal Import is not blocked by control accounts**, an important difference to call out.
- **Account combination attributes** (`GL_CODE_COMBINATIONS`): `ENABLED_FLAG`, `START/END_DATE_ACTIVE`, `DETAIL_POSTING_ALLOWED_FLAG`, `ACCOUNT_TYPE`, `ALTERNATE_CODE_COMBINATION_ID` (an **alternate account** used when a combination is disabled: **WF01/EF06**).

---

<a id="8-projected-balances-panel"></a>
## 8. Projected Balances panel (right side)

- **What:** For the **selected journal line's account**, it shows the **current balance**, the **effect of this journal**, and the **projected balance after posting**.
- **Selectors:** **PTD / QTD / YTD** (period-, quarter-, year-to-date) and **Total vs entered currency**.
- **"No lines selected."**: you haven't selected a line yet.
- **Why it exists:** A sanity check before posting, e.g., "this reclass will make the Grants Received account go negative."
- **Data source:** Balances from the GL balances cube/tables plus the unposted journal amounts.
- **FBDI:** not applicable (UI-only aid). The equivalent check for bulk loads is a **trial balance before/after** reconciliation.

---

<a id="9-journal-lifecycle"></a>
## 9. Journal lifecycle

```
 [Save] ──► Incomplete (draft)
              │
 [Complete] ──► Complete ──► Approval required? ──No──┐
                               │Yes                   │
                               ▼                      │
                       Approval In process            │
                     ┌─────────┴─────────┐            │
                  Rejected            Approved        │
                 (edit/resubmit)          │           │
                                          ▼           ▼
                                Budgetary control? (Check/Reserve funds)
                                          │ Passed/Reserved
                                          ▼
 [Post] / AutoPost ───────────────► Post Journals process
                                          │
                                  Batch Status = Posted
                                  GL_BALANCES + Balances Cube updated
                                          │
                             (optional) Reverse / AutoReverse next period
```

**Key rules to state confidently:**
1. **Posted journals can't be edited or deleted.** You correct them by **reversing** and re-entering.
2. Posting requires an **Open** period (future-enterable only allows entry).
3. **Approval** needs two switches: ledger option *Enable Journal Approval* **and** the source's *Require Journal Approval*. Routing rules are defined in the journal approval workflow (BPM rules, e.g., by ledger, amount, category, balancing segment).
4. **Budgetary control** (public sector): expense lines are checked against control budgets. A *Failed* funds status blocks posting until budget is adjusted or an override is approved.
5. **AutoPost criteria sets** can post by source/category/period on a schedule, which is common for imported journals.

---

<a id="10-worked-example"></a>
## 10. Worked example: same journal, UI vs FBDI

**Scenario:** AU Council has received December 2026 electricity for the Waste Services depot but the invoice will arrive in January. Accrue **AUD 12,500**. Auto-reverse it in January.

### 10.1 In the UI
| Region | Field | Value | Why |
|---|---|---|---|
| Batch | Journal Batch | `DEC-26 Utility Accruals` | Findable |
| Batch | Description | `December 2026 utilities accrued, invoices pending` | Approver context |
| Batch | Balance Type | Actual | Real expense |
| Batch | Accounting Period | Dec-26 | Expense belongs to December (accrual principle / matching) |
| Journal | Journal | `Electricity accrual – Waste depot` | |
| Journal | Ledger | AU Council Primary Ledger | |
| Journal | Accounting Date | 31/12/2026 | Last day of period |
| Journal | Category | Accrual | Triggers reversal rules |
| Journal | Currency | AUD | Rate 1 |
| Journal → Show More | Reversal Period | Jan-27 | Reverse next month |
| Line 1 | Account | `100.2100.61010.020.0010` | Dr Electricity expense (General Fund, Waste Services) |
| Line 1 | Debit | 12,500.00 | |
| Line 2 | Account | `100.0000.21500.000.0000` | Cr Accrued Expenses (liability) |
| Line 2 | Credit | 12,500.00 | |

Then **Complete** → approval → funds reservation → **Post**.

### 10.2 The same journal as FBDI rows (only populated columns shown)

| Column (template label) | Interface column | Row 1 | Row 2 |
|---|---|---|---|
| Status Code | STATUS | NEW | NEW |
| Ledger ID | LEDGER_ID | 300000046975971 *(example)* | same |
| Effective Date of Transaction | ACCOUNTING_DATE | 2026/12/31 | 2026/12/31 |
| Journal Source | USER_JE_SOURCE_NAME | Legacy Conversion *(custom)* | same |
| Journal Category | USER_JE_CATEGORY_NAME | Accrual | Accrual |
| Currency Code | CURRENCY_CODE | AUD | AUD |
| Journal Entry Creation Date | DATE_CREATED | 2026/12/31 | 2026/12/31 |
| Actual Flag | ACTUAL_FLAG | A | A |
| Segment1 (Fund) | SEGMENT1 | 100 | 100 |
| Segment2 (Cost Centre) | SEGMENT2 | 2100 | 0000 |
| Segment3 (Account) | SEGMENT3 | 61010 | 21500 |
| Segment4 (Program) | SEGMENT4 | 020 | 000 |
| Segment5 (Activity) | SEGMENT5 | 0010 | 0000 |
| Entered Debit Amount | ENTERED_DR | 12500 | |
| Entered Credit Amount | ENTERED_CR | | 12500 |
| REFERENCE1 (Batch Name) | REFERENCE1 | DEC-26 Utility Accruals | same |
| REFERENCE2 (Batch Description) | REFERENCE2 | December 2026 utilities accrued | same |
| REFERENCE4 (Journal Entry Name) | REFERENCE4 | Electricity accrual – Waste depot | same |
| REFERENCE5 (Journal Entry Description) | REFERENCE5 | Accrual pending invoice | same |
| REFERENCE6 (Journal Entry Reference) | REFERENCE6 | ACC-2026-12-001 | same |
| REFERENCE7 (Reversal flag) | REFERENCE7 | Y | Y |
| REFERENCE8 (Reversal Period) | REFERENCE8 | Jan-27 | Jan-27 |
| REFERENCE9 (Reversal Method) | REFERENCE9 | N *(switch Dr/Cr; check tooltip for Y/N meaning)* | N |
| REFERENCE10 (Line Description) | REFERENCE10 | Dec electricity – Waste depot | Accrued expense – electricity |
| Interface Group Identifier | GROUP_ID | 20261231 | 20261231 |

> **Note what's missing vs the UI:** no Approval/Funds/Batch Status (outputs), no Attachments (not supported), no Alias (must be real segments), no Projected Balances (UI aid). Source is **not** "Manual".

---

<a id="11-fbdi-deep-dive-the-template"></a>
## 11. FBDI deep dive: the template

### 11.1 Where to get it
*File-Based Data Import for Financials* guide (26D) → **General Ledger** chapter → **Journal Import** → *File Links* → **`JournalImportTemplate.xlsm`**. Always download the template **from the same release as your pod**. Column layouts change between releases, and an old template is a classic cause of misaligned CSVs.

### 11.2 Structure
- **Instructions and CSV Generation** tab: guidance + **Generate CSV File** button (macro). It creates a **.zip** containing the CSV.
- **GL_INTERFACE** tab: one row = one journal line.
- **Rules (from Oracle's docs):** don't change the column order; you may hide or skip unused columns but **don't delete them**. Read the **tooltip on each column header**. It's the most precise, release-specific spec.
- Columns marked with **\*** are required.

### 11.3 Column map: template → interface column → UI field

| # | Template label | GL_INTERFACE column | UI equivalent | Notes |
|---|---|---|---|---|
| 1 | \*Status Code | STATUS | — | Always `NEW`. After a failed import this holds the **error code** |
| 2 | \*Ledger ID | LEDGER_ID | Ledger | Numeric ID, not the name |
| 3 | \*Effective Date of Transaction | ACCOUNTING_DATE | Accounting Date | `YYYY/MM/DD` |
| 4 | \*Journal Source | USER_JE_SOURCE_NAME | Source | Name, or key if *Import Using Key* |
| 5 | \*Journal Category | USER_JE_CATEGORY_NAME | Category | Name, or key |
| 6 | \*Currency Code | CURRENCY_CODE | Currency | `STAT` for statistical |
| 7 | \*Journal Entry Creation Date | DATE_CREATED | — | `YYYY/MM/DD` |
| 8 | \*Actual Flag | ACTUAL_FLAG | Balance Type | `A` / `E` |
| 9–38 | Segment1 … Segment30 | SEGMENT1–30 | Account pop-up segments | In COA order |
| 39 | Entered Debit Amount | ENTERED_DR | Entered Debit | |
| 40 | Entered Credit Amount | ENTERED_CR | Entered Credit | |
| 41 | Converted Debit Amount | ACCOUNTED_DR | Accounted Debit (hidden) | Optional |
| 42 | Converted Credit Amount | ACCOUNTED_CR | Accounted Credit (hidden) | Optional |
| 43 | REFERENCE1 (Batch Name) | REFERENCE1 | Journal Batch | |
| 44 | REFERENCE2 (Batch Description) | REFERENCE2 | Batch Description | |
| 45 | REFERENCE3 | REFERENCE3 | — | Not used / leave blank |
| 46 | REFERENCE4 (Journal Entry Name) | REFERENCE4 | Journal | |
| 47 | REFERENCE5 (Journal Entry Description) | REFERENCE5 | Journal Description | |
| 48 | REFERENCE6 (Journal Entry Reference) | REFERENCE6 | Journal → Reference | |
| 49 | REFERENCE7 (Reversal flag) | REFERENCE7 | Reversal settings | Y/N |
| 50 | REFERENCE8 (Reversal Period) | REFERENCE8 | Reversal Period | |
| 51 | REFERENCE9 (Reversal Method) | REFERENCE9 | Reversal Method | Switch Dr/Cr vs Change Sign |
| 52 | REFERENCE10 (Line Description) | REFERENCE10 | Line Description | |
| 53–62 | Reference column 1–10 | REFERENCE21–30 | Line reference columns | Map to `GL_JE_LINES.REFERENCE_1–10`: great for legacy keys |
| 63 | Statistical Amount | STAT_AMOUNT | Statistical Quantity | |
| 64 | Currency Conversion Type | USER_CURRENCY_CONVERSION_TYPE | Conversion Rate Type | |
| 65 | Currency Conversion Date | CURRENCY_CONVERSION_DATE | Conversion Date | |
| 66 | Currency Conversion Rate | CURRENCY_CONVERSION_RATE | Conversion Rate | Required with `User` type |
| 67 | Interface Group Identifier | GROUP_ID | — | Lets you import one subset at a time |
| 68 | Context field for Journal Entry Line DFF | ATTRIBUTE_CATEGORY | Line DFF context | |
| 69–88 | ATTRIBUTE1–20 | ATTRIBUTE1–20 | Line DFF segments | |
| 89 | Context field for Captured Information DFF | ATTRIBUTE_CATEGORY3 | Journal captured info | |
| … | Average Journal Flag | AVERAGE_JOURNAL_FLAG | — | ADB consolidation ledgers only (EM24/EM25) |
| … | Clearing Company | (clearing company) | Clearing Company | |
| … | Ledger Name | LEDGER_NAME | Ledger | |
| … | Encumbrance Type ID | ENCUMBRANCE_TYPE_ID | — | Required when `E` |
| … | Reconciliation Reference | JGZZ_RECON_REF | Reconciliation Reference | |
| … | Period Name | PERIOD_NAME | Accounting Period | Adjusting periods |
| … | Typed DFF columns, Global DFF, Captured Info DFF attributes, Legal Entity Identifier, etc. | various | Show More / DFFs | Check 26D tooltips |

> ⚠️ **Honesty note:** The exact **positions after column ~67** have shifted across releases as Oracle added columns. Rows 1–67 have been stable for years. For anything after that, **read the 26D template header tooltips** rather than memorising positions. In an interview, say exactly that. It shows you know templates evolve.

### 11.4 Formatting rules that break loads
- Dates: **`YYYY/MM/DD`**. Excel loves converting them, so format the cells as **Text**.
- Amounts: no thousands separators in the CSV, `.` as the decimal.
- Leading zeros in segments (`020`, `0010`) get **stripped by Excel** unless the cells are Text. Then you get an EF04 invalid account.
- Don't put commas in descriptions without letting the macro quote them. Always use **Generate CSV File** rather than "Save As CSV".
- One file can hold **many batches/journals/ledgers** (same DAS). Grouping is driven by the columns (section 13).

---

<a id="12-fbdi-end-to-end-process"></a>
## 12. FBDI end-to-end process

### Step 1: Prepare data
Fill the GL_INTERFACE tab → **Generate CSV File** → save the `.zip`.

### Step 2: Load to the interface table
*Navigator → Tools → Scheduled Processes → Schedule New Process →* **Load Interface File for Import**
- **Import Process:** `Import Journals`
- **Data File:** the zip (uploaded here, or picked from UCM if already in `fin/generalLedger/import`)

What it does: transfers the file to UCM if needed and runs **SQL\*Loader** into `GL_INTERFACE` with `STATUS = NEW`. Child processes: *Transfer File* and *Load File to Interface*. If this step fails, it's a **file/format** problem (wrong number of columns, bad date format, bad characters). Data hasn't been validated yet.

### Step 3: Import into GL
*Journals work area → Tasks → **Import Journals*** (or schedule it from Scheduled Processes). Parameters:

| Parameter | Meaning | Recommendation |
|---|---|---|
| **Data Access Set** | Security context | One with write access to the target ledgers |
| **Source** | Which `USER_JE_SOURCE_NAME` rows to pick up | Must match the file exactly |
| **Ledger** | Which ledger's rows to import | Or all ledgers in the DAS |
| **Group ID** | Which `GROUP_ID` rows to import | Always use a Group ID so parallel loads don't collide |
| **Post Account Errors to Suspense** | **Yes:** lines with invalid accounts go to the ledger's suspense account (WF02) and the journal is still created. **No:** the whole source/group fails | **No** for conversions (fix data properly); Yes only by agreement with finance |
| **Create Summary Journals** | **Yes:** lines with the same account (and other grouping attributes) are **summarised** into one line, so line detail/descriptions are lost. **No:** one GL line per interface row | Usually **No** (auditability). Yes for very high-volume feeds |
| **Import Descriptive Flexfields** | **No** / **Yes with validation** (journal created only if DFFs valid) / **Yes without validation** | Yes with validation if you load DFFs |

Output: the **Journal Import Execution Report** (counts, batches created, errors by code). Successful rows leave `GL_INTERFACE` (history kept in `GL_INTERFACE_HISTORY`). Failed rows stay, with error codes.

### Step 4: Fix errors (if any)
Per the 26D documentation:
- **Correct:** Journals work area → **Correct Import Errors** → download the corrections workbook (ADFdi) → search by **Source and Group ID** → fix → **Upload**. If you chose to save back to the interface, rerun **Import Journals**.
- **Delete:** Journals work area → **Delete Import Data**, giving the **Import Journals process ID**.
- **Purge before import** (rows still `NEW`): run **Purge Interface Tables** with *Purge Process Intent = File-based data import*, *Import Process = Import Journals*, and **Load Request ID = the Load Interface File for Import process ID**.
- Oracle also auto-purges FBDI interface data **older than 30 days**.

### Step 5: Post
Manually (Manage Journals → Post) or via **AutoPost**. Approval and funds checks apply as configured.

### Step 6: Reconcile
- Count/amount control: file totals vs **Journal Import Execution Report** vs **Trial Balance**.
- Query `GL_JE_LINES` by `REFERENCE_1` (your legacy key in REFERENCE21) to prove every source row landed.

### Automation (integration, not manual)
The same chain is automated through the **ERP Integration Service** (SOAP `ErpIntegrationService` / REST `erpintegrations`), operation **`importBulkData`**: it uploads the zip to UCM, runs *Load Interface File for Import* and *Import Journals*, and can send a **callback** when done. Status is checked with `getESSJobStatus`, and logs are pulled with `downloadESSJobExecutionDetails`. Oracle Integration (OIC) ERP adapter uses this underneath. *(This is the main topic of the OIC part of your training.)*

---

<a id="13-how-rows-become-batches-and-journals"></a>
## 13. How rows become batches and journals

This is the question that separates people who've *used* FBDI from people who've *debugged* it.

**Selection:** Import Journals picks rows with `STATUS = NEW` for the chosen **Source + Ledger + Group ID**.

**Grouping into batches:** rows sharing the same **REFERENCE1** (batch name), within the same ledger/period/balance type for the run, go into the same batch. If REFERENCE1 is blank, all rows for the source/group/balance type land in one system-named batch (`<Source> <Actual flag> <Group ID> <Process ID> <BC indicator>`).

**Grouping into journals:** within a batch, a **new journal** starts whenever any journal-level attribute changes. In practice that means ledger, **period/accounting date**, **category**, **currency**, conversion type/date/rate, encumbrance type, and **REFERENCE4** (journal name).

**Consequences you should be able to explain:**
1. Two rows with the same REFERENCE4 but **different categories** → two journals (name made unique).
2. If the debit row says `AUD` and the credit row says `USD`, you get **two unbalanced journals**, which fail with EU02 (or go to suspense with WU01).
3. Rows with different **accounting dates** in the same period can be split into separate journals for non-ADB ledgers too, so keep one date per journal.
4. **Balancing is checked per journal**, not per file. A perfectly balanced file can still fail if the grouping splits debits and credits apart.

---

<a id="14-journal-import-error-codes-26d"></a>
## 14. Journal Import error codes (26D)

They appear in the log on the Scheduled Processes page and in the `STATUS` column of failed rows. The most common ones, in plain words:

| Code | Meaning (paraphrased) | Typical fix |
|---|---|---|
| **EP01** | Accounting date isn't in an open/future-enterable period | Open the period or fix the date format |
| **EP02** | Ledger has no open/future-enterable period | Open periods |
| **EP04** | Date isn't a business day (ADB ledgers) | Use a business day |
| **WU01** | Unbalanced, but suspense allowed: posted to suspense | Investigate the imbalance |
| **EU02** | Unbalanced and suspense not allowed | Fix amounts / grouping |
| **EU03** | Unbalanced encumbrance journal, no Reserve for Encumbrance account | Define it |
| **EF01** | Account inactive for that date | Check combination dates |
| **EF02** | Detail posting not allowed (parent value used) | Use a child/detail value |
| **EF03** | Disabled account | Enable or remap |
| **EF04** | Invalid account: CVR or segment value problem | Check CVRs, leading zeros, value enabled |
| **EF05** | No account with that CCID | Use segments, not IDs |
| **WF01 / WF02** | Alternate / suspense account used | Review |
| **EC01** | `User` rate type without a rate | Supply rate |
| **EC03** | Foreign line without rate type or accounted amount | Supply one |
| **EC06** | No daily rate for currency/type/date | Load daily rates |
| **EC08** | Invalid currency | Fix code / enable currency |
| **EC12** | Ledger/STAT line: entered ≠ accounted | Make equal or blank accounted |
| **EE01/EE02** | Encumbrance type missing/invalid | Fix |
| **ER01/ER02** | Reversal period missing/invalid | Fix REFERENCE8 |
| **ED01/ED02** | Invalid journal line / captured info DFF | Fix context/values |
| **EM01** | Invalid category | Fix name or key |
| **EM18** | Manual document sequences can't be used with import | Use automatic sequencing |
| **EM29** | No access to ledger/account combination | DAS / security |
| **EM30** | Primary balancing segment value not valid for this ledger | Assign BSV to ledger/LE |
| **EM32** | Balancing segment value not valid for the legal entity | BSV–LE assignment |
| **EM34 / EM35** | Legal entity identifier required / must be blank depending on sequencing mode | Align with ledger sequencing setup |

Mnemonic: **P**eriod, **U**nbalanced, **F**lexfield (account), **C**urrency, **E**ncumbrance, **R**eversal, **D**FF, **M**iscellaneous, **G** (US Federal). `E` = error, `W` = warning.

---

<a id="15-setups-behind-the-screen"></a>
## 15. Setups behind the screen: checklist

Every field on the page is controlled by a setup. Be ready to name the task.

| UI behaviour | Setup task (Setup and Maintenance → Financials → General Ledger / Enterprise Structures) |
|---|---|
| Ledger, currency, calendar, COA | *Manage Primary Ledgers*, *Specify Ledger Options*, *Manage Accounting Calendars*, *Manage Chart of Accounts Structures / Structure Instances / Value Sets / Values* |
| Data access | *Manage Data Access Sets*, *Manage Data Access for Users* |
| Periods open | *Manage Accounting Periods* (Open/Close) |
| Source behaviour (approval, freeze, import using key, import references) | **Manage Journal Sources** |
| Category behaviour (exclude from manual entry) | **Manage Journal Categories** |
| Approval | Ledger option *Enable Journal Approval* + source flag + approval rules |
| Suspense | Ledger option *Enable Suspense* + *Manage Suspense Accounts* (by source/category) |
| Balancing by currency | Ledger option *Require manually entered journals balance by currency* |
| Intercompany/intracompany balancing | *Manage Intercompany Balancing Rules*, clearing company options |
| Reversals | **Manage Journal Reversal Criteria Sets** (assigned to the ledger) + *AutoReverse* |
| Auto posting | *Manage AutoPost Criteria Sets* |
| Account validation | *Manage Cross-Validation Rules*, segment value security, *Manage Shorthand Aliases* |
| Rates | *Manage Conversion Rate Types*, *Manage Daily Rates* |
| Statistical UoM | *Manage Statistical Units of Measure* |
| Sequencing | Ledger sequencing options + document sequences/assignments |
| Budgetary control (council) | *Manage Budgetary Control* / control budgets |
| Reconciliation reference | Ledger option *Enable Reconciliation* |

**Manage Journal Sources flags, explained:**
- **Require Journal Approval:** journals from this source go through approval (if the ledger has it enabled).
- **Freeze Journals:** imported journals from this source **can't be edited** in the UI (protects subledger integrity). There's a *partial* option that allows only import corrections.
- **Import Using Key:** the import matches on the **source key** (language-independent) rather than the translated name. Oracle recommends enabling it for import sources.
- **Import Journal References:** keep detail references in `GL_IMPORT_REFERENCES` (drill-back/audit), mostly for subledger sources.
- **Effective date rule** (for ADB ledgers: Roll Date / Leave Alone / Fail) handles non-business dates.

> **Design recommendation for FBDI interfaces:** create a **dedicated custom source per interface** (e.g., `Legacy Conversion`, `Fleet System`). Then you can control approval, freeze and AutoPost per interface, report on it, and safely re-run imports by Source + Group ID.

---

<a id="16-tables-and-sql"></a>
## 16. Tables and SQL

| Table | What's in it | Key columns |
|---|---|---|
| `GL_LEDGERS` | Ledger definitions | LEDGER_ID, NAME, CURRENCY_CODE, CHART_OF_ACCOUNTS_ID, PERIOD_SET_NAME |
| `GL_PERIOD_STATUSES` | Period status per ledger/application | LEDGER_ID, PERIOD_NAME, CLOSING_STATUS (O/C/F/N/P), START_DATE, END_DATE |
| `GL_CODE_COMBINATIONS` | Account combinations | CODE_COMBINATION_ID, SEGMENT1–30, ENABLED_FLAG, DETAIL_POSTING_ALLOWED_FLAG, ACCOUNT_TYPE |
| `GL_JE_SOURCES_B / _TL` | Journal sources | JE_SOURCE_NAME, JE_SOURCE_KEY, JOURNAL_APPROVAL_FLAG, IMPORT_USING_KEY_FLAG, JOURNAL_REFERENCE_FLAG |
| `GL_JE_CATEGORIES` | Journal categories | JE_CATEGORY_NAME, USER_JE_CATEGORY_NAME |
| `GL_INTERFACE` | Import staging | STATUS, LEDGER_ID, ACCOUNTING_DATE, USER_JE_SOURCE_NAME, SEGMENT1–30, ENTERED_DR/CR, REFERENCE1–30, GROUP_ID, REQUEST_ID |
| `GL_INTERFACE_HISTORY` | Rows successfully imported (history only) | STATUS, DATE_CREATED_IN_GL… |
| `GL_JE_BATCHES` | Batch | JE_BATCH_ID, NAME, STATUS, ACTUAL_FLAG, DEFAULT_PERIOD_NAME, APPROVAL_STATUS_CODE |
| `GL_JE_HEADERS` | Journal | JE_HEADER_ID, JE_BATCH_ID, LEDGER_ID, JE_SOURCE, JE_CATEGORY, PERIOD_NAME, CURRENCY_CODE, STATUS, ACCRUAL_REV_* |
| `GL_JE_LINES` | Line | JE_HEADER_ID, JE_LINE_NUM, CODE_COMBINATION_ID, ENTERED_DR/CR, ACCOUNTED_DR/CR, DESCRIPTION, REFERENCE_1–10, STAT_AMOUNT |
| `GL_IMPORT_REFERENCES` | Link GL lines → subledger/import references | JE_HEADER_ID, JE_LINE_NUM, GL_SL_LINK_ID… |
| `GL_BALANCES` | Posted balances | LEDGER_ID, CODE_COMBINATION_ID, PERIOD_NAME, CURRENCY_CODE, ACTUAL_FLAG, PERIOD_NET_DR/CR, BEGIN_BALANCE_DR/CR |
| `GL_DAILY_RATES` | Exchange rates | FROM/TO_CURRENCY, CONVERSION_DATE, CONVERSION_TYPE, CONVERSION_RATE |

**Useful BI Publisher / OTBI-style queries** (run via a BIP data model; there's no direct DB access in SaaS):

```sql
-- 1. What's stuck in the interface and why
SELECT status, user_je_source_name, group_id, COUNT(*) rows_cnt,
       SUM(NVL(entered_dr,0)) dr, SUM(NVL(entered_cr,0)) cr
FROM   gl_interface
GROUP  BY status, user_je_source_name, group_id
ORDER  BY 1;

-- 2. Journals created by a given import source/batch name pattern
SELECT b.name batch_name, h.name journal_name, h.je_category, h.period_name,
       h.status, l.je_line_num,
       cc.segment1||'.'||cc.segment2||'.'||cc.segment3||'.'||cc.segment4||'.'||cc.segment5 account,
       l.entered_dr, l.entered_cr, l.description, l.reference_1 legacy_key
FROM   gl_je_batches b
JOIN   gl_je_headers h ON h.je_batch_id = b.je_batch_id
JOIN   gl_je_lines   l ON l.je_header_id = h.je_header_id
JOIN   gl_code_combinations cc ON cc.code_combination_id = l.code_combination_id
WHERE  h.je_source = :p_source_key
AND    b.name LIKE 'DEC-26 Utility Accruals%';

-- 3. Is the period open?
SELECT period_name, closing_status
FROM   gl_period_statuses
WHERE  ledger_id = :p_ledger_id
AND    application_id = 101          -- 101 = General Ledger
AND    period_name = 'Dec-26';
```

---

<a id="17-interview-questions"></a>
## 17. Interview questions with model answers

**Concepts**

1. **What's the difference between a journal batch and a journal?**
   A batch is the control unit: one period and balance type, approved/funds-checked/posted together. A journal is a balanced entry for one ledger, currency and category. One batch can contain journals for several ledgers in the same data access set and several currencies.

2. **Why is Ledger at journal level but Period at batch level?**
   Posting processes a batch for one period. Ledgers in the same DAS share the calendar, so the period is valid for all of them, which lets a batch span ledgers.

3. **What's a Data Access Set and why must its ledgers share a COA and calendar?**
   It secures ledgers/balancing segment values for users and processes. Shared COA and calendar let one page, one batch and one import parameter work across those ledgers consistently.

4. **Source vs Category?**
   Source = originating system; controls approval, freeze, import-by-key, references. Category = business purpose; controls reversal defaults, sequencing, suspense/AutoPost criteria.

5. **What are the period statuses and what can you do in each?**
   Never Opened, Future Enterable (enter not post), Open (enter + post), Closed (reopenable), Permanently Closed.

6. **How do you correct a posted journal?**
   You can't edit it. Reverse it (Switch Dr/Cr or Change Sign) and enter a corrected journal.

7. **What is the primary balancing segment and why does it matter?**
   Every journal must balance per BSV value; it's mapped to legal entities, used for intercompany balancing and DAS security. In this council it's Fund, so each fund self-balances.

**FBDI mechanics**

8. **Walk me through a GL FBDI load end to end.**
   Template → Generate CSV (zip) → Load Interface File for Import (Import Journals) → GL_INTERFACE status NEW → Import Journals (DAS, Source, Ledger, Group ID, suspense, summary, DFF) → execution report → fix via Correct Import Errors or Delete Import Data → Post (manual/AutoPost) → reconcile to trial balance.

9. **Load Interface File for Import succeeded but no journals exist. Why?**
   It only loads the interface table. Import Journals wasn't run, ran with the wrong Source/Group ID/Ledger, or ran and errored. Check GL_INTERFACE.STATUS.

10. **Load Interface File for Import itself failed. Where do you look?**
    The child "Load File to Interface" log (SQL*Loader): wrong template version, column count, date formats, special characters, file not a zip from the macro.

11. **What is GROUP_ID for?**
    It partitions interface data so one import picks only that set. That's essential when several loads or interfaces use the same source concurrently, and for targeted re-runs/purges.

12. **Post Account Errors to Suspense: Yes or No for a data conversion?**
    No. You want failures surfaced and fixed, not parked in suspense where they need cleanup. Yes only if finance agrees and suspense is reconciled.

13. **What does Create Summary Journals do and what's the trade-off?**
    It aggregates lines with the same account and attributes into one line. Fewer lines and faster posting, but you lose line-level descriptions and references.

14. **How are batch and journal names derived if REFERENCE1/REFERENCE4 are blank?**
    Batch: Source + Balance Type + Group ID + process ID + budgetary-control indicator. Journal: from Category (plus currency/conversion where relevant). Even when supplied, the system appends identifiers to keep them unique.

15. **My balanced file produced EU02. How?**
    Grouping split it: a journal-level attribute (category, currency, date, REFERENCE4, conversion) differed between debit and credit rows, so each journal is unbalanced.

16. **Foreign currency line: what do you need?**
    Currency code + conversion type + date; a rate if type is User (EC01); or accounted amounts. Missing daily rate → EC06.

17. **Does Journal Import enforce cross-validation rules?**
    Only when it creates a new combination; existing combinations aren't rechecked. Control accounts don't block import.

18. **Can you load attachments, aliases, or the "Additional Information" field through Journal Import?**
    No. Aliases must become real segment values; attachments and Additional Information are UI-only.

19. **How do you make imported journals auto-reverse next month?**
    REFERENCE7 = Y and REFERENCE8 = reversal period (REFERENCE9 for method), or rely on the category's Journal Reversal Criteria Set + AutoReverse.

20. **How do you stop users editing imported journals?**
    Freeze Journals on the custom journal source.

21. **Why use "Import Using Key"?**
    Source/category names are translatable; the key is language-independent, so integrations don't break in multilingual or renamed environments.

22. **How do you trace a GL line back to the legacy record?**
    Put the legacy key in REFERENCE21–30 (→ GL_JE_LINES.REFERENCE_1–10) and/or REFERENCE6/REFERENCE10; report on it via BIP/OTBI.

23. **Interface rows are NEW but you need to remove them without importing. How?**
    Purge Interface Tables with File-based data import intent, Import Journals process, and the Load Interface File for Import request ID.

24. **How would you automate this daily from an external system?**
    ERP Integration Service `importBulkData` (SOAP/REST) or the OIC ERP Cloud adapter: upload zip to UCM fin/generalLedger/import, chain Load + Import Journals, callback on completion, then pull logs/status and optionally run posting/AutoPost.

25. **Approval is required on imported journals but not on manual ones (or vice versa). Why?**
    Approval is driven per source (Require Journal Approval) on top of the ledger-level switch.

26. **What happens to budgetary control on imported journals in a council ledger?**
    Journals for sources/categories under budgetary control get funds checked/reserved before/at posting. Failures block posting until budget or override.

27. **Imported line order is different from my file. Bug?**
    No. Oracle doesn't guarantee line order. Carry a sequence in a reference column if order matters.

28. **Where do successfully imported rows go?**
    They're removed from GL_INTERFACE; a copy goes to GL_INTERFACE_HISTORY. The journals sit in GL_JE_BATCHES/HEADERS/LINES.

29. **What's the difference between the journal workbook (ADFdi) and FBDI?**
    The workbook is interactive and user-facing: live LOVs and validation, and it can submit import/posting directly. FBDI is a file-based bulk/batch load, good for migrations and integrations, with no LOVs and validation at import time. Both end in GL_INTERFACE + Import Journals.

30. **How do you reconcile a conversion load?**
    Control totals: source extract → template totals → execution report → trial balance by account/period. Plus row-level match via legacy keys in reference columns.

---

<a id="18-gotchas"></a>
## 18. Gotchas from real projects

1. **Old template version:** columns shift silently. Always download from your release's FBDI guide.
2. **Excel eats leading zeros and dates.** Format as text before pasting.
3. **"Save As CSV" instead of the macro:** wrong column count/quoting.
4. **Wrong Source spelling/case** in the file vs the Import Journals parameter → nothing gets picked up.
5. **No GROUP_ID**: two people's loads get imported together, or a re-run picks up someone else's rows.
6. **Period not open** in a fresh environment → EP01 on everything.
7. **Parent values used** in conversion mapping → EF02.
8. **Leaving accounted amounts populated** on AUD lines with mismatched values → EC12.
9. **Suspense switched on in test** hides real data problems.
10. **Freeze not set** on the conversion source → users "fix" converted journals and break reconciliation.
11. **Approval required on the conversion source** → hundreds of approval notifications. Use a dedicated source without approval for migration (with sign-off).
12. **Huge single journals:** split by REFERENCE4/category for performance and readability.

---

<a id="19-revision-sheet"></a>
## 19. One-page revision sheet

```
UI FIELD                  → FBDI / GL_INTERFACE           → BASE TABLE
Journal Batch             → REFERENCE1                    → GL_JE_BATCHES.NAME
Batch Description         → REFERENCE2                    → GL_JE_BATCHES.DESCRIPTION
Balance Type              → ACTUAL_FLAG (A/E)             → GL_JE_BATCHES.ACTUAL_FLAG
Accounting Period         → derived from ACCOUNTING_DATE / PERIOD_NAME → GL_JE_HEADERS.PERIOD_NAME
Attachments               → (not supported)
Source (Manual)           → USER_JE_SOURCE_NAME           → GL_JE_HEADERS.JE_SOURCE
Journal                   → REFERENCE4                    → GL_JE_HEADERS.NAME
Journal Description       → REFERENCE5                    → GL_JE_HEADERS.DESCRIPTION
Journal Reference         → REFERENCE6                    → GL_JE_HEADERS (external reference)
Reverse? / Period / Method→ REFERENCE7 / 8 / 9            → GL_JE_HEADERS.ACCRUAL_REV_*
Ledger                    → LEDGER_ID (/LEDGER_NAME)      → GL_JE_HEADERS.LEDGER_ID
Accounting Date           → ACCOUNTING_DATE (YYYY/MM/DD)  → GL_JE_HEADERS.DEFAULT_EFFECTIVE_DATE
Category                  → USER_JE_CATEGORY_NAME         → GL_JE_HEADERS.JE_CATEGORY
Currency                  → CURRENCY_CODE                 → GL_JE_HEADERS.CURRENCY_CODE
Conv. Type/Date/Rate      → USER_CURRENCY_CONVERSION_TYPE / CURRENCY_CONVERSION_DATE / _RATE
Account (segments)        → SEGMENT1..SEGMENT30           → GL_JE_LINES.CODE_COMBINATION_ID
Entered Dr / Cr           → ENTERED_DR / ENTERED_CR       → GL_JE_LINES.ENTERED_DR/CR
Accounted Dr / Cr         → ACCOUNTED_DR / ACCOUNTED_CR   → GL_JE_LINES.ACCOUNTED_DR/CR
Statistical Quantity      → STAT_AMOUNT                   → GL_JE_LINES.STAT_AMOUNT
Line Description          → REFERENCE10                   → GL_JE_LINES.DESCRIPTION
Line references           → REFERENCE21..30               → GL_JE_LINES.REFERENCE_1..10
Line DFF                  → ATTRIBUTE_CATEGORY, ATTRIBUTE1..20, ATTRIBUTE_DATE1-5, ATTRIBUTE_NUMBER1-5
Reconciliation Ref        → JGZZ_RECON_REF                → GL_JE_LINES.JGZZ_RECON_REF
(no UI field)             → STATUS = NEW, DATE_CREATED, GROUP_ID

PROCESS:  Generate CSV → Load Interface File for Import → Import Journals → (Correct Import Errors |
          Delete Import Data) → Post Journals / AutoPost → Reconcile
OUTPUTS (never loaded): Approval Status, Funds Status, Batch Status, Completion Status
```

---

### Sources (Oracle documentation consulted for this guide)
- *How Journal Import Data Is Processed* (Using General Ledger, 26D): template rules, DFF typed columns, correction/deletion/purge steps
- *How Journals Are Imported* (26D): purpose, prerequisites, future-enterable vs open, CVR/control-account behaviour
- *Error Codes for Journal Import* (26D): full error code list
- *How Names for Batches and Journals Are Derived* (24D): default naming rules
- *Journal Reversals* (24B–24D): reversal period, date (ADB only), method
- *How You Create Journals in Workbooks* (26A): balance-by-currency ledger option, workbook submission options
- *Load Data into Tables* (File-Based Data Import for Financials): 30-day automatic purge
- Table references: GL_INTERFACE, GL_INTERFACE_HISTORY, GL_JE_SOURCES_B (Tables and Views for Financials)

