---
title: "第 6 课 - MCP 和 Playwright"
description: "连接 MCP 服务器并使用浏览器自动化验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

模型上下文协议（MCP）允许 Copilot 连接外部工具。通过 Playwright MCP，可以让智能体在真实浏览器中验证用户界面。

## 场景

筛选功能已实现，但仅检查代码还不够。你将启动应用，连接 Playwright MCP，并让 Copilot 根据验收标准测试功能。

## 配置 MCP

在项目中查看 MCP 配置，确认已启用 GitHub 和 Playwright 等服务器。审查服务器来源和权限，不要授予不必要的访问。

启动应用：

```bash
npm run dev
```

## 使用 Copilot 测试

向 Copilot 发送以下提示：

```plaintext
Using the Playwright MCP server, open http://localhost:4321 and verify the filtering feature. Test category filtering, publisher filtering, combined filters, reset behavior, and empty results. Report any unexpected behavior.
```

审查每一步观察结果，并与议题验收标准比较。发现问题时，请 Copilot 修复并重新运行检查。

## 安全注意事项

- 使用前审查 MCP 服务器的发布者和源代码。
- 只授予完成任务所需的权限。
- 不要在提示或配置中保存秘密。

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../7-qa-agent/
