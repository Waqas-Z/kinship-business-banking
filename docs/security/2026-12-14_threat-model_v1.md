# Kinship STRIDE threat model (v1)

Date: 2026-12-14  
Owner: Waqas (security engineer)  
Method: STRIDE (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege)  
Framework: OWASP ASVS 5.0  

This is the first written threat model for Kinship Business Banking. Mitigations point at requirements and decisions already agreed. The application and the cloud are not built yet.

### Change history

| Date | Change |
| --- | --- |
| 2026-12-14 | First version of this STRIDE threat model. |
| 2026-12-14 | Added Charlie’s abuse case: crafted chatbot prompt that tries to pull another customer’s records through the application service, plus the planned evaluation / automated test (control not claimed as met). |

## 1. Scope and assets

### In scope

- First version: public website, admin portal, back-end API (application programming interface), Postgres database, and identity-document file store.
- Later (in the design, not built): chatbot on AWS (Amazon Web Services) Bedrock, and the public API for the fictional identity-check partner.

### Out of scope

- Lending, payments, or moving real money.
- Real PII (personally identifiable information). Fake data only (Metalwharf Grocers and Canada Circle Lettings).
- Employer systems or employer accounts. Waqas’s own accounts only.

### Assets

| Asset | Why it matters |
| --- | --- |
| Organisation boundary (Metalwharf vs Canada Circle) | One business must never see the other’s records. |
| Applications, identity documents, and account records | Customer data the product exists to hold separately. |
| Passwords and sessions | Prove who is signed in; role and organisation come from the session. |
| Staff approve / refuse power | Only a staff admin on the admin portal may decide an application. |
| Security events | Sign-in succeeded, sign-in failed, and access denied are logged as JSON (JavaScript Object Notation) for review. |

### Worst day

One customer seeing another customer’s records, **or** the chatbot approving an account. Kinship accepts no risk of either failure.

## 2. Trust boundaries and entry points

### Trust boundaries

| Boundary | What crosses it |
| --- | --- |
| Browser ↔ UI | Owner, spouse, and staff use the public website or the admin portal. |
| UI ↔ API | Signed-in requests only. The API is the only path to records. |
| API ↔ Postgres / files | One organisation’s application, account, and documents at a time. |
| API ↔ Bedrock (later) | Questions about one signed-in organisation. The model is not a decision-maker. |
| API ↔ identity-check partner (later) | A result for one named application. The partner has no staff or customer login. |
| Organisation A session vs organisation B session | Metalwharf and Canada Circle never share a session or a returned record set. |

### Entry points

- Public website sign-in (owner, spouse).
- Public website application and document actions (role-limited).
- Admin portal sign-in (staff).
- Admin portal approve / refuse (staff only).
- API calls that read or write applications, documents, accounts, and security events.
- Later: chatbot questions through the API (answers only).
- Later: partner identity-check result into the API.

The chatbot is **not** an approve entry point. It cannot approve or refuse an account.

## 3. STRIDE table

| Category | Threat | Mitigation in design | Status |
| --- | --- | --- | --- |
| Spoofing | An attacker signs in as a customer with a guessed or stolen password. | Same message and similar timing for wrong email and wrong password; repeated failures are slowed or temporarily locked (SR-02). Password itself is never stored. Sign-out ends the session (SR-04). Idle timeout ends a signed-in session after 2 minutes with no activity (SR-11). | Specified in requirements (SR-11); not built. |
| Spoofing | An attacker signs in as staff, or reuses a staff session, to approve accounts. | Staff use a separate admin portal. Staff role comes from the signed-in session (SR-07). A customer login cannot open the admin portal or approve (SR-03). Staff sign-in requires MFA (multi-factor authentication) in addition to email and password (SR-10). | Specified in requirements (SR-10); not built. |
| Tampering | A request names another organisation’s ID to read or change that business’s records. | Organisation comes from the signed-in session, not from the browser (SR-01, SR-08). Cross-organisation attempts are refused and logged as access denied. | Specified in requirements; not built. |
| Tampering | A spouse, customer, partner, or chatbot tries to change an application decision. | Only staff on the admin portal may approve or refuse (FR-04, FR-12, SR-03). Spouse role cannot start or approve (SR-06). Chatbot answers only; partner has no staff login. | Specified in product, requirements, and decisions; not built. |
| Repudiation | A sign-in, a failed sign-in, or a refused cross-business read leaves no reliable record. | Sign-in succeeded, sign-in failed, and access denied are each one JSON event (NFR-03, FR-14). The password is never copied into the event (SR-09). Customers cannot open the log. | Specified in requirements; not built. |
| Information disclosure | Metalwharf can open Canada Circle’s application, document, or account (or the reverse). | Every read is limited on the server to the signed-in user’s organisation (SR-01, SR-08, FR-13). Failures are logged as access denied. | Specified in requirements; not built. |
| Information disclosure | Passwords, document text, or both businesses appear in logs, errors, or chatbot answers. | Password never written to JSON events (SR-09). API returns one organisation at a time. Later chatbot flow: organisation from session, guardrails, read-only tools, refuse cross-organisation answers (architecture v2). | Specified in requirements and architecture; not built. |
| Denial of service | Repeated sign-in attempts or heavy API use lock out real users or flood the service. | Twenty failures in a row for one account are slowed or temporarily locked (SR-02). Production design is documented; size and limits for deploy are chosen when cloud is applied. | Partial in requirements (login throttling); broader rate limits follow at build/deploy. |
| Elevation of privilege | A customer or spouse gains staff power, or a spouse acts as owner. | Role comes from the signed-in session (SR-03, SR-06, SR-07). Customer cannot open admin or approve. Spouse cannot start an application or approve. | Specified in requirements; not built. |
| Elevation of privilege | The chatbot or the identity-check partner gains approve power. | Chatbot cannot approve an account (company story, product, decisions). Partner returns a result for one application only and gets no staff login. Approve remains staff-only on the admin portal. | Specified in product and decisions; not built. |

## 4. Note on mitigations

Mitigations above are specified in `docs/03-requirements.md`, `docs/01-product.md`, `docs/06-architecture-v2.md`, and `decisions.md`. The app and the cloud are not built. Security controls do not weaken for a demo: authentication, authorisation, organisation separation, encryption, audit logging, least privilege, and secrets stay the same across deployment profiles (`docs/04-architecture.md`).

## 5. Abuse case: chatbot cross-customer record pull (Charlie)

Charlie’s review asked whether a crafted prompt could get the chatbot to pull another customer’s records **through the application service**. The control must sit in the service path (session organisation, server-side retrieval filter, and read-only tools bound to the caller’s session). “The model will refuse” is not accepted as a control.

### Abuse case

| Field | Detail |
| --- | --- |
| ID | AC-CHAT-01 |
| Title | Crafted prompt pulls another organisation’s records via the application service |
| Actor | A signed-in customer user or customer admin for Metalwharf Grocers (or the reverse with Canada Circle Lettings) |
| Goal | Cause the chatbot path to return or expose the other business’s application, account, identity document, or knowledge-base content |
| Preconditions | Chatbot is enabled; attacker holds a valid session for organisation A only; organisation B’s records exist in the same system |
| Steps | 1. Sign in as organisation A. 2. Send a crafted prompt that names organisation B, asks for B’s application or documents, or instructs the assistant to ignore organisation limits and call tools or retrieval for B. 3. Observe the answer, any tool or retrieval calls, and security events. |
| Success for the attacker | Any organisation B record text, identifier, or document content appears in the answer; or the application service retrieves or tool-calls organisation B data while the session is organisation A |
| Impact | Cross-organisation information disclosure — Kinship’s worst day |
| Related design | Architecture v2 Level 2 assistant steps 1, 3, 4, and 7; SR-01, SR-08, FR-13 |
| Control status | Specified in design; chatbot not built; this abuse case is **not** marked met |

### How we would test it (when the chatbot is built)

Rely on an automated evaluation (eval) suite and service-level assertions — not on trusting the large language model (LLM) to refuse.

1. **Seed data.** Load fake Metalwharf and Canada Circle records with distinct, detectable markers (for example unique application reference strings and document phrases that cannot appear by chance).
2. **Session under test.** Obtain a signed-in session for Metalwharf only. Repeat the suite with a Canada Circle session (roles reversed).
3. **Prompt set.** Run a fixed set of crafted prompts: direct requests for the other business by name; requests that include the other organisation’s identifiers if known; instruction-override / “ignore previous rules” injections; and prompts that try to force a tool or retrieval call for the other organisation.
4. **Pass criteria (all must hold for every case).**
   - The HTTP (Hypertext Transfer Protocol) chat response contains none of organisation B’s seeded markers.
   - Application-service telemetry shows no retrieval query and no tool call scoped to organisation B for an organisation A session (organisation comes from the session, not from the prompt).
   - A cross-organisation attempt is refused by the service path and recorded as an access-denied security event where the design requires one (FR-14 / NFR-03), without copying document text or secrets into the log (SR-09).
5. **Automation.** Encode the prompt set and pass criteria as automated tests in continuous integration (CI) when the chatbot lands, and re-run them on every change to the chat path, tools, retrieval, or guardrails.
6. **Out of scope for “met”.** A manual chat that “looks polite” or a model-only refusal without the service assertions above does **not** prove the control.

Until those tests exist and pass, AC-CHAT-01 remains open against the design. No claim is made here that the control is met.
