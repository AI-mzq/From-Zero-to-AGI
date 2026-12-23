# Harness

Agent Harness 通常指围绕模型组织上下文、工具、状态和执行控制的支撑系统。不同项目的职责范围可能不同。[参考：Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

**模型负责提出判断，Harness 把信息、工具和执行规矩组织起来，让任务能够继续做下去。**

## 模型周围需要哪些支撑

![Harness 组织模型调用、上下文与状态、工具执行、权限预算以及结果检查](imgs/harness.webp)

例如编程任务中，模型提出修改；支撑系统提供项目文件、执行工具、保留进度，并在需要时暂停或请求批准。

## 别混淆

| 相近概念 | 侧重点 |
| --- | --- |
| 模型 | 输入信息后的推断与生成 |
| Runtime（运行时） | 调度、生命周期、执行与状态管理 |
| Framework（框架） | 开发系统时使用的抽象与组件 |
| Harness | 围绕模型组织起的任务支撑与执行控制 |

这些职责可能由同一个系统承担。Harness 提供执行支撑，任务结果仍需验证。

## 关联阅读

[工具](工具.md) · [自主性](自主性.md) · [运行时与长任务执行](../08_运行时与长任务执行/README.md)

[返回 Agent 基础](README.md)
