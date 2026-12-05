# What evidence should a change board see before cutover?

By Joaquin (Jack) Fagundo

A readiness dashboard can say green while the decision-maker still lacks evidence. Before a change window, give reviewers a record that lets them tell which conditions passed, who checked them, and what would change the decision.

## Tie each condition to an observable result

Write the condition before the rehearsal. “Rollback ready” leaves room for interpretation. “The operations lead can restore the prior routing configuration and verify traffic on the original path within the agreed rollback window” gives reviewers something to check. Record when the rehearsal happened and whether the configuration still matches what was tested.

## Keep missing evidence visible

| Condition | Evidence | Review owner | Decision impact |
| --- | --- | --- | --- |
| Restore the prior route inside the rollback window | Timed rehearsal log and traffic verification | Operations lead | Hold if the restore path is unproven |
| Confirm monitoring covers the migrated service | Alert reaches the on-call owner and is acknowledged | Monitoring owner | Hold unless an approved temporary control is in place |
| Confirm downstream processing | Representative transaction reaches the downstream queue | Application owner | Hold if the path is untested |

The entries above are illustrative. Use links to evidence in your internal record and keep customer data, credentials, and topology out of public copies.

## Use the last safe decision time

Calculate when rollback must begin using the tested rollback duration and a buffer for validation. At that checkpoint, the named decision-maker records proceed, hold, or rollback and the evidence behind it. An exception needs a named approver, a compensating control, and an expiry.

After cutover, use a separate [service acceptance review](service-acceptance-after-migration.md) to confirm that operations can run the service.
