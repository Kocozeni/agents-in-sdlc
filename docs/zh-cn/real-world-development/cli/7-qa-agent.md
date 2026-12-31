---
title: "第 7 课 - 创建 QA 智能体"
description: "创建专门审查变更、运行检查并报告质量问题的自定义 QA 智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

在本课中，你将创建一个定制的 QA 智能体，用于审查筛选功能的实现、测试和无障碍性。

## 创建智能体

在存储库中创建 `.github/agents/qa.agent.md` 或项目约定使用的相应智能体文件，并定义以下职责：

- 审查修改的代码和测试。
- 检查空状态、组合筛选和无效输入。
- 使用项目配置运行检查。
- 报告可复现的问题、影响和建议修复。
- 不未经审查自行合并修改。

## 运行审查

在 Copilot CLI 中选择或引用 QA 智能体，然后要求它审查筛选实现：

```plaintext
Review the filtering implementation and tests. Run the relevant checks, report failures or accessibility concerns, and propose precise fixes. Do not modify files until I approve the plan.
```

审查智能体的发现，区分阻塞问题和建议改进。批准修复后，请智能体应用修改并重新运行检查。

[previous-lesson]: ../6-mcp/
[next-lesson]: ../8-create-pull-request/
