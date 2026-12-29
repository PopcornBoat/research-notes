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

## 交给 Agent 复核

支持 Agent Skills 的工具可以加载 [research-review](skills/research-review/SKILL.md)。把整个 `skills/research-review` 目录放进工具的技能目录，保留其中的 `references`。也可以直接把上面的单篇指南交给助手。

例如，给助手一小段去除敏感信息的日志，再提出这个请求。

> 请用 $research-review 检查这些日志能否支持“新调度器让大多数任务更快完成”。请用中文指出能算出的指标、缺失的证据，以及下一轮最值得补的字段。
