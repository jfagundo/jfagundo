# What to do with cloud spend you cannot allocate yet

By Joaquin (Jack) Fagundo

An unallocated cloud charge is a decision waiting for an owner. Some charges belong to a single workload, some support several teams, and some need investigation. Separating those cases gives finance and engineering a short list of decisions they can resolve together.

## Start with three categories

1. **Direct spend.** A reliable resource or account mapping identifies the workload owner. Record the mapping and the billing period.
2. **Shared spend.** Several workloads use a common platform. Choose a documented allocation basis, such as measured usage, or an agreed proxy while measurement is unavailable.
3. **Unresolved spend.** Evidence is missing or contradictory. Put the amount in an exception list with a named reviewer and a decision date.

## Work one example

Suppose a shared logging platform costs $12,000 in a billing period. Verified ingestion records attribute 50% to Team A, 30% to Team B, and 20% to an unassigned collector. If ingestion is the agreed allocation basis for this cost pool, record $6,000 for A, $3,600 for B, and $2,400 as unresolved. The total still reconciles to $12,000. Document any flat or retention charges separately if ingestion does not represent their cost drivers.

## Make the exception actionable

For each unresolved charge, record the cost pool, amount, billing period, proposed allocation basis, missing evidence, owner, and decision date. At the next review, correct the mapping or approve a temporary allocation rule with a review date. Keep rule versions so a change in allocation does not look like an unexplained change in consumption.

Track the unresolved amount and the age of open items. Investigate recurring exceptions upstream, where provisioning, ownership records, or usage attribution can be fixed.
