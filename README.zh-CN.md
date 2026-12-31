# 研究手记

[English](README.md) · 简体中文

指南和 Skill 以英语版为准。你可以直接用中文提问，要求 Agent 用中文解释检查结果。

我把研究中容易忽略的判断写成短指南。每条都从一个具体问题出发，给出下一步怎么查，以及查完之后能说到哪一步。

## 从一个问题开始

假设你改了任务调度器，发现一批任务跑得更快了。准备把这个结果写进论文前，有三个问题值得分开回答。

| 什么时候 | 问题 | 可以直接拿走的工具 |
| --- | --- | --- |
| 设计实验 | [R001　换一批任务，改进还在吗？](skills/research-review/references/experiments.md) | 一段可填写的验证计划 |
| 采集数据 | [R002　调度器推荐的方案真的执行了吗？](skills/research-review/references/data.md) | 从提议到执行的最小日志表 |
| 写论文 | [R003　平均更快，是否意味着多数任务更快？](skills/research-review/references/writing.md) | 一个能用四个数复算的反例 |

调度场景和数字均为教学示例。三条指南也可以分别用来检查其他实验。

## 怎样判断结果是否可靠

| 什么时候 | 指南 | 可以直接用的检查方法 |
| --- | --- | --- |
| 采集前 | [R004–R006 设计对照](skills/research-review/references/study.md) | 分开负载变化和条件变化，核对缺失数据，界定研究贡献 |
| 比较分数前 | [R007–R009 评估系统](skills/research-review/references/evaluation.md) | 核对实际运行配置，选择配对单位，同时统计恢复和新增失败 |
| 改规则或清理数据前 | [R010–R012 复查记录](skills/research-review/references/audit.md) | 追踪候选在哪一步消失，区分重新计分和行为改变，验证归档能恢复什么 |

## 从实验结果写到论文正文

[empirical-paper-writing](skills/empirical-paper-writing/SKILL.md) 用于英文论文撰写和修改，涵盖[文风、动词和句式](skills/empirical-paper-writing/references/voice.md)、[章节组织与证据链](skills/empirical-paper-writing/references/argument.md)，并提供[从表格写到结果与讨论的完整示例](skills/empirical-paper-writing/references/example.md)。

> 请用 $empirical-paper-writing 对照表格修改这段英文结果。保留证据支持的最强结论，写明例外，把未经检验的解释移到讨论部分。用中文说明影响结论的改动。

## 使用两个 Skill

把 [skills/](skills/) 下需要的目录完整复制到工具的技能目录，保留各自的 `references/` 和 `SKILL.md`。用 [research-review](skills/research-review/SKILL.md) 复核研究设计和数据，用 [empirical-paper-writing](skills/empirical-paper-writing/SKILL.md) 撰写论文。两者可以单独使用。

例如，给助手一小段去除敏感信息的日志，再提出这个请求。

> 请用 $research-review 检查这些日志能否支持“新调度器让大多数任务更快完成”。请用中文指出能算出的指标、缺失的证据，以及下一轮最值得补的字段。
