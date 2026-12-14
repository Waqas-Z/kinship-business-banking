# Kinship Business Banking

A fictional business-account service for a family-run business. The owner applies, the spouse can view that same business, and staff approve or refuse the application.

Designed for production, built by me, deployed on demand for demonstration.

![Status: design](https://img.shields.io/badge/status-design-lightgrey)
![Cloud: AWS eu-west-2](https://img.shields.io/badge/cloud-AWS%20eu--west--2-lightgrey)
![Platform: FastAPI](https://img.shields.io/badge/platform-FastAPI-lightgrey)
![IaC: Terraform not applied](https://img.shields.io/badge/IaC-Terraform%20not%20applied-lightgrey)

Kinship Business Banking is a fictional company. Metalwharf Grocers and Canada Circle Lettings are simulated customers. The repository holds no real personal data, no live traffic, and no penetration-test result.

## Contents

- Problem
- Capabilities
- Architecture
- Technology
- Security by design
- Key flows
- Environments
- Requirements
- Delivery
- Repository
- Status

## Problem

One family business must be able to apply for an account without seeing another business's application, documents, or account. The failure the design does not accept is one organisation reading another's records, or the chatbot approving an account.

The success metric is a family-run business getting an account whose records stay separate from every other business.

## Capabilities

| Who | Can do | Cannot do |
| --- | --- | --- |
| Owner | Sign in, start one application, upload identity documents | See the other business, open the admin portal, approve an account |
| Spouse | Sign in separately and view that same business | Start an application, upload a document, see the other business, approve an account |
| Staff | Open one business at a time and approve or refuse it | See both businesses on one screen, act through a customer session |
| Identity-check partner, later | Return a result for the one application they were asked about | Get a login, read the other business, approve an account |

An approval creates one account record with the business name and the monthly fee. It has no balance and no real-bank details. A refusal creates no account. The chatbot is in the design and is not built.

## Architecture

The diagram is the production design. An arrow is allowed only where it is drawn. The API returns one organisation's records at a time.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','primaryTextColor':'#0f172a','lineColor':'#334155'}}}%%
flowchart TD
  subgraph internet["Internet"]
    owner["Owner"]
    spouse["Spouse"]
    staff["Staff"]
  end
  subgraph app["Application"]
    web["Public website"]
    admin["Admin portal"]
    api["API"]
  end
  subgraph data["Data"]
    db["Database"]
    files["File store"]
  end
  subgraph ai["AI zone, not built"]
    bedrock["Bedrock"]
  end

  owner -->|own application| web
  spouse -->|same business| web
  staff -->|one business| admin
  web --> api
  admin --> api
  api --> db
  api --> files
  api -->|later| bedrock

  style internet fill:#ffffff,stroke:#b91c1c,stroke-dasharray: 6 4,color:#0f172a
  style app fill:#f4f4f5,stroke:#334155,color:#0f172a
  style data fill:#ffffff,stroke:#334155,color:#0f172a
  style ai fill:#ffffff,stroke:#b91c1c,stroke-dasharray: 6 4,color:#0f172a
  style owner fill:#f4f4f5,stroke:#334155,color:#0f172a
  style spouse fill:#f4f4f5,stroke:#334155,color:#0f172a
  style staff fill:#f4f4f5,stroke:#334155,color:#0f172a
  style web fill:#f4f4f5,stroke:#334155,color:#0f172a
  style admin fill:#f4f4f5,stroke:#334155,color:#0f172a
  style api fill:#f4f4f5,stroke:#334155,color:#0f172a
  style db fill:#ffffff,stroke:#334155,color:#0f172a
  style files fill:#ffffff,stroke:#334155,color:#0f172a
  style bedrock fill:#f4f4f5,stroke:#334155,color:#0f172a
```

Red dashed groups are trust boundaries. The current design is in [docs/06-architecture-v2.md](docs/06-architecture-v2.md). The version 1 diagram and the deployment profiles remain in [docs/04-architecture.md](docs/04-architecture.md).

## Technology

| Workload | Technology | Why |
| --- | --- | --- |
| HTTP API | Python, FastAPI, in a container | The agreed small stack. Every query names the organisation. |
| Web pages | A simple web front end | Separate customer pages and staff pages. |
| Records | Postgres | Applications and account records. |
| Local run | Docker Compose | Free practice on the laptop. |
| Secrets | AWS, outside the repository | No keys in git. |
| Chatbot, later | AWS Bedrock, called only from the API | In the design. Not built. |
| Cloud shape | Terraform | Not written. Not applied. |

No second container platform is in the design. A stream or a queue is not added until a requirement needs it.

## Security by design

| Control | How it works | Requirement |
| --- | --- | --- |
| Organisation from the session | The server uses the signed-in organisation. An ID from the browser does not choose the business. | SR-08 |
| Cross-organisation read refused | A request for the other business by its ID is refused and logged. | FR-13, SR-01 |
| Role from the session | A spouse cannot start or approve. A customer session cannot use the admin portal. | SR-03, SR-06, SR-07 |
| Document closed without a session | A copied document address returns nothing after sign-out. | SR-05 |
| Session ended | A copied session is refused after sign-out. | SR-04 |
| Password absent from the log | Sign-in success, sign-in failure, and access denied are JSON events. The password is not a field. | FR-14, SR-09 |

These controls are specified. They are not yet proven by running code.

## Key flows

A signed-in user asks for the other organisation. The server refuses the request and writes an access-denied event.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','actorTextColor':'#0f172a','signalColor':'#334155','signalTextColor':'#0f172a'}}}%%
sequenceDiagram
  participant User
  participant API
  participant Log
  User->>API: Request the other organisation by ID
  API->>API: Read organisation from the session
  API-->>User: Access denied
  API->>Log: JSON event, access denied, no password
```

The chatbot is not built. This is the control the design requires when it is built. The organisation comes from the session, not from the prompt.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','actorTextColor':'#0f172a','signalColor':'#334155','signalTextColor':'#0f172a'}}}%%
sequenceDiagram
  participant User
  participant API
  participant Model
  User->>API: Prompt asking for the other business
  API->>API: Organisation comes from the session
  API->>Model: Prompt for this organisation only
  Model-->>API: Answer
  API-->>User: Refusal, or this organisation only
```

The owner applies, staff decide, and an approval creates one account record.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','actorTextColor':'#0f172a','signalColor':'#334155','signalTextColor':'#0f172a'}}}%%
sequenceDiagram
  participant Owner
  participant API
  participant Staff
  Owner->>API: Start application and upload a document
  Staff->>API: Approve that one business
  API-->>Owner: One account record, name and monthly fee
```

## Environments

One codebase. Profiles differ by configuration. Security controls do not.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','primaryTextColor':'#0f172a','lineColor':'#334155'}}}%%
flowchart LR
  code["One codebase"] --> prod["Production: documented, not applied"]
  code --> demo["Demo: small, created, then destroyed"]
  code --> show["Showcase: static pages and a recording"]
  code --> local["Local: laptop, Docker Compose"]
  style code fill:#f4f4f5,stroke:#334155,color:#0f172a
  style prod fill:#ffffff,stroke:#334155,color:#0f172a
  style demo fill:#ffffff,stroke:#334155,color:#0f172a
  style show fill:#ffffff,stroke:#334155,color:#0f172a
  style local fill:#ffffff,stroke:#334155,color:#0f172a
```

No cost figure is recorded. Before any apply, a budget alarm is set and resources are tagged with the profile. No Terraform has been applied.

## Requirements

| Type | Count | Examples |
| --- | --- | --- |
| Functional | 14 | FR-01 start an application. FR-13 refuse the other business by ID. |
| Non-functional | 4 | NFR-01 accessibility. NFR-03 JSON security events. |
| Security | 9 | SR-08 organisation from the session. SR-09 password absent from the log. |

The table is [docs/03-requirements.md](docs/03-requirements.md).

## Delivery

| Stage | Method | Status |
| --- | --- | --- |
| Product, flows, requirements | Documents and Jira | Written |
| Architecture and data model | Documents | Written |
| Decisions | decisions.md | Written, including deploy on demand |
| Application | Code | Not started |
| Cloud | Terraform | Not started. Not applied |
| Threat model | Document | Not started |
| Chatbot | Design, then a later build | In the design. Not built |

## Repository

| Path | What it holds |
| --- | --- |
| company.md | Company facts |
| decisions.md | Decisions, newest first |
| docs/01-product.md | Product and permissions |
| docs/02-user-flows.md | Flows |
| docs/03-requirements.md | Requirements and tests |
| docs/06-architecture-v2.md | Current design: trust boundaries, the assistant flow, and data classification |
| docs/04-architecture.md | Version 1 diagram and deployment profiles |
| docs/05-data-model.md | Data model. Every customer table links to the organisation |

## Status

Designed for production, built by me, deployed on demand for demonstration. The documents are in the repository. The application has not been built, the cloud has not been applied, and no security test has been run.
