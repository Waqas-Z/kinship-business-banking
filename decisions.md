# Decisions log

Every important decision, newest first. Colleagues read this before they work.

| Date | Decision | Decided by | Why |
| --- | --- | --- | --- |
| 2026-11-30 | Python, FastAPI, Postgres, a simple web front end, and Docker Compose. The API and website run as containers in Waqas's own AWS account. Postgres holds the records. Secrets stay in AWS, not in the repo. The chatbot will use AWS Bedrock later and can be called only from the API. | Waqas, security engineer | This is the small stack the live build uses. Every query must name the organisation, so one business cannot read the other's records. The staff portal is separate pages, not a default admin site. |
| 2026-11-21 | The worst day is one customer seeing another customer's records, or the chatbot approving an account. Kinship accepts no risk of either failure. | Waqas, security engineer | This is the failure the company will not accept. Later design and security work has to protect it. |
