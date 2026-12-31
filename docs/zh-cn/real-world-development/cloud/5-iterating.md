---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本研讨会中，你已让 GitHub Copilot 处理文档、相关游戏功能以及无障碍功能等任务。现在审查代码修改，并在必要时向 Copilot 提供反馈。

软件设计和 DevOps 的基本原则不会因生成式 AI 而改变：始终审查生成的代码并遵循正常流程。

## 安全与 Cloud agent

Copilot cloud agent 异步运行，因此有安全限制：

- Copilot 对存储库只有读取权限，对其写入的分支只有写入权限。
- Cloud agent 在 GitHub Actions 中运行，使用独立的临时环境。
- GitHub Actions 工作流在运行前需要人工批准。
- 默认限制对外部资源的访问，包括 MCP服务器。

## 审查生成的文档

打开 Copilot 创建的文档 PR，选择 **Files changed**审查修改。确认 TSDoc 注释、TypeScript约定和文件注释头符合项目指令。

如果工作流等待批准，可选择 **Approve and run workflows**。检查通过后再继续审查。

## 向 Copilot 请求修改

可在 PR 的 Conversation 或代码行内评论中提及 `@copilot`，请求修改，例如：

- 为每个代码文件添加说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建描述 Astro应用结构的 README。

工作完成后，重新审查差异并继续迭代，直到满意。草稿 PR 可以转换为 Ready for review，再合并到 main。

## 审查相关游戏功能

找到标题类似 **Show related games on the game details page** 的 PR。审查修改、批准工作流并确认项目检查通过。

可切换到 Copilot 创建的分支进行手动测试：

```bash
git fetch origin
git checkout <branch-name>
```

## 审查无障碍功能

找到标题类似 **Add high contrast mode to website** 的 PR，确认它包含高对比度模式及浅色模式切换。

审查：

- 切换模式的 UI组件，
- 使用 local storage 持久化用户偏好，
- 高对比度和浅色模式的 CSS，
- ARIA 属性和键盘导航，
- 管理模式切换的 JavaScript/TypeScript。

在浏览器中手动测试切换功能，确认刷新页面后偏好仍然保留。

## 可选练习

继续向存储库添加真实议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单，
- 在游戏列表中实现分页，
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你完成了 Cloud agent工作流，练习了：

- 审查自定义指令及其对输出的影响，
- 分配议题并监控异步执行，
- 创建和使用无障碍自定义智能体，
- 使用智能体页面监控和引导会话，
- 审查并迭代 cloud agent的拉取请求。

## 后续步骤

- 使用本地或其他 harness 探索 Copilot 的不同交互方式。
- 为 cloud agent 配置其他技术栈的环境。
- 将重构或测试覆盖率议题分配给 Copilot。
- 继续审查并迭代团队的真实待办事项。

[previous-lesson]: ../4-managing-agents/
