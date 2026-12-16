# Fusion Business Events using OIC: Understanding and Interview Prep Guide

> **Your build:** `AESH APINV Created Event` (identifier `AESH_APINV_CREATED_EVENT`), an app-driven integration that wakes up when a **Payables invoice is created** in Fusion.
> **How to use this guide:** Read Part 0 until the story clicks. Everything after it hangs on the same story, in the same format as your ESS and FBDI guides.

---

## Table of Contents

0. [The whole thing in plain English (read this first)](#0-the-whole-thing-in-plain-english)
1. [What is a business event?](#1-what-is-a-business-event)
2. [Business events vs everything you already know](#2-business-events-vs-everything-you-already-know)
3. [Step 1: Discover and check events with the REST API (Postman)](#3-step-1-discover-and-check-events)
4. [Step 2: Enable Payables events with the profile option](#4-step-2-enable-payables-events)
5. [Step 3: Build the subscriber integration in OIC](#5-step-3-build-the-subscriber-integration)
6. [Step 4: What the integration does with the event](#6-step-4-what-the-integration-does-with-the-event)
7. [Big-picture sequence diagram](#7-big-picture-sequence-diagram)
8. [End-to-end runtime trace](#8-end-to-end-runtime-trace)
9. [Payables business events list](#9-payables-business-events-list)
10. ["My event isn't firing": troubleshooting checklist](#10-troubleshooting-checklist)
11. [Situational and scenario questions with model answers](#11-situational-and-scenario-questions)
12. [Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

---

## 0. The whole thing in plain English

### The YouTube "Subscribe + 🔔" analogy

Think about how YouTube notifications work:

1. A **channel** uploads a new video (**something happens in Fusion**: an AP invoice is created).
2. The channel only sends alerts if its **"notify subscribers" setting is ON** (the **business event is enabled** in Fusion: the **profile option** or **EnabledFlag**).
3. **You** press **Subscribe** (you **activate** the OIC integration, and OIC **registers a subscription** with Fusion).
4. When a video is uploaded, you get a **notification** with the **video ID and title**, not the whole video (the **event payload** carries key details, like the invoice ID).
5. You **tap the notification** to watch the full video (OIC can **call the Invoices REST API** with that ID to fetch full details).
6. You **didn't keep refreshing** the channel page, because YouTube **pushed** it to you (**push, not polling**).

| YouTube | Fusion business events in OIC |
|---|---|
| Channel uploads a video | User or REST API **creates an AP invoice** |
| Channel's "notify subscribers" switch | **Profile option `AP: Enable Business Events` = Yes** (Payables), or **`EnabledFlag = true`** (other ERP events) |
| Checking whether notifications are on | **Postman GET `erpBusinessEvents`** → look at **EnabledFlag** |
| You press Subscribe | **Activate** `AESH APINV Created Event`, and OIC **registers the subscription** |
| The notification | The **event message** pushed to OIC (**asynchronous**) |
| Only alerts from channels you care about | **Filter expression** on the trigger |
| Tap to watch the full video | **Call the Invoices REST API** with the ID from the payload |

> 💡 **The single most important idea:** a business event is **Fusion telling OIC "something just happened"**, the moment it happens. OIC doesn't ask. It **listens**. For this to work, **two switches must be ON**: the event must be **enabled in Fusion**, and an **active OIC integration must be subscribed** to it.

### In one paragraph (your interview pitch)

> "Fusion publishes **business events** (also called **public events**) when key things happen, for example **Payables Invoice Created**. To use one in OIC, I first check the event in Fusion using the **ERP Business Events REST API** (`/fscmRestApi/resources/11.13.18.05/erpBusinessEvents`), filtering with `q=BusinessEventCode LIKE 'Payables%'`, and look at the **EnabledFlag**. Payables events are enabled through the **`AP: Enable Business Events`** profile option at **site** level in **Manage Administrator Profile Values**. Then I built an **app-driven integration** with the **Oracle ERP Cloud Adapter as the trigger**, choosing **Receive Business Events raised within ERP Cloud** and selecting the invoice-created event. When I **activate** it, OIC **registers a subscription** in Fusion, and from then on Fusion **pushes** the event to OIC **asynchronously** every time an invoice is created. The integration can then **filter** the events, fetch full invoice details through REST if needed, and send them to a downstream system."

---

## 1. What is a business event?

### 1.1 Definition

A **business event** (Oracle also calls it a **public event**) is a **signal Fusion raises when a meaningful business action happens**: an invoice is created, validated or approved, a payment is made, a hold is released, and so on. The signal carries a small **payload** about what happened.

Oracle's description: the application sends these signals **whenever the event occurs**, and for Payables, regardless of whether the invoice was created **from the UI or through the REST API**.

### 1.2 Push vs pull

| | **Pull (polling)** | **Push (business event)** |
|---|---|---|
| How | OIC asks Fusion every N minutes: "any new invoices?" | Fusion tells OIC **the moment** an invoice is created |
| Integration type | **Scheduled** | **App-driven** (event-triggered) |
| Speed | Delayed until the next poll | **Near real time** |
| Waste | Many empty polls | **None**: runs only when something happens |
| Example | Nightly BIP report of new invoices | **Payables Invoice Created** event |

### 1.3 Asynchronous (from your notes)

**Business event processing is asynchronous.** Fusion raises the event and carries on, without waiting for OIC. OIC receives it shortly after and processes it in its **own instance**. That means:
- the Fusion user creating the invoice **never waits** for OIC,
- and if OIC fails, **the invoice in Fusion is not affected**.

---

## 2. Business events vs everything you already know

You've now used **the same ERP Cloud Adapter trigger** in three different ways. This table is interview gold.

| | **Business event** (this) | **ESS export** (your ESS build) | **FBDI callback** (your FBDI build) |
|---|---|---|---|
| What it signals | A **business action** (invoice created) | `exportBulkData` **finished** | `importBulkData` **finished** |
| Who causes it | **Any user or process** in Fusion | **Your** OIC integration | **Your** OIC integration |
| ERP adapter trigger option | **Receive Business Events raised within ERP Cloud** → pick the event | Business Events → **ERP Integration Outbound Event** | **Receive Callback Message upon completion of FBDI bulk import** |
| Needs enabling in Fusion? | **Yes**: profile option or EnabledFlag | `EnableEvent=Y` in the job options | **Enable callback** in the invoke |
| Number of integrations | **1** (just the listener) | 2 | 2 |

**Other "event" ideas, so you don't mix them up:**

| Term | Meaning |
|---|---|
| **Fusion business event** (this guide) | Fusion → OIC: "something happened in ERP" |
| **OIC Event** (left panel → Events) | OIC → OIC publish/subscribe between your **own** integrations |
| **HCM Atom feeds / HCM events** | HCM's way of telling OIC about worker changes (through the HCM adapter) |

> **Interview line:** "The ERP Cloud adapter trigger can listen to three things: **business events** like invoice created, the **outbound event** when exportBulkData finishes, and the **FBDI callback** when importBulkData finishes. Business events are raised by business activity itself, while the other two are completions of jobs my own integrations submitted."

---

## 3. Step 1: Discover and check events

### 3.1 Why use the REST API?

Before subscribing, you want to know: **What is the event called?** **Is it enabled?** Fusion exposes this through the **ERP Business Events REST API**, and Postman is the easiest way to call it.

### 3.2 Your steps (from your notes)

1. **Documentation:** docs.oracle.com → *REST API for Oracle Fusion Cloud Financials* → **ERP Business Events** → **Get all business event records**.
2. **Postman request:**
   ```http
   GET https://<fusion-pod>/fscmRestApi/resources/11.13.18.05/erpBusinessEvents
   ```
3. **Authorization tab:** Basic Auth with a Fusion user. The user needs the privilege **Access FSCM Integration Rest Service** (`FUN_FSCM_REST_SERVICE_ACCESS_INTEGRATION_PRIV`).
4. **Params tab:** filter with `q`:
   ```text
   q = BusinessEventCode LIKE 'Payables%'
   q = BusinessEventCode LIKE 'Receivables%'
   ```
5. **Read the response**, and especially **`EnabledFlag`**.

### 3.3 What the response looks like

```json
{
  "items": [
    {
      "BusinessEventCode": "ReceivablesInvoiceCompleted",
      "BusinessEventIdentifier": "FinArShared_Receivables_Invoice_Completed",
      "EnabledFlag": false,
      "ErpBusinessEventId": 100100104470418,
      "CreationDate": "2018-12-27T09:43:55.243+00:00",
      "LastUpdateDate": "2019-03-19T03:20:23.986+00:00"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `BusinessEventCode` | The event's code, e.g. `ReceivablesInvoiceCompleted` |
| `BusinessEventIdentifier` | Internal identifier |
| **`EnabledFlag`** | **`true` = the event will be raised. `false` = Fusion stays silent**, even if OIC subscribes |
| `ErpBusinessEventId` | The record's ID, needed if you enable it through REST |

### 3.4 Why `q` with `LIKE 'Payables%'`?

There are many events across modules. `q` is the REST **filter** (like a SQL `WHERE`), and `LIKE 'Payables%'` means *"codes starting with Payables"*. It's the same `%` wildcard idea as in SQL.

### 3.5 Enabling through REST (for events that use EnabledFlag)

For many Financials events (Receivables, for example), you enable an event by **PATCHing** its record:

```http
PATCH https://<fusion-pod>/fscmRestApi/resources/11.13.18.05/erpBusinessEvents/{ErpBusinessEventId}
Content-Type: application/json

{ "EnabledFlag": true }
```

Then GET again and confirm `"EnabledFlag": true`.

> 💡 **From your notes:** *"Check the EnabledFlag. If it's true, only then will you be able to use it."* Exactly right. An event with `EnabledFlag = false` is like a channel with notifications switched off. Subscribing does nothing.

---

## 4. Step 2: Enable Payables events

### 4.1 Why a profile option?

**Payables** business events are switched on by a **profile option**: **`AP: Enable Business Events`** at **site level**. (Its internal profile code is `ORA_AP_ENABLE_BUSINESS_EVENTS`. Oracle's ERP adapter troubleshooting guide tells you to set it to Y when Payables invoice events aren't being sent.)

A **profile option** is a Fusion **setting**. The **site** level means it applies to **everyone** in the instance (versus product or user levels).

### 4.2 Your steps (from your notes)

1. **Setup and Maintenance** → global search → `manage%admin%profile%values` → open **Manage Administrator Profile Values**.
2. **Profile Display Name:** `AP%Event` → **Search**.
3. Select **AP: Enable Business Events**.
4. In **Profile Values**: **Profile Level = Site**, **Profile Value = Yes**.
5. **Save and Close**.
6. **Sign out and sign in again** so the change takes effect for your session.

> **Why sign out and back in?** Profile values are read and cached when your session starts. A fresh login picks up the new value.

### 4.3 Two "switches", one idea

| Module style | How you switch the event on |
|---|---|
| **Payables** | Profile option **AP: Enable Business Events** = Yes (site) |
| **Many other Financials events** (e.g. Receivables) | **REST PATCH** `EnabledFlag: true` on `erpBusinessEvents` |

Either way, the event must be **ON in Fusion** before OIC can ever receive it.

---

## 5. Step 3: Build the subscriber integration

### 5.1 Create the integration

| Setting | Value | Why |
|---|---|---|
| Type | **Application (app-driven)** | It starts when **another application (Fusion) sends something**, not on a schedule |
| Name | `AESH APINV Created Event` | |
| Identifier | `AESH_APINV_CREATED_EVENT` | Auto-generated from the name; it's the integration's unique ID (the same thing your FBDI lookup used as its key) |

### 5.2 The connection

Use your **Oracle ERP Cloud** connection with role **Trigger** (or Trigger and Invoke).

> ⚠️ **Security policy matters for event triggers:** Oracle's ERP adapter docs say event-based trigger connections **don't support OAuth**. Use **Username Password Token**, which is what you already use.

### 5.3 The trigger wizard

**Define the purpose of this trigger:**
- ◉ **Receive Business Events raised within ERP Cloud** ← this one
- ○ Receive Callback Message upon completion of FBDI bulk Import Job… (that's your FBDI Integration 2)

Then:
1. **Select the business event**, e.g. **Payables Invoice Created**. (If the list is empty or missing events, click **Refresh Metadata** on the connection.)
2. **Filter expression (optional):** an XPath condition on the event payload, so the integration runs **only** for events you care about (for example, one business unit or one invoice source). It's the same idea as the filter in your ESS Integration 2.
3. **Response:** none. Events are **one-way** (asynchronous), so Fusion doesn't wait for a reply.

### 5.4 What happens when you click Activate

```
OIC ──"register me for Payables Invoice Created"──► Fusion (event subscription created)
```

- **Activation = pressing Subscribe.** OIC registers an **event subscription** in Fusion pointing back to this integration's endpoint.
- **Deactivation:** OIC asks whether to **delete the subscription**.
  - **Delete:** Fusion stops sending. Events raised while you're inactive are **not** delivered later.
  - **Keep:** per Oracle's docs, events raised while you were down are **resent if you reactivate within six hours**.

> **Interview line:** "The subscription is created when I activate the integration. If I deactivate and delete the subscription, events raised during that time are lost. If I keep it, events are resent when I reactivate within six hours."

---

## 6. Step 4: What the integration does with the event

Your notes stop at the trigger, so here is the **typical pattern** to finish the build (and to talk about in interviews).

```
TRIGGER   ERP adapter → Payables Invoice Created   (+ optional filter)
   → Logger: "Invoice event received: <invoice id>"
   → (optional) Invoke REST: GET invoice details by the ID from the payload
   → Map → send to downstream (e.g. a vendor portal / data warehouse / notification)
   → Scope + fault handler around the outbound calls
```

### 6.1 Why fetch details after the event?

An event is a **notification**, like the YouTube alert with just the video title. It carries **key identifiers** of the invoice. If the downstream system needs **full details** (lines, supplier site, amounts, distributions), call the **Payables Invoices REST API** with that ID.

> Open a real instance in **OIC monitoring → activity stream** to see the **exact** payload fields your event delivers. Don't assume. Map from what you actually receive.

### 6.2 Example use cases to mention

| Business need | Event | What OIC does |
|---|---|---|
| Tell the supplier portal an invoice was received | Payables Invoice Created | Send invoice number + amount to the portal |
| Alert AP managers about holds | Invoice Hold Applied | Email the hold reason |
| Push validated invoices to a data warehouse | Payables Invoice Validated | Insert into the warehouse |
| Notify the supplier of payment | Payables Payment Created | Send a remittance email or message |

---

## 7. Big-picture sequence diagram

```mermaid
sequenceDiagram
    participant A as Admin
    participant F as Fusion ERP
    participant O as OIC Integration<br/>(AESH APINV Created Event)
    participant U as AP User
    participant D as Downstream System

    A->>F: GET erpBusinessEvents?q=BusinessEventCode LIKE 'Payables%' → check EnabledFlag
    A->>F: Profile "AP: Enable Business Events" = Yes (Site) → sign out/in
    O->>F: Activate → register event subscription
    U->>F: Create AP invoice (UI or REST)
    F-->>U: Invoice saved (user doesn't wait for OIC)
    F->>O: Payables Invoice Created event (async push)
    Note over O: Filter → Logger → (optional) GET invoice details
    O->>D: Send invoice info
```

---

## 8. End-to-end runtime trace

**1. One-time setup**
```text
Postman: GET /erpBusinessEvents?q=BusinessEventCode LIKE 'Payables%'
Profile: AP: Enable Business Events → Site → Yes → Save → sign out/in
OIC:     AESH_APINV_CREATED_EVENT activated → subscription registered in Fusion
```

**2. Business action (14:05)**
```text
AP user: Payables → Invoices → Create Invoice
         Supplier: Lee Supplies | Invoice: INV-7781 | Amount: 2,500 USD → Save
Fusion:  invoice saved → raises "Payables Invoice Created" → carries on
```

**3. OIC (a few seconds later)**
```text
New instance of AESH APINV Created Event
  Trigger payload: identifiers of INV-7781 (e.g. invoice ID)
  Filter passes (if configured)
  Logger: "Invoice event received for 300000123456789"
  (optional) GET /fscmRestApi/resources/11.13.18.05/invoices/{id} → full details
  → downstream call / email
```

**4. Someone creates another invoice at 14:07** → a **separate** instance runs. One event = one instance.

---

## 9. Payables business events list

All of these are enabled with **AP: Enable Business Events** at site level:

| Event | Fires when |
|---|---|
| **Payables Invoice Created** | An invoice is created (Create Invoice page, Invoices REST API…) |
| Payables Invoice Validated | An invoice is validated online |
| Payables Invoice Approved | An invoice is approved (including force approve) |
| Payables Invoice Cancelled | An invoice is cancelled |
| Invoice Hold Applied | A hold is placed on an invoice |
| Invoice Hold Released | A hold is released |
| Payables Payment Created | A single payment is created |
| Payables Payment Voided | A payment is voided |

> ⚠️ **Watch out with bulk-created invoices:** Oracle's Payables documentation lists **user interface and REST API** actions as the sources that raise these events. Invoices created through **bulk import** (like your FBDI load) aren't in that list. Community and support discussions report that bulk-created invoices don't raise the *created* event. **Test it** before designing a flow that relies on "FBDI invoice → Created event". It's a great point to raise in an interview.

---

## 10. Troubleshooting checklist

**"I created an invoice, but my integration didn't run."** Check in this order:

| # | Check | Fix |
|---|---|---|
| 1 | Is the event **enabled in Fusion**? | Profile **AP: Enable Business Events = Yes (Site)**. For EnabledFlag events, GET shows `true`. |
| 2 | Did you **sign out and back in** after changing the profile? | Re-login, then create a new test invoice |
| 3 | Is the integration **Active**? | Activate it. That's what registers the subscription. |
| 4 | Was the invoice created through the **UI or REST**, not bulk import? | Test with **Create Invoice** in the UI first |
| 5 | Does the **filter expression** exclude your test invoice? | Test with no filter, then add it back |
| 6 | **Connection security** | Trigger connection must use **Username Password Token** (OAuth isn't supported for event triggers) |
| 7 | Event **missing in the wizard** / "Failed to fetch Business Events" | **Refresh Metadata** on the ERP connection |
| 8 | Did you deactivate and **delete the subscription** earlier? | Reactivate. Events raised in between are lost. |
| 9 | Check **OIC monitoring** for **failed** instances | The event may have arrived, but a later step failed |
| 10 | (Advanced) A **test** Fusion sending to **prod** OIC, or a stale subscription | Admins can list subscriptions at `https://<fa_host>/soa-infra/PublicEvent/subscriptions` and delete wrong ones |

---

## 11. Situational and scenario questions

**Q1. What is a business event in Fusion?**
A signal Fusion raises when a business action happens, like invoice created or payment voided, carrying a small payload. OIC can subscribe to it through the ERP Cloud adapter.

**Q2. Why use business events instead of a scheduled integration?**
Events are push-based and near real time, and they run only when something actually happens. Polling runs on a timer, is delayed, and wastes runs when nothing changed.

**Q3. Is business event processing synchronous or asynchronous?**
Asynchronous. Fusion raises the event and continues, the user never waits for OIC, and an OIC failure doesn't affect the Fusion transaction.

**Q4. How do you find the available events and check whether they're enabled?**
I call the ERP Business Events REST API, `GET /fscmRestApi/resources/11.13.18.05/erpBusinessEvents`, in Postman with `q=BusinessEventCode LIKE 'Payables%'`, and check the `EnabledFlag`.

**Q5. What does EnabledFlag mean?**
Whether Fusion will actually raise that event. If it's false, nothing is sent, even if OIC is subscribed.

**Q6. How do you enable Payables business events?**
In Setup and Maintenance → Manage Administrator Profile Values, I set **AP: Enable Business Events** to **Yes** at **Site** level, save, and sign out and in again.

**Q7. How do you enable events that use EnabledFlag, like some Receivables events?**
PATCH `/erpBusinessEvents/{ErpBusinessEventId}` with `{"EnabledFlag": true}`. That needs the FSCM integration REST privilege.

**Q8. Why sign out and in again after changing a profile option?**
Profile values are loaded at session start, so a new session picks up the change.

**Q9. What type of integration subscribes to an event?**
An app-driven integration, with the Oracle ERP Cloud adapter as trigger and "Receive Business Events raised within ERP Cloud" selected.

**Q10. When is the subscription created in Fusion?**
When the integration is **activated**. On deactivation, OIC asks whether to delete it.

**Q11. What happens to events while the integration is deactivated?**
If the subscription was deleted, they're lost. If it was kept, Oracle's docs say they're resent when you reactivate within six hours.

**Q12. Why does the trigger have no response?**
Events are one-way and asynchronous. Fusion just delivers the message and doesn't wait for a reply.

**Q13. What's the filter expression for?**
To run the integration only for relevant events, for example one business unit or source, so unrelated events don't create instances. It's the same idea as in my ESS receive integration.

**Q14. The event payload doesn't have everything the target needs. What do you do?**
Use the identifier from the payload to call the Payables Invoices REST API and fetch full details, then map those.

**Q15. Business event vs ESS outbound event vs FBDI callback?**
A business event is raised by business activity (anyone creating an invoice). The ESS outbound event fires when an `exportBulkData` that I submitted completes. The FBDI callback fires when an `importBulkData` that I submitted completes. All three come in through the ERP Cloud adapter trigger.

**Q16. Fusion business event vs OIC Event (left panel)?**
A Fusion business event goes from Fusion to OIC. An OIC Event is OIC's internal publish/subscribe between my own integrations.

**Q17. You created an invoice but the integration didn't run. Troubleshoot.**
Check that the event is enabled (profile or EnabledFlag) and that I re-logged in, the integration is active, the invoice was created through the UI or REST (not bulk import), the filter isn't excluding it, the trigger connection uses Username Password Token, and OIC monitoring for failed instances. If the event is missing in the wizard, refresh the connection metadata.

**Q18. Will invoices loaded by your FBDI integration raise Payables Invoice Created?**
I wouldn't assume so. Oracle documents UI and REST actions as the event sources, and bulk-import invoices are reported not to raise the created event. I'd test it, and if needed rely on the FBDI callback for imported invoices.

**Q19. Which security policy must the ERP trigger connection use for events?**
Username Password Token. Oracle's docs say OAuth isn't supported for event-based trigger connections.

**Q20. One invoice creates one event. How many OIC instances?**
One instance per event received. Ten invoices means ten instances, each processed independently.

**Q21. Your production OIC is receiving events from a test Fusion pod. Why?**
A subscription from that Fusion environment still points to the production endpoint, usually one not deleted at deactivation. An admin can list subscriptions at `/soa-infra/PublicEvent/subscriptions` and delete the wrong one.

**Q22. Give real use cases for Payables events.**
Notify a supplier portal when an invoice is created, alert managers when a hold is applied, push validated invoices to a data warehouse, and send remittance details when a payment is created.

---

## 12. Quick revision cheat sheet

```text
Business event  = Fusion's signal that a business action happened (public event) → pushed to OIC
Nature          = ASYNC, push (not polling), 1 event = 1 OIC instance

DISCOVER        GET /fscmRestApi/resources/11.13.18.05/erpBusinessEvents
                Params q = BusinessEventCode LIKE 'Payables%'   (or 'Receivables%')
                Check EnabledFlag = true   (false → nothing is raised)
                Privilege: Access FSCM Integration Rest Service
ENABLE (REST)   PATCH /erpBusinessEvents/{ErpBusinessEventId}  { "EnabledFlag": true }
ENABLE (AP)     Setup & Maintenance → Manage Administrator Profile Values
                → AP%Event → "AP: Enable Business Events" → Site = Yes → Save
                → sign out / sign in

BUILD           App-driven integration: AESH APINV Created Event (AESH_APINV_CREATED_EVENT)
                Trigger: ERP Cloud adapter → "Receive Business Events raised within ERP Cloud"
                Pick event (e.g. Payables Invoice Created), optional FILTER, no response
                Connection security: Username Password Token (no OAuth for event triggers)
ACTIVATE        = subscription registered in Fusion
DEACTIVATE      delete subscription → events lost | keep → resent if reactivated within 6 h
AFTER TRIGGER   Logger → (optional) GET invoice details by ID → downstream, in Scopes

AP EVENTS       Invoice Created / Validated / Approved / Cancelled, Hold Applied / Released,
                Payment Created / Voided
CAUTION         Events documented for UI + REST actions; bulk (FBDI) invoices → don't assume, test

ERP TRIGGER x3  Business event (any user activity) | Outbound event (exportBulkData done, ESS)
                | FBDI callback (importBulkData done)
NOT THE SAME    OIC Events (OIC → OIC pub/sub), HCM Atom feeds
NOT FIRING?     enabled? re-login? active? UI/REST? filter? Username Password Token?
                Refresh Metadata? subscription deleted? check monitoring
```

---

### Final tip

If you get stuck, go back to **YouTube**: *the channel must have notifications ON (profile / EnabledFlag) → you must press Subscribe (activate) → a video is uploaded (invoice created) → the alert arrives with the ID (event payload) → tap it for the full video (REST call for details).* If any one link is missing, no notification. That's also your whole troubleshooting checklist.