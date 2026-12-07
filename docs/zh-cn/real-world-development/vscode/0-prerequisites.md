---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要完成准备。你将创建 Tailspin Toys 仓库副本、启动用于工作的 [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验仓库

要为编写的代码创建仓库副本，请从[模板][template-repository]创建实例。新实例包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，再选择 **Create a new repository**。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 主办，请遵循导师说明；否则可在有权使用 GitHub Copilot 的组织中创建仓库。

   ![仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录所创建的仓库路径（**组织或用户名/仓库名**）。

> [!NOTE]
> **待办事项已准备就绪**
>
> 从模板创建仓库时会自动创建 GitHub 议题待办事项。研讨会全程使用这些议题，无需自行创建。

## 创建 Codespace

接下来使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可直接在浏览器中编写、运行和调试代码，并提供完整 IDE 和多种工具。

1. 导航到新创建的仓库。
2. 选择绿色的 **Code**按钮。
3. 选择 **Codespaces**标签页，再选择 **+**创建新的 Codespace。

创建 Codespace 需要几分钟；但仍比手动安装所有服务快得多。

> [!CAUTION]
> 后续练习会返回此 Codespace。暂时请保留浏览器标签页。

> [!NOTE]
> 本研讨会可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都能确保环境具备所需前置条件。如果希望在本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**。

## 使用 GitHub Copilot Chat 和智能体模式

如使用 GitHub Codespace，通常已安装 GitHub Copilot Chat 扩展。

> [!TIP]
> 如果未安装，可从 [Visual Studio Code Marketplace][copilot-chat-extension] 安装，或在 VS Code 的扩展视图中搜索 **GitHub Copilot Chat** 并选择 **Install**。

1. 返回 Codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择顶部的 **Copilot Chat**图标。
3. 在聊天窗口输入 `Hello world`并按回车。
4. 如未认证，请登录 GitHub 账户并遵循认证提示。

认证后，Copilot Chat 窗口应已可用。

## 总结

恭喜，你已创建实验仓库副本并开始使用 Codespace。

## 下一步

继续阅读[练习 1：自定义说明][next-lesson]，向 Copilot 传达项目约定。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
