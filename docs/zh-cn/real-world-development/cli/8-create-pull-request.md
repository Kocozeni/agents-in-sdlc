---
title: "第 8 课 - 创建拉取请求"
description: "审查完整功能，提交分支并创建可供团队审查的拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

功能、测试和 QA审查完成后，可以创建拉取请求。

## 森查最终差异

使用 `/diff`审查所有修改，并确认：

- 实现符合议题。
- 测试覆盖关键路径。
- 棐查和浏览器验证通过。
- 不包含意外文件或秘密。

## 提交并推送

请 Copilot 提交已审查的修改：

```plaintext
Commit the reviewed filtering changes with a clear commit message.
```

然后创建 PR：

```text
/pr create
```

审查 Copilot CLI 显示的 PR 链接、标题和描述，并在浏览器中打开。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
