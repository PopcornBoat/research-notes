# Designing a comparison that can answer the question

Imagine a fictional scheduler that gives urgent jobs a head start. The team wants to know whether it works for more customers without delaying ordinary work.

## R004 Vary one assumption at a time

Doubling the number of customers while keeping each customer's submission rate fixed doubles the total load. If wait times rise, either the customer mix or the extra load could explain the result.

| Comparison | Keep fixed | Change | What it tests |
| --- | --- | --- | --- |
| A to B | Total jobs, arrival times, job sizes, workers | Split the jobs across more customer IDs | Sensitivity to customer grouping |
| B to C | Customer count, workers and job mix | Raise the arrival rate per customer | Sensitivity to added load at that customer count |

Run the reference and proposed schedulers in each condition. Compare the two schedulers within each condition before comparing their gaps across conditions. Record arrivals as well as completions. A queue that rejects excess work could make the two loads look identical in the completion log.

If the experiment changes conditions midway through a run, include a control that goes through the same handoff without changing conditions. Check that queue state survives both handoffs. Starting with an empty queue changes the question.

## R005 Count exposure, cost and missing outcomes

Start the table from planned trials and submitted jobs. A completion log alone loses jobs that never started.

| Question | Evidence to retain |
| --- | --- |
| How often was ordinary work interrupted? | Independently classified ordinary jobs, including those never interrupted, plus an interruption flag |
| Did an interruption cause harm? | Verified lost work or delay, a comparison condition and the number of missing measurements |
| Was the target reached within budget? | Every planned trial, resource use, target status, last observation and reason for stopping |

In a fictional pilot, 40 jobs were eligible, 36 had known interruption status and three of those were interrupted. Report 3/36 among known cases with 36/40 coverage. Across all eligible jobs, the rate could range from 3/40 to 7/40. The duration of lost work remains a separate measurement.

Separate setup cost from repeated operating cost. When reporting time to target, account for trials still running at the cutoff and explain crashes separately. A mean over successful trials answers only how long successes took.

## R006 Separate contribution from novelty

Suppose the team reuses a published scheduler, introduces a new comparison under changing demand and finds a limit to its benefits. The comparison and the observed limit can be useful contributions. A claim of priority needs a check against the closest published work.

Complete this record before drafting the abstract.

> We reused [component]. We changed [one ingredient]. The closest comparison is [source and exact location]. It covers [conditions]. Our evidence adds [result and scope]. An alternative explanation is [rival]. We would revise our interpretation if [observation].

If the closest study already covers the comparison, describe what the replication or new setting adds. If the literature review is incomplete, leave priority open.
