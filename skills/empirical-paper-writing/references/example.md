# Worked edit from measurements to prose

All numbers, methods and labels on this page are fictional. Table 1 exists only within this example.

## Source material

Eight independently sampled workloads were replayed under a fixed schedule and an adaptive schedule with the same initial pool and arrival sequence within each pair. The endpoint was the median wait per workload. The paired difference was the fixed median minus the adaptive median in seconds.

**Table 1.** Seconds saved per workload. Positive values favour the adaptive schedule. Each column represents one matched workload.

| Workload | A | B | C | D | E | F | G | H |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Seconds saved | 7 | 4 | 3 | 2 | 2 | 1 | 0 | −3 |

## Revision

**Overclaim**

> Our adaptive scheduler consistently improves efficiency by learning to avoid contention.

**Results paragraph**

> Across eight matched workloads, the adaptive schedule reduced median waiting time by an average of 2.0 seconds (Table 1). Six workloads improved, one was unchanged and one incurred a three-second increase. The paired 95% t interval for the mean difference ranged from −0.45 to 4.45 seconds. The sample favoured the adaptive schedule, although the interval also admits a small increase in mean waiting time.

**Discussion paragraph**

> One possible explanation is that the adaptive schedule avoided contention. We did not record queue occupancy, so the waiting times alone cannot distinguish that explanation from a change in job ordering. A follow-up comparison could record occupancy and hold job order fixed.

## Editorial audit

The sum is 16 seconds. Dividing by eight gives a mean of 2.0. The sample standard deviation is approximately 2.928. A two-sided paired t interval with seven degrees of freedom uses a half-width of approximately 2.448 seconds. For illustration the calculation assumes independent, approximately normal paired differences. With so few workloads, the complete set of differences is worth displaying.

The result describes an average of workload medians. A pooled median across jobs would require job-level observations. The counts remove the claim of consistency, and the unmeasured mechanism belongs in the discussion. The proposed follow-up would need to preserve a meaningful contrast between the schedules.
