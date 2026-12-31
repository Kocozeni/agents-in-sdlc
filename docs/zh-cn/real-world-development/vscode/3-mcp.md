---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚刚使用智能体模式构建了筛选功能。创建拉取请求之前，应确认它在浏览器中确实有效。无需亲自逐页操作，你可以连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP 服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP 服务器添加到工作区，
- 请 Copilot 使用该服务器在浏览器中手动测试筛选功能，
- 发布分支并为筛选功能创建拉取请求。

## 什么是模型上下文协议（MCP）？

智能体模式可以触及编辑器之外的资源，能力会大幅提升。模型上下文协议（MCP）为 Copilot 提供了与外部工具和服务通信的标准方式。

![展示智能体模式内部工作方式及其如何与上下文、大语言模型和工具交互的示意图，包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) 让 AI 智能体能够与外部工具和服务通信。借助 MCP，AI 智能体可以实时与外部工具和服务通信，获取最新信息（使用资源）并代表你执行操作（使用工具）。

这些工具和资源通过 MCP 服务器访问；它充当 AI 智能体与外部工具和服务之间的桥梁。MCP 服务器负责管理与现有 API 或本地工具（如 npm 包）等外部工具的通信。每个 MCP 服务器代表一组可供 AI 智能体访问的工具和资源。

常见的现有 MCP 服务器包括：

- **[GitHub MCP 服务器](https://github.com/github/github-mcp-server)**：通过 API 管理 GitHub 存储库，可创建新存储库、更新现有存储库以及管理议题和拉取请求。
- **[Playwright MCP 服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化能力，可导航网页、填写表单和选择按钮。

还有许多其他 MCP 服务器可用于访问不同工具和资源。GitHub 提供 [MCP 注册表](https://github.com/mcp)，以增强生态系统的可发现性和贡献便利性。

> [!CAUTION]
> 就安全性而言，应像对待项目中的任何其他依赖项一样对待 MCP 服务器。使用前请仔细审查源代码、验证发布者并考虑安全影响。仅使用可信的 MCP 服务器，并谨慎授予对敏感资源或操作的访问权限。

## 审查 MCP 配置

`.vscode/mcp.json` 文件配置此 VS Code 工作区可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 应会看到已配置的 `github` 服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github` 条目随项目模板提供，因此 Copilot 能在上一练习中读取待办事项。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需本地安装；VS Code 会通过 HTTP 连接，首次使用工具时会通过 GitHub 完成身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控制的浏览器，正是测试功能所需的工具。

1. 在 `.vscode/mcp.json` 中的 `github` 条目旁添加 `playwright` 条目，使文件如下所示：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 会通过运行 `npx @playwright/mcp@latest` 在本机启动它。`--headless` 标志让 Playwright 在无可见窗口的情况下运行浏览器；由于 Codespace 没有桌面环境，这是必需设置。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 执行端到端测试，因此 Playwright 所需的浏览器通常已安装。如果 Copilot 报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会按需启动 MCP 服务器；首次需要服务器工具时，VS Code 会启动它并请求确认信任。

1. 在 `.vscode/mcp.json` 的 `playwright` 条目上方选择 **Start** 操作，立即启动服务器并确认配置正确。
2. 如果 VS Code 要求确认是否信任服务器，请审查配置并选择信任。

手动启动是可选操作；如果跳过此步骤，VS Code 会在下一步首次需要工具时启动服务器并提示信任。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]提供可由 Copilot 驱动的真实浏览器。Copilot 可打开页面、导航、应用筛选并读取结果，而无需你亲自逐步操作。

Playwright MCP 服务器依据页面的[无障碍树][playwright-mcp-server]工作，而不是依赖截图。这意味着智能体会像辅助技术一样根据结构化、带标签的元素（按钮、链接、列表项）进行推理，因此一次功能检查也可作为轻量级无障碍检查。

服务器连接且应用运行时，请 Copilot 棧验刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器，逐步执行并报告结果。请将摘要与议题中的验收标准对照；若发现异常，可提出后续问题或要求 Copilot 修复代码，再创建拉取请求。

> [!NOTE]
> 测试时应用必须运行在 `http://localhost:4321`。如果已停止开发服务器，请先启动，再发送提示。首次使用 Playwright MCP 服务器时可能需要下载浏览器；缺少浏览器时，请让 Copilot运行 `npx playwright install chromium`。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求（PR）供团队审查。首先发布 `filtering-vscode` 分支。

1. 在 Codespace 中打开 **Source Control** 面板，并审查 Copilot 的修改。
2. 选择 **+** 图标暂存修改。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示已修改内容的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish** 将分支推送到存储库。

## 创建拉取请求

可通过 github.com 或 GitHub 命令行界面（CLI）创建拉取请求。既然已经使用 GitHub Copilot，就让它代为创建 PR，并查找相关议题建立关联。

1. 打开 Copilot Chat 面板，选择 **New Chat** 开始新会话。
2. 确保智能体下拉列表中选择 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 请 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时可能会提示通过 GitHub 完成身份验证，请按提示授权。
5. 观察 Copilot 如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot 生成的链接审查拉取请求，但暂时**不要合并**。

## 总结和后续步骤

恭喜！在本练习中，你：

- 了解了模型上下文协议（MCP）以及 MCP 服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP 服务器添加到工作区，
- 使用它在浏览器中手动测试筛选功能后再发布，
- 发布分支并为筛选功能创建拉取请求。

你使用 MCP 服务器*测试*了功能；但 MCP 只是扩展 Copilot 的一种方式。接下来，让我们[创建自定义智能体][next-lesson]，为无障碍审查等专注任务提高效率。

## 资源

- [什么是 MCP以及为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [GitHub MCP 服务器][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
