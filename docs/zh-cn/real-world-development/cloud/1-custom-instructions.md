---
title: "练习 1 - 自定义指令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

上下文是使用生成式 AI 时的关键。[指令文件][instruction-files] 可向 Copilot 说明不仅要做什么，还要如何完成。

本练习中，你将：

- 浏览存储库自定义指令和路径限定指令文件，
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

## 指令文件

Tailspin Toys 的开发实践包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 文档应以 TSDoc 文档注释形式添加到代码。
- 每个文件开头应添加说明文件用途的注释块。

指令文件分为：

- `.github/copilot-instructions.md`：向存储库的所有请求提供项目级上下文。
- `.github/instructions/*.instructions.md`：通过 `applyTo` 限定特定任务或文件类型。

## 浏览项目指令

打开 `.github/copilot-instructions.md`，留意 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。再打开 `.github/instructions`，浏览 Astro、Drizzle、测试等指令文件。

> [!NOTE]
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 都会使用存储库级指令和带 `applyTo` 的路径限定指令。

## 添加新标准

创建分支：

```bash
git checkout -b custom-instructions-cloud
```

在 `.github/copilot-instructions.md` 的 **Code formatting requirements** 下添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件。

## 提交、推送并合并指令更新

Cloud agent 会从议题所指向的分支读取指令。暂存并提交更新：

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

在 github.com 创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习分配议题时，cloud agent 会读取这些指令。

> [!TIP]
> 如果该研讨会允许直接修改 `main`，也可跳过分支步骤直接提交，但分支步骤更能体现真实项目流程。

## 总结

你已了解指令文件如何向 Copilot 提供上下文，并在存储库中添加了 TSDoc 和文件注释头标准。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
