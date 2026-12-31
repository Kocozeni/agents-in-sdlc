---
title: "第 4 课 - 自定义指令"
description: "为 Tailspin Toys 添加项目级 Copilot 指令，并观察后续代码生成如何遵循这些约定。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot 可以读取存储库中的指令文件，并据此遵循项目约定。本课将自定义指令添加到 Tailspin Toys，使用相同提示前后进行对比，并提交更新供后续工作使用。

## 场景

项目团队已有编码和文档标准，但 Copilot 不一定会自动得知这些要求。你将把约定记录在 `.github/copilot-instructions.md` 和适用范围明确的指令文件中。

## 了解指令文件

存储库级指令适用于整个项目；路径限定指令可通过 `applyTo` 前置数据只适用于特定文件或文件类型。

在 Copilot CLI 中审查项目附带的指令文件：

- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`

确认它们说明了数据层、测试、UI、编码标准和文档要求。

## 更新前先运行提示

打开 Copilot CLI，并发送与后续相同的代码生成提示。先观察现有指令下的输出，再进行修改。

```plaintext
Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
```

审查生成结果，记录缺少的文档注释或文件注释头。

## 添加存储库标准

在 `.github/copilot-instructions.md` 的 **Code formatting requirements** 附近添加以下规则：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件。然后在新对话中重新发送相同提示，并比较结果。

## 提交修改

审查差异并运行相关检查。确认通过后提交指令和生成的代码：

```bash
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin <branch-name>
```

然后创建并合并拉取请求，使更新后的指令成为后续练习的基础。

## 总结

你已了解 Copilot 如何读取项目指令，并添加自定义指令来强化文档和编码标准。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../6-mcp/
