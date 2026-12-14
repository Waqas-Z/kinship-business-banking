# Session 3 prompts

Source: Session 3 prompts pasted from Skool/class. If the Skool prompt page differs, that page wins.

---

## Prompt 01: Production design, demo deployment

Change of approach from here on. Keep everything we've built so far: don't rewrite or restructure it. Adjust it so the project follows this rule, with the smallest changes possible.

THE RULE: DESIGN FOR PRODUCTION, DEPLOY ON DEMAND

- One architecture and one codebase. Our diagrams, high-level design, decisions and code describe the full PRODUCTION system.

- Environments differ only by configuration (e.g. Terraform tfvars), using the same modules: production (full design, documented, not run); demo (same modules, one account, small sizes, created before a demo and destroyed after); showcase (static front end plus recorded walkthrough, always on); local (laptop, free).

- Security never differs between environments: auth and MFA, authorisation, customer separation, encryption, audit logging, least privilege, secrets. No "if demo: skip security" code.

WHAT TO DO NOW

1. Re-check the current files in the repo (not just your memory of this chat), then list the gaps against the rule: what exists, the gap, the smallest fix, the files touched, and whether it changes something I already agreed. Proposals only, no edits yet.

2. Cover at least: diagrams showing production; a "Deployment profiles" table (what demo changes, why, the risk accepted); any code or infrastructure that weakens security per environment; reusable modules plus per-environment settings; a reason (ADR) for every service; cost per profile, budget alert, tags, one-command teardown; a demo plan (live script, pre-flight checks, smoke test, fallback video).

3. After I approve: small pull requests, keep all existing IDs (add new ones at the end), new document versions with a change-history line, no technology swaps unless I ask.

Never deploy or delete cloud resources without my go for that run. Describe the project as "designed for production, built by me, deployed on demand for demonstration". British English.

---

## Prompt 02: Varied stack, AI chatbot in the design, employer-ready README

Three additions to our project. Keep everything we've built; propose the changes first, apply them only after I approve, keep existing IDs, and version any document you change.

1. VARIED, JUSTIFIED STACK

- Use one platform per kind of workload and record each choice in an ADR (context, options, decision, consequences, requirement served). For example: a container platform for long-running APIs (EKS if it fits; never both EKS and ECS), serverless functions for event-driven work, a stream for high-volume ingestion, queues for asynchronous work, a managed relational database.

- Don't swap out anything that works unless the ADR shows a workload genuinely needs it. No service without a requirement or a reason.

2. AI CHATBOT (LLM) IN THE DESIGN

- Add an AI assistant to the full design (Amazon Bedrock or the equivalent on our cloud): chat UI, a chat service, a foundation model, a knowledge base, guardrails, and read-only tools.

- Design rules: the user's tenant or organisation comes from the verified token, never from the prompt; knowledge-base retrieval is filtered by tenant on the server; tools are read-only and scoped to the caller; prompts and answers pass through guardrails; model output is treated as untrusted; conversations are logged without secrets.

- Draw the AI zone as its own trust boundary in the data flow diagrams. Threat-model it with the OWASP LLM Top 10 and MITRE ATLAS, and add the resulting security requirements.

- Ask me whether the chatbot is built now or later. It goes in the design either way.

3. EMPLOYER-READY README

Rewrite README.md so a hiring manager understands the project in two minutes:

- Two-line description, at most four factual badges (shields.io), and a "fictional company, simulated data" note if that applies. No emojis.

- The problem, the success metric, and what the app does (a table: users vs staff).

- Mermaid diagrams that render on GitHub in light and dark mode (set explicit fill and text colours):

  a) architecture at a glance, with trust boundaries as red dashed groups and the AI zone shown;

  b) a sequence diagram of the most important security control working (e.g. a cross-tenant request refused and audited);

  c) a sequence diagram of the chatbot refusing a prompt-injection or cross-tenant question;

  d) a sequence diagram of the main business flow end to end;

  e) "production design, demo deployment": one codebase, environment profiles, security identical in all.

- Use tables, not charts, for delivery progress (Stage | Method | Status) and requirements (Type | Count | Examples).

- A technology table (workload, technology, why), a security-by-design table (control, how it works, requirement ID), a repository tree, and links to the full docs.

- Before you finish, render every Mermaid block to check for errors, and fix any text that wraps or overlaps.

- Honesty: describe it as "designed for production, built by me, deployed on demand for demonstration". Never claim real customers, traffic, uptime or a penetration test that didn't happen. No secrets, internal hostnames or personal data anywhere.

British English. Start by showing me the proposed changes for all three parts.

---

## Prompt 03: Professional presentation standard

Our README and documents need to read like the work of a professional engineering team, not something generated in a hurry. Apply this presentation standard to README.md, every document in docs/, and every diagram. Show me the changes, then apply them once I approve.

STANDARD

1. No emojis or decorative symbols anywhere: headings, tables, diagram labels, badges, commit messages.

2. Neutral, factual tone. No marketing adjectives ("blazing", "cutting-edge", "robust"), no exclamation marks. Say what the system does and how.

3. README structure: title; a two-line description; at most four factual badges (status, cloud and region, main platform, IaC); a fictional-company or simulated-data note if it applies; a contents list; then Problem, Capabilities, Architecture, Technology, Security by design, Key flows, Environments, Requirements, Delivery, Repository, Status.

4. Prefer tables to decoration. Replace pie charts, tick-box progress charts and icon lists with plain tables (for example: Stage | Method | Status, Type | Count | Examples).

5. Diagrams (Mermaid or draw.io): plain-text labels; one restrained palette (light grey nodes, white stores, dark slate outlines); red dashed outlines only for trust boundaries; explicit fill and text colours so they read in light and dark mode. Keep only diagrams that explain something: an architecture overview, two or three sequence diagrams for the key security and business flows, and an environments diagram.

6. Consistent naming: the same term for the same thing everywhere (pick "customer" or "tenant", not both).

7. Render every Mermaid block before finishing and fix anything that errors, wraps badly or overlaps.

8. Status must stay honest: "designed for production, deployed on demand for demonstration". No claims of real customers, traffic, uptime or tests that didn't happen.

Keep all content, requirement IDs and decisions. This is a presentation change only.

---

## Prompt 04: Architecture v2

Our README now describes the varied stack and the AI assistant, but the architecture documents and diagrams must match it. Produce architecture v2 as NEW files (keep v1 and mark it "superseded by v2"). Show me the plan first, then build it once I approve.

WHAT V2 MUST CONTAIN

1. Change history at the top: what changed from v1 and why, with the decision IDs.

2. Updated data flow diagrams with trust boundaries and data classification on every flow:

   - level 0 with the AI model service as its own external entity and boundary;

   - level 1 with the chat service, any live-update service and new stores (knowledge base, chat history, connections);

   - a NEW level 2 for the AI assistant: token check, guardrails on the prompt, retrieval filtered by tenant, read-only tools using the user's own token, model call, guardrails on the answer, refusal path, history and audit. Map each step to the OWASP LLM Top 10 risk it addresses.

   - update the other level 2 diagrams where the platform changed (e.g. containers instead of functions).

3. Data entity catalogue: add the AI and live-update entities with owner, classification, tenant key and retention. Flag any retention not yet agreed as a question for me.

4. Trust boundary crossings table: add the model call, knowledge-base retrieval and document ingestion.

5. High-level design: runtime diagram showing network tiers (public, private, isolated), the container platform, the AI zone, private endpoints and the log-archive account; a component catalogue where every component lists the requirement IDs it serves.

6. Deployment profiles table: production vs demo, setting by setting, with why demo differs and the risk accepted. Security controls must be identical in both.

7. ADRs: mark replaced decisions "superseded by ADR-xx" (never delete them) and add new ADRs for the container platform, live updates, streaming, chat orchestration, vector store and model region.

8. Gaps and questions: include whether the chosen AI model and embeddings model run in our region without cross-region inference (data residency), and when the chatbot is built.

9. Traceability: every requirement and decision appears on at least one artefact.

10. Handover list for the threat model, AI path first.

Diagrams as editable draw.io files plus PNG previews. Render and check every diagram for overlaps before finishing. Follow the presentation standard (no emojis, neutral tone). Update README links to point at v2. British English.

---

## Prompt 05: Threat model and security requirements

Act as our AI Security Engineer (secure design) and threat-model our architecture v2. If a "secure-design" skill is available to you, load it and follow it; otherwise follow the method below. I am the accountable security engineer: you challenge, draft and prove; you never accept risk on my behalf. Ask me questions in rounds of 2–4, each with a recommended answer, and show each output before moving on.

READ FIRST

Our requirements (decisions, assumptions, security principles and requirements), the v2 architecture document, every data flow diagram, the HLD and the ADRs. Re-read the files in the repo rather than relying on memory of this chat.

METHOD

1. Scope and assets: system boundary, crown-jewel assets, data classification, trust boundaries, the company-ending failure, and an AI inventory (every model, provider, data source, tool, memory and level of autonomy).

2. Threat model, working from the DFDs:

   - STRIDE per element and per data flow that crosses a trust boundary;

   - LINDDUN wherever personal data flows (even simulated);

   - OWASP Top 10 for LLM Applications, OWASP agentic AI threats and MITRE ATLAS for every AI component;

   - MITRE ATT&CK for the cloud and container platform;

   - attack trees for the top three risks.

   Give each threat an ID (T-xx), the element or boundary it hits, the technique reference, likelihood, impact and a rating.

3. Abuse cases: at least one ("As an attacker, I want… so that…") for every feature touching identity, customer data, files, AI or admin.

4. Controls and security requirements: continue our SR numbering (never renumber). For each: threats answered, the component or story it attaches to, acceptance criteria written as a test, priority (must / should), and the standard it maps to (OWASP ASVS, OWASP API Top 10, OWASP LLM Top 10, CIS Benchmark, NIST SSDF, etc.). Layer them: prevent, detect, respond.

5. Check these baselines and list any item we are deliberately not applying, with the reason, for my decision:

   - Multi-tenant: tenant and role from the verified token only; object-level authorisation; isolation in the data layer as well as code; no tenant data in logs, errors, caches, exports or notifications; inference from aggregates checked.

   - AI: retrieval filtered server-side by tenant on every query (the model never chooses the filter); direct and indirect prompt injection treated as untrusted; guardrails in and out; no secrets or authorisation logic in the system prompt (assume it leaks); least-privilege, read-only tools re-authorised as the user; model output never executed or rendered as active content; answers grounded and safety-critical answers never invented; data stays in our region (no cross-region inference); rate and cost limits; an evaluation suite for cross-tenant leakage, prompt injection, poisoned documents and tool misuse on every change.

   - Cloud and containers: least-privilege IAM per service or pod; no long-lived credentials; private networking for data stores; network policies; signed images; encryption; WAF; central logging; CIS checks.

   - Delivery: protected main branch, reviewed PRs, pipeline gates (secrets, SAST, dependencies, IaC, containers, AI evals), SBOM, coding agents with no production credentials.

6. Challenge log (CH-xx): what you challenge in our requirements or design, why, the risk if ignored, the proposed change. Be direct; don't accept a weak answer to move on.

7. Security test plan: a test for every "must". Be clear what is a scan, an automated test, an evaluation or a pen test. A scan is never a pen test.

8. Risk register: what remains, each with a treatment and an owner. I decide; accepted risk is recorded as accepted, not fixed.

9. Detection use cases and incident playbooks for the top threats, including AI incidents (prompt injection, data leaking through the model, runaway cost) and a kill switch for AI features.

10. Hand-backs: design changes for the architect (new boundaries, controls, components) and new or changed requirements for the product owner. Propose them; don't apply them until I approve.

OUTPUT

Save as docs/security/YYYY-MM-DD_threat-model_v1.md with the threat table, attack trees, abuse cases, SR list, challenge log, test plan, risk register and a sign-off box left for me. Never mark a control as met without a test or configuration that proves it. Never accept "the model will refuse" as a control. Follow the presentation standard (no emojis, neutral tone). Start with step 1 and your first questions.
