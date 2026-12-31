---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 切换为智能体模式后，它会自主探索代码库、提议修改、编辑文件并运行命令。由于这项工作会在你的机器上实时发生，VS Code 中的 Copilot Chat 会逐步显示每次工具调用和每项文件修改。你可在聊天中逐项审查差异、接受或拒绝修改，并通过后续提示引导对话，在不离开编辑器的情况下完善或扩展工作。

在本练习中，你将：

- 实时监控无障碍智能体的工作，
- 审查并接受提议的文件修改，
- 在会话进行中引导智能体添加浅色模式切换。

## 场景

[练习 4][previous-lesson]使用的无障碍自定义智能体正在实现高对比度模式。工作进行中，设计团队提出了新增要求：希望为不习惯默认深色主题的用户增加浅色模式切换。无需从头开始新对话，你将引导现有会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 会显示智能体执行的每一步，包括探索的文件、运行的命令和提议的修改。每项文件修改会以内联方式显示差异及 **Keep** / **Undo** 控件。

1. 返回练习 4 使用的 Copilot Chat。
2. 智能体工作时，滚动聊天记录查看工具调用。你会看到文件读取、文件修改以及要求运行的终端命令。
3. 智能体提议文件修改时，差异会以内联方式显示：
   - 选择 **Keep** 接受修改。
   - 选择 **Undo** 撤销修改，让智能体重新尝试。
4. 也可打开聊天顶部的 **Files changed** 指示器，查看本次会话修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你愿意执行的命令。

5. 等待智能体完成高对比度模式实现；完成后应会看到一条总结所做修改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已实现后，你将在同一对话中继续添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留之前工作的全部上下文，包括修改的组件、使用的样式方式和 local storage 模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从当前状态继续，探索已完成的修改，并提议浅色模式的新增内容。
3. 每项新增修改落地后都要审查，操作与高对比度模式相同：对差异选择 **Keep** 或 **Undo**。
4. 如果智能体偏离预期，例如试图以不希望的方式重构切换 UI，可选择聊天输入框旁的 **Stop** 按钮停止，然后发送澄清后的后续消息。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示调整工作（“简化 CSS，使用 CSS variables，不要重复选择器”）、纠正方向（“不要添加第三个切换控件，把浅色模式集成到现有设置面板中”），或扩展范围（“还要为两个切换控件添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体涉及的全部内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查修改文件的完整列表，应包括 Astro 组件、样式及相关测试。
3. 打开几个修改后的文件，逐项检查差异。确认自定义智能体的无障碍模式已体现，例如 ARIA 属性、键盘导航、语义化 HTML 和 local storage 持久化。
4. 满意后，从 Source Control 面板暂存并提交修改；将在[下一课][next-lesson]发布它们。

## 总结和后续步骤

你使用 Copilot Chat 智能体模式监控并引导了进行中的会话：逐项审查文件修改、接受或拒绝修改，并发送后续提示，在不丢失上下文的情况下扩展工作。

本课介绍了：

- 实时监控智能体工作，
- 接受或拒绝每项文件修改，
- 使用后续提示在会话中途引导智能体。

在[下一课][next-lesson]中，你会将无障碍工作发布为拉取请求，并审查本地自定义智能体在实验中产生的修改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
