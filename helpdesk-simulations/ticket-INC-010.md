# INC-010 — User unable to access Microsoft 365

**Status:** Resolved and verified

**User:** Jim Halpert (test account)

**Reported issue:** Jim could not sign in to Microsoft 365.

**Investigation:** In Microsoft Entra admin center, the user's account properties showed **Account enabled** was unchecked. Jim attempted to sign in to Microsoft 365 in an InPrivate browser session and received the message: “Your account has been locked. Contact your support person to unlock it, then try again.”

**Root cause:** The test account had been disabled by an administrator. The user-facing message said “account locked,” but this exercise did not establish that Smart Lockout or repeated incorrect passwords caused the issue.

**Resolution:** Re-enabled the account in the admin center and saved the change.

**Verification:** Jim successfully signed in to Microsoft 365 in an InPrivate session after the account was re-enabled.

**Evidence:** `37_INC010_Jim_SignIn_Blocked.png`, `38_INC010_Jim_Account_Disabled.png`, `39_INC010_Jim_SignIn_Restored.png`.
