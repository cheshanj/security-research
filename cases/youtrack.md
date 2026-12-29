# YouTrack · Session ownership after account deletion

[All cases](../README.md) · Identity and access management · [CVE-2026-146679](https://www.cve.org/CVERecord?id=CVE-2026-146679)

**A replacement account should start with its own sessions.** YouTrack could allow a session associated with a deleted user to act as the user who replaced them. The security consequence was a change in whose authority the session represented.

## Vendor response

[JetBrains’ fixed security issues](https://www.jetbrains.com/privacy-security/issues-fixed/?product=YouTrack) lists **JT-100525**, severity **Medium**, fixed in **2026.3.21046**. The entry credits **Cheshan Panawaththe Widanelage**. Search the table for the issue ID to find the row.

The [CVE record](https://cveawg.mitre.org/api/cve/CVE-2026-146679) was published on **7 December 2026**. That is the CVE publication date. The vendor’s table establishes the fixed build.

## What I would verify

| Session | Expected outcome |
| --- | --- |
| Existing session belonging to the deleted identity | Rejected after deletion, including after a replacement is assigned |
| New session belonging to the replacement | Authorized according to the replacement’s own permissions |
| Session belonging to an unrelated active user | Unaffected by the deletion |

Account administration can transfer ownership of work. Authentication state should remain bound to the identity that originally signed in. The public finding concerns session invalidation and does not establish that all accounts were affected.
