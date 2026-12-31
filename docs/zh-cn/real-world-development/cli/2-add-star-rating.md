---
title: "第 2 课 - 添加星级评分：快速实现"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审查，并合并为第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试了对话，可以开始修改项目了。先保持改动小而明确：游戏数据中已有星级评分，游戏详情页也会显示，但首页游戏卡片尚未展示。你将请智能体显示评分、审查修改并合并为第一个拉取请求。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话，
- 请智能体修改项目中的小功能，
- 使用 `/diff` 审查修改，
- 运行应用，在转发的浏览器中确认修改，
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，详情页已经会显示。首页游戏卡片只显示标题、类别、出版商和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是适合首次会话的独立小改动。

## 对话的组成

**对话**是你与 Copilot CLI 协作完成任务的地方。与 Copilot app 不同，普通 CLI 对话使用终端当前检出的存储库和 Git 分支，不会创建专用工作树。保存的对话可让你稍后继续讨论，而文件和分支仍是磁盘上的普通 Git 状态。

一次对话中会看到：

- 你的提示和智能体的响应，
- 智能体探索和编辑文件时产生的工具活动，
- 可使用 `/diff` 检查的修改。

## 开始对话并请求修改

让我们开启新对话，实现功能。

1. 返回 Codespace。
2. 如果终端未从上一课保持打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保开启新会话。
5. 使用以下提示请求修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件并创建必要代码。你已经使用 Copilot CLI 添加了新功能！

## 审查差异

即使是小改动，所有 AI 生成的修改在合并前都应审查。

1. 输入 `/diff` 并检查每个已修改文件。
2. 确认卡片在评分存在时显示数值，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了两种状态。
4. 审查 Copilot运行的检查结果，并要求修复任何失败。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性。实际代码可能有所不同，应审查行为，而不是期待某个精确实现。

## 检查修改

不要只阅读代码就假定它可用。让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片以 5 分制显示评分。
4. 回到 Copilot，请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已经创建，现在可以创建拉取请求（PR）将新代码合并到项目。

1. 请默认智能体提交修改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL 打开 PR。
4. 审查修改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 发布了第一个修改。具体来说，你：

- 在功能分支上开始了一次聚焦的 Copilot 对话，
- 指示智能体修改游戏卡片，
- 使用 `/diff`审查修改，
- 运行应用，在转发的浏览器中确认星级评分，
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选议题开始并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
