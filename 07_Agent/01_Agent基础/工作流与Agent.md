# 工作流与 Agent

工作流（Workflow）按预设的代码路径组织模型与工具；Agent 由模型根据中间结果动态选择部分后续步骤。[参考：Anthropic 的架构划分](https://www.anthropic.com/research/building-effective-agents)

**工作流先把路线画好；Agent 执行时根据结果决定部分路线。**

## 同样是“查资料写摘要”

工作流可以规定：检索资料 → 生成摘要 → 校验格式；校验失败就重新生成，达到次数上限则转人工。它有模型、有工具、也有循环，路径仍由程序事先编排。

Agent 搜索后发现两篇资料相互矛盾，可以决定追查原始出处；发现问题含糊，可以先询问用户；证据足够时再整理摘要。开发者仍会限定可用工具、权限和停止条件。

<p align="center">
  <a href="imgs/workflow.webp"><img src="imgs/workflow.webp" alt="同一个资料摘要任务，工作流按预设检索和核验路径执行，Agent 根据证据冲突、问题歧义等情况选择下一步" width="680" /></a>
</p>

<p align="center"><sub>图 1：工作流主要沿预设路径推进，Agent 根据当前证据动态选择下一步。</sub></p>

**区别不在于有没有分支，而在于下一步主要由预设流程还是模型动态选择。**

## 怎样选择

| 任务特点 | 可优先考虑 |
| --- | --- |
| 步骤稳定、输入输出明确、分支能列清 | 工作流 |
| 后续步骤依赖尚未获得的信息 | Agent |
| 整体步骤固定，局部需要灵活调查 | 工作流中嵌入 Agent |

例如审核流程可以固定为“收集证据 → 人工审核 → 归档”，其中收集证据由 Agent 完成。选择哪种形式，应看任务的可预测性、检查方式与成本。

## 参考文献

1. Anthropic：[Building effective agents](https://www.anthropic.com/research/building-effective-agents)，2024。直接说明预设工作流与模型动态选择路径的架构区别，并介绍组合方式。
2. OpenAI：[Agents SDK — Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)。对照由模型决策与由代码编排两种方式，理解可预测性与灵活性的取舍。

## 关联阅读

- 理解执行中的反馈过程：[Agent Loop](../02_执行循环与任务规划/Agent%20Loop.md)。
- 明确哪些选择交给系统：[自主性](自主性.md)。

[返回 Agent 基础](README.md)
