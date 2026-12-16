# Hands-On Challenge: AP Invoice Spend Summary (OIC + Fusion REST + ATP)

> **Integration name:** `AESH AP INV SPEND ATP`
> **Pattern you are practising:** Fusion REST (paginated parent + child) → stage in ATP → aggregate with SQL → return through the REST trigger
> **Level:** same pattern as the AR integration you learned, plus a few twists that make you think instead of copy.

---

## How to use this file

| Part | What you do | Look at the answers? |
|---|---|---|
| **Part 1: Case study** | Read the requirement carefully | n/a |
| **Part 2: Your design worksheet** | Write down every component you'll drop on the canvas, in order, and answer the design questions | **No.** Do this on your own first |
| **Part 3: Answer key** | Compare your sequence with the reference one | Only after Part 2 is done |
| **Part 4: Build guide** | Step-by-step settings, mappings, expressions, SQL | Use while building, or to check when stuck |
| **Part 5: Testing** | Run the test cases and verify in ATP | Yes |
| **Part 6: Troubleshooting** | Common errors and fixes | When something breaks |
| **Part 7: Stretch goals** | Extra credit once the core works | Optional |

---

# Part 1: Case Study

### Business context

The Payables team at your client receives hundreds of supplier invoices every month. The **AP Manager** wants a small API that the finance dashboard can call to answer:

> *"For supplier X, between invoice date A and invoice date B, how much have we been invoiced at each supplier site, split by line type (Item, Freight, Tax, Miscellaneous…), and how many invoices does that cover?"*

Fusion's Payables `invoices` REST API gives invoice **headers** and their **lines** (as a child resource) but does no joins, sums or grouping. Your job is to build an OIC integration that pulls the data, stages it in ATP, and lets SQL do the aggregation.

### API contract (what the caller sees)

**Request**
```
GET /ap/invoice?supplierName=Lee Supplies&invoiceDateFrom=2024-01-01&invoiceDateTo=2024-12-31
```

**Response**
```json
{
  "supplier": "Lee Supplies",
  "invoiceDateFrom": "2024-01-01",
  "invoiceDateTo": "2024-12-31",
  "summary": [
    { "supplierSite": "LEE NEW YORK", "lineType": "Item",    "invoiceCount": 4, "totalAmount": 15230.75 },
    { "supplierSite": "LEE NEW YORK", "lineType": "Freight", "invoiceCount": 2, "totalAmount": 310.5 },
    { "supplierSite": "LEE BOSTON",   "lineType": "Item",    "invoiceCount": 1, "totalAmount": 980.25 }
  ]
}
```

### Requirements

| # | Requirement |
|---|---|
| R1 | Synchronous REST trigger, `GET`, three query params: `supplierName`, `invoiceDateFrom`, `invoiceDateTo` (format `YYYY-MM-DD`). |
| R2 | Read invoice headers from the Fusion Payables `invoices` resource, filtered by **supplier name** and **invoice date range**. Handle pagination. |
| R3 | For each invoice, read its lines from the `invoiceLines` child resource. Handle pagination of lines too. |
| R4 | Stage headers and lines in **two ATP tables** of your own. Re-running with the same input must **not** fail (idempotent). |
| R5 | Multiple trainees share the same tables and Fusion pod. Your rows must never mix with someone else's. |
| R6 | **Fix the hidden flaw from the AR integration:** a second run with a different date range must not include invoices from an earlier run. |
| R7 | One SQL statement produces the summary: grouped by **supplier site + line type**, with **invoice count** and **total line amount**. |
| R8 | The response echoes back `supplier`, `invoiceDateFrom`, `invoiceDateTo` and returns the `summary[]` array. A supplier with no invoices returns an empty `summary` and no error. |

### What's different from the AR integration (read this, it matters)

1. The resource is **`invoices`** (Payables), not `receivablesInvoices`.
2. AP lines carry their own **`LineAmount`**. You don't multiply quantity by price.
3. AP invoice lines in Fusion have **no separate line id**. The base table `AP_INVOICE_LINES_ALL` is keyed on **`INVOICE_ID + LINE_NUMBER`**. Think about what that means for your lines table's primary key.
4. You are grouping by **two** columns and returning **two** aggregates.
5. You must fix the stale-data problem (R6).

---

# Part 2: Your Design Worksheet (do this BEFORE scrolling further)

### 2.1 Component sequence

Write every action/invoke you'll put on the canvas, top to bottom. Indent the ones that sit inside a loop.

| # | Component name (your label) | Type (Trigger / Assign / Invoke-REST / Invoke-ATP / While / For-each / Map / Switch …) | Purpose in one line | Inside which loop? |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |
| 15 | | | | |
| 16 | | | | |

### 2.2 Design questions (answer in one or two lines each)

1. What is the full relative URI of the Fusion resource for **headers**? For **lines**?
2. Which query parameters will you send on the header call, and what will the `q` expression look like?
3. Do you need the `REST-Framework-Version` header? On which call(s), and why?
4. What columns go in your **header** table? What is its primary key?
5. What columns go in your **lines** table? What is its primary key? (Hint: there's no line id.)
6. Where does `INVOICE_ID` for the lines table come from, given the lines response doesn't contain it?
7. Which ATP operation will you use to **stage** data? Which one to **summarise**? Which one (if any) to **clean up**?
8. How will you satisfy **R6** (no stale data)? Name at least one approach.
9. Which variables must be **reset inside the for-each**, and what goes wrong if you don't?
10. How will you prove that your **inner** (lines) pagination loop actually works, when most invoices have only 1–3 lines?
11. What should happen when the supplier has **zero** invoices? Which steps could break?

> ✋ **Stop here.** Fill in 2.1 and 2.2 first, then open Part 3.

---

# Part 3: Answer Key

<details>
<summary><b>Click to reveal the reference component sequence</b></summary>

### 3.1 Reference sequence

| # | Label | Type | Purpose | Loop |
|---|---|---|---|---|
| 1 | `apInvoice` | REST Trigger (GET) | Receive `supplierName`, `invoiceDateFrom`, `invoiceDateTo` | none |
| 2 | `initVars` | Assign | Prime loop vars, copy inputs, set `vEmpId` | none |
| 3 | `purgeLines` | Invoke ATP: Run a SQL Statement | `DELETE` my old lines (fixes R6) | none |
| 4 | `purgeInvoices` | Invoke ATP: Run a SQL Statement | `DELETE` my old headers (fixes R6) | none |
| 5 | `invPagination` | While `$vInvHasMore = 'true'` | Page through invoice headers | none |
| 6 | `getAPInvoices` | Invoke REST | One page of headers | While #1 |
| 7 | `saveInvoices` | Invoke ATP: Table op, Merge | Bulk-upsert the page of headers | While #1 |
| 8 | `forEachInvoice` (`currInvoice`) | For-each | Loop over headers in this page | While #1 |
| 9 | `resetLineVars` | Assign | `vLineHasMore='true'`, `vLineOffset='0'` | For-each |
| 10 | `linePagination` | While `$vLineHasMore = 'true'` | Page through this invoice's lines | For-each |
| 11 | `getInvLines` | Invoke REST | One page of lines | While #2 |
| 12 | `saveInvLines` | Invoke ATP: Table op, Merge | Bulk-upsert the page of lines (FK from `currInvoice`) | While #2 |
| 13 | `advanceLinePage` | Assign | `vLineHasMore = hasMore`, `vLineOffset += count` | While #2 |
| 14 | `advanceInvPage` | Assign | `vInvHasMore = hasMore`, `vInvOffset += count` | While #1 (after for-each) |
| 15 | `querySummary` | Invoke ATP: Run a SQL Statement | JOIN + COUNT + SUM + GROUP BY site, line type | none |
| 16 | `Map to apInvoice` | Map (auto-created) | SQL rows → `summary[]`, echo inputs | none |

Optional but recommended: wrap 3–15 in a **Scope** with a fault handler (see Stretch goals).

### 3.2 Flow diagram

```
[REST Trigger: apInvoice  GET /ap/invoice?supplierName&invoiceDateFrom&invoiceDateTo]
        │
[Assign initVars] vInvHasMore='true', vInvOffset='0', vSupplierName, vDateFrom, vDateTo, vEmpId='781121'
        │
[ATP purgeLines]     DELETE FROM ESP_OCT26_AP_INVOICE_LINES WHERE emp_id = #emp_id
[ATP purgeInvoices]  DELETE FROM ESP_OCT26_AP_INVOICE       WHERE emp_id = #emp_id
        │
 ┌──[WHILE vInvHasMore = 'true']──────────────────────────────────────────────┐
 │  [REST getAPInvoices]   ← one page of HEADERS                               │
 │  [ATP saveInvoices]     ← MERGE the whole page in ONE call                  │
 │   ┌──[FOR-EACH currInvoice in getAPInvoices/items]─────────────────────┐    │
 │   │  [Assign resetLineVars] vLineHasMore='true', vLineOffset='0'        │    │
 │   │   ┌──[WHILE vLineHasMore = 'true']──────────────────────────┐       │    │
 │   │   │  [REST getInvLines]   ← one page of LINES                │       │    │
 │   │   │  [ATP saveInvLines]   ← MERGE that page                  │       │    │
 │   │   │  [Assign advanceLinePage]                                │       │    │
 │   │   └───────────────────────────────────────────────────────────┘       │    │
 │   └──────────────────────────────────────────────────────────────────────┘    │
 │  [Assign advanceInvPage]                                                     │
 └──────────────────────────────────────────────────────────────────────────────┘
        │
[ATP querySummary]  JOIN + COUNT(DISTINCT) + SUM + GROUP BY site, line type
        │
[Map to apInvoice]  echo inputs + querySummaryOutput → summary[]
```

### 3.3 Answers to the design questions

1. Headers: `/fscmRestApi/resources/11.13.18.05/invoices`. Lines: `/fscmRestApi/resources/11.13.18.05/invoices/{invoiceId}/child/invoiceLines`.
2. `q`, `fields`, `onlyData=true`, `limit`, `offset`, `orderBy`. `q` = `Supplier = 'Lee Supplies' and InvoiceDate >= '2024-01-01' and InvoiceDate <= '2024-12-31'`.
3. Yes, on the **header** call only, value `2`, because `and`, `>=`, `<=` are advanced `q` syntax (framework version 2+). The lines call uses no `q`, so it doesn't need it.
4. `EMP_ID, INVOICE_ID, INVOICE_NUM, SUPPLIER, SUPPLIER_SITE, INVOICE_DATE, INVOICE_AMOUNT, CURRENCY`. PK = `(EMP_ID, INVOICE_ID)`.
5. `EMP_ID, INVOICE_ID, LINE_NUMBER, LINE_TYPE, DESCRIPTION, LINE_AMOUNT`. PK = `(EMP_ID, INVOICE_ID, LINE_NUMBER)`, a three-column composite key, because `LINE_NUMBER` is only unique *within* an invoice.
6. From the for-each variable: `$currInvoice/InvoiceId`.
7. Stage: **Perform an Operation On a Table → Insert or Update (Merge)**. Summarise: **Run a SQL Statement** (SELECT). Clean up: **Run a SQL Statement** (DELETE).
8. Purge your own rows (`WHERE emp_id = #emp_id`) at the start **and** filter on `INVOICE_DATE` in the final SQL (belt and braces). A `RUN_ID` column is the production-grade answer (stretch goal).
9. `vLineHasMore` and `vLineOffset`. Without the reset, invoice #2 onwards either skips the line loop (`hasMore` is already `'false'`) or starts at the wrong offset.
10. Temporarily set `limit=1` on the lines call. An invoice with 3 lines must then loop 3 times. Check the activity stream and the row count in ATP.
11. Response must be an empty `summary`. The for-each simply doesn't run; `saveInvoices` receives an empty collection (usually a no-op, but guard it with a Switch if it errors, see Part 6).

</details>

---

# Part 4: Detailed Build Guide

## Step 0: Prerequisites (do these before touching the canvas)

### 0.1 Explore the API in Postman (or the browser)

You need real test data and you need to confirm attribute names on **your** pod. Call these with your Fusion user (Basic auth):

```
# a) Look at a few recent invoices to find a supplier with data
GET https://<pod>.oraclecloud.com/fscmRestApi/resources/11.13.18.05/invoices
    ?limit=10&onlyData=true&orderBy=InvoiceDate:desc
    &fields=InvoiceId,InvoiceNumber,Supplier,SupplierSite,InvoiceDate,InvoiceAmount,InvoiceCurrency

# b) Check your q filter works (header REST-Framework-Version: 2)
GET .../invoices?onlyData=true&limit=5
    &q=Supplier = '<a supplier from a>' and InvoiceDate >= '2020-01-01' and InvoiceDate <= '2026-12-31'
    &fields=InvoiceId,Supplier,InvoiceDate

# c) Look at the lines of one invoice
GET .../invoices/<InvoiceId>/child/invoiceLines
    ?onlyData=true&fields=LineNumber,LineType,Description,LineAmount

# d) (optional) See every attribute and which ones are queryable
GET .../invoices/describe
```

Write down:
- **Test supplier 1**: one with several invoices (ideally > 5).
- **Test supplier 2**: one with exactly one or two invoices.
- **A date range** that includes some but not all of supplier 1's invoices.
- **One invoice with 3+ lines** (for the inner-pagination test).
- Save the JSON responses of (a) and (c). They become your **response samples** in OIC.

> 💡 The `{invoicesUniqID}` in Oracle's docs is a key value. For `invoices` it's a single-attribute key, so `InvoiceId` works as the path value. Confirm with call (c) before building.

### 0.2 Create the ATP tables

Run in **Database Actions → SQL** on your ATP (use your batch prefix if your trainer gave one; if you don't have DDL rights, ask the trainer to create them):

```sql
CREATE TABLE ESP_OCT26_AP_INVOICE (
  EMP_ID          VARCHAR2(20)   NOT NULL,
  INVOICE_ID      NUMBER         NOT NULL,
  INVOICE_NUM     VARCHAR2(50),
  SUPPLIER        VARCHAR2(360),
  SUPPLIER_SITE   VARCHAR2(240),
  INVOICE_DATE    DATE,
  INVOICE_AMOUNT  NUMBER,
  CURRENCY        VARCHAR2(15),
  CONSTRAINT ESP_OCT26_AP_INV_PK PRIMARY KEY (EMP_ID, INVOICE_ID)
);

CREATE TABLE ESP_OCT26_AP_INVOICE_LINES (
  EMP_ID       VARCHAR2(20)  NOT NULL,
  INVOICE_ID   NUMBER        NOT NULL,
  LINE_NUMBER  NUMBER        NOT NULL,
  LINE_TYPE    VARCHAR2(30),
  DESCRIPTION  VARCHAR2(240),
  LINE_AMOUNT  NUMBER,
  CONSTRAINT ESP_OCT26_AP_INV_LINES_PK PRIMARY KEY (EMP_ID, INVOICE_ID, LINE_NUMBER)
);
```

Mapping to the Fusion base tables (good to say in an interview):

| Our ATP table | Fusion base table | Key |
|---|---|---|
| `ESP_OCT26_AP_INVOICE` | `AP_INVOICES_ALL` | `INVOICE_ID` |
| `ESP_OCT26_AP_INVOICE_LINES` | `AP_INVOICE_LINES_ALL` | `INVOICE_ID + LINE_NUMBER` |

### 0.3 Connections

| Connection | Adapter | Key settings |
|---|---|---|
| Fusion REST | REST | Connection type: REST API Base URL = `https://<pod>.oraclecloud.com`; Security: Basic Authentication (your Fusion user) |
| ATP | Oracle Autonomous Transaction Processing | Service name `<db>_tp`; Security: JDBC over SSL; wallet zip + wallet password; DB user/password |

You can reuse the connections from the AR integration. **Test** both before starting.

### 0.4 Create the integration

**Integrations → Create → Application** → Name `AESH AP INV SPEND ATP`, version `01.00.0000`.

---

## Step 1: REST Trigger `apInvoice`

| Wizard page | Value |
|---|---|
| Endpoint name | `apInvoice` |
| Multiple resources/verbs | No |
| Relative URI | `/ap/invoice` |
| Action | `GET` |
| Options | ✅ Add and review parameters, ✅ Configure this endpoint to receive the response |
| Query params | `supplierName` (string), `invoiceDateFrom` (string), `invoiceDateTo` (string) |
| Response media type | JSON |
| Response sample | below |

```json
{
  "supplier": "Lee Supplies",
  "invoiceDateFrom": "2024-01-01",
  "invoiceDateTo": "2024-12-31",
  "summary": [
    { "supplierSite": "LEE NEW YORK", "lineType": "Item", "invoiceCount": 1, "totalAmount": 1.1 },
    { "supplierSite": "LEE BOSTON", "lineType": "Freight", "invoiceCount": 2, "totalAmount": 2.2 }
  ]
}
```

✅ Check: use `1.1` (not `1`) so `totalAmount` is a decimal number. Two array elements make it obvious to OIC that `summary` repeats.

---

## Step 2: Assign `initVars`

| Variable | Value |
|---|---|
| `vInvHasMore` | `"true"` |
| `vInvOffset` | `"0"` |
| `vSupplierName` | trigger → `supplierName` |
| `vDateFrom` | trigger → `invoiceDateFrom` |
| `vDateTo` | trigger → `invoiceDateTo` |
| `vEmpId` | `"781121"` (your employee id) |

Also create (empty for now, you'll set them inside the loop): `vLineHasMore`, `vLineOffset`. Some OIC versions require a variable to be declared in an Assign before it's used in a later Assign; declaring them here with `"true"`/`"0"` is harmless.

---

## Step 3: ATP `purgeLines` (Run a SQL Statement)

| Wizard page | Value |
|---|---|
| Endpoint name | `purgeLines` |
| Operation | **Run a SQL Statement** |
| SQL | below → click **Validate SQL Query** → Continue |

```sql
DELETE FROM ESP_OCT26_AP_INVOICE_LINES WHERE emp_id = #emp_id
```

**Map to purgeLines:** `$vEmpId` → `emp_id`.

## Step 4: ATP `purgeInvoices` (Run a SQL Statement)

```sql
DELETE FROM ESP_OCT26_AP_INVOICE WHERE emp_id = #emp_id
```

**Map:** `$vEmpId` → `emp_id`.

> **Why lines first?** If you later add a foreign key from lines to headers, deleting headers first would fail with `ORA-02292` (child record found). Good habit either way.
>
> **Why purge AND filter by date later?** The purge removes leftovers from earlier runs. The date filter in the SQL is a second safety net. Each ATP invoke commits on its own, so the purge is committed even if a later step fails.

---

## Step 5: While `invPagination`

Condition (Expression mode):
```
$vInvHasMore = "true"
```

---

## Step 6: REST Invoke `getAPInvoices` (inside While #1)

| Wizard page | Value |
|---|---|
| Endpoint name | `getAPInvoices` |
| Relative URI | `/fscmRestApi/resources/11.13.18.05/invoices` |
| Action | `GET` |
| Options | ✅ Add and review parameters, ✅ Configure this endpoint to receive the response, ✅ Configure request headers (Custom) |
| Query params | `q`, `fields`, `onlyData`, `limit`, `offset`, `orderBy` |
| Custom request header | `REST-Framework-Version` |
| Response sample | your Postman response from 0.1 (a), **including `count`, `hasMore`, `limit`, `offset`** |

**Map to getAPInvoices:**

| Target | Source / expression |
|---|---|
| `q` | `concat("Supplier = '", $vSupplierName, "' and InvoiceDate >= '", $vDateFrom, "' and InvoiceDate <= '", $vDateTo, "'")` |
| `fields` | `"InvoiceId,InvoiceNumber,Supplier,SupplierSite,InvoiceDate,InvoiceAmount,InvoiceCurrency"` |
| `onlyData` | `"true"` |
| `limit` | `"100"` (use `"2"` while testing pagination, see Part 5) |
| `offset` | `$vInvOffset` |
| `orderBy` | `"InvoiceId:asc"` |
| Header `REST-Framework-Version` | `"2"` |

> **Why `orderBy`?** Offset paging is only reliable when the order is stable. Without it, a row can appear on two pages or be skipped.
>
> **Why `>=`/`<=` instead of `BETWEEN`?** Both work in framework v2, but mixing `BETWEEN … AND …` with another `and` is easy to misread. Explicit comparisons are clearer.
>
> **Gotcha:** a supplier name containing a single quote (e.g. `O'Neil Corp`) breaks the `q`. Stretch goal: escape it with `replace($vSupplierName, "'", "''")`.

---

## Step 7: ATP `saveInvoices` (Merge) (inside While #1, before the for-each)

| Wizard page | Value |
|---|---|
| Endpoint name | `saveInvoices` |
| Operation | **Perform an Operation On a Table** |
| Table operation | **Insert or Update (Merge)** |
| Table | Import tables → select `ESP_OCT26_AP_INVOICE` |

**Map to saveInvoices:**

| Source (`getAPInvoices` response) | Target |
|---|---|
| `items` (repeating) | `EspOct26ApInvoice` (repeating) |
| `InvoiceId` | `invoiceId` |
| `InvoiceNumber` | `invoiceNum` |
| `Supplier` | `supplier` |
| `SupplierSite` | `supplierSite` |
| `InvoiceDate` | `invoiceDate` → see note |
| `InvoiceAmount` | `invoiceAmount` |
| `InvoiceCurrency` | `currency` |
| `$vEmpId` | `empId` |

> **Date note:** a `DATE` column is exposed as `dateTime` in the adapter schema. Fusion sends `2024-03-15`. If the merge errors on the date, map `concat(InvoiceDate, "T00:00:00")` instead. If it still fights you, change the column to `VARCHAR2(10)`; ISO dates compare correctly as strings.
>
> **Why `$vEmpId` inside a repeating mapping works:** it's a scalar, so OIC repeats the same value on every row.

---

## Step 8: For-each `forEachInvoice` (inside While #1)

| Setting | Value |
|---|---|
| Repeating element | drag `getAPInvoices` response → `items` |
| Current element name | `currInvoice` |

---

## Step 9: Assign `resetLineVars` (first thing inside the for-each)

| Variable | Value |
|---|---|
| `vLineHasMore` | `"true"` |
| `vLineOffset` | `"0"` |

---

## Step 10: While `linePagination` (inside the for-each)

```
$vLineHasMore = "true"
```

---

## Step 11: REST Invoke `getInvLines` (inside While #2)

| Wizard page | Value |
|---|---|
| Endpoint name | `getInvLines` |
| Relative URI | `/fscmRestApi/resources/11.13.18.05/invoices/{invoiceId}/child/invoiceLines` |
| Action | `GET` |
| Options | ✅ Add and review parameters, ✅ Configure this endpoint to receive the response |
| Template param | `invoiceId` (auto-detected from `{…}`) |
| Query params | `fields`, `onlyData`, `limit`, `offset` |
| Response sample | Postman response from 0.1 (c), **with `count`, `hasMore`, `limit`, `offset`** |

**Map to getInvLines:**

| Target | Source |
|---|---|
| `invoiceId` (template) | `$currInvoice/InvoiceId` |
| `fields` | `"LineNumber,LineType,Description,LineAmount"` |
| `onlyData` | `"true"` |
| `limit` | `"100"` (use `"1"` while testing, see Part 5) |
| `offset` | `$vLineOffset` |

No `REST-Framework-Version` header needed: no advanced `q` here.

---

## Step 12: ATP `saveInvLines` (Merge) (inside While #2)

| Wizard page | Value |
|---|---|
| Operation | Perform an Operation On a Table → **Insert or Update (Merge)** |
| Table | `ESP_OCT26_AP_INVOICE_LINES` |

**Map to saveInvLines:**

| Source | Target |
|---|---|
| `getInvLines` → `items` (repeating) | `EspOct26ApInvoiceLines` (repeating) |
| `LineNumber` | `lineNumber` |
| `LineType` | `lineType` |
| `Description` | `description` |
| `LineAmount` | `lineAmount` |
| **`$currInvoice/InvoiceId`** | `invoiceId` |
| `$vEmpId` | `empId` |

> **Key insight (same as AR):** the lines response has no parent id. The FK comes from the for-each variable. Here it's also **part of the PK**, so if you forget it, every invoice's line 1 overwrites every other invoice's line 1.

---

## Step 13: Assign `advanceLinePage` (inside While #2, after `saveInvLines`)

| Variable | Expression |
|---|---|
| `vLineHasMore` | `getInvLines` response → `hasMore` |
| `vLineOffset` | `$vLineOffset + getInvLines response/count` |

Drag `hasMore` and `count` from the tree. Never type the `nsXX` prefixes by hand.

---

## Step 14: Assign `advanceInvPage` (inside While #1, **after** the for-each)

| Variable | Expression |
|---|---|
| `vInvHasMore` | `getAPInvoices` response → `hasMore` |
| `vInvOffset` | `$vInvOffset + getAPInvoices response/count` |

✅ Check placement: drag it so it sits **below the for-each block but still inside While #1**. A wrongly placed advance assign is the #1 cause of infinite loops.

---

## Step 15: ATP `querySummary` (Run a SQL Statement) (after While #1)

```sql
select i.supplier_site                 supplierSite,
       l.line_type                     lineType,
       count(distinct i.invoice_id)    invoiceCount,
       sum(nvl(l.line_amount, 0))      totalAmount
from   ESP_OCT26_AP_INVOICE        i
join   ESP_OCT26_AP_INVOICE_LINES  l
  on   l.invoice_id = i.invoice_id
 and   l.emp_id     = i.emp_id
where  i.emp_id   = #emp_id
and    i.supplier = #supplier
and    i.invoice_date between to_date(#date_from, 'YYYY-MM-DD')
                          and to_date(#date_to,   'YYYY-MM-DD')
group by i.supplier_site, l.line_type
order by i.supplier_site, l.line_type
```

**Map to querySummary:**

| Source | Target |
|---|---|
| `$vEmpId` | `emp_id` |
| `$vSupplierName` | `supplier` |
| `$vDateFrom` | `date_from` |
| `$vDateTo` | `date_to` |

Line-by-line reasoning:

| Part | Why |
|---|---|
| `l.emp_id = i.emp_id` | Without it, your header joins every trainee's copy of the lines, and totals multiply. |
| `count(distinct i.invoice_id)` | One invoice has many lines. Plain `count(*)` would count **lines**, not invoices. |
| `nvl(l.line_amount, 0)` | A null amount is ignored by `SUM` anyway, but `nvl` makes the intent explicit. Note the difference from AR: there it was `nvl(qty, 1)` because qty multiplied a price. |
| `to_date(#date_from, 'YYYY-MM-DD')` | Bind params arrive as strings. Convert explicitly; never rely on the session's `NLS_DATE_FORMAT`. |
| `group by` two columns | One row per (site, line type) pair. |
| Aliases | They become element names in the response schema. Trust the generated schema for the final casing. |
| `#…` binds | No SQL injection, plan reuse, no quoting headaches. |

---

## Step 16: Map to `apInvoice` (the final mapper)

| Source | Target |
|---|---|
| `$vSupplierName` | `supplier` |
| `$vDateFrom` | `invoiceDateFrom` |
| `$vDateTo` | `invoiceDateTo` |
| `querySummaryOutput` (repeating) | `summary` (repeating) |
| `supplierSite` / `SUPPLIERSITE` | `supplierSite` |
| `lineType` / `LINETYPE` | `lineType` |
| `invoiceCount` / `INVOICECOUNT` | `invoiceCount` |
| `totalAmount` / `TOTALAMOUNT` | `totalAmount` |

---

## Step 17: Tracking, save, activate

1. **Business identifiers:** `supplierName` (primary), `invoiceDateFrom`, `invoiceDateTo`. These show in the activity stream and make test runs easy to find.
2. **Validate** (fix any red ⚠ markers, usually an unmapped required field or a variable used before it's declared).
3. **Save → Activate** with **Debug** tracing (payload logging on) while testing. Turn it down later.

---

# Part 5: Testing

### 5.1 How to run

- From the integration list: **Actions (⋯) → Run**, fill the query params, **Run**.
- Or copy the endpoint URL and call it from Postman with Basic auth (your OIC user).
- After each run: **Observability → Instances → your instance → activity stream**. Expand the loops and check iteration counts.

### 5.2 Test cases

| TC | Input | Expected result | What it proves |
|---|---|---|---|
| TC1 | Supplier 1, wide date range | `summary` has ≥1 row; totals look sensible | Happy path |
| TC2 | Same as TC1, run again | Identical response, no `ORA-00001` | Merge is idempotent (R4) |
| TC3 | Supplier 1, **narrow** date range (subset) | Smaller totals than TC1; matches only the invoices in range | Stale-data fix works (R6) |
| TC4 | A supplier that has no invoices (e.g. `ZZZ No Such Supplier`) | `summary` empty, status 200 | Empty-result handling (R8) |
| TC5 | Supplier 1 with header `limit = "2"` | Same totals as TC1; While #1 runs ⌈N/2⌉ times | Header pagination works |
| TC6 | The 3+-line invoice's supplier, with lines `limit = "1"` | Same totals; While #2 runs once per line for that invoice | Line pagination + reset per invoice |
| TC7 | Supplier 2 (1–2 invoices) | Rows match what you saw in Postman | Small-data sanity |

> **Remember to set both `limit` values back to `"100"` after TC5/TC6.**

### 5.3 Verify the data in ATP

Run in Database Actions after a test:

```sql
-- 1. How many rows did I stage?
select count(*) from ESP_OCT26_AP_INVOICE       where emp_id = '781121';
select count(*) from ESP_OCT26_AP_INVOICE_LINES where emp_id = '781121';

-- 2. Any lines without a parent header? (should be 0 rows)
select l.*
from   ESP_OCT26_AP_INVOICE_LINES l
where  l.emp_id = '781121'
and    not exists (select 1 from ESP_OCT26_AP_INVOICE i
                   where i.emp_id = l.emp_id and i.invoice_id = l.invoice_id);

-- 3. Reconcile header amount vs sum of lines
select i.invoice_num, i.invoice_amount, sum(l.line_amount) lines_total
from   ESP_OCT26_AP_INVOICE i
join   ESP_OCT26_AP_INVOICE_LINES l
  on   l.emp_id = i.emp_id and l.invoice_id = i.invoice_id
where  i.emp_id = '781121'
group by i.invoice_num, i.invoice_amount
having i.invoice_amount <> sum(l.line_amount);
```

Query 3 can legitimately return rows: for example, tax lines may not exist yet on an invoice that hasn't been validated, so header ≠ sum of lines. Investigate one in Fusion (**Payables → Invoices → Manage Invoices**) and explain the difference. That's exactly the kind of thing an interviewer likes to hear.

### 5.4 Cross-check with Fusion UI

Pick one supplier site from your response. In **Manage Invoices**, search by that supplier and date range, open the invoices, and add up the Item lines for that site by hand. It should match `totalAmount` for that `(site, Item)` row.

---

# Part 6: Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| 400 from `getAPInvoices` mentioning the query | `q` syntax wrong, or `REST-Framework-Version` header missing | Test the exact `q` in Postman with the header; check quotes around values |
| Header call returns 0 rows but Postman returns data | Supplier name typo / extra spaces, or date format not `YYYY-MM-DD` | Print the built `q` with a Logger action; compare with Postman |
| 404 on `getInvLines` | Wrong value in the `{invoiceId}` template param | Map `$currInvoice/InvoiceId` (from the for-each variable, not from `getAPInvoices/items`) |
| Integration never finishes / times out | Advance assign misplaced or offset not increasing | Check Step 13/14 placement and expressions |
| Only the first invoice has lines in ATP | `resetLineVars` missing or outside the for-each | Step 9 must be the first action in the for-each |
| Only one line per "line number" across all invoices | `invoiceId` not mapped in `saveInvLines` | Map `$currInvoice/InvoiceId` → `invoiceId` |
| `ORA-00001` on save | You chose **Insert** instead of **Merge** | Re-edit the invoke → Insert or Update (Merge) |
| Merge option missing / fails | Table has no primary key | Add the PK constraint, then re-run the adapter wizard |
| Date error on `saveInvoices` | `DATE` ↔ `dateTime` mismatch | `concat(InvoiceDate, "T00:00:00")`, or use `VARCHAR2(10)` |
| `ORA-01861` / `ORA-01843` in `querySummary` | Date string not in `YYYY-MM-DD` | Validate input format; stretch: reject bad input with a Switch + Throw |
| Totals are N× too high | `l.emp_id = i.emp_id` missing in the join | Add it |
| `invoiceCount` too high | Used `count(*)` | `count(distinct i.invoice_id)` |
| TC4 fails on `saveInvoices` with empty data | Adapter rejects an empty collection | Wrap `saveInvoices` + for-each in a **Switch**: `count(getAPInvoices/items) > 0` |
| Response shows previous run's invoices | Purge invokes not executed or wrong `emp_id` | Check activity stream for `purgeLines`/`purgeInvoices` and their bind value |
| Table not found at design time | Table belongs to another schema / no grant | Use the owning schema's user or ask for `GRANT SELECT, INSERT, UPDATE, DELETE` |

---

# Part 7: Stretch Goals (once TC1–TC7 pass)

1. **Fault handling:** put Steps 3–15 in a **Scope**. In its Default Handler, log the error and return a clean response (or Throw New Fault with a clear message).
2. **Input validation:** Switch at the top. If `supplierName` is empty or a date doesn't match `YYYY-MM-DD`, Throw New Fault (`400`, "supplierName is required").
3. **Escape single quotes** in the supplier name inside `q`: `replace($vSupplierName, "'", "''")`.
4. **Exclude cancelled invoices:** use `/invoices/describe` to find the cancelled indicator attribute, check whether it's queryable, and add it to `q`.
5. **Use `expand`** instead of the for-each: one header call that also returns `invoiceLines`. Remove Steps 8–13 and map lines from the expanded child collection. Compare the activity stream before and after.
6. **Run id instead of purge:** add a `RUN_ID` column (from the integration's instance id), include it in both PKs, filter the SQL by it, and add a scheduled purge of old runs. This also fixes concurrent runs for the same `emp_id`.
7. **Grand total:** add `grandTotal` to the response, computed with a second SQL or with `sum()` in the mapper.

---

## Self-check before you call it done

- [ ] I can draw the flow from memory, including where each Assign sits.
- [ ] I can explain why the lines PK has **three** columns.
- [ ] I can explain why `count(distinct …)` and not `count(*)`.
- [ ] I proved both pagination loops with small `limit` values.
- [ ] TC3 shows the stale-data bug from the AR integration is fixed.
- [ ] I reset both `limit` values to `100` and re-activated.

> **One-liner to remember:** *Purge my rows → page through `invoices` with `hasMore`/`offset` → bulk-MERGE headers → for each invoice, page through `invoiceLines` and MERGE with the FK from the loop → one bind-parameterised SQL groups by site and line type → map back with the inputs echoed.*