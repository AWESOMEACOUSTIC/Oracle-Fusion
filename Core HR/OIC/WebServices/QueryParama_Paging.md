# Query Parameters & Paging

--- 

## 1. The idea in one minute

**Query parameters** are the **options you add after `?`** in a URL to say *how* you want the data: filter it, sort it, pick fields, or take it page by page.

```
/invoices?q=Supplier='Acme Corp'&fields=InvoiceNumber,InvoiceAmount&orderBy=InvoiceDate:desc&limit=50&offset=0
          └────── filter ───────┘ └──────── choose columns ───────┘ └──── sort ─────────┘ └─── paging ───┘
```

Rules of the syntax: start with **`?`**, write **`name=value`**, join with **`&`**.

**Paging** is how APIs hand you a big list **in small pieces**, like reading a book **one page at a time** instead of photocopying all 800 pages at once. You ask for "25 items starting at item 0", then "25 starting at 25", and keep going until the server says **"no more"**.

---

## 2. Fusion REST query parameters (the ones you'll use)

| Parameter | What it does | Example |
|---|---|---|
| **`q`** | **Filter** rows by attribute values | `q=InvoiceNumber='INV-7781'` |
| **`fields`** | Return only **these attributes** (smaller payload) | `fields=InvoiceNumber,InvoiceAmount,Supplier` |
| **`expand`** | Include **child resources** in the same response | `expand=invoiceLines` or `expand=all` |
| **`onlyData`** | `true` = drop the `links` from the response | `onlyData=true` |
| **`limit`** | **Page size**: how many items to return | `limit=100` |
| **`offset`** | **Starting position** (0 = first item) | `offset=100` → items 101–200 |
| **`totalResults`** | `true` = also return the **total count** of matches | `totalResults=true` |
| **`orderBy`** | **Sort** (`:asc` default, `:desc`) | `orderBy=LastUpdateDate:desc` |
| **`finder`** | Use a **predefined named search** with bind variables | `finder=<FinderName>;<Var>=<value>` (e.g. `PrimaryKey`) |

### The `q` filter
- Simple equality: `q=PersonNumber='100234'`
- Several conditions: `q=Supplier='Acme Corp' and InvoiceAmount > 10000`
- Wildcards: `q=LastName LIKE 'Pan%'`
- Delta (changes since last run): `q=LastUpdateDate > '<last run timestamp>'`

The exact operators supported depend on the **`REST-Framework-Version`** header (newer versions support richer expressions such as `and`, `or`, `LIKE`, comparisons). Send the version you tested with.

### `fields` with children
`fields=PersonNumber,DisplayName;names:FirstName,LastName` → worker fields plus selected fields from the `names` child. Combine with `expand` to control payload size.

---

## 3. Paging in Fusion REST: how it works

Every **collection** response carries paging info:

```json
{
  "items": [ ... 25 invoices ... ],
  "count": 25,          // items in THIS page
  "hasMore": true,      // are there more pages?
  "limit": 25,          // page size used
  "offset": 0,          // where this page started
  "totalResults": 89,   // only if you sent totalResults=true
  "links": [ ... ]
}
```

| Fact | Detail |
|---|---|
| **Default page size** | **25** if you don't send `limit` |
| **Upper cap** | For most resources the server caps rows per request at **around 500** (it may return fewer than you asked) |
| **Next page** | `offset = offset + limit` (or + `count`) |
| **Stop when** | `hasMore = false` |
| **Order** | With `limit/offset`, results **aren't guaranteed to be ordered**; use **`orderBy`** for consistent pages |
| **`totalResults`** | Optional; costs extra work on the server, so only ask when you need it |

```
Page 1: GET /invoices?limit=100&offset=0    → count=100, hasMore=true
Page 2: GET /invoices?limit=100&offset=100  → count=100, hasMore=true
Page 3: GET /invoices?limit=100&offset=200  → count=37,  hasMore=false  ✅ stop
```

---

## 4. Building a paging loop in OIC 3

```
Assign       offset = 0, pageSize = 200, hasMore = "true", loopCount = 0
While        hasMore = "true"  and  loopCount < 500           ← safety guard!
 ├─ Invoke   GET /invoices?q=...&orderBy=InvoiceId&limit={pageSize}&offset={offset}&onlyData=true
 ├─ For-Each item in response.items
 │    └─ process / map / write to file (Stage File append) ...
 ├─ Assign   offset    = offset + response.count               ← advance by what you actually got
 │           hasMore   = response.hasMore
 │           loopCount = loopCount + 1
End While
```

How the pieces map to OIC:
- **Query params** are defined in the REST adapter wizard (request parameters page) → mapped via **`query_parameters`** in the mapper. (HCM/ERP adapters expose similar options for their business objects.)
- **Variables** (`offset`, `hasMore`, ...) are created with **Assign** at integration level so they're visible inside the loop.
- **While** condition: `hasMore` comes from JSON as a boolean; compare it consistently (e.g. as the string `'true'`, or with XPath `true()`), and test that the loop actually exits.
- For big volumes, **append each page to a file** with Stage File rather than holding everything in memory.

### OIC REST trigger with your own query params
You can expose your own query parameters too, e.g. `GET /employees?department=Finance&status=ACTIVE&limit=50`. Define them on the trigger's request parameters page; inside the flow they're available under the trigger's query parameters.

---

## 5. Mapping to Oracle Fusion business requirements

| Requirement | Query params used |
|---|---|
| **HCM:** Find a worker by Person Number | `q=PersonNumber='100234'&fields=PersonId,PersonNumber,DisplayName&onlyData=true` |
| **HCM:** Sync all workers changed since last run to the LMS | `q=LastUpdateDate > '<lastRun>'`, `orderBy`, `limit`/`offset` loop; store `lastRun` in a **schedule parameter** |
| **HCM:** Show a manager's direct reports in a portal | Filter by manager, `limit=50`, page as the user scrolls |
| **P2P:** Supplier portal lists one supplier's unpaid invoices | `q=Supplier='Acme Corp' and ...`, `fields=` (only what the screen shows), `orderBy=InvoiceDate:desc` |
| **P2P:** Get an invoice with its lines in one call | `q=InvoiceNumber='INV-7781'&expand=invoiceLines` |
| **O2C:** Nightly sync of AR transactions created today to CRM | `q=` on creation/update date + paging loop |
| **Any:** Count records for a reconciliation report | `totalResults=true&limit=1` |

> ⚠️ If a paging loop would run over **tens of thousands** of rows, step back: **HCM Extracts, BIP or BICC** are usually the better outbound tools (see guide 03).

---

## 6. Key points to remember

1. Query params go after **`?`**, as **`name=value`**, joined with **`&`**.
2. Fusion's main ones: **`q`** (filter), **`fields`**, **`expand`**, **`onlyData`**, **`limit`**, **`offset`**, **`totalResults`**, **`orderBy`**, **`finder`**.
3. **Default page size is 25**; most resources cap at **~500** per request.
4. Keep paging while **`hasMore = true`**; advance **`offset`** each loop.
5. Use **`orderBy`** on a stable key so pages are consistent.
6. **Advance by `count`** (what you actually received) so a server-capped page doesn't make you skip rows.
7. Always add a **max-iterations guard** to While loops.
8. Use **`fields` + `onlyData=true`** to shrink payloads (fewer bytes, fewer messages).
9. In OIC, query params map via **`query_parameters`**; the REST adapter **URL-encodes values automatically**, so map **unencoded** values.
10. REST paging is for **moderate** volumes; huge outbound volumes → extracts/BIP/BICC.

---

## 7. Edge cases

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | **No `limit` sent** | You only get **25 rows**, and the integration silently processes 25 of 5,000 | Always page; check `hasMore` |
| 2 | **Asked for `limit=1000`, server returns 500** | If you add 1,000 to the offset, you **skip 500 rows** | Advance by `count` (or the `limit` echoed in the response) |
| 3 | **Data changes while paging** (new rows inserted) | Rows shift between pages → **duplicates or skipped rows** | `orderBy` a stable key, and filter to a fixed window (e.g. `LastUpdateDate` ≤ run start time) |
| 4 | **No `orderBy`** | Pages aren't guaranteed to be ordered → inconsistent results | Always sort when paging |
| 5 | **While loop never ends** (`hasMore` compared wrongly, e.g. boolean vs string) | Runs until the **6-hour** limit; burns messages | Max-iterations counter; test the exit condition |
| 6 | **Double encoding** (you encode `'Acme Corp'` → `%27Acme%20Corp%27`, and OIC encodes it again) | Filter fails / returns nothing | Map **raw** values; the REST adapter encodes them |
| 7 | **Quotes inside values** (`O'Brien`, `Mc'Donald Supplies`) | Broken `q` syntax → 400 | Escape the quote per the API's rules; test with such names |
| 8 | **Date/time format and time zone in `q`** | Missed or duplicated delta records | Use the format the resource expects; store last-run in UTC; overlap slightly and de-duplicate |
| 9 | **`expand=all` on big objects** | Huge, slow responses | Expand only the children you need, use `fields` |
| 10 | **`totalResults=true` on every page** | Extra server work for nothing | Ask once (or never) |
| 11 | **Delta updates last-run date even when the run failed** | Changes are lost forever | Update the schedule parameter **only after success** |
| 12 | **Paging through 200,000 rows** via REST | Slow, throttling (429), message cost, time limits | Use HCM Extract / BIP / BICC instead |

---

## 8. Scenario-based interview Q&A

**Q1. How does pagination work in Fusion REST APIs?**
> Collection responses return one page at a time. You control it with `limit` (page size, default 25, capped around 500 for most resources) and `offset` (start position). The response includes `items`, `count`, `hasMore`, `limit` and `offset`. Keep requesting with an increased offset until `hasMore` is false. Add `orderBy` so the pages are consistent.

**Q2. Design an OIC integration that reads all invoices updated since the last run.**
> A scheduled integration with a schedule parameter `lastRunTime`. Assign `offset=0`, `hasMore=true`, a page size and a loop counter. While `hasMore` is true (and the counter is under a max), invoke Fusion invoices with `q=LastUpdateDate > lastRunTime`, `orderBy` on a stable key, `limit`, `offset`, `onlyData=true` and only the needed `fields`. For-each item, transform and append to a file or call the target. Then advance offset by `count` and update `hasMore`. At the end, if everything succeeded, set `lastRunTime` to the run's start time.

**Q3. Your integration "only ever processes 25 records". What's wrong?**
> It isn't paging: it makes one call without `limit`/`offset`, so Fusion returns the default page of 25. Fix: a While loop on `hasMore` with `limit` and `offset`.

**Q4. You requested `limit=1000` but records are missing. Why?**
> The server caps the page size (around 500 for most resources), so each call returns fewer than 1,000. If the loop adds 1,000 to the offset, half the rows are skipped. Advance by the `count` actually returned, or use a page size within the cap.

**Q5. What's the difference between `fields` and `expand`?**
> `fields` picks which attributes to return (fewer columns, smaller payload). `expand` adds child resources (e.g. invoice lines) into the parent's response, saving extra calls. Use them together: expand only the children you need, and limit fields on both.

**Q6. Which query params reduce payload size and why does it matter in OIC?**
> `fields` (fewer attributes), `onlyData=true` (no links), avoiding `expand=all`, and sensible page sizes. Smaller payloads are faster, use less memory, and consume fewer OIC messages, since large payloads count as more than one message.

**Q7. While paging, new records got inserted and you saw duplicates. Why and how to fix?**
> Offset-based paging is positional; inserts shift rows between pages, so some rows show up twice or get skipped. Fix: `orderBy` a stable key, filter to a fixed window (e.g. `LastUpdateDate` up to the run's start time), and make processing idempotent so duplicates are harmless.

**Q8. When would you NOT use REST paging to get data out of Fusion?**
> For large volumes, e.g. a full worker extract for a payroll vendor or all GL lines for a warehouse. Hundreds of REST pages are slow, risk throttling and the time limits, and burn messages. HCM Extracts, BI Publisher or BICC are designed for bulk outbound.

**Q9. Should you URL-encode the value of `q` before mapping it in OIC?**
> No. The REST adapter encodes query parameter values automatically; encoding them yourself causes double encoding and broken filters. Map the raw value.

---

## 9. Cheat sheet

```
?name=value&name2=value2
q=filter · fields=columns · expand=children · onlyData=true (no links) · orderBy=Attr:desc
limit=page size (default 25, cap ~500) · offset=start · totalResults=true (count) · finder=named search
LOOP: offset=0 → While hasMore (AND counter<max) → GET → process items → offset += count → hasMore = resp.hasMore
Always orderBy when paging · advance by COUNT · guard the While · update lastRun ONLY on success
OIC: query_parameters in mapper · adapter auto-encodes → map raw values
Huge volume → Extract / BIP / BICC, not REST paging
```

---

## 10. Hands-on (45 min)

1. **Postman:** `GET .../invoices` with no params → note `count` = 25 and `hasMore`.
2. Try `limit=5&offset=0`, then `offset=5`, then `offset=10`. Watch `hasMore` flip at the end.
3. Add `totalResults=true` and compare with your manual count.
4. Add `fields=InvoiceNumber,InvoiceAmount&onlyData=true` and compare the response size.
5. Add `q=InvoiceAmount > 1000` and `orderBy=InvoiceAmount:desc`.
6. **OIC:** build `DEMO_PAGE_INVOICES` (scheduled): the While-loop pattern from section 4, with `limit=5` so you can see several iterations, a Logger line per page (offset, count, hasMore), and a loop-count guard. Run it and read the activity stream.
