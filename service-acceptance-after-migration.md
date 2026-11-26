# After the Cutover: Prove That Operations Can Run the Service

*By Joaquin (Jack) Fagundo · November 25, 2026*

A successful cutover answers an important question: did the service move? Service acceptance answers a different one: can the receiving team operate it, recover it and support its users under the agreed conditions?

Treating those decisions as interchangeable leaves a gap between project completion and operational responsibility. A dashboard can look healthy while an escalation route is untested, a recovery instruction is inaccessible or a supplier still assumes another team owns the alert.

Agree on acceptance checks before the cutover, then review the evidence when operations assumes responsibility. This guide describes a practical acceptance process; its example is hypothetical.

![Service acceptance workflow from cutover completion through evidence review and an acceptance decision to operating ownership, with unmet criteria returning for corrective work.](service-acceptance-flow.png)

*Acceptance connects technical evidence with an explicit operating decision.*

## 1. Define the acceptance decision before collecting evidence

Name the person authorized to accept the service into operations. That person may need input from application, infrastructure, security, business and supplier leads; an attendee list alone does not establish decision rights.

Describe the scope in operational terms: which service, environments, support hours and dependencies are included? Identify what the acceptance decision will authorize. For example, it might transfer incident coordination to the receiving team while a defined project team remains available during stabilization.

Use the [migration decision brief](https://joaquinfagundo.org/2026/11/25/data-center-migration-decision-brief/) to establish the earlier scope and cutover decisions. Acceptance should then test the operating arrangement that follows them.

## 2. Write checks that another person can evaluate

“Monitoring complete” is an activity label. A stronger check describes a result: a selected test event reaches the intended queue, the receiving team recognizes it, and the agreed response procedure is available.

For each check, record a pass condition, evidence location, reviewer and observation date. Set thresholds from the service’s actual requirements. There is no universal response time, recovery target or observation period that makes every service ready.

Download the [service acceptance checklist](service-acceptance-checklist.csv) and adapt these starting checks in your organization's approved workspace:

| Check | Evidence to collect |
| --- | --- |
| Service ownership | Named operating owner and accepted responsibility boundary |
| Dependency ownership | Confirmed contact and support route for critical dependencies |
| Alert routing | Recorded test event reaching the intended support queue |
| Incident coordination | Walkthrough of triage, escalation and communications roles |
| Support access | Receiving team demonstrates required access using approved controls |
| Recovery readiness | Reviewed recovery procedure and results of an appropriate rehearsal |
| Runbook usability | Operator follows a selected procedure and records missing steps |
| Supplier handoff | Confirmed responsibility and escalation path across supplier boundaries |
| Stabilization exit | Agreed review period, unresolved issues and closure conditions |

These are proposed checks, not statements that any environment has passed them.

## 3. Rehearse the operating handoff

Select a small set of realistic scenarios with the receiving team. Include a routine alert and a case that crosses a team or supplier boundary. Choose any disruptive recovery exercise through the organization’s normal approval process.

Walk through who receives the signal, who investigates, who can authorize a change and who communicates with affected stakeholders. Record where the sequence stops or relies on an undocumented assumption.

A hypothetical example: monitoring detects an unavailable application, but the support team cannot determine which supplier owns the database connection. The alerting check may pass while the dependency-ownership check fails. Keep those results separate so the next action is specific.

## 4. Make exceptions visible in the acceptance decision

Do not turn every unresolved item into a vague promise to “monitor closely.” Record the operational impact, accountable owner, mitigation, due date and acceptance authority for each exception.

Distinguish a service accepted without open conditions from one accepted with explicit conditions. If a critical requirement remains unmet, the decision owner needs a clear proceed, defer or corrective-action choice based on the organization’s risk process.

The checklist uses these fields: `check_id`, `area`, `check_description`, `pass_condition`, `owner`, `reviewer`, `evidence_url`, `status`, `review_date`, `exception`, `next_action` and `due_date`. Leave people, dates and evidence blank until assigned or observed; use `Not assessed` as the starting status.

## 5. Close stabilization with evidence

At the agreed review, revisit the same acceptance checks and exceptions. Confirm that ownership remains clear, procedures reflect what operators actually encountered, and outstanding work has an explicit disposition.

Completion is a recorded operating decision supported by evidence. It should not depend on the migration team remaining available indefinitely or on the absence of complaints during a quiet period.

## Reference guidance

The checklist and decision process above are a practical planning approach. The following official guidance provides related operational principles:

- [AWS Well-Architected: Assess operational readiness](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops05-bp04.html) describes readiness checklists, review before launch and periodic reassessment.
- [Google Cloud: Best practices for validating a migration plan](https://docs.cloud.google.com/architecture/migration-to-google-cloud-best-practices) covers rollback testing, updated operating documents, recovery procedures and monitoring.
- [Microsoft Cloud Adoption Framework: Prepare your organization for the cloud](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/plan/prepare-organization-for-cloud) explains operational responsibilities, primary and backup owners, and partner boundaries.

## About the author

Joaquin Fagundo, also known as Jack Fagundo, is a technology executive and Senior Client Partner at Capgemini. His work focuses on data center transformation, cloud modernization, infrastructure operations and service delivery. Explore his [professional background](https://www.joaquinfagundo.com/).
