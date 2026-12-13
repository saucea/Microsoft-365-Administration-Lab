# Help Desk Simulations

**Status: Complete**

Used controlled changes to fictional test accounts to reproduce common support issues, identify root causes, apply fixes, and verify outcomes. Each test change was reversed.

## Ticket summary

| Ticket | Reported symptom | Root cause | Resolution |
|---|---|---|---|
| INC-010 | Jim could not sign in to Microsoft 365 | Account was disabled by an administrator | Re-enabled account; Jim signed in successfully |
| INC-011 | Jim could not see the IT Department team | Jim had been removed from team membership | Added Jim back as a member; verified team/channel access |
| INC-012 | Dwight could not find incoming email in Inbox | Outlook rule moved all incoming messages to Archive | Deleted test rule; verified a new message appeared in Inbox |

## Troubleshooting approach

1. Reproduce the issue in a controlled test account.
2. Check the relevant admin or user-facing settings.
3. Identify the cause rather than assuming the symptom tells the whole story.
4. Apply the smallest appropriate correction.
5. Test again and capture evidence.
6. Document what was verified and any limitations.

See the individual ticket files for details and `../evidence/README.md` for screenshot filenames.
