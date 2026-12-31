---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门针对开发流程中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents` 文件夹中定义 Markdown 文件，可以为 Copilot 提供专注的指令、最佳实践、编码模式和领域知识，引导它更有效地完成特定工作。团队可以将专业知识整理为可复用智能体，例如强制遵守 [WCAG][wcag] 合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可放在全局 `~/.copilot/agents` 中。每个文件至少包含 `name` 和 `description` 字段的 YAML frontmatter，随后是定义智能体行为、专长和指令的 Markdown 提示。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有一定重叠；两者主要由 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体**是工作者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可协调技能乃至其他智能体完成工作。本实验中，无障碍自定义智能体会依据无障碍指南审查和更新网站；执行过程中，它可能调用拉取请求流程技能或运行并管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一“正确”方式。与其他 AI 工作一样，应进行测试和迭代，以适配具体环境和场景。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。近期用户反馈指出，有些用户认为当前深色主题难以阅读，因为文本与背景之间的对比度不足。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

因为无障碍访问至关重要，你希望尽快实现该功能；接下来将使用自定义智能体生成实现。

在本练习中，你将：

- 审查现有的无障碍自定义智能体，
- 在 Copilot Chat 中使用该智能体实现高对比度模式。

## 审查无障碍自定义智能体

项目已为你创建无障碍自定义智能体。下面审查其内容，以了解它如何指导 Copilot。

返回 Codespace，打开终端，并切换到基于 `main` 的新分支进行无障碍工作（练习 3 的筛选 PR 应保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter 中必须包含 `name` 和 `description`。

3. 扫描并审查后续章节，其中包含：
   - 创建无障碍网站时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 底部的智能体下拉列表中显示 `.github/agents` 中定义的所有自定义智能体。选择自定义智能体后，可将聊天会话限定在该智能体的指令和工具范围内。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习之前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新对话。不同练习的模式和模型选择可能有所不同；相关步骤会在需要时说明。

1. 如果尚未选择，在 Chat 智能体下拉列表中选择 **Agent**。

   ![显示智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 在聊天视图底部选择智能体下拉列表（其中显示当前智能体；默认是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 会开始工作：探索代码库、提议修改并应用到项目文件。每项修改都会在聊天中以内联方式显示文件路径和差异。
6. 修改落地后，**Files changed** 指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会对存储库进行实际修改，包括编辑现有的 Astro 组件、CSS 和相关测试。

下一练习中，你将审查并引导正在进行的工作。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]，即针对特定任务和领域定制的专用 AI 助手。借助自定义智能体，可将团队的专业知识和标准整理为可复用智能体，引导 Copilot 更有效地完成特定类型的工作。

你了解了：

- 如何定义自定义智能体，
- 如何在 Copilot Chat 智能体模式中使用自定义智能体。

接下来，你将[监控并引导智能体的工作][next-lesson]：审查实时发生的修改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
