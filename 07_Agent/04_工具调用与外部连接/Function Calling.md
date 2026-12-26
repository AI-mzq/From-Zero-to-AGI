# Function Calling

Function Calling（函数调用）是模型根据工具定义，生成函数名称与参数等调用信息的接口能力；实际函数通常由应用程序执行，再将结果返回模型。[参考：Mistral — Function Calling](https://docs.mistral.ai/inference/conversations/function-calling)

**用约定的工具名和参数表达操作，再用调用标识接回对应结果。**

## 三份信息怎样对应

以读取项目说明为例，下面省略接口外层字段，只看定义、请求与结果的关系。

<p align="center">
  <a href="imgs/function-calling.webp"><img src="imgs/function-calling.webp" alt="工具定义声明 read_document 与路径参数，模型提出 id 为 call_01 的读取请求，运行时读取后以 tool_call_id call_01 回传内容" width="680" /></a>
</p>

<p align="center"><sub>图 1：工具名对应可用能力，参数指定读取对象，调用标识把结果配回原请求。</sub></p>

**工具定义**告诉模型：`read_document` 可以读取文档，参数 `path` 是文档路径。

**调用请求**指定本次要读哪个文件，并给出这次调用的标识：

```json
{
  "id": "call_01",
  "name": "read_document",
  "arguments": {"path": "README.md"}
}
```

执行端找到对应实现、校验后读取文件，再返回**工具结果**：

```json
{
  "tool_call_id": "call_01",
  "content": "安装要求：Python 3.10 或更高版本。"
}
```

模型随后可以依据读取到的内容回答。参数解决“操作哪个对象”，调用标识解决“结果属于哪次请求”；同时读取多份文件时，这个对应关系尤其重要。

## 与结构化输出、MCP 的区别

结构化输出约束回答的格式；Function Calling 表达能力调用；MCP 约定应用与外部 Server 如何发现和交换能力。一次工具调用可以通过 MCP 执行，也可以直接使用本地函数或其他接口。

例如，模型可以按指定格式输出 `{"path":"README.md"}`。只有应用把它当作读取请求、检查路径和权限并执行读取，才会得到文件内容。工具的适用范围见[工具描述](工具描述.md)。

## 参考文献

1. Mistral：[Function Calling](https://docs.mistral.ai/inference/conversations/function-calling)。工具定义、调用生成、执行与结果回传的官方流程，核验于 2026-12-25。
2. Schick 等：[Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761)，2023。研究模型如何选择 API、生成参数并利用返回结果，不是特定 Function Calling 接口规范。

## 关联阅读

- 看参数结构怎样约束：[JSON Schema](JSON%20Schema.md)。
- 看结果配回请求后怎样处理：[工具结果与错误处理](工具结果与错误处理.md)。

---

**继续学习 → [MCP](MCP.md)**　应用怎样发现并接入外部服务提供的工具？

[返回工具调用与外部连接](README.md) · [返回入门路线](../README.md#第一次阅读)
