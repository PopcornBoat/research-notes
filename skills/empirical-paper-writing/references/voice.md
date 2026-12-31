# Voice, sentence patterns and word choice

Aim for a technical conversation about one research decision. The reader should be able to name the object, comparison and limit after one pass. The following examples are fictional.

## Assign the subject a job

| What the sentence does | Subject and verb | Example |
| --- | --- | --- |
| Own a design decision | We selected, held fixed, varied, excluded | We held the arrival sequence fixed and varied the queue limit. |
| Describe a repeatable operation | A named component acts | The scheduler checks capacity before assigning a worker. |
| Keep attention on a measured object | A passive construction with a precise condition | Each workload was replayed once under each rule. |
| State a result | A measured quantity changed | Median waiting time fell by two seconds on the smaller jobs. |
| Interpret a pattern | A specific observation supports or limits an explanation | The rise in retries is consistent with queue contention. |

Use the author's established person. A sole author may use “I” where appropriate. Do not invent collaborators. Use present tense for a definition, an algorithm as specified, or what a figure shows. Use past tense for a completed run and its observed outcomes.

## Build a paragraph by carrying one noun forward

Start with a condition inherited from earlier work. Show why it matters. Replace one broad noun with the actual operation, then name the measurement that follows.

> The earlier scheduler assumed a fixed worker pool. That assumption makes a cached capacity estimate valid for the entire batch. When workers leave mid-batch, the estimate can become stale. We therefore measured how often a job was assigned to a worker that had already left.

“That assumption” points to a single condition. “We therefore measured” pays off the reason just given. If several antecedents compete, repeat the technical noun. Keep names for the same policy, unit and outcome stable across prose and figures.

## Choose a construction for the relation

- **Narrow a general claim.** “Specifically” should introduce the implementation, quantity or restriction that was missing. If the next sentence only restates the first, delete the restatement.
- **State a comparison.** Use “relative to” for a named reference. Use “in terms of” to delimit an ambiguous criterion. When the metric can be the subject, prefer “Median latency fell” over “Performance improved in terms of median latency”.
- **Place two matched clauses side by side.** “The rule reduced waiting time for short jobs, whereas long jobs waited longer.” Keep the metric and reference fixed. When the units or denominators differ, split the sentence.
- **Expose a condition.** Begin with “Under”, “For” or “When” if moving that qualification to the end could mislead a reader. Use “however” only when the preceding result creates a real expectation.
- **Make one inference at a time.** Replace a chain of “which”, “thus” and “therefore” with a measured fact followed by the assumption connecting it to the interpretation.

## Edit verbs to match the evidence

| Available support | Useful language | Check before strengthening |
| --- | --- | --- |
| A design intention | aims to, was designed to | Was the intended effect measured? |
| A directly measured contrast | increased, decreased, exceeded, tied | Which comparator, population, unit and direction? |
| A derived estimate | we estimated, the paired difference was | Can a reader reproduce the arithmetic and uncertainty? |
| A plausible mechanism | may reflect, is consistent with | Would another explanation predict the same observation? |
| An isolated intervention | changing X reduced Y under Z | What else changed, and how was the contrast assigned? |

Reserve “significant” for an identified statistical analysis. State the size of a practically important effect. “Equivalent” needs a justified margin and evidence for equivalence. Replace “robust” with the tested perturbation and outcome. Replace “understands” with observed choices. Avoid stock openings and repeated intensifiers. These are choices, not phrase quotas.
