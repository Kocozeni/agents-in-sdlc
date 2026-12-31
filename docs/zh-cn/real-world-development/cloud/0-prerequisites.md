---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot cloud agent 练习之前，需要准备好环境。你将创建 Tailspin Toys 存储库副本，并启动可编辑指令文件和审查 cloud agent 工作的 [Codespace][codespaces]。

## 设置实验存储库

要为要编写的代码创建存储库副本，请根据 [模板][template-repository]创建实例。新实例包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template**，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 主导，请遵循导师说明；否则，请在可使用 GitHub Copilot 的组织中创建存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录你创建的存储库路径（**organization-or-user-name/repository-name**），后续练习会用到。

## 创建 Codespace

[GitHub Codespaces][codespaces] 是云开发环境，可直接在浏览器中编写、运行和调试代码。

1. 打开新建的存储库。
2. 选择绿色的 **Code** 按钮。
3. 选择 **Codespaces** 标签页，再选择 **+** 创建 Codespace。

    ![创建新 Codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 后续练习中会继续使用此 Codespace，暂时不要关闭标签页。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [开发容器][dev-containers] 中运行。两者都已预装必要依赖。在本地运行时，请打开克隆的存储库，并在提示时选择 **Reopen in Container**。

## 总结

恭喜，你已创建实验存储库副本并开始创建 Codespace。下一课将添加 cloud agent 会遵循的自定义指令。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
