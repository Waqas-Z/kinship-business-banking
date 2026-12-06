# User flows — Apply for a business account

Core feature: KBB-21. First version only. The chatbot and the partner API are later, so they are not in these flows.

An approval creates one pretend account record for that business. The record shows the business name and the monthly fee. It has no balance and no link to a real bank. A refusal creates no account.

## Customer

The owner starts the application. The spouse uses a separate login and can see that same application and, after approval, that same account.

```mermaid
flowchart TD
  open[Open the public website] --> signin[Sign in]
  signin -->|wrong password| signedout[Stay signed out. The message does not say which part was wrong]
  signedout --> signin
  signin -->|correct password| own[See only this business]
  own -->|open the other business| denied[Access denied. The attempt is logged]
  own -->|open the admin portal| denied
  own -->|owner starts the application| upload[Upload this business's identity documents]
  upload -->|upload fails| notstored[The document is not stored. Try again]
  notstored --> upload
  upload -->|upload succeeds| waiting[The application waits for staff]
  own -->|spouse views the application| waiting
  own -->|spouse tries to start a second business| denied
  waiting --> decision{Staff decision}
  decision -->|approved| account[One account record is created for this business]
  account --> openacct[The owner and the spouse see the open account]
  decision -->|refused| noacct[No account is created]
```

## Staff

Staff do this job on the admin portal. They see one business at a time.

```mermaid
flowchart TD
  portal[Open the admin portal] --> staffin[Staff signs in]
  staffin -->|wrong password| staffout[Stay signed out]
  staffout --> staffin
  staffin -->|correct password| one[Open one business]
  one -->|try to show both businesses on one screen| separate[The screen shows one business only]
  one --> choice{Approve or refuse}
  choice -->|approve| created[Create one account record for that business only]
  created --> tell[That business sees an open account]
  choice -->|refuse| refused[No account is created]
```

## Public website login

Feature: KBB-22. The owner and the spouse sign in on the public website. Staff sign in on the admin portal, which is a separate feature. There is no page for creating a new login. Metalwharf Grocers and Canada Circle Lettings both follow this flow. The owner and the spouse of one business both land on that same business.
```mermaid
flowchart TD
  open[Open the public website] --> form[Enter email and password]
  form -->|wrong password or unknown email| same[Stay signed out. One message. It does not say which part was wrong]
  same --> form
  form -->|many failures for one account| slowed[The next attempt is slowed or temporarily locked]
  form -->|correct password| own[See only this business]
  own -->|open the other business| denied[Access denied. The attempt is logged]
  own -->|open the admin portal| denied
  own --> out[Sign out]
  out --> gone[The session is finished. The next page asks for sign-in again]
  ```
  ## Identity document upload

Feature: KBB-23. The owner uploads an identity document for that owner's own application. The spouse can open that same document and cannot upload one. Staff review of documents is a later feature. Metalwharf Grocers and Canada Circle Lettings both follow this flow.
```mermaid
flowchart TD
  own[Signed in, seeing only this business] --> choose[The owner chooses an identity document for this application]
  choose -->|upload fails| none[The document is not stored. Try again]
  none --> choose
  choose -->|upload succeeds| stored[The document is stored on this application only]
  stored --> view[The owner and the spouse can open that document]
  view -->|the spouse tries to upload| denied[Access denied. The attempt is logged]
  view -->|open the other business's document| denied
  view -->|no signed-in session| closed[The document cannot be opened]
  ```
  ## Spouse access for the same business

Feature: KBB-24. The spouse has a separate login and can open that same business's application and see its status. The spouse cannot start an application, approve one, or open the other business. Metalwharf Grocers and Canada Circle Lettings both follow this flow.
```mermaid
flowchart TD
  own[Signed in as the spouse, seeing only this business] --> status[The spouse opens this business's application and sees its status]
  status -->|the spouse tries to start an application| denied[Access denied. The attempt is logged]
  status -->|open the other business| denied
  status -->|the spouse tries to approve| denied
  ```

  ## Admin portal review

Feature: KBB-25. Staff sign in on the admin portal, open one business, and approve or refuse that application. They cannot see both businesses on one screen, and they cannot use the staff session as a customer. Metalwharf Grocers and Canada Circle Lettings both follow this flow.

```mermaid
flowchart TD
  portal[Staff signs in on the admin portal] --> one[Open one business]
  one -->|approve| created[One account record is created for that business only]
  one -->|refuse| none[No account is created]
  one -->|ask for both businesses on one screen| single[The server returns one business only. The attempt is logged]
  one -->|use the staff session as a customer| denied[Access denied. The attempt is logged]
  ```

  ## One business can never see the other's records

Feature: KBB-26. A signed-in user can open that user's own business only. The server uses the organisation from the signed-in session. An ID sent by the browser does not choose the business. This applies to the application, the identity document, and the account. Metalwharf Grocers and Canada Circle Lettings both follow this flow.

```mermaid
flowchart TD
  own[Signed in, seeing only this business] --> records[Open this business's application, document, and account]
  records -->|request the other business by its ID| denied[Access denied. The attempt is logged]
  records -->|send the other organisation ID from the browser| session[The server uses the signed-in organisation. The other business is not returned]
  ```

## Security events logged as JSON

Feature: KBB-27. A sign-in that succeeds, a sign-in that fails, and an access denial are each written as one JSON event. The password is never written. A customer cannot open the log. Metalwharf Grocers and Canada Circle Lettings both follow this flow.

```mermaid
flowchart TD
  act[Sign in, or open a page the session cannot open] --> log[One JSON event is written]
  log -->|sign-in succeeds| ok[The event says sign-in succeeded. The password is absent]
  log -->|sign-in fails| bad[The event says sign-in failed. The password is absent]
  log -->|access denied| denied[The event says access denied. The password is absent]
  log -->|a customer opens the log| closed[Access denied. The attempt is logged]
```
