# OIC Basics — Exact Interview Answers

> **How to use this:** Each question has a **"Say this"** answer, written in first person and ready to speak. Memorise its *meaning*, not word for word, so it sounds natural. The **"If they dig deeper"** part is for follow-ups. **"Tie it to your work"** connects the answer to your own HDL / BIP / ESS integrations. That is what impresses a senior interviewer most.
>
> **Golden rule:** answer in about 30 seconds, then stop. Let the interviewer pull more out of you. Rambling on basics is a red flag; a crisp answer is a green flag.

---

## 1. What is OIC?

### 🗣️ Say this

> "OIC, Oracle Integration Cloud (now officially called Oracle Integration), is Oracle's **fully managed, cloud-based integration platform**, also called an **iPaaS**, Integration Platform as a Service. It lets us **connect different applications**, whether cloud or on-premise, Oracle or non-Oracle, so that data and processes flow between them automatically.
>
> It gives us **prebuilt adapters**, a **visual drag-and-drop designer**, a **mapper** for data transformation, and **built-in monitoring and error handling**, so we can build integrations with mostly configuration and very little custom code. The current version is **Oracle Integration 3**."

### If they dig deeper

- **iPaaS:** Oracle manages the servers, patching, scaling and availability. We only build the integrations.
- **Main capabilities:**
  - **Integrations**: the core, where data moves between systems
  - **Process Automation**: human workflows and approvals
  - **Visual Builder**: low-code apps
  - **File Server**: a built-in SFTP server
  - **B2B**: EDI exchange with trading partners
- **Building blocks:** Connections → Integrations → Actions (Map, Assign, Switch, For-each, While, Stage File, Notification, Throw fault, Wait…) → Lookups → Monitoring.
- **On-premise systems** are reached through the **Connectivity Agent**, installed inside the company network, so no inbound firewall ports have to be opened.

---

## 2. What is the use of OIC? Give one example.

### 🗣️ Say this

> "Organisations run many systems: Oracle Fusion for HR and finance, Salesforce for CRM, a bank, a payroll vendor, legacy databases. These systems **don't talk to each other by default**. OIC is the **middle layer** that connects them. It **receives or fetches data** from one system, **transforms it** into the format the other system expects, **sends it**, and **handles errors and monitoring** along the way. That removes manual data entry, reduces errors, and keeps systems in sync.
>
> **For example**, in my training I built an integration that **loads departments into Oracle Fusion HCM**. A source system calls an OIC REST endpoint with a list of departments in JSON. OIC **converts that JSON into the HDL `.dat` file format**, zips it, submits it to **HCM Data Loader** through the HCM Cloud Adapter, **polls the job status** until it completes, and returns the result. The source system never needs to know Fusion's file format. OIC handles all of it."

### Backup examples (pick one if they want a business example)

- **New hire → downstream systems:** a worker is hired in Fusion HCM → a business event fires → OIC creates their account in Active Directory and sends their details to the payroll vendor.
- **Invoices:** a supplier drops invoice files on SFTP → a scheduled OIC integration picks them up → transforms them → loads them into Fusion ERP through FBDI.
- **Reporting:** OIC runs a BIP report on a schedule and sends the output file to a third-party vendor.

### Tie it to your work

> "I've built three patterns: **inbound bulk load** (HDL), **synchronous data retrieval** (BIP report through SOAP, returned as a JSON API), and an **asynchronous event-driven job** (an ESS job submitted with ERPIntegrationService, with the output received through a business event)."

---

## 3. What is REST and what are its methods?

### 🗣️ Say this

> "REST stands for **Representational State Transfer**. It is an **architectural style** for building web services over **HTTP**. Everything is treated as a **resource** identified by a **URL**, for example `/employees/101`, and we act on it with **standard HTTP methods**. REST is **stateless**, meaning each request carries all the information needed and the server keeps no session. It usually exchanges **JSON**, which is lightweight, so it's the most common style for modern and cloud APIs."

### The methods: say them with their meaning

| Method | Purpose | Example | Idempotent? |
|---|---|---|---|
| **GET** | **Read** / retrieve data | `GET /employees/101` | ✅ Yes |
| **POST** | **Create** a new resource, or trigger an action | `POST /employees` | ❌ No |
| **PUT** | **Replace** a resource completely | `PUT /employees/101` | ✅ Yes |
| **PATCH** | **Partially update** a resource | `PATCH /employees/101` (change only email) | Generally no |
| **DELETE** | **Remove** a resource | `DELETE /employees/101` | ✅ Yes |

> 🗣️ "**GET** reads, **POST** creates, **PUT** replaces the whole record, **PATCH** updates only some fields, and **DELETE** removes. GET, PUT and DELETE are **idempotent**: calling them repeatedly gives the same result. POST is not. Calling it twice can create two records."

### If they dig deeper

- **Idempotent** means repeating the same request has the same effect as doing it once. This matters for **retries**.
- **PUT vs PATCH:** PUT sends the **full** object (missing fields may be blanked). PATCH sends **only the changes**.
- **Path vs query parameters:** path parameters **identify** a resource (`/emp/{format}`). Query parameters **filter** it (`?firstName=Riya`).
- **HTTP status codes** (good to know):

| Code | Meaning |
|---|---|
| 200 OK | Success |
| 201 Created | Resource created (after POST) |
| 202 Accepted | Request accepted for **async** processing |
| 204 No Content | Success, no body (often after DELETE) |
| 400 Bad Request | Invalid input |
| 401 Unauthorized | Not authenticated |
| 403 Forbidden | Authenticated but not allowed |
| 404 Not Found | Resource doesn't exist |
| 500 Internal Server Error | Server-side failure |
| 504 Gateway Timeout | The server didn't respond in time |

### Tie it to your work

> "My HDL integration uses a **REST trigger with POST**, because the caller **sends data** to create departments. My BIP integration uses **GET**, because it only **reads** employee data, with a path parameter for the format and query parameters for name filters."

---

## 4. What is SOAP?

### 🗣️ Say this

> "SOAP stands for **Simple Object Access Protocol**. It is a **protocol** (strict rules, not just a style) for exchanging **XML messages** between systems. Every SOAP message is wrapped in an **Envelope** with an optional **Header** and a mandatory **Body**, and errors are returned in a standard **Fault** element.
>
> A SOAP service is described by a **WSDL** (Web Services Description Language) file. That's an XML contract which defines the **operations**, the **request and response structures**, and the **endpoint**. Because the contract is strict, SOAP is common in **enterprise systems**. It also supports **WS-Security** for authentication in the message header. Many **Oracle Fusion services** are SOAP-based, like **ERPIntegrationService** and **BI Publisher's ExternalReportWSSService**."

### What a SOAP message looks like

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Header>
      <!-- WS-Security: username/password token goes here -->
   </soapenv:Header>
   <soapenv:Body>
      <pub:runReport> ... </pub:runReport>
   </soapenv:Body>
</soapenv:Envelope>
```

### If they dig deeper

- **Envelope** = the wrapper. **Header** = metadata and security. **Body** = the actual request or response. **Fault** = a standard error structure.
- **WSDL** parts: types (the XSD schema), messages, portType (operations), binding, and service (endpoint URL).
- SOAP **only uses XML**, and it usually runs over HTTP POST.

### Tie it to your work

> "In my BIP integration I created a **SOAP connection using the WSDL** of `ExternalReportWSSService` and invoked the **runReport** operation. Credentials went in the **WS-Security header**. In my ESS integration, the ERP Cloud Adapter internally called the SOAP service **ERPIntegrationService**."

---

## 5. Difference between SOAP and REST

### 🗣️ Say this

> "The main difference is that **SOAP is a protocol** with a strict, XML-based contract defined by a WSDL, while **REST is an architectural style** that uses standard HTTP methods on resources, usually with JSON. SOAP is **heavier but more formal**: it has built-in standards like WS-Security and a standard fault structure. REST is **lightweight, faster and simpler**, which is why most modern and cloud APIs are REST. In Oracle Fusion we use both. For example, **HCM REST APIs** for record-level operations, and **SOAP services** like ERPIntegrationService or BI Publisher for bulk jobs and reports."

### Comparison table

| Aspect | **SOAP** | **REST** |
|---|---|---|
| Type | **Protocol** (strict rules) | **Architectural style** (guidelines) |
| Data format | **XML only** | Mostly **JSON**; also XML, text… |
| Contract | **WSDL** (mandatory, strict) | Optional (OpenAPI/Swagger) |
| Operations | Named **operations** (`runReport`, `exportBulkData`) | **HTTP methods** on resources (GET/POST/PUT/PATCH/DELETE) |
| Transport | Usually HTTP POST (can use others) | HTTP/HTTPS |
| Message size | **Heavier** (envelope, namespaces) | **Lighter** |
| Performance | Slower | Faster |
| Security | **WS-Security** (message-level) | HTTPS + Basic Auth / **OAuth** tokens (transport-level) |
| Errors | Standard **SOAP Fault** | **HTTP status codes** + error body |
| State | Can support stateful operations | **Stateless** |
| Caching | Not cacheable | GET responses **cacheable** |
| Best for | Enterprise, strict contracts, legacy, complex transactions | Web, mobile, cloud, microservices, public APIs |
| Fusion examples | ERPIntegrationService, BIP `ExternalReportWSSService`, HCM Data Loader service | `/hcmRestApi/…/workers`, `/fscmRestApi/…/erpintegrations` |

> **Memory trick:** *"SOAP is like a **registered post with a fixed form**: formal, heavy, everything verified. REST is like a **WhatsApp message**: light, fast, flexible."*

---

## 6. What are the types of integration, and which do you use when?

### 🗣️ Say this

> "In Oracle Integration 3 there are **three integration styles**, and the choice depends on **what starts the integration**.
>
> **One, Application integration** (earlier called *App Driven Orchestration*). It starts when **an application or API calls OIC**, or a business event occurs. I use it for **real-time** scenarios. For example, a source system calls a REST endpoint to send departments.
>
> **Two, Schedule integration** (earlier *Scheduled Orchestration*). It starts on **a schedule**, like every night at 2 AM, or when someone runs it on demand. I use it for **batch** processing, for example picking up files from SFTP daily or running a daily extract.
>
> **Three, Event integration.** It follows a **publish-subscribe** pattern: one integration **publishes** an OIC event and one or more integrations **subscribe** to it. I use it when **multiple consumers** need to react to the same event, and I want the systems **loosely coupled**."

Oracle's own rule of thumb: a business activity or application change → application integration. The clock, or a person running it on demand → schedule integration. Another integration publishing an event → event integration.

### Quick decision table

| Question to ask | Answer | Style |
|---|---|---|
| Does an app / API / business event start it? | Yes | **Application** |
| Does it run at fixed times, or for batch/files? | Yes | **Schedule** |
| Does one event need to fan out to many independent flows? | Yes | **Event** (publish/subscribe) |

### Application integrations come in three patterns (a common follow-up)

| Pattern | Behaviour | When | Your example |
|---|---|---|---|
| **Synchronous** | Caller **waits** for the response (OIC limit **300 seconds**) | Quick request/response | **BIP** employee API (GET returns data) |
| **Asynchronous** | Caller gets an **acknowledgement** and the result comes later (callback) | Long-running work | — |
| **Fire-and-forget** (one-way) | Caller sends and **expects no response** | Notifications, events | ESS **receive** integration (triggered by a business event) |

> 🗣️ "If the work finishes within a few seconds, I design it as **synchronous**. If it can take minutes, like an HDL or ESS job, I avoid holding the caller. I return an ID immediately and handle the result **asynchronously**, through polling, a callback or a business event."

### Old names (in case the interviewer uses them)

| Gen 2 name | OIC 3 name |
|---|---|
| App Driven Orchestration | **Application** |
| Scheduled Orchestration | **Schedule** |
| Publish to OIC / Subscribe to OIC | **Event** |
| Basic Routing | Removed. Basic routing integrations had to be migrated to application integrations before upgrading to OIC 3. |

### Tie it to your work

> "All three of my training integrations are **Application** integrations. HDL and BIP are triggered by a **REST** call. The ESS receiver is triggered by a **Fusion business event** through the ERP adapter. If I had to load a department file from SFTP every night, I'd use a **Schedule** integration."

---

## 7. What is a connection?

### 🗣️ Say this

> "A **connection** in OIC is a **reusable configuration that tells OIC how to reach a specific system**. It is **based on an adapter**. When we create one, we select its **role**, which can be **trigger**, **invoke**, or **both**. We give the **endpoint details**, such as the host URL or WSDL, and the **security policy and credentials**, such as Username Password Token, Basic Auth or OAuth. Then we **test** it.
>
> Once created, the **same connection can be reused across many integrations**. If a password or URL changes, I update it **in one place**. For example, I created **`AESH_ERP_CONNECT`** using the Oracle ERP Cloud Adapter with the role **Trigger and Invoke**, so that one connection could both **call** ERPIntegrationService and **receive** business events."

### If they dig deeper

- **Components of a connection:** adapter type + role + connection properties (URL/WSDL) + security policy + credentials (+ a **Connectivity Agent** for on-premise systems).
- **Must be tested** (100% configured) before you can use it in an integration.
- **Environment handling:** the same integration can point to DEV/TEST/PROD just by **changing the connection** details after import. No code change is needed.
- **Security policies** you should name: **Basic Authentication, Username Password Token (WS-Security), OAuth 2.0** (client credentials, authorization code, JWT), API Key.

### Tie it to your work

> "My connections were: an **Oracle HCM Cloud** connection (invoke) for HDL, a **SOAP** connection using the BIP WSDL (invoke), an **Oracle ERP Cloud** connection (trigger and invoke) for ESS, and the **REST** adapter as a trigger to expose my integrations as APIs."

---

## 8. What is an adapter, a trigger and an invoke?

### 🗣️ Say this: adapter

> "An **adapter** is a **prebuilt connector** in OIC that knows **how to communicate with a specific application or technology**: its protocol, its security, and its metadata. Instead of writing code to call Fusion's web services or to read a WSDL, the adapter **discovers the services, business objects and events** for us, and generates the request and response structures. There are **application adapters** like the Oracle HCM Cloud, Oracle ERP Cloud, Salesforce and ServiceNow adapters, and **technology adapters** like REST, SOAP, FTP, Database and File."

### 🗣️ Say this: trigger and invoke

> "**Trigger** and **invoke** describe the **direction** in which a connection is used.
>
> A **trigger** is the **entry point**. It's how an integration **starts**. Something **calls into OIC**, or an event arrives, and the integration begins. For example, a **REST trigger** exposes my integration as an API endpoint, or an **ERP adapter trigger** receives a Fusion business event.
>
> An **invoke** is when OIC **calls out to another system** during the flow. For example, invoking ERPIntegrationService to submit an ESS job, or invoking HCM Data Loader to submit a file.
>
> Simply put: **trigger = inbound into OIC, invoke = outbound from OIC.** An integration usually has **one trigger** (a schedule integration has none) and can have **many invokes**."

### Visual

```
  Source System ──(calls)──▶ [ TRIGGER ]──▶ OIC Integration ──▶ [ INVOKE ] ──(calls)──▶ Target System
                              inbound                             outbound
                         (starts the flow)                 (calls other systems)
```

### Adapter → Connection → Trigger/Invoke (how they relate)

> 🗣️ "The **adapter** is the *type* of connector. A **connection** is a *configured instance* of that adapter with a URL and credentials. In an integration, I use the connection either as a **trigger** or an **invoke**, depending on the direction."

**Analogy:** an **adapter** is like a **phone brand/model** (it knows how to make calls). A **connection** is that phone with **your SIM card and contacts** saved (configured for a specific system). **Trigger** = **receiving a call**. **Invoke** = **making a call**.

### Tie it to your work

| Integration | Trigger | Invoke(s) |
|---|---|---|
| HDL Department load | REST (POST `/hdl/dept`) | HCM Cloud Adapter (submit HDL job, query status), Notification |
| BIP Employee API | REST (GET `/emp/{format}`) | SOAP (`runReport`) |
| ESS Submit | REST (GET `/emp/ess`) | ERP Cloud Adapter (`exportBulkData`) |
| ESS Receive | **ERP Cloud Adapter** (business event) | ERP Cloud Adapter (`getDocumentForDocumentId`) |

---

## ⚡ 30-second rapid-fire version (if they're moving fast)

| Question | One-line answer |
|---|---|
| What is OIC? | Oracle's cloud iPaaS for connecting cloud and on-premise applications using prebuilt adapters, mapping and monitoring. |
| Use of OIC? | It's the middle layer that moves and transforms data between systems automatically. For example, JSON from a source system converted to an HDL file and loaded into Fusion. |
| What is REST? | A stateless, resource-based architectural style over HTTP, usually using JSON. |
| REST methods? | GET read, POST create, PUT replace, PATCH partial update, DELETE remove. |
| What is SOAP? | An XML-based protocol with a strict WSDL contract, using Envelope, Header, Body and Fault. |
| SOAP vs REST? | SOAP is a strict, heavy XML protocol. REST is a light, flexible style, mostly JSON, using HTTP methods. |
| Integration types? | Application (started by an app or API), Schedule (time-based or batch), Event (publish/subscribe). |
| Connection? | A reusable configuration of an adapter with endpoint, security and role, for reaching one system. |
| Adapter? | A prebuilt connector that knows how to talk to a specific application or technology. |
| Trigger vs invoke? | Trigger = how the integration starts (inbound). Invoke = OIC calling another system (outbound). |

---

## 🎯 Likely follow-up questions (short answers)

**Can an integration have more than one trigger?**
No. One integration has **one trigger** (a schedule integration starts from its schedule instead). It can have **many invokes**.

**Can one connection be both trigger and invoke?**
Yes, if the adapter supports it. My ERP Cloud connection was **Trigger and Invoke**.

**How do you connect OIC to an on-premise database?**
Through the **Connectivity Agent**, installed inside the company network. It opens an **outbound** connection to OIC, so no inbound firewall ports are needed.

**What happens if a synchronous integration takes longer than 5 minutes?**
It **times out** (300-second limit). Long work should be designed **asynchronously**.

**Why use the HCM/ERP adapter instead of the plain SOAP adapter?**
Application adapters **discover services, business objects and events automatically**, handle Fusion-specific needs (like uploading to UCM for HDL), and support **event subscription**. The SOAP adapter is generic and needs a WSDL.

**What is a lookup?**
A **key-value table** in OIC for mapping values between systems or storing configuration, read with `dvm:lookupValue()`. I used one to store the SourceSystemOwner.

**What is the mapper?**
OIC's visual **data transformation** tool. It maps source fields to target fields and generates **XSLT** behind the scenes, with functions for strings, dates and conditions.

---