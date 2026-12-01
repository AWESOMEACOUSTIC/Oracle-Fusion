# OpenAPI / Swagger

---

## 1. The idea in one minute

An **OpenAPI document** is the **machine-readable menu card** of a REST API. It lists:
- every **endpoint** (path) and **method**
- the **parameters** (template/path, query, headers)
- the **request and response JSON structures**
- the **status codes** it can return
- how to **authenticate**

Because it's machine-readable (JSON or YAML), **tools can read it for you**: OIC can list the API's operations automatically, Postman can generate a ready-made collection, and Swagger UI can render a "try it out" web page.

**Swagger vs OpenAPI:**
- **Swagger 2.0** was the original specification.
- It was donated to the OpenAPI Initiative and continued as **OpenAPI 3.x** (3.0, 3.1).
- Today **"OpenAPI" = the specification**, **"Swagger" = the tools** (Swagger UI, Swagger Editor, Codegen). People still say "the Swagger file" casually; they mean the same thing.

> 💡 **SOAP has WSDL; REST has OpenAPI.** Both are "contracts" describing a service.

---

## 2. What an OpenAPI document looks like

A small OpenAPI 3.0 example for an **HR Employee API** you might expose from OIC:

```yaml
openapi: 3.0.3
info:
  title: HR Employee API
  version: 1.0.0
  description: Look up Fusion HCM employees for the IT helpdesk
servers:
  - url: https://<oic-host>/ic/api/integration/...      # where the API lives
paths:
  /employees/{personNumber}:                              # path with a TEMPLATE param
    get:
      summary: Get one employee
      parameters:
        - name: personNumber
          in: path                                        # path (template) parameter
          required: true
          schema: { type: string }
        - name: fields
          in: query                                       # query parameter
          required: false
          schema: { type: string }
      responses:
        '200':
          description: Employee found
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Employee' }
        '404':
          description: Employee not found
      security:
        - oauth2: []
components:
  schemas:
    Employee:
      type: object
      properties:
        personNumber: { type: string }
        displayName:  { type: string }
        department:   { type: string }
        managerName:  { type: string }
  securitySchemes:
    oauth2:
      type: oauth2
      flows:
        clientCredentials:
          tokenUrl: https://<idcs-host>/oauth2/v1/token
          scopes: {}
```

### The main sections

| Section | What it holds | Connects to which earlier guide |
|---|---|---|
| `openapi` / `swagger` | Spec version (`3.0.x` / `2.0`) | — |
| `info` | Title, version, description | — |
| `servers` (`host`/`basePath` in 2.0) | Base URL | 04 · Web services (base URL) |
| `paths` | Each path + method | 04 · REST, 05 · Methods |
| `parameters` (`in: path / query / header`) | Template, query and header params | 06 · Template, 07 · Query |
| `requestBody` / `responses` | Payload schemas + **status codes** | 05 · Status codes |
| `components.schemas` | Reusable data structures | — |
| `securitySchemes` / `security` | Basic, API key, OAuth 2.0... | Security (later topic) |

> Notice: everything you learned in guides 04–07 is just **written down formally** in this file.

---

## 3. Why it matters (the benefits)

| Benefit | What it means for you |
|---|---|
| **Single source of truth** | One contract that both sides (OIC team + vendor) agree on |
| **Auto-discovery in OIC** | The REST adapter lists the operations and structures, so you don't type URIs and sample JSON by hand |
| **Faster testing** | Import into **Postman** → instant collection of all endpoints |
| **Interactive docs** | **Swagger UI** renders a browsable "try it out" page |
| **Contract-first design** | Agree the spec with the vendor **before** anyone builds, and both sides work in parallel |
| **Mocking** | Tools can generate a mock server from the spec, so you can build before the real API is ready |
| **Code generation** | Generate client/server stubs (more relevant for app developers than OIC devs) |

---

## 4. OpenAPI in OIC 3

### 4.1 Consuming an API described by OpenAPI (invoke)
1. Create a **REST adapter connection**.
2. **Connection type**: choose **OpenAPI (1.0/2.0/3.0) URL** instead of **REST API Base URL**, and give the **URL of the OpenAPI document**.
3. Configure **security** on the connection as usual (the spec describes auth, but you still supply the credentials/policy).
4. In the integration, add the connection as an **invoke**: OIC **lists the resources and operations** from the document; you pick one and the request/response structures are filled in for you.

OIC can also consume **RAML** documents and the **Oracle Metadata Catalog**.

### 4.2 Publishing your integration as OpenAPI (trigger)
- Endpoints exposed with a **REST adapter trigger** are **described with a Swagger/OpenAPI definition** automatically, so consumers can import it into Postman or their own tools.
- Usually **one resource and one verb** per integration endpoint.

### 4.3 Documented restrictions (know these for interviews)
- **Not every OpenAPI construct is understood** by the REST adapter.
- Documents with **recurring nested structures** can't be consumed.
- **OpenAPI consumption doesn't work with the connectivity agent** (i.e. for APIs reachable only through the agent, use the REST API Base URL type).
- For endpoints with **XML** request/response, the published Swagger/OpenAPI isn't accurate, so **clients shouldn't rely on it**.
- When a spec defines **multiple success responses**, OIC picks one to use, so check it's the one you expect.

**Fallback when OpenAPI import doesn't fit:** use **REST API Base URL**, type the relative URI, and give **sample JSON** for request/response. You get the same result, just more manual work.

### 4.4 What about Oracle Fusion?
- Fusion REST APIs are documented on the **Oracle Help Center** (each resource with its paths, parameters and request/response schemas).
- Adding **`/describe`** to a Fusion resource returns Fusion's own **metadata** (attributes, children, finders, actions). Useful, but it's Fusion's format, **not an OpenAPI document**.
- For Fusion objects in OIC you'll usually use the **HCM/ERP Cloud adapters**, which already know Fusion's catalogue, so OpenAPI matters mostly for **third-party** APIs and for **APIs you publish**.

---

## 5. Mapping to Oracle Fusion business requirements

| Scenario | How OpenAPI helps |
|---|---|
| **HCM:** A background-check vendor provides an OpenAPI URL for "create check" and "get result" | Create an OpenAPI-type REST connection → pick operations → map from the Fusion new-hire data. Much faster than hand-typing JSON samples. |
| **HCM:** Okta/identity provider publishes an OpenAPI spec for user provisioning | Import the operations (create user, deactivate user) for the new hire / termination flows |
| **HCM:** You expose "Get employee + manager" for the IT helpdesk | Share your integration's OpenAPI with the helpdesk team so they can test in Postman and build their screen |
| **P2P:** Invoice OCR vendor and your team agree on a **contract-first** spec for posting scanned invoices to OIC | Both sides build in parallel; the vendor tests against a mock until your OIC endpoint is ready |
| **P2P:** Treasury/payment platform publishes an OpenAPI for payment requests | Consume directly in the approved-invoice event flow |
| **O2C:** Salesforce/CRM partner API described in OpenAPI | Import operations for customer and invoice-status sync |

---

## 6. Key points to remember

1. **OpenAPI** = machine-readable contract for a **REST** API (JSON/YAML). **WSDL** is the SOAP equivalent.
2. **Swagger 2.0 → OpenAPI 3.x**. Today: OpenAPI = spec, Swagger = tools.
3. Main sections: **info, servers, paths, parameters (path/query/header), requestBody, responses, components/schemas, security**.
4. Parameters say **`in: path`** for template params and **`in: query`** for query params.
5. In OIC: REST connection type **OpenAPI (1.0/2.0/3.0) URL** → operations auto-listed for **invoke**.
6. REST-trigger integrations are **published** with a Swagger/OpenAPI description.
7. Restrictions: unsupported constructs, recurring nested structures, **no OpenAPI consumption via the connectivity agent**, unreliable descriptions for XML endpoints.
8. Fallback: **REST API Base URL + sample JSON**.
9. Security is still configured on the **connection**.
10. **Contract-first** design reduces back-and-forth with vendors.

---

## 7. Edge cases

| # | Edge case | What happens | How to handle it |
|---|---|---|---|
| 1 | **Spec is out of date** (vendor changed the API, not the doc) | Integration built "correctly" still fails (400/404, missing fields) | Test real calls in Postman; agree versioning with the vendor |
| 2 | **Spec URL needs auth or is on a private network** | OIC can't fetch the document | Ask for a reachable URL, or use REST API Base URL + samples |
| 3 | **API only reachable via connectivity agent** | OpenAPI consumption isn't supported there | Use REST API Base URL type with the agent |
| 4 | **Unsupported constructs** (complex polymorphism, recurring nested structures) | Import fails or structures are wrong | Simplify the spec, or fall back to sample JSON |
| 5 | **Very large spec** (hundreds of endpoints) | Slow, cluttered wizard | Ask for a trimmed spec with just the operations you need |
| 6 | **Multiple success responses** (200 and 201 with different bodies) | OIC uses one; you might map the wrong one | Check the selected response in the wizard; test both cases |
| 7 | **API version change** (v1 → v2 spec) | Breaking changes in fields or paths | Pin to a version; re-import and regression-test when upgrading |
| 8 | **Swagger 2.0 vs OpenAPI 3.0 differences** | Tools may treat them differently | Note which version you received; convert if needed |
| 9 | **Your own published spec for an XML endpoint** | Consumers get an inaccurate contract | Document XML endpoints separately (e.g. XSD + examples) |

---

## 8. Scenario-based interview Q&A

**Q1. What is OpenAPI and how is it related to Swagger?**
> OpenAPI is a standard, machine-readable format (JSON or YAML) for describing REST APIs: paths, methods, parameters, request/response schemas, status codes and security. It started as the Swagger 2.0 specification and continued as OpenAPI 3.x. Today OpenAPI is the specification, and Swagger is the family of tools around it, like Swagger UI and Swagger Editor.

**Q2. What's the REST equivalent of a WSDL?**
> An OpenAPI document. Both are machine-readable contracts that describe a service's operations and message structures; WSDL is for SOAP, OpenAPI for REST.

**Q3. A vendor gives you an OpenAPI URL. How do you use it in OIC?**
> Create a REST adapter connection with connection type "OpenAPI (1.0/2.0/3.0) URL", paste the document URL and configure security. When I drag it into an integration as an invoke, OIC lists the resources and operations from the document, and the request/response structures come from the spec, so I don't have to type URIs or sample JSON by hand.

**Q4. The OpenAPI import fails in OIC. What are your options?**
> Check whether the spec uses constructs the REST adapter doesn't support, such as recurring nested structures, or whether the endpoint is only reachable through the connectivity agent, where OpenAPI consumption isn't supported. The reliable fallback is the REST API Base URL connection type: enter the relative URI, method and parameters manually and provide sample JSON for the request and response.

**Q5. Your HR team wants other teams to call an OIC integration. How do they know how to call it?**
> REST-trigger integrations are published with a Swagger/OpenAPI description. I share that document (plus the auth details) so they can import it into Postman or their own tools and see the path, parameters, payloads and responses.

**Q6. What's contract-first API design and why use it with vendors?**
> Agree on the OpenAPI spec first (paths, payloads, error codes), then both sides build against it. It removes ambiguity, lets the vendor test against a mock before your integration is ready, and makes the integration test a check against the agreed contract.

**Q7. In an OpenAPI document, how do you tell a template param from a query param?**
> By the `in` field: `in: path` is a template (path) parameter and is always required; `in: query` is a query parameter and is usually optional. Header parameters use `in: header`.

**Q8. Does Fusion give you OpenAPI documents for its REST APIs?**
> Fusion REST APIs are documented on the Oracle Help Center with full paths, parameters and schemas, and `/describe` on a resource returns Fusion's own metadata, but that's Fusion's describe format, not OpenAPI. In OIC we usually use the HCM/ERP Cloud adapters for Fusion objects anyway; OpenAPI matters most for third-party APIs and for APIs we publish.

---

## 9. Cheat sheet

```
OpenAPI = machine-readable REST contract (JSON/YAML)   |  WSDL = SOAP contract
Swagger 2.0 → OpenAPI 3.x  ·  OpenAPI = spec, Swagger = tools (UI, Editor, Codegen)
Sections: info · servers · paths · parameters(in: path|query|header) · requestBody · responses · components · security
OIC consume: REST connection type "OpenAPI (1.0/2.0/3.0) URL" → operations auto-listed (invoke)
OIC publish: REST-trigger endpoints described as Swagger/OpenAPI
Limits: unsupported constructs · recurring nested structures · NOT via connectivity agent · XML endpoints not described well
Fallback: REST API Base URL + sample JSON
Fusion: Help Center docs + /describe (not OpenAPI) → use HCM/ERP adapters
```

---

## 10. Hands-on (30–40 min)

1. Open the public **Swagger Petstore** sample spec in **Swagger Editor** (editor.swagger.io). Find: `servers`, one `path`, a `path` parameter, a `query` parameter, a `requestBody`, the `responses` codes and `securitySchemes`.
2. **Postman:** Import → paste the Petstore spec URL → a full collection appears. Run one GET.
3. **OIC:** Create a REST connection, connection type **OpenAPI URL**, pointing at the Petstore spec (security: none). Add it as an invoke in a test integration and see the operations listed automatically.
4. Write the OpenAPI (YAML) for your own API: `GET /employees/{personNumber}` returning personNumber, displayName, department, manager. Validate it in Swagger Editor. This is the contract you'd share with a consumer.