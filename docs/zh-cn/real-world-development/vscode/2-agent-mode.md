---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用程序最简单的更新通常也需要修改多个文件并执行测试等操作。开发流程通常包括查找所需文件、进行修改、运行测试、调试并找出遗漏文件，然后再次更新，循环往复。

这正是 Copilot 智能体模式发挥作用的地方。

Copilot 智能体模式在 IDE 中的行为更自主：它会探索现有项目结构、执行必要更新、运行测试等任务，并自动修复发现的问题。接下来，你将了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，智能体模式和 cloud agent 面向两种不同体验。智能体模式在 IDE 中执行任务，反馈和交互速度快；cloud agent 的定位是异步协作的结对程序员，通过议题和拉取请求与团队成员协作。

在本练习中，你将了解：

- Copilot 智能体模式如何探索项目、识别相关文件并协调修改。
- GitHub Copilot 智能体模式如何在用户界面和数据层实现新功能。
- 如何在合并到代码库之前审查 Copilot 智能体模式生成的修改和测试。

## 场景

随着游戏数量增加，你希望用户能够按类别和出版商筛选。上一练习已添加发布者辅助函数，现在将使用 Copilot 智能体模式补全数据层、用户界面和测试工作。

## 运行 Tailspin Toys 网站

开始修改之前，先探索 Tailspin Toys 网站，了解当前功能。

该网站是面向开发者主题桌游的众筹平台，可列出游戏并显示详情。它是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；不存在独立后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，小范围交互则通过使用标准 DOM API 的 Astro `<script>` 实现。

### 启动网站

为方便运行网站，仓库提供了 `npm run dev` 任务，可启动单体 Astro 开发服务器。

1. 返回 Codespace；上一练习完成后应已返回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，应会看到类似以下横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果浏览器打开提示，询问是否打开 `http://localhost:4321`，请选择对话框中的 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的 Astro 服务器地址 `http://localhost:4321`，在浏览器中打开网站。

> [!NOTE]
> 在 Codespace 中，从终端选择 localhost 链接会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是宿主 Codespace 中网页服务器的私有隧道！

### 浏览网站

网站运行后，可浏览其功能。主要功能包括：

- **主页**：按标题、图片和描述列出桌游。
- **游戏详情页**：选择游戏后，会进入包含标题、描述、出版商和类别等信息的详情页。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习之前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新的对话。不同练习的模式和模型选择可能有所不同；相关步骤会在需要时说明。

网站的初始实现已经可用，但我们希望通过增加新功能来增强它。先浏览待办事项。从模板设置项目时，议题待办事项已自动创建；请 Copilot 显示这些议题。

1. 在 Chat 智能体下拉列表中选择 **Agent**。**Agent** 智能体会自主规划并跨文件实现修改、运行终端命令和调用工具。

   ![显示 Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会的作者并未暗示偏好某个模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此文档中予以说明。希望代码建议足够一致，以确保良好的体验。但由于大语言模型具有概率性，你看到的建议可能与说明不同，这是正常且预期的现象。

> [!NOTE]
> 由于大语言模型具有概率性，Copilot 使用的 MCP 命令可能不同，但仍应能够完成任务。

3. 向 Copilot 发送以下提示，查看存储库中的议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 运行列出议题的命令。
5. 审查生成的议题列表。

注意 Copilot 已根据对用户最有帮助的议题对待办事项进行了优先级排序。

## 审查指令文件

在让智能体生成代码之前，建议审查将为其提供项目上下文的指令文件。你将使用 [用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) 指令文件，其中包含添加网站功能时应遵循的上下文。

1. 在 Codespace 中导航到 `.github/instructions/ui.instructions.md`。
2. 注意其中关于添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍访问原则。
   - 指向特定文件类型指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件以及项目中的文件。路径相对于指令文件的位置，因此可实现复用、拆分复杂指令并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要进行三项更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页面，引入筛选 UI。

此外，合并代码之前必须运行测试并确保通过。Copilot 智能体模式可以为你执行这些任务。

1. 可以继续当前对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat 智能体下拉列表仍然选择 **Agent**。

   ![显示智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 确保仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，请 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何开始探索项目、定位所需功能相关的文件，找到数据层辅助函数、UI 和测试后，开始修改文件并运行测试。

   ![显示 Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件和运行测试等任务。根据任务复杂度和代码库规模，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。工作完成后，每项修改都会提供 **Keep** 或 **Undo**，无需在处理中逐项选择。

7. 当 Copilot 提示时，选择 **Continue** 运行测试。

   ![显示 Copilot Chat 对话框询问是否运行测试的截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会短暂停顿，甚至出现测试失败。这是正常现象！Copilot 会在代码生成和测试之间迭代，直到完成任务且未发现错误。

   ![显示 Copilot 智能体模式完整 Chat 会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 无论是 Copilot 还是其他 AI 工具，审查生成的代码始终很重要。

10. 返回正在运行的网站的浏览器标签页，体验新增功能！
11. 确认一切正常且已审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！在本练习中，你探索了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能。你了解到：

- GitHub Copilot 智能体模式可在用户界面和数据层实现跨文件功能。
- Copilot 智能体模式可探索项目、识别相关文件并协调修改。
- 合并代码库之前，应审查 Copilot 智能体模式生成的修改和测试。

现在，让我们[使用 Playwright MCP 服务器测试你的功能][next-lesson]并为它创建拉取请求。

### 附加探索练习：实现分页

随着游戏数量增加，可能需要启用分页。使用本练习学到的技能，提示 Copilot 更新网站以实现分页。可考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 决定如何实现分页、是否允许用户选择页面大小或固定每页数量。
- 编写提示时，为 Copilot 提供清晰的实现指导。
- 可能需要与 GitHub Copilot 迭代修改并补充上下文；这也是与 Copilot 协作的正常流程。

## 资源

- [Copilot ask、edit 和 agent 模式：作用及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
