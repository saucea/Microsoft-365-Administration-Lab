# Ticket INC-008 — Create and verify a shared mailbox

**Category:** Exchange Online / Mailbox permissions  
**Status:** Completed and verified

## Scenario
The Sales Department needs a shared email address that an authorized employee can open and use to respond to messages as the department.

## Work performed
1. Created the **Sales Department** shared mailbox in Exchange Admin Center.
2. Granted Dwight Schrute **Full Access**.
3. Granted Dwight Schrute **Send As**.
4. Signed in to Outlook as Dwight and added/opened the shared mailbox.
5. Sent a test message as Sales Department to another test user.
6. Confirmed that the recipient received the message.

## Troubleshooting note
The mailbox did not appear automatically in Outlook at first, so it was added manually. The first attempt to open it returned a permissions-related message. After waiting longer, the mailbox opened and the Send As test succeeded. Permission propagation delay was a plausible explanation, but the exact cause was not independently confirmed.

## Result
End-to-end shared mailbox access and Send As functionality were successfully tested.

## Evidence
- `08_Sales_Shared_Mailbox.png`
- `09_Sales_Mailbox_Permissions.png`
- `10_Shared_Mailbox_Access_Verified.png`
- `11_Sales_Send_As_Test.png`
- `12_Sales_Email_Received.png`
