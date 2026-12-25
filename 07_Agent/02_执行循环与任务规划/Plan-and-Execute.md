# Plan-and-Execute

Plan-and-Execute（规划与执行）是一类先生成多步计划，再由执行器完成各个步骤的 Agent 架构；执行结果可以送回规划器，决定继续、修订计划或结束。[参考：LangChain — Plan-and-Execute Agents](https://www.langchain.com/blog/planning-agents)

**先决定这趟任务怎么走，再让执行器走好当前这一步。**

## 规划与执行怎样交接

<p align="center">
  <a href="imgs/plan-execute.webp"><img src="imgs/plan-execute.webp" alt="规划器产出待执行计划，执行器完成当前步骤，将已完成步骤与结果送回规划器，必要时重新规划或交付" width="680" /></a>
</p>

<p align="center"><sub>图 1：规划器安排步骤，执行器推进当前任务，实际结果反馈后再决定是否修订计划。</sub></p>

例如“查资料 → 写报告 → 核对引用”：规划器安排总体步骤；执行器处理当前步骤里的搜索、阅读或写入。执行器内部仍可以使用 ReAct 式循环。

规划器与执行器是职责划分，可以使用同一个模型、不同模型或代码实现；不要求它们是两个独立 Agent。

## 与 ReAct 怎么选

| 关注点 | ReAct 式交替决策 | Plan-and-Execute |
| --- | --- | --- |
| 主要安排 | 根据最新观测选择接下来的行动 | 显式安排多步计划，再推进当前步骤 |
| 更适合 | 探索性强、下一步依赖反馈 | 子目标较清楚、需要保持整体方向 |
| 容易遇到的问题 | 局部反复，遗漏整体目标 | 计划依赖错误或环境变化后仍照旧执行 |

两者可以组合，也没有哪一种必然更省钱。减少规划器调用可能节省开销，生成计划、执行与反复重规划也都有成本。

## 别把两个名字混为一谈

Plan-and-Solve 是先计划再求解的提示方法；Plan-and-Execute 是把计划与外部任务执行分开的架构。前者提供了相关思路，但不等于已经实现工具调用、状态记录与失败恢复。

## 参考文献

1. LangChain：[Plan-and-Execute Agents](https://www.langchain.com/blog/planning-agents)，2024。规划器、执行器及结果驱动的重规划架构说明。
2. Wang 等：[Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)，2023。先计划再求解的相关原始研究，关注大模型推理任务。

## 关联阅读

- 理解执行器内部的交替决策：[ReAct](ReAct.md)。
- 看执行反馈怎样修订剩余步骤：[重新规划](重新规划.md)。

[返回执行循环与任务规划](README.md)
