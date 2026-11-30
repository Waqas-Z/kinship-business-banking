# Architecture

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