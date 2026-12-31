---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Cloud agent 异步运行，但仍需监控任务并在必要时引导进度。GitHub 上的智能体页面可以查看所有智能体任务、打开的 PR 和会话状态。

## 场景

设计团队希望在高对比度模式之外再添加浅色模式。工作已在进行中，可直接引导活动会话添加该功能。

## 审查任务

在智能体页面中查看任务，确认列表包含：

- 更新代码文档，
- 为游戏生成修改 API，
- 为网站添加高对比度模式。

选择任务并审查其执行步骤，例如检出代码、创建环境、设置 MCP 和完成分配任务。

## 引导活动会话

选择正在添加高对比度模式的会话。在 **Steer active session while Copilot is working** 对话框中发送：

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

按 <kbd>Enter</kbd>发送。Copilot 会确认提示并将其纳入工作流程。

## 总结

你已使用智能体页面监控任务并引导进行中的会话，添加额外功能而无需重新分配任务。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
