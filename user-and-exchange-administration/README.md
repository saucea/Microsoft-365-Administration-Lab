# Identity, Account, and Exchange Administration

## Completed activities

### Identity and account administration
- Created six test employee accounts.
- Assigned Microsoft 365 licenses.
- Reset user passwords and enabled the requirement to change passwords at next sign-in.
- Tested removing a Microsoft 365 Business Premium license from Jim Halpert and then reassigning it. The license was confirmed checked/assigned afterward.
- Configured a security group and reviewed its membership.
- Created a private IT team in Microsoft Teams and added a member.
- Practiced MFA configuration for selected test users.
- Reviewed sign-in activity/issues.
- Blocked sign-in for a test user.
- Practiced deleting and restoring a test user.

### Exchange shared mailbox
Created a shared mailbox named **Sales Department**.

- Granted Dwight Schrute **Full Access**.
- Granted Dwight Schrute **Send As**.
- Signed in as Dwight and added/opened the shared mailbox in Outlook.
- Sent a message as Sales Department and verified that the recipient received it.

See [Ticket INC-008](ticket-INC-008.md).

### Exchange distribution group
Created a distribution group named **Sales Team**.

- Email alias: `salesteam` (full address uses the tenant's configured domain).
- Members: Dwight Schrute and Jim Halpert.
- Joining and leaving settings were set to **Closed**.
- Sent a test message to the distribution address from the administrator account.
- Verified that both Dwight and Jim received the message in their individual inboxes.

### Exchange troubleshooting exercise
Completed a guided troubleshooting exercise for a simulated report that Jim Halpert could not receive email.

Findings:
- Message trace showed a test message as **Delivered**.
- The test message was visible in Jim's Inbox.
- No inbox rules were found.
- No blocked senders were found.
- The mailbox limits overview showed users within their limits; Jim's individual usage could not be confidently identified in the view.

Conclusion:
The checks demonstrated that Jim's mailbox could receive the test message. They did not prove that the original reported issue was fixed because no specific missing message from a coworker was available for investigation. Recommended next step: obtain the sender, recipient, approximate send time, subject, and any non-delivery report, then trace that specific message and investigate the sender's side if appropriate.

See [Ticket INC-009](ticket-INC-009.md).
