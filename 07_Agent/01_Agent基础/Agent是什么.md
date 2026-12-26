# Agent 是什么

Agent（智能体）是能够感知环境并采取行动的系统。[参考：AIMA，第 2 章](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf)

在使用大语言模型的智能体（LLM Agent）中，模型参与选择行动，系统通过工具执行并获取反馈。**看当前情况，决定下一步，做完再看结果。**

## 找到一条搜索结果，为什么还不结束

你让 Agent 查清一项说法的原始出处。第一次搜索只找到一篇转述，里面没有原文链接。

直接复述它，可以得到一个看似完整的回答；但 Agent 可以根据这个缺口换关键词，寻找原始资料，读到能支持结论的内容后再回答。

<p align="center">
  <a href="imgs/agent-loop.gif"><img src="imgs/agent-loop.gif" alt="Agent 搜索后发现缺少原文，改查原始资料，读取证据后交付带出处的结论" width="680" /></a>
</p>

<p align="center"><sub>图 1：搜索发现证据缺口后，Agent 调整路径、读取原始资料，再交付结论。</sub></p>

**关键在于：中间结果会影响它接下来做什么。** 搜索、阅读和回答由系统串起来，路径中的部分选择交给模型。

## 模型、Agent、聊天窗口有什么关系

| 概念 | 负责或表达什么 |
| --- | --- |
| 模型 | 根据输入生成回答、判断或行动请求 |
| Agent | 将决策、执行与反馈组织成任务过程 |
| 聊天窗口 | 用户与系统交互的界面 |

一个窗口背后可以是单轮模型调用，也可以是工作流或 Agent。经典 AI 中的 Agent 也不必使用大语言模型。

Agent 还需要知道什么时候结束：证据足够就交付，信息不足就说明缺口或询问，达到预算或权限边界就停下。一直循环不等于一直取得进展。

## 参考文献

1. Russell、Norvig：[Artificial Intelligence: A Modern Approach，第 2 章 Intelligent Agents](https://aima.cs.berkeley.edu/4th-ed/pdfs/newchap02.pdf)，§2.1。Agent 的经典定义及感知—行动关系。
2. Yao 等：[ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)，2022。通过推理、行动与环境反馈交替推进任务的代表方法。

## 关联阅读

- 区分环境中发生的事和 Agent 看到的信息：[环境、观察与行动](环境、观察与行动.md)。
- 了解模型怎样获得外部能力：[工具](工具.md)。

---

**继续学习 → [工作流与 Agent](工作流与Agent.md)**　遇到两份说法相反的资料，谁来决定下一步查什么？

[返回 Agent 基础](README.md) · [返回入门路线](../README.md#第一次阅读)
