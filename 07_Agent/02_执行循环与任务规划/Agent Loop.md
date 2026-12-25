# Agent Loop

Agent Loop（执行循环）是 Agent 反复获取当前信息、决定下一步、执行行动并接收反馈的运行过程。OpenAI Agents SDK 的运行器据模型输出执行工具、交接或返回结果。[参考：Running agents](https://openai.github.io/openai-agents-python/running_agents/)

你让 Agent“查资料并保存一份报告”。第一次调用模型，它可能只提出搜索请求；搜索返回后，它才知道资料够不够；保存后，还需要检查文件是否符合要求。

**一次回答只产生输出；执行循环让行动结果进入下一次决策。**

## 结果如何回到下一轮

<p align="center">
  <a href="imgs/agent-loop.webp"><img src="imgs/agent-loop.webp" alt="选择行动后由工具执行，读取实际结果；需要继续时更新状态并返回下一轮，满足结束条件时交付、暂停或报告失败" width="680" /></a>
</p>

<p align="center"><sub>图 1：行动结果更新任务状态，进入下一轮决策；满足停止条件时结束或暂停。</sub></p>

循环中各部分分工不同：模型选择行动，运行时调用工具、传回结果并控制是否继续。[Harness](../01_Agent基础/Harness.md) 负责把这些环节接起来。不同框架对“一轮”的计数可能不同，不能直接把轮数等同于工具调用次数。

下面是简化的控制逻辑：

```text
读取目标、约束和当前状态
重复：
    检查预算、权限和是否需要人工输入
    根据当前信息选择行动或提出结束
    如果提出结束：核对完成证据，交付或说明未完成原因
    否则：执行获准行动，记录结果，更新状态
```

## 成功返回后，为什么还要检查

| 检查层次 | 要回答的问题 | 保存报告时的例子 |
| --- | --- | --- |
| 调用层 | 工具正常返回了吗？ | 写入函数没有报错 |
| 操作层 | 预期变化发生了吗？ | 指定位置确实有文件 |
| 任务层 | 结果满足目标了吗？ | 内容完整，引用可追溯 |

保存一个空文件也可能正常返回。**工具成功是局部证据，任务完成需要对应目标的证据。**

## 参考文献

1. OpenAI：[Agents SDK — Running agents](https://openai.github.io/openai-agents-python/running_agents/)。执行循环及工具结果回传的官方实现资料；具体行为核验于 2026-12-25。
2. Anthropic：[Building effective agents](https://www.anthropic.com/research/building-effective-agents)，2024。说明 Agent 如何利用环境反馈持续执行，并设置检查点与终止条件。

## 关联阅读

[ReAct](ReAct.md) · [停止条件](停止条件.md) · [Harness](../01_Agent基础/Harness.md)

[返回执行循环与任务规划](README.md)
