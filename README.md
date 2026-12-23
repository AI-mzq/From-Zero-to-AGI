<div align="center">

# From Zero to AGI

### 从基础认知到智能系统，构建完整的 AI 学习路线

一个面向 AI 学习者、开发者与研究者的中文开源知识库，系统覆盖 **LLM、多模态、AI 生成、Agent、具身智能、模型部署与项目实战**。

[![GitHub stars](https://img.shields.io/github/stars/AI-mzq/From-Zero-to-AGI?style=flat-square&logo=github&label=Stars)](https://github.com/AI-mzq/From-Zero-to-AGI/stargazers)
[![GitHub last commit](https://img.shields.io/github/last-commit/AI-mzq/From-Zero-to-AGI?style=flat-square&label=Last%20Commit)](https://github.com/AI-mzq/From-Zero-to-AGI/commits/main)
[![License](https://img.shields.io/github/license/AI-mzq/From-Zero-to-AGI?style=flat-square&label=License)](LICENSE)
[![公众号](https://img.shields.io/badge/公众号-魔方AI空间-07C160?style=flat-square&logo=wechat&logoColor=white)](./docs/imgs/魔方AI空间.png)

[开始学习](01_AI通识与基础/README.md) · [多模态路线](03_多模态大模型基础/README.md) · [项目实战](10_项目实战) · [项目主页](https://ai-mzq.github.io/From-Zero-to-AGI/)

如果这个项目对你有帮助，欢迎点亮 **Star**。你的支持是持续更新的重要动力。

</div>

<div align="center">
  <img src="./docs/imgs/知识地图.png" alt="从零走向 AGI 学习路线图" width="900" />
</div>

---

## 🎯 项目介绍

AI 技术发展很快，但学习资料往往分散在论文、博客、课程、开源项目和产品新闻中。**From Zero to AGI** 希望把这些碎片重新组织成一套长期可学习、可检索、可实践的知识体系。

本仓库不只追踪“最近发布了什么”，更关注：

- 一个概念在完整技术体系中的位置是什么？
- 不同模型和方法之间如何演进、继承与分化？
- 从基础原理到工程系统，应该按照什么顺序学习？
- 哪些论文、文章和项目值得长期保留与反复阅读？

仓库内容由 **猫先生 of「魔方AI空间」** 持续维护。公众号负责追踪前沿与发布深度文章，GitHub 仓库负责结构化沉淀、学习编排和项目复现。

```text
公众号前沿解读 → GitHub 系统沉淀 → 项目代码实践 → 建立完整 AI 认知
```

## 🧭 如何使用这个仓库

初次接触 AI，可从 [AI 通识与基础](01_AI通识与基础/README.md) 开始；已有基础的读者可通过核心内容地图直接选择方向，再按需要阅读深度文章和相关项目。

> [!TIP]
> 无技术背景可先读 [AI 通识与基础](01_AI通识与基础/README.md) 的前四部分。具备 Python 和神经网络基础后，可以从 [大语言模型基础](02_大语言模型基础/README.md) 开始；已经掌握 Transformer，可以直接进入 [多模态大模型基础](03_多模态大模型基础/README.md)、AI 智能体或具身智能方向。

## 🛤️ 推荐学习路线

### 技术学习参考路线

以下是知识连接的参考，各方向可以按目标独立进入，必要基础按需补齐。

```text
AI 与深度学习基础
        ↓
Transformer 与 LLM
        ↓
多模态理解与生成
        ↓
Agent / RAG / MCP
        ↓
具身智能与世界模型
        ↓
推理部署与项目实战
```

### 按学习目标选择

| 学习目标 | 推荐路径 |
| --- | --- |
| 大模型入门 | Python 与神经网络基础 → Transformer → LLM 基础 |
| 理解大模型原理 | Token 与 Embedding → Attention → Transformer → 预训练 → 对齐 → 推理与评测 |
| 开发 AI 应用 | LLM → Prompt → RAG → Agent → MCP / Skills → 部署 |
| 学习多模态与视频 | 视觉编码器 → 跨模态对齐 → VLM → 多模态生成 → 视频理解与生成 |
| 研究具身智能 | VLM → VLN / VLA → 世界模型 → 机器人数据 → 仿真、控制与评测 |
| 面向工程落地 | 模型基础 → 推理优化 → 分布式并行 → Serving → 项目实战 |

## 🗺️ 完整核心内容地图

| 板块 | 核心知识 | 状态 | 板块入口 |
| --- | --- | :---: | --- |
| 01. AI 通识与基础 | AI 认知、工作原理、能力边界、数学与计算、机器学习、深度学习、NLP、CV | 已建立入门内容 | [进入板块](01_AI通识与基础/README.md) |
| 02. 大语言模型基础 | Token、Embedding、Transformer、Attention、MoE、预训练、微调、RLHF、推理、评测 | 已上线 | [进入板块](02_大语言模型基础/README.md) |
| 03. 多模态大模型基础 | 视觉编码器、连接器、VLM、统一多模态、视频、音频、多模态训练与评测 | 已上线 | [进入板块](03_多模态大模型基础/README.md) |
| 04. AI 图像生成 | Diffusion、DiT、LoRA、ControlNet、图像编辑、一致性生成 | 构建中 | [进入板块](04_AI图像生成/README.md) |
| 05. AI 视频生成 | 视频扩散、时空建模、可控生成、视频编辑、长视频、音视频联合生成 | 持续更新 | [进入板块](05_AI视频生成/README.md) |
| 06. 数字人 | 肖像动画、语音驱动、口型同步、动作控制、情感表达 | 构建中 | [进入板块](06_数字人/README.md) |
| 07. Agent | 检索、工具调用、MCP、A2A、Skills、Memory、Harness、Agentic RL | 构建中 | [进入板块](07_Agent/README.md) |
| 08. 具身智能 | VLM、VLN、VLA、世界模型、机器人数据、仿真、控制与评测 | 构建中 | [进入板块](08_具身智能/README.md) |
| 09. 大模型推理与部署 | 推理指标、KV Cache、推理引擎、量化、并行、Serving、GPU 与集群 | 持续更新 | [进入板块](09_大模型推理与部署/README.md) |
| 10. 项目实战 | Transformer、文生视频、多模态系统、Agent 与具身部署 | 持续更新 | [进入板块](10_项目实战) |

### 🌱 01. AI 通识与基础

这一部分从日常问题解释 AI 是什么、如何工作，以及怎样判断能力与边界。通识阅读不要求代码或公式；数学、机器学习与深度学习可按需要补齐，NLP 和 CV 作为可选分支。

**核心知识节点**

```text
认识 AI → 工作原理 → 能力与边界 → 技术地图 → 选择兴趣方向
技术基础按需补齐：数学与计算 → 机器学习 → 深度学习 → NLP / CV
```

**板块内容**

- [通识入口与三条阅读路线](01_AI通识与基础/README.md)
- [AI 技术地图](01_AI通识与基础/04_AI技术地图/README.md)
- [自然语言处理](01_AI通识与基础/08_自然语言处理/README.md)
- [计算机视觉入门](01_AI通识与基础/09_计算机视觉/README.md)
- [YOLOv1 至 YOLO26 专题](01_AI通识与基础/09_计算机视觉/目标检测/YOLO系列)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [计算机视觉四大基本任务](https://mp.weixin.qq.com/s/pWwzI6M-fzXhad7t55Oo0Q)
- [目标检测风云二十年](https://mp.weixin.qq.com/s/UbjiY1amFsQVYNtja9eDaA)
- [一文全面梳理 YOLO 系列：从 YOLOv1 到 YOLOv13，再到 YOLO26](https://mp.weixin.qq.com/s/AhhgzGiFl3GC7UKUb6ERPg)
- [ViT 论文精读：打破 CV 和 NLP 模型壁垒](https://mp.weixin.qq.com/s/7KQEATeNw5MO4G2R0F8vhw)

</details>

### 🧠 02. 大语言模型基础

从文本如何变成 Token 开始，逐步理解现代大语言模型的架构、训练、对齐、推理和评测。

**核心知识节点**

```text
LLM 概念 → Token / Embedding → Transformer → Attention → 位置编码
→ 主流架构 → MoE → 预训练 → 指令微调 → RLHF → 推理 → Prompt → 评测
```

**板块内容**

- [大语言模型完整学习路线与 14 章目录](02_大语言模型基础/README.md)
- [从零实现 Transformer](10_项目实战/From-Zero-to-Transformer/README.md)
- [RLHF：PPO、DPO、GRPO、DAPO 与 GSPO](02_大语言模型基础/10_RLHF/README.md)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [一文详解 AI 大模型 14 个核心基础概念](https://mp.weixin.qq.com/s/CeMudxi4KhGCTM4sQxGZwQ)
- [一文梳理主流 LLM 架构技术演进](https://mp.weixin.qq.com/s/Cq-MHP2lXPVAVvqqbTWkkA)
- [一文详解 MoE 模型](https://mp.weixin.qq.com/s/qR6ExUarwvL6jbHK5qy_Rg)
- [一文详解位置编码技术演进](https://mp.weixin.qq.com/s/t5kTS6iOaH3u6TzfpRv3kQ)
- [一文梳理 RLHF 进化史：从 PPO、DPO、GRPO 到 GSPO](https://mp.weixin.qq.com/s/7QrKR2WqjnGAXdV7lwSPUA)
- [一文搞懂大模型加速之 Attention：从 FlashAttention 到 PagedAttention](https://mp.weixin.qq.com/s/Y_eAhOd6fROd2jo9r1jdtQ)

</details>

### 🌐 03. 多模态大模型基础

理解文本、图像、视频和音频如何被编码、对齐、生成，并进一步连接到推理和行动系统。

**核心知识节点**

```text
多模态概念 → 视觉编码器 → LLM 底座 → 跨模态连接器 → VLM
→ 多模态生成 → 视频 / 音频 → 数据与训练 → 评测 → 多模态 Agent
```

**板块内容**

- [多模态完整学习路线与 14 个专题](03_多模态大模型基础/README.md)
- [多模态主题、论文与模型索引](03_多模态大模型基础/INDEX.md)
- [多模态术语表](03_多模态大模型基础/GLOSSARY.md)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [一文读懂多模态大模型（MLLM）](https://mp.weixin.qq.com/s/zsmuJMbUxnqkFnFD3ym-RA)
- [一文读懂 LLaVA 系列：从图像到视频内容理解](https://mp.weixin.qq.com/s/Hzg5xqCcpimdtQSB6Mf9WA)
- [2 万字综述：统一多模态基础模型（UFMs）](https://mp.weixin.qq.com/s/2xugRZbi1AzOU0_2ixyGjQ)
- [一文详解 MM-RLHF：多模态大语言模型对齐](https://mp.weixin.qq.com/s/uoQKb5kpzAPsZ9HEDTQYHg)
- [大型基础模型中的视听智能（AVI）综述](https://mp.weixin.qq.com/s/SXsjgOBIHPCzhcfqpgKCDQ)

</details>

### 🎨 04. AI 图像生成

从图像表示与生成原理出发，理解扩散、流匹配、图像编辑、个性化微调和统一理解与生成。

**核心知识节点**

```text
图像表示 → 扩散 / 流匹配 / 自回归 → 条件与架构 → 采样与引导
→ 编辑与可控生成 → 个性化微调 → 数据训练 / 评测 / 推理 → 统一理解与生成
```

**板块入口**：[AI 图像生成](04_AI图像生成/README.md)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [深入浅出 Stable Diffusion 技术绘画原理](https://mp.weixin.qq.com/s/YsQvuhoGCJK5hNzSWVebIw)
- [ComfyUI 是什么？](https://mp.weixin.qq.com/s/_FMM82BO1754ZbyR57XJdQ)
- [项目实战：在消费级硬件上微调 FLUX.1-dev（LoRA）](https://mp.weixin.qq.com/s/OR5lBgBhquJ51WWit0ybUw)
- [OmniGen2：迈向高级多模态生成的统一框架](https://mp.weixin.qq.com/s/5tapmDQA8y1u-5QwDO37mw)

</details>

### 🎬 05. AI 视频生成

系统学习视频的时空表示、扩散与 Transformer 架构、可控生成、视频编辑、长视频叙事及音视频联合建模。

**核心知识节点**

```text
视频表示 → Video Diffusion / DiT → 时空建模 → 条件与运动控制
→ 视频编辑 → 长视频与多镜头 → 音视频联合生成 → 评测与实践
```

**板块内容**

- [AI 视频生成](05_AI视频生成/README.md)
- [从零实现小型文生视频模型](10_项目实战/From-Zero-to-small-T2V/README.md)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [一文梳理 AI 视频生成核心基础知识和模型应用](https://mp.weixin.qq.com/s/KQJF2FxyTiIB62doiBBAzQ)
- [2 万字综述：Video Diffusion Model 视频扩散模型](https://mp.weixin.qq.com/s/k10PHsFTE90ijvGYvbd8ig)
- [一文梳理 27 个 AI 视频核心基础高频知识考点](https://mp.weixin.qq.com/s/jHjGGgp3WyzuNv4blVcPjQ)
- [万字综述：一文详解视频理解](https://mp.weixin.qq.com/s/DMVHbOxeuuZQbpYK662SIQ)
- [从 Sora 到 Seedance：长视频生成与多镜头叙事生成](https://mp.weixin.qq.com/s/aXGSB67J0e6oCBK4z8i_GA)
- [项目实战：Qwen-Video-8B 与 LLaMA-Factory 实现垂类视频理解](https://mp.weixin.qq.com/s/WWJ5-1ZRFNAP57XxLEty0w)

</details>

### 🎭 06. 数字人

理解人物表示、声音与运动驱动，连接口型、表情、全身动作、人物视频和实时交互，并分别检验身份、同步与自然度。

**核心知识节点**

```text
人物表示 → 语音 / 视频 / 姿态驱动 → 口型、表情与全身动作
→ 人物视频与一致性 → 对话编排 → 数据训练 / 质量评测 / 实时部署
```

**板块入口**：[数字人](06_数字人/README.md)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [基于 Whisper 和 faster-whisper 构建语音识别系统](https://mp.weixin.qq.com/s/Dw7I5LR8BNdrmjAH6KPTSw)
- [LivePortrait：可精准控制眼睛和嘴唇动作的肖像动画框架](https://mp.weixin.qq.com/s/15H-yJTJgdrfsauoTmgq1w)
- [EchoMimic：音频驱动肖像动画框架](https://mp.weixin.qq.com/s/csSLom2Bg7yhrSW3_hoHqA)
- [DICE-Talk：情感表达式动态肖像生成技术](https://mp.weixin.qq.com/s/9T-uccfGt7vtntLF2wFsvA)
- [人体视频生成技术综述：挑战、方法和见解](https://mp.weixin.qq.com/s/3k9pnN-mCdYTew8FgzraVg)

</details>

### 🧩 07. Agent

让大模型从“回答问题”走向“检索信息、调用工具、积累经验并持续完成任务”。

**核心知识节点**

```text
Agent 基础 → 执行循环与任务规划 → 上下文与状态 → 工具调用与 MCP
→ 检索 / 记忆 / Skills → 运行时与长任务 → 多智能体与 A2A
→ 评测与可观测性 / 安全与隔离 → 学习与优化
```

**板块入口**：[Agent](07_Agent/README.md)

<details open>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [一文搞懂大模型时代的 Agent：方法论、应用与挑战](https://mp.weixin.qq.com/s/PS1dtUyuRPhby4iBIgMyvw)
- [一文搞懂 RAG 技术范式演变及 Agentic RAG](https://mp.weixin.qq.com/s/Gu819CE-yD80cupwqG0vmw)
- [2 万字长文：一文深度解析 A2A 与 MCP](https://mp.weixin.qq.com/s/JB6F9LZtGh_e0J1V0ZEtYw)
- [首篇 Agent Skills 系统性综述](https://mp.weixin.qq.com/s/a5U8G7DYpRvbPIyI86BBfw)
- [Agent Harness Engineering 综述：Agent 的上限不只在模型](https://mp.weixin.qq.com/s/waQenXWCVKyOtRi5LnefFw)
- [一文搞懂 Loop Engineering：从单次回答到可控执行循环](https://mp.weixin.qq.com/s/ltkuWEPKlXE5Cf_1e-DX1A)
- [一文全面梳理 Agentic RL：面向 LLM 的自主强化学习](https://mp.weixin.qq.com/s/kJ_9ei35HD7hNXD0NFs9ig)

</details>

### 🤖 08. 具身智能与机器人

研究智能体如何在物理世界中感知、推理、规划和行动，并通过数据与环境交互持续学习。

**核心知识节点**

```text
VLM → VLN / VA / VLA → 机器人策略 → 世界模型 → 机器人数据
→ 遥操作与示范学习 → 仿真与 Sim-to-Real → 控制 → 评测与部署
```

**板块入口**：[具身智能](08_具身智能/README.md)

<details open>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [万字综述：从基础概念到大模型赋能，入门具身智能](https://mp.weixin.qq.com/s/nZw1K5W0d8APJu-Yr9f7vQ)
- [一文讲透 2026 年具身智能技术栈：VLM、VLA、VLN、世界模型](https://mp.weixin.qq.com/s/74Ph9n5shGDgMQlAIkGYdg)
- [万字长文：视觉－语言－动作模型的概念、进展、应用和挑战](https://mp.weixin.qq.com/s/Y9bBUfhTer68V4Ree-RYsA)
- [综述：VLA 智能体为什么离不开世界模型？](https://mp.weixin.qq.com/s/_oRKtfNdS0R5PbHRgPTkOQ)
- [一文通俗理解机器人数据 8 个核心概念](https://mp.weixin.qq.com/s/auxNeJttY8TI_A3XRi7-ow)
- [从 RT-2 到 π0.7：通用机器人策略的技术演进](https://mp.weixin.qq.com/s/dOC_P3a_ZQOIuuereQBACQ)
- [一文拆解 NVIDIA GR00T：数据、仿真与部署工具链](https://mp.weixin.qq.com/s/4wPT67PBHu0J-pTdrDK1jw)

</details>

### 🚀 09. 大模型推理与部署

关注模型如何从研究和 Demo 走向稳定、低成本、可扩展的生产系统。

**核心知识节点**

```text
模型压缩与量化 → KV Cache / Attention 优化 → 推理框架
→ DP / TP / PP / CP / EP / SP → PD 分离 → 分布式 Serving → 监控与评测
```

**板块入口**：[大模型推理与部署](09_大模型推理与部署/README.md)

<details>
<summary><strong>延伸阅读｜魔方AI空间</strong></summary>

- [一文梳理主流大模型推理部署框架](https://mp.weixin.qq.com/s/Fsaz7PAUSiKizl_lw-KSeg)
- [一文解析大模型分布式并行策略：DP、TP、PP、CP、EP、SP](https://mp.weixin.qq.com/s/IO9uXMbVTlPvjALRglKWCQ)
- [一文深度解析 Prefill-Decode 分离式部署架构](https://mp.weixin.qq.com/s/cSs4h8r4au9zMkrh60snAw)
- [NVIDIA Dynamo 框架与 PD 分离式部署](https://mp.weixin.qq.com/s/CVNgin4AFtlziWfkDEr4wQ)
- [大模型系列：什么是 Ray？](https://mp.weixin.qq.com/s/9rAEPrhIDP8brK6phOqa7A)
- [Buffer 与 Cache：开启性能优化的大门](https://mp.weixin.qq.com/s/n31YcxE1BEfg0_unmySYfQ)

</details>

### 🛠️ 10. 项目实战

实战的目标不是“把接口调用成功”，而是完成一个目标明确、可以运行、能够评测和复现的技术闭环。

| 项目 | 学习目标 | 技术栈 | 入口 |
| --- | --- | --- | --- |
| From-Zero-to-Transformer | 从零理解并训练约 51M 参数的语言模型 | Python、PyTorch、Transformer | [查看项目](10_项目实战/From-Zero-to-Transformer/README.md) |
| From-Zero-to-small-T2V | 理解文本条件视频生成、数据构造与训练闭环 | Python、PyTorch、GAN | [查看项目](10_项目实战/From-Zero-to-small-T2V/README.md) |
| From-Zero-to-OpenClaw | 探索 Agent 系统的配置、容器化与部署 | Docker、OpenClaw | [查看项目](10_项目实战/From-Zero-to-OpenClaw) |

<details>
<summary><strong>实践延伸阅读｜魔方AI空间</strong></summary>

- [从头开始编写 LLM 代码](https://mp.weixin.qq.com/s/Chj_j_SdGZ-m-zWfZGstOA)
- [从头构建一个小型文本到视频生成模型](https://mp.weixin.qq.com/s/hVwL6dyXrTMF7l1k54oPSw)
- [Qwen-Video-8B 与 LLaMA-Factory 实现垂类视频理解](https://mp.weixin.qq.com/s/WWJ5-1ZRFNAP57XxLEty0w)
- [基于 Whisper 和 faster-whisper 构建语音识别系统](https://mp.weixin.qq.com/s/Dw7I5LR8BNdrmjAH6KPTSw)

</details>

## 🕰️ 经典大模型时间线

<div align="center">
  <img src="./imgs/大模型时间线.png" alt="经典大模型发展时间线" width="900" />
</div>

## 📬 关注魔方AI空间

「魔方AI空间」长期分享 **LLM、多模态、AI 视频、Agent、具身智能、开源项目与工程实践**。仓库负责沉淀系统知识，公众号同步更新前沿解读与深度文章。

| 渠道 | 入口 |
| --- | --- |
| 微信公众号 | 微信搜索 **魔方AI空间** · [查看公众号代表文章](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzI1MzUyMTMwOA==&action=getalbum&album_id=3676767797507325959#wechat_redirect) |
| CSDN | [猫先生的技术博客](https://blog.csdn.net/m_aigc2022?type=blog) |
| 知乎 | [猫先生](https://zhihu.com/people/m_aigc2022) |
| 飞书知识库 | [AIGCmagic 知识库](https://oizxc9sdhbc.feishu.cn/wiki/FGS5wST0Hiy6xJklyPTcTVOqnAd?from=from_copylink) |
| 知识星球 | [AIGCmagic 社区](https://wx.zsxq.com/group/48884124114188) |
| 【三年面试五年模拟】面试面经 | [Interview for Algorithm Engineer](https://github.com/WeThinkIn/AIGC-Interview-Book.git) |

<div align="center">
  <img src="./imgs/魔方AI空间.png" alt="魔方AI空间" width="850" />
</div>

### 加入 AIGCmagic 社区

如果你希望获取更多 AI 前沿资料、深度内容与社区交流，可以扫码加入 AIGCmagic 知识星球。

<div align="center">
  <img src="./imgs/img2.png" alt="AIGCmagic 社区知识星球与新人优惠券" width="850" />
</div>

## 💬 反馈与建议

如果你发现内容错误、失效链接或值得补充的技术方向，欢迎通过 [Issue](https://github.com/AI-mzq/From-Zero-to-AGI/issues) 告诉我们。

## 📄 License

本项目采用 [GNU General Public License v3.0](LICENSE)。引用、转载或二次创作仓库内容时，请保留原作者和项目来源。

---

<div align="center">

**长期主义不是追完所有热点，而是逐步建立能够解释变化的知识体系。**

关注「魔方AI空间」，持续获取前沿技术解读、系统综述与项目实践。

</div>
