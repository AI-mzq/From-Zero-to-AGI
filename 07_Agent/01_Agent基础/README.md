# Agent 基础

从六个概念认识 Agent：它是什么，怎样与环境交互，工具如何执行，路径由谁决定，以及系统怎样支撑持续工作。

沿[入门路线](../README.md#第一次阅读)学习时，先读 [Agent 是什么](Agent是什么.md)、[工作流与 Agent](工作流与Agent.md) 和 [工具](工具.md)。想弄清 Agent 能看到什么、能自行决定什么、怎样跨轮次工作，再看下表中的“环境、观察与行动”“自主性”和 Harness。

## 概念地图

<p align="center">
  <a href="imgs/basics-map.webp"><img src="imgs/basics-map.webp" alt="Agent 基础概念关系：环境提供观察，模型参与决策，工具执行行动；Harness 组织执行，自主性约束可自行决定的范围" width="680" /></a>
</p>

<p align="center"><sub>图 1：Agent 基础概念关系：观察进入决策，行动作用于环境，Harness 组织执行过程。</sub></p>

## 概念目录

| 编号 | 概念 | 先抓住这一点 |
| --- | --- | --- |
| 01 | [Agent 是什么](Agent是什么.md) | 根据当前信息选择行动，并利用反馈继续处理任务 |
| 02 | [工作流与 Agent](工作流与Agent.md) | 路径预先编排，还是部分由模型动态选择 |
| 03 | [工具](工具.md) | 借助程序获取信息、计算或改变外部状态 |
| 04 | [环境、观察与行动](环境、观察与行动.md) | 外部情况、获得的信息与实际操作需要区分 |
| 05 | [自主性](自主性.md) | 哪些事能自行决定，哪些事需要人介入 |
| 06 | [Harness](Harness.md) | 怎样组织信息、工具与执行控制来支撑工作 |

## 继续阅读

- [执行循环与任务规划](../02_执行循环与任务规划/README.md)：怎样选择下一步和判断结束。
- [工具调用与外部连接](../04_工具调用与外部连接/README.md)：怎样描述、调用与检查工具。
- [运行时与长任务执行](../08_运行时与长任务执行/README.md)：怎样处理恢复、重试和交接。

## 深度阅读｜[魔方AI空间](../../imgs/魔方AI空间.png)

- [一文搞懂大模型时代的 Agent：方法论、应用与挑战](https://mp.weixin.qq.com/s/PS1dtUyuRPhby4iBIgMyvw)
- [Agent Harness Engineering 综述](https://mp.weixin.qq.com/s/waQenXWCVKyOtRi5LnefFw)

[板块导读](../00_板块导读/README.md) · [返回 Agent 板块](../README.md)
