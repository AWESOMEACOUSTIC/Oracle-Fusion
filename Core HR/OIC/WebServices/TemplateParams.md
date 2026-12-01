# Template Parameters (Path Parameters)

---

## 1. The idea in one minute

A **template parameter** is a **blank inside the URL path** that you fill in with a value to point at **one specific record**.

Analogy: a **house address**.
`/city/{cityName}/street/{streetName}/house/{houseNumber}`
→ `/city/Bhubaneswar/street/MG-Road/house/42`

The pattern (the "template") never changes; you just fill in the blanks.

In REST:
```
Template:  /fscmRestApi/resources/11.13.18.05/invoices/{invoiceId}
Filled:    /fscmRestApi/resources/11.13.18.05/invoices/300000123456789
```

- Written with **curly braces `{ }`** in API docs and in OIC.
- Also called **path parameters** (OpenAPI uses the word *path*; OIC uses *template*). **Same thing.**

---

## 2. Template params vs query params (the core comparison)

| | **Template (path) parameter** | **Query parameter** |
|---|---|---|
| Where | **Inside the path** | **After `?`**, joined with `&` |
| Example | `/invoices/{invoiceId}` | `/invoices?q=InvoiceNumber='INV-7781'&limit=50` |
| Purpose | **Identify** a specific resource | **Filter, sort, page, shape** the result |
| Required? | **Yes**: the URL is incomplete without it | **Usually optional** |
| Typical answer | **One** record (singular resource) | **A list** (collection) |
| Missing value | URL breaks → 404 or a **different** resource | You just get unfiltered/default results |
| Analogy | House address | "Show me only red houses, 10 per page" |

> 💡 **One-liner:** *Template params say **which** resource; query params say **how** you want it.*

---

## 3. Template params in Oracle Fusion REST

Fusion paths are full of template params, especially for **child resources**:

```
/hcmRestApi/resources/11.13.18.05/workers/{workersUniqID}
/hcmRestApi/resources/11.13.18.05/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}
/hcmRestApi/resources/11.13.18.05/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}/child/assignments/{assignmentsUniqID}

/fscmRestApi/resources/11.13.18.05/invoices/{invoiceId}
/fscmRestApi/resources/11.13.18.05/invoices/{invoiceId}/child/invoiceLines/{invoiceLinesUniqID}
```

### ⚠️ The big Fusion gotcha: "UniqID" is not the business key
- Your source system knows the **Person Number** (e.g. `100234`) or **Invoice Number** (`INV-7781`).
- The path needs `workersUniqID` / `invoiceId`: **system-generated keys** (for some HCM resources, an encoded/hashed value that also carries an effective date).
- So you usually need **two steps**:

```
Step 1: GET /workers?q=PersonNumber='100234'         ← query param (find it)
        → response gives the worker's unique ID / "self" link
Step 2: PATCH /workers/{workersUniqID}/child/...     ← template param (act on it)
```

Tip: the response's **`links`** array (`self` / `canonical`) already contains the full URL with the IDs filled in. Many developers use that link directly.

---

## 4. Template params in OIC 3

### 4.1 Calling an API (REST adapter as **invoke**)
1. In the wizard, enter the **relative resource URI** with braces: `/invoices/{invoiceId}`.
2. OIC detects `invoiceId` automatically and lists it under **template parameters** (you can set the data type).
3. In the **mapper**, you'll see a `template_parameters` element with `invoiceId` underneath. Map a source value (e.g. a variable from a previous GET) into it.

### 4.2 Exposing an API (REST adapter as **trigger**)
1. Relative URI: `/employees/{personNumber}`.
2. Callers hit `.../employees/100234`.
3. Inside the flow, `personNumber` is available from the trigger's template parameters to use in maps, Switch conditions, etc.
4. Template params are defined by the URI on the basic page and **can't be edited separately**: change the URI to change them.

### 4.3 Things the OIC docs warn about
- Template/query params typed **directly into the connection URL** do **not** show up in the mapper. Define them in the **endpoint wizard** if you need to map values.
- You can override the whole endpoint at runtime (absolute endpoint URI property), but then **you** must supply the fully built URL with concrete path and query values.

---

## 5. Mapping to Oracle Fusion business requirements

| Requirement | Template param flow |
|---|---|
| **HCM:** AD sends back the new user's email; update the worker's work email in Fusion | GET worker by Person Number (query) → take `workersUniqID` → PATCH `/workers/{workersUniqID}/child/emails/{EmailAddressId}` (template) |
| **HCM:** Expose an API so the IT helpdesk can fetch an employee's manager | OIC trigger `GET /employees/{personNumber}/manager` → OIC queries Fusion → returns manager details |
| **P2P:** Supplier portal fetches one invoice's lines | GET invoice by number (query) → `GET /invoices/{invoiceId}/child/invoiceLines` (template) |
| **P2P:** Update the description on a specific invoice | PATCH `/invoices/{invoiceId}` |
| **O2C:** CRM opens one AR transaction's details | `GET /receivablesInvoices/{CustomerTransactionId}` (ID from an earlier search) |

---

## 6. Key points to remember

1. Template param = **value inside the URL path** in `{braces}`; also called **path parameter**.
2. It **identifies one resource**; query params **filter/shape** results.
3. Template params are **mandatory**; the URL is broken without them.
4. In Fusion, path IDs are **system keys** (`workersUniqID`, `invoiceId`), not business keys: **query first, then act**.
5. Fusion child resources chain several template params: `/parent/{id}/child/child/{id}`.
6. The `links` (`self`/`canonical`) in a response contain ready-made URLs with IDs filled in.
7. In OIC, braces in the relative URI → auto-detected → mapped via **`template_parameters`**.
8. Params typed into the **connection URL** don't appear in the mapper.

---

## 7. Edge cases

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | **Empty template value** (`/invoices/` + nothing) | URL may resolve to the **collection** → a GET can return a list instead of one record, or a 404; worse with PATCH/DELETE | Validate the value isn't empty before invoking (Switch) |
| 2 | **Business key used instead of system ID** (`/invoices/INV-7781`) | **404** (or wrong record) | Look up the system ID first with a query |
| 3 | **Special characters** in the value (space, `/`, `#`, `,`) | URL breaks or points elsewhere | Values must be URL-encoded; test IDs with special characters |
| 4 | **HCM effective-dated unique IDs** | The ID tied to one effective date may not match the record you expect | Take the ID/link from a fresh GET as of the right date |
| 5 | **Stale ID** (record deleted/merged since you read it) | 404 | Treat as "not found", log and notify |
| 6 | **Case sensitivity** in the path (`/Invoices` vs `/invoices`) | 404 | Copy resource names exactly from the docs |
| 7 | **Sensitive data in the path** (e.g. national ID as a template param) | It ends up in logs and access records | Don't put sensitive values in URLs; use POST body or internal IDs |
| 8 | **Wrong data type** (int vs string) in the OIC wizard | Leading zeros dropped (`00123` → `123`) | Define IDs as **string** unless they're genuinely numeric |

---

## 8. Scenario-based interview Q&A

**Q1. What's the difference between a template parameter and a query parameter?**
> A template (path) parameter is part of the URL path, like `/invoices/{invoiceId}`, and identifies one specific resource; it's mandatory. A query parameter comes after `?`, like `?q=...&limit=50`, and filters, sorts or pages the results; it's usually optional. Template says which resource, query says how you want it.

**Q2. The source system sends a Person Number. You need to update that worker's email in Fusion via REST. How?**
> Two steps. First query `workers` with a `q` filter on PersonNumber to find the worker and get its unique ID (or self link) and the email child ID. Then PATCH the email child resource using those IDs as template parameters. Fusion paths need system keys, not business keys, so you can't put the Person Number straight in the path.

**Q3. How do template parameters work in the OIC REST adapter?**
> You write them in curly braces in the relative resource URI, e.g. `/employees/{personNumber}`. OIC detects them automatically and shows them under template parameters; in the mapper they appear under `template_parameters`, where you map values. For a trigger, callers fill them in the URL and the flow reads them from the trigger request.

**Q4. You put the template value directly in the connection URL and can't see it in the mapper. Why?**
> Values hard-coded in the connection URL aren't exposed to the mapper. Parameters must be defined in the adapter endpoint wizard (the relative URI and the parameters page) to be mappable.

**Q5. What happens if a template parameter value is empty at runtime?**
> The URL collapses to the parent path, e.g. `/invoices/` instead of `/invoices/123`. A GET might return the whole collection instead of one invoice, and an update or delete could fail or hit the wrong target. I validate mandatory values with a Switch before the invoke and raise a clear business fault if they're missing.

**Q6. You're designing an OIC API for HR: "get employee details". Template or query param for the Person Number?**
> Template: `GET /employees/{personNumber}`, because it identifies one specific employee. I'd use query params for optional filters, e.g. `GET /employees?department=Finance&status=ACTIVE&limit=50`.

---

## 9. Cheat sheet

```
TEMPLATE / PATH PARAM = blank inside the path in {braces} → identifies ONE resource → mandatory
QUERY PARAM           = after ? joined by &               → filter / sort / page   → optional
Fusion: path needs SYSTEM keys (workersUniqID, invoiceId) → QUERY by business key first, then act
Child chain: /workers/{id}/child/workRelationships/{id}/child/assignments/{id}
OIC: {param} in relative URI → auto-detected → mapper: template_parameters
Connection-URL params ≠ mappable
Validate: not empty · string type for IDs · URL-safe values
```

---

## 10. Hands-on (30 min)

1. **Postman:** `GET .../invoices?limit=1` → copy the `InvoiceId` → `GET .../invoices/{that id}` → then `GET .../invoices/{id}/child/invoiceLines`.
2. Compare with `GET .../invoices?q=InvoiceNumber='<that number>'`. Notice: the template version returns **one object**, the query version returns an **`items` array**.
3. **OIC:** build `DEMO_GET_INVOICE` with a REST trigger `GET /invoice/{invoiceId}` that invokes Fusion `GET /invoices/{invoiceId}` (map trigger template param → invoke template param) and returns the invoice number, supplier and amount.
4. Call it with an empty or invalid ID and observe what happens. Then add validation.
