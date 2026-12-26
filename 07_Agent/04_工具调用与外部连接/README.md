# 工具调用与外部连接

模型怎样从“提出一个操作”走到“外部系统实际执行”？本章先讲调用机制与结果，再看 MCP 如何接入能力，以及不同操作接口的适用范围。

沿[入门路线](../README.md#第一次阅读)先读 [Function Calling](Function%20Calling.md) 和 [MCP](MCP.md)。想知道工具背后如何访问服务，再看 [API 与 SDK](API与SDK.md)。需要开发时，再查工具描述、JSON Schema 与结果处理；网页和桌面任务按需进入浏览器自动化与 Computer Use。

## 概念地图

```text
工具名称、描述与参数约束
             ↓
   模型提出调用请求（Function Calling）
             ↓
   运行时校验参数、权限与前置条件
             ↓
          执行工具
             ↓
     返回结果并关联原调用
             ↓
   模型或程序决定继续、修正或结束

依赖关系决定多个调用能否并行。
MCP 负责应用与外部 Server 的能力交换。
工具内部可使用 API、SDK、命令行、浏览器或计算机操作。
```

## 调用机制

| 概念 | 核心问题 |
| --- | --- |
| [Function Calling](Function%20Calling.md) | 工具名、参数和结果怎样对应？ |
| [工具描述](工具描述.md) | 怎样说明用途、参数与副作用？ |
| [JSON Schema](JSON%20Schema.md) | 参数格式正确，是否代表操作合理？ |
| [工具结果与错误处理](工具结果与错误处理.md) | 成功、失败、部分结果和状态未知怎样区分？ |
| [并行工具调用](并行工具调用.md) | 多个请求什么时候能同时执行？ |

## 连接协议

| 概念 | 核心问题 |
| --- | --- |
| [MCP](MCP.md) | Host、Client 与 Server 怎样分工？ |
| [Tools、Resources 与 Prompts](Tools、Resources与Prompts.md) | 操作、材料和提示模板有什么区别？ |

## 操作接口

| 概念 | 核心问题 |
| --- | --- |
| [API 与 SDK](API与SDK.md) | 软件接口与开发工具包怎样连接外部能力？ |
| [命令行工具](命令行工具.md) | 程序怎样在指定环境中执行并反馈结果？ |
| [浏览器自动化](浏览器自动化.md) | 怎样定位网页元素并验证操作？ |
| [Computer Use](Computer%20Use.md) | 怎样通过屏幕观测与鼠标键盘完成操作？ |

## 深度阅读｜[魔方AI空间](../../imgs/魔方AI空间.png)

- [2 万字长文：一文深度解析 A2A 与 MCP](https://mp.weixin.qq.com/s/JB6F9LZtGh_e0J1V0ZEtYw)

---

[上一章：上下文工程与状态管理](../03_上下文工程与状态管理/README.md) · [下一章：检索与知识增强](../05_检索与知识增强/README.md) · [返回 Agent 板块](../README.md)
