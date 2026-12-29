# R003 Does a better average mean most jobs ran faster?

In this fictional example, four independent test jobs each run once on the old scheduler and once on the new one. Subtract the new time from the old time. Positive savings mean the new scheduler was faster.

| Job | Old time (s) | New time (s) | Time saved (s) |
| --- | ---: | ---: | ---: |
| A | 20 | 11 | +9 |
| B | 12 | 13 | −1 |
| C | 8 | 9 | −1 |
| D | 10 | 11 | −1 |

The four jobs saved six seconds in total, an average of 1.5 seconds per job. Only A ran faster. The average measures the size of the change across jobs. The win rate counts how often the change helped.

## A claim the data support

> Across four paired jobs, the new scheduler reduced completion time by an average of 1.5 seconds. Job A finished nine seconds sooner. Each of the other three jobs took one second longer.

If your objective is to reduce the sum of job times, the total savings matter. If your objective is to improve the experience for most jobs, report that three slowed down. These four observations alone cannot predict performance on fresh workloads.

## Before writing the abstract

- Replace “better” with a metric, comparator, direction, sample unit and denominator.
- Give the number of valid pairs for each observation window. If long jobs are truncated, check whether the metric changed, the included sample changed, or both.
- Distinguish the prespecified primary metric from patterns noticed after examining the data. For claims about new workloads, revisit the [R001 validation plan](experiments.md).
