# Function Calling

Function Calling（函数调用）是模型根据工具定义，生成函数名称与参数等调用信息的接口能力；实际函数通常由应用程序执行，再将结果返回模型。[参考：Mistral — Function Calling](https://docs.mistral.ai/inference/conversations/function-calling)

**模型说“请调用这个函数”，不等于函数已经运行。**

## 从请求到真正执行

<p align="center">
  <a href="imgs/function-calling.webp"><img src="imgs/function-calling.webp" alt="模型提出工具名与参数，运行时检查参数和权限后执行外部工具，再将结果关联原调用返回模型" width="680" /></a>
</p>

<p align="center"><sub>图 1：模型提出调用请求，运行时执行获准操作，结果再返回供后续决策使用。</sub></p>

你问“读取项目说明里的安装要求”，模型可能提出这样的请求：

```json
{
  "id": "call_01",
  "name": "read_document",
  "arguments": {"path": "README.md"}
}
```

这是便于理解的示意格式，不是统一 API 格式。执行端仍需找到对应函数、校验路径与权限、读取文件，并用调用标识关联结果。

拿到结果后，模型才能据此回答或继续调用。部分平台也会托管某些工具的执行，因此要看具体工具由谁实现、在哪里运行。

## 与结构化输出有什么区别

结构化输出约束回答的格式；Function Calling 表达一次外部能力调用。即使都使用 JSON，生成“答案字段”与请求“读取文件”承担的职责不同。

参数格式正确也不代表操作合理。模型仍可能选错文件、误解单位，执行端不能跳过业务校验。

## 参考文献

1. Mistral：[Function Calling](https://docs.mistral.ai/inference/conversations/function-calling)。工具定义、调用生成、执行与结果回传的官方流程，核验于 2026-12-25。
2. Schick 等：[Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761)，2023。研究模型如何选择 API、生成参数并利用返回结果，不是特定 Function Calling 接口规范。

## 关联阅读

[工具描述](工具描述.md) · [JSON Schema](JSON%20Schema.md) · [工具结果与错误处理](工具结果与错误处理.md)

[返回工具调用与外部连接](README.md)
