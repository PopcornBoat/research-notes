# Auditing a decision before the records disappear

These fictional examples follow a job scheduler from candidate generation to an archived result.

## R010 Could the selector choose the missing option?

Worker C is idle, yet the scheduler rarely uses it. Before tuning the selector, trace a job that could plausibly use C.

1. Resolve C's displayed name against the worker ID and the mapping version from that run. Check a neighbouring ID for a possible label swap.
2. Find the first stage where C disappears. Was it eligible, generated, retained on the shortlist, selected and finally assigned? Reconstruct the last stages with [R002](data.md).
3. If only the first two candidates were logged, mark C's rank unknown. If the selector could only choose those two, changing their probabilities cannot select C.

Proving that C could have handled a job does not establish that using C would have improved completion time. That question needs a separate comparison.

## R011 Did we change the score or the system?

Assume a lower cost is better. Each retry adds two cost units to elapsed time.

| Scheduler | Elapsed time | Retries | Cost with penalty | Cost without penalty |
| --- | ---: | ---: | ---: | ---: |
| A | 8 | 2 | 12 | 8 |
| B | 10 | 0 | 10 | 10 |

On these fixed histories, B has lower cost with the penalty and A has lower cost without it. Removing the penalty from the spreadsheet cannot tell us how either scheduler would change its choices if trained under a different objective.

Rebuild the original score from logged components first. If two exclusions can cover the same event, use unique event IDs to calculate their union or report the exclusions separately. Keep the original score visible. A new operating rule calls for a behavioural comparison. A new learning objective calls for a training comparison.

## R012 What will still be possible after cleanup?

Before discarding records, try answering the next research question from a separate copy of the proposed archive. Disable access to the original working directory for the test.

| Intended use | Recovery test |
| --- | --- |
| Recalculate a statistic | Rebuild the paired table from saved keys, outcomes and exclusion reasons. |
| Inspect a disputed decision | Recover the input, candidate list and ordered execution events for one job. |
| Repeat inference | Load the model, mappings, runtime, configuration and random state. Compare the starting state and decision sequence. |
| Continue training | Restore the optimizer, schedule, model, data position and random state. Check the next update against a reference. |

Record pass, fail or untested for each required use. A file hash verifies a byte-identical copy. A regenerated log can have different timestamps, so also compare the fields that define the result. Preserve the original material if a required check fails.
