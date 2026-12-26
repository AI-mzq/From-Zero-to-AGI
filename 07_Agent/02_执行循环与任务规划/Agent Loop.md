# Agent Loop

Agent Loop（执行循环）是 Agent 反复获取当前信息、决定下一步、执行行动并接收反馈的运行过程。OpenAI Agents SDK 的运行器根据模型输出执行工具、交接或返回结果。[参考：Running agents](https://openai.github.io/openai-agents-python/running_agents/)

**每一轮都把刚发生的事带回来，再决定往哪里走。**

## 同一个目标，为什么每轮动作不同

你让 Agent 查资料并保存报告。它可以在不同轮次选择不同动作：搜索后发现资料缺失，改查原始出处；读取后证据齐全，转为撰写；文件生成后，进入内容检查。

<p align="center">
  <a href="imgs/agent-loop.webp"><img src="imgs/agent-loop.webp" alt="选择行动、执行、读取反馈后更新状态；反馈决定下一轮选择，也可以进入停止分支" width="680" /></a>
</p>

<p align="center"><sub>图 1：反馈既可以改变下一步动作，也可以触发交付、暂停或结束。</sub></p>

| 当前反馈 | 可能的下一步 |
| --- | --- |
| 搜索结果只有转述，没有原始出处 | 换查询方式，继续找原始资料 |
| 资料已经覆盖关键问题 | 停止搜索，组织报告 |
| 报告缺少某条结论的依据 | 补查这条证据，而非重做全部步骤 |

## 循环里谁负责什么

模型参与选择行动，运行时执行工具、记录结果并控制循环，[Harness](../01_Agent基础/Harness.md) 将这些环节连接起来。循环也可以直接产出回答，不要求每轮都调用工具。

```text
读取目标与当前信息
重复：
    根据当前信息选择下一步
    若需要结束：按停止条件交付、暂停或说明阻碍
    否则：执行获准行动，读取结果，更新下一轮输入
```

不同框架对“一轮”的计数可能不同；一轮模型响应也可能提出多项调用。工具结果如何核验，见 [工具结果与错误处理](../04_工具调用与外部连接/工具结果与错误处理.md)。

## 参考文献

1. OpenAI：[Agents SDK — Running agents](https://openai.github.io/openai-agents-python/running_agents/)。执行循环及工具结果回传的官方实现资料；具体行为核验于 2026-12-25。
2. Anthropic：[Building effective agents](https://www.anthropic.com/research/building-effective-agents)，2024。说明 Agent 如何利用环境反馈持续执行，并设置检查点与终止条件。

## 关联阅读

- 了解循环中判断与行动怎样配合：[ReAct](ReAct.md)。
- 了解循环怎样收尾：[停止条件](停止条件.md)。

---

**继续学习 → [上下文](../03_上下文工程与状态管理/上下文.md)**　上一轮查到的资料，下一轮模型一定能看到吗？

[返回执行循环与任务规划](README.md) · [返回入门路线](../README.md#第一次阅读)
