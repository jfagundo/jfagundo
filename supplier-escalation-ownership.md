# Who owns the next move in a supplier escalation?

By Joaquin (Jack) Fagundo

A shared incident bridge can still leave the next action unowned. When a service crosses hosting, networking, and application suppliers, put one person in charge of the service outcome and assign each supplier a specific action and checkpoint.

## Assign the outcome and the actions

Suppose a customer-facing application slows down after a connectivity change. The service lead owns coordination and customer updates. The network supplier checks the affected paths, the hosting supplier checks resource saturation, and the application team confirms whether transaction latency improved. These are illustrative roles. Name actual people in the live record.

| Item | Owner | Evidence to return | Escalate when |
| --- | --- | --- | --- |
| Service recovery decision | Service lead | Customer impact and next decision time | Customer impact rises or recovery estimate slips |
| Network path check | Network supplier lead | Time-stamped observations for affected paths | Supplier cannot test within the checkpoint |
| Transaction validation | Application owner | Representative success rate and latency | Infrastructure recovers but transactions still fail |

## Run checkpoints around decisions

At each checkpoint, state what changed, what remains unknown, and who will act next. If a supplier needs help from another team, record the dependency and who will obtain it. Use the agreed escalation path when the checkpoint passes without a result or when decision authority is missing.

## Close on evidence of recovery

Check service behavior against the agreed recovery conditions and confirm who will monitor it afterward. Preserve the evidence, record residual risks, and assign follow-up actions their own owners and due dates. A supplier ticket can close while the service still needs monitoring or a permanent fix.
