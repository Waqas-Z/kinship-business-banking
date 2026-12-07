# Architecture
Change on 2026-12-07: this diagram is the production design. Deployment profiles are added below. The diagram is unchanged.
Superseded on 2026-12-07 by docs/06-architecture-v2.md. This file remains the version 1 diagram and the deployment profiles.

First version, plus the two later parts. An arrow is allowed only where it is drawn. The API returns one organisation's records at a time.

```mermaid
flowchart TD
  subgraph internet[Internet]
    owner[Owner]
    spouse[Spouse]
    staff[Staff admin]
  end
  subgraph app[Our app]
    web[Public website]
    admin[Admin portal]
    api[Back-end API]
  end
  subgraph data[Our data]
    db[Database: applications and account records]
    files[File store: identity documents]
  end
  subgraph ai[Cloud AI service, later]
    bedrock[AWS Bedrock]
  end
  subgraph partners[Partners, later]
    partner[Identity-check partner]
  end
  owner -->|sign-in and their own application| web
  spouse -->|sign-in and that same business| web
  staff -->|one business, approve or refuse| admin
  web -->|signed-in user's request| api
  admin -->|staff decision for one business| api
  api -->|that organisation's application and account| db
  api -->|that organisation's documents| files
  api -->|a question about one business, later| bedrock
  partner -->|a result for one application, later| api
```

The owner and the spouse have no arrow to the admin portal. Staff have no arrow to the public website. The partner has no arrow to the database or the file store. Bedrock is reached only through the API, and only when the chatbot is built.

## Deployment profiles

This diagram is the production design. It is documented and it is not applied. A demo uses the same design. Authentication, authorisation, organisation separation, encryption, audit logging, least privilege, and secrets do not change between profiles. There is no setting that turns a control off for a demo.

| Profile | What is applied | What differs from production | Why | Risk accepted |
| --- | --- | --- | --- | --- |
| Production | Nothing. The design is the record. | Nothing. | The full system is what the documents describe. | There is no running production system. A demo is not production. |
| Demo | The same design, in one account, at a small size. Created before a demo and destroyed after. | Size, lifetime, and one account rather than separate accounts. | A short demonstration at a low cost. | One account holds the demo. A missed teardown leaves a bill. Security is not weakened to reduce that bill. |
| Showcase | A static front end and a recorded walkthrough, left running. | No API, database, file store, or model. | A standing explanation without the cost of the full system. | It cannot take an application. It is not the live system. |
| Local | The laptop, with Docker Compose. No cloud account. | No AWS resources. | Free practice. | It is not the cloud design. The security rules in the code are the same. |

No cost figure is recorded yet. Before any apply, a budget alarm is set on the account, and every resource is tagged with its profile. Teardown is one command once Terraform exists. No Terraform has been applied.
