# Computer Use

Computer Use（计算机操作）通常指模型结合屏幕等界面观测，提出点击、输入、滚动等动作，再由运行环境执行并返回新观测的能力。[参考：Claude — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)

**看见界面、选择动作、实际执行，再看看发生了什么。**

## 动作之后，重新观察

<p align="center">
  <a href="imgs/computer-use.webp"><img src="imgs/computer-use.webp" alt="通过最新截图观察界面，模型选择点击或输入，运行环境执行后重新截图并检查变化" width="680" /></a>
</p>

<p align="center"><sub>图 1：点击已发出不等于任务完成；新观测用于判断动作是否产生预期变化。</sub></p>

例如，Agent 看到桌面软件中的“导出”按钮，提出点击。点击后可能打开设置窗口、出现报错，也可能没有反应。只有重新观察，才知道下一步该输入路径、处理提示，还是调整操作。

## 同一个位置，不一定还是同一个对象

窗口移动、缩放、滚动、焦点变化或延迟弹窗，都会影响动作。旧截图上的坐标可能已经过时；截图若缩放过，还需要正确处理观测坐标与实际屏幕坐标的对应关系。

不要把连续点击当成默认补救。先确认当前界面和前一次操作结果，再决定是否继续。

## 与 API、浏览器自动化怎么配合

| 接口 | 主要依据 |
| --- | --- |
| API / SDK | 明确的参数与结构化返回 |
| 浏览器自动化 | 页面结构、元素属性或浏览器控制接口 |
| Computer Use | 屏幕观测与界面动作 |

同一个任务可以组合使用它们，按覆盖能力与可核验性选择。模型能看到按钮，也不代表获得了点击该按钮的授权；权限与运行环境约束仍然有效。

## 参考文献

1. Anthropic：[Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)。截图、动作执行、坐标与工具反馈的官方实现说明，核验于 2026-12-25。

## 关联阅读

[浏览器自动化](浏览器自动化.md) · [工具结果与错误处理](工具结果与错误处理.md) · [安全权限与执行隔离](../11_安全权限与执行隔离/README.md)

[返回工具调用与外部连接](README.md)
