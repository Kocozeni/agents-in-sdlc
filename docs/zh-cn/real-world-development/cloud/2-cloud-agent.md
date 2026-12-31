---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都需要处理技术债务，例如未解决的安全问题、需要更新的遗留代码，或因时间不足而长期搁置在待办事项中的功能请求。GitHub Copilot cloud agent 可以异步更新代码和添加功能。它完成工作后会生成供开发人员审查的草稿 PR。

本课中，你将：

- 自定义代码生成环境，
- 确保操作安全，
- 理解清晰限定范围的议题的重要性，
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 的首版实现缺少文档，设计团队还希望游戏详情页展示相关游戏，作为用户体验验收测试的初始实现。

## Cloud agent 简介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以在后台执行任务。分配 GitHub议题后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始工作；完成后会在 PR 中通知你。

## 范围明确的指令

请务必清晰定义任务：即使看似简单的操作，在深入分析后也可能很复杂。使用分阶段任务、明确验收标准并持续审查。

## 自定义指令

审查 `.github/copilot-instructions.md` 和 `.github/instructions/unit-tests.instructions.md`，确认 TypeScript、TSDoc 和测试约定，后续可观察它们对 PR 的影响。

## 环境设置

Cloud agent 使用 [GitHub Actions][github-actions]运行工作流。可通过 `.github/workflows/copilot-setup-steps.yml` 自定义环境，例如安装 Node.js、项目依赖、浏览器和数据库。

自定义工作流应包括：

- 检出代码，
- 安装依赖，
- 安装 Playwright Chromium，
- 创建并填充本地数据库。

## 创建议题并分配

在 GitHub 存储库中创建标题为 `Code lacks documentation` 的议题，描述需要为函数和方法添加 TSDoc 文档注释，并将议题分配给 Copilot。选择右侧的 **Assign to Copilot** 完成分配。

接着创建第二个议题，要求在游戏详情页显示相关游戏，包括：

- 在 `src/lib/` 中添加数据访问辅助函数，
- 在详情页显示相关游戏，
- 处理没有相关游戏的情况，
- 为辅助函数添加单元测试，
- 创建 PR 前确保全部测试通过。

## 审查工作

Copilot 会在后台创建环境、规划并执行任务。可以在 PR 或会话中查看进度，完成后审查它生成的代码。

## 总结

你已了解 cloud agent 如何异步执行任务、如何使用自定义指令以及如何分配清晰范围的议题。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[github-actions]: https://docs.github.com/actions
