# OIC + ATP Adapter: A Close Look at the "AR Invoice by Site" Integration

> Integration: **AESH STORE AR INV ATP**
> Pattern: **Fusion REST (paginated parent + child) → stage in ATP → aggregate with SQL → return through the REST trigger**

---

## 0. The big picture: what does this integration do?

**Business question:** *"For customer X, between date A and date B, how much did we invoice at each bill-to site?"*

**Sample call:**
```
GET /ar/invoice?customerName=Business World&creationDateFrom=2024-01-01&creationDateTo=2024-12-31
```
**Response:**
```json
{ "sites": [ { "site": "San Jose", "invoiceAmount": 48210.5 }, { "site": "Boston", "invoiceAmount": 1200 } ] }
```

### Why is ATP needed at all?

The Fusion `receivablesInvoices` REST API returns **invoice headers** and **invoice lines** (as a child resource). It does **not** return:

- the amount summed across invoices,
- grouped by site,
- joined between headers and lines.

You could try to do the join and the `SUM … GROUP BY` in an OIC mapper with XSLT. That gets very painful (`for-each-group`, nested loops, numeric handling) and it falls apart once the data spans many pages.

So the design does this instead:

1. **Extract**: pull all matching invoice headers and their lines from Fusion through REST, page by page.
2. **Stage**: write them into two of our own tables in **ATP** (Autonomous Transaction Processing, an Oracle database in the cloud).
3. **Compute**: let the database do what it's good at, a JOIN plus SUM plus GROUP BY, in a single SQL statement.
4. **Respond**: map the SQL result into the REST trigger's response.

> **Core idea:** ATP gives OIC a **scratch database**. Whenever you need joins, aggregation, de-duplication, history, or state that has to survive between runs, push the data into ATP and use SQL. Don't fight XSLT for it.

This mirrors the Fusion data model you studied in O2C:
| Our ATP table | Fusion base table | Join key |
|---|---|---|
| `ESP_OCT26_AR_INVOICE` | `RA_CUSTOMER_TRX_ALL` | `CustomerTransactionId` = `CUSTOMER_TRX_ID` |
| `ESP_OCT26_AR_INVOICE_LINES` | `RA_CUSTOMER_TRX_LINES_ALL` | `CustomerTransactionLineId` = `CUSTOMER_TRX_LINE_ID` |

---

## 1. Flow diagram

```
[REST Trigger: arInvoice  GET /ar/invoice?customerName&creationDateFrom&creationDateTo]
        │
[Assign] vInvHasMore='true', vInvOffset='0', vCustomerName, vCreationDateFrom, vCreationDateTo, vEmpId='781121'
        │
 ┌──[WHILE vInvHasMore = 'true']───────────────────────────────────────────────┐
 │  [REST Invoke: getARInvoice]   ← one page (25) of invoice HEADERS            │
 │  [ATP Invoke: saveInvoices]    ← MERGE all 25 headers in ONE call (bulk)     │
 │   ┌──[FOR-EACH currInvoice in getARInvoice/items]───────────────────────┐    │
 │   │  [Assign] vLineHasMore='true', vLineOffset='0'   ← RESET per invoice │    │
 │   │   ┌──[WHILE vLineHasMore = 'true']────────────────────────────┐      │    │
 │   │   │  [REST Invoke: getInvLines]  ← one page of LINES           │      │    │
 │   │   │  [ATP Invoke: saveInvLines]  ← MERGE that page of lines    │      │    │
 │   │   │  [Assign] vLineHasMore = hasMore; vLineOffset += count     │      │    │
 │   │   └────────────────────────────────────────────────────────────┘      │    │
 │   └──────────────────────────────────────────────────────────────────────┘    │
 │  [Assign] vInvHasMore = hasMore; vInvOffset += count                         │
 └──────────────────────────────────────────────────────────────────────────────┘
        │
[ATP Invoke: queryInvoices]  ← Run a SQL Statement: JOIN + SUM + GROUP BY site
        │
[Map to arInvoice]  queryInvoicesOutput → sites[]
```

There are **two pagination loops** (headers outside, lines inside) wrapped around a **for-each**. That nested-pagination shape shows up all the time in real projects.

---

## 2. Step by step: what, why, and the gotchas

### Step 1: REST Trigger `arInvoice`

| Setting | Value | Why |
|---|---|---|
| Relative URI | `/ar/invoice` | Our own API path. The final URL is `…/ic/api/integration/v2/flows/rest/AESH_STORE_AR_INV_ATP/1.0/ar/invoice` (roughly). |
| Method | GET | We're only reading data and returning it. GET plus query params is the RESTful choice. |
| Query params | `customerName`, `creationDateFrom`, `creationDateTo` | These are the caller's filters. |
| Response | sample JSON with `sites[]` | OIC builds the response schema from the sample. `[ {…} ]` tells OIC that `sites` repeats. |

**Why a sample JSON?** OIC works internally in XML. The sample is how OIC infers a schema (element names and types). A sample value of `1.1` makes `invoiceAmount` a **number**, and `"abc"` makes `site` a **string**. If you type `1` instead of `1.1`, the field can be inferred as an integer and decimals may cause trouble. **Always use realistic samples.**

**Synchronous trigger:** this is a request/response integration, so the caller waits. Sync app-driven integrations have a timeout of roughly 5 minutes. With thousands of invoices, each needing its own lines call, this design could time out (see §5).

---

### Step 2: Assign (initialization)

```
vInvHasMore       = 'true'
vInvOffset        = '0'
vCustomerName     = customerName
vCreationDateFrom = creationDateFrom
vCreationDateTo   = creationDateTo
vEmpId            = '781121'
```

| Variable | Why it exists |
|---|---|
| `vInvHasMore = 'true'` | Seeds the while loop. If it started empty or false, the loop would never run and you'd fetch nothing. This is the classic "prime the loop" pattern. |
| `vInvOffset = '0'` | Fusion REST pagination is zero-based. The first page starts at record 0. |
| `vCustomerName` etc. | Copies of the trigger params. You *can* map trigger params directly, but variables keep mappings cleaner inside nested loops and give you one place to transform them (trim, default a date, and so on). |
| `vEmpId = '781121'` | **Very important; see below.** |

**Why `vEmpId`?** Every trainee in your batch writes into the **same** tables (`ESP_OCT26_…`, "October 26 batch"), and everyone pulls from the **same Fusion demo pod**. So invoice `650860` could be inserted by 30 trainees. `EMP_ID` partitions the data so each person sees only their own rows:
- it's part of the **primary key**, so your merge doesn't overwrite someone else's row,
- it's in the **join** and the **WHERE** of the final SQL.

In a real project the same idea shows up as a **tenant id, run id, batch id, or OIC instance id** column.

**Why `'true'` in quotes?** Assign variables are strings by default. JSON `hasMore: true` becomes the text `true` once OIC converts it to XML. So the while condition compares string to string: `$vInvHasMore = 'true'`.

---

### Step 3: While loop #1 (invoice-header pagination)

Condition: `$vInvHasMore = 'true'`

**Why a loop?** Fusion REST APIs **never return everything at once**. The default page size (`limit`) is **25** and the maximum is **500**. Every collection response tells you:
```json
"count": 25,      // rows in THIS page
"hasMore": true,  // are there more rows after this page?
"limit": 25,
"offset": 0       // where this page started
```
The loop keeps asking for the next page until `hasMore` is `false`.

**Safety property:** if `hasMore` ever comes back missing or empty, `'' = 'true'` is false and the loop exits. You won't get an infinite loop from a missing field. You *can* get one if you forget to update the offset (the same page is fetched forever).

---

### Step 4: REST Invoke `getARInvoice`

```
GET /fscmRestApi/resources/11.13.18.05/receivablesInvoices
    ?q=CreationDate BETWEEN '2024-01-01' AND '2024-12-31'
    &finder=invoiceSearch;BillToCustomerName=Business World
    &fields=CustomerTransactionId,BillToCustomerName,BillToSite
    &onlyData=true
    &offset=0
Header: REST-Framework-Version: 2
```

**URL anatomy:** `/fscmRestApi` = the Financials and Supply Chain REST app (HCM uses `/hcmRestApi`). `/resources/11.13.18.05/` = the API **version** (a stable, frozen version; `latest` also exists but can change under you). `receivablesInvoices` = the resource (an AR transaction).

Each parameter, explained:

| Param | Mapping | What it does | Why we used it |
|---|---|---|---|
| `q` | `concat("CreationDate BETWEEN '", vCreationDateFrom, "' AND '", vCreationDateTo, "'")` | A free-form **filter expression** on resource attributes | The date-range filter. Note the **single quotes** around the date values; the `concat` builds them in. |
| `finder` | `concat("invoiceSearch;BillToCustomerName=", vCustomerName)` | A **predefined named query** with bind variables, exposed by the resource | Filters by customer. Syntax: `finder=FinderName;var1=val1,var2=val2`. Finders are often tuned and indexed, so they're faster than `q` on the same attribute. |
| `fields` | `"CustomerTransactionId,BillToCustomerName,BillToSite"` | Returns **only these attributes** | The full invoice payload has 100+ attributes. Trimming it gives a smaller payload, faster calls, and a simpler mapper. |
| `onlyData` | `"true"` | Drops the `links` arrays from every row | They're noise for an integration. Smaller payload again. |
| `offset` | `vInvOffset` | Index of the first row to return | Drives the pagination. |
| Header `REST-Framework-Version` | `2` | Chooses which behavior of the Fusion REST framework you get | **Version 1** `q` only allows simple `attr=value;attr2=value`. **Version 2+** allows rich expressions: `BETWEEN`, `>`, `<`, `LIKE`, `AND`/`OR`. Our `BETWEEN` needs version 2 or later, which is why the custom header is there. |

**`q` and `finder` together:** both filters apply (AND). Rows must match the finder **and** the `q` expression.

**Gotchas:**
- Spaces in `Business World`: OIC URL-encodes query param values for you. Don't encode them yourself or you'll double-encode.
- A finder value containing `,` or `;` breaks the finder syntax, because those are its separators.
- Date format: send `YYYY-MM-DD`. Other formats give a 400 error or silently return nothing.
- Possible improvement: add `limit=500` to cut the number of round trips by up to 20 times.

**Why paste a response sample?** As with the trigger, OIC generates the response schema from it. Notice the sample includes `count`, `hasMore`, `limit`, `offset`. **You must include these in the sample**, or you won't have `hasMore` and `count` available in the mapper.

---

### Step 5: ATP Invoke `saveInvoices` (Perform an Operation On a Table → Insert or Update (Merge))

**Wizard choices:**
1. *What operation?* → **Perform an Operation On a Table**
2. *Operation on table?* → **Insert or Update (Merge)**
3. *Table* → `ESP_OCT26_AR_INVOICE`

**Mapper (from your screenshot):**
| Source (getARInvoice response) | Target (ATP) |
|---|---|
| `Items` (repeating) | `EspOct26ArInvoice` (repeating) |
| `CustomerTransactionId` | `trxId` |
| `BillToCustomerName` | `customer` |
| `BillToSite` | `site` |
| `$vEmpId` | `empId` |

**Why Merge and not Insert?**
- **Insert** on a row whose PK already exists throws **`ORA-00001: unique constraint violated`**. Run the integration twice for the same customer and the second run fails.
- **Merge** = "if a row with this primary key exists, update it; otherwise insert it" (an upsert). That makes the integration **idempotent**: safe to re-run or resubmit after a failure.
- **Merge needs a primary key** on the table. The adapter matches rows on the PK. No PK means no merge.

**Why is this placed *before* the for-each and not inside it?**
`Items` → `EspOct26ArInvoice` is a **collection-to-collection** mapping. The adapter receives all 25 rows and writes them in **one database call** (a bulk/batch operation). Putting it inside the for-each would mean 25 DB calls per page. **Always bulk-write a whole page when the target is a single table.**

**Why save headers at all?** Lines don't carry the customer or site. The final SQL has to **join** lines to headers to get `site`, and to filter on `customer`.

**Probable table design** (inferred from the mapper; your trainer's DDL may differ slightly):
```sql
CREATE TABLE ESP_OCT26_AR_INVOICE (
  EMP_ID    VARCHAR2(20)  NOT NULL,
  TRX_ID    NUMBER        NOT NULL,
  CUSTOMER  VARCHAR2(360),
  SITE      VARCHAR2(240),
  CONSTRAINT ESP_OCT26_AR_INV_PK PRIMARY KEY (EMP_ID, TRX_ID)
);

CREATE TABLE ESP_OCT26_AR_INVOICE_LINES (
  EMP_ID             VARCHAR2(20) NOT NULL,
  TRX_ID             NUMBER       NOT NULL,
  LINE_ID            NUMBER       NOT NULL,
  LINE_NUMBER        NUMBER,
  DESCRIPTION        VARCHAR2(240),
  QTY                NUMBER,
  UNIT_SELLING_PRICE NUMBER,
  CONSTRAINT ESP_OCT26_AR_INV_LINES_PK PRIMARY KEY (EMP_ID, LINE_ID)
);
```
Note the **composite PK (EMP_ID, TRX_ID)**. That's what lets 30 trainees store the same invoice side by side.

**What OIC generates from the table:** the adapter reads the table's metadata and creates a schema. Column `TRX_ID` becomes element `trxId`, and table `ESP_OCT26_AR_INVOICE` becomes collection `EspOct26ArInvoice` (camelCase). That's why the target names in the mapper look different from the column names.

---

### Step 6: For-each `currInvoice`

Repeating element: `$getARInvoice/…/response-wrapper/items`, with the current item named `currInvoice`.

**Why?** Lines are a **child resource** you have to fetch **per invoice**. There's no "give me all lines for these 25 invoices" call in this design.

**About `ns198`, `ns196`…:** OIC assigns these namespace prefixes automatically. They differ per integration and per invoke. **Never type them by hand.** Always drag the element from the source tree or the expression builder.

---

### Step 7: Assign inside the for-each: `vLineHasMore='true'`, `vLineOffset='0'`

**This is the most common bug in nested pagination, and a favorite interview question.**

Why reset **inside** the for-each and not once at the top?
- After invoice #1's line loop finishes, `vLineHasMore` is `'false'` and `vLineOffset` is, say, `'3'`.
- Without a reset, invoice #2's while loop sees `'false'` and **never runs**, so you'd save lines only for the first invoice.
- Or, if it did run, it would start at offset 3 and **skip** invoice #2's first lines.

**Rule:** reset the inner loop's control variables at the start of every outer iteration.

---

### Step 8: While loop #2 (line pagination) and REST Invoke `getInvLines`

```
GET /fscmRestApi/resources/11.13.18.05/receivablesInvoices/{CustomerTransactionId}/child/receivablesInvoiceLines
    ?fields=CustomerTransactionLineId,LineNumber,Description,Quantity,UnitSellingPrice
    &onlyData=true
    &offset=<vLineOffset>
```

| Piece | Meaning |
|---|---|
| `{CustomerTransactionId}` | A **template (path) parameter**. Curly braces in the relative URI tell OIC to create a mappable path param. |
| `/child/receivablesInvoiceLines` | Fusion's standard pattern for a **child collection**: `/{parentResource}/{parentId}/child/{childResource}` |
| Mapping `CustomerTransactionId` ← `$currInvoice/CustomerTransactionId` | Takes the id of the invoice the for-each is currently on |

**No `REST-Framework-Version` header here.** We don't use an advanced `q`, so version 1 behavior is fine. You'd add the header only when you need version 2+ features.

**Why lines can also paginate:** a big invoice can have more than 25 lines. Hence the inner while loop with its own `hasMore`/`offset`.

---

### Step 9: ATP Invoke `saveInvLines` (Merge into `ESP_OCT26_AR_INVOICE_LINES`)

Probable mapping:
| Source | Target |
|---|---|
| `getInvLines/items` (repeating) | `EspOct26ArInvoiceLines` (repeating) |
| `CustomerTransactionLineId` | `lineId` |
| `LineNumber` | `lineNumber` |
| `Description` | `description` |
| `Quantity` | `qty` |
| `UnitSellingPrice` | `unitSellingPrice` |
| **`$currInvoice/CustomerTransactionId`** | `trxId` |
| `$vEmpId` | `empId` |

**Key insight:** the lines response **does not contain** the parent `CustomerTransactionId`, because we didn't ask for it in `fields`. The **foreign key comes from the for-each variable** (`currInvoice`). That's what lets the final SQL join lines back to headers. Same Merge, same bulk-per-page reasoning as Step 5.

---

### Step 10: Assign after saving lines (advance the inner pagination)

```
vLineHasMore = $getInvLines/…/hasMore
vLineOffset  = $vLineOffset + $getInvLines/…/count
```
- `hasMore` tells the loop whether to fetch another page.
- `offset + count` moves the window forward. Page 1: 0 + 25 = 25 → page 2 starts at row 25 → 25 + 25 = 50 …
- `+` in XPath converts the string `'0'` to a number automatically.
- **Why `count` and not `limit`?** `count` is what you actually received. On the last page `count` < `limit`, but `hasMore` is false by then anyway. Using `count` is the safer habit.

> Small note: in your notes the prefixes differ (`ns28/ns30` vs `ns205/ns207`) inside the same assign. In the real integration both should point at the same `getInvLines` response. This was probably just a copy slip, but it's worth checking that the expressions reference the right invoke.

---

### Step 11: Assign after the for-each (advance the outer pagination)

```
vInvHasMore = $getARInvoice/…/hasMore
vInvOffset  = $vInvOffset + $getARInvoice/…/count
```
Same pattern for the header loop. It sits **after** the for-each but **inside** while #1. All lines for this page of invoices are processed before moving to the next page of invoices.

---

### Step 12: ATP Invoke `queryInvoices` (Run a SQL Statement)

```sql
select i.site,
       sum(nvl(l.qty, 1) * l.unit_selling_price) invoiceAmount
from   ESP_OCT26_AR_INVOICE i,
       ESP_OCT26_AR_INVOICE_LINES l
where  i.trx_id   = l.trx_id
and    i.emp_id   = l.emp_id
and    i.customer = #customer
and    i.emp_id   = #emp_id
group by i.site
```

Line by line:
| Part | Why |
|---|---|
| `i.trx_id = l.trx_id` | Header-to-line join (the classic `CUSTOMER_TRX_ID` join from O2C). |
| `i.emp_id = l.emp_id` | **Essential.** Without it, your header joins to every trainee's copy of the same lines, and amounts get multiplied by the number of trainees. |
| `nvl(l.qty, 1)` | Some AR lines have no quantity (amount-only lines, freight, and so on). Treat a missing qty as 1 so the line still contributes its price. Without `nvl`, `NULL * price = NULL` and `SUM` silently ignores that line. |
| `sum(...) … group by i.site` | One output row per site with the total amount. This is exactly the response shape we need. |
| `invoiceAmount` alias | **The alias becomes the element name** in the generated response schema. Without an alias you get an ugly, unusable column name. Always alias computed columns. |
| `#customer`, `#emp_id` | **Bind parameters.** In the ATP adapter, `#name` marks a parameter. OIC turns each one into a request element (`customer`, `emp_id`) for you to map. That's what you see in the `queryInvoices` mapper screenshot. |

**Why bind params and not `concat` into the SQL?** Bind variables avoid **SQL injection** (`customerName = "x' OR '1'='1"`), let the DB reuse the execution plan, and handle quoting for you.

**Why "Validate" / "Continue" in the wizard?** The adapter test-parses the SQL against the database to generate the request schema (from the `#params`) and the response schema (from the select list). If the SQL is invalid, or a table isn't visible to the connection's DB user, it fails at design time.

**Mapper (screenshot):** `$vCustomerName` → `customer`, `$vEmpId` → `emp_id`.

---

### Step 13: Final mapper `Map to arInvoice`

| Source | Target |
|---|---|
| `queryInvoicesOutput` (repeating) | `Sites` (repeating) |
| `SITE` | `Site` |
| `invoiceAmount` | `Invoice Amount` |

Repeating-to-repeating mapping creates an implicit `xsl:for-each`, so one `sites[]` entry is produced per SQL result row. Note `SITE` is uppercase: Oracle uppercases unquoted identifiers. `invoiceAmount` kept its case in your screenshot because OIC took the alias as typed. Either way, **trust the generated schema, not your SQL text.**

---

## 3. ⚠️ A hidden flaw in this design

The final SQL filters on **customer and emp_id only, not on the date range.**

The staging tables **keep data from earlier runs**. So:
1. Run 1: Business World, Jan–Mar → stores invoices A, B, C
2. Run 2: Business World, Apr–Jun → stores D, E. The SQL then sums **A + B + C + D + E**, which is wrong for Apr–Jun.

**Ways to fix it (good to raise in an interview):**
| Fix | How |
|---|---|
| Purge before load | Add an ATP invoke at the start: `DELETE FROM … WHERE emp_id = #emp_id` (both tables, lines first if there's an FK). Simple, but two concurrent runs would collide. |
| Run id (best) | Add a `RUN_ID` column, set it to the OIC instance id (`$self` / integration metadata → instance id), include it in the PK, and filter on it in the SQL. Then purge old runs on a schedule. |
| Store the date | Also stage `CreationDate` and add `and i.creation_date between #from and #to`. |

The same idea applies to concurrency: two simultaneous calls for the same emp_id currently share rows.

---

## 4. ATP Adapter fundamentals (for any future use case)

### 4.1 The connection
The ATP adapter connects over **JDBC with SSL (mTLS) using the database wallet**. Typical connection setup:
| Field | What to give |
|---|---|
| Service name | One of the TNS aliases in the wallet's `tnsnames.ora`, e.g. `mydb_tp` (transactional, good for OIC DML), `mydb_low`, `mydb_high` |
| Security policy | JDBC over SSL |
| Wallet | The `Wallet_<db>.zip` downloaded from the ATP console |
| Wallet password | Set when you downloaded the wallet |
| DB username / password | The schema user that owns (or has grants on) your tables |

A database with a **private endpoint** (not reachable from the internet) needs the **Connectivity Agent** or a private endpoint setup on the OIC side.

Common connection errors: wrong service name, expired wallet, wrong wallet password, user locked, or the table belonging to another schema without a grant.

### 4.2 The five invoke operations (from your dropdown screenshot)
| Operation | Use it when | Example |
|---|---|---|
| **Perform an Operation On a Table**: Insert / Update / Merge / Select | Simple CRUD on one table (or parent-child tables); **bulk** collection writes | Staging API data (our `saveInvoices`, `saveInvLines`) |
| **Run a SQL Statement** | Ad-hoc SELECT with joins, aggregation, subqueries; or a one-off DML statement with bind params | Our `queryInvoices`; `DELETE` for purge |
| **Invoke a Stored Procedure** | Complex logic, many statements in **one transaction**, validations, returning OUT params or ref cursors. Best performance for heavy work. | `PKG_AR.PROCESS_RUN(p_run_id)` that validates, transforms, and returns results |
| **Select AI for SQL** | Natural language → SQL, generated by the database's AI profile | "total invoice amount per site last month" |
| **Cloud AI Vector Search** | Similarity search on vector embeddings (RAG-style use cases) | Find documents similar to a question |

The ATP adapter can also be a **trigger** (polling a table for new or changed rows) in scheduled/event-style designs, e.g. "every new row in a staging table → push to Fusion".

### 4.3 Decision guide
```
Need to store/receive a list of rows into ONE table?  → Table Operation (Insert or Merge, bulk)
Need to READ with joins/aggregation?                  → Run SQL Statement (with #binds)
Need multi-step logic, all-or-nothing transaction?    → Stored Procedure
Re-runs possible / data might already exist?          → MERGE (needs a primary key)
Data is only for this run?                            → add RUN_ID / purge strategy
```

### 4.4 Transactions
Each ATP invoke **commits on its own**. OIC does **not** roll back earlier invokes if a later step fails. If the integration dies after `saveInvoices` but before `saveInvLines`, the headers stay committed. That's another reason **Merge (idempotent)** plus re-run is the standard recovery strategy. If you need all-or-nothing, put the logic in a **stored procedure**.

---

## 5. Performance and design improvements

Number of calls today, for N invoices with ~1 page of lines each:
`ceil(N/25)` header calls + `ceil(N/25)` header merges + **N line calls + N line merges** + 1 query

For N = 2,000 invoices that's about **4,000+ outbound calls**, which will likely blow the sync timeout.

| Improvement | Effect |
|---|---|
| `limit=500` on both REST calls | Up to 20× fewer pages |
| **`expand=receivablesInvoiceLines`** on the header call (with `fields=CustomerTransactionId,BillToCustomerName,BillToSite;receivablesInvoiceLines:CustomerTransactionLineId,LineNumber,Description,Quantity,UnitSellingPrice`) | Headers **and** their lines in one call. Removes the for-each REST calls entirely. Then a single parent-child table operation, or two bulk merges, per page. |
| Make it asynchronous (or scheduled) for big volumes | Avoids the sync timeout. The caller gets results later (callback, or a second "get results by run id" API). |
| BIP report instead of REST for bulk extraction | For really large volumes, a BI Publisher report (run from OIC) beats paging through REST. |
| Scope + fault handler | Catch REST or ATP failures, log them, return a proper error response. |

---

## 6. Reusable blueprint: building any "REST → ATP → SQL" integration

1. **Design the tables first.** Decide the PK (include a tenant/run/emp id), FK columns, and data types matching the source (NUMBER for ids/amounts, DATE/TIMESTAMP for dates, VARCHAR2 sized generously).
2. **Create the ATP connection** (wallet, service `_tp`, user) and test it.
3. **Trigger:** define the params and a realistic response sample.
4. **Assign:** prime loop variables (`hasMore='true'`, `offset='0'`), copy inputs, set the run id.
5. **While (hasMore):** REST invoke with `fields`, `onlyData=true`, `limit`, `offset` (plus `REST-Framework-Version: 2` if you use an advanced `q`). Include `count`/`hasMore` in the sample.
6. **Bulk Merge** the page into ATP (collection → collection).
7. If there are children: **for-each → reset the inner loop variables → inner while → child REST → bulk Merge, with the FK from the loop variable.** Or better: use `expand`.
8. **Advance pagination:** `hasMore = response hasMore`, `offset = offset + count` (inner first, then outer).
9. **Run SQL** with `#binds` and aliased columns. Always filter by your tenant/run id.
10. **Map** the result to the response. Add **cleanup** (purge by run id) and a **fault handler**.

---

## 7. Interview Q&A

**Q1. Why stage data in ATP instead of aggregating in the mapper?**
SQL does joins and aggregation natively and efficiently. XSLT grouping across paginated, nested data is complex and error-prone. ATP also holds state across loop iterations and runs.

**Q2. Insert vs Merge in the ATP adapter?**
Insert fails with ORA-00001 if the PK already exists. Merge upserts on the primary key, so it's idempotent and re-runnable. Merge **requires a PK** on the table.

**Q3. Why is `saveInvoices` outside the for-each?**
It maps the whole `items` collection to the table collection, so it's one bulk DB call per page instead of one per row.

**Q4. What happens if you don't reset `vLineHasMore`/`vLineOffset` inside the for-each?**
Only the first invoice's lines load. Later invoices either skip the inner loop (`hasMore` is already 'false') or start at the wrong offset.

**Q5. How does Fusion REST pagination work?**
`limit` (default 25, max 500) and `offset` (zero-based) in the request; `count`, `hasMore`, `offset`, `limit` in the response. Loop while `hasMore` is true, with `offset += count`.

**Q6. Why the `REST-Framework-Version: 2` header?**
The `q` expression `CreationDate BETWEEN '…' AND '…'` needs the advanced query syntax, which is available from framework version 2. Version 1 supports only simple `attr=value` pairs.

**Q7. Difference between `q` and `finder`?**
`q` is an ad-hoc filter expression on any queryable attribute. A `finder` is a named, predefined query with bind variables (`finder=Name;var=val`), usually optimized by Oracle. When both are given, both apply.

**Q8. What do `fields` and `onlyData` do?**
`fields` limits which attributes come back. `onlyData=true` removes the HATEOAS `links`. Both shrink the payload and speed up the call.

**Q9. How do you call a child resource?**
`/parentResource/{parentId}/child/childResource`, with `{parentId}` as a template param mapped from the loop's current item.

**Q10. The lines response has no invoice id. How do you populate `TRX_ID` in the lines table?**
Map it from the for-each variable `currInvoice/CustomerTransactionId`.

**Q11. What does `#customer` mean in the SQL?**
A bind parameter. The ATP adapter turns it into a request element you map. Use binds instead of string concatenation to prevent SQL injection and allow plan reuse.

**Q12. Why is `emp_id` in the PK, the join, and the WHERE?**
Many users share the tables and the same source data. `emp_id` isolates each user's rows. Leaving it out of the join multiplies amounts.

**Q13. Why `nvl(l.qty, 1)`?**
Lines with a null quantity would make the product null, and `SUM` would ignore them. `nvl` makes them count as qty 1.

**Q14. (Tricky) Find the bug in this integration.**
The final SQL doesn't filter by date range or run, so old data from earlier runs for the same customer gets summed. Fix with a run id, a purge before load, or by staging and filtering on the creation date.

**Q15. (Tricky) The integration failed halfway. What's in the DB, and how do you recover?**
Each ATP invoke commits on its own, so the pages processed so far remain. Because every write is a Merge, you can safely resubmit. For strict all-or-nothing, move the logic into a stored procedure or use a run-id plus cleanup strategy.

**Q16. (Tricky) 5,000 invoices. What breaks, and how would you redesign it?**
Thousands of per-invoice calls push a sync integration past its timeout. Redesign with `limit=500` and `expand=receivablesInvoiceLines`, make it async or scheduled, or extract with a BIP report and process in bulk (stored procedure).

**Q17. Which ATP operation would you choose for: (a) loading 500 rows, (b) a report-style query, (c) validate + transform + load as one unit?**
(a) Table operation, Insert or Merge, bulk. (b) Run a SQL Statement. (c) Invoke a Stored Procedure.

**Q18. What's in an ATP adapter connection?**
Service name (TNS alias from the wallet, e.g. `_tp`), the wallet zip and its password, the DB user and password, security policy JDBC over SSL. Private endpoints need the connectivity agent or a private endpoint setup.

**Q19. Why does the while condition compare to the string `'true'`?**
OIC variables are strings by default, and the JSON boolean becomes the text `true` in OIC's XML, so the comparison is string to string.

**Q20. Why must the REST response sample contain `count` and `hasMore`?**
OIC builds the schema only from the sample. Fields that aren't in the sample can't be mapped, so the pagination assigns would have nothing to read.

---

## 8. One-line summary to remember

> **Page through Fusion with `hasMore`/`offset` → bulk-MERGE each page into PK-keyed ATP tables (carrying the parent id from the loop) → let one bind-parameterized SQL do the join and aggregation → map the rows back to the caller.**