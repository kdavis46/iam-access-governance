# Rolling out lifecycle controls

The pilot starts with one product team, its source repository, its release system and a reporting application. These are proposed gates for the training scenario.

| Stage | Owner and work | Evidence required to proceed |
| --- | --- | --- |
| Baseline | HR and application owners match identities and document exceptions | Signed role matrix and unresolved identity list |
| Pilot | IAM team tests role mappings, sign-in and application connectors | Before and after entitlement exports for test identities |
| Acceptance | Managers and security test both allowed and denied actions | [Test records](access-tests.csv) with actual results, dates and reviewers added |
| Rollout | Support trains managers and migrates one group at a time | Support runbook, assigned tickets and reconciled permissions |
| Review | Business owners recheck access and remove stale exceptions | Dated access decisions and verified revocation evidence |

## Handling a failed transfer

If the repository still permits writes, hold release approval. Assign the application owner a removal ticket, preserve the event ID and verify rights directly in the repository. Replaying a failed event must not create a second identity. If a connector maps the wrong group, pause new grants, revert the mapping and reconcile affected accounts against the last approved state. Keep leaver revocations active.

## Measures for the review meeting

- **Removal delay** runs from the HR effective time to verified removal in the last application. Report open removals separately so unresolved work cannot disappear from the average.
- **Review completion** divides decisions recorded by decisions due. A decision to revoke still needs its own closure evidence.
- **Residual access** counts former employees with any remaining permission, including local logins. Assign an owner and escalate each finding.

No measured results are claimed. These checks define how the proposal would be evaluated.
