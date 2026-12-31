---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 的自定义智能体可以根据任务或领域创建专用 AI 助手。智能体文件位于存储库的 `.github/agents`，其中可以定义无障碍、安全、测试等领域的职责、最佳实践和编码模式。

自定义智能体与智能体技能互补：自定义智能体负责工作流和协作，技能提供具体工具或操作。

## 场景

Tailspin Toys 希望实现可开关的高对比度模式，以改善文本和背景之间的对比度。项目已有无障碍自定义智能体，可用于指导 Copilot 实现。

## 审查无障碍智能体

打开 `.github/agents/accessibility.md`，审查：

- YAML frontmatter 中的 `name` 和 `description`，
- 无障碍核心职责，
- 最佳实践和常见陷阱，
- HTML、CSS 和 JavaScript 示例。

> [!CAUTION]
> 自定义智能体的 frontmatter 必须包含 `name` 和 `description`。

## 创建并分配议题

1. 在存储库中创建标题为 `Add high contrast mode to website` 的议题。
2. 在描述中说明需要切换控件，并使用浏览器 local storage 持久化设置。
3. 在 **Assign to Copilot** 对话框中选择 **Accessibility agent**。
4. 选择 **Assign**，让 Copilot 在后台工作。

## 总结

你已了解如何使用自定义智能体将团队专业知识整理为可复用指导，并将任务分配给专用智能体。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
