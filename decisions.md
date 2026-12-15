# Decisions log

Every important decision, newest first. Colleagues read this before they work.

| Date | Decision | Decided by | Why |
| --- | --- | --- | --- |
| 2026-12-14 | Customer data and the app run in AWS eu-west-2 (London). | Waqas, security engineer | UK demo customers and a UK residency story. |
| 2026-12-14 | Chat and embeddings use Amazon Bedrock models that stay in eu-west-2; no cross-region inference. | Waqas, security engineer | Data residency; matches “data stays with us.” |
| 2026-12-14 | Chat history and KB (knowledge base) entries are kept for 90 days, then removed automatically by an expiry or lifecycle rule. Each removal run is logged as proof it ran. Retention is reviewed before any real personal data. | Waqas, security engineer | Enough for demo and investigation, not forever; automatic deletion with an audit trail, not a manual cleanup. |
| 2026-12-14 | Staff admin portal sign-in requires MFA (multi-factor authentication). Signed-in sessions end after 2 minutes with no activity. | Waqas, security engineer | Course login example controls for Kinship (SR-10 / KBB-55, SR-11 / KBB-56). |
| 2026-12-07 | The API is the agreed FastAPI container. No second container platform. | Waqas, security engineer | Version 2 keeps the 30 November stack. The API is that container. |
| 2026-12-07 | The API orchestrates chat. The model is not called from the browser. | Waqas, security engineer | The browser must not call Bedrock. The API is the only path, and only when the chatbot is built. |
| 2026-12-07 | Production is the design of record and is not applied. A demo uses that same design, in one account, at a small size, and is destroyed after the demo. Authentication, authorisation, organisation separation, encryption, audit logging, least privilege, and secrets are the same in every profile. | Waqas, security engineer | The live session changed the approach. One production design is deployed on demand for demonstration. |
| 2026-12-07 | The chatbot is in the production design and is not built yet. It uses AWS Bedrock, and only the API may call it. The organisation comes from the signed-in session. | Waqas, security engineer | The product already marks the chatbot as later. The design has to show it before any chatbot code, including the guardrails. |
| 2026-11-30 | Python, FastAPI, Postgres, a simple web front end, and Docker Compose. The API and website run as containers in Waqas's own AWS account. Postgres holds the records. Secrets stay in AWS, not in the repo. The chatbot will use AWS Bedrock later and can be called only from the API. | Waqas, security engineer | This is the small stack the live build uses. Every query must name the organisation, so one business cannot read the other's records. The staff portal is separate pages, not a default admin site. |
| 2026-11-21 | The worst day is one customer seeing another customer's records, or the chatbot approving an account. Kinship accepts no risk of either failure. | Waqas, security engineer | This is the failure the company will not accept. Later design and security work has to protect it. |
