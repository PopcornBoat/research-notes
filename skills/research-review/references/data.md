# R002 Did the recommended worker actually run the job?

A scheduler recommends worker A. The queue redirects the job to B because A is at capacity. A log of recommendations alone cannot tell you which worker started the job.

## Work backwards from the metric

Suppose you want the share of recommendations for A that led to a first start on A. Count one scheduling decision per observation. Link retries and duplicate receipts to the original decision.

| Stage | Fields to retain | Question |
| --- | --- | --- |
| Linkage | Run, job, decision and attempt IDs | Do these events belong to the same decision? |
| Recommendation | First choice, candidate scope and rule version | Which worker did the scheduler recommend? |
| Dispatch | Assigned worker and reason for substitution or rejection | Did the queue change the assignment? |
| Execution | Start event ID, worker, start time and terminal status | Who started first? Did the job eventually succeed? |

During a pilot, reconstruct one ordinary decision and one fallback by ID. Asynchronous events can arrive out of order. Check event time and retry sequence. When a start event is missing, look for evidence of cancellation before classifying the outcome as unknown.

## Try ten fictional decisions

All ten decisions recommended A. Six jobs definitely started on A first, two started on B first and two lack receipts.

- **Coverage** is 8/10, or 80%.
- **Among known outcomes**, the first start was on A in 6/8 cases, or 75%.
- **Across all ten decisions**, the share lies between 60% and 80%. The lower bound assigns neither unknown start to A. The upper bound assigns both to A.

Report coverage alongside the rate. If fallback events lose receipts more often, the known subset may overstate how frequently A started first. Comparing completion times still requires timing evidence.

Continue to [R003 on writing an accurate claim](writing.md).
