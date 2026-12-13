# INC-012 — User cannot find incoming email in Outlook Inbox

**Status:** Resolved and verified

**User:** Dwight Schrute (test account)

**Reported issue:** Dwight reported that incoming messages were not appearing in his Inbox.

**Investigation:** Created a controlled Outlook inbox rule named `INC-012 Test Rule`, configured to apply to incoming messages and move them to Archive. Sent a test email from the admin account with subject `INC-012 Email Delivery Test`. The message did not appear in Dwight's Inbox; it was found in the Archive folder.

**Root cause:** An Outlook inbox rule automatically moved incoming messages to Archive. The message was delivered to the mailbox but moved out of the Inbox by the rule; this was not a transport-level delivery failure.

**Resolution:** Deleted `INC-012 Test Rule` from Dwight's Outlook Mail → Rules settings.

**Verification:** Sent a second message from the admin account with subject `INC-012 Delivery Verification After Fix`. Dwight confirmed that it appeared in his Inbox.

**Evidence:**
- `43_INC012_Inbox_Rule_Configured.png`
- `44_INC012_Test_Email_Archived.png`
- `45_INC012_Rule_Removed.png`
- `46_INC012_Email_Delivery_Restored.png`
