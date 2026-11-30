# Kinship Business Banking — product

Status: draft, not signed off
Owner: Waqas
Date: 2026-11-29
Core feature: Apply for a business account

## 1. What the app does

Kinship Business Banking opens an account for a family-run business. The owner applies on the public website and uploads that business's identity documents. The owner's spouse has a separate login and can see only that same business. A Kinship employee reviews the application in a separate admin portal and approves or refuses it. An approval creates one pretend account record for that business, showing the business name and the monthly fee. A refusal creates no account. Metalwharf Grocers and Canada Circle Lettings can never see each other's records. The application and its status are structured records. The identity documents are unstructured files. The first version does not lend, take a payment, or move money.

## 2. Roles and permissions

| Role | Can see | Can do | Can never do |
|---|---|---|---|
| Owner (customer user) | That business's application, status, and uploaded documents | Sign in on the public website, start the application, upload identity documents | See the other business, open the admin portal, approve the account |
| Spouse (customer admin) | That same business's application, status, and documents | Sign in with a separate login | Start a second business, see the other business, open the admin portal, approve the account |
| Staff admin | Both businesses, one business at a time, in the admin portal | Approve or refuse an application | Sign in as a customer, see both businesses on one screen, approve an account through the chatbot |
| Identity-check partner (later) | The one application they were asked about | Return an identity-check result for that application | Get a staff or customer login, read the other business's documents, approve the account |

The chatbot is later. In the first version, nobody has a chat box. When it is added, the owner and the spouse may ask questions about their own application. The chatbot cannot approve an account or reveal the other business.

## 3. Features

| Feature | Who uses it | MVP, later, or out of scope |
|---|---|---|
| Apply for a business account | Owner starts it. Spouse can view it. Staff decide. | MVP. This is the core feature. |
| Public website login | Owner and spouse | MVP |
| Identity document upload | Owner | MVP |
| Spouse access for the same business | Spouse | MVP |
| Admin portal review | Staff admin | MVP |
| One business can never see the other's records | Every role | MVP |
| Security events logged as JSON: sign-in succeeded, sign-in failed, access denied | Staff admin and Waqas, the security engineer | MVP |
| Chatbot on AWS Bedrock | Owner and spouse | Later |
| Public API for the identity-check partner | The partner | Later |
| Lending, payments, or moving real money | Nobody | Out of scope |

## 4. Assumptions and constraints

- Fake data only. Metalwharf Grocers and Canada Circle Lettings are the practice customers. No real personal data.
- Waqas's own accounts only: his GitHub, his Atlassian site, and later his own AWS account. No employer account.
- A cloud budget limit is required before the first AWS deploy. The pound amount is not chosen yet.
- A spending limit is required on the chatbot before it is connected. The chatbot is not in the first version.
- The chatbot, when it is built, cannot approve an account.