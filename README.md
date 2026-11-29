# Entra PIM and Access Reviews Lab

> **Loom walkthrough:** _link coming soon_

Lab 9 of the Lakeview Health series. Nobody keeps admin rights permanently, and nobody keeps access that no one vouches for. A Junior Developer can elevate to Contributor for one hour with MFA and a reason, and a group access review removes anyone the reviewer denies.

## What this proves

| Skill | Evidence |
| --- | --- |
| Just in time access | Contributor eligible (not active) in PIM, scoped to one resource group |
| Elevation controls | 1 hour max, justification and MFA required |
| Audit trail | PIM resource audit shows who elevated, when and why |
| Access reviews | Group review with auto apply; the denied user was removed |
| Compliance evidence | Redacted review results and PIM audit in [`evidence/`](evidence) |

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Eligible assignment | Jordan eligible for Contributor on `rg-lakeview-dev`, expires in 30 days | ✅ [screenshot](screenshots/01-jordan-eligible-contributor.png) |
| Activation rules | 1 hour max, MFA, justification; no permanent eligible or active assignments | ✅ [screenshot](screenshots/02-contributor-activation-rules.png) |
| Jordan activates Contributor | Activated with MFA and a reason; ends 1 hour later. Reader on prod stays standing | ✅ [screenshot](screenshots/03-jordan-contributor-activated.png) |
| Write works only while elevated | Tag saved on dev (the same write was denied on prod in Lab 8) | ✅ [screenshot](screenshots/03b-jordan-tag-saved-on-dev.png) |
| Activation logged | Resource audit shows who, what, when and the reason "Deploy test app for ticket CHG-1042" | ✅ [screenshot](screenshots/04-pim-audit-justification.png), [export](evidence/pim-resource-audit-redacted.csv) |
| Access review created | Reviewer notified by email; 2 users to review | ✅ [screenshot](screenshots/05-access-review-created.png) |
| Decisions | Jordan approved, Marco denied, each with a reason; both matched Microsoft's sign in recommendation | ✅ [screenshot](screenshots/06-review-decisions.png), [export](evidence/access-review-results-redacted.csv) |
| Auto apply | Review shows Result applied; Marco removed from the group, Jordan stays | ✅ [review](screenshots/07b-review-result-applied.png), [group](screenshots/07-marco-removed-by-review.png) |

## Lessons learned

- **A PIM activation doesn't update an open session.** Right after activating, the portal still said "You don't have access" ([screenshot](screenshots/03a-session-not-refreshed.png)) because the token was issued before the role existed. Signing out and back in fixed it. The audit shows a second activation attempt that failed because the role was already active.
- **Licensing is per user and now lives in the Microsoft 365 admin center.** Jordan needed his own P2 license to activate.
- **PIM has separate areas for Entra roles, groups and Azure resources.** Resource group roles are under Azure resources.
- **Auto apply can be slow.** Microsoft says minutes; in this trial tenant the review sat at Applying for several hours before reaching Result applied. In production I'd monitor it and enforce a denial by hand if it stalls, so access doesn't stay open.

## Production notes

- Require approval from a second admin for high impact roles (Owner, User Access Administrator, Global Administrator). Approval was off here only because a solo lab has no second approver.
- Run reviews quarterly and send reminders; unreviewed access is removed.
- Review PIM eligible assignments too, not just group members.

Run it: [LAB-GUIDE.md](LAB-GUIDE.md).
