# Sync vs Async vs Fire-and-Forget

---

## 1. The idea in one minute

Think about three ways to ask a friend for something:

| Style | Real-life analogy | What the caller does |
|---|---|---|
| **Synchronous (Sync)** | A **phone call**. You ask, and you stay on the line until they answer. | Waits for the answer before doing anything else. |
| **Asynchronous (Async)** | A **WhatsApp message**. You send it, carry on with your day, and they reply later. | Gets an "OK, received" now and the real answer later. |
| **Fire-and-Forget** | **Posting a letter**. You drop it in the postbox and walk away. No reply expected. | Gets only "received". It never hears whether the work succeeded. |

That's the whole concept. Everything below explains how it works in OIC and Oracle Fusion.

---

## 2. The concept, step by step

### 2.1 Synchronous (Request–Response)
- The caller sends a request and **waits** (is blocked) until it gets a response.
- The response carries the **result**, e.g. "Worker created, Person Number = 100234".
- The work must be **quick**, because the caller (and OIC) won't wait forever.

```
Caller ──request──▶ OIC ──▶ Fusion
Caller ◀─response── OIC ◀── Fusion        (caller waits the whole time)
```

### 2.2 Asynchronous (with a response that comes later)
- The caller sends a request and gets an **immediate acknowledgement** ("I got it").
- The actual processing happens **in the background**.
- The result comes back later in one of two ways:
  - **Callback**: the target system calls you back when it's done (Fusion FBDI raises a callback event).
  - **Polling**: you keep asking "Done yet?" in a loop (HDL job status check with While + Wait).

```
Caller ──request──▶ OIC          (gets "202 Accepted" immediately)
                     OIC ──▶ Fusion job runs for 20 minutes ...
                     OIC ◀── callback / status poll says "SUCCEEDED"
```

### 2.3 Fire-and-Forget (One-way)
- A special case of async: the caller sends the message and **expects nothing back**, not even a later result.
- Useful for **notifications and events**: "a worker was terminated, FYI".
- Risk: the caller **never knows** whether processing failed, so **OIC must own error handling** (notify, resubmit).

---

## 3. How it looks inside OIC 3

| Pattern | How you build it in OIC | What the caller receives |
|---|---|---|
| **Sync** | App-driven integration with a **REST trigger that has a response** configured (or a SOAP request-response WSDL operation). | The mapped response body, e.g. HTTP 200 + JSON. |
| **Fire-and-forget** | App-driven integration with a **REST trigger with no response** (or a one-way SOAP operation). | **HTTP 202 Accepted** immediately. The flow then runs in the background. |
| **Async (business process)** | OIC submits a long job (FBDI/HDL/ESS), then a **callback integration** or a **polling loop** gets the result. | The job's request ID now; the final status later. |
| **Scheduled** | Scheduled integration (simple or iCal schedule). | No caller at all; it is async by nature. |

### OIC 3 limits that decide sync vs async (memorise these)

From Oracle's OIC 3 service limits page (these are fixed; you can't raise them):

| Limit | Value | What happens if you exceed it |
|---|---|---|
| Synchronous integration flow duration | **5 minutes** | Caller gets **HTTP 502** |
| Synchronous message timeout | **300 seconds** | Timeout error |
| Asynchronous integration flow duration | **6 hours** | Instance **aborted** (deadline timeout) |
| Scheduled integration flow duration | **6 hours** | Instance **aborted** |
| JavaScript action execution | 15 seconds | — |
| XSLT (mapper) execution | 120 seconds | — |

**Concurrency** (new license): **100 concurrent sync requests per message pack** (max 2,000) and **50 async requests executing per message pack** (max 1,000). Async requests beyond the limit are **queued**, not rejected.

> 💡 **Rule of thumb:** If the work can take more than a few seconds, or touches a Fusion bulk job (FBDI, HDL, ESS), **don't make the caller wait**. Go async.

---

## 4. Mapping to real Oracle Fusion business requirements

### 4.1 Fusion HCM

| Business requirement | Pattern | Why |
|---|---|---|
| A **careers portal** needs to know right away whether a candidate's email already belongs to an existing employee. | **Sync** | Quick lookup (HCM REST GET on workers); the portal page is waiting. |
| An external onboarding tool creates a worker and needs the **Person Number back** to continue its own flow. | **Sync** | The caller needs the result to move on. One record, fast. |
| **Load 5,000 new hires** from a recruitment drive (campus hiring). | **Async** (HDL + polling) | HDL runs as a background job that can take many minutes. Poll the status with a While loop. |
| When a worker is **terminated**, tell Active Directory / Okta, the badge system and IT to revoke access. | **Fire-and-forget** (event-style) | Fusion doesn't need a reply. OIC must handle failures itself, because a missed revoke is a security risk. |
| **Daily payroll vendor file** at 2 AM. | **Scheduled** (async) | Batch work, no caller. |

### 4.2 Fusion ERP: Procure-to-Pay (P2P)

| Business requirement | Pattern | Why |
|---|---|---|
| The **supplier portal** shows "Invoice INV-7781 status: Paid / Unpaid". | **Sync** | A single small query, and a human is looking at the screen. |
| An **OCR scanning tool** sends 3,000 scanned supplier invoices every night. | **Async** (FBDI + callback) | The AP Invoice import job runs in the background, and Fusion calls back when it's done. |
| When an **invoice is approved**, push it to an external treasury or payment platform. | **Fire-and-forget** (business event) | Fusion raises the event and moves on. OIC delivers it. |
| Send the **payment file to the bank** after a payment process request completes. | **Async / Scheduled** | File-based, and the bank's acknowledgement comes later. |

### 4.3 Fusion ERP: Order-to-Cash (O2C)

| Business requirement | Pattern | Why |
|---|---|---|
| The **e-commerce site** checks a customer's credit or account status before accepting an order. | **Sync** | The customer is waiting at checkout. |
| **Load 20,000 AR invoices** from an external billing system (AutoInvoice). | **Async** (FBDI + callback) | Bulk import job. |
| **Bank lockbox file** with customer receipts arrives every morning. | **Scheduled** (async) | Pick up the file from SFTP, then import. |
| A **new customer is created** in Fusion, so send it to the CRM (Salesforce). | **Fire-and-forget** | Fusion doesn't need a reply. |

---

## 5. The #1 nuance interviewers test: "FBDI is sync or async?"

**Both, at different levels.** Learn to say it this way:

1. OIC calls **Import Bulk Data** (ERP adapter). That **single call is synchronous**: Fusion answers immediately with a **request ID** (the ESS job ID).
2. The **import job itself is asynchronous**: it runs in Fusion's background (ESS) for minutes or hours.
3. When it finishes, Fusion **raises a callback event**, and a **separate OIC callback integration** picks it up and handles success or failure.

So: **the API call is sync, the business process is async.** Same idea for HDL (submit returns a content/request ID immediately, then you **poll** for status) and for `submitESSJobRequest` (returns a request ID, then you poll `getESSJobStatus`).

---

## 6. Key points to remember

1. **Sync = caller waits; async = caller gets an acknowledgement now and the result later; fire-and-forget = acknowledgement only.**
2. In OIC, **the trigger decides the pattern**: REST trigger **with** a response → sync; **without** one → fire-and-forget (returns **202**).
3. **Sync flows are limited to 5 minutes** (HTTP 502 after that). Async and scheduled flows are limited to **6 hours**.
4. Fusion bulk tools (**FBDI, HDL, ESS jobs, BIP scheduled reports**) are **always handled asynchronously**.
5. Async results come back by **callback** (push, preferred when available) or **polling** (pull, While + Wait).
6. **202 Accepted ≠ success.** It only means "message received". Failures in fire-and-forget flows must be caught by **OIC's own fault handlers and notifications**.
7. **Only asynchronous instances can be resubmitted** from OIC's Errors page. A failed sync call returns the error straight to the caller, so the **caller must retry**.
8. Async requests above the concurrency limit are **queued**, so heavy async traffic causes **delays, not failures**.
9. **Scheduled integrations are async by nature**: there's no caller waiting.
10. Pick the pattern from the **business need** ("is someone waiting? how many records? how long does it take?"), not from habit.

---

## 7. Edge cases (where things go wrong)

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | A **sync** flow calls a slow Fusion operation (e.g. submits an ESS job and waits for it to finish). | After 5 minutes the caller gets **502**, **but Fusion may still finish the job**. | Never wait for long jobs inside sync flows. Return the request ID and process async. |
| 2 | The **caller's own timeout is shorter** than OIC's (portal gives up after 30 s, OIC finishes at 45 s). | The caller thinks it failed and **retries**, so you get a **duplicate** worker or invoice. | Make the flow **idempotent**: check by natural key (Person Number, Invoice Number + Supplier) before creating. |
| 3 | **Fire-and-forget** flow fails halfway. | The caller already got **202** and believes it worked. | Global fault handler → **error notification** with business identifiers; resubmit after fixing. |
| 4 | **Callback never arrives** (callback integration not activated, wrong job name in the subscription, Fusion job stuck). | The process silently stops. Nobody knows invoices didn't load. | Keep the callback integration active, and add a **daily reconciliation** or fallback status check. |
| 5 | **Polling loop with no exit** (job stuck in RUNNING). | The While loop keeps going until the **6-hour** limit aborts it, burning messages. | Add a **max-attempts counter** and a timeout branch that notifies support. |
| 6 | Two async messages for the **same worker** (address change, then termination) arrive close together. | **Order isn't guaranteed** in async processing, so the older update may overwrite the newer one. | Use **effective dates**, sequence numbers, or process per-key in order. |
| 7 | Sudden **burst of sync calls** (10,000 portal users on payslip day). | Concurrency limits are hit and callers see errors or slowness. | Cache, rate-limit at the caller, move to async where possible, or size message packs correctly. |
| 8 | **Large payload in a sync** response (returning 50,000 rows). | Slow, risks the 5-minute limit and mapper limits. | Page the data (limit/offset) or switch to a file-based async pattern. |
| 9 | Someone tries to **resubmit a failed sync** instance in monitoring. | Not possible: sync instances are not resubmittable. | The calling system must retry, so design for that. |

---

## 8. Scenario-based interview Q&A

**Q1. Explain sync, async and fire-and-forget with an Oracle Fusion example of each.**
> **Sync:** the caller waits for the response. Example: a careers portal calls OIC to check if a candidate already exists in Fusion HCM, and OIC returns yes/no within seconds.
> **Async:** the caller gets an acknowledgement and the result later. Example: OIC submits an AP invoice FBDI import, gets the request ID, and a callback integration processes the result when the job completes.
> **Fire-and-forget:** one-way, no response. Example: on worker termination, OIC notifies Active Directory to disable the account. Fusion doesn't wait for a reply.

**Q2. An onboarding app creates a worker through OIC and needs the Person Number immediately. Which pattern and why?**
> Sync request-response. It's a single record, the HCM REST / HCM adapter call returns in seconds, and the caller can't continue without the Person Number. I'd map the Person Number from the Fusion response into the REST trigger response, mark it as a business identifier, and make it idempotent (check by email or national ID first) so a retry doesn't create a duplicate worker.

**Q3. The client wants to load 50,000 legacy invoices nightly. Sync or async?**
> Async. That's a bulk load, so I'd use a scheduled integration: pick up the file, build the AP Invoice FBDI CSV, zip it, and call "Import Bulk Data into Oracle ERP Cloud" with callback enabled. A separate callback integration reads the job status and error report and emails the results. Sync is impossible here: it would hit the 5-minute sync limit, and one record at a time over REST would burn message packs and hit API throttling.

**Q4. When you call the FBDI import from OIC you get a response immediately. So is FBDI synchronous?**
> The API call is synchronous: it returns a request ID right away. But the import process is asynchronous: it runs as ESS jobs in Fusion's background, and Fusion notifies OIC through a callback when it completes. So I'd describe it as "a sync submit with an async business process".

**Q5. Your sync integration started returning HTTP 502 errors. What's going on?**
> Most likely the flow is running longer than the 5-minute sync limit, so OIC cuts it off and returns 502. I'd check the instance in Observability to see which step is slow, usually a slow Fusion REST call, a big loop, or waiting for a job. The fix is to move heavy work out of the sync path: return an acknowledgement and process async (or hand off to a child integration), or reduce the work (paging, fewer calls). I'd also check whether the downstream action actually completed despite the 502, to avoid duplicates on retry.

**Q6. In a fire-and-forget integration, how would anyone know it failed?**
> The caller won't: it received 202 Accepted. So OIC owns failure handling: scope fault handlers for expected errors, a global fault handler that logs, sends a notification with business identifiers (e.g. Person Number), and leaves the instance in Errored state so support can fix the cause and resubmit it from the Errors page.

**Q7. Callback vs polling: when do you use each?**
> Callback when the target supports it, e.g. ERP FBDI imports raise a callback event that the ERP adapter can subscribe to. It's efficient: no wasted calls, and the result arrives as soon as the job finishes. Polling when there's no callback, e.g. HDL status or `getESSJobStatus` for a generic ESS job. Then I use a While loop with a Wait between checks and a max-attempts counter so it can't run forever.

**Q8. A sync integration failed. Can you resubmit it from OIC monitoring?**
> No. Only asynchronous instances can be resubmitted. For sync, the error goes back to the caller, and the caller has to retry. That's why sync flows should be idempotent: retries must be safe.

**Q9. The calling system times out at 30 seconds, but your OIC flow takes 40 seconds. What problem does that cause?**
> The caller assumes failure and retries, but OIC completed the first request, so you get duplicates. Fixes: make the flow faster, make it idempotent (check-then-create on a natural key), or switch to async: return 202 with a tracking ID immediately and let the caller check the status later.

**Q10. Is a scheduled integration sync or async?**
> Async. Nobody is waiting on a response. It runs on a schedule, can run up to 6 hours, and is the standard choice for batch work like daily extracts, file pickups and polling Atom feeds.

**Q11. What HTTP status does a fire-and-forget REST trigger return, and what does it mean?**
> 202 Accepted. It means OIC received the message and will process it; it does not mean processing succeeded.

**Q12. Thousands of async requests hit OIC at once. Will they fail?**
> Not because of the burst alone. Async requests above the concurrent execution limit (50 per message pack, up to 1,000 on a new license) are queued and processed as capacity frees up. Users will see delays, not rejections. If that delay is unacceptable, size message packs correctly or spread the load.

---

## 9. Quick revision cheat sheet

```
SYNC              = phone call  → caller waits   → result in response → ≤ 5 min (502 after)
ASYNC             = WhatsApp    → ack now        → result later (callback / polling) → ≤ 6 h
FIRE-AND-FORGET   = postbox     → 202 only       → OIC must handle its own errors
SCHEDULED         = alarm clock → no caller      → async by nature → ≤ 6 h

Fusion bulk (FBDI, HDL, ESS, scheduled BIP) → ALWAYS async
FBDI submit call = sync (returns request ID) | FBDI job = async (callback)
Only ASYNC instances can be RESUBMITTED
202 ≠ success
```

**Decision questions:** Is someone waiting? → sync. Is it many records or a long job? → async. Does anyone need a reply? No → fire-and-forget.

---

## 10. Hands-on practice (30–45 minutes)

1. In your OIC 3 instance, create an app-driven integration **`DEMO_SYNC_ECHO`** with a REST trigger (POST, JSON request `{"name":"Aesh"}`, JSON response `{"message":"..."}`). Map `concat("Hello ", name)` to the response. Activate it.
2. Create **`DEMO_ASYNC_ECHO`** with the same request but **no response**. Add a Logger action that logs the name.
3. Call both from **Postman** (basic auth or OAuth with your OIC user):
   - Sync → expect **200** with your message.
   - Fire-and-forget → expect **202** with an empty body.
4. Open **Observability → Instances**, find both runs and compare them. Note that only the async one can be resubmitted if it errors.
5. Break the async flow on purpose: add a **Throw New Fault** action after the Logger. Activate and call it again: Postman **still shows 202**, but the instance is **Errored** in OIC. That's edge case #3 in action.
6. Write down in your own words why the 202 response misled the caller. That's your interview answer for Q6.