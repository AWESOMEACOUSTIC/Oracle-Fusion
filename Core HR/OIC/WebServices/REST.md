# Web Services, APIs & REST

---

## 1. The idea in one minute

Think of a **restaurant**:
- You (the **client**) don't walk into the kitchen (the **server / Fusion database**).
- You read the **menu** (the **API documentation**), tell the **waiter** what you want (the **request**), and the waiter brings back your food (the **response**).
- The waiter only accepts orders in a fixed format: dish name, quantity, table number. That fixed format is the **contract**.

An **API** (Application Programming Interface) is that waiter + menu: a defined way for one program to ask another program for something.
A **web service** is an API you call **over the network using HTTP**.
**REST** is the most popular **style** of building web services: simple URLs, HTTP verbs and (usually) JSON.

---

## 2. API vs Web Service vs REST

| Term | Meaning | Example |
|---|---|---|
| **API** | Any defined interface one program uses to talk to another | A Java library method, a Fusion REST endpoint, a database driver |
| **Web service** | An API exposed **over a network (HTTP)** | Fusion `workers` REST API, Fusion `ErpIntegrationService` SOAP service |
| **REST** | An **architectural style** for web services, built on resources + HTTP methods | `GET /hcmRestApi/resources/11.13.18.05/workers` |
| **SOAP** | A **protocol** for web services using XML envelopes + a WSDL contract | `submitESSJobRequest` *(you'll cover this later)* |

> **All web services are APIs, but not all APIs are web services.**

---

## 3. Structure of a web service call (the anatomy)

Every REST call has the same six parts. Learn these and you can read any API.

```
POST  https://abcd.fa.ocs.oraclecloud.com/hcmRestApi/resources/11.13.18.05/workers?onlyData=true
│      │                                  │                                  │        │
│      └── Base URL (host)                └── Resource path                  │        └── Query params
└── HTTP method                                                              └── Resource

Headers:
  Authorization: Basic ZGV2X2ludGVncmF0aW9uOi4uLg==
  Content-Type: application/json
  Accept: application/json
  REST-Framework-Version: 4

Body:
  { "names": [ { "FirstName": "Aesh", "LastName": "Kumar", ... } ], ... }
```

| Part | What it is | Fusion example |
|---|---|---|
| **1. Method (verb)** | What you want to do | `GET`, `POST`, `PATCH`, `DELETE` |
| **2. Endpoint URL** | *Where* the resource lives = base URL + path | `https://<host>/fscmRestApi/resources/11.13.18.05/invoices` |
| **3. Path / template params** | Values **inside** the path that identify one record | `/invoices/{invoiceId}` → `/invoices/300000123456789` |
| **4. Query params** | Filters and options **after `?`** | `?q=InvoiceNumber='INV-7781'&limit=50` |
| **5. Headers** | Metadata about the request | `Authorization`, `Content-Type`, `Accept`, `REST-Framework-Version`, `Effective-Of` |
| **6. Body (payload)** | The data you send (POST/PUT/PATCH) | JSON with invoice header and lines |

And the **response** has three parts:

| Part | Example |
|---|---|
| **Status code** | `200 OK`, `201 Created`, `400 Bad Request`... *(see guide 05)* |
| **Response headers** | `Content-Type: application/json`, `Location` |
| **Response body** | The record(s) you asked for, or an error message |

---

## 4. What makes an API "RESTful" (the principles)

| Principle | Plain meaning | How Fusion follows it |
|---|---|---|
| **Resources** | Everything is a "thing" with a URL (a noun, not a verb) | `/workers`, `/invoices`, `/receivablesInvoices` |
| **Uniform interface** | Use standard HTTP methods for actions | GET = read, POST = create, PATCH = update, DELETE = remove |
| **Stateless** | Each request carries everything needed (incl. credentials). Server remembers nothing between calls. | You send `Authorization` on every call |
| **Representations** | A resource is sent as JSON (or XML) | Fusion REST returns JSON |
| **Hierarchy (parent → child)** | Child resources live under their parent | `/workers/{id}/child/workRelationships/{id}/child/assignments/{id}` |
| **Hypermedia links (HATEOAS)** | Responses contain links to related resources | Every Fusion item has a `links` array (`self`, `canonical`, `child`) |
| **Cacheable** | Responses can be cached when appropriate | Less relevant in OIC integrations |

### Collection vs singular resource
- **Collection** = a list: `GET /invoices` → many invoices (paged)
- **Singular** = one item: `GET /invoices/300000123456789` → one invoice

---

## 5. Oracle Fusion REST APIs: how the URLs look

```
https://<pod>.fa.<region>.oraclecloud.com / <pillar>RestApi / resources / 11.13.18.05 / <resource>
```

| Pillar | API root | Example resources |
|---|---|---|
| **HCM** | `/hcmRestApi/resources/11.13.18.05/` | `workers`, `absences`, `elementEntries`, `publicWorkers` |
| **ERP / SCM (Financials, Procurement)** | `/fscmRestApi/resources/11.13.18.05/` | `invoices`, `receivablesInvoices`, `suppliers`, `journalBatches`, `purchaseOrders` |
| **CX / CRM** | `/crmRestApi/resources/11.13.18.05/` | `accounts`, `contacts`, `opportunities` |

- `11.13.18.05` is the **resource version**. It stays the same across quarterly updates; it isn't the release number.
- The **`REST-Framework-Version`** header controls behaviour such as query syntax and newer features. If you don't send it, the server picks a default. Pin it explicitly in integrations so behaviour doesn't change silently.
- Fusion has special **content types** for some calls, e.g. `application/vnd.oracle.adf.resourceitem+json` for item updates (you'll see it in the HCM date-effective examples).
- Adding `/describe` to a resource URL returns its **metadata** (attributes, child resources, finders, actions). Handy when the docs aren't enough.

### Date-effective objects in HCM (important!)
HCM objects like **assignments** have history (effective dates). For create/update/delete you send the **`Effective-Of`** header, e.g.

```
PATCH /hcmRestApi/resources/11.13.18.05/workers/{workersUniqID}/child/workRelationships/{PeriodOfServiceId}/child/assignments/{assignmentsUniqID}
Effective-Of: RangeMode=UPDATE;RangeStartDate=2026-12-01
Content-Type: application/vnd.oracle.adf.resourceitem+json

{ "ActionCode": "ASG_CHANGE", "DepartmentName": "Finance" }
```

- `RangeMode=UPDATE` → creates a **new row from that date** (history kept).
- `RangeMode=CORRECTION` → **overwrites** the existing row (fixes a mistake, no new history).

ERP objects like invoices are generally **not** date-effective, so you don't need this header there.

---

## 6. How REST shows up in OIC 3

| Where | What you configure |
|---|---|
| **REST adapter as trigger** | You **expose** your integration as a REST API: relative URI (e.g. `/employees/{personNumber}`), method, query params, request/response JSON samples. |
| **REST adapter as invoke** | You **call** someone else's REST API: connection base URL + security, then in the wizard the relative URI, method, params, headers, payloads. |
| **HCM / ERP Cloud adapters** | They call Fusion REST/SOAP **for you**: you pick a business object (e.g. Workers, Invoices) from a list instead of typing URLs. |
| **Mapper** | Query and template params appear as `query_parameters` / `template_parameters` elements you map values into. |

> 💡 **When to use the REST adapter vs the Fusion adapters?**
> Prefer the **HCM/ERP Cloud adapter** for Fusion objects (business-object browser, Fusion-aware). Use the plain **REST adapter** for third-party APIs, or for a Fusion REST endpoint/feature the Fusion adapter doesn't expose.

---

## 7. Mapping to Oracle Fusion business requirements

| Business requirement | REST call | Notes |
|---|---|---|
| **HCM:** Careers portal checks if a candidate is already an employee | `GET /hcmRestApi/.../workers?q=...` | Read-only lookup; sync |
| **HCM:** Onboarding tool creates one new hire | `POST /hcmRestApi/.../workers` | Returns the new worker with Person Number |
| **HCM:** Transfer an employee to a new department from next month | `PATCH .../assignments/{id}` with `Effective-Of: RangeMode=UPDATE;RangeStartDate=...` | Date-effective update |
| **P2P:** Supplier portal shows invoice status | `GET /fscmRestApi/.../invoices?q=InvoiceNumber='INV-7781'` | Small query |
| **P2P:** Create one urgent invoice from a third-party app | `POST /fscmRestApi/.../invoices` | For **bulk**, use FBDI instead |
| **O2C:** CRM displays a customer's open AR transactions | `GET /fscmRestApi/.../receivablesInvoices?q=...` | Page the results |
| **O2C:** Salesforce sends a new customer account | `POST` to the customer account resource | Check for duplicates first |

**Rule of thumb:** REST = **real-time, low-volume, record-by-record**. Bulk = FBDI / HDL / extracts.

---

## 8. Key points to remember

1. **API** = any program interface; **web service** = API over HTTP; **REST** = a style; **SOAP** = a protocol.
2. A REST call = **method + URL (path + template params + query params) + headers + body** → response = **status + headers + body**.
3. REST resources are **nouns**; the **HTTP method is the verb**.
4. **Stateless:** credentials travel with every request.
5. Fusion REST roots: **`hcmRestApi`**, **`fscmRestApi`**, **`crmRestApi`**, version **`11.13.18.05`**.
6. Pin **`REST-Framework-Version`** in your integrations.
7. HCM date-effective objects need the **`Effective-Of`** header (`UPDATE` keeps history, `CORRECTION` overwrites).
8. Child resources follow `/parent/{id}/child/<childName>/{id}`.
9. Fusion responses include **`links`**; use `onlyData=true` to drop them and shrink payloads.
10. REST is for **real-time, low volume**; use **FBDI/HDL** for bulk.

---

## 9. Edge cases

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | **No `REST-Framework-Version` header** | Server uses a default; query syntax/behaviour may differ from what you tested | Always send the version you tested with |
| 2 | **PATCH an assignment without `Effective-Of`** | Error, or the change lands on an unexpected date | Always send `RangeMode` (+ `RangeStartDate`) for date-effective objects |
| 3 | **`UPDATE` vs `CORRECTION` mixed up** | History overwritten (audit issue) or extra rows created | Agree with HR: correcting a mistake → CORRECTION; real change from a date → UPDATE |
| 4 | **Wrong Content-Type** | `415 Unsupported Media Type` or the body is ignored | Use `application/json` or the Fusion-specific type the docs show |
| 5 | **Using REST for 50,000 records** | Thousands of calls → throttling (429), message-pack cost, 6-hour limit risk | Switch to FBDI/HDL |
| 6 | **Integration user lacks data access** | `200 OK` but **empty `items`** (not an error!) | Check the user's data roles/security profiles |
| 7 | **Unique IDs aren't the business keys** | `workersUniqID` is a system/hashed key, not the Person Number | Query by Person Number first, then use the returned ID/link |
| 8 | **Big responses with links and all children** | Slow, heavy payloads | Use `fields`, `onlyData=true`, and expand only what you need |

---

## 10. Scenario-based interview Q&A

**Q1. What's the difference between an API and a web service?**
> An API is any defined interface that lets one program use another. A web service is an API exposed over a network using HTTP. Every web service is an API, but a Java library method is an API that isn't a web service.

**Q2. Explain the structure of a REST request using a Fusion example.**
> To get an invoice: method `GET`, endpoint `https://<host>/fscmRestApi/resources/11.13.18.05/invoices`, query parameter `q=InvoiceNumber='INV-7781'`, headers `Authorization` and `REST-Framework-Version`, no body. The response has a status code (200), headers, and a JSON body with an `items` array plus paging fields like `count` and `hasMore`.

**Q3. What does "stateless" mean, and how does it affect your OIC design?**
> The server keeps no session between calls; each request must carry everything, including authentication. In OIC the connection adds credentials or tokens on every invoke, and I can't rely on the server remembering a previous call. Things like "where I am in the paging" must be tracked in my own variables (e.g. the offset).

**Q4. You need to transfer an employee to a new department effective next month via REST. What's special?**
> Assignments are date-effective. I'd PATCH the assignment child resource with the `Effective-Of` header set to `RangeMode=UPDATE;RangeStartDate=<first of next month>`, plus an ActionCode and the new department. UPDATE creates a new row from that date and keeps history; CORRECTION would overwrite the current row, which is wrong for a real transfer.

**Q5. When would you use REST vs FBDI to load invoices?**
> REST for low-volume, real-time needs, e.g. one urgent invoice created from a third-party app with an immediate response. FBDI for bulk, e.g. thousands of invoices nightly from an OCR tool: one file, one import job, a callback, and far fewer calls and messages.

**Q6. In OIC, would you use the ERP Cloud adapter or the REST adapter to call Fusion invoices?**
> Prefer the ERP Cloud adapter: it lists Fusion business objects and operations, is Fusion-aware, and is easier to maintain. I'd use the plain REST adapter for a Fusion endpoint or header feature the adapter doesn't expose, or for third-party APIs.

**Q7. Your GET on workers returns 200 but no rows, though the worker exists. Why?**
> Most likely data security: the integration user's roles don't give access to that worker's legal employer, business unit or department, so Fusion legitimately returns nothing. Other causes: a wrong `q` filter (case, quotes, date format) or the worker isn't effective as of the query date. A 200 with empty `items` isn't an error, so the integration must handle "not found" itself.

**Q8. What is REST-Framework-Version and why pin it?**
> A Fusion header that selects the REST framework behaviour, such as query syntax and supported features. If you don't send it, the server picks a default, so behaviour could differ from what you tested. Pinning it makes the integration predictable.

---

## 11. Cheat sheet

```
API ⊃ Web service (API over HTTP) ⊃ REST (style) | SOAP (protocol)
REQUEST  = METHOD + URL(base + path + {template} + ?query) + HEADERS + BODY
RESPONSE = STATUS + HEADERS + BODY
Fusion roots: /hcmRestApi | /fscmRestApi | /crmRestApi  → /resources/11.13.18.05/<resource>
Headers to know: Authorization · Content-Type · Accept · REST-Framework-Version · Effective-Of (HCM)
HCM date-effective: UPDATE = new history row | CORRECTION = overwrite
Child path: /parent/{id}/child/<child>/{id}
REST = real time, low volume | FBDI/HDL = bulk
200 + empty items ≠ error → often data security
```

---

## 12. Hands-on (30–40 min, Postman)

1. Create a Postman **environment** with `host`, `username`, `password` for your Fusion training pod.
2. `GET {{host}}/hcmRestApi/resources/11.13.18.05/workers?limit=2` with Basic Auth. Identify: status, `items`, `count`, `hasMore`, `links`.
3. Repeat with `&onlyData=true` and compare the response size.
4. `GET .../workers/describe` (or use the `describe` link on another resource) and find the child resources of `workers`.
5. `GET {{host}}/fscmRestApi/resources/11.13.18.05/invoices?limit=2` and note the different API root.
6. Label each part of one request (method, base URL, path, query, headers, body) in your notes. That's your answer to Q2.