# OIC Gen 3: Actions & Components

> **Answer format for every concept:**
> **Definition** → **Problem** → **How it fits** → **How it solves**

---

# Part 1: Panel Components

## 1. Adapter

**Definition:** An adapter is a prebuilt connectivity component provided by Oracle that knows how to communicate with a specific type of application or technology, such as Oracle HCM Cloud, REST, SOAP, FTP or a database.

**Problem:** In an HCM project, OIC has to talk to many different systems. Fusion HCM uses its own APIs and HDL, downstream systems expose REST APIs, and vendors exchange files over SFTP. Writing custom code for each protocol, security type and data format would be slow and error-prone.

**How it fits:** The adapter sits at the base of every integration. It's the template from which connections are created.

**How it solves:** The adapter already handles the protocol, security and metadata of that system. For example, the Oracle HCM Cloud adapter exposes worker changes and HDL operations directly, so I only configure it and never write low-level connection code.

---

## 2. Connection

**Definition:** A connection is a configured instance of an adapter that stores the endpoint URL, security policy and credentials of one specific system. It can act as a trigger, an invoke, or both.

**Problem:** An adapter knows how to talk to *a* Fusion HCM, but OIC must talk to *our* Fusion pod with *our* integration user. Entering URLs and passwords inside every integration would make maintenance very difficult.

**How it fits:** An integration uses connections at its start (**trigger**: the system starts the flow) and in its steps (**invoke**: OIC calls the system).

**How it solves:** The endpoint and credentials are defined once and reused by many integrations. For example, one Fusion HCM REST connection is shared by the new hire, transfer and termination integrations. If the integration user's password changes, I update only that connection.

---

## 3. Integration

**Definition:** An integration is the orchestrated flow in OIC that receives data from a source through a trigger, processes it using actions and mappings, and sends it to one or more targets through invokes. It can be application-driven, scheduled or event-driven.

**Problem:** When HR terminates an employee in Fusion, downstream systems like biometric attendance and Active Directory must be updated the same day. Doing this manually causes delays and security risks.

**How it fits:** The integration is the main unit of work. It uses connections, lookups, libraries and actions to implement the business process.

**How it solves:** It automates the end-to-end flow. Fusion sends the termination, OIC maps the worker data and calls the downstream systems automatically. Each run is tracked as an instance, and setting Person Number as the business identifier makes monitoring easy.

---

## 4. Lookup

**Definition:** A lookup is a reusable cross-reference table that maps values between different applications (called domains). It's used in the mapper through the `lookupValue()` function.

**Problem:** The same data has different values in different systems. For example, a location is `Vertex Hyderabad Main Hospital` in Fusion but `HYD01` in the biometric system. Hard-coding these mappings in every integration means editing and re-activating integrations whenever a new value is added.

**How it fits:** Lookups are used inside the **mapper** while transforming source data to the target format.

**How it solves:** All value mappings sit in one central table. When a new location or department is added, I only add a row to the lookup, and no integration needs to change. This keeps mappings consistent and easy to maintain.

---

## 5. Library

**Definition:** A library is a collection of custom JavaScript functions uploaded and registered in OIC, which can be called from integrations through the JavaScript action.

**Problem:** Some business logic is too complex or messy for XPath functions in the mapper. For example, generating a work email from first and last name using the company's naming rule, or standardizing phone numbers into one format.

**How it fits:** The library is a shared resource. Integrations call its functions through the **JavaScript action** at the required step.

**How it solves:** The logic is written and tested once in JavaScript, then reused across all integrations. This avoids duplicating complex logic and keeps rules like email generation consistent everywhere.

---

## 6. Package

**Definition:** A package is a logical grouping of related integrations that can be exported and imported together as a single archive file (`.par`), along with dependent resources like connections and lookups.

**Problem:** A Core HR project has many integrations (new hire, transfer, termination and so on) that must move from DEV to TEST to PROD. Moving them one by one is slow, and a dependency might be missed.

**How it fits:** Packages are used in the deployment and migration phase across environments.

**How it solves:** All related integrations move together as one unit. After import, I reconfigure each connection with the target environment's credentials, because credentials aren't carried over. This also prevents a DEV integration from accidentally pointing at PROD. In Gen 3, projects serve a similar grouping and deployment purpose.

---

## 7. Event

**Definition:** An OIC event is a publish/subscribe message. One integration publishes the event using the Publish Event action, and one or more event-type integrations subscribe to it and are triggered when it's published.

**Problem:** When an employee is terminated, several systems (biometric, Active Directory, payroll, asset management) need the information. If one integration calls all of them directly, it becomes large and tightly coupled, and adding a new system means changing a critical integration.

**How it fits:** Events sit **between integrations**. The main integration publishes, and separate subscriber integrations consume.

**How it solves:** The termination integration publishes one `WorkerTerminated` event, and each downstream system has its own subscriber integration. To add a new system, I just create a new subscriber without touching the publisher. This gives loose coupling and better maintainability.

---

## 8. Agent

**Definition:** An AI agent in OIC is a component that uses a Large Language Model (LLM) to understand a goal and decide which tools to call, and in what order, to achieve it. The tools are existing OIC integrations exposed for the agent.

**Problem:** Some requests don't follow a fixed sequence. For example, an HR helpdesk message like "update my phone number and tell me my new manager" needs different steps each time, which a fixed integration can't handle flexibly.

**How it fits:** Agents sit **on top of integrations**. Integrations like "get worker details" or "update worker phone" are exposed as tools, and the agent decides which ones to use.

**How it solves:** The agent reads the request, reasons about it, and calls the right integrations in the right order. An integration follows a fixed path, while an agent chooses its path dynamically, reusing existing integrations instead of replacing them.

---

# Part 2: Actions

## 9. Scope

**Definition:** A scope is an action that groups a set of actions into a block with its own fault handlers. Errors inside the block can be caught and handled locally, similar to a try-catch block.

**Problem:** In a termination integration, if the biometric system is down, the whole integration fails, and the Active Directory account doesn't get disabled either, even though AD is working fine.

**How it fits:** A scope wraps a risky part of the flow, usually an invoke to an external system.

**How it solves:** If the biometric call fails, control moves to that scope's fault handler, which logs the error and emails the security team, and the integration continues to disable the AD account. Errors not handled in any scope go to the **Global Fault Handler**.

---

## 10. Throw New Fault

**Definition:** Throw New Fault is an action that deliberately raises a custom fault, with a user-defined error code, reason and details, which is then caught by the enclosing scope's fault handler or the global fault handler.

**Problem:** Sometimes there's no technical error, but the data is wrong. For example, a transferred worker's department isn't found in the lookup, so a blank department code would be sent downstream.

**How it fits:** It's usually placed inside a **Switch** condition that validates the data before calling the target system.

**How it solves:** When the validation fails, I throw a custom fault like `HCM-MAPPING-ERROR`, so invalid data never reaches the target system. The error appears clearly in monitoring and is handled by the fault handler. It's different from **Fault Return**, which sends an error back to the caller in a synchronous integration.

---

## 11. Logger

**Definition:** Logger is an action that writes a custom message into the activity stream of an integration instance. It can be set to log always or only when tracing is enabled.

**Problem:** When a user reports "a new hire's badge isn't working," support needs to know which worker was processed and what the target system returned. Without custom logs, the instance only shows success or failure.

**How it fits:** Logger is placed at key points in the flow, like the start, after important invokes, and at the end.

**How it solves:** It records useful details like person number, assignment number and target response status, so support can trace issues quickly. In HCM, sensitive data such as salary, national identifiers or bank details should never be logged.

---

## 12. Note

**Definition:** Note is a non-executable action used to add comments or placeholders on the integration canvas. It has no effect at runtime.

**Problem:** Complex integrations are hard for other developers to understand later. For example, why the workers REST API is called again after the trigger already sent data.

**How it fits:** Notes are placed next to the steps they explain, or where future steps will be added.

**How it solves:** They document the design inside the integration itself, such as the reason for a step or a pending TODO, which makes maintenance and handover easier.

---

## 13. Wait

**Definition:** Wait is an action that pauses the integration for a specified duration before continuing to the next step.

**Problem:** Some processes in Fusion run in the background. For example, after submitting an HDL load, the status isn't available immediately. Checking right away always returns "in progress."

**How it fits:** Wait is typically used inside a **While loop** to build a polling pattern: wait, check status, repeat.

**How it solves:** The integration waits, for example 60 seconds, then queries the HDL status again until it's completed or errored, with a maximum retry count so the loop can't run forever. Where a callback is available, as with FBDI in ERP, a callback is preferred over polling.

---

## 14. Parallel

**Definition:** Parallel is an action that executes multiple branches concurrently. The integration continues only after all branches complete.

**Problem:** For each new hire, we need the worker's emails, phones and assignment details from Fusion. Calling these one after another increases processing time, especially during bulk hiring.

**How it fits:** Parallel is used for **independent** steps that don't depend on each other's output.

**How it solves:** All three REST calls run at the same time, so the total time equals the slowest branch instead of the sum of all three. The branches must be independent and shouldn't update the same variable.

---

## 15. B2B

**Definition:** The B2B action translates and validates business documents between EDI formats (like X12 and EDIFACT) and OIC's internal XML format. It's used for exchanges with trading partners.

**Problem:** Some partners, like certain insurance providers, accept employee data only in EDI format. An example is the X12 834 document for benefit enrollment. Building and parsing EDI manually is complex.

**How it fits:** The B2B action is placed before sending data to (or after receiving data from) a trading partner. It can be used in standalone mode or trading partner mode.

**How it solves:** It converts OIC's data into a valid EDI document, and back, with built-in validation. In Core HR projects it's rarely used, since most HR integrations use REST, HDL or CSV files. It's more common in ERP and supply chain.

---

## 16. Data Stitch

**Definition:** Data Stitch is an action used to build or modify complex (structured) variables using operations like **Assign**, **Append** and **Remove**, without creating a full map.

**Problem:** In a nightly integration that loops through all active workers, HR wants one summary email listing every worker without a work email. The **Assign** action only works with simple values, so it can't build a list.

**How it fits:** Data Stitch is used inside loops, or wherever a structured variable needs partial updates.

**How it solves:** For every worker missing an email, I append their details to a list variable using Data Stitch. After the loop, I map that list into one summary email. Assign handles simple values, Data Stitch handles structured ones, and Map transforms a whole message.

---

## 17. Data Translate

**Definition:** Data Translate is a native action that converts data between OIC's native structured payload and a stringified JSON. It has two options: **Write as Stringified JSON** and **Read as Stringified JSON**.

**Problem:** Sometimes a complete payload must be stored as one JSON string, for example saving the full termination payload in an audit table column. In other cases a system sends JSON inside a text field. Earlier, both needed workarounds like Stage File or custom JavaScript.

**How it fits:** It's placed before storing or sending a payload as a string, or after receiving a JSON string that must be mapped.

**How it solves:** It directly converts the structured payload into a JSON string, and back into a structure, in one step, which simplifies the integration design. It's different from B2B, which is for EDI documents.