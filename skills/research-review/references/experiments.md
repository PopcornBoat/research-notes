# R001 Will the improvement hold on a fresh workload?

One unusually slow job led you to change a scheduling rule. The job now finishes much sooner in a replay. That result gives you a reason to investigate. To learn whether other jobs benefit, test the change on workloads that played no part in tuning it.

## Set the split and the decision criteria

1. **Identify the discovery sample.** Include every example that influenced the rule. Looking at an outcome to choose a rule counts as selection, even if you never trained a model on that example.
2. **Split at the level of the claim.** If you want to generalize to new workloads, group by workload. Two slices of the same batch may share queue state and cached data.
3. **Choose the comparison unit.** A scheduling decision can affect later jobs. In that case, replay the same complete batch under both policies and pair results by batch. Record arrival order, initial state and resource budget.
4. **Define success before inspecting confirmation results.** Choose the primary metric and decide which regressions would rule out the change. For example, a team targeting mean completion time might set a limit on tail latency.

## Validation plan

> I observed [finding] in [discovery sample]. I will freeze [version] and compare it with [baseline] on [independent sample], pairing by [unit]. My primary metric is [measure and direction]. If [insufficient improvement or unacceptable regression] occurs, I will narrow or withdraw [claim].

If the confirmation results inspire another change, document how they influenced it and reserve fresh material for the next confirmation. When only old samples are available, report the analysis as exploratory.

Continue to [R002 on tracing execution](data.md).
