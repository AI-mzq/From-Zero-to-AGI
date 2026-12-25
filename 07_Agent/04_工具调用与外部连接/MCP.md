# MCP

MCP（Model Context Protocol，模型上下文协议）是 AI 应用与外部服务交换上下文和能力的开放协议，采用 Host、Client、Server 架构。它约定连接与能力交换方式，不替代工具内部的业务实现。[参考：MCP Architecture](https://modelcontextprotocol.io/specification/2025-11-25/architecture)

**把外部能力按共同的接口方式接进应用，怎么做事仍由各自实现。**

## Host、Client 与 Server

<p align="center">
  <a href="imgs/mcp-architecture.webp"><img src="imgs/mcp-architecture.webp" alt="Host 内部管理模型、上下文和两个 Client，每个 Client 连接对应的 Server，Server 再接入文档服务或本地程序" width="680" /></a>
</p>

<p align="center"><sub>图 1：Host 协调应用与连接；每个 Client 对接对应 Server，业务能力由 Server 及其后端实现。</sub></p>

| 角色 | 主要职责 |
| --- | --- |
| Host | 承载 AI 应用，管理模型、上下文、连接与权限策略 |
| Client | 在 Host 内与一个 Server 建立并管理协议会话 |
| Server | 暴露工具、资源或提示模板，连接实际业务能力 |

Server 可以在本地运行，也可以部署在远端；“使用 MCP”不等于“数据一定发到远程云端”。

## 与 Function Calling、API 的关系

Function Calling 关注模型如何表达调用；MCP 关注应用如何连接和交换外部能力；API 则可以是工具背后实际使用的接口。

例如，应用通过 MCP 发现“查文档”工具，再把工具定义提供给模型。模型提出调用后，应用通过 Client 请求 Server，Server 内部再访问文档 API。

也可以不使用 MCP，直接把本地函数或 HTTP API 封装成工具。是否采用协议，取决于复用、连接管理和生态兼容需求。

接入成功只证明连接或能力交换可用，不代表所有操作都已授权，也不证明业务结果正确。

## 参考文献

1. MCP：[Architecture](https://modelcontextprotocol.io/specification/2025-11-25/architecture)。Host、Client 与 Server 的角色和连接关系。本文按 2025-11-25 规范解释，核验于 2026-12-25。

## 关联阅读

- 区分 Server 可以提供的三类能力：[Tools、Resources与Prompts](Tools、Resources与Prompts.md)。
- 区分连接协议与模型调用表达：[Function Calling](Function%20Calling.md)。

[返回工具调用与外部连接](README.md)
