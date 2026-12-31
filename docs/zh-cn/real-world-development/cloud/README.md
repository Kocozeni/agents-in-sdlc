---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) 让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配工作，cloud agent 会在后台接手任务：探索存储库、修改内容并创建拉取请求，期间你可以处理其他事情。

在本研讨会中，你将添加 cloud agent 会遵循的自定义指令，分配一个 GitHub 议题并让智能体完成实现。你会审查并使用自定义智能体塑造其方法，在智能体仪表板中监控和引导会话，最后审查拉取请求并迭代处理结果。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 前置条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加 cloud agent 会遵循的自定义指令 |
| [2. Cloud agent][ex2] | 异步智能体 | 将议题分配给 Copilot cloud agent |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代处理][ex5] | 审查 | 审查拉取请求、迭代 Copilot 的工作并选择后续步骤 |

## 前置条件

参加本研讨会之前，请确保具备以下条件：

- [ ] 已拥有 GitHub 帐户，并启用有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为帐户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费计划？经验证的学生可以通过 [GitHub Education][callout-student-plan-education] 免费获得 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以使用该计划完成所有练习。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent 可用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**；Copilot Free 除外。使用 Copilot Business 或 Enterprise 时，组织管理员必须为组织启用该功能。

> [!NOTE]
> 本工作流不包含 MCP。如需结合 Copilot 使用 MCP 服务器，请参阅 [CLI 工作流](../cli/) 或 [VS Code 工作流](../vscode/)。

## 开始

**[从练习 0：前置条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
