# Storybook Finance | Just-in-Time Group Access with Microsoft Entra PIM
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat-square)
![PIM for Groups](https://img.shields.io/badge/PIM%20for%20Groups-512BD4?style=flat-square)
![Just-in-Time Access](https://img.shields.io/badge/Just--in--Time%20Access-00695C?style=flat-square)
![Least Privilege](https://img.shields.io/badge/Least%20Privilege-2E7D32?style=flat-square)
![Approval Workflow](https://img.shields.io/badge/Approval%20Workflow-8E44AD?style=flat-square)
![Manual Membership Removal](https://img.shields.io/badge/Manual%20Membership%20Removal-B45309?style=flat-square)

## The story

It’s month-end close at Storybook Finance. Tiana, a finance analyst, needs
temporary membership in the **Storybook Finance Close Operators** group
to validate close exceptions. Once the work is done, her membership
should end.

I used **Microsoft Entra Privileged Identity Management (PIM) for Groups**
to simulate the workflow. Tiana submitted the request with a business
justification, a separate supervisor account approved it, and I manually
removed her active membership to close out the test.

## What I tested

| Test | Result | Screenshot |
|---|---|---|
| Eligible membership | Tiana was eligible to request activation as a group member. | [Eligible assignment](screenshots/03-eligible-assignment.png) |
| Approval required | Tiana submitted a business justification for lab ticket `SB-FIN-104`. The request showed **Pending approval**. | [Pending request](screenshots/04-pending-approval.png) |
| Supervisor approval | I used a separate account designated as the approver to approve Tiana’s request. | |
| Active membership | Tiana’s membership was activated after approval. | [Active membership](screenshots:05-active-membership.png) |
| Manual removal | I manually removed Tiana’s active group membership. | [Membership after removal](screenshots:06-membership-removed.png) |

## What I learned

Eligible membership gives a user the ability to request activation.
Active membership is the state that grants group membership. Keeping
those states separate lets the finance team make access available when
needed while requiring a business reason and a supervisor’s decision.

I also practiced troubleshooting the approval workflow. The supervisor’s
queue was initially empty, so I checked Tiana’s **My requests** view to
confirm her request was pending, then checked the approver configured
on the group’s **Member** policy.

## Lab scope

The Finance Close Operators group represents a privileged entitlement.
This lab tested the group membership workflow using Microsoft Entra PIM.
The final test covered manual removal. Automatic expiration and
downstream application access were outside the test scope.
