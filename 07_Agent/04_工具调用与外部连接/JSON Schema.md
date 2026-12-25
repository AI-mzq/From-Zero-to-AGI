# JSON Schema

JSON Schema 是描述 JSON 数据结构与约束的声明式语言，可用于规定工具参数的类型、字段、必填项和取值范围。[参考：JSON Schema 官方文档](https://json-schema.org/understanding-json-schema/reference/object)

**它检查“填得合不合格式”，不替你判断“该不该这样做”。**

## 一份最小参数约束

例如，读取文档工具只接受路径和最多读取的行数：

```json
{
  "type": "object",
  "properties": {
    "path": {"type": "string", "minLength": 1},
    "max_lines": {"type": "integer", "minimum": 1, "maximum": 200}
  },
  "required": ["path", "max_lines"],
  "additionalProperties": false
}
```

这里要求两个字段都存在，`path` 是非空字符串，`max_lines` 是 1～200 的整数，并且不接受额外字段。

只把字段放进 `properties`，不等于它自动成为必填项；必填还需由 `required` 等规则表达。

## 能检查什么，不能检查什么

| 问题 | 这份 Schema 能否判断 |
| --- | --- |
| 行数是否超出 200 | 能 |
| 是否漏传路径 | 能 |
| 文档是否真实存在 | 不能，需要文件系统检查 |
| 当前用户是否可以读取 | 不能，需要权限校验 |
| 这份文档是否适合当前任务 | 不能，需要结合目标判断 |

不同模型接口只支持 JSON Schema 的部分能力时，要按其支持范围定义参数；写入了约束，也要确认生成端与执行端实际采用了它。

## 参考文献

1. JSON Schema：[Object](https://json-schema.org/understanding-json-schema/reference/object)。`properties`、`required` 与额外属性的规则。
2. JSON Schema：[Numeric types](https://json-schema.org/understanding-json-schema/reference/numeric)。整数及上下界约束。

## 关联阅读

- 看参数出现在怎样的调用中：[Function Calling](Function%20Calling.md)。
- 补齐格式之外的用途与业务条件：[工具描述](工具描述.md)。

[返回工具调用与外部连接](README.md)
