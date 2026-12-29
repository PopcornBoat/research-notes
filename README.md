# Research Notes

English · [简体中文](README.zh-CN.md)

I keep short guides to decisions that are easy to overlook in research. Each guide starts with a question, shows how to check it and explains what the evidence supports.

## Follow one claim from experiment to paper

Imagine you changed a job scheduler and saw one batch finish sooner. Before writing that the new scheduler makes most jobs faster, work through three questions.

| Stage | Question | Practical tool |
| --- | --- | --- |
| Experiment design | [R001 Will the improvement hold on a fresh workload?](skills/research-review/references/experiments.md) | A fill-in validation plan |
| Data collection | [R002 Did the recommended worker actually run the job?](skills/research-review/references/data.md) | A minimal decision log and a coverage check |
| Manuscript writing | [R003 Does a better average mean most jobs ran faster?](skills/research-review/references/writing.md) | A four-job counterexample you can verify by hand |

The scheduling scenario and all measurements are fictional teaching examples. Each guide also works on its own.

## Check a study before trusting its results

| When to check | Guide | What to take away |
| --- | --- | --- |
| Before collecting data | [R004–R006 Design the comparison](skills/research-review/references/study.md) | A control for workload changes, a way to count missing outcomes and a contribution statement |
| Before comparing scores | [R007–R009 Evaluate the systems](skills/research-review/references/evaluation.md) | A configuration check, a choice of pairing unit and a table of recovered and new failures |
| Before changing a rule or retiring a run | [R010–R012 Audit the record](skills/research-review/references/audit.md) | A way to find missing options, interpret a scoring change and test archive recovery |

## Review with an agent

For tools that support Agent Skills, place the complete [research-review](skills/research-review/SKILL.md) directory from `skills/` in your tool’s skills directory. Keep its `references/` folder alongside `SKILL.md`. You can also give an assistant an individual guide.

Try the following prompt with a short, sanitized log sample.

> Use $research-review to check whether these logs support the claim that the new scheduler makes most jobs faster. Which metrics can we calculate, what evidence is missing, and which fields should we collect next?

The guides and skill are maintained in English. Ask questions in your preferred language.
