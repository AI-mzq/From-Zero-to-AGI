# Tools、Resources与Prompts

Tools、Resources、Prompts 是 MCP Server 可以提供的三类常见能力：可调用的操作、可读取的上下文资源，以及可发现并带参数的提示模板。[参考：MCP Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)、[Resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)、[Prompts](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts)

**Tool 用来做事，Resource 提供材料，Prompt 提供交互模板。**

## 同一项文档任务，三者怎样配合

| 能力 | 可以提供什么 | 使用后的结果 |
| --- | --- | --- |
| Tool | 按关键词搜索文档 | 返回匹配记录或执行状态 |
| Resource | 一份文档、数据库结构或配置说明 | 返回可作为上下文的数据 |
| Prompt | “比较两份文档”的带参模板 | 返回可用于模型交互的消息模板 |

应用可以读取资源作为材料，也可以先取提示模板，再按任务需要调用工具。三者可以组合，不是每个 Server 都必须同时提供。

## “谁控制”不是硬性 UI 限制

规范将 Tools 描述为模型控制、Resources 为应用驱动、Prompts 为用户控制，这是常见交互定位；规范也允许实现采用其他界面方式。

因此，不能据此断言资源永远只能人工选择，或工具永远无需人工批准。实际调用还受应用策略与授权约束。

## 三个容易混淆的点

资源存在，不代表已经进入模型本轮上下文；提示模板被获取，不代表任务已经执行；工具也不一定写入，查询与计算同样可以是 Tool。

Prompt 与 Skill 也不等价。Skill 可以组织完整任务方法、脚本和资源，MCP Prompt 主要规定模板的发现与获取。

## 参考文献

1. MCP：[Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)。工具发现、调用、Schema 与结果。
2. MCP：[Resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)。资源 URI、读取与上下文供给。
3. MCP：[Prompts](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts)。带参消息模板及交互定位。以上均按 2025-11-25 规范解释。

## 关联阅读

[MCP](MCP.md) · [按需加载](../03_上下文工程与状态管理/按需加载.md) · [Skills与能力复用](../07_Skills与能力复用/README.md)

[返回工具调用与外部连接](README.md)
