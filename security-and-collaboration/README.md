# Day 2 — Security and Collaboration

**Status: Completed**

## Exercise 1 — Microsoft Teams administration
- Created the `IT Department` team.
- Set the administrator account as team owner.
- Added Dwight Schrute and Jim Halpert as members.
- Created a standard channel named `Help Desk`.
- Verified the team owner and member assignments.

## Exercise 2 — SharePoint administration and access verification
- Located the SharePoint site automatically associated with the `IT Department` team. No duplicate site was created.
- Reviewed site permissions: administrator account as owner; Dwight and Jim as members.
- Created the `IT Support Documentation` folder in the site's Documents library.
- Signed in as Dwight and verified he could open the folder.
- Created `IT_Support_Test_Document` as Dwight.
- Signed in as the administrator and verified the document was visible.

## Exercise 3 — Microsoft Entra ID security
- Reviewed Dwight's and Jim's authentication methods; each showed Microsoft Authenticator.
- Reviewed tenant-wide User registration details; both users showed **Capable** and Microsoft Authenticator app.
- Reviewed the Microsoft Authenticator authentication method policy; it was **Enabled** and targeted **All Users**.
- Filtered sign-in logs for Dwight.
- Investigated an **Interrupted** sign-in. The details identified the expected “Stay signed in?” browser prompt.
- Reviewed a successful sign-in where the authentication detail showed **Previously satisfied**.

### Interpretation notes
- A registered authentication method and an authentication policy being enabled are different from proving that every sign-in is challenged for MFA.
- An interrupted sign-in can reflect an expected interaction rather than an incorrect password or compromise.
- “Previously satisfied” indicates the required authentication had already been satisfied in an earlier authentication step; it does not necessarily mean a new MFA prompt occurred in that sign-in record.

## Exercise 4 — Defender and Intune exploration
- Opened the Microsoft Defender portal and confirmed access to the dashboard.
- Reviewed the Incidents page; no incidents were displayed in the view at the time of inspection.
- The Defender Assets menu exposed Apps, Cloud, and AI Agents; a Devices option was not present in the observed menu.
- Opened the Microsoft Intune admin center.
- Reviewed All devices; no enrolled devices were listed.

## What this demonstrates
Practical familiarity with collaboration administration, SharePoint access validation, authentication-method review, sign-in log investigation, and initial navigation of security and device-management portals.

This was a lab exercise in a trial tenant, not production administration. Defender and Intune exploration was limited to the areas available in the tenant; no endpoints were enrolled and no security incidents were created or modified.
