# OIC Gen 3 Service Limits: Explained with Fusion HCM Global HR Scenarios

> **Source:** Oracle Integration 3 documentation (Service Limits, Component: Integrations, Component: Adapters, Component: File Server, Message Pack and Queue Depth pages), checked December 2026. Oracle revises these numbers between releases (for example, the sync/async concurrency ceilings were raised in 25.06), so treat the values as "current at the time of writing" and confirm them in the docs for your instance's version.

---

## 1. What Is a Service Limit?

**Definition:** A service limit is a **fixed quota or allowance that Oracle sets on an OIC resource**: how big a payload can be, how long a flow can run, how many integrations can be active, how many requests can run at the same time, and so on. Oracle enforces these limits, and **you cannot change the service limits configured for your tenancy**.

**Problem:** OIC is a shared cloud service. Without limits, one badly designed integration (an infinite loop, a 2 GB file read into memory, a sync call that never ends) could hurt the whole instance and every other integration running on it.

**How it fits:** Service limits sit around **every part of OIC**: adapters, integrations, actions, monitoring, the file server and licensing (message packs).

**How it solves:** Limits keep the platform stable and predictable. As a developer, you **design within them**. For example, you split big files, avoid long synchronous flows, and use async or scheduled patterns for bulk work.

> **The one difference to remember:**
> - **Service limits** are set by Oracle, and you can't change them.
> - **Message packs** are capacity you **buy**. More packs = more throughput and concurrency, up to a ceiling.

---

## 2. The Numbers Worth Memorizing

If you remember only one table for the interview, make it this one.

| Area | Limit | HCM example of why it matters |
|---|---|---|
| Active integrations | **800** per instance | Your dashboard shows *599 of 800 allowed*. Deactivate unused integrations |
| Synchronous flow duration | **5 minutes** (300 s), then HTTP 502 | "Add work email if missing" must finish fast |
| Asynchronous flow duration | **6 hours**, then aborted | Long HDL load and status polling |
| Scheduled flow duration | **6 hours**, then aborted/terminated | Nightly worker reconciliation |
| Outbound invoke timeout | **5 minutes** read / **5 minutes** connection | Slow downstream badge API |
| JavaScript action timeout | **15 seconds** | Email-generation library function |
| XSLT (mapper) execution | **120 seconds** | Very heavy worker mapping |
| Parallel action | **5 branches** max | Fetch emails, phones, assignments together |
| While loop | **5,000 iterations** | HDL status polling (fine), not for record loops |
| For-each loop | **No limit** | Loop over workers from a BIP report |
| Global variables | **20** per integration | |
| Integration invocation depth | **16** | Parent → child → child chains |
| Stage File "Read Entire File" | **100 MB** (use *Read in Segments* above that) | Large HCM extract file |
| REST trigger structured payload | **100 MB** | Inbound worker payload |
| JSON sample file for REST | **100 KB** | Defining a worker request/response sample |
| Notification email body | **500 KB**; total with attachments **2 MB** (default method) | Summary email to HR |
| Outbound emails | **10,000 per rolling 24 hours** (default method) | Don't email per worker |
| Retention (production tracing) | **32 days** default (Standard/Enterprise) | Audit needs a year? Store it yourself |
| Resubmissions | **10** per instance | Re-running a failed termination |
| Lookups | **100 columns**, unlimited rows | Location ↔ gate code mapping |

The sections below explain each group with a Global HR scenario.

---

## 3. Message Packs, Billing Messages and Throughput

### What a message pack is

**Definition:** A message pack is the **unit of capacity you buy** for an OIC instance. Each pack gives a number of billing messages per hour:
- **New cloud license:** 5,000 messages per hour per pack
- **BYOL (bring your own Fusion Middleware license):** 20,000 messages per hour per pack

### How messages are counted (the 50 KB rule)

- **Each trigger counts as at least 1 message**, for up to 50 KB of inbound payload.
- For **every extra 50 KB**, one more message is counted.
- **Invoke requests** from OIC don't count. **Invoke responses count only if they are over 50 KB.**
- **Files** coming into scheduled flows are counted in 50 KB blocks too.

**HCM example:**

| Event | Size | Messages |
|---|---|---|
| A termination arrives from Fusion (trigger) | 12 KB | ceil(12/50) = **1** |
| OIC calls the workers REST API (invoke request) | n/a | **0** |
| Workers REST API returns emails/phones (invoke response) | 8 KB | **0** (under 50 KB) |
| Nightly scheduled flow runs a BIP report of all active workers | 2 MB (2,048 KB) | ceil(2048/50) = **41** |

**Takeaway:** Small, event-based HR syncs are cheap. Large report responses and files consume many messages.

**Interview answer:**
"A message pack is the capacity unit we buy for OIC. For a new license, one pack is 5,000 messages per hour, and for BYOL it's 20,000. A trigger counts as one message for every 50 KB of payload, invoke requests don't count, and invoke responses count only above 50 KB. So a termination event from Fusion is about one message, but a 2 MB BIP report response costs around 41 messages. That's why we prefer small event-based syncs, and run bulk reports only when needed."

### Concurrency: how many requests run at the same time

| License | Synchronous concurrent requests | Asynchronous requests running at once |
|---|---|---|
| New license | **100 per pack**, max **2,000** | **50 per pack**, max **1,000** (the rest are **queued**) |
| BYOL | **400 per pack**, max **2,000** | **200 per pack**, max **1,000** (the rest are **queued**) |

- **Async queue depth:** queued async messages are capped at about **10× the pack's hourly messages** (for example, 1 pack → 50,000 queued), with an upper cap of **600,000**. Beyond that, OIC returns **HTTP 429 "Too busy right now. Please retry later."**
- **Parallel action branches count toward synchronous concurrency**, even in async integrations. A parallel action with 3 branches uses **2 extra** concurrency slots.
- **Scheduled integrations:** only **1** run of the same scheduled integration executes at a time. A new run doesn't overlap a run that is still going.

**HCM scenario:** At year-end, HR runs a **mass transfer** of 4,000 workers to a new department structure. Fusion generates 4,000 change events in a short time.

- If the receiving integration is **asynchronous**, OIC runs a fixed number at once and **queues** the rest. Nothing is lost, it just takes longer.
- If a downstream system calls a **synchronous** OIC integration 4,000 times at once, requests beyond the concurrency limit get rejected. The caller must retry.

**Interview answer:**
"Concurrency limits depend on the license type and the number of message packs. With a new license, each pack allows 100 synchronous requests at a time and 50 asynchronous ones, and extra async requests are queued, not rejected. Only when the queue itself is full do we get an HTTP 429. So for bulk HR events, like a mass transfer, I'd keep the receiving integration asynchronous, so the load gets queued instead of failing. Parallel branches also use sync concurrency slots, so I don't add parallel branches unnecessarily."

---

## 4. Time Limits

### Synchronous integrations: 5 minutes

**Problem:** A sync integration makes the caller **wait for a response**. If it runs too long, it ties up resources and the caller's connection.

**Limit:** A synchronous flow can run for **5 minutes (300 seconds)**. After that, the caller gets **HTTP 502**.

**HCM scenario:** *"Add work email if missing"* for **one** worker takes 2–3 seconds, which is fine as sync. But someone builds a sync integration that loops over **all 6,000 workers** and updates emails. It crosses 5 minutes and fails with 502 halfway, leaving some workers updated and some not.

**Design fix:** Keep sync integrations **short and single-record**. For bulk work, use an **asynchronous** (fire-and-forget) or **scheduled** integration.

### Asynchronous and scheduled integrations: 6 hours

**Limit:** An async or scheduled flow can run for **6 hours**. After that, the instance is **aborted** due to a deadline timeout.

**HCM scenario:** A nightly scheduled integration reconciles all 6,000 workers and calls the workers REST API **one worker at a time**. On a slow night it crosses 6 hours and is aborted.

**Design fixes:**
- Fetch data in **bulk** (a BIP report or HCM Extract) instead of one REST call per worker.
- **Split** the work, for example by legal employer or business unit, into smaller runs.
- Use a **parent scheduled integration** that calls an **async child integration** per batch, so each child runs in its own instance and time window.

### Other timeouts

| What | Limit | HCM example |
|---|---|---|
| Outbound adapter invoke (REST/SOAP) | **5 min** read, **5 min** connection | Badge system API hangs |
| Through the **connectivity agent** (on-premise systems) | **4 min** connection timeout | On-premise biometric server |
| Database adapter operations (ATP, DB, etc.) | **240 seconds** | Audit table insert via a stored procedure |
| **JavaScript** action | **15 seconds** | Email-generation function must be simple |
| **XSLT** (mapper) execution | **120 seconds** | Extremely heavy mapping of a huge worker list |

**Interview answer:**
"OIC has different time limits based on the pattern. A synchronous integration can run for 5 minutes, after which the caller gets a 502. Asynchronous and scheduled integrations can run for 6 hours before they're aborted. Outbound REST or SOAP calls time out after 5 minutes, and a JavaScript action after 15 seconds. So in HCM, I keep sync integrations for quick single-worker operations, like adding a missing email. For bulk work, like a nightly reconciliation of all workers, I use a scheduled integration, fetch data in bulk through a BIP report, and split it into batches if needed."

---

## 5. Payload and File Size Limits

### Adapter payloads

| Adapter / scenario | Limit |
|---|---|
| REST trigger, structured payload (JSON/XML) | **100 MB** |
| REST invoke response, public endpoint | **100 MB** |
| REST invoke response, through connectivity agent | **50 MB** |
| SOAP trigger or invoke (structured XML) | **100 MB** (agent-based: **50 MB**) |
| Binary or unstructured content (attachments, raw bytes) | **1 GB** |
| JSON sample file used to define a REST request/response | **100 KB** |
| XML used for schema generation | **3 MB** |
| FTP Read File **with** a schema | **100 MB** cloud / **50 MB** agent |
| FTP Read or Download File **without** a schema | **1 GB** |

### Inside the integration

| What | Limit |
|---|---|
| Stage File: **Read Entire File** | **100 MB**; use **Read File in Segments** for bigger files |
| Stage File: Encrypt / Decrypt | **1 GB** |
| Mapper `encodeReferenceToBase64` / `decodeBase64ToReference` | **10 MB** |
| Activity stream payload | **32 KB** per payload shown (larger ones are stored separately); **25 MB** total per instance |
| String variable | Warning in the activity stream above **10,000 characters** |

**HCM scenario 1: large extract file.** HR's payroll vendor needs all worker changes as a CSV. During year-end, the file pulled from the SFTP server is 300 MB. *Read Entire File* fails above 100 MB.
→ **Fix:** Use **Stage File → Read File in Segments**, which processes the file in chunks.

**HCM scenario 2: HDL file to Fusion.** You build `Worker.dat`, zip it and send it as **base64** to the HCM adapter. Base64 encoding through the mapper functions is limited to 10 MB.
→ **Fix:** Keep HDL files reasonably sized, or split a very large load into multiple HDL submissions (for example, by legal employer).

**HCM scenario 3: defining the REST connection.** The full Fusion workers JSON sample (with all child resources expanded) is larger than **100 KB**, and the REST adapter rejects it as a sample.
→ **Fix:** Trim the sample to only the fields you need (person number, names, emails, phones), which also keeps the integration lighter.

**Interview answer:**
"Payload limits depend on the adapter and the connection type. For example, a REST trigger accepts structured payloads up to 100 MB, but if the call goes through the connectivity agent, responses are limited to 50 MB. Inside the integration, Stage File can read an entire file only up to 100 MB, so for larger HR extract files I use 'Read File in Segments' to process them in chunks. Also, JSON samples for the REST adapter must be under 100 KB, so I keep only the worker fields I actually need."

---

## 6. Design and Object Limits

| Resource | Limit | HCM design note |
|---|---|---|
| Active integrations per instance | **800** | Deactivate old or test integrations; this is the "599 of 800" tile |
| Integrations per **project** | **200** (active or not) | Group Core HR in its own project |
| Connections / lookups per project | **100** each | |
| JavaScript libraries per project | **50** | |
| Events per project | **50** | `WorkerTerminated`, `WorkerHired`, … |
| **Event-type** integrations per instance | **50** | Plan subscribers carefully |
| Integration **invocation depth** | **16** | A parent calling a child that calls another child… must stop within 16 levels |
| **Parallel** branches | **5** | |
| **While** loop iterations | **5,000** | Use While for polling, not for looping over records |
| **For-each** iterations | **No limit** | Use For-each to loop over workers |
| Tracked loop iterations (in monitoring) | **1,000** per instance | After 1,000, the tracking detail stops, but processing continues |
| Global variables | **20** per integration | |
| JavaScript function parameters | **20** | |
| Lookup | **100 columns**, unlimited rows, **2,048 chars** per value | |
| Schedule parameters | **5** per integration, **256 chars** each | e.g., `LAST_RUN_DATE`, `LEGAL_EMPLOYER` |
| Integration / connection name | **50 characters** | Keep naming conventions short: `HCM_TERM_SYNC_BIOMETRIC` |

**HCM scenario:** A developer writes a nightly flow that uses a **While** loop to walk through 6,000 workers by index. It stops at 5,000.
→ **Fix:** Use **For-each** for record loops, and keep **While** for status polling, like checking HDL status every 60 seconds.

**HCM scenario:** A scheduled flow needs to remember the last successful run time, so the next run only picks up workers changed since then.
→ **Fix:** Store it in a **schedule parameter** (up to 5 per integration, 256 characters each). This is the standard delta/incremental pattern.

**Interview answer:**
"There are also design-level limits. An instance can have 800 active integrations, a parallel action can have up to 5 branches, and a While loop is limited to 5,000 iterations, while For-each has no limit. So in HCM, I use For-each to loop over workers and While only for polling, like checking HDL status. For incremental syncs, I use schedule parameters, up to 5 per integration, to store the last run date."

---

## 7. Notification (Email) Limits

| What | Limit (default email method) |
|---|---|
| Email body | **500 KB** max (can't be exceeded) |
| Total size including attachments | **2 MB** |
| Outbound emails | **10,000 per rolling 24 hours** |

(If the instance is set to use the customer's own OCI Email Delivery setup, the body limit stays 500 KB, but total size and daily count follow that service's limits.)

**HCM scenario:** The nightly "workers missing work email" check finds 3,000 workers. The developer sends **one email per worker**. Over a few nights of reprocessing and other alerts, the instance approaches the daily email cap, and the HTML table in the summary email is too large anyway.
→ **Fix:** Collect the failures (Data Stitch), send **one summary email**, and if the list is large, attach it as a **CSV** (within 2 MB total) or write it to a file or table and send a short email pointing to it.

**Interview answer:**
"The Notification action has limits: the email body can be at most 500 KB, the total with attachments 2 MB with the default method, and around 10,000 emails in a rolling 24 hours. So in HR integrations I never send one email per worker. I collect all failures and send one summary, with a CSV attachment if the list is long."

---

## 8. Monitoring, Retention and Recovery Limits

| What | Limit |
|---|---|
| Instance data retention, **Production** tracing | **32 days** default (Standard/Enterprise; can be increased) |
| **Audit** tracing | **8 days** |
| **Debug** tracing | **24 hours**, then automatically resets to Production (not recommended in PROD) |
| Resubmissions per failed instance | **10** |
| Activity stream rows displayed | **5,000** rows when expanding the tree |
| Tracking events per instance | **20,000** non-error events; up to **2,000** errors recorded. After that, events stop being recorded but processing continues |
| Instances returned per monitoring API request | **50** |

**HCM scenario 1:** Internal audit asks in March, "Show me the OIC record of every termination synced last year." The instances are gone, since production tracing keeps them only about 32 days by default.
→ **Fix:** Write an audit record yourself (for example, a database table storing person number, action, timestamp, status, and the payload as a JSON string via **Data Translate**). Don't rely on OIC monitoring as a long-term audit store.

**HCM scenario 2:** A termination failed because the badge system was down. You fix the issue and **resubmit** the instance. You can resubmit the same instance up to **10 times**, so investigate before blindly resubmitting.

**HCM scenario 3:** Someone switches tracing to **Debug** in PROD to troubleshoot. It automatically drops back after 24 hours, but while on, it captures full payloads, which may include sensitive HR data. Use it carefully and briefly.

**Interview answer:**
"Monitoring data is not kept forever. With production tracing, instances are retained 32 days by default, audit tracing 8 days, and debug tracing is limited to 24 hours before resetting to production. A failed instance can be resubmitted up to 10 times. So for HR audit requirements, like keeping a year of termination history, I store an audit record in a database table instead of relying on OIC monitoring."

---

## 9. File Server and Instance Limits

| What | Limit |
|---|---|
| File Server storage | **500 GB** |
| File Server concurrent connections | **50** per instance |
| OIC service instances | **200** per region |

**HCM scenario:** The payroll vendor drops files onto the OIC **File Server** (OIC's built-in SFTP) instead of their own server. Old files should be cleaned up, and the vendor shouldn't open dozens of parallel connections.

---

## 10. How to Design Around Limits (Checklist)

Use this as a closing answer when an interviewer asks, *"How do you make sure your integrations stay within OIC limits?"*

1. **Pick the right pattern:** sync for quick single-record calls (well under 5 minutes); async or scheduled for bulk work (6-hour window).
2. **Fetch in bulk, not one by one:** use a BIP report or HCM Extract for large worker sets instead of thousands of REST calls.
3. **Chunk large work:** split by legal employer or business unit, or use a parent → async child pattern.
4. **Handle big files properly:** use *Read File in Segments* above 100 MB, and split very large HDL loads.
5. **Use the right loop:** For-each for records, While (max 5,000) only for polling.
6. **Watch concurrency:** prefer async for high-volume HR events so extra requests get queued; don't overuse parallel branches.
7. **Keep payloads lean:** map only needed fields, trim JSON samples under 100 KB, and don't log full payloads.
8. **Email smart:** one summary email, not one per worker.
9. **Don't treat monitoring as an archive:** about 32 days by default, so keep your own audit table.
10. **Manage the instance:** deactivate unused integrations (800 active cap), and keep names within 50 characters.

---

## 11. Rapid-Fire Interview Questions

**1. What is a service limit in OIC?**
A fixed quota Oracle sets on a resource, like payload size, flow duration or the number of active integrations. It's enforced, and customers can't change it.

**2. What's the max run time for a sync integration? What happens after?**
5 minutes (300 seconds). The caller gets an HTTP 502.

**3. Async and scheduled?**
6 hours. After that, the instance is aborted due to a deadline timeout.

**4. How many active integrations can an instance have?**
800.

**5. What's a message pack, and how are messages counted?**
A unit of capacity: 5,000 messages/hour for a new license, 20,000 for BYOL. A trigger counts as 1 message per 50 KB. Invoke requests don't count, and invoke responses count only above 50 KB.

**6. What happens when too many async requests arrive?**
Extra requests are queued. Only when the queue limit for the message packs is exceeded does OIC return HTTP 429 (too busy, retry later).

**7. Your file is 300 MB. How do you read it?**
Stage File → Read File in Segments, because Read Entire File supports up to 100 MB.

**8. How many branches can a Parallel action have?**
5. Branches also consume synchronous concurrency slots.

**9. While vs. For-each limits?**
While: 5,000 iterations. For-each: no iteration limit.

**10. How long is instance data kept?**
32 days by default with production tracing (Standard/Enterprise), 8 days for audit, and 24 hours for debug.

**11. JavaScript action timeout?**
15 seconds.

**12. How do you handle a nightly sync of 6,000 workers safely?**
A scheduled integration that pulls workers in bulk through a BIP report or extract, loops with For-each, splits into batches or async child integrations if needed, collects errors with Data Stitch, sends one summary email, and writes audit rows to a table.