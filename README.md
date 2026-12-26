# Who still has access after a role change?

**Karl Davis, MBA · Identity and access management design · December 2026**

I designed an access lifecycle for TechCorp, a fictional enterprise with more than 150,000 employees across over 100 countries. This portfolio adaptation of my TCS Forage training project presents a proposed design. I did not deploy it in a live tenant.

## A transfer that could break independent review

Suppose a developer becomes a release manager for the same product. Adding approval rights while leaving write access in place could let the same person change and approve a build. My design checks the old permissions before activating the new role.

| Role | Allow within assigned scope | Keep separate |
| --- | --- | --- |
| Software developer | Edit source and run development tests | Production secrets and approval of own releases |
| Release manager | Approve a reviewed build | Editing the submitted build or skipping review |
| Data analyst | Query business-unit reporting views | Source updates and restricted exports |

## From HR event to evidence

1. Match the approved HR event to a unique employee ID, manager, job code, unit and effective time. Return ambiguous records to HR before granting access.
2. The identity governance platform compares current grants with the approved role. Remove obsolete access and flag conflicts for review.
3. Update directory groups and connected applications through SCIM or supported integrations. Assign a tracked task for a disconnected application.
4. Read back effective permissions in the application, including local accounts. Reconcile daily and escalate failed removals immediately.

Single sign-on centralizes authentication. Each application still needs its own authorization checks. The design calls for MFA at sign-in, phishing-resistant verification for sensitive resources and time-limited privileged access.

[Walk through the implementation plan](implementation.md) · [Review the acceptance tests](access-tests.csv) · [Portfolio](https://github.com/kdavis46)
