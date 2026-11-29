# Just in Time Access and Access Reviews with Microsoft Entra

> **Loom walkthrough (8 min):** _link coming soon_

**Lab 9 of the Lakeview Health identity series.**

**The problem:** at Lakeview Health, developers had standing Contributor access to Azure, and nobody checked whether group members still needed their access. A stolen developer account would mean instant admin rights, and leavers kept access until someone noticed.

**What I built:** developers are now only *eligible* for Contributor. They activate it for one hour with MFA and a reason, it expires on its own, and every activation is logged. A group access review makes a reviewer vouch for each member, and anyone denied is removed automatically.

**Outcome:** no standing write access in dev, a full audit trail of every elevation, and a review that removed a user with no business need, with exported evidence an auditor can use.

| | |
| --- | --- |
| **Tools** | Microsoft Entra ID P2, Privileged Identity Management (Azure resources), Access Reviews, My Access portal, Azure RBAC |
| **Skills** | Just in time access, least privilege, MFA on elevation, audit evidence, access certification (SOX / SOC 2 style), troubleshooting |
| **Time** | About 1 hour hands on, plus waiting for the review to apply |

---

## Architecture

```mermaid
flowchart LR
    J["Jordan Lee<br/>Junior Developer"]
    R["Reviewer"]
    subgraph Entra["Microsoft Entra ID P2"]
        direction TB
        PIM["PIM<br/>eligible Contributor<br/>1 hr, MFA, reason"]
        LOG["Resource audit"]
        AR["Access review"]
        G["Lakeview-Developers<br/>group"]
    end
    subgraph Azure["Azure subscription"]
        direction TB
        DEV["rg-lakeview-dev"]
        PROD["rg-lakeview-prod"]
    end
    J -- "1. activate" --> PIM
    PIM -- "2. Contributor for 1 hour" --> DEV
    PIM -- "3. logged" --> LOG
    J -. "Reader, standing" .-> PROD
    R -- "4. approve or deny" --> AR
    AR -- "5. remove denied users" --> G
```

**Access model for Jordan**

| Where | Role | Type | Why |
| --- | --- | --- | --- |
| `rg-lakeview-prod` | Reader | Active, permanent | Looking at prod helps debugging and can't break anything (from [Lab 8](https://github.com/jasonroland-tech/azure-rbac-policy-lab)) |
| `rg-lakeview-dev` | Contributor | **Eligible**, activate for 1 hour | Can create and delete resources, so it should never be standing access |

---

## Prerequisites

| Need | Details |
| --- | --- |
| License | **Microsoft Entra ID P2** for every user who activates a role (Jordan) and for reviewers. The 30 day trial works; assign licenses in the Microsoft 365 admin center |
| Role | Owner or User Access Administrator on the subscription, and Privileged Role Administrator |
| Resource groups | `rg-lakeview-dev` and `rg-lakeview-prod` from [Lab 8](https://github.com/jasonroland-tech/azure-rbac-policy-lab) |
| Group | `Lakeview-Developers`, with Jordan and at least one person to deny |
| Test user MFA | Jordan needs an authenticator app, since activation requires MFA |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| Groups | `<Company>-<Team>` | `Lakeview-Developers` |
| Access reviews | `<Quarter> <group> review` | `Q4 Lakeview-Developers review` |
| Justifications | Ticket or task plus reason | `Deploy test VM for ticket 123` |

---

## How it works

### 1. Make Jordan eligible, not active
In PIM > Azure resources > `rg-lakeview-dev`, Jordan is **eligible** for Contributor for 30 days. Until he activates it, he has no write access at all.

<img src="screenshots/01-jordan-eligible-contributor.png" width="850" alt="Jordan eligible for Contributor on rg-lakeview-dev, ending in 30 days">

### 2. Set the rules for elevating
Activation lasts at most **1 hour**, requires **Azure MFA** and a **justification**. Permanent eligible and permanent active assignments are **not allowed**, so every grant expires and gets revisited.

```text
Role:              Contributor
Scope:             rg-lakeview-dev
Assignment:        Eligible, ends in 30 days
Max activation:    1 hour
On activation:     Azure MFA + justification
Permanent:         not allowed (eligible or active)
```

<img src="screenshots/02-contributor-activation-rules.png" width="850" alt="Contributor role settings: 1 hour, MFA, justification required, no permanent assignments">

### 3. Jordan activates for one hour
From My roles, Jordan activates Contributor with the reason *"Deploy test app for ticket CHG-1042"* and approves MFA. His Contributor role on dev now shows an end time, while his Reader role on prod stays standing.

<img src="screenshots/03-jordan-contributor-activated.png" width="850" alt="Jordan's active assignments: Contributor on dev activated with an end time, Reader on prod permanent">

### 4. Prove the access works, and only while elevated
After refreshing his session, Jordan can add a tag on `rg-lakeview-dev`. The same write was **denied** on prod in Lab 8, where he's only a Reader.

<img src="screenshots/03b-jordan-tag-saved-on-dev.png" width="850" alt="Tag owner: jordan saved on rg-lakeview-dev">

### 5. Every elevation is on record
The PIM resource audit shows **who** elevated, **which role**, **where**, **when** and **why**. This is what an auditor or incident responder asks for. Export: [`evidence/pim-resource-audit-redacted.csv`](evidence/pim-resource-audit-redacted.csv).

<img src="screenshots/04-pim-audit-justification.png" width="850" alt="PIM resource audit with Jordan's activation and his justification">

### 6. Review who still needs access
A one time access review of `Lakeview-Developers` (Jordan and Marco Mills) with **auto apply** on and **remove access if reviewers don't respond**. Microsoft emailed the reviewer automatically.

<img src="screenshots/05-access-review-created.png" width="850" alt="Access review overview: Lakeview-Developers, 2 users, active">

### 7. Decide, with reasons
Jordan **approved** (active developer). Marco **denied** (not a developer, no business need). Both decisions matched Microsoft's recommendation based on sign in activity. Export: [`evidence/access-review-results-redacted.csv`](evidence/access-review-results-redacted.csv).

<img src="screenshots/06-review-decisions.png" width="850" alt="Review decisions: Jordan approved, Marco denied with reason">

### 8. The denial is enforced automatically
The review reached **Result applied**, and Marco was removed from the group without anyone touching it by hand.

<img src="screenshots/07b-review-result-applied.png" width="850" alt="Review status: Result applied, 1 approved, 1 denied">

<img src="screenshots/07-marco-removed-by-review.png" width="850" alt="Lakeview-Developers members: only Jordan Lee remains">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Eligible assignment | Contributor on dev, eligible, expires in 30 days | ✅ |
| Activation rules | 1 hour, MFA, justification, no permanent assignments | ✅ |
| Activation | Needs MFA and a reason; ends after 1 hour | ✅ |
| Write access only while elevated | Tag saved on dev; same write denied on prod in Lab 8 | ✅ |
| Audit trail | Who, what, where, when and why recorded and exported | ✅ |
| Access review | Reviewer notified, decisions recorded with reasons | ✅ |
| Auto apply | Denied user removed from the group | ✅ |

---

## Verification checklist

- [x] Jordan is eligible, not active, for Contributor on `rg-lakeview-dev`
- [x] Activation rules: 1 hour, MFA, justification, no permanent assignments
- [x] Jordan activated and could write on dev, the same write denied on prod
- [x] Activation recorded in the PIM resource audit
- [x] Access review created for `Lakeview-Developers` with auto apply
- [x] Jordan approved and Marco Mills denied, both with reasons
- [x] Denied user removed automatically (Result applied)

---

## Troubleshooting and lessons learned

**"You don't have access" right after activating.** The portal session was created before the role existed, so it still carried Jordan's old permissions. The error itself says *"If access was recently granted, please refresh your credentials."* Signing out and back in fixed it. The audit also shows a second activation attempt that failed because the role was already active.

<img src="screenshots/03a-session-not-refreshed.png" width="700" alt="You don't have access error before the session was refreshed">

- **Licensing is per user, and it moved.** Jordan needed his own P2 license to activate. License assignment now happens in the Microsoft 365 admin center, and Entra's license page is read only.
- **PIM has three separate areas.** Microsoft Entra roles (directory admins), Groups, and Azure resources. Resource group roles live under Azure resources.
- **Auto apply can be slow.** Microsoft says minutes. In this trial tenant, the review sat at *Applying* for several hours before reaching *Result applied*. In production I'd monitor it and enforce a denial by hand if it stalled, so access doesn't stay open.

---

## Cleanup

1. PIM > Azure resources > `rg-lakeview-dev` > **Assignments** > remove Jordan's eligible assignment (it also expires on its own in 30 days).
2. Identity Governance > **Access reviews** > delete the review once the results are exported.
3. Remove the P2 licenses from users in the Microsoft 365 admin center.
4. **Turn off billing for the P2 trial before day 25**, so it doesn't convert to a paid subscription.

## What I'd do in production

- **Require approval** from a second admin for high impact roles (Owner, User Access Administrator, Global Administrator). It was off here only because a solo lab has no second approver.
- **Quarterly recurring reviews** with reminders, and remove access when reviewers don't respond.
- **Review PIM eligible assignments too**, not just group members, so eligibility doesn't become the new standing access.
- **Send PIM alerts** for activations outside business hours to the security team.
- **Require a ticket number** on activation and link it to the change management system.

---

## Repo contents

| Path | What's there |
| --- | --- |
| [`LAB-GUIDE.md`](LAB-GUIDE.md) | Step by step instructions to rebuild this lab |
| [`screenshots/`](screenshots) | Redacted evidence for every step |
| [`evidence/`](evidence) | Redacted exports of the PIM audit and the access review results |

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | **entra-pim-access-reviews-lab** (this repo) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All tenant names, emails and object IDs are redacted. Lakeview Health is a fictional organization.
