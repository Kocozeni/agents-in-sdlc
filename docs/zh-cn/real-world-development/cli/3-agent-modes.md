---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据议题构建筛选功能，并在交互模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先向项目添加了一个小功能，但较大的修改需要更稳健的流程。GitHub Copilot CLI 旨在融入组织现有流程，确保实现正确且方式得当。本课开始，你将遵循典型的智能体驱动开发流程：从议题出发、使用 Plan 定义方案、以 Autopilot实现、审查代码、验证功能并最终合并。

> [!NOTE]
> 后续功能工作将继续使用同一对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里会采用简化流程，以便聚焦核心概念。

本课中，你将：

- 从 GitHub 议题开始新的 Copilot 对话，
- 在 Plan 模式中定义需求，
- 使用 Autopilot 模式实现新功能，
- 审查代码，
- 在转发的浏览器中手动验证功能。

## 场景

Tailspin Toys 的目录不断扩大，访问者需要按类别和出版商缩小游戏范围。待办事项议题描述了功能，但类别组合等细节需要在编码前达成共识。你将使用 Plan 模式解决这些决策，再以 Autopilot 安全地授权实现。

## 后台流程

向开发流程引入 AI 编码智能体不会改变基本原则，反而会使这些原则更加重要。大多数开发流程类似：

1. 从描述所需工作的议题开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 团队审查并通过持续集成后合并代码。

> [!NOTE]
> 团队或组织的具体流程可能有所不同，但大多是这一主题的变化。

坚持这一标准流程，可确保 AI生成的代码满足需求，并与手写代码经过相同的验证过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换：

- **Interactive**：你与智能体协作。智能体提出修改并等待输入后继续。
- **Plan**：智能体先创建计划，但不能编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直至任务完成。

先使用 Plan 模式审查计划，再使用 Autopilot 实现。

## 从议题开始

开始筛选工作前，返回 Codespace并确认存储库和终端已准备就绪。

1. 返回 Codespace；若已停止，请先重启。
2. 确认星级评分 PR 已合并。
3. 如终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`并为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd> 两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd>将议题添加到提示并返回 **Session** 标签页。

提示现在会以 `#7`（或类似编号）开头。使用 `#`可将 GitHub议题或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划让你在交给 Copilot 前确定实现功能或任务的方法。对于复杂工作，花时间规划始终是好选择。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式，并确认提示下方的模式指示器显示 **Plan**。
2. 在已添加的议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始构建计划：探索项目并确定最佳方案。

3. Copilot 可能询问筛选功能应如何工作，请根据偏好回答；没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动审查计划。
6. 请 Copilot 修改不符合决策的部分。

## 批准 Autopilot

计划编写并审查完毕后，即可开始实现。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中标注相似的选项。
2. 确认提示下方模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即开始实现，因此务必先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样进行审查并合并。下面同时审查代码和运行网站。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式，确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划期间的决策进行比较。
4. 审查代码后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查输出，并请 Copilot解决所有失败。

## 探索新功能

代码看起来不错，但能运行吗？像之前一样启动应用并通过 Codespaces 转发端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、出版商筛选以及规划中约定的组合。
4. 确认重置和空结果行为符合议题及决策。
5. 返回 Codespace，要求 Copilot 停止已启动的开发服务器。

## 总结和后续步骤

你使用不同对话模式构建并审查了功能。本课中，你：

- 从 GitHub议题开始新的 Copilot 对话，
- 在 Plan 模式中定义需求，
- 使用 Autopilot 模式实现新功能，
- 审查代码，
- 在转发的浏览器中手动验证功能。

接下来，让我们深入了解代码生成方式，确保它遵循文档化实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
