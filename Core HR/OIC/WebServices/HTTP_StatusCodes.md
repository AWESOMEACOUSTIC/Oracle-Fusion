# HTTP Methods & Status Codes

---

## 1. The idea in one minute

- **HTTP methods** are the **verbs**: *what do you want to do* with a resource? Read it, create it, change it, delete it.
- **Status codes** are the server's **reply in one number**: did it work, did *you* make a mistake, or did *the server* fail?

Analogy: you send a courier request.
- The **method** is the instruction on the form: "deliver", "collect", "change address", "cancel".
- The **status code** is the courier's SMS back: ✅ "Delivered" (2xx), ↪️ "Moved, try this address" (3xx), ❌ "Wrong address, your fault" (4xx), 🔥 "Our van broke down, our fault" (5xx).

---

## 2. HTTP methods

| Method | Meaning | Has body? | Safe? (no change) | Idempotent? | Fusion example |
|---|---|---|---|---|---|
| **GET** | Read / query | No | ✅ | ✅ | Get a worker, list invoices |
| **POST** | Create a new record (or run an action) | Yes | ❌ | ❌ | Create a worker, create an invoice |
| **PUT** | **Replace** the whole record | Yes | ❌ | ✅ | Rare in Fusion |
| **PATCH** | **Partially update** (only the fields you send) | Yes | ❌ | ✅ (in practice) | Update an assignment, change an invoice description |
| **DELETE** | Remove a record | Usually no | ❌ | ✅ | Delete an absence entry (if allowed) |
| **HEAD** | Like GET but headers only | No | ✅ | ✅ | Check if a resource exists |
| **OPTIONS** | Which methods are allowed? (used by browsers for CORS) | No | ✅ | ✅ | — |

### Two words interviewers love

- **Safe**: the call doesn't change data (GET, HEAD, OPTIONS).
- **Idempotent**: calling it **once or five times leaves the same end state**.
  - `PATCH` "set department = Finance" five times → still Finance ✅
  - `DELETE /absences/123` five times → still deleted (later calls may return 404, but the state is the same) ✅
  - `POST /invoices` five times → **five invoices** ❌ ← the duplicate risk!

> 💡 That's why **POST retries are dangerous**. Before retrying a POST, check whether the first one actually created the record.

### PUT vs PATCH

```
Current record:   { "FirstName": "Aesh", "LastName": "Kumar", "Email": "aesh@x.com" }

PATCH { "Email": "aesh@cognizant.com" }
→ { "FirstName": "Aesh", "LastName": "Kumar", "Email": "aesh@cognizant.com" }   ✅ only email changes

PUT   { "Email": "aesh@cognizant.com" }
→ { "Email": "aesh@cognizant.com" }   ⚠️ other fields may be wiped (full replace)
```

**Fusion REST uses PATCH for updates.** Remember that line.

### Fusion-specific: POST is also used for "actions"
Some Fusion resources expose **custom actions** (e.g. operations that aren't plain create/update) called with **POST** and a special content type (`application/vnd.oracle.adf.action+json`). Fusion also supports **batch** requests (several operations in one call). You'll rarely need these early on, but recognise them in the docs.

---

## 3. Status codes

### The five families

| Range | Meaning | Who's at fault? |
|---|---|---|
| **1xx** | Informational | — (you'll rarely see these) |
| **2xx** | **Success** | Nobody 🎉 |
| **3xx** | **Redirect**: look elsewhere | — |
| **4xx** | **Client error**: your request is wrong | **You** (caller) |
| **5xx** | **Server error**: the server failed | **Them** (server) |

### The codes you must know

| Code | Name | When you'll see it | What to do in OIC |
|---|---|---|---|
| **200** | OK | Successful GET / PATCH | Map the response |
| **201** | Created | Successful POST (new worker/invoice) | Read the new ID from the response |
| **202** | Accepted | Request received, processing later (async / fire-and-forget) | Don't treat it as "done"; track completion separately |
| **204** | No Content | Success with nothing to return (often DELETE) | Don't try to map a body |
| **301 / 302** | Moved | Endpoint relocated | Fix the URL in the connection |
| **304** | Not Modified | Cached copy still valid | Rare in integrations |
| **400** | Bad Request | Invalid payload or **Fusion business validation failed** (invalid department, missing mandatory field, bad date) | **Don't retry blindly**; read the error message, fix the data, notify |
| **401** | Unauthorized | **Authentication** failed: wrong password, expired token, locked user | Check connection credentials/token; won't fix itself |
| **403** | Forbidden | Authenticated but **not allowed**: missing role/privilege | Grant the right role to the integration user |
| **404** | Not Found | Wrong URL, or the record ID doesn't exist | Check the path/template params; handle "record not found" in logic |
| **405** | Method Not Allowed | E.g. DELETE on a resource that doesn't support it | Use a supported method |
| **409** | Conflict | Duplicate / record already exists / concurrent update | Treat as "already done" if idempotent, or alert |
| **412** | Precondition Failed | Version/ETag check failed (record changed since you read it) | Re-read the record and retry |
| **415** | Unsupported Media Type | Wrong `Content-Type` | Fix the header |
| **429** | Too Many Requests | **Throttled**: calling too fast | **Back off and retry later**, reduce call volume |
| **500** | Internal Server Error | Server-side failure | Retry carefully (a few times, with waits); raise a ticket if it persists |
| **502** | Bad Gateway | A gateway/proxy got a bad response. **Also what OIC returns when a sync flow exceeds 5 minutes.** | Check for long-running sync flows; redesign async |
| **503** | Service Unavailable | Server down or in maintenance (e.g. Fusion patching window) | Retry later |
| **504** | Gateway Timeout | Upstream took too long | Retry later / reduce work per call |

> 💡 **401 vs 403** (classic question): **401 = "Who are you?"** (identity failed). **403 = "I know who you are, but you can't do this"** (permission failed).

### Retry or not? (memorise this)

| Retry? | Codes | Why |
|---|---|---|
| ✅ **Yes, with wait/backoff** | 429, 500*, 502, 503, 504 | Temporary problems; might work later |
| ❌ **No, fix first** | 400, 401, 403, 404, 405, 415 | The request itself is wrong; retrying gives the same result |
| ⚠️ **Careful** | 409, POST after a timeout | The first call may have succeeded; check before redoing |

*500 can be a permanent bug too: retry a few times at most, then alert.

---

## 4. How this looks in OIC 3

- In the **REST adapter wizard** you pick the method (GET, POST, PUT, PATCH, DELETE) for each endpoint.
- When an invoked API returns a **non-2xx** code, OIC raises a **fault**. Catch it in a **Scope fault handler** (or the Global fault handler).
- The fault carries useful fields such as an **error code** (the HTTP status), a **reason** and **details** (the response body, which for Fusion usually contains the validation message). Map these into your **error notification**.
- For your own **REST trigger**, OIC returns:
  - **200** with your mapped response (sync)
  - **202** for fire-and-forget
  - a **fault response** (error code) if the flow fails or you throw a fault
- You can **return custom fault responses** from your REST trigger so callers get a clean error instead of a generic one.

Typical pattern:

```
Scope "CreateInvoice"
 ├─ Invoke ERP/REST POST /invoices
 └─ Fault handler
      ├─ Switch on error code
      │    ├─ 400 → log business error, add to error list, continue with next record
      │    ├─ 401/403 → Throw New Fault (stop: config/security problem), notify admin
      │    ├─ 429/503 → Wait, retry (max N times)
      │    └─ otherwise → Throw New Fault → global handler notifies support
```

---

## 5. Mapping to Oracle Fusion business requirements

| Scenario | Method | Likely codes | Meaning |
|---|---|---|---|
| **HCM:** Create new hire from onboarding tool | POST `/workers` | 201 / 400 | 400 = validation (e.g. invalid legal employer, missing name) |
| **HCM:** Update work email after AD account creation | PATCH worker/email child | 200 / 404 | 404 = wrong unique ID / path |
| **HCM:** Look up employee by Person Number | GET `/workers?q=...` | 200 (even if nothing found!) | Empty `items` = not found / no access |
| **P2P:** Create invoice from supplier portal | POST `/invoices` | 201 / 400 / 409-like duplicate errors | Duplicate invoice number for the same supplier is rejected |
| **P2P:** Supplier portal checks invoice status every minute, all suppliers at month-end | GET | 200 / **429** | Too many calls → throttled; cache or batch |
| **O2C:** CRM pushes 3,000 customer updates in a burst | PATCH (many) | 200 / 429 / 503 | Throttling or maintenance; queue and retry |
| **Any:** Integration user's password expired | any | **401** | All Fusion integrations fail at once; reset password, rotate credentials |
| **Any:** Fusion quarterly update weekend | any | **503** | Planned downtime; retry/schedule around it |

---

## 6. Key points to remember

1. Methods: **GET read, POST create, PUT replace, PATCH partial update, DELETE remove**.
2. **Fusion updates use PATCH.**
3. **Idempotent** = same end state no matter how many times. **POST is not idempotent** → duplicate risk on retry.
4. **2xx success · 4xx your fault · 5xx server's fault.**
5. **201 Created** for POST, **204 No Content** often for DELETE, **202 Accepted** = received, not finished.
6. **401 = authentication**, **403 = authorization**.
7. **400 from Fusion usually = business validation**: read the message, don't retry blindly.
8. **429 = throttled** → back off and retry; reduce chatty calls.
9. **502 from OIC** often means your **sync flow exceeded 5 minutes**.
10. **GET with no matching rows = 200 + empty `items`**, not 404.

---

## 7. Edge cases

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | **POST times out** (network blip) but Fusion actually created the record | You retry → **duplicate** worker/invoice | Before retrying, GET by business key (Person Number / Invoice Number + Supplier) |
| 2 | **GET returns 200 with empty items** | Integration thinks it "found nothing" and creates a new record → duplicate | Distinguish "not found" from "no access"; verify security for the integration user |
| 3 | **Error inside a 200** | Some APIs return 200 with an error message in the body | Check body fields (status/message) as well as the code |
| 4 | **400 retried in a loop** | Same failure every time, wasted messages | Only retry transient codes (429/5xx) |
| 5 | **Retry storm on 429** | Immediate retries make throttling worse | Wait between retries, increase the wait each time, cap the attempts |
| 6 | **401 suddenly on every integration** | Password expired / user locked / OAuth client secret rotated | Monitor credential expiry; one alert, not 1,000 emails |
| 7 | **DELETE not supported** (405) or business doesn't allow deletes | Can't remove the record | Use end-dating/inactivating instead (common in HCM) |
| 8 | **PUT used instead of PATCH** | Fields not sent may be cleared | Use PATCH for partial updates |
| 9 | **Concurrent updates** (two systems PATCH the same supplier) | Last write wins, or 409/412 errors | One system of record per field; re-read and retry on conflict |
| 10 | **Error message truncated in notifications** | Support can't tell what failed | Include business identifier + status code + Fusion's message text |

---

## 8. Scenario-based interview Q&A

**Q1. Difference between PUT and PATCH? Which does Fusion use?**
> PUT replaces the whole resource with what you send; PATCH updates only the fields you send. Fusion REST uses PATCH for updates, e.g. changing a worker's email without touching anything else.

**Q2. What does idempotent mean? Is POST idempotent?**
> Idempotent means calling the operation once or many times leaves the same end state. GET, PUT, PATCH (setting values) and DELETE are idempotent. POST is not: posting the same invoice twice creates two invoices. So before retrying a POST I check whether the first call succeeded, using a GET on the business key.

**Q3. 401 vs 403?**
> 401 Unauthorized means authentication failed: wrong password, expired token, locked account. 403 Forbidden means the caller is authenticated but lacks permission, e.g. the integration user doesn't have the role needed for that resource. Fix 401 in the connection credentials; fix 403 with roles.

**Q4. Your invoice-creation integration gets a 400 from Fusion. What do you do?**
> 400 means Fusion rejected the request, usually business validation: invalid supplier site, closed period, duplicate invoice number, bad date format. I read the detailed message from the fault, log it with the invoice number as a business identifier, notify the AP team or source system, and don't retry, because the same data fails the same way. In a loop of records I catch it in a scope so one bad invoice doesn't stop the rest.

**Q5. A supplier portal integration starts failing with 429 at month-end. Explain and fix.**
> 429 is throttling: too many calls in a short time, typical at month-end when every supplier checks status. Fixes: back off and retry with increasing waits; reduce calls by fetching many invoices per call (filters and paging), caching or scheduling a periodic sync instead of per-click calls; and spreading the load.

**Q6. A POST to create a worker timed out. Do you retry?**
> Not blindly. The worker may already have been created. I'd first query by a unique business key, e.g. a source system ID, email or national identifier. If the worker exists, use it; if not, retry. Designing check-then-create makes the flow safe to retry.

**Q7. Your OIC REST endpoint is returning 502 to callers. What's your first check?**
> Whether the sync integration is running longer than OIC's 5-minute sync limit; OIC returns 502 in that case. I'd look at the instance timeline to find the slow step, then move heavy work async or cut it down.

**Q8. Which status codes should an OIC integration retry automatically?**
> Transient ones: 429, 503, 504, 502, and a limited number of 500s, with waits between attempts and a max retry count. Not 400, 401, 403, 404 or 415: those need a data or configuration fix.

**Q9. A GET for a Person Number returns 200 with no items. Does the worker not exist?**
> Not necessarily. 200 with empty `items` means the query ran but nothing visible matched. Either the worker doesn't exist, the filter is wrong, or the integration user's data security doesn't cover that worker. I'd test the same query with a privileged user before deciding.

**Q10. What does 204 mean and where would you see it?**
> 204 No Content: success, but there's no response body. Common after a DELETE. In OIC, don't map a response body for that call.

---

## 9. Cheat sheet

```
GET read · POST create (NOT idempotent) · PUT replace · PATCH partial update (Fusion!) · DELETE remove
SAFE = no change (GET/HEAD/OPTIONS) · IDEMPOTENT = same end state on repeat
2xx OK · 3xx redirect · 4xx YOUR fault · 5xx SERVER fault
200 OK · 201 Created · 202 Accepted (not done!) · 204 No Content
400 bad data/validation · 401 who are you? · 403 not allowed · 404 not found · 409 conflict
415 wrong Content-Type · 429 slow down · 500 server error · 502 bad gateway (OIC sync > 5 min) · 503 down
RETRY: 429, 502, 503, 504, (some 500)    DON'T: 400, 401, 403, 404, 415
GET no match = 200 + empty items
```

---

## 10. Hands-on (Postman + OIC, 40 min)

1. In Postman, trigger each code on purpose against Fusion:
   - **200**: valid GET on workers
   - **401**: wrong password
   - **404**: GET `/invoices/999999999999`
   - **400**: POST an invoice with a missing mandatory field
   - Read the **response body** each time and note how Fusion describes the error.
2. In OIC, build `DEMO_ERROR_CODES`: a REST trigger → Scope → REST invoke to a Fusion GET with a template param for the ID. In the scope's fault handler, log the error code and details with a Logger action.
3. Call it with a valid ID (200) and an invalid ID (404). Open the errored instance and find the HTTP code and message in the fault.
4. Add a Switch in the fault handler: 404 → return a friendly "not found" response; anything else → Throw New Fault.