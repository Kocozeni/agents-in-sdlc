---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

上下文是使用生成式 AI 时的关键。如果任务必须以特定方式完成，或者 Copilot 应了解某些背景信息，就需要确保这些上下文可供 Copilot 获取。[指令文件][instruction-files] 是其中的重要方式，可指导代码生成。

在本练习中，你将：

- 了解存储库自定义指令和路径限定指令文件如何向 Copilot 提供项目上下文、编码规范和文档标准，
- 在*现有*指令下生成第一个筛选数据切片（发布者辅助函数），
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准，
- 再次运行相同提示，观察生成代码采用新标准，
- 将指令更新和筛选切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全符合你设定的所有标准。Copilot 不具有确定性。本练习的重点是观察更新指令后行为变化的趋势，而不是逐字符匹配输出。

## 指令文件

### 场景

与优秀的开发团队一样，Tailspin Toys 也制定了开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- 用户界面应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释将文档添加到代码中。
- 每个文件开头应添加注释块，说明该文件的用途。

通过指令文件，你可以确保 Copilot 获得所需信息，按照突出显示的实践完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格与要求。它能帮助你获得更相关的建议和代码片段。你可以指定首选编码约定、库，以及希望包含的注释类型。指令既可用于整个存储库，也可用于特定文件类型或任务。

指令文件分为两类：

- `.github/copilot-instructions.md` 是一个指令文件，供存储库中的**所有**请求使用。它应包含项目级信息，例如正在构建的内容概述、项目结构、技术栈、最佳实践和全局规范。
- `.github/instructions/*.instructions.md` 可针对特定任务或文件类型创建，例如 TypeScript 或 Astro、用户界面组件或单元测试。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级指令和带 `applyTo` front matter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件涉及的完整讨论超出了本研讨会的范围。不过，示例项目中的文件展示了典型做法。总体而言：

- 将 `copilot-instructions.md` 中的指令聚焦于项目级指导，例如正在构建的内容、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言。确保指导清晰，并提供代码应当和不应当是什么样子的示例。

不存在唯一正确的指令文件创建方式，就像不存在唯一正确的 AI 使用方式一样；最合适的做法需要通过实验找到。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的指令文件集合。探索本项目中的指令时，你会看到用于多种任务的文件，包括 [UI 更新][ui-instructions] 和 [Astro][astro-instructions]。
>
> Copilot 也能帮助生成指令文件。各个界面的入口略有不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`；本课会在相关位置指出具体入口。
>
> 正在寻找模板或起点？可以探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义指令文件

花一点时间阅读此存储库附带的指令文件：其中有一个核心 `copilot-instructions.md` 和一组用于各类任务的 `*.instructions.md` 文件。请在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导；它适用于你与 Copilot 的交互。
3. 打开 `.github/instructions` 文件夹并浏览其中内容。你会看到针对 Astro 文件、Drizzle 数据层、测试等的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段：它使用一个相对存储库根目录的 glob 来确定指令适用范围。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会匹配。
5. 阅读项目中用于创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。留意其中指向其他指令文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令集拆分为可复用的小文件，并让 Copilot 在生成代码时参考示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 章节记录了项目的编码标准，但尚未要求使用内联文档。下一步，你将添加 TSDoc 文档注释和文件注释头规则。

## 为修改创建分支

先遵循最佳实践，为修改创建分支。

1. 返回前一练习使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令*之前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习之前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始全新的对话。不同练习的模式和模型选择可能有所不同；相关步骤会在需要时说明。

要了解自定义指令的影响，请先在现有指令文件下发送提示。随后更新指令并再次发送相同提示，观察差异。

1. 关闭前一练习中打开的编辑器标签页，使 Copilot 只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放置的位置。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，让 Copilot 应用文件修改。

   ![显示 Chat 视图中智能体选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4.发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目，并应用可能涉及辅助函数及测试文件的代码更新。
6. 注意提议的辅助函数是一个类型化函数：第一个参数为 `db` 客户端，并返回发布者的类型化数组；这是 `.github/instructions/drizzle.instructions.md` 中数据层约定的体现（该指令适用于 `src/lib/*.ts`）。
7. 注意提议的代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，即使未明确要求，也可能添加文档注释。如果发生这种情况也没有问题，更新指令后仍要观察一致性是否改善。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。让我们确保文档化存储库的编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 章节（通常位于第 27 行附近）。注意该章节记录项目编码标准，却没有内联文档规则，这就是生成的辅助函数缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown 指令，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与前一课一样，指令文件可在存储库级别（`.github/copilot-instructions.md`）提供全局指导，也可通过 `*.instructions.md` 针对特定语言、文件类型或任务提供指导。存储库级文件是项目范围标准（例如刚刚添加的文档注释规则）的合适位置。

## 再次运行提示并观察变化

1. 返回 Copilot Chat，并选择 **New Chat** 清空上下文。
2. 重新进入 `src/lib/publishers.ts`，让 Copilot 聚焦正确文件。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意提议的文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意提议的函数现在包含类似以下内容的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将它应用到下一练习所依赖的实际代码中。

## 提交指令并推送分支

指令文件和其他资源一样，可以使用相同的源代码管理流程进行管理。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令确认指令更新和辅助函数修改：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot 为辅助函数基础修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更新（例如测试），也请将这些文件添加到暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求，并将它关联到待办事项中的文档标准议题。此操作可手动完成，也可让已连接到项目的 GitHub 工具代为完成。

> [!NOTE]
> 这是 Copilot 首次为你执行 GitHub 操作。项目模板已将 GitHub 工具连接到工作区，无需额外设置；首次使用某个工具时，VS Code 可能提示登录 GitHub，请根据提示授权。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat，确保智能体选择器中选中 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的议题，并从当前分支创建 PR；PR 应说明已关闭该议题，并说明还添加了用于后续筛选工作的发布者辅助函数基础：

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找议题并创建 PR。
5. 当系统提示 Copilot 执行 GitHub 操作时，审查命令并选择合适的 **Allow**。
6. PR 创建后，请 Copilot 合并 PR，并使用以下提示将本地分支切回 main：

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 在系统提示允许 GitHub 操作和运行 shell 命令时，审查并选择合适的 **Allow**。

你已经借助 GitHub Copilot 创建并合并了拉取请求！

## 总结和后续步骤

你了解了 Copilot 如何从指令文件获取上下文，并在 VS Code 中使用 Copilot Chat 完成以下工作：

- 发送代码生成提示，并观察现有指令下的 Copilot 输出，
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准，
- 再次运行相同提示，观察提议代码采用新标准，
- 将指令更新和辅助函数基础提交到 `main`，供下一练习使用。

接下来，你将在 [智能体模式][next-lesson] 中应用这些指令，让 Copilot 在整个代码库中添加新功能。

## 资源

- [GitHub Copilot 自定义指令][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [awesome-copilot 指令文件集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
