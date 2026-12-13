# OIC Events (Publish / Subscribe) — Understanding + Interview Prep Guide

> **Who this is for:** Aesh. You said you don't understand events or publish/subscribe yet, so this guide **starts from zero** with an everyday analogy. Then it explains the business context, your two integrations, what to fix, and interview questions with ready-to-say answers.

---

## Table of Contents

0. [Publish/Subscribe in plain English (read this first)](#0-publishsubscribe-in-plain-english)
1. [The context: what business problem is this solving?](#1-the-context)
2. [Core concepts: event, publisher, subscriber, custom header, filter](#2-core-concepts)
3. [Big-picture diagram](#3-big-picture-diagram)
4. [Step 1: Creating the event](#4-step-1-creating-the-event)
5. [Step 2: Publisher integration (AESHS APPL JOB EVENT PUBLISHER)](#5-step-2-publisher-integration)
6. [Step 3: Subscriber integration (AESH NOTIFY RECRUITER)](#6-step-3-subscriber-integration)
7. [End-to-end runtime trace with examples](#7-end-to-end-runtime-trace)
8. [Things to fix in your build](#8-things-to-fix-in-your-build)
9. [OIC Events vs Fusion business events vs calling an integration directly](#9-comparisons)
10. [Ready-to-say interview answers](#10-ready-to-say-interview-answers)
11. [Situational and scenario questions](#11-situational-and-scenario-questions)
12. [Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

---

## 0. Publish/Subscribe in plain English

### The YouTube analogy 📺

Think of a **YouTube channel**:

1. A creator **uploads a video once** → they **publish**.
2. Everyone who **subscribed** to the channel gets notified automatically.
3. The creator **doesn't know or care** who the subscribers are, or how many there are.
4. New people can **subscribe tomorrow** and the creator **changes nothing**.
5. One subscriber watches immediately, another later. Each does their own thing with it.
6. Some people only want certain videos. They **filter** (for example, only videos tagged "OIC").

That's **publish/subscribe (pub/sub)**:

| YouTube | OIC |
|---|---|
| The channel's video format (title, description, video) | **Event definition** (the structure / contract) |
| Creator uploading a video | **Publisher integration** using the **Publish event** action |
| Uploaded video | **Event message** (the actual data) |
| Subscribers | **Subscriber (event) integrations**, starting with **Subscribe to event** |
| Video tags | **Custom headers** |
| "Only notify me about OIC videos" | **Filter** on custom headers |

### Why not just call each system directly?

**Without pub/sub (point-to-point):**

```
Job Portal ──▶ OIC ──▶ email recruiter
                  └──▶ save to database
                  └──▶ create candidate in Fusion
                  └──▶ send acknowledgement to applicant
```

One integration does everything. If you need **a fifth action**, you **edit and redeploy** that integration. If the database is down, **the whole flow fails**, including the recruiter email.

**With pub/sub:**

```
Job Portal ──▶ Publisher ──(publishes "Job Application Received")──▶ [ OIC Event ]
                                                                         │
                     ┌──────────────────┬───────────────────┬────────────┘
                     ▼                  ▼                   ▼
             Notify Recruiter     Save to Database    Create Candidate
              (subscriber 1)       (subscriber 2)      (subscriber 3)
```

- The publisher's **only job** is to announce: "an application arrived".
- Each subscriber does **one thing**, **independently**. If one fails, the others still work.
- Need a new action? **Add a new subscriber.** The publisher is **untouched**.

> 💡 **The single most important idea:** pub/sub **decouples** the system that *knows something happened* from the systems that *need to react*. The publisher doesn't know who listens. The subscribers don't know who published.

---

## 1. The context

### What business problem is this solving?

Imagine a **company careers portal**. A candidate fills in a **job application**: name, total experience, and a list of skills with years for each. The portal sends it to OIC.

**The requirement:**
> "When a job application is received with at least one skill, **notify the recruiter by email** with the applicant's name, total experience, and a formatted list of skills."

### Why model it as an event and not a simple integration?

Because in a real company, **many teams care about a new application**:

| Who | What they do with it | Possible subscriber |
|---|---|---|
| Recruiter | Get an email to review | **AESH NOTIFY RECRUITER** ✅ (you built this one) |
| HR systems | Create the candidate in **Oracle Recruiting Cloud** | Future subscriber |
| Data team | Store it for **analytics/reporting** | Future subscriber |
| Candidate | Receive an **acknowledgement email** | Future subscriber |
| Hiring manager for a skill area | Get notified only for **OIC/AI** skills | Future subscriber with a **filter** |

Your training builds **one publisher and one subscriber**, but the **design is ready for many**. That is the point you should make in the interview.

> 🗣️ **Context in one line:** "A careers portal posts job applications to OIC. Instead of hard-wiring every downstream action into one integration, I **publish a 'Job Application' event**. Any number of integrations can subscribe independently. My subscriber notifies the recruiter with a formatted HTML email."

---

## 2. Core concepts

### 2.1 Event (event type / definition)

- A **named contract** that describes **what the message looks like**. You define it **once**, and publishers and subscribers both use it.
- Defined with a **JSON sample** or an **XML schema** (your screenshot: *Structure type = JSON Sample*).
- Has a **Name** (`EPS_202612_Job_Appl_Event`) and an auto-generated **Identifier** (`EPS_202612_JOB_APPL_EVENT`). The identifier is the stable technical ID.
- Can have up to **10 custom headers**.
- Oracle describes creating an event type as **defining a contract** between producers and subscribers.

### 2.2 Publisher

- **Any application or schedule integration** that contains a **Publish event** action.
- Your publisher is an **Application integration** (REST trigger) that **maps** the request into the event structure and **publishes** it.
- After publishing, it is **done**. It does **not wait** for subscribers.

### 2.3 Subscriber

- An integration created with the **Event** integration style. Its trigger is **Subscribe to event**.
- It runs **automatically every time** the event is published (and its filter matches).
- **Multiple integrations can subscribe to the same event**, and each gets its own copy.

### 2.4 Custom headers (your `owner` header)

- **Extra key-value labels** attached to the event, **outside the payload**. Think of them as **envelope labels**.
- **Why they exist: filtering.** Subscribers set **filters on custom headers**, so they only trigger for matching events. If the filter isn't satisfied, the subscribing integration is simply not triggered.
- To filter on a **payload field**, you **map that field to a custom header** in the publisher.
- Limit: **10 custom headers per event**.

**Example with your `owner` header:**

| Publisher sets `owner` = | Subscriber filter | Result |
|---|---|---|
| `AESH` | `owner = 'AESH'` | ✅ triggers |
| `RAHUL` | `owner = 'AESH'` | ❌ not triggered |

In a **shared training instance**, this is how you make sure **your** subscriber only reacts to **your** applications. It's the same idea as the JOBNAME filter in your ESS integration.

### 2.5 Event revisions ("Use latest revision")

- If you **change** an event's structure later, it gets a **new revision**.
- **Unchecked** (your setting): the integration stays **pinned** to the revision it was built with. It's **safe**, because a structure change won't silently break it.
- **Checked:** the integration always uses the **newest** revision. That's convenient, but a structure change could break your mappings.

> 🗣️ "I kept 'use latest revision' unchecked so my publisher and subscriber stay on a known, tested contract. If the event changes, I'll upgrade them deliberately."

### 2.6 What's under the hood?

OIC's native pub/sub runs on the **Application Event Service (AES)**, a native OIC eventing service built on **OCI Queue** and other OCI services. It delivers messages **reliably and asynchronously** between publishers and subscribers, and you never have to manage topics or queues yourself.

---

## 3. Big-picture diagram

```mermaid
flowchart LR
    P[Careers Portal] -- "POST /apply/job<br/>JSON application" --> T[REST Trigger<br/>jobApplication]
    subgraph PUB["Publisher: AESHS APPL JOB EVENT PUBLISHER (Application integration)"]
      T --> S{Switch<br/>count(skillName) > 0}
      S -- yes --> M[Map request → event<br/>+ custom header owner]
      M --> PE[Publish event<br/>EPS_202612_JOB_APPL_EVENT]
    end
    PE --> E[(OIC Event Service)]
    E -- "filter owner = 'AESH'" --> SUB1
    E -. future .-> SUB2[Create candidate in Recruiting]
    E -. future .-> SUB3[Store for analytics]
    subgraph SUB1["Subscriber: AESH NOTIFY RECRUITER (Event integration)"]
      SE[Subscribe to event] --> A1[Assign vSkillLst = '']
      A1 --> FE[For-each skill<br/>currSkill]
      FE --> A2[Assign: append<br/>&lt;LI&gt;skill - years&lt;/LI&gt;]
      A2 --> N[Notification<br/>HTML email to recruiter]
    end
```

---

## 4. Step 1: Creating the event

**Your screenshots:** *Edit event → Define event structure → Configure custom header*

| Setting | Your value | Why |
|---|---|---|
| Name | `EPS_202612_Job_Appl_Event` | Human-readable. Letters, numbers, `_` `-`, max 50 characters, must start with a letter. |
| Identifier | `EPS_202612_JOB_APPL_EVENT` | Auto-generated technical ID used internally |
| Structure type | **JSON Sample** | The event contract. Easiest for JSON-based apps. |
| Custom header | `owner` | For subscriber **filtering** |

**Your event JSON sample:**

```json
{
  "Applicant Name": "abc",
  "Total years of Exp": 10,
  "skills": [ { "skillName": "abc", "No of years": 10 } ]
}
```

- `skills` is an **array**, so one applicant has many skills. That's why the subscriber needs a **for-each**.

> ⚠️ **Spaces in JSON keys:** OIC converts JSON into XML internally, and **XML element names can't contain spaces**. So OIC **encodes each space** as `_0x737063_` (hex for "spc"). That's why your mapper shows `Applicant_0x737063_Name` and `No_0x737063_of_0x737063_years`. It **works**, but it's ugly and error-prone. **Best practice: use camelCase keys** like `applicantName`, `totalYearsOfExp`, `noOfYears`. Interviewers love this detail.

---

## 5. Step 2: Publisher integration

**Name:** `AESHS APPL JOB EVENT PUBLISHER`. **Style:** Application integration.

### 5.1 REST trigger `jobApplication`

| Setting | Value | Why |
|---|---|---|
| Resource path | `/apply/job` | The portal posts applications here |
| Method | **POST** | It **submits new data** (creates an application) |
| Request | JSON application (below) | The portal's contract |
| Response | **None** | **One-way (fire-and-forget).** The portal just hands over the application. OIC accepts it and processes it asynchronously. |

```json
{
  "Application Name": "aesh",
  "Total number of years of experience": 3,
  "skills": [
    { "skillName": "AI Engineer",   "Number of years of experience": 1.5 },
    { "skillName": "OIC Architect", "Number of years of experience": 1.5 }
  ]
}
```

> **Two contracts, one mapper:** the **trigger's** field names ("Application Name", "Total number of years of experience") differ from the **event's** field names ("Applicant Name", "Total years of Exp"). That's fine and actually realistic. The **portal's contract** and the **event's contract** are independent, and the **Map** action translates between them. (Double-check whether "Application Name" was meant to be "Applicant Name".)

### 5.2 Switch: `count(skillName) > 0`

- **Business rule:** only publish applications that list **at least one skill**.
- `count()` returns how many `skillName` elements exist in the `skills` array.
- **Why validate before publishing?** Every subscriber would otherwise receive and process **bad data**. Validate **once at the source** instead of in every subscriber.
- ⚠️ There is **no Otherwise branch**, so applications with zero skills are **silently dropped**. See section 8.

### 5.3 Map → Publish event

- **Map** = transform the REST request into the **event structure**, and set the **custom header** `owner` (for example `'AESH'`).
- **Publish event** `EPS_202612_Job_Appl_Event1` → select the event `EPS_202612_JOB_APPL_EVENT`.
- After this, the publisher instance **ends**. It does **not** know or wait for subscribers.

---

## 6. Step 3: Subscriber integration

**Name:** `AESH NOTIFY RECRUITER`. **Style:** **Event** integration.

### 6.1 Subscribe to event (trigger)

- Event: `EPS_202612_Job_Appl_Event`, with **Edit Filter** available. Set the filter on the custom header, for example `owner = 'AESH'`.
- **Use latest revision:** unchecked (see 2.5).
- The source tree shows **`EventHeaders`** (Standard + **Custom** headers) and **`request-wrapper`** (the payload). That's the event **envelope + content** in one place.

### 6.2 Assign `vSkillLst = ''`

- Creates an **empty string variable** **before** the loop.
- **Why outside the loop?** A variable must be **declared before the for-each** so it **keeps its value across iterations** and is **still available after the loop** for the notification. *(Same reason as `vOutputFileRef` in your ESS integration.)*

### 6.3 For-each over skills

| Setting | Value |
|---|---|
| Repeating element | `/execute/request-wrapper/skills` |
| Current element name | `currSkill` |

**Why a for-each?** `skills` is an **array** of unknown length (1 skill or 20). The loop processes each skill one by one.

### 6.4 Assign inside the loop: string accumulation

```xpath
vSkillLst = concat($vSkillLst, '<LI>', $currSkill/skills/skillName, ' - ',
                   $currSkill/skills/No_0x737063_of_0x737063_years, ' years</LI>')
```

**The accumulator pattern:** each iteration takes the **current value** and **appends** one more list item.

| Iteration | `vSkillLst` after the assign |
|---|---|
| start | `''` |
| 1 (AI Engineer) | `<LI>AI Engineer - 1.5 years</LI>` |
| 2 (OIC Architect) | `<LI>AI Engineer - 1.5 years</LI><LI>OIC Architect - 1.5 years</LI>` |

`<LI>` is an HTML **list item**. The notification body wraps it in `<ul>…</ul>`, so it shows as **bullet points**.

> 🗣️ "I used the **accumulator pattern**: initialise an empty string before the loop, append one HTML `<li>` per skill inside the loop, and use the final string in the email."

### 6.5 Notification (HTML email)

- **Subject:** `'Job Application Received'`
- **Body:** HTML with a table (name, experience) and a `<ul>{P_SKILL_LIST}</ul>`.
- **Parameters** replace the `{…}` placeholders at runtime:

| Placeholder | Mapped to |
|---|---|
| `{P_APPL_NAME}` | `Applicant_0x737063_Name` |
| `{P_TOT_EXP}` | `Total_…_Exp` |
| `{P_SKILL_LIST}` | `$vSkillLst` |

**Why HTML?** It gives a professional, readable email: a table plus bullet points instead of plain text.

---

## 7. End-to-end runtime trace

**1. Portal → publisher**

```http
POST /ic/api/integration/v1/flows/rest/AESHS_APPL_JOB_EVENT_PUBLISHER/1.0/apply/job
Content-Type: application/json

{ "Application Name": "Aesh", "Total number of years of experience": 3,
  "skills": [ { "skillName": "AI Engineer", "Number of years of experience": 1.5 },
              { "skillName": "OIC Architect", "Number of years of experience": 1.5 } ] }
```

→ The portal immediately gets an **acknowledgement** (an "accepted" response, no body), because the trigger is one-way.

**2. Publisher:** `count(skillName)` = 2 > 0 → Map → **Publish** event with header `owner = AESH`. The publisher instance **completes**.

**3. Event service:** finds subscribers of `EPS_202612_JOB_APPL_EVENT` → checks filters → `owner = 'AESH'` ✅ → starts **AESH NOTIFY RECRUITER**.

**4. Subscriber:** `vSkillLst = ''` → loop ×2 → `vSkillLst = <LI>AI Engineer - 1.5 years</LI><LI>OIC Architect - 1.5 years</LI>` → Notification.

**5. Recruiter's inbox:**

```
Subject: Job Application Received

Hi,
A job application has been received with the following details:
  Applicant Name:            Aesh
  Total Years of Experience: 3
Skills:
  • AI Engineer - 1.5 years
  • OIC Architect - 1.5 years
Thanks,
AESHS Supreme Team
```

**Negative example:** `"skills": []` → `count` = 0 → nothing is published → no email. The portal still got "accepted", which is why section 8 matters.

---

## 8. Things to fix in your build

| # | Issue | Why it matters | Fix |
|---|---|---|---|
| 1 | **Spaces in JSON keys** → `_0x737063_` encoding | Ugly, hard-to-read XPath and easy to break | Use camelCase keys (`applicantName`, `noOfYears`) |
| 2 | **No Otherwise branch** on the Switch | Zero-skill applications vanish silently, and the portal thinks they were accepted | Otherwise → log + notify support, or make the trigger return **400 Bad Request** (which needs a response) |
| 3 | **Custom header `owner` defined but filter unused?** | A header with no mapping and no filter has no effect | Map `owner` in the publisher Map, and set **Edit Filter** in the subscriber (`owner = 'AESH'`) |
| 4 | **Number types in samples** | Trigger sample uses `1.5` but the event sample uses `10`. Sample-based schemas can infer types from the sample value. | Use decimal sample values (e.g. `10.5`) wherever decimals are possible |
| 5 | **Field name mismatch** ("Application Name" vs "Applicant Name") | Probably a typo, and could confuse the interviewer | Align the naming, or explain it as two independent contracts |
| 6 | **Recipient hardcoded** | Recruiter email differs per environment or team | Keep it in a **lookup** |
| 7 | **HTML built from user input** | A name containing `<` or `&` could break the email layout | Escape or sanitise text values (good to mention) |
| 8 | **No business identifier** | Hard to find a specific applicant's instance in monitoring | Track **applicant name** in both integrations |

---

## 9. Comparisons

### 9.1 OIC Events vs Fusion business events (your ESS training)

| | **OIC Event** (this one) | **Fusion business event** (ESS receive) |
|---|---|---|
| Who raises it | **An OIC integration** (Publish event action) | **Fusion application** (e.g. ERP Integration Outbound Event) |
| Who defines the structure | **You** (JSON sample / XML schema) | **Oracle** (predefined) |
| How you receive it | **Event integration** → *Subscribe to event* | Application integration with **ERP/HCM adapter trigger** |
| Filtering | Filters on **custom headers** | **XPath filter expression** on the payload |
| Scope | **Inside OIC** | **Fusion → OIC** |

> 🗣️ "Both are event-driven, but an **OIC event** is raised by **my own integration** with a structure I define, while a **Fusion business event** is raised by **the Fusion application**, and I consume it through the ERP or HCM adapter trigger."

### 9.2 Publish event vs calling another integration directly

| | **Publish event** | **Call integration action (direct)** |
|---|---|---|
| Caller knows the target? | ❌ No | ✅ Yes, it names the target integration |
| Number of receivers | **0 to many** | **Exactly one** |
| Adding a new receiver | Create a subscriber. **No change to the publisher.** | **Edit and redeploy** the caller |
| Response back to the caller | ❌ No (asynchronous) | ✅ Possible (synchronous) |
| Coupling | **Loose** | **Tight** |
| Use when | Fan-out, independent reactions | You need one specific target, or need its response |

### 9.3 All four asynchronous patterns you now know

| Pattern | How you learn something happened | Your training |
|---|---|---|
| **Polling** | You keep asking | HDL status loop |
| **Fusion business event** | Fusion pushes an event | ESS receive |
| **Callback URL** | The target calls your URL back | (ESS alternative) |
| **OIC pub/sub event** | Your own integration publishes, subscribers react | **This one** |

---

## 10. Ready-to-say interview answers

**What is an event in OIC?**
> "An event in OIC is a **named message contract**, defined with a JSON sample or XML schema, that one integration **publishes** and other integrations **subscribe** to. It lets integrations communicate **without knowing about each other**."

**What is publish/subscribe?**
> "Publish/subscribe is a **messaging pattern** where a **publisher** sends a message to an event channel without knowing who will receive it, and **subscribers** that registered interest each receive their own copy. It **decouples** producers from consumers, so I can add or remove subscribers **without changing the publisher**, and one subscriber failing doesn't affect the others."

**Explain your integration.**
> "I built a job-application flow using OIC events. A careers portal POSTs an application to a REST trigger in my **publisher** integration. It validates that the application has **at least one skill**, maps it to the event structure, sets an `owner` **custom header**, and **publishes** the event. A separate **event integration**, AESH NOTIFY RECRUITER, **subscribes** to it. It loops through the skills array using the **accumulator pattern** to build an HTML bullet list, then sends the recruiter a formatted **HTML email**. Because it's pub/sub, more subscribers, like creating the candidate in Recruiting Cloud or storing the application for analytics, can be added **without touching the publisher**."

**Why custom headers?**
> "Custom headers are labels on the event outside the payload. Subscribers **filter** on them, so an integration only triggers when the filter matches, which avoids unnecessary instances. To filter on a payload field, I map that field into a header in the publisher."

**Why is the trigger one-way (no response)?**
> "The portal only needs to know the application was **accepted**. Everything after that is **asynchronous**. Keeping it one-way makes the portal call fast and independent of how many subscribers there are, or how slow they are."

---

## 11. Situational and scenario questions

**Q1. Tomorrow HR wants every application stored in a database too. What changes?**
Create a **new subscriber integration** that writes to the database. The **publisher doesn't change**, and neither does the recruiter subscriber. That's the main benefit of pub/sub.

**Q2. The email server is down. Does the database subscriber still work?**
Yes. Each subscriber is an **independent integration instance**. A failure in one doesn't affect the others or the publisher.

**Q3. Only the "OIC" hiring manager should be notified for OIC skills. How?**
In the publisher, map a value (for example a primary-skill flag or department) into a **custom header**. In that manager's subscriber, set a **filter** on the header. Up to 10 custom headers per event are allowed.

**Q4. Why validate (count > 0) in the publisher and not in the subscriber?**
Validate **once at the source**. Otherwise every subscriber would receive bad data and have to repeat the same validation.

**Q5. A zero-skill application is posted. What happens, and what should happen?**
Now: nothing is published and no error comes back, because the call is one-way. It should either be **rejected** with a **400** (make the trigger return a response) or **logged and alerted** in an Otherwise branch.

**Q6. Can the publisher get a response from the subscriber?**
No. Publishing is **fire-and-forget**. If you need a response from a specific integration, use the **Call integration** action instead.

**Q7. Why is `vSkillLst` initialised outside the for-each?**
So it **persists across iterations** (the accumulator) and is **available after the loop** for the notification.

**Q8. Why do your fields look like `Applicant_0x737063_Name`?**
OIC converts JSON into XML internally, and XML names can't have spaces, so each space is encoded as `_0x737063_` ("spc" in hex). Best practice is camelCase JSON keys.

**Q9. What does "Use latest revision" do?**
Checked: always use the newest event structure. Unchecked: stay pinned to the tested revision. I keep it unchecked for stability.

**Q10. Which integration styles did you use?**
The publisher is an **Application** integration (REST trigger). The subscriber is an **Event** integration (Subscribe to event trigger). A publisher can be an application or a schedule integration.

**Q11. How is pub/sub different from your ESS business-event integration?**
ESS consumed a **Fusion-raised** event through the **ERP adapter trigger**, with an **XPath filter**. Here **my own integration publishes** an **OIC event** with a structure I defined, and subscribers filter on **custom headers**.

**Q12. Is delivery reliable? What's underneath?**
OIC pub/sub runs on the **Application Event Service**, built on **OCI Queue**, which is a managed, reliable, asynchronous messaging service. I don't manage topics or queues myself.

**Q13. 1,000 applications are posted in a minute. Any concern?**
The publisher is lightweight and one-way, so it scales. Each event creates subscriber instances processed asynchronously. I'd watch OIC message-pack consumption and email volume limits, and maybe send a **digest** email instead of one per application.

**Q14. How do you test or troubleshoot?**
POST a sample to the publisher → check the publisher instance (did it publish?) → check the **Events page**, which shows the event's **publishers and subscribers** → check the subscriber instance's activity stream → confirm the email.

**Q15. When would you NOT use events?**
When there's exactly **one** target and you need its **response synchronously**, for example a validation API. A direct invoke or call is simpler there.

---

## 12. Quick revision cheat sheet

```text
Pub/Sub          = publisher announces once; any number of subscribers react independently
Analogy          = YouTube channel: upload once, all subscribers notified, add subscribers anytime
Event            = named contract (JSON sample / XML schema), Name + Identifier
Custom headers   = labels outside payload, used for subscriber FILTERS (max 10 per event)
Revision         = "Use latest revision" unchecked → pinned to tested contract
Publisher        = Application/Schedule integration + Publish event action (fire-and-forget)
Subscriber       = Event integration, trigger = Subscribe to event (+ Edit Filter)
Under the hood   = Application Event Service on OCI Queue (reliable, async)
Your publisher   = REST POST /apply/job (one-way) → Switch count(skillName)>0 → Map → Publish
Your subscriber  = Subscribe → vSkillLst='' → for-each skills (currSkill)
                   → vSkillLst = concat(vSkillLst,'<LI>',skill,' - ',years,' years</LI>')
                   → HTML Notification {P_APPL_NAME} {P_TOT_EXP} {P_SKILL_LIST}
_0x737063_       = encoded space in JSON keys → use camelCase
Benefits         = decoupling, fan-out, independent failure, add subscribers w/o changes
vs Call action   = call = 1 known target + can return response; event = 0..n unknown, no response
vs Fusion event  = Fusion raises (ERP/HCM adapter, XPath filter) vs OIC raises (custom headers)
Fixes            = camelCase keys, Otherwise branch/400, map+filter owner header,
                   decimal samples, lookup for recipient, escape HTML, business identifier
```

---

### Final tip

When you explain this in the interview, **start with the "why"** before the "how": *"Many systems need to react to a new job application, so I used pub/sub to decouple them."* Then walk through publisher → event → subscriber. Showing that you understand **why the pattern exists** is what impresses a 20-year architect.