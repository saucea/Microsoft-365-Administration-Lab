# Ticket INC-009 — Investigate a report of missing incoming email

**Category:** Exchange Online / Mail flow troubleshooting  
**Status:** Investigation exercise completed; original issue not confirmed as resolved

## Reported scenario
A user reports being able to send email but not receive messages. Jim Halpert was used as the test recipient.

## Checks performed and findings
1. **Exchange message trace:** One test message to Jim showed status **Delivered**.
2. **Mailbox verification:** The test message was visible in Jim's Outlook Inbox.
3. **Inbox rules:** No rules were found.
4. **Blocked senders:** No blocked senders were found.
5. **Mailbox limits:** The mailbox limits overview showed all users within their limits. Individual usage for Jim could not be confidently matched because the mailbox list displayed unidentifiable strings.

## Assessment
The investigation confirmed that at least one test message was successfully delivered and visible in Jim's Inbox. The checks did not establish why the user might be missing other messages.

When the scenario was narrowed to messages from one particular coworker, the next appropriate step was to investigate that sender and the specific missing message.

## Recommended next steps in a real ticket
Collect:
- Sender's email address
- Recipient's email address
- Approximate date and time sent, including time zone
- Subject line
- Any non-delivery report (NDR) or bounce-back

Then:
1. Check the sender's Sent Items and confirm the intended recipient address.
2. Run message trace for the specific message.
3. Review the trace status and diagnostic details.
4. If failed or rejected, investigate the reported reason.
5. If delivered, continue investigating recipient-side filtering, folders, and client behavior.

## Evidence
- `17_Message_Trace_Delivered.png`
- `18_Jim_Inbox_Verification.png`
- `19_Jim_Inbox_Rules.png`
- `20_Jim_Blocked_Senders.png`
- `21_Mailbox_Limits_Overview.png`
