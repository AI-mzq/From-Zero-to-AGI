# API 与 SDK

API（Application Programming Interface）是软件组件之间约定的交互接口；SDK（Software Development Kit）是用于特定平台或服务开发的一组工具和库，常会封装 API 调用。[参考：MDN — API](https://developer.mozilla.org/en-US/docs/Glossary/API)、[SDK](https://developer.mozilla.org/en-US/docs/Glossary/SDK)

**API 规定怎么交互，SDK 帮程序更方便地完成这些交互。**

## 同一个查询，两种写法

某个服务提供“读取文档”的 HTTP API，程序可以直接构造请求，也可以通过 SDK 的 `client.documents.get(...)` 一类方法调用。方法名这里只是示意，实际以服务文档为准。

| 方式 | 通常要处理什么 |
| --- | --- |
| 直接调用 API | 请求地址、参数、认证、响应与错误 |
| 使用 SDK | 用库的方法构造调用，按库的约定处理对象与异常 |

API 不一定是网络接口，本地库的函数也可以提供 API。SDK 也不只是一个函数，可能还包含示例、开发工具和辅助组件。

## Agent 怎样使用它们

模型选择工具时，通常只需要了解任务涉及的操作。开发者可以把一个适合任务的操作封装成工具，让模型看到清楚的名称、参数与返回约定，执行端再调用 API 或 SDK。

SDK 不会自动补齐授权，也不会消除版本差异、限流或网络错误。需要查看它是否默认重试、怎样处理分页，以及返回的是最终结果还是异步任务标识。

有明确的结构化接口时，可以减少对界面布局的依赖；但仍要核对它是否覆盖目标功能、结果是否可验证。

## 参考文献

1. MDN：[API](https://developer.mozilla.org/en-US/docs/Glossary/API)。软件接口的基本定义。
2. MDN：[SDK](https://developer.mozilla.org/en-US/docs/Glossary/SDK)。开发工具包与 API 的区别。

## 关联阅读

- 把已有软件接口封装为模型可请求的能力：[Function Calling](Function%20Calling.md)。
- 比较结构化接口与网页操作：[浏览器自动化](浏览器自动化.md)。

[返回工具调用与外部连接](README.md)
