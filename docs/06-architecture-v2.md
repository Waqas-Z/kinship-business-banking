# Architecture version 2

Change on 2026-12-07. Version 1 in docs/04-architecture.md remains. This file does not delete it. Version 2 adds trust boundaries, the AI zone, data classification, and the deployment profiles already agreed.

Change history: 2026-12-14 — recorded AWS eu-west-2 (London) for customer data and the app; Bedrock chat and embeddings stay in eu-west-2 with no cross-region inference; chat history and KB (knowledge base) entries retained 90 days then removed automatically by an expiry or lifecycle rule, with each removal run logged (reviewed before any real personal data). Clarified on 15 December 2026 that removal is automatic and audited, not a manual cleanup.

The diagram in version 1 is unchanged. The stack is unchanged: Python, FastAPI, Postgres, a simple web front end, and Docker Compose. The chatbot is in the design and is not built. Production is documented and is not applied. Customer data and the app run in AWS eu-west-2 (London). No Terraform has been applied.

## Level 0

People and the model service are outside the application. The API is the only path to the database, the file store, and, later, the model.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','primaryTextColor':'#0f172a','lineColor':'#334155'}}}%%
flowchart TD
  subgraph outside["Outside the application"]
    people["Owner, spouse, staff"]
    model["Bedrock, not built"]
  end
  subgraph inside["Kinship application"]
    api["API"]
    db["Database"]
    files["File store"]
  end
  people -->|signed-in request| api
  api -->|one organisation| db
  api -->|one organisation| files
  api -->|later, this organisation only| model
  style outside fill:#ffffff,stroke:#b91c1c,stroke-dasharray: 6 4,color:#0f172a
  style inside fill:#f4f4f5,stroke:#334155,color:#0f172a
  style people fill:#f4f4f5,stroke:#334155,color:#0f172a
  style model fill:#f4f4f5,stroke:#334155,color:#0f172a
  style api fill:#f4f4f5,stroke:#334155,color:#0f172a
  style db fill:#ffffff,stroke:#334155,color:#0f172a
  style files fill:#ffffff,stroke:#334155,color:#0f172a
```

## Level 1

The website and the admin portal call the API. The chat service is drawn because it is part of the design. It has no code.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'background':'#ffffff','primaryTextColor':'#0f172a','lineColor':'#334155'}}}%%
flowchart TD
  web["Public website"] --> api["API"]
  admin["Admin portal"] --> api
  api --> db["Database"]
  api --> files["File store"]
  api --> chat["Chat service, not built"]
  chat --> kb["Knowledge base, not built"]
  chat --> model["Bedrock, not built"]
  style web fill:#f4f4f5,stroke:#334155,color:#0f172a
  style admin fill:#f4f4f5,stroke:#334155,color:#0f172a
  style api fill:#f4f4f5,stroke:#334155,color:#0f172a
  style db fill:#ffffff,stroke:#334155,color:#0f172a
  style files fill:#ffffff,stroke:#334155,color:#0f172a
  style chat fill:#ffffff,stroke:#b91c1c,stroke-dasharray: 6 4,color:#0f172a
  style kb fill:#ffffff,stroke:#b91c1c,stroke-dasharray: 6 4,color:#0f172a
  style model fill:#ffffff,stroke:#b91c1c,stroke-dasharray: 6 4,color:#0f172a
```

## Level 2, assistant

This flow is the required control. The assistant is not built. The model does not choose the organisation.

| Step | What the API does | Risk addressed |
| --- | --- | --- |
| 1 | Reads the organisation and the role from the signed-in session. | A prompt that names another business. SR-08. |
| 2 | Checks the prompt with a guardrail before retrieval. | Prompt injection. OWASP Top 10 for LLM Applications, prompt injection. |
| 3 | Retrieves knowledge for that organisation only. The filter is set by the server. | Sensitive information disclosure. Vector and embedding weaknesses. |
| 4 | Calls tools that are read-only and use the caller's own session. | Excessive agency. |
| 5 | Calls the model with that organisation's context only. | Unbounded consumption. Data leaving the chosen region. |
| 6 | Checks the answer with a guardrail before it is shown. | Improper output handling. |
| 7 | Refuses a cross-organisation question. | Sensitive information disclosure. |
| 8 | Writes an audit event. The event has no password and no document text. | The same logging rule as SR-09. |

## Data entities

Version 1 already holds organisation, login, application, identity document, account, and security event. Version 2 adds two entities. Both are designed and not built.

| Entity | Owner | Classification | Organisation key | Retention |
| --- | --- | --- | --- | --- |
| Knowledge-base entry | The organisation | Sensitive. It may quote an identity document. | Required. Set by the server. | 90 days, then removed automatically by an expiry or lifecycle rule. Each removal run is logged as proof it ran. Reviewed before any real personal data. |
| Chat history | The organisation | Sensitive. It may contain a customer's question. | Required. Set by the server. | 90 days, then removed automatically by an expiry or lifecycle rule. Each removal run is logged as proof it ran. Reviewed before any real personal data. |

## Trust boundaries

| Crossing | From | To | Rule |
| --- | --- | --- | --- |
| Sign-in request | Browser | API | The session supplies the organisation and the role. |
| Record read | API | Database | The query names the session organisation. |
| Document read | API | File store | The same organisation check. A missing session returns nothing. |
| Model call, not built | API | Bedrock | The call carries this organisation's context only. Chat and embeddings stay in eu-west-2; no cross-region inference. |
| Retrieval, not built | API | Knowledge base | The server sets the organisation filter. |
| Ingestion, not built | File store | Knowledge base | A document is indexed for its own organisation only. |

## Components and requirements

| Component | Serves |
| --- | --- |
| Public website | FR-08, FR-09, FR-11 |
| Admin portal | FR-12 |
| API | SR-08, FR-13, SR-01 |
| Database | FR-05, FR-06, NFR-04 |
| File store | FR-02, FR-10, SR-05 |
| Security log | FR-14, SR-09 |
| Chat service, not built | The assistant flow above. No requirement number yet. |

## Deployment profiles

The profiles are the ones agreed on 7 December 2026 and written in version 1. Production is not applied. A demo uses the same design, in one account, at a small size, and is destroyed after the demo. Authentication, authorisation, organisation separation, encryption, audit logging, least privilege, and secrets do not change between profiles.

## Decisions this version relies on

These are recorded in decisions.md. None of them replaces the 30 November stack decision.

| Decision | Status |
| --- | --- |
| The API is the agreed FastAPI container. No second container platform. | Recorded on 7 December 2026. |
| The API orchestrates chat. The model is not called from the browser. | Recorded on 7 December 2026. |
| Customer data and the app run in AWS eu-west-2 (London). | Recorded on 14 December 2026. |
| Chat and embeddings use Amazon Bedrock models that stay in eu-west-2; no cross-region inference. | Recorded on 14 December 2026. |
| Chat history and KB (knowledge base) entries are kept for 90 days, then removed automatically by an expiry or lifecycle rule. Each removal run is logged as proof it ran. Retention is reviewed before any real personal data. | Recorded on 14 December 2026; wording clarified on 15 December 2026. |
| The chatbot is in the design and is not built. | Recorded on 7 December 2026. |

## Questions

1. The chatbot remains a later build unless that decision is changed.
