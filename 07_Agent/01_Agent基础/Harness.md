# Harness

Agent Harness 是围绕模型组织上下文、工具、状态和执行控制的支撑系统。不同项目的职责范围可能不同。[参考：Anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

让模型“修复一个报错”，它可能先提出读文件，再运行检查，根据结果修改代码。如果中途换了会话，谁把进度交给它？如果工具失败，谁把错误带回来？

**Harness 把一次次模型调用接起来，组织成能够持续推进的工作。**

## 它怎样把任务接下去

<p align="center">
  <a href="imgs/harness.webp"><img src="imgs/harness.webp" alt="Harness 在两次模型调用之间执行工具、记录进度、补充上下文，并在需要时暂停或恢复" width="680" /></a>
</p>

<p align="center"><sub>图 1：Harness 在模型调用之间执行工具、组织上下文，并记录可恢复的进度。</sub></p>

模型根据当前输入提出下一步；Harness 执行工具，把结果与相关资料组织成下一次输入。需要跨会话继续时，还要保存并恢复进度，而非指望模型自动记住过去。

| 工作发生到哪里 | Harness 提供什么支撑 |
| --- | --- |
| 准备读文件 | 提供工具、相关上下文和操作范围 |
| 检查返回报错 | 把错误信息交回模型，供它决定下一步 |
| 需要接着做 | 保存进度，在后续调用或新会话中恢复 |
| 遇到权限或预算限制 | 暂停执行、结束任务或请求人工处理 |

## Harness、Runtime 与框架是什么关系

Runtime（运行时）侧重调度、状态和执行；框架提供搭建系统的组件；Harness 强调围绕模型组织起来的整套任务支撑。三者可以重叠，一个框架也可以直接提供运行时与 Harness。

换更强的模型可能改善判断；补好 Harness，则能让模型拿到该有的信息、调用所需工具，并把结果接着用下去。

## 参考文献

1. Anthropic：[Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)，2025。直接讨论 Harness 如何借助环境准备、进度文件与检查机制支撑跨会话工作。
2. OpenAI：[Agents SDK — Running agents](https://openai.github.io/openai-agents-python/running_agents/)。展示模型调用、工具执行、循环结束及运行状态处理，帮助对照 Harness 中的执行职责。

## 关联阅读

- 看执行支撑如何接上循环：[Agent Loop](../02_执行循环与任务规划/Agent%20Loop.md)。
- 看下一轮输入怎样组织：[上下文工程](../03_上下文工程与状态管理/上下文工程.md)。

[返回 Agent 基础](README.md)
