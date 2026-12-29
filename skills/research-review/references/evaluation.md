# Comparing two systems fairly

The examples below use a fictional job scheduler. Ask three questions before drawing a conclusion from a table of scores.

## R007 What actually earned the score?

Two workers can load identical model weights and make different decisions. One always picks the highest-ranked queue. The other samples a queue from the predicted distribution. A fallback can then redirect either choice.

Compare the run manifests side by side. Include the runtime version, input mapping, model, filters, selection rule, tie handling, fallback, random streams and stop conditions. Inspect one ordinary decision and one fallback using [R002](data.md). Verify that the intended change reached execution.

If several components differ, name both complete configurations in the result. To attribute the difference to one component, repeat the comparison while holding the others fixed. Label any evaluation rule selected after inspecting results as exploratory.

## R008 Which records can be paired?

Find the point where the system resets. Ask what randomness the two runs share after that point.

| Design | Pairing check | Unit for the stated question |
| --- | --- | --- |
| One random stream continues across successive batches | A retry can consume a draw and shift later batches. Check where the stream restarts. | Pair complete streams by starting seed when comparing stream totals. |
| Every workload starts from a saved state | Verify the initial state, workload ID and complete set of variants. | Keep all repeats together when estimating variation across new workloads. |
| Several independently trained models run the same workloads | Retain both training-run and workload IDs. | To estimate training variability, compare independent training runs. Account for shared workloads when generalizing over both. |

A pilot with 12 workloads and four repeats per scheduler gives 48 rows per scheduler. For a claim about fresh workloads, keep each workload's eight rows together. Report how many blocks were complete and why any were missing. Identical starts still allow the two systems to diverge after a decision.

## R009 Did the fix introduce new failures?

Define a failure and a time window before inspecting results. Suppose the target is missing a deadline. Here are 50 fictional matched jobs with known outcomes under both schedulers.

| Baseline | New scheduler missed | New scheduler met |
| --- | ---: | ---: |
| Missed | 3 | 7 |
| Met | 5 | 35 |

Seven jobs recovered, five newly missed, three still missed and 35 met the deadline in both runs. The miss rate fell from 10/50 to 8/50, a decrease of four percentage points. Looking only at the original ten misses would hide all five new misses.

Reconcile both margins with the original totals. List missing pairs separately. Inspect how late the missed jobs were. If the question changes to “Did any job in a batch miss?”, rebuild the table by batch.
