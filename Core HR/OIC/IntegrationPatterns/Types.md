# OIC 3 · Types of Integrations: A Structured Theory Guide
*OIC Training Track → Integration Patterns · App-Driven · Scheduled · Event · Sync · Async / Fire-and-Forget · Parent–Child*

---

## 0. The big picture: three different questions

People mix these terms up because they answer **three different questions**. Keep them apart and everything gets simpler.

| Question | Options | What it's called in OIC |
|---|---|---|
| **1. How does the integration START?** | Someone calls it · A clock starts it · An event wakes it up | **Integration style**: **Application** (app-driven) · **Schedule** · **Event** |
| **2. Does the caller WAIT for the result?** | Waits for the answer · Gets an acknowledgement now, result later · Gets only an acknowledgement | **Message exchange pattern**: **Sync request–response** · **Async** · **Fire-and-forget** |
| **3. How is the WORK SPLIT?** | One big flow · A main flow that calls smaller flows | **Design pattern**: single flow · **Parent–child** |

So a real integration is described by **one answer to each question**, for example:
- *"An **app-driven**, **synchronous** integration"*: a portal calls it and waits.
- *"A **scheduled** **parent** that calls **async children**"*: a nightly job fans out work.
- *"An **event** integration"*: subscribes to an OIC event; it's async by nature.

```
                  HOW IT STARTS                 DOES THE CALLER WAIT?          HOW WORK IS SPLIT
             ┌──────────────────────┐        ┌───────────────────────┐      ┌──────────────────┐
             │ Application (trigger)│──────▶ │ Sync  │ Async │ F&F   │      │ Single flow      │
             │ Schedule (clock)     │──────▶ │   (no caller → async) │      │ Parent → Child(s)│
             │ Event (subscription) │──────▶ │   (always async)      │      └──────────────────┘
             └──────────────────────┘        └───────────────────────┘
```

---

## 1. Integration styles in OIC 3 at a glance

When you click **Create integration** in OIC 3 you choose one of three styles:

| Style | Starts when… | Has a caller waiting? | Typical Fusion use |
|---|---|---|---|
| **Application** (app-driven) | A system **calls** it (REST/SOAP request) or an **adapter trigger** fires (e.g. Fusion ERP business event, FBDI callback) | Can be **sync**, **async** or **fire-and-forget** | Portal lookups, real-time create/update, ERP event handling |
| **Schedule** | A **schedule** (simple or iCal) fires, or someone clicks **Submit now** | **No**: async by nature | Nightly extracts, file pickups, Atom feed polling, batch loads |
| **Event** | An **OIC event** it subscribes to is **published** by another integration | **No**: async by nature | Decoupled fan-out: "worker onboarded" → AD, badge, LMS |

> In OIC Gen 2 the event styles were called "Publish to OIC" / "Subscribe to OIC". In OIC 3, you publish with a **Publish event** action inside an application or schedule integration, and subscribe with an **Event** integration.

---

## 2. App-Driven (Application) Integrations

### 2.1 Concept
An app-driven integration **sleeps until something calls it**. The first element on the canvas is a **trigger connection**: an adapter configured in the **trigger** role.

```
Caller / Source app ──▶ [TRIGGER] → actions → invokes → (response?)
```

### 2.2 What can trigger it
| Trigger | Example |
|---|---|
| **REST adapter** | A portal calls `GET /employees/{personNumber}` |
| **SOAP adapter** | A legacy system sends a SOAP message described by a WSDL |
| **Fusion ERP Cloud adapter** (trigger) | An **ERP business event** (e.g. invoice approved) or an **FBDI import callback** |
| **Other SaaS adapters** | Salesforce, ServiceNow… events or outbound messages |
| **Another integration** | Parent calls child via the **Call Integration** action (see §7) |

### 2.3 Key characteristics
- **Real time**: runs the moment the request arrives.
- Can be **sync**, **async** or **fire-and-forget** (decided by how you configure the trigger's response; see §5–§6).
- Has an **endpoint URL**, so it needs **security** (OAuth / Basic) and an authorised caller (e.g. ServiceInvoker role).
- Each request = **one instance** in Observability.

### 2.4 Fusion examples
| Pillar | Requirement | Why app-driven |
|---|---|---|
| HCM | Helpdesk portal shows an employee snapshot | A person is waiting; real time |
| HCM | Onboarding tool creates one worker and needs the Person Number back | Real-time create, sync |
| P2P | An approved invoice must go to a treasury platform immediately | Triggered by an **ERP business event** |
| P2P | FBDI import finished: process the result | Triggered by the **FBDI callback** |
| O2C | E-commerce checks a customer's credit before accepting an order | Real-time sync lookup |

### 2.5 When to use / avoid
- ✅ Something **happens** and must be handled **now**, record by record.
- ✅ A system needs to **ask** a question and get an answer.
- ❌ Large batches ("send me 50,000 rows") → scheduled + bulk tools.
- ❌ Work with no natural caller (nightly sync) → scheduled.

### 2.6 Edge cases
- **Bursts**: 10,000 calls at once can hit concurrency limits (sync calls are limited per message pack; async calls queue).
- **Retries by the caller** create duplicates unless the flow is **idempotent** (check before create).
- **Exposed endpoint** = attack surface: least-privilege invoker users, OAuth, allowlists.

---

## 3. Scheduled Integrations

### 3.1 Concept
A scheduled integration has **no trigger connection**. It starts from a **clock** (or a manual **Submit now**) and usually **pulls** data from somewhere.

```
⏰ Schedule ──▶ [Schedule start] → read source (Fusion / SFTP / DB) → transform → deliver
```

### 3.2 Defining the schedule
| Option | Example | Use when |
|---|---|---|
| **Simple** | Every 1 hour; daily at 02:00 | Straightforward frequencies |
| **iCal expression** | `FREQ=DAILY;BYHOUR=6;BYMINUTE=30` · `FREQ=WEEKLY;BYDAY=MO,WE,FR;BYHOUR=22` · `FREQ=MONTHLY;BYMONTHDAY=1;BYHOUR=1` | Precise or business-calendar timing |

Ways to run:
- **Start schedule**: runs according to the schedule.
- **Submit now**: run immediately. **As part of the schedule** = runs in sequence with the schedule and **shares schedule parameters**; **ad hoc** = an independent run.

### 3.3 Schedule parameters (the delta pattern)
- Scalar values that **persist between runs** (e.g. `lastRunDate`, `lastProcessedId`).
- Up to **five** schedule parameters per scheduled integration.
- Can be overridden on Submit now and updated inside the flow with **Assign**.
- Classic **delta** pattern:
  1. Read `lastRunDate`
  2. Fetch only records changed after it
  3. Process
  4. **Only if successful**, set `lastRunDate` = this run's start time

### 3.4 Key characteristics & limits
| Fact | Detail |
|---|---|
| Max duration | **6 hours** (longer runs are terminated) |
| Concurrency | **One** instance of a given scheduled integration at a time for scheduled/out-of-band runs, and **one** for ad-hoc runs. The next run waits, so runs never overlap |
| Caller | None, so the result goes to **files, target systems, notifications and logs** |
| Good partners | Stage File, FTP, HCM Extracts, BIP, Atom feeds, FBDI/HDL |

### 3.5 Fusion examples
| Pillar | Requirement |
|---|---|
| HCM | Every 30 minutes, poll the **New Hire / Termination Atom feeds** and provision users downstream |
| HCM | Nightly: pick up the **HCM Extract** output, PGP-encrypt it, SFTP it to the payroll vendor |
| HCM | Nightly: load a **contacts CSV** from SFTP into Fusion |
| P2P | Every evening: pick up OCR invoice files → AP **FBDI** import |
| P2P | After the payment run: send the **payment file** to the bank |
| O2C | Every morning: load the **bank lockbox** file into Receivables |

### 3.6 Edge cases
- **Run takes longer than the interval** (hourly job runs 80 min) → the next run waits; backlog grows. Fix the design or the frequency.
- **Time zones**: the schedule runs in the configured time zone; vendors and Fusion may use others. Mind daylight-saving clients (US/UK).
- **Missed or failed run** → with the delta pattern, the next run catches up, **provided** you didn't advance `lastRunDate` on failure.
- **No data / no file** → decide: silent success, or alert? (Business usually wants "no file received" alerts.)
- **Too many schedules** firing at the same minute → stagger them (e.g. :05, :20, :35).

---

## 4. Event Integrations

### 4.1 Concept: publish / subscribe
Instead of A calling B, C and D directly, A **announces** "something happened" (publishes an **event**). Anyone interested **subscribes** and reacts independently.

```
                          ┌──▶ [Event integration] Create AD account
[Publisher integration] ──┼──▶ [Event integration] Issue badge
   "WorkerOnboarded"      └──▶ [Event integration] Enrol in LMS
```

**Why it matters:** **decoupling**. The publisher doesn't know or care how many subscribers exist. Adding a fourth subscriber (e.g. a laptop request) needs **no change** to the publisher.

### 4.2 How it works in OIC 3
| Step | What you do |
|---|---|
| 1. **Define the event** | In a project (Events section) or globally: give it a name and a payload structure in **JSON or XML schema**. Events can be shared with other projects |
| 2. **Publish** | In an **application** or **schedule** integration, add a **Publish event** action (a Map before it fills the payload) |
| 3. **Subscribe** | Create an integration of style **Event**, choose the event; it runs every time the event is published. **Multiple integrations** can subscribe to the same event |
| Filters | Subscribers can use **header-based filters** (e.g. only events where `country = IN`) |
| System events | OIC raises some events itself; you can subscribe to those (within a project) without publishing them |
| Limit | A maximum of **50** integrations can subscribe to events per service instance |

### 4.3 Three kinds of "event" on Fusion projects (don't confuse them)
| Kind | Who raises it | How OIC receives it | OIC style |
|---|---|---|---|
| **OIC events** (pub/sub) | Your own integrations (Publish event action) | Subscription | **Event** integration |
| **Fusion ERP/SCM business events** (e.g. invoice approved, PO approved, FBDI callback) | Fusion | **ERP Cloud adapter as trigger** (Fusion pushes) | **Application** integration |
| **HCM Atom feeds** (new hire, termination, assignment change) | Fusion HCM | OIC **polls** them | **Schedule** integration |

> Interview gold: *"Fusion business events and OIC events are different. Fusion events come in through an adapter trigger in an app-driven integration. OIC events are internal pub/sub between my own integrations, consumed by Event-style integrations. HCM changes typically arrive via Atom feeds, which are polled, not pushed."*

### 4.4 When to use
- ✅ **One change, many consumers** (fan-out), each with its own logic and error handling.
- ✅ You expect **more consumers later**.
- ✅ Consumers shouldn't slow down or break the producer.
- ❌ You need an **answer** back (that's sync request–response).
- ❌ Steps must happen in a **strict order** with one transaction feel (use an orchestrating parent instead).

### 4.5 Edge cases
- **Ordering**: two events for the same worker (address change, then termination) may be processed out of order by subscribers. Use effective dates and timestamps.
- **Duplicates**: design subscribers to be **idempotent** (check before create).
- **One subscriber fails**: the others still succeed. That's the point, but you need **per-subscriber monitoring and resubmission**.
- **Schema changes**: changing the event payload affects **every** subscriber. Version events carefully (add fields; don't rename or remove).
- **Visibility**: "who reacts to this event?" isn't obvious from the publisher. Document subscribers.

---

## 5. Synchronous Request–Response

### 5.1 Concept
The caller sends a request and **waits** until the integration sends back the **result**. Like a phone call.

```
Caller ──request──▶ OIC ──▶ Fusion
Caller ◀─response── OIC ◀── Fusion     (caller blocked the whole time)
```

### 5.2 In OIC
- App-driven integration whose **REST trigger has a response** configured (or a request–response SOAP operation).
- The final mapping fills the **response**; the caller gets e.g. **HTTP 200** + body.

### 5.3 Limits that shape the design
| Limit | Value |
|---|---|
| Sync flow duration | **5 minutes** (caller gets **HTTP 502** after that) |
| Sync message timeout | **300 seconds** |
| Concurrency | Per message pack (new licence: 100 concurrent sync requests per pack, up to 2,000) |
| Resubmission | **Not possible** for failed sync instances: the caller must retry |

### 5.4 Fusion examples
HCM employee lookup · "does this candidate already exist?" · create one worker and return the Person Number · supplier portal invoice-status check · O2C credit check at checkout.

### 5.5 Design rules
1. Keep it **fast**: a few calls, small payloads, no long jobs.
2. Return **business outcomes** (NOT_FOUND, VALIDATION_ERROR) as normal responses; use faults for technical failures.
3. Make it **idempotent**: callers retry after timeouts.
4. Never wait for **FBDI/HDL/ESS** jobs inside a sync flow.

### 5.6 Edge cases
- Caller's timeout **shorter** than the flow → the caller retries while the first call is still running → duplicates.
- **Wait** action in a sync flow eats into the 5-minute budget.
- A sync **parent** calling sync **children**: the children's time counts against the parent's 5 minutes.

---

## 6. Asynchronous & Fire-and-Forget

### 6.1 Concepts
| Pattern | Caller gets | Result |
|---|---|---|
| **Async** (in the broad sense) | An **acknowledgement now** (e.g. HTTP **202 Accepted** + tracking ID) | Later, via a **callback** to the caller or the caller **polling** a status API |
| **Fire-and-forget** | Only the acknowledgement (**202**) | Never: the caller doesn't expect one |

```
FIRE-AND-FORGET:  Caller ──msg──▶ OIC   (202 back immediately)   OIC keeps working on its own

ASYNC + CALLBACK: Caller ──msg──▶ OIC (202 + id) … later … OIC ──result──▶ Caller's callback URL
ASYNC + POLLING:  Caller ──msg──▶ OIC (202 + id) … Caller ──"status of id?"──▶ OIC/target
```

### 6.2 In OIC
- App-driven integration whose **REST trigger has no response** → **fire-and-forget**; OIC replies **202 Accepted** and runs the flow in the background.
- **Scheduled** and **Event** integrations are always async (no waiting caller).
- A "result later" design = fire-and-forget trigger + (an invoke to the caller's callback endpoint **or** a separate sync status API).

### 6.3 Limits & behaviour
| Fact | Detail |
|---|---|
| Max duration | **6 hours** |
| Concurrency | Async requests beyond the executing limit are **queued**, not rejected (delays rather than failures) |
| Resubmission | **Errored async instances can be resubmitted** from the Errors page after fixing the cause |
| 202 meaning | **Received**, not **succeeded** |

### 6.4 Fusion: the "async business process" inside sync calls
| Process | The API call | The business process |
|---|---|---|
| **FBDI** import | Submit = **sync** (returns a request ID) | Runs as ESS jobs → **callback** event when done |
| **HDL** load | Submit = **sync** (returns an ID) | Background job → OIC **polls** status (While + Wait) |
| **ESS job** (`submitESSJobRequest`) | Returns a request ID | Poll `getESSJobStatus` |

### 6.5 Fusion examples
HCM termination → disable AD account (fire-and-forget) · new-hire account watcher (async, polling) · P2P approved invoice → treasury (event-driven, async) · bulk reorg manager reassignment (async) · AR lockbox load (scheduled → async).

### 6.6 Edge cases
- **Silent failures**: the caller already saw 202, so OIC must catch faults, **notify**, and leave the instance resubmittable.
- **Callback never arrives** → reconciliation job or timeout alert.
- **Ordering** between messages for the same record isn't guaranteed.
- **Resubmit starts from the beginning** of the flow, so design flows to be safe to re-run (idempotent).

---

## 7. Parent–Child Flows

### 7.1 Concept
Split a big integration into a **parent** that **orchestrates** and **children** that each do **one job**. The parent calls a child with the **Call Integration** action (in OIC 3 it appears as the **Integration** action), like calling a function.

```
PARENT  "Nightly onboarding"
  ├─ read new hires (Atom feed)
  └─ For-Each hire ──▶ CHILD "Provision worker"   (one hire per call)
                          ├─ create AD account
                          ├─ request badge
                          └─ notify manager
```

### 7.2 How it works in OIC 3
| Fact | Detail |
|---|---|
| Child type | An **app-driven** integration (REST trigger) that is **activated** |
| How to call | **Integration** action (Call Integration) → pick the child integration and operation → map the request |
| Sync child | Parent **waits** for the child's response (child time counts against the parent's limits) |
| Async / fire-and-forget child | Parent continues immediately, which is great for **fan-out** |
| Projects | A parent in one project can call a child in **another** project; a **global** (non-project) parent can call only **global** children |
| Dynamic invoke | A parent can choose which child to call **at runtime** (children sharing the same request/response) |
| Monitoring | Each child call is its **own instance**: parent + N child instances in Observability |

### 7.3 Why use it (the benefits interviewers expect)
| Benefit | Example |
|---|---|
| **Reuse** | `HCM_WORKER_CONTEXT_GET` child used by hire, promotion and transfer parents |
| **Smaller, readable flows** | Parent = "what happens", children = "how" |
| **Error isolation** | One worker's child fails; the parent records it and moves on |
| **Independent resubmit** | Resubmit only the failed **async** child instance, not the whole batch |
| **Scale & time limits** | Parent fans out async children, so no single instance carries the whole 6-hour load |
| **Team work** | Different developers own different children |

### 7.4 Costs & pitfalls
| Pitfall | Mitigation |
|---|---|
| **More instances = more messages** | Don't split trivial logic; keep children meaningful |
| **Contract coupling**: changing a child's request/response breaks parents | Treat child interfaces like APIs; version them |
| **Activation order**: child must be active before the parent works; deployments must include children | Deploy children first; include them in the same project deployment |
| **Tracing across instances** | Pass a **correlation ID** and business identifiers (e.g. Person Number, run ID) to every child |
| **Sync chains** (parent → child → grandchild, all sync) | Time adds up toward 5 minutes; prefer async children for heavy work |
| **Fan-out storms**: 5,000 async children at once | Throttle (batches, Wait), mind concurrency and Fusion API limits |

### 7.5 Fusion examples
| Pillar | Parent | Children |
|---|---|---|
| HCM | Scheduled Atom-feed poller | One async child per new hire (AD, badge, LMS) |
| HCM | Hire / promotion / transfer APIs | Shared sync children: worker context, position check |
| P2P | Scheduled invoice-file pickup | Child per file: build FBDI, zip, submit import |
| P2P | FBDI callback (app-driven, ERP adapter trigger) | Child: read the error report and notify AP |
| O2C | Nightly customer sync from CRM | Child per customer: create/update account |

---

## 8. Putting it all together: one realistic architecture

**Requirement:** *"When a new hire is created in Fusion HCM, provision them in Active Directory, the badge system and the LMS. HR wants a portal page showing onboarding status."*

```
① SCHEDULE (every 30 min)          HCM_NEWHIRE_FEED_POLL_SCH  (PARENT)
     │  polls New Hire Atom feed (schedule parameter = last entry processed)
     │  For-Each new hire
     ▼
② APP-DRIVEN, FIRE-AND-FORGET       HCM_NEWHIRE_PROVISION_ASYNC  (CHILD, one per hire)
     │  enriches worker data (worker context child), validates
     │  PUBLISH EVENT "WorkerOnboarded"
     ▼
③ EVENT integrations (subscribers, independent)
     ├─ HCM_EVT_AD_ACCOUNT        → create AD user
     ├─ HCM_EVT_BADGE_REQUEST     → badge system
     └─ HCM_EVT_LMS_ENROL         → LMS enrolment
          (each records its status in a status table, e.g. ATP)

④ APP-DRIVEN, SYNC                  HCM_ONBOARDING_STATUS_GET_SYNC
       portal calls GET /onboarding/{personNumber} → reads status table → returns
```

| Box | Style | Exchange pattern | Role |
|---|---|---|---|
| ① | Schedule | async (no caller) | Parent |
| ② | Application | fire-and-forget | Child + publisher |
| ③ | Event | async | Subscribers |
| ④ | Application | **sync** request–response | Standalone API |

Why this design works: polling fits HCM Atom feeds; one child per hire isolates failures and enables resubmit; events let IT add a fourth system later without touching ①/②; the portal gets a fast sync answer without waiting on any provisioning.

**P2P equivalent:** scheduled pickup of OCR files (parent) → child per file builds the FBDI and submits the import (sync submit, async job) → **app-driven** callback integration triggered by the ERP adapter when the import finishes → notification to AP with rejected rows.

---

## 9. Decision guide

```
Is there a system that CALLS us when something happens?
 ├─ YES → APPLICATION (app-driven)
 │        Does the caller need the result right now (and can we finish in seconds)?
 │         ├─ YES → SYNC request–response
 │         └─ NO  → Does the caller ever need the result?
 │                   ├─ YES → ASYNC (202 + callback or status API)
 │                   └─ NO  → FIRE-AND-FORGET
 └─ NO  → Is it time-based / batch / polling?
          ├─ YES → SCHEDULE
          └─ NO  → Is it "one change, many independent reactions" between our own integrations?
                   └─ YES → PUBLISH EVENT + EVENT integrations

Is the flow big, reused, or does it need per-item failure isolation?
 └─ YES → split into PARENT + CHILD(ren)  (async children for heavy / fan-out work)
```

---

## 10. Master comparison table

| | App-driven Sync | App-driven Async / F&F | Scheduled | Event | Parent–Child |
|---|---|---|---|---|---|
| **Starts by** | Call | Call | Clock / Submit now | Published OIC event | Parent's Call Integration |
| **Caller waits?** | Yes | No (202) | No caller | No caller | Depends on child type |
| **Max duration** | 5 min | 6 h | 6 h | 6 h (async) | Child's own limits; sync child counts in parent |
| **Resubmit failed instance** | ❌ | ✅ | ✅ | ✅ | ✅ for async children |
| **Volume sweet spot** | 1 record | 1 record / small sets | Batches, files | 1 change → N consumers | Large work split into units |
| **Typical Fusion fit** | Lookups, single create | Event handling, notifications, long work | Extracts, files, Atom feeds, FBDI/HDL | Fan-out after a business change | Reuse, per-item isolation |
| **Main risk** | Timeouts, duplicates on retry | Silent failures | Overlaps, missed deltas | Ordering, schema changes | Coupling, message cost |

---

## 11. Interview Q&A

**Q1. What are the integration styles in OIC 3?**
> Application (app-driven: starts when a trigger connection receives a request or event), Schedule (starts on a simple or iCal schedule, or Submit now) and Event (subscribes to OIC events published by other integrations).

**Q2. Difference between app-driven and scheduled integrations?**
> App-driven integrations are started by an incoming request or adapter event and can be sync, async or fire-and-forget. Scheduled integrations have no trigger connection; they start from a schedule, usually pull data in batches, use schedule parameters for deltas, run up to 6 hours, and only one instance of a given schedule runs at a time.

**Q3. How do you implement a delta load in a scheduled integration?**
> Store the last successful run timestamp in a schedule parameter, query only records changed after it, process, and update the parameter only at the end of a successful run, so a failed run is picked up again next time.

**Q4. What's an event integration and how is it different from a Fusion business event?**
> An OIC event integration subscribes to an event that another OIC integration publishes with the Publish event action (pub/sub between our own integrations). A Fusion business event, like an ERP invoice approval, is raised by Fusion and received through the ERP Cloud adapter as the trigger of an app-driven integration. HCM changes usually come through Atom feeds, which a scheduled integration polls.

**Q5. Why use publish/subscribe instead of one integration calling three systems?**
> Decoupling: the publisher doesn't need to know the consumers, each subscriber has its own error handling and resubmit, one failing system doesn't block the others, and adding a new consumer means adding a subscriber without changing the publisher.

**Q6. Sync vs async vs fire-and-forget?**
> Sync: the caller waits for the result (≤ 5 minutes in OIC, 502 after that). Async: the caller gets an acknowledgement now and the result later through a callback or by polling. Fire-and-forget: the caller gets only the acknowledgement (202) and never a result, so OIC must handle failures itself.

**Q7. Can you resubmit a failed sync integration?**
> No. Only asynchronous instances (app-driven async, scheduled, event, async children) can be resubmitted. For sync flows the caller must retry, so sync flows should be idempotent.

**Q8. FBDI: sync or async?**
> The submit call is synchronous and returns a request ID; the import itself runs asynchronously as ESS jobs, and Fusion notifies OIC via a callback event that an app-driven integration with the ERP adapter trigger receives.

**Q9. What is a parent–child pattern and why use it?**
> A parent integration orchestrates and calls child integrations with the Call Integration (Integration) action. Benefits: reuse, smaller flows, per-item error isolation, independent resubmission of async children, and spreading long work across instances.

**Q10. What are the downsides of parent–child?**
> More instances and messages, coupling through the child's contract, activation and deployment order (children must be active), harder end-to-end tracing (pass a correlation ID), and for sync children, their time counts toward the parent's limit.

**Q11. A scheduled job runs every hour but sometimes takes 90 minutes. What happens?**
> Only one instance of a given scheduled integration runs at a time, so the next run waits and a backlog builds. Fix it by reducing work per run (deltas, fan out to async children), changing the frequency, or moving bulk work to Fusion bulk tools.

**Q12. Design: "When a supplier is created in Fusion, update procurement portal, bank validation service and data warehouse." Which styles?**
> An app-driven integration triggered by the ERP business event for supplier creation, which publishes an OIC event (e.g. `SupplierCreated`); three event integrations subscribe, one per target. Each can fail and be resubmitted independently, and a new target later is just another subscriber.

**Q13. When would you choose polling over events?**
> When the source doesn't push (HCM Atom feeds, SFTP folders, some third-party APIs), when you need batching for volume, or when the target needs data at fixed times. Events/push are better for low-latency, low-to-medium volume changes.

---

## 12. Cheat sheet

```
3 QUESTIONS:  How does it start? (Application · Schedule · Event)
              Does the caller wait? (Sync · Async · Fire-and-forget)
              How is work split? (Single · Parent–Child)

APPLICATION   trigger connection (REST/SOAP/ERP adapter event/FBDI callback) · real time · sync/async/F&F
SCHEDULE      simple or iCal · Submit now · ≤5 schedule params (delta) · 6 h · 1 instance at a time
EVENT         define event (JSON/XML) → Publish event action → Event integrations subscribe · many subscribers · ≤50 subscribing integrations/instance
              ≠ Fusion business events (ERP adapter trigger, app-driven) ≠ HCM Atom feeds (polled, scheduled)
SYNC          caller waits · 5 min / 502 · no resubmit · keep fast & idempotent
ASYNC / F&F   202 = received, not succeeded · 6 h · queued when busy · resubmittable · notify on failure
PARENT–CHILD  Integration (Call Integration) action · child must be active · sync child shares parent time
              async children = fan-out · pass correlation ID · version child contracts
FUSION        FBDI submit sync → job async → callback | HDL submit → poll | ESS submit → poll
```