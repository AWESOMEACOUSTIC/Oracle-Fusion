# iPaaS & Middleware

---

## 1. The idea in one minute

Imagine five people in a room who all speak **different languages** (Fusion speaks REST/SOAP/FBDI, the bank speaks fixed-length files over SFTP, Salesforce speaks its own REST, the payroll vendor wants CSV...).

- **Without middleware:** every person has to learn every other person's language. With 5 people, that's 10 separate "translation deals". Add one more person and it gets worse.
- **With middleware:** you hire **one translator in the middle**. Everyone talks only to the translator, and the translator converts, routes and keeps a log of every conversation.

**Middleware** = that translator + post office + security guard + logbook, sitting between systems.

**iPaaS** (Integration Platform as a Service) = instead of hiring and housing the translator yourself (buying servers, installing software, patching), you **rent a fully managed one in the cloud**. **OIC is Oracle's iPaaS.**

---

## 2. What middleware actually does (the 6 jobs)

| # | Job | What it means | OIC example |
|---|---|---|---|
| 1 | **Connect** | Talk to any system's protocol | Adapters: HCM, ERP, REST, SOAP, FTP, ATP, Salesforce... |
| 2 | **Transform** | Convert one data shape into another | Mapper: legacy CSV → FBDI CSV, JSON → HDL `.dat` |
| 3 | **Route & orchestrate** | Decide where data goes and in what order | Switch, For-Each, call child integrations |
| 4 | **Secure** | Handle credentials, encryption, certificates | Connections with OAuth/Basic Auth, PGP encryption, certificates |
| 5 | **Schedule & trigger** | Start work on events or on time | App-driven triggers, iCal schedules |
| 6 | **Monitor & recover** | See what ran, what failed, fix and retry | Observability dashboard, tracing, resubmit, notifications |

If a tool does these six jobs, it's middleware. If it does them as a **managed cloud service**, it's iPaaS.

---

## 3. Point-to-point vs hub (why middleware exists)

**Point-to-point:** every system connects directly to every other system.
Number of connections = **n × (n − 1) / 2**

| Systems | Point-to-point links | Hub links (via OIC) |
|---|---|---|
| 4 | 6 | 4 |
| 6 | 15 | 6 |
| 8 | 28 | 8 |
| 10 | 45 | 10 |

```
POINT-TO-POINT (spaghetti)             HUB (OIC in the middle)

 Fusion ─── Bank                         Fusion   Bank
   │  ╲    ╱  │                              ╲    ╱
   │   ╲  ╱   │                               OIC
   │    ╳     │                              ╱  │  ╲
   │   ╱  ╲   │                        ADP   SFDC   Okta
  ADP ─── SFDC
```

Problems with point-to-point:
- Credentials, mappings and error handling are **scattered everywhere**.
- **No single place to monitor**: "Did the payroll file go out last night?" means checking 5 systems.
- Change one system (e.g. Fusion quarterly update changes a field) → fix **many** connections.

The hub centralises **connections, mapping, security and monitoring** in one place.

---

## 4. Traditional middleware vs iPaaS

| | On-premise middleware | iPaaS (cloud) |
|---|---|---|
| Examples | Oracle SOA Suite, Oracle Service Bus, TIBCO, IBM Integration Bus, MuleSoft (self-hosted) | **Oracle Integration (OIC)**, MuleSoft Anypoint, Dell Boomi, Informatica IDMC, SAP Integration Suite, Workato |
| Servers | You buy, install and run them | Vendor runs them |
| Patching & upgrades | Your team | Vendor (OIC gets regular quarterly updates) |
| Scaling | Buy more hardware | Add capacity (in OIC: **message packs**) |
| Cost model | Licence + hardware + admin staff | Subscription (pay for usage) |
| Speed to start | Weeks/months | Provision an instance in minutes |
| Control | Full control, full responsibility | Less control, fixed **service limits** |

### Who manages what in OIC (shared responsibility)

| Oracle manages | You (the developer/team) manage |
|---|---|
| Servers, OS, runtime, patching, upgrades | Integrations, maps, lookups, libraries |
| High availability, infrastructure scaling, backups of the platform | Connections, credentials, certificates (and their expiry!) |
| Prebuilt adapters and their updates | Error handling, notifications, resubmission |
| Service limits (fixed) | Designing **within** those limits |
| — | Message pack sizing, allowlists, user roles, tracing levels |

---

## 5. Middleware in the Oracle Cloud landscape

Oracle has several "middleware-ish" services. Know **which one fits which job**:

| Service | What it's for | Use it when |
|---|---|---|
| **Oracle Integration 3 (OIC)** | Application integration iPaaS: adapters, orchestration, mapping, monitoring | Connecting Fusion HCM/ERP with other apps, files, banks, vendors (**your main tool**) |
| **OIC File Server** (inside OIC) | Built-in SFTP server | Partners drop files and you don't want to host an SFTP server |
| **Connectivity Agent** (part of OIC) | Lightweight agent installed inside a private network | OIC must reach an on-premise DB, file share or app behind a firewall |
| **Process Automation** (inside OIC 3) | Human workflows and approvals | A person must approve something mid-process |
| **Visual Builder** (with OIC) | Low-code UIs | You need a screen on top of your integrations |
| **OCI API Gateway** | Publish, secure and throttle APIs | Exposing APIs to many external consumers with policies |
| **OCI Streaming** | Kafka-compatible, very high-volume event streams | Millions of events (IoT, clickstream), not typical Fusion app integration |
| **OCI Data Integration / Oracle Data Integrator / GoldenGate** | Data-level ETL and replication | Moving huge data sets into a data warehouse (e.g. all GL lines nightly) |
| **BICC** (inside Fusion) | Bulk extracts from Fusion | Warehouse-style extracts of large Fusion data sets |
| **Oracle SOA Suite** (on Marketplace / on-prem) | Traditional middleware | Older estates still running on-premise middleware |

> 💡 **Interview framing:** "OIC is for **application integration** (processes and business messages). For **data integration** (bulk replication into a warehouse), Oracle offers ODI, OCI Data Integration, GoldenGate and BICC."

### What's inside OIC 3 (the parts you'll touch)
- **Projects**: group integrations, connections, lookups and deployments for one solution
- **Integrations**: the flows (app-driven or scheduled)
- **Connections**: adapter configurations (URL + security + credentials), reused across integrations
- **Lookups**: code translation tables (legacy dept code → Fusion dept)
- **Libraries**: JavaScript functions
- **Observability**: instances, errors, resubmit, payloads, tracing
- **Extras**: File Server, Connectivity Agent, B2B/EDI, Process Automation, AI agents & MCP

**Note:** OIC **Gen 2 reached end of life on 31 August 2025**. Old blogs and YouTube videos show Gen 2 screens. The concepts carry over, but the UI differs from OIC 3.

---

## 6. Why Oracle Fusion projects need middleware

Fusion is **SaaS**. That changes the rules:

1. **No direct database access.** You can't write triggers, PL/SQL jobs or DB links into Fusion's database. Data goes in and out only through **APIs, files (FBDI/HDL) and reports**.
2. **No custom code inside Fusion** for talking to third parties. You can't install a program on Fusion's servers.
3. **Fusion is never alone.** Every rollout still has banks, payroll vendors, identity systems, CRMs, legacy apps and government portals.
4. **Quarterly updates.** Oracle updates Fusion every quarter. Keeping integration logic in one hub makes it easier to retest and fix.

So something outside Fusion has to **pick up, transform, secure, deliver and monitor** data. On Oracle projects that's almost always OIC.

---

## 7. Mapping to real Oracle Fusion business requirements

### 7.1 Fusion HCM: a typical client landscape

| Connected system | Data flow | What OIC does as the middleware |
|---|---|---|
| **Active Directory / Okta** (identity) | New hire / termination from Fusion | Read Atom feed → create or disable user via REST |
| **ADP / local payroll vendor** | Employee & pay data out | Run HCM Extract → transform to vendor CSV → **PGP encrypt** → SFTP |
| **Kronos / time clock** | Time cards in | Read file → map to HDL or REST → load into Time & Labor |
| **Learning platform (LMS)** | Worker sync | Daily delta from Fusion → LMS REST API |
| **Benefits carrier** | Enrolments out | Extract → carrier format → secure delivery |

**Without OIC:** each vendor would need its own Fusion credentials, its own way of reading data and its own error handling. **With OIC:** one integration user, one monitoring screen, one place to fix things after a Fusion update.

### 7.2 Fusion ERP: Procure-to-Pay (P2P)

| Connected system | Flow | OIC's role |
|---|---|---|
| **OCR / invoice scanning tool** | Supplier invoices in | Pick up files → build AP FBDI → import → callback → email errors |
| **Supplier portal / Coupa** | Suppliers, POs | Sync supplier master; send approved POs |
| **Bank** | Payment files out, acknowledgements in | Encrypt and deliver payment file; read bank acknowledgement |
| **Warehouse system** | Receipts in | Load receipts so invoices can match against POs |

### 7.3 Fusion ERP: Order-to-Cash (O2C)

| Connected system | Flow | OIC's role |
|---|---|---|
| **Salesforce (CRM)** | Customers and orders in; invoices and payment status out | Transform between Salesforce and Fusion objects; keep IDs cross-referenced (lookups) |
| **Billing system** | AR invoices in | AutoInvoice FBDI with callback |
| **Bank (lockbox)** | Customer receipts in | Daily file pickup → Receivables import |
| **Customer portal** | Invoice copies, balances out | Sync API for balance queries; BIP report for statements |

---

## 8. Key points to remember

1. **Middleware** sits between systems and does six jobs: **connect, transform, route, secure, schedule, monitor**.
2. **iPaaS** = middleware delivered as a **managed cloud service**. **OIC is Oracle's iPaaS.**
3. A **hub** turns n×(n−1)/2 connections into **n**. That's the core business case.
4. In OIC, **Oracle runs the platform, you own the integrations**, including credentials, certificates, error handling and designing within limits.
5. Fusion is SaaS: **no DB access, no custom server code**, so integrations go through **APIs, files and reports**, orchestrated by OIC.
6. OIC is for **application integration**; huge data replication is **data integration** (ODI, OCI Data Integration, GoldenGate, BICC).
7. The **Connectivity Agent** lets OIC reach on-premise systems **without opening inbound firewall ports**.
8. OIC is billed by **message packs**. Large payloads can count as more than one message, so **chatty per-record designs cost more**.
9. Service limits are **fixed** (sync ≤ 5 min, async/scheduled ≤ 6 h, etc.), and you design around them.
10. **Gen 2 is end-of-life (31 Aug 2025)**; learn on **OIC 3**.

---

## 9. Edge cases and "when NOT to use OIC"

| # | Situation | Why it's tricky | Better approach |
|---|---|---|---|
| 1 | **Replicate 200 million GL lines nightly** into a data warehouse | Not what OIC is designed for: message costs, 6-hour limit, memory | **BICC** extracts + **ODI / OCI Data Integration / GoldenGate** |
| 2 | **Millions of IoT events per second** | Way beyond app-integration volumes | **OCI Streaming** |
| 3 | **Heavy computation** (complex calculations on large data) | JavaScript action limit is 15 s; XSLT limit is 120 s | Push the logic to **OCI Functions**, a database, or the source system |
| 4 | Simple **outbound file** with no transformation | OIC may be overkill | Fusion can deliver directly (BIP delivery to SFTP, HCM Extract delivery). But you lose OIC's monitoring, PGP handling, retries and central alerting, so many clients still route through OIC. |
| 5 | **The hub is down or overloaded** | Single point of failure: everything stops | Oracle runs HA; you design async flows (queued), retries and alerts |
| 6 | **Certificate expires** on a connection | All integrations using that connection fail at once | Track certificate expiry dates; this is a classic production outage |
| 7 | **On-premise system behind a firewall** | OIC (cloud) can't reach it directly | Install the **Connectivity Agent** (it connects outbound to OIC, no inbound ports) |
| 8 | **Credentials shared** across Dev/Test/Prod | One leak or lockout affects every environment | Separate integration users per environment, least privilege |
| 9 | **Message pack costs explode** | A per-record REST loop over 100k rows counts as huge numbers of messages | Use bulk patterns (FBDI/HDL files), fewer and bigger calls |

---

## 10. Scenario-based interview Q&A

**Q1. What is middleware and why do we need it?**
> Middleware sits between applications and handles connectivity, transformation, routing, security, scheduling and monitoring. Without it every system connects directly to every other system (point-to-point), so credentials, mappings and error handling get scattered and nobody has a single place to see what failed. A hub like OIC centralises all of that.

**Q2. What is iPaaS? How is OIC different from Oracle SOA Suite?**
> iPaaS is Integration Platform as a Service: middleware delivered as a managed cloud service. OIC is Oracle's iPaaS: Oracle runs the infrastructure, patching and upgrades, and we build and monitor the integrations. SOA Suite is traditional middleware that the customer installs and runs on their own servers. It gives more control but needs admins, hardware and upgrade projects. OIC also has prebuilt Fusion adapters, a visual designer and built-in monitoring, and it scales through message packs.

**Q3. Fusion already has REST APIs. Why does the client need OIC at all?**
> APIs are just doors; someone still has to walk through them. A vendor would need its own Fusion credentials and would have to transform data to Fusion's format, call the right sequence (e.g. upload to UCM, submit the FBDI job, wait for the callback), handle errors and retries, and log everything. OIC does that once, centrally: one integration user, prebuilt HCM/ERP adapters that understand FBDI, HDL, extracts and events, mapping, PGP/SFTP, and a single monitoring screen. It also isolates the vendor from Fusion's quarterly changes.

**Q4. A client has 8 systems talking to each other. How many connections point-to-point vs with a hub?**
> Point-to-point: 8 × 7 / 2 = 28 connections. With OIC as the hub: 8.

**Q5. In OIC, what does Oracle manage and what do you manage?**
> Oracle manages the servers, runtime, patching, upgrades, platform HA and the adapters. We manage the integrations, maps and lookups, connections and credentials, certificates and their expiry, error handling and notifications, tracing levels, roles and allowlists, and we design within the fixed service limits and message pack capacity.

**Q6. The client's legacy payroll database is on-premise behind a firewall. How does OIC reach it?**
> Install the OIC Connectivity Agent on a server inside their network. The agent makes an outbound connection to OIC and pulls work from it, so no inbound firewall ports need opening. Then I create a Database (or File) connection associated with that agent group.

**Q7. The client wants all GL journal lines from Fusion copied to Snowflake every night, about 200 million rows. Would you build that in OIC?**
> I'd push back. That's data integration, not application integration. Moving that volume message-by-message through OIC would be expensive and risk the 6-hour limit. Better: BICC to extract the data in bulk to UCM or Object Storage, then a data integration tool (ODI, OCI Data Integration) to load the warehouse. OIC could still orchestrate or monitor the job, but not move every row.

**Q8. Can Fusion send a file to a vendor without OIC? Why use OIC then?**
> Yes. BI Publisher can deliver to SFTP directly, and HCM Extracts have delivery options. But OIC adds things clients usually want: transformation into the vendor's exact format, PGP encryption handling, retries, error notifications, business-identifier tracking, a central monitoring screen, and the same pattern for every vendor. For a simple, low-risk file, direct delivery can be fine; for anything business-critical, routing it through OIC is usually the better design.

**Q9. Why do Fusion customers usually pick OIC over MuleSoft or Boomi?**
> Same vendor and cloud: OIC has prebuilt Fusion HCM and ERP adapters that understand FBDI, HDL, callbacks, Atom feeds, extracts and business events, plus recipes and accelerators for Fusion. Identity and support are Oracle-aligned too. That said, the concepts are the same across iPaaS tools, and some clients standardise on MuleSoft or Boomi company-wide.

**Q10. What happens if OIC is down? Isn't the hub a single point of failure?**
> It is a central dependency, which is the trade-off of a hub. Oracle runs OIC with high availability, and we design for resilience: async patterns queue requests, scheduled integrations pick up files later, failed async instances can be resubmitted, and alerts tell support quickly. Callers of sync APIs should have retry logic.

---

## 11. Quick revision cheat sheet

```
MIDDLEWARE = connect + transform + route + secure + schedule + monitor
iPaaS      = middleware as a managed cloud service  →  OIC = Oracle's iPaaS
HUB MATH   = point-to-point n(n−1)/2   vs   hub = n
ORACLE RUNS: servers, patches, upgrades, HA       YOU OWN: flows, creds, certs, errors, limits
FUSION = SaaS → no DB access, no server code → APIs + files + reports, via OIC
APP integration → OIC      |     DATA integration → BICC + ODI / OCI DI / GoldenGate
On-prem behind firewall → Connectivity Agent (outbound only, no inbound ports)
Gen 2 EOL 31-Aug-2025 → learn OIC 3
```

---

## 12. Hands-on practice (30 minutes)

1. Log in to OIC 3 and **tour the home page**: Projects, Integrations, Connections, Lookups, Libraries, Observability. Write one line about what each one is for.
2. Open **Connections → Create** and scroll through the adapter list. Find: Oracle HCM Cloud, Oracle ERP Cloud, REST, SOAP, FTP, Oracle ATP, Salesforce. Note which ones show a **trigger** role, an **invoke** role, or both.
3. Draw your own **point-to-point vs hub diagram** for this landscape: Fusion HCM, Fusion ERP, ADP, Okta, Salesforce, Bank, OCR tool. Count the links both ways (7 systems → 21 vs 7).
4. Open **Observability → Dashboard** and note what OIC shows you for free (instances, errors, throughput). That's the "monitor" job of middleware.
5. Practise saying the answer to **Q3** ("Why OIC if Fusion has APIs?") out loud in under 60 seconds.