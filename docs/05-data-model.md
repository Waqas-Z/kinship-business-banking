# Data model

Every table that holds customer data links to ORGANISATION. A read uses the organisation on the signed-in session. An ID sent by the browser does not choose the business. Fields marked sensitive must not be written to the security log. The password itself is never stored.

Staff are not a customer organisation. A customer cannot read SECURITY_EVENT.

```mermaid
erDiagram
  ORGANISATION ||--o{ LOGIN : "has the login"
  ORGANISATION ||--o{ APPLICATION : "has the application"
  ORGANISATION ||--o{ IDENTITY_DOCUMENT : "has the document"
  ORGANISATION ||--o{ ACCOUNT : "has the account"
  ORGANISATION ||--o{ SECURITY_EVENT : "names this organisation"
  APPLICATION ||--o{ IDENTITY_DOCUMENT : "holds"
  APPLICATION ||--o| ACCOUNT : "approval creates one"

  ORGANISATION {
    string id
    string name
  }

  LOGIN {
    string id
    string organisation_id
    string email "sensitive"
    string password_hash "sensitive. The password is never stored"
    string role "owner or spouse"
  }

  APPLICATION {
    string id
    string organisation_id
    string status
  }

  IDENTITY_DOCUMENT {
    string id
    string organisation_id
    string application_id
    string file_reference "sensitive identity document"
  }

  ACCOUNT {
    string id
    string organisation_id
    string business_name
    string monthly_fee
  }

  SECURITY_EVENT {
    string id
    string organisation_id
    string event_type "sign-in succeeded, sign-in failed, or access denied"
  }
```
